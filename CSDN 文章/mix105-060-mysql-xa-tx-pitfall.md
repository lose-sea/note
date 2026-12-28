# MySQL XA 分布式事务实战：悬挂事务清理与性能损耗评估

> 去年大促前夜，我们刚在订单库与库存库之间启用 MySQL XA，压测还没开跑，测试库先出现了 17 条 `PREPARED` 状态的悬挂事务。
> 热门 SKU 的库存行锁死死挂了 42 分钟，六台业务节点连环锁等待超时，主库 Binlog 同步延迟飙到 180 秒。
> 本文完整复盘那次 XA 翻车现场，讲清悬挂事务的判定与安全清理，算明白性能损耗账，并给出选型边界与上线检查表。

---

## 一、悬挂事务引发的锁等待雪崩

### 1.1 故障现场与监控告警

那是一个灰度环境压测的下午，监控先报 `Lock wait timeout exceeded` 激增，十分钟内应用层统计到 6,300 多次下单失败，库存扣减接口 P99 延迟从 90 毫秒直接冲上 30 秒。

我登录主库执行 `information_schema.innodb_trx` 查询，发现 17 条事务状态一直卡在 `PREPARED`，已经持续了 20 多分钟。其中 5 条都持有同一个秒杀 SKU 的行锁。

更诡异的是，应用进程早已重启两轮，代码里完全找不到活跃请求线程，可数据库侧这些锁依然纹丝不动，仿佛被永久冻结在了内存里。

### 1.2 重连抖动与锁堆积

我们最初猜测是网络闪断导致分支节点失联，于是把两台业务机的日志拉出来逐秒对齐。结果发现凌晨两点半 Kubernetes 滚动发布，旧 Pod 在发送 `XA PREPARE` 之后、收到确认之前被强制终止。

由于旧 Pod 没来得及把全局事务 XID 写入持久化协调日志，新扩容的 Pod 既不知道要提交也不知道要回滚，只好不管。而 MySQL 的 InnoDB 在 `PREPARED` 阶段必须保留所有行锁与写集合，直到协调者下发最终决议。

每条悬挂事务又拖慢了 InnoDB 的 purge 线程，历史版本列表从正常 2 万行膨胀到 120 万行，普通查询的扫描行数不知不觉放大了 4 倍。

事后我们在复盘会上算了一笔细账：为了避免跨三个库的一次异常，团队牺牲了整条核心下单链路的吞吐与尾延迟，上线不到三天就被动引入了比单库故障面更广的数据库级锁阻塞。

### 1.3 根因定位全过程

我们的订单扣减链路横跨订单表、库存表和优惠券表三个 MySQL 实例，开发图省事选用了 XA 两阶段提交，并认为“只要加个重试就行”。

排查确认了三个叠加根因：一是应用侧缺少全局事务状态表，协调者失忆；二是未配置 `xa_detach_on_prepare`，长事务锁持有时间过长；三是热点行更新未做串行化排队，导致微小锁窗口被并发流量直接打穿。

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: XA START xid
    ACTIVE --> PREPARED: XA END xid / XA PREPARE xid
    PREPARED --> COMMITTED: XA COMMIT xid
    PREPARED --> ROLLED_BACK: XA ROLLBACK xid
    PREPARED --> HANGING: 协调者崩溃或断连
    HANGING --> COMMITTED: 核对 Binlog 已提交
    HANGING --> ROLLED_BACK: 确认未写决议后清理
    COMMITTED --> [*]
    ROLLED_BACK --> [*]
