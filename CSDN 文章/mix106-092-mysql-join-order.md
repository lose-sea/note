# MySQL 表连接顺序实战：驱动表选择与 STRAIGHT_JOIN

> 一条三表关联的报表 SQL，白天跑 1.8 秒，数据量涨到千万级后直接飙到 47 秒。
> EXPLAIN 里每一行的 rows 看着都不大，可实际耗时完全对不上，我盯了两天日志才发现根因出在连接顺序上。
> 这篇文章复盘我如何判断驱动表、什么时候该用 STRAIGHT_JOIN，以及为此踩过的几个真实坑。

## 一、一条报表 SQL 的慢查询现场

上个月我负责的订单报表接口被业务方连续投诉，早上九点打开后台要等十几秒。这个接口在测试环境一直稳定在 1.8 秒以内，问题暴露得相当突然，前一周的发布记录里也没有动过这条 SQL。

先看监控：QPS 没有明显上涨，主库 CPU 也没打满，但慢查询日志里这条语句的平均耗时从 1.9 秒涨到了 47 秒。更奇怪的是只读从库的 iowait 和磁盘吞吐都很平稳，不像全表扫描该有的样子。

排查的前几个小时我走了弯路：先看了连接池等待队列，又翻了慢日志里前后相邻的其他语句，确认全天只有这一条异常。排除掉资源争抢和网络抖动之后，我才把注意力转回这条 SQL 的执行计划本身。

我的第一反应是索引失效，可把执行计划拉出来后发现三张表都走了索引，既没有全表扫描，也没有 Using filesort。这反而更难查，说明问题不在"有没有索引"，而在"先读谁、再读谁"。

### 1.1 现场 SQL 与表规模

查询涉及三张很常见的表：客户表 customer 约 80 万行，订单主表 order_main 约 1200 万行，订单明细表 order_item 约 3500 万行。需求是统计某个城市近 7 天已支付订单的明细金额。

简化后的 SQL 如下，真实语句只是多了一个时间分组和两个展示字段，连接结构完全一致：

```sql
SELECT c.city, COUNT(*) AS cnt, SUM(i.amount) AS total_amount
FROM customer c
JOIN order_main o ON o.customer_id = c.id
JOIN order_item i ON i.order_id = o.id
WHERE c.city = 'Hangzhou'
  AND o.created_at >= '2026-11-01'
  AND o.status = 'PAID'
GROUP BY c.city;
```

这里有一个容易被忽略的细节：`created_at >= '2026-11-01'` 在写文章时是近一个月，但在事故当天其实是"近 7 天"。时间范围越窄，优化器对 `status` 与 `created_at` 相关性的误判就越严重。

### 1.2 执行计划里的反常顺序

我拉了 `EXPLAIN`，结果第一行是 customer，第二行是 order_main，第三行是 order_item。乍看没毛病，很多人挂在嘴边的"小表驱动大表"不就是这个顺序吗？

可仔细看 rows 一列：customer 按城市过滤后估算 12 万行，order_main 估算 48 万行，order_item 估算 350 万行。按这组估算，先扫 12 万客户再用索引去探订单，确实是代价最低的方案。

```text
id  table  type  key                    rows      Extra
1   c      ref   idx_city               120000    Using where
1   o      ref   idx_customer_created   480000    Using where
1   i      ref   idx_order_id           3500000   Using where; Using index
```

问题在于这组估算和现实差了两个数量级。线上真实数据里，近 7 天已支付的订单只有约 3,200 行，而不是 48 万行。优化器把 order_main 看得太大，于是让十几万客户逐个回表探订单。

后来我用 `EXPLAIN ANALYZE` 打了实际行数，customer 实际循环 11.8 万次，order_main 平均每轮只命中 0.03 行，等于三四万次循环才捞出一条有效订单。47 秒的耗时就是这么堆出来的。

## 二、驱动表选择的成本模型

### 2.1 嵌套循环连接的本质

MySQL 的关联查询本质上是嵌套循环连接。驱动表每读出一行，就用连接键去被驱动表的索引里查一次，被驱动表命中多少行，内层循环就多跑多少轮。

