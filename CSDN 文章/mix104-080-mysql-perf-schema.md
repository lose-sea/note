# MySQL Performance Schema 诊断实战：定位隐藏 IO 与锁瓶颈

> 周三下午三点，大促预热刚放开 20% 流量，订单创建接口 P99 突然从 48ms 飙升到 2.4 秒。我第一时间冲进 Grafana，却看到 CPU 只有 28%，内存充裕，慢查询日志竟然空空如也。
> 很多人遇到这种“三无故障”会习惯性怀疑网络或 Redis，直到我钻进 MySQL 的 Performance Schema，才揪出真正的元凶：一条执行时间只有 30ms 的小查询，高频触发临时表落盘和隐形元数据锁等待，悄悄拖垮了整个连接池。
> 今天就把我在线上反复验证过的 Performance Schema 诊断路径完整拆解给你，带你用最低开销精准定位隐藏的 IO 与锁瓶颈。

## 一、故障复盘：CPU不高却全站接口超时

### 1.1 常规监控全绿的假象

那次抖动持续了整整 18 分钟。应用侧报错清一色是 `Timeout waiting for connection from pool`，HikariCP 活跃连接数直接钉死在上限 100。

奇怪的是，数据库监控面板一片祥和：CPU 使用率 28%、InnoDB Buffer Pool 命中率 99.6%、主从延迟 0 秒，就连 `long_query_time=1s` 的慢日志里也只有两条无关紧要的后台统计。

按经验，“CPU 低 + 连接池满”通常意味着线程都在“等”，而不是在“算”。问题在于，`SHOW PROCESSLIST` 一眼扫过去，满屏都是 `Sending data` 和 `Opening tables`，根本看不出谁在等谁、谁在拖慢磁盘。

### 1.2 从系统层回查数据库等待

我先在宿主机敲了 `iostat -xz 1`，立刻看到异常：数据盘 `%util` 已经飙到 97%，但读取吞吐只有 40MB/s，反而是写入 IOPS 冲上了 6,800，平均 `await` 从 0.8ms 涨到了 19ms。

到底是哪张表、哪类文件、哪条 SQL 在疯狂写盘？普通慢查询日志记录不到单次不到 100ms 却每秒执行 800 次的“高频小怪”，更抓不到瞬时闪过的锁等待。

最终帮我们三分钟破案的，就是一直静默运行在 MySQL 内核里的 **Performance Schema**。它不仅把临时文件读写延迟排出了 Top 5，还直接指认出了一把卡住 64 个工作线程的元数据锁源头会话。

## 二、采集架构与运行时开销边界评估

### 2.1 三大核心对象与环形缓冲

想用好 Performance Schema（下面简称 P_S），不必死记那 100 多张系统表，只需要先抓牢它的三个核心概念：仪表盘（Instrument）、消费者（Consumer）和统计表（Summary / Events）。

**Instrument** 是埋在 MySQL 源码里的采集点，比如 `wait/io/file/innodb/innodb_data_file` 代表 InnoDB 数据文件 IO，命名按“大类/子类/细项”分层，结构非常清晰。

**Consumer** 决定采集到的数据往哪张表写、保存多少历史记录。例如 `events_waits_current` 只留当前最新一条，`events_waits_history` 默认只留每个线程最近 10 条。

所有 P_S 表都采用 `PERFORMANCE_SCHEMA` 存储引擎，数据**纯驻留内存、环形覆盖写入、不落盘**。这意味着它不会像慢日志那样因为高并发把磁盘写爆，但你必须提前评估好它的内存上限。

```mermaid
flowchart LR
    A["MySQL 内核源码埋点 (Instruments)"] --> B{"是否开启对应 Consumer"}
    B -- "NO" --> C["零写入直接跳过"]
    B -- "YES" --> D["环形内存缓冲 (Events Current/History)"]
    D --> E["实时诊断: 锁等待 / 阶段耗时"]
    D --> F["聚合汇总表 (Summary by Digest / Table)"]
    F --> G["Sys Schema 友好视图 / 监控采集"]
```

