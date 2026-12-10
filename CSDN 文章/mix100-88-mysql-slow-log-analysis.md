# MySQL 慢查询日志分析实战：从日志到优化清单

> 慢查询日志不是一本流水账，而是一叠带成本标注的工单。真正值钱的不是「哪条 SQL 慢」，而是扫描行数、返回行数与锁等待的比值——那才是决定改索引、改语句还是改业务的手柄。

## 一、慢日志开销与安全开启

慢查询日志是服务器侧的旁路观测，不是拦截器。语句执行完毕、耗时越过阈值，服务器才把这次执行画像追加出去，业务链路完全感知不到。

它的开销主要落在三处：格式化文本、写文件、以及大量语句同时越线时的 IO 抖动。单条语句的额外成本是微秒级，可一旦阈值设成 0，等于给每条语句都挂了一次写日志动作，吞吐会肉眼可见地掉。

所以开启顺序应当是「先在预发量级验证，再上生产」。生产上默认的 10 秒阈值几乎抓不到问题，常见做法是 0.5 到 1 秒；告警口径可以松，诊断口径必须紧。

还有一个常被忽略的前提：慢日志记录的是「服务器认为慢」的语句，不含客户端侧的排队与网络耗时。接口慢但日志干净，问题往往不在数据库。

### 1.1 关键参数全景

六个变量决定了日志的粒度与体量，其余都是补充。

`slow_query_log` 是总开关，动态生效，不必重启；`long_query_time` 是耗时阈值，单位为秒，允许小数，写 0.5 就是 500 毫秒。

`log_output` 决定落点：`FILE` 写文本，`TABLE` 写 `mysql.slow_log`，也可以同时写。那张表默认是 CSV 引擎且没有索引，直接对它做聚合会非常慢，只适合临时排查。

`log_slow_extra` 是 8.0.14 之后才有的增值开关。打开后，每条记录会附上 `Thread_id`、`Errno`、收发字节数、`Read_rnd_buffer_size`、`Sort_merge_passes`、临时表数量这类会话计数，正是判断「慢在传输还是慢在排序」的关键证据。

两个容易踩的参数要单独提醒。`log_queries_not_using_indexes` 会把所有未走索引的语句写进日志，小表上的全扫也会被记，必须配合 `log_throttle_queries_not_using_indexes` 限流，否则一小时能写出几个 G。`min_examined_row_limit` 则相反，它能滤掉扫描行数很少的噪声。

| 参数 | 默认值 | 诊断期建议 | 说明 |
| --- | --- | --- | --- |
| `slow_query_log` | OFF | ON | 动态开关，立即生效 |
| `long_query_time` | 10 | 0.5～1 | 浮点，支持微秒精度 |
| `log_output` | FILE | FILE | TABLE 写 CSV，无索引 |
| `log_slow_extra` | OFF | ON | 8.0.14+ 补会话计数 |
| `log_queries_not_using_indexes` | OFF | 谨慎 | 必须配限流参数 |
| `min_examined_row_limit` | 0 | 100 | 过滤小表噪声 |
| `log_slow_admin_statements` | OFF | ON | 记录 DDL 与 OPTIMIZE |

```text
[mysqld]
slow_query_log                = 1
slow_query_log_file           = /data/mysql/log/slow-3306.log
long_query_time               = 0.5
log_output                    = FILE
log_slow_extra                = 1
log_queries_not_using_indexes = 0
min_examined_row_limit        = 100
log_slow_admin_statements     = 1

mysql -uroot -p -e "
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 0.5;
SET GLOBAL log_slow_extra  = ON;
SELECT @@slow_query_log, @@long_query_time, @@log_output;"
# 旧连接仍用旧阈值，验证时务必新开一个会话
```

改完配置文件仍需一次滚动重启才能落在 `my.cnf` 上。临时诊断可以走运行时开关，但要记住 `long_query_time` 的会话语义：已经建立的连接不会继承新值。

### 1.2 开销来自哪里

用一组实测数字说明。某订单库 QPS 约 3000，阈值 10 秒时一天日志不到 2MB；阈值压到 0.2 秒后，一天涨到 1.8GB，同时观测到 p99 延迟上浮约 6%。

上浮并非日志占了多少 CPU，而是写日志触发的页缓存回写与磁盘争用，抢走了数据文件的 IO 带宽。这类影响在 NVMe 上不明显，在云盘或共享存储上会放大。

