# MySQL 并行导出实战：mysqldump 一致性与加速

> 一份 1.2 TB 的 MySQL 业务库用单线程 mysqldump 跑了 7 小时 40 分，凌晨备份窗口早就结束。
> 后来临时拆成两个脚本并行跑，恢复时发现订单表和明细表竟然对不上，审计直接打了回来。
> 我们用“冻结备库统一快照位点 + 分表与主键区间并行导出”重做链路，全库 23 分钟跑完，一致性校验一次通过。

## 一、一次十亿行备份超时的复盘

### 1.1 故障现场与暴露问题

去年双十一后的第一次全量归档备份，订单主库已经有 4.8 亿行、1.2 TB 数据量，其中订单主表 2.3 亿行、订单明细 4.1 亿行、支付流水 1.9 亿行。备份任务按老习惯跑在只读从库上，用一条单线程 mysqldump 命令加 `gzip -9` 落盘，原本预计两小时内结束。

实际跑了 7 小时 40 分钟还没收尾，期间从库 IOPS 长期打满，复制延迟最高冲到 2200 秒，到了白天业务读从库直接返回陈旧数据。更糟的是临时救火时，值班同学手工把不同表拆成两条 mysqldump 命令分别跑，没有统一快照位点，结果上午新写入的数据混进了部分分片，恢复演练时订单主表和明细表相差六万多行。

这次事故暴露了三件事：单线程备份已经撑不住 1.2 TB 规模，串行 gzip 把单核 CPU 吃满成了最大拖累，缺少统一快照位点的“伪并行”会把数据一致性彻底破坏。后面所有改造都围绕这三个问题展开。

### 1.2 改造目标与硬性约束

我们给新备份链路定的硬指标很具体：全库逻辑导出时间控制在 40 分钟以内，所有表必须对应同一个事务一致位点，单个分片失败能够重试且不破坏一致性，每张表导完能做行数与校验和验证，压缩包直接上传对象存储并保留三十天。

生产约束同样不能忽略：主库不允许出现长锁表，备份只能占用一台独立备库；备库 CPU 峰值不超过 70%，复制中断时间尽量压在半小时内；业务方随时可能加表改字段，任务必须自动识别无主键表与超大表并给出兜底策略。

最终我们选择保留 mysqldump 作为底层导出器，但把它包装成“冻结备库 + 统一 GTID 位点 + 分表与主键区间并行”的编排架构。为什么不用物理备份或第三方工具？下表是当时五种方案的横向对比。

| 方案 | 全库耗时（1.2 TB） | 一致性粒度 | 并发模型 | 恢复方式 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 单线程 mysqldump | 7 小时 40 分 | 单会话一致 | 单进程串行 | 文本导入，按需选表 | 百 GB 以下小库 |
| mydumper 多线程 | 35～50 分钟 | 依赖协调锁 | 多线程按表拆分 | 文本导入，myLoader | 有运维经验且允许短锁 |
| 冻结备库并行 mysqldump | 23 分钟 | 全局快照位点一致 | 按表与主键区间并行 | 原生 mysqldump 导入 | 已有备库且能容忍分钟级复制暂停 |
| XtraBackup 物理备份 | 15～20 分钟 | 物理页一致 | 多 IO 线程 | 物理恢复加 binlog 回放 | 大库、要求分钟级 RTO |
| LVM 或 ZFS 文件快照 | 1～3 分钟 | 文件系统瞬时一致 | 快照加离线读取 | 挂载快照后导出或回滚 | 有存储快照能力的基础设施 |

因为团队没有物理备份在线恢复演练经验，而且历史工单里多次需要按单张表逻辑恢复，最终我们还是选了并行 mysqldump 路线，重点把一致性位点控制和重试机制做扎实。

## 二、一致性快照与事务隔离原理

### 2.1 会话隔离与冻结快照

很多人以为 `--single-transaction` 是全局的，其实它只是给当前 mysqldump 连接开启一个 InnoDB 事务，执行 `START TRANSACTION WITH CONSISTENT SNAPSHOT` 后得到一个属于该会话的只读视图。不同进程各自开事务，看到的数据版本就可能不一样。

如果备库仍有大量写入回放，分片一在 01:00:00 开启快照，分片八在 01:00:03 开启快照，中间三秒里落地的几百笔订单就会出现在部分表里、缺席另一部分表里。跑得越快，窗口越小，但一致性错误依然存在，只是更难在验收时被肉眼发现。

