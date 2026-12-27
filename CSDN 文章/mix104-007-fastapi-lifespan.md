# FastAPI 生命周期管理实战：Lifespan 资源初始化与防泄漏

> 上线第三个版本后，我们的订单查询接口每运行 18 小时就会报一次 `Too many connections`，容器内存从 420 MB 一路爬升到 2.8 GB 触发 OOMKill。重启能临时恢复，但日志里没有任何业务异常。最终定位下来，元凶不是 SQL 慢查询，而是两个被遗忘在请求链路里创建的 `httpx.AsyncClient` 实例，以及一个写歪了顺序的关闭钩子。

在早期的 FastAPI 项目里，大家习惯用 `@app.on_event("startup")` 和 `@app.on_event("shutdown")` 拼装启动和清理逻辑。服务小的时候这套写法看起来挺顺手，可一旦接上数据库池、Redis、消息队列和后台协程，状态共享、异常回滚和逆序释放很快就会失控。

这篇文章基于我过去两年在生产环境治理 6 个 FastAPI 微服务的实操经验，完整拆解 Lifespan 的写法规范、连接池预热与逆序关闭、后台任务防泄漏、多 Worker 倍数预算，以及压测与单测里的验证方法。

## 一、弃用旧钩子改用统一生命周期

FastAPI 在 0.93.0 之后基于 Starlette 的 ASGI Lifespan 协议，正式推荐使用 `lifespan` 异步上下文管理器来接管应用全生命周期。官方也已将 `on_event` 标记为弃用，新项目和存量重构都不应该继续往旧钩子里塞代码。

### 1.1 旧事件钩子的三大缺陷

第一个缺陷是启动与关闭逻辑被撕裂在两个独立函数里。我在审查一个老仓库时见过 `startup` 在 `main.py`，而 `shutdown` 藏在 `events.py`，连接池引用靠模块级全局变量传递，改名或新增客户端时经常漏掉清理步骤。

第二个缺陷是异常回滚没有天然边界。如果启动阶段依次初始化 Postgres、Redis 和 Kafka，前两步成功而第三步超时抛错，旧钩子不会自动回滚已经建好的前两个池，进程带着半残连接挂起。

第三个缺陷是类型检查和测试隔离都很脆弱。全局变量在单元测试并发执行时容易相互覆盖，用例 A 关闭了池子，用例 B 接着报 `Event loop is closed`。

| 对比维度 | `@app.on_event` | `lifespan` 上下文 | 影响 |
| --- | --- | --- | --- |
| 代码内聚 | 分散多函数 | `yield` 前后对称 | 减少漏关 |
| 失败回滚 | 靠全局状态 | `AsyncExitStack` | 防残余连接 |
| 对象传递 | 全局变量 | `app.state` 强类型 | 利单测隔离 |
| 子应用组合 | 顺序易乱 | 显式嵌套调用 | 顺序可控 |
| 维护状态 | 已弃用 | 长期主推标准 | 升级无隐患 |

### 1.2 上下文管理器的对称设计

Lifespan 的核心机制非常朴素：`yield` 之前的代码在接收第一个 HTTP 请求前执行，`yield` 之后的代码在服务收到停机信号、停止接收新请求后执行。

```mermaid
flowchart TD
    A["ASGI 启动 lifespan.startup"] --> B["加载配置与环境变量"]
    B --> C["初始化资源池"]
    C --> D["并发预热与探活"]
    D --> E["注册后台任务"]
    E --> F{"全部成功?"}
    F -- "是" --> G["yield 运行期"]
    F -- "否" --> H["逆序回滚并退出"]
    G --> I["SIGTERM 触发 shutdown"]
    I --> J["取消任务并排空"]
    J --> K["逆序关闭连接池"]
    K --> L["刷盘日志并退出"]
```

这种对称结构把资源生命周期压缩到一屏代码里。只要坚持“谁创建、谁压栈、谁释放”的原则，不管后期接入多少外部依赖，审查代码时都能一眼看清有没有成对关闭。

### 1.3 状态隔离与类型安全写法

很多团队换成 `lifespan` 后，仍把连接池直接丢进 `app.state.db = engine`。由于 `State` 本质上是动态属性容器，mypy 和 IDE 都无法推断字段类型，拼写错误要到线上调用才暴露。

