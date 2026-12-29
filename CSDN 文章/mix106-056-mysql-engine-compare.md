# MySQL 存储引擎对比实战：InnoDB 与 MyISAM 迁移评估

> 去年双十一前一周，我们一套沿用七年的订单日志库在凌晨跑批时连续触发了三次全表锁死，前端接口 502 告警响了一整夜。
>
> 罪魁祸首不是慢 SQL 写错了语法，而是底层表仍停留在 MyISAM 引擎。当团队决定把 42 张核心表迁往 InnoDB 时，真正的难点并非「改一句 ALTER TABLE」。
>
> 停机窗口怎么压进 20 分钟、自增主键冲突怎么防、磁盘容量翻倍如何兜底、迁移后如何安全回滚，才是这次评估最值钱的部分。下面我把整套复盘、压测数据和切换方案完整摊开。

## 一、一次锁表事故引发的迁移复盘

### 1.1 故障时间线与根因定位

那天凌晨 02:15，数据同步任务向 `order_audit_log` 执行了一批累计 120 万行的大事务更新，耗时从日常的 4 秒飙升至 680 秒。同一时间，前台订单查询接口的 P99 延迟从 18 毫秒涨到 9.4 秒，监控面板上大量连接处于 `Waiting for table level lock`。

我把现场抓到的 `SHOW ENGINE INNODB STATUS` 导出后立刻发现异常：业务库中 40% 的日志表与工单表虽然运行在 MySQL 5.7，引擎却仍是历史遗留的 MyISAM。MyISAM 只支持表级读写锁，写事务一旦持锁，所有读写请求只能排队。

更棘手的是，这批表在 2018 年曾用过多表 UNION 拼接做分页查询，早年为了节省磁盘空间关掉了 InnoDB 的双写缓冲与完整事务日志。事故发生后，DBA 临时拆分了批处理事务，把单条 UPDATE 控制在 500 行以内，才勉强熬过双十一流量峰值。

### 1.2 迁移成本与停机边界

复盘会上我们把问题分成两面看：MyISAM 在只读报表与历史归档场景下确实轻便，但面对高并发写、局部索引更新和崩溃恢复，它已经严重拖累 SLA。核心指标要求把交易链路 P99 压回 50 毫秒以内，并实现秒级崩溃恢复。

业务方给出的硬约束很清晰：核心表迁移可接受的最大不可写窗口不超过 20 分钟，历史冷表不超过 2 小时，且不能改变对外接口协议。这决定了我们不能照搬教科书里的「停服 mysqldump + ALTER TABLE」，必须做量化评估与在线双写切换。

我们把待迁移的 42 张表先做了资产摸底：总数据量约 1.82TB，日均增量 26GB，峰值连接 1,400，主库整点 QPS 最高冲到 1.2 万。其中 5 张交互极低的纯冷归档表被划入二期，其余在线表必须在双十一封网前完成切换，绝不允许留下半途而废的混合引擎状态。

```mermaid
flowchart TD
    A["采集表元数据与慢查询"] --> B["压测基准与容量核算"]
    B --> C{"五维风险打分"}
    C -->|"低风险只读表"| D["低峰期直接 ALTER TABLE"]
    C -->|"高风险在线表"| E["新建 InnoDB 影子表 + CDC 双写"]
    E --> F["增量追平与全量校验"]
    F --> G{"差异行是否为零"}
    G -->|"否"| H["自动补偿并告警"]
    H --> F
    G -->|"是"| I["短锁切流 + 只读观察 30 分钟"]
    I --> J["保留 MyISAM 只读快照 72 小时"]
```

## 二、核心架构差异与性能边界评估

### 2.1 存储结构与索引机制

很多人背八股文只记住「MyISAM 不支持事务」，实际做迁移选型时，索引组织方式和缓冲池利用率的影响同样致命。InnoDB 使用聚簇索引，主键与行数据存放在同一棵 B+ 树叶子节点，二级索引保存的是主键值。

MyISAM 把数据文件 `.MYD` 与索引文件 `.MYI` 彻底拆开，二级索引叶子直接存行指针。这套设计对纯 COUNT 和全表顺序扫描很友好，因为它的缓存池 `key_buffer_size` 只缓存索引，不缓存数据页。

