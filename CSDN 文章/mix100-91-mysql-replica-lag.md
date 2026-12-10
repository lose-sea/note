# MySQL 主从延迟实战：并行复制、大事务与读写分离

> 主库写入 8 毫秒就返回，从库 40 秒后才看见这行数据。中间那 39.99 秒里，用户的刷新、客服的截图、运营的报表，全都在读一个旧世界。

延迟不是"运维指标"，是产品指标。它最终会以"刚发的评论怎么不见了""改完价格还是老价格"的形式，出现在用户工单里。

## 延迟为什么总在半夜爆

白天有流量压着，你盯着大盘；半夜没人看，它就悄悄炸了。

延迟的成因只有五类，但它们在夜里会互相叠加：备份在跑、批量任务在跑、监控采样在跑，从库本来就只剩半条命。

先认清一件事：延迟不是"慢慢变大"。它等于**积压量 ÷ (写入速率 − 回放速率)**，只要差额为正，延迟就线性上涨，直到业务波峰结束。

### 单线程回放的老账

MySQL 5.6 之前，从库只有一个 SQL 线程。主库 32 核并行写入，从库排在单车道。

主库每秒 8000 个事务，从库每秒只能回放 3000 个，差额 5000 就是延迟的增速。

这种情况下，加从库没用，加 CPU 也没用，因为瓶颈是"一个线程"。唯一的出路是并行回放。

### 大事务是最狠的一刀

一个事务不管多大，在从库上只能由一个 worker 回放，而且必须整体提交。

10 万行的 UPDATE 在主库跑了 40 秒，在从库也要 40 秒。这 40 秒里，同批次的其他事务全部卡在提交顺序上等着它。

更糟的是，这 40 秒内延迟曲线是**直线上升**的，因为回放速率降到了 0。

### 元数据锁也会堵路

DDL 在从库上是串行执行的，而且它要等所有正在读这张表的查询释放 MDL。

从库上常年挂着报表 SQL、备份工具、还有 DBA 手敲的 SELECT。一个跑了 90 秒的 SELECT 就能让 ALTER 等 90 秒，后面的所有事务再等这个 ALTER。

于是你看到的现象是：延迟突然从 0 跳到 90 秒，然后一直不动。

### 锁冲突与网络抖动

从库上有自己的读流量，行锁冲突、间隙锁等待都会让 apply 线程进入 `statistics` 状态。

网络抖动则表现得很隐蔽：IO 线程重连、relay log 停止增长、`Seconds_Behind_Master` 反而显示 0。

| 成因 | 典型表象 | 定位手段 |
| --- | --- | --- |
| 单线程回放 | 延迟匀速上涨，CPU 单核跑满 | `SHOW PROCESSLIST` 看 SQL 线程 |
| 大事务 | 延迟直线拉升，随后骤降 | `performance_schema` 看事务行数 |
| DDL / MDL | 延迟阶跃式跳变，长时间不动 | `sys.schema_table_lock_waits` |
| 锁冲突 | apply 线程频繁 `statistics` | `SHOW ENGINE INNODB STATUS` |
| 网络 / IO | relay log 不增长，SBM 显示 0 | `Relay_Log_Space` + 主库 `SHOW BINARY LOGS` |

### 延迟为什么会自己回落

好消息是延迟大多会自愈：写入速率一降，回放就追上了。

坏消息是追赶速度有上限。多个 worker 并行时，追上 400 秒积压大约需要 400 秒除以并行度，前提是这期间没有新的大事务插队。

所以凌晨三点的延迟，往往在早高峰前刚好追平；而早高峰一到，又立刻反弹。

如果你的曲线每天都是这个形状，说明系统的回放能力已经不够用了，不是偶发事故。

## 先把延迟量准再去优化

量不准，后面所有优化都是玄学。

### 内置秒数为什么撒谎