要在多个 mysqldump 进程之间获得真正一致的数据，要么让多个会话共享同一个外部冻结时刻，要么直接冻住数据本身。我们采用后者：等备库复制追平到零延迟后，停掉备库的 SQL 回放线程，让所有业务表保持静止，再由多个 mysqldump 进程各自开启事务快照。

```mermaid
flowchart TD
    A["等待备库复制追平"] --> B["STOP REPLICA SQL_THREAD 冻结快照"]
    B --> C["记录 GTID 与 Exec_Source_Log_Pos"]
    C --> D["前置巡检生成分片清单"]
    D --> E["8 并发调度 mysqldump 分片"]
    E --> F{"全部分片成功?"}
    F -- "否" --> G["指数退避重试最多 3 次"]
    G --> E
    F -- "是" --> H["汇总行数、SHA256 与元数据"]
    H --> I["上传对象存储并写断点清单"]
    I --> J["START REPLICA SQL_THREAD 恢复回放"]
    J --> K["监控追平延迟并记录耗时"]
```

这种冻结方式有明确代价：备份期间复制延迟会持续增长约等于导出总时长。二十三分钟导出对应二十三分多延迟，只要安排在凌晨低峰且提前确认中继日志空间充足，完全在可接受范围内。

如果基础设施实在不允许暂停复制，退路是用 LVM 文件快照或 XtraBackup 做瞬时一致点，再在快照副本上并行导出。我们对比过几种跨会话一致性方案，优缺点如下表。

| 一致性实现方式 | 是否需要锁表 | 并行能力 | 复制影响 | 实现复杂度 | 结论 |
| --- | --- | --- | --- | --- | --- |
| 冻结备库 SQL 线程 | 否 | 高，可任意分片 | 延迟增加约等于导出耗时 | 低，只需捕获位点 | 本次选定方案 |
| 单会话 mysqldump | 否 | 无 | 延迟增长，连接单核瓶颈 | 极低 | 仅保留为小库兜底 |
| mydumper 协调锁 | 短时全局读锁 | 高 | 对源库或从库有瞬时阻塞 | 中，需熟悉工具参数 | 备选方案 |
| LVM 或 ZFS 快照 | 停机毫秒级 | 极高 | 几乎无影响 | 高，依赖存储与挂载流程 | 长期演进方向 |
| XtraBackup 物理备份 | 否 | 高 | 增量和全量均快 | 中高，恢复链路重 | 后续二期评估 |

### 2.2 库表权限与前置校验

正式导出前跑一次前置巡检，能提前拦住八成低级故障。我们先查 `information_schema.TABLES` 找出超过 20 GB 的大表，再关联 `information_schema.STATISTICS` 检查是否存在唯一主键，同时汇总非 InnoDB 引擎表提醒单独处理。

权限方面，单事务逻辑备份至少需要 `SELECT`、`RELOAD`、`PROCESS`、`REPLICATION CLIENT` 四类权限，用于读表、读元数据与执行 `SHOW REPLICA STATUS`。在 MySQL 8.0 里少了 `REPLICATION CLIENT` 会直接导致位点读取为空，第一次演练我们就踩到了这个坑。

```sql
-- 找出无主键表与 20GB 以上超大表，提前决定分片策略
SELECT t.TABLE_NAME, t.ENGINE, t.TABLE_ROWS,
       ROUND((t.DATA_LENGTH + t.INDEX_LENGTH) / 1073741824, 2) AS size_gb
FROM information_schema.TABLES t
LEFT JOIN (
  SELECT TABLE_SCHEMA, TABLE_NAME, COUNT(*) AS pk_cols
  FROM information_schema.STATISTICS WHERE INDEX_NAME = 'PRIMARY'
  GROUP BY TABLE_SCHEMA, TABLE_NAME
) p USING (TABLE_SCHEMA, TABLE_NAME)
WHERE t.TABLE_SCHEMA = 'shop_order' AND t.TABLE_TYPE = 'BASE TABLE'
  AND (p.pk_cols IS NULL OR t.DATA_LENGTH > 21474836480)
ORDER BY size_gb DESC;
```

前置校验还会检查两件事：一是目标中转盘剩余空间必须大于最大单分片原始体积的三倍，防止压缩前临时文件撑爆磁盘；二是确认备库 `read_only=ON`，避免导出窗口里出现人工误写入破坏冻结状态。

