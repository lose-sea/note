# MySQL 主从复制：复制延迟排查与高可用架构实战

> 凌晨 1:40，值班群的告警把我从梦里拽了起来：主从复制延迟 356 秒。更糟的是我打开监控面板，曲线显示它从 23:17 就开始缓慢爬坡，两个小时内从 3 秒一路涨到 300 多秒，而我把告警阈值设在 300 秒。等通知发出来，业务已经读了六分钟的老数据。这一晚之后，我彻底重写了排查复制问题的方法论。

## 一、一次深夜告警：复制卡住 356 秒

那一晚的业务流量并不高，主库 QPS 只有 4000 多，远没到瓶颈。

但备库（10.0.1.12 这台）的 `Seconds_Behind_Source` 就是不降。

我先在从库上跑了一遍 `SHOW REPLICA STATUS`，两个线程都是 `Yes`，没有任何报错。

也就是说，复制链路本身没断，是回放速度跟不上主库产生 binlog 的速度。

```sql
-- 从库上执行，先看状态概要
SHOW REPLICA STATUS\G
*************************** 1. row ***************************
             Replica_IO_Running: Yes
            Replica_SQL_Running: Yes
              Replica_IO_State: Waiting for source to send event
        Seconds_Behind_Source: 356
           Source_Log_File: mysql-bin.000248
       Read_Source_Log_Pos: 48123765
             Relay_Log_File: relay-bin.000117
              Relay_Log_Pos: 37820411
  Relay_Source_Log_File: mysql-bin.000248
       Retrieved_Gtid_Set: a1f4-2231:1-882013
            Executed_Gtid_Set: a1f4-2231:1-881657
```

接着看 `SHOW PROCESSLIST`，真相浮出水面：SQL 线程正卡在一个 `ALTER TABLE` 上。

具体是给 `orders` 表加索引，这张表里有 2.1 亿行数据。

查排期记录：这是当天 21:30 一位同事直接在**主库**执行的 DDL。

DDL 本身在主库只跑了 41 秒，但它产生的 binlog 到从库要整段重放，还要拿 MDL 锁。

后面积压的写操作全部排队，延迟从那一刻开始累积。

2.1 亿行加索引，主库 41 秒，从库回放却磨了近十分钟。差距来自三处：主库的 ALTER 走的是 INSTANT/INPLACE 通道，从库回放却把整条 DDL 当普通事务执行；MDL 锁要等排队的写事务清空，又叠一层等待；relay log 里的后续事件全部积压，SQL 线程只能一件一件消化。

这堂课的第一个教训我记到了现在：**主库 DDL 快，不代表从库回放快。**

当晚我们按「确认 → 定位 → 追平」三步走，10 分钟恢复了业务，下面展开讲这套方法。

## 二、主从复制内核：binlog 与位点

动手排查之前，先把复制模型讲清楚，后面所有命令才看得懂。

主库每个提交的事务先写 binlog，再由一个 dump 线程推给从库。

从库的 IO 线程接收后落成 relay log，SQL 线程再逐事务回放。

```mermaid
flowchart LR
    A["主库: 事务提交"] --> B["binlog"]
    B -->|"dump 线程推送"| C["从库 IO 线程"]
    C --> D["relay log"]
    D -->|"顺序回放"| E["从库 SQL 线程"]
    E --> F["从库 InnoDB"]
    E -- "回放大事务 / DDL" --> I["延迟飙升"]
    I --> G["延迟告警"]
    G --> H["排查: 线程状态 + 位点"]
```

复制进度用「位点」描述，老式的是 binlog 文件名加偏移量。

比如 `mysql-bin.000248:48123765`，意思就是复制推到了这个文件的这个位置。

MySQL 5.6 之后有了 GTID，每笔事务一个全局唯一 ID，切换时不用手工找位点。

我们早期吃过手工找位点的亏，新集群一律 `gtid_mode=ON` 起步。

另一个关键点：从库回放默认是**串行的**，5.6 起可开多线程，8.0 默认 4 个 worker。

但单个事务内部的回放无法并行，一个大事务照样卡死整条回放管线。

