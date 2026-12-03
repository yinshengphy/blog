---
title: "技术深潜｜2026年12月04日"
date: "2026-12-04"
description: "围绕Java 并发编程的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Java 并发编程", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-04】
【今日方向】：Java 并发编程

【生产场景】你在做一个支付回调模块，同一笔订单可能同时收到支付成功回调、用户前端重复点击、MQ 重投。约束：线程池固定 20 线程，有界队列 1000；回调入口要求 50ms 内返回；同一订单只允许一个履约任务入队并执行。故障现象：偶发同一订单重复发货；流量尖峰时队列打满抛 RejectedExecutionException；内存高水位。

【一句话结论】根因不是线程池太小，而是“状态判断 + 任务提交”不是原子操作；必须把订单状态机迁移作为唯一提交决策点，用 CAS/原子状态串行化同一订单，并配合拒绝回滚、恢复队列和下游幂等兜底。

【核心原理】
高并发回调重复提交的本质是 check-then-act 竞争：两个线程同时看到 `state == PAYING`，都通过校验，都提交任务。解决方法是给每个订单一个状态机：`PAYING -> FULFILLING -> DONE/FAILED`，并让 `PAYING -> FULFILLING` 只有一个 CAS 成功者。成功者负责入队，失败者表示已有任务或已终态。队列满时不能直接吞任务，要把状态回滚并进入恢复队列。

【关键实现】

```java
enum State { PAYING, FULFILLING, DONE, FAILED }

class OrderTask {
    final AtomicReference<State> state = new AtomicReference<>(State.PAYING);
}

private final ConcurrentHashMap<String, OrderTask> tasks = new ConcurrentHashMap<>();
private final BlockingQueue<String> recovery = new LinkedBlockingQueue<>();
private final ThreadPoolExecutor executor = new ThreadPoolExecutor(
    20, 20, 0L, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(1000),
    new ThreadPoolExecutor.AbortPolicy());

public void onPaymentCallback(String orderId) {
    OrderTask t = tasks.computeIfAbsent(orderId, k -> new OrderTask());
    if (!t.state.compareAndSet(State.PAYING, State.FULFILLING)) {
        return; // 已有任务或已终态，单机侧去重
    }
    try {
        executor.execute(() -> fulfill(orderId, t));
    } catch (RejectedExecutionException e) {
        t.state.compareAndSet(State.FULFILLING, State.PAYING);
        recovery.offer(orderId);   // 交给独立调度器重试
    }
}

private void fulfill(String orderId, OrderTask t) {
    try {
        sendReward(orderId);       // 下游业务必须幂等
        t.state.set(State.DONE);
    } catch (Exception e) {
        t.state.set(State.FAILED);
        recovery.offer(orderId);
    }
}

// 单线程定时器每 500ms 调一次
public void recover() {
    String id = recovery.poll();
    if (id == null) return;
    OrderTask t = tasks.get(id);
    if (t == null) return;
    boolean fromFailed = t.state.compareAndSet(State.FAILED, State.FULFILLING);
    if (!fromFailed && !t.state.compareAndSet(State.PAYING, State.FULFILLING)) {
        return;
    }
    try {
        executor.execute(() -> fulfill(id, t));
    } catch (RejectedExecutionException e) {
        t.state.set(fromFailed ? State.FAILED : State.PAYING);
        recovery.offer(id);
    }
}
```

【工程取舍】
- 队列必须有界，拒绝策略用 AbortPolicy；CallerRuns 会把压力反压给回调入口，容易雪崩。
- 状态用 AtomicReference CAS，而不是把 `executor.execute` 放进 `ConcurrentHashMap.compute`：compute 内不能做阻塞 IO/入队副作用。
- 恢复队列只是进程内兜底；生产应接 DB outbox 或 MQ 延迟重试。
- 内存状态只保证单机“提交一次”，不保证业务“执行一次”；`sendReward` 必须幂等。
- 若 `sendReward` 是 IO 密集，可换虚拟线程，但状态 CAS 与有界队列仍要保留。

【故障边界】
- JVM 崩溃/重启：内存状态、恢复队列全丢，必须靠下游幂等和日终对账兜底。
- 任务卡死：FULFILLING 长时间不结束，不能盲目重置，应转 UNKNOWN 并查下游终态。
- 队列打满：拒绝后恢复不及时，会造成支付成功但迟迟不履约；恢复队列长度是核心健康指标。
- 重复回调：CAS 只保证单机“只提交一次”，不保证“只执行一次”，下游重复 RPC 需幂等键。

【监控排障】
- 指标：queue size、active count、rejected count、duplicate_submit、状态迁移数、fulfill P99、recovery_queue size。
- 日志：`orderId=123 state=PAYING->FULFILLING submit=ok thread=fulfill-7`，并用 MDC 带 traceId。
- 重复发货：先查同一 orderId 是否有两次 FULFILLING/DONE 迁移；再查是否绕过 CAS 的旧代码；最后查下游幂等键。
- 队列打满：thread dump 看 20 个 fulfill 线程阻塞在下游哪段；优先查 RPC/DB 慢查询，而不是急着扩线程。
- 告警：queue size > 800 持续 1 分钟、rejected 每分钟 > 10、fulfill P99 > 2s、recovery_queue size > 100。

【常见追问】
1. 为什么不用 `ConcurrentHashMap.compute` 直接提交任务？compute 内不能做阻塞 IO/入队，否则长时间占 bin 锁。
2. 为什么不用 `synchronized(orderId)`？热点 key 串行化，且锁内提交会阻塞回调入口。
3. 拒绝策略为什么不能 CallerRuns？会把压力传导给 HTTP/MQ 线程，入口超时雪崩。
4. 如何保证“只执行一次”？单机状态 CAS 只保证“只提交一次”；真正执行一次要靠幂等和终态对账。
5. 虚拟线程能解决吗？能减少 IO 阻塞线程，但不能替代状态 CAS、有界队列和拒绝补偿。

【AI 应用层 GitHub 项目】
Open WebUI：User-friendly AI Interface (Supports Ollama, OpenAI API, ...)，语言 Svelte，Star 160165，更新于 2026-12-03。链接：https://github.com/open-webui/open-webui
