# MySQL 8.0 Online DDL 算法对比解析：INSTANT、INPLACE 与 COPY 边界

> MySQL 8.0 提供了 `COPY`、`INPLACE` 与 `INSTANT` 三层 DDL 算法体系，但不同语句、行格式与字符集边界会触发差异极大的锁阻塞与磁盘开销。本文从 InnoDB 底层机制出发，系统解析三类算法的执行路径、行版本演进、隐式降级条件与容量推导方法。

## 一、三类 DDL 算法架构与演进边界

在早期 MySQL 版本中，多数 `ALTER TABLE` 需在服务层建临时表并逐行拷贝，变更期间写入完全阻塞。随着单表体积增长，锁表时长与数据量呈线性正相关，在线业务难以承受长时写入中断。

自 MySQL 5.6 引入存储引擎层 Online DDL，到 8.0 落地纯元数据修改的 `INSTANT` 算法，表结构变更逐步形成三级分层架构，实现了从“全量拷贝锁写”向“毫秒级元数据提交”的演进。

### 1.1 表结构变更的锁阻塞根源

数据库修改表结构时，必须在逻辑元数据与物理数据页之间保持强一致。若并发 DML 正在读取旧格式聚簇索引页而 DDL 同时改写列偏移量，就会引发记录解析错乱或崩溃恢复失败。

为此，MySQL 在服务层使用元数据锁（Metadata Lock，MDL）保护表定义，在引擎层通过重建与增量日志协调并发写入。三类算法的本质差异，在于物理数据重写范围及排他 MDL 的持续时长。

### 1.2 三种算法的执行模型划分

按物理改动成本由低到高，MySQL 8.0 的 DDL 算法分为 `INSTANT`、`INPLACE` 与 `COPY`。其中 `INPLACE` 按是否重建聚簇索引，又分为原地不重建（No-Rebuild）与原地重建（Rebuild）两条路径。

```mermaid
flowchart TD
    A["ALTER TABLE 请求"] --> B{"满足 INSTANT 条件"}
    B -- "是" --> C["INSTANT: 仅改数据字典与行版本"]
    B -- "否" --> D{"支持 InnoDB 原地执行"}
    D -- "是" --> E{"是否重建聚簇索引"}
    E -- "否" --> F["INPLACE (No-Rebuild): 局部索引或元数据变更"]
    E -- "是" --> G["INPLACE (Rebuild): 临时 ibd 与 row_log"]
    D -- "否" --> H["COPY: 服务层临时表全量拷贝"]
```

未显式指定 `ALGORITHM` 时，MySQL 按 `INSTANT -> INPLACE -> COPY` 优先级自动选路。一旦命中限制条件就会静默降级，因此生产变更应显式声明算法与锁策略以实现快速失败拦截。

| 对比维度 | INSTANT | INPLACE (No-Rebuild) | INPLACE (Rebuild) | COPY |
| --- | --- | --- | --- | --- |
| 执行层级 | InnoDB 数据字典层 | InnoDB 引擎层 | InnoDB 引擎层 | MySQL Server 层 |
| 物理数据拷贝 | 无数据拷贝 | 无全表拷贝 | 重建聚簇与二级索引 | 临时表逐行拷贝 |
| 临时磁盘占用 | 几乎为零 | 索引排序临时文件 | 约等于原表体积 | 原表体积加 Undo/Redo |
| 并发 DML 能力 | 允许并发读写 | 通常允许 `LOCK=NONE` | 多数允许 `LOCK=NONE` | 阻塞全部写操作 |
| 失败回滚成本 | 极低，原子撤销 | 低，清理局部索引 | 中等，删临时 `.ibd` | 极高，需回滚大事务 |

## 二、COPY 算法执行流程与锁代价分析

`COPY` 是最通用的 DDL 算法，由 Server 层统一驱动，不依赖引擎的在线特性。当表引擎不支持原地变更，或列定义涉及跨格式存储转换时，系统必然退化为 `COPY` 模式。

### 2.1 临时表重建与全量拷贝

