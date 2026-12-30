# Redis Sentinel 故障转移原理解析：主观下线、客观下线与领头选举

> Redis 主从复制架构解决了数据冗余与读写分离问题，但主节点一旦发生进程崩溃或网络失联，人工切换将带来较长的停机窗口。Redis Sentinel（哨兵）作为独立协调集群，通过持续探活、共识裁决与类 Raft 领头选举，实现主节点故障的自动检测与无人工干预转移。

## 一、高可用架构与哨兵集群的核心职责

### 1.1 主从复制的单点故障局限

在标准 Redis 主从模式下，写请求由主节点（Master）承接，并通过异步复制链路向从节点（Replica）同步增量流。该结构可分担读流量并提供副本备份，但在主节点故障时存在单点局限。

当主节点因硬件损坏、进程 OOM 或网络隔离失联时，从节点无法自动晋升。若无外部协调组件，业务写入将持续失败，直至运维人员手动切主并刷新全量客户端配置。

此外，单节点外部监控脚本极易因自身网络抖动触发误判，造成非必要切换甚至双主脑裂。因此，高可用协调层本身必须具备多节点共识能力。

### 1.2 哨兵集群的拓扑发现机制

Redis Sentinel 本质上是运行在特殊模式下的 Redis 服务进程，不存储业务键值，专门负责监控、通知、自动故障转移与配置提供四项职能。生产环境通常以奇数个节点（至少 3 个）跨物理机或可用区部署。

配置阶段无需在哨兵文件内枚举同伴地址，仅需指定主节点名称、地址与法定人数阈值。哨兵会利用 Redis 发布订阅机制完成自动拓扑发现。

```text
# sentinel.conf 核心监控配置示例
port 26379
daemonize yes
dir /var/lib/redis/sentinel

sentinel monitor mymaster 10.0.1.10 6379 2
sentinel auth-pass mymaster StrongPassExample
sentinel down-after-milliseconds mymaster 30000
sentinel parallel-syncs mymaster 1
sentinel failover-timeout mymaster 180000
```

配置生效后，哨兵向主节点及已知从节点建立两条连接：命令连接用于发送查询与心跳，订阅连接用于监听 `__sentinel__:hello` 频道。

每个哨兵周期性向该频道广播自身 IP、端口、`runid`、配置纪元及所监控主节点信息。其他哨兵收到广播并识别出新 `runid` 后，会在本地注册该同伴并主动建立命令连接，形成全互联探测网。

### 1.3 三类定时任务的协同分工

哨兵进程内部事件循环按固定周期驱动三类定时任务，在执行频率与通信目标上形成互补，共同维持集群状态视图的实时性。

| 任务类型 | 默认周期 | 通信目标节点 | 核心传输指令 | 主要系统职责 |
| :--- | :--- | :--- | :--- | :--- |
| 信息采集任务 | 每 10 秒 | 主节点与全部从节点 | `INFO` 命令 | 获取最新复制拓扑，发现新从节点与角色变更 |
| 频道广播任务 | 每 2 秒 | 主节点与全部从节点 | `PUBLISH __sentinel__:hello` | 同步哨兵自身信息与配置纪元，完成互连发现 |
| 心跳探活任务 | 每 1 秒 | 主、从及其他哨兵 | `PING` 命令 | 检测节点连通性与响应延迟，支撑主观下线判定 |

三层周期任务将 1 秒粒度探活与 10 秒粒度拓扑刷新解耦，既能快速捕捉失联信号，又能控制 `INFO` 解析对主节点线程的性能影响。

## 二、主观下线判定机制与心跳超时模型

### 2.1 周期性探活与有效响应条件

主观下线（Subjectively Down，简称 `SDOWN`）指单个哨兵基于自身视角对目标实例做出的不可用判断，完全依赖每秒一次的 `PING` 心跳任务，不参考其他哨兵意见。

按照 Sentinel 协议约定，目标节点在超时窗口内返回 `+PONG`、`-LOADING` 或 `-MASTERDOWN` 之一，均视为有效响应。将后两者纳入有效响应，是因为实例加载 RDB 或处于下线标记期间进程本身仍可控。