迁移到 InnoDB 后，热数据全部进入 `innodb_buffer_pool_size`，我们实测把 64GB 内存主机的缓冲池从默认 128MB 调到 44GB 后，随机点查 P99 从 61 毫秒降到 9 毫秒，但内存占用明显上升，必须重新评估同机混部预算。

另一个细节常被忽略：如果原表用 36 字节的 UUID 做主键，迁到 InnoDB 聚簇索引后，所有二级索引叶子节点都要冗余存一份 UUID，索引体积会比自增 `BIGINT` 膨胀近一倍。我们在设计影子表时把 6 张长字符串主键表改成了递增代理键加唯一业务键。

### 2.2 并发锁与事务能力

并发读写是最核心的分水岭。MyISAM 任何 DML 都会获取表级排他锁，查询与更新无法真正并行；表数据量在千万级之前问题不明显，一旦并发连接超过 80，锁等待便呈指数级恶化。

InnoDB 采用行级锁加 MVCC 多版本读，普通 SELECT 不会阻塞 INSERT 或 UPDATE。回收空间方面，MyISAM 的 DELETE 会立刻在数据文件里打洞并留下碎片，通常要周期性执行 `OPTIMIZE TABLE`；InnoDB 借助 B+ 树页分裂与 purge 线程异步清理，但仍需关注长事务导致的 undo 膨胀。

再补一个容易忽略的差异：MyISAM 的 `AUTO_INCREMENT` 主键只维护在内存计数器里，重启或批量混插时可能产生回退与空洞；InnoDB 在 5.7 及以上版本把自增计数器持久化，重放 binlog 时复制一致性高得多。

在批量导入历史数据时，我们还专门对比了自增锁模式：默认模式会串行阻塞 `INSERT ... SELECT`，切到 `innodb_autoinc_lock_mode=2` 后批量灌数吞吐提升约 23%。不过上线前必须确认业务没有依赖连续无空洞的自增序号做分页或流水单号，否则需要回退到模式 1。

| 评估维度 | MyISAM 特性 | InnoDB 特性 | 迁移注意事项 |
|---|---|---|---|
| 事务与原子性 | 不支持回滚，崩溃易损坏表 | 支持 ACID、Savepoint 与崩溃恢复 | 依赖非事务表的脚本需拆分改造 |
| 锁粒度 | 表级锁，读写互斥 | 行级锁 + MVCC 一致性快照读 | 无主键表要补业务唯一键防全表锁 |
| 外键与约束 | 不支持外键检查 | 支持外键、CHECK 与行锁等待 | 历史逻辑外键需核对孤儿数据 |
| 磁盘占用 | 数据与索引分离，空间紧致 | 含 undo、回滚段与填充页，约多 30%~60% | 提前扩容并规划独立数据盘 |
| 全文与部分索引 | 支持旧式 FULLTEXT | 5.6+ 支持原生 FULLTEXT 与空间索引 | 中文分词行为需回归测试 |

## 三、量化压测方法与数据指标基线

### 3.1 压测环境与数据模型

拍脑袋选型最容易出事故。我搭建了一套与生产硬件同规格的压测集群：两台 16 核 64GB NVMe 机器，MySQL 版本统一为 5.7.42，单表 2,000 万行订单明细，单行约 420 字节，分别用 MyISAM 和 InnoDB 建表并构造完全一致的数据集。

压测工具选用 `sysbench 1.0.20`，同时辅以自研 Python 脚本模拟真实业务热点：70% 主键点查、20% 二级索引范围查询、10% 按订单号批量更新。这样避免纯 OLTP 测试掩盖二级索引回表和写放大问题。

在开始压测前，我们先执行元数据盘点，把没有主键、包含 NULL 业务键、以及仍存在外键缺失的表全部标记为高风险项，防止压测通过但上线报错。

```sql
-- 盘点现存 MyISAM 表规模、主键情况与碎片率
SELECT
  t.TABLE_SCHEMA,
  t.TABLE_NAME,
  t.ENGINE,
  t.TABLE_ROWS,
  ROUND((t.DATA_LENGTH + t.INDEX_LENGTH) / 1024 / 1024, 1) AS total_mb,
  t.DATA_FREE_MB,
  COUNT(DISTINCT IF(k.COLUMN_NAME = 'PRIMARY', k.COLUMN_NAME, NULL)) AS pk_cols
FROM information_schema.TABLES t
LEFT JOIN information_schema.KEY_COLUMN_USAGE k
  ON k.TABLE_SCHEMA = t.TABLE_SCHEMA
 AND k.TABLE_NAME = t.TABLE_NAME
WHERE t.TABLE_SCHEMA = 'trade_prod'
  AND t.ENGINE = 'MyISAM'
GROUP BY t.TABLE_SCHEMA, t.TABLE_NAME, t.ENGINE,
         t.TABLE_ROWS, t.DATA_LENGTH, t.INDEX_LENGTH, t.DATA_FREE_MB
ORDER BY total_mb DESC
LIMIT 50;
```

