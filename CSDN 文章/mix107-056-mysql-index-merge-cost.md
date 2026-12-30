# MySQL 索引合并 Index Merge 原理解析：交集、并集与联合索引取舍

> 在多条件 SQL 检索中，当查询条件分散在多个单列索引上时，MySQL 优化器可能启用 Index Merge（索引合并）访问路径，避免直接退化为全表扫描。本文从 InnoDB 存储结构、交集与并集归并机制、代价模型推导以及与联合索引的工程取舍出发，系统拆解其工作原理与适用边界。

## 一、索引合并的核心动机与触发前提

### 1.1 单索引局限与多条件检索困局

在常规查询执行过程中，优化器通常倾向于为单张表挑选唯一一个选择性最高的索引作为访问路径。选定主索引后，其余过滤条件需回表读取完整聚簇记录并逐行判断。

当单一索引选择性不理想时，这种方式会触发大量无效回表。假设某订单归档表存在两个低基数单列索引，分别满足不同维度的过滤条件，单独使用任一索引都可能扫描数万行。

为降低回表随机 I/O 开销，MySQL 自 5.0 版本起引入了 Index Merge 优化策略。该机制允许优化器针对同一张表的多个单列索引分别进行范围扫描，再将获取的主键集合在引擎或优化器协调层完成合并去重。

以下建表语句与查询示例展示了一个典型的多条件检索场景，表内仅建立单列索引而未建立联合索引：

```sql
CREATE TABLE orders_archive (
    id BIGINT NOT NULL AUTO_INCREMENT,
    tenant_id INT NOT NULL,
    category_id INT NOT NULL,
    order_status TINYINT NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    created_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    KEY idx_tenant (tenant_id),
    KEY idx_category (category_id),
    KEY idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

SELECT id, amount, created_at
FROM orders_archive
WHERE tenant_id = 1042 AND category_id = 18;
```

在上述查询中，`WHERE` 子句通过 `AND` 连接了两个独立索引列。若分别按 `tenant_id = 1042` 与 `category_id = 18` 扫描对应二级索引，再对结果主键求交集，即可把最终需要回表读取的数据量压缩到极小范围。

### 1.2 三种索引合并算法概览

根据谓词连接符号（`AND` 或 `OR`）以及各分支扫描结果的主键有序性，MySQL 将索引合并细分为三种算法：`intersect`（交集）、`union`（并集）与 `sort_union`（排序并集）。

下表对比了三种算法在触发逻辑、索引区间限制、去重方式及资源开销上的核心差异：

| 合并类型 | 逻辑连接符 | 索引区间要求 | 去重与排序方式 | 内存与回表特征 |
| --- | --- | --- | --- | --- |
| `intersect` | `AND` | 二级索引全列等值或主键范围 | 多路归并指针推进求交 | 几乎零排序内存，仅交集主键回表 |
| `union` | `OR` | 二级索引全列等值或主键范围 | 多路归并指针推进去重 | 几乎零排序内存，按主键序回表 |
| `sort_union` | `OR` | 至少一个分支为二级索引范围扫描 | 缓存所有主键并排序去重 | 占用 `sort_buffer_size`，存在溢出风险 |

需要注意的是，在 MySQL 当前主流版本中，`AND` 连接的条件仅存在 `intersect` 算法，而不存在对应的 `sort_intersect` 实现。一旦 `AND` 某侧条件无法保证主键有序，优化器将放弃交集合并。

下图展示了优化器在面对多列过滤条件时，如何依据逻辑连接符与主键有序性在多种访问路径之间做出分支选择：

```mermaid
flowchart TD
    A["多索引条件查询进入优化器"] --> B{"逻辑连接符类型"}
    B -- "AND 连接" --> C{"各分支是否均按主键有序"}
    C -- "是 (全列等值或主键范围)" --> D["评估 Index Merge intersect"]
    C -- "否 (含二级索引范围扫描)" --> E["退回单索引最优路径或全表扫描"]
    B -- "OR 连接" --> F{"各分支是否均按主键有序"}
    F -- "是" --> G["评估 Index Merge union"]
    F -- "否 (含范围谓词)" --> H["评估 Index Merge sort_union"]
    D --> I["与单索引代价比较并选定最终计划"]
    G --> I
    H --> I
```

