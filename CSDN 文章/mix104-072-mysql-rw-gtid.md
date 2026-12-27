# MySQL 读写分离一致性实战：强制走主、GTID 位点等待与取舍

> 大促当晚 20:14，支付回调明明已经返回成功，用户跳回订单详情页却赫然写着「待支付」。短短 18 分钟里，重复催付告警响了 1,800 次，客服工单飙出 340 张。查下来主库一点没挂，只是从库复制延迟突然从 12ms 抖到了 1,450ms。做 MySQL 读写分离不难，难的是延迟不可避免时，怎么用强制走主、GTID 位点等待和熔断降级把一致性与吞吐量同时守住。

## 一、付款成功却显示待支付的事故复盘

### 1.1 延迟抖动的真实触发链

那套订单结算库跑在 MySQL 8.0.32 上，一主两从，主库负责所有写流量和核心对账，两个从库分担订单详情、列表分页和报表查询。平时主从延迟稳定在 10～20ms，前端页面跳转本身都要耗掉一两百毫秒，业务同学早就习惯了「读从库基本看不出延迟」。

问题出在当晚并发叠加：大促峰值写入冲到 **4,200 TPS**，恰逢后台一个运营任务执行了未分批的大事务 `UPDATE`（单事务改动 18 万行订单标签）。再加上其中一台从库沿用了老配置，`replica_parallel_workers` 还停在单线程状态，SQL 回放线程直接被堵死，延迟瞬间飙到 **1,450ms**。

### 1.2 一刀切全走主的二次打击

事故发生后，值班同学第一时间拉起了应急预案，把订单服务所有读流量强制切回了主库。状态不一致确实 30 秒内归零了，但紧接着主库 CPU 从 **32% 直线冲到 84%**，连接池排队开始上涨，慢查询报警接踵而至。

这场事故给我们上了一课：把所有读请求永远丢给从库，是忽视一致性的偷懒；遇到一次延迟就把全部读请求永久切回主库，是用主库可用性硬扛。真正成熟的读写分离架构，必须把「哪些读必须强一致、怎么判断从库追平、追不平怎么降级」做成可控策略。

### 1.3 重构后要守住的四条底线

复盘会后，我们为读写分离一致性改造定下了四个硬指标：

- **写后必读一致率**：支付、改地址、建单后 2 秒内的自身读请求，一致性目标 ≥ **99.98%**。
- **主库 CPU 水位**：高峰期主库 CPU 控制在 **50% 以下**，绝不因为一致性改造把主库打垮。
- **读链路 p99 延迟**：核心详情页 p99 ≤ **40ms**，不允许因为等待复制位点把接口拖成几秒超时。
- **故障隔离能力**：从库延迟超过阈值时自动摘除或短路，禁止连接池被等待线程全部占满。

## 二、主从复制延迟与三类读写不一致

### 2.1 异步复制与半同步的边界

哪怕你开启了 MySQL 半同步复制（`AFTER_SYNC`），它保证的也仅仅是 **binlog 已经落盘到至少一台从库的 relay log**，并不代表从库已经把这段事务回放到 InnoDB 表里可供查询。

所以，**半同步解决的是「主库宕机不丢数据」，而读写分离面对的是「从库回放跟不上读请求」**。只要存在网络传输、大事务排队或 IO 抖动，主库提交成功到从库查询可见之间就一定存在时间窗口。

### 2.2 线上最常见的三类不一致

在业务排查中，不要笼统地说「主从延迟了」，最好先区分属于哪一类一致性违背，因为不同问题对应的解法成本完全不同。

