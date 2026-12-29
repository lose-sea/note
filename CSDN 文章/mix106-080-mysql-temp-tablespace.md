# MySQL 临时表空间治理实战：ibtmp1 暴涨排查

> 周五凌晨三点，一台 16C64G 的 MySQL 8.0 实例磁盘使用率从 43% 冲到 97%，可业务 QPS 曲线几乎是一条平线。
> 我登上机器只执行了一条 `ls -lh`，就看到数据目录里的 `ibtmp1` 已经涨到 187G。
> 更让人意外的是，罪魁祸首的 SQL 早就执行结束了，临时表空间却一点都没有缩回去。
> 这篇记录我从定位、止血到改 SQL、调参数、补监控的完整过程，每一步都给出可复制的命令和判断依据。

## 一、凌晨三点的磁盘告警现场

### 1.1 告警现场与时间线

告警短信来得很突然：`/data` 分区使用率 97%，而且趋势图还在往上翘。我先看监控，CPU 只有 18%，QPS 与前一天同一时段基本一致，iowait 也不算高。

这排除了流量打满的可能，说明是某个组件在闷头写磁盘。我按经验先排查 binlog、slow log、relay log 三个常客，它们都在几百 MB 的正常水位。

真正异常的是数据目录里的 `ibtmp1`。从文件 mtime 看，它在 02:10 左右开始增长，每分钟涨 3～5G，时间点正好对上财务日报的定时任务。

我把监控面板上的指标挨个核对了一遍：连接数 260 左右，处于历史中位；InnoDB 缓冲池命中率 99.1%；redo 写入速率没有抬升；只有 `/data` 的写入带宽在 02:10 后明显走高。这些信号排除了流量突增、慢查询堆积导致连接打满以及刷脏异常几种常见原因。

接着用 `lsof` 与 `stat` 对照文件时间和大小，确认是 `ibtmp1` 在持续增长，而且增长速度与磁盘剩余空间下降速度完全一致。到这一步，问题范围已经从“整台机器变慢”缩小到“临时表空间被某条语句撑大”。

### 1.2 三分钟止血判断

磁盘只剩 3% 时，第一原则是保住实例，别先纠结根因。我的顺序是：先找到正在跑的大查询，能 kill 就 kill，再评估是否需要重启释放空间。

当时我没有立刻重启实例，因为监控显示报表任务仍在跑，贸然重启会让正在写入的批处理失败，还可能把问题原样复现。所以我先确认是否有可终止的大查询，再决定是否走维护窗口。

这套判断我固化成了流程图，后面每次值班遇到磁盘告警都按这个顺序走，避免在慌乱中执行 `rm ibtmp1` 这种危险操作。流程图里最关键的分叉是“是否仍在增长”，它直接决定我们是把它当成活跃故障，还是历史残留来处理，后续动作完全不同。

```bash
# 1) 确认磁盘与数据目录大文件
df -h /data/mysql
ls -lh /data/mysql/ibtmp1 /data/mysql/ibdata1
du -sh /data/mysql/* 2>/dev/null | sort -h | tail -8

# 2) 确认临时表空间大小与持有它的进程
stat -c '%s bytes %n' /data/mysql/ibtmp1
lsof /data/mysql/ibtmp1 2>/dev/null | head -5

# 3) 10 秒内采样两次，判断是否仍在增长
stat -c '%s' /data/mysql/ibtmp1; sleep 10; stat -c '%s' /data/mysql/ibtmp1

# 4) 看临时表空间配置与上限
mysql -e "SHOW VARIABLES LIKE 'innodb_temp_data_file_path';"
```

```mermaid
flowchart TD
    A["磁盘使用率 97% 告警"] --> B["du 定位数据目录大文件"]
    B -->|ibtmp1 异常| C["确认临时表空间暴涨"]
    C --> D["查 INNODB_TEMP_TABLE_INFO"]
    D --> E{"是否仍在增长"}
    E -->|"是"| F["抓正在执行的大查询并评估 kill"]
    E -->|"否"| G["历史残留，等低峰重启"]
    F --> H["改 SQL、补索引、限流"]
    H --> I["观察 ibtmp1 停止增长"]
    G --> J["重启后 ibtmp1 回到 12M"]
    I --> J
    J --> K["补参数上限与监控告警"]
```

## 二、ibtmp1 的真实存储内容

### 2.1 共享临时表空间机制

