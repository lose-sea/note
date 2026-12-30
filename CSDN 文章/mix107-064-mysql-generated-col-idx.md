# MySQL JSON 字段与虚拟生成列索引解析：函数索引与存储开销对比

> MySQL 原生 JSON 数据类型通过二进制文档格式支持半结构化数据存储，但 JSON 列本身无法直接建立常规 B+Tree 二级索引。在高频检索场景下，每次查询若触发全表扫描与文档反序列化解析，查询延迟会随记录数量线性增长。在 MySQL 5.7 与 8.0 体系中，虚拟生成列二级索引与函数索引是加速 JSON 路径查询的两条核心技术路径，二者的内部存储结构与运行时开销存在本质差异。

## 一、JSON存储格式与检索瓶颈根源

关系型数据库引入 JSON 字段旨在兼顾强模式约束与半结构化扩展能力，但在索引层面上，MySQL 并不允许直接在 `JSON` 类型列上创建传统 B+Tree 索引。理解查询瓶颈需要先从其底层二进制存储结构切入。

### 1.1 二进制编码与偏移量查找机制

MySQL 写入 JSON 数据时，并非按原始文本字符存储，而是先校验合法性，再将其序列化为专门的二进制格式。该格式在文档头部维护了键名目录与各字段的值偏移量指针，使得读取特定路径时无需从头逐字节解析整个文本。

尽管二进制编码提升了单行内部特定键的读取效率，单条记录中的某个 JSON 键依然依附于整行聚簇索引记录存在。在缺少外部目录索引的情况下，存储引擎无法得知哪一行包含目标键值，只能逐行读取并定位偏移量。

对于超长 JSON 文档，InnoDB 还会触发行外存储（Off-page Storage），将大字段剥离至溢出页（Overflow Page），主记录仅保留 20 字节指针。此时提取未索引的 JSON 属性往往伴随额外的随机磁盘页读取。

以下为一段典型的业务扩展属性 JSON 文档结构示例，后续章节的索引定义与查询示例均围绕该结构展开：

```json
{
  "tenant_id": 10042,
  "biz_type": "subscription",
  "status": "ACTIVE",
  "amount_cents": 29900,
  "created_date": "2026-12-30",
  "tags": ["vip", "annual", "auto_renew"],
  "meta": {
    "region": "cn-east-1",
    "retry_count": 2
  }
}
```

### 1.2 全表解析带来的CPU与IO放大

当业务 SQL 在 `WHERE` 条件中直接调用 `JSON_EXTRACT` 或简写运算符 `->>` 时，如果目标路径上不存在可用的派生索引，优化器只能选择全表扫描或对已命中其他条件的大量中间行逐一执行文档解码。

这一过程同时制造了 I/O 放大与 CPU 消耗。在 I/O 层面，InnoDB 需要把包含大 JSON 列的大量数据页加载进缓冲池（Buffer Pool），挤占热点业务页空间；在 CPU 层面，每行都要执行路径匹配与类型转换。

下面的 Mermaid 流程图展示了未建索引与已建派生索引两条路径在查询执行阶段的核心差异：

```mermaid
flowchart TD
    Q["SQL 查询 (WHERE JSON 路径条件)"] --> Opt["优化器表达式规范化与匹配"]
    Opt -->|"未命中生成列或函数索引"| Scan["全表扫描聚簇索引 (ALL)"]
    Scan --> Parse["逐行读取并解码二进制 JSON 文档"]
    Parse --> Filter["提取目标键值与隐式类型比较"]
    Opt -->|"命中虚拟列或函数索引"| Seek["二级索引 B+Tree 范围定位 (ref/range)"]
    Seek --> PK["获取主键值或直接索引覆盖返回"]
    PK -->|"非覆盖查询"| Fetch["回表读取聚簇索引行"]
```

## 二、生成列核心机制与存储类型差异

为了在不改变原有 JSON 文档模型的前提下支持 B+Tree 索引，MySQL 5.7 引入了生成列（Generated Column）特性。生成列的值由表内其他列通过确定性表达式计算得出，分为虚拟列（`VIRTUAL`）和存储列（`STORED`）两种形态。

### 2.1 虚拟列与存储列的计算时机

`VIRTUAL` 生成列在数据写入时不会将计算结果存入 InnoDB 聚簇索引的物理数据行中，仅在数据字典中保存表达式定义。当外部查询读取该虚拟列（且未命中索引覆盖）时，Server 层实时依据基础列计算并返回结果。