执行 `COPY` 时，Server 层先按新结构创建隐藏临时表，并持有目标表的 `SHARED_NO_WRITE` 元数据锁。在此期间并发连接仍可 `SELECT`，但所有 `INSERT`、`UPDATE`、`DELETE` 均被阻塞。

随后服务端开启内部事务，逐行读取原表记录并转换格式写入临时表。该过程完整经过 Buffer Pool、Redo Log 与 Undo Log，既消耗大量 I/O 与 CPU，也会将业务热点页从缓冲池挤出。

```sql
-- 显式指定 COPY 算法演示字段类型升级
ALTER TABLE orders_demo
    MODIFY COLUMN amount DECIMAL(18, 4) NOT NULL DEFAULT 0.0000,
    ALGORITHM=COPY,
    LOCK=SHARED;

-- 在另一会话观察 COPY 阶段进度
SELECT THREAD_ID, EVENT_NAME, WORK_COMPLETED, WORK_ESTIMATED
FROM performance_schema.events_stages_current
WHERE EVENT_NAME LIKE 'stage/sql/copy to tmp table%';
```

全量拷贝结束后，Server 层短暂将 MDL 升级为 `EXCLUSIVE`，原子替换原表与临时表的字典映射，最后删除旧表物理文件并释放锁资源。

### 2.2 事务回滚与写入阻塞边界

`COPY` 的核心风险不仅在于写阻塞窗口不可控，更在于中断回滚代价极高。由于全部拷贝操作处于单一庞大事务内，中途执行 `KILL QUERY` 会触发 InnoDB 依据 Undo Log 逆向回滚已拷贝记录。

在大表场景下，强行取消 `COPY` 的回滚耗时常接近正向执行时间，且回滚结束前锁仍不会释放。因此除极小配置表外，生产环境应严禁对核心业务表直接触发 `COPY` 算法。

## 三、INPLACE 算法重建机制与并发日志

`INPLACE` 将变更逻辑下沉至 InnoDB 引擎内部，绕过了 Server 层逐行编解码和常规 Undo 开销，并通过增量行日志支持变更期间的并发读写。

### 3.1 准备执行与提交三阶段

无论 `INPLACE` 是否重建聚簇索引，均划分为准备（Prepare）、执行（Execute）与提交（Commit）三个阶段。只有首尾阶段短暂持有排他 MDL，耗时最长的执行阶段可降级锁级别以放行并发 DML。

```mermaid
sequenceDiagram
    participant DDL as "DDL 会话"
    participant MDL as "MDL 管理器"
    participant Engine as "InnoDB 与 row_log"
    participant App as "并发 DML"

    DDL->>MDL: "1. 申请 EXCLUSIVE MDL (Prepare)"
    DDL->>Engine: "初始化新索引或临时表及 row_log"
    DDL->>MDL: "2. 降级为 SHARED_UPGRADABLE (Execute)"
    par "并发执行"
        DDL->>Engine: "扫描聚簇索引并批量构建新页"
    and "持续写入"
        App->>Engine: "正常读写并追加变更至 row_log"
    end
    DDL->>MDL: "3. 升级为 EXCLUSIVE MDL (Commit)"
    DDL->>Engine: "回放尾部 row_log 并原子切字典"
    DDL->>MDL: "释放 MDL"
```

准备阶段用于创建中间数据字典对象及临时 `.ibd` 文件（重建类操作），并初始化行变更日志结构。执行阶段按主键顺序扫描并批量构建新 B+ 树页，页填充率高且顺序写性能远优于 `COPY`。

### 3.2 行变更日志缓存与溢写

在 `LOCK=NONE` 并发执行期间，所有写操作除更新旧表外，还会同步写入 `row_log` 缓冲区。该日志总上限由 `innodb_online_alter_log_max_size` 控制，默认仅为 `128 MB`。

内存块写满后，引擎会向临时磁盘文件溢写，但总增量不得超过上述阈值。若高并发写入表在重建期间日志超限，DDL 会报错 `ERROR 1799 (HY000)` 并自动回滚，在线 DML 事务不受影响。

