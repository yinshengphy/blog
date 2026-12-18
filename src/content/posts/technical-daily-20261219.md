---
title: "技术深潜｜2026年12月19日"
date: "2026-12-19"
description: "围绕Redis 与高性能缓存的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Redis 与高性能缓存", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-19】
【今日方向】：Redis 与高性能缓存

**面试题：**  
某电商商品详情服务，日常 QPS 8 万，促销时单个爆款 SKU 的 QPS 突增到 20 万；Redis Cluster 共 6 主 6 从，缓存命中率平时 98%，P99 延迟要求低于 80 ms。商品详情允许最多 30 秒的最终一致性，但价格和库存必须尽量实时。某次发布后出现：单个 SKU 的 Redis 节点 CPU 飙升、连接池耗尽、数据库读 QPS 从 2 万升到 15 万，随后大量请求超时；监控还发现该 SKU 的缓存 TTL 同时在同一秒过期。

请你设计缓存方案，并解释如何处理缓存击穿、热 Key、缓存雪崩、缓存穿透，以及如何保证价格/库存等字段的正确性。

**一句话结论：**  
采用“分层缓存 + 热点 Key 保护 + TTL 随机化 + 空值/Bloom 防穿透 + 逻辑过期异步刷新”，并将强一致字段与普通详情拆分，避免把 Redis 当作唯一可靠数据源。

**核心原理：**

1. **缓存击穿**：单个热点 Key 失效后，大量请求同时回源。不能只依赖 Redis 分布式锁，否则锁竞争和排队会形成新的延迟尖峰；应优先使用逻辑过期，后台单飞刷新，读请求继续返回旧值。
2. **缓存雪崩**：大量 Key 同时过期，通常由统一 TTL、批量预热或 Redis 故障引起。TTL 增加随机抖动，并设置多级降级。
3. **缓存穿透**：请求不存在的 ID 持续打到数据库。使用 Bloom Filter 做快速拦截，并缓存短 TTL 空值；空值缓存必须防止攻击者利用超长随机 ID 撑爆内存。
4. **热 Key**：即使命中率高，单 Key 仍可能把请求集中到一个 Redis 分片。通过本地 Caffeine、热点 Key 多副本/只读副本、请求合并和限流削峰。
5. **一致性**：商品描述、图片等允许最终一致；价格、库存等不能仅依赖缓存，应由数据库或库存服务提供权威结果，缓存只用于加速读取。

**关键实现：**

```java
public Detail get(String sku) {
    DetailWrapper w = localCache.getIfPresent(sku);
    if (w == null) {
        w = redis.get("detail:" + sku);
        if (w != null) localCache.put(sku, w);
    }

    if (w != null && !w.expired()) {
        return w.value();
    }

    // 逻辑过期：只允许一个线程异步刷新，其他请求返回旧值
    if (w != null && refreshLock.tryLock(sku)) {
        refreshExecutor.execute(() -> {
            try {
                Detail fresh = queryDBOrService(sku);
                redis.set("detail:" + sku,
                    wrap(fresh, 30, randomJitter()), 300);
                localCache.put(sku, wrap(fresh, 30, 0));
            } finally {
                refreshLock.unlock(sku);
            }
        });
        return w.value();
    }

    // 冷 Key 未命中时，短锁保护回源，避免并发击穿
    return loadWithSingleFlight(sku);
}
```

实践中应补充：

- Redis Value 使用 Hash/JSON 时控制字段大小，避免一个详情对象过大；热点详情可拆成基础信息、营销信息、价格库存。
- TTL 采用“业务有效期 + 随机抖动”，并避免所有 Key 在整点批量刷新。
- 空值缓存设置几十秒级 TTL；Bloom Filter 仅作第一道拦截，不能替代数据库校验。
- 更新链路采用“数据库事务成功后发布消息，使缓存失效/异步更新”；对价格、库存使用版本号或 CAS，防止旧消息覆盖新数据。
- Redis Cluster 使用合理的 Key 设计，避免无意间把大量 Key 放入同一 Hash Tag；批量操作尽量按槽位拆分。
- 热点请求先经过本地缓存和 singleflight，再访问 Redis；本地缓存必须限制容量、TTL，并设置失效广播或版本校验。

**工程取舍：**

- 返回逻辑过期旧值能保护可用性，但必须给价格、库存设置禁止兜底的边界。
- 分布式锁适合冷启动和低频 Key，不适合高并发热点 Key 的主路径。
- 多副本会增加内存和更新复杂度，但能分散单热点；应根据 Top Key 监控动态治理。
- 本地缓存降低 Redis 压力，却带来进程间短暂不一致，适合商品描述，不适合强一致余额、库存。
- Redis Sentinel/Cluster 解决高可用和分片，不等于保证缓存数据不丢；数据库仍是最终事实源。

**故障边界与排障：**

1. 先看接口分位延迟、超时率、线程池/连接池等待时间，确认是 Redis 慢、数据库慢，还是应用线程被锁阻塞。
2. Redis 侧检查 `INFO`、慢查询、命中率、evicted_keys、expired_keys、used_memory、connected_clients、instantaneous_ops_per_sec，以及主从延迟和 Cluster slot 分布。
3. 按 Key 维度统计访问 Top N、TTL 分布和单 Key QPS，确认是否为热 Key或同秒过期；不要只看全局平均命中率。
4. 数据库侧查看回源 QPS、慢 SQL、连接池使用率；若缓存失效风暴已发生，应立即限流、熔断非核心详情、延长旧值可用窗口，而不是让所有请求继续回源。
5. 检查发布内容是否改变序列化格式、Key 前缀、TTL 单位或删除逻辑；确认是否存在批量预热、批量删除、主从切换导致的短时抖动。
6. 若出现 Redis 故障：本地缓存保留短时旧值，非核心请求走降级；强一致接口直接快速失败或访问权威服务，不能无限重试。重试必须有次数、退避和全链路超时。

**常见追问：**

- 为什么不用“缓存未命中就加 Redis 分布式锁”？  
  因为热点场景会产生大量等待线程；锁只能保护回源，不能解决单 Key 流量集中，逻辑过期和 singleflight更适合。
- TTL 随机化能否解决热 Key？  
  不能。它主要缓解雪崩；热 Key即使不失效，也可能压垮单分片，需要本地缓存、复制和限流。
- Redis 的 `SETNX` 锁如何避免误删？  
  使用唯一 token，并通过 Lua 脚本校验 token 后删除；设置合理过期时间，但不要把它作为核心热点读路径的唯一方案。
- 删除缓存和更新数据库谁先？  
  常见做法是先提交数据库，再删除缓存，并配合消息重试、延迟双删或版本校验；若要求更强可靠性，应使用事务消息/CDC。
- Bloom Filter 判断不存在后，数据新建怎么办？  
  Bloom Filter 只能追加不能删除，新增数据要同步更新；同时保留数据库兜底，防止过滤器与真实数据短暂不一致。

**AI 应用层 GitHub 项目推荐：**  
[Aider](https://github.com/Aider-AI/aider) —— `aider is AI pair programming in your terminal`；Python，50,521 Stars，最近更新于 2026-12-18。