## 二、交集合并的执行机制与严格前提

### 2.1 二级索引主键有序性基础

理解 `intersect` 与 `union` 的核心在于掌握 InnoDB 二级索引的 B+ 树叶子节点存储结构。InnoDB 采用聚簇索引组织表数据，所有二级索引的叶子节点均不直接保存行物理指针，而是保存对应的主键值。

在 B+ 树内部，二级索引记录首先按照索引键列依次排序；当索引键列的值完全相同时，记录则严格按照主键 `id` 升序排列。这一物理布局决定了索引扫描输出流是否具备主键有序性。

当查询条件为单列二级索引的精确等值匹配（例如 `tenant_id = 1042`），或复合二级索引所有键列均给出精确等值条件时，满足条件的记录在 B+ 树叶子节点中是连续存放的。此时顺序读取出的主键序列天然处于升序状态。

同理，若某一个分支条件直接作用于聚簇主键（例如 `id > 500000`），由于聚簇索引本身按主键有序组织，该分支扫描输出的主键序列同样天然有序，可直接参与归并。

### 2.2 交集归并扫描与回表机制

当多个分支均能提供升序排列的主键流时，MySQL 无需将所有主键加载到内存排序，而是采用类似多路归并的流式指针推进策略完成求交操作。

执行引擎会为每个参与合并的索引分支维护一个当前主键游标。初始化阶段分别从各个索引分支读取首个匹配的主键值，随后比较各个游标指向的主键大小。

若各分支游标指向的主键值相等，说明该主键同时满足所有过滤条件，交集算子即刻输出该主键值，回表读取数据行后将所有分支游标同步后移一位；若不相等，则仅推进主键值落后的游标，直至追平最大游标值或任一分支扫描结束。

以下示例展示了触发交集合并的典型 `EXPLAIN` 输出结构，从执行计划中可观察到多个索引协同工作的特征：

```sql
EXPLAIN
SELECT id, amount, created_at
FROM orders_archive
WHERE tenant_id = 1042 AND category_id = 18\G

-- 典型输出关键字段示意：
--          type: index_merge
--           key: idx_tenant,idx_category
--       key_len: 4,4
--          rows: 120
--         Extra: Using intersect(idx_tenant,idx_category); Using where
```

值得注意的是，当查询列表仅包含主键 `id` 与参与交集的索引列时（例如 `SELECT id` 或特定场景下的 `COUNT(*)`），由于所需字段全部在二级索引覆盖范围内，执行器在完成主键交集比对后甚至无需回表。

此时 `Extra` 字段通常会显示 `Using intersect(...); Using index`，整个查询完全在二级索引树上闭合，性能开销进一步降低。

### 2.3 范围条件下的交集失效原因

不少查询表面上包含两个单列索引的 `AND` 条件，但执行计划却始终无法命中 `Using intersect`，最常见的原因是其中至少一个二级索引使用了范围条件（如 `>`、`<`、`BETWEEN` 或 `LIKE 'abc%'`）。

假设查询条件改写为 `WHERE tenant_id = 1042 AND created_at >= '2026-10-01'`。在 `idx_created_at` 索引树中，叶子节点首先按 `created_at` 排序，其次才按 `id` 排序。

在时间区间 `>= '2026-10-01'` 内，不同时间点对应的主键值是交叉分布的。例如 `2026-10-01` 对应的主键可能为 `8801`，而 `2026-10-02` 对应的主键可能为 `1024`，整体输出流丧失了主键严格递增特性。

由于主键流无序，流式归并指针无法通过简单的“推进较小值”来寻找交集。同时 `IN` 列表包含多个离散常量时（如 `tenant_id IN (1042, 1043)`），除非优化器将其拆解为外层 `union` 嵌套内层 `intersect`，否则单一范围扫描输出同样无法直接满足有序交集要求。

## 三、并集与排序并集的执行路径差异

### 3.1 并集去重与主键有序要求