```

---

## 二、事务执行路径与内核开销

### 2.1 两阶段提交流程拆解

MySQL XA 依赖数据库内部的 XA 事务管理器与 Binlog，步骤严格分为准备与提交两段。每个分支库都要依次执行 `XA START`、业务 DML、`XA END` 和 `XA PREPARE`。

只有当所有分支都返回 `PREPARED` 后，协调者才下发 `XA COMMIT`；任一分支准备失败，则向所有分支发送 `XA ROLLBACK`。这保证了跨库原子性，但也把事务持锁周期拉长了整整一轮网络往返。

```sql
-- 分支库标准执行序列（gtrid + bqual + formatID 唯一标识 xid）
XA START 'ord20261228_b4e9', 'branch_order', 100;
UPDATE t_order SET status = 'PAID' WHERE order_id = 884210;
XA END 'ord20261228_b4e9', 'branch_order', 100;
XA PREPARE 'ord20261228_b4e9', 'branch_order', 100;

-- 协调者收到全部 PREPARED 后提交
XA COMMIT 'ord20261228_b4e9', 'branch_order', 100;

-- 排查悬挂事务与持锁明细
XA RECOVER;
SELECT trx_id, trx_state, trx_started, trx_rows_locked, trx_query
FROM information_schema.innodb_trx
WHERE trx_state = 'PREPARED';
```

### 2.2 准备阶段落盘与锁持有

很多人误以为 `XA PREPARE` 只是内存标记，实际上 MySQL 必须把分支的 Binlog 强制刷盘（fsync），然后把 XID 记入事务日志，才能安全返回准备成功。

这意味着每个分布式事务至少产生两次持久化磁盘刷盘：一次在 prepare 阶段，一次在 commit 阶段。对普通单库事务而言这是一次 fsync，到了 XA 这里直接翻倍。

更要命的是锁所有权。在 `PREPARED` 到 `COMMIT` 的间隔里，InnoDB 行锁与原连接或 XA 状态强关联，任何一次协调超时都会把所有分支的写锁扣在手里不放。

我在压测里把人为延迟注入到准备与提交之间 50 毫秒，结果同一 SKU 的并发请求排队深度立刻涨到 140 以上，随后的超时回滚又额外消耗了 30% 的磁盘写入带宽，这笔隐性成本在低流量测试环境根本看不出来。

### 2.3 参数约束与版本差异

从 MySQL 8.0 开始，`innodb_support_xa` 变量已被移除，但启用 XA 与 Binlog 协同的几个约束反而更硬：必须开启 `binlog_format=ROW`，否则可能出现无法正确恢复的准备状态。

MySQL 8.0.29 之后新增了 `xa_detach_on_prepare` 参数，允许在 `XA PREPARE` 后断开客户端会话而保留 XA 事务。旧版本一旦断连，事务可能直接回滚或陷入更难排查的半挂起状态。

| 对比维度 | 普通本地事务 | MySQL XA 两阶段事务 | TCC 补偿事务 |
| --- | --- | --- | --- |
| 锁持有周期 | 单库毫秒级写入内 | 横跨两阶段网络与落盘 | 不依赖数据库长锁 |
| 磁盘 fsync 次数 | 1 次 | 至少 2 次（准备+提交） | 各分支本地提交 1 次 |
| 协调者宕机影响 | 无跨库影响 | 全分支悬挂持锁 | 触发异步补偿重试 |
| 性能损耗基线 | 基准 100% | 吞吐下降 35%～55% | 业务侵入高，吞吐 70%～85% |
| 隔离与一致性 | 强一致 | 跨库原子但弱于严格可串行化 | 最终一致，需防脏写与空回滚 |

---

## 三、悬挂事务识别与安全清理

### 3.1 恢复视图字段解读

发现异常后，第一步永远是执行 `XA RECOVER` 或查询 `XA RECOVER CONVERT XID`。返回结果里最关键的列是 `formatID`、`gtrid_length`、`bqual_length` 和十六进制编码的 `data`。

`data` 把全局事务 ID（gtrid）和分支限定符（bqual）拼成一串，需要按字节长度拆分后再转成十六进制。只有还原出原始业务事务号，我们才能去日志系统核对它当时有没有进入最终提交。

绝不允许看到 `PREPARED` 就直接批量 `XA ROLLBACK`。如果协调者其实已经向部分分支发出了 `XA COMMIT`，盲目回滚会造成订单已支付但库存未扣减的严重不一致。

### 3.2 主从切换后的清理判定

我们的安全清理判定分三步走：先查协调者全局事务表，再查各分支 Binlog 是否出现对应 XID 的 `XA COMMIT` 或 `XA ROLLBACK` 记录，最后结合业务流水确认。

若全局表状态为 `COMMITTING`，即使部分分支尚未收到指令，也必须补发 `XA COMMIT`；若状态为 `PREPARING` 且无提交日志痕迹，则统一补发 `XA ROLLBACK`。

```python
import subprocess