我的做法是先定义一个强类型的 `AppResources` dataclass，在 Lifespan 中完成装配后统一挂到 `app.state.resources`，路由层通过依赖函数读取并校验。

```python
from contextlib import asynccontextmanager
from dataclasses import dataclass
from fastapi import FastAPI, Request

@dataclass(slots=True)
class AppResources:
    db: object
    redis: object
    http: object

@asynccontextmanager
async def lifespan(app: FastAPI):
    res = AppResources(build_db(), build_redis(), build_http())
    app.state.resources = res
    try:
        yield
    finally:
        await res.http.aclose()
        await res.redis.aclose()
        await res.db.dispose()

def get_res(req: Request) -> AppResources:
    return req.app.state.resources
```

若使用 Starlette 0.36+，也可 `yield {"resources": res}` 注入 `request.state`。不过跨中间件或单测 stub 时 `app.state` 更直观，团队统一一种约定即可。

## 二、核心资源池的启动与预热策略

把资源放进 `lifespan` 只是第一步，更常见的问题是“初始化写法没错，但流量刚切进来 P99 就飙到 3 秒”。这通常是因为池参数随意照抄默认配置，或者忽略了启动期懒加载带来的冷建连风暴。

### 2.1 数据库与缓存池参数匹配

我们在大促压测中遇过典型反例：接口均值 35 ms，但刚切 50% 流量时前 15 秒错误率冲到 8%。复盘发现异步引擎默认 `pool_size=5`、`max_overflow=10`，网关瞬时打入 180 并发，大批请求排队 30 秒后触发 `QueuePool limit reached`。

反过来，单机盲目设 `pool_size=100`，4 个 Worker 就是 400 条连接，很快打爆数据库上限。合理做法是结合数据库额度、Pod 副本数与 Worker 数反推单 Worker 配额。

Redis 客户端 `redis.asyncio` 也容易踩坑。不设 `socket_timeout`、`socket_connect_timeout` 和 `health_check_interval` 时，网络闪断后的半开连接会一直卡到系统默认超时。

### 2.2 长连接客户端的复用规范

`httpx.AsyncClient` 最容易发生泄漏。若在请求内写 `async with httpx.AsyncClient() as client:`，QPS 过 300 后每次都要做 DNS 与 TLS 握手，端口迅速进入 `TIME_WAIT`。

若忘写 `async with` 只是直接实例化，每次请求都会泄漏连接池与 SSL 上下文。提到 Lifespan 全局单例后，下游 P99 从 140 ms 降到 28 ms，端口复用率接近 99%。

连接多上游时，建议按 SLA 拆池。把 50 ms 风控接口与 5 s 报表导出拆成两个 `AsyncClient`，避免慢接口占满连接数拖累核心交易。

### 2.3 启动期并发预热与失败熔断

仅仅创建 `AsyncEngine` 或 `Redis` 对象并不会真正建立 TCP 连接，大多数客户端都采用懒建连。如果不做预热，配置错密码或安全组未放通的服务也会显示“启动成功”，直到真实用户请求进来才炸掉。

使用 `contextlib.AsyncExitStack` 配合启动期探活，可以同时解决“部分失败自动回滚”和“依赖不可用立即拒绝启动”两个问题。

```python
from contextlib import AsyncExitStack, asynccontextmanager
import httpx
from redis.asyncio import Redis
from sqlalchemy import text
from sqlalchemy.ext.asyncio import create_async_engine

@asynccontextmanager
async def lifespan(app: FastAPI):
    async with AsyncExitStack() as s:
        db = create_async_engine(DB_DSN, pool_size=12, pool_pre_ping=True)
        s.push_async_callback(db.dispose)
        rds = Redis.from_url(REDIS_URL, max_connections=40, socket_timeout=2)
        s.push_async_callback(rds.aclose)
        http = await s.enter_async_context(httpx.AsyncClient(timeout=3.0))
        async with db.connect() as c:
            await c.execute(text("SELECT 1"))
        await rds.ping()
        app.state.resources = AppResources(db, rds, http)
        yield
```

注意 `AsyncExitStack` 内部是严格的 LIFO（后进先出）栈。即使 `redis.ping()` 抛出异常，`engine.dispose()` 也会自动被调用，绝不会留下半套僵尸连接。

## 三、反向依赖顺序与优雅关闭链路