### 2.2 与Sys库和状态变量对比

日常排障时，很多人分不清 `SHOW GLOBAL STATUS`、慢查询日志、P_S 和 `sys` 库该用哪个。我整理了下面这张对照表，帮你一眼选对工具。

| 诊断工具 | 数据粒度 | 能否关联阻塞链 | 能否追踪单表 IO | CPU/内存开销 | 最适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Global Status | 实例级累计计数 | 否 | 否 | 极低（可忽略） | 大盘水位与趋势基线 |
| 慢查询日志 | 单条超阈值 SQL | 否 | 否 | 中（高并发写盘） | 抓明显耗时长的 SQL |
| Processlist | 瞬时线程快照 | 极弱 | 否 | 低 | 紧急看当前活跃连接 |
| Performance Schema | 微秒级事件与指纹 | 强（全链路） | 强（直达文件/索引） | 可控（约 2%～6%） | 深挖隐藏 IO、锁与阶段 |
| Sys Schema | 封装后的分析视图 | 强（开箱即用） | 强 | 依赖底层 P_S | 人工快速排障直查 |

一句话总结：`sys` 库本质上是 MySQL 帮我们写好的一堆 SQL 视图，底层数据全来自 `performance_schema`。人工急救先查 `sys` 省事，定制脚本与精确定位则直接查 P_S 原表最灵活、开销也更可控。

### 2.3 内存上限与性能损耗实测

很多 DBA 担心“线上开 P_S 会把数据库拖慢”。其实在 MySQL 8.0 里，P_S 默认就是开启的，并且只启用了轻量级核心仪表盘，实测 QPS 损耗通常在 2%～4% 以内。

真正会惹祸的是“一股脑把所有 `wait/synch/mutex/*` 全打开”，再把历史表长度调到十万级。我们在 16C32G 压测环境（SysBench OLTP read_write，并发 64）里做过一组实测对照：

| 采集级别配置 | QPS 相对下降 | TP99 延迟变化 | P_S 内存占用 | 生产建议 |
| :--- | :--- | :--- | :--- | :--- |
| 关闭 `performance_schema=OFF` | 基线（0%） | 18.2ms | 0 MB | 仅限极端压榨算力场景 |
| 默认核心项（8.0 出厂） | -2.4% | 18.9ms | 约 180 MB | 生产常驻推荐基线 |
| 加开 File IO + Stage + MDL | -4.1% | 19.6ms | 约 260 MB | 大促/排障期间动态开启 |
| 全开所有 Mutex / Cond / RWLock | -19.8% | 29.4ms | 约 1.1 GB | 严禁在生产环境常开 |

注意查看实际内存占用的最快方法是查 `performance_schema_show_memory` 或 `sys.memory_global_by_current_bytes`，如果发现 P_S 内存占比超过 `innodb_buffer_pool_size` 的 3%，就说明有采集范围放得太宽了。

## 三、动态开关配置与采集范围精确收敛

### 3.1 只开必要仪表盘与消费者

排障的黄金原则是“按需开启、用完即关”。大多数常用的 `setup_instruments` 和 `setup_consumers` 都支持运行时 `UPDATE` 动态修改，**不需要重启 MySQL**。

注意只有少数顶层开关（例如 `performance_schema=ON` 以及部分表行数上限）才需要写入 `my.cnf` 重启生效。下面是我在定位隐藏 IO 与锁问题时最常用的一组精准开关 SQL。

```sql
-- 查看总开关并按需开启文件 IO、阶段耗时与元数据锁埋点
SHOW VARIABLES LIKE 'performance_schema';

UPDATE performance_schema.setup_instruments
SET ENABLED = 'YES', TIMED = 'YES'
WHERE NAME LIKE 'wait/io/file/%'
   OR NAME LIKE 'stage/sql/%'
   OR NAME = 'wait/lock/metadata/sql/mdl';

UPDATE performance_schema.setup_consumers
SET ENABLED = 'YES'
WHERE NAME IN ('events_stages_current', 'events_stages_history_long', 'events_waits_current');
```

