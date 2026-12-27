# MCP 客户端连接池实战：多 Server 复用与断线自愈

> 去年冬天我们把内部 14 个 MCP Server 接入 Agent 网关，上线第三天就出了 P1 故障：每次工具调用都重新拉起 stdio 子进程或新建 HTTP 会话，高峰期 200 并发把一台 16 核机器打到 CPU 98%、句柄耗尽，P99 延迟从 320ms 飙升到 9.4 秒。

那次复盘让我彻底放弃了「按需新建、用完即弃」的直连写法。对于高频调用工具的 Agent 服务来说，MCP 客户端连接池不是锦上添花，而是决定系统能否稳定扛住业务流量的基础设施。

下面我会结合线上踩过的坑，把多 Server 复用、多协议统一抽象、容量规划、健康探测、断线自愈以及僵尸进程清理的完整落地方案摊开来讲，所有参数和公式都来自压测与生产实测。

## 一、直连模式为何在高并发下崩塌

很多团队在 Demo 阶段习惯在一次 Agent 请求里直接初始化 `ClientSession`，调完工具就退出上下文。单人调试时一切正常，但流量一上来，连接和进程开销会立刻吞噬吞吐量。

### 1.1 进程爆炸与握手开销

以 `stdio` 模式为例，每拉起一个 Node.js 或 Python 的 MCP Server 子进程，冷启动就要消耗 180ms～650ms，常驻内存占用 45MB～120MB。如果同时有 80 个并发请求命中同一个文件检索 Server，宿主机瞬间多出 80 个子进程。

远程传输模式同样逃不过握手惩罚。`Streamable HTTP` 或 `SSE` 模式下，每次新建会话不仅要做 TCP 与 TLS 握手，还必须完成 MCP 协议规定的 `initialize` 协商和 `tools/list` 元数据拉取。实测下来，光是建连握手就吃掉 90ms～260ms，比工具本身 30ms 的查询耗时还高好几倍。

更糟糕的是异常路径。当上游网关超时或客户端协程被取消时，直连代码很容易漏掉 `session.close()` 或子进程 `kill()`，导致文件描述符和 `<defunct>` 僵尸进程持续累积，几小时后就会触发 `Too many open files`。

### 1.2 连接池的核心设计边界

做 MCP 连接池之前，必须先明确「池子管什么、不管什么」。它不同于数据库 HikariCP 那样所有连接都指向同一个实例，而是一个**按 Server 维度隔离的多池路由器**。

连接池必须负责会话生命周期复用、并发上限背压、健康探测、异常摘除、断线退避重连以及优雅排水。但它不应该替上层做复杂的业务语义缓存，也不应该把带有用户私有凭证的会话混放进共享池。

把边界划清楚之后，我们内部把 MCP 连接池拆成三个独立层：路由键与配置层、单 Server 弹性池层、协议传输适配层。每一层都可以单独压测和故障注入。

## 二、连接池整体架构与状态机设计

在多 Server 场景下，连接池最怕两件事：一是某个慢 Server 拖死全局并发，二是断线重连风暴把刚恢复的上游再次打挂。用分层架构加严格的状态机，能把故障锁在单个 Server 内部。

### 2.1 三层分层与资源归属

最顶层是 `McpPoolManager`，维护一张 `route_key -> ServerPool` 的映射表。每个后端 MCP Server 根据自身协议、地址、鉴权范围和版本生成一个唯一的 `route_key`，避免配置变更后新旧会话混用。

中间层是 `ServerPool`，它持有独立的 `asyncio.Semaphore` 信号量、空闲队列、活跃租约集合、熔断器以及后台健康巡检任务。这样即使代码搜索 Server 彻底卡死，最多只会占满自己的并发槽位，不会挤占订单查询 Server 的资源。

最底层是 `TransportAdapter`，负责屏蔽 `stdio`、`SSE`、`Streamable HTTP` 与 `WebSocket` 的建连、心跳、收发帧和强制关闭细节。上层池逻辑完全不感知底层是管道还是套接字。

### 2.2 会话状态流转与生命周期

每个池化会话都必须显式维护状态枚举，而不能只靠「在不在队列里」隐式推断。我们在生产环境中定义了五个核心状态：`INIT`、`IDLE`、`IN_USE`、`DRAINING` 和 `DEAD`。