`Seconds_Behind_Master` 的算法是：从库当前时间，减去"正在回放的 event 的时间戳"。

它有四个典型失真场景：

1. **IO 线程断了**：SQL 线程没事件可回放，指标显示 0 或 NULL，但数据已经停在十分钟前。
2. **大事务执行中**：时间戳取的是事务起点，事务跑多久，指标就涨多久，这是高估。
3. **多线程复制**：指标取的是协调线程的低水位，某个落后 worker 的进度根本不体现。
4. **主从时钟不同步**：直接偏差，甚至出现负数被截断成 0。

结论很明确：它只能回答"复制线程还活着吗"，不能当 SLA 指标。把它放在大盘上做辅助信号，别拿它当报警的唯一依据。

### 心跳表才是最准的尺

`pt-heartbeat` 的思路很朴素：在主库每秒更新一行时间戳，在从库读这行，算差值。

它测的是**端到端可见延迟**——数据什么时候真的能被读到，这正是业务关心的东西。

```bash
# 主库：每秒写一次心跳
pt-heartbeat --host=10.0.1.10 --database=monitor --table=heartbeat \
  --update --interval=1 --daemonize --pid=/var/run/pt-heartbeat.pid

# 从库：持续观察，--master-server-id 必须与主库 server_id 一致
pt-heartbeat --host=10.0.1.21 --database=monitor --table=heartbeat \
  --monitor --interval=1 --master-server-id=10330
```

心跳表要建在独立库，别跟业务表混在一起，否则被备份锁住时心跳也停了。

`--update` 进程要监控存活。它挂了，延迟不会变大，但你会失去唯一的真相——曲线变成一条平线，盯看板的人以为一切正常。

### 空洞与位点怎么看

GTID 环境下还有一个更硬的指标：`gtid_executed` 的差集。

主库的 `gtid_executed` 减去从库的，剩下的就是"还没回放的事务"。这个数字不撒谎，因为它对应的是真实事务边界。

```sql
-- 主库
SELECT @@GLOBAL.gtid_executed AS master_executed;

-- 从库：看每个 worker 正在啃哪个事务
SELECT WORKER_ID, SERVICE_STATE,
       LEFT(APPLYING_TRANSACTION, 41) AS gtid,
       TIMESTAMPDIFF(SECOND,
         APPLYING_TRANSACTION_IMMEDIATE_COMMIT_TIMESTAMP, NOW()) AS age_s
  FROM performance_schema.replication_applier_status_by_worker
 ORDER BY age_s DESC LIMIT 5;
```

如果某个 worker 的 `age_s` 长时间停在同一个值，说明它卡在一个大事务或一把锁上——这比任何秒数都直观。

差集的数量也值得直接算出来。主库与从库各取一次 `gtid_executed`，用 `gtid_subtract()` 做差，剩下的就是未回放的事务。

这个数字比秒数更适合报警，因为它对应真实的事务边界，不会因为时钟或空闲而失真。

差集大、心跳延迟也大，是真实积压；差集为零、心跳还在涨，多半是心跳表本身被锁住了。

整条链路上，延迟可能发生在任何一个环节，先看清楚再动手：

```mermaid
flowchart LR
  W["业务写入"] --> M["master 提交"]
  M --> BG["binlog 组提交"]
  BG -->|dump thread| RL["relay log"]
  RL --> CO["coordinator"]
  CO --> W1["worker 1"]
  CO --> W2["worker N"]
  W1 --> DB["从库数据"]
  W2 --> DB
  M -.->|半同步 ACK| ACK["至少一份落盘"]
```

图上能看出两个关键点：`relay log` 之前是传输问题，之后才是回放问题。两者要用不同指标分开看。

## 并行复制到底并了什么

并行复制的本质，是判断"两个事务能不能同时执行"。

判断依据不同，并行度就完全不同。

### 逻辑时钟怎么并行

