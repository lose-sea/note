# MySQL InnoDB Undo Log 与 Purge 机制解析：长事务膨胀与版本链回收

> 在 MySQL InnoDB 存储引擎中，Undo Log 不仅承担事务原子性回滚的职责，更是多版本并发控制（MVCC）得以运行的数据底座。当长事务阻塞 Purge 线程回收旧版本时，History List 会持续积压，进而引发 Undo 表空间膨胀与查询性能退化。

## 一、Undo 职责与表空间存储结构

事务执行期间对数据页的每一次修改，都需要同步记录可逆向恢复的旧值信息。InnoDB 通过 Undo Log 保存修改前的逻辑记录，使未提交事务具备回滚能力，同时为并发读事务提供历史版本快照。

### 1.1 原子回滚与多版本并发控制

Undo Log 本质上是逻辑日志，记录的是行记录修改前的反向操作语义，而非物理数据页的字节镜像。例如执行 `DELETE` 时，Undo 会记录一条反向 `INSERT` 所需的主键与标记信息；执行 `UPDATE` 时则记录被修改列的旧值。

当事务因异常中断或显式执行 `ROLLBACK` 时，InnoDB 依据回滚指针逆向读取该事务产生的全部 Undo 记录，将聚集索引与二级索引恢复至事务开始前状态。这种机制保障了 ACID 中的原子性。

在并发读写场景中，读操作无需等待写锁释放，而是借助 MVCC 读取指定时间点的历史版本。写事务生成的 Undo 记录串联成版本链，将读写冲突转化为版本链遍历。

| Undo 类型 | 触发 SQL 操作 | 所属物理位置 | 是否记录 Redo | 可回收时机 |
| --- | --- | --- | --- | --- |
| Insert Undo | INSERT 新行 | Undo 表空间 | 是 | 事务提交后立即释放 |
| Update Undo | UPDATE 与 DELETE | Undo 表空间 | 是 | 事务提交且无 Read View 引用 |
| Temp Undo | 临时表增删改 | 临时表空间 ibtmp1 | 否 | 会话断开或临时表销毁 |

### 1.2 回滚段与独立表空间演进

早期 MySQL 版本将 Undo Log 默认存放在系统表空间 `ibdata1` 中，一旦长事务导致 Undo 膨胀，`ibdata1` 文件体积便无法在线收缩。自 MySQL 5.6 支持独立 Undo 表空间起，历史版本与系统元数据实现了物理隔离。

在 MySQL 8.0 中，系统默认初始化 2 个独立 Undo 表空间（`undo_001` 与 `undo_002`），并支持通过 SQL 动态创建、停用与删除 Undo 表空间。全局默认配置 128 个回滚段（Rollback Segment），用于分散并发事务的写入竞争。

这 128 个回滚段按职责划分：第 0 号归属系统表空间，第 1 至 32 号服务临时表空间（`ibtmp1`），其余 95 个均匀分布于独立 Undo 表空间中。

### 1.3 Undo 页状态与空间复用

每个回滚段内部维护 1024 个 Undo Slot，每个槽位指向一个 Undo Segment 头部。当并发事务开启并首次修改数据时，InnoDB 会为其分配一个空闲槽位；若事务同时涉及临时表与普通表修改，还会分别占用不同的回滚段槽位。

Undo 页并非每次使用都触发磁盘新分配，而是遵循严格的状态流转。事务提交后，Insert Undo 页若未包含其他活跃记录即可直接回收；Update Undo 页则需等待 Purge 线程完成清理后，才能回归空闲链表供后续事务复用。

```mermaid
flowchart TD
    A["事务开启并修改行数据"] --> B["分配回滚段槽位与 Undo 页"]
    B --> C{"是否执行事务提交"}
    C -->|"回滚 ROLLBACK"| D["逆向应用 Undo 并释放槽位"]
    C -->|"提交 COMMIT"| E{"是否属于 Insert Undo"}
    E -->|"是"| F["直接释放或放入缓存池复用"]
    E -->|"否 (Update Undo)"| G["进入 History List 等待 Purge"]
    G --> H{"旧版本是否超出低水位线"}
    H -->|"否"| I["继续保留供 MVCC 读取"]
    H -->|"是"| J["Purge 清理并释放 Undo 页"]
```