```mermaid
stateDiagram-v2
    [*] --> INIT: 创建进程或建连
    INIT --> IDLE: initialize成功
    INIT --> DEAD: 握手超时/失败
    IDLE --> IN_USE: acquire借出
    IN_USE --> IDLE: 正常归还且未过期
    IN_USE --> DRAINING: 配置更新/达使用上限
    IN_USE --> DEAD: 传输断开/协议错
    IDLE --> DRAINING: 空闲超时或巡检淘汰
    IDLE --> DEAD: 心跳失败摘除
    DRAINING --> DEAD: 引用归零执行关闭
    DEAD --> [*]
```

这套状态机有两个非常关键的不变量。第一，任何进入 `DRAINING` 或 `DEAD` 的会话，绝不允许再次被 `acquire()` 借出。第二，只有处于 `IN_USE` 且版本号 `generation` 与当前池代次一致的会话，归还时才允许放回空闲队列。

有了 `generation` 代次号，热更新凭证或主动重置池子时就简单多了。只需把池代次加一，正在执行中的请求仍能安全收尾，归还时发现代次过期就会自动转入 `DRAINING` 并销毁，不会中断业务请求。

## 三、多传输协议适配器与统一抽象

真实企业环境里，MCP Server 往往同时存在多种接入方式。老旧的本地 CLI 工具走 `stdio`，存量网关走 `SSE`，新上线服务走 `Streamable HTTP`，长任务流式节点则可能走 `WebSocket`。

### 3.1 四种协议的差异对比

如果对四种协议采用完全相同的池化参数，一定会出问题。比如 `stdio` 子进程启动慢、内存重，适合小而稳的常驻池；而 `Streamable HTTP` 建连快、天然无状态或弱状态，更适合依赖底层 HTTP 连接池做高并发复用。

| 传输协议 | 建连耗时(典型) | 进程/连接开销 | 单连接多路复用 | 主要断线原因 | 推荐池策略 |
| --- | --- | --- | --- | --- | --- |
| stdio | 180～650ms | 高（45～120MB/进程） | 通常串行或有限并发 | 子进程崩溃、管道破裂 | 常驻小池（1～4 实例） |
| SSE | 100～260ms | 中（双通道维持） | 弱，依赖会话 ID | 网关空闲断开、代理超时 | 有界长连池 + 保活心跳 |
| Streamable HTTP | 50～150ms | 低（复用 Keep-Alive） | 强（HTTP/2 可多路） | 后端重启、Session 过期 | 共享 Transport + 会话池 |
| WebSocket | 80～200ms | 中低（全双工帧） | 强（靠请求 ID 关联） | LB 切流、半开连接 | 少量多路连接 + 快速重连 |

表格里最容易被忽略的是 `SSE` 与 `stdio` 的并发特性。部分 Python 生态的 `stdio` MCP Server 内部并未保证完全异步可重入，若强行让 20 个协程共享同一条管道，极易发生响应帧错位或 JSON-RPC ID 乱序。

因此我们默认把 `stdio` 的单会话并发度锁为 `1`（即严格独占租约），通过增加少量常驻副本换取并发；对确认支持并发的 `Streamable HTTP` 或 `WebSocket`，才开启单会话多路复用配额。

### 3.2 统一接口与会话键规划

为了防止租户间状态串扰，设计 `route_key` 时必须把影响会话隔离的全部维度哈希进去。我们的做法是用 `server_name + transport + endpoint + auth_scope_hash + schema_version` 五元组生成键。

下面这段精简的 Python 数据结构定义了池配置与会话键规范，所有字段都有明确的边界约束，方便从 YAML 反序列化并做启动校验。

```python
from dataclasses import dataclass
import hashlib

@dataclass(frozen=True)
class PoolConfig:
    server_name: str
    transport: str          # stdio | sse | http | ws
    endpoint: str
    min_size: int = 1
    max_size: int = 8
    acquire_timeout_s: float = 3.0
    idle_ttl_s: float = 300.0
    max_lifetime_s: float = 1800.0
    max_uses: int = 500
    health_interval_s: float = 20.0
    call_timeout_s: float = 15.0

def make_route_key(cfg: PoolConfig, scope: str, ver: str) -> str:
    raw = f"{cfg.server_name}|{cfg.transport}|{cfg.endpoint}|{scope}|{ver}"
    digest = hashlib.sha256(raw.encode("utf-8")).hexdigest()[:12]
    return f"{cfg.server_name}:{cfg.transport}:{digest}"
```

