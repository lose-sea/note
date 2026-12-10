# MySQL InnoDB MVCC 深度拆解：隐藏列、Undo 版本链、ReadView 机制与幻读边界全解析

> 面试问“MVCC 怎么实现”，多数人都能背出“隐藏列 + Undo Log + ReadView”；
> 但追问“二级索引没有 `DB_TRX_ID`，覆盖索引怎么走 MVCC？”或“RR 下为什么仍能复现幻读？”，往往瞬间卡壳。
>
> 本文从 InnoDB 行记录物理布局讲起，拆透 Undo 版本链、ReadView 四条判定法则、RC/RR 差异、幻读边界与长事务雪崩排查，最后给出一份生产选型与巡检清单。

## 一、读写冲突的根本矛盾：为什么不能全靠加锁，MVCC 到底解决了什么问题

并发事务访问同一行数据只有三种场景：**读-读**（无冲突）、**写-写**（必须加排他锁 X 锁串行化，防止脏写与更新丢失），以及最棘手的**读-写 / 写-读**冲突。

传统严格两阶段锁（2PL）靠“读加共享锁 S、写加排他锁 X”兜底，S 锁与 X 锁互斥。但在高并发 OLTP 业务里，一旦一条统计查询扫到订单表并持有 S 锁，所有扣库存、改状态的写请求全被阻塞；反过来，写事务持 X 锁期间，所有普通读也得原地干等，吞吐量瞬间跌穿。

**MVCC（多版本并发控制）**的解法是**以空间换时间**：写操作不覆盖历史真相，而是把旧版本记入 Undo Log 形成版本链；普通 `SELECT` 完全不加锁，而是生成一个轻量级时间视图 **ReadView**，顺着版本链读取“对我而言已提交且最新”的历史快照。这就是 InnoDB 的**非锁定一致性读（Consistent Nonlocking Read）**——真正实现**读不阻塞写、写不阻塞读**。

注意，并非所有隔离级别都使用 MVCC：

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 是否用 ReadView | 底层读取策略 |
|---|---|---|---|---|---|
| **RU（读未提交）** | 可能 | 可能 | 可能 | 否 | 直接读最新行记录，不管是否提交 |
| **RC（读已提交）** | 否 | 可能 | 可能 | **是** | **每条普通 `SELECT`** 重建 ReadView |
| **RR（可重复读）** | 否 | 否 | 边界可现 | **是** | **首条普通 `SELECT`** 建 ReadView 并全程复用 |
| **Serializable** | 否 | 否 | 否 | 否 | 普通 `SELECT` 退化为 `FOR SHARE` 加锁读 |

整套机制可压缩为一句话：**隐藏列给行打上版本身份证与回溯指针，Undo Log 保存历史肉身，ReadView 在并发时刻当可见性裁判**。

## 二、InnoDB 行记录里的三个隐藏字段：`DB_TRX_ID`、`DB_ROLL_PTR` 与 `DB_ROW_ID`

在 InnoDB 聚簇索引叶子节点中，每条行记录（Compact / Dynamic 格式）的物理布局为：`变长字段长度列表 | NULL 标志位 | 记录头（5B）| 主键列 | DB_TRX_ID（6B）| DB_ROLL_PTR（7B）| 其余业务列`。

| 隐藏字段 | 长度 | 是否必然存在 | 核心职责 |
|---|---|---|---|
| **`DB_TRX_ID`** | 6B | 必然存在 | 记录最近一次插入、修改或逻辑删除该行的事务 ID |
| **`DB_ROLL_PTR`** | 7B | 必然存在 | 回滚指针，指向该行在 Undo Log 中的上一个历史版本 |
| **`DB_ROW_ID`** | 6B | 按需生成 | 无显式主键且无非空唯一索引时，自动生成的隐藏聚簇键 |

### 2.1 `DB_TRX_ID`：删除也是修改，只读事务不分配真 ID

InnoDB 的 `DELETE` 并非立刻物理擦除行，而是把记录头里的 `deleted_flag` 置为 `1`（Delete Mark），并把 `DB_TRX_ID` 改写为删除事务的 ID，以便其他活跃事务继续回溯旧快照。另外，自 MySQL 5.6 起，纯只读事务执行 `BEGIN` 后不会抢占全局锁去分配真实递增的 `trx_id`（ReadView 中表现为 `0`）；**只有事务首次真正写 InnoDB 表时，才会分配正式的全局递增 `trx_id`**。