| 不一致类型 | 典型业务现场 | 复现窗口 | 业务破坏力 | 推荐治理方案 |
| --- | --- | --- | --- | --- |
| 写后读不到（Read-Your-Writes） | 刚提交订单或付完款，跳详情显示旧状态 | 50～2000ms | 高，直接引发重复操作与客诉 | 强制走主或 GTID 位点等待 |
| 单调读倒退（Monotonic Reads） | 刷新一次看到已发货，再刷新变回待发货 | 两次读打到不同从库 | 中高，用户以为系统数据错乱 | 会话粘滞同从库或记录读位点 |
| 跨会话因果错位 | 客服改完金额通知用户刷新，用户仍看到旧价 | 100～3000ms | 中，取决于业务强实时要求 | 关键状态直读主或传递 GTID |

### 2.3 位点等待与路由决策全景

在引入 GTID（全局事务标识符）之前，判断「某次写操作是否已经在从库回放完成」非常麻烦，得自己盯 `binlog` 文件名和 `Position` 偏移量，主从切换后位点还会全废。

开启 GTID 后，每笔已提交事务在集群里都有全局唯一的 `server_uuid:transaction_id`。我们把写请求提交后的位点记下来，后续读请求就可以精准路由：不需要强一致的走普通从库，需要强一致的按策略在「强制走主」与「GTID 等待」之间切换。

```mermaid
flowchart TD
    Req[读请求到达路由层] --> Check{是否命中强制走主?}
    Check -->|"是 / 强一致接口"| Master[直连主库读取]
    Check -->|"否"| HasGtid{上下文有无目标 GTID?}
    HasGtid -->|"无"| Slave[负载均衡读从库]
    HasGtid -->|"有"| LagCheck{从库延迟 < 熔断阈值?}
    LagCheck -->|"否 / 延迟过大"| Master
    LagCheck -->|"是"| Wait["执行 WAIT_FOR_EXECUTED_GTID_SET"]
    Wait --> WaitRes{"150ms 内返回 0?"}
    WaitRes -->|"是 / 已追平"| SlaveRead[在当前从库执行查询]
    WaitRes -->|"否 / 超时"| Master
```

## 三、强制走主路由策略与适用边界

### 3.1 四类适合强制走主的读

最简单、零心智负担、绝对不会读到旧数据的方案就是**强制走主**。但它唯一且致命的缺点是消耗主库稀缺算力，因此必须精打细算，只给真正值得的读请求开绿灯。

结合电商和 SaaS 经验，我们把强制走主严格限定在四类场景：

- **资金与库存校验**：扣减余额、锁库存、退款查重等并发写前读，一旦读脏就是资损。
- **分布式锁与状态机流转**：决定订单能不能从「待支付」推进到「已关闭」的那一次状态查询。
- **写事务内部读**：在 `BEGIN ... COMMIT` 事务块里的任何 `SELECT`，天然必须绑定主库连接。
- **极短写后窗口读**：用户刚完成写操作，在接下来 2 秒内的自身详情页刷新请求。

### 3.2 显式 Hint 与代理层协同

在工程实现上，我们反对靠正则匹配 SQL 表名来猜走主还是走从，也反对在代码里随处硬编码两个不同的 `db_master` / `db_slave` 变量。更稳妥的方式是用 **SQL 注释 Hint（例如 `/*FORCE_MASTER*/`）或作用域上下文管理器**，同时配合 ProxySQL / ShardingSphere 等代理层识别路由。

```sql
-- 1. 强制走主读取订单最新状态（代理层按注释匹配直路由至主库 HG=10）
SELECT /*FORCE_MASTER*/ order_id, status, paid_amount, updated_at
FROM t_order
WHERE order_id = 9001847201;

-- 2. ProxySQL 添加高优先级路由规则：命中 Hint 直接走写组 10
INSERT INTO mysql_query_rules (rule_id, active, match_pattern, destination_hostgroup, apply)
VALUES (10, 1, '^SELECT\s+/\*FORCE_MASTER\*/', 10, 1);

-- 3. 立即加载规则到运行时并持久化到磁盘
LOAD MYSQL QUERY RULES TO RUNTIME;
SAVE MYSQL QUERY RULES TO DISK;
```