def decode_xid(data_hex: str, g_len: int, b_len: int):
    raw = bytes.fromhex(data_hex)
    return (raw[:g_len].decode("utf-8", "replace"),
            raw[g_len:g_len + b_len].decode("utf-8", "replace"))

def build_sql(gtrid: str, bqual: str, fmt: int, decision: str) -> str:
    # decision 必须经全局状态表与 Binlog 双重核验后传入
    assert decision in ("COMMIT", "ROLLBACK")
    q = lambda s: s.replace("'", "''")
    return f"XA {decision} '{q(gtrid)}', '{q(bqual)}', {fmt};"

def in_binlog(binlog_file: str, gtrid: str) -> bool:
    cmd = ["mysqlbinlog", "--base64-output=DECODE-ROWS", binlog_file]
    out = subprocess.run(cmd, capture_output=True, text=True).stdout
    return gtrid in out and ("XA COMMIT" in out or "XA ROLLBACK" in out)
```

### 3.3 自动巡检与告警脚本

人工清理只能救火，防复发必须把巡检做成定时任务。我们每 30 秒采集一次 `PREPARED` 事务数量与最长存活时长，超过 15 秒先标记异常，超过 60 秒立即升级告警并自动执行只读核查。

巡检脚本严禁开启“见到悬挂直接回滚”的激进策略。它只负责把解码后的 XID、持锁表名、等待时长与关联业务单号推送进工单通道，由值班同学核对 Binlog 后再决定提交还是回滚，从机制上杜绝误清理引发的资损。

```bash
# 1. 提取 Binlog 中的 XA 关键事件，核对崩溃窗口是否存在提交记录
mysqlbinlog --base64-output=DECODE-ROWS -v /var/log/mysql/mysql-bin.000418 \
  | grep -E "XA (START|END|PREPARE|COMMIT|ROLLBACK)" | tail -n 30

# 2. 查看当前仍在持锁的 XA 事务明细
mysql -uroot -p -e "
SELECT trx_id, trx_state, trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS age_sec,
       trx_rows_locked, trx_query
