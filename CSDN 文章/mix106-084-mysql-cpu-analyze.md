# MySQL CPU 飙高定位实战：连接、执行与锁三维度

> 凌晨两点告警：16 核的 MySQL 实例 CPU 连续 15 分钟停在 95%，业务只反馈下单接口变慢，慢日志和锁超时日志里都没有明显记录。
> 我先看 `top` 再查 `SHOW PROCESSLIST`，折腾半小时才意识到：CPU 高只是结果，根因可能藏在连接、执行、锁任意一维。
> 后来我把这套排查顺序固化成一张流程图和三张速查表，平均定位时间从 40 分钟压到了 10 分钟以内。

在数据库运维里，CPU 飙高是最常见也最容易误判的故障表象。很多人第一反应是慢 SQL 多了或者要加机器，但我在线上处理过的二十多起案例里，真正由单条慢 SQL 导致的只占一半左右。

剩下的一半里，有连接池配置不当引起的短连接风暴，也有长事务造成的行锁自旋与应用重试风暴。它们的 CPU 曲线长得几乎一样，处置手段却完全相反。

我平时用的工具很朴素：mysql 客户端、performance_schema、sys 库，加上 perf 或 pt-pmp。下面每一步都会给出可以直接复制的命令，以及我看到什么结果时会做什么判断。

这篇笔记记录我现在的排查方法：先从三个维度分型，再按固定顺序取证，最后才谈参数调优。顺序比工具重要，工具只是把判断落地。

## 一、先分清连接、执行与锁三维度

CPU 是时间片消耗的结果，而 MySQL 进程里消耗时间片的线程无非来自三类工作：建立与认证连接、执行 SQL 语句、等待或争抢锁与内部资源。

我习惯把这三类分别叫作连接维度、执行维度和锁维度。另外还有一类内部维度，比如 purge 线程、复制回放线程和 checkpoint 刷脏，通常伴随大事务或从库延迟出现。

分型的关键不是看 CPU 曲线，而是同时看 `Threads_running`、慢查询与锁等待三个信号。三者组合可以快速缩小范围，避免在错误方向上浪费时间。

```mermaid
flowchart TD
    A[CPU 持续高于 80%] --> B{Threads_running 是否大于核数}
    B -- 是 --> C{阻塞语句是否超过三分之一}
    C -- 是 --> D[锁维度：查 data_lock_waits]
    C -- 否 --> E[执行维度：查 statement_analysis]
    B -- 否 --> F{Threads_created 每秒增速是否偏高}
    F -- 高 --> G[连接维度：短连接风暴]
    F -- 低 --> H[内部维度：purge 与复制线程]
    D --> I[采样确认后处置]
    E --> I
    G --> I
    H --> I
```

| 维度 | 核心指标 | 典型阈值 | 常见元凶 |
| --- | --- | --- | --- |
| 连接 | Threads_created 每秒增量 | 超过 200 或活跃连接超过 2 倍核数 | 短连接、连接池泄漏、探活风暴 |
| 执行 | Rows_examined 与 Rows_sent 比值 | 大于 100 或单条扫描超过 10 万行 | 全表扫描、隐式转换、filesort |
| 锁 | data_lock_waits 与阻塞事务数 | 等待事务超过 20 且持续 30 秒 | 长事务、热点行更新、DDL 阻塞 |
| 内部 | history list 与 purge 延迟 | history list 超过 100 万 | 大事务、从库回放、刷脏阻塞 |
| 采样 | us 态与 sy 态占比 | sy 态超过 35% | 互斥量争用、超线程自旋 |

这张表是我贴在工位上的速查卡。它不是严格的判定标准，而是帮我决定先查哪一维的线索，很多指标需要互相印证才有意义。

举个例子，若 `Threads_running` 只有 8，但每秒创建 1500 条连接，CPU 里 sy 态偏高，基本可以锁定连接维度，不必再去翻慢日志。

### 1.1 三分钟完成初筛

我先用一条固定脚本同时抓取两组状态值，对比 5 秒前后的差值，算出关键指标的每秒速率。这比盯着瞬时值可靠得多，因为瞬时值受采集时机影响很大。