### 3.2 吞吐延迟对比结论

经过持续 30 分钟的稳态压测，我们发现结论远比「InnoDB 全面胜出」复杂。在纯只读、并发 32 的连接下，MyISAM 的点查吞吐达到 6.1 万 QPS，反而比 InnoDB 的 5.4 万 QPS 高出约 12%，因为少了一层二级索引回表和 MVCC 可见性判断。

但当并发提高到 128 并混入 10% 更新时，MyISAM 吞吐断崖式跌到 4,200 TPS，P99 延迟飙升到 3.8 秒；InnoDB 凭借行锁保持 3.1 万 TPS，P99 仅 42 毫秒，读写混合吞吐差距拉开 7 倍以上。

同时我们记录了存储膨胀比例：相同 2,000 万行数据，MyISAM 占用 18.6GB，InnoDB 在关闭 `innodb_file_per_table` 以外的冗余并设置 `innodb_file_per_table=1` 后占用 26.4GB，增幅 41.9%，这是容量预算里必须提前算进去的硬成本。

针对二级索引范围查，我也抽查了 3 条迁移前后的执行计划。原本 MyISAM 靠宽松扫描硬扛的查询，在 InnoDB 上出现大量随机回表读；我们补充了 2 个联合覆盖索引，并改写 1 条分页 SQL 为延迟关联，把最慢一条查询从 920 毫秒压回 15 毫秒。

| 压测场景 | 并发连接 | MyISAM 吞吐 | InnoDB 吞吐 | MyISAM P99 | InnoDB P99 |
|---|---|---|---|---|---|
| 纯主键点查 | 32 | 61,200 QPS | 54,100 QPS | 2.1 ms | 2.8 ms |
| 二级索引范围查 | 64 | 24,800 QPS | 29,600 QPS | 7.5 ms | 4.2 ms |
| 读写混合 9:1 | 128 | 4,200 TPS | 31,400 TPS | 3,860 ms | 42 ms |
| 批量更新 500 行 | 8 | 910 TPS | 5,600 TPS | 118 ms | 26 ms |
| 崩溃后启动恢复 | 单节点 | 15~42 分钟 | 3.8 秒 | 不适用 | 不适用 |

```bash
# 同规格基准压测：分别验证只读与读写混合链路
sysbench oltp_read_only --mysql-host=127.0.0.1 --mysql-db=bench_db \
  --tables=1 --table-size=20000000 --threads=32 --time=300 \
  --report-interval=10 run > myisam_read.log

sysbench oltp_read_write --mysql-host=127.0.0.1 --mysql-db=bench_db \
  --tables=1 --table-size=20000000 --threads=128 --time=300 \
  --percentile=99 --report-interval=10 run > innodb_rw.log

# 采集磁盘与文件系统页大小，换算缓冲池命中率
du -sh /var/lib/mysql/bench_db/*.MYD /var/lib/mysql/bench_db/*.MYI
```

## 四、迁移评估模型与业务风险分级

### 4.1 五维评估打分模型

大厂做技术迁移不能只靠口头讨论，我们在评审会上统一了五维量化打分表，每个维度按 0 到 20 分评估「迁移紧迫度与难度」：并发锁等待、事务一致性、崩溃恢复 SLA、语法兼容度、存储与运维成本。

其中语法兼容度需要重点核查：MyISAM 支持的表压缩、延迟插入参数（`DELAY_KEY_WRITE`）、以及从未真正生效的外键定义，迁到 InnoDB 后可能报错或改变执行计划。此外，MyISAM 的全表 COUNT(*) 极快，迁到 InnoDB 后如果业务代码还写 `SELECT COUNT(*) FROM big_table`，会直接引发慢查询。

### 4.2 业务适配度判断矩阵