## 二、行记录隐藏列与版本链构建

InnoDB 聚集索引的每一行数据除了业务定义的字段外，还包含由引擎自动维护的隐藏元数据列。正是这些隐藏列将分散在不同 Undo 页中的历史记录编织成单向链表。

### 2.1 三大隐藏列与回滚指针

在聚集索引记录中，InnoDB 默认维护 `DB_TRX_ID`（6 字节）与 `DB_ROLL_PTR`（7 字节）两个核心隐藏列。若表未显式定义主键且无非空唯一索引，引擎还会额外生成 6 字节的 `DB_ROW_ID` 作为隐式聚簇键。

`DB_TRX_ID` 记录最后一次插入或更新该行数据的事务 ID，事务 ID 按开启顺序全局单调递增。`DB_ROLL_PTR` 则是一个 7 字节物理指针，由表空间号、页号与页内偏移量编码而成，精准指向该行上一版本的 Undo 记录。

每次对同一行执行就地更新或标记删除时，当前数据页中的 `DB_TRX_ID` 会被替换为当前事务 ID，而新的 Undo 记录则把更新前的 `DB_TRX_ID` 与 `DB_ROLL_PTR` 一并保存，从而在逻辑上形成头插法的单向版本链。

```text
+-------------------------------------------------------+
| 聚集索引当前行: id=10, val='C', TRX_ID=108, ROLL_PTR  |
+---------------------------+---------------------------+
                            |
                            v
+-------------------------------------------------------+
| Undo 记录 V2: 旧值 val='B', TRX_ID=105, ROLL_PTR      |
+---------------------------+---------------------------+
                            |
                            v
+-------------------------------------------------------+
| Undo 记录 V1: 旧值 val='A', TRX_ID=101, ROLL_PTR=NULL |
+-------------------------------------------------------+
```

### 2.2 插入与更新记录结构差异

Insert Undo 记录仅包含插入行的主键值，不携带完整业务列旧值。因为插入之前该行并不存在，回滚时只需依据主键定位聚集索引并执行物理清除即可完成还原。

Update Undo 记录则需保存被修改列的旧值长度、列序号以及原始字节内容，同时保留更新前的 `DB_TRX_ID` 与 `DB_ROLL_PTR`。对于 `DELETE` 操作，InnoDB 在执行阶段仅将行头部的 `delete_mask` 标志位置为 1，同样生成 Update Undo 记录。

由于二级索引只存储索引列与主键值，不包含 `DB_TRX_ID` 与 `DB_ROLL_PTR`，当二级索引被修改时，InnoDB 只能将旧二级索引记录标记为删除并插入新记录。通过二级索引查询数据时，若发现页级最大事务 ID 超过可见边界，必须回表读取聚集索引再沿版本链验证。

### 2.3 长版本链遍历与查询退化

当热点行被高频更新且旧版本滞留时，普通 `SELECT` 快照读需顺着 `DB_ROLL_PTR` 逐跳重构历史值，直至命中可见版本。

若历史 Undo 页已被淘汰出 Buffer Pool，这一回溯过程将诱发大量随机磁盘读与 CPU 解析开销，使单行查询尾部延迟急剧上升。

同时，`COUNT(*)` 或范围扫描无法跳过尚未物理清理的 `delete_mask` 行，依然需要遍历这些逻辑已删记录，从而引发逻辑读放大。

## 三、快照读机制与可见性边界

Undo 版本链何时可以安全删除，完全取决于当前系统内所有活跃事务是否仍需读取这些历史版本。InnoDB 通过 Read View 对象精确界定每个事务的可见性窗口。

### 3.1 快照核心属性与生成时机

Read View 是事务执行一致性非锁定读（快照读）时在内存中生成的视图结构，内部包含四个关键状态字段，共同构成可见性判断的数学边界：

