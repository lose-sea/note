# FastAPI 下游熔断与舱壁隔离实战：防止慢依赖拖垮全站

> 上周三晚高峰，一个非核心的“推荐商品券”接口响应时间从 40ms 飙升到 8s，短短两分钟内，登录、下单、支付查询三个核心接口全部返回 504。
> 排查发现下游并没有宕机，只是慢了 200 倍；真正拖垮全站的，是 FastAPI 默认共享的异步连接池与缺失的快速失败机制。
> 本文结合线上几次真实复盘，拆解如何在 FastAPI 中落地超时预算、熔断器、舱壁隔离与多级降级，把慢依赖锁在最小半径里。

## 一、为什么慢依赖比宕机更可怕

很多后端同学做高可用时，习惯假设下游故障等于“拒绝连接”或“返回 500”。在生产环境里，这种干净的失败反而最容易处理。

真正致命的是“半死不活”的慢依赖：进程还在、探针偶尔能过，但每次请求都挂起 5 到 15 秒。

### 1.1 连接池耗尽的连锁反应

使用 `httpx.AsyncClient` 全局复用客户端时，默认 `max_connections=100`。某个弱依赖一卡住，100 个连接会在几百毫秒内被慢请求占满。

后续访问核心接口的协程即使目标健康，也只能在池队列里干等 `pool_timeout`。重试一介入，排队呈指数膨胀，Pod 内存与文件描述符随之耗尽。

一次促销预演里，我直接 kill 掉推荐服务，核心 P99 只波动了 6ms；但注入 3s 延迟后，核心接口成功率在 45 秒内跌到了 18%。

| 故障形态 | 下游表现 | 连接占用 | 对核心接口影响 | 恢复难度 |
| --- | --- | --- | --- | --- |
| 进程宕机 | 立即 RST/502 | 1~5ms | 几乎无感知 | 拉起即恢复 |
| 网络丢包 | SYN 重传超时 | 1~30s | 拖慢协程调度 | 易触发重试风暴 |
| 慢依赖挂起 | 建连但不回包 | 读超时上限 | 连接池打满级联 504 | 易雪崩需切流 |
| 间歇性抖动 | 20% 请求超时 | 长尾分布 | 探针难剔除，尾延迟恶化 | 最难排查 |

### 1.2 事件循环与线程池瓶颈

FastAPI 基于 `asyncio` 工作，慢异步 IO 虽不冻结事件循环，但会持续累积在途协程、请求上下文、响应缓冲区与链路追踪 Span。

当单个 Worker 上挂起的协程超过 5000 个时，Python 的垃圾回收停顿会明显拉长，原本 1ms 左右的调度延迟可能飙升到 200ms，就连完全健康的探针接口也会超时。

更隐蔽的坑是在 `async def` 里误调同步 `requests`、阻塞文件读写或老旧数据库 SDK。只需 4 个这样的慢请求，单个 Uvicorn Worker 就会彻底卡死并失去心跳。

因此做压测排查时，除了看 CPU 和内存，一定要同时盯住事件循环延迟（Event Loop Lag）。一旦它突破 50ms，就说明服务已经处于严重过载边缘。

### 1.3 故障复盘与核心指标

那次事故后，我们建立了四道防线：分层超时砍掉无意义等待、舱壁隔离切开资源池、熔断器在故障持续时快速失败、多级降级矩阵兜住前端体验。

在动手改代码前，务必先在监控里补齐三项基础指标：下游请求的 P95/P99 耗时、连接池等待耗时（acquire time），以及服务自身的在途请求数。

没有这三组真实数据，后续的超时、并发上限和熔断阈值都只能靠拍脑袋设定。我们实测发现一个极准的预警信号：当连接池等待耗时超过下游平均耗时的 30% 时，说明资源挤占已经开始，哪怕此刻错误率仍是 0% 也必须立刻介入。

## 二、超时预算与级联失败边界