注意 `max_lifetime_s` 和 `max_uses` 这两个看似保守的参数。实测中不少第三方 MCP Server（尤其是带 Node.js 文件监听或缓存的插件）存在缓慢内存泄漏，设置 30 分钟寿命或 500 次调用后主动轮换，能彻底根治隔夜 OOM。

## 四、池容量规划与借还生命周期控制

连接池上线后最常见的问题，不是「太小导致排队」，而是大家怕不够用，直接把 `max_size` 拍脑袋填成 100。过大的池子不仅浪费内存，还会在后端抖动时把上游直接打崩。

### 4.1 并发容量与等待超时公式

估算单台网关实例上某个 Server 的 `max_size`，我常用利特尔法则的工程变形：先算单实例稳态 QPS 与平均工具耗时（含网络），再乘以 1.4 的突发系数，最后与后端单实例可承受并发做取小值。

举个例子：某知识库检索 Server 单次工具调用平均耗时 120ms，峰值 QPS 为 40，理论上平均并发是 40 × 0.12 = 4.8。乘以 1.4 系数取整为 7，再留一点弹性，单网关 `max_size` 设 `8` 就完全够用。

如果服务水平扩缩容到 5 台网关副本，必须核对总量 `5 × 8 = 40` 是否超过后端 Server 的承受上限。如果后端最多扛 30 并发，就该把单网关 `max_size` 降到 `6`，宁可在网关侧排队背压，也不要把上游冲垮。

| 业务场景档位 | min_size | max_size | acquire_timeout | idle_ttl | max_lifetime | 适用 Server 类型 |
| --- | --- | --- | --- | --- | --- | --- |
| 低频工具型 | 0 | 2 | 5.0s | 180s | 1200s | 报表导出、审批单查询 |
| 标准业务型 | 1 | 8 | 3.0s | 300s | 1800s | 检索、CRM、工单接口 |
| 高并发轻量型 | 2 | 16 | 1.5s | 600s | 3600s | 缓存查询、权限校验 |
| 重型 stdio 型 | 1 | 4 | 4.0s | 240s | 900s | 本地代码分析、文档解析 |

`acquire_timeout` 同样要讲究配合。它必须明显小于上游 HTTP 接口的超时时间，建议设为上游预算的 15%～25%。这样即使池满，调用方也能快速收到明确的降级错误，而不是白白耗尽整个请求周期。

### 4.2 租约借用与异常归还机制

借还逻辑是连接池最容易写漏锁和泄露信号量的地方。生产代码里一定要用 `async with` 上下文管理器把 `acquire` 和 `release` 强绑定，并在 `finally` 分支里区分「正常归还」与「损坏丢弃」。

下面是一段核心借还流程的精简实现，重点演示了代次校验、复用次数限制和失败销毁，避免了并发场景下的幽灵连接。

```python
@asynccontextmanager
async def lease(self):
    await asyncio.wait_for(self._sem.acquire(), self.cfg.acquire_timeout_s)
    sess = None
    broken = False
    try:
        sess = await self._pop_or_create()
        sess.in_use = True
        sess.uses += 1
        yield sess
    except (ConnectionError, TimeoutError, asyncio.CancelledError):
        broken = True
        raise
    finally:
        if sess is not None:
            sess.in_use = False
            expired = sess.is_expired(self.cfg, self._generation)
            if broken or expired:
                await self._dispose(sess)
            else:
                self._idle.append(sess)
        self._sem.release()
```

这段代码里有个非常值得注意的细节：捕获了 `asyncio.CancelledError` 并标记 `broken = True`。为什么？因为当外层 Agent 因为总耗时超时取消协程时，底层 JSON-RPC 流往往正停在半截响应体上，如果把这种脏会话放回池里，下一个无辜的请求就会读到上一笔的残留帧。

另外，`_pop_or_create()` 在取出空闲会话时要顺手检查 `idle_ttl_s`，超过阈值的直接异步丢弃再取下一个；如果是新建会话失败，必须在 `finally` 里确保信号量被释放，否则几次建连失败就会让池子永久死锁。

## 五、健康探测与断线自愈重连策略

连接池能复用还只是第一关，真正考验线上稳定性的是网络闪断、Server 滚动发布、负载均衡切流时的恢复能力。做得不好，一次 3 秒的发布就会演化成 5 分钟的雪崩。

### 5.1 主动心跳与被动摘除结合

单靠主动定时心跳是不够的，因为心跳间隔通常在 15s～30s，窗口期内已经足够打挂几百个请求；反过来，如果完全不做心跳，冷门 Server 在空闲期被防火墙静默断开（半开连接），第一个用户必踩超时。

