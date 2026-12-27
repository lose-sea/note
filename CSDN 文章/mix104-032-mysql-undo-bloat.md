# MySQL Undo 表空间膨胀排查实战：长事务清理与自动截断

> 周日凌晨三点半，值班群突然炸出一条紧急告警：生产核心 MySQL 主库 250 GB NVMe 磁盘使用率飙到 88%，且每十分钟还在涨 1.5 GB。
> 我连上库一查，所有业务表加起来其实只有 46 GB，真正吃掉 94 GB 空间的竟然是两个平时不起眼的 `undo_001` 和 `undo_002` 文件。
> 更要命的是，`innodb_trx` 里看起来风平浪静，常规监控压根没亮灯。这篇文章把那次凌晨止血、源头追踪到自动截断治理的完整路径全部摊开。

## 一、磁盘爆满但业务表却并不大

在 MySQL 运维里，最让人后背发凉的不是业务表自然增长，而是磁盘空间莫名其妙被内部日志文件吞没。等到可用空间跌破 5%，实例随时可能只读挂起，连 `DROP TABLE` 都未必来得及。

### 1.1 告警现场与空间分布

那套主库运行在 MySQL 8.0.32 上，承载订单与账务混合读写，平时 QPS 在 3200 左右，业务数据目录常年稳定在 55 GB 上下。收到告警后，我第一时间登机排查物理文件大小分布，而没有盲目重启或清理。

```bash
# 查看数据目录下最大的目录与文件，确认空间被谁占满
df -h /var/lib/mysql
du -sh /var/lib/mysql/* | sort -hr | head -n 10
ls -lh /var/lib/mysql/undo_* /var/lib/mysql/ibtmp1 /var/lib/mysql/ibdata1
```

输出结果非常扎眼：`undo_001` 达到了 48 GB，`undo_002` 达到了 46 GB，两个文件合计占了 94 GB。而平时用来记录主从复制的 Binlog 只留了 18 GB，错误日志和慢查询日志加起来不到 2 GB。

再结合监控回溯，这两个 Undo 文件是在周六下午两点左右突然开始线性爬升的，一直持续了超过十三个小时，丝毫没有停下来的迹象。

### 1.2 为何不能直接删文件

每次遇到日志文件爆盘，总有新人会本能地想：`rm -f undo_002` 先腾出空间救命行不行？答案是绝对不行，甚至比磁盘写满还要致命。

在 InnoDB 存储引擎中，Undo Log 既负责未提交事务的原子回滚，也支撑其他并发事务的 MVCC 一致性读。直接删除正在打开的 Undo 文件，在 Linux 下不仅不会立刻释放磁盘空间（文件句柄仍被 `mysqld` 持有），而且一旦触发回滚或实例重启，会直接导致 InnoDB 崩溃无法启动，只能走全量备份恢复。

哪怕是临时表空间或 Binlog，也必须通过 SQL 或官方管理命令处理，**永远不要在文件系统层面手动删除任何 InnoDB 核心数据文件**。

## 二、Undo 与 Purge 回收原理

想要快速找到病根，必须先厘清一个关键问题：事务明明已经提交了，为什么它的 Undo Log 还是死活不回收，反而越积越大？

### 2.1 多版本链与快照读机制

MySQL 默认隔离级别是 `REPEATABLE READ`。当你执行一条 `SELECT` 时，InnoDB 会为当前事务创建一个 ReadView（读视图），里面记录了此刻所有尚未提交的活跃事务 ID，以及系统当前最大事务 ID。

后续只要其他并发会话频繁 `UPDATE` 或 `DELETE` 同一批热点行，InnoDB 就不能直接覆写旧值，而是必须把历史版本串在 Undo Log 链表里。这样那个持有老 ReadView 的会话下次再读取时，就能顺着版本链回溯到它开启查询那一刻的数据快照。

换句话说，**一个事务只要还占着旧的 ReadView，哪怕它自己一行数据都没改、只在那里发呆，全局所有在它之后产生的新 Undo Log 都没法被彻底清除。**

### 2.2 历史链表为何停滞