## 三、单线程导出瓶颈与参数取舍

### 3.1 单连接瓶颈与串行隐患

老备份命令看起来参数齐全，其实把串行性能问题全叠加在一起。单条 TCP 连接读数据只能跑一个 MySQL 线程和一个客户端线程，遇到 520 GB 的订单主表时，磁盘顺序读和单核 CPU 成了双重天花板。

更隐蔽的瓶颈在压缩管道。mysqldump 吐出的文本以每秒约 40 MB 涌出，单核 `gzip -9` 的处理极限只有每秒二三十兆，于是管道反压把 mysqldump 拖慢，CPU 一路顶到 100%。翻看旧命令就能看出它既没开 `--quick` 也没控制批次，还用 `--single-transaction --master-data=2` 把整库先落成未压缩 SQL，再单独串行跑 `gzip -9`。

老命令还先落 520 GB 未压缩 SQL 到本地磁盘再单独压缩，中转盘多占一个多 T，恢复时还得先解压整包。改成管道边导边压后，本地空间需求降到只剩单分片体积。

另外，老方案在 MySQL 8.0.34 里使用 `--master-data=2` 虽然兼容，但新版本已推荐改用 `--source-data=2`；并且 `--opt` 默认包含 `--lock-tables`，哪怕有 `--single-transaction` 兜底，也建议显式加 `--skip-lock-tables`，避免混合 MyISAM 表时阻塞备份读请求。

### 3.2 关键参数与取舍策略

我们把全库导出拆成“结构一次导、数据区间并行导”后，每个分片命令只负责一张表或一个主键区间。关键参数组合是 `--single-transaction --skip-lock-tables --quick --extended-insert --skip-triggers --set-gtid-purged=OFF`，其中 `--skip-triggers` 专治触发器重复创建，`--set-gtid-purged=OFF` 专治多个分片导入时 GTID 集合冲突。

扩展插入默认开启，但受 `--net-buffer-length` 限制，默认 1 MB 时一条 INSERT 大约两三百行。压测里把它调到 16 MB、配合服务端与客户端 `max_allowed_packet=256M`，导入速度能提高约 35%，但单条 INSERT 太大会在恢复阶段拉长事务与锁等待，因此最终停在 8 MB 折中档。

```text
mysqldump 关键参数对照（MySQL 8.0.34 实测）
参数 | 默认 | 生产 | 影响
--single-transaction | 关闭 | 开启 | InnoDB 一致性快照，不锁表
--skip-lock-tables | 关闭 | 开启 | 避免混合引擎导出时阻塞读
--quick | 关闭 | 开启 | 逐行流式取数，不缓冲整表
--extended-insert | 开启 | 开启(8M批次) | 减少语句体积与导入往返
--net-buffer-length | 1M | 8M | 控制单条 INSERT 大约大小
--skip-triggers | 关闭 | 数据分片开启 | 避免每个分片重复建触发器
--set-gtid-purged | AUTO | OFF | 防止恢复时 GTID_PURGED 冲突
--default-character-set | utf8 | utf8mb4 | 防止四字节表情写入后乱码
```

关于压缩器，我们把 `gzip -9` 换成 `zstd -T1 -1`。实测同样 1 GB 订单文本，gzip -9 需要 28 秒、压缩率 4.2 倍，zstd -1 只需 2.4 秒、压缩率 3.8 倍，单核速度提升十倍以上，非常适合并行导出时每个子进程自带一个压缩线程。

并发度不是越高越好。2、4、8、12、16 五档压测（备库 16 核、NVMe、万兆网卡）：8 并发时 CPU 占用 64%、吞吐接近饱和；12 并发 CPU 冲到 88%、随机读延迟翻倍，总耗时只快不到两分钟，因此锁定 8 个并行工作槽。

## 四、分表并行导出架构与调度

### 4.1 分片任务与并发调度

并行编排的思路是把整库拆成粒度适中的独立导出任务：小于 2 GB 的小表每张单独一个任务，20 GB 以上大表按主键切成 8 到 16 个区间，中间体量的表按 4 GB 到 6 GB 一个分片切分。全部任务先按预估耗时从大到小排序，让最重的大表分片最先开跑，避免最后收尾只剩一个孤儿尾巴。

这样排程的好处是负载均衡。2.3 亿行订单表切成 12 个区间，每个约 40 GB，估时两分半；4.1 亿行明细表切成 16 个区间，每个约 35 GB；支付流水切成 8 个区间。8 个并发槽先吃掉最重的 8 个分片，后面的小表自然填缝，把整体尾延迟压到三分钟以内。

