# MySQL InnoDB 锁机制全景：记录锁、间隙锁、临键锁与加锁规则实战

> 线上高并发业务中，一条看似普通的 `UPDATE` 或 `SELECT ... FOR UPDATE`，往往会锁住整片区间甚至触发高频死锁。想看透 MySQL 8.0 的并发控制，不能只背口诀，必须回到 InnoDB 的 B+Tree 索引结构、Next-Key Lock 边界以及 `performance_schema.data_locks` 的真实观测中。

## 一、InnoDB 锁体系全景与核心分类

在并发数据库中，锁用于序列化对共享资源的互斥访问。InnoDB 的锁机制并不是简单的“表锁加行锁”，而是由访问模式（共享/排他）、表级协调（意向锁）以及决定并发吞吐量的索引记录锁家族共同组成。

### 1.1 共享锁与排他锁语义

InnoDB 在行级实现了两类基础锁模式：共享锁（**S 锁**）与排他锁（**X 锁**）。多个事务可以同时持有同一行的 S 锁（读读兼容），但只要有任意事务持有 X 锁，其他事务申请 S 锁或 X 锁都必须阻塞等待（读写、写写互斥）。

需要注意的是，普通 `SELECT` 在 InnoDB 下走**快照读（Snapshot Read）**，底层依托 MVCC 与 Undo Log 版本链实现非锁定读，**完全不加锁**。只有显式触发**当前读（Current Read）**时，InnoDB 才会真正加锁：

- **显式加 S 锁**：`SELECT ... LOCK IN SHARE MODE`（MySQL 8.0 支持标准写法 `SELECT ... FOR SHARE`，适合读取后禁止他人修改的场景）。
- **显式加 X 锁**：`SELECT ... FOR UPDATE`，以及所有写操作 `INSERT`、`UPDATE`、`DELETE`。此外，MySQL 8.0 在 `FOR UPDATE` 与 `FOR SHARE` 后新增了 `NOWAIT`（遇锁立即报错返回而非傻等超时）和 `SKIP LOCKED`（跳过已被锁定的行，极其适合抢单队列或任务领取场景）。

### 1.2 意向锁的多粒度协调

如果事务 A 已对某行加了 X 锁，事务 B 想要执行 `LOCK TABLES t WRITE` 或 `ALTER TABLE` 等表级排他操作，引擎如何快速判断表中是否存在未释放的行锁？逐行扫描的代价高达 $O(N)$，在大表上完全不可行。

为此，InnoDB 引入了**表级意向锁（Intention Locks）**，用于向表级操作声明“本事务正在表内的某些行上加锁”：

- **意向共享锁（IS）**：事务给行加 S 锁前，必须先自动取得该表的 IS 锁。
- **意向排他锁（IX）**：事务给行加 X 锁前，必须先自动取得该表的 IX 锁。

**意向锁之间互相兼容**：事务 A 持有表级 IX 锁，事务 B 仍可获取 IX 锁或 IS 锁，具体行冲突留到索引记录层面裁决。只有在面对表级 S 锁或表级 X 锁时，IX 才会互斥阻塞，从而将冲突检测降为 $O(1)$。

### 1.3 行级锁四大核心类型

真正决定并发行为的，是 InnoDB 围绕索引记录与间隙衍生出的四类行级锁（在 MySQL 8.0 `data_locks` 中均归为 `LOCK_TYPE = RECORD`）：

| 锁类型 | 8.0 标识 | 锁定目标 | 核心作用 | 并发兼容性 |
| :--- | :--- | :--- | :--- | :--- |
| **记录锁** | `REC_NOT_GAP` | 单条具体索引记录 | 防止其他事务改删当前行 | S 兼容 S；X 与 S/X 互斥 |
| **间隙锁** | `GAP` | 两条记录间的开区间 `(a, b)` | 防止区间内插入新行（防幻读） | **Gap 与 Gap 完全兼容**（不分 S/X） |
| **临键锁** | 无后缀（如 `X`/`S`） | 左开右闭区间 `(a, b]` | RR 级别默认加锁单位 | 兼顾防改与防插 |
| **插入意向锁** | `GAP,INSERT_INTENTION` | 待插入记录所处的间隙 | 声明准备往此间隙写入 | 与 Gap 互斥；同类之间兼容 |

