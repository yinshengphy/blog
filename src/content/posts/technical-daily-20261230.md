---
title: "技术深潜｜2026年12月30日"
date: "2026-12-30"
description: "围绕MySQL 与关系型数据库的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["MySQL 与关系型数据库", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-30】
【今日方向】：MySQL 与关系型数据库

### 场景与面试题

某电商平台使用 MySQL 8.0 + InnoDB，秒杀活动中单个热门 SKU 的库存为 10 万，峰值下单请求 1 万 TPS。约束如下：

- 不能超卖；同一用户同一活动只能成功下单一次；
- 下单接口 P99 小于 100ms；
- 订单、库存扣减必须具备事务一致性；
- 线上采用一主两从，普通查询走只读副本；
- 应用部署后出现：数据库 CPU 80%～90%、`行锁等待` 激增、死锁数量上升，部分用户收到“下单成功”后刷新页面却看不到订单，库存偶发少扣或重复扣减。

请你设计事务与表结构，并说明如何定位和修复上述问题；同时解释在高并发、主从延迟、死锁重试和故障恢复之间如何取舍。

### 一句话结论

核心方案是：用唯一约束保证幂等、用 InnoDB 原子条件更新保证不超卖、固定事务加锁顺序并对死锁安全重试，写后读强制走主库，同时通过锁等待、慢 SQL、复制延迟和业务对账建立闭环。

---

### 核心原理、实现与工程取舍

1. **不要先查库存再扣减**

“查询库存—判断—更新”存在并发竞态；应让数据库在一条 `UPDATE` 中完成条件判断和扣减。库存行会被 InnoDB 排他锁保护，受影响行数为 0 即表示库存不足。

2. **唯一约束承担幂等职责**

`(activity_id, user_id)` 必须建立唯一索引，不能只依赖应用层幂等缓存。重复请求即使跨进程、跨机房，也会被数据库约束拦截。

```sql
CREATE TABLE inventory (
  sku_id BIGINT PRIMARY KEY,
  stock INT NOT NULL,
  version BIGINT NOT NULL DEFAULT 0
) ENGINE=InnoDB;

CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  activity_id BIGINT NOT NULL,
  user_id BIGINT NOT NULL,
  sku_id BIGINT NOT NULL,
  status TINYINT NOT NULL,
  created_at DATETIME(6) NOT NULL,
  UNIQUE KEY uk_activity_user (activity_id, user_id),
  KEY idx_user_created (user_id, created_at)
) ENGINE=InnoDB;
```

关键事务顺序应保持一致：先写订单幂等记录，再扣库存；库存不足则整体回滚。

```sql
START TRANSACTION;

INSERT INTO orders
  (id, activity_id, user_id, sku_id, status, created_at)
VALUES (?, ?, ?, ?, 1, NOW(6));

-- 唯一键冲突：查询已有订单并安全返回，不再扣库存
UPDATE inventory
SET stock = stock - 1, version = version + 1
WHERE sku_id = ? AND stock > 0;

-- 应用检查 affected_rows：
-- 1：提交；0：库存不足，ROLLBACK
COMMIT;
```

应用必须捕获 `Deadlock found`、`Lock wait timeout`，以新的事务重试，且请求必须携带幂等键；不能在原事务连接上盲目继续执行。

3. **隔离级别与热点取舍**

库存扣减不需要先读取范围，使用 `READ COMMITTED` 可减少不必要的 gap lock；但不能把降低隔离级别当作一致性方案，唯一索引和原子更新才是关键。

单行库存是天然热点，所有请求最终会串行争抢该行。若单 SKU TPS 继续上升，可把库存拆成多个库存桶，每次随机/按哈希扣减，再由事务或异步汇总处理；代价是查询复杂、回滚与对账更难。库存正确性优先时，不应仅为吞吐牺牲数据库约束。

---

### 故障边界、监控排障与常见追问

**排查顺序：**

1. 先看 `performance_schema.data_locks`、`data_lock_waits`、`SHOW ENGINE INNODB STATUS`，确认是否存在长事务、锁顺序不一致或热点库存行；
2. 查看慢 SQL、执行计划和索引命中情况，重点排查无索引更新、隐式类型转换、超大事务；
3. 检查死锁日志，比较事务 A/B 的加锁顺序；统一为“订单幂等写入 → 库存扣减”，并缩短事务；
4. 监控主从复制延迟、IO/SQL 线程状态和 GTID。下单成功后的订单详情、库存结果必须走主库；若必须读副本，可使用 GTID 等待到目标位点，否则会出现“成功但查不到”；
5. 对账订单数、库存流水和库存汇总。发现“库存少扣/重复扣”时，优先核查事务提交日志、重试是否复用了旧事务、是否存在绕过唯一约束的补偿脚本，而不是直接手工改库存。

**故障边界：**

- `innodb_lock_wait_timeout` 只能限制等待时间，不能解决死锁根因；
- 死锁重试通常是安全的，但网络超时后不能直接判定事务已回滚，必须依赖幂等查询确认结果；
- 主库提交成功但响应丢失时，客户端应查询幂等键，而不是无脑新建订单；
- 复制延迟期间不能把从库当作强一致读库；
- 数据库事务只能保证订单与库存表的一致性，消息通知、支付和缓存需要可靠消息、状态机或补偿机制。

**监控指标：**

锁等待时长、死锁次数、事务持续时间、提交/回滚率、慢 SQL、热点行更新耗时、主从延迟、订单成功率、库存扣减失败率，以及“订单状态与库存流水”对账差异。

**常见追问：**

- 为什么不用 `SELECT ... FOR UPDATE`？  
  可以用，但会多一次读取和锁竞争；若只需扣减，条件 `UPDATE` 更直接。
- 为什么不能只靠 Redis 扣库存？  
  Redis 可削峰，但最终订单与库存仍需可靠落库和对账，不能替代数据库约束。
- 如何做在线扩容或分库？  
  先按活动/商品拆分热点，保证同一库存聚合键落在同一分片，再设计全局幂等键和跨库对账，避免直接引入分布式事务。

### AI 应用层 GitHub 项目推荐

**OpenHands/OpenHands**：AI-Driven Development  
- GitHub：https://github.com/OpenHands/OpenHands  
- 语言：TypeScript  
- Stars：96,669  
- 最近更新：2026-12-29T22:59:40Z