`ibtmp1` 是 InnoDB 的共享临时表空间文件，存放所有会话共用的内部临时表数据。像 GROUP BY、ORDER BY、DISTINCT、UNION、派生表物化、窗口函数这些执行过程中的中间结果，都可能落到这里。

它和 `ibdata1` 最大的区别在生命周期：实例启动时创建，正常关闭或崩溃恢复后会被删除重建。文件里装的全是临时数据，但文件本身在运行期间只增不减。

换个角度看，它更像是 InnoDB 在运行期间临时借用的一块“草稿纸”。语句结束时草稿纸上的内容会被清空，但草稿纸本身的物理尺寸不会变，直到实例整体重启才会重新裁回初始大小。

MySQL 8.0 默认把内存临时表引擎换成了 TempTable。单张内存临时表超过 `temptable_max_ram` 后开始转储到磁盘，最终就是写进 `ibtmp1`。

这也解释了为什么有些实例磁盘水位会在一次大报表后永远抬高几个 G，即使之后再也没有类似查询。监控上它是一条平台线，而不是回落的曲线，很容易被值班同学误认为磁盘统计有延迟。

TempTable 引擎的引入让常规内存临时表更快，但也把“内存、mmap 文件、InnoDB 临时表空间”串成了一条三级路径。我们后面讨论的参数，基本都是围绕这条路径的闸门来设置的。

### 2.2 与其他日志文件对比

我见过同事把 `ibtmp1` 和 redo log 搞混，结果删错了文件。下面这张表是我给团队做培训时整理的，四个文件绝不能混为一谈。

| 文件 | 存放内容 | 运行期是否自动收缩 | 重启后行为 | 误删后果 |
|---|---|---|---|---|
| ibtmp1 | 内部临时表、排序与分组中间结果 | 否，只增不减 | 自动删除重建 | 实例异常，需重建 |
| ibdata1 | 系统表空间、数据字典、undo 段 | 否 | 保留 | 实例无法启动 |
| ib_logfile* | redo log 重做日志 | 循环覆盖 | 保留 | 崩溃恢复能力受损 |
| binlog | 逻辑变更日志 | 按保留策略过期 | 保留 | 主从与恢复链断裂 |

所以当有人提议直接删掉 `ibtmp1` 腾空间，答案一定是否定的：先 kill 查询，再走重启流程，绝不能手起刀落去 `rm` 一个正在被 InnoDB 打开的文件。

培训时我会强调一个判断口径：凡是 InnoDB 自己管理、又无法在线 truncate 的数据文件，都不要在实例运行期间直接操作文件系统。先弄清它属于数据、日志还是临时空间，再决定是 kill 会话、等低峰重启，还是调整保留策略。

## 三、五条SQL锁定真实元凶

### 3.1 查看临时表与空间分布

第一组 SQL 回答“现在有谁在占空间”。`INNODB_TEMP_TABLE_INFO` 能列出当前活跃的临时表行数，`INNODB_SESSION_TEMP_TABLESPACES`（8.0.13+）能看到每个会话各自占了多少临时表空间。

```sql
-- 当前活跃的临时表，按行数倒序
SELECT TABLE_ID, NAME, TABLE_SCHEMA, TABLE_NAME, ENGINE, ROWS
FROM information_schema.INNODB_TEMP_TABLE_INFO
ORDER BY ROWS DESC
LIMIT 10;

-- 每个会话占用的临时表空间（8.0.13+）
SELECT SESSION_ID, THREAD_ID, PATH, SIZE, STATE
FROM information_schema.INNODB_SESSION_TEMP_TABLESPACES
ORDER BY SIZE DESC
LIMIT 10;
```

当时的结果非常直观：只有一个会话持有一张约 1.2 亿行的临时表，换算下来占了大头。说明是单条 SQL 打出来的，而不是大量小查询堆积的结果。

看结果时我会把 SESSION_ID 与 `PROCESSLIST.ID`、`performance_schema.threads.THREAD_ID` 做关联。SESSION_ID 能对应到具体连接和客户端地址，THREAD_ID 则能继续下钻到语句事件，这样才知道该找哪个应用同学确认 SQL。

如果 `INNODB_SESSION_TEMP_TABLESPACES` 里查到多个会话都有占用，不要只处理最大那条。它们可能来自同一个报表并发跑出来的多个分片任务，得同时找到调度入口一起处理，否则 kill 掉一个，剩下的还会继续把文件撑大。

