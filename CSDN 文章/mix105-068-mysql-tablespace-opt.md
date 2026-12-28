# MySQL 独立表空间与碎片回收实战：OPTIMIZE 与空间收缩时机

> 凌晨两点收到磁盘告警，一张 42GB 的 InnoDB 订单归档表已经删掉七成历史数据，`SHOW TABLE STATUS` 显示实际有效数据只剩 11GB。
>
> 我们曾图省事在业务高峰直接对主库跑了一次 `OPTIMIZE TABLE`，结果主从复制延迟飙到 860 秒，差点导致支付回调集体超时。
>
> 后来我把碎片诊断、在线重建约束、复制限速与磁盘余量防护串成一套完整流程，成功回收了 96GB 空间且业务无感，本文完整还原落地细节。

## 一、独立表空间碎片产生与膨胀机理

### 1.1 页分裂与空洞堆积原因

InnoDB 默认采用 `innodb_file_per_table=ON`，每张表对应独立的 `.ibd` 数据文件，但这并不意味着删数据就会自动把磁盘空间还给操作系统。

当表频繁执行 `DELETE` 或无序主键 `INSERT` 时，B+ 树页分裂会留下大量半满页与内部空洞，空闲空间只回收进表空间内部碎片链，文件体积不退。

特别是我们那张订单表，主键用了非递增的雪花 ID 尾部截断加上随机盐值，写入热区分散，导致平均页填充率从 78% 一路跌到 49%。

更麻烦的是部分历史读取走了全表扫描或紧邻二级索引范围扫描，页变稀疏后单次查询扫描的 16KB 数据页数量直接翻倍，Buffer Pool 命中率也跟着下滑。

我们的压测复现了完整退化曲线：有效数据减少 70% 后，同一条按时间范围扫描的查询 IO 读取量反而增加了 2.3 倍，因为空洞页照样占满缓冲池额度。

### 1.2 独立表空间与系统表空间

早期还有不少老库开启了 `innodb_file_per_table=OFF`，所有表挤在 `ibdata1` 里，删表都回收不了空间，只能整库导入导出。

我们在 2025 年迁移时强制要求所有新实例开启独立表空间，原因是单表 `.ibd` 才能支持单表在线 `TRUNCATE`、`DISCARD` 快速释放磁盘页。

| 对比维度 | 系统表空间 (`ibdata1`) | 独立表空间 (`.ibd`) | 通用表空间 (`.ibu`) |
| --- | --- | --- | --- |
| 单表回收能力 | 差，删表不缩小文件 | 强，重建后可截断文件 | 中，需手动 `DISCARD` |
| 空间共享与配额 | 全库共享，难隔离 | 单表清晰可核算 | 多表共享，适合同生命周期 |
| 碎片重建粒度 | 全库导出导入 | 单表在线 `OPTIMIZE` | 按表空间整体重建 |
| 并发影响范围 | 停机时间长 | 可控，支持 `INPLACE` | 同表空间内表互相影响 |
| 本项目使用场景 | 仅保留系统元数据 | 99% 业务表默认 | 少量临时日志归档表 |

结论很明确：默认全量开启独立表空间，再把运维自动化做成按表巡检，才能真正把碎片治理变成日常动作而不是救火。

对于历史遗留的 `ibdata1` 老库，我们选择租户级新建实例迁移 + 双写校验，而不是冒险直接 `ALTER` 系统表空间。

另一个常被低估的现象是二级索引膨胀：即使主表行数没涨，频繁更新可变长字段也会把索引页撑大，单看 `data_length` 往往会低估真正的冗余占用。

所以在定位膨胀根因时，我都会把聚簇索引和二级索引拆开看，确认到底是删除空洞主导，还是长字段更新导致的页面碎片叠加。

## 二、碎片诊断指标与查询语句实战

### 2.1 核心空间指标计算口径

很多同学只看 `data_free` 就决定执行优化，这在 8.0 真实生产里经常误判，因为不同统计口径和估算偏差会让碎片率失真。

我常用的两套口径：一是 `information_schema.TABLES` 里的 `data_free` 除以逻辑总空间估算碎片比例；二是结合 `.ibd` 文件物理占用字节数对照真实磁盘释放量。

```sql
SELECT
  table_name,
  table_rows,
  ROUND(data_length / 1048576, 2) AS data_mb,
  ROUND(index_length / 1048576, 2) AS idx_mb,
  ROUND(data_free / 1048576, 2) AS free_mb,
  ROUND(data_free / NULLIF(data_length + index_length + data_free, 0) * 100, 2) AS frag_pct
FROM information_schema.TABLES
WHERE table_schema = 'order_prod'
  AND (data_length + index_length) > 536870912
ORDER BY data_free DESC
LIMIT 20;
```

