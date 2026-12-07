---
title: "技术深潜｜2026年12月08日"
date: "2026-12-08"
description: "围绕消息队列与异步架构的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["消息队列与异步架构", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-08】
【今日方向】：消息队列与异步架构

【面试题｜生产场景】
某电商大促订单链路，原先支付回调同步完成四件事：订单落库、扣库存、核销优惠券、发送发货通知。峰值 800 TPS 时，数据库连接池 200 被打满，RT 从 60ms 涨到 3.8s，错误率 6%。现引入 RocketMQ 4.9 改为异步：支付服务发“支付成功”消息，订单服务消费创建订单，库存服务消费扣减，通知服务消费发短信。

约束：支付回调可能先于订单创建到达；消息会重复；RocketMQ 重试 16 次后进死信；通知不能重复；库存不能出现负数。

已观察到故障：
1. 消费 TPS 只有 200，Topic 积压 300 万，大量消息进死信；
2. 支付回调偶发查无订单；
3. 用户重复收到发货通知；
4. 某 SKU 库存扣成 -2。

问题：请设计可靠异步架构，覆盖可靠投递、消费幂等、状态机、库存扣减、失败边界、监控排障。

【一句话结论】
把支付后的“强一致”改造成“最终一致”，前提必须是：生产端用事务消息/本地消息表保证不丢，消费端用唯一事件键+状态机保证幂等，库存用条件更新防负数；否则异步化只会把并发故障拖成积压和资损。

【核心原理】
1. 可靠投递：生产端先发半消息，执行本地业务后才 commit；Broker 长时间未收到 commit/rollback 会回查。支付服务本地事务落支付流水，再提交消息给订单、库存、通知链路。
2. 消费幂等：以 msg key 作为业务事件 ID，即 orderId + eventType，落到幂等表并建唯一索引。重复消费遇到 DuplicateKeyException 后判断状态，DONE 直接跳过，FAILED/超时 PROCESSING 可重试。
3. 状态机：订单状态只允许合法流转：WAIT_PAY -> PAID -> ORDER_CREATED -> STOCK_DEDUCTED -> NOTIFIED，消费时用条件更新，不允许跳状态。
4. 库存扣减：绝不能“先查再写”，必须条件更新，用 affected rows 判断扣减是否成功。库存不足属于不可重试业务错误，不应机械重试 16 次。
5. 支付回调先到：写入 pending_payment_callback 表，订单创建后由定时任务按 orderId 补偿，或订单服务主动拉取。不要用全局顺序消息替代，热点 SKU/订单会严重牺牲吞吐。

【关键实现】

```java
// 1. RocketMQ 事务消息
transactionMQProducer.setTransactionListener(new TransactionListener() {
    @Override
    public LocalTransactionState executeLocalTransaction(Message msg, Object arg) {
        try {
            payService.persistPaymentAndCallback((PayCallback) arg); // 本地事务
            return LocalTransactionState.COMMIT_MESSAGE;
        } catch (Exception e) {
            return LocalTransactionState.ROLLBACK_MESSAGE;
        }
    }
    @Override
    public LocalTransactionState checkLocalTransaction(MessageExt msg) {
        return payService.existPayment(msg.getKeys()) ?
            LocalTransactionState.COMMIT_MESSAGE : LocalTransactionState.ROLLBACK_MESSAGE;
    }
});

// 2. 消费幂等 + 状态机
public void onMessage(MessageExt msg) {
    String eventId = msg.getKeys(); // orderId:eventType
    try {
        idempotencyDao.insert(eventId, msg.getMsgId(), "PROCESSING");
    } catch (DuplicateKeyException e) {
        Idem row = idempotencyDao.get(eventId);
        if ("DONE".equals(row.getStatus())) return; // 重复消息
        // 若是 FAILED 或超时 PROCESSING，继续重试
    }
    try {
        Order order = orderDao.selectForUpdate(msg.getOrderId());
        if (order == null) {
            pendingDao.saveCallback(...); // 回调先到，等订单创建后补偿
            idempotencyDao.markDone(eventId);
            return;
        }
        orderStateMachine.tryFire(order, OrderEvent.PAY_SUCCESS);
        idempotencyDao.markDone(eventId);
    } catch (Exception e) {
        idempotencyDao.markFailed(eventId, e.getClass().getSimpleName());
        throw e;
    }
}

// 3. 库存条件扣减，防负数
int rows = stockMapper.deduct(skuId, qty);
if (rows == 0) {
    failureDao.save(eventId, "INSUFFICIENT_STOCK"); // 不可重试，终态+告警
    return;
}
// stockMapper.deduct 对应 SQL：
// UPDATE stock SET available = available - #{qty}
// WHERE sku_id = #{skuId} AND available >= #{qty}
```