```bash
mysql -N -e "SHOW GLOBAL STATUS WHERE Variable_name IN (
'Threads_connected','Threads_running','Threads_created','Questions',
'Innodb_row_lock_waits','Innodb_row_lock_current_waits');" > /tmp/m1.txt
sleep 5
mysql -N -e "SHOW GLOBAL STATUS WHERE Variable_name IN (
'Threads_connected','Threads_running','Threads_created','Questions',
'Innodb_row_lock_waits','Innodb_row_lock_current_waits');" > /tmp/m2.txt
paste /tmp/m1.txt /tmp/m2.txt | awk '{d=$4-$2; printf "%-34s %8s -> %8s  每秒 %.1f\n",$1,$2,$4,d/5}'
```

如果 `Threads_created` 每秒超过 200，基本可以直接归到连接维度。如果 `Questions` 涨得很快而 `Innodb_row_lock_waits` 同步暴涨，优先查锁。

两样都平静但 CPU 依然很高，就进入执行维度看 digest。如果 digest 也没有明显大头，那就直接上采样，别在指标里反复打转。

### 1.2 阈值要跟着核数走

很多团队把阈值写成绝对值，比如 `Threads_running` 超过 10 就告警。这在 4 核机器上合理，在 64 核机器上几乎没有意义，反过来又容易漏报。

我现在统一用核数做倍数：活跃线程超过核数的 2 倍算拥挤，持续 1 分钟以上才告警；阻塞语句占比超过三分之一，直接按锁维度处理。

## 二、连接维度：短连接风暴如何识别

有一年做活动大促，接口 QPS 只涨了 30%，数据库 CPU 却从 30% 冲到了 92%。我第一反应是慢 SQL，查了十分钟什么都没查到，最后才注意到连接数在疯狂抖动。

根因是上游服务新加了一个定时任务，每个实例每轮任务新建 20 条短连接，再加上 Kubernetes 探活和连接池空闲回收配置错误，连接创建速率达到了每秒 1800 次。

MySQL 每建一条连接都要分配线程、做认证和权限校验。8.0 虽然支持线程池和更快的认证缓存，但连接创建的开销依然可观，认证阶段线程还会短暂处于不可复用的状态。

```sql
SELECT COALESCE(conn_user, 'system') AS user_name,
       COALESCE(conn_host, 'local')  AS host_name,
       command,
       COUNT(*) AS conns
FROM performance_schema.threads
GROUP BY conn_user, conn_host, command
ORDER BY conns DESC
LIMIT 15;

SELECT command, state, COUNT(*) AS c
FROM sys.session
WHERE conn_id IS NOT NULL
GROUP BY command, state
ORDER BY c DESC
LIMIT 10;
```

看这份结果时，我主要抓两类信号。第一类是同一个小主机名段出现几百条连接，说明某个应用实例连接池配大了或者泄漏了；第二类是大量 `Sleep` 连接伴随极高的 `Threads_created`，说明连接复用得不好。

还有一种隐蔽的情况：连接池配置了最大空闲时间，池内连接刚进入 `Sleep` 就被回收，下一秒高峰期又重建一批。这种间歇性重建在监控上只表现为锯齿，需要把采样粒度放到 5 秒才能看清。

### 2.1 处理方式与取舍

治标最直接的办法是调大 `thread_cache_size`，让断开的线程留在缓存里复用。但线程缓存只能掩盖建线程的开销，认证和权限检查还是每次都要做，治本还是让客户端用长连接和合理的连接池。

连接池这边我一般要求三个参数对齐：最大连接数不超过数据库剩余连接数，最小空闲连接数覆盖日常并发，最大空闲时间比 `wait_timeout` 小 60 秒以上，避免服务端先断开而客户端还在复用旧连接。

### 2.2 什么时候不是连接问题

如果 `performance_schema.threads` 里绝大多数线程都是 `Sleep`，而 CPU 依然很高，那就不要再纠结连接了。这说明活跃线程很少，消耗 CPU 的一定是少数正在执行或自旋的线程。

反过来，活跃线程数不多但 CPU 高，往往意味着单个线程在疯狂计算，比如一条 SQL 在内存里做排序，或者某个存储过程在循环。这时把范围收窄到最活跃的那几个连接，抓它们的 SQL 即可。

还有一种情况容易误判：中间件把连接数放大，每个后端 Pod 建 50 条连接，20 个 Pod 就是上千条连接。这时要看的是实际活跃线程数，而不是 `Threads_connected` 的总数。

## 三、执行维度：慢 SQL 与全表扫描定位