### 3.2 追踪正在执行的大查询

接着用 performance_schema 找这条 SQL 的指纹和耗时。前提是开启 `performance_schema`，并把 `events_statements_history_long` 对应的 consumer 打开，否则历史语句查不到。

```sql
SELECT THREAD_ID, EVENT_ID, ROUND(TIMER_WAIT / 1e12, 2) AS seconds,
       SUM_CREATED_TMP_DISK_TABLES AS disk_tmp,
       LEFT(DIGEST_TEXT, 120) AS digest
FROM performance_schema.events_statements_current
WHERE SUM_CREATED_TMP_DISK_TABLES > 0
ORDER BY SUM_CREATED_TMP_DISK_TABLES DESC
LIMIT 5;
```

查询前我会确认两个细节：一是 `events_statements_current` 只保留当前正在执行的语句，已经结束的 SQL 要去 `history_long` 里找；二是确认对应 consumer 已开启，否则表存在但数据为空。很多“查不到”的情况其实是历史表没开，而不是没有问题。

如果这两步查出来都是空，而且 `ibtmp1` 也不再增长，基本可以判定是历史残留：之前某条大 SQL 已经结束，文件却不会自动收缩。这时不用继续追 SQL，安排低峰重启即可。

还有一种中间状态是语句已经结束、会话还没断开，这时 current 里看不到语句事件，但临时表空间占用还在。我会用 PROCESSLIST 看 STATE 是否处于 Sending data 或 creating sort index，再结合慢日志确认它刚执行过什么。

| 手段 | 能回答的问题 | 是否实时 | 局限 | 使用时机 |
|---|---|---|---|---|
| INNODB_TEMP_TABLE_INFO | 当前临时表数量与行数 | 是 | 只反映内存登记信息 | 首次排查 |
| INNODB_SESSION_TEMP_TABLESPACES | 哪个会话占了多少空间 | 是 | 需要 8.0.13+ | 锁定会话 |
| performance_schema | 哪类 SQL 产生磁盘临时表 | 是 | 受 consumer 配置影响 | 找 SQL 指纹 |
| 慢日志加 log_slow_extra | 历史高频与单次磁盘临时表 | 否 | 需要提前开启 | 复盘归因 |
| SHOW STATUS 临时表计数 | 全局累计次数与趋势 | 是 | 只有计数没有 SQL | 趋势判断 |

## 四、从慢日志和大查询中找线索

### 4.1 慢日志结构化统计

慢日志里最值钱的字段是 `Created_tmp_disk_tables`，它直接告诉你这条 SQL 用了几次磁盘临时表。8.0 建议打开 `log_slow_extra`，扩展字段才完整。

我写了个小脚本按 SQL 指纹汇总，把磁盘临时表总量最高的前几条打印出来，每天跑一次。它比肉眼翻慢日志靠谱得多，也方便对比改 SQL 前后的变化。

```python
import re
from collections import defaultdict

pat = re.compile(r"# (Query_time|Created_tmp_disk_tables):\s*([\d.]+)")
meta, lines = {}, []
stat = defaultdict(lambda: [0, 0.0, 0])

def flush():
    fp = re.sub(r"\d+", "?", " ".join(lines))[:100]
    c = stat[fp]
    c[0] += 1; c[1] += float(meta.get("Query_time", 0))
    c[2] += int(meta.get("Created_tmp_disk_tables", 0))

for ln in open("slow.log", encoding="utf-8", errors="ignore"):
    if ln.startswith("# Time:"):
        flush(); meta, lines = {}, []
    elif m := pat.search(ln):
        meta[m.group(1)] = m.group(2)
    elif ln[:1] not in "#S" and ln.strip():
        lines.append(ln.strip())
flush()
for fp, c in sorted(stat.items(), key=lambda x: -x[1][2])[:5]:
    print(c[0], f"{c[1]:.1f}s", c[2], fp)
```

跑这个脚本前要确认慢日志格式与内容完整，尤其是 `log_slow_extra` 是否开启。如果只开了基础慢日志，`Created_tmp_disk_tables` 字段可能根本不存在，脚本汇总出来会全是 0，容易误判成没有落盘。另外脚本只做归因排序，不要直接把替换数字后的指纹当成精确 SQL 去执行。