FROM information_schema.innodb_trx
ORDER BY trx_started LIMIT 20;"
```

---

## 四、协调者与全局事务表设计

### 4.1 全局事务状态机建模

要从根本上消灭“协调者失忆”，协调者第一步不是发 `XA START`，而是在一个高可用元数据库中插入一条全局事务记录，明确 `gtrid`、参与分支列表和超时截止时间。

状态流转严格遵循 `INIT -> PREPARING -> PREPARED -> COMMITTING -> COMMITTED`，或一路走向 `ROLLING_BACK -> ROLLED_BACK`。任何写入下一状态前都必须先持久化，再对外发起 XA 指令。

```sql
CREATE TABLE xa_global_tx (
    gtrid          VARCHAR(64) PRIMARY KEY,
    biz_type       VARCHAR(32) NOT NULL,
    biz_order_no   VARCHAR(64) NOT NULL,
    state          VARCHAR(16) NOT NULL,
    branches_json  JSON NOT NULL,
    expire_at      DATETIME(3) NOT NULL,
    retry_count    TINYINT NOT NULL DEFAULT 0,
    decision_time  DATETIME(3) DEFAULT NULL,
    created_at     DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at     DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
                   ON UPDATE CURRENT_TIMESTAMP(3),
    UNIQUE KEY uk_order (biz_type, biz_order_no),
    KEY idx_state_expire (state, expire_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 4.2 超时补偿与幂等回放

补偿协程定期扫描 `state IN ('PREPARED', 'COMMITTING', 'ROLLING_BACK')` 且已过期的记录。对每一条记录按分支依次补发相同 XID 的 `XA COMMIT` 或 `XA ROLLBACK`。

因为 MySQL 对已提交或已回滚的 XID 再次下发相同决议会返回 `XAER_NOTA` 错误码，补偿逻辑必须把 `XAER_NOTA` 视为幂等成功，并顺手在 `XA RECOVER` 列表里确认该记录确实不存在。

补偿协程还设计了退避与熔断上限：默认每 5 秒重试一次，连续 3 次连接失败就触发分支库熔断并通知值班，避免协调者抖动期间把数据库连接池全部打满。

在幂等回放之前，协程会再次读取该全局事务的最新状态，防止多个副本同时扫到同一批次过期记录而并发重放。所有补偿动作都带上 `action_id` 写审计表，排查问题时可以精确还原每一次重放发生的时间点与目标分支。

### 4.3 两阶段日志持久化

为了不在元数据库和业务库之间制造新的单点瓶颈，我们把全局状态表部署在独立的三节点高可用 MySQL 或 etcd 上，写入走单行 `UPDATE ... WHERE state=?` 乐观锁，保证状态跃迁只发生一次。

这里有个关键顺序：协调者在向任意分支发出 `XA COMMIT` 之前，必须先完成 `COMMITTING` 状态的持久化确认。宁可多一次元库写入，也绝不能出现“分支已提交但自己忘了”的鬼打墙。

同时，协调表本身必须做到双机房强同步复制，延迟超过 50 毫秒就自动降级拒单，不能允许它在后台飘忽。我们给表加了一条清理任务，成功终态记录保留 7 天归档到冷库，既满足对账追溯，也不会让线上表膨胀到拖慢更新索引。

---

## 五、性能损耗基线与压力测试

### 5.1 单事务额外开销构成

为了给管理层和架构评审拿出硬数据，我们在 8C16G、NVMe SSD、`sync_binlog=1`、`innodb_flush_log_at_trx_commit=1` 的线上同规格环境里做了 A/B 对比。

单次跨两库 XA 事务比两个本地事务串行调用多出三块开销：一次额外的 Binlog 刷盘、两轮跨节点 XA 协议交互，以及更长的行锁持有窗口带来的并发排队。

| 指标维度 | 单库本地更新 | 两分支 XA 提交 | 额外损耗占比 | 根因说明 |
| --- | --- | --- | --- | --- |
| 单事务耗时均值 | 4.2 ms | 11.8 ms | +181% | 多两轮网络 RTT 与 PREPARE 持久化 |
| 单事务耗时 P99 | 19.5 ms | 74.0 ms | +279% | 行锁跨往返等待排队 |
| 全链路 fsync 次数 | 1 次 | 3 次（含协调库） | +200% | 各分支 PREPARE + COMMIT 落盘 |
| 并发 200 TPS | 4,180 | 2,260 | -45.9% | 热点行锁冲突概率显著抬升 |
| 并发 500 TPS | 4,020 | 1,740 | -56.7% | 锁等待链式堆积拖垮连接池 |

### 5.2 不同并发下吞吐对比

我们在并发 50、200、500、800 四档下各压测 5 分钟，数据清晰呈现出一个拐点：低并发时 XA 吞吐只掉三成多，一旦进入热点行竞争区间，吞吐断崖式下滑接近六成。

触发拐点的同样是热门商品库存扣减，同一 SKU 每秒更新 180 次。XA 将原本 2 毫秒的锁持有拉长到 12 毫秒，锁冲突概率直接放大了 6 倍以上。

```python
import uuid
def xa(cur, br, op, xid):
    cur.execute(f"XA {op} '{xid}','{br}',100")
def prep(cur, br, sql, args, xid):
    xa(cur, br, "START", xid); cur.execute(sql, args)
    xa(cur, br, "END", xid); xa(cur, br, "PREPARE", xid)
    return cur.rowcount
def deduct(c1, c2, sku):
    xid = "tx_" + uuid.uuid4().hex[:16]
    k1, k2 = c1.cursor(), c2.cursor()
    try:
        prep(k1, "order", "UPDATE t_order SET n=n+1 WHERE sku=%s", (sku,), xid)
        n = prep(k2, "stock", "UPDATE t_stock SET q=q-1 WHERE sku=%s AND q>0", (sku,), xid)
        if not n: raise RuntimeError("low stock")
        xa(k1, "order", "COMMIT", xid); xa(k2, "stock", "COMMIT", xid)
    except Exception:
        xa(k1, "order", "ROLLBACK", xid); xa(k2, "stock", "ROLLBACK", xid)
        raise
```

压测脚本里我还特意把分支准备时间差拉大到 5 毫秒，并开启 `performance_schema` 语句采样，结果发现超过 60% 的尾延迟并不是磁盘写入慢，而是第二分支在 `UPDATE` 排队等锁期间，把第一分支已经拿到的行锁白白多扣了十几毫秒。

### 5.3 锁冲突放大与尾延迟

除了平均吞吐腰斩，更让我警惕的是 P999 尾延迟。正常两库更新 P999 在 52 毫秒左右，XA 模式下飙升到 1.4 秒，几乎贴近应用层 2 秒的接口超时阈值。

如果代码里还叠加了乐观锁重试，成千上万次失败回滚会持续往 Binlog 灌入无效记录，反过来进一步压垮磁盘 IOPS。这就是为什么中小企业把 XA 硬塞进高并发秒杀链路通常撑不过三周。

我们也试过把两个分支改到同一台物理机来消除网络耗时，结果吞吐只回升了不到 8%，锁等待导致的尾延迟依旧偏高。这说明 XA 的性能瓶颈根子在于两阶段持锁窗口，而不是简单靠把库拼在一起就能根治。

---

## 六、替代方案对比与选型边界

### 6.1 两阶段提交与补偿差异

那次压测之后，我们重新评估了订单、库存、积分跨库场景，不再迷信“一个技术方案通吃全部链路”，而是按并发量和一致性等级做分层选型。

| 方案名称 | 一致性模型 | 业务侵入度 | 高并发吞吐表现 | 运维排障难度 | 推荐适用边界 |
| --- | --- | --- | --- | --- | --- |
| MySQL XA | 强一致两阶段 | 低 | 吞吐损失 40%～55% | 高（盯 PREPARED） | TPS < 300 的内部对账与资金流水 |
| Seata AT | 全局锁自动补偿 | 低 | 吞吐损失 25%～40% | 中 | 中小型业务库，需配全局锁表 |
| TCC 模式 | 最终一致 | 高（需 Try/Confirm/Cancel） | 吞吐可达 75%～90% | 中高（防空回滚） | 核心交易、高频库存扣减 |
| 本地消息表 | 最终一致 | 中 | 吞吐接近本地事务 | 低 | 异步通知、积分发放、日志同步 |

### 6.2 本地消息表适用场景

对于“下单成功后发短信、加积分、写搜索索引”这类允许最终一致的场景，本地消息表配合可靠投递比 XA 简单得多。业务 DML 与消息记录写在同一个本地库事务里，彻底消灭分布式锁。

我们后来把积分与营销券下发全部迁到了本地消息表加消费幂等表，接口吞吐从 1,700 恢复到 6,400，也没再出现过跨库悬挂锁。

### 6.3 编排套件组合思路

如果团队已经在用 Seata 或自研编排框架，可以把高频库存主链路拆成 TCC，把低频且要求强一致的对账结算保留 XA，并在网关侧增加在途 XA 事务并发闸门。

```lua
-- 在途 XA 并发闸门（Redis Lua 信号量，防止 PREPARED 长尾打满行锁）
-- KEYS[1]: 租约键前缀, ARGV[1]: tx_id, ARGV[2]: limit, ARGV[3]: ttl_sec
local prefix = KEYS[1]
local tx_id = ARGV[1]
local limit = tonumber(ARGV[2]) or 120
local ttl = tonumber(ARGV[3]) or 30
local key = prefix .. tx_id
redis.call('SET', key, '1', 'EX', ttl)
local cnt = redis.call('HLEN', prefix .. 'active')
if cnt >= limit then
    redis.call('DEL', key)
    return 0
end
redis.call('HSET', prefix .. 'active', tx_id, ttl)
return 1
```

把并发 XA 在途数硬限制在 120 以内，实测热点库存锁等待超时次数下降了 96%，同时保留了低频对账的一致性底线。

不过需要清醒认识到，在途闸门只能挡住锁冲突的扩大半径，无法凭空消除 XA 本身的两次刷盘开销。如果业务流量持续上涨到单库 600 TPS 以上，即便闸门把请求排队在应用层，整体响应时间仍会超标，此时应当果断切走补偿事务而不是继续堆硬件。

---

## 七、慢查询治理与运维观测

### 7.1 会话超时与死锁规避

启用 XA 后，绝不能依赖数据库默认的 `innodb_lock_wait_timeout` 50 秒。热点表一旦排队超过 5 秒就该尽快失败退避，否则请求全卡在数据库里，应用线程池瞬间耗尽。

我们把 XA 业务会话的 `innodb_lock_wait_timeout` 调为 3 秒，`lock_wait_timeout` 调为 8 秒，并在应用侧开启 `xa_detach_on_prepare`，把准备和提交尽量压缩在同一毫秒窗口内完成。

| 配置项 | 默认/旧值 | 调整后建议值 | 调整目的 |
| --- | --- | --- | --- |
| `innodb_lock_wait_timeout` | 50 秒 | 3 秒（XA 业务会话） | 避免长尾锁等待拖垮连接池 |
| `xa_detach_on_prepare` | OFF | ON | 断开空闲连接不丢失已准备事务 |
| `binlog_format` | MIXED | ROW | 确保 XA 崩溃恢复与复制安全 |
| `sync_binlog` | 1 | 1（不降级） | 严禁为凑性能关刷盘牺牲持久性 |
| XA 在途并发上限 | 无 | 120 | 限制锁冲突半径，留足缓冲 |

### 7.2 复制延迟与备份影响

XA 事务在 Binlog 中会拆成多条按 XID 关联的事件，备库回放时同样会经历准备与提交两步。若主库存在大量悬挂事务，备库回放会被阻塞或产生长持锁，导致主从延迟肉眼可见地拉大。

同时，使用 `mysqldump --single-transaction` 或 `FLUSH TABLES WITH READ LOCK` 做备份时，未决的 `PREPARED` 事务会干扰一致性快照点。备份窗口必须避开定时对账任务，并在脚本开头校验 `XA RECOVER` 为空。

主从切换演练时也踩过一次小坑：MHA 或 MGR 协议对含 XA 事件的 Binlog 回放有严格顺序要求，若半同步超时切走存在未决准备事务的主库，备库可能在回放时卡在等待 XID 决议。因此我们把拓扑巡检加入每日演练，确认切换前没有滞留的 `PREPARED` 记录。

### 7.3 关键指标与巡检节奏

线上观测主要盯四组指标：`PREPARED` 事务数与最大存活年龄、`innodb_row_lock_time_avg`、Binlog 写入延迟、以及补偿任务重试失败次数。

值班日志按分钟汇总一条健康摘要并接入讨论群，只要发现任何分支 `PREPARED` 存活超过 10 秒，系统会自动附带最近 30 秒的事务 XID 列表和当前长事务快照，把过去动辄半小时的定位压缩到三分钟之内。

```yaml
groups:
  - name: mysql-xa-alerts
    rules:
      - alert: MySQLXAPreparedHanging
        expr: mysql_global_status_xa_prepared > 0
        for: 30s
        labels: { severity: critical }
        annotations:
          summary: "发现未决 XA 悬挂事务，请核查协调日志与行锁"
      - alert: MySQLXALockWaitSpike
        expr: rate(mysql_global_status_innodb_row_lock_waits[1m]) > 10
        for: 2m
        labels: { severity: warning }
      - alert: MySQLBinlogLagHigh
        expr: mysql_slave_status_seconds_behind_master > 30
        for: 1m
        labels: { severity: warning }
```

补偿与巡检任务的配置集中管理，所有敏感阈值与开关都版本化，禁止开发临时登录生产机手工改 SQL 不落盘。

```json
{
  "xa_toolkit": {
    "inspect_interval_sec": 30,
    "prepared_warn_sec": 15,
    "prepared_critical_sec": 60,
    "auto_cleanup_enabled": false,
    "max_cleanup_batch": 10,
    "require_binlog_check": true,
    "allowed_decisions": ["COMMIT", "ROLLBACK"],
    "on_unknown_state": "PAGE_ONCALL"
  }
}
```

---

## 八、六个高频坑与上线检查清单

### 8.1 六个高频踩坑复盘

我们最终保留了低频对账链路的 XA，主要靠避开下面六个坑才做到稳定运行，每一条都是用深夜故障换来的教训。

| 坑点编号 | 典型现象 | 根本原因 | 规避与修复动作 |
| --- | --- | --- | --- |
| 坑 1 | 应用重启后大量行锁不释放 | 协调者未落盘 XID，分支卡 `PREPARED` | 先写全局事务表再发 XA，配补偿重放 |
| 坑 2 | 误清悬挂事务造成账实不符 | 未核对 Binlog 直接批量 `ROLLBACK` | 强制双源核验后才生成清理 SQL |
| 坑 3 | 备库复制中断或延迟激增 | `binlog_format` 非 ROW 或未决事务堆积 | 统一 ROW 模式并监控 `PREPARED` 数量 |
| 坑 4 | 高频秒杀接口雪崩超时 | 行锁跨两阶段持有被并发放大 | 热点链路改用 TCC，限制在途 XA 数 |
| 坑 5 | 补偿任务死循环报错 | 对 `XAER_NOTA` 未按幂等成功处理 | 明确错误码映射，二次核验 `XA RECOVER` |
| 坑 6 | 备份期间主库短暂阻塞 | 备份点撞上未提交 XA 与长事务 | 备份前校验零悬挂并错峰排期 |

### 8.2 上线前逐项检查

任何团队打算在核心链路启用 MySQL XA，上线前都必须把下面这张表逐项签核，缺一项就不要把流量切进去。

| 检查项 | 验证方法 | 通过标准 |
| --- | --- | --- |
| 全局事务表可用性 | 模拟协调者发布中断 | 重启后能查到状态并在 10 秒内恢复清理 |
| XID 唯一性与编码 | 压测检查 `XA RECOVER` | 无 XID 碰撞，gtrid 与 bqual 长度未超限 |
| 版本与参数核验 | 查询 `SHOW VARIABLES` | `binlog_format=ROW`、按版本启用 `xa_detach_on_prepare` |
| 清理预案演练 | 造一条测试悬挂事务 | 完成 Binlog 核验、生成 SQL、无副作用清理 |
| 性能压测基线 | 热点 SKU 并发 200/500 | 吞吐衰减与尾延迟在业务可接受区间内 |
| 监控告警闭环 | 注入悬挂事务 | 30 秒内告警到位，看板含锁等待与复制延迟 |
| 降级切换验证 | 关闭 XA 开关切回补偿模式 | 业务无感知回退且补偿任务正常接管 |

MySQL XA 不是银弹，它把分布式一致性的复杂度集中暴露在了数据库锁与日志层。只有真正理解 `PREPARED` 状态背后的锁代价，建立可验证的清理与巡检机制，并把它放回低频、低并发的合适位置上，才能既守住一致性又不把主库拖垮。
