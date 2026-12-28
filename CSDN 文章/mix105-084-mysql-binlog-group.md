# MySQL 组提交与双阶段提交实战：崩溃恢复一致性与吞吐优化

> 大促前一周，我们把数据库迁到更高配的 NVMe 机器，压测 TPS 反而从 1.8 万掉到 6,300，磁盘 IOPS 却只用了三成。
> 更让人后背发凉的是，一次模拟断电恢复后，从库比主库多出 1,782 行数据，主从直接失联。
> 本文记录我们围绕 Redo 与 Binlog 双阶段提交、组提交参数调优与崩溃恢复校验的完整踩坑过程。

## 一、事故切入：主从数据不一致真因

### 1.1 一次半同步复制后的核账

事故发生在一次模拟机房断电演练。主库在写入高峰被强制 `kill -9`，30 秒后容器被拉起，MySQL 顺利完成 InnoDB 恢复并重新加入半同步复制。

演练结束做一致性核账，我们发现从库比主库多出 1,782 行订单明细，且这 1,782 行在主库的 binlog 里能找到对应 Event，在 InnoDB 数据页里却查不到。

为了确认不是统计口径问题，我们又用 `CHECKSUM TABLE` 和按主键分片比对把差异行逐条列了出来，结果全部落在断电前最后一个 binlog 文件尾部，这才把怀疑范围缩小到日志落盘顺序本身。

当时第一反应是半同步配置有问题，但核对 `rpl_semi_sync_master_wait_for_slave_count` 与超时时间都没毛病。真正的根因藏在崩溃前 12 分钟的一次参数变更里。

从 error log 与 binlog 文件逐条比对后我们发现，崩溃前最后两秒主库写入了大量小事务，Binlog 已经连续追加到新文件，而 InnoDB 的 Redo 还没来得及刷完。两个落盘进度错位，才给了从库“多跑一截”的机会。

### 1.2 Binlog 与数据页的断点

那次变更把 `sync_binlog` 从 1 改成了 0，理由是“降低 fsync 压力”。这意味着事务提交时只写 page cache，每隔一秒由后台线程刷盘。

断电瞬间，已经在 page cache 中的 binlog 可能有一部分落盘，而 InnoDB 的 Redo 并未持久化到同一位置，崩溃恢复时 Redo 回滚了未持久化的事务，Binlog 却依然存在。

从库继续重放 Binlog，就产生了“从库多数据”的典型现象。这也验证了一个常被忽略的结论：`innodb_flush_log_at_trx_commit=1` 只保证 Redo 持久，必须配合 `sync_binlog=1` 才能保证两份日志同生共死。

事后复盘时我们还发现，监控只报了主从延迟，却没有对 `sync_binlog` 变更做审计告警。此后我们给关键参数变更加了强制复核流程：凡涉及双一参数的改动，都必须先在预发库模拟 kill -9 与断电恢复，确认主从行数与位点完全一致后才能带到生产。

| 日志状态 | Redo 落盘 | Binlog 落盘 | 崩溃后结果 | 主从一致性 |
|---|---|---|---|---|
| 场景 A | 是 | 是 | 事务前滚提交 | 一致 |
| 场景 B | 是 | 否 | Redo 回滚事务 | 一致 |
| 场景 C | 否 | 是 | Redo 回滚但从库重放 | 从库多数据 |
| 场景 D | 否 | 否 | 事务回滚 | 一致 |

## 二、两阶段提交与 Redo 落盘链路

### 2.1 Redo 预写与 Binlog 追加

在 MySQL 内部，一次事务的提交通常要经过 InnoDB 层与 Server 层的协作。Redo 日志由 InnoDB 写自己的 redo log 缓冲区，Binlog 由 Server 层的 binlog cache 追加。

为什么需要两阶段提交？因为 binlog 给从库重放，redo 给主库崩溃恢复。如果先写 binlog 再提交 redo，崩溃可能让从库多出主库没有的数据；如果先提交 redo 再写 binlog，主库事务已生效但从库永远收不到。