为了避免「一刀切」盲目迁移，我们按负载特征把 42 张表分成了三类。A 类是高并发在线交易与配置表，必须全量迁入 InnoDB；B 类是以只读查询为主的字典和报表中间表，纳入二期灰度迁移；C 类是夜间离线写入、白天几乎零读的审计归档表，可先迁移到 InnoDB 打包分区再评估。

排查历史代码时我们还揪出了 7 处隐藏雷区：有的定时任务依赖 MyISAM 的 `LOCK TABLES` 实现粗粒度防重入，有的批量脚本直接读写 `.frm` 元数据推测列顺序。这类非标准 SQL 在迁到 InnoDB 后会因锁语义改变而并发冲突，必须在切流前统一改成数据库分布式锁或版本号乐观锁。

我写了一个轻量 Python 评估脚本，读取压测日志与表元数据，把评分低于阈值的表标黄，把缺主键或大事务频繁的表标红，避免人工漏项。

```python
WEIGHTS = {
    "lock_contention": 0.25,
    "tx_integrity": 0.25,
    "crash_rto": 0.20,
    "compat_risk": 0.15,
    "storage_cost": 0.15,
}

def score_table(meta: dict) -> dict:
    raw = meta["scores"]
    total = round(sum(raw[k] * w for k, w in WEIGHTS.items()), 2)
    if not meta.get("has_pk"):
        level, note = "RED_BLOCK", "无主键表易锁升级"
    elif total >= 75:
        level, note = "P0_DUAL_WRITE", "高并发在线表优先双写"
    elif total >= 50:
        level, note = "P1_STAGED", "低峰分批迁移并留快照"
    else:
        level, note = "P2_ARCHIVE", "只读归档低峰直接改表"
    return {"table": meta["name"], "score": total, "level": level, "note": note}
```

## 五、在线迁移流程与双写灰度切换

### 5.1 不停服双写同步链路

对于 P0 级大表，停机 ALTER TABLE 显然行不通。我们的核心方案是「影子表 + 触发器/CDC 增量追平 + 摘要校验 + 短锁切流」，先在新表上以 InnoDB 引擎建立完全相同列结构，并补齐 `UPDATE_TIME` 索引与自增起始位点。

同步工具采用 MySQL Binlog 解析队列，把存量全量数据用 `mydumper` 分成 128 个切片导出，控制在 6MB/片以减小内存压力与锁表时间；导入期间业务流量继续写入原 MyISAM 表，Binlog 消费者实时把增量事件重放进 InnoDB 影子表。

在代码侧，我们引入可动态热更新的双写开关：切流预演阶段只做影子写日志比对，不对外暴露读流量；确认无报错后再切主写。双写失败必须允许原表写入成功，并把失败事件落到补偿队列，绝不能因为影子库抖动把在线交易拖垮。

补偿队列本身也做了严格的回压保护：每条写入消息携带 `(table_name, pk_id, op_time)` 幂等键，Redis 缓冲上限设为 5 万条；一旦影子库延迟超过 3 秒或缓冲超过 80%，双写组件自动降级为只写原表并触发告警，宁可事后按 binlog 补数也不拖慢交易接口。

```yaml
migration_pipeline:
  source:
    engine: myisam
    schema: trade_prod
    table: order_audit_log
  target:
    engine: innodb
    auto_increment_start: 894210000
    create_options: "ROW_FORMAT=DYNAMIC"
  sync:
    mode: cdc_dual_write
    batch_size: 500
    binlog_commit_delay_ms: 15
    max_replay_lag_sec: 3
    retry_backoff_ms: [100, 300, 900]
  cutover:
    freeze_window_sec: 90
    read_canary_percent: [5, 20, 100]
    rollback_retention_hours: 72
```

### 5.2 数据校验与切流窗口

全量加增量追平后，不能凭感觉切流。我们会在业务低峰执行一致性校验，逐表比对行数、主键聚合哈希与关键金额字段总计。针对 3,800 万行的订单日志表，我们使用分块 `CHECKSUM TABLE` 加自定义抽样核对，把差异精度压到单行级。

校验通过后进入 90 秒的表级短锁窗口：先把应用连接池的写请求排空 5 秒，再核对 Binlog 延迟归零，执行 `RENAME TABLE` 原子换名，把旧 MyISAM 表改名为 `_bak_myisam` 仅保留只读权限。随后按 5%、20%、100% 三档切读流量，每档观察 10 分钟错误率和延迟曲线。