```sql
-- 调整在线 DDL 增量日志上限（假设调至 1GB）与并行排序参数
SET GLOBAL innodb_online_alter_log_max_size = 1073741824;
SET SESSION innodb_ddl_threads = 4;
SET SESSION innodb_ddl_buffer_size = 16777216;

-- 显式要求 INPLACE 且允许并发读写
ALTER TABLE user_events
    ADD INDEX idx_user_created (user_id, created_at),
    ALGORITHM=INPLACE,
    LOCK=NONE;
```

自 MySQL 8.0.27 起，InnoDB 新增 `innodb_ddl_threads`（默认 4）与 `innodb_ddl_buffer_size`（默认 1 MB）会话参数，支持多线程并行扫描与归并排序，大幅加速大表二级索引构建。

### 3.3 原地改元数据与表重建差异

同属 `INPLACE`，不重建表与重建表在资源消耗上差距悬殊。删除索引、重命名索引或同前缀区间扩宽 `VARCHAR` 仅改动数据字典，几乎不占用额外磁盘空间。

而修改行格式、重建聚簇索引或执行 `OPTIMIZE TABLE` 等重建类操作，需在数据目录生成完整的临时 `.ibd` 文件。执行前须确认数据盘剩余空间大于原表 1.2 倍，并检查 `innodb_tmpdir` 分区余量。

## 四、INSTANT 元数据机制与行版本

`INSTANT` 的核心设计是“延迟物理改写，即时提交元数据”。变更时不拷贝数据行，也不重建任何数据页，仅更新事务型数据字典与版本映射，执行耗时与表大小无关，通常在毫秒级完成。

### 4.1 8.0.12 末尾加列元数据

MySQL 8.0.12 首次引入 `INSTANT`，重点支持表末尾追加列。引擎在数据字典记录 `INSTANT_COLS` 历史列数，并将新增列的初始默认值保存在聚簇索引的一条隐藏元数据记录中。

历史数据页完全保持原样，不产生写放大。后续查询读到旧格式记录时，引擎比对物理字段数与表总列数，自动从元数据记录补齐缺失列的默认值；新写入或更新的行则按最新结构落盘。

### 4.2 8.0.29 任意位置行版本

8.0.12 无法支持中间插列或删除列，遇到此类语句仍需退化为 `INPLACE` 全表重建。为此，MySQL 8.0.29 正式引入行版本（Row Versioning）机制，将 `INSTANT` 扩展至任意位置 `ADD COLUMN` 与 `DROP COLUMN`。

每次执行 `INSTANT` 加删列，表版本号递增 1，变更后写入的新行在记录头 `INFO_BITS` 置位并附带 1 字节 `ROW_VERSION`。数据字典则维护每列的 `VERSION_ADDED` 与 `VERSION_DROPPED` 区间。

读取任意记录时，InnoDB 依据该行携带的版本号对照列生命周期区间，即可精确还原字段物理布局，无需即时改写存量数据页。

| MySQL 8.0 版本 | 核心 INSTANT 能力 | 底层元数据标识 | 关键边界与行为特征 |
| --- | --- | --- | --- |
| 8.0.12 | 末尾 `ADD COLUMN`、改默认值、末尾扩 `ENUM` | `INSTANT_COLS` 与首条元数据记录 | 仅限末尾加列；不支持删列与压缩表 |
| 8.0.13 | 非引用场景下 `INSTANT` 重命名普通列 | 数据字典列名称映射 | 被外键引用的列受限 |
| 8.0.29 | 任意位置 `ADD COLUMN` 与 `DROP COLUMN` | `TOTAL_ROW_VERSIONS` 与列版本区间 | 单表上限 64 版本；删列不立即释放空间 |
| 8.0.32 及以上 | 增强 `REDUNDANT` 行格式与恢复一致性 | 沿用 8.0.29 行版本模型 | 修复多版本跨升级与崩溃恢复边界缺陷 |

### 4.3 64 次上限与表空间回收

为控制元数据膨胀，MySQL 8.0.29 将单表最大行版本数限制为 64。每执行一次 `INSTANT` 加删列，`TOTAL_ROW_VERSIONS` 加 1；单条语句同时增删多列仅计 1 个新版本。