我们的组合拳是「双轨检测」：后台协程每隔 20 秒对空闲超过一半心跳周期的会话发一次轻量 `ping`（不支持 `ping` 的老 Server 改用带缓存的轻量探活），同时在线上调用返回传输层错误、EOF 或连续 2 次超时时，立即做被动摘除。

被动摘除时务必遵循「单点故障只杀当前会话，连续失败才开熔断器」。例如单次 `BrokenPipeError` 可能是某个子进程意外退出，直接销毁它即可；如果 30 秒内失败率超过 50% 且样本数 ≥ 10，才触发该 Server 的熔断器进入 `OPEN` 状态。

### 5.2 指数退避与熔断半开恢复

当某个 MCP Server 刚重启恢复时，如果所有网关副本上的 20 个等待协程同时发起重连和 `tools/list`，极容易把脆弱的新实例瞬间打趴。解决这个「惊群重连」问题，要靠**指数退避 + 全抖动（Full Jitter）+ 单飞建连**。

我们在 YAML 配置中把池参数、健康巡检与熔断策略放在一起管理，支持按 Server 独立覆盖默认值，方便运维在故障期热调整。

```yaml
mcp_pool:
  defaults:
    min_size: 1
    max_size: 8
    acquire_timeout_ms: 3000
    idle_ttl_s: 300
    health_check:
      interval_s: 20
      timeout_s: 2
      unhealthy_threshold: 2
    reconnect:
      base_delay_ms: 200
      max_delay_ms: 10000
      jitter: full
    circuit_breaker:
      window_s: 30
      min_calls: 10
      failure_rate: 0.5
      open_cooldown_s: 15
```

配合上面的配置，重连逻辑要控制住退避节奏，并保证同一时间针对同一个死掉的槽位只允许一次探测，防止多线程或异步任务重复建连。下面给出退避与单飞重连的核心代码片段。

```python
import asyncio, random

def next_backoff_s(attempt: int, base: int = 200, cap: int = 10000) -> float:
    upper = min(cap, base * (2 ** min(attempt, 8)))
    return random.uniform(0.0, upper / 1000.0)

async def reconnect_singleflight(pool, failed_gen: int):
    async with pool._reconnect_lock:
        if pool._generation != failed_gen:
            return pool._last_healthy_hint()
        for attempt in range(pool.cfg.max_retries):
            await asyncio.sleep(next_backoff_s(attempt))
            try:
                sess = await pool._create_and_init()
                pool._generation += 1
                return sess
            except Exception:
                continue
        raise RuntimeError(f"{pool.key} reconnect failed")
```

这里 `_generation` 配合 `_reconnect_lock` 起到了经典 Singleflight 的作用：当 10 个并发请求同时发现老连接断开时，只有第一个拿到锁的协程真正执行重连和 `initialize`；它成功后递增 `_generation`，其余 9 个协程拿到锁后立刻发现代次已更新，直接跳过重复握手去复用新连接。

## 六、请求隔离与多租户安全边界

把多个用户的工具调用塞进同一个连接池，效率上去了，但最容易引发隐蔽的安全与数据串扰问题。我们在灰测期就抓到过一次「A 用户的本地环境变量被 B 用户的 stdio 调用读走」的惊险 bug。

### 6.1 会话污染与环境变量隔离

风险主要集中在两类场景。一是 `stdio` 子进程会继承父进程环境变量，或者在本地工作目录写临时缓存文件，如果多个租户共用同一子进程，就可能出现目录切换残留或凭证泄露。

二是部分带状态的远程 MCP Server 会在会话内部保存「当前选中的数据库 schema」或「上次检索游标」。一旦复用这类会话，后续请求就会在毫不知情的情况下查错库。

解决原则很直接：**严格区分无状态公共池与有状态租户池**。公共只读工具放进共享池；凡涉及个人 Token、私有目录或会话上下文的工具，要么把 `tenant_id` 哈希进 `route_key` 做物理隔离，要么在每次工具调用参数里显式传递上下文并禁用会话级状态。

### 6.2 幂等重试与优雅排水关闭

很多同学写断线自愈时喜欢把「自动重连」和「自动重试工具调用」绑在一起，这在生产里非常危险。如果一次 `create_ticket` 或 `send_email` 在服务端已经执行成功，只是回包时网络断了，盲目重试就会产生重复工单或重复发信。

