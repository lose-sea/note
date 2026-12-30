# MySQL 8.0 直方图统计信息解析：等宽等高桶与数据倾斜基数估算

> 在关系型数据库查询优化中，数据倾斜往往导致基于均匀分布假设的基数估算严重失真，进而引发驱动表选错或索引路径退化。MySQL 8.0 原生引入列直方图统计信息，无需额外维护二级索引即可刻画列值的真实频次分布，为成本模型提供细粒度的选择率依据。

## 一、直方图统计的引入背景与核心价值

查询优化器在生成物理执行计划前，需要估算每个过滤谓词命中的行数，即基数估算（Cardinality Estimation）。若估算结果与实际分布偏差过大，多表连接顺序、连接算法以及全表扫描与索引扫描的成本比较均会发生误判。

### 1.1 传统索引统计信息的局限性

在 MySQL 5.7 及更早版本中，InnoDB 仅提供表级总行数估计与索引前缀的基数统计（Cardinality），即索引列去重值数量（NDV）的近似估算。

这类统计信息默认列值在去重集合内呈均匀分布，无法反映热门值集中出现或长尾值稀疏分布的倾斜特征。当某一状态码占据全表九成以上数据时，基于均匀分布计算出的等值选择率会远低于真实比例。

### 1.2 无索引列基数估算失真问题

为低基数或高倾斜列建立二级索引往往得不偿失，不仅会增加写入时的 B+Tree 维护开销与缓冲池占用，还会引入额外的回表成本。

然而，若查询条件恰好落在未建索引的过滤列上，优化器在缺乏统计信息时只能依赖硬编码的经验魔数（Magic Number），例如将等值过滤默认按固定比例估算，导致估算行数与真实数据量相差数个数量级。

```mermaid
flowchart TD
    A["SQL 过滤条件列"] --> B{"是否存在可用索引"}
    B -- "是" --> C["Index Dive 或索引统计估算"]
    B -- "否" --> D{"COLUMN_STATISTICS 是否有直方图"}
    D -- "是" --> E["按 Singleton 或 Equi-Height 桶估算选择率"]
    D -- "否" --> F["回退至默认启发式固定选择率"]
    C --> G["汇总生成执行计划成本"]
    E --> G
    F --> G
```

### 1.3 直方图与二级索引的适用边界

直方图本质上是持久化在数据字典中的列级统计元数据，本身不提供快速检索的数据结构，因此无法替代索引加速点查或范围扫描。

其核心定位是在不增加写放大和存储负担的前提下，辅助优化器做出更准确的连接顺序决策与全表扫描成本判断，尤其适用于低更新频率的维度字段、状态标志位与日期分布倾斜列。

## 二、等宽直方图的结构与桶分布原理

当指定列去重值的数量小于或等于设定的桶数量上限时，MySQL 8.0 优化器会构建等宽单值直方图（Singleton Histogram），每个桶精确对应一个独立键值及其累计出现比例。

### 2.1 单值桶的精确映射机制

在 Singleton 直方图中，每一个桶仅包含两个核心字段：键值本身（Value）以及截至当前键值的累计相对频率（Cumulative Frequency）。所有键值按对应排序规则（Collation）升序排列，相邻桶累计频率的差值即为该单个键值的精确占比。

由于不存在多个不同键值被合并到同一个区间的情况，优化器在处理等值查询或范围查询时，可以直接定位目标键值并获得接近精确的选择率。

以下 JSON 片段展示了系统视图 `information_schema.COLUMN_STATISTICS` 中典型的 Singleton 直方图元数据格式（数值为结构演示）：

```json
{
  "buckets": [
    [1, 0.05],
    [2, 0.85],
    [3, 0.98],
    [4, 1.0]
  ],
  "data-type": "int",
  "null-values": 0.0,
  "collation-id": 8,
  "last-updated": "2026-12-30 10:00:00.000000",
  "sampling-rate": 1.0,
  "histogram-type": "singleton",
  "number-of-buckets-specified": 16
}
```

### 2.2 累计频率与桶容量计算方式

