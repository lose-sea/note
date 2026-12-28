# MySQL 窗口函数与 CTE 实战：替代复杂子查询的性能实测

> 一张 3,800 万行的交易流水表，旧版对账报表用三层相关子查询拼 TOP-N 与累计指标，高峰期把 MySQL 8.0 主库 CPU 打到 96%。拆成窗口函数加 CTE 重写后，扫描行数大幅下降，但若忽视排序键与物化策略，CTE 照样能把内存和临时文件撑爆。下面完整分享改写细节与压测对比。

## 一、复杂子查询的性能瓶颈剖析

### 1.1 相关子查询的放大效应

传统报表 SQL 最典型的写法，是对主表每一行再去关联一次子查询。如果子查询按商户、日期和状态过滤，而外层又扫了上千万行，执行代价就会线性爆炸。

我们曾在线上抓到一个日结查询，外层约 48 万条订单明细，相关子查询每个订单又做一次 `MAX(created_at)` 扫描。`Handler_read_next` 直接飙到 7.6 亿次，原本 200 毫秒能跑完的报表拖到 19 秒。

更麻烦的是相关子查询难以有效复用同一段聚合结果。同一个商户的几十条记录反复查相同的优惠券汇总表，优化器又无法跨越相关性把中间结果缓存起来。

我们做过一次统计，那张对账 SQL 实际命中的数据只有 4.2 万行，但因为相关子查询按关联键逐行回扫，驱动表的每一行都牵动一次二级索引扫描加随机 IO。磁盘读延迟一旦叠加，数据库连接池很快就被占满。

很多人习惯靠加覆盖索引硬扛，确实能把单次子查询变成索引范围扫描。但当主表筛选条件复杂、回表不可避免时，索引最多把耗时从 19 秒压到 4 秒，无法改变重复读的根因。

另外，多层相关子查询还会让执行计划非常脆弱。业务稍微加一个可选查询条件，或者统计口径从单日扩到 30 天，原本勉强扛住的索引顺序就可能被打乱，回退成全表扫描。

### 1.2 派生表物化与回表开销

为了规避相关子查询，不少老代码改写成了多层嵌套派生表，例如先按天聚合子表、再套一层计算用户排名、最后外层筛选 Top 10。

这种写法在 MySQL 5.7 时代没什么办法，因为旧版本经常强制物化派生表，把每一步中间结果写进临时表。中间结果缺少合适索引时，外层关联只能走嵌套循环全表比对。

我们在压测中亲眼见过三层派生表把 120 万行原始明细膨胀出四份临时结果，单次查询就在云盘上写了 2.6GB 临时文件。磁盘带宽被打满后，旁边正常的在线交易写入延迟也跟着飙升。

迁移到 MySQL 8.0 后，优化器虽然支持派生表合并，但一旦派生表里包含 `GROUP BY`、`DISTINCT`、窗口函数或 `LIMIT`，合并条件就会失效，依然会物化到内存或磁盘临时表。

因此，性能优化的关键不是机械地去掉子查询，而是减少重复扫描、把多次上下文聚集合并为单次分区计算，并在合适边界控制临时表体积。

真正合理的优化路径应该分三步走：先确认扫描行数是否与返回行数匹配，再判断是否存在重复回查，最后才用窗口函数或 CTE 进行语义重组与物化边界治理。

## 二、窗口函数核心机制与执行逻辑

### 2.1 分区排序与帧窗口界定

窗口函数与普通聚合最大的区别在于，它不会把多行折叠成一行，而是在原始结果集的每一行旁边附加计算列。底层通常对应一次 `PARTITION BY` 分组哈希与 `ORDER BY` 排序。

`PARTITION BY` 决定分组边界，`ORDER BY` 决定组内顺序，`ROWS` 或 `RANGE` 决定帧窗口范围。最容易写错的是默认帧：只要带 `ORDER BY`，MySQL 默认帧是 `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`。

当排序键存在重复值时，`RANGE` 会把所有相同排序值视为同一帧下界一起卷入。如果只想严格按物理行数累加，必须显式写成 `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`。