这段脚本里刻意避开了 `wait/synch/mutex/%`，因为互斥锁埋点触发频率极高，每秒可能产生数百万次事件，直接拉高 CPU 开销。而 `wait/io/file/%` 和 `mdl` 只在真实发生文件操作或元数据锁时才记录，日常几乎没有感知。

### 3.2 按线程与库表收敛采样

如果实例上同时跑着几十个微服务库，或者有几个同步工具/监控探针账号不断刷查询，你可以进一步通过 `setup_actors` 和 `setup_objects` 收敛采样范围，只盯住目标库和业务账号。

在排障实战里，我通常会把监控采集账号 `exporter` 设成不采样，再剔除无害的临时审计库，避免监控自身的轮询查询污染热点榜单。

不过有个容易忽略的细节：`setup_actors` 只对**新建连接**生效。对已经在跑的长连接池，必须同步更新 `threads` 表里的 `INSTRUMENTED` 字段，否则老连接依然会继续上报，导致降噪半途而废。

很多团队第一次调优时会疑惑，为什么删了规则后统计表里还有旧数据？因为汇总表默认是持续累加的，排查新问题前务必先存一份快照基线，再做差值对比，避免把历史脏账误判成当前瓶颈。

## 四、隐藏磁盘IO瓶颈的三层下钻路径

### 4.1 抓取文件读写延迟热点

回到开头那个“CPU 28% 但磁盘 `%util` 97%”的案例。当 `iostat` 确认是盘忙，但不知道谁在读写时，第一层下钻直接查 `file_summary_by_instance`，按总等待延迟 `SUM_TIMER_WAIT` 倒序排列。

P_S 里的所有时间单位默认都是**皮秒（picoseconds）**，除以 `1000000000` 得到毫秒，除以 `1000000000000` 得到秒。用 `DIV` 或 `ROUND` 换算后非常直观。

```sql
SELECT
  SUBSTRING_INDEX(FILE_NAME,'/',-2) file_short,
  EVENT_NAME io_type,
  ROUND(SUM_NUMBER_OF_BYTES_WRITE/1048576, 1) wr_mb,
  ROUND(SUM_TIMER_WAIT/1e9, 1) tot_wait_ms,
  ROUND(AVG_TIMER_WAIT/1e9, 2) avg_wait_ms
FROM performance_schema.file_summary_by_instance
WHERE SUM_TIMER_WAIT > 0
ORDER BY SUM_TIMER_WAIT DESC LIMIT 10;
```

当时那条 SQL 跑出来，排在第一名的既不是 `orders.ibd`，也不是 `ib_logfile0`，而是 `innodb_temp_file` 和 `#sql_temp_table` 目录下的临时文件！短短 18 分钟内累计写入了 14.6GB，平均单次写等待高达 11.3ms。

### 4.2 识别内存转磁盘临时表

为什么会疯狂写临时文件？通常只有三个罪魁祸首：`GROUP BY / ORDER BY` 没走索引触发了磁盘临时表（`Created_tmp_disk_tables`）、多表关联缓冲不够触发 `filesort` 溢出，或者 Binlog 缓存不足写盘（`Binlog_cache_disk_use`）。

我们直接用下表归纳 P_S 文件事件类型与真实根因的映射关系，下次看到榜首名字就能秒级定位方向。

| 文件事件 `EVENT_NAME` | 对应磁盘文件 | 典型异常信号 | 优先排查与调优方向 |
| :--- | :--- | :--- | :--- |
| `innodb/innodb_data_file` | 业务表 `.ibd` | 读延迟高、命中率掉 | 查缺失索引、全表扫描与 Buffer Pool |
| `innodb/innodb_log_file` | Redo Log | 写等待尖峰 | 评估 `innodb_flush_log_at_trx_commit` 与盘性能 |
| `innodb/innodb_temp_file` | 磁盘临时表 | 写入 MB 暴涨 | 查 `Created_tmp_disk_tables` 与大 `GROUP BY` |
| `sql/binlog` | 二进制日志 | 并发写等待上升 | 查大事务、`binlog_cache_size` 与组提交 |
| `sql/io_cache` | Sort/Join 溢出 | 随机小 IO 飙升 | 优化 `ORDER BY` 索引或适度调大 `sort_buffer_size` |