防雪崩第一道闸门是超时。没有超时，失败不会被记录、信号量不会释放，熔断与隔离都是空谈。

不少团队把下游统一设为 `timeout=30.0`，理由是怕误杀正常请求。但在高并发链路里，30 秒等同于没有超时。

### 2.1 分层超时设定原则

超时要自上而下分配预算。若网关总超时 3000ms，聚合层必须控制在 2500ms 以内，预留 500ms 给传输与序列化。

串行调用多个下游时，超时之和不能超出预算。经验值：强依赖取 P99 的 2.5～3 倍，弱依赖压在 P99 的 1.5 倍且不超过 500ms，旁路接口超过 200ms 直接放弃。

| 依赖等级 | 典型场景 | 正常 P99 | 连接超时 | 读取超时 | 允许重试 |
| --- | --- | --- | --- | --- | --- |
| 核心强依赖 | 鉴权、下单、扣余额 | 80~150ms | 200ms | 800ms | 读1写0 |
| 关键读依赖 | 详情、库存、运费 | 40~100ms | 150ms | 400ms | 1次(幂等) |
| 弱依赖 | 推荐、领券、积分 | 60~120ms | 100ms | 250ms | 0次 |
| 旁路依赖 | 通知、埋点、画像 | 100~300ms | 150ms | 300ms | 0次(队列) |

### 2.2 四类超时参数拆解

使用 `httpx` 时别只传单个浮点数，务必拆开 `connect`、`read`、`write` 和 `pool`。内网建连正常 1～5ms，`connect` 设 100～200ms 足以应对偶发抖动。

`pool` 超时最容易被忽视，建议比 `read` 更短（如 100ms）。池满时宁可立刻抛出 `PoolTimeout` 走降级，也别排队拖死内存。

```python
import httpx

recommend_client = httpx.AsyncClient(
    base_url="http://recommend-svc.internal:8000",
    timeout=httpx.Timeout(
        connect=0.1,  # TCP/TLS 建连上限
        read=0.25,    # 响应读取上限
        write=0.2,    # 请求体发送上限
        pool=0.1,     # 池排队上限，满则快速失败
    ),
    limits=httpx.Limits(
        max_connections=30,
        max_keepalive_connections=15,
        keepalive_expiry=30.0,
    ),
)
```

这段配置把弱依赖死死锁在 30 个连接、单次最长等待可控的边界里，再抽风也吃不掉核心业务连接。

### 2.3 重试放大风暴防范

若网关、BFF、下游每层都配“失败重试 3 次”，一次短暂抖动会被层层放大成 4×4×4=64 倍的流量海啸，直接把刚刚重启恢复的服务再次打死。

我们执行三条铁律：弱依赖和旁路依赖一律禁重试；非幂等写接口严禁自动重试，必须靠业务幂等键保底；核心读接口只在最外层重试 1 次。

同时建议引入“重试预算”：统计过去 1 分钟内发出的重试请求占比，超过正常流量 10% 时自动停止重试。下游整体故障时预算会迅速耗尽，避免系统自我踩踏。

## 三、熔断器状态机设计与落地

超时能限制单次等待，但每秒 500 个请求涌向卡死下游时，就算每次只等 250ms，服务仍会堆积 125 个无效连接。此时需要熔断器在故障持续时直接拉闸。

### 3.1 三态切换核心逻辑

熔断器有三个状态：Closed（正常放行并滑窗统计）、Open（冷却期内微秒级快速失败）、Half-Open（冷却结束放行少量探测）。

当窗口样本达标且失败率或慢调用率超阈值，状态从 Closed 切入 Open；冷却期满进入 Half-Open，连续探测成功则恢复 Closed，否则立刻重新拉闸。

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: 失败或慢调用率超阈值
    Open --> HalfOpen: 冷却到期(如15s)
    HalfOpen --> Closed: 探测连续成功(3次)
    HalfOpen --> Open: 任一探测失败或超时
    Closed --> Closed: 放行并滑窗统计
    Open --> Open: 快速失败走降级