执行维度是 CPU 飙高最常见的来源。我处理过的案例里，大约六成都能定位到某一条或某一类 SQL，典型特征就是扫描行数远大于返回行数，或者排序和临时表吃掉了大量 CPU。

有一次报表查询每 10 分钟跑一次，单次耗时 0.8 秒，`long_query_time` 设的是 1 秒，所以慢日志里一条都没有。但这条 SQL 并发着跑了 80 次，CPU 就是这么被磨高的。

所以我现在不看慢日志的条数，而是看 digest 维度的总耗时和总扫描行数。执行维度只认两个证据：执行次数乘以单次成本，以及扫描行数与返回行数的比值。

```python
import pymysql
conn = pymysql.connect(host="10.0.8.12", user="dba_ro",
                       password="***", database="performance_schema")
sql = """SELECT DIGEST_TEXT, COUNT_STAR, SUM_ROWS_EXAMINED, SUM_ROWS_SENT,
         ROUND(SUM_TIMER_WAIT/1e12, 2) AS total_s
         FROM events_statements_summary_by_digest
         WHERE SCHEMA_NAME = 'trade'
         ORDER BY SUM_TIMER_WAIT DESC LIMIT 10"""
with conn.cursor() as cur:
    cur.execute(sql)
    for text, cnt, exam, sent, total_s in cur.fetchall():
        ratio = exam / max(sent, 1)
        flag = "FULL_SCAN?" if ratio > 100 else "ok"
        print(f"{total_s:8.1f}s cnt={cnt:>8} exam={exam:>10} sent={sent:>7} ratio={ratio:>6.0f} {flag}")
        print("   ", (text or "")[:110].replace("\n", " "))
```

这段脚本输出的是按总耗时排序的 SQL 指纹，而不是按单次耗时排序。`ratio` 超过 100 的行标上 `FULL_SCAN?`，再结合 `EXPLAIN` 确认索引是否真的生效。

这里有一个细节需要注意：digest 表是固定大小的环形汇总，默认 10000 条，指纹被淘汰后数据会重置。排查突发热点前，我习惯先确认表的 `FIRST_SEEN` 时间是否足够新。

| 症状 | 证据字段 | 常见写法 | 处理方向 |
| --- | --- | --- | --- |
| 全表扫描 | Rows_examined 与 Rows_sent 比值超过 100 | 过滤列没有索引 | 补复合索引或覆盖索引 |
| 隐式转换 | 执行计划 type 为 ALL 且出现 3236 告警 | 字符串列传数字参数 | 统一参数类型 |
| 索引失效 | possible_keys 非空但 key 为空 | 索引列上做函数运算 | 改写成范围条件 |
| 深分页 | 扫描行数接近页码乘页大小 | LIMIT 100000 加小偏移 | 延迟关联或游标分页 |
| 排序昂贵 | Using filesort 且 Sort_rows 很大 | 按非索引列排序 | 让索引覆盖排序字段 |

拿到可疑 SQL 后我会用 `EXPLAIN` 看三件事：访问类型、实际使用的索引键、以及 Extra 列有没有 Using filesort 或 Using temporary。只有扫描行数和返回行数同时对上了，才允许下结论。

### 3.1 隐式转换与函数包裹

这两类问题在业务代码里极其常见，而且执行计划看起来很正常：`possible_keys` 明明有索引，`key` 却是空的。遇到这种情况我会顺手检查两件事：参数类型是否与列定义一致，以及条件里有没有对列套函数。

比如订单表 `order_no` 是 `varchar(32)`，接口传参时被框架转成了数字，或者反过来日期列上用了 `DATE_FORMAT`，索引都会直接失效。改写思路很朴素：让列保持裸奔，把计算放到常量侧。

### 3.2 补充统计信息

有时候索引也在、SQL 也没毛病，但优化器就是选错了索引。这通常是数据分布倾斜或者统计信息过期导致的，我先执行一次 `ANALYZE TABLE`，再看执行计划是否改善，最后才考虑用 `FORCE INDEX` 兜底。

`FORCE INDEX` 只是最后手段，因为它会固化优化器的选择，一旦数据分布变化反而可能变慢。我更愿意先修正统计信息或者把查询拆成两步，让优化器自己选对索引。

## 四、锁维度：行锁等待里的 CPU 假象