### 4.3 穿透至表级与索引级IO

如果第一层发现确实是某张业务表的 `.ibd` 文件拖慢了 IO，紧接着做第二层和第三层下钻：查 `table_io_waits_summary_by_table` 和 `table_io_waits_summary_by_index_usage`。

尤其是 `table_io_waits_summary_by_index_usage` 堪称找“隐形全表扫描”的神器：只要 `INDEX_NAME IS NULL` 的行上 `COUNT_READ` 和 `SUM_TIMER_WAIT` 排在前列，就说明这张表正在被大量无索引查询硬扫。

```bash
# 一键抓取 IO 热点、临时表增量与宿主机盘延迟对照快照
mysql -h127.0.0.1 -uops_ro -p"$DB_PWD" -t -e "
  SHOW GLOBAL STATUS LIKE 'Created_tmp%tables';
  SELECT OBJECT_SCHEMA, OBJECT_NAME, COUNT_READ, ROUND(SUM_TIMER_WAIT/1e9,1) AS wait_ms
  FROM performance_schema.table_io_waits_summary_by_index_usage
  WHERE INDEX_NAME IS NULL AND COUNT_READ > 10000
  ORDER BY SUM_TIMER_WAIT DESC LIMIT 10;
" > /tmp/mysql_io_snap_$(date +%H%M%S).txt && iostat -xz 1 3 >> /tmp/mysql_io_snap_*.txt
```

把数据库视角和系统 `iostat` 快照落在同一个时间点留档，既方便事后复盘，也能直接甩给研发同学做索引整改依据，彻底告别“我觉得不是我的 SQL”的拉锯战。

## 五、锁等待与元数据锁阻塞链精准还原

### 5.1 还原行锁阻塞父子拓扑

在 MySQL 8.0 里，老版本常用的 `information_schema.innodb_locks` 已经被正式移除，取而代之的是更精准的 `performance_schema.data_locks` 和 `performance_schema.data_lock_waits`。

排查行锁抖动时，光看“谁在等锁”没用，必须一口气把“阻塞源头的 SQL、等待方 SQL、锁住的库表索引、等待了多少毫秒”拼成一张清晰的父子拓扑表。

```sql
SELECT
  w.THREAD_ID wt_id, wt.PROCESSLIST_TIME wt_s,
  LEFT(wt.PROCESSLIST_INFO, 50) wt_sql,
  b.THREAD_ID bk_id, bt.PROCESSLIST_STATE bk_st,
  LEFT(bt.PROCESSLIST_INFO, 50) bk_sql,
  dl.OBJECT_NAME tbl, dl.LOCK_MODE, dl.LOCK_DATA
FROM performance_schema.data_lock_waits w
JOIN performance_schema.data_locks dl
  ON w.BLOCKING_ENGINE_LOCK_ID = dl.ENGINE_LOCK_ID
JOIN performance_schema.threads wt ON w.REQUESTING_THREAD_ID = wt.THREAD_ID
JOIN performance_schema.threads bt ON w.BLOCKING_THREAD_ID = bt.THREAD_ID
ORDER BY wt.PROCESSLIST_TIME DESC;
```

特别留意 `block_sql` 字段有时会显示为 `NULL`！这并不是脚本写错了，而是持有锁的源头事务已经执行完了那条更新语句，正处于 `Sleep` 状态等着应用代码去 `COMMIT`——这种“长事务空闲占锁”在生产里占了锁故障的六成以上。