调度器还控制两件事：每个子进程通过独立连接执行 mysqldump，彼此互不干扰；任务槽在失败重试前记录已导出字节数，超过单分片上限即熔断并停止整个批次，防止异常脚本打爆备库磁盘 IO。

### 4.2 异常重试与断点续跑

并行导出最怕中途某个子进程突然挂掉，把备库孤零零留在冻结状态。为此调度器在每个任务启动前先写一条 `running` 状态到本地断点清单，成功退出并校验文件完整性后再改写成 `done`，异常则记录 stderr 尾部并指数退避重试，最多三次。

万一调度器自身被意外杀掉，重启后的恢复脚本读取清单，发现存在 `running` 或 `failed` 分片时不会重做 `done` 分片，只补跑未完成部分。整个过程中备库保持 SQL 线程停止，数据面没有变化，补跑结果与首次导出的快照严格一致。

```python
def run_shard(sh, mf):
    for i in range(1, 4):
        sh.update(status="running", attempt=i); save_manifest(mf, sh)
        p1 = subprocess.Popen(dump_cmd(sh), stdout=-1, stderr=-1)
        p2 = subprocess.Popen(("zstd","-T1","-1","-o",sh["out"]), stdin=p1.stdout)
        p1.stdout.close(); err = p1.stderr.read(); p2.wait()
        if p1.wait() == p2.returncode == 0:
            sh["status"] = "done"; save_manifest(mf, sh); return sh["id"]
        time.sleep(10 * i)
    save_manifest(mf, dict(sh, status="failed")); raise RuntimeError(err.decode()[:120])

def run_all(shards, mf, workers=8):
    ex = ThreadPoolExecutor(workers)
    fs = [ex.submit(run_shard, s, mf) for s in sorted(shards, key=lambda x: -x["est_gb"])]
    print(*[f.result() for f in as_completed(fs)])
```

代码里有一个细节值得单独强调：管道结构下必须分别检查 mysqldump 和压缩器的退出码。只看最后一段 zstd 的返回码会漏掉上游 mysqldump 崩溃，把空文件或半截文件标成 `done`，线上单元测试正是抓出了这个隐患。

另外我们配了看门狗：调度器每三十秒检查一次冻结时长，一旦超过九十分钟仍未完成，先强制终止所有子进程，再在 `finally` 中无条件执行 `START REPLICA SQL_THREAD`，确保不会因为编排 bug 把备库永久停在静止状态。

## 五、大表分片并行导出实施细节

### 5.1 无主键表兜底策略

并不是所有表都有自增主键，历史迁移留下过几张大宽表，只有普通索引或者重复业务键。对无主键表按任意列做 `--where` 切片非常危险，非唯一列上的边界既可能把同一行分进两个分片，也可能因为排序不稳定漏掉边界行。

我们的策略很明确：前置巡检识别出的无主键表一律不切分，单表用一个独立分片完整导出，失败重试也只重来整表。对超过 80 GB 仍无主键的表，任务会在告警渠道推送工单，建议 DBA 评估补主键或改雪花唯一键，而不是在备份脚本里耍小聪明。

除了无主键表，还有两种情况会退化成单分片：一是没有可信单调主键的日志表，二是带外键依赖导致删表顺序敏感的表组。我们把分片清单写进配置文件，再由编排器生成任务，既方便代码审查，也方便手动调整某张大表的并发权重。

```yaml
backup_job:
  name: shop_order_nightly
  replica: backup-replica-01
  freeze_replica: true
  workers: 8
  compress: zstd
  zstd_level: 1
  staging_dir: /backup/staging
  s3_bucket: mysql-backup/shop_order
  tables:
    - {name: orders, shard_key: id, shards: 12, est_gb: 520, mode: range}
    - {name: order_items, shard_key: id, shards: 16, est_gb: 430, mode: range}
    - {name: legacy_profile_snapshot, shard_key: null, shards: 1, est_gb: 96, mode: single_no_pk}
  retention_days: 30
```

分片边界不是简单按 `(max_id - min_id) / 12` 均分。自增主键在批量导入后往往存在巨大空洞，均分可能让前几个分片只占 5% 数据、最后一个分片吞下 40%。我们改用递归二分采样法，在目标占比处用 `WHERE id >= mid ORDER BY id LIMIT 1` 贴近边界，每张大表大约多跑四十条毫秒级查询即可找到近似等量分界点。