当版本数达到 64 后，再次发起 `INSTANT` 变更将触发 `ERROR 4080 (HY000)` 错误。此时必须执行 `OPTIMIZE TABLE` 或 `ALTER TABLE ... ENGINE=InnoDB` 全表重建，以统一历史行格式并将版本号归零。

```sql
-- 查询表的行版本水位与各列生命周期
SELECT NAME, INSTANT_COLS, TOTAL_ROW_VERSIONS
FROM INFORMATION_SCHEMA.INNODB_TABLES
WHERE NAME = 'app_db/orders_demo';

SELECT c.NAME AS col_name, c.VERSION_ADDED, c.VERSION_DROPPED
FROM INFORMATION_SCHEMA.INNODB_COLUMNS c
JOIN INFORMATION_SCHEMA.INNODB_TABLES t ON c.TABLE_ID = t.TABLE_ID
WHERE t.NAME = 'app_db/orders_demo';

-- 版本逼近 64 或需回收删列空间时执行重建归零
ALTER TABLE app_db.orders_demo ENGINE=InnoDB, ALGORITHM=INPLACE, LOCK=NONE;
```

此外，`INSTANT` 执行 `DROP COLUMN` 属于逻辑删除，旧记录中该列占用的字节不会立即释放，需待后续更新覆盖或整表重建后才归还空间。压缩表（`ROW_FORMAT=COMPRESSED`）、全文索引表及临时表均不支持 `INSTANT` 加删列。

## 五、常见 DDL 操作的算法支持边界

线上变更故障常源于对细微存储边界的误判，导致预期走 `INSTANT` 或 `INPLACE` 的语句在底层静默降级为重建甚至 `COPY` 锁写。

### 5.1 列增删改与默认值约束

`VARCHAR` 扩容是最常见的隐式降级陷阱。InnoDB 对最大字节数不超过 `255` 字节的变长列使用 `1` 字节长度前缀，超过 `255` 字节则需扩展为 `2` 字节长度前缀。

在 `utf8mb4` 下单字符最多占 `4` 字节，`VARCHAR(63)` 上限为 `252` 字节，而 `VARCHAR(64)` 为 `256` 字节。因此 `50 -> 63` 仅需 `INPLACE` 改元数据，而 `63 -> 100` 跨越 255 字节阈值，会强制回退为 `COPY`。

缩小 `VARCHAR` 长度（如 `100 -> 80`）或变更列数据类型（如 `INT -> BIGINT`）同样不支持 `INPLACE`，必然触发 `COPY`。将允许 `NULL` 的列改为 `NOT NULL` 也需要全表扫描校验并重建。

```sql
-- 1. utf8mb4 下 50 -> 63 未跨 255 字节边界，支持 INPLACE 不重建
ALTER TABLE customer_profile
    MODIFY COLUMN nickname VARCHAR(63) NOT NULL DEFAULT '',
    ALGORITHM=INPLACE, LOCK=NONE;

-- 2. utf8mb4 下 63 -> 100 跨 255 字节边界，显式声明 INPLACE 直接报错拦截
ALTER TABLE customer_profile
    MODIFY COLUMN nickname VARCHAR(100) NOT NULL DEFAULT '',
    ALGORITHM=INPLACE, LOCK=NONE;

-- 3. 8.0.29+ 显式使用 INSTANT 指定位置加列，杜绝隐式降级
ALTER TABLE customer_profile
    ADD COLUMN tier_code TINYINT NOT NULL DEFAULT 0 AFTER nickname,
    ALGORITHM=INSTANT;
```

### 5.2 索引变更与主键重排规则

创建或删除二级索引均支持 `INPLACE` 且不重建聚簇索引，允许 `LOCK=NONE`。但创建 `UNIQUE` 索引期间，若并发写入了重复键值，提交阶段回放 `row_log` 时会因唯一约束冲突导致 DDL 失败回滚。

主键变更则影响整个聚簇索引结构，必然引发全表与全部二级索引物理重建。其中单纯 `DROP PRIMARY KEY` 会退化为 `COPY`，而先删后加组合语句 `DROP PRIMARY KEY, ADD PRIMARY KEY` 支持 `INPLACE` 重建。

