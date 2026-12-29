# MySQL 半连接优化实战：IN 子查询改写与物化

> 一条看似普通的 `WHERE id IN (SELECT order_id FROM ...)`，在高并发夜里把主库连接数顶到了 1,800。
> 很多人只记住“IN 比 EXISTS 快”这句过时的口诀，却不知道 MySQL 8.0 早已把这类查询交给半连接优化器统一改写。
> 本文结合我在核心订单库处理 6,500 万行大表的实操记录，拆解六种半连接策略、物化表自动索引、EXPLAIN 关键信号与改写取舍。

## 一、一条 IN 子查询拖垮核心订单库

去年 8 月的一次大促预热，订单对账接口在晚上九点突然出现大面积超时。我登录主库执行 `SHOW PROCESSLIST`，发现同一个 SQL 堆了 340 多个执行态线程。

慢查询日志里那条语句结构很简单：从 1,100 万行的对账明细表里，筛出 `order_id IN (SELECT id FROM orders WHERE merchant_id = ? AND status = 3)` 的记录。按直觉它只筛选单个商户的几万笔订单，不应该拖垮整个实例。

但 `EXPLAIN` 的结果让我愣住了：驱动表竟变成了 1,100 万行的明细表，`type=ALL`，`rows` 估算 9,800 万，`Extra` 出现了 `Using where; Select tables optimized away` 之外的 `FirstMatch` 标记，却因为统计信息陈旧把外层顺序扫满一遍。

那次故障让我重新系统梳理了 MySQL 半连接优化器的触发条件和改写规则。也让我意识到，优化 IN 子查询不能凭口诀，必须结合表的基数、索引覆盖度与优化器开关逐项验证。

复盘当晚的处理过程，其实走了不少弯路。起初值班同学以为是明细表缺索引，临时建了一个单列索引，结果写入放大让从库延迟冲到了 40 秒，最后不得不先回滚索引变更，改用限流加连接数临时封顶止血。

压测复现时我注意到一个规律：故障语句的子查询结果集并不是固定大小。商户越大，子查询命中的订单从两千到六万不等，优化器按平均基数估算成本，一到大商户就选了糟糕的驱动顺序。

因此后续治理从不试图靠一条固定索引包治百病，而是先把查询拆成按商户规模分档的模板，再用执行计划回归脚本固定验证，确保小商户、中商户和大商户三类数据量都能走对路径。

| 排查阶段 | 原执行计划表现 | 暴露问题 | 处置动作 |
|---|---|---|---|
| 故障现场 | 驱动表选错，全表扫明细 | 优化器低估过滤后行数 | 先杀慢线程并限流保护 |
| 统计更新后 | 恢复走索引但仍有回表 | 子查询列缺少联合覆盖 | 补 `(merchant_id,status,id)` |
| 改写 EXISTS | 外层订单先过滤，内层探测 | 需确认内层索引可用 | 用 EXPLAIN ANALYZE 验证 |
| 最终稳定态 | 物化加自动索引命中 | 消除重复探测开销 | 固化提示与监控阈值 |

## 二、半连接优化器内部执行机制

理解半连接，先要区分“普通 IN 子查询”和“可优化为半连接的 IN 子查询”。只有当子查询不依赖外层、且外层与内层之间存在等值关联条件时，MySQL 优化器才会把它从嵌套循环改写成半连接语义。

所谓半连接，就是对外层每一行，只关心内层是否存在至少一条匹配记录，而不关心匹配了几条。传统嵌套循环会对每一条外层记录重复执行子查询，半连接则尝试把整批匹配一次性完成。

但半连接并不一定能被触发。如果子查询里出现 `LIMIT`、`UNION` 内部带 `ORDER BY`、或者引用了外层列变成相关子查询，优化器就会放弃半连接改写，退回逐行执行。排查看到 `SUBQUERY` 标签时，我第一件事就是检查子查询有没有这些阻断结构。

另外，半连接优化受代价模型驱动。优化器会先做一次快速枚举，再根据 `optimizer_search_depth` 截断搜索空间。多表关联时如果把搜索深度调得过高，单条 SQL 的硬解析时间会明显上升，线上常见表现就是大量线程卡在 `statistics` 阶段。

### 2.1 半连接的六种执行策略

MySQL 8.0 会在优化阶段评估多种半连接执行策略，并依据代价模型选出预计成本最低的一种。六种主流策略各有适用边界，我常用的对比表如下。