### 2.2 `DB_ROLL_PTR`：7 字节拆出精准物理坐标

这 56 bit 由四段位域组成：`1 bit is_insert`（区分 Insert/Update Undo）+ `7 bit rseg_id`（回滚段号）+ `32 bit page_no`（Undo 页号）+ `16 bit page_offset`（页内偏移）。当前版本不可见时，InnoDB 靠这 7 字节直接跳到对应 Undo 页的精确偏移，无需任何索引查找。

### 2.3 `DB_ROW_ID`：为什么生产建表必须显式定义主键

聚簇索引按“显式主键 → 第一个全列 `NOT NULL` 的唯一索引 → 隐藏 `DB_ROW_ID`”三级兜底。隐藏 `DB_ROW_ID` 存在两大隐患：一是全实例无主键表**共用全局 `dict_sys.row_id` 序列**，高并发写入会争抢全局互斥锁；二是 48 位耗尽后会从 `0` 回绕并**静默覆盖旧行**。因此生产规范必须显式建自增或有序主键。

### 2.4 进阶深坑：二级索引没有隐藏列，覆盖索引怎么走 MVCC？

`DB_TRX_ID` 和 `DB_ROLL_PTR` **只存在聚簇索引中**，二级索引叶子节点只存“索引列 + 主键”。查询走覆盖索引时，InnoDB 依赖二级索引页头（Page Header）里的 **`PAGE_MAX_TRX_ID`**（记录修改过该页任意记录的最大事务 ID）：
- 若 **`PAGE_MAX_TRX_ID < ReadView.min_trx_id`**：说明整页所有改动都在当前活跃事务开启前已提交，整页必然可见，覆盖索引直接返回；
- 若 **`PAGE_MAX_TRX_ID >= ReadView.min_trx_id`**：无法在页级判定单行可见性，InnoDB 必须**放弃纯索引扫描，拿主键强制回表查聚簇索引的 `DB_TRX_ID` 与 Undo 版本链**。

这也是线上热点表一旦叠加长事务，原本极快的覆盖索引查询突然大量回表、延迟飙升的底层原因。

## 三、Undo Log 与多版本链：INSERT/UPDATE/DELETE 如何串联“历史时间线”

InnoDB 将 Undo Log 严格分为两类，回收生命周期完全不同：
- **Insert Undo Log**：仅用于 `INSERT` 回滚（记录新行主键）。新行在提交前对其他事务本就不可见，因此**事务 `COMMIT` 后可立即丢弃**，不参与 MVCC。
- **Update Undo Log**：用于 `UPDATE` 和 `DELETE`。即使事务已提交，更早开启的活跃事务仍可能需要通过它读旧值，因此提交后不能立即删除，而是挂入回滚段的 **History List**，等待后台 Purge 线程异步清理。

不同写操作构造版本链的方式各有门道：
- **非主键 `UPDATE`**：原位置放得下时做原地更新（In-place Update），先把被改列的旧值、主键以及旧 `DB_TRX_ID` / `DB_ROLL_PTR` 写入 Update Undo，再覆写聚簇索引行并把 `DB_ROLL_PTR` 指向该 Undo；若长度膨胀放不下，则转成标记删除旧行加插入新行。
- **主键 `UPDATE`**：聚簇索引按主键有序，无法原地修改，拆分为“原主键行 Delete Mark + 新主键行 Insert”。
- **`DELETE`**：写一条 `TRX_UNDO_DEL_MARK_REC` 类型的 Update Undo，将当前行 `deleted_flag` 置 `1` 并推进 `DB_TRX_ID` 与 `DB_ROLL_PTR`。

注意：**Update Undo 是增量存储（Delta）**，并非把整行所有列完整拷贝一份。读事务若要回溯到 10 个版本前，必须从聚簇索引表头出发，沿 `DB_ROLL_PTR` 逐跳应用 10 次增量补丁把旧行拼出来。

假设 `id=1001` 由事务 `80` 插入（`Alice, bal=500`），后被事务 `100` 改为 `400`，事务 `105` 改为 `300`，事务 `112` 删除，版本链形态如下：