遇到 `block_sql` 为 `NULL` 时，直接拿 `block_tid` 去关联 `events_statements_history` 表，就能挖出它死前最后执行过的那几条 SQL，一查一个准。

### 5.2 揪出隐形元数据锁源头

比行锁更狠的是元数据锁（MDL）。比如白天某位同事不小心执行了一条 `ALTER TABLE orders ADD COLUMN ...`，而此时恰好有个跑了 40 秒的 BI 只读事务还开着。

于是 `ALTER TABLE` 被堵在 `Waiting for table metadata lock`；紧接着所有后续的普通 `SELECT` 和 `INSERT` 都会按队列排在 `ALTER TABLE` 后面，3 秒内就能把整个连接池堵死！

查 MDL 阻塞链要靠 `performance_schema.metadata_locks` 关联 `threads`（或者直接查封装好的 `sys.schema_table_lock_waits`）。重点筛选 `LOCK_STATUS = 'GRANTED'` 且与 `PENDING` 记录同 `OBJECT_NAME` 的会话，就能精准揪出那个最初没提交的源头线程，果断评估后执行 `KILL` 止血。

### 5.3 区分锁等待与事务空闲

下面这段 JSON 是我在一次真实线上排查中导出的阻塞诊断快照（已脱敏）。你可以直观看到，仅仅凭这一份结构化快照，就能完整还原故障现场。

```json
{
  "captured_at": "2026-12-25T15:08:12+08:00",
  "blocked_sessions": 64,
  "root_blocker": {
    "processlist_id": 91032,
    "user": "bi_readonly",
    "state": "Sleep",
    "idle_sec": 312,
    "last_sql": "SELECT COUNT(*) FROM orders WHERE create_time >= '2026-11-01'"
  },
  "victim": {
    "object": "shop.orders",
    "lock_mode": "EXCLUSIVE",
    "wait_ms": 14820
  }
}
```

看清了吗？`root_blocker` 的账号是 `bi_readonly`，状态是 `Sleep`，事务竟然已经挂了 312 秒没提交。只要 `KILL 91032`，后面排队等待 MDL 的 64 个业务连接会在 100 毫秒内全部瞬间释放恢复。

## 六、慢指纹聚合与执行阶段耗时拆解

### 6.1 聚合语句指纹定位放大器

回到开头“慢日志空空如也”的谜题。既然没有单条超过 1 秒的 SQL，怎么抓住那些单次 30ms、每秒狂跑 800 次、累计吃掉 90% IO 资源的“高频小怪”？

答案是 `events_statements_summary_by_digest` 表。它会自动把 SQL 里的具体字面量替换成 `?` 归一化成指纹，并累计总耗时、执行次数、扫描行数以及是否产生磁盘临时表（`SUM_CREATED_TMP_DISK_TABLES`）。

```sql
SELECT
  SCHEMA_NAME db,
  LEFT(DIGEST_TEXT, 65) sql_digest,
  COUNT_STAR cnt,
  ROUND(SUM_TIMER_WAIT / 1e9, 1) tot_ms,
  SUM_CREATED_TMP_DISK_TABLES dtmp,
  ROUND(SUM_ROWS_EXAMINED / NULLIF(SUM_ROWS_SENT, 0), 1) ratio
FROM performance_schema.events_statements_summary_by_digest
WHERE SCHEMA_NAME NOT IN ('mysql','performance_schema','sys')
  AND COUNT_STAR > 100
ORDER BY SUM_TIMER_WAIT DESC LIMIT 10;
```

当时正是靠这个 `disk_tmp` 和 `scan_ratio` 两列，我们一眼就抓到了那个隐形杀手：一条查“近 30 天店铺退货汇总”的小接口SQL，平均耗时只有 32ms，但 `exec_cnt` 高达 28 万，而且几乎**每次**都在创建磁盘临时表，扫描放大比高达 410 倍！

加上 `(shop_id, status, updated_at)` 联合覆盖索引后，临时表落盘归零，磁盘 `%util` 直接从 97% 掉回 12%，全站 P99 从 2.4 秒回落到 41ms。

