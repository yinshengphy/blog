---
title: "技术深潜｜2026年11月30日"
date: "2026-11-30"
description: "围绕软件工程能力与架构演进的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["软件工程能力与架构演进", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-11-30】
【今日方向】：软件工程能力与架构演进

**一句话结论：**架构演进的核心不是“拆成更多服务”，而是在不影响核心业务一致性的前提下，通过可靠事件、幂等消费、可回放机制和灰度迁移，把单体系统逐步演进为可独立扩展、可观测、可回滚的架构。

### 高级面试题：订单系统从单体向事件驱动架构演进

你负责一家电商公司的订单系统。当前系统是 Java 单体应用，订单、库存、支付状态都在同一个 MySQL 集群中，日常峰值为每秒 3000 个下单请求。

公司希望将库存、支付、营销等模块逐步拆出，订单服务作为核心域，并通过消息队列异步通知下游。约束如下：

- 不能一次性停机迁移；
- 老接口必须兼容至少 6 个月；
- 订单创建接口 P99 不能超过 200 ms；
- 支付回调可能重复、乱序或延迟数小时；
- 消息队列至少一次投递，不保证严格顺序；
- 订单、库存、支付不能依赖分布式强事务；
- 发布必须支持灰度和快速回滚。

第一次上线“订单创建后发送库存扣减事件”后，线上出现：

1. 用户已支付，但库存没有扣减；
2. 少量订单重复扣库存；
3. 订单表显示已支付，但营销服务仍认为订单未支付；
4. 消息堆积后，重试导致下游瞬时流量放大；
5. 回滚应用版本后，部分新旧事件无法被旧消费者识别。

请说明你会如何设计迁移方案、数据一致性机制、消息模型、灰度发布和故障处理。

### 核心考察点

重点不是回答“加 MQ、加重试”，而是说明：

- 哪些状态必须同步确认，哪些可以最终一致；
- 如何避免数据库事务与消息发送之间的双写丢失；
- 如何处理重复、乱序、延迟和不可消费消息；
- 如何让新旧版本事件兼容；
- 如何验证迁移没有改变原有业务语义；
- 如何做到可观测、可回放、可止损。

### 核心原理

1. **以业务事实为中心**

订单支付成功是事实，库存扣减、积分发放、营销计算是事实的派生动作。应发布不可变的领域事件，例如：

```json
{
  "eventId": "evt-1001",
  "eventType": "OrderPaid",
  "schemaVersion": 2,
  "aggregateId": "order-9001",
  "occurredAt": "2026-11-30T10:00:00Z",
  "payload": {
    "orderId": "order-9001",
    "paymentId": "pay-7",
    "amount": 19900
  }
}
```

2. **本地事务消息表解决双写问题**

订单状态和待发送事件必须在同一个本地事务中提交；后台投递器再将事件发送到 MQ。这样即使应用在提交后宕机，也能继续投递。

3. **消费者必须幂等**

不能假设消息只消费一次。以 `eventId` 或业务唯一键建立消费记录，并结合状态机校验，避免重复扣库存或非法状态跳转。

4. **最终一致性必须可验证**

“最终一致”不能等于“出了问题没人知道”。必须有对账任务、超时扫描、重试队列和人工补偿入口。

### 关键实现

本地事务消息表示例：

```sql
CREATE TABLE outbox_event (
  event_id       VARCHAR(64) PRIMARY KEY,
  aggregate_id   VARCHAR(64) NOT NULL,
  event_type     VARCHAR(64) NOT NULL,
  schema_version INT NOT NULL,
  payload        JSON NOT NULL,
  status         VARCHAR(16) NOT NULL,
  retry_count    INT NOT NULL DEFAULT 0,
  next_retry_at  TIMESTAMP NULL,
  created_at     TIMESTAMP NOT NULL,
  UNIQUE KEY uk_aggregate_type (aggregate_id, event_type)
);
```

订单支付与事件写入在同一事务中：

```java
@Transactional
public void markPaid(String orderId, String paymentId) {
    Order order = orderRepo.lockById(orderId);

    if (order.isPaid()) {
        return; // 支付回调幂等
    }

    order.markPaid(paymentId);
    orderRepo.save(order);

    outboxRepo.insertIfAbsent(
        OrderPaidEvent.of(order),
        "OrderPaid", 2
    );
}
```

投递器只负责可靠发送，不修改业务事实：