事务提交后，它对应的 Undo Log 会被放进 `History List`，等待后台 Purge 线程异步清理并释放对应的 Rollback Segment 页。只有当 `History List` 中最早的版本比系统中最老的活跃 ReadView 还要旧时，Purge 线程才会动手回收。

```mermaid
flowchart TD
    A[业务高频 UPDATE/DELETE] --> B[写入 Undo Log 形成版本链]
    B --> C{事务是否提交?}
    C -- 未提交 --> D[保留用于 ROLLBACK 禁止回收]
    C -- 已提交 --> E[进入 History List 等待 Purge]
    E --> F{是否存在更老的 ReadView?}
    F -- 是 --> G[Purge 被阻塞, History List 暴涨]
    F -- 否 --> H[Purge 线程回收页并标记可复用]
    G --> I[Undo 表空间持续扩容至爆盘]
```

这里还要区分两个容易混淆的概念：**「Undo 页复用」和「Undo 文件截断（Truncate）」**。当 Purge 追平进度后，文件里的空间会被标记为空闲并优先给新事务复用，但操作系统看到的 `.ibu` 文件体积并不会自动变小，除非满足了自动截断阈值且成功触发了 Truncate 操作。

## 三、五步定位阻断回收的源头会话

理清原理后，止血的关键动作就非常明确了：找出那个「钉死老 ReadView」或者「死活不提交」的罪魁祸首。

### 3.1 核对事务与长读视图

我先执行了一组核心诊断 SQL，同时检查活跃事务列表、`History List length` 以及 Undo 表空间的实时状态：

```sql
-- 1. 查看 History List 堆积长度（正常值应小于 10000）
SELECT NAME, COUNT, COMMENT
FROM information_schema.INNODB_METRICS
WHERE NAME = 'trx_rseg_history_len';

-- 2. 查看当前活跃时间最长的事务
SELECT trx_id, trx_state, trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS duration_s,
       trx_rows_modified, trx_mysql_thread_id, trx_query
FROM information_schema.INNODB_TRX
ORDER BY trx_started ASC
LIMIT 10;

-- 3. 查看 Undo 表空间大小与状态
SELECT TABLESPACE_NAME, FILE_SIZE / 1024 / 1024 AS size_mb, STATE
FROM information_schema.INNODB_TABLESPACES
WHERE TABLESPACE_NAME LIKE '%undo%';
```

查出来的结果让我倒吸一口凉气：`trx_rseg_history_len` 高达 **4180 万**！而在 `INNODB_TRX` 排名第一的记录居然已经运行了 **47820 秒**（超过 13 小时），`trx_rows_modified` 却是 0，`trx_query` 为 `NULL`！

正是因为很多人查问题时习惯加上 `WHERE trx_query IS NOT NULL` 过滤空闲连接，才完美漏掉了这个最致命的源头。一个开启了 `BEGIN` 执行完一条 `SELECT` 却忘记 `COMMIT` 的连接，在 `trx_query` 上显示就是空值。

### 3.2 排查 XA 与复制延迟

为了确认没有其他隐蔽元凶，我顺手把 XA 悬挂事务和关联客户端的最后一条 SQL 也一起捞了出来：

```sql
-- 反查该线程最近执行过的语句与来源客户端 IP
SELECT t.PROCESSLIST_ID, t.PROCESSLIST_USER, t.PROCESSLIST_HOST,
       t.PROCESSLIST_STATE, s.EVENT_NAME, s.SQL_TEXT
FROM performance_schema.threads t
LEFT JOIN performance_schema.events_statements_current s
  ON t.THREAD_ID = s.THREAD_ID
WHERE t.PROCESSLIST_ID = 884219;

-- 同时排查是否存在 PREPARED 状态的悬挂 XA 事务
XA RECOVER;
```

真相大白：会话 `884219` 来自一台 BI 离线报表机，周六下午跑了一个带显式事务包装的对账脚本，查完第一张表后被下游 Python 异常卡死在网络等待里，连接池配置既没有 `idle_in_transaction` 超时，也没有自动回滚。