上面用 ProxySQL 规则匹配 Hint 时有个小细节：务必在客户端连接池确认没有开启「自动剥离 SQL 注释」（某些 ORM 日志美化插件或老驱动会删注释），否则规则匹配失败，SQL 会悄悄溜回从库，让你误以为已经走了主库。

### 3.3 控制写后读主的时间窗口

对于「写后读自己」场景，一个非常好用的轻量化技巧是 **写后时间窗口标记**：当用户在主库写完一条订单记录，在 Redis 里写入 `rw:master:{user_id}` 并设置 `TTL=2s`（根据平时 P99 延迟的 2～3 倍设定）。

2 秒内这个用户的读请求命中标记，就直接走主库；超过 2 秒后键自动过期，读流量立刻回到从库。这种方案连 GTID 都不用解析，实现成本极低，但缺点也比较明显：**当大促延迟拉长到 5 秒以上时，2 秒窗口就兜不住了**，而且热门账号高频读写时会把该账号的读请求全部压到主库上。

## 四、GTID位点等待原理与实现细节

### 4.1 关键参数与并行复制摸底

如果想做到「从库确实追平了就读从库，绝不多压主库一分流量」，MySQL 原生提供的 `WAIT_FOR_EXECUTED_GTID_SET(gtid_set, timeout)` 就是核心武器。不过在用它之前，必须先检查主从的 GTID 模式与并行回放参数是否健康。

```sql
-- 检查主从 GTID 开启状态与当前已执行位点集合
SHOW VARIABLES WHERE Variable_name IN (
  'gtid_mode', 'enforce_gtid_consistency',
  'replica_parallel_workers', 'replica_parallel_type',
  'binlog_transaction_dependency_tracking'
);

-- 查看本节点已执行的 GTID（主库取最后提交值，从库比对差异）
SELECT @@GLOBAL.gtid_executed AS executed_gtid;

-- 验证某目标位点是否已经包含在当前从库已执行集合中（1=已追平，0=未追平）
SELECT GTID_SUBSET('3E11FA47-71CA-11E1-9E33-C80AA9429562:1024', @@GLOBAL.gtid_executed) AS caught_up;

-- 带超时等待从库追平目标位点（返回 0=成功追平，1=超时，NULL=异常）
SELECT WAIT_FOR_EXECUTED_GTID_SET('3E11FA47-71CA-11E1-9E33-C80AA9429562:1024', 0.15) AS wait_rc;
```

特别要留心 `binlog_transaction_dependency_tracking`。在 MySQL 8.0 里，把它从默认的 `COMMIT_ORDER` 评估升级为 `WRITESET` 并配合 `replica_parallel_workers=8`，通常能把非热点行并发写场景下的回放吞吐提升 3～5 倍。顺便检查一下主从同步配置里的几个核心开关：

```bash
# 通过 mysql CLI 快速巡检从库实时延迟与复制线程状态（MySQL 8.0.22+ 推荐 SHOW REPLICA STATUS）
mysql -h 10.0.12.22 -u monitor -p"$DB_PASS" -e "
  SHOW REPLICA STATUS\G
" | grep -E "Replica_IO_Running|Replica_SQL_Running|Seconds_Behind_Source|Executed_Gtid_Set|Retrieved_Gtid_Set"
```

在我们那次故障复盘中，把单线程回放改成 8 线程 `WRITESET` 后，同等 4,200 TPS 峰值下从库日常延迟直接压回到了 **6～15ms**，这才是 GTID 等待能顺畅工作的前提——**永远不要指望靠等待函数拯救一台本来就长期滞后的从库**。

### 4.2 记录位点与精确等待实现

在业务链路里使用 `WAIT_FOR_EXECUTED_GTID_SET`，可以分为两步：写完主库后拿到本次提交的 GTID（MySQL 8.0 开启 `session_track_gtids = OWN_GTID` 后可随 OK 包返回，或查一次 `@@GLOBAL.gtid_executed` / 主库位点），以较短 TTL 存进 Redis 或随 HTTP 响应头透传给客户端。

