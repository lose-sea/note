# MySQL ProxySQL 路由实战：连接复用、查询缓存与熔断规则

> 大促前把订单库切到 ProxySQL 后，主库瞬间连接数从 1,800 压到 220，但第二周就因一条无索引慢 SQL 在从库扫了 400 万行，复制延迟冲到 42 秒差点引发全站 502。
>
> 这篇复盘我不讲抽象概念，只把生产环境里连接池复用、读写分流、查询缓存与三级熔断的踩坑过程、真实参数和落地脚本完整摊开，方便你直接对照上线。

## 一、为什么放弃直连改用代理层

去年双十一预演前，我们的订单微服务大约 60 个 Pod 全部直连 MySQL 一主两从。平时连接数稳定在 400 左右，看似风平浪静。

但压测一开跑就出事了：扩容脚本一口气拉起 40 个实例，每个实例的连接池初始化 45 条连接，短连接鉴权瞬间把主库 CPU 顶到 98%，业务端接连报 `Too many connections`。

那次事故之后我意识到，问题不在某个参数没调好，而是应用直连数据库缺少统一的流量治理层。所有故障摘除、读写切流、限流降级都要改应用配置再重启，时间窗口根本来不及。

### 1.1 直连模式的隐性代价

直连架构的第一个隐性成本是连接资源成倍放大。60 个服务实例各自维持独立连接池，即便单条查询只耗时 2ms，空闲连接依然长期占着 MySQL 线程槽位，总连接数轻易突破 3,000。

第二个代价是故障感知滞后。某台从库网卡抖动时，应用只有等读取超时才会报错重试，重试流量砸向主库，很容易把小故障放大成雪崩。

第三个代价是缺少统一灰度抓手。想验证某条新 SQL 能不能走缓存、能不能回主库，只能改业务代码或切配置中心，回滚成本极高。

### 1.2 四类方案横向对比

为了选型，我把当时团队考虑过的四类方案放在同一张表里，按压测和灰度成本逐项打分。

| 方案 | 协议解析能力 | 连接复用 | 规则热加载 | 运维复杂度 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 应用直连 + SDK | 强（业务可控） | 部分 | 慢（需发版） | 低 | 小规模单库服务 |
| HAProxy TCP 转发 | 无 | 无 | 较弱 | 中 | 纯四层负载均衡 |
| MySQL Router | 弱（路由级） | 无 | 中 | 中 | InnoDB Cluster 官方链路 |
| ProxySQL 七层代理 | 强（SQL 解析） | 强（multiplexing） | 快（Admin 热改） | 中高 | 读写分离、缓存、熔断治理 |

HAProxy 胜在稳定但看不见 SQL，只能按端口分流；MySQL Router 虽然能识别读写，却不支持连接多路复用和查询结果缓存；ProxySQL 则把协议解析、连接复用、缓存和规则熔断都揉进了同一层。

### 1.3 我最终确定的边界

我最终给 ProxySQL 定的边界很克制：它只做流量转发、读写分流、短时结果缓存和故障熔断，不做跨库分片，也不替代业务层的分布式事务。

所有主从切换仍由 DBA 的 MHA 流程完成，ProxySQL 通过 `read_only` 探测自动跟随角色变化。这样职责清晰，出问题时也能快速定位是路由层还是存储层。

## 二、ProxySQL 流量路径与核心表

很多人第一次配 ProxySQL 容易把前端端口和管理端口搞混：业务流量走 6030/6031，而所有配置变更必须走 6032 的 Admin 接口。

真正把流量去向讲清楚，比背表结构有用得多。下图是我线上实际部署的流量路径，包含主从分流、缓存命中和池饱和熔断三条分支。

### 2.1 请求流转的四层结构

```mermaid
flowchart TD
    C["业务服务连接池"] --> P["ProxySQL 前端 6030"]
    P --> Q["SQL 解析与规则引擎"]
    Q -->|"写 / FOR UPDATE / Hint"| H0["Hostgroup 0 主库"]
    Q -->|"命中缓存"| CA["本地 Query Cache"]
    CA -->|"直接返回结果集"| C
    Q -->|"普通只读且延迟达标"| H1["Hostgroup 1 从库池"]
    Q -->|"池饱和或延迟超限"| CB["熔断判定器"]
    CB -->|"降级只读回主"| H0
    CB -->|"摘除异常节点"| H2["Hostgroup 2 隔离池"]
    HC["Health Checker"] -->|"Ping / Lag 探测"| H0
    HC -->|"Ping / Lag 探测"| H1
    HC -->|"连续失败移入"| H2
```