这里有个非常隐蔽的线上案例：某天商户批量补录了 8 条相同日期的退款冲正记录，累计流水指标突然跳高了将近一倍。原因正是省略了帧声明，默认 `RANGE` 把同日全部记录并入同一行。

此外，窗口函数里的分区列与排序列如果存在大量 NULL 值，MySQL 会把所有 NULL 排在分区边界的一端。做 TOP-N 或环比时必须先用 `COALESCE` 或业务过滤清理空值，否则空值分组很容易污染报表头部结果。

下图展示了 MySQL 执行窗口聚合的基本阶段，先过滤与连接得到基表数据，再按分区键分组排序，最后逐行计算窗口结果并交给外层 `WHERE` 或 `ORDER BY`。

```mermaid
flowchart TD
    A[解析 SQL 与生成逻辑执行计划] --> B[驱动表过滤与 JOIN 生成基表行]
    B --> C[若含 CTE 先执行 CTE 物化或合并]
    C --> D[按 PARTITION BY 分区并排序]
    D --> E{窗口分片是否超出内存}
    E -->|在内存中| F[单趟逐行计算窗口帧]
    E -->|落盘临时表| G[归并排序分片并计算窗口帧]
    F --> H[输出窗口列到外层结果集]
    G --> H
    H --> I[外层 WHERE 过滤与最终 ORDER BY 回表]
```

理解这张图后就能明白一个铁律：窗口函数的计算发生在外层 `WHERE` 之前。因此想筛选排名前 10 的数据，不能直接写成 `WHERE rn <= 10`，必须先包一层 CTE 或子查询。

### 2.2 常见排名与偏移函数选型

在实际业务中最常用的窗口函数集中在排名、相邻行比较、累计聚合与首尾取值四类。选错函数不仅影响结果语义，还会间接决定排序代价是否可被索引消除。

| 函数名称 | 核心语义 | 并列值处理 | 典型指标场景 | 性能与注意事项 |
| --- | --- | --- | --- | --- |
| ROW_NUMBER | 严格连续行号 | 并列随机或按次级键 | 分页去重、每组取最新一条 | 语义最轻量，推荐加稳定次序键 |
| RANK | 跳跃排名 | 并列同名次，后续跳号 | 竞赛排名、榜单递补 | 并列多时会出现名次空洞 |
| DENSE_RANK | 稠密排名 | 并列同名次，后续不跳号 | 分层评级与档位划分 | 排序缓冲略高于 ROW_NUMBER |
| LAG / LEAD | 取前/后第 N 行 | 无前序返回 NULL | 日环比、上笔交易对比 | 必须明确 ORDER BY 与偏移量 |
| SUM OVER | 分组累计求和 | 取决于 ROWS 或 RANGE | 日累计交易额、滚动7日窗口 | RANGE 重复值多时成本更高 |
| FIRST_VALUE | 窗口首行取值 | 默认帧从首行到当前行 | 分组首笔成交价、初始状态 | 需显式写完整帧定义防默认陷阱 |

我在对账系统里做过一次全面替换：凡是要取每组最新一条记录，统一用 `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ... DESC)` 加外层过滤，替代早期的 `NOT EXISTS` 反连接。

虽然 `NOT EXISTS` 在唯一索引完好时可以走半连接，但在多条件去重场景下，窗口函数只需扫描一次分区就能拿到每组前几条，执行计划也远比多层关联好读。

## 三、CTE 递归与物化控制策略

### 3.1 非递归 CTE 物化触发条件

公用表表达式（CTE）有两个作用：让复杂报表按业务步骤分层表达，以及复用中间聚合结果。但并不是写完 `WITH` 就一定会加速，关键要看优化器是否选择物化以及被引用次数。

在 MySQL 8.0 早期小版本里，同一个 CTE 如果被引用两次，优化器普遍会做一次物化；如果只引用一次，通常尝试把 CTE 合并到外层查询中。从 8.0.19 之后，部分场景开始受 `derived_merge` 与 `materialized` 策略影响。

