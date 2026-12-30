# MySQL InnoDB 间隙锁与临键锁解析：可重复读下的加锁范围推导

> 在 MySQL InnoDB 存储引擎的默认隔离级别可重复读（REPEATABLE READ）下，MVCC 保障快照读的一致性，而当前读的幻读防护则由间隙锁（Gap Lock）与临键锁（Next-Key Lock）共同实现。准确推导不同索引与查询条件对应的加锁区间，是定位行锁阻塞与死锁的关键。

## 一、可重复读隔离级别与行锁体系概览

InnoDB 在可重复读下将读操作严格划分为快照读与当前读。两类读取在一致性机制与锁开销上存在本质区别，混淆二者往往难以解释高并发下的异常阻塞。

### 1.1 快照读与当前读的边界

普通 `SELECT` 默认走快照读（Snapshot Read）。事务首次普通查询时创建一致性读视图（Read View），后续依据 Undo Log 版本链判断行可见性，全程不施加行锁。

与之相对，显式加锁读与全部写操作均属于当前读（Current Read），必须读取最新已提交版本并对扫描路径上的索引记录或间隙施加排他锁（X）或共享锁（S）。

常见当前读包括 `SELECT ... FOR UPDATE`、`SELECT ... FOR SHARE`（MySQL 8.0 引入，等价于 `LOCK IN SHARE MODE`）、`INSERT`、`UPDATE`、`DELETE` 及 `INSERT INTO ... SELECT` 中的源表读取。

在可重复读下，仅靠单行记录锁无法阻止其他事务在查询范围内插入新行。若范围当前读后有新行插入并提交，再次当前读便会出现“幻行”。为此，InnoDB 引入间隙锁并与记录锁组合成临键锁，作为当前读的默认加锁单位。

### 1.2 行级锁的四种核心模式

InnoDB 行级锁始终挂载在索引记录上，而非抽象的数据行上。按锁定对象划分，包含记录锁、间隙锁、临键锁与插入意向锁四种模式。

在 `performance_schema.data_locks` 视图中，`REC_NOT_GAP` 对应记录锁，`GAP` 对应间隙锁，无附加后缀的 `X` 或 `S` 对应临键锁，`INSERT_INTENTION` 对应插入意向锁。

| 锁类型 | 底层标记（data_locks） | 锁定区间 | 适用隔离级别 | 核心作用 |
| --- | --- | --- | --- | --- |
| 记录锁 | `X,REC_NOT_GAP` / `S,REC_NOT_GAP` | 单条记录 `[a]` | RC / RR / Serializable | 阻止修改或删除已存在的特定索引记录 |
| 间隙锁 | `X,GAP` / `S,GAP` | 开区间 `(a, b)` | RR / Serializable | 锁定记录间空隙，阻止向该区间插入新行 |
| 临键锁 | `X` / `S`（无后缀） | 左开右闭 `(a, b]` | RR / Serializable | 记录锁加前序间隙锁，RR 当前读默认单位 |
| 插入意向锁 | `X,INSERT_INTENTION` | 待插入空隙 | RC / RR / Serializable | 插入前申请的特殊间隙锁，彼此兼容 |

以下流程图展示了可重复读下 InnoDB 处理请求时的加锁与退化决策链路。

```mermaid
flowchart TD
    A["SQL 请求进入 InnoDB"] --> B{"是否为当前读或写操作"}
    B -- "否（普通 SELECT）" --> C["MVCC Read View 快照读"]
    B -- "是（FOR UPDATE / DML）" --> D["沿目标索引施加 Next-Key Lock"]
    D --> E{"唯一索引等值查询?"}
    E -- "命中记录" --> F["退化为 Record Lock"]
    E -- "未命中记录" --> G["退化为 Gap Lock"]
    E -- "普通索引或范围查询" --> H["保留 Next-Key Lock 并处理边界"]
```

间隙锁锁定的是“允许插入新行的逻辑缝隙”，不锁定已存在记录。共享间隙锁（`S,GAP`）与排他间隙锁（`X,GAP`）完全兼容，两者唯一作用都是阻止其他事务在该间隙获取插入意向锁。