| 常见 DDL 操作 | 8.0.29+ 最优算法 | 重建聚簇索引 | 允许并发写 | 核心边界与隐式降级条件 |
| --- | --- | --- | --- | --- |
| 末尾或中间 `ADD COLUMN` | `INSTANT` | 否 | 是 | 压缩表、全文索引或版本达 64 时降级 `INPLACE` 重建 |
| 无索引普通列 `DROP COLUMN` | `INSTANT` | 否 | 是 | 列属于索引、外键或版本达 64 时无法走 `INSTANT` |
| `VARCHAR` 同前缀区间扩容 | `INPLACE` | 否 | 是 | `utf8mb4` 跨越 `63 -> 64` 字符阈值强制回退 `COPY` |
| `VARCHAR` 缩容或修改列类型 | `COPY` | 是（临时表） | 否 | 必然锁写，大表严禁原生直接执行 |
| `ADD INDEX` / `DROP INDEX` | `INPLACE` | 否 | 是 | 首次建 `FULLTEXT` 缺 `FTS_DOC_ID` 时重建并锁写 |
| `DROP` 并 `ADD PRIMARY KEY` | `INPLACE` | 是 | 是 | 单纯 `DROP PRIMARY KEY` 退化为 `COPY` |
| `ALTER COLUMN SET DEFAULT` | `INSTANT` | 否 | 是 | 纯数据字典更新，零数据页触碰 |
| `CONVERT TO CHARACTER SET` | `COPY` | 是（临时表） | 否 | 涉及编码重算与索引键值重构，必然全表拷贝 |

### 5.3 表属性调整与隐式回退

调整 `AUTO_INCREMENT` 计数、修改表注释与重命名表均为轻量级元数据更新。但修改 `ROW_FORMAT`、调整 `KEY_BLOCK_SIZE` 或执行 `ALTER TABLE ... FORCE` 会触发全表 `INPLACE` 重建。

组合语句污染是另一类隐蔽陷阱。若同一条 `ALTER TABLE` 同时包含 `INSTANT` 加列与 `COPY` 改类型，整条语句将按最重路径执行。建议按算法层级拆分语句，避免轻量操作被连带拖慢。

## 六、元数据锁 MDL 与并发调度冲突

即便 DDL 命中毫秒级 `INSTANT` 算法，高并发场景下仍可能引发全局连接超时。根因在于所有 DDL 都必须经过服务层元数据锁（MDL）的排他队列调度。

### 6.1 共享与排他元数据锁队列

MySQL 中所有表访问语句在执行之初申请对应 MDL，且直到整个事务提交或回滚后才释放。普通查询持 `SHARED_READ`，普通写入持 `SHARED_WRITE`，二者彼此兼容可自由并发。

而 DDL 在准备与提交阶段（以及 `INSTANT` 执行瞬间）必须申请 `EXCLUSIVE` 排他锁，与任意共享锁互斥。只有当表上所有早先开始的活跃事务结束，DDL 才能成功获锁。

### 6.2 长事务阻塞链的成因分析

为防止高频读写使 DDL 永久饥饿，MDL 队列赋予排他锁更高的等待优先级。但在存在未提交长事务时，该机制会引发级联阻塞链：

1. 连接 A 开启事务并执行慢查询或闲置未提交，持续持有目标表 `SHARED_READ` 锁。
2. 连接 B 发起 `INSTANT` 加列请求 `EXCLUSIVE` 锁，因与连接 A 冲突而挂起等待。
3. 随后到达的业务读写请求尝试申请共享锁，被队列前端高优先级的连接 B 全部挡住。

最终导致一条原本只需几毫秒的元数据变更，因为前方单个长事务而拖垮整张表的全部读写流量，迅速耗尽应用与数据库连接池。

### 6.3 锁等待超时与安全中断

防范 MDL 阻塞扩散的核心措施是收紧 DDL 会话的 `lock_wait_timeout`。该参数全局默认值高达 `31536000` 秒，不覆盖则意味着 DDL 将无限期阻塞后续流量。