所以总代价近似等于"驱动表扫描行数 × 单次探测成本 + 被驱动表实际命中行数的回表成本"。注意这里用的是实际命中行数，不是优化器估出来的行数。

还有一个常被忽略的变量是单次探测成本。如果被驱动表的连接键索引不在缓冲池里，每次回表都是一次磁盘随机读，探测成本可能是内存命中的几十倍。同样是 12 万次循环，命中缓冲池时只花几百毫秒，一旦冷读就变成几十秒。

这解释了一个常见误区：驱动表不是越小越好，而是"过滤后参与循环的行数 × 探测代价"最小的那张表才该当驱动表。一张 100 万行的表如果过滤后只剩 500 行，它比过滤后剩 12 万行的小表更适合驱动。

### 2.2 成本估算的简化公式

我习惯在排查时手算一遍简化成本，用来判断优化器的选择是否离谱。公式不追求精确，只要能看出数量级差异就够了。

```python
def nl_cost(drive_rows, probe_cost, matched_rows, fetch_cost=1.0):
    """估算嵌套循环代价：驱动行数 * 探测成本 + 命中行数 * 回表成本"""
    return drive_rows * probe_cost + matched_rows * fetch_cost

# 方案 A：customer 驱动 -> order_main -> order_item
plan_a = nl_cost(drive_rows=118_000, probe_cost=0.8, matched_rows=3_200)
# 方案 B：order_main 驱动 -> order_item -> customer
plan_b = nl_cost(drive_rows=3_200, probe_cost=0.8, matched_rows=9_600)
print(f"A={plan_a:,.0f}  B={plan_b:,.0f}  倍数={plan_a/plan_b:.1f}")
```

把上面的数字代进去，方案 A 的代价约 9.7 万，方案 B 只有 1.2 万，相差 8 倍。这个差距在实际执行里被索引回表和磁盘随机读进一步放大，最终变成 47 秒和 0.9 秒的区别。

这里的系数不需要跟优化器抠到小数点后两位。我通常只跑一条 `EXPLAIN ANALYZE`，把真实 loops 和单轮耗时相除，得到一个量级正确的探测成本，再代进去算两个候选顺序，谁大谁小已经足够清楚。

```mermaid
flowchart TD
    A[解析 FROM 与 JOIN 条件] --> B[统计各表过滤后行数估计]
    B --> C{是否存在高选择性过滤表}
    C -- 是 --> D[尝试把高选择性表放最左]
    C -- 否 --> E[按行数从小到大排序]
    D --> F[用 cost 模型枚举顺序]
    E --> F
    F --> G[生成执行计划]
    G --> H[EXPLAIN ANALYZE 校验实际行数]
    H -->|偏差超过十倍| I[收集直方图并重算]
    H -->|偏差正常| J[上线并加慢查询告警]
```

这张图是我后来整理出的判断顺序。核心结论是：优化器的选择依赖统计信息，一旦统计偏差超过一个数量级，手算和人工干预就比相信它更可靠。

## 三、连接顺序与优化器决策过程

### 3.1 优化器如何枚举顺序

当连接表不超过 `optimizer_search_depth` 设定的范围时，MySQL 会穷举可能的连接顺序，用成本模型挑出最便宜的那个。表一多，穷举不现实，就改用贪心搜索，局部最优未必全局最优。

还有一个更隐蔽的点：优化器不会深入考虑跨表列的统计相关性。比如 `status='PAID'` 和 `created_at` 在业务上高度相关，已支付订单几乎都集中在最近 7 天，但优化器默认两列独立，于是把两个选择率直接相乘。

我这次的查询里，`created_at` 条件的选择率估算是 0.25，`status` 是 0.16，相乘后 order_main 估出 48 万行，实际却只有 3200 行。这就是典型的独立性假设失效。

### 3.2 打开优化器追踪看真相

调整之前的排查，我会先打开 `optimizer_trace` 看优化器到底怎么算的。这个功能会给出各候选顺序的 cost 和选中的理由，比猜快得多。

```bash
mysql -h 10.0.3.21 -u report -p -e "
SET optimizer_trace='enabled=on';
SELECT COUNT(*) FROM order_main
 WHERE created_at >= '2026-11-01' AND status='PAID';
SET optimizer_trace='enabled=off';
SELECT trace FROM information_schema.optimizer_trace\G" > trace.txt
```