## 二、索引组织结构与间隙区间的物理映射

推导任意 SQL 的加锁区间，必须明确 B+ 树叶子节点与逻辑开闭区间的映射关系。行锁本质上是挂载在索引页记录槽位上的锁结构。

### 2.1 聚簇索引与二级索引链路

InnoDB 采用索引组织表模型，每张表有且仅有一棵聚簇索引（Clustered Index），叶子节点按主键有序存放完整行数据。若未显式定义主键，引擎依次选取首个非空唯一索引，否则生成 6 字节隐式列 `DB_ROW_ID`。

二级索引叶子节点仅保存索引键值与对应主键值。当前读命中二级索引且无法覆盖查询时，InnoDB 先在二级索引施加临键锁或间隙锁，再回表对聚簇索引对应记录施加记录锁。

若缺少可用索引或优化器放弃索引改走全表扫描，InnoDB 会遍历聚簇索引全部叶子节点，并对所有记录及间隙加临键锁，并发效果近似表锁。

### 2.2 伪记录与开闭区间划分

每个数据页内置两条伪记录：`Infimum`（下界 $-\infty$）与 `Supremum`（上界 $+\infty$）。以演示表 `t_lock_demo` 为例，包含主键 `id`、普通索引 `k`、唯一索引 `u` 与非索引列 `v`，预置 6 条记录。

```sql
CREATE TABLE t_lock_demo (
  id INT NOT NULL,
  k  INT NOT NULL,
  u  INT NOT NULL,
  v  VARCHAR(32) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_k (k),
  UNIQUE KEY uk_u (u)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO t_lock_demo VALUES
  (5,  5,  50,  'r1'),
  (10, 10, 100, 'r2'),
  (15, 15, 150, 'r3'),
  (20, 20, 200, 'r4'),
  (25, 25, 250, 'r5'),
  (30, 30, 300, 'r6');
```

在 `PRIMARY` 与 `idx_k` 上，现有键值 `5, 10, 15, 20, 25, 30` 结合虚拟边界将值域划分为 7 个左开右闭区间。

```text
Index Axis (PRIMARY / idx_k):
(-inf, 5]  (5, 10]  (10, 15]  (15, 20]  (20, 25]  (25, 30]  (30, +supremum]
   |          |         |         |         |         |            |
 Gap(-inf,5)  |       Gap(10,15)  |       Gap(20,25)  |     Gap(30,+inf)
 + Rec(5)     |       + Rec(15)   |       + Rec(25)   |     + Supremum
          Gap(5,10)           Gap(15,20)          Gap(25,30)
          + Rec(10)           + Rec(20)           + Rec(30)
```

每个 `(a, b]` 对应一个临键锁，由间隙 `(a, b)` 与右端点记录 `b` 组成；最右侧 `(30, +supremum]` 在 `data_locks` 中显示为 `supremum pseudo-record`。

对于普通索引 `idx_k`，当多行 `k` 值相同时，InnoDB 以 `(k, id)` 元组排序。因此普通索引间隙边界实质是二元组：若存在 `(10, 10)` 与 `(10, 12)`，插入 `(10, 11)` 落在两者之间，而 `(10, 15)` 落在 `(10, 12)` 与 `(15, 15)` 之间。

## 三、可重复读下加锁范围的核心推导法则

在 MySQL 8.0（以 8.0.18 及之后稳定版本为基准）可重复读下，InnoDB 的加锁过程遵循清晰的扫描原则与退化规则。

### 3.1 加锁基本单位与退化原则

InnoDB 当前读遵循总原则：**加锁基本单位是临键锁（左开右闭区间），且只对扫描访问到的索引对象加锁**。在此之上，引擎通过退化优化压缩并发阻塞面。

第一，唯一索引（主键或二级唯一索引）等值查询命中记录时，唯一约束保证了同键值不会重复插入，临键锁直接退化为记录锁（Record Lock）。

第二，等值查询未命中记录，扫描向右停在首个不满足条件的记录上时，无需锁定该边界记录本身，临键锁退化为间隙锁（Gap Lock）。