5.7 的 `LOGICAL_CLOCK` 靠主库的组提交：同一个 commit group 里的事务，`last_committed` 相同，从库可以并行回放。

所以并行度取决于**组提交的宽度**。低并发业务、单线程压测、批量小事务，一个 group 里常常只有一个事务，从库并行等于没开。

这时候要在主库上人为"攒批"：

```ini
[mysqld]
# 从库
replica_parallel_workers      = 8
replica_parallel_type         = LOGICAL_CLOCK
replica_preserve_commit_order = ON

# 主库：把更多事务攒进同一个 group
binlog_group_commit_sync_delay          = 500
binlog_group_commit_sync_no_delay_count = 16
```

`sync_delay` 单位是微秒。500 微秒意味着：每次提交最多多等 0.5 毫秒，换取更宽的 group。

这是拿主库的 0.5ms，去换从库的并行度。值不值，看你的 P99 写入延迟还剩多少余量。

### 写集并行的机制

8.0 的 `WRITESET` 换了个判断依据：不再看"是不是同一批提交"，而是看"两个事务改的行有没有交集"。

主库为每个事务计算行级哈希集合，写进 binlog；从库据此判断依赖关系，不冲突就并行。

好处是**不依赖组提交**。事务分散在不同毫秒提交，只要不碰同一行、同一个唯一键，照样能并。

`WRITESET_SESSION` 更保守：同一会话的事务永远串行。安全，但并行度低一档。

写集不是免费的。每个事务的行哈希要占内存，`binlog_transaction_dependency_history_size` 默认只保留 25000 条历史，超了就会退化成保守依赖。

另外它依赖 `binlog_row_image=FULL`。把行镜像改成 `MINIMAL` 省 binlog 体积，会直接让写集判定失准。

| 策略 | 并行依据 | 主库开销 | 适用场景 |
| --- | --- | --- | --- |
| `DATABASE` | 按库划分 | 无 | 多库、单库内几乎无并发 |
| `LOGICAL_CLOCK` | 组提交批次 | 需 `sync_delay` 攒批 | 高并发、写入密集 |
| `WRITESET` | 行级写集哈希 | 计算哈希，约 3%～8% CPU | 低并发也要并行 |

注意 `replica_preserve_commit_order=ON` 必须开。它是"执行可以并行，提交必须按序"，否则崩溃恢复后从库数据可能和主库分叉。

开了它以后，worker 执行完还得排队提交。所以并行复制的收益上限，是"除提交以外的部分"。

### 组提交延迟的取舍

`sync_delay` 不是越大越好。设成 5000 微秒，主库写入延迟直接多 5ms，业务先炸了。

这个参数还有个副作用：它把提交时间拉长，主库的写入抖动会被放大。对延迟敏感的业务，先小流量试一周。

经验区间：200～1000 微秒，配合 `no_delay_count` 8～32。上线后盯两个数：主库 P99 写入延迟、从库 worker 的忙比例。

worker 数量也别拍脑袋。经验值 `min(CPU 核数 / 2, 16)`，且不要超过主库平均组提交宽度太多。

加到 64 个 worker，但平均组宽只有 3，多出来的 61 个线程只贡献内存占用和上下文切换。

### 并行不生效怎么查

按三步走，基本能在十分钟内定位。

第一步，看 worker 是否真的在并行：`performance_schema` 里 `SERVICE_STATE=APPLYING` 的 worker 数量，长期只有 1，说明并行没起来。

第二步，确认 delay 真的生效：`Binlog_group_commit_trigger_time` 除以 `Binlog_group_commit_trigger_count`，就是每次组提交的平均等待。接近 0，说明事务根本攒不起来。

第三步，看 `replica_parallel_type` 有没有被配置文件里的旧参数覆盖。5.7 升 8.0 时，很多实例还留着 `slave_parallel_type=DATABASE`。

## 大事务拆解的实操手法

大事务是所有延迟事故里最常见、也最容易预防的一类。