结论是阈值不要一步压到极低。稳妥路径是先按接口 SLA 反推：接口要求 200ms，SQL 阈值就设 50ms；再按日志增速微调，日增超过 500MB 就该考虑分批开启或缩短保留期。

文件位置也要规划。别把慢日志和数据目录放同一块盘，用独立挂载点并按天切割。历史上被慢日志写满磁盘导致实例只读的事故，比慢查询本身多得多。

## 二、四个时间与行数字段解读

一行慢日志的核心信息只有几个数字，可组合起来能推出十来种病因。

### 2.1 总耗时与锁等待

`Query_time` 是语句从接收到返回的总耗时，等于解析、优化、执行、等待、发送之和。它是结果，不是原因。

`Lock_time` 常被误读成「InnoDB 行锁等待」。实际上它统计的是服务器层表锁与元数据锁（MDL）的等待时间，行锁等待另有一套计数器。

所以当锁占比很高时，第一反应不该是「有热点行」，而该查两件事：是否有长事务持着 MDL 让 DDL 与统计信息采集堵住，以及是否有备份、`ALTER TABLE`、`FLUSH TABLES` 在跑。

典型形态是 `Query_time` 30 秒、`Lock_time` 29.8 秒、`Rows_examined` 只有 3。这种记录去优化 SQL 是白费力气，要顺着 `Thread_id` 找那个持锁会话。

还有一种隐蔽情况：`Lock_time` 很小，但 `Query_time` 里有大段空白，那是等 IO 或等网络发送。看 `Bytes_sent` 与 `Sort_merge_passes` 才能区分。

### 2.2 扫描行与返回行

`Rows_examined` 是服务器层检查过的行数，包含被 WHERE 过滤掉的行、为排序读出的行、被连接放大的行。`Rows_sent` 是最终发给客户端的行数。

两者差距就是「无效功」的度量。差距越大，说明读了很多却几乎没用上，索引的选择性或谓词的放置位置有问题。

口径上要留余量：覆盖索引下 `Rows_examined` 数的是索引条目而非回表行，会偏小；带子查询物化的语句，中间结果集可能不计入。做趋势对比没问题，做绝对值判断要谨慎。

```text
# Time: 2026-12-10T09:12:44.318207Z
# User@Host: app[app] @ 10.0.4.21 []  Id: 88213
# Query_time: 3.482910  Lock_time: 0.001204  Rows_sent: 20  Rows_examined: 1842306
SET timestamp=1765357964;
SELECT id, order_no, amount FROM orders
 WHERE shop_id = 9137 AND status = 2
 ORDER BY created_at DESC LIMIT 20;
```

这段日志一眼能读出三件事：放大比 92130，说明索引选择性极差；锁等待可忽略，不是并发问题；返回 20 行却扫了 184 万行，几乎肯定是联合索引缺了排序列。

### 2.3 三个比值怎么读

我习惯把它们算成三个比值，比看绝对值稳定得多，也更好跨实例比较。

第一个是放大比 `Rows_examined / Rows_sent`。低于 10 通常健康，10 到 100 要结合语句类型看，超过 1000 基本可以断定索引设计有问题。聚合类查询是例外，`COUNT(*)` 天生「扫很多、返一行」，要单独分组。

第二个是锁占比 `Lock_time / Query_time`。超过 30% 就往锁与并发方向查，别在索引上浪费时间。

第三个是传输比 `Bytes_sent / Rows_sent`，需要 `log_slow_extra`。单行超过 4KB 时，网络与序列化成本会盖过执行成本，这时该做的是砍掉 `SELECT *`。

| 字段 | 统计口径 | 常见误读 | 真正用途 |
| --- | --- | --- | --- |
| `Query_time` | 端到端总耗时 | 当成 CPU 时间 | 判断是否值得优化 |
| `Lock_time` | 表锁与 MDL 等待 | 当成行锁等待 | 定位 DDL 或备份阻塞 |
| `Rows_sent` | 返回客户端行数 | 当成扫描行数 | 算放大比与传输比 |
| `Rows_examined` | 服务器层检查行数 | 与结果行数混淆 | 判断索引有效性 |

| 比值 | 健康区间 | 超标含义 | 优先动作 |
| --- | --- | --- | --- |
| 放大比 | < 10 | 索引选择性差 | 补联合索引或覆盖索引 |
| 锁占比 | < 30% | 阻塞而非慢算 | 查长事务与 MDL 持有者 |
| 传输比 | < 4KB/行 | 大字段拖慢返回 | 裁列、拆大字段、加缓存 |

