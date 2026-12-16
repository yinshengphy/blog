---
title: "技术深潜｜2026年12月17日"
date: "2026-12-17"
description: "围绕Spring 框架与生态的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Spring 框架与生态", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-17】
【今日方向】：Spring 框架与生态

### 场景 + 面试题

你负责一个 Spring Boot 订单服务：下单接口在 MySQL 中创建订单，并通过 Kafka 通知库存、营销和履约系统。当前实现如下：

- `createOrder()` 使用 `@Transactional`
- 提交后通过 `@TransactionalEventListener(phase = AFTER_COMMIT)` 发布领域事件
- 监听器内部再使用 `@Async` 调用 Kafka Producer
- 多实例部署，要求订单数据与订单事件“最终一致”
- 业务不能接受订单已成功但事件永久丢失；下游允许重复消费，但不能重复扣库存
- 正常接口 P99 小于 100ms，不能把 Kafka 发送阻塞在主事务中
- 近期故障：订单表显示创建成功，但偶发没有库存扣减；Kafka 出现重复订单事件；应用重启后异步线程池中部分事件消失；日志中看不到明确异常

**问题：请分析这段实现为什么既可能丢消息又可能重复消息，并给出基于 Spring 生态的生产级改造方案，同时说明事务边界、可靠投递、幂等消费、监控与排障方法。**

### 一句话结论

`@TransactionalEventListener + @Async` 只能解决“事务提交后触发代码”，不能解决“数据库提交与消息可靠落盘”的原子性；生产上应采用 **Outbox 本地消息表 + 可重试投递 + 消费端幂等**，并把重复视为正常故障边界。

---

### 核心原理 + 关键实现

`AFTER_COMMIT` 回调只在当前 JVM 观察到事务成功提交后执行；数据库提交成功与回调线程真正把消息写入 Kafka 之间存在宕机窗口。`@Async` 又引入线程池队列、应用退出、拒绝执行和异常脱离调用方等新故障点。

如果在事务提交前发送 Kafka：

- Kafka 成功、数据库回滚：产生“幽灵事件”
- 数据库成功、Kafka 失败：产生“丢事件”

因此不要追求数据库和 Kafka 的伪“跨系统单事务”，而是先将业务数据和待发送事件写入同一个数据库事务。

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orders;
    private final OutboxRepository outbox;
    private final ObjectMapper mapper;

    @Transactional
    public OrderId create(CreateOrder cmd) {
        Order order = orders.save(Order.create(cmd));

        OutboxEvent event = OutboxEvent.pending(
            "ORDER_CREATED",
            order.id().toString(),
            mapper.writeValueAsString(OrderCreated.from(order))
        );
        outbox.insert(event); // 与订单写入同一数据库事务
        return order.id();
    }
}
```

投递器可由 Spring Scheduler、独立 relay 服务或 CDC 组件实现：

1. 批量查询 `PENDING/RETRY` 事件；
2. 使用数据库锁、租约或状态版本避免多实例重复抢占；
3. 发送 Kafka，设置 key 为订单号；
4. 成功后标记 `SENT`；
5. 失败按指数退避重试，超过阈值进入人工处理或死信表。

```java
@Scheduled(fixedDelay = 200)
public void relay() {
    for (OutboxEvent e : outbox.claimBatch(100, workerId)) {
        try {
            kafka.send(e.topic(), e.aggregateId(), e.payload()).get();
            outbox.markSent(e.id(), workerId);
        } catch (Exception ex) {
            outbox.markRetry(e.id(), workerId, nextRetryAt(e));
        }
    }
}
```

生产实现中通常不建议每条事件同步等待 Kafka；可以异步发送并通过回调确认，但必须保证状态更新、租约超时和重试逻辑完整。Kafka 的幂等 Producer 或事务能力不能替代数据库 Outbox；它主要约束 Kafka 内部的重复与原子性，不能覆盖数据库提交。

### 工程取舍与故障边界

- **Outbox + 轮询**：改造简单、可控，但有投递延迟和数据库扫描成本。
- **Outbox + CDC**：延迟低、吞吐高，但引入 Debezium/连接器等运维复杂度。
- **Kafka 事务**：适合 Kafka 内部“消费—生产”链路，不等于 MySQL 与 Kafka 的全局事务。
- **事件重复**：relay 在 Kafka 成功后、数据库标记前宕机，必然可能重复；设计为至少一次投递。
- **事件顺序**：按订单号作为 Kafka key，保证同一分区内有序；不要假设全局有序。
- **事件演进**：携带 `eventId、eventType、schemaVersion、occurredAt、aggregateId`，消费者兼容旧版本。

---

### 消费幂等、监控排障与常见追问

消费端必须以业务唯一键或事件 ID 做幂等。例如库存扣减可建立：

```sql
create unique index uk_inventory_event
on inventory_consume_record(event_id);
```

消费流程应在本地事务内完成“幂等记录 + 库存变更”；重复事件命中唯一键后直接确认 Kafka，不再重复扣减。若涉及多个本地表，使用 Spring `@Transactional` 保证消费者自己的数据库操作原子化；不要依赖 `@Async` 隐式传播事务，事务不会跨线程传播。

监控至少包括：

- Outbox 待发送数量、最老事件年龄、重试次数、死信数量；
- Kafka Producer 发送成功率、失败原因、发送延迟；
- Consumer lag、消费重试、幂等命中率；
- 订单创建数与 `ORDER_CREATED` 事件数对账；
- 订单、事件、Kafka record 使用统一 `traceId/eventId`；
- 线程池活跃数、队列深度、拒绝次数和未处理任务数。

排障顺序：

1. 查订单事务是否提交，以及 Outbox 是否同事务写入；
2. 查事件状态、租约、重试时间和错误堆栈；
3. 按 `eventId` 查询 Kafka 生产日志与消费日志；
4. 对比 Consumer lag、消费重试和幂等记录；
5. 检查应用发布/重启时是否优雅停止 relay；
6. 检查 `@Transactional` 是否因自调用、非 public 方法、异常被吞掉而失效；
7. 核对数据库隔离级别、锁等待和 Outbox 索引。

### 常见追问

- `@Transactional` 为什么在同类自调用时失效？  
  因为没有经过 Spring AOP 代理；应拆分 Bean、注入代理或使用更明确的事务边界。
- `@TransactionalEventListener` 是否能保证事件不丢？  
  不能；它只注册事务同步回调，无法覆盖进程崩溃窗口。
- `@Async` 异常为什么调用方感知不到？  
  异常发生在线程池线程；需配置 `AsyncUncaughtExceptionHandler`，但更可靠的是持久化任务状态并重试。
- 什么时候使用 `REQUIRES_NEW`？  
  只有明确需要独立提交的审计、补偿记录等场景；滥用会破坏业务事务的一致性语义。

### AI 应用层 GitHub 项目推荐

**LobeHub**：https://github.com/lobehub/lobehub  
描述：🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.  
语言：TypeScript；Stars：86,723；最近更新：2026-12-16。