所以「主库 1000 TPS 写入，从库回放再快也只能一把梭」，是延迟的物理根源。

binlog 格式我们固定用 `ROW`，配合 `binlog_row_image=FULL`，保证数据最稳。

代价是行格式日志量更大，主库忙时从库磁盘写得更凶——这是明确的取舍。

补充一个数字：同样的写负载，ROW 格式的 binlog 量大约是 STATEMENT 的 3～5 倍，我们观察过峰值 4 小时日志量 60GB 对 15GB。磁盘不宽裕的小规格从库，binlog 保留期要相应缩短，否则 relay log 和 binlog 同时写满盘，复制线程会直接报错停下。

还差最后一张拼图：异步、半同步的选择，决定延迟失控时数据会不会丢。

这部分放到第六节展开，先回到当晚的排查现场。

## 三、确认延迟：指标、级别与基准线

`Seconds_Behind_Source` 是最常见的延迟指标，但很多人不知道它怎么算。

结论先行：它只适合「快速看一眼」，不适合当唯一告警源。

它的定义是：SQL 线程当前回放位置的事件时间戳，与主库生成时刻的差。

它有三个著名盲区，任何一个都会骗你：

- relay log 暂时取空时，落后状态下它可能显示 0；
- 大事务正在回放时来不及更新，一直停在 0 或旧值；
- 主从时钟不同步，算出来是负数或偏大的假数。

我们线上 90% 的「复制告警失灵」，都是这三件事之一。

还有一个反直觉的点：从库回放中的慢查询排在队列里时，binlog 里后续会话的增量照样积压，全是隐性堆积，处理稍稍拖一会儿，延迟就开始滚雪球，肉眼盯不下去就得靠心跳数字说话。

要拿真实延迟，推荐在库上放一张心跳表，主库定时写时间戳。

从库端读「当前时间减表里最大时间戳」，得到毫秒级真实延迟。

```sql
-- 主库和从库各建一张心跳表（结构一致即可）
CREATE TABLE IF NOT EXISTS hb_heartbeat (
  id TINYINT PRIMARY KEY,
  ts TIMESTAMP(6) NOT NULL
) ENGINE=InnoDB;

-- 主库上每分钟写入一次，NOW(6) 精度到微秒
INSERT INTO hb_heartbeat VALUES (1, NOW(6))
ON DUPLICATE KEY UPDATE ts = VALUES(ts);

-- 从库上查询：差值即真实延迟（微秒转毫秒）
SELECT TIMESTAMPDIFF(MICROSECOND, MAX(ts), NOW(6)) / 1000
  AS lag_ms FROM hb_heartbeat;
```

比心跳表更省事的是 `pt-heartbeat` 工具，原理完全一样。

pt-heartbeat 用 `--update` 在主库写心跳，`--monitor` 在从库读数，输出的毫秒数直接进监控。注意心跳表别和业务表放同一个库，避免业务 DDL 误伤，我们统一丢到独立的 `monitor` 库。

我们用 mysqld_exporter 采集数据，配上下面这套告警规则：

```json
{
  "groups": [{
    "name": "mysql-replication",
    "rules": [
      {
        "alert": "ReplicationLagHigh",
        "expr": "mysql_slave_status_seconds_behind_master > 30",
        "for": "2m",
        "labels": {"severity": "warning"},
        "annotations": {"summary": "复制延迟 {{ $value }}s"}
      },
      {
        "alert": "ReplicationThreadDown",
        "expr": "mysql_slave_status_slave_io_running == 0 or mysql_slave_status_slave_sql_running == 0",
        "for": "1m",
        "labels": {"severity": "critical"}
      }
    ]
  }]
}
```

注意 `for: 2m`：持续两分钟才告警，避免瞬时抖动刷屏。

分级阈值线上我们是这么定的，可以直接抄：

| 级别 | 延迟区间 | 处理动作 |
|---|---|---|
| 健康 | < 5 秒 | 只看不处理 |
| 观察 | 5 ~ 30 秒 | 查 SQL 线程状态，记录原因 |
| 预警 | 30 ~ 120 秒 | 拉群定位，暂停低优任务 |
| 故障 | > 120 秒 | 走追平预案，必要时切读流量 |