第三，普通索引等值查询由于可能存在多条同值记录，找到首条匹配行后仍需向右扫描，直至遇到首个不匹配记录为止。所有匹配行保留临键锁，末尾不匹配边界行触发退化，变为间隙锁。

### 3.2 索引扫描终止与回表加锁

推导时还需关注覆盖索引与 `UPDATE` / `DELETE` 的过滤阶段。使用 `FOR SHARE` 且命中覆盖索引（`Using index`）时，引擎不回表，聚簇索引无锁。

但使用 `FOR UPDATE` 时，即使覆盖索引也依然回表对主键加排他记录锁，因为系统假定排他读事务后续可能更新非索引列，必须防止与其他按主键写入的并发操作冲突。

对于 `UPDATE` 与 `DELETE`，InnoDB 先对引擎层扫描到的记录加锁，再交由 Server 层做 `WHERE` 过滤。可重复读下，即便记录在 Server 层被过滤掉，其行锁仍持有至事务结束；若触发索引条件下推（ICP），不满足下推条件的记录会在引擎层直接跳过回表，从而避免锁定无关主键。

下表汇总了 MySQL 8.0 可重复读核心加锁与退化法则。

| 查询类型与索引特征 | 扫描与加锁路径 | 边界退化结果 | 主键回表加锁 |
| --- | --- | --- | --- |
| 唯一索引等值命中 | 精准定位唯一记录 | 退化为记录锁 `[x]` | 二级唯一索引命中需回表锁主键 |
| 唯一索引等值未命中 | 停在首个大于目标值的 `b` | `(a, b]` 退化为间隙锁 `(a, b)` | 未命中，无回表加锁 |
| 普通索引等值命中 | 扫完等值行至首个更大值 `b` | 匹配行保临键锁，`b` 退化为间隙锁 | `FOR SHARE` 覆盖不回表；`FOR UPDATE` 回表 |
| 唯一索引范围查询 | 按起点扫至首个越界记录 | 等值起点退化记录锁；严格 `<` 边界多退化间隙锁 | 二级唯一索引命中行需回表锁主键 |
| 普通索引范围查询 | 扫描范围内全部匹配行及边界 | 起点与匹配行均保留临键锁 | 命中行回表加主键记录锁 |
| 全表扫描（无索引） | 遍历聚簇索引全部页面 | 所有记录与间隙均持临键锁 | 直接锁定聚簇索引全表区间 |

需要留意，MySQL 5.7、8.0.17 与 8.0.18+ 在唯一索引范围右端点的退化细节上存在小版本差异，落地时应配合 `performance_schema.data_locks` 在目标小版本复核。

## 四、唯一索引与普通索引等值查询范围推导

基于演示表 `t_lock_demo`（`id` 与 `k` 均为 `5, 10, 15, 20, 25, 30`，`u` 为 `50..300`），以下逐项推导等值当前读的精确锁区间。

### 4.1 主键与唯一索引等值场景

场景一：主键等值命中，执行 `SELECT * FROM t_lock_demo WHERE id = 10 FOR UPDATE;`。定位到 `id = 10` 后，因主键唯一且命中，`(5, 10]` 退化为记录锁 `[10]`（`X,REC_NOT_GAP`）。此时仅阻塞对 `id = 10` 的改删，插入 `id = 7` 或 `12` 均不受阻。

场景二：主键等值未命中，执行 `UPDATE t_lock_demo SET v = 'x' WHERE id = 12;`。扫描停在首个大于 `12` 的记录 `15` 上，未命中导致 `(10, 15]` 退化为间隙锁 `(10, 15)`（`X,GAP`）。插入 `id` 为 `11..14` 会阻塞，但修改 `id = 15` 可立即成功。

若查询值大于当前最大主键（如 `WHERE id = 35 FOR UPDATE`），扫描落到 `Supremum`，在 `(30, +supremum)` 上施加间隙锁，阻塞所有 `id > 30` 的插入。

对于二级唯一索引 `uk_u`，执行 `WHERE u = 100 FOR UPDATE` 会先在 `uk_u` 上对 `100` 加记录锁，再回表在 `PRIMARY` 上对 `id = 10` 加记录锁，因此直接按 `id = 10` 更新该行同样会被阻塞。