除此之外，我还会核对 `mysql.innodb_tablespaces` 与 `information_schema.INNODB_TABLESTATS`，排除压缩表、临时表以及刚做过批量清理还没刷新统计的假阳性。

### 2.2 碎片率采样脚本实现

仅仅靠 `information_schema` 统计估算值不够准确，因为 InnoDB 的采样行数受 `innodb_stats_persistent_sample_pages` 影响，估算误差可能达到 15%～30%。

因此对于超过 10GB 的核心大表，我都会再跑一次只读扫描脚本，结合逻辑空间与碎片占比筛出真正值得回收的候选表。

```python
import pymysql

def scan_fragments(cfg, min_gb=5.0, min_frag=0.25):
    conn = pymysql.connect(**cfg)
    with conn.cursor() as cur:
        cur.execute("""
            SELECT table_name,
                   (data_length+index_length)/1073741824,
                   data_free/1073741824
            FROM information_schema.TABLES
            WHERE table_schema=DATABASE()
              AND (data_length+index_length) > %s*1073741824
            ORDER BY data_free DESC
        """, (min_gb,))
        rows = cur.fetchall()
    conn.close()
    res = []
    for name, logical, free in rows:
        ratio = free / max(logical, 0.01)
        if ratio >= min_frag:
            res.append((name, round(logical, 2), round(free, 2), round(ratio, 3)))
    return res
```

输出的实测日志通常长这样，一眼就能看出哪张表该进回收队列、哪张只是正常稳态：

```text
[SCAN 2026-12-27 03:10] db=order_prod min_gb=5.0
order_main_2025   ibd=42.6GB  logical=27.8GB free=14.8GB frag=34.7%
order_item_2025   ibd=18.4GB  logical=15.1GB free=3.3GB  frag=17.9%
audit_event_log   ibd= 6.1GB  logical= 2.2GB free=3.9GB  frag=63.9%
plan: enqueue order_main_2025 & audit_event_log; skip order_item_2025
```

我设定的触发阈值是：表体积大于 5GB，且碎片率持续超过 25% 连续三天才进入候选池，避免偶发统计抖动触发无谓重建。

每周巡检任务会把结果落进 `tablespace_audit` 表，一旦确认候选清单，就会自动通知对应业务 Owner 确认业务低峰窗口。

巡检脚本本身也做了只读限流，每次从 `information_schema` 拉取之前先确认主库活跃线程数低于 25，防止监控查询本身把业务连接池挤爆。

## 三、OPTIMIZE 锁机制与版本差异

### 3.1 InnoDB 在线重建约束条件

大家常问到底执行 `OPTIMIZE TABLE` 会不会锁表。答案取决于 MySQL 版本与表是否存在全文索引、空间索引等特殊结构。

在 MySQL 5.7 与 8.0 的 InnoDB 引擎下，`OPTIMIZE TABLE` 底层会映射为 `ALTER TABLE ... FORCE`，重组聚簇索引与二级索引，并在开始和结束阶段短暂获取元数据锁 MDL。

如果显式指定 `ALGORITHM=INPLACE, LOCK=NONE`，只要目标表没有 `FULLTEXT` 索引且满足在线 DDL 条件，读写可以并发进行，但线上依然存在两个极容易被忽略的代价。

第一是重建期间所有并发 DML 都会写入 `innodb_online_alter_log_max_size` 大小的在线日志，超限就会直接报错中止；第二是临时空间不够或磁盘余量不足时同样会失败。

我实测过一张 30GB 订单表在 2000 QPS 写入下跑在线重建，在线日志峰值冲到 1.6GB，把默认 128MB 上限调大到 1GB 后仍然需要提前评估写入尖峰。

如果表上带有全文索引或无法在线重建的特殊列类型，`ALGORITHM=INPLACE` 会直接返回错误，此时只能退回到 `COPY` 算法并安排在停机迁移窗口执行。

### 3.2 表空间截断回收内核过程

重建期间，InnoDB 会新建一个临时 `.ibd` 文件，把原表有效数据按主键顺序紧凑写入，完成后通过 `RENAME` 原子切换文件，并先写 redo 日志保证崩溃可恢复。

切换完成后，旧文件并不会立刻从文件系统消失，而是进入后台异步截断清理，表现为 `ls -lh` 瞬间双倍占用，直到 `TRUNCATE` 阶段把旧的稀疏 pages 释放给操作系统。