两阶段提交把两者串成一条一致的时间线：先准备、刷 Redo、写 Binlog、更新 Binlog 位点与提交状态，确保任何崩溃点都能判定“提交还是回滚”。

需要区分的是，Redo 的 prepare 标记和 Binlog 的完整事件构成了互相校验的两把尺子。只有两边都能拿出同一事务的提交证据，恢复程序才敢前滚；只要一边缺失，就按未提交处理。

```mermaid
flowchart TD
    A[事务执行: 修改数据页并写 undo] --> B[Prepare 阶段]
    B --> C[写 Redo 并刷盘]
    C --> D[写 Binlog 到 cache]
    D --> E[Binlog 落盘 fsync]
    E --> F[Commit 阶段: 写 binlog end event]
    F --> G[引擎层提交并释放行锁]
    G --> H[组提交 sync 与 commit 队列]
```

### 2.2 两阶段提交的三种中断点

我把可能崩溃的位置分成三类。第一类在 Prepare 之前，事务尚未进入两阶段，崩溃恢复回滚，Binlog 里也没有，主从一致。

第二类在 Prepare 之后、Binlog 写入并持久化之前。此时 Redo 处于 prepare 状态，恢复时在 Binlog 中找不到对应事务的 XID，判定回滚，从库无此事务，主从一致。

第三类在 Binlog 持久化之后、引擎层 commit 之前。Redo 处于 prepare，恢复时在 Binlog 里能找到完整事务（以 `binlog_format=ROW` 为例需含 XID 事件），则前滚提交，从库也能重放，两边一致。

这三种情况之所以成立，关键在于 Binlog 必须完整落盘并且可被校验。如果 `sync_binlog` 配置不当，第三类情况就会变成“Binlog 只写了一部分或没刷盘”，一致性瞬间被打破。

把三类中断点画成判定表会更直观：恢复程序只看两个事实，一是 Redo 里是否存在处于 prepare 状态的事务，二是 Binlog 中是否有匹配 XID 的完整提交记录。两者同时为真才前滚，否则回滚，规则本身并不复杂，难的是保证判断依据在磁盘上真实落稳。

```text
崩溃点位置                   Redo 状态    Binlog 状态       恢复动作
Prepare 之前                 未写入       无                回滚事务
Prepare 后 / Binlog 前       prepare      缺失或不完整       回滚事务
Binlog 落盘后 / Commit 前   prepare      含完整 XID         前滚提交
Commit 完成后                committed    含完整 XID         无需处理
```

## 三、组提交三阶段队列与锁拆分

### 3.1 组提交队列与顺序提交

单线程下两阶段提交每笔事务都要 fsync 两次，一次 Redo、一次 Binlog，磁盘延迟直接把 TPS 卡死。MySQL 5.7 引入组提交，把多个并发事务合并成一次刷盘。

组提交拆成三个队列阶段：Flush 阶段把各自的 binlog cache 写到共享 binlog 文件；Sync 阶段对合并后的 binlog 做一次 fsync；Commit 阶段统一更新引擎层提交状态。

每个阶段都有一把独立的锁，只有当选中的 leader 才真正执行 IO，其他成员在队列里等待并复用这一次落盘结果。等待时间可以微调，从而控制单次组的大小。

这里容易误解的是，组提交并没有减少事务本身的 Redo 与 Binlog 内容，只是把多次刷盘请求合并成一次系统调用。因此磁盘顺序写带宽和日志文件大小依然会影响峰值表现，不能指望只调延迟参数就无限提升吞吐。

关键机制是 binlog 的提交顺序被序列化：`LOCK_binlog` 在 flush 阶段短暂持有，确保 binlog 顺序与组提交顺序一致，随后在引擎层按相同顺序释放锁，从而避免死锁。

| 阶段 | 核心动作 | 持锁粒度 | 典型瓶颈 | 可调参数 |
|---|---|---|---|---|
| Flush | 写 binlog cache 到文件 | binlog 顺序锁 | 内存拷贝与写文件 | max_binlog_cache_size |
| Sync | 对 binlog 做 fsync | LOCK_sync | 磁盘 fsync 延迟 | sync_binlog |
| Commit | 引擎层提交释放锁 | LOCK_commit | 引擎提交开销 | binlog_group_commit_sync_delay |