若收到除此之外的异常错误，或超时窗口内未收到任何回复，则该次心跳计为无效响应。

### 2.2 主观下线状态标记与边界参数

判定主观下线的核心参数为 `down-after-milliseconds`，默认 30000 毫秒。哨兵为每个监控对象记录最近一次有效回复时间戳 `last_valid_reply_ms`。

周期性检查时，若当前时间与 `last_valid_reply_ms` 的差值大于或等于 `down-after-milliseconds`，哨兵即在本地将实例标记为 `SRI_S_DOWN`。该阈值同时作用于同一监控组下的主节点、从节点及同伴哨兵。

```python
VALID_REPLIES = {"+PONG", "-LOADING", "-MASTERDOWN"}

def check_sdown(
    last_reply_ms: int,
    now_ms: int,
    down_after_ms: int,
    reply: str | None,
) -> tuple[bool, int]:
    """根据心跳回复更新时间戳并判定 SDOWN（用于原理演示）。"""
    if reply in VALID_REPLIES:
        return False, now_ms
    is_sdown = (now_ms - last_reply_ms) >= down_after_ms
    return is_sdown, last_reply_ms
```

单节点视角容易受局部网络丢包或主线程瞬时阻塞影响，因此 `SDOWN` 状态仅表示本地观测异常，不足以独立触发全集群切主。

### 2.3 倾斜模式触发原因与保护逻辑

分布式环境中，哨兵宿主机可能出现 CPU 抢占或系统时钟跳变，导致时间事件调度失准，从而把自身卡顿误判为远端节点超时。

为此，Redis Sentinel 引入倾斜模式（`TILT`）。正常 10 Hz 调度下时间事件间隔约为 100 毫秒；若相邻两次调度间隔为负值（时钟回拨）或超过 2000 毫秒，哨兵立即进入持续 30 秒的 `TILT` 保护状态。

处于 `TILT` 期间，哨兵继续接收数据但不执行 `SDOWN`/`ODOWN` 判定，也不响应其他哨兵的故障投票，直到连续 30 秒无时钟异常才恢复裁决能力。

从设计意图来看，倾斜保护实质上是将宿主机本地异常与远端主节点故障解耦，防止单台监控节点因操作系统层面的资源抖动污染整个集群的共识投票。

## 三、客观下线共识机制与法定人数计算

### 3.1 跨节点状态问询协议流程

某个哨兵（记为 S1）将主节点标记为 `SDOWN` 后，须向监控同一主节点的其他哨兵发送 `SENTINEL is-master-down-by-addr` 指令核实状态，参数包含主节点 IP、端口、当前纪元及特殊标识 `*`。

末尾传入 `*` 表示本次仅问询存活状态，不涉及领头选举。接收方检查本地视图并返回 `down_state`（1 表示已主观下线，0 表示正常）。

```mermaid
flowchart TD
    A["哨兵 S1 判定主节点 SDOWN"] --> B["发送 is-master-down-by-addr 问询"]
    B --> C{"同伴哨兵本地视角状态"}
    C -->|"未标记 SDOWN"| D["回复 down_state = 0"]
    C -->|"已标记 SDOWN"| E["回复 down_state = 1"]
    D --> F["统计确认不可用票数 (含自身)"]
    E --> F
    F --> G{"确认票数 >= quorum ?"}
    G -->|"否"| H["维持 SDOWN 等待后续心跳"]
    G -->|"是"| I["主节点进入 ODOWN 状态"]
```

客观下线（Objectively Down，简称 `ODOWN`）仅针对主节点生效。从节点与同伴哨兵仅停留在 `SDOWN` 阶段，不会触发故障转移。

### 3.2 法定人数阈值与多数派区别

故障转移涉及两个关键阈值：配置参数 `quorum` 与集群绝对多数 `majority`（计算公式为 `floor(N / 2) + 1`，`N` 为哨兵总数）。

`quorum` 决定何时把主节点标记为 `ODOWN`；而授权某个哨兵执行切主的领头选举，必须同时满足获得至少 `quorum` 票且不少于 `majority` 票。

