# MySQL 备份与恢复演练实战

> 去年大促前夜，备份任务全是绿灯，12.6 GB 的 `mysqldump` 文件每天准时落到 NAS。真出事那天，我把备份灌进临时实例，`mysql` 连上去只看到一半的表：`.ibd` 文件在，数据字典是空的。那一刻我才承认一件事——备份成功率和恢复成功率是两个独立指标，前者只要定时任务，后者只认真刀真枪的演练。

这篇记录我们踩了两年坑之后沉淀下来的一套做法：怎么判断一份备份到底能不能用，逻辑备份和物理备份怎么分工，PITR 每一步怎么落地，恢复要多久、业务窗口够不够，以及恢复完怎么证明数据是对的。

## 一、备份存在却恢复失败的原因

### 1.1 一次真实的恢复事故

周五下午业务方说订单表被一条没有 `WHERE` 的 `UPDATE` 覆盖了四万多行，要求立刻回到两小时前。

我先看备份：每天 02:00 全备，最近一次成功时间是当天凌晨 02:07，文件 12.6 GB，退出码 0。看起来一切可以交付。

动手之后三个前提同时不成立。备份是用 `--single-transaction` 跑的，但那段时间有人在主库上做 `ALTER TABLE`，热备期间表结构变了；binlog 只保留 3 天，而这次事故要的起点在 4 天前；备份目录里还有 3 个 0 字节的 `.sql.gz`，因为脚本里写了 `|| true`，失败被吞掉了。

最后只恢复到凌晨 02:00 那个点，中间十六个小时靠业务对账补数据，四个人做了两天。这次事故之后我把"备份任务退出码 0"从 SLA 里删掉了。

### 1.2 备份成功不等于可恢复

退出码 0 只说明命令跑完了，不说明文件完整、不说明时间点够用、更不说明能恢复。

我给自己定了一条硬规矩：任何备份跑完，必须当场回答三个问题——文件能不能正常解开、里面有没有 `CREATE TABLE`、结尾是不是 `Dump completed`。三个问题任何一个答不上，这次备份就算失败，立刻告警。

这三项检查加起来不到 20 行脚本，但它比备份本身更重要，因为它把"以为有备份"变成了"确认有备份"。

```bash
# 备份产物的三项体检，放进 crontab，比备份任务本身更该被监控
set -euo pipefail
F="/backup/mysql/full-$(date +%F).sql.gz"
[ -s "$F" ] || { echo "FAIL empty"; exit 1; }
gzip -t "$F"                                  # 1. 能不能解开
zcat "$F" | grep -qc '^CREATE TABLE'          # 2. 有没有表结构
zcat "$F" | tail -n 3 | grep -q 'Dump completed'  # 3. 尾部完整
echo "OK $(du -h "$F" | cut -f1) $(zcat "$F" | grep -c '^INSERT INTO')"
```

### 1.3 三个最隐蔽的失效点

第一个是静默失败。管道中间某个命令挂了，`set -e` 没开，`xargs` 或者 `tee` 返回 0，脚本继续往下走，产出 0 字节文件。

第二个是时间点断裂。备份是好的，binlog 也是好的，但两者中间有 40 分钟的空洞，这 40 分钟的数据谁都补不回来，而监控只盯备份，不盯 binlog 连续性。

第三个是跨版本恢复。生产是 8.0.32，测试实例是 8.0.28，`mysqldump` 出来的 `utf8mb4_0900_ai_ci` 排序规则在低版本上直接报错，恢复卡在第三张表。

| 失效点 | 典型症状 | 发现方式 |
| --- | --- | --- |
| 静默失败 | 文件存在但 0 字节 | 检查文件大小与 `Dump completed` |
| 时间点断裂 | 恢复到中间某个点后缺 40 分钟数据 | 对比 `SHOW BINARY LOGS` 末端时间与备份时间 |
| 跨版本恢复 | 报未知排序规则、未知字符集 | 恢复目标版本必须 ≥ 备份源版本 |
| 权限缺失 | `Access denied`、`DEFINER` 不存在 | 用只读账号在临时实例做一次真实恢复 |
| 磁盘不足 | 恢复到 80% 时 `No space left` | 恢复前按 1.6 倍原库体积预留空间 |