`STORED` 生成列则完全相反，在 `INSERT` 或 `UPDATE` 发生时立即完成表达式求值，并将计算后的结果物理持久化到聚簇索引的每一行记录中。因此，存储列会直接增加聚簇索引的单行字节宽度。

两类生成列及 MySQL 8.0 函数索引的核心架构差异可通过下表进行横向对比：

| 对比维度 | STORED 生成列 + 二级索引 | VIRTUAL 生成列 + 二级索引 | MySQL 8.0 函数索引 |
| :--- | :--- | :--- | :--- |
| 聚簇索引是否占空间 | 是，按字段实际类型物理落盘 | 否，仅在数据字典保存元数据 | 否，底层映射为隐藏虚拟列 |
| 二级索引是否占空间 | 是，B+Tree 存储键值与主键 | 是，B+Tree 存储键值与主键 | 是，B+Tree 存储键值与主键 |
| 表达式计算时机 | 每次写入基础列时立即计算 | 建索引写索引时及未覆盖读时 | 建索引写索引时实时求值 |
| 支持最低 MySQL 版本 | MySQL 5.7.6 | MySQL 5.7.6（索引需 5.7.8+） | MySQL 8.0.13 |
| 表结构定义复杂度 | 需显式声明物理列名 | 需显式声明虚拟列名 | 无需显式增列，直接建索引 |
| 写入锁与 DDL 成本 | 加列需重建全表（COPY/INPLACE） | 加列通常可 INSTANT（8.0+） | 建索引仅构建二级索引树 |
| 查询 SQL 写法要求 | 可查列名或等义表达式 | 可查列名或等义表达式 | 必须严格匹配索引定义表达式 |

### 2.2 元数据定义与空值处理约束

定义生成列时，表达式必须满足确定性（Deterministic）要求，禁止引用 `NOW()`、`RAND()`、`UUID()` 等非确定性函数，也不能引用自增列（`AUTO_INCREMENT`）或子查询。这一约束保证了索引键值在任意时刻重算结果一致。

在从 JSON 提取字符串时，需特别注意 `->` 与 `->>` 的区别。`->` 等价于 `JSON_EXTRACT`，返回带双引号的 JSON 类型值；`->>` 等价于 `JSON_UNQUOTE(JSON_EXTRACT(...))`，返回去除了外层引号的纯标量文本，更适合作为字符型索引列。

此外，当某些记录的 JSON 文档中缺失目标键时，`JSON_EXTRACT` 返回 `NULL`。如果生成列未设置 `NOT NULL` 约束，二级索引中会照常记录这些 `NULL` 键；若业务要求该键必填，可在生成列上声明 `NOT NULL` 以在写入期拦截异常 JSON。

以下 SQL 示例展示了在同一张订单表上同时使用 `STORED` 与 `VIRTUAL` 生成列并建立索引的标准语法：