关键数字记住三个：健康线 5 秒、告警线 30 秒、故障线 120 秒。

比阈值更重要的是趋势：延迟在涨还是在降，决定是等还是动手。

阈值定多少没有标准答案，取决于业务对旧数据的容忍度。我们定 30 秒，是因为搜索服务读从库，超过 30 秒的数据会影响推荐时效，业务侧确认可接受。报表同学能容忍 5 分钟，但我们单独建设报表库，不让它跟交易链路混在一起。

我们监控里还画了心跳延迟的 5 分钟斜率，涨速超过 5s/min 就提前预警。

另外要养成习惯：看延迟时把 IO 线程位点和 SQL 线程位点一起看。IO 线程落后说明网络或主库侧有问题，SQL 线程落后才是回放慢，处置方向完全不同。我们把这句写进了值班手册，新同学上手先背这句，值班三周后基本都能独立定位。

延迟确认「真有问题」之后，下一步是定位根因。

## 四、定位延迟：三大类原因排查

排查顺序按概率排序：主库、网络、从库，三类逐个排除。

一条铁律：在从库上先看 `SHOW PROCESSLIST`，SQL 线程的 State 直接指路。

State 是 `Waiting for next event` 说明在等事件，问题多半不在回放。

State 长时间停在 `Applying batch` 或某个 DDL 上，问题就在回放本身。

### 4.1 主库侧：binlog 没发出来

先去主库确认 binlog 最新位点还在前进，dump 线程有没有卡住。

命令就两句：主库上 `SHOW MASTER STATUS` 看当前位点，和从库读到的位点做差；再 `SHOW PROCESSLIST` 看 Binlog Dump 线程的 State。

State 停在 `Sending binlog event to replica`，说明正在推大事件：一整段 binlog 是一次性发出的，期间所有从库都被拖住。

我们踩过一次：运营手动 UPDATE 扫了 8000 万行，binlog 一次写出 4.2GB，六个从库延迟同时冲到 200 秒以上，只能临时停掉同步逐个追。

后来我们给大事务加了监控：单事务 binlog 超过 200MB 立刻拉群，同时要求批量任务必须分批提交，这半年再没复发过。

### 4.2 网络侧：丢包与带宽

从库 `Read_Source_Log_Pos` 很久不涨，主库 dump 又正常，就看网络。

用 `iftop -i eth0 -n` 看复制连接带宽，用 `ss -s` 看重传队列。

跨机房复制有个经典事故：专线丢包 0.1%，TCP 重传把吞吐打到十分之一。

我们实测 10G 内网下 ROW 格式复制峰值约 300MB/s，CPU 先顶不住。

后来给复制流量单独划了 VLAN，跟备份、业务隔开，这是血泪教训。

### 4.3 从库侧：SQL 线程卡住

从库自身最常出问题，按出现频率排：DDL 锁等待、大事务、磁盘 IO。

`SHOW PROCESSLIST` 的 `info` 列会直接显示正在回放的 SQL 语句。

配合 `performance_schema.replication_applier_status` 看错误与落后身份。

```sql
-- 从库：查看回放线程状态与最近一次错误
SELECT SERVICE_STATE, LAST_ERROR_NUMBER,
       LAST_ERROR_MESSAGE
FROM performance_schema.replication_applier_status;

-- 多线程回放时，看每个 worker 正在应用的事务
SELECT WORKER_ID, APPLYING_TRANSACTION
FROM performance_schema.replication_applier_status_by_worker;
```

磁盘 IO 峰值时看 `iostat -x 1 3` 的 `%util`，SSD 也别长时间顶在 95%。

回放线程对 IO 延迟极其敏感，一次 200ms 的抖动就能让延迟跳 10 秒。

三类原因的判别速查表收好：

| 现象 | 排查命令 | 常见根因 |
|---|---|---|
| IO 线程位点不涨 | 主库看 dump 线程 | 大事务、binlog 磁盘满 |
| 位点在涨但延迟高 | iftop / ss 看重传 | 跨机房丢包、带宽竞争 |
| SQL 线程卡在语句 | 从库 PROCESSLIST | DDL 锁等待、大事务回放 |