除了这种只读长事务，线上还有几类常见的 Undo 膨胀元凶，排查时可以逐一对照：

| 元凶类型 | `trx_rows_modified` | `XA RECOVER` | 典型业务诱因 | 止血难度 |
| :--- | :--- | :--- | :--- | :--- |
| 空闲只读长事务 | 0（或极小） | 无记录 | 脚本 `BEGIN` 后异常挂起或人工客户端未提交 | 低，KILL 瞬间释放 |
| 大批量写入未分批 | 数百万级 | 无记录 | 一次性 `DELETE/UPDATE` 几千万行历史表 | 高，KILL 会触发长时间回滚 |
| 悬挂 XA 分布式事务 | > 0 | 有记录 | 两阶段提交失败且协调器失联 | 中，需核对上游后手工提交或回滚 |
| `mysqldump` 不当参数 | 0 | 无记录 | 业务高峰期带 `--single-transaction` 备份大库 | 中，需错峰或切物理备份 |
| Purge 线程算力不足 | 无明显异常 | 无记录 | 写入 QPS 远高于 Purge 回收速率 | 低，调大 Purge 线程与并发 |

## 四、止血清理与安全杀会话策略

找到会话 ID 之后，千万不要不看代价就直接 `KILL`。如果杀错了一个已经修改了 2000 万行的大写事务，MySQL 会立即进入漫长的 Rollback 阶段，Undo 空间不仅不会降，还会因为回滚抢锁把整个业务库拖死。

### 4.1 按代价评估终止顺序

我先核对了业务负责人确认会话 `884219` 确实是那台 BI 报表脚本，而且 `trx_rows_modified = 0`，这意味着终止它的回滚代价几乎为零。

不同场景下的处置顺序应当遵循「先低代价、再核对业务、最后保核心可用性」的原则：

```sql
-- 先看该连接与 InnoDB 当前状态，确认 History List 变化
SHOW ENGINE INNODB STATUS\G

-- 确认无修改行后终止源头会话（仅杀只读/异常挂起连接）
KILL CONNECTION 884219;

-- 动态调大回收批大小与 IO 能力加速追平（threads 为静态参数，需重启）
SET GLOBAL innodb_purge_batch_size = 1000;
SET GLOBAL innodb_io_capacity = 6000;
SET GLOBAL innodb_max_purge_lag_delay = 50000;
```

执行完 `KILL CONNECTION 884219` 不到两秒，连接断开，压在最底层的老 ReadView 终于被释放。随后我们每隔 30 秒看一次 `trx_rseg_history_len`，数字开始以每秒约 3.5 万条的速度往下掉，大概二十分钟后就回落到了 2000 以内。

需要特别留意的是，`innodb_purge_threads` 在 MySQL 8.0 中属于**静态参数**，修改后需要重启实例才能生效。

真正能在线动态调整并辅助加速回收的是 `innodb_purge_batch_size` 和 `innodb_io_capacity`。实战中我提前确认了当前实例已配好 4 个 Purge 线程，在线直接将批大小从 300 调到 1000、`innodb_io_capacity` 从 2000 临时拉到 6000，追平速度立刻快了近两倍。

### 4.2 大事务回滚期间护航

万一线上真撞上了「已经改了上千万行、正在执行大回滚」的硬骨头，千万记住**不要重启 MySQL**。重启之后 InnoDB 在 crash recovery 阶段还是会接着把这个未完成的大事务继续回滚完，白白多停机几十分钟甚至几个小时。

大事务回滚期间最稳妥的做法是：在监控上持续盯住 `trx_rows_modified` 的递减速度以估算剩余时间；同时适度限制非核心批量任务流量，把 NVMe IOPS 留给回滚与前台交易。

如果 Purge 长期追不上高压写入，可以临时关注 `innodb_max_purge_lag` 参数。它会在 `History List` 超过阈值时给前台 DML 增加微秒级背压延迟。

使用时一定要配合 `innodb_max_purge_lag_delay` 设上限（如 50 ms），避免反过来把核心下单接口拖超时。

## 五、Undo 自动截断机制与参数调优