请求进入前端后先经过规则引擎，按 `rule_id` 从小到大匹配，命中即执行对应 `destination_hostgroup`。

匹配前若规则启用了 `cache_ttl` 且缓存未过期，ProxySQL 会直接吐出内存结果集，连后端连接都不用借，这是大促读多写少场景最省资源的一环。

### 2.2 内存表与持久化区别

ProxySQL 的配置管理分三套作用域：内存表（`mysql_*`）、运行时层（`runtime_mysql_*`）和磁盘文件（`proxysql.db`）。

新手最常犯的错是直接 `UPDATE mysql_query_rules` 后就以为配置生效了。其实新连接或已连接会话仍读运行时表，必须执行 `LOAD MYSQL QUERY RULES TO RUNTIME`。

如果只 `LOAD` 不 `SAVE ... TO DISK`，ProxySQL 进程重启后所有热改配置都会蒸发，回到上一次持久化的旧规则，线上直接乱路由。

### 2.3 核心启动配置示例

线上基础变量统一放在配置文件里，避免每次扩容靠手敲命令。下面是我现网 4C8G 节点使用的精简配置：

```ini
[mysql_variables]
threads = 8
interfaces = 0.0.0.0:6030;0.0.0.0:6031
default_hostgroup = 1
max_connections = 4000
max_transaction_time = 15000
query_cache_size = 128M
query_cache_stores_empty_result = false
ping_interval_server_msec = 3000
ping_timeout_server = 800

[admin_variables]
admin_credentials = "admin:Pr0xyPass!2026"
admin_interfaces = 127.0.0.1:6032
stats_mysql_processlist = true
```

`threads` 我最初按核数配了 4，压测到 18k QPS 时 CPU 单核打满且延迟毛刺明显，调到 8 后 P99 从 21ms 回落到 7ms。

`max_transaction_time` 设为 15 秒是为了拦住失控的大事务，超过阈值直接断掉对应后端连接，防止一条慢事务把整个连接池拖死。

## 三、后端连接池复用与并发调优

代理层最大的价值是连接多路复用：前端 60 个业务实例的几千条客户端连接，落到后端 MySQL 往往只需要几百条长连接。

但要吃满复用收益，必须同时算清用户侧上限、后端服务器上限和真实并发度，三者任意一项短板都会让连接频繁断开重连。

### 3.1 多路复用如何工作

当客户端连接处于 `autocommit=1` 且没有显式事务时，ProxySQL 只在执行 SQL 的毫秒级时间内向后端借一条连接，执行完立刻归还池中。

一旦客户端开启显式事务，`transaction_persistent=1` 会把这个会话与后端连接绑定，直到 `COMMIT` 或 `ROLLBACK` 才释放，保证事务内语句绝不漂移到不同服务器。

正是这个机制救了我们：普通查询复用率能从 2.1 倍拉升到 18.6 倍，但长事务若没被限制，就会独占连接从而拖垮池子。

### 3.2 后端分片连接上限计算

早期我把 `mysql_servers.max_connections` 统一设成 1000，结果遇到一次异常流量风暴，从库瞬间被打满到 720 条，导致主库的写连接反而在池里抢不到槽位。

后来我按公式反推：单机从库安全连接上限 = `max_connections(2000) × 0.6 - 应用直连保留(300)`，大约 800 条，再按单从库承载 60% 读流量分摊给两台从库，单台设 800。

主库必须严格收紧，只留 240 条给 ProxySQL 写路由，防住代理层把主库直接压垮。下面是对应的后端配置：

```sql
INSERT INTO mysql_replication_hostgroups
  (writer_hostgroup, reader_hostgroup, check_type, comment)
VALUES (0, 1, 'read_only', '主库写组与从库读组');

INSERT INTO mysql_servers
  (hostgroup_id, hostname, port, weight, max_connections,
   max_replication_lag, max_latency_ms, compression, status)
VALUES
  (0, '10.20.3.11', 3306, 900, 240, 15, 80, 1, 'ONLINE'),
  (1, '10.20.3.12', 3306, 1000, 800, 15, 80, 1, 'ONLINE'),
  (1, '10.20.3.13', 3306, 1000, 800, 15, 80, 1, 'ONLINE');

LOAD MYSQL SERVERS TO RUNTIME;
SAVE MYSQL SERVERS TO DISK;
```