我们在协议层规定：**连接池默认只负责重连，不负责重发非幂等请求**。只有当工具元数据显式标注 `idempotent: true`（或调用方传入幂等键），且错误发生在请求发出前或明确的连接复位阶段，才允许自动重发一次。

为了方便事后排查断线与重试是否符合预期，我们统一输出结构化的连接池事件日志，字段控制在精简可索引的范围内，直接流入日志平台做聚合。

```json
{
  "ts": "2026-12-20T09:14:22.418Z",
  "event": "mcp_pool_reconnect",
  "route_key": "rag-search:http:a9f31c02e4b8",
  "generation": 14,
  "attempt": 2,
  "backoff_ms": 342,
  "reason": "remote_eof",
  "active_leases": 3,
  "idle_size": 1,
  "cb_state": "HALF_OPEN"
}
```

配合上面的结构化事件，再往时序库或 ClickHouse 里定期跑一条轻量 SQL，就能一眼看清过去 24 小时哪个 MCP Server 最爱抖动、重连成功率多少、以及是不是某台宿主机在掉包。

```sql
SELECT
  route_key,
  countIf(event = 'mcp_pool_call_ok') AS ok_calls,
  countIf(event = 'mcp_pool_reconnect') AS reconnects,
  round(quantile(0.95)(latency_ms), 1) AS p95_ms,
  round(countIf(event = 'mcp_pool_acquire_timeout') * 100.0 / count(), 2) AS timeout_pct
FROM mcp_pool_events
WHERE ts >= now() - INTERVAL 24 HOUR
GROUP BY route_key
ORDER BY reconnects DESC, p95_ms DESC
LIMIT 15;
```

在网关发布滚动更新时，还要认真处理 `SIGTERM` 信号：先将所有池标记为 `DRAINING` 停止接收新租约，等待活跃请求在宽限期（如 15 秒）内自然完成，最后按先远程会话后子进程的顺序释放资源，对 3 秒内仍不退出的 `stdio` 进程果断发送 `SIGKILL`。

## 七、压测数据对比与线上故障复盘

讲完设计和代码，再看真实数据。我们挑了线上最典型的混合负载：4 个 `Streamable HTTP` Server、2 个 `SSE` Server 和 2 个 `stdio` Server，在 4 核 8G 容器上跑 200 并发持续压测 15 分钟，结果非常直观。

### 7.1 三套方案的压测吞吐对比

对比的三套方案分别是：原始直连（每次调用建连）、全局单例长连（每个 Server 只维持一条长连，靠锁排队）、以及本文介绍的多协议分片连接池。

| 方案 | 吞吐量(QPS) | P50 延迟 | P99 延迟 | 峰值 CPU | 峰值内存 | 错误率 |
| --- | --- | --- | --- | --- | --- | --- |
| 每次调用直连 | 62 | 410ms | 9420ms | 98% | 4.8GB | 8.7% |
| 全局单例长连 | 118 | 285ms | 2150ms | 34% | 620MB | 1.9% |
| 分片连接池(本文) | 435 | 68ms | 295ms | 49% | 910MB | 0.08% |

从表格里能明显看出差距：分片连接池把吞吐量从 62 QPS 拉升到 435 QPS，提升了整整 7 倍；P99 延迟压到直连模式的约 1/32，同时内存占用只有直连峰值的不到五分之一。

唯一需要权衡的是，连接池相比全局单例多占了约 290MB 常驻内存。这笔开销换来 3.7 倍的吞吐和 7 倍的尾延迟改善，在任何生产环境里都是绝对划算的交易。

### 7.2 僵尸子进程引发的事故复盘

即便上线了连接池，我们也曾栽过一个跟头。某天凌晨值班收到告警：某台网关节点 PID 数量逼近上限，但监控显示 `ServerPool` 里的活跃会话数只有 4 个，远没达到 `max_size`。

登录机器一查，发现有 6000 多个 Python `defunct` 僵尸进程挂在容器里。根因有两条：一是容器里网关直接作为 PID 1 启动，没有 `tini` 之类专门回收孤儿进程的 init 进程；二是某次 `stdio` 协议升级出错后，异常清理只关了 `stdin/stdout` 管道，没有调用 `proc.wait()` 回收子进程退出状态。

我们立刻把线上排查命令沉淀成了值班手册里的三板斧，遇到句柄或进程异常时直接执行即可定位。