```sql
CREATE TABLE biz_order_events (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    payload JSON NOT NULL,
    v_tenant_id BIGINT UNSIGNED GENERATED ALWAYS AS (
        CAST(payload->>'$.tenant_id' AS UNSIGNED)
    ) VIRTUAL,
    v_status VARCHAR(32) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci
        GENERATED ALWAYS AS (payload->>'$.status') VIRTUAL,
    s_biz_type VARCHAR(32) GENERATED ALWAYS AS (payload->>'$.biz_type') STORED,
    PRIMARY KEY (id),
    KEY idx_v_tenant_status (v_tenant_id, v_status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

## 三、虚拟生成列二级索引的构建原理

在理解了两种生成列的差异后，工程实践中最常被忽略的误区是认为 `VIRTUAL` 列“完全不占空间”。准确地说，虚拟列不占用聚簇索引空间，但一旦在其上创建二级索引，该索引本身必须具备完整的物理载体。

### 3.1 索引B+Tree物理落盘机制

InnoDB 二级索引的本质是一棵独立的 B+Tree，叶子节点存储索引键值以及对应的聚簇索引主键值。当为 `VIRTUAL` 生成列建立二级索引时，InnoDB 会在执行 `INSERT`、`UPDATE` 或 `DELETE` 时，在内存中计算虚拟列表达式的值，并将该计算结果物理写入二级索引页中。

这意味着“虚拟”仅针对表的主数据行而言，二级索引页依然消耗磁盘空间、Redo Log、Undo Log 以及缓冲池内存。如果底层 JSON 列发生更新，即便只修改了与虚拟列无关的键，InnoDB 也需评估表达式变化并决定是否维护二级索引。

在 InnoDB 行更新路径中，若目标 JSON 文档被整体替换，但虚拟列提取出的字段值未发生变化，InnoDB 内部可通过值比对跳过不必要的二级索引页修改，从而一定程度缓解无谓的索引写放大。

### 3.2 查询优化器重写与路径匹配

虚拟生成列的一大优势在于查询兼容性。如果查询语句直接写 `WHERE v_tenant_id = 10042`，优化器自然走二级索引；即便应用代码未修改 SQL，依然保留 `WHERE CAST(payload->>'$.tenant_id' AS UNSIGNED) = 10042`，优化器同样能够识别并完成索引匹配。

这种机制源自 MySQL 优化器的生成列表达式替换（Generated Column Expression Substitution）规则。优化器在解析 `WHERE`、`ORDER BY` 或 `GROUP BY` 子句时，会对比条件中的表达式与表定义中带索引的生成列表达式是否结构一致。

需要注意的是，表达式匹配对类型转换和字符集极为敏感。若生成列定义了 `utf8mb4_0900_ai_ci` 排序规则，而客户端连接或查询表达式强行指定了不同排序规则，或缺少显式的 `CAST`，优化器就会放弃索引重写，退化为全表扫描。

下面通过 `EXPLAIN` 演示表达式严格匹配走索引与隐式类型不匹配退化为全表扫描的典型行为：

```sql
-- 命中虚拟生成列索引（优化器自动将表达式重写为 v_tenant_id）
EXPLAIN SELECT id, payload->>'$.status'
FROM biz_order_events
WHERE CAST(payload->>'$.tenant_id' AS UNSIGNED) = 10042
  AND payload->>'$.status' = 'ACTIVE';

-- 隐式对比 JSON_EXTRACT 结果（未去除引号且未显式强转），无法命中 idx_v_tenant_status
EXPLAIN SELECT id
FROM biz_order_events
WHERE JSON_EXTRACT(payload, '$.tenant_id') = 10042;
```

## 四、MySQL函数索引实现与隐式机制

从 MySQL 8.0.13 开始，官方正式引入了函数索引（Functional Key Parts），允许在 `CREATE INDEX` 或 `ALTER TABLE` 语句中直接将表达式用双层括号括起作为索引键，无需在建表语句中显式暴露一个虚拟列。

### 4.1 隐藏虚拟列与表达式索引映射

从底层源码架构来看，MySQL 8.0 的函数索引并不是一套脱离生成列体系的全新数据结构，而是建立在隐藏虚拟生成列（Hidden Virtual Generated Column）之上的语法糖与封装机制。

当用户执行创建函数索引语句时，MySQL Server 会在数据字典内部自动生成一个名称形如 `!hidden!idx_name!0!0` 的虚拟列，该列对常规 `SELECT *` 或 `SHOW COLUMNS` 默认不可见，随后将索引绑定到这个隐藏虚拟列上。

由于底层机制完全复用虚拟生成列，函数索引在存储成本、二级索引 B+Tree 结构、写入计算时机等方面与显式虚拟生成列索引完全等价，其主要收益在于保持表结构（Schema）视图的整洁，减少冗余业务列暴露。

以下 SQL 展示了如何为日期字段创建函数索引，并通过系统元数据表观察内部自动生成的隐藏虚拟列：

```sql
-- MySQL 8.0.13+ 函数索引定义（注意表达式外层的双括号）
ALTER TABLE biz_order_events
ADD INDEX idx_created_date (
    (CAST(payload->>'$.created_date' AS DATE))
);

-- 通过数据字典查询隐藏虚拟生成列定义（MySQL 8.0）
SELECT COLUMN_NAME, DATA_TYPE, GENERATION_EXPRESSION, EXTRA
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
  AND TABLE_NAME = 'biz_order_events'
  AND EXTRA LIKE '%VIRTUAL%';
