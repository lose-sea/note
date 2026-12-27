# MySQL 临时表与排序优化实战：Using filesort 与内存溢出治理

> 去年双十一晚高峰，订单中心的一条列表查询在并发 1,800 QPS 时突然把 `/tmp` 分区打到 92% 告警线。
> 接口 P99 从 85ms 直线飙到 4.8 秒，数据库监控里 `Created_tmp_disk_tables` 每分钟暴增 38,000 次。
> 最后定位到罪魁祸首并不是服务器配置不够，而是 `Using filesort` 叠加宽行排序触发了海量磁盘归并临时表。

## 一、识别临时表与排序的性能雪崩

很多同学看到 `EXPLAIN` 里出现 `Using filesort` 就下意识以为“一定会写磁盘”。其实不然，filesort 只是说明 MySQL 无法直接按索引顺序输出数据，需要额外走一遍排序阶段；真正的灾难在于**排序数据装不下内存，被迫落盘做外部归并排序**。

### 1.1 晚高峰磁盘暴涨复盘

当时出事的 SQL 长得非常普通：运营后台和移动端共用了按状态筛选、按更新时间倒序、带 `OFFSET` 的订单查询。测试库只有 8 万条数据时，这条 SQL 只要 32ms，谁都没放在心上。

上线一个月后，热表涨到 1,400 万行，且里面挂着 `remark`（`VARCHAR(2000)`）和 `ext_json` 两个大字段。晚高峰一上来，几百个并发同时把几十万行候选数据塞进排序缓冲区和临时表，磁盘 IO 瞬间被写满，整个实例的正常下单事务都被拖慢了 5 倍。

### 1.2 执行计划中的关键信号

排查这类问题时，我第一眼永远先看 `EXPLAIN` 的 `Extra` 列和 `EXPLAIN ANALYZE` 的真实行数。不同提示背后的代价完全不在一个量级。

| Extra 关键提示 | 真实含义 | 性能风险 | 首要优化方向 |
| --- | --- | --- | --- |
| `Using filesort` | 无法借用索引顺序，需额外排序 | 中到高（看行数与行宽） | 调整联合索引顺序 |
| `Using temporary` | 需创建内部临时表暂存中间结果 | 高（遇大字段极易落盘） | 消除不必要 `GROUP/DISTINCT` |
| `Backward index scan` | 沿索引叶子节点反向扫描 | 低（通常可接受） | 确认 8.0 降序索引需求 |
| `Using index` | 覆盖索引，无需回表读数据行 | 极低（理想状态） | 保持索引紧凑防膨胀 |
| `Using index condition` | 索引下推减少回表次数 | 低（正向优化） | 确认筛选率是否足够高 |

看到 `Using filesort` 和 `Using temporary` 同时出现时，一定要警觉。这通常意味着 SQL 不仅要先把数据归并去重进临时表，还要把整张临时表再按另一个维度排一次序。

日常做 SQL 评审时，我也养成了一个固定习惯：只要变更脚本涉及百万级以上大表的列表查询、统计报表或导出接口，必须附带准生产库真实数据量下的执行计划截图，绝不拿几百行开发测试库的结果直接放行上线。

## 二、拆解 filesort 两种排序算法

要想不靠猜调参数，必须先搞清楚 MySQL 8.0 在内存和磁盘里到底怎么排序。优化器会在**单路排序**和**双路排序**之间按行宽自动选型，而某些带 `LIMIT` 的查询还会走更省内存的**优先队列排序**。

```mermaid
flowchart TD
    Q[执行带 ORDER BY 查询] --> IDX{能否直接走索引顺序}
    IDX -->|是| OK[直接顺序读取返回]
    IDX -->|否| LIM{是否有小 LIMIT}
    LIM -->|是且装得下内存| PQ[优先队列排序 Priority Queue]
    LIM -->|否| W{排序行长 <= max_length_for_sort_data}
    W -->|是| SP[单路排序 pack_keys/all_fields]
    W -->|否| TP[双路排序 rowid 回表]
    SP --> MEM{sort_buffer 装得下?}
    TP --> MEM
    MEM -->|是| FAST[纯内存排序完成]
    MEM -->|否| DISK[切分文件落盘外部归并]
```

### 2.1 双路与单路排序机制