当时跑出来，排名第一的指纹每天执行 1 次，`Created_tmp_disk_tables` 高达 6，平均耗时 92 秒。SQL 里同时出现 GROUP BY 和 ORDER BY，还带了 `buyer_note` 这种 TEXT 大字段。

我通常会把同一指纹在改前、改后的 P95 耗时和磁盘临时表次数放在一起对比，而不是只看一次执行。单次耗时波动很大，连续一周的执行次数和落盘次数更能说明问题是否真的消失。

### 4.2 落盘触发的典型特征

我总结了几类最容易产生磁盘临时表的写法，排查时可以直接按图索骥：

- 查询列里带 `TEXT`、`BLOB`、`JSON` 大字段，内存临时表放不下，立刻转磁盘。
- `GROUP BY` 与 `ORDER BY` 使用的列不一致，需要额外再做一次排序。
- `UNION ALL` 分支多、结果集大，中间结果被迫整体物化。
- 派生表或窗口函数对全表做分区计算，中间行数轻松上千万。
- 多表 JOIN 之后再做 `SELECT DISTINCT`，去重前结果集已经膨胀数倍。

我们那条报表五个特征占了三个：大字段、分组排序列不一致、结果集 300 万行。基本可以断定问题出在 SQL 写法，而不是实例参数配小了。

排查时我会先对原 SQL 跑一次 EXPLAIN，重点看 Extra 里有没有 `Using temporary` 和 `Using filesort`，再看 rows 与 filtered 估算。如果 Extra 里两者同时出现，基本可以确定中间结果至少经历了一次物化加一次排序，接下来就按上面的特征逐项对照。

要注意的是，最终结果集只有 50 行不代表中间结果只有 50 行。真正决定落盘的是 GROUP BY、DISTINCT 或窗口计算阶段的行数和列宽，而不是 LIMIT 之后返回多少行，这是很多人看 SQL 时最容易忽略的地方。

## 五、临时表落盘的触发条件

### 5.1 内存与磁盘的边界

MySQL 8.0 有两套临时表引擎：默认的 `TempTable`（`internal_tmp_mem_storage_engine=TempTable`）和老牌 `MEMORY`。TempTable 的内存上限由 `temptable_max_ram` 控制，默认 1G，超出后先尝试溢写到 mmap 文件，再超出才落到 `ibtmp1`。

在我们的默认配置里，TempTable 会优先使用 1G 以内的内存，超出的部分在 8.0.23 之后还能先写到 mmap 临时文件，最后才落到 `ibtmp1`。所以单看磁盘使用率，有时会低估中间结果膨胀得有多快。

而 `MEMORY` 引擎受 `tmp_table_size` 与 `max_heap_table_size` 中的较小值约束，并且不支持 TEXT 和 BLOB，一旦遇到大字段就直接强制转磁盘。

`MEMORY` 引擎还有一个隐性限制：遇到 TEXT 或 BLOB 列会直接拒绝，查询优化器只能改用磁盘临时表。所以即使把 `tmp_table_size` 调得很大，只要 SELECT 列表里还挂着大字段，落盘依旧无法避免。

只盯 `tmp_table_size` 是很多人的误区：在 8.0 默认引擎下，它已经不能单方面决定是否落盘，真正起关键作用的是 `temptable_max_ram`。

我一般把 `temptable_max_ram` 视为“允许单实例同时保留的临时表内存预算”，而不是越大越好。实例上还有其他缓冲和连接内存，盲目调到 8G、16G 很容易在并发报表场景把内存先打满。

| 触发因素 | 关键机制 | 是否可调 | 我们的处理 |
|---|---|---|---|
| 内存临时表超限 | 超过 temptable_max_ram 后溢写 | 是 | 调到 512M 并限制报表并发 |
| 查询含 TEXT/BLOB 列 | MEMORY 不支持大字段，直接落盘 | 通过改 SQL | 聚合阶段不带大字段 |
| 大数据量 GROUP BY | 中间结果按分组键重建 | 加索引或改 SQL | 覆盖索引加先过滤 |
| 高并发小查询 | 单条不超标但会话数累积 | 连接池限流 | 报表账号限制并发 |
| 运行期历史残留 | 文件创建后不会收缩 | 只能重启 | 低峰重启加容量监控 |

### 5.2 单条 SQL 的容量估算