| 策略名称 | 核心思路 | 典型触发条件 | 潜在风险 |
|---|---|---|---|
| TablePullout | 子查询仅主键/唯一键，合并两表 | 子查询只取唯一键且无聚合 | 产生重复行需去重 |
| FirstMatch | 外层逐行探测内层，命中即止 | 内层关联列有普通索引 | 外层过滤性差时开销大 |
| LooseScan | 按内层索引分组顺序去重扫描 | 内层分组列在最左前缀 | 只对特定索引形态有效 |
| MaterializeLookup | 物化子查询结果，自动建索引 | 内层结果集较小、无现成索引 | 临时表写内存或磁盘 |
| MaterializeScan | 先物化再按顺序与内层连接 | 内层扫描代价高于物化代价 | 大结果集触发落盘 |
| DuplicateWeedout | 临时表存外层主键去重 | 其他策略都不可用时的兜底 | 临时表开销与锁竞争 |

在我处理的订单库案例里，原 SQL 的子查询返回约 4.2 万行，且没有独立索引支撑外层探测。优化器于是选择了 `FirstMatch` 配合全表扫描明细表，却误判了驱动表方向。

```mermaid
flowchart TD
    A[原始 IN 子查询] --> B{是否关联型半连接}
    B -- 否 --> C[按普通子查询执行]
    B -- 是 --> D[计算候选策略代价]
    D --> E{存在唯一键可合并?}
    E -- 是 --> F[TablePullout]
    E -- 否 --> G{内层有可用索引?}
    G -- 是 --> H[FirstMatch 或 LooseScan]
    G -- 否 --> I{Materialize 成本更低?}
    I -- 是 --> J[MaterializeLookup/Scan]
    I -- 否 --> K[DuplicateWeedout 兜底]
```

### 2.2 物化表构建与自动索引

物化策略的本质是先把子查询结果写进一张内存临时表，MySQL 8.0 会自动为物化表生成 `auto_key` 索引。当内层结果行数降到几千到几万之间时，物化往往比重复探测更快。

但物化不是万能药。一旦子查询结果超过 `tmp_table_size` 与 `max_heap_table_size` 的上限，临时表就会被转换成 MyISAM 风格的磁盘表，执行耗时和服务端磁盘 IO 都会骤增。

复现这个现象的语句非常典型。我第一次复测时，把 `merchant_id` 范围扩大后，执行时间从 120 毫秒直接跳到了 4.7 秒。

```sql
-- 原始慢查询：子查询结果在 4 万到 80 万之间摇摆
SELECT COUNT(*)
FROM reconciliation_items r
WHERE r.order_id IN (
  SELECT o.id
  FROM orders o
  WHERE o.merchant_id = 20481
    AND o.status = 3
    AND o.created_at >= '2026-08-01'
);

-- 替换阶段条件可以看到物化落盘差异
SELECT COUNT(*)
FROM reconciliation_items r
WHERE r.order_id IN (
  SELECT o.id FROM orders o WHERE o.merchant_id = 20481 AND o.status = 3
);
```

## 三、策略开关与 EXPLAIN 关键信号

遇到半连接走偏时，不要急着改 SQL。先看 `optimizer_switch` 和 `EXPLAIN FORMAT=JSON`，多数情况下只需要确认三个字段：`semijoin_strategy`、`materialized_from_subquery` 以及表访问类型 `type`。

### 3.1 优化开关与执行计划解读

线上默认 `optimizer_switch` 通常开着全部半连接策略。排查问题时我会先导出全局和会话级变量，再用 `EXPLAIN FORMAT=JSON` 查看精确代价，不要只盯着传统表格输出里的 `Extra`。

```bash
mysql -e "SELECT @@version, @@optimizer_switch\\G"
mysql -e "EXPLAIN FORMAT=JSON SELECT r.id FROM recon_items r
  WHERE r.order_id IN (SELECT o.id FROM orders o WHERE o.merchant_id=20481 AND o.status=3)\\G" > plan.json
mysql -e "SHOW WARNINGS;"
```

需要留意一个陷阱：`SHOW WARNINGS` 会显示优化器改写后的 SQL。如果看到 `select` 被改成了半连接形式，能确认改写已生效；如果看到它仍然是 `IN (select ...)` 原样，说明条件不满足半连接前置要求。

在复杂语句上，我还会打开 `optimizer_trace` 只看 `considered_execution_plans` 和 `chosen_range_access_summary` 两段。完整 trace 动辄上千行，但这两个节点足够看清优化器为什么放弃了物化而选择了全表 FirstMatch。

解析 JSON 执行计划时，我重点盯四个字段：访问类型是否为 `ALL` 或 `index`、预估扫描行数是否与实际放大十倍以上、是否出现 `Using temporary; Using filesort`，以及物化子查询里的 `rows_estimate` 是否和真实结果差得离谱。