**双路排序（rowid 模式）** 比较省内存。它只把“排序键 + 主键 ID”塞进排序缓冲区，排完序后再拿主键逐条回表取其他查询列。代价是多了一轮随机回表 IO，数据量不大时反而比单路慢。

**单路排序（all fields 模式）** 则是把 `ORDER BY` 键连同 `SELECT` 需要的所有列一股脑塞进 `sort_buffer`。好处是排完直接返回，彻底省掉第二次回表；坏处是**如果你写了 `SELECT *` 或者带了大 `VARCHAR` 列，排序缓冲区瞬间就被撑爆**。

在 MySQL 8.0.20 之后，针对排序长字段做了变长编码优化（`packed_addon_fields`），但在遇到 `TEXT`/`BLOB`/`JSON` 或宽 `VARCHAR` 列时，内存膨胀依然非常凶猛。

尤其容易被忽视的是字符集放大效应。如果表字段用了 `utf8mb4` 编码，一个看似只有两百个字符的 `VARCHAR(200)` 列，在内存计算最大可能长度时可能会按每字符四字节估算成八百字节，实际存的中文不多，却提前把优化器逼进慢速的双路回表模式，或者让内存缓冲区有效利用率暴跌。

### 2.2 落盘归并的触发条件

一旦待排序字节数超过会话级 `sort_buffer_size`，MySQL 就会把当前缓冲区排好序写入临时文件，清空后继续读下一批，最后用多路归并把所有临时文件拼成最终结果。这个过程每次发生，监控指标 `Sort_merge_passes` 都会上涨。

三种排序模式的特征对比如下表所示。

| 排序模式 | 存入缓冲区的内容 | 二次回表 | 内存敏感度 | 典型触发场景 |
| --- | --- | --- | --- | --- |
| 优先队列（PQ） | 仅维护 Top N 元素 | 视情况 | 很低 | `ORDER BY ... LIMIT 20` |
| 单路（packed/all） | 排序键 + 全部查询列 | 无 | 极高（忌 `SELECT *`） | 行宽较窄的普通排序 |
| 双路（rowid） | 排序键 + 主键 ID | 有（随机读） | 较低 | 行宽超阈值或含大字段 |

## 三、内部临时表转磁盘的五大元凶

除了 filesort 产生临时排序文件，`GROUP BY`、`DISTINCT`、`UNION`、派生表物化和多表 `JOIN` 后的 `ORDER BY` 都会创建内部临时表。只要触发**内存转磁盘**，延迟立刻跳涨一个数量级。

### 3.1 内存临时表的硬上限

排查现场的第一件事，是看全局计数器到底有没有持续落盘，而不是盯着平均 CPU 发呆。

```sql
SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Created_tmp_tables',
  'Created_tmp_disk_tables',
  'Sort_merge_passes',
  'Sort_scan',
  'Sort_rows'
);

SHOW GLOBAL VARIABLES WHERE Variable_name IN (
  'internal_tmp_mem_storage_engine',
  'tmp_table_size',
  'max_heap_table_size',
  'temptable_max_ram',
  'sort_buffer_size'
);
```

注意一个高频误区：在 MySQL 8.0 里默认的内存临时表引擎是 `TempTable`，它受 `temptable_max_ram` 控制（默认 1GB，超出后先溢出到 mmap 文件或 InnoDB 磁盘临时表）；而如果显式指定成老的 `MEMORY` 引擎，上限则是 `MIN(tmp_table_size, max_heap_table_size)`，**只调大其中一个参数根本不生效**。

### 3.2 大字段与存储引擎差异

工程里真正把内存临时表逼到磁盘的，基本逃不出下面五个原因。

| 触发元凶 | 底层原因 | 现象特征 | 根治手段 |
| --- | --- | --- | --- |
| 含 `BLOB`/`TEXT`/`JSON` | `MEMORY` 引擎不支持；`TempTable` 易膨胀 | 单次查询即落盘 | 拆出大字段，禁止进聚合查询 |
| 超出内存容量上限 | 超过 `temptable_max_ram` 或 `min` 阈值 | 并发高时集中抖动 | 先做条件过滤缩小中间集 |
| 存在超长 `VARCHAR` | 老版本或 `MEMORY` 按最大定长分配 | 实际 20 字却占 8KB | 按需投影并合理收紧列宽 |
| `UNION` 默认去重 | 隐式执行全集临时表排序去重 | 临时表行数翻倍 | 确认无重复时改用 `UNION ALL` |
| `SELECT *` 加排序 | 宽行直接打爆 `sort_buffer_size` | `Sort_merge_passes` 飙升 | 显式列名或改用延迟关联 |

