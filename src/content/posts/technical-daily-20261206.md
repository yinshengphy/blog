---
title: "技术深潜｜2026年12月06日"
date: "2026-12-06"
description: "围绕MySQL 与关系型数据库的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["MySQL 与关系型数据库", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-06】
【今日方向】：MySQL 与关系型数据库

【生产场景】
电商大促订单中心，MySQL 8.0 单主多从；订单库隔离级别 REPEATABLE READ，binlog_format=ROW，innodb_lock_wait_timeout=5，死锁检测开启。核心表：inventory(sku_id, stock)、order_main、order_item、inventory_log。扣库存代码在事务里先 `SELECT ... FOR UPDATE` 锁库存行，再做业务校验、写订单、调风控 RPC、写流水，最后提交。

【故障现象】
高峰期大量报错：`Lock wait timeout exceeded; try restarting transaction`；偶发：`Deadlock found when trying to get lock`。主库 undo 使用率升高，history list length 增长；部分回滚事务耗时数秒；从库延迟 40~60 秒，CPU 与 IO 高。

【一句话结论】
根因不是单一 SQL 慢，而是“热点行当前读锁竞争 + 事务边界过大 + 加锁顺序不一致 + 大事务回滚/复制压力”叠加；优先收缩事务、统一锁定顺序、做热点拆分，并让扣库存尽量变成单条原子 UPDATE。

【核心原理】
1）InnoDB 行级锁：`UPDATE`、`DELETE`、`SELECT ... FOR UPDATE` 是当前读，读取最新已提交版本并加 X 锁；RR 下普通 `SELECT` 是快照读，不加锁。热点行更新会形成等待队列。  
2）超时与死锁：等待超过 innodb_lock_wait_timeout 返回 1205，默认只回滚当前等待的 SQL，而不是整个事务；等待图成环则由死锁检测回滚其中一个事务。  
3）大事务影响：长事务不提交导致 undo 版本链不能 purge，MVCC 长期读旧版本；大批量修改产生大量 ROW binlog event，从库回放大事务无法拆分，造成延迟；回滚要逆向应用 undo，随机 IO 高。  
4）当前读与快照读混用会导致业务判断依据不一致，典型就是“先查后改”。

【关键实现】
```sql
-- 反例：宽事务内锁热点行
START TRANSACTION;
SELECT stock FROM inventory WHERE sku_id=? FOR UPDATE; -- 长时间阻塞
-- 这里做业务校验、外部RPC、写订单等耗时操作
UPDATE inventory SET stock=stock-? WHERE sku_id=?;
INSERT INTO inventory_log (sku_id, qty, created_at) VALUES (?, ?, NOW());
COMMIT;
```

```sql
-- 改进：扣减收敛为单语句，事务边界尽量小
START TRANSACTION;
UPDATE inventory
   SET stock = stock - ?
 WHERE sku_id = ?
   AND stock >= ?; -- 防止超卖
-- affected_rows=1 成功；0 表示库存不足或行不存在
INSERT INTO inventory_log (sku_id, qty, created_at)
VALUES (?, ?, NOW());
COMMIT;
-- 应用层捕获 1205/1213 后指数退避重试，并做幂等控制
```

```sql
-- 热点拆分：单行库存拆成 N 个桶
CREATE TABLE inventory_bucket (
  sku_id    BIGINT NOT NULL,
  bucket_id INT NOT NULL,
  stock     INT NOT NULL,
  PRIMARY KEY (sku_id, bucket_id),
  CHECK (stock >= 0)
) ENGINE=InnoDB;

-- 按订单/用户尾号分桶扣减，分散热点行锁
UPDATE inventory_bucket
   SET stock = stock - ?
 WHERE sku_id = ?
   AND bucket_id = MOD(?, 20)
   AND stock >= ?;
```
注意：热点桶不是消除等待，而是把单行冲突分散为多行；若总库存校验必须精确，需要配合聚合查询与对账。

【工程取舍】
- 事务越小越好：把 RPC、消息、文件日志移出事务；若必须保留订单主链路，可先落单再异步扣库存，接受最终一致或预扣方案。  
- 高冲突下乐观锁的 version 重试容易放大压力，热点桶更实用；但会带来总库存聚合、分桶不均、扣减路由和对账复杂度。  
- READ COMMITTED 可减少间隙锁与部分死锁，但会改变可重复读语义；ROW binlog 下 RC 可用，需要按业务评估。  
- 死锁不可能完全消除，应用必须做有限重试；重试前要显式回滚，避免半提交状态写库。  
- Redis 预扣能扛更高并发，但要解决异步落库、对账、幂等和丢消息问题，一致性变为最终一致。

【故障边界】
- 1205 默认只回滚等待语句，不是整个事务；若捕获后继续 COMMIT，可能把不完整状态写库，必须 `ROLLBACK`。  
- 1213 死锁回滚一个事务后，如果外层无幂等控制直接续跑，可能重复下单或重复扣减，需要唯一订单号或幂等表。  
- 回滚大事务不可中断，即使 `KILL` 也要等回滚完成；期间 undo 占用、purge 延迟、从库延迟会继续增大。  
- 主库 undo 膨胀和从库延迟先查锁等待、大事务、复制回放，不要一开始转向网络、IP 或部署平台层。

【监控排障】
- 锁等待：`performance_schema.data_lock_waits` join `data_locks`；`sys.innodb_lock_waits`；`information_schema.innodb_trx` 查看 trx_started、trx_rows_locked。  
- 死锁：`SHOW ENGINE INNODB STATUS` 看 `LATEST DETECTED DEADLOCK`；必要时临时关闭 `innodb_deadlock_detect`，但会让等待队列变长。  
- undo/purge：`SHOW ENGINE INNODB STATUS` 看 history list length；`information_schema.innodb_metrics` 查 purge lag。  
- 主从延迟：`SHOW REPLICA STATUS` 看 Seconds_Behind_Source、Retrieved_Gtid_Set、Executed_Gtid_Set；用 pt-heartbeat 更准。  
- 慢日志：开启 `log_slow_extra=ON`，关注 `lock_time`、`Rows_examined`，定位大事务和批量 UPDATE。

【常见追问】
- “RR 下普通 SELECT 不加锁，为什么还阻塞？”答：阻塞来自后续 `UPDATE/SELECT FOR UPDATE` 的当前读，不是快照读。  
- “为什么 ROW 格式还有主从延迟？”答：大事务在从库回放是原子的，行事件膨胀且不能拆分；并行复制仍受 last_committed 限制。  
- “热点桶有什么代价？”答：总库存聚合、分桶不均、扣减路由与对账复杂度增加。  
- “是否应该直接上 Redis 或分库分表？”答：先定位热点与事务边界；否则引入缓存一致性和分布式事务，得不偿失。

【GitHub 项目推荐】
OpenHands/OpenHands：AI-Driven Development，TypeScript，⭐94956，最近更新 2026-12-05。可作为 AI 应用层工程化参考，不替代关系型数据库设计。  
链接：https://github.com/OpenHands/OpenHands