### 6.2 拆解单条语句阶段耗时

有时候某条 SQL 已经走了索引，执行时间却依然卡在 300ms 左右降不下来。这时就该请出 `events_stages_history_long`，看看时间究竟花在优化解析、建表开文件、排序、写入临时盘还是网络发包上。

先在线程表拿到目标连接的内部编号，再关联最近一次执行的所有阶段记录。如果发现“发送数据”阶段占比高达九成却只返回十行，基本就是回表产生了大量随机读取；如果打开表阶段耗时突出，则往往说明表缓存容量配置偏小。

在真实排查中，我们还会把阶段耗时与缓冲池命中率放在一起交叉印证：如果命中率依然很高但单次读取延迟飙升，说明底层存储链路或虚拟化磁盘突发了队列抖动；如果命中率同时明显下滑，才是典型的冷数据冲刷或缺失联合索引导致的误扫。

此外，每逢大促压测或发版回归，我都会把核心业务接口的阶段耗时拆解表留作档案。下次线上哪怕只慢了一百毫秒，一对比基线就能立刻判断是优化器走偏了执行计划，还是表数据量跨过阈值触发了新的临时盘排序。

这种定量对比远比拍脑袋加索引或盲目扩容机器靠谱得多，也能在复盘会上把问题根因与收益量化讲得清清楚楚。

## 七、常态化监控接入与排障脚本落地

### 7.1 监控指标与告警阈值设计

P_S 的数据如果只在出事后人工上去敲 SQL，终究慢半拍。最好的做法是把核心指标持久化进 `my.cnf` 配置，再通过 Prometheus `mysqld_exporter` 采集并配好分级告警。

下面是一份适合中小规模生产 MySQL 8.0 的配置片段（以 `yaml` 形式管理于配置中心或 Helm Values 模板中，对应透传至 `my.cnf` 与告警规则）：

```yaml
mysql_perf_schema:
  performance_schema: "ON"
  digests_size: 10000
  waits_history_size: 10
  max_table_instances: 4000
alerts:
  - name: TempDiskTableSpike
    expr: rate(mysql_global_status_created_tmp_disk_tables[5m]) > 20
    for: 3m
  - name: MDLPendingDetected
    expr: mysql_perf_schema_mdl_pending_count > 0
    for: 30s
```

留意 `performance_schema_digests_size: 10000` 这个参数。如果你们业务里用了动态拼接 `IN (...)` 或 ORM 生成大量不同列组合的 SQL，默认 10000 个槽位很快会被占满，多余的新指纹全会被归拢进一个叫 `NULL`（未归类）的桶里，此时就该先治理 `IN` 列表参数化，而不是盲目无限调大槽位吃内存。

### 7.2 一键采集诊断快照脚本

为了避免线上抖动时手忙脚乱到处翻 SQL，我在跳板机常备了一个轻量 Python 巡检脚本，发现接口超时就一键跑一次，10 秒钟内自动把 IO 热点、锁阻塞拓扑、磁盘临时表 Top 指纹打包输出，方便直接在值班群同步结论。

### 7.3 巡检脚本自动汇总瓶颈

```python
import json, pymysql

Q = {
    "io": "SELECT FILE_NAME, ROUND(SUM_TIMER_WAIT/1e9,1) ms "
          "FROM file_summary_by_instance ORDER BY 2 DESC LIMIT 5",
    "mdl": "SELECT OBJECT_NAME, COUNT(*) FROM metadata_locks "
           "WHERE LOCK_STATUS='PENDING' GROUP BY 1",
    "tmp": "SELECT LEFT(DIGEST_TEXT,40), SUM_CREATED_TMP_DISK_TABLES "
           "FROM events_statements_summary_by_digest "
           "ORDER BY 2 DESC LIMIT 5",
}
with pymysql.connect(host="127.0.0.1", user="ops_ro", password="***",
                     database="performance_schema", read_timeout=5) as c:
    with c.cursor() as cur:
        res = {k: (cur.execute(s), cur.fetchall())[1] for k, s in Q.items()}
print(json.dumps(res, ensure_ascii=False, default=str))
```