所以我在 Code Review 里有一条硬规矩：**任何带 `GROUP BY`、`DISTINCT` 或 `ORDER BY` 的线上查询，绝不允许出现 `SELECT *`**。哪怕你只少投影两个 1KB 的字段，sort_buffer 的有效容纳行数就能翻三倍。

对于运营后台必须执行的跨月汇总导出任务，我们的原则是彻底剥离在线主库。通过从库或专门的分析型只读副本承载这类容易触发磁盘临时表的大查询，并给导出接口加上时间跨度限制与并发排队锁，避免一个运营同学连点三次“导出全年报表”就把整个线上集群拖垮。

## 四、用优化器轨迹定位排序代价

当一条 SQL 看着有索引却依然走了 filesort，凭肉眼猜优化器为什么放弃索引往往会走弯路。最直接的办法是打开会话级 `optimizer_trace`，把优化器的真实算账过程完整抓出来。

### 4.1 抓取单条慢查询轨迹

`optimizer_trace` 开销较大，千万别在全局打开，只在测试环境或单条诊断会话里临时开启，跑完立刻关掉。

```sql
SET SESSION optimizer_trace = 'enabled=on';
SET SESSION optimizer_trace_max_mem_size = 1048576;

SELECT id, order_no, status, total_amount, updated_at
FROM orders
WHERE shop_id = 42 AND status IN (2, 3, 4)
ORDER BY updated_at DESC
LIMIT 20 OFFSET 2000;

SELECT TRACE FROM information_schema.OPTIMIZER_TRACE\G
SET SESSION optimizer_trace = 'enabled=off';
```

### 4.2 读懂关键排序指标字段

在动辄几百行的 JSON 输出里，你不用从头读到尾，直接搜 `filesort_summary` 和 `filesort_execution` 这两段就行。下面是一段来自我们复盘现场的真实脱敏片段。

```json
{
  "filesort_summary": {
    "memory_available": 262144,
    "key_size": 12,
    "row_size": 684,
    "max_rows_per_buffer": 374,
    "num_rows_estimate": 48200,
    "num_rows_found": 45120,
    "sort_algorithm": "std::sort",
    "sort_mode": "<fixed_sort_key, packed_addon_fields>",
    "peak_memory_used": 262144,
    "num_tmp_files": 14,
    "sort_key": "orders.updated_at DESC"
  }
}
```

看这几个数字就能秒懂为什么慢了：`row_size` 高达 684 字节，默认的 256KB `sort_buffer_size`（`memory_available: 262144`）一次只能装下 **374 行**。候选集却有 45,120 行，结果被迫切分出 **14 个磁盘临时归并文件**（`num_tmp_files: 14`），不爆盘才怪。

同时注意 `LIMIT 20 OFFSET 2000` 为什么没走轻量的优先队列排序：因为真正需要的行数其实是 `2000 + 20 = 2020` 行，算下来 `2020 * 684` 超过 1.3MB，远大于 `sort_buffer_size` 的 256KB，所以优化器直接放弃了优先队列，退回全量落盘归并。

排查过程中如果发现 `num_rows_estimate` 与 `num_rows_found` 偏差超过五倍，往往说明表的统计信息已经严重过时，导致优化器误判了候选集规模。此时不要急着改写 SQL，先在低峰期执行一次 `ANALYZE TABLE` 刷新索引基数统计，很多时候执行计划自己就会回到正确的轨道上。

## 五、索引设计与 SQL 改写实战

调大内存永远只是止痛药，**用索引和改写直接消除排序与宽行搬运**才是治本之道。我们在这次故障里同时用上了三板斧：覆盖联合索引、延迟关联以及游标分页。

### 5.1 联合索引消除排序原理

很多人建索引习惯把高选择度的等值列和范围列混在一起。记住最左前缀黄金法则：**等值过滤列放前面，排序列紧跟其后；遇到 `IN` 多值或范围条件（`>`, `<`, `BETWEEN`）时，后面的索引列就无法直接提供全局有序性**。

刚才那条查询里 `status IN (2, 3, 4)` 是多值列表，即使建了 `(shop_id, status, updated_at)`，不同 `status` 分片里的 `updated_at` 也是局部有序、全局无序的，所以依然躲不开 filesort。

