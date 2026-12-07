---
title: "技术深潜｜2026年12月07日"
date: "2026-12-07"
description: "围绕Redis 与高性能缓存的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Redis 与高性能缓存", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-07】  
【今日方向】：Redis 与高性能缓存

题目：订单中心高并发状态变更下，Redis 缓存与 MySQL 读写分离集群出现脏缓存。

真实场景：
- 订单状态机：待支付 → 已支付 → 已取消/待发货。
- 读 QPS 5 万，写 QPS 约 800；Redis Cluster 缓存订单状态，MySQL 一主三从读写分离。
- 约束：允许 300ms~1s 最终一致，但不允许长时间脏读；用户端频繁刷新订单状态；支付回调可能并发触发状态变更。

故障现象：
- 用户支付成功后，页面持续显示“待支付”超过 10 秒；
- 已取消订单在列表页仍显示“待支付”；
- 偶发支付回调重复尝试，状态被并发更新；
- Redis 没有报错，缓存命中率正常，但数据就是不对。

一句话结论：  
该问题本质不是 Redis 不可用，而是“更新数据库后删除缓存”的 Cache Aside 链路在并发、删除失败、主从延迟下被旧值回填；必须用“删除重试 + 版本控制/延迟双删 + binlog 订阅兜底”的组合方案，而不是只调换缓存删除顺序。

【原理 + 关键实现 + 工程取舍】

核心原理：
- Cache Aside 读：读 Redis → 未命中则查从库 → 回填 Redis。
- Cache Aside 写：先更新主库 → 删除缓存。
- 三个关键坑：
  1. 删除失败：缓存永远是旧值。
  2. 先删缓存再更新 DB：并发读会回填旧值，导致脏数据。
  3. 主从延迟：更新主库后删缓存，读 miss 查从库读到旧值并回填。

关键实现：
```java
// 写：乐观锁更新 DB 后删缓存，并提交延迟双删
public void updateOrderStatus(long orderId, int from, int to, long version) {
    int rows = orderDao.updateStatusIfVersion(orderId, from, to, version);
    if (rows == 0) throw new IllegalStateException("version conflict");
    cache.del("order:status:" + orderId);
    delayDeleteQueue.submit(orderId, 200, TimeUnit.MILLISECONDS);
}

// 读：回填时带版本号，防止旧值覆盖新值
public OrderStatus getOrderStatus(long orderId) {
    String key = "order:status:" + orderId;
    OrderStatus s = cache.get(key);
    if (s != null) return s;
    OrderStatus cur = orderDao.getStatus(orderId);
    if (cur != null) {
        cache.setIfVersionHigher(key, cur, 30, TimeUnit.SECONDS, cur.getVersion());
    }
    return cur;
}
```
说明：`setIfVersionHigher` 可用 Lua 脚本实现“版本号高于当前缓存版本才写入”，避免旧读请求回填新数据。

工程取舍：
- 删除失败：同步删除 + 3 次异步重试 + 告警 + 人工对账；核心链路可接入 Canal/Debezium 订阅 binlog 兜底删除。
- 延迟双删时间：一般取“MySQL 主从复制 P95 延迟 + 业务容忍”，通常 200~500ms；太长脏窗口大，太短覆盖不住旧读。
- 引入 binlog 订阅会增加组件复杂度，但能解决“删除失败”和“主从旧读”导致的长期不一致。
- 如果业务完全不允许脏读，应读主库或强制版本校验；如果允许短暂脏读，可接受最终一致。
- 热点 key 可配合本地缓存 + Redis Pub/Sub 失效，避免删除后瞬间回源打挂 DB。

【故障边界 + 监控排障 + 常见追问 + GitHub 项目】

故障边界：
- Redis 节点宕机或 Cluster failover 时，缓存 miss 骤增，可能击穿 DB；
- 删除重试队列积压、binlog 消费延迟会拉长脏缓存窗口；
- MySQL 主从延迟超过延迟双删时间，旧值可能被回填；
- 大 key 或慢查询会让删除动作阻塞 Redis 单线程；
- 版本号缺失时，旧请求可能覆盖新状态。

监控排障：
- 指标：缓存命中率、单 key QPS、慢查询、删除失败率、延迟双删成功率、binlog 消费 offset 延迟、MySQL 主从延迟、缓存与 DB 对账不一致量。
- 排障路径：出现脏数据 → 先看“删除失败/重试队列”是否积压 → 看 binlog 订阅延迟和消费位点 → 看应用日志是否有异常吞掉删除 → 看 Redis slowlog 和热点 key → 抽样对账。
- 临时止血：手动删除对应 key，必要时降级读主库；根因修复：补版本号、删除失败重试、调整延迟双删时间或开启 binlog 兜底。

常见追问：
1. 为什么是“先更新 DB 再删缓存”，而不是“先删缓存再更新 DB”？  
2. 延迟双删的 200ms 怎么定？有没有办法不等固定时间？  
3. 删除 Redis 失败后，如何保证最终一致？  
4. binlog 消费删除缓存也有延迟，怎么办？  
5. 一主三从，从库读到旧值回填，如何避免？  
6. Redis Cluster 下单个热点 key 怎么分散？  
7. 缓存与 DB 对账怎么做？全量扫和增量扫分别怎么设计？

AI 应用层 GitHub 项目推荐：  
- Aider-AI/aider：aider is AI pair programming in your terminal  
- 语言：Python  
- Stars：50,381  
- 更新时间：2026-12-06  
- 链接：https://github.com/Aider-AI/aider