`History List` 降下来之后，我去操作系统看了一眼文件大小：`undo_001` 和 `undo_002` 依然各自躺着 46 GB 以上！很多初次处理这类故障的同学都会在这里陷入恐慌，以为清理没生效。

### 5.1 核心截断阈值参数解读

其实这是因为自动截断（Undo Log Truncate）有一套独立触发条件。从 MySQL 8.0 开始，Undo 表空间默认独立出来，并支持在线自动截断回收磁盘空间，前提是相关开关和阈值配置得当。

下面是一份我在生产 OLTP 核心库上长期验证过的 `[mysqld]` 配置片段：

```ini
[mysqld]
innodb_undo_tablespaces = 2
innodb_undo_log_truncate = ON
innodb_max_undo_log_size = 1073741824
innodb_purge_rseg_truncate_frequency = 128
innodb_purge_threads = 4
innodb_purge_batch_size = 300
innodb_io_capacity = 2000
innodb_io_capacity_max = 4000
```

这几个参数各自的控制语义与调优建议可以对照下表：

| 参数名称 | MySQL 8.0 默认值 | 推荐生产值 | 参数作用与取舍说明 |
| :--- | :--- | :--- | :--- |
| `innodb_undo_log_truncate` | `ON` | `ON` | 开启 Undo 空间在线自动截断，必须开启 |
| `innodb_max_undo_log_size` | `1 GB` | `1 GB ～ 2 GB` | 单文件超过此阈值且空闲后触发截断；设太小会频繁抖动 |
| `innodb_purge_rseg_truncate_frequency` | `128` | `64 ～ 128` | 每执行多少次 Purge 检查一次截断；调小回收更快但略增 IO |
| `innodb_undo_tablespaces` | `2` | `2 ～ 4` | 独立 Undo 表空间数量；至少 2 个才能轮换截断不断写 |
| `innodb_purge_threads` | `4` | `4 ～ 8` | 后台回收线程数，高写多核库建议 8，需重启生效 |
| `innodb_purge_batch_size` | `300` | `500 ～ 1000` | 每轮 Purge 扫描的页数，高压库可适度调大加速 |

当时我们检查发现，那套主库的 `innodb_max_undo_log_size` 被历史初始化脚本误设成了 `16 GB` 以上，且 `innodb_purge_rseg_truncate_frequency` 保持在 128。调回 `1 GB` 并将检查频率临时改为 `32` 后，大约过了 4 分钟，错误日志里就打印出了 Undo 截断完成的提示。

再执行 `ls -lh /var/lib/mysql/undo_*`，两个文件已经稳稳缩回了 `16 MB` 左右，磁盘使用率瞬间从 88% 跌回 49%，凌晨四点半告警全面解除。

### 5.2 手工触发截断与风险

如果在紧急情况下，自动截断因为检查周期较长迟迟没有释放文件空间，MySQL 8.0.14+ 也允许管理员手动把某个独立的 Undo 表空间设为 `INACTIVE` 来强制触发截断：

```sql
-- 仅在 History List 已回落且至少有 2 个活跃 Undo 空间时执行
ALTER UNDO TABLESPACE innodb_undo_002 SET INACTIVE;
-- 等待状态变为 empty 后重新启用
ALTER UNDO TABLESPACE innodb_undo_002 SET ACTIVE;
```

操作前务必记住两条铁律：一是**永远不能把最后一个活跃的 Undo 表空间置为 `INACTIVE`**（系统会拒绝，至少保留 2 个）；二是如果磁盘剩余空间已经极低且 `History List` 还没消化完，强制截断会额外带来 Checkpoint 与刷盘开销，必须避开最高峰操作。

## 六、独立表空间迁移与架构隔离

如果你们线上还跑着更老的 MySQL 5.7 或历史上从 5.6 升级上来的实例，处理起来会更棘手，因为很多老库的 Undo Log 还混写在共享表空间 `ibdata1` 里。

### 6.1 区分系统与独立空间

不同版本的空间管理能力差异很大，千万不要拿 8.0 的经验硬套 5.7 老库：

