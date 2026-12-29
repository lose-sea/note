# MySQL 查询等价改写实战：消除相关子查询

> 大促前夜，商品列表页接口突然超时，慢查询日志里堆满了一条嵌套三层相关子查询的 SQL。
> 核心表只有 800 万行，但每个用户请求都会驱动上万次内层回表，数据库 CPU 瞬间飙到 98%。
> 下面我拆解 5 类真实业务里的相关子查询，用执行计划和等价改写把它们从 3.8 秒压进 120 毫秒。

去年 618 零点刚过 4 分钟，我们的商品列表接口 P99 耗时从平时的 180 毫秒飙升到 9 秒以上，紧接着数据库主库出现大量连接排队。DBA 第一时间抓出慢查询日志 Top1，一看是运营两个月前为赶活动临时拼出来的列表查询 SQL。

当时很多人第一反应是加机器或者加只读从库，但我坚持先把 SQL 重写掉。因为用 `EXPLAIN` 一看，这条语句的预估扫描行数高达 320 万，加再多从库也只是把慢查询平摊出去。

## 一、现场复盘的慢查询真相

### 1.1 大促前夜的 CPU 告警

事发时数据库是 16 核 64G 的 MySQL 8.0 实例，平时 QPS 维持在 2200 左右。活动开场后流量涨到 4100 QPS，CPU 立刻顶满。

我们抽取了一条典型请求，单独执行耗时 3.82 秒。整个接口需要在一次列表查询里拿到商品基础信息、最近一条有效改价记录以及当前参与的活动标签。

### 1.2 执行计划里的嵌套循环

起初研发同事把问题归咎于“缓存没命中”，直到我用 `EXPLAIN FORMAT=TREE` 看了执行树才发现问题所在。外层筛选出 240 个在售 SKU 后，内层相关子查询没有走一次批量参数化扫描，而是按每个外层行反复回表查询改价表和库存流水表。

很多人误以为加了 `LIMIT 20` 就能把代价锁死在 20 行，其实这条 SQL 把排序键挂在了标量子查询上，MySQL 必须把 240 行全部补齐聚合值才能完成排序，分页根本没有起到剪枝作用。

更致命的是，其中一张关联表缺少复合索引，导致单次内层执行就要扫 4000 行。240 乘 4000 一算，单条 SQL 扫描量接近百万级别，难怪并发一高数据库立刻喘不过气。

### 1.3 改写前必须守住的边界

加索引确实能缓解症状，但仅靠加索引并不能根治相关子查询的放大效应。我在动手改写前先立了三条铁律：第一，业务结果集必须逐行等价，空值语义不能变。

第二，改写后不依赖硬编码 `FORCE INDEX` 绑死执行计划。第三，充分利用现有索引，控制单次查询扫描行数在 2000 以内，P99 稳定在 150 毫秒以下。

## 二、相关子查询劣化底层机理

### 2.1 外查询每行驱动一执行

相关子查询之所以危险，核心在于它把一次集合查询拆成了“外查一行、内查一次”的嵌套循环。当外层结果集只有 10 行时几乎感觉不到慢，一旦涨到几百上千行，IO 与 CPU 开销就会呈线性甚至指数级放大。

在 MySQL 优化器里，只有当不相关子查询才能很容易被自动改写为物化表或半连接。一旦子查询内部引用了外层列，优化器能做的空间就被大幅压缩。

活动当晚我打开 `SHOW GLOBAL STATUS` 采样，看到 `Handler_read_next` 在 30 秒内竟然增长了 6800 万次，同时 `Innodb_buffer_pool_reads` 同步飙升。这说明不是缓冲池没命中缓存，而是重复扫描次数本身已经远远超出了物理内存和 CPU 的承受极限。

```mermaid
flowchart TD
    A[慢 SQL 相关子查询] --> B{子查询是否返回集合?}
    B -->|存在性判断 EXISTS/NOT EXISTS| C[改写为 INNER/LEFT JOIN + DISTINCT 或 IS NULL]
    B -->|单值标量聚合 MAX/SUM/COUNT| D[改写为预聚合派生表 LEFT JOIN]
    B -->|取组内最新一条或排名| E[改写为 ROW_NUMBER 窗口函数或延迟关联]
    C --> F[EXPLAIN ANALYZE 核对驱动表与索引]
    D --> F
    E --> F
    F --> G[构造边界数据做结果集等价比对]
    G --> H[影子压测与线上灰度放量]
```