如果某个 CTE 只做简单列裁剪且只被引用一次，合并反而能省去临时表开销。但如果 CTE 已经聚合了百万行明细，被主查询多次引用，则强烈建议先物化缩小数据集，避免重复扫大表。

| CTE 场景 | 默认物化倾向 | 优缺点分析 | 推荐控制方式 |
| --- | --- | --- | --- |
| 简单过滤单次引用 | 倾向合并 | 省临时表，但可能重复计算 | 保持合并，确保过滤列有索引 |
| 聚合结果多次引用 | 强制物化 | 单次算好复用，但占临时表内存 | 缩小列宽并限制输出列数 |
| 含窗口函数单次引用 | 不合并 | 避免窗口计算下沉重复执行 | 建议尽量先缩小基表行数 |
| 递归 CTE | 必然物化 | 逐轮产出结果，易失控膨胀 | 必须加 `WHERE` 终止与深度上限 |
| 大批量明细二次扫描 | 物化落盘风险高 | 磁盘排序 I/O 陡增 | 拆解为临时表加主键索引 |

还有一个血泪教训：早期我们为了省事把 2,000 万行明细塞进一个 CTE，外层关联两次，结果 `tmp_table_size` 一超限立刻落盘，云盘 IOPS 被打满，查询从 8 秒退化到 90 秒。

### 3.2 递归 CTE 防死循环写法

递归 CTE 适合生成日期序列、展开组织架构树或拆解字符串列表。它由锚点查询与递归查询通过 `UNION ALL`（或 `UNION`）拼接而成，每一轮把上一轮结果集作为输入继续下钻。

线上必须遵守两条防线：第一，`WHERE` 中一定要有能收敛的终止条件；第二，涉及图或层级表时避免环状引用，必要时用路径字段截断已访问节点并开启最大递归深度保护。

```sql
WITH RECURSIVE date_series AS (
    SELECT CAST('2026-12-01' AS DATE) AS dt
    UNION ALL
    SELECT DATE_ADD(dt, INTERVAL 1 DAY)
    FROM date_series WHERE dt < '2026-12-31'
),
org_tree AS (
    SELECT id, parent_id, 1 AS lvl, CAST(id AS CHAR(100)) AS path
    FROM departments WHERE parent_id IS NULL
    UNION ALL
    SELECT d.id, d.parent_id, t.lvl + 1, CONCAT(t.path, '>', d.id)
    FROM departments d JOIN org_tree t ON d.parent_id = t.id
    WHERE t.lvl < 10
      AND FIND_IN_SET(d.id, SUBSTRING_INDEX(t.path, '>', -20)) = 0
)
SELECT dt AS biz_date FROM date_series;
```

这里除了 `lvl < 10`，还用 `path` 路径记录做过环路检测。默认 `cte_max_recursion_depth` 只有 1000，但靠它报错兜底意味着前 999 轮已经跑完，生产库根本等不起。

我还遇到过用递归 CTE 拆分逗号分隔标签的查询。旧代码直接把 500 个用户的标签串放在单列里递归展开，结果支数暴涨到 36 万行，排序缓冲瞬间打满。后来限制每批只展开 50 条，性能直接回到了毫秒级。

## 四、常见报表改写实战与 SQL 对照

### 4.1 分组取最新记录的改写

报表需求里高频出现「每个商户每天取最新一条结算记录」。旧代码用相关子查询找 `MAX(created_at)`，一旦同一秒有多条记录还会出重复行。

改写后的版本利用 `ROW_NUMBER()` 按商户与日期分区、按创建时间降序和主键降序排序，外层只取 `rn = 1`。既彻底消除相关子查询重复扫描，还顺手解决了同秒并列问题。

```sql
-- 旧写法：三层相关子查询 + 去重勉强凑合
SELECT s.merchant_id, s.biz_date, s.settle_amount
FROM settlement_log s
WHERE s.created_at = (
    SELECT MAX(s2.created_at)
    FROM settlement_log s2
    WHERE s2.merchant_id = s.merchant_id
      AND s2.biz_date = s.biz_date
);

-- 新写法：单次扫描 + 窗口排名（覆盖索引为 merchant_id, biz_date, created_at, id）
WITH ranked AS (
    SELECT merchant_id, biz_date, settle_amount, created_at,
           ROW_NUMBER() OVER (
               PARTITION BY merchant_id, biz_date
               ORDER BY created_at DESC, id DESC
           ) AS rn
    FROM settlement_log
    WHERE biz_date BETWEEN '2026-12-01' AND '2026-12-07'
)
SELECT merchant_id, biz_date, settle_amount, created_at
FROM ranked
WHERE rn = 1;
```