锁维度是最容易被误判的一类。很多人以为等锁不消耗 CPU，实际上在并发极高时，等待线程的重试、InnoDB 的自旋等待以及应用侧的重试风暴，都会把 CPU 推上去。

我遇到过 CPU 92%、QPS 几乎没涨的情况，最后发现是一条热点账户更新语句被长事务堵了 40 秒，上游应用不断重试，等待线程瞬间堆到 180 多个，CPU 有一半消耗在自旋和线程切换上。

从内核角度看，InnoDB 在拿不到行锁时会做短暂自旋再让出线程，自旋本身就要消耗用户态 CPU；同时应用层如果配置了固定间隔重试，等待连接数会快速叠加，两个因素一起把 CPU 推高。

所以锁维度的判据不是看单条 SQL 慢不慢，而是看同一时刻是否存在大量等待事务，以及是否存在超过 30 秒未提交的阻塞源事务。

```sql
SELECT r.trx_id AS waiting_trx,
       r.trx_mysql_thread_id AS waiting_conn,
       SUBSTRING(r.trx_query, 1, 50) AS waiting_sql,
       b.trx_id AS blocking_trx,
       b.trx_mysql_thread_id AS blocking_conn,
       SUBSTRING(b.trx_query, 1, 50) AS blocking_sql,
       TIMESTAMPDIFF(SECOND, b.trx_started, NOW()) AS blocking_age_s
FROM information_schema.innodb_trx r
JOIN performance_schema.data_lock_waits w
  ON w.REQUESTING_ENGINE_TRANSACTION_ID = r.trx_id
JOIN information_schema.innodb_trx b
  ON w.BLOCKING_ENGINE_TRANSACTION_ID = b.trx_id
ORDER BY blocking_age_s DESC
LIMIT 10;
```

MySQL 8.0 用 `performance_schema.data_lock_waits`，5.7 则要换成 `sys.innodb_lock_waits`，字段名字略有差异。查询结果里我最关注 `blocking_age_s`，它直接告诉我阻塞源已经持锁多久。

| 现象 | 锁证据 | 是否锁维度主导 | 处置方式 |
| --- | --- | --- | --- |
| 等待事务超过 50 且 CPU 高 | data_lock_waits 有大量记录 | 是 | 找阻塞源，限制长事务 |
| CPU 高但等待事务为 0 | 无锁等待记录 | 否 | 回到执行维度查 digest |
| 更新单行卡住 30 秒 | 阻塞源是未提交事务 | 是 | 结束阻塞源会话并复盘 |
| 频繁报 Deadlock | InnoDB 死锁日志 | 部分 | 统一加锁顺序，拆小事务 |
| 查询卡在元数据锁 | metadata_locks 有等待 | 是 | 避开高峰执行 DDL |

### 4.1 先处理阻塞源

新手很容易在等待列表里挑一个会话 kill 掉，结果等待者立刻重试，阻塞源还在，锁竞争反而更激烈。正确的顺序是先处理阻塞源事务，再观察等待队列是否自然消退。

结束会话前我会确认两件事：阻塞源是不是一个不该跑那么久的长事务，以及它操作的是不是核心交易表。如果是核心表且事务里包含多次写入，宁可先联系业务确认，也不直接杀。

另外，排查时我会顺手看一眼 `metadata_locks`，因为 DDL 引起的元数据锁等待在 `data_lock_waits` 里是看不到的，很容易被漏掉。

## 五、采样与火焰图：找到热点函数

当三个维度的指标都不典型，或者执行维度的 digest 不足以解释 CPU 时，就该上采样了。采样能直接告诉我 CPU 到底花在哪个函数上，比猜测快得多。

我常用的工具是 `perf`，没有安装 `perf` 的机器就用 Percona Toolkit 里的 `pt-pmp`。两者思路一样：按固定频率抓取调用栈，再按栈顶或整条栈聚合占比。

```bash
# 30 秒采样，按函数占比排序
perf record -F 99 -p "$(pidof mysqld)" -g -- sleep 30
perf report --stdio --no-children --percent-limit 2 | head -n 25

# 没有 perf 的机器退而求其次
pt-pmp --pid "$(pidof mysqld)" --iterations 10 2>/dev/null | head -n 20
```

采样时有两个实操限制。第一，`perf_event_paranoid` 需要降到 1 以下，否则普通用户拿不到内核符号；第二，生产机上采样时长控制在 30 秒以内，避免 perf 缓冲区写满带来额外抖动。