```

### 4.2 严格表达式匹配与类型转换规则

使用函数索引时，常见失效原因集中在表达式写法偏差上。与显式虚拟列不同，调用方无法在 SQL 中直接写出隐藏列的列名（强制引用内部 `!hidden!` 名称会报错或被禁止），查询必须依赖优化器的表达式精确匹配。

例如，函数索引定义为 `((CAST(payload->>'$.created_date' AS DATE)))`。若查询写成 `WHERE JSON_UNQUOTE(JSON_EXTRACT(payload, '$.created_date')) = '2026-12-30'`，虽然逻辑等价，但缺少外层 `CAST(... AS DATE)`，优化器在语法树比对阶段即会判定不匹配。

在日常研发规范中，若业务 SQL 入口分散且难以保证所有查询方严格写出完全一致的冗长表达式，显式定义语义清晰的虚拟列（如 `v_created_date`）并统一使用列名查询，往往比隐藏式函数索引更容易管控执行计划稳定性。

## 五、存储空间占用与写入开销推导

技术选型不能只停留在语法层面，必须定量评估不同方案对磁盘容量、内存缓冲池以及写入吞吐量的长期影响。本节所有数字计算均为基于假设输入参数的理论推导演示，不代表特定硬件环境下的实测指标。

### 5.1 假设输入下的行存储增量计算

设定一组明确的假设输入条件用于推导计算：某表共包含 `10,000,000` 行记录（1,000 万行），主键 `id` 为 8 字节 `BIGINT`，需索引两个 JSON 字段：`tenant_id`（`BIGINT` 占 8 字节）与 `status`（定长平均 10 字节 `VARCHAR`）。

在 InnoDB 聚簇索引与二级索引页结构中，假设每条二级索引记录除键值外，还包含 8 字节主键指针与约 6 字节 InnoDB 记录头及页目录开销，同时假设 B+Tree 平均页填充率为 75%（预留分裂空间），单索引节点指针与非叶子节点额外按 2% 计入。

基于上述假设输入，分别推导三种方案的理论物理存储增量：

- **方案 A（STORED 生成列 + 复合二级索引）**：聚簇索引每行新增 `8 + 10 + 2(变长头) = 20` 字节，加上 75% 填充率折算后，聚簇索引膨胀约 `267 MB`；复合二级索引单条记录净长 `8 + 10 + 8 + 6 = 32` 字节，折算填充率与非叶子节点后约占 `435 MB`，总增量约 `702 MB`。
- **方案 B（VIRTUAL 生成列 + 复合二级索引）**：聚簇索引增量为 `0` 字节（仅多几十字节表元数据）；复合二级索引同样占约 `435 MB`，相比方案 A 节省了全套聚簇索引冗余列及相应的缓冲池缓存占用。
- **方案 C（函数索引）**：由于底层复用隐藏虚拟列，聚簇索引增量为 `0` 字节，二级索引占用与方案 B 完全一致，同样约为 `435 MB`。

下面一段可复现的 Python 推导脚本用于直观验证上述假设输入在不同记录规模与字段宽度下的空间占用差异：

```python
def calc_mb(rows, key_b, pk_b=8, fill=0.75, stored=False):
    """基于假设输入参数推导 InnoDB 理论存储增量(MB)。"""
    mb = 1024 * 1024
    c_mb = (rows * key_b / fill / mb) if stored else 0.0
    s_mb = rows * (key_b + pk_b + 6) / fill * 1.02 / mb
    return {"cluster_mb": round(c_mb, 2), "idx_mb": round(s_mb, 2),
            "total_mb": round(c_mb + s_mb, 2)}