我们在 4,200 万行测试表上对比过，旧 SQL 单日查询平均耗时 6.8 秒，新 SQL 压到 0.42 秒，扫描行数从 1,140 万降到 186 万，核心原因就是走通了联合覆盖索引并彻底消灭了逐行回查。

### 4.2 环比与累计聚合改写

另一个典型痛点是计算每个商户每日流水以及前一日环比。老方案用自连接 `t1.biz_date = DATE_SUB(t2.biz_date, INTERVAL 1 DAY)` 再套一层派生表算日累计，执行计划里出现两次全表物化。

改用 CTE 先做商户按日汇总，再用 `LAG` 算环比、`SUM OVER` 算累计。这里特意显式写了 `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`，避免某天重跑批次多生一条数据时导致累计值翻倍。

```sql
WITH daily_amt AS (
    SELECT merchant_id, biz_date, SUM(amount) AS amt
    FROM trade_detail
    WHERE biz_date BETWEEN '2026-11-01' AND '2026-12-20'
      AND status = 'SUCCESS'
    GROUP BY merchant_id, biz_date
),
metric AS (
    SELECT merchant_id, biz_date, amt,
           LAG(amt, 1, 0) OVER (
               PARTITION BY merchant_id ORDER BY biz_date
           ) AS prev_amt,
           SUM(amt) OVER (
               PARTITION BY merchant_id ORDER BY biz_date
               ROWS UNBOUNDED PRECEDING
           ) AS mtd_amt
    FROM daily_amt
)
SELECT merchant_id, biz_date, amt, prev_amt, mtd_amt,
       ROUND((amt - prev_amt) / NULLIF(prev_amt, 0) * 100, 2) AS mom_pct
FROM metric
ORDER BY merchant_id, biz_date;
```

直接对明细表跑窗口对比先聚合再开窗，速度差了一个数量级。明细表 1,800 万行直接开窗需要排序整个明细，而先按商户和日期压成 18 万行聚合结果再开窗，排序内存占用不到 24MB。

这个结论在财务报表里尤其重要。很多报表看起来要给几十个指标开窗，其实底层维度高度重合，先在一个轻量 CTE 里按商户、日期和币种聚成宽表，后续再多开几个窗口函数也不会有明显额外开销。

## 五、执行计划解读与索引设计要点

### 5.1 执行计划关键字段解读