关键误区在于：**间隙锁不存在“读间隙”与“写间隙”的互斥之分**。S 型间隙锁和 X 型间隙锁行为完全一致，唯一目的都是阻止插入意向锁进入区间。因此，两个事务完全可以同时持有同一间隙 `(5, 10)` 的间隙锁而不阻塞。

---

## 二、锁与 B+Tree 索引的底层绑定

很多人把“行锁”理解为加在物理数据行上，这在排查全表锁时会完全失灵。在 InnoDB 中，**行级锁直接挂载在 B+Tree 索引的叶子节点记录及记录之间的间隙上**。

### 2.1 聚簇索引与二级索引加锁

InnoDB 表属于索引组织表（IOT），数据存放在聚簇索引（通常是主键）的叶子节点中；二级索引叶子节点则存储“索引键值 + 主键值”。当语句命中二级索引时，加锁顺序为**“先锁二级索引，再锁聚簇索引”**：

1. **非覆盖索引回表场景**：例如 `UPDATE users SET name = 'Tom' WHERE age = 20;`（`age` 为普通索引），引擎先在 `age` 索引树对命中项加 Next-Key Lock 或 Gap Lock，再取出主键 `id` 回到聚簇索引对对应主键记录加 Record Lock（`X,REC_NOT_GAP`）。
2. **覆盖索引差异**：对于 `UPDATE` / `DELETE`，即便 `WHERE` 条件走覆盖索引，聚簇索引上的记录锁依然不可省略。但若是 `SELECT id FROM users WHERE age = 20 FOR SHARE;`（只读 S 锁且无需回表），InnoDB 仅锁二级索引而不回锁聚簇索引；一旦换成 `FOR UPDATE`，为防止其他事务通过主键绕过二级索引修改记录，依然会回表锁定聚簇索引。

### 2.2 无索引退化与隐藏主键

正因为锁绑定在索引项上，如果查询**没有命中任何可用索引**（无索引、索引失效或优化器改走全表扫描），InnoDB 只能沿着聚簇索引叶子节点链表从头扫到尾。

在默认的 `REPEATABLE READ`（RR）隔离级别下，引擎每扫描一条聚簇索引记录都会加上临键锁，最终覆盖整棵聚簇索引的所有记录与全部间隙（直至末尾 `supremum`）。这不仅阻塞全表更新，还会堵死整张表的任何 `INSERT`。如果建表时既无主键也无非空唯一索引，InnoDB 会自动生成一个 **6 字节隐藏列 `DB_ROW_ID`** 作为聚簇索引，全表扫描的锁就加在这棵不可见的索引树上，不仅排查极为困难，还会伴随全局自增锁竞争。因此，生产环境强约束每张表必须拥有显式主键，不仅是存储设计规范，更是锁治理的基本前提。

---

## 三、记录锁、间隙锁与临键锁原理解析

B+Tree 叶子节点内部按索引键从小到大有序链接，每页还存在代表下界的 `infimum` 和代表上界的 `supremum` 两条伪记录，InnoDB 据此把键值空间切分为互不重叠的区间。

### 3.1 记录锁与精确行定位

记录锁（Record Lock）在 `data_locks` 中显示为 `X,REC_NOT_GAP` 或 `S,REC_NOT_GAP`。它精确锁定 B+Tree 中某一条现存索引记录本身，**不涉及记录前后的任何开区间**。当事务 A 对 `id = 10` 持有记录锁时，事务 B 无法修改或删除 `id = 10`，但可以在前后空隙插入 `id = 7` 或 `id = 12`。

### 3.2 间隙锁与并发兼容性