## 三、两种聚合工具的输出对比

单条慢日志没法指导优化，必须先聚合。聚合的本质是把文本归一化成「查询指纹」，再按指纹统计调用次数与总耗时。

`mysqldumpslow` 是 MySQL 自带的 Perl 脚本，`pt-query-digest` 来自 Percona Toolkit。前者轻，后者全，取舍在场景。

### 3.1 官方脚本的边界

`mysqldumpslow` 的归一化很粗暴：把所有数字换成 `N`，把引号内容换成 `S`。于是 `WHERE id = 42` 与 `WHERE id = 999` 会合成一条，这正是我们要的。

隐患也在这里。字符被吃掉后，两条语义不同的语句可能落进同一个模式，尤其是 `IN (1,2,3)` 与 `IN (4,5,6)` 这种，看起来一样，选择性差了几百倍。

它的输出里 `Count` 是次数，`Time` 是平均耗时（括号内为累计），`Rows` 是平均返回行数。排序参数用 `-s`：`t` 按总耗时、`at` 按平均、`c` 按次数、`r` 按行数、`l` 按锁时间。

短板很明确：没有分位数，没有最坏样本的执行计划，也不能按时间窗口切片。应急够用，长期治理不够。

### 3.2 报告的三段结构

`pt-query-digest` 的输出分三段，读法必须按段来，混着看容易得出反向结论。

第一段是总体统计：时间范围、语句总数、唯一指纹数、总耗时、平均并发。这段用来判断「整体变慢」还是「少数语句变慢」。

第二段是 profile 表，按总耗时降序。这里最关键的列不是平均耗时，而是占比。一条 8 毫秒的语句被调 200 万次，总耗时 4.4 小时；一条 4 秒的语句只跑 10 次，总耗时 40 秒。优化前者收益是后者的 400 倍。

第三段是每条指纹的明细：`p95`、`p99`、最大耗时、示例 SQL。`p95` 与平均值差距越大，分布越偏，通常是参数化导致的计划漂移——某些参数值走了全扫。

```bash
# 轻量: 自带脚本按平均耗时取前 15 条
mysqldumpslow -s at -t 15 -g 'orders' /data/mysql/log/slow-3306.log

# 完整: 按总耗时排序, 只看最近一小时, 输出可读报告
pt-query-digest --since 1h --order-by 'Response time' \
  --limit 20 /data/mysql/log/slow-3306.log > top20.txt

# 只看某类语句的最坏样本, 便于直接拿去 EXPLAIN
pt-query-digest --filter '$event->{arg} =~ /orders/' \
  --output slowlog /data/mysql/log/slow-3306.log
```

| 维度 | `mysqldumpslow` | `pt-query-digest` |
| --- | --- | --- |
| 安装成本 | 自带，零依赖 | 需装 Toolkit |
| 归一化 | 数字换 N、串换 S | 服务器级 digest 哈希 |
| 排序依据 | 平均/累计/次数 | 加权总耗时占比 |
| 分位数 | 无 | p95 / p99 |
| 时间切片 | 不支持 | `--since` / `--until` |
| 导出能力 | 纯文本 | JSON、表格、入库 |

## 四、用 SQL 聚合摘要表定位热点

`performance_schema` 自带指纹统计，比解析文本更准，因为它由服务器直接维护，不经过文本归一化，也不受日志切割影响。

核心表是 `events_statements_summary_by_digest`。每一行是一个指纹，字段包括 `SCHEMA_NAME`、`DIGEST`、`DIGEST_TEXT`、`COUNT_STAR`、`SUM_TIMER_WAIT`、`AVG_TIMER_WAIT`、`SUM_ROWS_EXAMINED`、`SUM_ROWS_SENT`。

### 4.1 摘要表的字段

两个单位问题必须先解决。所有 `*_TIMER_WAIT` 的单位是皮秒，除 `1e12` 得秒，除 `1e9` 得毫秒，少写一个零就差三个数量级。

`DIGEST_TEXT` 会被截断到 1024 字节，超长语句看不全，要结合 `DIGEST` 去别处找原文。`DIGEST` 是归一化后的哈希，跨大版本可能变化，不要写死进代码。