### 3.2 警惕自动索引伪命中

很多人看到 JSON 里出现 `auto_key` 就以为稳了，但我踩过两次“命中了自动索引却更慢”的坑。原因在于临时表没有原始表统计信息，优化器对行数估算可能偏差三倍以上。

还有一类更隐蔽的情况：物化表上的 `auto_key` 只对等值连接列有效，如果外层条件本身是范围扫描，物化完成后仍可能走嵌套循环探测，导致建表开销白白付出。遇到这种语句，我会对比 `MaterializeScan` 与 `MaterializeLookup` 的实际耗时差。

排查时可以顺带检查 `Last_query_cost` 与 `Handler_read_next` 的增长量。如果单次执行消耗的 `Handler_read_next` 超过十万，基本可以断定某张表做了大规模回表或重复探测，需要立刻回看访问路径。

有一次 12 万行子查询触发物化，`auto_key` 确实建好了，但外层结果又被 `DuplicateWeedout` 二次去重。两个临时表叠加后内存占用翻倍，`Created_tmp_disk_tables` 指标瞬间上涨 14%。

放一个典型慢查询作为对照：

```sql
-- 表面走了 auto_key，实际上外层又与宽表做多对多去重
SELECT p.merchant_id, COUNT(*)
FROM merchants m
JOIN orders o ON o.merchant_id = m.id
WHERE o.id IN (
  SELECT r.order_id FROM recon_items r
  WHERE r.settle_date = '2026-08-15' AND r.diff_cents > 0
)
GROUP BY p.merchant_id;
```

## 四、物化改写与自动索引对比实践

当发现半连接策略走偏时，我通常有三种可控手段：调整表统计信息、用查询提示固定策略、或者手工改写 SQL。三种手段在线上可维护性完全不同。

### 4.1 物化改写前后 SQL 对比

手工物化的做法是把 `IN` 子查询改写成派生表并显式去重，让外层与物化表按主键连接。为了控制物化规模，我会把子查询的过滤列尽量收窄，避免把 `SELECT *` 带进物化表。

```sql
-- 手工物化改写：显式 DISTINCT 便于优化器选 MaterializeLookup
SELECT COUNT(*)
FROM reconciliation_items r
JOIN (
  SELECT DISTINCT o.id AS order_id
  FROM orders o
  WHERE o.merchant_id = 20481
    AND o.status = 3
    AND o.created_at >= '2026-08-01'
) s ON s.order_id = r.order_id;

-- 若希望保持第一执行策略，可在会话级别临时关闭不合适策略
SET SESSION optimizer_switch = 'semijoin=on,firstmatch=off,materialization=on';
```

实测下来，在 `reconciliation_items(order_id)` 有索引、子查询返回 4.2 万行的场景里，显式物化让执行计划稳定选到 `MaterializeLookup`，耗时从 1.84 秒降到 63 毫秒。

### 4.2 提示语法与版本兼容性

提示语法与版本兼容性这一节，我踩过最尴尬的一次是测试集群是 8.0.28，而部分只读报表节点还停留在 8.0.12。提示不报错但也没生效，导致排查时误以为物化已经固定下来。

我的做法是把版本校验写进上线检查脚本，同时给核心报表 SQL 准备两套等价写法：新版本用提示固定策略，旧版本直接使用显式派生表物化。两套写法在同一份慢查询回归集上都要达到延迟阈值才算通过。

| 参数或提示 | 生效范围 | 推荐用法 | 兼容版本 |
|---|---|---|---|
| `semijoin=on` | 会话或全局开关 | 保持开启，按需关闭单策略 | 5.6 及以上 |
| `firstmatch/matlookup` | 策略级开关 | 排查时用于 A/B 验证 | 5.6 及以上 |
| `/*+ SEMIJOIN(MATERIALIZATION) */` | 单条 SQL 提示 | 核心接口定向固化策略 | 8.0.16 及以上 |
| `optimizer_search_depth` | 全局连接搜索深度 | 大表关联保持默认或 8 | 全版本可用 |
| `tmp_table_size` | 会话内临时表上限 | 与内存上限协调设置 | 全版本可用 |

## 五、高选择性场景下的 EXISTS 改写

如果子查询按条件过滤后只剩几十到几百行，而且外层过滤性也很高，物化反而显得笨重。这时候把 `IN` 改写成 `EXISTS` 往往更贴近直观逻辑，也能让外层表先走主索引收缩。

### 5.1 大表对子查询选 EXISTS

在订单库中，我需要查某个商户最近 24 小时内变化过的 120 条订单，是否已经生成对账明细。这种高选择性单据查询，用 `EXISTS` 后执行计划非常干净：先按 `orders` 主键区间扫描，再逐条命中明细表索引。