假设表中只有 `id = 5` 和 `id = 10` 两条记录，事务 A 在 RR 级别执行 `SELECT * FROM orders WHERE id > 5 AND id < 10 FOR UPDATE;`，结果集为空。若没有间隙锁，事务 B 插入 `id = 7` 并提交后，事务 A 再次当前读就会出现“幻影行”（幻读）。

间隙锁锁定两条索引记录之间的纯开区间 `(5, 10)`（标记为 `X,GAP` 或 `S,GAP`），职责是**禁止其他事务在该开区间内插入新记录**。由于间隙锁之间永远兼容，两个事务可以同时锁住 `(5, 10)` 而相安无事，但只要其中一方紧接着尝试向该区间插入数据，就会被另一方的间隙锁挡住。

### 3.3 临键锁与无穷大伪记录

临键锁（Next-Key Lock）是 RR 级别下的**默认加锁单位**，由“记录前间隙 + 记录本身”组成左开右闭区间 `(prev, curr]`，在 `data_locks` 中仅显示为 `X` 或 `S`。

假设索引有序存在 `5, 10, 15, 20` 四条记录，加上正无穷伪记录 `supremum`，整个键空间被切分为 5 个临键锁区间：

```text
索引记录: (-inf) --- [5] ------- [10] ------- [15] ------- [20] --- (supremum)
                      |            |            |            |            |
临键区间:   (-inf, 5]    (5, 10]     (10, 15]     (15, 20]    (20, +inf]
```

由此可见两个关键细节：第一，每个区间的右端点就是锁依附的索引记录本身，而末尾区间 `(20, +inf]` 则挂在最后数据页的 `supremum` 上（`LOCK_DATA` 显示为 `supremum pseudo-record`）；第二，非唯一索引内部按 **(索引键值, 主键值)** 字典序排列，即使两条记录 `age` 相同，因主键不同，彼此间依然存在可锁定的间隙。

---

## 四、MySQL 8.0 临键锁加锁规则

MySQL 8.0 在 RR 级别下的加锁逻辑可以归纳为“基本原则 + 退化优化”模型：**加锁基本单位是 Next-Key Lock（左开右闭），且只对扫描访问到的索引对象加锁**；根据索引唯一性与边界条件，Next-Key Lock 会动态退化为 Record Lock 或 Gap Lock。下面以主键 `id`（5, 10, 15, 20）和非唯一索引 `age`（10, 20, 20, 30）为例推演。

### 4.1 唯一索引等值查询退化

1. **命中记录**：如 `SELECT * FROM t WHERE id = 10 FOR UPDATE;`。初始对 `10` 加 `(5, 10]`，但由于唯一索引保证全局最多只有一条 `id = 10`，不可能再插入第二个 `10`，不存在等值幻读风险。因此 InnoDB 将 `(5, 10]` **退化为记录锁 `X,REC_NOT_GAP`**，放开 `(5, 10)` 与 `(10, 15)` 间隙。
2. **未命中记录**：如 `WHERE id = 7 FOR UPDATE`。扫描跨越 `5` 停在第一条大于 `7` 的记录 `10` 上，初始区间为 `(5, 10]`。因为 `10` 不等于查询目标 `7`，没有理由锁死 `id = 10` 的修改，于是 `(5, 10]` **退化为间隙锁 `X,GAP`**，仅锁开区间 `(5, 10)`。若查询 `id = 99` 超出最大值，则停在 `supremum` 上加 `(20, +inf)` 间隙锁。

### 4.2 非唯一索引等值扫描边界

普通索引允许重复值，必须防止在相等键值前后插入新行。以 `SELECT * FROM t WHERE age = 20 FOR UPDATE;`（两条记录主键分别为 `10` 和 `15`）为例：

