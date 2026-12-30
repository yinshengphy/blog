---
title: "技术深潜｜2026年12月31日"
date: "2026-12-31"
description: "围绕Redis 与高性能缓存的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Redis 与高性能缓存", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-31】
【今日方向】：Redis 与高性能缓存

### 场景 + 结论

**面试题：**  
你负责一个商品详情服务：平峰 QPS 8 万、促销峰值 35 万，单个商品详情约 20 KB，Redis Cluster 12 主 12 从，后端 MySQL 只能稳定承受 2 万 QPS。商品价格和库存变更要求 5 秒内尽量可见，热点商品访问集中度高。某次大促中，监控发现 Redis 命中率从 97% 降到 62%，MySQL QPS 瞬间升至 15 万，P99 从 80 ms 升到 4 s；同时一个热门商品的 Redis Key 频繁发生过期和重建。你如何设计缓存，并定位和治理这次故障？

**一句话结论：**  
高性能缓存不能只依赖“Redis 加 TTL”，必须组合热点保护、逻辑过期/互斥重建、防穿透、过期错峰、降级兜底和可观测性，才能把故障流量限制在可控范围内。

### 核心原理

1. **缓存击穿**：单个热点 Key 失效，大量请求同时回源；重点是同一 Key 只允许一个线程重建。
2. **缓存雪崩**：大量 Key 同时过期、Redis 故障或网络抖动；重点是 TTL 随机化、分批刷新和多级降级。
3. **缓存穿透**：请求大量不存在的 ID；重点是参数校验、Bloom Filter、空值缓存。
4. **热点 Key**：即使未失效，也可能被单节点或单分片打满；重点是本地短缓存、热点副本或读扩散。
5. **一致性**：商品详情通常采用“数据库为最终事实、缓存为加速层”；更新时先写库，再删除缓存，并通过订阅/重试补偿。

### 关键实现

缓存 Value 建议包含业务数据、逻辑过期时间和版本号；物理 TTL 设置得更长，避免热点 Key 在高峰期突然消失。

```java
public Product getProduct(long id) {
    if (!bloomFilter.mightContain(id)) {
        return null;
    }

    String key = "product:" + id;
    ProductCache value = redis.get(key, ProductCache.class);

    if (value == null) {
        return rebuildWithLock(id, key); // 首次加载或异常兜底
    }

    if (value.logicalExpireAt() > System.currentTimeMillis()) {
        return value.product();
    }

    // 逻辑过期：允许旧值快速返回，仅一个线程异步刷新
    if (redis.trySetNx("lock:rebuild:" + id, "1", 3, TimeUnit.SECONDS)) {
        executor.execute(() -> {
            try {
                Product fresh = loadFromDb(id);
                long jitter = ThreadLocalRandom.current().nextLong(30, 120);
                redis.set(key, new ProductCache(
                    fresh, System.currentTimeMillis() + 60_000),
                    300 + jitter, TimeUnit.SECONDS);
            } finally {
                redis.delete("lock:rebuild:" + id);
            }
        });
    }
    return value.product(); // 允许短时间返回旧值
}
```

更新流程：事务内写 MySQL；提交成功后删除缓存；删除失败进入可靠消息或重试队列。对强一致字段，不应直接依赖旧缓存，应采用版本校验或短暂读库。

### 工程取舍与故障边界

- **互斥锁重建**：数据相对新，但锁等待、超时和重建失败会放大延迟；必须设置锁 TTL、续期或 fencing token，不能永久持锁。
- **逻辑过期**：吞吐和可用性更好，但允许返回旧数据，适用于商品描述、推荐结果；不适用于扣库存、支付状态。
- **空值缓存**：防止不存在 ID 穿透，TTL 应较短，避免新数据写入后长期读到空值。
- **Bloom Filter**：节省内存但存在误判，不能把它当作最终数据判断；新增商品后要同步更新。
- **本地缓存**：可用 Caffeine 作为 1～5 秒 L1，显著降低 Redis 压力；必须限制容量，并处理发布失效或版本号，否则会扩大脏数据窗口。
- **热点 Key 拆分**：可将一个逻辑 Key 拆成多个带后缀的 Key，再随机读取；但会增加内存、更新复杂度和一致性成本。
- **Redis Cluster**：检查热点是否集中到单个 slot，避免把所有热点都设计成相同 hash tag；大 Value 应压缩或拆分，防止网络和单线程执行抖动。
- **Redis 故障边界**：连接池耗尽、超时、主从切换、慢命令和内存淘汰都必须有超时、熔断、限流和降级。缓存不可用时，不能无限并发回源 MySQL，应返回旧值、默认值或排队失败。

### 监控与排障路径

1. 先看 Redis：命中率、QPS、各分片 CPU、内存、evicted_keys、expired_keys、blocked_clients、连接池等待、主从延迟、命令延迟分位数。
2. 再按 Key 维度看：热点 TopN、TTL 分布、单 Key 访问量、重建次数、锁等待、空值命中率。
3. 检查是否存在同一时间大量过期：对 TTL 做直方图，确认是否发布时批量写入了相同 TTL。
4. 检查回源：MySQL QPS、连接池、慢查询、按商品 ID 聚合的回源量，确认是击穿、穿透还是 Redis 故障。
5. 临时止血：暂停非核心刷新任务，给热点 Key 预热，启用旧值降级和单 Key 限流；不要直接把 Redis TTL 全部改长而掩盖一致性问题。
6. 复盘：补充 TTL 抖动、预热、可靠删除、热点识别、容量压测和故障演练。

### 常见追问

- **为什么不简单把 TTL 设得很长？**  
  会扩大脏数据窗口，也无法解决 Redis 故障、热点集中和首次加载并发。
- **删除缓存为什么通常在写库之后？**  
  先删再写可能被并发读请求把旧值重新写回；写库成功后删除，配合重试和版本控制更稳妥。
- **锁失效后旧线程仍在写怎么办？**  
  使用 fencing token 或版本号，只有持有最新令牌的重建任务才能写入缓存。
- **如何证明这次是缓存击穿？**  
  观察单 Key 访问量、过期时间、重建并发、锁竞争和回源 ID 是否高度集中，而不是只看总体命中率。

### AI 应用层 GitHub 项目推荐

**Aider**：AI 结对编程工具，可在终端中协助修改代码。  
GitHub：https://github.com/Aider-AI/aider  
语言：Python；Stars：50,655。