### 5.2 延迟关联与游标分页

如果业务允许翻页改成“加载更多”，直接上游标分页能把深分页开销压到 O(1)。如果后台必须支持跳页，则用**延迟关联（Deferred Join）**先在紧凑的覆盖索引里把主键排完、截取出目标 20 个 ID，最后再回表 20 次取大字段。

```sql
-- 1. 建立紧凑联合索引，覆盖筛选与排序列
ALTER TABLE orders
  ADD INDEX idx_shop_updated_status (shop_id, updated_at DESC, status),
  ALGORITHM=INPLACE, LOCK=NONE;

-- 2. 后台深跳页改写为延迟关联，避免宽行进入排序缓冲区
SELECT o.id, o.order_no, o.status, o.total_amount, o.remark
FROM orders o
INNER JOIN (
  SELECT id
  FROM orders
  WHERE shop_id = 42 AND status IN (2, 3, 4)
  ORDER BY updated_at DESC, id DESC
  LIMIT 20 OFFSET 2000
) t ON t.id = o.id
ORDER BY o.updated_at DESC, o.id DESC;
```

移动端列表则彻底干掉 `OFFSET`，改用 `(updated_at, id)` 复合游标翻页。我们还写了一个轻量的 CI 回归脚本，在每次发版前自动对核心慢查询跑一遍 `EXPLAIN`，防止有人不小心把索引写失效。

```python
import pymysql

def assert_no_disk_sort(conn, sql: str) -> None:
    with conn.cursor(pymysql.cursors.DictCursor) as cur:
        cur.execute(f"EXPLAIN FORMAT=JSON {sql}")
        plan = cur.fetchone()["EXPLAIN"]
        if '"using_temporary_table": true' in plan:
            raise AssertionError(f"检测到临时表风险: {sql[:60]}")
        cur.execute(f"EXPLAIN ANALYZE {sql}")
        analyze_out = "\n".join(r["EXPLAIN"] for r in cur.fetchall())
        if "Sort:" in analyze_out and "rows=20 " not in analyze_out:
            print("警告：存在非预期大集合排序\n", analyze_out[:260])
```

这里有个细节值得提醒：新建 `(shop_id, updated_at DESC, status)` 索引时，`updated_at DESC` 在 MySQL 8.0 原生支持降序索引，且 `status` 放在排序列之后依然能在索引叶子节点内做索引下推过滤，**彻底避开了多值 `IN` 打断排序的问题**。

当然，联合索引也不是越多越好。每新增一个包含时间与状态的二级索引，都会带来额外的写入维护成本与缓冲池内存占用，尤其订单表每秒写入几千行时更容易引发页分裂。我们通常把单张核心热表的二级索引总数控制在五个以内，上线新索引的同时会结合 `performance_schema` 里的未使用索引清单，顺手清理掉历史上没人命中的冗余旧索引。

还有一个高频改写技巧是拆解复杂排序条件。遇到业务要求 `ORDER BY is_top DESC, updated_at DESC` 这类跨列混排时，如果两个列方向不一致且版本较老，容易退回全量排序；升级到 MySQL 8.0 后直接建立匹配方向的混合升降序联合索引，或者把置顶数据单独拆成一条最多几十行的轻量查询再在应用层合并，实测延迟往往只有原来的二十分之一。

## 六、内存参数调优与容器磁盘隔离

SQL 改完后，再来看数据库参数配置。很多人遇到 filesort 慢的第一反应就是把 `sort_buffer_size` 一口气调到 64MB，这是我见过最容易把生产库直接调到 OOM 崩溃的危险操作。

### 6.1 核心参数安全取值范围

原因很简单：**`sort_buffer_size` 是线程会话级分配的**，只要执行排序就会按需申请内存。如果突发 300 个并发排序，每人抢 64MB 就是 19.2GB 内存，Linux OOM Killer 直接就把 `mysqld` 杀掉了。

下面这份 `my.cnf` 片段是我们 8 核 32G 生产实例经过双十一验证后的稳妥基线。

```ini
[mysqld]
# 会话级排序缓冲区，严禁盲目调大防 OOM
sort_buffer_size = 2M
read_rnd_buffer_size = 1M
max_length_for_sort_data = 4096

# MySQL 8.0 TempTable 引擎全局内存上限与溢出策略
internal_tmp_mem_storage_engine = TempTable
temptable_max_ram = 1G
temptable_use_mmap = OFF

# 兼容 MEMORY 引擎时的成对上限
tmp_table_size = 64M
max_heap_table_size = 64M
```