这三个坑的共同点是不会让备份任务变红。静默失败的文件照样有 mtime，时间点断裂的 binlog 照样在磁盘上，跨版本恢复更是在备份当天完全看不出来。所以监控备份只能在第二天早上告诉你"任务跑过了"，真正能告诉你"备份能用"的，只有一次完整的恢复。

我现在的做法是把这三项检查塞进同一个定时脚本，跑完直接往值班群推一条消息：文件多大、表多少张、尾部是否完整。这条消息比任何看板的绿灯都让人踏实。

## 二、逻辑备份与物理备份的取舍

### 2.1 逻辑备份的适用边界

逻辑备份（`mysqldump`、`mysqlpump`）本质是把数据重新生成一遍 SQL。它的优势是跨版本、跨平台、单表可恢复、人眼可读。

它的代价是慢。我们这套库 400 GB，`mysqldump` 单线程跑到 9 小时还没结束，并行 4 线程压到 3.5 小时，恢复更慢，因为要重建索引。

所以逻辑备份我现在的定位很明确：小库（< 50 GB）日常全备、大库只做单表或单库的逻辑备份、以及上线前的结构快照。不要指望它承担 400 GB 库的 RTO。

还有一个容易忽略的细节：`mysqldump` 恢复慢的根因不是 INSERT 多，而是索引重建。如果备份时用 `--disable-keys` 加上 `--extended-insert`，恢复阶段能省掉大约四成的二级索引随机写，我们在 120 GB 的库上测下来从 3 小时压到 1 小时 48 分。

代价是这个参数只对无外键的 InnoDB 表安全，有外键约束的表必须关掉它，否则恢复会报外键检查失败。这种取舍没有普适答案，得按表结构自己试一次。

### 2.2 物理备份的适用边界

物理备份（XtraBackup、`clone plugin`）直接拷贝页，恢复相当于文件回填加 redo 重放，速度快一个数量级。

它的限制是版本绑定、平台绑定，且不能只恢复一张表（除非用 `--export` 做表级导出）。

我在生产上用的是 `xtrabackup` 每周全备加每天增量，恢复 400 GB 大约 42 分钟，这个数字才是能写进预案的。

```bash
# 每周日全备，周一到周六增量，备份完立刻 prepare 而不是等恢复时再 prepare
xtrabackup --backup --target-dir=/backup/xtra/full-$(date +%F) \
  --user=bkp --password="$BKP_PWD" --parallel=8 --compress
xtrabackup --backup --target-dir=/backup/xtra/inc-$(date +%F) \
  --incremental-basedir=/backup/xtra/full-SUNDAY \
  --user=bkp --password="$BKP_PWD" --parallel=8 --compress
# prepare 放在备份侧做，恢复时直接 copy-back，省 10 分钟以上
xtrabackup --prepare --apply-log-only --target-dir=/backup/xtra/full-SUNDAY
```

### 2.3 我的组合策略

单靠一种备份一定会被某种故障打穿。逻辑备份怕大库、物理备份怕版本漂移，那就两种都留，各承担不同的恢复场景。

```yaml
backup_policy:
  physical:
    tool: xtrabackup
    full: "0 2 * * 0"          # 每周日 02:00 全量
    incremental: "0 2 * * 1-6" # 其余每天增量
    retention_days: 14
    prepare_after_backup: true
  logical:
    tool: mysqldump
    schedule: "0 3 * * *"      # 每天一次，只备核心 12 张表
    args: ["--single-transaction", "--set-gtid-purged=ON", "--triggers"]
    retention_days: 7
  binlog:
    format: ROW
    expire_days: 7             # 必须 >= 最长演练回溯窗口
    sync_binlog: 1
```