在构建阶段，统计引擎会先剔除 NULL 值并单独记录空值占比（`null-values`），随后将非空数据按排序规则聚合为 `(value, frequency)` 序列。非空记录累计频率最终收敛至 `1.0 - null-values` 或按非空归一化后加上空值权重，具体由内部归一逻辑保证总和为 1。

为了直观理解各桶的占比拆解，下表以假设输入的总行数 100,000、空值率 0.02 为前提，演示 4 个状态码在 Singleton 直方图中的累计频率与单值基数推导过程：

| 状态键值 | 假设样本行数 | 单值绝对占比 | 非空累计频率 | 桶内结构表示 |
| --- | --- | --- | --- | --- |
| 10 | 5,000 | 0.05 | 0.0510 | `[10, 0.0510]` |
| 20 | 78,000 | 0.78 | 0.8469 | `[20, 0.8469]` |
| 30 | 12,000 | 0.12 | 0.9694 | `[30, 0.9694]` |
| 40 | 3,000 | 0.03 | 1.0000 | `[40, 1.0000]` |

从推导过程可见，即使状态 `20` 占据了 78% 的绝对数据量，单值桶仍能精准保留其 0.7959（`0.8469 - 0.0510`）的非空占比，彻底消除均匀分布假设带来的误差。

### 2.3 适用数据特征与存储开销分析

Singleton 直方图要求列去重基数（NDV）不超过用户指定的 `N BUCKETS` 参数（MySQL 8.0 允许范围通常为 1 至 1024，默认 100）。因此，它天然契合枚举类型、订单状态、业务渠道代码、地区编码等低基数高倾斜字段。

在存储开销方面，直方图以 JSON 格式保存于系统表 `mysql.column_stats` 中，并通过数据字典缓存常驻内存。单列 100 个桶的 JSON 体积通常仅数千字节，对字典缓存的影响几乎可以忽略，但若对超长字符串列建桶，截断前缀（默认前 42 字节）可能导致不同长串发生碰撞，进而影响单值桶合并精度。

## 三、等高直方图的结构与采样构建算法

当目标列的去重值数量超过允许的最大桶数时，单值一对一映射已无法容纳全部键值，MySQL 8.0 会自动切换为等高直方图（Equi-Height Histogram）。

### 3.1 等高桶的边界划分逻辑

Equi-Height 直方图的核心思想是保持每个桶包含的非空数据行数尽量相等（即桶高相近），而允许桶的值域跨度动态变化。数据分布越密集的区间，分配到的桶数量越多、值域越窄；分布越稀疏的长尾区间，值域跨度则明显拉宽。

与 Singleton 的二元组不同，Equi-Height 每个桶采用四元组结构 `[lower_bound, upper_bound, cumulative_frequency, num_distinct]`，分别记录桶内最小值、最大值、截至该桶的累计频率以及该桶内部包含的去重值个数。

以下 JSON 片段演示了一个包含 3 个桶的 Equi-Height 直方图存储结构（数值为演示构造）：

```json
{
  "buckets": [
    [100, 120, 0.33, 18],
    [121, 580, 0.67, 145],
    [581, 9900, 1.00, 820]
  ],
  "data-type": "int",
  "null-values": 0.0,
  "collation-id": 8,
  "last-updated": "2026-12-30 10:05:00.000000",
  "sampling-rate": 0.25,
  "histogram-type": "equi-height",
  "number-of-buckets-specified": 3
}
```

### 3.2 桶内去重基数与频率均值化

在单个等高桶内部，优化器依然缺乏更细粒度的分布信息，因此默认同一桶内的 `num_distinct` 个去重值呈局部均匀分布。基于该假设，落入某个特定桶的单个数值，其估算频率等于桶总频率除以桶内去重值数量。

尽管局部仍存在均匀化处理，但通过将数据倾斜最剧烈的区间切分为多个窄桶，全局基数误差已被有效压缩在单个桶的容量上限之内。

下面通过一段 Python 推导脚本，展示在假设的倾斜数值样本上如何按等高策略切分桶并估算单个键值的频率：