还有容量问题。这张表受 `performance_schema_digests_size` 限制，条目满了会挤进一个特殊的溢出桶，统计会失真。实例重启后也会清空，所以它只适合「最近窗口」，历史趋势要靠慢日志或监控系统。

### 4.2 分位数怎么算

摘要表只给平均与总和，没有分位数。要 p95，用 `events_statements_histogram_by_digest`，它按耗时桶统计，桶的上边界是 `BUCKET_TIMER_HIGH`。

算法很直接：按桶号升序累加 `COUNT`，累计值首次超过总次数 95% 时，那个桶的上界就是 p95 的近似。桶是等比划分的，精度足够做判断。

如果不想碰 `performance_schema`，就从慢日志用 `pt-query-digest` 拿 p95，两者差异一般在一个桶以内。

```sql
SELECT SCHEMA_NAME,
 LEFT(DIGEST_TEXT, 100) AS sql_shape,
 COUNT_STAR AS calls,
 ROUND(SUM_TIMER_WAIT / 1e12, 2) AS total_s,
 ROUND(AVG_TIMER_WAIT / 1e12, 4) AS avg_s,
 ROUND(SUM_TIMER_WAIT / SUM(SUM_TIMER_WAIT) OVER () * 100, 1) AS pct,
 ROUND(SUM_ROWS_EXAMINED / GREATEST(SUM_ROWS_SENT, 1), 1) AS amp,
 SUM_NO_INDEX_USED AS no_idx,
 SUM_CREATED_TMP_DISK_TABLES AS disk_tmp
 FROM performance_schema.events_statements_summary_by_digest
 WHERE SCHEMA_NAME NOT IN ('mysql', 'sys', 'performance_schema')
 AND COUNT_STAR > 50
 ORDER BY SUM_TIMER_WAIT DESC
 LIMIT 20;
```

`pct` 这一列是核心。按它降序看前十条，通常能覆盖七成以上的总耗时，治理范围一下就收窄了。`no_idx` 大于 0 的条目直接进「缺索引」队列，`disk_tmp` 大于 0 的进「排序或分组过重」队列。

## 五、从症状到层级的分诊树

优化的第一原则是别乱猜。分诊的价值在于把「慢」拆成五层，逐层排除，避免在错误层级上做无用功。

顺序很重要：先看索引能不能用，再看用了为何没效果，然后看语句形状，最后才怀疑表设计与硬件。反过来就是「先扩容、后加索引」，昂贵且低效。

### 5.1 五层判断顺序

第一层是可用性：`EXPLAIN` 里 `type` 是否 `ALL`，`possible_keys` 是否为空。为空说明没有可用索引，问题在这一层就结束了。

第二层是有效性：`key` 有值，但 `rows` 远大于结果集，或 `key_len` 明显短于联合索引总长。说明用到了却只用了一部分。

第三层是形状：索引没问题，语句本身在做无效功，例如 N+1、深分页、`SELECT *`、`OR` 跨列。

第四层是模型：行太宽、类型选错（用 `VARCHAR` 存时间）、过度范式化导致七八张表连接。

第五层才是容量：`buffer pool` 命中率低、IOPS 打满、CPU 规格不足、从库延迟。

### 5.2 每层的验证动作

第一层看 `EXPLAIN` 与 `SHOW INDEX`，确认过滤列在索引里的顺序满足最左前缀。

第二层看 `Handler_read_*` 增量，或直接比 `EXPLAIN ANALYZE` 的估算与实际行数。

第三层靠代码检索：打开 ORM 的 SQL 日志，数单次请求打了几条语句；分页接口看 `LIMIT` 偏移量量级。

第四层靠列宽统计：`information_schema.COLUMNS` 算平均行宽，再对 `SHOW TABLE STATUS` 的 `Avg_row_length`。

第五层靠监控：`Innodb_buffer_pool_read_requests` 与 `Innodb_buffer_pool_reads` 的比值低于 99%，就先加内存再谈别的。