切流排期我们特意避开业务结算日，选在周二凌晨 02:00 到 03:00 执行，此时跨可用区复制延迟最低且批处理任务尚未启动。执行前 30 分钟冻结其他 DDL 变更，由值班群同步倒计时，整个切流过程由自动化脚本按步骤推进并实时打印检查点。

```sql
-- 分块校验行数与关键摘要，减少大表一次性锁表风险
SELECT
  FLOOR(order_id / 500000) AS block_no,
  COUNT(*) AS row_cnt,
  COALESCE(SUM(amount_cents), 0) AS sum_amount,
  COALESCE(SUM(CRC32(CONCAT_WS('#', order_id, user_id, status))), 0) AS crc_sum
FROM trade_prod.order_audit_log
WHERE order_id BETWEEN 1 AND 38000000
GROUP BY FLOOR(order_id / 500000)
ORDER BY block_no
LIMIT 20;
```

## 六、关键参数调优与回滚兜底策略

### 6.1 InnoDB 必调核心参数

从 MyISAM 切到 InnoDB，如果直接沿用 MyISAM 时期的 `my.cnf`，性能很可能不升反降。最关键的瓶颈是 `innodb_buffer_pool_size`：在 64GB 专用数据库节点上，我们将其设定为 44GB，并开启 `innodb_buffer_pool_load_at_startup=ON`，避免重启后冷缓存引发雪崩。

写入吞吐方面，我们设置 `innodb_flush_log_at_trx_commit=1` 保证强事务安全，配合 `innodb_io_capacity=2000` 和 `innodb_io_capacity_max=4000` 适配 NVMe 盘。对于多表并发，把 `innodb_file_per_table=ON` 打开方便单表回收空间，并将 `innodb_log_file_size` 从默认 48MB 调大到 2GB，显著减少检查点抖动。

同时别忘了清理旧引擎残留参数：`key_buffer_size` 降回 32MB 即可，因为它只服务于 MyISAM 索引缓存，在纯 InnoDB 实例上留几十 GB 完全是浪费宝贵内存。

另外两次压测中我们捕捉到一个隐蔽内存风险：大并发排序查询会不断撑大 `tmp_table_size` 与内部临时表空间，若沿用 MyISAM 时期的 1GB 上限，单连接并发一高极易触发 OOM。最终我们将单会话临时表限制在 128MB，同时给 `innodb_temp_data_file_path` 配置自动扩展上限 32GB 并纳入磁盘监控。

```ini
[mysqld]
default_storage_engine = InnoDB
innodb_buffer_pool_size = 44G
innodb_buffer_pool_instances = 8
innodb_buffer_pool_load_at_startup = ON
innodb_flush_log_at_trx_commit = 1
innodb_log_file_size = 2G
innodb_log_files_in_group = 3
innodb_io_capacity = 2000
innodb_io_capacity_max = 4000
innodb_file_per_table = ON
innodb_lock_wait_timeout = 15
key_buffer_size = 32M
max_connections = 800
```

### 6.2 回滚预案与监控指标

迁移最怕的不是失败，而是「失败后不敢回滚」或「回滚时把增量数据弄丢」。我们给每一个切流节点都设计了明确回滚触发线：写失败率超过 1%、P99 超过 300 毫秒持续 60 秒、或有事务死锁堆积超过 20 条，任一命中立即把应用双写开关切回原 MyISAM 表。

为了防丢单，切流前后同步任务仍保持 30 分钟双向记录窗口：如果切回旧表，再通过反向补偿脚本把切换期间落入 InnoDB 的真实增量按键补回旧表。旧 MyISAM 备份快照统一保留 72 小时，确认无异常后才走审批清理流程。

第一次预演演练时我们还发现一个切换盲区：双写开关存在应用本地内存 30 秒缓存，触发回滚后有 2 台实例仍继续向新表写入库。后来把开关迁移到配置中心并改为 3 秒长轮询推送，回滚切换实测稳定在 8 秒内全集群生效。

```bash
# 切流后退回旧 MyISAM 表并开启只读锁定旧表口子
mysql -h127.0.0.1 -uops -p -e "
SET SESSION lock_wait_timeout = 10;
UPDATE app_config SET storage_target = 'myisam_fallback' WHERE app_id = 'trade_audit';
SHOW TABLE STATUS LIKE 'order_audit_log%';
"

# 检查锁等待与 InnoDB 死锁堆积（5 秒采样）
mysql -h127.0.0.1 -uops -p -e "
SELECT COUNT(*) AS lock_waits FROM information_schema.INNODB_LOCKS;
SHOW GLOBAL STATUS LIKE 'Innodb_row_lock_current_waits';
"
```