如果磁盘剩余空间低于原表体积的 1.3 倍，直接跑 `OPTIMIZE` 一定会在写临时文件阶段把磁盘写满，甚至拖垮同机其他业务实例。

所以执行前我会先检查 `df -h` 可用容量必须大于 `当前 .ibd 大小 × 1.5 + 20GB` 安全垫，再配合限速参数慢慢放行。

我还会顺手确认文件系统是否支持稀疏文件与在线扩容：在 XFS 上截断回收通常瞬间完成，而在老旧 ext4 分区如果并发写入频繁，释放过程会略慢一些。

## 四、在线工具选型与空间收缩时机

### 4.1 压缩与重建工具横向对比

回收空间并非只有 `OPTIMIZE TABLE` 一条路，我们在生产里根据表体量、停机容忍度与主从拓扑对比过四种方案。

| 方案 | 空间回收效果 | 对主从延迟影响 | 锁表风险 | 推荐适用场景 |
| --- | --- | --- | --- | --- |
| `OPTIMIZE TABLE` | 彻底截断回收 | 高，产生大量 binlog | 首尾短暂 MDL | 10GB 以下、低峰主库 |
| 原生 `ALTER ... FORCE` | 彻底截断回收 | 同上，可配限速 | 首尾短暂 MDL | 需精确控制算法与锁级别 |
| `pt-online-schema-change` | 彻底截断回收 | 可限流控制 | 需触发器，有死锁可能 | 大表或带外键复杂结构 |
| `TRUNCATE PARTITION` | 整分区瞬间释放 | 极低 | 瞬时 MDL | 按月/按日分区表老数据清理 |

对于 40GB 以上且已经按时间分区的归档表，我现在优先推动业务改成分区表并用 `DROP PARTITION` 清理，根本不等到碎片堆积到 35% 再折腾重建。

而无法分区的活跃核心表，才按阈值进入在线重建或 `pt-online-schema-change` 的低峰窗口。

### 4.2 低峰窗口与水位触发阈值

选择收缩时机不能拍脑袋看凌晨两点就动手，还要避开上游报表跑批和下游数仓 ETL 的 02:00～03:30 窗口。

我们最终把执行窗口定在周日 04:00～05:30，同时要求复制延迟低于 1 秒、CPU 负载低于 25%、磁盘使用率低于 78% 才允许启动。

| 指标项 | 观察阈值 | 触发回收条件 | 紧急中止线 |
| --- | --- | --- | --- |
| 单表碎片率 | 15%～25% 持续 3 天 | > 25% 且表 > 5GB | 任意阶段 > 40% 记复盘 |
| 磁盘剩余空间 | > 35% | > 1.5 倍表体积 | < 原表体积 + 15GB |
| 主从复制延迟 | < 0.5s | < 2s 开始执行 | > 30s 立即限流中止 |
| 业务 QPS 波动 | 常态 1.2 万 | 窗口期 < 2000 才算低峰 | 突增 2 倍暂停任务 |

把这套阈值固化进调度脚本后，运维不再凭感觉「今晚看起来挺闲」就去点一条大招命令。

另外我们特意避开了整点刚过的几分钟，因为大量上报和归档定时任务常在那时集中爆发，真正稳妥的起步点是凌晨 04:20 之后。

### 4.3 自动回收流水线决策

整个从发现到验收的自动化闭环决策如下：

```mermaid
flowchart TD
    A[每日凌晨巡检 information_schema] --> B{碎片率 > 25% 且体积 > 5GB?}
    B -- 否 --> Z[保持观察]
    B -- 是 --> C[核对 .ibd 物理大小与长事务]
    C --> D{磁盘余量 > 1.5倍 且 无长事务?}
    D -- 否 --> Y[延后并通知 DBA 扩容]
    D -- 是 --> E[进入周日低峰队列]
    E --> F[XtraBackup 增量快照]
    F --> G[执行在线 ALTER 限速重建]
    G --> H{复制延迟 < 30s?}
    H -- 否 --> I[立即限流或中止任务]
    H -- 是 --> J[CHECK + ANALYZE 并验收]
```

流程图里最关键的不是重建本身，而是「前置阻断点」和「运行中熔断点」，这两处设计决定了清理任务能否安全放进半自动流水线。

## 五、大表碎片回收分步执行方案

### 5.1 预检演练与备份双保险

真正动手前，我会先在从库或预发克隆实例上完整走一遍预检，记录重建耗时与峰值行锁长度，评估是否在业务容忍范围内。

