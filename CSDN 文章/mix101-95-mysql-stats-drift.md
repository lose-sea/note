# MySQL 统计信息与执行计划漂移实战

> 上线当天没有一条 SQL 被修改，第二天接口 P99 却从 120ms 涨到 2.3s。
> `rows_examined` 从 3,000 变成 184 万，访问路径从 `range` 变成 `ALL`。
> SQL 文本是没变，变的是优化器对这份数据的"认知"——统计信息。
> 下面是我完整的定位、取舍与监控落地记录，命令都可直接复制执行。

## 一、故障现场：昨天快今天慢

### 1.1 一条没改过的慢 SQL

周五 09:12 告警响起：`/api/order/list` 的 P99 突破 2 秒，而周四全天这个接口稳定在 120ms。我先把慢日志按 `digest` 聚合，命中次数最多的一条长这样。

```text
# Time: 2026-12-09T09:12:41
# Query_time: 2.318  Rows_examined: 1847332  Rows_sent: 20
SELECT id, status, amount, created_at FROM orders
WHERE shop_id = 8812 AND status IN (1,2,5)
ORDER BY created_at DESC LIMIT 20;
```

这条 SQL 是很典型的列表分页：等值过滤加状态集合，再按时间倒序取 20 条。索引 `(shop_id, status, created_at)` 完全对得上，理论上应该走 `range` 扫描然后回表 20 次。

真正刺眼的是 `Rows_examined` 和 `Rows_sent` 的比例：184 万比 20。这意味着它扫了整张表才挑出 20 行，而 `shop_id = 8812` 在 2,300 万行的表里只占 6 万行左右。

### 1.2 先排除的五个外部因素

我看到告警后的第一反应是翻发布记录：周四只有一个数据订正脚本，没有任何 DDL，没有 SQL 文本变更，也没有索引调整。这基本锁定"不是代码问题"。

但"不是代码问题"不等于"是数据库统计信息问题"，中间还有一堆更常见的原因。我按下面这张表逐项排除，避免一上来就 `ANALYZE` 把现场毁掉。

| 排查项 | 检查方式 | 本次结论 |
| --- | --- | --- |
| 数据量突变 | `SELECT COUNT(*)` 与 `n_rows` 对比 | 只涨了 1.7%，不足以翻倍 |
| 索引被误删或重建 | `SHOW INDEX FROM orders` 比对结构 | 索引完整，顺序未变 |
| 缓存命中率恶化 | `Innodb_buffer_pool_read_requests` 比值 | 命中率 99.97%，正常 |
| 锁等待与长事务 | `sys.innodb_lock_waits`、`trx_state` | 无阻塞，等待时间为 0 |
| 参数被临时改动 | `SHOW GLOBAL VARIABLES` 比对基线 | `optimizer_switch` 无变化 |

五项全部排除之后，剩下的解释只有两个：数据分布变了，或者优化器对数据分布的估计失效了。这两件事在生产上经常是同一件事。

### 1.3 现场快照的采集顺序

这里有个顺序问题值得强调：**先取证，再动手**。`ANALYZE TABLE` 会把统计信息刷新成"正确"的值，你一旦执行，就再也看不到错误估算长什么样了。

我当时的采集顺序是：先 `EXPLAIN` 拿到当前计划，再开 `optimizer_trace` 跑一次同样的 SQL，然后导出 `mysql.innodb_index_stats` 里相关索引的 `stat_value` 和 `last_update`，最后才去对比真实数据分布。

事实证明这个顺序救了我：`last_update` 显示这份统计信息是 11 天前的，而周四的订正脚本改了 40 万行 `status`。时间线完全对得上，问题定位到这一步只花了十几分钟。

## 二、统计信息到底存了什么

### 2.1 持久化统计的两张表

MySQL 5.6.6 之后，InnoDB 默认把统计信息持久化到两张普通表里，可以直接 `SELECT` 查看。这个设计最大的好处是可观察——你能看到优化器"以为"的世界。