| 对比维度 | Undo 混写在 `ibdata1` | MySQL 5.7 独立 Undo | MySQL 8.0 独立 Undo（默认） |
| :--- | :--- | :--- | :--- |
| 默认文件路径 | `ibdata1` 共享文件 | `undo001..undo003` | `undo_001`、`undo_002`（`.ibu`） |
| 支持自动截断 | 不支持（只能重建） | 需显式配置且 ≥2 个 | 默认开启自动截断 |
| 支持动态增减文件 | 不支持 | 不支持在线新增 | 支持 `CREATE/DROP UNDO TABLESPACE` |
| 膨胀后磁盘回收 | 必须逻辑导出重建 | 可触发 truncate 收缩 | 自动或手动 `SET INACTIVE` 收缩 |

对于仍在使用 `ibdata1` 的老库，一旦 Undo 膨胀把磁盘撑到几百 GB，唯一的根治路径是在维护窗口把业务数据逻辑导出或通过主从重建迁移到新初始化的 8.0 实例，提前把隐患拆掉。

### 6.2 在线重建与容量规划

在磁盘规划上，我建议把 `innodb_undo_directory` 单独挂载或至少在容量监控里单独拆出告警预算。通常按以下公式估算安全冗余：**Undo 预留空间 ≥ max_undo_log_size × tablespace 数量 × 2 + 一次大 DDL 峰值写量**。

哪怕日常只需要 2 GB，最好也给整个数据盘留出至少 30%～40% 的弹性缓冲区。数据库磁盘一旦接近 90%，不只是容量告警的问题，Ext4/XFS 文件系统的碎片率飙升还会直接拖垮随机写 IOPS。

## 七、监控告警体系与根因治理闭环

救火一次叫能力，不再为了同一件事半夜三点爬起来才叫工程体系。复盘后我们在监控、巡检脚本和研发规范三层同时补上了防线。

### 7.1 黄金指标与阈值设计

过去我们的 MySQL 告警只盯「磁盘使用率 > 85%」和「连接数 > 80%」，完全是个事后诸葛亮。现在直接通过 `mysqld_exporter` 采集核心指标并配置分级 Prometheus 告警规则：

```yaml
groups:
  - name: mysql-undo-guard
    rules:
      - alert: MySQLHistoryListHigh
        expr: mysql_info_schema_innodb_metrics_trx_rseg_history_len > 200000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Undo History List 持续堆积超过 20 万"
      - alert: MySQLLongTransactionDetected
        expr: mysql_info_schema_innodb_trx_longest_seconds > 300
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "发现运行超过 5 分钟的长事务，需立即核查来源"
```

此外，我还挂了一个轻量 Python 巡检脚本，每分钟跑一次，专门在触发告警前把「`trx_rows_modified = 0` 但 `duration_s > 180`」的僵尸只读事务连同客户端 IP、用户名和最后执行的 SQL 打包推到值班群，省去凌晨人工敲 SQL 的三分钟：

```python
import json, pymysql

def scan_long_trx(cfg: dict, limit_sec: int = 180) -> list[dict]:
    sql = """
      SELECT trx_id, TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS dur,
             trx_rows_modified AS mod_rows, trx_mysql_thread_id AS sid
      FROM information_schema.INNODB_TRX
      WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > %s
    """
    with pymysql.connect(**cfg, cursorclass=pymysql.cursors.DictCursor) as conn:
        with conn.cursor() as cur:
            cur.execute(sql, (limit_sec,))
            return list(cur.fetchall())

# 输出示例可直接对接企业微信或飞书机器人告警卡片
print(json.dumps(scan_long_trx({"host": "127.0.0.1", "user": "mon"}, 180)))
```

脚本推到告警群里的 JSON 快照长这样，值班同学一眼就能判断是否可以秒杀止血：

```json
{
  "instance": "prod-order-master-01",
  "history_list_len": 41820410,
  "undo_total_gb": 94.2,
  "suspect_session_id": 884219,
  "client_ip": "10.24.18.67",
  "db_user": "bi_readonly",
  "trx_duration_sec": 47820,
  "trx_rows_modified": 0,
  "recommended_action": "SAFE_TO_KILL_AFTER_CHECK"
}
```