线上发布滚动更新时，如果只做“能启动”而不打磨“怎么关”，每次发版都会伴随一波 502 和 `Connection reset by peer`。在我经手的一个支付网关项目里，把关闭链路理顺后，发版期间 5xx 错误率从 0.42% 直接归零。

### 3.1 停机信号与流量摘除节奏

很多开发者以为容器收到 `SIGTERM` 后，外部流量就已经瞬间切走了。实际上 Kubernetes 的 Endpoints 摘除和 kube-proxy 规则刷新是异步进行的，通常有 2 到 5 秒的传播延迟。

如果 Uvicorn 收到 `SIGTERM` 立刻关闭监听并断开数据库连接，那这 2 到 5 秒内新转进来的请求就会撞上已关闭的连接池，返回 500 或 503。

因此在生产 K8s 配置里，需要配合 `preStop` 钩子先 sleep 5 秒（让流量摘除完），同时把 `terminationGracePeriodSeconds` 设得大于 `preStop + 业务最长排空耗时 + 资源关闭耗时`。

```yaml
spec:
  terminationGracePeriodSeconds: 45
  containers:
    - name: order-api
      lifecycle:
        preStop:
          exec: { command: ["sh", "-c", "sleep 5"] }
      startupProbe:
        httpGet: { path: /health/live, port: 8000 }
        failureThreshold: 12
        periodSeconds: 5
      readinessProbe:
        httpGet: { path: /health/ready, port: 8000 }
        periodSeconds: 5
      livenessProbe:
        httpGet: { path: /health/live, port: 8000 }
        periodSeconds: 10
```

配合 Uvicorn `--timeout-graceful-shutdown 20`，前 5 秒消化在途延迟请求，随后停止接新连接并留 20 秒排空，总耗时远低于 45 秒强杀红线。

### 3.2 逆序释放与超时兜底机制

关闭顺序必须与依赖方向相反。典型依赖链是：后台消费/调度任务 → 对外 HTTP 客户端 → 消息队列 Producer → Redis 缓存 → 数据库连接池 → 日志/遥测 Flush。

如果先把数据库连接池 `dispose()` 掉，再去取消正在写库的后台任务，任务收尾阶段会疯狂抛出 `InterfaceError: connection is closed`，把告警群刷爆，甚至丢失最后一批落库记录。

另外，任何外部资源的 `close()` 或 `flush()` 都不能假设它瞬间完成。对端网络卡死时，一个不设超时的 `await producer.stop()` 会把整个停机过程拖到 K8s 发送 `SIGKILL`。我的习惯是给每一步清理动作套上 `asyncio.wait_for(..., timeout=3.0)`，超时记 Error 日志并继续释放下一个资源。

### 3.3 半开任务与队列排空控制

当 FastAPI 内部承担了异步落库或审计日志内存队列时，停机阶段还要考虑队列里未消费完的条目。我一般采用“双阶段停机”：第一阶段置位 `shutting_down = True`，让就绪探针立刻返回 503 并停止向内存队列写入新数据；第二阶段等待消费者把队列排空，最多等 8 秒，超时再把残余记录结构化输出到 stdout 日志兜底采集。

这里切忌把“无界内存队列”当作可靠消息队列使用。哪怕停机排空写得再细，一旦遇到宿主机断电或 OOM，内存数据依然全丢；关键业务务必直接落库或发往 Kafka/RabbitMQ。

## 四、后台任务管理与取消泄漏排查

在异步服务里，“接口本身没漏，但服务跑两天就越走越慢”的隐形元凶，八成是随手写的 `asyncio.create_task()`。Python 官方文档早就给出过警告，但现实代码库里踩坑率依然居高不下。

### 4.1 强引用集合防垃圾回收

Python 的事件循环对 `create_task()` 创建的任务只保留弱引用。如果业务代码只写了 `asyncio.create_task(send_audit(payload))` 而没保存返回的 `Task` 对象，任务可能在执行到一半时被垃圾回收器悄悄回收，既不完成也不报错。

反过来，如果把所有任务对象无脑 append 进一个 `list` 却从不移除，这个列表就会随着请求量无限膨胀，成为最典型的内存泄漏源。正确姿势是维护一个 `set[asyncio.Task]`，并用 `add_done_callback(tasks.discard)` 在完成时自动摘除。