```python
import time
from typing import Optional
import redis

class GtidContextStore:
    def __init__(self, rds: redis.Redis, ttl_sec: int = 10) -> None:
        self.rds = rds
        self.ttl_sec = ttl_sec

    def key(self, user_id: int, scope: str = "order") -> str:
        return f"gtid:{scope}:{user_id}"

    def save_gtid(self, user_id: int, gtid: str, scope: str = "order") -> None:
        if gtid:
            self.rds.set(self.key(user_id, scope), gtid, ex=self.ttl_sec)

    def get_gtid(self, user_id: int, scope: str = "order") -> Optional[str]:
        val = self.rds.get(self.key(user_id, scope))
        return val.decode("utf-8") if isinstance(val, bytes) else val
```

第二步，读请求进入路由层时，先判断当前是否需要强一致且存在 `target_gtid`。如果是，就在选中的从库连接上执行带短超时（例如 `0.15` 秒）的 `WAIT_FOR_EXECUTED_GTID_SET`。一旦返回 `1`（超时）或抛出异常，**立刻记录降级日志并切换主库读取**，绝对不能直接把错误抛给用户。

```python
def read_with_gtid_wait(master_pool, slave_pool, target_gtid: str, sql: str, params: tuple, timeout_sec: float = 0.15):
    t0 = time.monotonic()
    with slave_pool.connect() as s_conn:
        rc = s_conn.execute_scalar("SELECT WAIT_FOR_EXECUTED_GTID_SET(%s, %s)", (target_gtid, timeout_sec))
        wait_ms = round((time.monotonic() - t0) * 1000, 2)
        if rc == 0:
            rows = s_conn.fetchall(sql, params)
            return rows, {"route": "slave_gtid_ok", "wait_ms": wait_ms, "fallback": None}
    # 超时或异常：立刻兜底走主库，保障强一致且不阻塞用户
    with master_pool.connect() as m_conn:
        rows = m_conn.fetchall(sql, params)
        return rows, {"route": "master_fallback", "wait_ms": wait_ms, "fallback": "wait_timeout"}
```

这里有两个非常容易忽略的坑：**第一，不要用 `WAIT_FOR_EXECUTED_GTID_SET` 等待全局 `gtid_executed` 大集合**。如果并发高，主库每秒都在推进新事务，你在写完之后再去查 `@@GLOBAL.gtid_executed`，拿到的可能混入了无关业务的后续事务，无形中放大等待时间；开启 `session_track_gtids = OWN_GTID` 拿当前会话真正写入的那一个 GTID（比如 `uuid:1024`）才是最精准的。

第二，**注意事务空洞（Gap）**。在多线程并行回放时，只要前面的某条 GTID 还在回放，哪怕后面单条已经执行了，整体位点判断也要等正确执行，千万不要自己用字符串拆分最大整数序号去比大小！

## 五、中间件层与业务层的路由协作

### 5.1 路由规则配置化管理

一致性等级不能硬编码在几十个 DAO 文件里，否则每次大促要临时保主库都得重新发版。我们把路由策略抽成一份集中式 YAML，通过配置中心热更新到各服务的 SQL 路由中间件。

```yaml
rw_routing:
  default_target: slave
  force_master_window_ms: 2000
  gtid_wait:
    enabled: true
    timeout_ms: 150
    max_slave_lag_ms: 500
    scope_rules:
      - name: order_detail
        strategy: gtid_wait
        fallback: master
      - name: payment_status
        strategy: force_master
      - name: order_list_search
        strategy: slave_only
  circuit_breaker:
    error_rate_threshold: 0.20
    open_duration_sec: 30
    half_open_probes: 5
```