| 维度 | 逻辑备份 | 物理备份 |
| --- | --- | --- |
| 400 GB 全备耗时 | 3.5 h（并行 4） | 38 min（并行 8） |
| 400 GB 恢复耗时 | 6 h 以上 | 42 min |
| 跨大版本恢复 | 支持 | 不支持 |
| 单表恢复 | 原生支持 | 需 `--export` 导出 |
| 增量能力 | 无 | 有 |
| 适合场景 | 核心小表、结构快照 | 全库容灾、大版本内回滚 |

## 三、时间点恢复的完整步骤

### 3.1 binlog 前置条件

PITR 能不能做，取决于三件事：`log_bin=ON`、`binlog_format=ROW`、`binlog_expire_logs_seconds` 覆盖你的回溯窗口。

我们设的是 7 天，对应"最坏情况下周一发现上周五被写坏"。如果业务要求回溯 30 天，那这个值就得改，代价是磁盘。

还有一个常被忽略的点：`server_id` 和 GTID。用 GTID 恢复比按 position 恢复稳得多，因为 position 在 failover 之后会变，GTID 不会。

### 3.2 恢复到指定时间点

标准动作是四步：全备回填、应用备份期间的 binlog、按时间点截断、启动并校验。

关键是第二步不能省。`--prepare --apply-log-only` 之后再应用增量，最后才做 `--redo-only` 收尾，顺序错了 redo 会不一致。

```bash
# 1) 回填全备
xtrabackup --copy-back --target-dir=/backup/xtra/full-SUNDAY --datadir=/data/mysql
chown -R mysql:mysql /data/mysql
# 2) 找到全备结束点（xtrabackup_binlog_info 里的 GTID 与位点）
cat /backup/xtra/full-SUNDAY/xtrabackup_binlog_info
# 3) 从该位点重放到目标时间，导出为 SQL 再 apply
mysqlbinlog --read-from-remote-server --host=127.0.0.1 \
  --raw --stop-datetime="2026-12-09 18:22:07" \
  --result-file=/tmp/binlog/ mysql-bin.0004{12,13,14}
mysql -uroot -p < /tmp/binlog/restore.sql
```

这里有个细节值得单独说：`--stop-datetime` 是按事件时间截断，不是按提交时间。如果一个事务从 18:21 开始、18:24 才提交，用 18:22 截断会把半个事务切进去，恢复出来的数据是脏的。

稳妥的做法是用 GTID 截断（`--include-gtids` 配合 `--exclude-gtids`），或者先用 `--stop-position` 找到目标事务的边界。我们现在的脚本会先解析 binlog 事件列表，定位到目标时间点之前最后一个 `XID` 事件，再按 position 截断，误差从分钟级降到零。

### 3.3 恢复流程的可验证性

我要求这套流程每一步都有可观测的中间产物：全备的 `xtrabackup_checkpoints`、binlog 的起止位点、目标时间点与实际应用到的最后一个 GTID。没有这些，出了偏差你连从哪一步重来都不知道。

下面是我们实际演练时的时序，每一步都带耗时，方便和业务窗口对齐。

```mermaid
sequenceDiagram
    participant O as 值班工程师
    participant B as 备份存储
    participant M as 临时实例
    participant V as 校验脚本
    O->>B: 取最近全备 + 增量
    O->>M: 建空实例(8.0.32, 同参数)
    O->>M: copy-back 全备, 耗时约 12 min
    O->>M: 应用增量与 binlog 到 18:22:07
    M-->>V: 行数 / 校验和 / 关键业务聚合
    V-->>O: 比对通过 → 允许回灌
    O->>M: 导出目标表, 回灌生产
```

| 阶段 | 耗时（400 GB） | 可优化点 |
| --- | --- | --- |
| 拉取备份 | 8 min | 备份与恢复实例同机房 |
| copy-back | 12 min | 用本地 SSD，避免 NFS |
| 应用增量 + binlog | 14 min | 增量层级不超过 6 层 |
| 校验 | 6 min | 只算核心表校验和 |
| 导出回灌 | 2 min | `--where` 限定误操作范围 |