`mysql.innodb_table_stats` 存表级信息：`n_rows`（行数估算）、`clustered_index_size`（聚簇索引页数）、`sum_of_other_index_sizes`，以及每行的 `last_update`。

`mysql.innodb_index_stats` 存索引级信息：`n_leaf_pages`、`size`，以及 `n_diff_pfx01` 到 `n_diff_pfxNN` 这一串前缀基数。`stat_value` 是估算值，`sample_size` 告诉你它是基于多少个叶子页抽样算出来的。

```sql
SELECT table_name, last_update, n_rows, clustered_index_size
FROM mysql.innodb_table_stats
WHERE database_name = 'shop' AND table_name = 'orders';

SELECT index_name, stat_name, stat_value, sample_size, last_update
FROM mysql.innodb_index_stats
WHERE database_name = 'shop' AND table_name = 'orders'
  AND stat_name LIKE 'n_diff%'
ORDER BY index_name, stat_name;
```

看 `n_diff_pfx02` 那一行就够了。它代表 `(shop_id, status)` 两列组合的去重值数量，优化器就是拿它来估算"这个等值条件能筛出多少行"的。

### 2.2 基数估算与索引潜水

估算行数有两条完全不同的路径，搞清楚哪条在生效，是定位漂移的关键。

第一条叫索引潜水（index dive）：优化器真的去 B+ 树里随机钻若干个位置，数一数不同值有多少。它准确，但每次都要读真实页，成本随范围数量线性增长。

第二条是直接读 `n_diff_pfxNN` 统计值，零 IO，但精度取决于抽样。两条路径的分界线是 `eq_range_index_dive_limit`，默认 200。

也就是说：等值条件产生的范围数不超过 200 时潜水，超过 200 就退回统计值。`status IN (1,2,5)` 只有 3 个范围，本该潜水。但如果索引前缀估算本身错得离谱，潜水的起点就会偏离，最终 cost 仍然被带偏。

### 2.3 内存里的临时统计

还有一类统计信息根本不落盘：非持久化统计。当 `innodb_stats_persistent = OFF`，或者表刚被 `ALTER` 完、统计信息被标记为过期时，采样在内存里现算。

现算用的页数由 `innodb_stats_transient_sample_pages` 控制，默认只有 **8 页**。8 个叶子页去推断几百万行的分布，误差可以大到让计划翻脸。

这类统计还有一个隐蔽特征：它会在某些元数据查询时触发重算。虽然 `innodb_stats_on_metadata` 从 5.6.6 起默认关闭，但在老配置模板里经常被手工打开，结果是"查一下 `SHOW TABLE STATUS` 就把计划改了"。这种漂移最难复现，因为触发它的是一个看似无害的运维动作。

## 三、采样率与采集时机的陷阱

### 3.1 默认二十页意味着什么

`innodb_stats_persistent_sample_pages` 默认 20。按每页 16KB 算，抽样规模 320KB。对一个 12GB 的索引来说，抽样比例约为 **0.0026%**。

在这个比例下，基数估算的相对误差在几个百分点到几十个百分点之间浮动是正常的。对 `WHERE id = ?` 这种唯一查询毫无影响，但对"过滤后剩 6 万行还是 60 万行"的判断，足以让 cost 计算结果差一个数量级。

我的经验阈值是这样的：表小于 100 万行，默认可接受；100 万到 1000 万行，调到 64 页；超过 1000 万行且列倾斜明显，调到 128 页，同时必须有人盯着 `ANALYZE` 的执行时长。

### 3.2 自动重算的触发条件

`innodb_stats_auto_recalc` 默认 ON，但它有个容易忽略的门槛：只有变更行数超过表行数的 **10%** 才会触发后台重算。

我们这张表 2,300 万行，订正脚本改了 40 万行，比例 1.7%。远低于 10%，所以自动重算压根没启动，统计信息依然是 11 天前的旧世界。

这就是"昨天快今天慢"最典型的成因：数据变了，但没变到触发自动刷新的程度。低频大批量更新、按分区滚动删除、按月归档，都属于这一类。