这张配置把业务按**一致性分级**清楚地拆成三档：资金支付状态只走主库；订单详情优先从库 GTID 等待、超时回主；列表翻页和历史统计容忍几百毫秒延迟，纯走从库。大促前如果需要给主库减压，只需要把部分非核心接口切到 `slave_only` 并下发配置即可。

### 5.2 不同业务的一致性分级表

下面这张映射表是我们在多次压测与复盘后沉淀下来的默认值，新业务接入时直接对号入座，省去反复扯皮。

| 业务接口类型 | 允许延迟上限 | 默认路由策略 | 降级兜底策略 | 流量占比参考 |
| --- | --- | --- | --- | --- |
| 余额扣减/退款查重 | 0ms（强一致） | `force_master` | 主库失败快速报错，禁读从 | 4%～6% |
| 支付结果回调核对 | 0ms（强一致） | `force_master` | 结合支付渠道主动查单 | 3%～5% |
| 刚写完的订单详情页 | ≤ 200ms 追平 | `gtid_wait`（150ms） | 等待超时回主库 | 15%～20% |
| 个人中心/收货地址列表 | 写后 2s 内一致 | 写后时间窗口走主 | 窗口外读从库 | 10%～12% |
| 订单历史分页搜索 | 可容忍 1～3s | `slave_only` | 从库全挂时限流切主 | 35%～45% |
| 运营统计与离线报表 | 可容忍 30s+ | 专用分析从库 | 严禁回落主库 | 15%～20% |

### 5.3 观测埋点与关键日志字段

上线读写分离改造最怕「黑盒运行」：你以为 90% 流量都在从库稳稳吃掉，其实因为超时设置不合理，一半请求都悄悄回落到了主库。因此每次路由决策都必须打印或上报统一的结构化指标。

```json
{
  "ts": "2026-12-20T20:15:32.118Z",
  "trace_id": "9f3c8e2b4a104d7c",
  "scope": "order_detail",
  "target_gtid": "3e11fa47-71ca-11e1-9e33-c80aa9429562:884210",
  "route_target": "master_fallback",
  "slave_node": "mysql-ro-02",
  "gtid_lag_ms": 620,
  "wait_ms": 150.4,
  "fallback_reason": "circuit_open_lag"
}
```

重点在 Grafana 盯住四条曲线：`slave_gtid_ok` 成功率、`wait_ms` 的 p95/p99、`master_fallback` 占比以及各从库的实时 `gtid_lag_ms`。只要 `master_fallback` 占比突然越过 10%，就意味着要么从库回放卡住了，要么上游有人提交了大事务。

## 六、延迟感知降级与熔断保护设计

### 6.1 等待超时的线程池雪崩风险

我们第一次上线 `WAIT_FOR_EXECUTED_GTID_SET` 时其实踩过一个很疼的坑：当时某位同学随手把超时参数填成了 `timeout=5`（5 秒），觉得「多等一会儿总能等平」。

结果测试环境模拟注入 3 秒从库延迟后，短短 8 秒内从库连接池 `200/200` 个连接**全部卡死在 `WAIT_FOR_EXECUTED_GTID_SET` 上**！更可怕的是，连原本根本不需要强一致的普通商品列表请求也拿不到连接，整台从库相当于被我们自己「等」挂了。

教训非常深刻：**从库等待时间必须严格短于接口超时，且绝对不能占满连接池**。在我们的生产标准里，等待超时上限设为 `150ms`（0.15s），并且单独给强一致等待分配了受限连接配额（不超过从库池容量的 30%）。

### 6.2 延迟感知熔断与降级路径

光有 150ms 超时还不够——如果从库已经明确延迟了 1,000ms，那接下来每一条请求上去盲等 150ms 都是白白浪费 RT 和连接。正确的做法是后台每 1～2 秒采样一次各从库延迟，一旦超过 **500ms** 就直接打开该从库的 GTID 等待熔断开关。