1. 在 `age` 索引定位到第一条 `(20, 10)`，加 Next-Key Lock `(10, 20]`；继续扫到第二条 `(20, 15)`，加 Next-Key Lock `(20, 20]`。
2. 引擎必须继续向右多扫一条，直到遇到第一条不满足条件的边界记录 `age = 30`。对该边界记录，Next-Key Lock `(20, 30]` **退化为间隙锁 `(20, 30)`**，防止在 `20` 后插入新行，同时不阻塞 `age = 30` 的更新。
3. 由于是 `FOR UPDATE`，引擎还会回表对聚簇索引上的 `id = 10` 和 `id = 15` 加上主键 Record Lock。

### 4.3 范围查询与边界锁处理

范围查询的退化比等值查询更保守。以唯一索引 `id`（5, 10, 15, 20）为例：

- **`WHERE id >= 10 AND id < 15 FOR UPDATE`**：起点 `10` 命中等值边界，在唯一索引优化下加 `id = 10` 的记录锁（部分早期场景存在差异，MySQL 8.0 对等值起点会精确收缩）；继续向右扫到 `15` 时不满足 `< 15`，终止扫描并将 `(10, 15]` 退化为间隙锁 `(10, 15)`。若是 `<= 15`，则需扫到 `20` 才停下。
- **`WHERE id > 10 AND id <= 15 FOR UPDATE`**：命中第一条大于 `10` 的记录 `15`，加 Next-Key Lock `(10, 15]`；继续向右探查 `20` 后加 `(15, 20)` 间隙锁（部分 8.0 小版本中唯一索引 `<=` 甚至会对 `20` 保留 Next-Key Lock）。

若换作**非唯一索引**的范围查询（如 `age >= 10 AND age < 20`），因没有唯一性保证，起点 `age = 10` 即使精确命中也不会退化为 Record Lock，必须保留完整 Next-Key Lock。

### 4.4 LIMIT 优化与倒序扫描

`LIMIT` 是极佳的锁范围收敛器。例如将删除语句写成 `DELETE FROM t WHERE age = 20 LIMIT 1;`：引擎在 `age` 索引扫到第一条 `(20, 10)` 并加上 `(10, 20]` 锁后，计数满足 `LIMIT 1` 即刻停止扫描，**不再向右触碰第二条 `age = 20` 与边界 `age = 30`**，从而省去 `(20, 30)` 间隙锁，显著降低并发冲突。

反之，**倒序扫描（`ORDER BY ... DESC`）**会导致反直觉的锁扩张。B+Tree 反向扫描时加锁对称推进：执行 `id >= 10 AND id < 20 ORDER BY id DESC FOR UPDATE` 时，优化器从右侧 `20` 开始向左加锁，回退到 `10` 后往往还会向左探查到 `5` 并锁住 `(5, 10)` 间隙。因此事务内应避免在当前读中混用不必要的倒序排序。

---

## 五、插入意向锁与间隙锁死锁解剖

线上报错 `Deadlock found when trying to get lock` 时，极高比例源于**间隙锁与插入意向锁联手制造的并发死锁**。

### 5.1 插入意向锁冲突矩阵

`INSERT` 写入新记录时遵循两步协议：先检查目标间隙是否有 Gap Lock 或 Next-Key Lock，若有则构造**插入意向锁（`X,GAP,INSERT_INTENTION`）**并阻塞等待；一旦间隙放行并完成物理写入，立即对新记录加上排他记录锁（`X,REC_NOT_GAP`）。

| 已持有锁 \ 申请锁 | Record (`X`) | Gap (`X,GAP`) | Next-Key (`X`) | Insert Intention |
| :--- | :--- | :--- | :--- | :--- |
| **Record (`X`)** | 冲突 | 兼容 | 冲突 | 兼容 |
| **Gap (`X,GAP`)** | 兼容 | **兼容** | 兼容 | **冲突（阻塞）** |
| **Next-Key (`X`)** | 冲突 | 兼容 | 冲突 | **冲突（阻塞）** |
| **Insert Intention** | 兼容 | 兼容 | 兼容 | **兼容**（不同位置并发插） |

这张矩阵揭示了一个致命的不对称：两个并发 `INSERT` 往同一间隙写不同键值时，插入意向锁互不阻塞；但间隙锁会阻塞插入意向锁，而**两个事务却能同时持有同一段间隙的间隙锁**。