特别注意 `temptable_use_mmap = OFF` 这个参数（8.0.28+ 版本行为需核对文档）。线上经验表明，把溢出直接落到独立挂载的临时 SSD 磁盘 `tmpdir` 上，比走内存映射更容易做容量监控和磁盘隔离，不会把操作系统 PageCache 挤兑得难以诊断。

此外，在开启主从复制的集群里，别忘了检查临时表所在盘的 IO 吞吐与告警阈值。即使已经把大查询引流到从库，如果从库的临时目录打满导致回放线程中断，一样会引发主从延迟飙升甚至只读流量切换雪崩。稳妥的做法是主备节点统一标准化临时目录挂载规范，把盘满风险提前挡在变更门禁之外。

### 6.2 多并发下避免 OOM 风险

对于容器化部署的 MySQL，务必把 `tmpdir` 挂到单独的 PVC 或限额 `emptyDir`，绝不要和根分区 `/` 或 `datadir`（redo/binlog）混在一块盘上，防止一条失控 SQL 把磁盘写满导致主库彻底停摆。

```yaml
spec:
  containers:
    - name: mysql
      resources:
        limits:
          memory: 32Gi
      volumeMounts:
        - name: mysql-tmp
          mountPath: /var/lib/mysql-tmp
  volumes:
    - name: mysql-tmp
      emptyDir:
        sizeLimit: 20Gi
```

各核心参数调优前后的取舍与边界风险整理如下表。

| 参数名 | 作用域 | 8.0 默认值 | 推荐基线 | 调过大后的核心风险 |
| --- | --- | --- | --- | --- |
| `sort_buffer_size` | 会话级 | 256 KB | 2 MB ～ 4 MB | 并发飙高触发 OOM Killer |
| `read_rnd_buffer_size` | 会话级 | 256 KB | 1 MB ～ 2 MB | 回表缓冲浪费连接内存 |
| `temptable_max_ram` | 全局级 | 1 GB | 1 GB ～ 2 GB | 挤占 InnoDB Buffer Pool |
| `tmp_table_size` | 会话级 | 16 MB | 64 MB | 与 `max_heap_table_size` 不一致无效 |
| `max_length_for_sort_data` | 会话级 | 4096 | 4096（慎改） | 强行单路导致更快落盘 |

## 七、监控告警与六个高频避坑总结

光改完 SQL 还不够，必须建立起能提前 10 分钟预警的观测体系，否则下次新需求上线又带进来一条宽行排序 SQL，我们还是会两眼一抹黑。

### 7.1 核心监控指标与阈值

我们直接通过 `performance_schema` 聚合统计，按小时拉取触发磁盘临时表与多轮归并排序的 Top 10 SQL 指纹。

```sql
SELECT
  DIGEST_TEXT,
  COUNT_STAR AS exec_cnt,
  SUM_CREATED_TMP_DISK_TABLES AS disk_tmp,
  SUM_SORT_MERGE_PASSES AS merge_passes,
  ROUND(AVG_TIMER_WAIT / 1e9, 2) AS avg_ms
FROM performance_schema.events_statements_summary_by_digest
WHERE SUM_CREATED_TMP_DISK_TABLES > 0
   OR SUM_SORT_MERGE_PASSES > 0
ORDER BY SUM_CREATED_TMP_DISK_TABLES DESC, SUM_SORT_MERGE_PASSES DESC
LIMIT 10;
```

同时在运维排障机上保留一套快速巡检命令，磁盘告警触发后 30 秒内就能定位到底是不是临时文件暴涨。

```bash
# 1. 检查 MySQL 独立 tmpdir 实时占用与大文件
df -h /var/lib/mysql-tmp
lsof +L1 | grep -i mysql | head -n 10

# 2. 从慢日志中按排序与临时表维度快速聚合 Top 5
pt-query-digest --order-by Query_time:sum --limit 5 \
  /var/log/mysql/slow.log
```

经过“联合索引重构 + 延迟关联 + 游标分页 + tmpdir 隔离”组合拳治理后，同样 1,800 QPS 晚高峰的实测指标变化如下表。