| 哨兵总数 `N` | 配置 `quorum` | 达成 `ODOWN` 所需票数 | 领头选举胜出最低票数 | 允许失联的最多哨兵数 |
| :--- | :--- | :--- | :--- | :--- |
| 3 | 1 | 1 | 2（受限于 `majority=2`） | 1 |
| 3 | 2 | 2 | 2 | 1 |
| 3 | 3 | 3 | 3（受限于 `quorum=3`） | 0 |
| 5 | 2 | 2 | 3（受限于 `majority=3`） | 2 |
| 5 | 3 | 3 | 3 | 2 |

可见当 3 节点集群把 `quorum` 设为 1 时，单哨兵可标记 `ODOWN`，但在选举阶段仍需拿到 2 票多数派才能推进切换。

### 3.3 客观下线边界条件推导演示

假设一个 5 节点哨兵集群（S1 至 S5）配置 `quorum = 3`。若 S1、S2 与主节点跨区链路中断而 S3 至 S5 通信正常，S1 问询后仅收集到 2 票确认，未达阈值，因此不触发切换。

```json
{
  "command": "SENTINEL is-master-down-by-addr 10.0.1.10 6379 12 *",
  "hypothetical_cluster": {"total": 5, "quorum": 3, "majority": 3},
  "responses": [
    {"from": "s1(self)", "down_state": 1, "leader": "*"},
    {"from": "s2", "down_state": 1, "leader": "*"},
    {"from": "s3", "down_state": 0, "leader": "*"},
    {"from": "s4", "down_state": 0, "leader": "*"},
    {"from": "s5", "down_state": 0, "leader": "*"}
  ],
  "result": {"sdown_votes": 2, "odown_reached": false}
}
```

若配置 `quorum = N`（如 3 节点设 3），任意 1 个哨兵宕机都会导致集群彻底丧失 `ODOWN` 能力。生产配置通常将 `quorum` 设为 `(N / 2) + 1`。

## 四、领头哨兵选举算法与纪元演进

### 4.1 配置纪元单调递增与选票互斥

多个哨兵同时判定 `ODOWN` 后，必须选出唯一领头哨兵（Leader）负责切换，避免并发修改复制关系造成拓扑混乱。

该选举机制借鉴 Raft 算法，依赖全局单调递增的配置纪元（`current-epoch`）与单纪元唯一选票约束保证安全性。每次发起选举前，候选哨兵先将本地 `current-epoch` 加 1。

在同一纪元内，每个哨兵仅有一张选票，严格执行先到先得、投出不改原则。一旦某哨兵在纪元 `E` 投票给候选者 A，同纪元后续收到的拉票请求只能返回 A 的 `runid`。

### 4.2 先到先得投票流程与裂票化解

候选哨兵递增纪元后，向同伴发送 `SENTINEL is-master-down-by-addr`，将末尾参数替换为自身的 `runid`。接收方若发现请求纪元大于本地纪元，则更新纪元并投出选票；若小于本地纪元则直接拒绝。

```mermaid
sequenceDiagram
    participant S1 as "哨兵 S1 (候选者)"
    participant S2 as "哨兵 S2 (投票者)"
    participant S3 as "哨兵 S3 (投票者)"
    Note over S1: "epoch 递增至 13, 投给自己"
    S1->>S2: "is-master-down-by-addr (epoch=13, runid=S1)"
    S1->>S3: "is-master-down-by-addr (epoch=13, runid=S1)"
    S2-->>S1: "down=1, leader=S1, leader_epoch=13"
    S3-->>S1: "down=1, leader=S1, leader_epoch=13"
    Note over S1: "获 3 票 >= majority(2), 当选 Leader"
```

当多个候选者几乎同时拉票导致选票分散（裂票）且超时未能选出领头时，各候选节点会等待一段随机退避延迟，随后递增纪元重启选举，通过错峰打破僵局。

### 4.3 多数派胜出条件与状态机流转

候选哨兵统计回包时，仅当 `leader` 等于自身 `runid` 且 `leader_epoch` 等于当前纪元的有效票数达到 `max(quorum, floor(N / 2) + 1)`，才正式当选 Leader 并进入选主阶段。