1. `m_ids`：生成 Read View 时刻，系统内处于活跃状态（未提交）的全部事务 ID 集合。
2. `m_up_limit_id`：`m_ids` 中的最小事务 ID；若当时无活跃事务，则等于 `m_low_limit_id`。
3. `m_low_limit_id`：生成 Read View 时刻，系统尚未分配的下一个事务 ID（即当前最大事务 ID 加 1）。
4. `m_creator_trx_id`：创建该 Read View 的当前事务自身 ID（只读事务通常为 0）。

判定某版本记录的 `trx_id` 是否可见时，规则非常明确：若 `trx_id == m_creator_trx_id` 或 `trx_id < m_up_limit_id`，则该版本在快照生成前已提交，直接可见；若 `trx_id >= m_low_limit_id`，说明属于快照之后开启的事务，必然不可见。

当 `trx_id` 落在 `[m_up_limit_id, m_low_limit_id)` 区间内时，引擎需检索 `m_ids` 列表：若在列表中，表示生成快照时该事务尚未提交，当前版本不可见，须继续沿 `DB_ROLL_PTR` 向上回溯；若不在列表中，说明该事务已在快照前提交，可以读取。

### 3.2 隔离级别对快照范围的影响

MySQL 默认隔离级别 `REPEATABLE READ` 与常见的 `READ COMMITTED` 在实现上的本质差异，并非底层锁机制的彻底改变，而是 Read View 的创建频率不同。

| 事务隔离级别 | Read View 生成时机 | 同一事务内多次查询结果 | 对 Purge 低水位线的阻塞风险 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| READ UNCOMMITTED | 不生成 Read View | 直接读最新未提交数据 | 无阻塞（仍需支持回滚） | 极少数统计估算场景 |
| READ COMMITTED | 每条 SELECT 语句前重建 | 可读到其他事务新提交行 | 仅在单条慢 SQL 执行期阻塞 | 互联网高并发在线业务 |
| REPEATABLE READ | 首次快照读时生成并复用 | 事务结束前读到同一快照 | 事务空闲期间仍持续阻塞回收 | 对账报表与一致性校验 |
| SERIALIZABLE | 隐式加共享锁替代纯快照 | 串行化强一致视图 | 锁等待风险高于 Undo 积压 | 极高一致性要求核心账务 |

在 `READ COMMITTED` 模式下，哪怕事务开启后长时间未提交，只要当前没有正在执行的查询语句，旧的 Read View 就会立即销毁，通常不会长期钉死 Purge 低水位线；但在 `REPEATABLE READ` 下，只要事务执行过一次普通 `SELECT` 且未结束，该快照就会持续存在。

```sql
-- 会话 A：开启 REPEATABLE READ 长事务并固定快照
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION WITH CONSISTENT SNAPSHOT;
SELECT balance FROM accounts WHERE id = 1001;
-- 此后即使会话 A 处于 Sleep 状态，其 Read View 仍阻塞后续版本回收

-- 会话 B：高频更新同一批记录，每次提交均产生新的 Undo 版本
UPDATE accounts SET balance = balance - 10 WHERE id = 1001;
COMMIT;
```

### 3.3 低水位线阻塞回收的原理

Read View 除了保存事务 ID 边界，还记录用于 Purge 排序的提交序号 `m_low_limit_no`（对应 `trx->no`）。

Purge 线程每轮清理前都会遍历全部活跃 Read View，取最小 `m_low_limit_no` 作为安全低水位线，大于或等于该水位线的 Undo 记录均不可回收。

因此，哪怕只读长事务自身不写任何数据，只要持有未关闭的 `REPEATABLE READ` 快照，也会将全库 Purge 水位线长期钉在历史时刻。

## 四、历史链表组织与 Purge 调度

事务提交并不意味着 Update Undo 记录立刻成为垃圾，而是需要经历入队、水位线比对、索引项清除与页空间释放等一系列后台协同步骤。

### 4.1 事务提交与历史链表入队

当一个执行过 `UPDATE` 或 `DELETE` 的事务提交时，InnoDB 会为其分配全局递增的提交序号 `trx->no`，并将该事务关联的 Update Undo Log 段挂载到对应回滚段的 `History List` 尾部。