我的估算方法是看“中间结果行数乘以每行平均宽度”。那条报表 SQL 中间结果约 300 万行，每行带两个 TEXT 字段平均 600 字节，粗算就是 1.8G，早就超过任何合理的内存临时表阈值。

估算时我还会把排序和分组拆开看：如果 GROUP BY 的列和 ORDER BY 的列不同，优化器可能先物化分组结果，再对结果排序；每一步的中间结果都要放进临时表。两段加起来，峰值空间往往比单看最终行数大两三倍。

所以参数层面能做的主要是兜底，真正省钱的是让中间结果不出现大字段、也不出现二次排序。这个判断决定了后面先改 SQL、后调参数的顺序。

所以我的结论很明确：参数只能降低落盘概率，不能替代 SQL 改写。只要中间结果带大字段或者需要物化几百万行，再怎么调内存阈值，也只是把“立即落盘”改成“晚几秒落盘”。

## 六、关键参数治理与根因修复

### 6.1 SQL 改写与索引补齐

先动 SQL 和索引，这是根因。原 SQL 先把订单表和明细表 JOIN，再按订单分组排序，最后才取 Top50，中间结果被完整物化了一遍。

改写的核心思路是“先缩小结果集，再补展示字段”：聚合阶段只保留数值列，取完 Top50 后再回表拿备注和商品标题。

```sql
-- 改写前：大字段进临时表，分组与排序列不同
SELECT o.order_id, o.buyer_note, p.title, SUM(i.qty * i.price) AS amt
FROM orders o
JOIN order_item i ON i.order_id = o.order_id
JOIN product p ON p.id = i.product_id
WHERE o.created_at BETWEEN '2026-11-01' AND '2026-11-30'
GROUP BY o.order_id, o.buyer_note, p.title
ORDER BY amt DESC LIMIT 50;

-- 改写后：先聚合取 Top50，再回表补大字段
SELECT t.order_id, o.buyer_note, p.title, t.amt
FROM (
  SELECT i.order_id, i.product_id, SUM(i.qty * i.price) AS amt
  FROM order_item i
  JOIN orders o ON o.order_id = i.order_id
  WHERE o.created_at BETWEEN '2026-11-01' AND '2026-11-30'
  GROUP BY i.order_id, i.product_id
  ORDER BY amt DESC LIMIT 50
) t
JOIN orders o ON o.order_id = t.order_id
JOIN product p ON p.id = t.product_id
ORDER BY t.amt DESC;
```

改写时我有两个约束：第一，聚合阶段不能带任何展示型大字段；第二，Top50 的排序必须基于聚合后的金额列，不能等到回表后再排。这样内层查询只需要处理订单号、商品号和金额三列，临时表宽度从几百字节降到几十字节。

配合补了两个索引：`orders(created_at, order_id)` 和 `order_item(order_id, product_id)`，让聚合阶段尽量走覆盖索引，减少回表与随机 IO。

索引不是加得越多越好。我先只补了两个最直接的组合索引，并用 EXPLAIN 确认内层查询走了覆盖索引、Extra 里没有 Using temporary 和 Using filesort；随后观察写入延迟，没有明显抬升才保留。如果再加宽索引，反而会拖慢订单写入。

改写后实测：单次耗时从 92 秒降到 1.8 秒，`Created_tmp_disk_tables` 从 6 变成 0，`ibtmp1` 停止增长。这一步带来的收益比后面所有参数调整加起来都大。

这里还有一个容易被忽略的正确性细节：金额并列时原来的 ORDER BY 只按 amt 排序，结果顺序并不稳定。改写后我补了 order_id 作为第二排序键，既能保证口径可复现，也方便分页和核对。上生产前我用同一天数据把新旧结果做了全量比对，确认 Top50 集合一致。

### 6.2 参数兜底与边界控制

根因修完后，我补了一轮参数兜底，重点是把无限制膨胀的口子堵上，同时给慢 SQL 一个超时上限，避免再次出现单条语句拖垮整个实例的情况。

```ini
[mysqld]
# 内存临时表阈值，压到 512M，配合报表并发限制
temptable_max_ram = 512M
# 8.0.23+ 允许溢写到 mmap 文件，减少 ibtmp1 压力
temptable_max_mmap = 2G
# 老 MEMORY 引擎的兜底阈值
tmp_table_size = 64M
max_heap_table_size = 64M
# 单条 SELECT 最长 15 秒，不约束写入
max_execution_time = 15000
# 慢日志记录磁盘临时表等扩展字段
log_slow_extra = ON
long_query_time = 1
```