```text
[正常态] lag < 200ms     --> 直接走 GTID 等待（timeout=150ms），99%+ 命中从库
[告警态] 200ms <= lag <= 500ms --> 缩短等待至 80ms，发 Slack/钉钉延迟预警
[熔断态] lag > 500ms     --> 跳过等待，关键读直连主库；非关键读限流保主库
[恢复态] 连续 5 个采样周期 lag < 200ms --> 半开试探 5% 流量，稳定后全量恢复
[应急兜底] 主库 CPU > 75% --> 立即暂停非核心读回主，优先保全支付与写链路
```

请注意最后一步「主库反向保护」：一致性很重要，但**主库存活比短暂读到旧状态更重要**。如果从库彻底停摆，同时主库 CPU 已经逼近 75%，绝不能无限制把所有 `fallback` 全倒进主库，必须在网关层把非核心读降级为返回短暂缓存或友好提示，保住交易写入的命脉。

## 七、压测对比与一致性方案选型矩阵

### 7.1 四种主流方案横向对比

在实际架构评审中，团队经常纠结到底选强制走主、写后窗口、GTID 等待还是干脆上分布式强一致数据库。下面这张表把这几种方案的工程成本与适用边界拉到一起对比。

| 方案名称 | 一致性保证 | 主库压力增幅 | 读链路额外耗时 | 改造与运维成本 | 最佳适用场景 |
| --- | --- | --- | --- | --- | --- |
| 全量强制走主 | 强一致（100%） | 极高（+150%～300%） | 0ms | 极低 | 极小流量核心后台 |
| 写后时间窗口走主 | 高（正常延迟下） | 中（热点账号高） | 0ms | 低（Redis + TTL） | 写低读高 C 端常规业务 |
| `GTID` 位点等待 | 强一致（追平/回主） | 低～中（延迟期略升） | 通常 5～25ms | 中（需位点追踪） | 延迟敏感且兼顾吞吐核心库 |
| 半同步 + 读主 | 强一致且高可用 | 极高 | 写多 1～3ms RTT | 中高 | 金融账务与资损零容忍表 |
| `MGR`/分布式强一致 | 集群级强一致 | 分散/有共识开销 | 写延迟升高 | 高（架构升级） | 跨机房多活与大盘交易 |

### 7.2 压测模拟延迟的真实数据

为了选定最合理的超时阈值，我们在预发环境（1 主 2 从，8C16G，NVMe SSD）用 `tc netem` 注入受控延迟并跑了一轮对比压测，模拟 2,500 读 QPS + 800 写 TPS 的混合负载。

```bash
# 使用 sysbench 准备混合读写负载（测试前确认目标为预发隔离实例）
sysbench oltp_read_write \
  --db-driver=mysql --mysql-host=10.0.12.20 --mysql-port=3306 \
  --mysql-user=bench --mysql-password="$DB_PASS" \
  --mysql-db=sbtest --tables=8 --table-size=100000 \
  --threads=64 --time=120 --report-interval=10 run

# 另起终端监控从库复制延迟与等待连接堆积数量
watch -n 1 "mysql -h 10.0.12.22 -u monitor -p\"$DB_PASS\" -N -e \
  \"SHOW PROCESSLIST;\" | grep -c WAIT_FOR_EXECUTED_GTID_SET"
```

在人为制造 **300ms** 轻度延迟波动和偶发 **1,200ms** 毛刺的压测窗口里，不同 `WAIT_FOR_EXECUTED_GTID_SET` 超时参数跑出来的结果差异非常直观：