第一道保险是逻辑备份关键切片，对于超 30GB 的表不做全量 `mysqldump`，改用 XtraBackup 增量快照加 binlog 位点标记。

```bash
xtrabackup --backup --target-dir=/backup/inc_20261227 \
  --incremental-basedir=/backup/full_20261224 \
  --parallel=4 --throttle=80

mysql -h 10.0.8.12 -u dba_ro -N -e "
  SELECT trx_id, trx_started, trx_mysql_thread_id, trx_query
  FROM information_schema.INNODB_TRX
  WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 600;"
```

第二道保险是确认表上是否存在长事务或未提交大查询，我会查 `information_schema.INNODB_TRX` 中运行超过 600 秒的事务并通知业务方先清理。

如果预检阶段发现某张大表挂了 3 个外键或被 5 个视图直接引用，就会改走 `pt-online-schema-change` 并提前把 `--alter-foreign-keys-method=auto` 验证清楚。

### 5.2 分批回收与监控编排

大表重建切忌一次全量硬扛，我通常按「每批 2 张、夜间只跑 1 张 20GB 以上表」的节奏编排，给复制线程留出追赶缓冲。

执行语句必须写明显式算法与锁模式，并提前调大会话级在线日志上限，避免重建中途因 DML 累积直接报错回滚。

```sql
SET SESSION innodb_online_alter_log_max_size = 1073741824;
SET SESSION innodb_lock_wait_timeout = 15;
SET SESSION lock_wait_timeout = 20;

ALTER TABLE order_main_2025
  ENGINE=InnoDB,
  ALGORITHM=INPLACE,
  LOCK=NONE;
```

注意很多运维直接在长事务会话里执行，却忘了检查 `wait_timeout` 与 `net_read_timeout`，超过半小时连接被中间代理掐断，DDL 虽然后台继续跑但监控状态直接丢失。

为了避免这种情况，我们统一用独立跳板机 `tmux` 加上 `pt-online-schema-change` 或 `mysqlsh` 连接直连主库，并开启每 5 分钟一次的复制延迟探针轮询。

对于带外键子表的超大表，我们改用 `pt-online-schema-change --alter "ENGINE=InnoDB" --chunk-size=2000 --max-lag=20 --throttle=0.4` 分段拷贝。

重建开始后前 5 分钟最关键，我们要求值班同学盯紧新版表的 `.ibd` 增长速度与从库 `Seconds_Behind_Source`，确认斜率平稳再切到静默监控。

## 六、复制延迟与磁盘余量控制策略

### 6.1 并行复制与限速参数调优

主库重建大表会产生近 40GB 的 binlog，单线程从库回放时每秒延迟可以涨到几十秒，所以必须确认从库已经开启基于 WriteSet 或逻辑时钟的并行复制。

我们在 8.0 集群上启用了 `binlog_transaction_dependency_tracking=WRITESET` 并配合 `replica_parallel_workers=8`，但依然在主库侧做了 binlog 速率节流。

```sql
-- 确认从库并行复制已开启
SHOW VARIABLES WHERE Variable_name IN (
  'binlog_transaction_dependency_tracking',
  'replica_parallel_workers',
  'replica_parallel_type'
);

-- 低峰窗口临时控制组提交延迟与 IO 压力
SET GLOBAL binlog_group_commit_sync_delay = 20000;
SET GLOBAL innodb_io_capacity = 800;
SET GLOBAL innodb_io_capacity_max = 1600;
```

如果重建期间从库延迟逼近 30 秒，我们的脚本会立刻调用 `pt-online-schema-change --max-lag=20 --throttle=0.4` 强制降速，甚至直接终止任务等待次日窗口。

对于读多写少但查询延迟敏感的报表从库，我们还会临时把大表查询路由到延迟更低的只读副本，避免复制追赶期间的读超时投诉。

### 6.2 临时目录与 IBUF 膨胀防护

还有一个常被忽视的细节是 `innodb_tmpdir`。重建临时文件默认落在数据目录同级，如果数据盘只剩 25% 空间，应该把临时文件指向独立的大容量 SSD 临时挂载点。

同时，重建前后 `insert buffer` 写入会显著增加，我会在完成后观察 `innodb_buffer_pool_pages_old` 与 `Innodb_buffer_pool_wait_free` 是否异常抬升。

为了防止失败重来浪费一晚上，我们在监控配置里为每个重建任务加了阶段告警：

```yaml
tablespace_rebuild:
  schedule_window: "Sun 04:00-05:30"
  max_table_gb: 45
  min_disk_free_ratio: 0.35
  abort_on_replica_lag_s: 30
  abort_on_disk_free_gb: 25
  tmpdir: "/mnt/ssd_tmp/mysql-opt"
  post_checks:
    - "ANALYZE TABLE"
    - "CHECK TABLE QUICK"
    - "disk_usage_drop_pct >= 15"
```