### 5.2 主键区间切片执行

切分范围统一采用左闭右开区间 `[b_i, b_{i+1})`，只有最后一个分片采用闭区间 `[b_k, max_id]`，理论上既不会重复也不会漏行。每个区间在命令里拼成 `id >= 1000001 AND id < 5000001`，生成的 mysqldump 分片文件通过 `--no-create-info` 只含数据，表结构、索引与触发器由单独 `--no-data` 文件统一导出。

实际执行分片命令时，我们用 `set -Eeuo pipefail` 并同时取 `PIPESTATUS[0]`，防止 mysqldump 报错退出却被压缩器返回码 0 掩盖。这个坑在小规模演练里就坑过我们：某个分片区间因边界拼写错误直接报错，但落盘的压缩包只有二十字节头部，差点被当成空表通过。

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
TBL=orders; LO=1000001; HI=5000001; OUT="/backup/staging/${TBL}_${LO}_${HI}.sql.zst"
mysqldump -h "$REPLICA_HOST" -u backup -p"$PASS" \
  --single-transaction --skip-lock-tables --quick --no-create-info \
  --skip-triggers --set-gtid-purged=OFF --extended-insert \
  --net-buffer-length=8M --default-character-set=utf8mb4 \
  --where="id >= ${LO} AND id < ${HI}" shop_order "$TBL" | zstd -T1 -1 -q -o "$OUT"
# 管道两端退出码都要校验，防止上游失败被 zstd=0 掩盖
if [[ ${PIPESTATUS[0]} -ne 0 || ${PIPESTATUS[1]} -ne 0 ]]; then rm -f "$OUT"; exit 1; fi
zstd -t "$OUT"
```

表结构导出只跑一次，并且放在所有数据分片之前生成 `schema.sql.zst`。恢复时顺序固定为：先建库导结构，再依次导入各数据分片，最后导入触发器与视图。因为表结构和主键索引在建表阶段就已经就位，导入数据分片时反而比 mysqldump 整表导入快，省去了大表导入后的重建索引等待。

## 六、全局位点与事务快照衔接

### 6.1 冻结备库捕获位点

真正的一致性保证来自冻结动作与位点捕获的原子衔接。调度器先轮询 `SHOW REPLICA STATUS`，等 `Seconds_Behind_Source` 连续三次读到 0 后执行 `STOP REPLICA SQL_THREAD`，再次读取状态并确认备库 `read_only=ON`，然后把 `Executed_Gtid_Set`、`Source_Log_File`、`Exec_Source_Log_Pos` 写进元数据文件。

这里故意只停 SQL 回放线程，不停 IO 接收线程。主库新写入的 binlog 仍会持续拉取到备库中继日志里，导出完成后只需 `START REPLICA SQL_THREAD` 就能快速追赶，不会断开与主库的网络复制连接，也避免了重连校验带来的额外抖动。

```sql
-- 1. 备库追平后仅停止 SQL 回放线程，冻结数据面
STOP REPLICA SQL_THREAD;

-- 2. 记录一致位点，由调度器写入 metadata.json
SHOW REPLICA STATUS\G
SELECT @@GLOBAL.gtid_executed AS executed_gtid,
       @@GLOBAL.read_only AS is_read_only;