### 十万行更新的代价

为什么一个 10 万行的 UPDATE 能卡住全部 worker？

因为事务是**最小回放单位**。worker A 拿到这个事务，其余 worker 即使能执行后面的事务，也不能提交——提交顺序被它占着。

先确认是谁在拖后腿，别对着 SHOW PROCESSLIST 猜：

```sql
-- 主库：找出正在跑的大事务
SELECT trx_mysql_thread_id AS conn_id,
       trx_rows_modified   AS rows_mod,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS age_s
  FROM information_schema.innodb_trx
 WHERE trx_rows_modified > 50000
 ORDER BY rows_mod DESC;
```

同时还有三重放大：

- binlog 单事务体积大，dump 传输和 relay log 写入都变慢；
- 从库要维护 10 万行的 undo，history list 暴涨，purge 跟不上；
- 如果从库索引与主库不一致，行定位成本高一个量级，同一个 UPDATE 慢 5 倍很常见。

### 分批删除的写法

拆解的原则：**按主键切片，批间留缝**。

每批 500～2000 行，批与批之间 sleep 几十毫秒，让复制有机会追上。

```sql
-- 清理历史日志：按主键区间切片，每批 1000 行
CREATE PROCEDURE purge_order_log(IN p_end DATE)
BEGIN
  DECLARE v_lo BIGINT DEFAULT 1;
  WHILE v_lo <= 10000000 DO
    DELETE FROM t_order_log
     WHERE id BETWEEN v_lo AND v_lo + 999
       AND created_at < p_end;
    SET v_lo = v_lo + 1000;
    DO SLEEP(0.05);
  END WHILE;
END;
```

UPDATE 同理：先 `SELECT id` 拿到主键区间，再按区间循环更新，不要写 `UPDATE ... WHERE status=0` 这种全表条件。

现成工具可以用 `pt-archiver`，它自带 `--limit`、`--sleep`、`--purge`，还能断点续跑。

### 拆分之后怎么校验

分批之后，操作就不再是原子的。三件事必须补上：

- **断点续跑**：把游标落库，进程挂了下次从游标继续；
- **幂等**：每批操作重复执行结果一致，别用 `+=` 这类非幂等写法；
- **收尾校验**：用 `CHECKSUM TABLE` 或分段 `COUNT(*)` 对账，确认没有漏片。

## 读写分离下的一致性兜底

读写分离把延迟从"运维问题"变成了"业务 bug"。

### 把会话粘在主库上

最直接的做法：写操作之后的 N 秒内，这个会话的所有读都走主库。

用户能感知到的旧数据只有三种：自己刚写的那条看不到、别人刚写的那条看不到、列表总数少了一个。

严格来说，粘主只对"写过的那个人"生效，所以它真正解决的问题只有第一种。后两种属于全局一致性，要么接受，要么就得等位点。

N 取多少？取你 P99 延迟的 1.5 倍，通常 1～3 秒。代价是这段时间主库多扛一点读流量。

实现上放在路由层：写操作成功后打一个 thread-local 标记，读请求先看标记，过期时间到了自动回落从库。

### 等待函数的用法

更精确的做法是"等到达标"而不是"等够时间"。

```sql
-- 写入成功后，把主库位点带回应用
SELECT @@GLOBAL.gtid_executed;   -- 3f9a1c2e-...:88213

-- 从库上等待，最多 500ms
SELECT WAIT_FOR_EXECUTED_GTID_SET('3f9a1c2e-...:88213', 0.5);
-- 返回 0：已追上；返回 1：超时
```

返回值必须处理。超时还硬等，延迟一上来就会把从库连接池全部占死，比读到旧数据更严重。

超时的正确动作是**回退读主库**，而不是重试。

等待函数还有两个细节：GTID 集合要取写入事务的完整范围，只写单个 GTID 时容易漏掉同一批的其他事务；超时时间不要超过 1 秒，否则一次慢查询就能拖垮整个请求链路。