```

### 3.2 异步熔断器代码实现

FastAPI 单 Worker 遇到 `await` 会切换协程，所以状态判断与计数更新不应跨越 `await`。下面这份精简实现同时支持异常与慢调用判定：

```python
import time
from collections import deque

class CircuitBreaker:
    def __init__(self, win=30, min_n=20, rate=0.5, slow_ms=300, cool=15, ho_max=3):
        self.win, self.min_n, self.rate = win, min_n, rate
        self.slow_ms, self.cool, self.ho_max = slow_ms, cool, ho_max
        self.state, self.opened_at = "closed", 0.0
        self.ho_ok = self.ho_run = 0
        self.q = deque()

    def allow(self) -> bool:
        now = time.monotonic()
        if self.state == "open":
            if now - self.opened_at < self.cool:
                return False
            self.state, self.ho_ok, self.ho_run = "half", 0, 0
        if self.state == "half":
            if self.ho_run >= self.ho_max:
                return False
            self.ho_run += 1
        return True
```

紧接着实现结果记录方法，使用单调时钟 `time.monotonic()` 避免容器 NTP 时钟回拨干扰冷却时长。

这里把状态判断与计数更新都放在同一个同步临界区内完成。只要不做 `await` 切换，单 Worker 下的协程不会在中途插队，因此不需要额外加锁；若部署了多 Worker，就必须把熔断状态外移到 Redis，否则每个进程各算各的窗口，半开探测和阈值都会失真。 另外要注意，慢调用的判定阈值应当设为下游 P99 的 1.5 到 2 倍，过低会把正常抖动误判成故障，过高则失去保护意义。


```python
    def record(self, ok: bool, ms: float):
        now = time.monotonic()
        bad = (not ok) or (ms > self.slow_ms)
        if self.state == "half":
            self.ho_run = max(0, self.ho_run - 1)
            if bad:
                self.state, self.opened_at = "open", now
            else:
                self.ho_ok += 1
                if self.ho_ok >= self.ho_max:
                    self.state = "closed"
                    self.q.clear()
            return
        self.q.append((now, bad))
        while self.q and now - self.q[0][0] > self.win:
            self.q.popleft()
        if len(self.q) >= self.min_n:
            err = sum(b for _, b in self.q) / len(self.q)
            if err >= self.rate:
                self.state, self.opened_at = "open", now
```

特别注意：HTTP 400、404 等业务参数错误不要计入熔断失败，只统计超时、网络异常、5xx、429 与慢调用，避免前端传错参把依赖误熔断。

### 3.3 窗口统计与阈值调优

`min_n` 必须贴合接口真实 QPS：低频接口每秒只有几笔请求却设成 50，哪怕连续挂一小时也不会熔断；高频接口设成 5，网络瞬间丢 3 个包就会误拉闸。

我们的经验是让最小样本量约等于该依赖 5～10 秒的正常请求量，并保底不低于 10；错误率阈值按业务等级设在 40%～60% 之间。

冷却时间 `cool` 推荐 15～30 秒。设得太短（如 2 秒）会反复探测正在重启的下游，让它不断死在启动路上；设得太长又会白白拉长有损降级的持续时间。

### 4.1 独立连接池隔离策略

最见效的隔离是按“下游域”拆分 `httpx.AsyncClient`：核心交易、普通查询、弱依赖各自独立，最好一服务一池。

在 FastAPI 的 `lifespan` 生命周期里统一创建并挂载到 `app.state`，退出时逐一 `await client.aclose()`，兼顾长连接复用与清晰边界。

### 4.2 并发信号量与队列限长

单拆连接池仍可能有大量协程在 `pool_timeout` 内排队。别盲用 `async with asyncio.Semaphore`，因为它在满额时会阻塞排队，反成隐式队列。推荐无排队快速失败型舱壁：

```python
from contextlib import asynccontextmanager