```mermaid
flowchart TD
    A["慢日志 / digest 热点"] --> B{"EXPLAIN: type=ALL 或 possible_keys 为空?"}
    B -- "是" --> C["补索引: 联合索引 + 覆盖列"]
    B -- "否" --> D{"key 有值, 但 rows 远大于返回?"}
    D -- "是" --> E["改谓词: 去函数 / 去隐式转换 / 拆 OR"]
    D -- "否" --> F{"语句形状有问题? N+1 / 深分页 / SELECT *"}
    F -- "是" --> G["改写语句: 键集分页 / 批量化 / 裁列"]
    F -- "否" --> H{"行宽或模型问题?"}
    H -- "是" --> I["表结构与模型调整"]
    H -- "否" --> J["容量: buffer pool / IO / 规格"]
    C --> K["EXPLAIN ANALYZE 复核"]
    E --> K
    G --> K
    I --> K
    J --> K
```

这张图的用处不是给出答案，而是给出「下一步该采什么证据」。每一层都有独立的证据来源，混着采就会得出互相矛盾的结论。

## 六、常见失效写法与改写对照

这一节的写法有个共同点：语义上没错，但在优化器眼里无法使用索引。

优化的本质是「让谓词保持可索引形态」。只要条件里出现函数、类型转换、`OR`、`NOT IN`，可索引性就可能丢失。

### 6.1 失效原因归类

第一类是隐式类型转换。`VARCHAR` 列与数字比较时，MySQL 把列转成数字再比，索引直接作废；反过来数字列传字符串不会失效，因为转换发生在常量侧。

第二类是函数作用在列上。`DATE(created_at)`、`SUBSTR(order_no,1,4)`、`amount + 0` 都属此类。常量侧做运算是允许的，列侧不行。

第三类是 `OR` 跨列。两列各有索引时可能走索引合并，但多次索引扫描加回表并不便宜，多数不如改写为 `UNION ALL`。

第四类是 `NOT IN` 遇到 `NULL`。子查询里出现 `NULL`，整个条件返回空集，这既是正确性问题，也让优化器无法转成反连接。

第五类是深分页。`LIMIT 100000, 20` 要求先读出十万行再丢弃，扫描量与页码成正比。

第六类是 `LIKE '%xxx'`。前导通配符没法用 B+ 树定位，只能全扫，要么改成前缀匹配，要么上全文索引。

### 6.2 改写模板对照

| 反例 | 失效原因 | 改写 | 预期变化 |
| --- | --- | --- | --- |
| `phone = 13800138000` | VARCHAR 列隐式转换 | 加引号成字符串 | ALL → ref |
| `DATE(created_at) = ?` | 函数包裹索引列 | 半开区间 `>=` 与 `<` | ALL → range |
| `a = 1 OR b = 2` | OR 跨列 | 两条查询 `UNION ALL` | 合并 → 两次 ref |
| `id NOT IN (子查询)` | 子查询含 NULL | `NOT EXISTS` | 物化 → 反连接 |
| `LIMIT 100000, 20` | 深度偏移 | 键集分页 `id > ?` | 扫描与页深脱钩 |
| `LIKE '%订单'` | 前导通配符 | 前缀匹配或全文索引 | 全扫 → range |

```sql
-- 反例 1: 函数作用在列上, 索引失效
SELECT * FROM orders WHERE DATE(created_at) = '2026-12-09';
-- 正例 1: 半开区间, 可走 idx_created
SELECT id, order_no FROM orders
 WHERE created_at >= '2026-12-09' AND created_at < '2026-12-10';

-- 反例 2: 深分页, 先扫十万行再丢弃
SELECT id, order_no FROM orders ORDER BY id LIMIT 100000, 20;
-- 正例 2: 键集分页, 从上一页末值继续
SELECT id, order_no FROM orders WHERE id > 100020 ORDER BY id LIMIT 20;
```

键集分页有个前提：排序键必须唯一或近似唯一，否则边界会漏行。复合排序时把 `(created_at, id)` 一起带上，翻页才稳定。

## 七、优化前后如何做实测验证

改完就走是最危险的习惯。慢日志里耗时下降不代表计划变好，可能只是缓存命中率变了。

验证的唯一标准是：在可比数据量、可比并发下，`rows examined` 与 `actual time` 同时下降。

### 7.1 基线数据怎么采

基线要在优化前采，而且要采三次取中位数，避开偶发抖动。

采集项至少四个：`EXPLAIN` 的 `type` 与 `key`、`EXPLAIN ANALYZE` 的 `actual rows` 与 `actual time`、`Handler_read_*` 增量、以及摘要表里该指纹的 `AVG_TIMER_WAIT`。

`EXPLAIN ANALYZE` 会真正执行语句。在从库跑一条返回百万行的查询，一样能把 IO 打满，所以要么加 `LIMIT`，要么去影子库。