在 SQL 查询中，一旦过滤条件由 `OR` 连接不同索引列，单一索引的常规扫描通常会彻底失效，因为单索引仅能覆盖满足自身条件的行，而无法找到仅满足另一侧条件的行。

如果不存在 `Index Merge`，`WHERE tenant_id = 1042 OR category_id = 18` 这类查询大多只能退化为全表扫描（`type: ALL`），对大型业务表造成巨大读压力。

当 `OR` 连接的各个分支均满足主键有序条件时（即每个分支都是二级索引全列等值匹配或主键范围查询），优化器可选择 `Index Merge union` 算法。

执行过程中，多路归并指针同步向前推进，每次选取所有游标中主键值最小的一个输出。如果多个分支同时产出相同的主键值，归并算子仅输出一次并同步移动对应分支游标，从而以流式方式顺带完成跨分支去重。

### 3.2 排序并集缓冲排序原理

当 `OR` 两侧至少存在一个二级索引范围条件时，例如时间区间与金额区间的组合检索，对应分支产出的主键序列不再有序，此时无法直接套用流式 `union`。

为避免退化为全表扫描，MySQL 引入了 `sort_union` 算法。与直接归并不同，`sort_union` 会先分别执行各个索引分支的范围扫描，仅提取满足条件的主键值，而暂不急于回表读取完整数据行。

收集到的主键值会被写入 `Unique` 去重排序结构中（底层依赖 `sort_buffer_size` 分配的内存缓冲区）。所有分支扫描完毕后，执行引擎对汇总的主键集合统一排序并剔除重复主键值。

完成排序去重后，执行器按照升序排列的最终主键列表依次回表读取聚簇索引记录。以下 SQL 示例展示了触发 `sort_union` 的典型查询形态：

```sql
ALTER TABLE orders_archive ADD KEY idx_amount (amount);

EXPLAIN
SELECT id, tenant_id, amount
FROM orders_archive
WHERE created_at >= '2026-12-01 00:00:00'
   OR amount > 9500.00\G

-- 典型输出关键字段示意：
--          type: index_merge
--           key: idx_created_at,idx_amount
--         Extra: Using sort_union(idx_created_at,idx_amount); Using where
```

按升序排序后的主键进行回表，在磁盘和缓冲池层面具有额外收益：相邻主键值往往落在相同的或相邻的 InnoDB 聚簇索引页中，能够将原本杂乱的随机 I/O 转换为接近顺序的页访问模式。

### 3.3 缓冲区大小与磁盘溢出风险

尽管 `sort_union` 有效挽救了范围 `OR` 查询，但其核心瓶颈在于对中间主键集合的排序缓存。如果单个分支范围过宽，收集到的候选主键数量可能达到数十万甚至上百万级别。

MySQL 为排序与去重操作提供的内存空间上限由会话级参数 `sort_buffer_size` 控制。当候选主键总字节数低于该阈值时，排序去重完全在内存中高速完成，额外延迟相对可控。

一旦候选主键总量超出 `sort_buffer_size` 限制，`Unique` 结构将触发磁盘临时文件（merge file）归并排序，产生额外的临时文件写入与多路合并读取开销。

若某分支过滤比例极高（例如命中全表 30% 以上记录），即使使用了 `sort_union`，收集海量主键、排序及随后大规模回表的总代价也可能反超直接全表顺序扫描。因此优化器会在代价计算阶段对此类高基数合并进行严格拦截。

## 四、优化器代价模型与参数推导演示

### 4.1 索引扫描与随机回表代价

MySQL 基于代价的优化器（CBO）评估是否启用 Index Merge 时，会将“单索引回表”、“索引合并”与“全表扫描”置于同一套代价模型中量化比较。

一次访问路径的总代价主要由 I/O 代价与 CPU 代价两部分构成。在 InnoDB 模型中，二级索引扫描通常涉及顺序或少量随机索引页读取，而回表读取聚簇记录则按较高权重的随机 I/O 计算。

对于 `intersect` 路径，其代价不仅包含各个参与合并的二级索引扫描成本与交集 CPU 比较成本，还必须加上交集结果最终回表读取聚簇索引的代价。

