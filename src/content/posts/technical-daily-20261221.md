---
title: "技术深潜｜2026年12月21日"
date: "2026-12-21"
description: "围绕分布式理论与架构的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["分布式理论与架构", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-21】
【今日方向】：分布式理论与架构

**题目：**  
某电商大促中，用户提交订单后调用支付渠道。订单服务、库存服务、支付服务分别使用独立数据库；消息队列只能提供“至少一次”投递，支付渠道回调可能重复、延迟或乱序，服务可能在“扣库存成功但消息未发出”时宕机。约束：不能使用分布式事务，订单接口 P99 要求小于 2 秒，库存不能超卖，支付成功不能导致订单长期停留在待支付，峰值 1 万 TPS。请设计方案，并说明一致性、幂等、故障恢复和监控如何处理。

**一句话结论：**  
不要追求不可实现的全局“精确一次”，应以订单状态机和业务唯一键为核心，通过本地事务、事务消息/Outbox、幂等消费、Saga 补偿与可重试回调，构造“至少一次传输下的业务效果一次”。

**核心原理：**

1. **一致性边界**  
   数据库事务只能保证单服务内的原子性；数据库与 MQ、支付渠道之间不能依赖普通本地事务实现原子提交。系统应接受短暂不一致，保证最终收敛和关键业务不变量：
   - 同一订单只能成功支付一次；
   - 同一库存预占请求只能执行一次；
   - 已支付订单最终必须进入已支付或人工可恢复状态；
   - 库存扣减不能低于 0。

2. **状态机而不是布尔字段**  
   订单状态例如 `CREATED → RESERVED → PAYING → PAID → FULFILLED`，失败路径进入 `CANCELLED` 或 `COMPENSATING`。状态迁移必须校验前置状态，禁止通过重复消息把 `PAID` 回退成 `PAYING`。

3. **幂等键分层**  
   - API：`merchantOrderId` 或业务请求号；
   - 支付：渠道交易号 `channelTxnId`；
   - 库存：`orderId + skuId`；
   - 消费：消息唯一 ID 或业务事件 ID。  
   幂等不是简单“查到就返回”，还要校验请求参数是否一致，避免同一 key 被恶意复用。

**关键实现：**

订单创建和 Outbox 写入放在同一个本地事务中；后台投递器不断扫描 Outbox，发送成功后标记状态，失败则指数退避重试。消费者用唯一索引或状态条件更新实现幂等。

```java
@Transactional
public void createOrder(CreateCmd cmd) {
    Order order = orderRepo.insertIfAbsent(cmd.requestId(), cmd.items());

    outboxRepo.insertIfAbsent(
        "ORDER_CREATED", order.id(),
        Json.encode(new OrderCreated(order.id(), cmd.items()))
    );
}

public void onPaymentCallback(PaymentCallback cb) {
    transactionTemplate.executeWithoutResult(tx -> {
        Payment payment = paymentRepo.lockByChannelTxnId(cb.txnId());

        if (payment == null) {
            throw new IllegalArgumentException("unknown transaction");
        }
        if (payment.isPaid()) return; // 重复回调幂等

        payment.markPaid(cb.amount(), cb.paidAt());
        paymentRepo.save(payment);

        orderRepo.updateStateIf(orderId(payment), "PAYING", "PAID");
        outboxRepo.insertIfAbsent(
            "PAYMENT_SUCCEEDED", orderId(payment), eventOf(payment)
        );
    });
}
```

**工程取舍：**

- **Outbox 而非 2PC**：牺牲极短时间的消息延迟，换取可运维、可扩展和跨中间件兼容性。投递器必须支持批量、租约、重试和死信。
- **Saga 而非强一致锁链**：支付成功后库存扣减失败时，可重试库存；超过阈值进入补偿流程，必要时退款。补偿也必须幂等，不能假设“回滚一定成功”。
- **预占库存而非直接扣减**：下单时使用数据库条件更新或库存服务串行化分片进行预占，并设置过期时间；支付超时释放预占。热点 SKU 可按 SKU 分片或使用 Redis 加速，但最终扣减仍应由可靠存储兜底。
- **回调优先、主动查询兜底**：支付回调丢失时由定时任务查询渠道；查询和回调共用同一状态机与幂等逻辑。
- **一致性窗口要显式化**：不要用长事务或全局锁“掩盖”网络分区；对用户展示“支付处理中”，并提供可恢复的对账与人工处理入口。

**故障边界：**

- Outbox 记录成功但投递失败：可重试，不丢事件。
- MQ 已投递但消费者宕机：重复消费，依赖幂等。
- 消费者处理成功但 ACK 丢失：再次消费，依赖幂等。
- 支付成功但回调丢失：主动查单和对账任务收敛。
- 回调乱序：只允许合法状态迁移，旧事件直接丢弃或记录。
- 渠道超时但实际扣款成功：不能直接判定失败，进入查单/处理中。
- 数据库主从延迟：关键状态判断读主库，或使用版本号/提交位点避免读到旧状态。
- 长时间无法收敛：进入死信和人工工单，不能无限自动重试造成雪崩。

**监控与排障：**

重点指标包括：Outbox 未发送数量与最大堆积时长、MQ 消费延迟、重试/死信数量、订单各状态停留时长、支付回调重复率、主动查单量、库存预占超时量、补偿成功率、对账差异数，以及按 `orderId/requestId/channelTxnId` 串联的全链路日志。

排查顺序：先确认订单状态和版本，再查支付渠道真实状态；随后查 Outbox 是否存在、投递次数和 MQ Trace，最后查库存预占/扣减记录及补偿记录。禁止只看单个服务日志就判定支付失败。

**常见追问：**

1. **能否做到 Exactly-once？**  
   传输层通常做不到；只能通过幂等、状态机和唯一约束实现业务效果一次。

2. **Redis 分布式锁能否解决？**  
   不能替代事务和幂等；锁失效、超时、网络分区都可能造成误判，库存最终一致性仍需数据库约束。

3. **消息顺序如何保证？**  
   按订单 ID 分区只能保证同分区顺序，不能解决重复和跨主题乱序；消费者仍须按版本号和状态机校验。

4. **何时使用 TCC？**  
   对资源预留、确认、取消语义清晰且参与方可改造的场景；实现复杂、侵入性高，不应作为通用方案。

**AI 应用层 GitHub 项目推荐：**  
[crewAI](https://github.com/crewAIInc/crewAI) —— Framework for orchestrating role-playing, autonomous AI agents. By fostering collaborative intelligence, CrewAI empowers agents to work together seamlessly, tackling complex tasks.  
语言：Python｜Stars：62,086｜最近更新：2026-12-20