还要注意：`EXPLAIN ANALYZE` 在 8.0.18 之前不可用，5.7 只能靠 `EXPLAIN` 加 `Handler_read_*` 增量推断实际读取量，精度差一档。

### 7.2 对比口径与阈值

阈值我一般定三条：扫描行数下降 80% 以上、`actual time` 下降 50% 以上、计划里 `type` 不低于 `range`。

三条不必全中，但扫描行数必须降。因为扫描行数直接对应 IO 与 CPU，而耗时受缓存与并发影响更大。

还有一个反直觉的点：加索引后写入会变慢。要同时看 `Innodb_row_lock_time` 与 binlog 写入量，确认没把读问题换成写问题。

```sql
-- 优化前
EXPLAIN ANALYZE
SELECT id, order_no, amount FROM orders
 WHERE shop_id = 9137 AND status = 2
 ORDER BY created_at DESC LIMIT 20;
-- 输出关键行(节选): actual rows=20 loops=1, rows_examined≈1.84M, time≈3.4s

-- 加索引后
ALTER TABLE orders ADD INDEX idx_shop_status_time (shop_id, status, created_at);
-- 优化后
EXPLAIN ANALYZE
SELECT id, order_no, amount FROM orders
 WHERE shop_id = 9137 AND status = 2
 ORDER BY created_at DESC LIMIT 20;
-- 输出关键行(节选): actual rows=20 loops=1, rows_examined=20, time≈0.004s
```

这三行索引的顺序不是随便排的：`shop_id` 与 `status` 等值过滤在前，`created_at` 排序列在后，`LIMIT` 才能靠索引顺序直接截断，`filesort` 消失。

如果 `status` 只有几个取值、选择性极差，把它放在 `shop_id` 前面反而更糟，因为范围会被拉宽。等值列按选择性从高到低排，是这条规则唯一稳妥的表达。

## 八、用 Python 生成巡检报告

每天人工翻日志不现实，把聚合做成定时脚本更实际。思路是连实例、查摘要表、算占比、标异常、输出 Markdown。

### 8.1 报告的脚本骨架

关键在「累计占比」这一列。按总耗时降序累加，到 80% 截断，后面的长尾可以先不管，这就是帕累托。

异常标记用三条规则：放大比超过 100、`no_idx` 大于 0、平均耗时超 200ms 且调用次数过千。

报告不要只给数字，要给结论。每条热点后面附一句建议动作，比如「补 `(shop_id, status, created_at)` 联合索引」，否则读报告的人还得自己再推一遍。

```sql
import mysql.connector

SQL = """
SELECT LEFT(DIGEST_TEXT, 90) AS shape, COUNT_STAR AS calls,
       SUM_TIMER_WAIT/1e12 AS total_s, AVG_TIMER_WAIT/1e12 AS avg_s,
       SUM_ROWS_EXAMINED AS examined, SUM_ROWS_SENT AS sent,
       SUM_NO_INDEX_USED AS no_idx
  FROM performance_schema.events_statements_summary_by_digest
 WHERE SCHEMA_NAME = %s AND COUNT_STAR > 50
 ORDER BY SUM_TIMER_WAIT DESC LIMIT 30
"""
```

```python
def build(schema="shop"):
    conn = mysql.connector.connect(host="10.0.4.10", user="ro", password="***")
    cur = conn.cursor(dictionary=True)
    cur.execute(SQL, (schema,))
    rows, total, acc = cur.fetchall(), 0, 0
    for r in rows:
        total += float(r["total_s"])
    out = ["| 占比 | 调用 | 均耗时 | 放大比 | 语句 |", "| --- | --- | --- | --- | --- |"]
    for r in rows:
        acc += float(r["total_s"])
        if total and acc / total > 0.8:
            break
        amp = float(r["examined"]) / max(int(r["sent"]), 1)
        flag = "缺索引" if r["no_idx"] else ("放大比高" if amp > 100 else "-")
        out.append(f"| {acc/total:.1%} | {r['calls']} | {r['avg_s']:.3f}s "
                   f"| {amp:.0f} | {r['shape'][:40]} {flag} |")
    return "\n".join(out)
```

脚本里刻意不写 `ORDER BY total_s` 之后再重排，因为摘要表已经按 `SUM_TIMER_WAIT` 降序了。二次排序只会打乱累计占比的单调性。