如果其中某个单索引自身已经过滤掉 99% 的数据，剩余仅数百行需要回表，那么强行再扫描第二个二级索引并执行多路归并，新增的索引扫描代价可能大于减少几十次无用回表所节省的成本，此时优化器会拒绝 `intersect`。

### 4.2 假设场景下的量化代价对比

为清晰展现优化器在多种访问路径之间的权衡过程，以下采用一组明确标注为**假设输入**的参数模型进行推导演示（仅用于算法逻辑说明，不代表任何真实生产环境基准值）。

假设目标表总行数为 $1{,}000{,}000$ 行，单页可容纳 100 行聚簇记录或 500 条二级索引项。设定假设条件 `tenant_id = 1042` 命中 20,000 行，`category_id = 18` 命中 30,000 行，两者同时满足的交集行数为 400 行。

同时设定演示用简化代价权重：扫描 1 条二级索引记录 CPU 成本为 0.1，读取 1 个索引或数据页 I/O 成本为 1.0，每回表 1 次（假设缓冲池未全部命中，有效页读折算系数 0.25）产生 0.25 的 I/O 成本与 0.1 的条件判断 CPU 成本。

以下 Python 脚本基于上述假设输入与简化公式，计算并对比了单索引回表、Index Merge 交集与联合索引三种路径的理论代价：

```python
# 假设输入参数（仅用于代价模型推导演示）
r_t, r_c, r_out = 20000, 30000, 400

def single_cost(n):
    return n / 500 + n * 0.1 + n * 0.25 + n * 0.1

def intersect_cost(n1, n2, out):
    return (n1 + n2) / 500 + (n1 + n2) * 0.12 + out * 0.25

def composite_cost(out):
    return max(1.0, out / 500) + out * 0.1 + out * 0.25

print("单索引:", round(single_cost(r_t), 1))
print("交集合并:", round(intersect_cost(r_t, r_c, r_out), 1))
print("联合索引:", round(composite_cost(r_out), 1))
```

根据上述脚本在假设输入下的推导结果，三种访问路径的量化特征可以整理为下表对照：

| 访问路径 | 假设扫描索引行数 | 假设回表行数 | 简化公式估算代价 | 算法选择倾向 |
| --- | --- | --- | --- | --- |
| 单索引 (`idx_tenant`) | 20,000 | 20,000 | 9,040.0 | 高回表成本，处于劣势 |
| `Index Merge intersect` | 50,000 | 400 | 6,200.0 | 显著优于单索引，可被选中 |
| 联合索引 (`tenant, category`) | 400 | 400 | 141.0 | 索引扫描与回表双低，绝对最优 |
| 全表扫描（假设 10,000 页） | 1,000,000 | 0 | 110,000.0 | 仅当合并结果集过大时备选 |

从假设推导结果可见：`intersect` 的本质是用廉价的二级索引扫描置换高昂的随机回表；但相比直接命中联合索引，它仍多付出了 49,600 行的索引项扫描代价。

## 五、执行计划识别与多维指标剖析

### 5.1 Extra 字段关键字解析

在日常 SQL 诊断中，`EXPLAIN` 输出中的 `type`、`key` 与 `Extra` 三列是识别 Index Merge 的首要窗口。当 `type` 列显示为 `index_merge` 时，表明当前执行计划确认启用了索引合并。

此时 `key` 列会以逗号分隔的形式列出所有参与合并的索引名称，顺序通常对应着内部访问分支的组织顺序；`key_len` 列同样以逗号分隔，分别标明每个索引实际使用的键前缀字节长度。

最关键的区分信息位于 `Extra` 列，其中会出现以下几种标准提示组合：

- `Using intersect(idx_a,idx_b)`：表示采用交集合并，常伴随 `Using where` 或 `Using index`。
- `Using union(idx_a,idx_b)`：表示采用有序并集合并，常见于多分支全等值 `OR` 检索。
- `Using sort_union(idx_a,idx_b)`：表示采用排序并集合并，提示存在无法保证主键有序的范围分支。