`History List` 是严格按照事务提交顺序（`trx->no` 递增）组织的双向链表。由于并发事务提交顺序往往与开启顺序不一致，采用提交序号而非事务 ID 排序，才能保证 Purge 线程从链表头部顺序扫描时满足单调安全边界。

监控面板中常见的 `History list length`（简称 HLL），统计的正是全库所有回滚段中尚未被 Purge 线程清理的 Undo Log 事务节点总数。一个事务哪怕只更新一行记录，提交后也会使 HLL 增加 1。

### 4.2 协调线程与工作线程模型

为了避免单线程清理成为高并发写入的瓶颈，InnoDB 采用“1 个协调线程 + 多个工作线程”的异步 Purge 架构。协调线程（`srv_purge_coordinator_thread`）负责统筹全局水位线计算与任务分派。

在每轮调度周期内，协调线程首先构建当前全库最老的 Read View 视图副本，确定本轮可安全清理的 `trx->no` 上限。随后从各个回滚段的 `History List` 头部批量摘取符合条件的 Undo 记录，封装为多个任务批次分发给 Purge 工作线程。

多个工作线程（由 `innodb_purge_threads` 控制）并行解析 Undo 记录内容：针对包含 `delete_mask` 的记录或不再需要的二级索引旧版本，定位对应数据页并执行真正的物理删除；最后通知事务系统将该批 Undo 节点从 `History List` 中彻底摘除。

```yaml
# Kubernetes ConfigMap 中嵌入的 MySQL 8.0 Purge 关键参数配置示例
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-innodb-undo-config
data:
  my.cnf: |
    [mysqld]
    innodb_undo_log_truncate = ON
    innodb_max_undo_log_size = 2147483648
    innodb_purge_threads = 4
    innodb_purge_batch_size = 300
    innodb_purge_rseg_truncate_frequency = 128
```

### 4.3 批量清理与页空间复用

Purge 工作线程清除过期索引项后，协调线程按 `innodb_purge_batch_size`（默认 300 个 Undo 页）推进进度，并将无有效记录的页面从历史链表分离。

分离后的 Undo 页优先回归空闲页链表供后续事务覆写复用；仅当文件体积超出阈值且整块区间均已清理时，才触发在线表空间截断。

## 五、长事务引发 Undo 膨胀分析

Undo 表空间体积失控并非单一原因所致，在实际运行环境中，通常表现为逻辑读快照滞留、未提交写入缓冲与高并发吞吐过载三种典型路径。

### 5.1 读长事务引发的历史积压

最常见的膨胀诱因是未及时提交的只读事务，例如导出脚本或异常挂起连接在 `REPEATABLE READ` 下持有快照长期处于 `Sleep` 状态。

由于旧 Read View 持续存活，业务库每分钟产生的新 Update Undo 均无法进入页复用流程，导致 `History list length` 线性攀升，相关热点查询耗时同步抬升。

### 5.2 未提交大事务与回滚开销

未加分批限制的单条大事务（如清理数百万行历史记录）虽未进入 `History List`，却会长期占据回滚段大量 Undo 页，直至事务提交或回滚。

一旦此类大事务触发 `ROLLBACK` 或实例重启进入崩溃恢复，InnoDB 必须逐条逆向应用海量 Undo，持续消耗随机 I/O 并拖慢实例恢复。

### 5.3 高并发更新与批量删除叠加

即使系统内不存在持续数小时的长事务，当主库写入吞吐超过 Purge 工作线程的处理上限时，同样会出现结构性积压。典型触发条件包括：集中批量 `DELETE` 搭配高频二级索引更新，或底层磁盘 I/O 带宽已被脏页刷盘（Page Cleaner）占满。

每当修改操作涉及多列二级索引时，Purge 工作线程必须先扫描所有受影响的二级索引树，确认旧版本不再被任何快照引用后才能清理索引项，最后才清除聚集索引上的 `delete_mask` 行。二级索引数量越多，单条 Undo 记录的清理放大倍数就越高。