真实环境里连接信息要走环境变量或密钥管理，密码不要落在脚本里。报告建议按天落盘并只保留 30 天，长期趋势交给监控系统。

## 九、回归防护的工程化落地

优化做完会退化。新代码进来、数据量涨了、统计信息变了，同一个指纹可能又变慢。

防护要放在两个位置：代码合并前、上线后。

### 9.1 在 CI 里断言计划

做法是让 CI 拿真实结构的测试库，对本次变更涉及的 SQL 跑 `EXPLAIN FORMAT=JSON`，解析 `access_type` 与 `rows_examined_per_scan`，越线就让构建失败。

只能断言「计划形态」，不能断言耗时。CI 机器负载不稳，耗时断言迟早变成随机红灯，最后被团队整体忽略。

数据量是关键。空表上任何计划都是 `const`，所以要灌一份有代表性的样本，至少让索引选择性显现出来，否则断言等于没断言。

```yaml
# .github/workflows/sql-plan-check.yml (节选)
- name: Assert query plan
  run: |
    python tools/plan_check.py --dsn "$TEST_DSN" \
      --sql-file migrations/changed_queries.sql \
      --max-rows 50000 --forbid "ALL" --fail-on-missing-index
```

`tools/plan_check.py` 的逻辑很短：逐条 `EXPLAIN FORMAT=JSON`，取出 `table.access_type` 与 `rows_examined_per_scan`，命中禁止项就 `sys.exit(1)` 并把原始计划打进日志。

### 9.2 评审清单三条

第一，新增或修改的 SQL 是否附了 `EXPLAIN` 结果，而不是只有一句「已优化」。

第二，新增索引是否与已有索引重复或前缀重叠，写放大的代价是否评估过。`(a)` 与 `(a,b)` 同时存在时，前者通常是纯负担。

第三，分页、导出、报表这类天然重查询，是否有独立限流或异步化方案。让它们和在线交易共用一个连接池，是最常见的架构级慢查询来源。

上线后还要有一次「一周回头看」：把新指纹的 p95 和上线前对比，确认没有悄悄引入新的热点。

## 十、六个高频坑与验收清单

最后收一下踩过的坑，都是「当时觉得没问题、事后追很久」的类型。

### 10.1 六个高频的坑

第一个：`long_query_time = 0`。本意是「全抓」，结果把日志变成了压测工具，先满的是磁盘。

第二个：只看平均耗时。平均值会把长尾抹平，一条 p99 三秒的语句，均值可能只有 80 毫秒。

第三个：迷信 `mysqldumpslow` 的模式合并。归一化过粗时两条不同语句被算成一条，结论直接跑偏。

第四个：把 `Lock_time` 当成行锁等待。方向错了，越查越远，最后去优化了一条根本不慢的 SQL。

第五个：在生产主库跑 `EXPLAIN ANALYZE`。它会真执行，带 `UPDATE` 的语句会真改数据。

第六个：加索引不评估写入成本。读变快了，写入与复制延迟变差，整体体验反而下降。

### 10.2 上线验收清单

| 检查项 | 判定标准 | 证据来源 |
| --- | --- | --- |
| 阈值是否合理 | 0.5～1 秒，且日志日增可控 | `long_query_time` 与文件增速 |
| 是否补 `log_slow_extra` | 为 ON，能看到字节与排序计数 | `SHOW VARIABLES` |
| 热点是否收敛 | 前 10 指纹覆盖 80% 耗时 | 摘要表 `pct` 列 |
| 放大比是否下降 | 目标语句降至 10 以内 | 优化前后 `EXPLAIN ANALYZE` |
| 计划是否达 `range` | 无 `ALL` 全扫 | `EXPLAIN FORMAT=JSON` |
| 写入是否受损 | 写入延迟与复制延迟无回退 | 监控与 `binlog` 量 |
| 索引是否冗余 | 无前缀重叠索引 | `SHOW INDEX` 交叉核对 |
| 回归是否受控 | CI 计划断言已接入 | 流水线配置 |

一句总结：慢查询治理不是「把慢的 SQL 改快」，而是建立一条从日志到证据、从证据到动作、从动作到复核的闭环。闭环跑通了，慢查询才会从「救火」变成「日常」。

下次再看到 `Query_time` 飙升，先别急着加索引，把放大比和锁占比算出来，方向基本就定了。