### 5.2 先查后插的经典死锁

业务中常见的“先 `FOR UPDATE` 查空，再 `INSERT`”幂等写法是最典型的死锁制造机。假设表中已有 `id = 5` 和 `id = 10`：

1. **T1**：事务 A 执行 `SELECT * FROM orders WHERE id = 7 FOR UPDATE;`，记录不存在，取得间隙锁 `(5, 10)`。
2. **T2**：事务 B 同时执行同一条查询，由于**间隙锁互相兼容**，事务 B 无需等待也取得间隙锁 `(5, 10)`。
3. **T3**：事务 A 查不到记录后执行 `INSERT INTO orders(id, ...) VALUES (7, ...);`，申请插入意向锁，被事务 B 的间隙锁阻塞。
4. **T4**：事务 B 也执行 `INSERT`，申请插入意向锁，被事务 A 的间隙锁阻塞。

Wait-for Graph 瞬间成环，InnoDB 死锁检测立即回滚其中一方并抛出 `ERROR 1213`。同理，先并发 `DELETE` 一条不存在的记录（双方拿到同一段 Gap Lock）再并发 `INSERT`，也会触发完全一致的死锁。

### 5.3 唯一键冲突触发的锁等待

并发插入相同唯一键同样会引发锁升级死锁。当事务 A 插入 `uk = 'ABC'` 成功（未提交，持有 X 记录锁）时，事务 B 也插入 `uk = 'ABC'`。B 发现冲突后**不会立刻报错**（因 A 可能回滚），而是阻塞并向冲突记录申请 **S 锁**。若此时 A 回滚，且另有事务 C 也卡在同一个 S 锁等待队列中，B 与 C 会同时拿到该记录的 S 锁，随后双方同时试图将 S 锁升级为 X 锁完成写入——互等对方释放 S 锁，死锁再次爆发。因此，高并发唯一键写入冲突不能仅靠异常捕获兜底，必要时需在应用层提前串行化或做状态防重。

---

## 六、MySQL 8.0 锁视图实战验证

MySQL 8.0 移除了旧版 `information_schema.INNODB_LOCKS`，改用性能更优且可观测未阻塞持锁状态的 `performance_schema.data_locks`。

### 6.1 构造实验表与基准数据

```sql
CREATE TABLE t_lock_demo (
  id  INT NOT NULL PRIMARY KEY,
  age INT NOT NULL,
  val VARCHAR(32) NOT NULL,
  KEY idx_age (age)
) ENGINE=InnoDB;

INSERT INTO t_lock_demo VALUES (5,10,'r1'), (10,20,'r2'), (15,20,'r3'), (20,30,'r4');

-- 独立观察会话执行：查看表锁与行级锁详情
SELECT engine_transaction_id AS trx_id, object_name, index_name,
       lock_type, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks
ORDER BY engine_transaction_id, lock_type DESC, index_name;
```

### 6.2 观测记录锁与间隙锁分布

在 Session 1 中开启事务执行查询（每次验证后 `ROLLBACK`），在观察会话执行上述查询：

1. **唯一索引未命中**：执行 `BEGIN; SELECT * FROM t_lock_demo WHERE id = 7 FOR UPDATE;`。`data_locks` 返回表级 `IX` 锁与一条 `RECORD` 锁：`index_name = PRIMARY`、`lock_mode = X,GAP`、`lock_data = 10`（精确对应开区间 `(5, 10)`）。
2. **非唯一索引等值扫描**：执行 `BEGIN; SELECT * FROM t_lock_demo WHERE age = 20 FOR UPDATE;`。`data_locks` 清晰展示出四把关键锁：`idx_age` 上两条 `X` 临键锁（`'20, 10'` 与 `'20, 15'`，注意二级索引的 `LOCK_DATA` 会把索引键值与主键值拼接展示）、`idx_age` 上一条 `X,GAP` 退化间隙锁（`'30, 20'`，对应开区间 `(20, 30)`），以及 `PRIMARY` 上两条 `X,REC_NOT_GAP` 回表记录锁（`'10'` 与 `'15'`）。这组结果也直接印证了“先锁二级索引、再锁聚簇索引，且越界边界退化为间隙锁”的底层执行路径。