```sql
SELECT o.id, o.amount_cents
FROM orders o
WHERE o.merchant_id = 20481
  AND o.created_at >= '2026-08-24 00:00:00'
  AND EXISTS (
    SELECT 1 FROM recon_items r
    WHERE r.order_id = o.id AND r.settle_date = '2026-08-24'
  );
```

注意这里内层必须存在以关联列 `order_id` 为前导的索引。一旦缺少 `(order_id, settle_date)` 索引，`EXISTS` 会退化成对外层每行做一次全表扫描，情况比原来的半连接还糟。

### 5.2 驱动表顺序翻转实测

同样是 `recon_items` 查 12 万条明细对应的订单是否存在，我用 `EXPLAIN ANALYZE` 对比了 `IN`、`EXISTS` 和 `INNER JOIN` 三种写法。

```text
-- IN 子查询（半连接 MaterializeLookup）
-> Inner hash join (s.order_id = r.order_id)  cost=18420 rows=120000
   -> Table scan on r  rows=118420  actual time=0.21..38.4

-- EXISTS 改写（外层订单先筛再探测明细）
-> Filter: exists(select #2)  actual time=0.09..74.2  rows=120000
   -> Index lookup on r using idx_order_date (order_id=o.id)  rows=1

-- INNER JOIN + DISTINCT（显式去重）
-> Hash aggregate  actual time=51.7..96.3  rows=120000
```

可以看到，当外层候选集很大时，半连接物化仍然最快；只有当外层先被强条件压缩到几百行时，`EXISTS` 才有延迟优势。这个边界不靠经验拍脑袋，必须看优化器估算的行数比值。

## 六、空值语义与反连接致命陷阱

实战中最坑半连接优化的，不是性能而是语义错误。三值逻辑碰上空值后，`NOT IN` 会让结果集在某天突然变成空集，而测试环境恰好没有 NULL 就完全复现不出来。

### 6.1 反连接遇空值返回空集

根本原因在于 `x NOT IN (1, 2, NULL)` 等价于 `x <> 1 AND x <> 2 AND x <> NULL`。由于 `x <> NULL` 结果是 `UNKNOWN`，整行过滤条件被判定为假，查询于是返回 0 行。

我的排查经验是：凡是对可能含 NULL 的列写 `NOT IN`，都必须先确认目标列有 `NOT NULL` 约束，或者改写为 `NOT EXISTS`。因为 `NOT EXISTS` 只判断是否存在匹配行，天然不受无关空值污染。

```sql
-- 危险写法：若 excluded_order_id 存在 NULL，整个查询返回 0 行
SELECT id FROM orders
WHERE id NOT IN (SELECT excluded_order_id FROM reconciliation_bans);

-- 安全写法一：使用 NOT EXISTS 反连接
SELECT o.id FROM orders o
WHERE NOT EXISTS (
  SELECT 1 FROM reconciliation_bans b
  WHERE b.excluded_order_id = o.id
);

-- 安全写法二：显式过滤 NULL 并确认走反连接优化
SELECT id FROM orders
WHERE id NOT IN (
  SELECT excluded_order_id FROM reconciliation_bans
  WHERE excluded_order_id IS NOT NULL
);
```

### 6.2 反连接改写为左连接

有些老版本或复杂视图下，优化器对 `NOT EXISTS` 也会退化成嵌套循环。此时可以改写为 `LEFT JOIN ... WHERE 右表主键 IS NULL`，并在右表连接列建立索引。

| 写法 | 空值安全 | 索引要求 | 执行策略倾向 |
|---|---|---|---|
| `IN` | 安全 | 内层关联列需索引或物化 | Materialize / FirstMatch |
| `NOT IN` | 存在 NULL 时失稳 | 需 `IS NOT NULL` 配合 | 易退化为子查询扫描 |
| `EXISTS` | 安全 | 内层关联列需索引 | FirstMatch 短路探测 |
| `NOT EXISTS` | 安全 | 内层关联列需索引 | 反连接优化 |
| `LEFT JOIN ... IS NULL` | 安全 | 右表关联列需索引 | 外连接去空 |

## 七、线上慢查询治理与压测数据

确认改写方案后，我在测试库造了 600 万订单、1,100 万对账明细的镜像环境，用同一批商户 ID 做回放。对比原 `IN`、物化派生表、`EXISTS` 三种版本，结论非常清晰。