这里主库 `weight` 故意给 900 而非 0，是为了在极端情况下所有从库都被摘除时，仍允许降级策略把只读流量平滑兜到主库。

启用 `compression=1` 后，跨机房写流量带宽下降了 31%，代价是单查询多出约 1.4ms 解压缩开销，对于内网千兆链路仍是划算的。

### 3.3 参数取值与压测结论

连接用户配置同样要联动，下面是我线上订单业务账号的最终配置，并把只读审计账号设为 `fast_forward=1` 跳过复杂规则解析：

```sql
INSERT INTO mysql_users
  (username, password, active, default_hostgroup,
   max_connections, transaction_persistent,
   fast_forward, backend, use_ssl)
VALUES
  ('app_order', 'Ord#Read2026!', 1, 1, 500, 1, 0, 1, 0),
  ('app_audit', 'Aud#Ro2026!',   1, 1, 120, 1, 1, 1, 0);

LOAD MYSQL USERS TO RUNTIME;
SAVE MYSQL USERS TO DISK;

SELECT username, default_hostgroup, max_connections,
       transaction_persistent, fast_forward
FROM mysql_active_users;
```

下面这张表记录了核心参数从默认值调到线上值的原因，每次扩容新环境我都会照此逐项核对：

| 参数项 | 官方默认 | 我线上取值 | 调整原因 |
| --- | --- | --- | --- |
| `mysql-threads` | 4 | 8 | 4C8G 节点在 18k QPS 下避免单核毛刺 |
| `mysql-max_connections` | 2048 | 4000 | 支撑 60 Pod 高峰短连接建立 |
| `mysql-servers.max_connections`（主） | 1000 | 240 | 硬性保护主库，防代理压垮 |
| `mysql-users.max_connections` | 10000 | 500 | 单业务账号连接配额隔离 |
| `mysql-max_transaction_time` | 0 | 15000 | 自动掐断超过 15 秒的失控事务 |
| `mysql-query_cache_size` | 0 | 128M | 开启缓存但限制上限，防内存膨胀 |

压测结论显示，在 20k QPS、读写比 8:2 的混合负载下，后端主库连接峰值稳定在 186 条，从库峰值 642 条，代理节点 CPU 维持在 54% 左右，留有足够安全余量。

## 四、读写分离与查询路由的分流

读写分离最怕两类事故：一是把带了行锁或强一致要求的查询误判到从库，二是写语句里因为拼写或注释绕过了写规则直接打到从库报只读错。

我的原则是白名单放行只读、黑名单强制回主，绝不靠模糊正则猜业务语义。所有规则都带清晰注释，方便故障时按 `rule_id` 定位。

### 4.1 路由优先级设计

规则顺序我固定为四步：先拦 `FOR UPDATE` 与显式主库 Hint，再拦写操作，接着匹配允许缓存的字典类只读，最后默认将普通 `SELECT` 送往从库，其他未识别语句兜底回主。

这种顺序能保证强一致读永远优先于读分流，哪怕后续有人加了缓存规则，也不会覆盖已锁定的行读请求。

下面是我现网落盘的路由规则脚本：

```sql
DELETE FROM mysql_query_rules WHERE rule_id BETWEEN 10 AND 50;

INSERT INTO mysql_query_rules
  (rule_id, active, match_digest, match_pattern, destination_hostgroup,
   apply, cache_ttl, timeout, multiplex, comment)
VALUES
  (10, 1, '^SELECT.*FOR UPDATE', NULL, 0, 1, 0, 5000, 0, '强一致行锁回主'),
  (15, 1, NULL, '^/\\*route:master\\*/', 0, 1, 0, 5000, 0, '强制主库提示'),
  (20, 1, '^INSERT|^UPDATE|^DELETE', NULL, 0, 1, 0, 15000, 1, '写请求走主'),
  (30, 1, '^SELECT.*FROM t_dict_', NULL, 1, 1, 60, 2000, 1, '字典缓存60秒'),
  (40, 1, '^SELECT', NULL, 1, 1, 0, 5000, 1, '普通只读分流从库'),
  (50, 1, NULL, NULL, 0, 0, 0, 15000, 0, '兜底回主库');

LOAD MYSQL QUERY RULES TO RUNTIME;
SAVE MYSQL QUERY RULES TO DISK;
```

注意规则 10 中 `multiplex=0`，因为任何带 `FOR UPDATE` 的语句都必须独占后端会话，不能随意复用。

### 4.2 强一致读的兜底方案