这些参数里我只把 `temptable_max_ram` 从 1G 降到 512M，是因为这台实例同时还有多个报表任务，内存预算需要留出余量。如果是专用分析实例，512M 可能过于保守，需要结合并发数与单条 SQL 的中间结果行数重新评估。

另一个容易被忽略的是 `innodb_temp_data_file_path`。不写 `:max:` 时文件可以无限扩展，直到把磁盘写满；加上上限能让它在临界点直接报错中断，虽然会让单条查询失败，但保住了整个实例。

`max_execution_time` 也有边界，它只对只读 SELECT 生效，UPDATE、DELETE 里的子查询不受约束。所以报表账号的限流和慢查询告警仍然不能省。我们后来把报表任务统一挪到只读实例，主库只保留短查询，这个风险才真正降下来。

| 参数 | 作用 | 默认值 | 我的建议 | 风险提示 |
|---|---|---|---|---|
| temptable_max_ram | TempTable 内存上限 | 1G | 512M | 压太低会让查询提前落盘 |
| temptable_max_mmap | TempTable 溢写文件上限 | 1G | 2G | 仅 8.0.23+ 支持 |
| tmp_table_size | MEMORY 引擎内存上限 | 16M | 64M | 只对 MEMORY 引擎生效 |
| max_heap_table_size | 用户内存表上限 | 16M | 64M | 与 tmp_table_size 取小 |
| innodb_temp_data_file_path | ibtmp1 扩展与上限 | ibtmp1:12M:autoextend | 增加 :max:20G | 达上限会报错中断查询 |
| max_execution_time | 单条 SELECT 超时 | 0 | 15000 毫秒 | 只约束 SELECT 不约束写入 |

## 七、在线收缩与重启的正确姿势

### 7.1 为什么不能直接删文件

`ibtmp1` 在运行期间被 InnoDB 持有文件句柄，直接 `rm` 会让目录项消失但磁盘空间并不释放，重启后还可能因为文件缺失触发异常。这是早年维护时亲眼见过的低级错误。

MySQL 8.0 也不支持像 undo 那样在线 truncate `ibtmp1`。`SET GLOBAL innodb_temp_data_file_path` 修改后只影响之后新建的临时表空间，已经涨到 187G 的文件不会缩回去。

我见过有人用覆盖文件之类的方式想让 InnoDB 释放空间，结果导致临时表空间校验失败。正确认识它的生命周期比尝试投机取巧更重要：运行期不收缩是设计行为，不是 bug。

### 7.2 低峰重启与验证步骤

所以标准动作是：确认没有大查询和长事务后优雅停库，重启时 InnoDB 自动删除旧文件并重建一个 12M 的新文件，整个窗口通常在一两分钟内。

```bash
# 1) 确认没有长事务与大查询
mysql -e "SELECT ID,USER,TIME,STATE,LEFT(INFO,80) FROM information_schema.PROCESSLIST
  WHERE TIME > 60 ORDER BY TIME DESC;"

# 2) 优雅停库，等脏页刷完，别用 kill -9
mysqladmin shutdown
sleep 20
ls -lh /data/mysql/ibtmp1   # 正常情况下文件已被删除

# 3) 启动并确认初始大小
systemctl start mysqld
mysql -e "SELECT FILE_NAME, ROUND(FILE_SIZE/1024/1024,1) AS mb
  FROM information_schema.FILES WHERE FILE_NAME LIKE '%ibtmp%';"
```

重启前我会确认三件事：从库延迟在可接受范围、备份任务不在窗口内、应用连接池已经摘除该实例。重启完成后先看 `ibtmp1` 是否回到 12M，再让报表任务单并发跑一次，观察文件是否重新增长。确认无误后才恢复全部流量。

紧急情况下如果磁盘只剩不到 5%，等不到低峰，可以先 kill 掉占空间的会话，再尽快安排一次重启。期间临时把报表账号的连接数限制到 1，避免刚重启又被同一条 SQL 打满。

如果实例是从库或者多主架构，切换流量前还要核对 GTID 和复制状态，不能因为止血把复制关系搞乱。我们当时的做法是先摘掉报表库的读流量，处理完再逐步放回，业务侧几乎无感。

### 7.3 监控告警补齐