```python
def build_equi_height(sorted_vals, max_buckets):
    total = len(sorted_vals)
    target_size = total / max_buckets
    buckets, cur = [], []
    for i, v in enumerate(sorted_vals):
        cur.append(v)
        is_last = (i == total - 1)
        next_diff = not is_last and sorted_vals[i + 1] != v
        if is_last or (len(cur) >= target_size and next_diff):
            cum_freq = round((i + 1) / total, 4)
            buckets.append([cur[0], cur[-1], cum_freq, len(set(cur))])
            cur = []
    return buckets

sample = [1] * 50 + [2] * 30 + list(range(3, 23))
print(build_equi_height(sample, 4))
```

### 3.3 高频热值跨桶与截断效应

当某一个高频值本身出现的次数超过单个桶的目标容量时，等高切分算法不能强行把相同的键值拆散到两个相邻桶中。若强制拆分，将导致两个桶出现相同的上下边界，从而在等值定位时引发边界归属歧义。

MySQL 8.0 的实现在遇到相同键值连续跨过桶容量阈值时，会等待该相同键值全部结束再闭合当前桶。这会导致该热值独占一个超高桶（实际频率远高于均值），随后算法会依据剩余样本量与剩余桶额度动态重算后续桶的目标高度，以保持整体桶数受控。

## 四、优化器基数估算数学模型与边界推导

直方图在生成之后，由优化器的统计查询接口读取并转化为具体查询条件的选择率（Selectivity）。不同操作符对应的插值策略存在显著差异。

### 4.1 等值条件下的选择率计算公式

对于 `col = const` 等值谓词，优化器首先校验常量是否落在直方图的最外层边界内。若目标常量小于首桶下界或大于末桶上界，直方图在理想全量采样下直接返回极小选择率或 0；但在非全量采样模式下，可能会结合启发式下限做平滑兜底。

当常量命中 Singleton 桶时，直接取当前桶与前一桶的累计频率差值。当常量命中 Equi-Height 某一个桶 `[L, U, F_cum, NDV]` 时，由于桶内视作局部均匀，该桶区间频率 `F_bucket = F_cum - F_prev`，单个值的估算选择率为 `F_bucket / NDV`。

### 4.2 范围查询与跨桶插值估算

对于 `col > a`、`col < b` 或 `col BETWEEN a AND b` 等范围谓词，优化器会将跨过的完整中间桶的频率直接全额累加，仅对端点落入的边界桶执行线性插值。

以数值型或有序类型列为例，假设查询上界 `b` 落入桶 `[L, U]` 内部，则该边界桶被命中的比例按区间长度近似为 `(b - L) / (U - L)`，最终将该比例乘以桶频率 `F_bucket` 并入总选择率。对于字符串列，由于无法直接做数值减法，MySQL 内部会将前导字节映射为定长浮点数后再进行区间比例估算。

下表汇总了基于假设直方图数据（总非空率 0.95、空值率 0.05，某 Equi-Height 桶 `[100, 200, cum=0.45, prev_cum=0.25, ndv=50]`）下各类谓词的选择率推导过程：

| 查询谓词类型 | 选择率核心推导公式 | 假设输入参数 | 推导估算结果 |
| --- | --- | --- | --- |
| `col IS NULL` | `null_values` | `null_values = 0.05` | `0.0500` |
| `col = 120` | `(1 - null) * F_bucket / NDV` | `F_bucket = 0.20, NDV = 50` | `0.0038` |
| `col >= 100 AND col <= 150` | `(1 - null) * F_bucket * (150 - 100) / (200 - 100)` | `F_bucket = 0.20` | `0.0950` |
| `col > 200` | `(1 - null) * (1.0 - cum_freq)` | `cum_freq = 0.45` | `0.5225` |

### 4.3 空值比例与低频长尾修正逻辑

所有非空谓词（如 `=`、`<`、`>`、`BETWEEN`、`IN`）的原始非空选择率计算完毕后，必须统一乘以非空因子 `(1.0 - null-values)`，才能与表总行数相乘得到最终的估算行数。

以下代码通过 Python 演示了针对 Equi-Height 桶结构的等值查询与开闭区间范围查询选择率计算逻辑（仅用于算法推导演示）：

