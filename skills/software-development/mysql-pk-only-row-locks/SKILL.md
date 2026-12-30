---
name: mysql-pk-only-row-locks
description: Use when 表有唯一二级索引且事务按名 FOR UPDATE 或改名，遇/防 1213 死锁。
---

# MySQL 表内死锁：唯一二级索引按名加锁 vs 按主键改名

跨表锁序统一（如 salespersons→accounts）**不消除表内环**；反之修好表内路径也**不消除跨表 AB-BA**——两个 handler 对同一表对取锁方向相反（如 bind 走 accounts→salespersons、rename 走 salespersons→accounts）时，任意交错即死锁，这是独立的一层缺陷。对 `salespersons(id PK, uk_name)`：

- `SELECT ... WHERE name=? FOR UPDATE`：先锁 **uk_name 记录**，再回 **PRIMARY**。
- `UPDATE ... SET name=new WHERE id=?`：先锁 **PRIMARY**，索引维护再拿 **uk_name**。

两条路径在同一行并发即 1213（实证：bind×rename 80 并发风暴，`SHOW ENGINE INNODB STATUS` 的 LATEST DETECTED DEADLOCK 段可见 T1 持 uk_name 等 PRIMARY / T2 持 PRIMARY 等 uk_name，heap 号相同）。

## 规则

1. 同表既有「按唯一二级键查并锁行」又有「更新该键值」的事务时，**行锁一律走主键**：先无锁一致性读 `SELECT id WHERE name=?` 解析主键，再 `SELECT ... WHERE id=? LIMIT 1 FOR UPDATE`，持锁后复核 name 未变（低频管理员写操作场景重试一轮即可，不中就 400/失效）。
2. `LIMIT 1` 必加：历史脏数据同名列多行时 QueryRow 会拖出异常 → fail-safe 分支变虚假拒绝。
3. 排障取证用 `SHOW ENGINE INNODB STATUS\G` 的 LATEST DETECTED DEADLOCK 段比对风暴前后（部分 8.0 build 无 `Innodb_deadlock_count` 状态变量，先验证存在再用）。
4. 审查并发缺陷时静态不变式比行为断言强：grep「`WHERE name=? FOR UPDATE`」类零出现，比「跑一遍没死锁」可靠。
5. 测试 harness 里 MySQL `-N -B` 输出空字符串行会被按行过滤的逻辑吞掉 → 断言空值列用 `SELECT CONCAT('[',col,']')` 包装再比较。
6. 死锁审查按**两层独立构型**分别核查，修一层不等于另一层不存在：① 单表内 uk↔pk 路径对冲（上文）；② 跨表对在同一批 handler 里的取锁方向（所有触双表的事务统一先后序）。风暴用例两层各备一组：同目标行同表对冲 + 跨表对敲（如 bind(Alice→acct#1)×rename(Alice)），只跑一层会漏报另一层。
7. 审查/派单报告里的行号与锁点引用必须在**被审的那个 commit SHA** 上 grep 复核后引用（`git show <sha>:<file>` 或 worktree 检出，勿用工作区——并发改动会漂），凭记忆或转述引用会指到别的函数区。