再看 JSON 里的 `rows_estimation` 和 `considered_execution_plans` 两段，就能看到每个候选顺序的 `prefix_cost` 和 `rows_produced_per_join`。我这次看到优化器给 customer 开头的计划算出 7.2 万成本，给 order_main 开头的计划算出 31.4 万成本，所以它理直气壮地选了前者。

顺带说一句，`optimizer_trace` 的 JSON 很长，直接 `less` 翻会崩溃。我一般用 Python 解析出关键字段再对比，这样一眼就能看到顺序偏差。

```python
import json


def explain_targets(trace_text: str):
    data = json.loads(trace_text)
    plans = data["steps"][-1]["considered_execution_plans"]
    rows = []
    for plan in plans:
        rows.append((
            plan.get("plan_prefix", ""),
            plan.get("table", ""),
            plan["cost_info"]["prefix_cost"],
            plan["cost_info"]["read_cost"],
        ))
    return sorted(rows, key=lambda x: float(x[2]))


for prefix, table, total, read_cost in explain_targets(open("trace.txt").read())[:5]:
    print(f"{prefix:20s} -> {table:12s} cost={total} read={read_cost}")
```

## 四、强制连接顺序的正确使用边界

### 4.1 强制顺序的收益与代价

确认是统计信息误导后，最直接的手段是 `STRAIGHT_JOIN`。它会告诉优化器"就按我写的 FROM 顺序依次连接"，不再自己挑驱动表。

它的收益立竿见影，我改完当天耗时从 47 秒降到 0.9 秒。代价也很明确：顺序被写死在 SQL 里，数据分布一旦变化，原本正确的顺序可能变成最坏的顺序。所以我只用它做"止血阀"，同时必须配套统计信息修复。

```sql
SELECT STRAIGHT_JOIN c.city, COUNT(*) AS cnt, SUM(i.amount) AS total_amount
FROM order_main o
JOIN order_item i ON i.order_id = o.id
JOIN customer c ON c.id = o.customer_id
WHERE o.created_at >= '2026-11-01'
  AND o.status = 'PAID'
  AND c.city = 'Hangzhou'
GROUP BY c.city;
```

注意这里我把顺序改成了 order_main 在最前面，执行计划第一行也确实变成了 o。这里有个容易犯的错：如果用了 `STRAIGHT_JOIN` 却仍然把最不具选择性的表写在最前面，等于亲手制造了更慢的计划。

MySQL 8.0 还提供了更细粒度的优化器提示，比如 `/*+ JOIN_FIXED_ORDER() */` 行为和 STRAIGHT_JOIN 等同，`/*+ JOIN_ORDER(o, i, c) */` 只固定顺序但不影响别的优化。我的做法是优先用注释写清理由，把提示放在 `SELECT` 之后的第一行，方便后来人一眼看到并评估是否可以删除。

### 4.2 典型适用场景对比

| 场景 | 是否推荐 STRAIGHT_JOIN | 原因 |
| --- | --- | --- |
| 多列强相关导致行数低估 | 推荐，止血首选 | 人工知道真实选择性，优化器不知道 |
| 报表类低频 SQL | 推荐 | 数据分布相对稳定，验证充分 |
| 高并发 OLTP 核心 SQL | 谨慎 | 数据增长或倾斜后顺序可能反转 |
| LEFT JOIN 为主链路 | 不推荐 | 外连接顺序本就由语义固定，无用武之地 |
| 表数量超过 6 张的复杂查询 | 视情况 | 穷举失效，先修统计信息再考虑提示 |

我的原则是：能用索引和直方图解决的，不写提示；只有统计信息短期无法修正、且 SQL 本身语义确定顺序时才用它，并在注释里写清楚依据和回滚方式。

### 4.3 子查询改写与顺序可控

有些多表慢查询根本用不上提示，改写法反而更稳。我线上还有一条统计 SQL 用 `IN (SELECT ...)` 过滤订单，优化器选了半连接的物化策略，物化出来的临时表没有统计信息，后续连接顺序直接失控。