上线第二周遇到一个经典 bug：用户支付成功后前端立刻查订单详情，当时从库延迟 260ms，查询落到了老数据，页面显示“订单不存在”，客诉瞬间涌进来。

我们没有靠盲目缩短从库延迟阈值硬扛，而是在业务层约定：支付回调后的首个查询统一在 SQL 前加注释 `/*route:master*/`。

配合规则 15 的 `match_pattern`，这类查询精准回主，其余 98% 的列表浏览继续走从库。上线后同类客诉从日均 14 单降为零。

### 4.3 规则加载与验证命令

每次改完规则，我都会用只读账号在 ProxySQL 管理端口查一遍命中的 digest 和路由结果，确认没有错配。日常排查常用下面这段命令：

```bash
#!/usr/bin/env bash
set -euo pipefail
ADMIN="mysql -h127.0.0.1 -P6032 -uadmin -pPr0xyPass!2026 --protocol=tcp"

# 查看各后端连接池实时使用率
$ADMIN -e "
SELECT hostgroup_id, srv_host, status,
       ConnUsed, ConnFree, MaxConn,
       ROUND(ConnUsed/NullIf(MaxConn,0)*100, 1) AS used_pct
FROM stats_mysql_connection_pool ORDER BY hostgroup_id;"

# 抽查 Top 5 耗时 SQL 模板
$ADMIN -e "
SELECT digest_text, count_star, sum_time/1000 AS total_ms,
       max_time/1000 AS max_ms
FROM stats_mysql_query_digest ORDER BY sum_time DESC LIMIT 5;"
```

我一般会连续观察三天规则命中分布，确认写回主占比约 4.1%，普通只读命中从库 93.4%，其余 2.5% 为管理或建连探活流量。

## 五、查询缓存开启条件与失效机制

ProxySQL 的查询缓存按 SQL digest 归一化匹配，参数替换后的同一模板共享缓存，对配置类、字典类高频读效果极好。

但它绝不是打开就能省事的功能。我们上线第一周就吃了大亏：把 `SELECT` 默认设了 30 秒缓存，结果带 `NOW()` 的实时统计一直返回旧值，运营一度以为监控系统坏掉了。

### 5.1 缓存命中的前置条件

一条查询能进缓存，必须同时满足：规则显式设置 `cache_ttl > 0`、查询本身不包含非确定性函数（如 `NOW()`、`RAND()`、`UUID()`）、且结果集未触发容量淘汰。

另外 `query_cache_stores_empty_result` 我明确设为 `false`。空结果集缓存会掩盖刚写入的数据，缓存空结果 60 秒带来的雪崩式脏读远比省几次查询严重。

### 5.2 分业务设置缓存周期

我把缓存策略按数据新鲜度分了三档：极少变更的类目与字典表缓存 60 秒，秒杀详情页缓存 5 秒，订单、库存、余额等高实时表彻底关闭缓存。

提醒一句，缓存规则必须按 SQL 的 digest 精准列出，不要笼统写 `^SELECT` 带 `cache_ttl`，否则报表的全表扫描结果也会被硬塞进内存。

### 5.3 一次 OOM 事故的教训

大促前测试时，报表服务并发拉取 12 张宽表，单结果集平均 8MB，短时间内把 `query_cache_size` 从初始的 512M 顶爆，ProxySQL 进程常驻内存涨到 6.4GB，最终触发节点 OOMKill。

复盘结论很直接：缓存只给可预期的小结果集，默认上限压到 128M，同时结合 `stats_mysql_query_digest` 监控缓存命中率与内存占用。

下面这段 Python 巡检脚本每 15 秒跑一次，发现后端池使用率超过 85% 就立刻告警，避免缓存与连接问题在下一次故障里叠加：

```python
import subprocess

SQL = """
SELECT hostgroup_id, srv_host, ConnUsed, MaxConn
FROM stats_mysql_connection_pool
WHERE status='ONLINE';
"""

def check_pool(threshold=0.85):
    out = subprocess.check_output([
        "mysql", "-h127.0.0.1", "-P6032", "-uadmin",
        "-pPr0xyPass!2026", "--batch", "--skip-column-names", "-e", SQL
    ], text=True)
    hot = []
    for row in out.strip().splitlines():
        hg, host, used, maxc = row.split("\t")
        used, maxc = int(used), int(maxc)
        ratio = used / maxc if maxc else 1.0
        if ratio >= threshold:
            hot.append((hg, host, used, maxc))
    return hot

if __name__ == "__main__":
    for item in check_pool():
        print("POOL_HOT", item)
```