未当选的哨兵在收到其他节点的高纪元消息或领头胜出结果后，自动放弃竞选并同步最新配置纪元。配置纪元同时作为全集群识别配置新旧版本的权威序号，旧纪元配置广播会被直接丢弃。

这种基于单调递增纪元与半数以上多数派确认的设计，确保了在任意时刻且任意网络切分条件下，同一配置纪元内至多只有一个哨兵能够获得合法的故障转移执行授权。

## 五、新主节点筛选规则与故障转移全流程

### 5.1 候选从节点四级过滤排序规则

领头哨兵首先对原主节点下属全部从节点执行前置过滤，剔除四类不合格实例：处于主观下线或断线状态的节点；与原主断开时长超过 `down-after-milliseconds * 10` 毫秒的节点；5 秒内未回复 `INFO` 的节点；以及 `replica-priority` 设为 0 的节点。

随后对通过过滤的候选节点依次按以下三级权重排序，在前序维度决出胜者即停止比较：

```python
def select_new_master(candidates: list[dict], down_after_ms: int) -> dict | None:
    """按 Sentinel 四级规则筛选并排序新主节点。"""
    limit_ms = down_after_ms * 10
    eligible = [
        c for c in candidates
        if not c["down"]
        and c["priority"] > 0
        and c["disconnect_ms"] <= limit_ms
    ]
    if not eligible:
        return None
    # 1.priority 越小越优; 2.repl_offset 越大越优; 3.runid 字典序越小越优
    eligible.sort(key=lambda c: (c["priority"], -c["repl_offset"], c["runid"]))
    return eligible[0]
```

第一级比较 `replica-priority`（数值越小优先级越高，默认 100），用于体现机房或硬件权重；第二级比较复制偏移量 `repl_offset`，优先保留数据最完整的副本；若仍相同，则取 `runid` 字典序最小者。

### 5.2 主从切换与并发复制控制参数

确定新主节点后，领头哨兵按四步顺序改写集群拓扑：

1. **晋升新主**：向选中从节点发送 `SLAVEOF NO ONE`，切断旧复制关系并开放写入。
2. **确认就绪**：每秒发送一次 `INFO`，直至返回 `role` 字段变更为 `master`。
3. **重指副本**：向其余存活从节点发送 `SLAVEOF <new-ip> <new-port>`，令其挂接新主同步数据。
4. **旧主降级**：更新本地元数据；待原主恢复重连时，立即下发 `SLAVEOF` 将其降级为新主的从节点。

在第三步中，`parallel-syncs` 控制同一时刻并发向新主发起全量重同步的从节点数量上限。将其设为 1 可避免多副本同时拉取 RDB 打满新主网卡与磁盘 IO，但会延长全集群副本恢复耗时；实际配置需在服务稳定性与恢复速度间权衡。

此外，在旧主恢复上线并重新接入集群的过程中，由于其持久化文件可能滞后或存在分叉增量，被强制降级为从节点后会触发与新主的重同步流程，原有未同步至新主的孤立写入记录将被清退。

### 5.3 客户端重连与配置广播机制

主从切换完成后，领头哨兵通过自身 `+switch-master` 发布订阅频道广播 `<master-name> <old-ip> <old-port> <new-ip> <new-port>` 消息，通知已订阅的客户端刷新连接池。

对于因网络瞬断错过推送的客户端，驱动在读写超时重连时会重新向哨兵集群调用 `SENTINEL get-master-addr-by-name`，获取最新主节点地址并重建连接。

## 六、脑裂风险分析与关键参数协同调优

### 6.1 网络分区引发的双主写入路径

Redis 采用异步复制，在非对称网络分区下存在短暂双主风险。假设 1 主（M1）、2 从（R1、R2）与 3 哨兵部署中，M1 与全部从节点及哨兵断连，但与部分应用节点仍保持网络互通。

哨兵集群在 `down-after-milliseconds` 超时后认定 M1 客观下线，选举 R1 晋升为新主。但在分区未愈合前，仍直连 M1 的应用继续向旧主写入。分区恢复后 M1 被降级为从节点并执行全量覆盖同步，孤立期间写入 M1 的数据将永久丢失。

### 6.2 异步复制窗口与最小副本约束