## 四、恢复耗时与业务窗口测算

### 4.1 恢复耗时的三段构成

很多人估 RTO 只算"恢复数据库"这一段，实际上要算三段：发现与决策、技术恢复、数据补齐。

第一段最容易被低估。从告警响起到确认"确实要恢复"，我们平均花 22 分钟，因为要先判断是主从延迟、应用 bug 还是人为误操作。

第二段是技术恢复，也就是上一节的 42 分钟。第三段是补齐窗口内的新数据，取决于业务能不能容忍短暂只读。

所以真实的 RTO 是 22 + 42 + 补齐时间，往 90 分钟上靠，而不是 42 分钟。

这个拆法还有一个好处：它把责任分清楚了。第一段靠告警质量，第二段靠技术方案，第三段靠业务设计。如果只报一个总数，事后复盘永远说不清是谁拖慢了时间。我们现在每个月对着三段分别看趋势，哪段变长了就修哪段。

### 4.2 窗口不够时的降级方案

如果业务只能给 30 分钟，全库恢复就一定超时。这时候必须换方案，而不是硬扛。

降级手段有三个：单表恢复到影子表再 `RENAME`、按主键范围只抽回受影响的行、用延迟从库顶上（`CHANGE REPLICATION SOURCE TO SOURCE_DELAY=3600`）。

我们现在的默认顺序是：延迟从库 → 单表回灌 → 全库 PITR。前两个能覆盖 80% 的误操作，成本从小时级降到分钟级。

延迟从库要提前建，不能等出事再搭，这是它最大的门槛。延迟值按业务能接受的最长误操作发现时间设，我们设 3600 秒，因为值班同学平均四十分钟内会看到异常。

```bash
# 提前备一个延迟从库，误删后直接从这里取数据
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='10.0.3.21', SOURCE_USER='repl',
  SOURCE_AUTO_POSITION=1, SOURCE_DELAY=3600;
START REPLICA;
# 事故发生时先停下来，别再追上来把好数据也盖掉
STOP REPLICA SQL_THREAD;
SELECT COUNT(*) FROM shop.t_order
 WHERE created_at > NOW() - INTERVAL 40 MINUTE;
```

要注意延迟从库只解决"最近一小时"的问题。如果误操作是三天后才被发现，它早就把坏数据同步过来了，还是得回到物理备份加 binlog 这条路。

```python
# 用历史演练数据估 RTO，比拍脑袋靠谱
sizes = [50, 120, 400]          # GB
per_gb_copyback = 1.8           # 分钟/GB，本地 SSD 实测
per_gb_binlog = 0.9
detect = 22                     # 发现与决策，分钟
for s in sizes:
    tech = s * per_gb_copyback + s * per_gb_binlog
    print(f"{s:>4}GB 技术恢复 {tech:5.1f}min, 端到端 RTO {tech + detect:5.1f}min")
```

## 五、恢复后的一致性校验方法

### 5.1 结构层校验要点

恢复完第一件事不是查数据，是对结构。表数量、索引数量、触发器、外键、字符集排序规则，任何一项不一致都说明备份或恢复有问题。

我习惯用 `information_schema` 做一次快照比对：生产库导一份结构指纹，恢复实例导一份，`diff` 一下。

这个动作的价值在于它便宜。一条 SQL 就能列出全部表和索引，几秒钟出结果，却能在第一时间拦住"备份里少了三张表"这种致命问题。很多恢复失败其实是在结构层就该被发现的，只是没人先做这一步。

### 5.2 数据层校验分级

数据层分三级：行数、业务聚合、行级校验和。

行数最快但最不可靠，`UPDATE` 不改行数。业务聚合（订单总额、用户数、最大 ID）能抓住大部分逻辑损坏。行级校验和（`BIT_XOR(CRC32(...))`）最准，但全表算很慢，我一般只对误操作涉及的表算。