拿到火焰图后，我会先看热点落在用户态还是内核态。如果热点集中在 `row_search_mvcc`、`btr_cur_search_to_nth_level` 这类函数，说明还是执行维度的扫描问题；如果集中在 `ut_delay`、`pthread_mutex_lock`，那就要怀疑自旋和互斥量争用。

如果热点栈大量集中在同一层的 memcpy、字符串比较或哈希函数，通常说明结果集过大或者做了不必要的复制，回头检查 SQL 是否查了过多列、文档字段是否过宽，往往能直接找到优化点。

有一次采样显示 38% 的样本停在 `ut_delay`，而当时 `Threads_running` 只有 6。沿着调用栈翻上去发现是一个超大事务在提交时刷脏，和 CPU 飙高同时出现的还有 history list 增长。这就是内部维度的典型案例。

为了不让现场证据随重启消失，我现在每次排查都会在结束前写一份一页式记录，格式固定，方便复盘和交接。

```text
故障记录 2026-12-18 02:10 ~ 02:35  实例 db-trade-03 (16C64G)
现象: CPU 92%，下单 P99 从 180ms 升到 1.9s
分型: 锁维度主导（等待事务 186，阻塞源 41s）
证据: data_lock_waits 命中 212 行；digest 前五无异常
根因: 批量对账任务单事务更新热点账户，应用重试放大了等待
处置: 结束阻塞源会话，任务改为每 500 行提交一次
遗留: 增加长事务告警阈值 30s，补充重试上限
```

这份记录我要求在故障关闭前发到群里，哪怕写得粗糙也比事后回忆强。三个月后再翻，能清楚看到哪条告警规则被调整过、哪个参数改回去过。

## 六、参数调优和告警阈值怎么定

参数调优是最后一步，而不是第一步。没有基线和现场证据就改参数，下次故障时你无法判断是参数生效了，还是流量自己恢复了。

比如缓冲区命中率低，先确认是业务全表扫描还是缓冲池太小；如果是前者，加内存只会把更大的表页刷进来，解决不了根因。这类判断必须结合执行维度的证据。

调参时我优先关注缓冲池命中率、线程缓存、自旋等待和并发线程控制这几个参数，并且一次只改一项，观察至少一个业务周期。

| 参数 | 默认值 | 调整建议 | 适用前提 |
| --- | --- | --- | --- |
| innodb_buffer_pool_size | 128M | 设为物理内存的 60% 到 70% | 实例独占宿主机 |
| thread_cache_size | 自动 | 设为典型并发连接数，上限 64 | 存在连接创建峰值 |
| innodb_spin_wait_delay | 6 | 采样确认自旋争用后再调低 | ut_delay 占比偏高 |
| long_query_time | 10 | 降到 0.5 到 1 秒并配合 digest | 慢日志已开启 |
| innodb_thread_concurrency | 0 | 保持 0，除非 CPU 长期饱和 | 高并发场景需压测验证 |

改参数之后我会记录改动时间、旧值、新值和观察窗口，至少覆盖一个完整业务周期。如果 24 小时内指标没有明显改善，就回滚而不是继续叠加改动。

告警规则我现在用 Prometheus 统一管理，阈值不写死单条曲线，而是把 CPU、连接创建速率和锁等待三个信号放在同一个规则组里，方便值班同事按图索骥。

```yaml
groups:
  - name: mysql-cpu-triage
    rules:
      - alert: MySQLCpuHigh
        expr: rate(process_cpu_seconds_total{job="mysqld"}[5m]) > 0.85
        for: 10m
        labels: {severity: warning}
        annotations:
          summary: "mysqld CPU 持续高于 85%"
          runbook: "先分型：连接、执行、锁，再决定动作"
      - alert: MySQLConnStorm
        expr: rate(mysql_global_status_threads_created[1m]) > 200
        for: 3m
        labels: {severity: critical}
      - alert: MySQLRowLockWait
        expr: mysql_global_status_innodb_row_lock_current_waits > 20
        for: 2m
        labels: {severity: warning}
```

告警文案里我会写清楚下一步动作，而不是只报一个指标名。值班的人看到 `MySQLCpuHigh` 时，应该知道先跑哪条命令、看哪张表，而不是第一时间打电话给我。