| 膨胀诱因分类 | 活跃事务列表特征 | History List 趋势 | 磁盘与内存典型表征 | 优先处置手段 |
| --- | --- | --- | --- | --- |
| 只读长事务挂起 | 存在长时间运行的空修改事务 | 持续线性暴涨 | Undo 文件膨胀、热点查询变慢 | 终止源端或清理超时读会话 |
| 未提交大事务 | 单事务 `trx_rows_modified` 极高 | 提交前不涨、提交后骤增 | 回滚段槽位紧张、I/O 飙高 | 禁止直接强杀，评估拆批改造 |
| Purge 吞吐不足 | 无明显超长单事务 | 业务高峰期锯齿状累积 | Undo 慢速增长、磁盘 IOPS 饱和 | 调大 `innodb_purge_threads` 与批大小 |
| 极端并发更新与删除 | 大量短事务高频交替提交 | 高位震荡难以回落 | 二级索引碎片化、逻辑读放大 | 精简冗余索引、错峰执行清理 |

## 六、历史链表监控与膨胀根因定位

针对 Undo 与 Purge 异常的排查，需要从状态计数、活跃事务快照以及增长速率三个维度建立可观测性基线，避免仅凭磁盘告警被动介入。

### 6.1 状态指标与动态视图查询

在 MySQL 8.0 中，无需解析大段文本日志即可通过 `information_schema.INNODB_METRICS` 实时获取 `trx_rseg_history_len` 计数，同时结合 `INNODB_TABLESPACES` 监控各 Undo 表空间的当前分配大小。

若需定位究竟是哪个会话阻断了低水位线推进，可将 `information_schema.INNODB_TRX` 与 `performance_schema.threads` 关联查询，重点检索事务开始时间最早、当前状态为空闲或慢查询的会话详情。

```sql
-- 查询当前 History List 长度与阻塞 Purge 的最老活跃事务
SELECT metric.count AS history_list_length
FROM information_schema.INNODB_METRICS metric
WHERE metric.name = 'trx_rseg_history_len';

SELECT t.trx_id, t.trx_state, t.trx_started,
       TIMESTAMPDIFF(SECOND, t.trx_started, NOW()) AS duration_sec,
       t.trx_rows_modified, p.PROCESSLIST_ID, p.PROCESSLIST_USER,
       p.PROCESSLIST_HOST, LEFT(p.PROCESSLIST_INFO, 120) AS current_sql
FROM information_schema.INNODB_TRX t
LEFT JOIN performance_schema.threads p ON t.trx_mysql_thread_id = p.PROCESSLIST_ID
ORDER BY t.trx_started ASC LIMIT 5;
```

### 6.2 阻塞回收事务的精准定位

在排查只读长事务时，部分连接池在执行完 `SELECT` 后处于 `Sleep` 状态，`PROCESSLIST_INFO` 字段为空，此时直接查看当前 SQL 无法还原问题源头。

通过开启 `performance_schema` 中的 `events_statements_history` 消费者，可以回溯该线程在当前事务生命周期内最近执行过的历史语句，从而精确定位是哪段业务代码或调度任务忘记提交事务。

同时，运维脚本可通过定期采集 `SHOW ENGINE INNODB STATUS` 中的 `TRANSACTIONS` 小节及文件系统 `undo_*` 体积变化，辅助判断积压是否仍在持续扩大。

```bash
#!/usr/bin/env bash
# 周期性采样 InnoDB History List 长度与 Undo 文件磁盘占用
MYSQL_CMD="mysql -NBe"

$MYSQL_CMD "SHOW ENGINE INNODB STATUS\G" | \
  awk '/History list length/ {print strftime("%Y-%m-%d %H:%M:%S"), $0}'

$MYSQL_CMD "SELECT TABLESPACE_NAME, ROUND(ALLOCATED_SIZE/1024/1024, 2) AS size_mb \
  FROM information_schema.FILES WHERE TABLESPACE_NAME LIKE '%undo%';"
```

### 6.3 膨胀速率与容量阈值推导

在规划容量基线与告警阈值前，可以通过假设参数对 Undo 积压速率进行定量推导，避免在极端流量下磁盘空间被瞬间耗尽。以下脚本基于假设的写入频率与单条记录大小演示膨胀预算计算。