```python
import asyncio, logging

log = logging.getLogger(__name__)

class TaskRegistry:
    def __init__(self) -> None:
        self._tasks: set[asyncio.Task] = set()

    def spawn(self, coro, name: str) -> asyncio.Task:
        t = asyncio.create_task(coro, name=name)
        self._tasks.add(t)
        t.add_done_callback(self._done)
        return t

    def _done(self, t: asyncio.Task) -> None:
        self._tasks.discard(t)
        if not t.cancelled() and (e := t.exception()):
            log.error("task %s failed: %r", t.get_name(), e)

    async def shutdown(self, timeout: float = 5.0) -> None:
        pending = list(self._tasks)
        for t in pending:
            t.cancel()
        if pending:
            await asyncio.wait(pending, timeout=timeout)
```

同时，`_on_done` 里主动消费 `task.exception()` 还能避免控制台反复刷出 `Task exception was never retrieved` 警告，确保每一条后台报错都进入结构化日志和监控大盘。

### 4.2 屏蔽取消导致的僵尸协程

我曾排查过一个停机永远超时被 `SIGKILL` 的任务，根因是某位同事在循环里写了 `except Exception:` 甚至 `except BaseException:` 后直接 `continue`。在 Python 3.8+ 中 `asyncio.CancelledError` 继承自 `BaseException`，但如果外层捕获了 `BaseException` 或在 `finally` 里又跑了无限重试，取消信号就被吞掉了。

排查这类问题时，原则很明确：业务重试循环只捕获具体异常或 `Exception`；如果确有清理动作必须捕获 `CancelledError`，清理完一定要原样 `raise` 出去。需要保护关键提交步骤时使用 `asyncio.shield`，但记得对内部任务依然保留引用并记录异常。

### 4.3 定时任务与信号量解耦

不少团队把 APScheduler 或自研 `while True: await asyncio.sleep(60)` 轮询任务挂进每个 FastAPI Worker 的 Lifespan。结果 4 个 Worker 乘以 3 个 Pod，同一条定时报表任务被并发触发了 12 次，数据库瞬间被重复聚合压垮。

经验上，**HTTP API 服务与定时任务应物理拆分为独立进程/CronJob**。如果确实需要在 Lifespan 内运行轻量本地循环（例如每 30 秒刷新本地 LRU 配置快照），必须满足“幂等、无跨 Pod 副作用、使用 `asyncio.Event` 替代长时间 `sleep`”三个条件，保证停机时能毫秒级响应 `stop_event.set()`，而不是傻等 60 秒 sleep 结束。

## 五、多进程部署下的资源倍数陷阱

单进程本地调试时一切完美，一上容器用 Gunicorn 或 Uvicorn `--workers 4` 启动，问题就成倍暴露。多进程环境下，Lifespan 会在**每一个 Worker 进程内独立执行一次**。

### 5.1 连接数放大公式与估算

这是一个看似简单却被算错无数次的公式：总外部连接上限 = `Pod 副本数 × 每 Pod Worker 数 × 单 Worker (pool_size + max_overflow)`。再加上滚动发布时 `maxSurge` 带来的临时 Pod，峰值连接数还要再乘以 1.25 到 1.5。

```text
PG max_connections=500（预留 100，可用 400）
6 Pod × 4 Worker，maxSurge=2 → 峰值 32 Worker

若设 pool=10, overflow=10 → 32×20 = 640（打爆）
反推 400 / 32 = 12.5 → 设 pool=8, overflow=4
峰值 32×12 = 384 <= 400，稳态 24×8 = 192
```

当微服务副本数超过 20 个、或者 Worker 总数突破 60 个时，单纯调小 `pool_size` 也会导致单 Worker 抗不住突发毛刺。此时正确架构是引入 PgBouncer 等中间连接池，或者改用异步 I/O + 少 Worker 多副本策略（例如每 Pod 1～2 个 Worker 配 1 vCPU，把扩容粒度交给 K8s HPA）。

| 部署规模 | Worker/Pod | 单 Worker DB 池 | PgBouncer | 说明 |
| --- | --- | --- | --- | --- |
| 小型 2～3 Pod | 2～4 | `pool=8, over=4` | 否 | 留 20% 余量 |
| 中型 4～10 Pod | 2 | `pool=6, over=4` | 按峰值 | 控稳态连接 |
| 大型 10+ Pod | 1～2 | `pool=4, over=2` | 推荐 | 事务模式复用 |
| 批处理任务 | 按核数 | 独立配额 | 是 | 与在线隔离 |