```sql
-- 结构与行数指纹，生产库和恢复库各跑一次再 diff
SELECT table_name, engine, table_rows, table_collation
FROM information_schema.tables
WHERE table_schema = 'shop' ORDER BY table_name;

-- 核心表的行级校验和，只对受影响表执行，避免全库扫描
SELECT COUNT(*) AS rows_cnt,
       COALESCE(SUM(order_amount), 0) AS amount_sum,
       BIT_XOR(CRC32(CONCAT_WS('#', id, user_id, order_amount, status))) AS fp
FROM shop.t_order
WHERE created_at >= '2026-12-09 00:00:00';
```

### 5.3 把校验写进恢复流程

校验不能靠人记得做。我在恢复脚本里加了一个强制门禁：校验和不一致就 `exit 2`，后续的回灌步骤根本不会执行。

```python
import subprocess, sys
def fp(sql, db):
    out = subprocess.run(["mysql", "-N", "-B", db, "-e", sql],
                         capture_output=True, text=True, check=True).stdout
    return out.strip()
SQL = ("SELECT COUNT(*), COALESCE(SUM(order_amount),0), "
       "BIT_XOR(CRC32(CONCAT_WS('#',id,user_id,order_amount,status))) "
       "FROM t_order WHERE created_at >= '2026-12-09 00:00:00'")
a, b = fp(SQL, "shop_prod"), fp(SQL, "shop_restore")
if a != b:
    print("CHECK FAIL", a, "!=", b); sys.exit(2)
print("CHECK OK", a)
```

### 5.4 校验的三个必查项

除了行数和校验和，还有三样东西我会固定检查：自增列的下一个值（避免回灌后主键冲突）、`AUTO_INCREMENT` 与最大 ID 的差值、以及外键引用是否断链。

| 校验项 | SQL 位置 | 不一致的含义 |
| --- | --- | --- |
| 表与索引数量 | `information_schema.tables`、`statistics` | 备份时漏了 DDL |
| 行数与业务聚合 | `COUNT`、`SUM` | 恢复中断或 binlog 未应用完整 |
| 行级校验和 | `BIT_XOR(CRC32(...))` | 数据被部分覆盖 |
| 自增列 | `information_schema.tables.auto_increment` | 回灌后会与线上冲突 |
| 字符集排序规则 | `table_collation` | 跨版本恢复的典型残留 |

## 六、用脚本把演练变成例行任务

### 6.1 演练脚本的骨架

演练的价值在于"每月真恢复一次"，而不是"文档写得很完整"。所以脚本必须能一键跑完，否则一定会被跳过。

我们的骨架是：建临时实例（Docker，固定版本）→ 拉最新备份 → 恢复 → 校验 → 记录耗时 → 销毁。整个过程不用人介入。

```python
import subprocess, time, json
IMG = "mysql:8.0.32"
def sh(cmd, **kw):
    return subprocess.run(cmd, shell=True, capture_output=True, text=True, **kw)
t0 = time.time()
sh(f"docker run -d --name drill -e MYSQL_ROOT_PASSWORD=x -p 3307:3306 {IMG}")
time.sleep(35)                       # 等实例就绪，生产上应轮询 ping
sh("docker exec -i drill mysql -uroot -px < /backup/full.sql")
t_restore = time.time() - t0
check = sh("python checksum.py")     # 上一节的校验脚本
print(json.dumps({"restore_s": round(t_restore, 1),
                  "check": check.returncode == 0}, ensure_ascii=False))
sh("docker rm -f drill")
```

### 6.2 结果记录与告警

演练结果必须落库，否则三个月后没人记得上次恢复是 42 分钟还是 6 小时。

我建了一张 `drill_history` 表，字段是：日期、备份文件、恢复耗时、校验结果、参与人。连续两次失败就升级成 P1 告警。

这张表最有用的时候不是演练当天，而是每次扩容或者换机型时。你能拿历史数据直接回答"磁盘 IO 翻倍后恢复能快多少"，而不是重新做一遍实验。我们把 400 GB 的恢复耗时从 68 分钟压到 42 分钟，依据就是这张表里连续六周的数据趋势。