### 3.2 延迟参数与吞吐的平衡

MySQL 提供 `binlog_group_commit_sync_delay` 与 `binlog_group_commit_sync_no_delay_count` 两个参数控制批大小。前者表示在 sync 前主动等待的微秒数，后者表示攒够多少个事务就立即进入 sync。

设置 1,000 微秒的延迟，在低压时会让每笔事务额外多等 1 毫秒，尾延迟变差；但高压时恰好能把 100 个事务合成一次 fsync，吞吐能翻倍。

我们用 `binlog_group_commit_sync_delay=500`、`no_delay_count=50` 做过对照，P99 在高压下从 18ms 降到 9.6ms，但低压下从 3.1ms 涨到 3.7ms，这个取舍取决于业务对尾延迟的容忍度。

需要强调的是，组提交只能合并同一时刻并发提交的事务，如果业务侧本身并发度很低，再大的延迟参数也攒不出批大小，反而让每笔提交白等。因此调参前要先确认连接池大小与业务并发模型，不要让组提交替低并发背锅。

```sql
-- 查看组提交三个队列的当前等待与统计
SHOW GLOBAL STATUS LIKE 'Binlog_group_commit%';

-- 观察同步等待次数与平均组大小
SELECT VARIABLE_NAME, VARIABLE_VALUE
FROM performance_schema.global_status
WHERE VARIABLE_NAME IN (
  'Binlog_group_commit_trigger_count',
  'Binlog_group_commit_trigger_lock_wait',
  'Binlog_group_commit_trigger_timeout'
);
```

## 四、双一参数如何决定写入延迟

### 4.1 双一配置的四种组合

`innodb_flush_log_at_trx_commit` 与 `sync_binlog` 的组合几乎决定了数据库的持久化等级。我把它们四个常见组合都跑了一遍单机压测，结果如下。

| sync_binlog | innodb_flush | 持久性风险 | 单行写入 TPS | 写入 P99 | 适用场景 |
|---|---|---|---|---|---|
| 1 | 1 | 断电不丢 | 3,400 | 4.8ms | 核心交易库 |
| 1 | 2 | 断电最多丢 1 秒 Redo | 9,800 | 2.1ms | 日志与埋点库 |
| 0 | 1 | 断电可能丢 Binlog 导致不一致 | 8,200 | 2.6ms | 不推荐生产 |
| 100 | 2 | 断电最多丢 100 事务 | 14,500 | 1.4ms | 可重建缓存数据 |

`innodb_flush_log_at_trx_commit=2` 只把 Redo 写到操作系统 page cache，进程崩溃不丢，但机器断电会丢；而 `sync_binlog=0` 则是连进程崩溃都可能丢，所以它是最危险的一档。

很多团队为了压测好看只把 `sync_binlog` 调小，却忘了它与 Redo 的持久性等级必须对齐。双一组合里任何一个降级，都会让两阶段提交的判定前提失效，因此参数表最好成对评审，而不是单点改动。

### 4.2 磁盘与文件系统实测影响

同样配置 `sync_binlog=1` 与 `innodb_flush_log_at_trx_commit=1`，换机器前单行写入只有 3,400 TPS，换到新 NVMe 后仅涨到 4,100，远低于预期。

排查下来发现两个原因。第一是 Binlog 与 Redo 放在同一块盘上，双 fsync 争抢 IO 队列，虽然 NVMe 很快但写入放大明显；第二是文件系统用了 `barrier=1` 且挂载参数未开 `noatime`。

拆分日志盘并调整挂载参数后，单行写入达到 6,900 TPS，P99 降到 2.3ms。这里有个经验：NVMe 的随机写延迟虽低，但单次 fsync 仍有 60～110 微秒，组提交才是吞吐的关键放大器。

另一个容易遗漏的点是云盘与本地盘的差异。云盘经过虚拟化层，fsync 延迟抖动明显更大，有时单次刷盘能飙到几毫秒；我们在云上复测时把采样周期拉长到十五分钟，才发现尖峰来自同主机邻居的写放大，后来通过拆分独立数据盘与日志盘才压住。