## 六、健康检查与熔断隔离规则实践

代理层不带熔断，就像给高速公路加收费站却不装限速牌，一旦后端有节点变慢，所有连接都会排队卡死。

我在生产环境用三层熔断兜底：复制延迟熔断、实例故障摘除、连接池饱和降级。三者的判定周期和动作各不相同，必须分层配置。

### 6.1 三级熔断的触发阈值

第一层是复制延迟熔断，`max_replication_lag` 设为 15 秒，Health Checker 每 3 秒上报一次 `Seconds_Behind_Master`，超限即自动把该从库标为 `SHUNNED`。

第二层是实例健康熔断，`max_latency_ms=80`，连续 3 次 Ping 超时或建连失败，节点进入离线状态，避免继续往坏节点派发新事务。

第三层是连接池饱和保护，池利用率持续 30 秒超过 90% 时，通过告警联动规则把新增只读评分流降级回主库，同时冻结慢规则入口。

### 6.2 软摘除与硬摘除的选择

ProxySQL 的离线状态分 `OFFLINE_SOFT` 和 `OFFLINE_HARD`。前者在活跃事务执行完后才切断，后者立即踢断连接。

平时网络抖动和复制延迟我都用 `OFFLINE_SOFT`，保证事务完整性；只有遇到磁盘满、服务器卡死这种彻底不可用的节点，才手动或脚本切 `OFFLINE_HARD`。

我们曾有一次误把主库设为硬摘除，结果正在提交的 37 笔支付事务直接回滚。后来我把硬摘除操作全部收口到应急工单脚本，并加了二次确认。

### 6.3 半开探测与自动回流

节点被摘除后最怕“恢复即回流”：刚恢复的从库还没追平延迟或缓存冰凉，瞬间接回全部流量再次被打挂。

我的做法是先由巡检任务每 10 秒发 `SELECT 1` 探活，连续 5 次耗时低于 20ms、且复制延迟低于 3 秒后，才把状态从 `SHUNNED` 切回 `ONLINE`。

下面这套告警规则同步部署在 Prometheus 上，确保代理层任何熔断动作 30 秒内都能在值班群看到：

```yaml
groups:
  - name: proxysql_routing_alerts
    rules:
      - alert: ProxySQLPoolSaturated
        expr: proxysql_connection_pool_used / proxysql_connection_pool_max > 0.9
        for: 30s
        labels: { severity: critical }
        annotations:
          summary: "ProxySQL 后端连接池濒临耗尽"
      - alert: ProxySQLReplicaLagHigh
        expr: proxysql_replication_lag_seconds > 15
        for: 15s
        labels: { severity: warning }
        annotations:
          summary: "从库复制延迟超阈值，需评估只读降级"
      - alert: ProxySQLCacheHitLow
        expr: rate(proxysql_query_cache_hits[5m]) / rate(proxysql_query_total[5m]) < 0.4
        for: 5m
        labels: { severity: warning }
```

## 七、故障复盘：一次主库雪崩的救火

这套配置跑了两个月都很稳，真正让我记忆深刻的是 11 月 18 日下午那次雪崩。问题不在架构本身，而在历史迁移时漏掉了一个参数。

### 7.1 事故时间线与扩散路径

14:32，运营后台新增了一个导出任务，对历史订单表执行了无索引条件查询，从库顺序扫描 400 万行，IO 瞬间打满。

14:35，复制延迟冲到 42 秒，但当时 `mysql_replication_hostgroups.max_replication_lag` 仍沿用旧值 0，意味着延迟熔断根本没启用，读流量继续打在卡死的从库上。

14:38，从库连接池被慢查询占满，客户端请求开始排队超时；部分框架重试机制把大量查询反复送回主库，主库 QPS 从 5,200 飙到 18,420，接口大面积 502。

事故最严重时的监控快照如下，`SHUNNED` 状态竟然因为参数未生效而没有出现：

```json
{
  "captured_at": "2026-11-18T14:36:12+08:00",
  "hostgroup_0_master": {
    "host": "10.20.3.11:3306",
    "status": "ONLINE",
    "conn_used": 240,
    "conn_max": 240,
    "qps": 18420,
    "aborted_clients": 17
  },
  "hostgroup_1_replica": {
    "host": "10.20.3.12:3306",
    "status": "SHUNNED",
    "replication_lag_sec": 42,
    "pool_used_ratio": 0.98,
    "top_slow_digest_ms": 28600
  },
  "query_cache": {
    "size_mb": 128,
    "hit_ratio": 0.12,
    "entries": 9340
  }
}
```