假设业务库在高峰期每秒发生 4,000 次有效行更新或删除（假设平均每条 Update Undo 记录占 280 字节，对应每笔事务平均包含 2 次行修改），且存在一个持续阻塞 3,600 秒的 `REPEATABLE READ` 只读事务，则可推导出期间累计的 HLL 与新增 Undo 占用规模。

```python
# 以下参数均为用于容量推导演示的假设输入，不代表特定实例实测结果
writes_per_sec = 4000          # 假设每秒行修改次数
rows_per_trx = 2               # 假设平均每事务修改行数
avg_undo_bytes = 280           # 假设单行 Update Undo 占用字节数
blocked_seconds = 3600         # 假设长事务阻塞时长(秒)
page_overhead_ratio = 1.15     # 假设页头与碎片放大系数

total_writes = writes_per_sec * blocked_seconds
estimated_hll = total_writes // rows_per_trx
estimated_undo_gb = (total_writes * avg_undo_bytes * page_overhead_ratio) / (1024 ** 3)

print(f"假设阻塞 1 小时后预计积压 HLL: {estimated_hll:,}")
print(f"假设对应新增 Undo 空间需求: {estimated_undo_gb:.2f} GiB")
```

按上述假设输入计算，阻塞 1 小时将产生约 7,200,000 的 HLL 积压，新增 Undo 空间需求约为 4.32 GiB。在实际容量设计中，建议将 `History list length` 告警阈值按正常基线的可容忍延迟窗口分级设定，而非等待磁盘打满后被动处理。

## 七、Undo 空间截断与治理方案

当膨胀已经发生或需要从架构层面规避风险时，应综合运用自动截断参数、清理线程调优与业务层事务切分策略，构建全链路防线。

### 7.1 表空间自动截断触发条件

MySQL 8.0 默认开启独立 Undo 表空间自动截断（`innodb_undo_log_truncate = ON`）。要使某一个 Undo 表空间真正触发在线收缩，必须同时满足三个前置条件：

1. 当前实例至少存在 2 个处于 `ACTIVE` 状态的独立 Undo 表空间，以确保其中一个被标记为停用截断时，其余表空间仍可承接新事务写入。
2. 该 Undo 表空间的物理文件大小已经超过 `innodb_max_undo_log_size` 设定的上限（默认 1 GiB）。
3. 经过 Purge 清理后，该表空间内的所有回滚段均已清空或不再包含活跃事务及历史未清理记录。

当满足上述条件且 Purge 线程运行次数达到 `innodb_purge_rseg_truncate_frequency`（默认 128 次）检查周期时，InnoDB 会短暂锁定该 Undo 表空间，将其重建回初始大小（通常为 10 MiB 到 16 MiB）后重新激活。在此期间会同步执行一次检查点（Checkpoint），可能引起瞬时轻微 I/O 抖动。

### 7.2 清理线程与批大小调优

若实例配置了高规格 NVMe SSD 且写入并发极高，默认参数可能不足以消化突增的更新流量，可通过合理调整 Purge 并行度与吞吐参数提升回收效率。

| 核心参数名称 | MySQL 8.0 默认值 | 推荐调优方向 | 调节权衡与边界注意事项 |
| --- | --- | --- | --- |
| `innodb_undo_log_truncate` | `ON` | 保持开启 | 开启后配合多 Undo 表空间方能自动回收磁盘空间 |
| `innodb_max_undo_log_size` | `1073741824` (1 GiB) | 依据磁盘按 1~4 GiB 设置 | 过小会导致频繁触发 Truncate 检查点引起抖动 |
| `innodb_purge_threads` | `4` | 多核高并发可调至 4~8 | 受限于磁盘随机 IOPS，盲目调高会加剧内部锁争用 |
| `innodb_purge_batch_size` | `300` | 积压追赶期可调至 600~1000 | 增大单批页数可加快追赶，但单轮占用 Buffer Pool 增加 |
| `innodb_purge_rseg_truncate_frequency` | `128` | 急需释放空间时可临时调低至 32 | 数值越小检查越频密，日常高负载环境不建议设为 1 |

为了确保异常膨胀发生前能被监控系统捕获，建议在可观测平台配置多级 JSON 告警规则，针对 HLL、表空间占用与长事务运行时长建立联动告警。