class BulkheadFullError(RuntimeError):
    pass

class AsyncBulkhead:
    def __init__(self, name: str, max_concurrent: int):
        self.name = name
        self.max_concurrent = max_concurrent
        self.in_flight = 0

    @asynccontextmanager
    async def acquire(self):
        if self.in_flight >= self.max_concurrent:
            raise BulkheadFullError(self.name)
        self.in_flight += 1
        try:
            yield
        finally:
            self.in_flight -= 1
```

上限可用利特尔法则估算：若某弱依赖 QPS=200、平均耗时 50ms，常态并发为 10；乘 2.5～3 倍余量设 `max_concurrent=30`，既扛得住波动又能在变慢时立即封顶。

### 4.3 线程池与进程级隔离

别忘了同步路由 `def` 和 `run_in_threadpool` 共用默认 40 个 AnyIO 线程。报表导出或旧 SDK 一旦卡住会拖死全部同步接口，须拆独立线程池或独立 Deployment。

| 隔离层级 | 实现方式 | 隔离粒度 | 成本 | 适用场景 |
| --- | --- | --- | --- | --- |
| 连接池隔离 | 按下游拆 `AsyncClient` | TCP 连接 | 极低 | 多下游 HTTP/gRPC |
| 信号量舱壁 | `in_flight` 快速拒流 | Worker 并发 | 极低 | 防慢请求堆积协程 |
| 线程池隔离 | 独立 `ThreadPoolExecutor` | 阻塞线程 | 低 | 同步 SDK、磁盘 IO |
| Pod 隔离 | 独立 K8s Deployment | CPU/内存 | 高 | 导出报表、重计算 |

## 五、降级策略与优雅响应设计

快速失败后直接甩 `500` 会诱发用户疯狂刷新。成熟的保护链路必须在失败后接上清晰降级，做到核心不丢、弱功能优雅缺省。

### 5.1 多级兜底响应矩阵

上线前需与产品明确哪些字段必不可少、哪些可缺省。强写接口严禁吞异常返回假成功，弱依赖则可返回缓存或空集合。

| 降级策略 | 返回特征 | 典型场景 | 核心风险 |
| --- | --- | --- | --- |
| 热点缓存兜底 | 数据略旧但完整 | 商品详情、类目导航 | TTL 过短防同时失效 |
| 安全默认值 | 空列表或预设值 | 优惠券推荐、角标 | 防前端 `null` 崩溃 |
| 静态模板 | 预设公告或卡片 | 活动页、猜你喜欢 | 忌写死过期营销内容 |
| 队列延后 | 返回受理待补发 | 积分发放、通知推送 | 消费端需幂等 |
| 快速报错 | 429/503 带提示 | 支付确认、扣库存 | 严禁返回 200 假成功 |

### 5.2 局部降级与缓存回退

聚合接口强烈推荐用 `asyncio.gather(..., return_exceptions=True)` 实现局部降级。比如商品详情页同时拉取基础信息、库存价格、推荐列表与评价摘要。

当推荐列表触发熔断或舱壁满额时，仅仅把 `recommendations` 置为空数组并在响应头里加上 `X-Degraded: recommend`，主图和下单按钮完全不受影响，转化率依然稳得住。

对于弱实时性数据，还可以在 Redis 里维护双层缓存键：正常业务键 TTL 设为 60 秒，同时异步刷一份陈旧兜底快照键 TTL 设为 2 小时。平日读正常键，只有熔断打开期间才回退读兜底快照，既兼顾时效又避免冷场。

### 6.1 核心指标埋点设计

利用统一调用器 `resilient_call` 配合 `Depends` 注入，能让业务路由保持清爽。注意把 `BulkheadFullError` 与下游网络失败分开统计：

```python
async def resilient_call(client, breaker, bulkhead, url, fallback):
    if not breaker.allow():
        return fallback()
    t0, ok = time.monotonic(), False
    try:
        async with bulkhead.acquire():
            r = await client.get(url)
            ok = r.status_code < 500 and r.status_code != 429
            return r.json() if ok else fallback()
    except BulkheadFullError:
        return fallback()  # 舱壁拒流不计为下游故障
    except (httpx.TimeoutException, httpx.NetworkError):
        return fallback()
    finally:
        if bulkhead.in_flight >= 0:
            breaker.record(ok, (time.monotonic() - t0) * 1000)