【工程取舍】
- 一致性：异步化牺牲实时强一致换吞吐，必须接受“订单未建但支付已到”的短中间态。
- 投递方式：RocketMQ 事务消息适合主链路，但回查必须落到本地业务表；本地消息表更通用，便于对账，代价是增加定时任务。
- 顺序 vs 幂等：优先幂等状态机，不依赖全局顺序；顺序消息只用于小流量强因果场景，热点会打垮单队列吞吐。
- 去重存储：DB 唯一索引稳定可靠；Redis SetNX 性能好但过期/持久化有风险，只适合低价值通知。
- 通知不重复：发送前必须用 event_id 唯一占位，发送成功后置为终态，不能只靠 MQ 的“至少一次”。

【故障边界】
- 消息丢失：半消息未 commit 不投递；金融级可配置 SYNC_FLUSH 加多副本，不能单靠异步刷盘。
- 重复消费：幂等表唯一索引兜底，DuplicateKeyException 直接跳过或按状态继续。
- 支付回调先到：pending 补偿表 + 定时扫描 + 订单创建后回声查询，不要直接失败。
- 库存负数：条件更新是最后防线，禁止先查后扣；热点 SKU 可在消费端按 SKU 串行化，降低冲突。
- 消费失败边界：区分可重试错误和不可重试错误。超时、死锁、网络抖动可重试；库存不足、状态非法、参数错误必须直接落失败终态表并告警，否则 16 次重试会耗尽消费能力，导致死信和积压雪崩。
- 死信边界：进死信只代表需要人工介入，不代表业务失败；处理死信要保留 traceId 和业务单号，提供重放接口，不能简单重新发送。

【监控排障】
核心指标：生产 TPS/RT、消费 TPS/RT、各 Queue lag、重试次数、死信量、幂等冲突次数、pending 补偿量、库存负数计数、DB 连接池使用率、慢 SQL。
排障路径：
1. 先看 Topic/Queue 积压，比较生产 TPS 与消费 TPS，判断是突发流量还是消费变慢。
2. 看消费 RT 和错误分布：RT 升高要追 DB 慢 SQL、锁等待或外部短信接口；重试占比高要查是否大量不可重试错误被反复重试。
3. 看死信内容按错误类型聚合：DuplicateKey 多为重复，BizException 多为规则失败，TimeoutException 可能依赖过载。
4. 定位单条消息：用 msgId/traceId 关联订单号、事件 ID、幂等表、失败表，确认它处于状态机哪一步。
5. 确认消费者实例数和 Queue 数：RocketMQ 消费者实例超过队列数时不会分配更多队列，扩容前先扩 Queue 或增加消费批量。
不要先纠结部署平台，重点是消费组、JVM 线程池、连接池和 DB 热点。

【常见追问】
1. 为什么不用顺序消息保证订单先创建？ 顺序消息受热点影响，单队列吞吐容易打满；用幂等状态机和补偿更可控。
2. 支付回调先到如何处理？ 写 pending_callback，订单创建后主动拉取或定时补偿，并设置最晚补偿时间和告警。
3. 重复通知怎么根治？ 以 event_id 建唯一索引，发送前占位，发送成功后置终态；重试先查幂等状态。
4. 积压 300 万如何消掉？ 降级非核心通知，扩消费者到队列数上限，增加批量消费与并发；新建临时消费组把旧消息批量转储到新 Topic，峰后对账。
5. 事务消息和本地消息表怎么选？ 主链路用 RocketMQ 事务消息，跨云/多环境/强审计场景用本地消息表更稳。

【GitHub 项目推荐】
Mintplex-Labs/anything-llm｜JavaScript｜68987 stars｜2026-12-07 更新
地址：https://github.com/Mintplex-Labs/anything-llm
描述：Stop renting your intelligence. Own it with AnythingLLM. Everything you need for a powerful local-first agent experience