为从服务端限制孤立旧主的写入窗口，需在 Redis 实例配置 `min-replicas-to-write`（旧称 `min-slaves-to-write`）与 `min-replicas-max-lag`。前者限定可写主节点至少拥有的健康从节点数，后者限定从节点 `REPLCONF ACK` 心跳的最大允许延迟秒数。

例如在 1 主 2 从架构中设置 `min-replicas-to-write 1` 与 `min-replicas-max-lag 10` 后，一旦旧主 M1 孤立超过 10 秒未收到任何从节点 ACK，便自动拒绝写入并返回 `NOREPLICAS` 错误，从而将双写数据丢失窗口收口在 10 秒内。

需注意避免将最小副本数设得过高（如 1 主 2 从架构中设为 2），否则单个从节点维护离线即会导致主库全局拒写，降低可用性。

### 6.3 关键超时参数联动关系建模

哨兵与 Redis 的超时参数存在严格时间先后关系，必须协同配置以消除无谓切换与重叠双写窗口。

| 参数名称 | 所属组件 | 默认值 | 协同约束关系 | 失衡风险 |
| :--- | :--- | :--- | :--- | :--- |
| `down-after-milliseconds` | Sentinel | 30000 ms | 需高于网络抖动与 `min-replicas-max-lag` | 过小易受慢查询误触；过大拉长故障恢复时间 |
| `min-replicas-max-lag` | Redis | 10 s | 应小于 `down-after-milliseconds` 换算秒数 | 大于切主耗时则无法在选主前阻断旧主写入 |
| `failover-timeout` | Sentinel | 180000 ms | 需覆盖选主、晋升与全量同步耗时 | 过小导致大内存切换中途失败并反复重试 |
| `parallel-syncs` | Sentinel | 1 | 受限于新主出口带宽与 `failover-timeout` | 过大在切主瞬间并发传输 RDB 拖垮新主性能 |

以一组假设输入进行推导演示：若设置 `down-after-milliseconds = 15000`（15 秒）且 `min-replicas-max-lag = 10`（10 秒），则孤立旧主在第 10 秒率先自主触发拒写保护，第 15 秒哨兵判定下线并切换新主。

上述时序安排使旧主停写严格先于新主接管，消除了双主同时可写的时间重叠区间。同时，合理的超时留白也为业务连接池重连及跨机房网络偶发抖动预留了必要的缓冲空间。

## 七、故障转移过程观测与异常排查方法

### 7.1 哨兵核心状态查询与事件日志

运行排查时可直接向任一哨兵 26379 端口发送诊断指令，核查主从视图、纪元变化与法定人数健康度，无需逐台登录宿主翻找日志。

```bash
# 查看被监控主节点列表及 flags 状态
redis-cli -p 26379 SENTINEL masters

# 检查从节点复制偏移量与断连时长
redis-cli -p 26379 SENTINEL replicas mymaster

# 核对集群互相发现的同伴哨兵列表
redis-cli -p 26379 SENTINEL sentinels mymaster

# 检验当前存活哨兵是否满足 quorum 与多数派要求
redis-cli -p 26379 SENTINEL ckquorum mymaster

# 计划内手动触发无停机主从切换演练
redis-cli -p 26379 SENTINEL failover mymaster
```

其中 `SENTINEL ckquorum` 能直接验算当前集群是否具备客观下线与选举授权能力，可提前暴露哨兵掉线导致的容灾降级隐患。故障转移过程中的 `+sdown`、`+odown`、`+vote-for-leader` 与 `+switch-master` 事件也可用于全链路耗时审计。

### 7.2 无法达成客观下线的常见根因

若主节点已失联但哨兵长期停留在 `+sdown` 而不进入 `+odown`，通常由以下四类问题引起：

1. **法定人数配置过高**：`quorum` 等于哨兵总数，或已有半数哨兵掉线导致可用票数不足。
2. **频道广播受阻**：主节点通过 `rename-command` 禁用了 `PUBLISH` 或 `SUBSCRIBE`，致使 `__sentinel__:hello` 发现机制失效。
3. **跨节点端口拦截**：26379 端口未在哨兵宿主机间双向放行，导致 `is-master-down-by-addr` 问询超时。
4. **容器宣告地址错误**：NAT 或容器环境下未配置 `sentinel announce-ip` 与 `sentinel announce-port`，广播了不可路由的内网地址。