重建成功并不代表任务结束，我们强制在收尾脚本里补齐校验与物理尺寸核对，同时把回收前后的空间数据写入变更单：

```bash
mysql -h 10.0.8.12 -u dba_ro order_prod -e \
  "CHECK TABLE order_main_2025 QUICK; ANALYZE TABLE order_main_2025;"
ls -lh /data/mysql/order_prod/order_main_2025.ibd
df -h /data/mysql /mnt/ssd_tmp
```

## 七、六个高频坑与线上事故复盘

下面六个坑全部来自真实工单，每一条都足以让一次原本温和的空间回收演变成 P1 故障。

| 序号 | 高频坑 | 现象与后果 | 根因与解决方式 |
| --- | --- | --- | --- |
| 1 | 高并发时段直接跑 `OPTIMIZE` | 主从延迟 860s，支付超时 | 改低峰窗口 + `WRITESET` 并行复制 + 限速 |
| 2 | 磁盘空间不足直接起重建 | 临时 `.ibd` 写爆 `/data` | 预检要求余量 > 1.5 倍表体积 |
| 3 | 重建前未查长事务 | DDL 等待 MDL 超时直接失败 | 扫描 `INNODB_TRX` 清理超 600s 事务 |
| 4 | 忘了 `innodb_online_alter_log_max_size` | 大表写入尖峰日志溢出回滚 | 会话级调至 1GB 并错峰限流 |
| 5 | 盲信 `data_free` 估算值 | 重建花了 2 小时却只减 300MB | 结合 `.ibd` 物理大小与采样率双校验 |
| 6 | 重建后未更新统计信息 | 索引范围查询退化十倍 | 重建后立即执行 `ANALYZE TABLE` |

第 5 个坑我印象最深：有一次 `information_schema` 显示碎片率 41%，结果实际是 `innodb_stats_persistent_sample_pages` 采样过少导致的行数误估，白跑了整整两小时。

从那以后，判断是否进入重建队列前，我现在都会顺手跑一次 `SELECT COUNT(*)` 抽样对账并核对物理 `.ibd` 文件大小，两项一致才放行。

## 八、上线前检查清单与验收标准

### 8.1 上线前必检项与回滚预案

碎片回收虽有明确收益，但本质上仍是高风险 DDL，每一次执行我都按变更流程逐项签字确认，绝不靠口头约定。

上线前检查清单如下：

- 核对目标实例版本、`innodb_file_per_table=ON` 且目标表不存在 `FULLTEXT` 或不兼容空间索引。
- 确认真实 `.ibd` 文件体积，计算临时文件峰值占用，验证磁盘余量大于 `1.5 × 当前体积 + 20GB`。
- 检查 `INNODB_TRX` 与 `information_schema.PROCESSLIST`，确保无超 600 秒长事务与备份锁冲突。
- 确认从库并行复制已启用且基线延迟小于 0.5 秒，任务期间复制延迟超过 30 秒自动中止。
- 验证独立 `innodb_tmpdir` 权限与磁盘空间，并拉好 XtraBackup 增量备份与 binlog 位点记录。
- 在会话级配置好 `ALGORITHM=INPLACE, LOCK=NONE`、在线日志上限与锁等待超时。
- 执行完成后依次跑 `CHECK TABLE`、`ANALYZE TABLE`，并对比重建前后 `data_length`、物理文件大小与核心接口耗时。

回滚预案也很简单务实：若在线 DDL 阶段出现长阻塞或复制延迟失控，优先通过限流工具降低写入速率；若已经进入元数据切换前失败，InnoDB 会自动清理临时表空间，无需人工回滚数据。

验收时我们不只看「空间瘦了多少」，还同步对比恢复后的 Buffer Pool 命中率与慢查询数量。那次把 `order_main_2025` 从 42.6GB 压到 26.1GB 后，全表扫描 IO 下降 38%，夜间 ETL 时间也提前了 17 分钟，这才是碎片回收真正的业务价值。

需要强调的是，空间回收不是越频繁越好：一张表如果每两周都在批量删数据又立刻重建，只会把主库 IO 和 binlog 浪费在反复重组上。

我们现在改成「先治源头、再定期收尾」：历史数据优先切按月分区直接 `DROP PARTITION`，确需保留的活跃表才按季度进入低峰重建窗口，整体变更次数比去年同期减少了一半。