在 DDL 会话前置执行 `SET SESSION lock_wait_timeout = 5`，若 5 秒内未抢到排他锁则立即报错退出，瞬间释放后方排队流量，再由变更脚本在退避后安全重试。

```bash
# 排查目标表当前 MDL 持有者与长事务阻塞源
mysql -h 127.0.0.1 -u ddl_ops -p -e "
SET SESSION lock_wait_timeout = 5;
SELECT
  ml.OBJECT_SCHEMA, ml.OBJECT_NAME, ml.LOCK_TYPE, ml.LOCK_STATUS,
  t.PROCESSLIST_ID AS conn_id, trx.trx_started,
  LEFT(t.PROCESSLIST_INFO, 80) AS sql_snippet
FROM performance_schema.metadata_locks ml
JOIN performance_schema.threads t ON ml.OWNER_THREAD_ID = t.THREAD_ID
LEFT JOIN information_schema.innodb_trx trx ON t.PROCESSLIST_ID = trx.trx_mysql_thread_id
WHERE ml.OBJECT_NAME = 'orders_demo';
"
```

分析排查结果时，应优先锁定 `LOCK_STATUS = 'GRANTED'` 且 `trx_started` 最早的源头会话，精准评估终止该长事务还是延后 DDL 窗口。

## 七、主从复制延迟与大表变更成本推导

在单机视角下，`INPLACE` 已具备良好的并发读写能力；但在主从复制架构中，大表原生重建仍会造成剧烈的复制延迟尖峰与存储压力。

### 7.1 从库重放与延迟放大机制

无论 binlog 格式为 `ROW` 还是 `MIXED`，DDL 均以语句形式在主库执行提交后才写入 binlog。假设主库执行大表重建耗时 600 秒，从库在第 600 秒后才收到该语句并独立重放。

从库重放同样耗时约 600 秒。在开启 `replica_preserve_commit_order=ON` 保序并行复制的集群中，后续提交事务会被挡在该 DDL 之后，造成从库只读延迟出现数百秒尖峰，冲击读写分离业务。

### 7.2 大表重建耗时与缓存推导

变更大表前应通过量化模型评估耗时、临时盘与 `row_log` 峰值。以下脚本使用假设输入进行公式推导演示（全部数值均为假设输入，不代表特定硬件实测结果）。

```python
# 以下参数均为假设输入，用于大表 INPLACE 重建成本推导演示
table_size_gb = 80.0          # 假设目标表物理体积 80 GB
effective_io_mbps = 120.0     # 假设有效顺序重建吞吐 120 MB/s
write_qps = 1500              # 假设变更期间表平均写 QPS 为 1500
avg_row_log_bytes = 320       # 假设单次写操作 row_log 平均 320 字节
safety_factor = 1.5           # 预留 1.5 倍冗余系数

rebuild_sec = (table_size_gb * 1024) / effective_io_mbps
temp_disk_gb = table_size_gb * 1.25
row_log_mb = (write_qps * avg_row_log_bytes * rebuild_sec) / (1024 ** 2)
recommended_log_mb = row_log_mb * safety_factor

print(f"推导重建耗时: {rebuild_sec:.1f} 秒")
print(f"建议可用磁盘: {temp_disk_gb:.1f} GB")
print(f"推导 row_log 峰值: {row_log_mb:.1f} MB, 建议阈值: {recommended_log_mb:.0f} MB")
```

按上述假设输入推导，80 GB 表重建约需 682.7 秒，产生约 312.5 MB 增量日志，安全阈值需调至 469 MB 以上（默认 128 MB 将直接溢出），且从库将面临超 11 分钟复制延迟。

### 7.3 外部无锁工具协同决策

当原生 DDL 需触发大表重建、`COPY` 锁写或复制延迟超标时，应切换至 `gh-ost` 或 `pt-online-schema-change`。这类工具通过影子表分块拷贝与实时限流机制，将单次大延迟拆解为可控的平稳写入。