```text
[聚簇索引当前行] id=1001 | bal=300 | del=1 | trx=112 | roll_ptr --+
                                                                  v
[Update Undo #3] DEL_MARK (old_del=0)      | old_trx=105 | ptr --+
                                                                 v
[Update Undo #2] diff: bal 400 -> 300      | old_trx=100 | ptr --+
                                                                 v
[Update Undo #1] diff: bal 500 -> 400      | old_trx=80  | ptr -> NULL
```

链表永远保持**表头最新、表尾最旧**。版本链越长，回溯的 CPU 与逻辑读成本就越呈线性恶化。

## 四、ReadView 核心数据结构与四条可见性判断法则

ReadView 绝不是把表数据复制一份放内存，而是一个仅几百字节的轻量级内存对象（源码位于 `read0types.h`），记录拍照瞬间系统内所有“已开启、未提交”的活跃读写事务快照。核心仅四个字段：

| 常用名称 | InnoDB 源码名 | 准确含义 | 避坑要点 |
|---|---|---|---|
| **`m_ids`** | `m_ids` | 拍照瞬间所有活跃未提交的读写事务 ID 列表 | 纯只读事务无真 ID，不在其中 |
| **`min_trx_id`** | `m_up_limit_id` | `m_ids` 最小值（空则等于 `max_trx_id`） | 低水位：小于它的事务必已提交 |
| **`max_trx_id`** | `m_low_limit_id` | 系统**下一个待分配**的事务 ID | **不是 `m_ids` 最大值！**是 `max_assigned + 1` |
| **`creator_trx_id`** | `m_creator_trx_id` | 创建该 ReadView 的本事务 ID | 本事务未写过数据时为 `0` |

顺带提示一个著名的源码命名反直觉：InnoDB 把**最小**活跃 ID 叫 `m_up_limit_id`（可见区上界），把**下一个待分配** ID 叫 `m_low_limit_id`（不可见区下界）。另需牢记 `max_trx_id` 的边界——若 `100`、`102` 活跃而 `103` 已提交，则 `m_ids=[100,102]`，但 `max_trx_id = 104`，这样 `103` 落入中间区间且不在 `m_ids` 中，才会被正确判为可见。

把 `trx_id` 时间轴摊开，可见区间一目了然：

```text
  已提交区            并发混合区（查 m_ids）              未来事务区
--------------|------------------------------|-----------------------> trx_id
 < min_trx_id min_trx_id                max_trx_id   >= max_trx_id
 【必然可见】   [在 m_ids: 不可见 / 不在: 可见]       【必然不可见】
```

访问某行时，InnoDB 从聚簇索引表头取出 `trx_id = DB_TRX_ID`，严格按以下**四条法则**顺序判断：
1. **`trx_id == creator_trx_id`**：自己修改的版本，**直接可见**。
2. **`trx_id < min_trx_id`**：生成快照前早已提交，**直接可见**。
3. **`trx_id >= max_trx_id`**：快照生成后才开启的未来事务，**不可见**，沿 `DB_ROLL_PTR` 查上一版。
4. **`min_trx_id <= trx_id < max_trx_id`**：在 `m_ids` 中二分查找：
   - **在 `m_ids` 中**：拍照时仍未提交，**不可见**，继续沿链回溯；
   - **不在 `m_ids` 中**：拍照前已提交，**可见**，停止回溯。

**两个收尾边界**：若命中的可见版本带有 `deleted_flag == 1`，表示该行在快照前已删除，不返回；若顺链走到 `NULL` 仍无可见版本，表示该行当时尚未插入，同样不返回。

### 4.1 数值逐步推演

假设事务 `105` 生成 ReadView：`m_ids = [100, 105]`，`min_trx_id = 100`，`max_trx_id = 108`，`creator_trx_id = 105`（`95`、`106` 已提交，`109` 后开启）。某行版本链为 `[109:'D'] -> [106:'C'] -> [100:'B'] -> [95:'A']`：
- 查 `109`：`109 >= 108`，不可见，跳下一版；
- 查 `106`：落入 `[100, 108)` 且**不在 `m_ids`** 中，判定**可见**，直接返回 `'C'`。

若没有 `106` 这一版（链为 `[109:'D'] -> [100:'B'] -> [95:'A']`）：`109` 不可见 → `100` 落入区间且**在 `m_ids` 中**，不可见 → 跳到 `95 < 100`，命中法则二，返回 `'A'`。全程零加锁，纯内存比对完成多版本时间切片。