### 4.2 非唯一索引等值扫描与回表

普通索引等值查询极易被低估锁范围。以下三条语句展示了覆盖索引与锁模式的显著差异。

```sql
-- 场景 A：普通索引等值命中，覆盖索引 + FOR SHARE
SELECT id FROM t_lock_demo WHERE k = 10 FOR SHARE;

-- 场景 B：普通索引等值命中，覆盖索引 + FOR UPDATE
SELECT id FROM t_lock_demo WHERE k = 10 FOR UPDATE;

-- 场景 C：普通索引等值未命中，FOR UPDATE
SELECT * FROM t_lock_demo WHERE k = 12 FOR UPDATE;
```

场景 A 使用覆盖索引 `idx_k` 扫描：先对 `(k=10, id=10)` 加共享临键锁 `(5, 10]`；再向右扫描至 `(k=15, id=15)` 发现不匹配，将其退化为共享间隙锁 `(10, 15)`；因 `FOR SHARE` 覆盖索引不回表，主键无锁。

因此场景 A 在 `idx_k` 上锁住了 `(5, 15)` 开区间及记录 `k = 10`，阻塞插入 `k` 为 `6..14` 以及 `(k=5, id=6)`，但其他事务按主键 `WHERE id = 10` 更新非索引列 `v` 不会被阻塞。

场景 B 换用 `FOR UPDATE` 后，除 `idx_k` 持有排他临键锁 `(5, 10]` 与间隙锁 `(10, 15)` 外，还会回表对主键 `id = 10` 加排他记录锁，此时按 `id = 10` 更新 `v` 将进入锁等待。

场景 C 未命中 `k = 12`，扫描停在 `k = 15`，最终仅在 `idx_k` 上保留排他间隙锁 `(10, 15)`，不涉及主键锁。

## 五、范围查询与倒序扫描的边界加锁细节

当查询条件改为范围比较并组合 `ORDER BY ... DESC` 与 `LIMIT` 时，定位起点、边界开闭性与提前截断都会改变锁集合。

### 5.1 唯一索引范围与半开优化

以下四条 SQL 分别覆盖聚簇索引半开/半闭范围、普通索引范围以及倒序 `LIMIT` 截断场景。

```sql
-- 案例 1：唯一索引左闭右开
SELECT * FROM t_lock_demo WHERE id >= 10 AND id < 15 FOR UPDATE;

-- 案例 2：唯一索引左开右闭
SELECT * FROM t_lock_demo WHERE id > 10 AND id <= 15 FOR UPDATE;

-- 案例 3：普通索引左闭右开
SELECT * FROM t_lock_demo WHERE k >= 10 AND k < 15 FOR UPDATE;

-- 案例 4：普通索引倒序 + LIMIT 截断
SELECT * FROM t_lock_demo WHERE k <= 15 ORDER BY k DESC LIMIT 2 FOR UPDATE;
```

案例 1（`id >= 10 AND id < 15`）先通过等值定位 `id = 10`，唯一命中使 `(5, 10]` 退化为记录锁 `[10]`；继续右扫至 `id = 15` 不满足 `< 15`。在 MySQL 8.0.18+ 中，严格小于边界优化会使 `(10, 15]` 退化为间隙锁 `(10, 15)`，不锁定 `id = 15`；早期版本则保留 `(10, 15]` 临键锁。

案例 2（`id > 10 AND id <= 15`）直接定位首个大于 `10` 的记录 `15`，加临键锁 `(10, 15]`。因 `<= 15` 属范围判断，部分版本会继续向右探测 `id = 20` 才终止，从而在 `20` 上留下间隙锁 `(15, 20)` 或临键锁 `(15, 20]`。可见左闭右开范围通常比左开右闭边界更收敛。

### 5.2 普通索引范围与倒序遍历

案例 3（`k >= 10 AND k < 15`）命中普通索引 `idx_k`，即使左端点 `k = 10` 存在也不发生唯一退化。因此引擎对 `10` 加临键锁 `(5, 10]`，右扫至 `15` 后通常保留临键锁 `(10, 15]`，并回表对主键 `id = 10` 加记录锁，导致 `k = 15` 记录本身也被波及。