| 核心压测指标 | 治理前（晚高峰崩溃态） | 治理后（稳态运行） | 改善结果 |
| --- | --- | --- | --- |
| 订单列表 QPS | 210（严重阻塞） | 1,850（轻松扛住） | 提升 8.8 倍 |
| 接口 P99 延迟 | 4,820 ms | 46 ms | 下降 99.0% |
| `disk_tmp` 占比 | 34.6%（每分钟 3.8 万） | 0.2%（仅离线报表） | 下降 99.4% |
| `Sort_merge_passes` | 14,200 次/分钟 | < 5 次/分钟 | 基本清零 |
| `/tmp` 磁盘占用峰值 | 92%（险些停库） | 6%（稳态低位） | 安全可控 |

### 7.2 排查与调优六个高频坑

这次治理后我整理了六个团队最容易再犯的高频坑，贴在部门 Wiki 最顶部。

1. **盲目把 `sort_buffer_size` 调成 64MB**：它是会话级不是全局级，并发一高内存瞬间爆掉，比落盘慢一点要致命得多（直接引发实例宕机）。
2. **只调 `tmp_table_size` 忘了改 `max_heap_table_size`**：两者取最小值生效，只改一个等于没改，监控里依然照常落盘。
3. **看到 `filesort` 就无脑加单列索引**：忽略了多值 `IN` 和范围条件会打断最左前缀有序性，加完索引依然在走排序。
4. **`tmpdir` 与 `datadir` 共用同一块磁盘**：一旦出现恶意慢查询写爆临时文件，redo/binlog 写不进去直接拖垮主库事务。
5. **用大 `OFFSET` 配 `SELECT *` 做接口分页**：即使有主键索引，宽行全量进入排序缓冲也会触发十几轮归并文件，必须改成延迟关联或游标分页。
6. **把大字段塞进 `GROUP BY` / `DISTINCT`**：`TEXT`/`JSON`/`VARCHAR(2000)` 一旦混进聚合列表，几乎 100% 提前溢盘，应先按 ID 聚合后再回表关联正文。

## 八、上线前检查清单与演练方案

每次核心库发布大版本 SQL 或新增列表接口前，我们都强制过一遍下面这张清单，并在准生产环境做一次容量演练。

### 8.1 上线前检查清单

| 序号 | 检查项 | 验收标准 | 核验方式 |
| --- | --- | --- | --- |
| 1 | 列表查询投影列 | 禁用 `SELECT *`，剔除无用大字段 | 代码审查 + SQL 扫描 |
| 2 | 排序与范围索引 | 确认 `IN`/范围列在排序列右侧 | `EXPLAIN` 与轨迹确认 |
| 3 | 深分页改写 | 移动端走游标，后台走延迟关联 | 压测 `OFFSET 10000` |
| 4 | `UNION` 去重审查 | 无去重需求统一改为 `UNION ALL` | SQL 静态审计 |
| 5 | 会话排序缓冲区 | `sort_buffer_size` 控制在 2M～4M | 核对线上 `my.cnf` |
| 6 | 成对参数一致 | `tmp_table_size == max_heap_table_size` | `SHOW VARIABLES` 校验 |
| 7 | 临时目录隔离 | `tmpdir` 独立挂载且设磁盘告警 | 检查 K8s/宿主机挂载 |
| 8 | 落盘告警规则 | `disk_tmp` 占比 > 5% 持续 3m 告警 | Grafana 演练触发 |

### 8.2 压测验收与回滚预案

演练时我建议故意用**超过生产 1.5 倍的行数**跑 `EXPLAIN ANALYZE` 和并发压测，观察 `Created_tmp_disk_tables / Created_tmp_tables` 比例是否稳在 1% 以内，同时确认 `Sort_merge_passes` 曲线接近一条贴地平线。

变更索引时务必使用 `ALGORITHM=INPLACE, LOCK=NONE` 并在低峰期执行；如果出现优化器选错索引导致耗时反升，第一时间先用 `FORCE INDEX` 或 `INDEX HINT` 临时止血，再通过 `optimizer_trace` 慢慢查统计信息偏差，切忌在高峰期直接 `DROP INDEX` 硬切。

回看整个治理过程，我最大的体会是：数据库性能问题很少靠拧一两个魔法参数就能根治。真正管用的是把“开发前写对查询、上线前看清轨迹、运行时做好磁盘与内存隔离、出问题有指标可追溯”连成闭环，只有这样，业务规模翻十倍时你才敢安稳睡个好觉。