语义等价的 `EXISTS` 写法让优化器走 FirstMatch，遇到第一条匹配就停止，逻辑读从 320 万页降到 41 万页。`EXPLAIN` 的 Extra 里能看到 `FirstMatch`、`Materialize`、`LooseScan` 等字样，不同半连接策略对连接顺序的要求完全不同。

我的做法是把语义等价的几种写法放在同一份测试脚本里，用真实数据各跑 10 次，对比逻辑读与耗时，选最稳定的那个写进上线文档，而不是在评审时凭经验争论哪种写法更优。

## 五、执行计划关键字段解读

### 5.1 必须盯住的几个列

看 `EXPLAIN` 不要只看有没有走索引，下面几个字段更能暴露连接顺序的问题。我把日常排查的判断标准整理成了表：

| 字段 | 关注点 | 我的经验阈值 |
| --- | --- | --- |
| rows | 单表预估扫描行数 | 与 EXPLAIN ANALYZE 实际行数差超过 10 倍要警惕 |
| filtered | 存储引擎返回后被 WHERE 过滤的比例 | 低于 5% 时说明索引选择可能不足 |
| type | 访问类型 | 除驱动表外出现 ALL 基本要重写 |
| key | 实际使用的索引 | 与 candidate_keys 不一致要查原因 |
| Extra | 执行细节 | 出现 Using join buffer 要关注连接算法 |
| loops | 实际循环次数 | 驱动表循环次数乘以单次耗时估算总时间 |

### 5.2 从计划反推真实驱动表

在 MySQL 8.0 里，执行计划从上到下就是读取顺序，第一张表就是驱动表。但遇到子查询、物化、派生表时这个经验会失效，需要看 `EXPLAIN FORMAT=JSON` 里的 `nested_loop` 数组结构。

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": { "query_cost": "214873.42" },
    "nested_loop": [
      { "table": { "table_name": "c", "access_type": "ref",
        "rows_examined_per_scan": 118000,
        "rows_produced_per_join": 118000,
        "cost_info": { "read_cost": "2011.20" } } },
      { "table": { "table_name": "o", "access_type": "ref",
        "rows_examined_per_scan": 4,
        "rows_produced_per_join": 3297,
        "cost_info": { "read_cost": "18920.10" } } }
    ]
  }
}
```

这段 JSON 里 `rows_examined_per_scan` 是每次循环扫描的行数，把它乘以 `nested_loop` 上层的循环次数才是真实扫描量。我当初就是忽略了外层 11.8 万次循环，才误以为 order_main 每次只扫 4 行很轻松。

### 5.3 哈希连接与连接缓冲

MySQL 8.0.20 之后，被驱动表在连接键上没有索引时，优化器会改用哈希连接，执行计划里出现 `Using join buffer (hash join)` 就是明确信号。它避免了块嵌套循环的逐行扫表，但哈希表要放进 `join_buffer_size` 分配的内存里，装不下就落盘。

我遇到过一版配置把 `join_buffer_size` 卡在 256K，一次多表统计写出 40GB 临时文件，把磁盘 IO 打满。调到 4M 后临时文件消失，耗时从 19 秒降到 2.3 秒，但这也只是止痛，真正的解法还是给连接键补索引。

| 连接算法 | 触发条件 | 主要代价 | 我的取舍 |
| --- | --- | --- | --- |
| 嵌套循环 Index | 被驱动表有连接键索引 | 驱动循环次数乘回表成本 | 首选，关注驱动表顺序 |
| 块嵌套循环 BNL | 无索引且缓冲区装得下 | 被驱动表被重复扫表 | 小表可用，大表尽快补索引 |
| 哈希连接 Hash | 无索引且 MySQL 8.0.20 以上 | 内存占用与落盘风险 | 临时缓解，顺手排查缺索引 |
| 批量键访问 BKA | 打开 MRR 且走二级索引 | 顺序读放大与内存配额 | 顺序读明显时收益最大 |

哈希连接挑表逻辑和嵌套循环不同，优化器通常会拿结果集小的表建哈希表，另一张流式探测。所以看到哈希连接时，我更关注 `rows_produced_per_join` 的估算是否可信，而不再纠结谁排在第一行。

### 5.4 把执行计划纳入版本管理

以前我只在出问题时才看执行计划，后来改成每次加索引、改统计信息前都把 `EXPLAIN FORMAT=JSON` 的输出存成文件，按日期和版本号命名。出问题时直接 diff 两个版本，哪一行成本变了、顺序有没有反转，一目了然。

这个习惯帮我抓到过一次事故：一位同事给订单表加了个单列索引，初衷是加速另一个查询，结果优化器把驱动表换成了 customer，报表耗时从 1.1 秒涨到 9 秒。有历史快照在，回滚决定只用了几分钟。

## 六、统计信息与索引导致的错判

### 6.1 直方图与行数估算漂移

InnoDB 默认持久化的统计信息采样页数是 20。对于 1200 万行的表，20 个页的样本很难准确刻画 `status` 与 `created_at` 的联合分布，这也是估算漂移的源头。

我试过两种修正办法。一是调大 `innodb_stats_persistent_sample_pages`，代价是采集变慢；二是给关键列建直方图，让范围条件有更细的分布数据。最后我给 `created_at` 建了 32 个桶的直方图，并保留默认采样页数。

```sql
-- 1) 先确认统计信息是否过期
SELECT table_name, n_rows, last_update
FROM mysql.innodb_table_stats
WHERE table_name IN ('order_main', 'order_item', 'customer');