```python
def est_range(buckets, null_rate, low, high):
    sel, prev_cum = 0.0, 0.0
    for b_low, b_high, cum, ndv in buckets:
        freq = cum - prev_cum
        prev_cum = cum
        if high < b_low or low > b_high:
            continue
        if low <= b_low and high >= b_high:
            sel += freq
        else:
            span = max(b_high - b_low, 1)
            ol_low, ol_high = max(low, b_low), min(high, b_high)
            sel += freq * max(ol_high - ol_low, 0) / span
    return round(sel * (1.0 - null_rate), 6)

demo_buckets = [[10, 20, 0.4, 5], [21, 100, 1.0, 40]]
print("est_between_15_50:", est_range(demo_buckets, 0.1, 15, 50))
```

## 五、数据倾斜场景下的执行计划纠偏实践

在实际 SQL 调优中，单表过滤只是表层收益，直方图最大的价值在于修正多表 Join 时的连接顺序与连接方式选择。

### 5.1 多表关联驱动表选择反转机制

假设存在订单表 `orders`（100 万行）与明细表 `order_items`（500 万行），其中 `orders.region_id` 字段严重倾斜，值 `1` 占全表 85%，其余 99 个地区合计占 15%，且该列未建索引。

当执行 `SELECT ... FROM orders o JOIN order_items i ON o.id = i.order_id WHERE o.region_id = 1` 时，若无直方图，优化器按默认固定比例（如 10%）估算 `orders` 过滤后仅剩 10 万行，于是错误地选择全扫 `orders` 后高频驱动 `order_items` 走嵌套循环连接。

引入直方图后，优化器精准识别 `region_id = 1` 的选择率高达 0.85，预期过滤行数达 85 万行，此时成本模型会果断将连接方式切换为 Hash Join（MySQL 8.0.18+ 默认支持），或者在存在其他高选择性过滤条件时反转驱动表顺序。

### 5.2 倾斜列独立性假设边界

尽管直方图能准确反映单列分布，但优化器在面对多列组合条件（例如 `WHERE region_id = 1 AND status = 9`）时，仍然依赖条件独立性假设，即将各列估算出的选择率直接相乘：`P(A AND B) = P(A) * P(B)`。

如果两个过滤列在业务语义上存在强相关性（例如特定地区几乎全部对应某一固定状态），独立性相乘会低估真实命中行数。这种多列联合倾斜问题无法通过单个单列直方图彻底消除，需要配合组合索引或更高级的关联提示予以控制。

### 5.3 典型倾斜分布对比与计划验证

以下 SQL 展示了构造本地测试环境（仅作可复现功能演示）、采集列直方图并利用 `EXPLAIN FORMAT=TREE` 观测估算行数变化的完整操作流程：

```sql
CREATE TABLE t_skew_demo (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  region_id INT NOT NULL,
  payload VARCHAR(64)
);

-- 注入倾斜数据后再执行直方图采集
ANALYZE TABLE t_skew_demo
  UPDATE HISTOGRAM ON region_id WITH 32 BUCKETS;

EXPLAIN FORMAT=TREE
SELECT COUNT(*) FROM t_skew_demo WHERE region_id = 1;

SELECT SCHEMA_NAME, TABLE_NAME, COLUMN_NAME,
       JSON_EXTRACT(HISTOGRAM, '$.\"histogram-type\"') AS hist_type
FROM information_schema.COLUMN_STATISTICS
WHERE TABLE_NAME = 't_skew_demo';
```

通过对照采集直方图前后的执行计划输出树，可以清晰观察到 `rows=` 估算值的跳变过程（以下片段为假设 100 万行数据集下 85% 倾斜值的计划对比示意）：

```text
-- 无直方图时（默认按启发式 10% 选择率估算）
-> Aggregate: count(0)  (cost=101245.50 rows=1)
    -> Filter: (t_skew_demo.region_id = 1)  (cost=101245.50 rows=100000)
        -> Table scan on t_skew_demo  (cost=101245.50 rows=1000000)

-- 建立直方图后（准确识别 85% 高频倾斜，修正上层 Join 算子成本）
-> Aggregate: count(0)  (cost=101245.50 rows=1)
    -> Filter: (t_skew_demo.region_id = 1)  (cost=101245.50 rows=850000)
        -> Table scan on t_skew_demo  (cost=101245.50 rows=1000000)
```

## 六、直方图维护语法、采样与内存控制