# 假设输入: 1000万行, 索引键值总宽 18 字节
print("STORED :", calc_mb(10_000_000, 18, stored=True))
print("VIRTUAL:", calc_mb(10_000_000, 18, stored=False))
```

### 5.2 写放大与缓冲池淘汰压力对比

将上述假设推导延伸至不同 JSON 索引策略的综合代价维度，可以整理出如下量化对比表（均基于 1,000 万行假设输入）：

| 方案组合（1,000 万行假设） | 聚簇索引增量 | 二级索引增量 | 写入阶段 CPU 计算 | Buffer Pool 污染风险 | 适用读取模式 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 无索引全表扫描 | 0 MB | 0 MB | 极低（仅 JSON 校验） | 极高（大量扫描冷页） | 低频离线归档扫描 |
| STORED 列 + 二级索引 | ~267 MB | ~435 MB | 中等（每次写均求值） | 中等（行变宽降页密度） | 极复杂计算且高频回表 |
| VIRTUAL 列 + 二级索引 | 0 MB | ~435 MB | 中等（有索引才求值） | 低（行密且仅索引进内存） | 通用高频精确与范围检索 |
| MySQL 8.0 函数索引 | 0 MB | ~435 MB | 中等（等同虚拟列） | 低（行密且仅索引进内存） | 不愿改表结构的既有系统 |

从 InnoDB 缓冲池命中率角度分析，`STORED` 列导致单行长度增加，使得每个 16KB 数据页能容纳的行数减少。在相同内存容量下，聚簇索引覆盖的热点时间窗口会相应缩短。

而在写入端，只要存在二级索引，无论虚拟列还是函数索引，在写入与更新期间都无法避免 Change Buffer 合并开销以及 B+Tree 页分裂带来的 Redo/Undo 日志增长。因此 JSON 列上切忌盲目堆砌大量单列索引，优先采用复合索引收拢高选择性字段。

## 六、JSON数组多值索引与复合设计

前述虚拟列与函数索引均针对 JSON 文档中的标量字段（如数字、字符串、日期）。如果业务需要按 JSON 数组中的元素检索（例如查询包含 `"vip"` 标签的订单），传统单值生成列无法直接展开数组。

### 6.1 多值索引对JSON数组的展开

MySQL 8.0.17 引入了多值索引（Multi-Valued Index），专门用于对 JSON 数组建立 B+Tree 索引。实现方式是在 `CREATE INDEX` 或建表语句中配合 `CAST(... AS <type> ARRAY)` 函数。

与标量索引每行仅对应一条索引记录不同，多值索引会将单行 JSON 数组中的 `N` 个元素展开为 `N` 条独立的二级索引记录，均指向同一个聚簇索引主键。若某行数组为空或为 `NULL`，则不产生索引项。

多值索引的存储开销随数组平均元素个数线性放大。假设每行平均有 5 个标签，二级索引的记录数就是表总行数的 5 倍，评估磁盘与写入缓冲时必须将数组基数纳入乘数因子。

以下 SQL 示例展示了多值索引的创建方法以及对应的合法查询谓词（`MEMBER OF` 与 `JSON_OVERLAPS`）：

```sql
-- 为 JSON 数组创建多值索引（MySQL 8.0.17+）
ALTER TABLE biz_order_events
ADD INDEX idx_tags_mv (
    (CAST(payload->'$.tags' AS CHAR(32) ARRAY))
);

-- 命中多值索引的单元素包含查询
SELECT id, payload->>'$.status'
FROM biz_order_events
WHERE 'vip' MEMBER OF (payload->'$.tags');

-- 命中多值索引的多元素交集查询
SELECT id
FROM biz_order_events
WHERE JSON_OVERLAPS(payload->'$.tags', CAST('["vip","annual"]' AS JSON));
```

### 6.2 联合索引列序与覆盖查询优化

对于标量虚拟列与普通列的组合查询，依然完全遵循 InnoDB 联合索引的最左前缀原则。设计索引时可以将高频过滤的物理主键（如 `user_id`）与虚拟列（如 `v_status`）组合成复合索引，或者将多个虚拟列组合。

在多值索引的使用上存在一条硬性限制：一张表的单个复合索引中最多只能包含一个多值键部分，且多值键不能作为主键或唯一索引的组成部分，也不能用于 `ORDER BY` 排序消除。

此外，在涉及虚拟列或函数索引的高并发查询中，若查询只需返回索引中已包含的字段（例如只查 `id` 与 `v_status`），InnoDB 可以直接通过扫描二级索引完成覆盖查询（`Using index`），无需回表读取庞大的 JSON 原文，也无需在 Server 层重新解析文档。

## 七、高并发写入与线上变更演进方案

将 JSON 路径索引落地到存量业务表时，在线 DDL 锁表风险与上下游 SQL 治理规范往往比索引语法本身更具挑战性。

### 7.1 在线DDL加列与索引构建行为

在 MySQL 8.0 中，新增一个不带索引的 `VIRTUAL` 生成列通常可以使用 `ALGORITHM=INSTANT` 瞬间完成，几乎不阻塞线上读写；而新增 `STORED` 生成列则必须重建整个聚簇索引表，不仅耗时长，还会造成显著的复制延迟与磁盘双倍空间占用。

当为已存在的 `VIRTUAL` 列或直接为 JSON 列添加函数索引时，InnoDB 底层采用 `ALGORITHM=INPLACE, LOCK=NONE`（Online DDL）方式构建二级索引。在索引构建期间，允许并发 DML 写入，增量变更会记录在 Row Log 中并在收尾阶段合并。

即便支持 `INPLACE`，在超大表上直接执行加索引仍可能触发临时文件排序 I/O 尖峰以及 `innodb_online_alter_log_max_size` 溢出风险。变更前应在命令行明确指定算法与锁策略，防止隐式退化为 `COPY` 算法锁表：

```bash
# 显式校验 INSTANT 加虚拟列与 INPLACE 建索引，避免意外锁表
mysql -h 127.0.0.1 -u admin -p -e "
ALTER TABLE app_db.biz_order_events
  ADD COLUMN v_region VARCHAR(32) GENERATED ALWAYS AS (payload->>'$.meta.region') VIRTUAL,
  ALGORITHM=INSTANT;