## 七、六个高频迁移踩坑与避坑法

在 42 张表的灰度迁移里，我们前后踩了六个典型坑，其中两个直接导致过发版暂停。把它们整理成对照表，比泛泛而谈规范有用得多。

| 高频坑现象 | 直接诱因 | 实测影响 | 立即止血与根治方案 |
|---|---|---|---|
| 迁移时表结构报错 | 原表含外部约束或废弃语法位 | 12 张表首次 DDL 失败 | 用 `SHOW CREATE TABLE` 对比解析后再建影子表 |
| 迁后 COUNT(*) 变慢 | InnoDB 不维护精确行数缓存 | 看板页面超时 8 秒 | 改为近似统计或维护汇总计数表 |
| 无主键表锁升级 | 二级索引更新退化为全表扫描 | 并发更新延迟飙至 1.2 秒 | 迁移前补构复合主键或唯一业务键 |
| 自增主键冲突 | 双边写入未提前错开起始值 | 批量导入报 1062 重复键 | 提前设置偏移段 + 切换前 5 分钟停跳自增 |
| 磁盘空间被打满 | 双份数据 + undo + 临时表叠加 | 本地盘 100% 告警 | 迁移前预留 2.5 倍空间并开 binlog 限速 |
| 长事务撑爆 undo | 凌晨批处理单事务更新数百万行 | purge 线程滞后告警 | 强制拆事务至 500 行内并监控历史读链 |

## 八、上线前检查清单与最终落地结论

### 8.1 上线前检查清单

为了让后续团队的迁移不靠记忆，我把上线前必核对项沉淀成一张可直接打勾的检查清单。每次切换窗口前，值班 DBA 与应用负责人双签，少一项都不允许放行。

| 检查项 | 核验口径与命令 | 放行阈值 | 责任人 |
|---|---|---|---|
| 磁盘余量与 IO 水位 | `df -Th` 与 iostat 5 分钟均值 | 余量 ≥45%，iowait <15% | DBA |
| 主键与索引完整性 | 表元数据盘点无主键告警 | 无主键表为 0 | 后端研发 |
| 主从复制延迟 | `SHOW SLAVE STATUS` Seconds_Behind_Master | 连续 10 分钟为 0 | DBA |
| Binlog 增量追平 | CDC 消费位点与主库比对 | 延迟 ≤1 秒且零报错 | 中间件 |
| 数据摘要一致性 | 分块行数与金额汇总比对 | 差异行数为 0 | 测试+DBA |
| 回滚开关演练 | 灰度环境执行一键切回 | 切回耗时 <30 秒 | SRE |
| 慢日志与死锁基线 | 对比迁移前 24 小时慢查数 | 增量 ≤10% | 后端研发 |
| 备份快照有效性 | 校验 MyISAM 旧表只读权限与可达性 | 快照可读且留存 ≥72h | DBA |

### 8.2 最终落地结论

42 张历史表最终分三批在两周内完成迁移：23 张核心表通过在线双写与灰度切流平滑切入 InnoDB，平均切流中断时间仅 47 秒；14 张低峰字典表在周末 3 小时内直接完成在线 DDL；5 张纯归档冷表转为按时间分区的大表。

迁移上线一个月后，我们对比了核心指标：订单审计表写锁等待告警从每周 11 次降为 0，读写混合场景 P99 延迟从 3,860 毫秒压回 42 毫秒，单次批处理崩溃恢复时间从 15 分钟以上缩短到 4 秒内。

为了防止团队后来者再误建 MyISAM 表，我们在 SQL 审核平台加入了硬规则：建表语句引擎必须显式声明或默认 `InnoDB`，只要检测到 `ENGINE=MyISAM` 直接拦截发版。同时新的开发测试规范明确要求所有大表必须带主键、禁止用大事务包裹全量更新。

代价同样真实：数据库总存储占用增加了约 38%，需要分盘并规划冷热归档；另外有 4 处历史业务用 `COUNT(*)` 做实时报表，我们一并改成了计数表。我的经验是，迁移评估的重点从来不是背熟引擎特性，而是拿压测数据、风险矩阵和回滚路径把不确定性提前锁死。