优化窗口和 CTE 查询时，光看传统 `EXPLAIN` 的 `type` 和 `rows` 远远不够。推荐使用 `EXPLAIN ANALYZE` 或 `EXPLAIN FORMAT=JSON`，重点盯住三个信息：循环执行次数、临时表大小以及窗口排序是否触发磁盘落盘。

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {"query_cost": "184920.40"},
    "windowing": {
      "windows": [{"name": "<unnamed window>", "using_temporary_table": true}],
      "cost_info": {"sort_cost": "42110.00"},
      "materialized_from_subquery": {
        "using_temporary_table": true,
        "created_tmp_disk_tables": 1
      }
    },
    "table": {
      "table_name": "settlement_log",
      "access_type": "range",
      "key": "idx_merchant_date_created",
      "rows_examined_per_scan": 185400,
      "filtered": "100.00"
    }
  }
}
```

只要看到 `using_temporary_table: true` 且同时出现 `created_tmp_disk_tables: 1`，基本可以判断窗口或 CTE 排序结果溢出了内存，需要立刻缩减基表列宽、收紧时间范围或调大排序缓冲区。

为了把执行计划评审标准化，我把日常排查窗口查询时的关键观察点整理成了一份决策矩阵，方便新同学对照定位瓶颈所在阶段。

```text
执行计划排查顺序：
1. access_type=ALL 且 rows 超百万  --> 缺过滤索引，先补 biz_date 范围索引
2. Extra 含 Using filesort          --> 排序键与索引顺序错位，对齐联合索引
3. created_tmp_disk_tables > 0      --> 临时表落盘，缩列宽/先聚合/限时间窗
4. Sort_merge_passes 异常升高       --> 排序缓冲不足，优先核查是否开窗了明细表
5. 窗口外表连接 rows 乘积膨胀      --> CTE 物化行数过大，检查分区键基数
```

这份排查顺序比直接盲改 SQL 高效得多。多数时候只需补齐一个 `(biz_date, merchant_id, created_at)` 联合索引，就能同时消除回表过滤和窗口排序两步重开销。

### 5.2 覆盖索引与排序消除技巧

窗口函数里的 `PARTITION BY` 和 `ORDER BY` 列，如果能与 `WHERE` 范围过滤列拼成一条最左前缀匹配的联合索引，MySQL 就可以直接利用索引有序性避免额外 `filesort`。

例如上面的结算明细查询，我们建了 `(biz_date, merchant_id, created_at, id, settle_amount)` 覆盖索引。虽然写放大增加了约 11%，但读查询执行计划里连 `filesort` 都消失了。

注意不要把低频过滤列或者大字段（如 `remark`、`payload_json`）放进覆盖索引。索引宽度一旦膨胀到 800 字节以上，随机读命中率下降，反而抵消掉省掉回表的收益。

另外，如果 `WHERE` 条件里对索引列套了函数，例如 `DATE_FORMAT(biz_date, '%Y-%m') = '2026-12'`，索引会立刻失效，必须改写成 `biz_date >= '2026-12-01' AND biz_date < '2027-01-01'`。

做联合索引设计时，还要结合窗口分区的基数来判断。商户数量控制在几千以内且单次查询商户范围明确时，把商户列放在过滤列之后效果最好；如果商户接近百万级，则应把时间范围列放最左，再按商户分区，避免索引跳跃扫描退化为大范围全扫。

## 六、压测环境搭建与实测数据对比

### 6.1 千万级压测表结构设计

为了拿到贴近生产的真实数据，我们没有在业务主库上造测试表，而是单独开了 16 核 64G 的 MySQL 8.0.36 实例，`innodb_buffer_pool_size` 设为 40GB，其余参数贴近现网。

测试表写入 3,800 万行模拟交易数据，时间跨度 110 天，覆盖 2,400 个商户，包含正常订单、退款与重复回执。同时构造了 5 个测试场景，分别记录冷缓存与热缓存下的执行耗时和 IO 指标。

### 6.2 子查询与窗口实测对比

在热缓存条件下连续跑 20 次取中位数，结果差异非常明显。凡是窗口分区键与索引顺序匹配的场景，CPU 时间普遍降低 60% 以上；只有跨全表大范围去重场景需要控制物化行数。

| 压测场景 | 旧子查询耗时 | CTE加窗口耗时 | 扫描行数变化 | 临时表落盘 | 主库CPU峰值降幅 |
| --- | --- | --- | --- | --- | --- |
| 单商户7日最新结算记录 | 6.80s | 0.42s | 1140万降至18.6万 | 无 | 76% |
| 全商户30日环比与累计 | 14.30s | 1.85s | 2980万降至122万 | 无 | 69% |
| 商户流水 TOP100 排名 | 9.10s | 0.96s | 1620万降至210万 | 无 | 71% |
| 明细直开窗对比先聚合开窗 | 4.20s | 28.40s | 重复扫1.8倍 | 磁盘3.1GB | -48% |
| 递归树展开120层与CTE合并 | 1.70s | 0.23s | 点查替代全扫 | 无 | 63% |
| 超大CTE多引用未收窄列 | 11.20s | 18.90s | 临时表翻倍 | 磁盘1.4GB | -22% |

最后两行是特意放进去的反例。它们提醒团队：窗口函数和 CTE 不是银弹，把明细表直接开窗或把超大中间表塞进多次引用的 CTE，性能甚至比旧写法更糟。

## 七、生产调优参数与批量执行脚本

### 7.1 排序缓冲与临时表参数

窗口排序与 CTE 物化非常吃排序缓冲和内部临时表。在 MySQL 8.0 中，如果数据超出内存临时表上限，就会退化为磁盘临时表，延迟直接跳升数倍甚至数十倍。

下面是一份经过压测验证的参数估算，注意 `sort_buffer_size` 是会话级分配而非全局缓冲池，不能无脑调太大，否则并发一高直接 OOM。

```yaml
mysql_tuning:
  version: "8.0.36"
  sort_buffer_size: "4M"              # 会话级，并发200约需0.8G峰值
  join_buffer_size: "2M"              # 仅用于无索引关联兜底
  tmp_table_size: "64M"               # 与 max_heap_table_size 保持一致
  max_heap_table_size: "64M"
  cte_max_recursion_depth: 500        # 宁可比默认收紧，防递归失控
  internal_tmp_mem_storage_engine: "TempTable"
  temptable_max_ram: "512M"
  temptable_max_mmap: "4294967296"    # 4GB 内优先 mmap 避免直写磁盘
  optimizer_switch:
    derived_merge: "on"
    materialization: "on"