-- 2) 为高相关性列建立直方图
ANALYZE TABLE order_main UPDATE HISTOGRAM ON created_at, status WITH 32 BUCKETS;

-- 3) 收集后立即对比估算是否收敛
ANALYZE TABLE order_main;
```

执行完这几步后，`EXPLAIN` 里 order_main 的估算行数从 48 万降到了 1.1 万，优化器也自动把顺序换成了 order_main 开头，说明它终于"看见"了真实的过滤效果。

### 6.2 索引本身也会骗人

除了统计信息，联合索引的列顺序同样会影响连接效率。最初 `order_main` 上只有一个 `idx_customer_created(customer_id, created_at)`，当 customer 先行时它走 ref 很顺；一旦改成 order_main 先行，这个索引对 `created_at` 范围过滤帮助有限，需要补一个 `idx_created_status(created_at, status)`。

| 改造项 | 改造前 | 改造后 | 直接效果 |
| --- | --- | --- | --- |
| 驱动表顺序 | customer 先行 | order_main 先行 | 循环次数从 11.8 万降到 3200 |
| created_at 统计 | 默认采样 | 32 桶直方图 | 估算行数从 48 万降到 1.1 万 |
| 辅助索引 | 单列 customer 索引 | 组合 created_at 与 status | 过滤不再大量回表 |
| 慢查询耗时 | 47 秒 | 0.9 秒 | 降低约 98% |

### 6.3 采样页数与收集时机的取舍

`innodb_stats_persistent_sample_pages` 默认 20，我曾在测试库把它调到 200，结果 1200 万行的表每次收集要 3 分多钟，而且统计噪声让连接顺序来回跳动，两个小时的观测里计划切换了 7 次。

最后我保留 20 页采样，只对相关性最强的 `created_at`、`status` 建 32 桶直方图，收集一次耗时 8 秒，估算误差从 44 倍收敛到 2.9 倍。这个组合是我试下来性价比最高的。

另外要注意自动重算的触发条件，InnoDB 默认在表变更超过 10% 时重新采样。月末补数任务一次插入 200 万行，往往在任务跑完前都不会触发，我后来把 `ANALYZE TABLE` 显式写进批量任务的收尾钩子，并把耗时记进任务日志。

## 七、线上优化案例完整复盘

### 7.1 改造过程与灰度发布

我把改动拆成了两步：先把 SQL 加上 `STRAIGHT_JOIN` 并补索引，只对报表从读库生效；第二天再建直方图并确认优化器能自动选出正确顺序，最后才把提示去掉。

灰度期间我在从库上同时跑了新旧两条 SQL，每条执行 20 次取 P95。结果新顺序稳定在 0.85 到 1.1 秒之间，旧顺序在数据量继续增长的下午直接跑到 70 秒以上，这也反过来证明统计信息不修复只靠硬扛是不可持续的。

除了耗时，我还盯了几个底层指标。缓冲池命中率从 97.2% 升到 99.6%，单次执行的逻辑读从 238 万页降到 16 万页，从库 CPU 使用率从 62% 降到 9%。这些数字比接口耗时更有说服力，因为它们直接对应到资源消耗。

改完之后我没有立刻删掉旧路径，而是保留了按城市维度切换的配置开关，观察了整整一周。确认没有查询因为城市数据分布倾斜而退化，才把旧 SQL 正式下线。

### 7.2 监控与回滚预案

为了防止以后顺序再次失控，我加了一个采集脚本，每小时记录关键报表的 `rows_examined` 和实际耗时，写进监控配置里。阈值设成耗时超过 5 秒或扫描行数环比增长 3 倍即告警。

```yaml
alerts:
  - name: report_join_rows_exploded
    expr: rate(mysql_slow_queries_total{sql_id="report_order_summary"}[10m]) > 0.2
    for: 5m
    labels: { severity: warning }
    annotations:
      summary: "报表 SQL 慢查询比例上升"
      runbook: "检查 EXPLAIN rows 与 EXPLAIN ANALYZE 实际行数差异"
  - name: report_latency_p95
    expr: histogram_quantile(0.95, rate(report_request_seconds_bucket[5m])) > 2.5
    for: 10m