### 6.3 复现间隙死锁与日志分析

使用以下双会话时序，即可稳定复现间隙死锁并捕获 `WAITING` 态的插入意向锁：

```sql
-- [Session A] 1. 取得 X,GAP (lock_data=10)
BEGIN; SELECT * FROM t_lock_demo WHERE id = 7 FOR UPDATE;
-- [Session B] 2. 兼容取得相同 X,GAP (lock_data=10)
BEGIN; SELECT * FROM t_lock_demo WHERE id = 7 FOR UPDATE;
-- [Session A] 3. 申请 X,GAP,INSERT_INTENTION，阻塞等待 B 释放
INSERT INTO t_lock_demo VALUES (7, 15, 'a');
-- [Session B] 4. 申请 X,GAP,INSERT_INTENTION，与 A 成环触发 Deadlock (1213)
INSERT INTO t_lock_demo VALUES (7, 15, 'b');
```

在步骤 3 执行后、步骤 4 落下前刷新 `data_locks`，可看到 Session A 正在等待 `lock_mode = X,GAP,INSERT_INTENTION`、`lock_status = WAITING`；步骤 4 一经执行，InnoDB 立即回滚一方让另一方顺利落库。

---

## 七、RC 与 RR 锁差异及线上排查

许多高并发交易系统会将默认隔离级别从 `REPEATABLE READ`（RR）改为 `READ COMMITTED`（RC），核心目的正是消除间隙锁带来的死锁与并发阻塞。

### 7.1 RC 模式的半一致性读

切换为 `READ COMMITTED` 后，InnoDB 加锁发生两项关键优化：

1. **关闭常规间隙锁**：除极少数外键与唯一键冲突检测外，RC 下普通等值与范围查询一律只加 Record Lock（`REC_NOT_GAP`），“先查后插”死锁几乎绝迹。
2. **过滤后放锁与半一致性读（Semi-consistent Read）**：RR 下全表扫描的 `UPDATE` 会一直锁住所有扫过的行直至提交；而 RC 下评估某行不满足 `WHERE` 条件后**立即释放该行锁**。此外，当 `UPDATE` 遇到某行已被他人加 X 锁时，RC 的半一致性读会先读取该行最新已提交快照判断是否匹配条件，不匹配直接跳过不阻塞，大幅减少无谓等待。

切换 RC 的前提是 **Binlog 格式必须为 `ROW`**（避免主从复制数据不一致，MySQL 8.0 默认已是 `ROW`），且业务需能接受事务内可能读到其他已提交事务的新数据。

### 7.2 RR 模式的幻读防线

在 RR 默认级别下，InnoDB 分两条路线应对幻读：**快照读**通过事务首次 `SELECT` 创建的 ReadView 实现可重复读——但在同一事务内如果夹杂了更新到其他事务新提交数据的 `UPDATE` 语句，引擎会将该新行的隐藏事务号改写为当前事务编号，从而导致后续普通查询也能看见这条“原本不存在”的幻影行；**当前读**则无法依赖 ReadView，必须严格遵循两阶段锁协议，依靠 **Next-Key Lock** 封死扫描区间及前后间隙，直到事务最终提交或回滚后才统一释放。

### 7.3 线上锁等待排查三板斧

遭遇接口超时、`Lock wait timeout exceeded` 或死锁告警时，按如下 SQL 组合快速定位：

```sql
-- 1. 查看阻塞源头与被阻塞 SQL（MySQL 8.0 sys 库）
SELECT waiting_trx_id, waiting_pid, waiting_query,
       blocking_trx_id, blocking_pid, blocking_query,
       wait_age_secs, locked_index, locked_type
FROM sys.innodb_lock_waits;

-- 2. 查看最近一次死锁现场详情（关注 LATEST DETECTED DEADLOCK）
SHOW ENGINE INNODB STATUS\G
```