```ini
[mysqld]
# 持久化与一致性
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1
binlog_format = ROW
binlog_row_image = FULL
innodb_log_file_size = 1G
innodb_log_files_in_group = 4

# 组提交微调
binlog_group_commit_sync_delay = 500
binlog_group_commit_sync_no_delay_count = 50

# 崩溃恢复与校验
binlog_checksum = CRC32
innodb_fast_shutdown = 1
relay_log_recovery = ON
```

## 五、崩溃恢复流程与边界条件验证

### 5.1 崩溃恢复扫描与判定规则

崩溃恢复时 InnoDB 先从最后一个 checkpoint 扫描 Redo，把未持久化的页重放，然后收集处于 prepare 状态的事务，回查 Binlog 是否完整。

判定规则是：在 Binlog 中找到完整的 Commit 记录或 XID 匹配，则前滚提交；找不到或不完整，则根据 undo 回滚。这个回查动作依赖 Binlog 索引与最后一个 binlog 文件的扫描。

如果 `innodb_flush_log_at_trx_commit=1`、`sync_binlog=1`，每个已提交事务的 XID 在 Binlog 与 Redo 中都完整存在，恢复结果确定。恢复完成后，MySQL 会在 error log 打印恢复的事务计数，运维要重点盯这个数字。

我们在自动化发布脚本里增加了一道启动后自检：先读取 error log 中恢复的事务数，再核对 `SHOW MASTER STATUS` 的位点是否连续，最后抽查最近一批订单的更新时间。只有三项都对得上，才允许流量重新打回主库，避免带病节点直接承接线上请求。

```bash
# 1. 检查崩溃前最后一个 binlog 文件与位点
mysql -e "SHOW MASTER STATUS\G"
ls -lh /var/lib/mysql/binlog.* | tail -n 5

# 2. 解析末尾事件，确认最后一个事务 XID 与截断情况
mysqlbinlog --verify-binlog-checksum \
  --base64-output=DECODE-ROWS -v /var/lib/mysql/binlog.000148 \
  | tail -n 60

# 3. 强制校验所有 binlog 是否可完整读取
for f in /var/lib/mysql/binlog.00014*; do
  mysqlbinlog --verify-binlog-checksum "$f" > /dev/null || echo "BAD $f"
done
```

### 5.2 异常边界与人工介入

有一种极端场景：机器崩溃发生时磁盘写入顺序被破坏，导致 Binlog 最后一个 Event 被截断。此时 `relay_log_recovery=ON` 与从库自动截断可以缓解，但前提是主库能启动。

我们演练中故意用 `dd` 破坏 binlog 尾部 64 字节，复现了 `Can't find record` 报错。处理方式是先用 `mysqlbinlog` 解析到最后完整位置，再设置 `innodb_force_recovery=1` 启动拉出数据。

线上绝不能默认把 `innodb_force_recovery` 设成非零，它只在极端救援时使用，且要在备份后才能操作。更稳妥的做法是把 `binlog_checksum` 设为 `CRC32`，任何破坏都能在解析阶段暴露。

恢复演练还要覆盖半同步复制场景：主库重启后如果 binlog 位点回退，从库可能已经重放过后面的部分事件。我们通常先比对 `SHOW MASTER STATUS` 与从库的 `Relay_Master_Log_File`、`Exec_Master_Log_Pos`，确认缺口边界再决定是重建从库还是补拉增量。

## 六、压测数据与参数取舍边界

### 6.1 压测模型与吞吐曲线

我们的压测模型分两档：单行事务 64 并发与批量事务 10 行一批 64 并发，表为 16 列订单表，二级索引 3 个，每轮跑 10 分钟。

第一轮在默认组提交参数下，单行写入 3,400 TPS；打开 `binlog_group_commit_sync_delay=1000` 后涨到 6,800 TPS；再要求 `sync_binlog=1` 保持持久时，通过拆日志盘达到 8,900 TPS。

批量事务下差异被放大：一批 10 行只需单笔 fsync 一次，相比逐行提交减少了 90% 的提交次数，最终稳定在 11,800 TPS，CPU 使用率 47%，IO util 只有 61%。