### 2.2 半连接与物化优化差异

MySQL 5.7 引入了半连接优化，但相关子查询往往只能退化成 `DEPENDENT SUBQUERY`。它的执行代价明显高于普通子查询，因为无法提前缓存内层结果。

把存在性判断改写成显式 `INNER JOIN` 或 `EXISTS` 转 `IN` 后，如果两张表基数相近，优化器可能自动选 `semi join` 或 `materialized`。不过我实测发现，显式 `JOIN` 结合 `GROUP BY` 或 `DISTINCT` 往往比指望优化器猜更稳。

### 2.3 版本差异与索引失效诱因

项目里还混着一套尚未升级的 MySQL 5.7 备库，这也是改写时必须考虑的约束。5.7 不支持窗口函数和 CTE 递归，复杂取最新记录只能退回到预聚合或延迟关联方案。

另一个常见诱因是隐式类型转换。比如外层 `sku_id` 是 `BIGINT`，内层关联列写成字符型或带函数 `DATE(created_at) = CURDATE()`，索引立刻失效，相关子查询就会从慢变成雪崩。

| 子查询形态 | 执行计划特征 | 主要瓶颈 | 推荐改写策略 |
| --- | --- | --- | --- |
| `EXISTS` 存在性过滤 | `DEPENDENT SUBQUERY` | 外层每行重复探测 | 显式内连接并做去重 |
| `NOT EXISTS` 反连接 | `DEPENDENT SUBQUERY` | 无索引时全表扫描 | `LEFT JOIN ... WHERE 主键 IS NULL` |
| 标量 `MAX/SUM` 聚合 | 外层逐行聚合 | 大量小范围索引回表 | 先分组预聚合再 `LEFT JOIN` |
| 取每组最新 1 条记录 | 多次排序回表 | 排序与重复扫描 | `ROW_NUMBER()` 窗口函数（8.0） |
| 多层嵌套 `IN` | `MATERIALIZED` 波动大 | 物化临时表溢盘 | 拆入临时派生表或分段查询 |

## 三、存在性判断的等价改写技巧

### 3.1 EXISTS 改内连接去重

先看最典型的上会场次查品逻辑：查询当天有库存的活跃商品。原 SQL 在内层用了 `EXISTS` 关联库存表，虽然语义清晰，但驱动路径不透明。

当库存表与外层商品表是一对一关系（以 `sku_id` 为主键）时，直接改写成 `INNER JOIN`，优化器就能从容选择小表驱动大表，甚至触发 `Using index` 覆盖索引，省掉回表。

但真实业务里经常存在一对多，例如一个 SKU 分布在多个仓库库存记录里。直接 `INNER JOIN` 会让外层列表翻倍，这时要么在派生表里先按 `sku_id` 聚合成一行，要么加 `EXISTS` 配合覆盖索引，绝不能省略去重步骤。

### 3.2 反连接改左连接去重

反连接场景更容易出问题。比如筛出“近 30 天没有任何退款记录的在售订单”，原 SQL 用 `NOT EXISTS` 嵌套。一旦内层索引选错，耗时直接翻十倍。

改写思路是把它转成左连接并过滤右表主键 `IS NULL`。要注意右表关联键上必须有合适索引，而且因为右表匹配不到才保留，主键非空约束正好消除了歧义。

### 3.3 NULL 语义与空值陷阱

`NOT IN` 子查询是 SQL 里最经典的雷区：只要子查询结果出现一个 `NULL`，整个条件就会返回未知，结果集变成空。而且 `NOT IN` 几乎很难转成高效反半连接。

把 `NOT IN` 改成 `NOT EXISTS` 或 `LEFT JOIN ... IS NULL` 时，如果原表关联列存在 `NULL`，必须补齐等价过滤条件，否则原来漏掉的行会突然冒出来。