告警阈值也不是越小越好。连接创建速率设到每秒 50 就会天天误报，因为业务早晚高峰本来就有波动；设到 200 再配合持续 3 分钟，才能过滤掉毛刺，只保留真正的风暴。

## 七、六个高频坑的现场复盘

下面六个坑都是我自己踩过的，或者在同行的复盘会上反复听到的。它们共同的特点是：看起来很有道理，实际上会把排查带偏。

| 编号 | 常见坑 | 现场表现 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 只看 top 不分型 | 把锁等待当成慢 SQL 去优化 | 先跑三维度初筛再动手 |
| 2 | 慢日志阈值设 2 秒 | 高并发中等耗时 SQL 全部漏掉 | 用 digest 按总耗时排序 |
| 3 | 直接 kill 等待者 | 阻塞源还在，重试风暴更猛 | 先结束阻塞源会话 |
| 4 | 上来就改参数 | 调完无法归因，问题可能复发 | 先采样留证再单变量调整 |
| 5 | 忽视短连接 | CPU 高但慢 SQL 查不到 | 看连接创建速率与线程缓存 |
| 6 | 业务高峰跑 DDL | 元数据锁阻塞整张表 | 用在线变更工具或低峰执行 |

这些坑里最隐蔽的是第 2 条。慢日志的阈值是按单次耗时过滤的，天然看不到那些单次很快、总量很大的查询，而 CPU 恰恰被这些查询一点一点吃光。

复盘时我还会追问一个额外问题：这次告警为什么是用户投诉之后才发现的，而不是监控先发现的。多数时候答案都是阈值不合理，或者缺少对应维度的指标。

复盘结束后我会把结论落到三处：监控规则、运维手册和代码评审清单。只写在事故报告里的经验，下次换个人值班大概率还会重演。

## 八、上线前的检查清单与阈值

每次数据库变更或者大版本发布前，我都会过一遍这张清单。它不复杂，但能挡住八成以上的低级问题。

| 检查项 | 期望值 | 验证方式 |
| --- | --- | --- |
| 慢查询指纹采集 | digest 表按总耗时可见 | 查 events_statements_summary_by_digest |
| 锁等待告警 | 当前等待数超过 20 持续 2 分钟 | 查 innodb_row_lock_current_waits |
| 连接创建速率 | 每秒低于 200 且趋于平稳 | 两次采样求 Threads_created 差值 |
| 缓冲池命中率 | 高于 99% | innodb_buffer_pool_reads 与 read_requests 比值 |
| 长事务监控 | 超过 30 秒的事务有告警 | 查 information_schema.innodb_trx |
| 采样权限 | perf 可用或 pt-pmp 已安装 | 预演一次 30 秒采样 |
| CPU 告警规则 | 85% 持续 10 分钟触发 | 在规则组中核对表达式 |
| 应急限流预案 | 可一键降级非核心查询 | 在预发环境演练 |

检查清单我会尽量做到可自动验证，比如把 digest 查询和锁等待查询包成健康检查接口，发布前由流水线调用，而不是靠人肉逐条敲命令。

最后再补一个现场快照脚本，放在运维手册里，任何值班同事都能一键抓齐证据。它比临时敲命令可靠，也能避免忙中出错。

```bash
#!/usr/bin/env bash
set -euo pipefail
OUT="/tmp/mysql-snap-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$OUT"
mysql -e "SHOW GLOBAL STATUS" > "$OUT/status.txt"
mysql -e "SHOW FULL PROCESSLIST" > "$OUT/processlist.txt"
mysql -e "SELECT * FROM performance_schema.data_lock_waits LIMIT 100" > "$OUT/locks.txt"
mysql -e "SELECT DIGEST_TEXT, COUNT_STAR, SUM_TIMER_WAIT FROM performance_schema.events_statements_summary_by_digest ORDER BY SUM_TIMER_WAIT DESC LIMIT 20" > "$OUT/digest.txt"
perf record -F 99 -p "$(pidof mysqld)" -g -- sleep 20 -o "$OUT/perf.data" || true
tar czf "$OUT.tar.gz" -C /tmp "$(basename "$OUT")"
echo "已采集: $OUT.tar.gz"
```

CPU 飙高从来不是单一问题，它是连接、执行、锁三类问题在监控上的共同投影。我的经验是：先分型、再取证、最后才动参数。按这个顺序走，大多数故障在十分钟内就能锁定方向，而不是在 `top` 和慢日志之间来回打转。