| 配置阶段 | 并发 | 组提交延迟 | TPS | P99 | IO 利用率 |
|---|---|---|---|---|---|
| 基线双一 | 64 | 0 | 3,400 | 4.8ms | 92% |
| 开组提交延迟 1ms | 64 | 1000us | 6,800 | 2.9ms | 78% |
| 拆日志盘与改挂载 | 64 | 500us | 8,900 | 2.1ms | 64% |
| 10 行批量事务 | 64 | 500us | 11,800 | 1.6ms | 61% |

### 6.2 取舍边界与推荐配置

参数不是越大越好。当 `binlog_group_commit_sync_delay` 设到 3,000 微秒，高压下 TPS 提升到 9,600，但 P99 从 2.1ms 恶化到 12ms，低峰时更明显。

我们的推荐配置是：核心交易库 `innodb_flush_log_at_trx_commit=1`、`sync_binlog=1`、`binlog_group_commit_sync_delay=100～500`、`no_delay_count=20～50`；日志类可重建业务用 `flush=2`、`sync_binlog=100`。

如果数据库部署在云盘或支持 `O_DIRECT_NO_FSYNC` 的存储上，fsync 延迟模型会变化，必须重新压测验证，不能直接照搬本地盘结论。

压测时还建议把业务 SQL 的真实分布带进来，而不是只用主键点查。我们第二轮加入范围查询与二级索引更新后，吞吐比纯点查低了约 18%，原因是页分裂和 undo 写入增加了 Redo 体积，这也是评估组提交收益时不可忽略的底噪。

## 七、监控告警与异常定位命令集

### 7.1 关键指标与告警项

线上要盯住四个核心指标：当前组提交平均批大小、`Innodb_os_log_fsyncs` 速率、Binlog 写入速率、`innodb_row_lock_time_avg`，以及从库秒级延迟。

我推荐把组提交平均批大小作为 IO 瓶颈的第一指标。如果长期为 1，说明并发不足或写入路径没有形成组；如果持续大于 200，就要看 P99 是否恶化。

为了让值班同学一眼看到异常，我们把组提交效率、fsync 频率与从库延迟做成三条告警规则，阈值全部取自压测基线而不是拍脑袋。其中组提交效率用触发次数与同步次数相除，低于 2 就说明合批基本失效。

```yaml
groups:
  - name: mysql-binlog-group
    rules:
      - alert: MysqlGroupCommitLow
        expr: mysql_global_status_binlog_group_commit_trigger_count
          / mysql_global_status_binlog_group_commit_sync < 2
        for: 5m
        labels: { severity: warning }
      - alert: MysqlReplicaLagHigh
        expr: mysql_slave_status_seconds_behind_master > 30
        for: 1m
        labels: { severity: critical }
```

```sql
-- 查看双一配置与组提交参数
SHOW VARIABLES WHERE Variable_name IN (
  'sync_binlog',
  'innodb_flush_log_at_trx_commit',
  'binlog_group_commit_sync_delay',
  'binlog_group_commit_sync_no_delay_count',
  'binlog_checksum'
);

-- 查看组提交与 binlog 状态计数器
SHOW GLOBAL STATUS LIKE 'Binlog_group_commit%';
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';

-- 查看当前长事务与锁等待
SELECT trx_id, trx_state, trx_started,
       ROUND(TIME_TO_SEC(NOW())-TIME_TO_SEC(trx_started),1) AS sec
FROM information_schema.innodb_trx
ORDER BY sec DESC LIMIT 10;
```

### 7.2 常用定位命令集

每次出现主从延迟或吞吐骤降，我会按固定顺序排查：先看 `SHOW SLAVE STATUS` 的 `Seconds_Behind_Master` 与 relay log 位点，再看主库 binlog 大小增长速率。

然后确认是不是大事务造成单个 binlog Event 过大，导致从库重放慢；最后再看组提交批大小与磁盘 IO 等待，确认是否 IO 瓶颈。这套顺序能覆盖 80% 的线上问题。