```sql
-- 优化前：外层每行执行一次库存相关子查询 (DEPENDENT SUBQUERY)
SELECT p.sku_id, p.title, p.price
FROM products p
WHERE p.status = 1
  AND EXISTS (
    SELECT 1 FROM sku_stock s
    WHERE s.sku_id = p.sku_id AND s.available_qty > 0
  );

-- 优化后 1：一对一关系直接改写为 INNER JOIN，利用主键索引驱动
SELECT p.sku_id, p.title, p.price
FROM products p
INNER JOIN sku_stock s ON s.sku_id = p.sku_id
WHERE p.status = 1 AND s.available_qty > 0;

-- 优化后 2：NOT EXISTS 改写为 LEFT JOIN + IS NULL，明确反连接路径
SELECT o.order_id, o.user_id
FROM orders o
LEFT JOIN refund_records r
  ON r.order_id = o.order_id AND r.created_at >= '2026-12-01 00:00:00'
WHERE o.created_at >= '2026-12-01 00:00:00'
  AND r.id IS NULL;
```

## 四、标量聚合与表关联重构

### 4.1 顶部标量子查询改写

商品列表页里最耗时的，其实是 `SELECT` 列表里挂着三个标量子查询，用来分别取“最近改价”。哪怕外层只返回 20 条分页记录，如果分页在子查询之后做，就会把中间 240 条全部跑一遍。

更隐蔽的是把聚合计算写进 `ORDER BY` 或 `WHERE`。每次对比排序键都会触发一次子查询执行，不仅慢，还可能导致文件排序落盘。

### 4.2 预聚合派生表加索引

针对 `COUNT`、`SUM`、`MAX` 这类分组统计，我给团队定的统一范式是“先聚合、再关联”。把内层计算从相关子查询里抽出来，变成按关联键分组的派生表，最后用 `LEFT JOIN` 一次关联。

在 MySQL 8.0 里，如果派生表有聚合条件，尽量先在子查询内限制好时间窗口，避免全表大范围物化。同时外层关联列要有联合索引，确保派生表物化后能走 `auto_key` 或显式索引。

我踩过一个小坑：如果派生表里写了 `LIMIT` 或者复杂的窗口计算，MySQL 可能放弃派生表合并而选择 `Using temporary`。所以改写后一定要检查执行计划里是否出现 `Materialize` 加合适的索引键，必要时通过 `derived_merge` 与 `optimizer_switch` 开关排查差异。

### 4.3 IN 子查询转半连接

部分历史 SQL 会写 `WHERE sku_id IN (SELECT sku_id FROM category_filter WHERE ...)`。如果内层列没有 `NOT NULL` 约束，优化器很难放心走 `semi join`。

我一般会补充 `sku_id IS NOT NULL`，并在确认一对多不会放大结果集时改成 `INNER JOIN ... GROUP BY`。当过滤集合很大（例如超过 2 万行）时，甚至可以把结果拆成两步：先查 ID 集合再 `WHERE id IN (...)`，减少优化器估算偏差。

```sql
-- 预先为改价明细表建立覆盖索引，避免二次回表
ALTER TABLE price_change_log
  ADD INDEX idx_sku_state_time (sku_id, state, changed_at);

-- 改写：用预聚合派生表一次性取每个 SKU 最近一次有效改价，再左连接回商品
SELECT p.sku_id, p.title, p.price, latest.changed_at, latest.new_price
FROM products p
LEFT JOIN (
  SELECT sku_id, MAX(changed_at) AS max_time
  FROM price_change_log
  WHERE state = 1 AND changed_at >= '2026-11-01 00:00:00'
  GROUP BY sku_id
) agg ON agg.sku_id = p.sku_id
LEFT JOIN price_change_log latest
  ON latest.sku_id = agg.sku_id
  AND latest.changed_at = agg.max_time
  AND latest.state = 1
WHERE p.status = 1 AND p.updated_at >= '2026-11-01 00:00:00'
ORDER BY p.updated_at DESC
LIMIT 20;
```

## 五、窗口函数替代相关计算

### 5.1 分组取前一条记录改写