ALTER TABLE app_db.biz_order_events
  ADD INDEX idx_v_region (v_region),
  ALGORITHM=INPLACE, LOCK=NONE;
"
```

### 7.2 应用兼容与SQL重构规范约束

对于核心业务高频过滤字段，最佳实践并非长期依赖 JSON 路径索引，而是将热点字段拆分为原生标准列，仅将长尾、低频动态扩展属性保留在 JSON 列中。虚拟生成列与函数索引更适合作为架构演进期的过渡手段，或中等频率的半结构化查询加速方案。

为防止开发过程中引入隐性全表扫描，建议在 SQL 审核工具或 CI 流水线中配置明确的白名单与禁令规则，对直接针对 JSON 列编写 `WHERE` 条件的语句执行静态拦截或执行计划门禁校验：

```yaml
# SQL 静态规范检查规则示例
json_index_governance:
  forbid_unindexed_json_extract_in_where: true
  prefer_virtual_over_stored: true
  require_explicit_cast_on_numeric_json: true
  max_virtual_indexes_per_table: 4
  allowed_algorithms:
    add_virtual_column: "INSTANT"
    add_functional_index: "INPLACE"
```

## 八、核心技术要点总结与上线检查清单

### 8.1 JSON索引选型决策要点汇总

1. **存储取舍优先选虚拟列或函数索引**：`VIRTUAL` 生成列与 MySQL 8.0 函数索引均不在聚簇索引中物理落盘，能够有效控制主表体积与缓冲池页密度，仅在需要避免复杂表达式重复计算且极少回表以外场景时才考虑 `STORED`。
2. **明确类型与字符集转换**：JSON 标量提取必须使用 `->>` 或 `JSON_UNQUOTE` 去除双引号，数值与日期字段必须显式使用 `CAST(... AS ...)` 定型，否则优化器无法匹配索引或导致字典序错乱。
3. **区分标量索引与数组多值索引**：标量路径使用虚拟生成列或函数索引，JSON 数组成员检索需使用 MySQL 8.0.17+ 提供的 `CAST(... AS ... ARRAY)` 多值索引配合 `MEMBER OF` 或 `JSON_OVERLAPS`。
4. **控制单表派生索引总数**：每个生成列索引与函数索引都会在写入时触发 B+Tree 维护开销，单表 JSON 派生索引数量宜控制在合理上限内，优先利用复合索引与覆盖索引减少回表。

### 8.2 生产环境上线前核查清单

| 检查维度 | 核查方法与操作动作 | 通过标准 | 风险等级 |
| :--- | :--- | :--- | :--- |
| 表结构与列类型 | 检查 `SHOW CREATE TABLE` 输出 | 优先采用 `VIRTUAL` 或函数索引，数值/日期带 `CAST` | 高 |
| 执行计划验证 | 对目标 SQL 执行 `EXPLAIN` | `type` 为 `ref` 或 `range`，非 `ALL` 全表扫描 | 极高 |
| 字符集一致性 | 比对索引列与连接默认排序规则 | 二者排序规则一致，无隐式字符集转换 | 高 |
| 写入空间评估 | 依据总行数与键值宽度估算索引增量 | 磁盘剩余空间与缓冲池余量均满足 2 倍峰值 | 中 |
| 在线 DDL 策略 | 显式声明 `ALGORITHM` 与 `LOCK` | 加虚拟列用 `INSTANT`，加索引用 `INPLACE` | 极高 |
| 数组多值约束 | 核查多值索引是否混用 `ORDER BY` | 复合索引至多含 1 个多值键，无非法排序依赖 | 中 |