案例 4（`WHERE k <= 15 ORDER BY k DESC LIMIT 2`）按倒序游标从右向左执行：

1. 定位右边界 `k = 15` 时，先锁定其右侧间隙 `(15, 20)`，防止插入新的 `k = 15` 同值行。
2. 命中第一条记录 `k = 15`，在 `idx_k` 上加临键锁 `(10, 15]`，并回表锁主键 `id = 15`。
3. 左扫命中第二条记录 `k = 10`，在 `idx_k` 上加临键锁 `(5, 10]`，并回表锁主键 `id = 10`。
4. 满足 `LIMIT 2` 立即终止，不再访问 `k = 5`。

最终案例 4 在 `idx_k` 上锁定 `(5, 20)` 开区间（含 `10` 与 `15` 记录），避开了 `k <= 5` 区间。批量拉取待处理任务时，合理使用 `LIMIT` 能显著缩小间隙锁半径。

## 六、插入意向锁冲突与常见死锁演化剖析

间隙锁之间彼此兼容，却经常在并发写入中引发死锁，根源在于间隙锁与插入意向锁之间的不对称互斥规则。

### 6.1 间隙锁兼容与插入意向阻塞

InnoDB 规定不同事务可在同一区间同时持有 Gap Lock（不论 `S,GAP` 还是 `X,GAP`）。插入意向锁（Insert Intention Lock）则是 `INSERT` 写入前申请的特殊间隙锁，多个并发插入申请的插入意向锁彼此兼容，不会互相阻塞。

然而，插入意向锁会被已存在的 Gap Lock 或 Next-Key Lock 阻塞；反之，已获取的插入意向锁不会阻塞后续事务申请 Gap Lock。下表列出四种模式在“已有锁（行）”与“新请求锁（列）”之间的兼容关系。

| 已有锁 \ 新请求锁 | Gap Lock | Insert Intention Lock | Record Lock（同记录） | Next-Key Lock（同区间） |
| --- | --- | --- | --- | --- |
| Gap Lock | 兼容 | 冲突（阻塞） | 兼容（不锁记录） | 仅间隙部分兼容 |
| Insert Intention Lock | 兼容 | 兼容 | 兼容 | 兼容 |
| Record Lock（X） | 兼容 | 兼容 | 冲突（阻塞） | 冲突（右端点互斥） |
| Next-Key Lock（X） | 兼容 | 冲突（阻塞） | 冲突（右端点互斥） | 冲突（右端点互斥） |

“Gap 兼容 Gap”与“Gap 阻塞 Insert Intention”叠加，使得两个并发事务极易先共同持隙、再互等插入。

### 6.2 典型双事务死锁时序推导

业务中常见的“先当前读判空（或先 `DELETE`），再 `INSERT`”写法正是高发诱因。假设事务 T1 与 T2 同时操作落于 `(10, 15)` 空洞内的 `id = 12` 与 `id = 13`，死锁演化如下。

```mermaid
sequenceDiagram
    participant T1 as "事务 T1 (id=12)"
    participant DB as "InnoDB 锁管理器"
    participant T2 as "事务 T2 (id=13)"
    T1->>DB: "SELECT ... WHERE id=12 FOR UPDATE"
    DB-->>T1: "授予 Gap Lock (10, 15)"
    T2->>DB: "SELECT ... WHERE id=13 FOR UPDATE"
    DB-->>T2: "Gap 兼容，授予 Gap Lock (10, 15)"
    T1->>DB: "INSERT id=12 (申请 Insert Intention)"
    DB-->>T1: "被 T2 Gap Lock 阻塞"
    T2->>DB: "INSERT id=13 (申请 Insert Intention)"
    DB-->>T2: "被 T1 Gap Lock 阻塞，触发死锁回滚"
```

尽管 T1 与 T2 写入的主键完全不同，仍会形成循环等待并由引擎回滚其中之一，抛出 `ERROR 1213 (40001)`。

以一个假设模型进行概率推导演示：假设表中有 $G = 50$ 个活跃空洞间隙，并发请求在短事务窗口内均匀落入各间隙。当并发数 $N = 2$ 时，两事务撞入同一间隙的概率为 $1/50 = 2\%$。