### 7.2 研发侧 SQL 与事务规范

技术手段能早发现，但真正要把事故扼杀在摇篮里，还得管住应用代码的事务边界：

- **禁止事务内做外部调用**：HTTP 接口、消息发送、大模型调用和文件 IO 一律移出数据库事务块，防止下游超时拖死本地连接。
- **只读分析强制走从库**：BI 报表、数据导出与对账任务物理隔离到独立只读副本，从库哪怕出现长查询也不卡主库核心写事务的 Undo 回收。
- **批量 DML 强制切片**：所有历史数据归档与清洗按主键范围每批 1000～2000 行提交一次，每批间隔 20～50 ms 留出 Purge 喘息窗口。
- **会话级超时兜底**：为报表与只读账号配置 `max_execution_time` 或框架层连接事务超时，避免应用崩溃后留下永久挂起的空闲连接。

## 八、六个高频坑与上线前检查清单

Undo 膨胀排查本身不复杂，真正容易翻车的是应急时的慌乱操作与参数误判。下面把最常见的六个坑和上线检查清单整理好，建议值班团队直接收藏备查。

### 8.1 线上踩过的六个高频坑

| 序号 | 常见错误做法或现象 | 潜在严重后果 | 正确处置方式 |
| :--- | :--- | :--- | :--- |
| 1 | 磁盘满时直接 `rm` 删除 `undo_001` 文件 | 空间不释放，重启后引擎崩溃无法启动 | 严禁删文件，只能清长事务后靠截断回收 |
| 2 | 查 `innodb_trx` 加了 `trx_query IS NOT NULL` | 漏掉空闲未提交的只读长事务元凶 | 按 `trx_started ASC` 全量排序排查 |
| 3 | 不看修改行数直接 `KILL` 大写事务并重启 | 触发长时间回滚与 Recovery 停机放大 | 先查 `trx_rows_modified`，回滚中严禁重启 |
| 4 | 看到 `History List` 归零但文件仍大就慌乱 | 误以为故障未恢复，反复执行高危操作 | 确认 `innodb_undo_log_truncate=ON` 等待自动截断 |
| 5 | 把 `innodb_max_undo_log_size` 设成几十 GB | 自动截断长期不触发，盘满前才突然报警 | 生产 OLTP 建议控制在 `1 GB ～ 2 GB` |
| 6 | BI 对账与线上交易共用同一套主库账号 | 慢查询和挂起事务直接拖垮核心主库 | 严格读写隔离，分析流量全部切到只读从库 |

### 8.2 上线前逐项核对清单

| 检查项 | 目标配置与达标阈值 | 核验方式 |
| :--- | :--- | :--- |
| 自动截断开关 | `innodb_undo_log_truncate = ON` 且 `tablespaces >= 2` | `SHOW VARIABLES LIKE '%undo%';` |
| 单文件截断阈值 | `innodb_max_undo_log_size` 设在 `1 GB ～ 2 GB` | 核对参数模板与运行期变量一致 |
| 回收算力匹配 | `innodb_purge_threads` ≥ 4，`batch_size` 合理 | 压测下观察 `trx_rseg_history_len` 平稳 |
| 分级监控覆盖 | 监控 `history_list_len > 20w` 与长事务 `> 300s` | 在预发环境模拟未提交事务验证告警触达 |
| 账号与流量隔离 | 报表/导出账号仅授予只读从库访问权限 | 核对白名单、代理路由与权限表 |
| 大任务分批规范 | 批量清洗脚本按主键分片且每批 ≤ 2000 行 | Code Review 检查并在测试库试跑 |
| 应急手册就绪 | 值班人具备诊断 SQL、KILL 评估与截断操作权限 | 每季度做一次桌面故障演练 |

把长事务监控前移、把读写流量物理隔离、再配好自动截断阈值，你会发现 MySQL Undo 表空间其实非常听话。下次再遇到磁盘异常上涨，打开诊断 SQL 冷静排查五步，完全可以在用户毫无感知的前提下稳稳止血。