### 主库读流量怎么估

粘主会把一部分读压力搬回主库，搬多少要提前算。

估算方式：写请求占比乘以峰值 QPS，再乘以粘主窗口。比如 3 万 QPS 里 10% 是写，粘主 2 秒，主库就要多扛约 6000 个读请求。

如果主库余量不够，就先缩短粘主窗口，同时用 GTID 等待兜住真正关键的那几个接口。

关键接口白名单通常很短：下单后的订单详情、支付后的余额、发布后的内容页。其余读走从库完全可以接受。

### 半同步的真实代价

半同步解决的是"主库挂了会不会丢事务"，不是"从库读到的是不是新数据"。

它只保证至少一个从库**收到了 binlog 并落盘**，不保证已经 apply。所以它对读一致性没有帮助。

代价是每次提交多一个网络往返。同机房 0.3～0.8ms，TPS 掉 5%～15%；跨机房 2～5ms，吞吐直接腰斩。

还有一个暗坑：`rpl_semi_sync_master_timeout` 默认 10 秒，超时后自动降级为异步，日志里只有一行 warning。

降级期间没有任何保护，而你的监控大概率没盯这个状态。

## 监控指标与报警阈值设定

监控要盯"积压"，不要只盯"秒数"。

### 三条核心曲线

- **心跳延迟**：端到端可见延迟，业务视角的唯一真相；
- **relay log 积压字节**：`Relay_Log_Space` 的增速，能提前 10 分钟预警；
- **worker 忙比例**：有多少 worker 处于 `APPLYING`，判断是"没并行"还是"并行不够"。

### 阈值应该怎么定

阈值要按业务能忍多久来定，不是按经验值抄。

| 指标 | 警告 | 严重 | 持续 | 动作 |
| --- | --- | --- | --- | --- |
| 心跳延迟 | > 3s | > 30s | 2min | 切读主库 / 限流 |
| relay 积压 | > 1GB | > 4GB | 5min | 查大事务 |
| worker 忙比 | < 50% | — | 10min | 查并行配置 |
| 半同步降级 | 任一 | — | 立即 | 检查网络与从库 |

```yaml
# 告警规则（Prometheus 风格）
groups:
  - name: mysql-replication
    rules:
      - alert: ReplicaLagWarning
        expr: mysql_heartbeat_lag_ms > 3000
        for: 2m
        labels: { severity: warning }
      - alert: ReplicaLagCritical
        expr: mysql_heartbeat_lag_ms > 30000
        for: 1m
        labels: { severity: critical }
      - alert: RelayLogBacklog
        expr: mysql_relay_log_space_bytes > 4 * 1024 ^ 3
        for: 5m
        labels: { severity: critical }
```

告警要带上下文：当前最大事务行数、正在跑的 DDL、从库上的长查询。否则值班的人只能靠猜。

还有一类指标值得单独看：延迟的**持续时间分布**。偶发 5 秒不可怕，每天固定时段 30 秒才是真问题。

把一天内“延迟 > 3s”的分钟数画成曲线，你能很清楚地看到它跟哪个定时任务重叠。

顺手写一个巡检脚本，把每台从库的延迟批量打出来：

```python
import pymysql

SQL = ("SELECT TIMESTAMPDIFF(MICROSECOND, ts, NOW(6)) / 1000 "
       "FROM monitor.heartbeat WHERE server_id = %s")

def lag_ms(host):
    conn = pymysql.connect(host=host, user="mon", password="***",
                           database="monitor", connect_timeout=2)
    try:
        with conn.cursor() as cur:
            cur.execute(SQL, (10330,))
            row = cur.fetchone()
            return float(row[0]) if row else -1.0
    finally:
        conn.close()

for host in ("10.0.1.21", "10.0.1.22"):
    ms = lag_ms(host)
    flag = "OK" if ms < 3000 else "ALERT"
    print(host, round(ms), "ms", flag)
```