### 3.3 大表上分析的真实代价

知道要刷新是一回事，什么时候刷是另一回事。`ANALYZE TABLE` 在 2,300 万行的表上不是免费的。

| 表规模 | 默认 20 页耗时 | 128 页耗时 | 建议执行方式 |
| --- | --- | --- | --- |
| 100 万行 | 约 0.3s | 约 1.2s | 业务低峰直接执行 |
| 1000 万行 | 约 2s | 约 9s | 低峰执行，观察 MDL |
| 5000 万行 | 约 8s | 约 40s | `pt-online-schema-change` 不适用，改走低峰窗口 |
| 2 亿行以上 | 分钟级 | 不可接受 | 只对热点索引单独刷新，或降级靠直方图 |

`ANALYZE TABLE` 会持有 MDL 读锁，长事务未提交时会排队并阻塞后续查询。所以我的规范是：大表刷新必须放在低峰窗口，执行前先 `SELECT * FROM information_schema.innodb_trx` 确认没有超过 60 秒的长事务。

## 四、直方图的作用与适用边界

### 4.1 单列倾斜的典型场景

`status` 这一列就是教科书级的倾斜分布：`status = 1` 占 82%，`status = 9`（已取消）占 0.03%，中间几个状态零散分布。

统计信息只告诉优化器"`status` 有 7 个不同值"，于是它按平均选择性 1/7 ≈ 14% 估算。真实情况是查 `status IN (1,2,5)` 会命中 89% 的行，而查 `status = 9` 只命中 0.03%。

MySQL 8.0 的列直方图就是为这个场景准备的。它把列值的分布切成桶存下来，等值查询和 `IN` 列表可以直接查桶，不再靠平均值猜。

### 4.2 直方图的四个边界

直方图不是万能药，我在生产上踩过它的每一个边界，写下来省得重复交学费。

第一，**只支持单列**。没有多列联合直方图，`(shop_id, status)` 的相关性它完全看不到。所以索引前缀估算错了，直方图救不了。

第二，**只在没有索引潜水时生效**。范围数少于 `eq_range_index_dive_limit` 时，优化器仍然优先潜水，直方图被绕过。

第三，**受内存上限约束**。`histogram_generation_max_mem_size` 默认 20MB，超限会自动降低采样精度，直方图质量跟着下降。

第四，**不会自动更新**。`innodb_stats_auto_recalc` 不负责直方图，数据大改之后必须手工 `UPDATE HISTOGRAM`，否则它就是一份过期的分布快照。

### 4.3 生成与校验直方图

生成直方图的语法很直接，桶数范围 1 到 1024，默认 100。我的选择是：低基数列用 32 个桶，分布接近连续的高基数列用 100 到 256 个桶。

```sql
ANALYZE TABLE orders
  UPDATE HISTOGRAM ON status, channel WITH 64 BUCKETS;

SELECT column_name, histogram->>'$."number-of-buckets-specified"' AS buckets,
       JSON_LENGTH(histogram->'$.buckets') AS actual_buckets,
       last_updated
FROM information_schema.COLUMN_STATISTICS
WHERE table_name = 'orders';
```

校验的关键不是桶数，而是 `actual_buckets` 和请求值是否接近。如果实际桶数远小于请求值，通常说明内存上限被打满，采样被降级了。

一个真实教训：我在一张 8000 万行的表上请求 256 个桶，实际只生成了 42 个，`histogram_generation_max_mem_size` 没调。生成的直方图比不建还误导人，因为优化器会把它当权威数据用。

## 五、计划漂移的四步定位法

### 5.1 固定变量再对比

定位漂移的核心思路只有一个：把"变化的量"压缩到单一变量。做法是拿一份正确计划时的 `EXPLAIN FORMAT=JSON`，和现在这份逐字段比。

比什么？比 `access_type`、`key`、`rows_examined_per_scan`、`filtered`、`cost_info`。前两个告诉你路径变了，后三个告诉你估算变了。路径不变而 cost 变，说明是成本常数或内存限制的问题。