需要注意一种隐蔽情况：当查询包含多层嵌套逻辑（例如 `(a = 1 AND b = 2) OR c = 3`）时，`Extra` 中可能同时出现嵌套结构，如 `Using union(intersect(idx_a,idx_b),idx_c)`，表明内层先对 `a` 与 `b` 求交集，外层再与 `c` 求并集。

### 5.2 优化器追踪信息定位方法

当两条 SQL 结构相近，但其中一条命中了 Index Merge 另一条却退化为单索引扫描时，仅靠 `EXPLAIN` 往往无法得知优化器为何放弃合并。此时需要启用 `optimizer_trace` 深入查看内部代价打分细节。

开启会话级 `optimizer_trace` 后执行目标查询，随后读取 `INFORMATION_SCHEMA.OPTIMIZER_TRACE` 表中的 `TRACE` JSON 字段，重点定位 `range_analysis` 下的 `index_merge` 节点。

以下 JSON 片段展示了一个典型的 `optimizer_trace` 中索引合并代价评估结构，清晰呈现了优化器对不同分支及合并策略的取舍记录：

```json
{
  "range_analysis": {
    "potential_range_indexes": [
      { "index": "idx_tenant", "usable": true, "key_parts": ["tenant_id", "id"] },
      { "index": "idx_category", "usable": true, "key_parts": ["category_id", "id"] }
    ],
    "analyzing_range_alternatives": {
      "analyzing_index_merge_union": [
        {
          "indexes_to_merge": ["idx_tenant", "idx_category"],
          "cost": 6200.5,
          "chosen": false,
          "cause": "cost"
        }
      ],
      "analyzing_index_merge_intersect": {
        "indexes_to_merge": ["idx_tenant", "idx_category"],
        "cost": 6185.2,
        "chosen": true
      }
    }
  }
}
```

通过检查 `"chosen"` 与 `"cause"` 字段，可以直接定位索引合并被淘汰的具体原因，常见淘汰标识包括 `"cost"`（总代价高于单索引或全表扫描）以及 `"too_many_rows"`（预估合并行数超过阈值）。

若分析发现 `potential_range_indexes` 中某个索引的 `"usable"` 为 `false`，则说明该条件存在隐式类型转换、索引列参与函数运算或违反最左前缀原则等前置失效问题，导致根本无法进入合并评估池。

## 六、索引合并与联合索引的工程取舍

### 6.1 联合索引的聚簇定位优势

尽管 Index Merge 能够在不修改表结构的前提下缓解部分多条件慢查询，但在绝大多数面向核心高并发业务的场景中，优化器命中 `Using intersect` 反而被视为索引设计欠缺的信号。

以 `WHERE tenant_id = 1042 AND category_id = 18` 为例，若建立联合索引 `idx_tenant_category (tenant_id, category_id)`，在 B+ 树内部，所有同时满足两个条件的记录会紧挨在一起连续存储。

执行引擎只需沿着 B+ 树根节点向下探测一次，定位到首个符合条件的叶子节点记录后，顺序向后扫描 400 行即可停止，完全省去了对独立分支上万行无效记录的遍历与指针归并开销。

更重要的是，如果将查询投影列也纳入复合索引尾部（即覆盖索引设计），甚至连回表步骤都可以彻底消除。以下 SQL 展示了如何通过构建联合索引替代原有的索引交集路径：

```sql
ALTER TABLE orders_archive
ADD KEY idx_tenant_cat_amt (tenant_id, category_id, amount);

EXPLAIN
SELECT id, amount
FROM orders_archive
WHERE tenant_id = 1042 AND category_id = 18\G

-- 预期执行计划变化：
--          type: ref
--           key: idx_tenant_cat_amt
--          rows: 400
--         Extra: Using index
```

对比前文的 `index_merge` 计划，新计划的 `type` 从 `index_merge` 转变为更轻量级的 `ref`，且 `Extra` 出现 `Using index`（覆盖索引），查询延迟与 CPU 占用均有显著改善。

### 6.2 写放大与索引空间权衡

既然联合索引在查询性能上大幅领先于 `intersect`，是否意味着应当彻底消除所有单列索引合并？工程实践中仍需在读性能、写放大与磁盘空间之间进行综合权衡。