-- 3. 所有分片导出和校验完成后恢复回放
START REPLICA SQL_THREAD;
```

如果使用的是 MySQL 8.0.22 之前的版本，`Source_Log_File` 字段可能叫 `Master_Log_File`，解析状态文本的脚本要兼容新旧两套字段名。老版本的 GTID 还在 `Executed_Gtid_Set` 里，解析时用正则去掉换行符，存进 JSON 时不要截断长字符串。

元数据文件与备份包一起上传对象存储，里面记录位点、分片清单、行数预期、压缩算法和 SHA256 摘要。有了它，恢复工程师不需要猜某次备份对应哪个 GTID，直接照着清单就能回放到指定时间点。

```json
{
  "job_id": "shop_order_20261228_0100",
  "mysql_version": "8.0.34",
  "snapshot": {"freeze_mode": "stop_replica_sql_thread", "gtid_executed": "3e11fa47-71ca-11ed-9c55-0242ac120002:1-88273192", "source_log_file": "mysql-bin.000842", "exec_source_log_pos": 481293744, "frozen_at": "2026-12-28T01:00:07+08:00"},
  "tables": [
    {"name": "orders", "shards": 12, "rows": 230418822, "sha256": "a1c4..."},
    {"name": "order_items", "shards": 16, "rows": 412903311, "sha256": "7e02..."}
  ],
  "duration_s": 1392
}
```

### 6.2 只读隔离与延迟监控

冻结备库虽然只停 SQL 线程，但 IO 线程仍在接收主库事件，二十三分钟内按每秒 2.4 MB 估算，中继日志会增加约 3.3 GB。我们提前检查过中继日志盘剩余 200 GB，同时给调度器加了冻结时长阈值告警，超过四十五分钟必须人工介入或自动放弃本次备份。

导出结束后恢复 `START REPLICA SQL_THREAD`，监控脚本盯住 `Seconds_Behind_Source` 的追赶曲线。正常情况下二十三分延迟会在两到三分钟内追平；如果五分钟还没归零，说明主库写入突发或备库回放线程被大事务卡住，告警会立刻发给值班群。

备份任务固定落在凌晨 01:00 到 03:30 的业务低谷，并且禁止与在线 DDL、在线加索引任务重叠。我们配置了轻量锁文件机制，备份窗口内如出现 DDL 请求自动拒绝或顺延，避免恰好冻结在一条跑了十分钟的大表变更中间。

## 七、校验压缩与恢复演练闭环

### 7.1 压缩选型与对象存储

压缩选型上我们在 gzip、pigz 和 zstd 之间做了对比。单核 gzip 太慢，pigz 虽然能多线程但内存占用高且压缩率略差；zstd 在 1 级压缩下速度可达单核每秒四百多兆，压缩率仍有 3.8 倍，1.2 TB 文本最终压到 318 GB，单流耗时不到二十秒。

分片压缩文件先落到本地 NVMe 中转盘，计算 SHA256 与字节数并写入清单后，再由四路并发上传到 MinIO 或 S3。之所以不直接边导边传对象存储，是因为网络抖动会反压 mysqldump 导致备库查询被拖慢，先落本地再做完整性校验，失败重试也只需重传单个文件。

每个分片同时写入一条独立校验记录，恢复阶段按表汇总检查。对象存储端开启版本保留，本地中转盘在全部上传完成且清单标记 `done` 后自动清理，避免第二天磁盘被历史备份填满。线上曾经因为漏配清理任务，中转盘两天就写下 3.6 TB 临时文件。

### 7.2 行数校验与恢复演练

导出完成后我们做两级校验。第一级在冻结备库上直接跑分片统计，对每张表执行并行 `SELECT COUNT(*)`，汇总各数据分片计数，两者相等才把任务标为成功；MySQL 8.0 中开 `innodb_parallel_read_threads=4` 能让大表计数走多线程，4.1 亿行明细表大约 95 秒就能数完。

第二级校验是每月一次的真实恢复演练。我们把最新备份从对象存储拉下来，按“结构、数据分片、触发器与视图”的顺序导入一台临时从库，关闭外键检查提速，导入完成后对比清单中的行数、抽样表 `CHECKSUM TABLE` 以及关键订单金额总额。

```sql
-- 冻结期间并行校验每张表精确行数
SET SESSION innodb_parallel_read_threads = 4;
SELECT COUNT(*) AS exact_rows FROM shop_order.orders WHERE id >= 1000001;
SELECT COUNT(*) AS exact_rows FROM shop_order.orders WHERE id < 1000001;