预聚合派生表虽然兼容 5.7，但当同一时间戳存在多条改价记录时，关联会出现一对多膨胀。要精确按更新时间加自增主键取唯一最新一行，MySQL 8.0 的窗口函数是最干净的写法。

用 `ROW_NUMBER() OVER (PARTITION BY sku_id ORDER BY changed_at DESC, id DESC)` 算出组内序号，然后在外层过滤 `rn = 1`。这样既消除了相关子查询，又避免了双层派生表的重复扫描。

排序键里务必补上自增主键 `id DESC` 作为兜底排序字段。大促期间批量改价脚本同一秒写入上百条记录并不少见，如果只按 `changed_at` 排序，同一时间戳的裁定结果就不稳定，可能造成原子顺序与窗口结果不一致。

### 5.2 累计求和与排名替代

另一个常见慢点是在列表里展示“该 SKU 累计销量占比”或“近三次调价均值”。以前有人在关联子查询里用自连接累加，复杂度直接升到平方级。

换成 `SUM(price) OVER (PARTITION BY sku_id ORDER BY changed_at ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)`，数据库只需做一次排序和滑动窗口扫描，耗时从秒级降到几十毫秒。

### 5.3 版本兼容与内存权衡

窗口函数也不是没有代价。当 `PARTITION BY` 的区分度很差、分组数量很少时，窗口排序会消耗大量临时空间，甚至触发 `Using temporary; Using filesort`。

我会在压测里重点盯 `Sort_merge_passes` 和临时表大小：如果排序行数超过 50 万且内存不足，宁愿先用时间窗口剪枝，再配合 5.7 兼容的延迟关联取数。

```sql
-- MySQL 8.0 改写：精准取每个 SKU 最新一条改价，且保证唯一行不膨胀
SELECT sku_id, old_price, new_price, changed_at
FROM (
  SELECT
    sku_id,
    old_price,
    new_price,
    changed_at,
    ROW_NUMBER() OVER (
      PARTITION BY sku_id
      ORDER BY changed_at DESC, id DESC
    ) AS rn
  FROM price_change_log
  WHERE state = 1 AND changed_at >= '2026-11-01 00:00:00'
) ranked
WHERE rn = 1;

-- 统计每个用户最近 7 天订单的滚动累计金额，替代自连接累加子查询
SELECT user_id, order_id, paid_amount,
  SUM(paid_amount) OVER (
    PARTITION BY user_id ORDER BY created_at
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS cum_paid
FROM orders
WHERE status = 'PAID' AND created_at >= NOW() - INTERVAL 7 DAY;
```

## 六、执行计划验证与等价性测试

### 6.1 读懂关键执行计划指标

改写完 SQL 绝不能只看“跑得快”。我们每次都会拿 `EXPLAIN ANALYZE` 对比改写前后的 `actual rows`、`loops` 和 `filtered`。以前那条慢 SQL 的 `loops` 是 240，单节点耗时 3.4 秒，改写后整条语句只剩一次物化扫描加一次关联。

我特别关注 `rows` 估算与真实行数是否相差超过 10 倍。一旦偏差过大，说明统计信息过期或者索引选择性差，必须先跑 `ANALYZE TABLE` 再判断。

### 6.2 构造边界数据比对结果集

“等价改写”最怕语义偷换。我们的校验脚本会把原 SQL 和改写 SQL 在预发影子库上各跑一遍，按主键排序后做集合和字段级哈希比对，重点覆盖四类边界：空集合、重复时间戳、`NULL` 值以及超过分页阈值的记录。

每次跑完脚本要确认 `rows` 与 `sha256` 双维度一致。我们还专门造了一批脏数据来测 NULL 语义，比如订单已关闭但没有退款记录的混合样本，确保左连接过滤后不会漏行也不会多出重复行。

只有两边结果集 100% 一致且字段顺序、空值形态完全吻合，脚本才允许放行。任何一行差异都会直接打印出冲突主键，让研发当场查清原因。