当并发数升至 $N = 10$ 时，按近似公式 $P \approx 1 - \exp(-N(N-1)/(2G))$ 计算，至少有一对事务落入同一间隙的概率跃升至约 $1 - e^{-0.9} \approx 59.3\%$。该假设推导表明，间隙冲突风险会随并发度非线性放大。

## 七、锁信息实时观测与线上诊断工具链

理论推导必须与运行时视图相互印证。MySQL 8.0 已移除 `information_schema.INNODB_LOCKS`，统一改用 `performance_schema.data_locks` 与 `data_lock_waits`。

### 7.1 数据锁视图与锁模式解码

在事务未提交时，另开会话执行以下 SQL 即可直接观测持锁明细。

```sql
SELECT
  l.ENGINE_TRANSACTION_ID AS trx_id,
  l.OBJECT_NAME           AS tbl,
  l.INDEX_NAME            AS idx,
  l.LOCK_TYPE             AS ltype,
  l.LOCK_MODE             AS lmode,
  l.LOCK_STATUS           AS lstatus,
  l.LOCK_DATA             AS ldata
FROM performance_schema.data_locks l
WHERE l.OBJECT_NAME = 't_lock_demo'
ORDER BY l.ENGINE_TRANSACTION_ID, l.LOCK_TYPE, l.INDEX_NAME;
```

解读输出需结合四个关键字段：

- `LOCK_TYPE`：区分表级意向锁（`TABLE`）与行级锁（`RECORD`），分析区间时聚焦 `RECORD`。
- `INDEX_NAME`：标明锁挂载在 `PRIMARY` 还是具体二级索引上。
- `LOCK_MODE`：`X` / `S` 为临键锁，`X,REC_NOT_GAP` 为记录锁，`X,GAP` 为间隙锁，`X,GAP,INSERT_INTENTION` 为插入意向锁。
- `LOCK_DATA`：标明锁定位的索引键值（二级索引以 `键值, 主键` 展示，右端上界为 `supremum pseudo-record`）。结合前一条相邻记录即可还原完整区间。

### 7.2 事务等待链路与自动化采集

线上偶发死锁转瞬即逝，需开启 `innodb_print_all_deadlocks = ON` 将完整死锁图落盘至错误日志，并配合 `SHOW ENGINE INNODB STATUS\G` 复盘最近一次冲突。

在测试库批量校验 SQL 锁范围时，可用 Python 双连接脚本自动采集并安全回滚，避免人工操作遗留长事务。

```python
import pymysql

def inspect_sql_locks(conn_cfg: dict, target_sql: str, table_name: str):
    c1 = pymysql.connect(**conn_cfg, autocommit=False)
    c2 = pymysql.connect(**conn_cfg, autocommit=True)
    try:
        with c1.cursor() as cur1, c2.cursor() as cur2:
            cur1.execute("SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ")
            cur1.execute(target_sql)
            cur1.fetchall()
            cur2.execute(
                "SELECT INDEX_NAME, LOCK_MODE, LOCK_STATUS, LOCK_DATA "
                "FROM performance_schema.data_locks "
                "WHERE OBJECT_NAME = %s AND LOCK_TYPE = 'RECORD'",
                (table_name,),
            )
            return cur2.fetchall()
    finally:
        c1.rollback()
        c1.close()
        c2.close()
```

面向生产实例的锁观测基线可参考以下 YAML 配置结构（其中告警阈值为假设输入示例，实际部署需结合业务 RT 分布设定）。

```yaml
mysql_lock_observability:
  engine_parameters:
    transaction_isolation: "REPEATABLE-READ"
    innodb_deadlock_detect: "ON"
    innodb_print_all_deadlocks: "ON"
    innodb_lock_wait_timeout: 10
  performance_schema_consumers:
    - "events_statements_current"
    - "events_transactions_current"
  alert_thresholds_example:
    deadlocks_per_minute: 3
    lock_wait_sessions_count: 15
    max_trx_duration_seconds: 30
```

将 `innodb_lock_wait_timeout` 从默认 50 秒收敛至 5～15 秒并搭配应用层幂等重试，有助于在热点间隙阻塞时快速释放上游连接池资源。