```java
@Scheduled(fixedDelay = 100)
public void publishBatch() {
    List<OutboxEvent> events = outboxRepo.lockDueBatch(100);

    for (OutboxEvent event : events) {
        try {
            mq.publish(event.topic(), event.key(), event.body());
            outboxRepo.markSent(event.eventId());
        } catch (Exception e) {
            outboxRepo.reschedule(event.eventId(), backoff(event.retryCount()));
        }
    }
}
```

消费者幂等与状态校验：

```java
@Transactional
public void consume(OrderPaidEvent event) {
    if (consumeLog.exists(event.eventId())) {
        return;
    }

    Inventory inventory = inventoryRepo.lockBySku(event.sku());
    inventory.deductOnce(event.orderId(), event.quantity());

    consumeLog.save(event.eventId(), event.eventType());
}
```

### 工程取舍

- **本地消息表**实现简单、可靠，但会增加数据库写入和投递延迟；高吞吐场景可进一步演进为 CDC，但必须保留事件语义和幂等设计。
- **同步扣库存**能快速失败并给用户明确结果，但会放大核心链路延迟；库存预占可同步完成，支付后确认、释放则异步处理。
- **全局事务或两阶段提交**理论一致性更强，但锁资源多、可用性差，不适合跨支付、库存等独立系统。
- **消息顺序**只在确有业务要求时按 `aggregateId` 分区；不能把全局顺序当作一致性方案。
- **事件兼容**采用向后兼容字段、版本号和消费者兼容窗口，禁止直接复用旧字段改变语义。

### 灰度与迁移

1. 先在单体内部引入领域事件和 outbox，但仍由原逻辑完成库存扣减；
2. 新库存服务以“旁路校验”方式消费事件，只读不改数据；
3. 对比单体结果与新服务结果，持续修正差异；
4. 按商户、用户或订单分片灰度切流；
5. 新旧逻辑双写期间必须明确唯一事实源，禁止两边都能扣库存；
6. 保留旧链路作为可配置的降级路径，但回滚时要暂停新消费者或切换消费组，避免重复处理。

### 故障边界

- 订单提交成功但消息未发送：由 outbox 扫描补发；
- 消息重复：消费日志、业务唯一键和幂等状态机拦截；
- 消息乱序：按状态版本或事件时间校验，不能接受非法状态跃迁；
- 消息长期失败：指数退避、最大重试次数、死信队列和人工重放；
- 下游不可用：隔离线程池、限流、熔断，不能阻塞订单主链路；
- 库存不足：记录明确业务失败事件，不能无限重试；
- 新旧版本不兼容：事件 schema 做兼容测试，消费者先升级、生产者后切换。

### 监控与排障

至少建立以下指标和链路字段：

- `outbox_pending_count`、最老消息年龄；
- MQ 入队、消费、失败、重试、死信数量；
- 事件端到端延迟：`occurredAt -> consumedAt`；
- 按 `orderId`、`eventId`、`traceId` 查询完整链路；
- 重复消费率、非法状态跃迁数；
- 订单支付成功但库存未确认的超时数量；
- 对账差异数和补偿成功率；
- 灰度组与旧链路的业务成功率、P99、回滚次数。

排查“已支付未扣库存”时，应先确认订单状态、outbox 是否存在、事件是否发送、消费者是否收到、幂等表是否已有记录、库存状态机是否拒绝处理，而不是直接人工改库存。

### 常见追问

- **为什么不用直接在事务提交后发 MQ？**  
  事务提交成功后进程可能宕机，导致订单已成功但消息永久丢失。

- **本地消息表也会重复发送怎么办？**  
  发送端按至少一次处理，消费者必须幂等；不要试图依赖发送端实现全局 exactly-once。

- **支付回调乱序怎么办？**  
  使用支付单版本、状态机和合法迁移表，例如“已关闭”不能被普通支付成功事件覆盖；必要时主动向支付渠道查询最终状态。

- **如何证明迁移没有引入业务错误？**  
  旁路双读、差异对账、回放历史事件、灰度指标对比，以及明确的回滚开关。

### AI 应用层 GitHub 项目推荐

**Continue**  
- GitHub：https://github.com/continuedev/continue  
- 描述：open-source coding agent  
- 语言：TypeScript  
- Stars：36,592  
- 最近更新：2026-11-29 19:30 UTC