```python
import pymysql, time

def bench(sql: str, merchant_ids: list[int], rounds: int = 20) -> float:
    conn = pymysql.connect(host="127.0.0.1", user="bench", password="bench",
                           database="recon_test", autocommit=True)
    cur = conn.cursor()
    latencies = []
    for mid in merchant_ids[:rounds]:
        t0 = time.perf_counter()
        cur.execute(sql, (mid, 3, "2026-08-01"))
        cur.fetchall()
        latencies.append((time.perf_counter() - t0) * 1000)
    conn.close()
    latencies.sort()
    return latencies[int(len(latencies) * 0.95)]
```

压测结果里，原 SQL 的 P95 高达 4,180 毫秒，主要耗时浪费在临时表反复落盘；手工物化后降到 74 毫秒；高选择性单商户场景下 `EXISTS` 最稳，P95 只有 22 毫秒。上线后主库慢查询条数从每小时 210 条降到 3 条以内，连接数峰值下降 60%。

我把这次压测数据整理成了上线前后的对照，并同步给 DBA 团队更新基线与告警阈值。

压测过程中还发现了行锁方面的附带收益。原来大批量对账查询在临时表落盘时会频繁争用内部临时表锁，配合 `performance_schema` 观察到 `wait/io/file` 等待占比高达 46%。改写物化后这部分等待降到了 5% 以下，业务高峰期的锁等待超时告警也基本消失。

参数层面我只动了两个值：把 `optimizer_search_depth` 固定为 8，避免复杂关联时优化器枚举耗时不稳定；把单会话 `tmp_table_size` 从 16MB 提到 64MB，确保 4 万行左右的物化结果留在内存。改动后连续观察了两周，没有出现内存抖动。

| 场景与方案 | P95 延迟 | 扫描行数 | 临时表落盘 | 结论 |
|---|---|---|---|---|
| 大商户原 IN 半连接 | 4,180 ms | 约 980 万 | 高 | 必须改写 |
| 大商户手工物化派生表 | 74 ms | 约 5.2 万 | 无 | 推荐方案 |
| 单商户高选择性 IN | 96 ms | 约 3.8 万 | 低 | 可接受 |
| 单商户高选择性 EXISTS | 22 ms | 约 410 | 无 | 最优方案 |
| 含索引调优后的原 IN | 58 ms | 约 2.6 万 | 无 | 可回退基线 |

## 八、六个高频坑与上线前检查清单

半连接优化看似只是换个写法，实际上牵扯统计信息、索引前导列、空值语义和版本差异。下面这六个坑，是我和团队在做慢查询治理时交过的学费。

### 8.1 六个高频踩坑复盘

| 坑位编号 | 典型症状 | 根本原因 | 正确做法 |
|---|---|---|---|
| 坑一 | 加了子查询反而更慢 | 外层千万行走了 FirstMatch | 检查驱动表与预估行数 |
| 坑二 | 某天查询突然返回空集 | `NOT IN` 子查询含 NULL | 改用 `NOT EXISTS` |
| 坑三 | 物化后磁盘 IO 飙升 | 结果集超过临时表上限 | 收窄子查询列与过滤范围 |
| 坑四 | 改写 EXISTS 仍全表扫描 | 关联列缺少索引前导列 | 补联合索引并验证 EXPLAIN |
| 坑五 | 提示语句线上不生效 | MySQL 版本低于 8.0.16 | 改用会话级开关或 SQL 改写 |
| 坑六 | 压测快但上线偶发抖动 | 统计信息过期导致选错方向 | 收紧大表自动分析阈值并定时抽样 |

### 8.2 上线前检查清单

| 检查项 | 验收标准 | 验证方法 |
|---|---|---|
| 执行计划稳定性 | 生产数据量下无全表扫描 | 用 `EXPLAIN ANALYZE` 回放真实参数 |
| 索引覆盖度 | 内层关联列与过滤列联合覆盖 | 核对 `possible_keys` 与 `key` |
| 空值语义核对 | 所有反连接对 NULL 安全 | 造含 NULL 数据回归测试 |
| 临时表水位 | 物化峰值不触发磁盘落盘 | 监控 `Created_tmp_disk_tables` |
| 参数开关兼容 | 目标版本支持提示或降级 | 预发同版本执行 `SHOW WARNINGS` |
| 慢查询基线 | P95 符合治理目标且可告警 | 压测报告归档并接入监控 |
| 回滚路径 | 保留原 SQL 与开关切换方式 | 灰度切流 5% 到 100% 演练 |

这次半连接治理最大的收获，是让我彻底放弃“背口诀调 SQL”的习惯。只要把优化器策略、统计信息、索引结构与 NULL 语义放在同一张决策表里核对，绝大多数看似诡异的慢查询都会原形毕露。