MySQL 8.0 默认不会自动创建或随数据写入实时刷新直方图，所有直方图的生成、更新与销毁均需通过显式 DDL/维护语句或定时任务触发。

### 6.1 采样率与直方图内存配额机制

生成直方图时，Server 层会从存储引擎读取列值并在内存中构建采样集合。核心控制参数 `histogram_generation_max_mem_size` 规定了单次直方图生成允许消耗的最大内存上限（默认值为 20,000,000 字节，约 20 MB）。

当待统计表的预计全量数据内存占用超过该阈值时，MySQL 会自动降级为按固定比例采样。在 MySQL 8.0.19 及以上版本中，InnoDB 支持页级随机采样（Page Sampling），使得大模型表构建直方图无需全表扫描即可完成。

若将内存配额设得过小，采样率 `sampling-rate` 会显著下降，可能导致低频但关键的边界键值遗漏；若设得过大，大表并发采集时又可能引发全局内存峰值波动，因此需依据实例可用内存合理设定。

### 6.2 统计持久化与异步更新

执行 `ANALYZE TABLE tbl UPDATE HISTOGRAM ON col1, col2 WITH N BUCKETS` 时，系统会在生成完成后将直方图 JSON 写入持久化数据字典。从 MySQL 8.0.31 开始，引入了 `ANALYZE TABLE ... UPDATE HISTOGRAM ... USING DATA` 语法支持外部直方图导入，并且支持在特定场景下更灵活地管理统计信息。

需要注意，`ANALYZE TABLE` 会短暂请求元数据锁或产生密集 I/O。在业务高峰期对超大表执行高内存配额的直方图更新，建议在业务低峰期通过定时调度脚本分批执行，避免与核心 DML 争抢缓冲池与磁盘吞吐。

以下 YAML 配置片段展示了在容器化 MySQL 部署模板中预设直方图内存配额与统计信息持久化基线的典型写法：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-histogram-config
data:
  my.cnf: |
    [mysqld]
    histogram_generation_max_mem_size = 67108864
    innodb_stats_persistent = ON
    innodb_stats_auto_recalc = ON
    innodb_stats_persistent_sample_pages = 64
    optimizer_switch = "condition_fanout_filter=on"
```

### 6.3 只读节点与版本升级兼容细节

直方图定义与数据保存在系统数据字典中，主库执行 `UPDATE HISTOGRAM` 或 `DROP HISTOGRAM` 语句后，该维护命令会默认写入 Binlog 并同步到从库重放。

但由于主从节点的硬件资源或数据页面物理分布可能略有不同，当采用抽样构建时，从库重放后生成的 `sampling-rate` 与边界值可能与主库存在细微差异。对于只读副本承担大量复杂分析查询的架构，应在主从延迟可控的窗口内执行采集操作，并在清理无用列直方图时及时执行 `ANALYZE TABLE tbl DROP HISTOGRAM ON col` 释放字典开销。

## 七、直方图使用误区与系统级运维限制

虽然直方图填补了无索引列统计信息的空白，但其静态属性与算法边界决定了它并非万能方案，误用反而会固化过时的执行计划。

### 7.1 静态统计失效与数据漂移风险

与 InnoDB 索引统计信息支持 `innodb_stats_auto_recalc` 在表数据变更超过 10% 时自动后台重算不同，MySQL 8.0 的直方图完全是静态快照。

当业务发生大批量历史数据归档、状态批量流转或新增热值主键时，直方图内的 `last-updated` 不会自动刷新。若原热值被清空而新热值激增，优化器仍按旧直方图计算极低选择率，将导致执行计划持续恶化，直到人工或定时任务重新采集。

### 7.2 复合条件与表达式失效

当 SQL 查询条件中对直方图列施加了隐式类型转换、数学运算或函数包裹（例如 `WHERE YEAR(create_time) = 2026` 或 `WHERE status + 0 = 1`）时，优化器无法将常量直接映射到原列值域，直方图统计信息将被完全绕过。

此外，在涉及多表关联列直接对比（`t1.col = t2.col`）而非列与常量对比时，单列直方图通常无法直接给出联合匹配的精准重叠度，此时仍主要依赖列的去重基数与索引统计。

### 7.3 与二级索引及全局内存的权衡

在决定为某一列创建二级索引还是仅构建直方图时，应当从查询模式、写放大容忍度、过滤后行数占比以及维护实时性四个维度进行综合评估。下表对比了二级索引、单列直方图以及组合条件优化场景的适用特征：

| 对比维度 | 二级索引 (B+Tree) | 列直方图 (Histogram) | 多列统计/组合索引 |
| --- | --- | --- | --- |
| 物理数据检索加速 | 支持点查与范围定位 | 不支持检索，仅辅助成本估算 | 支持最左前缀联合检索 |
| 写入性能损耗 | 较高（需实时维护树结构） | 零写入损耗（静态快照） | 较高（随列数增加开销） |
| 磁盘与缓冲池占用 | 较大（占用独立页空间） | 极小（仅数 KB 字典 JSON） | 较大（宽索引占更多页） |
| 统计更新实时性 | 支持变更 10% 自动重算 | 需显式或定时手动重算 | 随索引统计自动刷新 |
| 高倾斜低选择率场景 | 易失效并引发大量回表 | 精准刻画高占比并引导全扫 | 依赖列顺序与覆盖度 |

为了防止静态直方图因长期未更新导致数据漂移，可通过自动化巡检脚本定期扫描 `information_schema.COLUMN_STATISTICS` 中的更新时间与表数据变化量。以下 Bash 脚本示例演示了如何筛选超过 7 天未更新的直方图列：

```bash
#!/usr/bin/env bash
set -euo pipefail