每新增一个联合索引，都会在写入路径、缓存资源与索引管理维度带来三方面固定维护成本：

1. **写入与更新放大**：每次执行 `INSERT`、`DELETE` 或更新索引列时，InnoDB 必须同步维护每一棵二级索引 B+ 树，增加缓冲池脏页比例及 Change Buffer 合并压力。
2. **存储与内存占用**：额外的二级索引树会占用持久化磁盘空间，并稀释有限的 `innodb_buffer_pool_size` 热点缓存命中率。
3. **维度组合爆炸**：若业务表存在 5 个独立过滤字段且前端允许用户自由任意组合 2 到 3 个字段查询，穷举所有排列组合去建立联合索引将导致索引数量失控。

在这类多维动态检索（Ad-hoc Query）或低频后台管理报表场景中，保留高区分度单列索引，允许低频复合查询借助 Index Merge 完成过滤，反而是兼顾写入吞吐与存储成本的务实折中方案。

### 6.3 适用场景与选型决策矩阵

对于 `OR` 连接的多条件查询，联合索引通常无法像处理 `AND` 那样直接通过单一前缀定位解决问题（除非改写为 `UNION ALL`），此时 `union` 与 `sort_union` 往往具备不可替代的实用价值。

下表汇总了不同业务查询特征下，在 Index Merge 与联合索引（或 SQL 改写）之间进行选型的决策准则：

| 业务查询特征 | 推荐索引或改写策略 | 核心权衡维度 | 潜在副作用与注意事项 |
| --- | --- | --- | --- |
| 高频固定多列 `AND` 等值条件 | 建立匹配顺序的联合索引 | 极致读性能与覆盖索引能力 | 增加写入维护开销，需注意列顺序 |
| 多维任意组合的低频后台检索 | 保留单列索引并依赖 `intersect` | 避免索引数量膨胀与写放大 | 单次查询 CPU 扫描成本高于联合索引 |
| 跨不同列的高选择性 `OR` 查询 | 依赖 `union` 或改写为 `UNION ALL` | 避免全表扫描，保持各自索引可用 | `UNION ALL` 需注意自身去重逻辑 |
| 大范围低区分度 `OR` 组合查询 | 拆分业务接口或限制查询范围 | 防止 `sort_union` 缓冲区溢出 | 盲目依赖合并易诱发磁盘排序抖动 |
| 高并发更新伴随 `FOR UPDATE` | 优先联合索引，禁用 `intersect` | 缩减加锁范围，降低死锁概率 | 多索引交叉加锁极易触发并发冲突 |

## 七、参数控制边界与典型退化场景

### 7.1 优化器开关的粒度控制

在数据库运维过程中，有时会遇到优化器因统计信息偏差错误选择 `intersect`，导致查询性能反而劣于使用单一高选择性索引的情况。此时可通过 `optimizer_switch` 系统变量精细干预合并策略。

MySQL 为索引合并提供了 4 个独立开关，既支持全局级调整，也支持会话级或单条 SQL 级（配合 Hint）的动态微调。其中总开关与各子算法开关的关系采用与逻辑控制，任一子开关关闭即可阻断对应算法生成。

在部分高并发 OLTP 系统中，当确认某张核心表存在不稳定的交集误判时，运维人员常会排查相关开关状态，或通过 Optimizer Hint 在特定 SQL 中定向禁用交集。

以下 Bash 脚本示例展示了如何通过命令行查询当前会话的索引合并开关配置与排序缓冲区参数：

```bash
mysql -h 127.0.0.1 -P 3306 -u readonly_user -p -e "
SELECT @@optimizer_switch LIKE '%index_merge_intersection=on%' AS intersect_on,
       @@optimizer_switch LIKE '%index_merge_union=on%' AS union_on,
       @@optimizer_switch LIKE '%index_merge_sort_union=on%' AS sort_union_on,
       @@sort_buffer_size AS sort_buffer_bytes;
"
```

在单条 SQL 层面，MySQL 支持通过 `NO_INDEX_MERGE` 优化器提示屏蔽指定表的合并行为，如 `SELECT /*+ NO_INDEX_MERGE(orders_archive) */ ...`，从而在不影响其他查询的前提下精准止损。