### 5.2 禁用预加载避免句柄损坏

如果使用 Gunicorn 管理 Uvicorn Worker，**绝对不要**在使用 Lifespan 初始化连接池的同时开启 `--preload` 并把连接对象放进模块全局。`--preload` 会在主进程 `fork()` 之前导入模块，子进程共享同一个底层 socket 文件描述符，轻则报错 `SSL SYSCALL error: Bad file descriptor`，重则数据包交错污染。

安全做法是禁用 `--preload`（或严格确保模块 import 阶段只做纯配置读取，一切网络连接、线程池、加密上下文、后台任务都在 Lifespan 运行时按进程独立创建）。此外，若项目里用到了 `aiohttp` 或 `gRPC` async channel，它们对 `fork` 同样极度敏感，更应严格遵循“延迟至 Lifespan 内实例化”。

### 5.3 就绪探针与启动宽限期

Lifespan 启动期间如果加载了本地 ML 模型（例如 4 秒）并预热连接池（2 秒），总启动时间约 6 秒。此时如果把 `livenessProbe` 的 `initialDelaySeconds` 配得太短，容器会在预热到一半时被判定不健康反复重启，形成死亡循环。

推荐拆开 `startupProbe`、`livenessProbe` 和 `readinessProbe`：`/health/live` 只返回进程存活（绝不查 DB，防止数据库抖动引发全集群雪崩重启）；`/health/ready` 检查 `shutting_down` 标记及关键依赖的轻量缓存状态，供负载均衡决策摘流。

```json
{
  "status": "ready",
  "shutting_down": false,
  "uptime_seconds": 14823,
  "pools": {
    "db": { "size": 8, "checked_out": 2, "overflow": 0 },
    "redis": { "in_use": 3, "available": 37 },
    "bg_tasks": { "active": 4, "max_seen": 19 }
  }
}
```

把池使用率顺带暴露在受内网保护的 `/health/ready` 或 Prometheus `/metrics` 端点上，排障时不用进容器就能一眼判断连接池是否见底。

## 六、常见泄漏诊断与压测验证法

“我感觉代码没漏”没有任何说服力，所有 Lifespan 改造最终都要落到可量化的压测曲线和自动化测试里。

### 6.1 句柄与内存曲线判读

定位资源泄漏时，我通常直接盯四条指标：进程 RSS 内存、打开的文件描述符（fd）数量、TCP `ESTABLISHED` / `TIME_WAIT` 连接数，以及 `asyncio.all_tasks()` 活跃任务数。

如果压测 10 分钟内这四个指标呈**单调递增**且停止压测 2 分钟后不回落到基线 ±5% 范围内，基本可以判定存在泄漏。下面是一组在容器或宿主机内快速抓取现场快照的命令。

```bash
# 查看 uvicorn 进程 fd 数与上限
PID=$(pgrep -f "uvicorn" | head -n 1)
echo "open_fd=$(ls /proc/$PID/fd | wc -l)"
grep "Max open files" /proc/$PID/limits
# 统计 TCP 状态分布（关注 CLOSE_WAIT）
ss -tan | awk 'NR>1 {c[$1]++} END {for (s in c) print s, c[s]}'
ls -l /proc/$PID/fd | grep -c "socket:"
```

尤其要警惕 `CLOSE_WAIT` 堆积：它说明对端已经发了 FIN 断开连接，但我们的 Python 进程没有调用 `close()` / `aclose()`，是连接泄漏最直接的铁证。

### 6.2 压测前后的资源基线对比

| 指标 | 基线 | 峰值 500 RPS | 停压 2 分钟后 | 泄漏信号 |
| --- | --- | --- | --- | --- |
| RSS 内存 | 180 MB | 260～320 MB | ≤ 230 MB | 阶梯抬升不回落 |
| Open FD | 42 | 120～160 | ≤ 55 | 逼近 1024 上限 |
| `CLOSE_WAIT` | 0 | 0～2 | 0 | 持续增长停留 |
| Active Tasks | 3 | 80～150 | 3 | 停压仍剩数十个 |
| `checked_out` | 0 | 6～10 | 0 | 长期不归零 |

每次发版前做一轮“3 分钟预热 + 10 分钟压测 + 2 分钟冷却”的对比，再结合 `tracemalloc` 对比前后快照 Top 10 分配行号，基本能在测试环境拦掉 90% 以上的泄漏。