## 五、RC 与 RR 的本质差异：只差一个“生成时机”的完整双事务演练

RC（读已提交）与 RR（可重复读）共用完全相同的隐藏列、Undo 链与四条可见性法则，**唯一的核心差异是 ReadView 的生成时机**：
- **RC（语句级快照）**：**每次执行普通 `SELECT` 都新建一个 ReadView**。外部事务一旦 `COMMIT`，就会从下一次 `SELECT` 的 `m_ids` 中消失，因而立刻可读到最新提交值。
- **RR（事务级快照）**：**仅在事务内第一条普通 `SELECT` 时生成 ReadView，此后全程复用**。裁判标尺始终不变，外部再怎么提交，本事务的快照读结果始终一致。

必须澄清一个高频误区：**`BEGIN / START TRANSACTION` 不会立即创建 ReadView**，创建动作被延迟到首条普通 `SELECT` 执行瞬间。若想在开事务刹那立刻钉死快照点，需显式使用 `START TRANSACTION WITH CONSISTENT SNAPSHOT`——这正是 `mysqldump --single-transaction` 实现跨表一致备份的原理。

看一组三事务并发时序（初始 `accounts(id=1, balance=1000, DB_TRX_ID=50)`）：

```sql
-- T1: 事务 A (未写, creator=0)     | 事务 B (trx=101)              | 事务 C (trx=102)
BEGIN;                             | BEGIN;                        | BEGIN;
                                   | UPDATE accounts SET balance=800 WHERE id=1;
-- T2: A 首次快照读 (Q1) -> m_ids=[101], min=101, max=102
SELECT balance FROM accounts WHERE id = 1;  -- 101不可见 -> 回溯50 -> RC与RR均读到 1000

-- T3: B 提交，C 修改但不提交
                                   | COMMIT;                       | UPDATE accounts SET balance=600 WHERE id=1;
-- T4: A 第二次快照读 (Q2)
SELECT balance FROM accounts WHERE id = 1;
-- 【RR】复用 T2 ReadView(m_ids=[101], max=102): 102>=102不可见, 101在m_ids -> 仍读 1000
-- 【RC】新建 ReadView(m_ids=[102], min=102, max=103): 102不可见, 101<102 -> 读到 800
```

若 `T5` 事务 C 也 `COMMIT`，`T6` 事务 A 第三次查询（Q3）：RR 依然复用 `T2` 视图，102 与 101 仍不可见，稳稳返回 `1000`；RC 重建视图后 `m_ids=[]`、`min=max=103`，`102 < 103` 可见，立刻读到 `600`。

## 六、快照读 vs 当前读，以及 RR 下“为什么有时还是会遇到幻读”

“InnoDB 的 RR 到底有没有彻底解决幻读？”准确答案是：**MVCC 解决了纯快照读的幻读，Next-Key Lock（临键锁）解决了纯当前读的幻读；但同一事务内混用“快照读 + 当前读”时，RR 依然会出现幻读。**

先划清两种读法的边界：
- **快照读**：普通不加锁 `SELECT`，走 ReadView 读历史版本，不加行锁。
- **当前读**：`SELECT ... FOR UPDATE / FOR SHARE` 以及所有写语句 `INSERT / UPDATE / DELETE`。它们必须跳过 ReadView，直接读取**最新已提交版本并加锁**——因为如果 `UPDATE` 敢基于旧快照修改，就会把别人刚提交的变更直接覆盖掉，引发严重的更新丢失。

正是由于写操作和加锁读会穿透 ReadView，以下两个边界场景会在 RR 下真实触发幻读：

### 6.1 边界案例一：`UPDATE` 穿透快照，“凭空多出一行”