### 7.2 死锁风险与隐式回退陷阱

在并发事务场景下，Index Merge 尤其是 `intersect` 存在一个容易被忽略的并发隐患：加锁范围扩大与多索引加锁顺序交错引发的死锁。

当使用 `SELECT ... FOR UPDATE`、`UPDATE` 或 `DELETE` 语句并命中 `Using intersect(idx_a, idx_b)` 时，InnoDB 需要依次扫描 `idx_a` 与 `idx_b`，并在扫描过程中对命中的二级索引记录以及最终回表的聚簇索引记录加锁。

若两个并发事务分别以不同的索引路径或逆向更新顺序访问相同的数据集（例如一个事务通过 `idx_a` 更新列 `b`，另一个事务走交集或先锁 `idx_b` 再请求 `idx_a`），极易在二级索引锁与聚簇索引锁之间形成环路等待。

此外，统计信息陈旧也是诱发退化的常见原因。表数据经过批量删除或倾斜写入后，若未及时更新统计信息，优化器可能误判行数并切入高代价 `sort_union`。

为在持续集成与评审阶段提前识别高风险合并计划，工程体系可借助规则配置对慢查询或执行计划进行自动化拦截，如下 YAML 配置示例所示：

```yaml
sql_audit_rules:
  index_merge_checks:
    disallow_intersect_on_dml: true
    warn_on_sort_union_estimated_rows: 50000
    require_composite_index_review:
      enabled: true
      target_tables:
        - orders_archive
        - payment_transactions
    hint_suggestion: "高频 AND 查询建议评估联合索引；高并发写语句需排查多索引交集加锁风险"
```

## 八、核心技术要点总结与检查清单

### 8.1 核心原理解析要点汇总

通过前文对索引存储底层结构、三种合并算子以及优化器代价模型的系统剖析，可以将 MySQL Index Merge 的核心技术脉络归纳为以下几点：

- **底层基石**：`intersect` 与 `union` 依赖 InnoDB 二级索引叶子节点末位附带主键且按主键升序排列的物理特性，以此实现无需额外排序内存的流式多路归并。
- **算法边界**：二级索引出现范围查询时，主键输出流丧失全局有序性。此时 `AND` 条件由于缺乏 `sort_intersect` 实现而退回单索引路径，而 `OR` 条件则通过 `sort_union` 借助 `sort_buffer_size` 完成缓存排序去重。
- **代价本质**：`intersect` 本质上是用额外的二级索引扫描代价去换取回表随机 I/O 的缩减；在高频固定 `AND` 检索中，它的扫描开销始终远高于单一联合索引。
- **并发陷阱**：在显式加锁读或写操作（`UPDATE`/`DELETE`）中触发交集合并会扩大二级索引锁覆盖面，在高压并发场景下可能增加死锁概率。

### 8.2 生产变更上线检查清单

在数据库结构变更、索引调优或核心慢 SQL 治理发布上线前，建议参照以下核查清单逐项确认执行计划与参数状态：

1. **执行计划核验**：对新增或改造后的核心 SQL 执行 `EXPLAIN` 与 `EXPLAIN FORMAT=TREE`，确认不存在非预期的 `type: index_merge`，高频 `AND` 查询应优先呈现 `ref` 或 `range` 命中联合索引。
2. **DML 加锁审计**：重点排查核心业务表上的 `UPDATE`、`DELETE` 及 `SELECT ... FOR UPDATE` 语句，严禁在高并发写链路中依赖 `Using intersect` 完成过滤。
3. **排序内存边界检查**：若存在不可避免的 `Using sort_union` 查询，核查该分支预估扫描行数及 `sort_buffer_size` 配置，防止大范围查询溢出至磁盘临时文件。
4. **统计信息与 Hint 预案**：在批量数据迁移或倾斜写入后及时执行 `ANALYZE TABLE` 刷新采样页统计；针对核心接口提前准备 `NO_INDEX_MERGE` 优化器 Hint 或联合索引补充方案。