这段脚本适合塞进定时任务，比看板更早发现问题。

## 延迟爆表时的急救手册

凌晨两点延迟 400 秒，先别急着敲命令。

顺序是：**止血、定位、修复**。止血是把读流量切走，定位是找到那个大事务或那把锁，修复才是处理复制本身。

很多事故的真正损失不是延迟本身，而是慌乱中的一条命令。先切读流量，业务就不疼了，你才有时间慢慢查。

### 跳过计数器的陷阱

`sql_slave_skip_counter` 只跳过 relay log 里的下一个事件组，它不修正数据。

用完它，从库和主库就永久不一致了。而这个错误往往在几个月后，以"这两张表对不上"的形式爆发，排查成本高十倍。

它还有两个限制：只能在 SQL 线程停止时设置；GTID 模式下直接失效。

### 注入空事务的替代

GTID 模式下要跳过某个事务，只能用"注入空事务"的方式，把这个 GTID 标记为已执行。

```bash
mysql -h 10.0.1.21 -e "STOP REPLICA;"

mysql -h 10.0.1.21 -e "
  SET GTID_NEXT='3f9a1c2e-7b41-11ee-9c2a-0242ac110002:88213';
  BEGIN; COMMIT;
  SET GTID_NEXT='AUTOMATIC';"

mysql -h 10.0.1.21 -e "START REPLICA; SHOW REPLICA STATUS\G"
```

只在确认"这个事务可以丢"时用。DDL 冲突不能这么干，得先把从库表结构改对。

更稳的兜底是重建从库：`CLONE` 插件或备份恢复，20 分钟换一个确定的一致性。

重建前先确认三件事：备份是不是最新的、从库磁盘够不够放下全量数据、重建期间读流量切到哪里。

顺便留一台 `MASTER_DELAY=3600` 的延迟从库，误删数据时它就是你的时光机。

延迟从库的价值不在日常读，而在于出事那一刻：主库一条 DELETE 少写一个条件，你有整整一小时可以停下来。

演练过的恢复流程才叫流程，没演练过的只叫文档。

## 六个高频踩坑与验收清单

下面六个坑，几乎每个团队都会踩一遍。

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| 只监控 SBM | 网络断了显示 0 | 心跳表 + GTID 差集 |
| 大事务直跑 | 延迟直线拉升 | 按主键分批，批间 sleep |
| worker 拍脑袋 | 加到 64 仍不并行 | 先看组提交宽度 |
| 读写分离无粘主 | 发完刷新看不到 | 会话粘主 + GTID 等待 |
| 半同步降级无告警 | 悄悄变异步 | 监控 `Rpl_semi_sync_master_status` |
| GTID 用 skip counter | 设置无效或数据分叉 | 注入空事务 |

### 上线前检查清单

- 心跳监控已接入，SBM 只作辅助信号；
- `replica_preserve_commit_order=ON` 已确认；
- 超过 500ms 的事务有告警（慢日志 + 事务行数）；
- 读写分离链路有粘主或 GTID 等待兜底；
- 半同步状态纳入监控，降级即告警；
- 有一台延迟从库，且演练过恢复流程。

清单不用长，但要能逐条勾。最怕的是“以为有”，比如监控搭了但没接告警，延迟从库建了但没人知道密码。

延迟治理没有终点。业务在长，数据在长，今天够用的并行度，明年就是瓶颈。

每隔半年把这条链路重测一遍：主库组宽、从库 worker 忙比、最快与最慢从库的差值。差值拉大，通常意味着某台机器的 IO 或网络已经掉队。

真正有效的做法是把这几件事固化下来：心跳指标、大事务扫描、粘主开关、延迟从库。它们不需要多聪明，只需要一直在。

把它当成一个持续观测、持续调参的过程，比背下任何一组"最佳配置"都有用。