```

上面示例为简洁略去了单独的 `is_downstream_call` 标志位；实际线上建议在真正进入 `bulkhead.acquire()` 后再置 `entered=True`，仅在 `entered` 为真时调用 `breaker.record(...)`，避免把本地并发上限误记为对端故障。

## 六、全链路可观测性与告警配置

没有监控的熔断器最危险：要么一直静默降级没人知道，要么出事时根本没拉闸。

### 6.1 核心指标埋点设计

围绕每个依赖暴露四组最小指标，标签仅限 `service`、`dependency`、`reason`（严禁塞入 `user_id`）：

- `dep_circuit_state`（0=closed, 1=half_open, 2=open）
- `dep_bulkhead_inflight` 与 `dep_bulkhead_rejected_total`
- `dep_request_duration_seconds`（Histogram）
- `dep_degraded_total{dependency, reason}`

### 6.2 告警规则与大盘布局

降级后接口常返回 200，传统 5xx 告警根本不会响，必须直接针对熔断状态和舱壁拒流配规则：

```yaml
groups:
  - name: fastapi_resilience_alerts
    rules:
      - alert: DependencyCircuitOpen
        expr: dep_circuit_state == 2
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "依赖 {{ $labels.dependency }} 熔断已打开"
      - alert: BulkheadRejectionSpike
        expr: rate(dep_bulkhead_rejected_total[2m]) > 5
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "依赖 {{ $labels.dependency }} 舱壁持续拒流"
```

大盘按“顶排核心黄金指标 → 中排依赖状态灯与降级占比 → 底排 Pod 内存与事件循环延迟”排列，故障时十秒内就能定位问题域。

### 6.3 压测注入故障验证

没演练过的熔断等于没有熔断。大促前在预发用 `tc netem` 注入延迟并压测验证：

```bash
# 注入 1200ms 延迟与 100ms 抖动
tc qdisc add dev eth0 root netem delay 1200ms 100ms
# 压测 BFF 接口观察核心 P99 是否稳定
hey -z 30s -c 50 http://bff-staging.internal:8000/api/v1/product/10086
# 查看诊断接口确认已熔断
curl -s http://bff-staging.internal:8000/internal/resilience | jq .
# 移除故障观察 15~30s 自动恢复
tc qdisc del dev eth0 root netem
```

验收只看三点：核心 P99 涨幅 ≤20%、故障到 Open ≤10s、移除延迟后 30s 内自动恢复 Closed。

## 七、线上部署与多副本协同调优

放到 Kubernetes 多副本和网关后面，还要处理状态共享、双层超时和探针误杀三个现实问题。

### 7.1 单机与共享熔断取舍

不少同学会担心：我有 10 个 Pod、20 个 Worker，每个内存熔断器各自独立计数，下游挂了是不是要踩 20 次坑才能全部断开？要不要把状态存进 Redis？

我们的工程结论非常明确：**绝大多数高并发场景不要用 Redis 存熔断状态**。因为多引入一层网络依赖就多一个故障单点，一旦 Redis 自己抖动，全站所有熔断器会同时失灵，这恰恰违背了隔离初衷。

高并发下 20 个 Worker 各自在 1～2 秒内独立完成拉闸，响应速度完全够用；只有单 Worker 每分钟仅一两次调用的极低频接口，才适合改到网关层统一熔断。

### 7.2 网关与服务双层协同

线上通常采用“网关层（Nginx/Envoy）+ 应用层（FastAPI）”双层防护：网关负责最外围的全局超时与异常 Pod 摘除，应用层负责细粒度的业务降级与字段兜底。

这里最常踩的误配是网关超时短于应用超时。比如 Nginx 先在 1 秒时断开返回 504，FastAPI 内部却还在傻傻等待 1.5 秒并消耗 CPU 组装一份已经没人接收的响应。务必保证 `proxy_read_timeout` 大于 BFF 总预算，并对非幂等接口关闭 `proxy_next_upstream`。

```nginx
server {
    location /api/v1/product/ {
        proxy_pass http://bff_backend;
        proxy_connect_timeout 200ms;
        proxy_send_timeout    500ms;
        proxy_read_timeout    2500ms;  # 必须大于 BFF 总预算
        proxy_next_upstream off;       # 防慢接口被网关放大重试
    }
}
```

### 7.3 容器资源与探针配置

存活探针 `/healthz` 必须零外呼毫秒返回；就绪探针 `/readyz` 只检强依赖。若弱依赖熔断把 `/readyz` 打成 503，K8s 会摘流甚至重启本可服务 90% 业务的 Pod。

内网诊断接口 `/internal/resilience` 返回示例：

```json
{
  "service": "product-bff",
  "worker_pid": 42,
  "dependencies": {
    "recommend": {"state": "open", "in_flight": 0, "max_concurrent": 30, "window_fail_rate": 0.78},
    "inventory": {"state": "closed", "in_flight": 6, "max_concurrent": 60, "window_fail_rate": 0.01}
  }
}
```

## 八、六个高频坑与上线前检查清单

最后汇总我们真实踩过的六个坑与发版前必对清单，建议贴进 Code Review 模板。

### 8.1 必须避开的六个高频坑

| 序号 | 高频坑点 | 真实后果 | 修复方案 |
| --- | --- | --- | --- |
| 1 | 全局共用单个 `AsyncClient` | 弱依赖占满连接拖死核心 | 按下游拆独立池与 `Limits` |
| 2 | 只判异常不判慢调用 | 返回 200 但耗时 3s 不熔断 | 慢调用计入失败统计 |
| 3 | 4xx 业务错计入熔断 | 前端传错参触发误拉闸 | 只统计超时、网络、5xx、429、慢 |
| 4 | 用 `async with Semaphore` | 满额后排队堆积协程内存 | 计数器非阻塞快速失败 |
| 5 | `/readyz` 检查弱依赖 | 弱故障导致 Pod 被摘流重启 | 存活零外呼，就绪只检强依赖 |
| 6 | 多层同时配自动重试 | 抖动被放大几十倍打死下游 | 弱禁重试，强读仅外层 1 次 |

### 8.2 上线前逐项检查清单

| 检查项 | 验收标准 | 核对方式 |
| --- | --- | --- |
| 超时预算对齐 | 网关 > BFF 预算 > 下游之和 | 查 Nginx 与 `httpx.Timeout` |
| 连接池隔离 | 按依赖拆分且在 `lifespan` 关闭 | 走读启动代码与压测观察 |
| 舱壁并发封顶 | 满额立即拒绝无长排队 | 延迟压测看 `in_flight` 封顶 |
| 熔断时钟阈值 | 单调时钟，最小样本匹配 5~10s QPS | 单测与预发演练半开恢复 |
| 降级契约完整 | 强写不假成功，弱依赖带 `X-Degraded` | 联调抓包确认前端不白屏 |
| 告警与诊断 | 状态、拒流、降级指标与告警就绪 | 演练验证 1 分钟内触达 |
| 探针解耦 | `/healthz` `/readyz` 无弱依赖调用 | 停弱依赖验证 Pod 不重启 |

慢依赖治理不靠神奇框架，而靠把“时间有上限、资源有边界、失败有去处、状态能看见”落实到每次外部调用。哪怕今天只把弱依赖的连接池和超时拆出来，下次晚高峰故障也会从容得多。