| 配置方案 | 强一致读命中率 | 从库等待命中率 | 主库 CPU 均值 | 读接口 p99 | 连接池峰值占用 |
| --- | --- | --- | --- | --- | --- |
| 纯读从库（无保护） | 78.4% | - | 26% | 14ms | 28 / 200 |
| 全量强制走主 | 100% | 0% | 81% | 34ms | 164 / 200 |
| `GTID` 等待 `50ms` | 99.98% | 61.2% | 49% | 23ms | 45 / 200 |
| `GTID` 等待 `150ms` + 熔断 | 99.98% | 87.6% | 46% | 28ms | 62 / 200 |
| `GTID` 等待 `5000ms`（反例） | 99.99% | 94.1% | 38% | 1,420ms | 200 / 200（打满） |

数据说得很清楚：**`150ms` 超时 + 延迟熔断** 在主库 CPU、读链路 p99 和连接池安全水位之间取得了最佳平衡。强一致命中率与全量走主几乎持平，而主库 CPU 直接省下了 35 个百分点。

## 八、六个高频坑与上线前检查清单

### 8.1 读写分离最容易踩的六个高频坑

把我们线上与压测踩过的坑整理成表，团队做 code review 时可以直接对照排查。

| 编号 | 高频踩坑现象 | 根本原因 | 可执行修复方案 |
| --- | --- | --- | --- |
| 1 | 以为开了半同步就没有读延迟 | `AFTER_SYNC` 只保 relay log 落盘，不保回放 | 强一致读仍须走主或 `GTID` 等待 |
| 2 | `WAIT` 超时设太大拖垮从库 | 大量线程阻塞等待，占满连接池连累普通读 | 超时压到 80～150ms，独立限制等待配额 |
| 3 | 等待全局位点放大等待耗时 | 读了 `@@GLOBAL.gtid_executed` 混入无关事务 | 开启 `session_track_gtids=OWN_GTID` 精确追踪 |
| 4 | `FORCE_MASTER` 注释被剥离 | ORM、驱动或插件清理了 SQL 首部注释 | 预发抓包验证 ProxySQL 命中计数 |
| 5 | 从库全挂时主库被回落打穿 | 无限制 `fallback` 把全部流量倾倒至主库 | 增加主库 CPU 反压保护与非核心读降级 |
| 6 | 并行复制关闭导致延迟难恢复 | 单线程回放被一个大事务卡死 | 开启 `WRITESET` 并行复制，拆分大事务 |

### 8.2 一致性改造上线前检查清单

准备把读写分离和 GTID 等待推上生产前，务必逐项走完下面这张核对表。

| 序号 | 检查项 | 验收标准 | 检查方式 |
| --- | --- | --- | --- |
| 1 | 主从 GTID 与并行参数 | `gtid_mode=ON`，`WRITESET` + 多线程回放 | 执行 `SHOW VARIABLES` 核对 |
| 2 | 强一致接口分级清单 | 资金、支付回调、写事务内读 100% 标为走主 | 评审 YAML 路由规则 |
| 3 | Hint 透传验证 | 走主请求在 ProxySQL 或主库日志中可观测 | 预发模拟请求查路由计数 |
| 4 | 等待超时与池隔离 | `timeout <= 150ms`，等待池与普通读隔离 | 核查代码默认值与连接池配置 |
| 5 | 延迟熔断开关 | 延迟 > 500ms 自动跳过等待并告警 | 注入延迟演练验证 |
| 6 | 回落主库反压保护 | 主库 CPU > 75% 停止非核心读回落 | 压测演练降级预案 |
| 7 | 结构化指标大盘 | 可实时查看 `fallback` 占比、`wait_ms`、`lag` | Grafana 面板联调验收 |
| 8 | 大事务治理机制 | 批量任务强制分批（如每批 1,000 行）并限速 | DBA 规范评审与慢日志巡检 |

做完这一轮改造后，再遇到大促高峰的突发流量波动，支付回调后的订单详情再也没出现过「已付变待付」的客诉。记住一个核心判断：**读写分离不是在「永远走主」和「闭眼走从」之间二选一，而是让每一条读请求都知道自己有多怕旧数据，并给从库留足不被等垮的退路。**