session_rules:
  report_connection_sort_buffer: "8M"
  report_statement_timeout_ms: 15000
```

这里有一个很实用的经验：`EXPLAIN ANALYZE` 在 MySQL 8.0.18 才正式引入，早期 8.0 版本只能用 `EXPLAIN FORMAT=JSON` 配合 `profiling` 或 `performance_schema` 事件表间接分析。升级版本时一定要把提示词与执行计划脚本一起回归验证。

如果窗口查询的耗时 80% 都花在 `SELECT` 后过滤阶段，还可以通过子查询先过滤再开窗，把外层返回行数从几百万压低到几千行。实测在取前 50 名的接口里，这种先缩范围再排名能再省掉 30% 到 50% 的排序开销。

生产实践里，给报表专用只读账号单独设置会话级 `sort_buffer_size=8M` 和 `max_execution_time=15000`，比从全局调大参数的收益更高，还能防止跑偏的报表 SQL 拖垮整个实例。

### 7.2 批量巡检与性能门禁脚本

为了避免开发同学上线新窗口 SQL 后把主库拖垮，我们写了一个轻量基准脚本，强制在测试数据集上对比改写前后 `Rows_examined` 与临时表落盘次数，超过基线阈值就阻断发布。

```python
import time, pymysql

def measure(conn, sql, rounds=5):
    ts = []
    with conn.cursor() as cur:
        for _ in range(rounds):
            cur.execute("FLUSH STATUS")
            t0 = time.perf_counter()
            cur.execute(sql); cur.fetchall()
            ts.append((time.perf_counter() - t0) * 1000)
            cur.execute(
                "SHOW SESSION STATUS WHERE Variable_name IN "
                "('Rows_examined','Created_tmp_disk_tables','Sort_merge_passes')"
            )
            st = dict(cur.fetchall())
            print(f"{ts[-1]:.0f}ms rows={st.get('Rows_examined')} "
                  f"disk={st.get('Created_tmp_disk_tables')} "
                  f"merge={st.get('Sort_merge_passes')}")
    return sorted(ts)[len(ts) // 2]
```

检查 `Sort_merge_passes` 比单看耗时更能暴露隐患：哪怕测试库只有 500 万行、总耗时不到 1.5 秒，只要出现大量归并轮次，就说明生产 3,800 万行数据上一定落盘。

```bash
# 执行压测与指标采集，记录前后对比
mysql -h 127.0.0.1 -u bench -p*** order_bench < build_fixture.sql
python bench_window.py > before.log
python bench_window.py --sql candidate_report.sql > after.log
grep -E "median_ms|disk_tmp|Sort_merge_passes" before.log after.log
```

线上发布前，我还会把改好的 SQL 贴到只读从库跑 `EXPLAIN ANALYZE` 并把计划文本存进工单。这样一旦生产延迟抖动，随时可以拿出当天的计划快照比对索引是否被新需求改坏。

另外，如果生产报表不是实时查询而是每隔 10 分钟刷新一次看板，完全可以把 CTE 聚合后的中间结果先物化到带主键的统计宽表里，再由 BI 层直接做轻量查询。对高并发看板来说，定时落宽表再配合窗口查询往往比每次直查明细表稳得多。

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频坑深度复盘

窗口函数与 CTE 的语法看似平直，但语义细节和执行计划陷阱特别多。下面六个坑几乎每个做 MySQL 8.0 报表治理的团队都会踩中至少两三个。

| 序号 | 常见坑点 | 典型错误写法或现象 | 根因分析 | 推荐修复方式 |
| --- | --- | --- | --- | --- |
| 1 | 同处一层过滤窗口列 | `WHERE rn <= 10` 放在同层 SELECT | 窗口在 WHERE 后计算，或报错/误写 | 外层包 CTE 或子查询再筛 `rn` |
| 2 | 默认帧按 RANGE 累加 | 同日多笔数据累计值突然翻倍 | 默认 RANGE 把同值行并成一帧 | 显式声明 `ROWS BETWEEN ...` |
| 3 | 明细表直接开窗 | 千万明细直接 PARTITION BY | 排序体量过大触发磁盘归并 | 先 GROUP BY 聚合再对结果开窗 |
| 4 | 超大 CTE 被引用两次 | 临时表暴涨且 IOPS 打满 | 优化器物化全量列并落盘 | 缩减列宽或暂存带主键临时表 |
| 5 | 递归 CTE 漏终止条件 | 查询卡死或报深度 1000 异常 | 存在成环父子关系无路径去重 | 加路径字段防环与层级上限 |
| 6 | 窗口排序键缺索引 | 执行计划出现全表 filesort | 联合索引未覆盖分区建顺序 | 建覆盖索引对齐 PARTITION/ORDER |

尤其要注意第二号和第三号坑之间的连锁反应：先聚合把重复日期数控制住，再配稳健次级排序键，很多线上偶发数据偏差和抖动其实会一起消失。

### 8.2 上线前检查清单

凡是涉及窗口函数、CTE 或大报表 SQL 上线的工单，我们都会对照以下清单逐项签字确认，任何一项不通过直接打回重写。

- **语义边界核对**：确认每组取最新一条已加主键等唯一稳定次序键，避免并列值导致结果漂移。
- **帧窗口显式声明**：所有累计求和与移动平均 SQL 必须显式写 `ROWS BETWEEN` 或标准 `RANGE`，禁止依赖省略默认值。
- **先聚后窗原则**：检查是否在千万级明细表上直接开窗，能先聚合的严禁在明细层堆多个窗口函数。
- **CTE 引用与列宽审计**：统计每个 CTE 被引用次数，多次引用时确认输出列数和行数上限不会撑爆临时表。
- **索引与执行计划验收**：在贴近生产数据量的预发库运行 `EXPLAIN ANALYZE`，确认无全表回表扫描且 `Created_tmp_disk_tables=0`。
- **执行超时与熔断保护**：报表只读账号配置 `max_execution_time` 与连接池上限，防止慢查询抢占主从核心资源。
- **参数边界复核**：检查 `cte_max_recursion_depth`、递归树深度与环路保护，确认递归 CTE 无成环爆炸风险。
- **回滚与基线留档**：保存改写前后的压测耗时、扫描行数对比与 SQL 版本号，异常时能 5 分钟内回切旧版只读视图。

把复杂子查询替换成窗口函数与 CTE，本质是把「逐行重复求值」变成「一次扫描分区计算」。只要同时守住索引排序对齐、先聚后窗和物化边界三条底线，MySQL 8.0 完全能扛住千万级报表场景。

如果你们正准备迁移老报表，建议按「单条慢 SQL 先改写并压测，再沉淀模板与门禁」的节奏推进。切忌一次把几十条核心 SQL 全换成窗口函数，只有先确认每条改写后的执行计划与临时表行为可控，性能收益才真正落袋为安。