我习惯把两次 JSON 存成文件，用 `diff` 看差异行，比人眼扫快得多。这一步通常 3 分钟内就能判断"是估算问题还是路径选择问题"。

### 5.2 读懂优化器 trace

`optimizer_trace` 是唯一能看到优化器内心戏的工具。开法很简单，但它默认只保留最近一次，而且有 1MB 内存上限，复杂查询会被截断。

```sql
SET SESSION optimizer_trace = 'enabled=on';
SET SESSION optimizer_trace_max_mem_size = 4194304;

SELECT id, status FROM orders
WHERE shop_id = 8812 AND status IN (1,2,5)
ORDER BY created_at DESC LIMIT 20;

SELECT TRACE FROM information_schema.OPTIMIZER_TRACE\G
SET SESSION optimizer_trace = 'enabled=off';
```

在输出里重点搜三个关键词：`rows_estimation`、`chosen_access_method`、`cost`。`rows_estimation` 里会明确写出每个候选索引的估算行数和估算依据，是 `index_dives_for_eq_ranges` 还是 `statistics`，一眼就能分辨。

### 5.3 找到失真的成本节点

```json
{
  "considered_access_paths": [{
    "access_type": "range",
    "rows": 1847332,
    "cost": 214567.8,
    "chosen": false
  }, {
    "access_type": "table_scan",
    "rows": 23400000,
    "cost": 198234.5,
    "chosen": true
  }]
}
```

上面这段是我从现场 trace 里截出来的，问题一目了然：`range` 路径被估成 184 万行，cost 21 万；全表扫描被估成 2340 万行，cost 19.8 万。优化器在两者之间选了成本更低的那个，逻辑上完全"正确"。

错误发生在输入：`shop_id = 8812` 真实只有 6 万行，它估成了 184 万，放大了 30 倍。放大 30 倍之后，全表扫描当然更便宜。

这就是漂移的本质——**优化器没错，它拿到的统计信息错了**。

### 5.4 最小化复现条件

定位到这一步，还需要一个稳定复现。做法是把参数换成常量，在只读从库上跑：

```mermaid
flowchart TD
    A[发现慢 SQL] --> B{SQL 文本是否变更}
    B -- 是 --> C[回滚变更]
    B -- 否 --> D[采集现场快照]
    D --> E{执行计划是否变化}
    E -- 否 --> F[查数据分布与锁等待]
    E -- 是 --> G[读 optimizer trace]
    G --> H{估算行数偏差大}
    H -- 是 --> I[更新统计或建直方图]
    H -- 否 --> J[查成本常数与内存上限]
    I --> K[回归验证并加监控]
    J --> K
```

复现的价值在于验证假设。我先 `ANALYZE TABLE`，再跑同一条 SQL，`rows_examined` 从 184 万掉回 6,212，计划恢复 `range`。假设成立，根因是 `n_diff_pfx02` 过期。

但"ANALYZE 能修好"只是证明现象，不能证明机制。真正的验证是把 `n_diff_pfx02` 的旧值和新值并排看：旧值 1,904,000，新值 68,400，差 27 倍，和 trace 里的 30 倍放大对得上。

## 六、固定计划的三种做法与取舍

### 6.1 索引提示与开关

最直接的手段是索引提示。MySQL 8.0 支持两种写法：老式的 `FORCE INDEX`，和新式的优化器提示 `/*+ INDEX() */`。

```sql
SELECT id, status FROM orders FORCE INDEX (idx_shop_status_time)
WHERE shop_id = 8812 AND status IN (1,2,5)
ORDER BY created_at DESC LIMIT 20;

SELECT /*+ INDEX(orders idx_shop_status_time) */ id, status FROM orders
WHERE shop_id = 8812 AND status IN (1,2,5)
ORDER BY created_at DESC LIMIT 20;
```

```sql
SET SESSION optimizer_switch = 'index_merge=off,index_condition_pushdown=on';
SET SESSION eq_range_index_dive_limit = 200;
```