第一斧查 `sys.innodb_lock_waits`，直击谁堵了谁。若 `blocking_query` 为 `NULL`，通常说明阻塞方执行完写操作后尚未提交（如事务里夹杂了 RPC 调用），可按 `blocking_pid` 查 `performance_schema.events_statements_history` 回溯历史 SQL。第二斧看 `SHOW ENGINE INNODB STATUS` 的 `LATEST DETECTED DEADLOCK`，比对双方 `HOLDS THE LOCK(S)` 与 `WAITING FOR THIS LOCK`。第三斧结合 `data_locks` 与 `information_schema.innodb_trx` 统计持锁行数，揪出持有大量行锁的静默长事务。

---

## 八、线上六大加锁踩坑与审查清单

### 8.1 隐式类型转换与全表锁

1. **隐式类型转换导致索引失效**：如 `phone` 为 `VARCHAR(20)` 却执行 `UPDATE users SET status = 0 WHERE phone = 13800138000;`。字符串与数字比较会触发列转浮点，索引失效退化为全表扫描，RR 级别下瞬间锁死整张表的所有记录与间隙。**对策**：严格对齐参数类型，核心写 SQL 必看 `EXPLAIN` 杜绝 `type = ALL`。
2. **低区分度列被优化器弃用索引**：如 `DELETE FROM tasks WHERE status = 1 LIMIT 100;` 中 `1` 占 90% 数据，优化器改走全表扫描导致大量无关行加锁。**对策**：先只读查出主键列表，再按 `WHERE id IN (...)` 分批精准删除。

### 8.2 写入更新与复杂边界坑

3. **`INSERT ... ON DUPLICATE KEY UPDATE`（IODKU）锁放大**：当表同时存在自增主键和业务唯一键时，高并发 IODKU 冲突极易在多个唯一索引间形成交叉 S/X 锁死锁。**对策**：高并发幂等场景优先在业务层或分布式锁做前置防重。
4. **对超越最大值的条件加锁堵死尾部写入**：如最大 `id` 为 `500000` 时执行 `SELECT * FROM job_queue WHERE id > 1000000 FOR UPDATE;`，RR 下会锁死 `(500000, +inf]` 直至 `supremum`，**全库所有新记录 `INSERT` 将被挂起**。**对策**：先用快照读确认边界，仅针对确切存在的 ID 范围加锁。
5. **跨事务无序批量更新**：线程 A 依次更新 `id=1` 再 `id=2`，线程 B 依次更新 `id=2` 再 `id=1`，直接构成经典交叉死锁。**对策**：多行加锁操作统一在应用层按主键升序排列，且每批控制在 100～500 行内。
6. **长事务内嵌外部 IO**：事务拿到行锁和表级 `IX` 锁后去请求 HTTP 或发 MQ，拉长锁窗口并顺带阻塞表级 MDL 元数据锁。**对策**：外部计算与 IO 全部前置，仅在最后开启极短本地事务落库。

### 8.3 生产环境 SQL 审查清单

1. **隔离级别评估**：高并发写库是否已评估采用 `RC` + `ROW` 模式；若保持 `RR`，是否已排查间隙锁死锁风险？
2. **执行计划确认**：所有写操作与 `FOR UPDATE` 是否均命中高区分度索引，无隐式转换与全表扫描？
3. **写前读排查**：是否存在“先 `FOR UPDATE` 查空再 `INSERT`”的并发竞态路径？
4. **有序与短事务**：多行更新是否按主键升序，事务内是否严禁包含 RPC、HTTP 等耗时 IO？
5. **边界与超时保护**：是否杜绝对 `supremum` 无边界加锁，连接池是否将 `innodb_lock_wait_timeout` 调优至 5～15 秒并具备 `1213` 幂等重试？
