---
title: "技术深潜｜2026年12月16日"
date: "2026-12-16"
description: "围绕Java 并发编程的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Java 并发编程", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-16】
【今日方向】：Java 并发编程

### 场景 + 结论

某电商大促的限量优惠券服务，8 个 Java 实例，单个热门券库存仅 1 万，峰值 2 万 QPS。要求：

- 同一用户对同一优惠券最多成功一次；
- 不能超卖；
- 接口 P99 小于 100ms；
- 请求可能因网关超时而重试；
- 库存最终落在 MySQL，不能只依赖 JVM 内存；
- 线上出现过“库存变负、重复领券、线程池队列持续增长、GC 偶发升高”。

**问题：请设计 Java 并发控制方案，并解释为什么只使用 `synchronized`、`AtomicInteger` 或无界线程池都不可靠。**

**一句话结论：正确方案是“数据库原子扣减兜底 + 用户幂等约束 + 有界线程池背压 + JVM 锁仅作局部优化”，而不是试图用单机锁解决分布式一致性。**

### 核心原理

1. **`synchronized` 只保护单 JVM**
   - 8 个实例之间互不共享锁；
   - 即使改成 `ReentrantLock`，也只能降低同一实例内的重复竞争，不能保证全局不超卖。

2. **`AtomicInteger` 只保证内存变量原子性**
   - 进程重启后状态丢失；
   - 多实例各自维护库存会产生数据分叉；
   - “内存扣减成功”与“数据库写入成功”不是一个原子操作。

3. **最终正确性必须由数据库约束保证**
   - 使用条件更新：`stock = stock - 1 WHERE stock > 0`；
   - 使用唯一索引保证 `(user_id, coupon_id)` 只能成功一次；
   - 受影响行数为 0 时，区分“已领取”和“库存不足”。

4. **并发系统必须有背压**
   - 无界队列会把流量转化为堆积对象，最终表现为 GC、延迟和 OOM；
   - 有界队列配合明确拒绝策略，才能让系统快速失败或降级。

---

### 关键实现

数据库约束：

```sql
ALTER TABLE user_coupon
  ADD UNIQUE KEY uk_user_coupon(user_id, coupon_id);

UPDATE coupon
SET stock = stock - 1
WHERE id = ? AND stock > 0;
```

核心流程应具备幂等性。请求带业务幂等号，数据库事务内完成“扣库存 + 写领取记录”：

```java
@Transactional
public Result claim(long userId, long couponId, String requestId) {
    if (claimRecordDao.existsByRequestId(requestId)) {
        return Result.success(); // 重试直接返回原结果
    }

    int updated = couponDao.decrementIfPositive(couponId);
    if (updated == 0) {
        if (userCouponDao.exists(userId, couponId)) {
            return Result.success(); // 重复请求
        }
        return Result.outOfStock();
    }

    try {
        userCouponDao.insert(userId, couponId, requestId);
        claimRecordDao.insert(requestId, userId, couponId);
        return Result.success();
    } catch (DuplicateKeyException e) {
        // 处理并发重复领取；事务回滚库存扣减
        throw new AlreadyClaimedException();
    }
}
```

线程池必须有界，并明确拒绝策略：

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    32, 64,
    60, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(2000),
    new ThreadFactoryBuilder().setNameFormat("coupon-%d").build(),
    new ThreadPoolExecutor.CallerRunsPolicy()
);
```

- `CallerRunsPolicy` 会把压力反馈给调用线程，适合能接受延迟的内部链路；
- 面向用户的接口也可以采用快速失败，返回“系统繁忙”，避免请求线程被拖死；
- 不要在锁内执行远程 RPC、慢 SQL 或无界等待。

### 工程取舍

- **JVM 分段锁**：可按 `couponId` 做固定数量的 `ReentrantLock`，减少同实例热点竞争，但只作为性能优化，不能作为正确性保证。
- **异步队列化**：削峰明显，但需要处理消息重复、消费失败、积压和最终一致性；不能把“消息入队成功”直接当成“领券成功”。
- **Redis 预扣库存**：适合抗高峰，但必须处理宕机恢复、超时回滚、消息丢失和数据库对账；MySQL 仍应作为最终账本。
- **公平锁**：通常吞吐更低，不应默认开启；热点场景优先关注吞吐、等待时间和可恢复性。
- **虚拟线程**：能降低阻塞线程成本，但不能解决数据库连接池、锁竞争和库存一致性瓶颈。

---

### 故障边界、监控与排障

必须明确这些边界：

- **扣库存成功、响应超时**：客户端重试必须靠 `requestId` 或业务唯一键幂等，不能再次扣库存。
- **扣库存后进程崩溃**：事务保证同库操作一起提交或回滚；若库存与领取记录跨系统，则需要可靠消息、补偿和对账。
- **唯一键冲突**：视为重复领取并正确回滚本次事务，不能吞异常后继续返回成功。
- **线程池拒绝**：记录拒绝次数并限流/降级，不能无限重试。
- **锁未释放**：必须使用 `try/finally`；锁等待持续升高时检查慢 SQL、RPC 和异常路径。

监控指标：

- 线程池：active、pool size、queue size、完成数、拒绝数；
- 锁：获取等待时间、持有时间、热点 coupon 分布；
- 数据库：条件更新成功率、锁等待、死锁、连接池活跃数；
- 业务：成功率、重复请求率、库存不足率、库存负数告警、领取记录与库存对账差异；
- JVM：堆使用率、GC 暂停、线程数、阻塞线程；
- 链路：P50/P95/P99、超时率、重试率。

排障顺序：

1. 看线程池是否满、是否发生拒绝或 CallerRuns；
2. 看线程 dump 是否大量 `BLOCKED`、`WAITING`；
3. 用 JFR/火焰图确认锁竞争、分配热点和 GC；
4. 检查慢 SQL、数据库锁等待与死锁；
5. 按 `requestId` 查询完整链路，核对扣库存、领取记录和唯一键冲突；
6. 最后做库存账实对账，确认是重复扣减、补偿失败还是展示缓存延迟。

### 常见追问

- 为什么不能先查库存再扣库存？  
  因为“查”和“扣”之间存在竞态，必须使用条件更新或数据库锁。
- `volatile` 能保证库存安全吗？  
  只能保证可见性，不能保证复合操作原子性，也不能跨 JVM。
- `CompletableFuture` 能解决并发问题吗？  
  它只编排异步任务，不自动提供限流、幂等或一致性。
- 如何验证方案？  
  做并发压测、重复请求、超时重试、进程宕机、数据库死锁和线程池拒绝演练。

### AI 应用层 GitHub 项目推荐

**LobeHub**  
GitHub：https://github.com/lobehub/lobehub  
简介：LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.  
语言：TypeScript；Stars：86,706；最近更新：2026-12-15。