提示的优点是零依赖、立刻生效、随 SQL 走。缺点是它会掩盖根因：数据分布再变一次，硬钉住的计划就从"最优"变成"次优"，而你没有任何信号。

### 6.2 改写让计划稳定

比提示更稳的是改写。把 `IN` 列表拆成显式范围、把大偏移分页改成延迟关联、把 `ORDER BY ... LIMIT` 的排序键塞进索引，这些改法不依赖优化器的估算，靠的是访问路径本身变短。

比如这条 SQL，真正的杀手是 `ORDER BY created_at DESC LIMIT 20` 需要在 6 万行里排序。如果把索引改成 `(shop_id, status, created_at)` 的顺序让排序键跟在等值条件后面，回表就只有 20 次。

改写的代价是 SQL 可读性下降、需要改代码发版。但它是唯一能同时解决"估算错误"和"排序代价"的手段。

### 6.3 中间件层兜底

第三种是在 ProxySQL 这类中间件做 digest 级别的路由或注入提示，好处是不用改代码就能全实例生效。

| 方案 | 生效速度 | 维护成本 | 主要风险 |
| --- | --- | --- | --- |
| 索引提示 | 立即 | 低，随 SQL 散落 | 掩盖根因，数据变化后失效 |
| SQL 改写 | 需发版 | 中 | 可读性下降，回归范围大 |
| 中间件注入 | 立即，全局 | 高，多一层配置 | 故障时排查链路变长 |
| 定期 ANALYZE | 分钟级 | 低 | 治标，10% 阈值仍在 |

我的实际选择是组合：SQL 改写解决长期问题，`ANALYZE` 定期刷新兜底，提示只在事故止血时临时用，用完当天就删。

## 七、监控指标与告警阈值设计

### 7.1 统计新鲜度指标

漂移的第一类信号是统计信息老化。指标很简单：`NOW() - last_update` 的小时数，按表行数加权。

```python
import pymysql

SQL = """
SELECT table_name, last_update, n_rows,
       TIMESTAMPDIFF(HOUR, last_update, NOW()) AS age_h
FROM mysql.innodb_table_stats
WHERE database_name = %s AND n_rows > 1000000
ORDER BY age_h DESC
"""

def check(conn, db, warn_hours=72):
    with conn.cursor() as cur:
        cur.execute(SQL, (db,))
        for name, ts, rows, age in cur.fetchall():
            if age > warn_hours:
                print(f"[WARN] {name} rows={rows} age={age}h")
```

阈值不该一刀切。我的分档是：行数 100 万以下 168 小时，100 万到 1000 万 72 小时，1000 万以上 24 小时。理由是大表的统计误差被放大的倍数更高。

### 7.2 计划指纹与成本突变

第二类信号是同一 digest 的访问模式突变。`performance_schema.events_statements_summary_by_digest` 提供了 `SUM_ROWS_EXAMINED`、`SUM_ROWS_SENT`、`SUM_NO_INDEX_USED`，按 5 分钟切片就能算出比值。

我的核心指标是"扫描放大率"：`SUM_ROWS_EXAMINED / GREATEST(SUM_ROWS_SENT, 1)`。这条 SQL 正常时是 150 左右，故障时变成 92,000。比值变化比绝对耗时更早暴露问题，因为它不受流量波动影响。

另一个低成本指标是 `Last_query_cost`。同一 SQL 连续两次执行的 cost 相差 5 倍以上，基本可以判定估算跳变。

### 7.3 告警阈值怎么定

阈值必须来自基线，不能拍脑袋。我的做法是取过去 14 天的 P99 作为基线，告警线设在 3 倍，严重告警设在 8 倍，并要求持续 2 个采集周期。

| 指标 | 基线来源 | 告警阈值 | 持续时间 |
| --- | --- | --- | --- |
| 扫描放大率 | 14 天 P99 | 3 倍 | 10 分钟 |
| 统计老化小时数 | 分档规则 | 分档上限 1.2 倍 | 30 分钟 |
| 单条 digest 平均耗时 | 14 天 P99 | 4 倍 | 5 分钟 |
| 全表扫描次数占比 | 7 天均值 | 2 倍 | 15 分钟 |