| 频率 | 范围 | 判定标准 |
| --- | --- | --- |
| 每周 | 抽样恢复单表 | 15 分钟内完成，校验通过 |
| 每月 | 全库恢复到临时实例 | RTO ≤ 60 分钟，校验和一致 |
| 每季度 | 模拟误操作做完整 PITR | 指定时间点数据可精确还原 |
| 每年 | 跨机房容灾切换 | 新机房独立可服务 |

### 6.3 演练必须失败过

一个从没失败过的演练大概率是假演练。我刻意在第一次演练时把 `/backup` 挂成只读，就是想看脚本报错时会不会把半恢复的实例误报成成功。

结果它报了成功。因为 `mysql < backup.sql` 的失败被 `time.sleep` 之后的校验脚本跳过了。这次"故意失败"直接改了我们的退出码判断逻辑。

## 七、六个高频坑的真实复盘

这几条都是从事故单里翻出来的，不是想象出来的。

| 坑 | 现象 | 处置 |
| --- | --- | --- |
| 备份期间有 DDL | 恢复后表结构是旧的 | 备份窗口内禁止 DDL，或用 `--lock-ddl` |
| binlog 保留太短 | 想回到 4 天前，日志已过期 | `binlog_expire_logs_seconds` ≥ 回溯窗口 × 2 |
| 用 `|| true` 吞错误 | 0 字节文件被当成成功 | 去掉 `|| true`，改成显式判断 + 告警 |
| 恢复实例参数不同 | 恢复慢 5 倍、内存打爆 | `innodb_buffer_pool_size`、`flush_log_at_trx_commit` 对齐 |
| 只校验行数 | `UPDATE` 覆盖数据被漏掉 | 必须加业务聚合与 `CRC32` 校验和 |
| 恢复后没重置自增 | 回灌时主键冲突 | 回灌前 `ALTER TABLE ... AUTO_INCREMENT` 对齐 |

前两条是配置问题，中间两条是流程问题，后两条是校验问题。三类问题的共同点都是：它们不会让备份任务变红。

还有一个坑不在表里，因为它太隐形：备份和恢复用了不同的 `my.cnf`。恢复实例上 `innodb_buffer_pool_size` 只有 2 GB，生产是 64 GB，同一个备份恢复起来慢五倍，还容易在 redo 重放阶段 OOM。参数不对齐，恢复耗时这个数字就完全没有参考价值。

## 八、上线前检查清单与结论

### 8.1 上线前检查清单

每次上线前，我会按这份清单过一遍，十项全绿才允许变更：

1. 最近一次全备的文件大小与 `Dump completed` 均已确认。
2. `log_bin`、`binlog_format=ROW`、`sync_binlog=1` 三项已核对。
3. `binlog_expire_logs_seconds` 覆盖最长回溯窗口的两倍。
4. 恢复目标实例的大版本 ≥ 备份源版本。
5. 恢复所需磁盘按原库体积 1.6 倍预留。
6. 备份账号只有 `SELECT`、`RELOAD`、`LOCK TABLES`、`REPLICATION CLIENT` 权限。
7. 演练脚本最近 30 天内至少成功执行过一次。
8. 校验脚本包含行数、业务聚合、行级校验和三项。
9. 延迟从库延迟值已按业务容忍度设置并监控。
10. 恢复流程负责人与升级路径已写进值班手册。

### 8.2 我现在的默认动作

如果只允许留一条经验，我留这条：不要相信任何没有恢复过的备份。

备份是概率，恢复是事实。把演练做成例行任务，把校验做成门禁，把耗时做成可对比的数字，这三件事做完，"备份存在但恢复失败"这种事故才会真正从事故单里消失。

演练不是为了证明系统可靠，而是为了在真出事那天，你手上有一套已经跑通过 12 次的流程，而不是一份没人读过的文档。

最后补一句对备份本身的判断：备份的价值不是"存了多少天"，而是"最近一次成功恢复是几天前"。前者是成本，后者才是能力。把这句话贴在值班手册第一页，比任何技术方案都管用。