定位到根因，追平才有正确姿势，盲目重启复制线程是没有用的。

## 五、追平复制：三种处理手段

定位完成，接下来的动作按「治标 → 治本 → 兜底」三层递进。

### 5.1 治标：跳位点与临时改位点

如果造成延迟的是一个**确认无害**的事务，可以跳过它继续回放。

我只在两种场景敢这么干：事务只写了临时表，或事务内容可人工补偿。

```sql
-- 场景一：跳过当前出错的单条事务（先停 SQL 线程）
STOP REPLICA SQL_THREAD;
SET GLOBAL SQL_SLAVE_SKIP_COUNTER = 1;
START REPLICA SQL_THREAD;

-- 场景二：把位点直接拽到主库当前位点（明确丢数据！）
STOP REPLICA;
CHANGE REPLICATION SOURCE TO
  SOURCE_LOG_FILE = 'mysql-bin.000248',
  SOURCE_LOG_POS = 48123765,
  SOURCE_AUTO_POSITION = 0;
START REPLICA;
```

场景二会**静默丢数据**，必须业务确认可接受，并在变更单里写明。

生产上我们只用它处理「binlog 被误删、从库彻底断链」这种绝境。

### 5.2 治本：拆大事务与限流

让它不再复发，靠的是把「大动作」拆成「小碎步」。

DDL 一律走 `pt-online-schema-change`，默认 500 行一批，加 `--max-lag 5`。

批量 UPDATE / DELETE 强制分批：每批 1000 行，批间 `sleep 1` 秒。

pt-osc 的参数我们固定一套：`--chunk-size 500`、`--max-lag 5`、`--critical-load Threads_running=100`。超过 max-lag 脚本自动休眠，夜间低峰跑，结束校验表结构与行数一致才删临时表。这套参数跑了两年，没再因为 DDL 出过复制事故。

```bash
#!/usr/bin/env bash
# 每 10 秒取样一次，观察追平速度
for i in $(seq 1 6); do
  mysql -h 10.0.1.12 -urepl -p'****' -N -e \
    "SHOW REPLICA STATUS\G" \
    | awk '/Seconds_Behind_Source/ {print $2}'
  sleep 10
done
```

配合一段 Python 算追平 ETA，回答「还要多久」这个老板最爱问的问题：

```python
import subprocess

def lag():
    out = subprocess.check_output(
        ["mysql", "-h10.0.1.12", "-urepl", "-p****",
         "-N", "-e", "SHOW REPLICA STATUS\\G"])
    for line in out.splitlines():
        if b"Seconds_Behind_Source:" in line:
            return int(line.split(b":")[1])
    return None

s = [lag() for _ in range(6)]            # 每 10s 一个样本
delta = [b - a for a, b in zip(s, s[1:])]
speed = -(sum(delta) / len(delta)) / 10  # 正数=每秒追赶秒数
eta = (s[-1] / speed / 60) if speed else None
print(f"当前延迟 {s[-1]}s，追平速度 {speed:.2f}s/s，ETA {eta:.1f} 分钟")
```

从库回放能力是有限的，追不上就要考虑重新灌入或直接切换流量。

脚本只能算匀速追平的 ETA，真实延迟下降是先快后慢的：大事务回放完的那一瞬能追回一大截，剩下的小事务按速率爬。所以这个数只当参考，判据看两件事：延迟是否单调下降，从库 IO util 有没有余量。

### 5.3 兜底：临时解绑从库

延迟实在压不下来的场景，比如报表从库被查询打满，解绑最干脆。

步骤：业务读流量切走 → `STOP REPLICA` → 清理 relay log → 重新绑定。

绑定后先让它追一会儿，延迟降到 30 秒内再放读流量，避免读到半新半旧。

重灌也有讲究：全量备份恢复后，从备份时刻的位点开始追增量，不要从头灌二进制。我们一般选凌晨低峰做，限速 100MB/s，同时把 relay log 换到独立的临时目录，避免把系统盘写满。

三种手段做个对比，方便你按场景选：

