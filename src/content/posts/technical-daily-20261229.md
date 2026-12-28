---
title: "技术深潜｜2026年12月29日"
date: "2026-12-29"
description: "围绕Spring 框架与生态的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Spring 框架与生态", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-29】
【今日方向】：Spring 框架与生态

**面试题：**  
你负责的 Spring Boot 订单服务中，`createOrder()` 使用 `@Transactional` 写入订单和库存预占，并通过 `ApplicationEventPublisher` 发布“订单创建事件”；监听器使用 `@Async` 调用 Kafka。生产环境约束是：MySQL 与 Kafka 不能使用分布式事务，Kafka 只保证至少一次投递，订单接口 P99 要低于 200ms，服务有多个实例。近期出现“订单已创建但库存未扣减”、重复扣库存，以及数据库回滚后 Kafka 仍收到订单事件。请说明问题根因，并给出可落地的改造方案、故障边界和排障方法。

**一句话结论：**  
不要把 `@Transactional`、`@Async` 和普通 Kafka 发送拼成“伪原子操作”，应采用**本地事务写业务数据与 Outbox 事件、可靠投递、消费者幂等及对账补偿**。

**核心原理：**

1. Spring 事务默认绑定在线程上下文中，`@Async` 切换线程后不会自动传播事务；异步方法通常在原事务提交前就开始执行。
2. `@Transactional` 由代理实现，同类内部调用、`private` 方法调用不会经过代理，注解可能完全不生效。
3. `@TransactionalEventListener(phase = AFTER_COMMIT)` 能避免回滚后发送事件，但它不是可靠消息队列：进程在提交成功、监听器执行前崩溃，事件仍可能丢失。
4. Kafka 发送成功与 MySQL 提交成功不是一个原子操作：可能出现数据库成功、消息失败，也可能消息成功、数据库回滚。
5. Kafka 重试、消费者重平衡和网络超时都会造成重复投递；“只消费一次”不能替代业务幂等。

**推荐实现：**

在同一个本地事务中写入订单和 Outbox 表；后台投递器负责发送，消费者用事件 ID 或业务幂等键去重。

```java
@Transactional
public void createOrder(CreateOrderCmd cmd) {
    orderRepository.insert(Order.pending(cmd));

    OutboxEvent event = OutboxEvent.of(
        UUID.randomUUID().toString(),
        "OrderCreated",
        cmd.orderId(),
        json(cmd)
    );
    outboxRepository.insert(event); // 与订单同库同事务
}
```

```java
@Scheduled(fixedDelay = 200)
public void publish() {
    List<OutboxEvent> batch = outboxRepository.claimBatch(100); // lease/锁
    for (OutboxEvent e : batch) {
        try {
            kafkaTemplate.send("order-events", e.key(), e.payload()).get();
            outboxRepository.markSent(e.id());
        } catch (Exception ex) {
            outboxRepository.markRetry(e.id(), nextBackoff(e));
        }
    }
}
```

消费者必须把“去重记录”和“业务变更”放在同一个本地事务中，并建立唯一索引：

```java
@Transactional
public void consume(OrderCreated event) {
    if (!inboxRepository.insertIfAbsent(event.eventId())) {
        return; // 重复消息
    }
    inventoryRepository.reserveIfAvailable(
        event.orderId(), event.sku(), event.quantity()
    );
}
```

**工程取舍与故障边界：**

- Outbox 增加数据库写入、投递延迟和清理成本，但把“业务提交”和“待发送事件”纳入同一事务，避免关键事件丢失。
- 投递器应使用租约、版本号或 `SELECT ... FOR UPDATE SKIP LOCKED`，避免多实例重复处理；即使重复发送，消费者仍必须幂等。
- 发送成功但 `markSent` 失败时，事件会再次发送，这是可接受的至少一次语义，不能依赖发送端“恰好一次”。
- 消费者执行业务成功但 ACK 失败时会重投，必须依靠唯一键、状态机或幂等更新。
- 库存扣减应使用条件更新，例如 `available >= quantity`，并明确“库存不足”“重复预占”“订单已取消”等状态转移。
- 不建议用 `@TransactionalEventListener(AFTER_COMMIT) + @Async` 作为可靠消息方案；它适合非关键通知，如刷新缓存、审计提示，而不适合库存、支付等核心链路。
- Kafka 事务可以保证 Kafka 生产与消费侧的事务语义，但不能天然覆盖 MySQL；Spring 的事务同步或链式事务也不能消除跨资源故障窗口，仍需补偿和对账。

**监控与排障：**

1. 以 `orderId`、`eventId`、`traceId` 串联订单、Outbox、Kafka、消费者日志。
2. 监控 Outbox 待发送数量、最老事件年龄、重试次数、死信数量、Kafka lag、消费失败率和幂等冲突率。
3. 先查订单事务提交结果，再查 Outbox 是否存在；存在则查投递状态、发送回执和 Kafka offset；消息已消费则查 inbox、库存流水和状态机。
4. 重点检查是否发生自调用导致 `@Transactional` 失效、异步线程是否吞掉异常、连接池/线程池是否耗尽，以及数据库时钟和租约是否异常。
5. 对长时间未完成订单建立定时对账：比较订单、库存流水、支付记录和事件状态，执行可重入补偿；不要直接依赖人工重复点击。

**常见追问：**

- 为什么 `@Transactional` 不能保证 Kafka 一致性？  
  因为它只管理配置的事务资源，MySQL 提交点与 Kafka 发送点仍可能跨越进程崩溃窗口。
- `REQUIRES_NEW` 能解决吗？  
  不能。它只是开启独立数据库事务，反而可能产生主事务回滚、消息事务已提交的语义差异。
- `@TransactionalEventListener` 什么时候可用？  
  只适用于允许丢失或可重建的提交后副作用；关键业务事件应落 Outbox。
- 如何防止库存被重复扣减？  
  inbox 唯一键只是第一层，还应使用库存流水唯一业务键和条件更新，保证重复执行不会产生第二次扣减。

**AI 应用层 GitHub 项目推荐：**

**LobeHub**  
GitHub：https://github.com/lobehub/lobehub  
简介：🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.  
主要语言：TypeScript  
Star：86,993  
最近更新时间：2026-12-28