```

若告警触发且短时间定位不到原因，回滚顺序是先恢复 `STRAIGHT_JOIN` 版本止损，再排查统计信息变化。因为新索引和直方图都只影响执行计划，不涉及数据变更，回滚成本很低。

## 八、六个高频坑与排查经验

这次排查我整理出六个最容易踩的坑，几乎每个都跟"以为"有关：

| 序号 | 高频坑 | 典型现象 | 规避方式 |
| --- | --- | --- | --- |
| 1 | 迷信小表驱动大表 | 小表过滤后行数远大于大表 | 看过滤后行数而非表总行数 |
| 2 | 只看 EXPLAIN 不看实际行数 | rows 估算低但耗时很高 | 用 EXPLAIN ANALYZE 对比 loops |
| 3 | 把 STRAIGHT_JOIN 当永久方案 | 数据增长后顺序反转 | 配合直方图和定期巡检 |
| 4 | 忽略 LEFT JOIN 顺序语义 | 强改顺序导致结果集变化 | 外连接不要靠提示调整顺序 |
| 5 | 统计信息长期不更新 | 大批量导入后计划突变 | 批量写入后手动 ANALYZE |
| 6 | 只告警慢查询不告警扫描量 | 耗时没超阈值但扫描暴涨 | 同时监控 rows_examined 指标 |

还有一个不算坑但很费时间的点：复查时一定要确认连接条件的列类型一致。字符集或类型隐式转换会让索引失效，而优化器的估算却不会立刻暴露这个问题。

## 九、上线前检查清单与总结

最后把我自己每次改动前的检查动作固化下来，避免下一次再靠直觉拍板：

| 检查项 | 执行动作 | 通过标准 |
| --- | --- | --- |
| 连接顺序 | 对比 EXPLAIN 前后顺序 | 驱动表过滤后行数最小 |
| 行数估算 | EXPLAIN ANALYZE 对照实际 loops | 估算与实际偏差在 10 倍内 |
| 索引覆盖 | 检查连接键与过滤键的联合索引 | 被驱动表为 ref 或 eq_ref |
| 统计信息 | ANALYZE TABLE 并检查直方图 | 关键列有分布数据且非空 |
| 回滚预案 | 保留旧 SQL 与关闭提示的开关 | 5 分钟内可恢复原计划 |
| 监控覆盖 | 慢查询与 rows_examined 双指标 | 有告警规则并演练过 |

总结一下，连接顺序不是数据库替你拍脑袋就能放心的事情。优化器基于估算做决策，而估算来自统计信息，一旦业务数据高度相关且采样不足，它就会选出"看起来最便宜、实际最昂贵"的计划。

我们能做的是三件事：第一，用 `EXPLAIN` 加 `EXPLAIN ANALYZE` 把估算和实际行数摆在一起看；第二，优先修统计信息与索引，让优化器自己做出正确选择；第三，只在必要时使用 `STRAIGHT_JOIN` 止血，并留下回滚和监控。做到这三点，这类慢查询基本不会再拖两天。