```python
import hashlib, pymysql

def run_and_hash(conn, sql: str, order_by: str) -> tuple[int, str]:
    with conn.cursor() as cur:
        cur.execute(sql)
        rows = cur.fetchall()
    payload = "\n".join(repr(r) for r in sorted(rows))
    return len(rows), hashlib.sha256(payload.encode("utf-8")).hexdigest()

def verify_equivalence(old_sql: str, new_sql: str, dsn: dict) -> None:
    conn = pymysql.connect(**dsn, charset="utf8mb4")
    try:
        n1, h1 = run_and_hash(conn, old_sql, "")
        n2, h2 = run_and_hash(conn, new_sql, "")
        if (n1, h1) != (n2, h2):
            raise AssertionError(f"结果集不一致: old=({n1},{h1[:8]}) new=({n2},{h2[:8]})")
        print(f"等价校验通过: rows={n1} hash={h1[:12]}")
    finally:
        conn.close()
```

### 6.3 影子流量与慢日志回流

在上生产之前，我让网关把 5% 的线上只读流量镜像到预发改造库，只执行不返回给用户。同时打开 `slow_query_log` 并把 `long_query_time` 调到 `0.05` 秒，连续监控 24 小时。

这种做法能抓出测试库数据规模太小而漏掉的执行计划退化。如果回流的慢查询里出现新的 `Using temporary` 或扫描行数超过 5000，立刻回退改法继续优化。

```bash
#!/usr/bin/env bash
set -euo pipefail
# 1. 对比原 SQL 与改写 SQL 的执行计划关键指标
mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" appdb \
  -e "EXPLAIN ANALYZE $NEW_SQL\G" | grep -E "actual time|rows=|loops="

# 2. 更新表统计信息后核对索引选择是否符合预期
mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" appdb \
  -e "ANALYZE TABLE products, price_change_log, sku_stock;"

# 3. 压测前后采样排序与临时表指标变化
mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" -e "
SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Created_tmp_disk_tables', 'Sort_merge_passes', 'Handler_read_rnd_next'
);"
```

## 七、线上灰度与压测收益复盘

### 7.1 核心接口压测前后对比

我们在 8 万行测试数据和 800 万行近似生产快照上分别做了压测。改写后最直观的变化是扫描行数从 320 万降到 1.8 万，几乎减少了两个数量级。

并发在 2000 QPS 下，主库 CPU 从 94% 回落到 31%，接口 P99 从 3.82 秒稳定到 118 毫秒。原本准备扩容的两台只读从库直接取消采购，省下了一笔真金白银的云资源账单。

同时缓冲池命中率从活动前的 88.4% 回升到 99.6%，`Created_tmp_disk_tables` 峰值几乎归零。这意味着不仅单接口变快了，整个数据库实例给其他写入和结算链路腾出了充足的 IO 与连接余量。

| 核心指标 | 改写前 | 改写后 | 优化倍数 | 评估结果 |
| --- | --- | --- | --- | --- |
| 接口平均耗时 | 3810 ms | 46 ms | 82.8 倍 | 远超目标 |
| 接口 P99 耗时 | 3820 ms | 118 ms | 32.4 倍 | 稳定达标 |
| 单 SQL 扫描行数 | 3.20M | 18K | 177.8 倍 | 消除放大 |
| 主库 CPU 峰值 | 94% | 31% | 降 63 个百分点 | 余量充足 |

### 7.2 索引维护与写放大控制

为了配合改写，我们新增了两条联合索引：`price_change_log(sku_id, state, changed_at)` 和 `sku_stock(sku_id, available_qty)`。加完索引后写入延迟略有上升，但每次写入只多维护 2 棵 B+ 树。

我要求团队在评审新索引时一并评估写放大：单表索引原则上不超过 6 个，且把高频更新列放在联合索引尾部，避免页分裂过于频繁。上线两周观测写入 P99 只涨了 1.2 毫秒，完全可接受。

### 7.3 回滚预案与版本开关

SQL 改写并不是一提交就立刻覆盖线上。我在数据访问层加了动态脚本版本开关，通过配置中心按商户维度控制新旧 SQL 比例，先放 10% 流量跑 1 小时核对业务对账无误，再逐步切到 100%。

同时保留一条基于慢日志告警的自动熔断脚本：一旦新 SQL 的慢查询比例超过 0.2%，立刻切回旧版本并通知研发排查，避免因为参数分布变化触发执行计划跑偏。