-- 恢复演练后对核心小表做校验和比对
CHECKSUM TABLE shop_order.merchant_settle, shop_order.refund_ticket;
```

演练中还踩过一个细节：导入时没提前 `SET FOREIGN_KEY_CHECKS=0`，数据分片按表顺序导入会被外键校验拖慢近一半。恢复脚本现在固定先关闭外键检查，导入完成后再打开并跑一遍完整性复核。

## 八、压测复盘与上线检查清单

### 8.1 串行与并行实测对比

我们把 1.2 TB 全库数据在独立备库上做了三次完整对比压测，统一使用相同的 8 核 32 GB 备库与 NVMe 中转盘，只改变导出编排与压缩方式，结果如下。

单线程方案平均耗时 7 小时 38 分，CPU 单核跑满，中转盘峰值占用 520 GB 未压缩临时文件；新方案冻结备库 8 并发导出，平均耗时 22 分 45 秒，最终压缩包 318 GB，备库 CPU 平均 61%、峰值 69%，冻结期间复制延迟增长约 23 分钟并在恢复后 2 分 40 秒追平。

```text
=== Parallel Export Benchmark (1.2 TB / 480M rows) ===
mode                 serial-old      parallel-frozen
total_time           7h 38m          22m 45s
compression          gzip -9         zstd -1 (T1)
workers              1               8
staging_peak_disk    520 GB          74 GB
replication_pause    0 (lag 2200s)   ~23 min (catch-up 2m40s)
shard_retry_test     0               3/3 recovered
consistency_check    failed once     count + GTID matched
```

速度提升可以拆开看：单核 gzip -9 换成 zstd -1 贡献约 2.8 倍，按表与主键区间 8 并发再贡献约 6.7 倍，叠加下来整体提速接近 20 倍。真正修复的不是 MySQL 本身，而是把原来串在一条管道上的 CPU、磁盘与网络资源彻底解耦。

### 8.2 六个高频坑复盘

这条备份链路从原型到上线一共踩过六个典型坑，每一个都值得在团队内部做经验固化。

| 序号与坑位 | 典型现象 | 根因分析 | 修复动作 |
| --- | --- | --- | --- |
| 1. 多进程直接并行跑不同表 | 恢复后关联表数据对不上 | 每个 mysqldump 会话快照时间不同 | 冻结备库 SQL 线程后再启动全部分片 |
| 2. 管道只看压缩器退出码 | 空分片或半截文件被标记成功 | gzip/zstd 返回 0 掩盖上游失败 | 开启 pipefail 并校验 PIPESTATUS 与压缩完整性 |
| 3. 数据分片重复导出触发器 | 恢复时报触发器已存在 | 每个 mysqldump 默认带触发器定义 | 数据分片加 --skip-triggers，触发器随结构单导 |
| 4. 分片各自带 GTID_PURGED | 导入第二分片报 GTID 冲突 | --set-gtid-purged 默认 AUTO | 分片加 OFF，恢复端按元数据单独设置位点 |
| 5. 均分主键导致尾分片超载 | 7 个分片十分钟完成，最后一个卡四十分钟 | 自增主键存在大段空洞 | 递归采样找近似分位点，并优先调度重分片 |
| 6. 调度器异常退出未恢复复制 | 备库复制延迟持续拉大数小时 | 未在 finally 与看门狗中恢复回放线程 | 看门狗超时强杀并自动 START REPLICA SQL_THREAD |

其中第一条和第四条的破坏力最大。前者属于数据一致性问题，往往要到恢复或对账时才暴露；后者在分片并行导入时几乎必现，如果临时跳过错误继续导入，就会把主库位点信息丢干净。

### 8.3 上线前检查清单

每次调整分片脚本、升级 MySQL 小版本或者新增大表进入备份清单时，我们都会按下面八项逐一检查，全部通过才允许切换定时任务。

| 检查项 | 验证方法 | 通过标准 |
| --- | --- | --- |
| 备库追平状态 | 冻结前连续三次查复制延迟 | Seconds_Behind_Source 均为 0 |
| 权限完整性 | 备份账号执行 SHOW REPLICA STATUS | 能读到 GTID 与 Exec_Source_Log_Pos |
| 冻结与恢复对称 | 模拟调度器强杀后重跑脚本 | 30 秒内恢复 SQL 线程，延迟可追平 |
| 一致性位点归档 | 核对 metadata.json 与状态输出 | GTID、日志文件、位置三者一致 |
| 无主键表识别 | 前置巡检对测试表加字段验证 | 无主键大表自动退回单分片并告警 |
| 管道失败捕获 | 注入错误密码跑单个分片 | 返回非零退出码且不留半截文件 |
| 行数校验一致性 | 对比各分片汇总与备库 COUNT(*) | 每张表行数完全相等，误差为 0 |
| 恢复演练耗时 | 每月从对象存储恢复核心表 | 单表恢复可验证，全库 RTO 小于 4 小时 |

这套并行导出链路稳定运行后，我们的凌晨备份从常年拖垮从库、靠人工兜底的苦差事，变成了二十三分钟可预期、可重试、可校验的标准流程。对于还在忍受单线程 mysqldump 慢如蜗牛的团队，先把统一快照位点想清楚，再谈并发与压缩，顺序千万别反。