结合监控采集器暴露的哨兵状态指标配置告警规则，可在法定人数跌破阈值或触发 `TILT` 模式时第一时间介入处置。

```yaml
groups:
  - name: redis-sentinel-alerts
    rules:
      - alert: RedisSentinelQuorumInsufficient
        expr: redis_sentinel_master_ok_sentinels < redis_sentinel_master_quorum
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "可用哨兵数量低于客观下线法定人数"
      - alert: RedisSentinelTiltModeActive
        expr: redis_sentinel_tilt == 1
        for: 15s
        labels:
          severity: warning
        annotations:
          summary: "哨兵进入 TILT 模式并已暂停下线判定"
```

### 7.3 客户端连接池角色校验实践

在网络分区收敛瞬间，客户端连接池可能仍复用了连向旧主的 TCP 长连接。仅发送 `PING` 探活无法识别旧主孤立，因为旧主仍会回复 `+PONG`。

健壮的客户端应在从哨兵发现主节点后立即执行 `ROLE` 命令校验，确认响应数组首元素确认为 `master` 后再投入连接池使用；若返回 `slave`，则说明拓扑正在切换，应销毁连接并重新发现。

```python
import redis

def get_verified_master(
    sentinels: list[tuple[str, int]],
    name: str,
    password: str,
) -> redis.Redis:
    """获取主节点连接并执行 ROLE 角色二次校验。"""
    st = redis.sentinel.Sentinel(sentinels, socket_timeout=0.5)
    host, port = st.discover_master(name)
    conn = redis.Redis(host=host, port=port, password=password, socket_timeout=1.0)
    role = conn.role()
    if not role or role[0] != "master":
        conn.close()
        raise RuntimeError(f"节点 {host}:{port} 当前角色非 master: {role}")
    return conn
```

## 八、技术要点总结与生产上线检查清单

### 8.1 故障转移核心机制要点回顾

Redis Sentinel 通过 1 秒 `PING` 探活、2 秒频道广播与 10 秒 `INFO` 拓扑采集构建集群视图，实现了去中心化监控。

`SDOWN` 由单节点独立触发并受 `TILT` 时钟保护约束；`ODOWN` 仅对主节点生效，依赖跨节点问询达到 `quorum` 票数。领头选举借助单调递增的 `current-epoch`、先到先得互斥投票及随机退避解决并发裂票，确保在满足 `max(quorum, majority)` 后由唯一 Leader 按四级规则选主并完成拓扑切换。

在工程落地中，仅依赖哨兵切换并不足以彻底杜绝数据损失，还需结合最小副本写入保护、超时参数阶梯建模以及客户端角色二次校验，共同构建从探活裁决到连接路由的完整高可用闭环。

### 8.2 哨兵集群上线前配置检查清单

在将 Redis Sentinel 集群投入生产前，建议逐项核对以下检查项：

1. **奇数规模与跨区部署**：哨兵数量为不少于 3 的奇数，分散在不同物理主机或可用区，消除共模故障。
2. **法定人数校准**：`quorum` 通常设为 `(N / 2) + 1`，上线前执行 `SENTINEL ckquorum` 验证容错冗余。
3. **端口与宣告地址**：确保 6379 与 26379 端口互通；容器或 NAT 环境必须显式配置 `announce-ip` 与 `announce-port`。
4. **防脑裂参数协同**：统一设置 `min-replicas-to-write 1` 与 `min-replicas-max-lag 10`，且滞后时间小于 `down-after-milliseconds`。
5. **从节点与同步控制**：异地灾备从节点设置 `replica-priority 0` 禁止升主；依据 RDB 大小合理设定 `parallel-syncs` 与 `failover-timeout`。
6. **认证口令一致性**：保证主从 `requirepass`、`masterauth` 与所有哨兵 `sentinel auth-pass` 完全一致。
7. **客户端驱动能力**：确认业务端采用支持 Sentinel 协议、具备 `+switch-master` 订阅及 `ROLE` 校验能力的客户端库。