### 7.2 止血过程中的关键动作

第一步，我登录 6032 管理口查 `stats_mysql_processlist`，立刻锁定有 19 条同 digest 慢查询并发执行，最大单条耗时 28.6 秒。

第二步，临时把该 digest 的规则 `timeout` 调到 3000ms 并直接屏蔽，同时把主库现成的连接上限从 240 临时放宽到 360 承接回退流量。

第三步，分批把异常查询对应规则导向从库标记 `OFFLINE_SOFT`，等长事务清完后重新拉回；从 14:40 开始止血，14:48 主库 QPS 回落到 5,600，MTTR 控制在 16 分钟。

### 7.3 复盘后固化的三条护栏

第一条是配置漂移巡检：用脚本每晚比对 `mysql_replication_hostgroups` 与 `mysql_servers` 中的 `max_replication_lag`，必须全部大于等于 15。

第二条是规则级超时兜底：所有 `SELECT` 规则统一设置 `timeout=5000`，大报表走独立只读账号并强制限流，避免拖垮在线业务池。

第三条是自动死锁清理与缓存降级开关：一旦检测到 `pool` 利用率连续 15 秒高于 90%，自动把非核心表的缓存 TTL 下调 50%，腾出内存与连接余量。

## 八、监控采集、灰度上线与终态清单

代理层改造最忌“一口气全量切”，我们前后花了 9 天才把订单主链路完全迁到 ProxySQL，靠的就是固定节奏的灰度放量和明确指标红线。

### 8.1 灰度切流与放量节奏

第一天只旁路 5% 只读流量，确认无跨库报错、慢查询无突增；第三天扩到 20%，第五天扩到 50%，第七天全量只读。

写请求我单独放到了第八天，先切 10% 内部测试单再全量；每一步都保留 15 分钟以上观察窗，并准备好秒级切回直连的 DNS 回滚开关。

### 8.2 必须盯住的指标

上线阶段我死盯六个数字：连接池使用率不超过 75%、后端复用率不低于 10 倍、`Aborted_clients` 每分钟少于 5 次、P99 延迟低于 15ms、复制延迟始终低于 10 秒、代理内存不超过容器限额的 50%。

任何一项持续 3 分钟越线，触发暂停放量或自动回切，绝不带病扩大流量。

### 8.3 六个高频坑避坑清单

结合这次迁移和后来几次小故障，我整理了六个最容易踩却死伤最重的坑：

| 高频坑 | 典型现象 | 我的避坑动作 |
| --- | --- | --- |
| 改表不 `LOAD TO RUNTIME` | 规则看似改了但流量无变化 | 每次改完立即核对 `runtime_mysql_*` |
| 不 `SAVE TO DISK` | 进程重启后配置回退旧版本 | 变更脚本强制串联 `LOAD` 与 `SAVE` |
| 缓存开了 `NOW()` 查询 | 页面数据长期不刷新引发客诉 | 规则只对静态字典表开启短 TTL |
| 未设 `max_replication_lag` | 延迟熔断失效，慢库仍接流量 | 每晚脚本巡检非零延迟阈值 |
| 长事务占满复用池 | 主库连接数突然顶到上限 | 开 `transaction_persistent` 并限 15s 超时 |
| 硬摘除误踢活跃事务 | 支付或扣库存事务莫名回滚 | 常规故障只用 `OFFLINE_SOFT`，硬摘走工单 |

### 8.4 上线前检查清单核验

正式对外开放流量前，我会按下面这份清单逐项打钩，任何一项没确认都不允许切写流量：

- [ ] `proxysql.cnf`、内存表、运行时表三处配置完全一致且已落盘 `proxysql.db`
- [ ] 主从组 `max_replication_lag` 已设为 15 秒以上，Health Checker 探测周期 3 秒
- [ ] 强一致读语句已覆盖 `FOR UPDATE` 与 `/*route:master*/` 规则并压测验证命中
- [ ] `query_cache_size` 不超过 256M，且所有嵌套非确定性函数查询未开启缓存
- [ ] 连接池使用率、复制延迟、缓存命中率三类 Prometheus 告警已接入值班群
- [ ] 应急切回直连的配置与预案演练完成，回滚耗时控制在 60 秒以内

做到这一套，ProxySQL 就不再只是“多一层中间件”，而是真正能帮 MySQL 扛住大促、也能在故障时替你踩住刹车的流量防线。