### 6.3 单测中触发完整生命周期

另一个高频盲区是单元测试里漏触发 Lifespan。直接使用 `httpx.AsyncClient(transport=ASGITransport(app=app))` 并不会自动运行 `lifespan` 上下文，很多测试因此报错 `AttributeError: 'State' object has no attribute 'resources'`，于是开发者又把代码退回懒加载或全局变量。

正确做法是使用 `asgi-lifespan` 的 `LifespanManager` 包裹 `app`，并在测试收尾断言后台任务数与连接池占用已归零。

```python
import pytest
from asgi_lifespan import LifespanManager
from httpx import ASGITransport, AsyncClient
from app.main import app

@pytest.mark.asyncio
async def test_lifespan_lifecycle():
    async with LifespanManager(app, startup_timeout=10, shutdown_timeout=10):
        t = ASGITransport(app=app)
        async with AsyncClient(transport=t, base_url="http://test") as ac:
            r = await ac.get("/health/ready")
            assert r.status_code == 200
            assert r.json()["pools"]["db"]["overflow"] == 0
    assert app.state.resources.http.is_closed is True
```

同步测试场景下，使用 `with TestClient(app) as client:` 上下文语法同样会完整触发启动与关闭；但千万不要写成 `client = TestClient(app)` 直接调用 `client.get()`，不进 `with` 语句 Lifespan 是不会跑的。

## 七、真实复盘汇总：六个高频坑

下面这六个坑都是我和团队在真实线上事故或灰度压测里亲手踩出来的，按排查频率整理如下，对照自查能省下不少通宵时间。

| # | 高频坑 | 线上现象 | 根因 | 修复方案 |
| --- | --- | --- | --- | --- |
| 1 | 请求内建 `AsyncClient` | 端口耗尽、内存涨 | 反复建销毁 TLS 池 | Lifespan 单例并 `aclose()` |
| 2 | 启动半成功未回滚 | 故障后残余连接 | 初始化未压栈 | 用 `AsyncExitStack` 回滚 |
| 3 | 关闭顺序搞反 | `connection is closed` | 先关 DB 再停任务 | 先摘流停任务，逆序关池 |
| 4 | 吞 `CancelledError` | 停机卡到 `SIGKILL` | 捕获 `BaseException` | 只捕 `Exception` 并 re-raise |
| 5 | `--preload` 配全局池 | `Bad file descriptor` | `fork()` 共享 fd | 禁用 `--preload` 延迟创建 |
| 6 | 定时循环进每 Worker | 重复执行 N×M 次 | 每 Worker 跑 Lifespan | 拆 CronJob 或加分布式锁 |

回顾这些事故，其实没有哪一个是高深理论问题，几乎都源于对“异步对象所有权”和“进程生命周期边界”的忽略。把资源创建、引用持有、超时控制和逆序销毁写进统一规范后，这类故障基本就绝迹了。

## 八、发布前必看：上线前检查清单

每次新建 FastAPI 服务或进行 Lifespan 重构后，建议在合入主干前逐项打勾验收：

- [ ] **入口统一**：清除 `@app.on_event`，所有资源收敛于 `lifespan`。
- [ ] **异常回滚**：使用 `AsyncExitStack`，启动半失败时已建连接可释放。
- [ ] **客户端复用**：无请求级 `AsyncClient` / `Redis` / `Engine` 创建。
- [ ] **池配额验算**：`峰值 Pod × Worker × (pool+overflow) ≤ DB 上限`。
- [ ] **超时齐全**：connect/read 超时与停机 `close()` 超时均已配置。
- [ ] **停机链路**：配 `preStop: sleep 5` 与足够的优雅退出宽限期。
- [ ] **任务管理**：`create_task` 接入强引用集合，不吞 `CancelledError`。
- [ ] **探针分离**：`/health/live` 不查 DB，`/health/ready` 感知停机状态。
- [ ] **进程安全**：禁用危险 `--preload`，import 期无网络连接。
- [ ] **闭环验证**：单测用 `LifespanManager`，压测冷却后指标回基线。

Lifespan 管理的核心不是把代码搬进一个新装饰器，而是给进程里的每一份外部连接、每一个后台协程和每一条停机路径建立清晰的契约。只要把这十项检查落到日常代码评审和 CI 里，FastAPI 服务就能在长时间高并发下保持平直的内存曲线与零 5xx 发版体验。