假设 `orders` 表初始只有 1 条 `user_id = 10` 的记录（`id = 101, status = 1`），事务 A、B 均在 RR 下运行：
1. **T1（事务 A）**：执行 `SELECT * FROM orders WHERE user_id = 10;`（快照读），生成 ReadView（`max_trx_id = 201`），返回 **1 行**（`id = 101`）。
2. **T2（事务 B，trx=201）**：插入 `(id=102, user_id=10, status=1)` 并 `COMMIT`。因事务 A 的 T1 未加间隙锁，插入顺利完成。
3. **T3（事务 A）**：再次普通 `SELECT`，因 `201 >= max_trx_id`，MVCC 挡住了新行，仍返回 **1 行**。
4. **T4（事务 A）**：执行 `UPDATE orders SET status = 2 WHERE user_id = 10;`。**`UPDATE` 是当前读**，它读到并更新了 `id = 101` 和 `id = 102` 两行，关键在于它把 `id = 102` 的 `DB_TRX_ID` 改写成了**事务 A 自己的 `creator_trx_id`**！
5. **T5（事务 A）**：再次普通 `SELECT`。虽仍复用 T1 的老 ReadView，但扫到 `id = 102` 时发现 `DB_TRX_ID == creator_trx_id`，命中法则一（自己改的自己见）！结果集瞬间变成 **2 行**——幻影行凭空出现了。

### 6.2 边界案例二：先快照读、后 `FOR UPDATE` 当前读

若事务 A 先做普通范围 `SELECT`（不加锁），事务 B 趁机在范围内插入新行并提交，接着事务 A 执行 `SELECT ... FOR UPDATE` 切到当前读，新提交的行会立刻暴露在结果集中。

### 6.3 工程防幻读准则：别混用，开局直接当前读

如果事务 A 在 T1 开局就执行 `SELECT * FROM orders WHERE user_id = 10 FOR UPDATE;`（`user_id` 有索引），RR 下的 **Next-Key Lock（记录锁 + 间隙锁）** 会立刻锁死对应索引区间，事务 B 在 T2 申请插入意向锁时会被直接阻塞，从根源消灭幻读。业务防并发重复插入切忌“先普通 `SELECT` 再写”，要么开局直接 `FOR UPDATE` 锁区间，要么靠数据库**唯一索引**做幂等兜底。

## 七、Undo 版本链的回收与线上隐患：Purge 线程与长事务雪崩

Undo 版本链不能无限膨胀，后台清理靠 **Purge 线程（`innodb_purge_threads`）** 推进。它的工作非常纯粹：把已标记 `deleted_flag = 1` 且不再被任何事务需要的索引记录真正物理删除，并回收历史 Update Undo 页、降低 `History list length`。

Purge 线程的判定红线只有一条——盯紧全局活跃链表中**最老的那一个 ReadView（`oldest_view`）**。凡是小于最老 ReadView 水位的 Undo 版本，意味着现在和将来都不再有任何事务会读它，可以安全回收。反之，**哪怕全库跑着上万个毫秒短事务，只要混进一个 2 小时未提交且持有 ReadView 的长事务，最老水位就被钉死在 2 小时前，Purge 线程瞬间停摆！**

一旦 Purge 卡死叠加高频更新，生产库会爆发四重连锁雪崩：
1. **`History list length` 暴涨与磁盘告警**：待回收 Undo 队列从几十飙到数百万甚至上千万，独立 Undo 表空间持续膨胀且无法触发自动截断（`innodb_undo_log_truncate`）。
2. **Buffer Pool 被 Undo 页反客为主**：Undo 页同样缓存在 Buffer Pool 中，海量历史 Undo 会把热点业务数据页挤出内存，缓存命中率暴跌、磁盘读 IO 飙升。
3. **普通 `SELECT` 延迟雪崩**：热点行身后拖着数万个 Undo 节点，单次点查要连续回溯数万次 Delta，原本 0.2ms 的查询飙到几十毫秒，CPU 与逻辑读暴增百倍。
4. **覆盖索引大面积退化回表**：热点页的 `PAGE_MAX_TRX_ID` 不断推高，老事务被迫放弃覆盖索引、逐行回表遍历长版本链。

线上遭遇上述症状，立即用以下诊断 SQL 抓出元凶：

```sql
-- 1. 在 TRANSACTIONS 段查看 History list length（健康值一般 < 10000）
SHOW ENGINE INNODB STATUS\G

-- 2. 排查超过 60s 未提交的长事务及其来源连接与 SQL
SELECT t.trx_id, t.trx_state,
       TIMESTAMPDIFF(SECOND, t.trx_started, NOW()) AS duration_sec,
       t.trx_rows_locked, t.trx_rows_modified,
       p.ID AS conn_id, p.USER, p.HOST, p.COMMAND,
       IFNULL(t.trx_query, es.SQL_TEXT) AS last_sql
FROM information_schema.INNODB_TRX t
JOIN information_schema.PROCESSLIST p ON t.trx_mysql_thread_id = p.ID
LEFT JOIN performance_schema.threads th ON th.PROCESSLIST_ID = p.ID
LEFT JOIN performance_schema.events_statements_current es ON es.THREAD_ID = th.THREAD_ID
WHERE TIMESTAMPDIFF(SECOND, t.trx_started, NOW()) > 60
ORDER BY duration_sec DESC;
```