事后我把“磁盘水位”和“磁盘临时表速率”两条告警补到 Prometheus 里，阈值经过一周观察后校准，单靠磁盘告警往往发现得太晚。

```yaml
groups:
  - name: mysql-tmp-tablespace
    rules:
      - alert: MySQLDataDiskLow
        expr: mysql_filesystem_used_ratio{mount="/data"} > 0.85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.instance }} /data 使用率超过 85%"
      - alert: MySQLTmpDiskTablesSpike
        expr: rate(mysql_global_status_created_tmp_disk_tables[5m]) > 20
        for: 3m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} 每秒新增磁盘临时表超 20"
```

这两条告警我特意做了分级：磁盘水位是 warning，留出人工处理时间；磁盘临时表速率是 critical，因为它往往能提前几十分钟发现异常 SQL。告警发到值班群时带上实例名和当前每分钟增量，避免只收到一句“磁盘高了”却不知道从哪查起。

这两条规则上线后，第二天早上就抓到一条新的报表 SQL，在它把临时表空间撑到 5G 之前就被拦了下来。值班同学也不用再靠人肉巡检去猜哪个文件在涨。

监控面板里我还会放一张 `ibtmp1` 大小的历史曲线，并标注每次重启时间。这样复盘时一眼就能看出是哪次发布或哪个报表任务把文件抬高的，不用再翻机器日志。

## 八、六个高频坑与踩坑复盘

这类问题我前后处理过五六次，每次复盘几乎都踩在同样的几个位置。下面这张表是给团队的避坑清单，每一条都对应过真实工单。

| 高频坑 | 典型现象 | 造成的后果 | 正确做法 |
|---|---|---|---|
| 只删文件不处理会话 | rm 之后 df 没有变化 | 空间不释放、实例异常 | 先 kill 查询，低峰重启 |
| 以为 SQL 结束就释放 | 事务结束了 ibtmp1 没缩 | 误判已解决，二次告警 | 明确运行期只增不减 |
| 只调 tmp_table_size | 参数改了照样落盘 | 忽略 TempTable 引擎 | 重点看 temptable_max_ram |
| 不给临时表空间设上限 | 文件无限扩展写满磁盘 | 整库不可用 | 路径加 :max: 保护 |
| 报表 SQL 带大字段 | 聚合阶段就大量落盘 | 单次 90 秒、GB 级占用 | 聚合与展示字段分离 |
| 只看磁盘不加监控 | 发现时已经 97% | 只能紧急止血 | 磁盘与磁盘临时表双告警 |

其中第二条最常见。很多人看到 `SHOW PROCESSLIST` 里已经没有长查询，就认为问题解决了，其实只是“不再增长”，磁盘占用要靠重启才能还回来。

这份清单里我最想强调的是“运行期只增不减”这一条。只要团队成员都清楚这一点，就不会在看到 SQL 结束后文件没缩小时误以为故障已经解除，也不会在磁盘告警时做出直接删文件的危险动作。

## 九、上线前检查清单与验收项

为了不再重复踩坑，我把这次治理沉淀成一份上线前检查清单，新实例交付和报表上线时逐项核对。下面这些项我会在报表需求评审和实例交付时各核一遍，尤其是参数上限和监控告警，最好在 SQL 上线前就准备好，而不是等出事后补。

- [ ] 确认实例版本，决定能否使用 `temptable_max_mmap`（需要 8.0.23+）。
- [ ] `temptable_max_ram` 调至 512M，`tmp_table_size` 与 `max_heap_table_size` 保持一致为 64M。
- [ ] `innodb_temp_data_file_path` 增加 `:max:` 上限，防止无限制膨胀写满磁盘。
- [ ] 打开 `log_slow_extra` 与 `long_query_time=1`，慢日志至少保留 7 天。
- [ ] 报表类账号使用独立连接池，并发限制 1～2，避免小查询累积。
- [ ] 大 SQL 改写完成并用 EXPLAIN 确认走覆盖索引，没有 Using temporary 与 Using filesort。
- [ ] 磁盘水位、磁盘临时表速率两条告警上线，阈值按一周数据校准。
- [ ] 重启后核对 `ibtmp1` 回到 12M，并连续观察 24 小时增长率。

一句话总结：`ibtmp1` 暴涨很少是参数配小了，更多是某条 SQL 在偷偷物化一张 G 级的临时表。把 SQL 改对、把上限设住、把监控补上，这类凌晨告警基本就绝迹了。