| 手段 | 适用场景 | 主要风险 | 恢复成本 |
|---|---|---|---|
| 跳位点 | 单条无害事务 | 跳过真实变更 | 低，秒级 |
| 拆大事务 | 高频批量任务 | 耗时拉长 | 中，分钟级 |
| 解绑重灌 | 回放能力不足 | 数据重建全量 | 高，小时级 |

三者的共同前提：**先定位，再动手，变更留痕**。

## 六、半同步与多源：提升可用性

从这一节开始讲怎么让延迟「不那么危险」，先谈半同步复制。

异步复制下，主库提交即返回，从库落后再多也不影响主库写。

代价是主库瞬间宕机时，未同步的事务直接丢掉，量级可能是几百笔。

半同步要求至少一个从库 ACK 后才提交返回，把丢失窗口压到接近零。

```sql
-- 主库侧（MySQL 8.0 自带插件）
INSTALL PLUGIN rpl_semi_sync_source SONAME 'semisync_source.so';
SET GLOBAL rpl_semi_sync_source_enabled = 1;
SET GLOBAL rpl_semi_sync_source_timeout = 3000;

-- 从库侧同样安装并开启，才会返回 ACK
INSTALL PLUGIN rpl_semi_sync_replica SONAME 'semisync_replica.so';
SET GLOBAL rpl_semi_sync_replica_enabled = 1;

-- 观察状态：Rpl_semi_sync_source_no_tx 应持续为 0
SHOW STATUS LIKE 'Rpl_semi_sync_source%';
```

注意 `timeout = 3000`：3 秒收不到 ACK 自动降级为异步，写不阻塞。

降级本身不可怕，可怕的是降级没人知道，必须给 Lost 数配告警。

我们开启半同步后实测：单机写 p99 延迟从 0.4ms 涨到 0.9ms，完全可接受。

注意只有一台从库时它也防不住「这台从库坏了」，所以至少配两台。

半同步还有个隐藏收益：把从库数据新鲜度变成硬约束，业务读从库才有底气。挂半同步的只读实例，要求延迟不超过 2 秒，超过就把查询自动切到其他副本，这是读流量治理的底线。

再说多源复制：把多个主库的 binlog 合并到一台汇总从库做报表。

它帮我们把 6 套业务库的报表查询全部挪走，主库 QPS 直接降了一截。

多源报表库的延迟等于最慢那条通道的延迟，通道要独立告警。

忙时对多源库强制只读，延迟超 30 秒自动阻断查询，防读半新半旧。

多源复制建表有讲究：各来源表 schema 统一，靠一份共享 DDL 脚本维护，上线前自动比对结构；同名业务库用前缀区分，比如 `order_a`、`order_b`。最痛的是主库改表结构，来源一变多源从库直接报错停摆，所以执行 ALTER 前必须确认多源通道能正常同步。

三种复制模式的取舍，一张表说清楚：

| 复制模式 | 一致性 | 写延迟 | 丢失窗口 | 适用场景 |
|---|---|---|---|---|
| 异步 | 最终一致 | 最低 | 秒级可能 | 报表、缓存 |
| 半同步 | 近强一致 | 略增 0.5ms | 接近 0 | 核心交易库 |
| 组复制 | 强一致 | 最高 | 0 | 金融级场景 |

## 七、高可用切换：从 MHA 到组复制

延迟与丢数据的问题解决后，最后一环是「主库挂了怎么办」。

我们的架构演进走过三个阶段，每一步都是一次事故换来的。

第一阶段是 MHA：检测主库故障、提升候选从库、漂移虚拟 IP。

MHA 本身没问题，但切换脚本、SSH 密钥、VIP 脚本全靠手工维护。

有一次机房一主一备断电，脚本里 VIP 路径写错，业务连到了只读库。

那次故障时长 30 分钟，一半时间花在「脚本为什么没执行对」上。

换掉 MHA 的另一个原因是它对 GTID 支持别扭：5.7 之后我们全面启用 GTID，MHA 算位点总要多一重转换。orchestrator 原生吃 GTID，切换只认 Executed_Gtid_Set，逻辑清爽一截，排障也不用再手工对比 binlog 文件名。