MYSQL_CMD="mysql -h 127.0.0.1 -P 3306 -N -B"
SQL="SELECT CONCAT(SCHEMA_NAME, '.', TABLE_NAME, ':', COLUMN_NAME)
     FROM information_schema.COLUMN_STATISTICS
     WHERE JSON_UNQUOTE(JSON_EXTRACT(HISTOGRAM, '$.\"last-updated\"'))
           < DATE_SUB(NOW(), INTERVAL 7 DAY);"

${MYSQL_CMD} -e "${SQL}"
```

## 八、技术要点总结与上线核查清单

合理运用 MySQL 8.0 直方图能够在零写入放大的前提下显著改善复杂查询的基数估算精度，使其在数据倾斜与无索引过滤场景中成为优化器的重要辅助手段。

### 8.1 核心原理与估算边界回顾

1. **桶类型自适应切换**：当列去重基数不超过指定桶数时自动生成 Singleton 精确单值桶；超过时自动切换为 Equi-Height 等高区间桶，利用局部均匀假设压缩倾斜误差。
2. **优化器作用环节**：直方图不参与物理扫描加速，核心作用是在多表关联顺序决策、Hash Join 与 Nested Loop Join 选择以及全表扫描阈值判定中提供更可信的选择率。
3. **动态限制边界**：多列关联条件仍受限于独立性假设；表达式包裹或隐式转换会直接导致直方图失效；静态特性要求数据大幅波动后必须重新触发采集。

### 8.2 生产变更前的标准化核查项

在生产环境引入或批量调整列直方图前，应当按照以下检查列表逐项核验关键配置与回滚预案：

1. **确认目标列特征**：核查目标列是否属于无索引但频繁作为过滤条件、且存在明显数据倾斜或长尾分布的字段，避免对高实时更新且已建高选择性索引的列重复建模。
2. **评估内存配额与采样率**：确认实例 `histogram_generation_max_mem_size` 配置合理，检查采集后 JSON 中的 `sampling-rate` 是否过低，必要时在维护窗口适当调大内存上限以保证抽样代表性。
3. **规避锁等待与 I/O 冲击**：确认 `ANALYZE TABLE ... UPDATE HISTOGRAM` 安排在业务低峰期分批执行，严禁在核心交易高峰同时对多张千万级大表触发高内存直方图采集。
4. **建立定期刷新与监控机制**：结合表数据日增量与 `last-updated` 字段建立定期巡检与重建任务，防止因数据分布漂移造成执行计划退化。
5. **保留快速回退通道**：上线前验证 `ANALYZE TABLE tbl DROP HISTOGRAM ON col` 删除命令的执行权限与主从同步影响，一旦发现个别查询执行计划因采样偏差出现劣化，可立即剔除直方图恢复原有基数模型。
