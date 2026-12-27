---
title: "技术深潜｜2026年12月28日"
date: "2026-12-28"
description: "围绕Java 并发编程的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Java 并发编程", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-28】
【今日方向】：Java 并发编程

一句话结论：生产级并发下，正确性必须由数据库原子条件更新与幂等约束兜底，Java 锁和线程池只负责削峰、限流与减少冲突，不能单独承担库存一致性。

### 场景+问题

某电商大促中，`POST /orders` 接口同时承受数万 QPS。一个商品库存只有 100 件，用户可能因网络重试、客户端重复点击或网关重放而提交相同订单。

约束：

- 服务有多个 Java 实例，不能依赖单机锁保证全局一致；
- 接口 P99 要求小于 300 ms；
- 不能无限创建线程，也不能把任务全部丢入 `ForkJoinPool.commonPool()`；
- 同一 `requestId` 必须最多创建一个订单；
- 库存不能超卖，支付超时后订单需要释放库存；
- 下游库存服务偶发 2 秒延迟或超时。

故障现象：

1. 高峰期出现少量超卖，数据库库存变成负数；
2. 重试后同一个用户收到两个订单号；
3. Tomcat 工作线程持续堆积，接口从 200 ms 恶化到 5 秒；
4. CPU 不高，但线程 dump 中大量线程处于 `WAITING` 或等待数据库连接。

**面试题：**  
请设计这个下单链路的并发控制方案，并说明 Java 锁、线程池、幂等、数据库事务、超时和库存回补分别如何配合；如果线上已经出现上述故障，你如何定位？

### 原理+关键实现

核心分层：

1. **幂等**：`requestId` 建唯一索引，状态使用 `INIT/PROCESSING/SUCCESS/FAILED/EXPIRED`，重复请求返回已有结果或查询处理中状态。
2. **库存正确性**：必须使用数据库原子条件更新，不能先 `select stock` 再 `update`；多实例下 `synchronized`、`ReentrantLock` 只能降低本机竞争。
3. **削峰隔离**：使用有界线程池和拒绝策略，避免请求线程无限等待；下游调用必须设置连接、读、整体超时。
4. **事务边界**：幂等记录、订单创建、库存扣减放在同一事务中；支付调用不能放在数据库事务内。
5. **状态补偿**：支付超时由延迟任务或可靠消息驱动释放库存，补偿操作也必须幂等。

```java
private final ExecutorService executor = new ThreadPoolExecutor(
        32, 64, 30, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(2000),
        new ThreadPoolExecutor.CallerRunsPolicy());

@Transactional
public OrderResult createOrder(String requestId, long skuId, long userId) {
    IdempotentRecord old = idemRepo.findByRequestId(requestId);
    if (old != null) return old.toResultOrProcessing();

    // request_id 唯一索引，插入冲突时重新查询并返回已有结果
    idemRepo.insertProcessing(requestId, userId);

    int affected = jdbc.update("""
        update sku_stock
           set available = available - 1,
               version = version + 1
         where sku_id = ? and available > 0
        """, skuId);

    if (affected != 1) {
        idemRepo.markFailed(requestId, "SOLD_OUT");
        throw new SoldOutException();
    }

    Order order = orderRepo.insert(requestId, userId, skuId, "UNPAID");
    idemRepo.markSuccess(requestId, order.id());
    return OrderResult.success(order.id());
}

public CompletableFuture<OrderResult> submit(...) {
    return CompletableFuture.supplyAsync(
        () -> createOrder(requestId, skuId, userId), executor);
}
```

`CallerRunsPolicy` 不是万能方案：它会让提交线程执行任务，适合有限度反压；若接口线程也不能被拖慢，应改为快速失败并返回“系统繁忙”，同时配合限流。

### 工程取舍+故障边界

- **本地分段锁**：可按 `skuId` 做 `Striped<Lock>`，降低热点 SKU 对数据库的并发冲击；但实例间不互斥，不能作为最终正确性依据。
- **数据库扣库存**：简单可靠，但热点 SKU 可能产生行锁竞争；可预扣到 Redis/内存，却必须设计可靠落库、重启恢复和对账，复杂度更高。
- **悲观锁 `select for update`**：一致性直观，但吞吐和锁等待更差；通常优先采用条件更新。
- **异步下单**：能削峰，但调用方必须接受“已受理”而非立即成功，并提供查询接口；不能用异步掩盖下游超时。
- **消息最终一致**：订单、库存、支付跨服务时，使用事务消息或本地消息表；消费端按业务键幂等，不能只依赖消息“不重复”。
- **释放库存**：只有订单状态从 `UNPAID` 原子转为 `CLOSED` 后才能释放，避免支付成功与关单并发导致库存重复增加。

### 监控排障

先按时间线核对：

1. 数据库：库存更新 SQL 影响行数、锁等待、慢 SQL、连接池 active/pending；
2. JVM：线程池 active、queue size、completed、reject count，线程 dump 中锁等待和调用栈；
3. 接口：QPS、P50/P99、超时率、重试率、HTTP 429/503；
4. 幂等：同一 `requestId` 的状态流转，唯一键冲突数，重复订单数；
5. 下游：连接超时、读超时、重试次数；禁止无界重试；
6. 数据核对：可售库存、订单数、支付成功数、释放记录，按 `skuId` 和业务流水对账。

常见追问：

- **为什么 `synchronized` 不能解决？** 多实例不共享锁，且无法覆盖数据库、消息和支付边界。
- **为什么 CPU 不高却超时？** 线程可能阻塞在连接池、数据库锁、网络 I/O 或有界队列。
- **如何避免 `CompletableFuture` 泄漏？** 使用专用有界执行器、超时编排和取消/降级；不要依赖 common pool。
- **数据库扣减成功但订单插入失败怎么办？** 同一事务回滚；若跨库，则用消息、补偿和对账保证最终一致。

### AI 应用层 GitHub 项目

**open-webui/open-webui**  
用户友好的 AI 界面，支持 Ollama、OpenAI API 等。  
GitHub：https://github.com/open-webui/open-webui  
语言：Svelte；Stars：162258。