```yaml
# MHA 配置核心段：候选主库与切换脚本（密码已脱敏）
[server default]
manager_workdir=/data/mha/order
master_binlog_dir=/data/mysql/binlog
ping_interval=2
repl_user=repl
repl_password=******
master_ip_failover_script=/data/mha/bin/master_ip_failover

# 高配机器优先升主，避免换到小机器后二次故障
[server1]
hostname=10.0.1.11

[server2]
hostname=10.0.1.12
candidate_master=1

[server3]
hostname=10.0.1.13
no_master=1
```

MHA 维护成本太高，我们换成了 orchestrator：自动发现拓扑、自动选主。

它每 5 秒探测一次，延迟超阈值的实例自动从候选池子里摘掉。

换掉之后做过 12 次故障演练，平均 RTO 从 40 秒降到 8 秒。

切换还有一步常被忽略：切完第一时间验证新主库 binlog 开启、只读已关、账号权限齐全。我们出过一次忘关只读的事故，应用写库全部报错，页面 500 了十分钟，最后发现是权限开关忘了复位。

最新选择是 MGR（组复制）：Paxos 协议选主，成员间强一致。

但 MGR 对网络抖动敏感，跨机房 50ms 以上延迟就用不了，我们只放内网。

一句话总结选型：**一致性要求越高越往右选，代价是写延迟越高。**

三个方案的对比如下：

| 方案 | 选主方式 | 外部依赖 | 实测 RTO | 维护成本 |
|---|---|---|---|---|
| MHA | 脚本 + VIP | SSH、脚本路径 | 40 秒+ | 高 |
| Orchestrator | 自动探测 | 健康检查 | 8 秒 | 中 |
| MGR | Paxos 协议 | 低延迟网络 | 秒级 | 低 |

演练是最贵的「省钱」：每季度至少一次模拟故障，验收 RTO < 30 秒。

每次演练的切换日志都要存档，下次排障时能少走一半弯路。

## 八、六个高频坑与上线检查清单

先说结论：下面这些坑没有一个是深奥原理，全是深夜最容易发生的工程失误。每一条我都付过真金白银的代价，写在这里，希望你下次遇到能直接避过去。

最后把六年在复制上踩过的坑攒成两张表，直接照抄可避雷。

### 8.1 六个高频坑盘点

| # | 坑 | 现象与后果 | 应对建议 |
|---|---|---|---|
| 1 | 只看 Seconds_Behind | 落后时显示 0，告警失灵 | 心跳表 + 双线程状态 |
| 2 | 主库直接跑 DDL | 从库回放大事务卡死 | pt-osc 拆批执行 |
| 3 | 半同步静默降级 | Lost 数上涨无人知 | 监控 Lost 与插件状态 |
| 4 | 主从时钟不同步 | 延迟假负数、位点错乱 | chrony 统一对时 |
| 5 | 备份与复制抢带宽 | 追平速度骤降 | 备份限速、错峰 VLAN |
| 6 | 切换后忘开只读兜底 | 脑裂双写丢数据 | super_read_only=ON |

每个坑都是真金白银买来的，第 6 条最贵，花过一次 40 分钟的故障。

### 8.2 上线前检查清单

| 检查项 | 合格标准 |
|---|---|
| server_id / server_uuid | 全局唯一，uuid 不一致直接停 |
| binlog 配置 | format=ROW、row_image=FULL、保留 ≥ 24h |
| GTID | gtid_mode=ON、enforce_gtid_consistency=ON |
| 半同步 | timeout=3000、Lost 数告警已接入 |
| 从库只读 | super_read_only=ON，应用账号无写权限 |
| 复制账号 | 仅授 REPLICATION SLAVE 权限 |
| 监控 | IO/SQL 线程状态 + 心跳延迟 30s 告警 |
| 演练 | 季度切换演练留档，RTO < 30s |

把这张表塞进发布平台的检查项里，每次上线自动勾选，少踩一半坑。

复制延迟不可怕，可怕的是没人知道它在涨。

方法论回到开头那句话：先确认真实延迟，再定位根因，最后选手段。

写完这篇我看了眼监控：心跳延迟 0.8ms，主从之间一片平静。