```json
{
  "query_rewrite_gray": {
    "feature": "product_list_v2",
    "enabled": true,
    "canary_percent": 10,
    "metrics": {
      "p99_ms_threshold": 180,
      "slow_query_ratio_limit": 0.002,
      "rows_examined_limit": 5000
    },
    "auto_rollback": {
      "window_sec": 120,
      "min_samples": 200,
      "on_breach": "switch_to_legacy_sql"
    }
  }
}
```

```yaml
# sql_review_gate.yaml - SQL 上线审核与风控配置
queries:
  - id: product_list_v2
    legacy_version: v1
    candidate_version: v2
    equivalence_test: required
    explain_analyze_max_loops: 10
    forbid_patterns:
      - "DEPENDENT SUBQUERY"
      - "Using filesort"
    canary_schedule:
      - { percent: 10, duration_min: 60 }
      - { percent: 50, duration_min: 120 }
      - { percent: 100, duration_min: 0 }
```

## 八、六个高频坑与检查清单

### 8.1 六个高频坑避坑表

很多相关子查询改完依然慢，甚至结果出错，基本都踩中了下面六类问题。

| 序号 | 高频改写坑点 | 典型现象 | 根因分析 | 正确规避做法 |
| --- | --- | --- | --- | --- |
| 1 | `NOT IN` 遇 NULL | 结果集意外为空 | SQL 三值逻辑未知传播 | 改用 `NOT EXISTS` 或 `LEFT JOIN IS NULL` |
| 2 | 一对多 JOIN 膨胀 | 列表出现重复主键 | 子查询未按关联键聚合 | 先派生表分组或用窗口函数去重 |
| 3 | 隐式转换破索引 | 改写后仍全表扫描 | 类型不一致或列套函数 | 对齐字段类型，条件左置列名 |
| 4 | 派生表物化溢盘 | 并发高时临时表暴涨 | 子查询过滤范围过宽 | 下推时间与状态条件再物化 |
| 5 | 漏掉排序与分页下推 | 改写后内存排序 OOM | 在子查询外全量排完再 `LIMIT` | 延迟关联先取 20 条主键再回表 |
| 6 | 只测小表不压大表 | 预发飞快上线变慢 | 样本量小导致优化器选错 | 用近似生产数据跑 `EXPLAIN ANALYZE` |

### 8.2 上线前完整检查清单

任何慢 SQL 改写提交到生产前，我都会对着这张清单逐条确认，缺一项就不放行。

| 检查项 | 执行动作 | 通过标准 | 评审角色 |
| --- | --- | --- | --- |
| 等价性验证 | 跑边界数据自动化比对脚本 | 行数与哈希 100% 一致 | 业务研发 |
| 执行计划复核 | 检查 `EXPLAIN ANALYZE` 输出 | 无 `DEPENDENT SUBQUERY`，`loops` 合理 | DBA |
| 索引覆盖评估 | 核对新增联合索引页数与写放大 | 单表索引不超 6 个，写入延迟涨 < 2 ms | DBA |
| 原子性与隔离 | 确认改写 SQL 是否在事务内 | 未扩大事务持锁范围与锁等待 | 后端研发 |
| 压测与慢日志 | 800 万行快照 + 50% 流量演练 | P99 < 150 ms，慢查询率 < 0.1% | 测试与 SRE |
| 灰度与回滚 | 演练开关切回旧 SQL | 10 秒内生效且业务对账无差异 | 发布负责人 |

### 8.3 持续治理的工程闭环

这次大促事故之后，我在研发流程里加了一道硬门禁：任何包含相关子查询的 CR 合并请求，CI 都会自动拦截并要求贴出 `EXPLAIN ANALYZE` 截图。同时把慢查询日志阈值从 1 秒调低到 200 毫秒，提前发现爬坡苗头。

回头看，消除相关子查询并不是刻意追求“把 SQL 写得多么花哨”，而是让数据库按集合思维一次性算完。把执行计划看透、把等价性测实、把小流量灰度做稳，几百万行表上的查询同样可以轻盈高效。