| 评估维度 | 原生 INSTANT | 原生 INPLACE | 外部工具 gh-ost | 外部工具 pt-osc |
| --- | --- | --- | --- | --- |
| 典型适用场景 | 8.0.29+ 加删列、改默认值 | 中小表建索引或可容忍延迟重建 | 大表改类型、重建与严控延迟 | 无触发器冲突的常规大表重建 |
| 复制延迟控制 | 几乎无延迟 | 无法中途限流，易现延迟尖峰 | 实时探测从库延迟并动态限流 | 按阈值暂停分批拷贝 |
| 触发器与外键 | 受外键引用列限制 | 支持外键，不依赖触发器 | 无触发器开销，外键支持受限 | 依赖触发器，原表有触发器会冲突 |
| 空间与总耗时 | 零增空间，毫秒级 | 需 1.2 倍空间，单次较快 | 需 1 倍影子表空间，平稳耗时较长 | 需 1 倍影子表空间，触发器增写 |

生产实践中应按层级协同：支持 `INSTANT` 的变更优先原生直连；中小表不重建类 `INPLACE` 配短超时直连执行；涉及大表重建或 `COPY` 时交由 `gh-ost` 等可限流工具护航。

## 八、线上变更验证规范与检查清单

将算法边界固化为自动化门禁策略，可有效拦截隐式降级、行版本耗尽与超阈大表直连变更。以下 YAML 展示了声明式 DDL 审核门禁配置示例。

```yaml
ddl_gatekeeper_policy:
  version: "1.0"
  session_guards:
    lock_wait_timeout_sec: 5
    max_retry_attempts: 3
    retry_backoff_sec: 10
  instant_rules:
    max_row_versions_warning: 50
    max_row_versions_block: 60
    require_explicit_algorithm: true
  native_inplace_limits:
    max_rebuild_table_gb: 20
    min_free_disk_ratio: 1.3
    min_online_alter_log_mb: 512
  external_tool_routing:
    trigger_on_copy_gt_mb: 500
    trigger_on_rebuild_gt_gb: 20
    preferred_tool: "gh-ost"
    max_replica_lag_sec: 5
```

### 8.1 核心技术边界要点总结

MySQL 8.0 Online DDL 的工程实践可归纳为四项核心原则：

- **显式声明算法与锁模式**：避免依赖隐式推导，利用 `ALGORITHM=INSTANT` 或 `ALGORITHM=INPLACE, LOCK=NONE` 拦截非预期降级。
- **监控行版本与空间回收**：8.0.29+ 的 `INSTANT` 受 64 次版本硬上限约束，且逻辑删列不即时回收磁盘，需结合水位监控定期规划重建。
- **隔离 MDL 长事务雪崩**：无论算法多快都需获取排他 MDL，必须通过短 `lock_wait_timeout` 实现快速失败与安全退避重试。
- **区分单机在线与集群无感**：评估大表重建时须同步核算 `row_log` 峰值、磁盘余量与从库串行重放延迟，超阈值即路由外部限流工具。

### 8.2 生产变更上线检查清单

生产执行 DDL 前建议逐项确认以下检查点：

- [ ] **实例版本与行格式核验**：确认小版本号（是否 8.0.29+）及表 `ROW_FORMAT` 非 `COMPRESSED`、无全文索引限制。
- [ ] **行版本水位巡检**：查询 `INNODB_TABLES` 确认 `TOTAL_ROW_VERSIONS` 远低于 64，逼近阈值则先规划重建归零。
- [ ] **测试库显式语法预演**：在同构测试环境带 `ALGORITHM` 与 `LOCK` 子句试跑，验证不会触发降级报错。
- [ ] **拆分混合操作语句**：排查并拆分把 `INSTANT` 加列与 `COPY` 改类型写在同一条 `ALTER TABLE` 的语句。
- [ ] **注入会话锁超时**：强制执行 `SET SESSION lock_wait_timeout = 5`，杜绝默认一年超时引发连接堆积。
- [ ] **长事务与复制基线确认**：排查 `innodb_trx` 无未提交长事务，且各从库复制延迟处于健康基线。
- [ ] **磁盘与缓存容量校验**：确认数据盘剩余空间、排序临时目录及 `innodb_online_alter_log_max_size` 满足冗余。
- [ ] **止损预案与监控就位**：明确中断回滚成本差异，变更期间持续观测活跃连接数、MDL 队列与从库延迟。
