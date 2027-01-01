---
title: "技术深潜｜2027年01月02日"
date: "2027-01-02"
description: "围绕Java 并发编程的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Java 并发编程", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2027-01-02】
【今日方向】：Java 并发编程

### 场景+问题

秒杀系统有 8 个 Java 实例，每实例 16 核，单个 SKU 需要在 100ms 内完成“校验资格、扣库存、创建订单”。请求可能因网关重试、客户端重试而重复到达；库存最终必须不超卖，订单不能重复创建。数据库连接池总量受限，库存表是最终事实来源。

一次大促中，团队把所有异步任务提交到一个公共 `CompletableFuture` 线程池：线程数 32，队列是无界 `LinkedBlockingQueue`。流量突增后出现：

- 请求线程池队列持续增长，堆内存飙升并触发 Full GC；
- 订单创建延迟从几十毫秒升到数秒，支付回调大量超时重试；
- 少量 SKU 出现重复订单，库存偶发负数；
- 降低线程数后吞吐进一步下降，增大线程数又导致数据库连接耗尽。

**问题：请设计这段 Java 并发链路，并解释如何保证不超卖、幂等、限流和故障恢复？**

### 一句话结论

**并发正确性不能依赖 JVM 锁或线程池顺序，而应由数据库原子条件更新和唯一约束兜底；Java 线程池只负责有界调度、隔离和背压。**

### 核心原理

1. `volatile` 只能保证可见性，不能保证“读取库存—判断—扣减”的复合原子性；`ConcurrentHashMap` 也不能替代跨进程一致性。
2. 库存扣减必须使用条件更新：

```sql
UPDATE stock
SET available = available - 1
WHERE sku_id = ? AND available > 0;
```

返回行数为 1 才算扣减成功，否则是售罄。订单写入和扣库存放在同一事务中，并建立：

```sql
UNIQUE(request_id)
UNIQUE(user_id, sku_id, activity_id)
```

这样即使请求重复执行，也只能成功一次。
3. 按 SKU 做本地串行化可以减少热点行竞争，但只是性能优化，不是最终一致性保障；多实例之间仍必须依赖数据库约束。
4. 线程池必须有界，队列长度应由可接受延迟和下游处理能力反推，不能使用无界队列掩盖过载。

### 关键实现

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    16, 16, 0L, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(500),
    new NamedThreadFactory("order-worker"),
    new ThreadPoolExecutor.AbortPolicy()
);

Result submit(OrderRequest req) {
    if (!admission.tryAcquire()) {
        return Result.busy(); // 返回可重试状态，不能无限排队
    }

    CompletableFuture<Result> future = new CompletableFuture<>();
    try {
        executor.execute(() -> {
            try {
                future.complete(orderService.reserveAndCreate(req));
            } catch (Throwable t) {
                future.completeExceptionally(t);
            } finally {
                admission.release();
            }
        });
    } catch (RejectedExecutionException e) {
        admission.release();
        return Result.busy();
    }
    return future.get(80, TimeUnit.MILLISECONDS);
}
```

`reserveAndCreate` 内部开启事务，执行条件扣库存、幂等订单插入；唯一键冲突时查询并返回已有订单。超时不能直接认为业务失败，因为后台任务可能已经提交事务，客户端重试必须依靠 `request_id` 幂等。

### 原理+工程取舍

- **是否按 SKU 加锁**：可以使用固定数量的 stripe 队列，让同一 SKU 尽量串行，降低数据库热点竞争；但不能为每个 SKU 创建一个线程，也不能把阻塞数据库调用放进 `ConcurrentHashMap.compute`，否则会造成锁持有时间过长和线程耗尽。
- **是否使用 `CallerRunsPolicy`**：它能形成背压，但可能让 Tomcat/Netty 请求线程执行慢任务，拖垮入口线程。订单链路更适合显式拒绝、返回限流码，并由上游按退避策略重试。
- **是否使用 `CompletableFuture.orTimeout`**：超时只改变调用方观察结果，不一定停止底层任务；必须传递业务 deadline，并在进入事务前再次检查，避免“调用方已失败、后台仍继续扣库存”造成误判。
- **重试策略**：只对连接暂时不可用、死锁等可恢复错误做有限次数、带抖动的重试；唯一键冲突、库存不足、参数错误不能重试。
- **锁的边界**：Java `synchronized`、`ReentrantLock` 只在单 JVM 内有效；数据库行锁只在事务范围内有效，事务必须短小，不能在持锁期间调用远程服务。

### 故障边界

- 数据库提交成功但响应丢失：客户端重试，依靠 `request_id` 查询已有结果。
- 数据库提交失败但消息已发送：消息消费者也必须幂等，不能把“发送成功”当成订单提交成功。
- 进程在扣库存后宕机：若同一事务，数据库会回滚；若采用异步最终一致性，则必须有订单状态机、补偿任务和库存对账。
- 队列满：应快速失败或降级，不能无限堆积；对核心用户和普通用户可做分级配额。
- 热点 SKU：本地串行化只能缓解，最终仍受数据库行锁和事务吞吐限制，必要时要做库存分片或预扣，但这属于架构升级，不是简单加线程。

### 监控排障

重点看：

- 线程池：active、pool size、queue size、completed task、拒绝次数、任务等待时间和执行时间；
- JVM：堆使用、Full GC、线程数、阻塞线程栈；
- 数据库：连接池活跃/等待数、锁等待、死锁、条件更新失败率、事务耗时；
- 业务：重复请求率、幂等命中率、库存不足率、订单状态分布、超时率；
- 链路：为 `request_id`、`sku_id`、订单号贯穿日志和 trace。

排查顺序应是：先确认入口流量和拒绝率，再看线程池排队时间，随后看数据库连接池和锁等待，最后核对订单、库存流水及幂等记录。不要只通过“增加线程数”处理排队问题。

### 常见追问

1. `LongAdder` 能否用于库存？不能，它适合统计计数，不提供精确扣减和库存下限约束。
2. 先查库存再更新是否安全？不安全，必须使用条件更新或带版本号的 CAS。
3. 为什么不只依赖 Redis？Redis 可用于快速预扣和削峰，但最终订单与库存仍需可靠持久化、幂等和对账。
4. 如何验证方案？压测热点 SKU、重复请求、数据库慢查询、线程池拒绝、事务死锁、进程宕机和响应丢失，并核对库存流水总账。

### AI 应用层 GitHub 项目

**open-webui/open-webui**  
GitHub：https://github.com/open-webui/open-webui  
简介：User-friendly AI Interface（Supports Ollama, OpenAI API, ...）  
主要语言：Svelte  
Stars：162683  
最近更新：2027-01-01T23:18:13Z