```bash
# 1) 查看当前容器内 defunct 僵尸进程数量与父 PID
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/ {print}' | head -n 20

# 2) 检查网关进程已打开的管道与套接字句柄数
GW_PID=$(pgrep -f "mcp_gateway" | head -n 1)
ls -l /proc/${GW_PID}/fd | wc -l

# 3) 统计到远端 MCP 端口的 TCP 连接状态分布
ss -ant '( dport = :8080 or dport = :8443 )' | awk 'NR>1 {s[$1]++} END {for (k in s) print k, s[k]}'
```

同时我们在镜像层补上了 `tini` 作为容器入口，并限制了最大文件描述符与重启策略，从源头杜绝孤儿进程堆积和句柄泄漏。

```dockerfile
FROM python:3.11-slim
RUN apt-get update && apt-get install -y --no-install-recommends tini \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY . /app
ENV MCP_POOL_MAX_LIFETIME_S=1800 \
    MCP_POOL_DRAIN_TIMEOUT_S=15 \
    PYTHONUNBUFFERED=1
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["python", "-m", "mcp_gateway.main"]
```

整改上线后，这台节点连续运行 45 天，僵尸进程数始终保持为 `0`，句柄数稳定在 140 上下波动。

## 八、六个高频坑与上线前检查清单

最后把我们迭代四版连接池过程中踩得最痛的六个坑，以及每次新增 MCP Server 接入生产前必过的检查清单整理出来，照着核对能省掉绝大多数线上排查时间。

### 8.1 生产环境六个高频踩坑点

| 编号 | 高频坑表现 | 根本原因 | 正确处理方式 |
| --- | --- | --- | --- |
| 1 | 池满后服务永久卡死 | 建连异常未释放 `Semaphore` | 信号量获取与释放严格包在 `try/finally` 中 |
| 2 | A 请求收到 B 请求的响应 | 协程取消后把半截脏会话放回空闲池 | 捕获 `CancelledError` 标记损坏并立即销毁 |
| 3 | 重启上游触发重连风暴 | 多协程同时检测到断线并发起握手 | 用 Singleflight 锁 + 代次号 + 全抖动指数退避 |
| 4 | 隔夜内存持续爬升至 OOM | 第三方 `stdio` 插件内部存在缓慢泄漏 | 设置 `max_lifetime_s` 与 `max_uses` 强制轮换 |
| 5 | 重复创建工单或重复发信 | 断线后对非幂等工具无脑自动重试 | 默认仅重连不重发，显式标注幂等才允许重试 |
| 6 | 容器 PID 耗尽报错退出 | 缺少 PID 1 进程回收，且未调用 `wait()` | 镜像引入 `tini`，销毁时关闭管道并异步等待回收 |

### 8.2 发布前十二项检查清单

- [ ] 每个 MCP Server 都有独立的 `route_key`，包含鉴权范围和版本哈希，避免跨租户串扰。
- [ ] `stdio`、`SSE`、`Streamable HTTP`、`WebSocket` 已按协议特性分别设置 `max_size` 与并发度。
- [ ] 已按「峰值 QPS × 平均耗时 × 1.4」核对单机容量，并乘以副本数确认不超过上游承受上限。
- [ ] `acquire_timeout` 设为上游请求总预算的 15%～25%，保证池满时能够快速失败降级。
- [ ] 会话状态机包含 `generation` 代次校验，配置热更新时旧会话可安全排水而非强制切断。
- [ ] 后台健康巡检与调用期被动摘除双轨生效，且 `ping` 探测本身配有短超时（≤ 2s）。
- [ ] 熔断器窗口、最小样本数和半开冷却时间已配置，避免单次网络闪断误开熔断。
- [ ] `reconnect` 采用全抖动指数退避与 Singleflight，防止上游恢复瞬间的惊群建连。
- [ ] 工具调用默认关闭写操作自动重试，只有显式声明幂等的只读工具才允许断线重发。
- [ ] `SIGTERM` 优雅停机流程已联调，能够在宽限期内排水并清理所有 `stdio` 子进程。
- [ ] 容器镜像已启用 `tini` 或等价 init 进程，并把 `fd` 数量与僵尸进程数纳入监控告警。
- [ ] 灰度环境已执行过「强杀上游 Server / 断网 10s / 取消慢请求」三项故障演练且恢复正常。

把这套连接池落地之后，我们的 Agent 网关从「每周两次工具超时救火」变成连续两个多月零连接层 P1 故障。如果你现在还在业务代码里临时创建 MCP 会话，建议先从上面三个核心参数——并发上限、租约代次和优雅销毁——开始改造，效果立竿见影。