我们写了一个轻量巡检脚本，定时读取状态计数器并计算平均组大小，发现 `sync_binlog=1` 下平均组大小长期低于 2 时立即告警，避免磁盘延迟偷偷劣化却没人察觉。

```python
# check_group_commit.py: 巡检组提交平均批大小
import pymysql

def sample(host):
    conn = pymysql.connect(host=host, user="monitor")
    cur = conn.cursor()
    cur.execute("SHOW GLOBAL STATUS LIKE 'Binlog_group_commit%'")
    st = dict(cur.fetchall())
    cur.execute("SHOW GLOBAL VARIABLES LIKE 'sync_binlog'")
    sync = dict(cur.fetchall())["sync_binlog"]
    sync_cnt = int(st.get("Binlog_group_commit_sync", 0))
    trx_cnt = int(st.get("Binlog_group_commit_trigger_count", 0))
    avg = trx_cnt / sync_cnt if sync_cnt else 0
    if sync == "1" and avg < 2:
        print(f"WARN {host}: avg_group={avg:.1f}")
```

```json
{
  "cluster": "order-primary-01",
  "snapshot_ts": "2026-12-27T14:02:11+08:00",
  "variables": {
    "sync_binlog": 1,
    "innodb_flush_log_at_trx_commit": 1,
    "binlog_group_commit_sync_delay": 500,
    "binlog_group_commit_sync_no_delay_count": 50
  },
  "status_sample": {
    "Binlog_group_commit_sync": 784021,
    "Binlog_group_commit_sync_time_nsec": 3.82e11,
    "Innodb_os_log_fsyncs": 1248932,
    "avg_group_size": 42.6,
    "slave_delay_sec": 0
  }
}
```

## 八、高频坑与上线检查清单

### 8.1 六个高频踩坑清单

| 编号 | 坑描述 | 典型表现 | 正确做法 |
|---|---|---|---|
| 1 | `sync_binlog=0` 搭配双一 Redo | 断电后从库多数据 | 核心库保持同步双一 |
| 2 | 组提交延迟设太大 | 低峰 P99 飙高 | 延迟 100～500us 起步 |
| 3 | 大事务不拆分 | 从库延迟与 Event 过大 | 单事务控制在 5000 行内 |
| 4 | 忽略 binlog 校验 | 断电尾部截断难恢复 | 开启 CRC32 并定期校验 |
| 5 | 只调大 redo 不做压力验证 | 恢复时间变长 | 压测验证 checkpoint 与恢复时长 |
| 6 | 把 `flush=2` 当持久配置 | 主机掉电丢事务 | 明确业务可丢范围后再设 |

### 8.2 上线前检查清单

- [ ] 确认 `sync_binlog` 与 `innodb_flush_log_at_trx_commit` 属于同一持久化等级。
- [ ] 已拆分 Binlog 与 Redo 存储盘，或验证写 IO 无争抢。
- [ ] `binlog_group_commit_sync_delay` 在压测中同时记录 TPS 与 P99。
- [ ] `binlog_checksum=CRC32`，并抽样执行 `mysqlbinlog --verify-binlog-checksum`。
- [ ] 从库配置 `relay_log_recovery=ON`，演练过强制断电与恢复。
- [ ] 大事务监控阈值上线，单事务行数、时长超限即告警。
- [ ] 保留最近 7 天 binlog，并确认异地备份可恢复到一致位点。

组提交与两阶段提交不是两个孤立的知识点，而是一条从内存到磁盘、从主库到从库的完整可靠性链路。把参数、磁盘布局和校验手段对齐之后，吞吐能涨，睡得也安稳。

最后补充一个经验：每次大版本升级前，都应该重新跑一遍双一验收用例，尤其是从 MySQL 5.7 升级到 8.0 时，组提交路径、Binlog 校验和与锁拆分实现都可能有细节变化。把参数基线、恢复演练和异常注入做成固定脚本，升级才算真正可控。

上线后的前七天，我们还会提高巡检频率，重点观察组提交平均批大小、从库延迟和磁盘 fsync 耗时是否出现漂移，确认整个链路稳定后再切回常规巡检周期。