```json
{
  "alert_group": "mysql_innodb_undo_purge",
  "rules": [
    {
      "metric": "innodb_history_list_length",
      "warning_threshold": 100000,
      "critical_threshold": 1000000,
      "for_duration": "5m"
    },
    {
      "metric": "innodb_undo_tablespace_bytes",
      "warning_threshold": 4294967296,
      "critical_threshold": 10737418240
    },
    {
      "metric": "innodb_longest_trx_seconds",
      "warning_threshold": 300,
      "critical_threshold": 1800
    }
  ]
}
```

### 7.3 大事务拆分与事务超时治理

参数调优只能提升后台回收吞吐，无法解除长事务对低水位线的锁定。批量数据清理或迁移任务应按主键范围分批提交，单批控制在 1,000 至 5,000 行之间。

只读分析或易发生连接泄漏的应用应避免直连事务主库；若必须接入，可将读会话隔离级别降级为 `READ COMMITTED`，或路由至只读副本。

数据库侧还可配合 `wait_timeout` 超时回收异常空闲会话，必要时通过 MySQL 8.0 原生 DDL 在线增删独立 Undo 表空间。

```sql
-- 将批量删除改造为按主键游标分批执行，避免单事务产生巨量 Undo
DELETE FROM order_archive_log
WHERE id > 100000 AND id <= 105000 AND created_at < '2025-01-01';

-- MySQL 8.0.14+ 在线新增与停用独立 Undo 表空间示例
CREATE UNDO TABLESPACE undo_003 ADD DATAFILE 'undo_003.ibu';
SELECT TABLESPACE_NAME, FILE_NAME, STATE FROM information_schema.INNODB_TABLESPACES
WHERE SPACE_TYPE = 'Undo';
-- 停用并回收多余表空间（需等待 STATE 变为 empty 后再 DROP）
ALTER UNDO TABLESPACE undo_003 SET INACTIVE;
```

## 八、核心技术总结与上线检查清单

深入理解 Undo Log 的结构流转、Read View 的低水位约束以及 Purge 线程的协同机制，有助于在数据库架构设计与日常运维中提前阻断版本链失控风险。

### 8.1 关键机制与容量核心要点

1. **职责分离机制**：Insert Undo 仅服务事务回滚，提交即可释放；Update Undo 需同时支持回滚与 MVCC 版本链构建，必须等待所有早期 Read View 退出后方能被 Purge 清理。
2. **水位线核心约束**：`REPEATABLE READ` 下首次快照读生成的 Read View 会持续存活至事务结束，即使是不修改任何数据的只读事务，也会阻塞全库 `History List` 的清理推进。
3. **存储与截断前提**：独立 Undo 表空间通过页复用维持日常稳态，仅当数量不少于 2 个、文件体积超出 `innodb_max_undo_log_size` 且内部无活跃或未清理版本时，才触发自动截断收缩。
4. **性能双刃剑效应**：Undo 膨胀不仅消耗磁盘空间，更会拉长聚集索引回溯链条，同时导致二级索引覆盖失效与逻辑已删记录的全表扫描放大。

### 8.2 生产环境上线前检查清单

1. 核查集群核心配置：`innodb_undo_log_truncate` 确认为 `ON`，至少存在 2 个活跃独立 Undo 表空间，且根据磁盘容量合理设定 `innodb_max_undo_log_size`。
2. 评估隔离级别选型：非强一致性校验类在线交易服务，优先评估采用 `READ COMMITTED`，减少空闲长连接持有全局旧快照的概率。
3. 审查批量作业规范：所有历史数据归档、全表状态刷洗脚本均已完成主键分片改造，单事务修改行数严格控制在数千行以内。
4. 完善监控告警体系：已接入 `trx_rseg_history_len`、`INNODB_TABLESPACES` Undo 体积及 `INNODB_TRX` 最长活跃事务时长三项核心监控指标并设置分级阈值。
5. 制定长事务应急预案：明确出现未提交大事务时禁止盲目重启或随意强杀引发漫长回滚恢复，优先排查源端只读阻塞会话与从库切换预案。