```yaml
groups:
  - name: mysql-plan-drift
    rules:
      - alert: StatsTooOld
        expr: mysql_table_stats_age_hours > 72
        for: 30m
        labels: { severity: warning }
      - alert: ScanAmplification
        expr: |
          mysql_digest_rows_examined
            / clamp_min(mysql_digest_rows_sent, 1) > 3000
        for: 10m
        labels: { severity: critical }
```

告警一旦触发，第一件事不是 `ANALYZE`，而是抓 trace。把"取证优先"写进 runbook，比多设几条告警更管用。

## 八、六个高频坑与检查清单

### 8.1 六个高频坑的成因

这一年我在三个业务库上做统计信息治理，反复踩的就是下面六个。

| 坑 | 典型表现 | 正确处理 |
| --- | --- | --- |
| 用 `ANALYZE` 止血后不追根因 | 一周后同一 SQL 再慢一次 | 同时比对 `n_diff_pfx` 新旧值并记录 |
| 只调采样页数不看时长 | 低峰窗口内 `ANALYZE` 跑不完 | 先测 1000 万行样本的耗时再定页数 |
| 以为自动重算会兜住 | 1.7% 变更量不触发 10% 阈值 | 大批量订正后手工 `ANALYZE` |
| 直方图建完不管 | 数据大改后直方图过期 | 变更后 `UPDATE HISTOGRAM`，并记录 `last_updated` |
| 硬钉索引提示当长期方案 | 数据分布反转后计划次优 | 提示只用于止血，当天删除 |
| 只监控耗时不管扫描量 | 耗时正常但 IO 已翻十倍 | 加扫描放大率指标 |

前三个坑的共同点是"把现象当结论"。第四个坑最隐蔽，因为直方图过期后不会报错，只会安静地给出错误估算。

第五个坑是我们的真实事故：2025 年 3 月为了止血给一条 SQL 钉了 `FORCE INDEX`，半年后 `status` 分布反转，那条 SQL 从 80ms 变成 400ms，而没有任何告警——因为钉住的索引仍然"能用"，只是不再最优。

第六个坑影响的是发现速度。只看 P99 的话，你会比真实故障晚 20 到 40 分钟才收到信号。

### 8.2 上线前检查清单

这八项是我每个涉及大表的变更上线前必过的清单，可以直接抄。

| 检查项 | 命令或方法 | 通过标准 |
| --- | --- | --- |
| 统计信息新鲜度 | 查 `innodb_table_stats.last_update` | 目标表 24 小时内更新过 |
| 采样页数是否够 | `SHOW VARIABLES LIKE '%sample_pages%'` | 千万级表 ≥ 64 |
| 倾斜列是否建直方图 | `information_schema.COLUMN_STATISTICS` | 倾斜列桶数 ≥ 32 |
| 直方图是否过期 | 对比 `last_updated` 与最后变更时间 | 变更后已重建 |
| 关键 SQL 的估算偏差 | `EXPLAIN ANALYZE` 对比估算与实际 | 偏差 3 倍以内 |
| 是否存在硬编码提示 | 全文搜 `FORCE INDEX`、`/*+` | 无长期存在的提示 |
| 长事务是否清空 | `information_schema.innodb_trx` | 无超过 60 秒的事务 |
| 告警是否覆盖扫描量 | 看告警规则清单 | 有扫描放大率规则 |

清单里最容易被跳过的是第五项。`EXPLAIN ANALYZE` 在 MySQL 8.0.18 之后可用，它会把估算行数和实际行数并排打出来，是三秒钟能做完的检查，但很多人宁可上线后看慢日志。

最后一个结论：统计信息治理不是"定期跑个 `ANALYZE`"，而是把"优化器的输入是否可信"当成一个可观测指标来运营。工具层面只有两张系统表和一份 trace，真正难的是把它变成流程里的固定动作。
