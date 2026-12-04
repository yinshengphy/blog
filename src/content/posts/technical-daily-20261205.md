---
title: "技术深潜｜2026年12月05日"
date: "2026-12-05"
description: "围绕Spring 框架与生态的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Spring 框架与生态", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-05】
【今日方向】：Spring 框架与生态

【生产场景】
订单服务，Spring Boot 3.x + Spring Data JPA + RabbitMQ + Redis。
支付接口要求 TP99 < 300ms，不能因为发 MQ 阻塞主事务；订单状态从“10 待支付”更新到“20 已支付”，并通知风控、履约。
现有实现：
```java
@Transactional
public void pay(Long orderId) {
    orderRepository.updateStatus(orderId, Status.PAID);
    publisher.publishEvent(new OrderPaidEvent(orderId));
}

@Async("eventExecutor")
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT, fallbackExecution = false)
public void onOrderPaid(OrderPaidEvent event) {
    rabbitTemplate.convertAndSend("order.exchange", "paid", event);
}
```
故障现象：
- 偶发 DB 已提交，但 MQ 没有消息；
- 风控侧偶发重复消费，导致重复建单；
- 链路追踪显示 eventExecutor 线程池偶发拒绝、RabbitMQ 发送超时。

【一句话结论】
根因是把“事务提交后回调”当成“可靠投递”。@TransactionalEventListener 只能决定触发时机，不能保证单次可靠发送；线程池拒绝、afterCommit 回调前进程崩溃、发送超时都会丢，补偿重试又会放大重复。生产级方案应改为：事务内写 outbox + 后台投递 + 消费幂等。

【核心原理】
Spring 通过 TransactionSynchronizationManager 把事务资源绑定到线程。发布事件时，ApplicationListenerMethodAdapter 识别 @TransactionalEventListener，且当前存在事务同步，则不立即调用监听器，而是注册一个 TransactionSynchronization；phase=AFTER_COMMIT 挂到 afterCommit()，事务提交后由事务管理器回调。若当前没有事务且 fallbackExecution=false，事件被静默丢弃。@Async 监听器由代理交给 eventExecutor 线程池；线程池拒绝可能在 afterCommit 回调线程抛 TaskRejectedException，异步执行中异常进入 AsyncUncaughtExceptionHandler，两者都不会回滚已提交事务。

【关键实现】
把领域事件与业务同事务写入 outbox 表，后台任务扫描投递。

```java
@Service
public class OrderPaymentService {
    @Transactional
    public void pay(Long orderId) {
        orderRepository.updateStatus(orderId, Status.PAID);
        OrderPaidEvent event = new OrderPaidEvent(orderId, now());
        outboxRepository.save(OutboxEvent.of(event)); // 与业务同事务
    }
}

@Component
public class OutboxRelay {
    @Scheduled(fixedDelay = 2000)
    public void relayPending() {
        List<OutboxEvent> events = outboxRepository.findPending(100);
        for (OutboxEvent e : events) {
            try {
                rabbitTemplate.convertAndSend("order.exchange", "paid", e.getPayload());
                outboxRepository.markSent(e.getId());
            } catch (Exception ex) {
                outboxRepository.markRetry(e.getId(), nextRetryTime());
            }
        }
    }
}
```

【工程取舍】
- 一致性 vs 延迟：outbox 扫描带来秒级延迟；可保留 afterCommit 触发“立即发一次”，但扫描兜底，代价是重复概率增加。
- 仅用 @TransactionalEventListener：实现简单，适合日志、通知等可丢场景，不适合资金、履约。
- 事务内直接发 MQ：MQ 可能已发但本地事务回滚，产生幽灵消息，不可取。
- outbox 表需包含 status、retries、next_retry_at、version；投递成功才标记 SENT；消费端必须幂等。
- 分布式下没有“精确一次”，只能“至少一次 + 消费幂等”等价最终一致。

【故障边界】
- 无事务发布且 fallbackExecution=false -> 事件静默丢弃；
- 事务提交后、afterCommit 回调前进程崩溃 -> 消息丢失；
- afterCommit 回调内异常不会回滚主事务，只能记录；
- eventExecutor 队列满/拒绝 -> 异步执行丢失，并可能让调用方看到异常；
- MQ 发送成功但 outbox 标记失败 -> 重复发送，必须消费幂等；
- outbox 写入成功但事务回滚 -> outbox 一并回滚，不会发，这是安全方向；
- 重试超过上限进入 DEAD，需人工介入。

【监控排障】
- 日志：开启 Spring 事务与事件多播器 debug，关注 Registered transaction synchronization 与 afterCommit 是否触发。
- outbox 指标：PENDING 数量、SENT 延迟、retries 分布、DEAD 数量，设置告警。
- 线程池指标：eventExecutor 队列深度、拒绝数、活跃线程，避免队列满导致静默丢失。
- MQ 侧：开启 publisher confirm 与 returned message，监控发送确认、mandatory 回退、消费者 ack 率、死信队列。
- 排障路径：先看 outbox 是否有记录；无记录说明业务事务未提交或未写；有记录看 status/retries，区分发送失败还是未扫描；再查 MQ confirm 与消费者 ack；最后查消费幂等是否失效。
- APM：使用 Micrometer Tracing/Brave 做跨线程 trace 传播，确认事务线程与异步发送线程链路。

【常见追问】
1. AFTER_COMMIT 后监听器抛异常能回滚吗？为什么？
2. fallbackExecution 默认 false，设成 true 有什么坑？
3. @Async 与 @TransactionalEventListener 同时使用时，MDC/事务上下文会传递吗？怎么解决？
4. 如果必须毫秒级发出 MQ 又不想用扫描，怎么设计？
5. outbox 表数据量大后扫描变慢怎么优化？
6. 消费端幂等除了 Redis SETNX，还能怎么实现？

【GitHub 项目推荐】
AI 应用层项目：lobehub/lobehub
- 描述：🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.
- 语言：TypeScript
- Star：86,437
- 更新时间：2026-12-04T22:57:32Z
- 链接：https://github.com/lobehub/lobehub