## 八、并发优化策略与上线前检查清单

将锁区间推导转化为工程规范，需同时从 SQL 改写、事务拆分与隔离级别选型三个层面协同落地。

### 8.1 降低锁范围的工程治理原则

- **确保命中高选择性索引**：所有 `UPDATE`、`DELETE`、`FOR UPDATE` 须命中主键或唯一索引，杜绝全表扫描退化为全区间临键锁。
- **消除先查后插反模式**：对“不存在则写入”的逻辑，优先依靠唯一约束直接 `INSERT` 并捕获冲突异常，或审慎使用 `INSERT IGNORE`，避免前期空洞查询留下 Gap Lock。
- **拆分大范围批量写**：先通过普通快照读分页拉取主键集合，再按小批次（如每次 100～500 条）执行主键精确更新或删除，把长区间临键锁拆解为短周期主键记录锁。
- **固定加锁顺序与限流**：多行加锁时按主键升序排列以消除环路等待，范围拉取结合 `LIMIT` 截断冗余扫描。
- **慎用跨表锁定写入**：`INSERT INTO ... SELECT` 在可重复读与非 `ROW` Binlog 模式下会对源表加共享临键锁，大批量同步宜拆分为主键游标分批读取再写入。

### 8.2 可重复读与读已提交取舍

当高并发写入频繁遭遇间隙锁死锁时，常需权衡是否由可重复读（RR）切换为读已提交（RC）。RC 会关闭绝大多数间隙锁（仅外键与唯一键冲突检查保留），并在 Server 层过滤不满足条件的记录后提前释放行锁，显著提升并发写入能力。

但切换至 RC 的硬性前提是 `binlog_format = ROW`，因为 `STATEMENT` 格式缺少间隙锁保护会导致主从重放数据不一致。下表对比了两种隔离级别的关键差异。

| 对比维度 | 可重复读（REPEATABLE READ） | 读已提交（READ COMMITTED） |
| --- | --- | --- |
| 默认间隙锁与临键锁 | 开启，防护当前读幻读 | 基本关闭，仅外键与唯一检查保留 |
| Read View 生成时机 | 事务首次快照读生成并复用 | 每条普通 `SELECT` 独立重建 |
| 未命中过滤行锁释放 | 持有至事务结束释放 | Server 层过滤后提前释放 |
| Binlog 格式要求 | 支持 `ROW` / `MIXED` / `STATEMENT` | 必须为 `ROW` 格式 |
| 间隙死锁风险 | 较高（Gap + Insert Intention） | 显著降低，以记录锁竞争为主 |
| 典型适用场景 | 依赖事务内多次快照一致的对账报表 | 高并发短事务、热点插入联机系统 |

### 8.3 线上变更前锁风险检查清单

在发布涉及当前读与复杂写入的数据库变更前，应逐项核验：

- **执行计划检查**：通过 `EXPLAIN` 确认全部写语句与加锁读未退化为 `ALL` 全表扫描。
- **空洞加锁审查**：排查“先 `FOR UPDATE` / `DELETE` 不存在记录再 `INSERT`”的写法，评估间隙死锁风险。
- **目标版本实查**：在与线上同小版本的测试库中，用 `performance_schema.data_locks` 核实核心 SQL 的 `LOCK_MODE` 与 `LOCK_DATA`。
- **事务耗时边界**：确认持锁事务内不含远程 RPC、外部 I/O 或慢查询，压缩锁持有窗口。
- **死锁观测与重试**：核对 `innodb_print_all_deadlocks = ON`，并确保应用层对 `1213` 死锁与 `1205` 超时具备幂等重试与告警。
- **隔离级别前提校验**：若调整为 RC，须确认 `binlog_format = ROW` 且事务内不依赖可重复快照读语义。

综上，InnoDB 可重复读下的加锁推导可归纳为三条主线：以临键锁为基本单位、沿索引访问路径逐项加锁、按唯一性与命中状态执行退化。结合 `data_locks` 实查、消除空洞间隙死锁模式并合理权衡 RR 与 RC，可在保障一致性的同时维持稳定的并发吞吐能力。