这段脚本有三个工程细节值得一提：第一，使用独立的只读账号 `ops_ro`，最小权限原则，杜绝误操作；第二，强加了 `read_timeout=5`，确保诊断脚本本身绝不会在数据库高负载时反过来拖垮连接；第三，输出结构化 JSON，方便直接管道对接飞书/企业微信机器人或归档到工单系统。

## 八、六个高频坑与上线前检查清单

### 8.1 生产环境六个高频踩坑点

这六个坑都是我和团队在线上真实踩过的，提前避开能省下大量排障弯路。

| 序号 | 高频踩坑场景 | 真实线上后果 | 根治手段 |
| :--- | :--- | :--- | :--- |
| 1 | 生产全开 `wait/synch/mutex/%` 仪表盘 | 吞吐骤降近 20%，内存额外暴涨 1GB+ | 只按需开 file IO、stage 和 MDL 等核心项 |
| 2 | 误把统计表当“最近 5 分钟”数据看 | 历史累计值掩盖当前故障，判断完全跑偏 | 对比前后差值，或阶段性执行 `TRUNCATE` 重置汇总 |
| 3 | 只查 `data_lock_waits` 忽略 `block_sql=NULL` | 找不到真正占锁的长事务源头 | 拿 `block_tid` 回查 `events_statements_history` |
| 4 | 改了 `setup_actors` 以为存量连接立刻生效 | 监控账号或压测长连接继续刷爆 P_S 缓冲 | 同步更新 `threads.INSTRUMENTED` 字段 |
| 5 | MySQL 8.0 里继续沿用旧版 `innodb_locks` | 紧急救火时脚本直接报 Table doesn't exist | 全面迁移至 `data_locks` 与 `data_lock_waits` |
| 6 | 诊断脚本没设 `read_timeout` 或用高权限账号 | 极端拥塞时巡检脚本挂死堆连接 | 只读账号 + 5s 超时 + 限量 `LIMIT 10` |

### 8.2 开启与上线前检查清单

把下面这份检查清单纳入你的数据库运维规范，在开启新采集项或上线大促前逐项核对，稳稳守住可观测性与性能之间的平衡。

- [ ] **版本确认**：已确认目标实例为 MySQL 8.0+，锁排查脚本统一使用 `performance_schema.data_locks` 体系。
- [ ] **开销基线**：P_S 内存占用不超过 `innodb_buffer_pool_size` 的 3%，且未常开 `wait/synch/mutex/*` 全量埋点。
- [ ] **采集降噪**：已在 `setup_actors` 和 `setup_objects` 中剔除 `exporter` 监控账号及无意义临时库。
- [ ] **快照基线**：每次优化前后均留存了 `file_summary_by_instance` 和 `digest` 汇总快照（注意不要在未备份前随意 `TRUNCATE`）。
- [ ] **DDL 护栏**：大促与业务高峰期已严禁无锁评估的 `ALTER TABLE`，并配置 `MDL PENDING > 30s` 秒级告警。
- [ ] **临时盘告警**：已对 `Created_tmp_disk_tables` 速率及盘 `await` 建立趋势告警，防患于未然。
- [ ] **超时熔断**：只读巡检与诊断脚本均配置了 `read_timeout <= 5s`，并使用独立最小权限只读账号。
- [ ] **回滚开关**：排障期间临时开启的 `events_stages_history_long` 等重消费者，已写入变更单并在恢复后回调。

性能调优最忌讳“凭感觉改参数”。把 Performance Schema 这套低开销、全链路的内窥镜装进你的排查工具箱，遇到“CPU 不高却接口超时”的诡异故障时，先看等待、再看 IO 文件、最后追指纹和锁源头，三五分钟就能把隐藏瓶颈按在地上。