重点盯紧 **`p.COMMAND = 'Sleep'` 但 `t.trx_state = 'RUNNING'`** 的连接——常见于代码开启事务后调用外部 RPC 卡住，或异常分支漏写 `commit/rollback` 导致连接闲置回池。关联 `events_statements_current` 即可直接定位挂起前最后执行的 SQL。

## 八、生产隔离级别选型（互联网为什么普遍把 RR 改成 RC）与 MVCC 排查清单

InnoDB 默认是 RR，但绝大多数大型互联网公司的核心 OLTP 业务都会主动改成 **RC（Read Committed）**，核心动因有四点：

1. **大幅减少锁冲突与死锁**：RC 取消了绝大多数 Gap Lock 和 Next-Key Lock（仅外键与唯一键冲突检查仍需间隙锁），只锁命中行；且 `UPDATE / DELETE` 扫到不满足 `WHERE` 条件的行会在引擎层提前放锁，高并发范围更新下的死锁率可大幅下降。
2. **缩短 ReadView 生命周期，减轻长事务危害**：RC 下 ReadView 随单条语句结束而释放，即便事务中夹杂外部 RPC 调用耗时数秒，只要单条 SQL 够快，就不会像 RR 那样全程钉死最老水位卡死 Purge。
3. **更符合乐观锁与业务直觉**：业务常用“先查版本号再 CAS 更新”，RR 下重试查询仍读到过期旧快照容易死循环，而 RC 每次重查都能看到最新提交状态，与 Oracle、PostgreSQL 习惯一致。
4. **历史 Binlog 包袱已消除**：MySQL 早期选 RR 是因为 5.0 时代 `STATEMENT` 格式 Binlog 在 RC 下会引发主从不一致；如今生产全面标配 `binlog_format = ROW`，彻底消除了该隐患。

**什么场景仍应坚持 RR？** 财务日终对账、审计一致性报表，以及依赖 `mysqldump --single-transaction` 做逻辑全量备份的从库。

最后附上一份可直接落地的 **MVCC 生产巡检与治理清单**：

| 检查项 | 推荐基线 / 配置 | 异常处置与治理要点 |
|---|---|---|
| **History list length** | 常规 `< 10,000`；`> 100,000` 告警 | 查 `INNODB_TRX` 定位最老 ReadView，确认僵尸连接或慢报表后及时 `KILL` |
| **未提交长事务时长** | OLTP 告警阈值 `> 30s`，普通库 `> 60s` | 严禁事务内穿插 HTTP/RPC 调用、大循环或漏关事务 |
| **Undo 自动截断** | 独立 Undo 表空间，`innodb_undo_log_truncate = ON`，`innodb_max_undo_log_size = 1G~2G` | 防止偶发长事务把 Undo 文件撑爆后永久占死磁盘 |
| **Purge 线程数** | `innodb_purge_threads = 4`（高配写多库可调至 4～8） | 避免清理速度落后于高并发写入速率 |
| **显式主键规范** | 全库表强制声明显式自增/有序主键 | 规避隐藏 `DB_ROW_ID` 全局锁热点与 48 位回绕覆写 |
| **超时兜底策略** | 配置 `max_execution_time`、`wait_timeout` 及应用层事务超时 | 阻断失控查询或异常断连演变为僵尸长事务 |
| **隔离级别与 Binlog** | OLTP 确认 `READ-COMMITTED` + `binlog_format = ROW` | 强一致防幻读禁止混用快照读与当前读，改用开局 `FOR UPDATE` 或唯一键兜底 |

MVCC 并非黑魔法，而是数据库在吞吐量与一致性之间做出的经典工程平衡——**每行多付 13 字节隐藏列、一条 Undo 增量链和一个几百字节的 ReadView，换来了海量并发读写的零阻塞**。摸清二级索引 `PAGE_MAX_TRX_ID`、当前读穿透快照与最老 ReadView 卡死 Purge 这三条边界，才算真正吃透 InnoDB 的并发底座。
