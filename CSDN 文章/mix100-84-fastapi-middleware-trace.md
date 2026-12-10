# FastAPI 中间件与链路追踪实战：request_id 全链路透传

> 告警只给你一行 500，日志平台回你两百条长得一模一样的记录；真正难的不是打印日志，而是让同一个请求在所有协程、线程与下游服务里都叫同一个名字。

白天压测一切正常，凌晨的告警却像一团乱麻。同一个接口在日志里出现了十几次，却分不清哪几行属于同一次调用；数据库慢查询报了警，DBA 问你这条 SQL 来自哪个请求，你只能回答“大概是订单列表”。

这类问题和框架版本没多大关系，它来自异步运行时的一个基本事实：请求不再独占执行流。本文沿着 FastAPI 的 ASGI 调用链，把 `request_id` 从入站解析、上下文存储、日志注入、下游透传一直做到采样与验收，给出一套能直接抄进项目的实现。

---

## 一、异步服务日志为何无从串联

### 1.1 一条日志只是残骸

凌晨的告警通常只推来一行 `500 Internal Server Error`。你打开日志平台搜这句话，命中的是过去一小时内两百多条完全相同的记录，字段一模一样，肉眼无法区分。

它们来自不同用户、不同接口、不同 Pod，甚至不同代码版本。日志本身没错，错的是它没有被绑定到某一个具体请求上，于是每一行都只是一具没有身份的残骸。

### 1.2 并发把时间戳打散

同步框架里，一个线程从头到尾只服务一个请求，日志天然按时间聚成一簇，前后几行大概率属于同一次调用。

`asyncio` 把前提直接撕掉了：单进程内成百上千个协程在 `await` 处让出执行权，日志交错写入。时间戳只说明先后，不说明归属。

更隐蔽的是线程池。FastAPI 会把同步路由函数甩进 `run_in_threadpool` 执行，而 `ContextVar` 在那条新线程里看不到请求上下文，于是同步 SDK、ORM 慢查询日志集体失忆。

于是你会看到一个典型的割裂现场：业务日志有 rid，SQL 日志没有；协程里能串起来，线程池里全断。这种半截式追踪比完全没有更浪费时间，因为它会让人误以为链路已经打通。

### 1.3 我们真正想要的东西

不需要更花哨的日志格式，只需要给每个请求分配一个稳定标识，并保证这个值在所有下游调用、日志与错误上报里始终一致。

```mermaid
flowchart LR
  C["客户端"] --> G["网关 / Nginx"]
  G --> M["TraceMiddleware"]
  M --> H["路由处理函数"]
  H --> DB[("数据库")]
  H --> X["httpx 下游"]
  H --> B["后台任务"]
  DB --> L["日志 / APM"]
  X --> L
  B --> L
  M --> R["响应头 x-request-id"]
  R --> C
```

图里那条看不见的线，就是本文要落地的东西：一个值，贯穿一次请求从入站到响应的完整生命周期。

---

## 二、ASGI 中间件的实现选型

中间件是唯一能“看见每一个请求”的位置，所以追踪逻辑几乎总落在这一层。选哪种写法，直接决定后面要踩多少坑。

### 2.1 纯 ASGI 的写法

FastAPI 底层是 Starlette，Starlette 底层是 ASGI。纯 ASGI 中间件只是一个满足 `__call__(scope, receive, send)` 签名的可调用对象。

它不新建任务、不缓冲响应体，`send` 拿到的就是原始消息，因此对流式响应与 SSE 天然安全。代价是你要自己处理 `scope["type"]`，也要自己拼响应头。

`scope` 里还保留着 `client`、`path`、`headers` 等原始信息，顺手就能把来源 IP 与路由模板写进日志，不必再依赖框架封装出来的对象。

### 2.2 BaseHTTP 的代价

`BaseHTTPMiddleware` 写起来最舒服，`dispatch` 里 `await call_next(request)` 就完事，还能直接拿到 `Request` 对象。

但它为了把请求与响应对象交给你，额外起了一个 anyio 任务，并包了一层内存流。代价有三：响应体被中转一次；`background` 任务执行时机改变；流式响应下容易撞上 “response already started”。

还有一个常被忽略的细节：它无法在响应开始之后再改响应头，所以回写 rid 的时机必须卡在首字节发出之前，否则只能眼睁睁看着请求头缺失。

### 2.3 三者成本对照

| 实现方式 | 每请求额外开销 | 流式响应安全 | 上下文传播 | 推荐场景 |
| :--- | :--- | :--- | :--- | :--- |
| 纯 ASGI 可调用对象 | 极低，仅一次函数调用 | 安全，直接透传 `send` | 天然正确 | 追踪、限流、指标 |
| `BaseHTTPMiddleware` | 中，额外任务加流包装 | 有风险，需谨慎处理 | 基本正确 | 需要 `Request` 的业务中间件 |
| `@app.middleware("http")` | 同 `BaseHTTPMiddleware` | 同上 | 同上 | 快速原型与轻量校验 |

结论很直白：只做追踪时别用 `BaseHTTPMiddleware`，它给你的便利在追踪场景里几乎用不上，却要付出中转响应的代价。

### 2.4 一个可用的纯 ASGI 实现

要点有三个：入站优先复用上游传来的 `x-request-id`；用 `try/finally` 保证 `reset` 一定执行；在 `http.response.start` 消息里回写响应头。

```python
import uuid
from ctx import request_id_var

class TraceMiddleware:
    def __init__(self, app):
        self.app, self.key = app, b"x-request-id"

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        rid = dict(scope["headers"]).get(self.key)
        rid = rid.decode() if rid else uuid.uuid4().hex[:16]
        token = request_id_var.set(rid)

        async def _send(msg):
            if msg["type"] == "http.response.start":
                msg["headers"].append((b"x-request-id", rid.encode()))
            await send(msg)

        try:
            await self.app(scope, receive, _send)
        finally:
            request_id_var.reset(token)
```

注意 `dict(scope["headers"])` 得到的是 `bytes -> bytes`，取值后要 `decode()` 才能进日志；头部不存在时不能抛异常，否则网关探活会直接炸掉。

---

## 三、contextvars 保上下文

### 3.1 为什么不用线程本地

`threading.local` 绑定的是线程，而协程会在同一个线程里反复切换。用它存请求 ID，等于把所有并发请求的标识写进同一个格子，后写的覆盖先写的。

`ContextVar` 由 `contextvars` 提供，`asyncio` 在创建任务时复制当前上下文，因此每条 `await` 链读到各自的值，互不干扰。

### 3.2 极小的上下文模块

把它单独放进 `ctx.py`，全项目只从这里读写，避免有人另起一套全局字典。

```python
from contextvars import ContextVar

request_id_var: ContextVar[str] = ContextVar("request_id", default="-")
trace_id_var: ContextVar[str] = ContextVar("trace_id", default="-")

def current_request_id() -> str:
    return request_id_var.get()

def current_traceparent() -> str:
    return f"00-{trace_id_var.get()}-{request_id_var.get()}-01"
```

`default="-"` 很重要：后台脚本、健康检查、单元测试里没人 set 过，此时读到的应该是占位符而不是 `LookupError`。

模块里只暴露读取函数，写入只允许中间件与 worker 入口调用。一旦允许业务代码随手 `set`，你迟早会看到某个工具函数为了“让日志好看”覆盖掉真实值，整条链路从此对不上。

### 3.3 线程池的经典失忆

`run_in_threadpool` 只是把函数丢给线程执行，并不负责复制上下文。任何在线程里读 `request_id_var` 的代码都会拿到默认值。

解决办法是在提交前手动拷贝上下文，再用 `ctx.run` 作为入口调用。

```python
from contextvars import copy_context
from starlette.concurrency import run_in_threadpool

ctx = copy_context()          # 拷贝当前协程的上下文
rows = await run_in_threadpool(ctx.run, sync_query, "select 1")
```

同一个坑也存在于部分同步 SDK、`concurrent.futures` 回调与老版本 anyio 的 `to_thread.run_sync`，排查时先怀疑“这里是不是换了线程”。

如果确实改不动调用方，退一步的做法是在线程函数入口手动 `set` 一次，并在 `finally` 里 `reset`。啰嗦，但至少不会漏日志，也比全局字典安全。

### 3.4 用两条并发请求自测

加一个调试接口，直接返回 `current_request_id()`，再用两条并发 `curl` 打过去。

正确结果是：两次返回值不同，且各自与响应头里的 `x-request-id` 一致。如果两次相同，说明上下文被子任务继承或覆盖，问题通常出在自定义的 `create_task` 上。

---

## 四、traceparent 的生成与透传

### 4.1 十六进制的三段结构

W3C Trace Context 把跨服务追踪压缩进一个请求头：`版本-trace_id-parent_id-标志位`。

`00` 是当前版本；`trace_id` 占 32 位十六进制，全局唯一；`parent_id` 占 16 位十六进制，代表当前这一跳；标志位 `01` 表示采样、`00` 表示不采样。

标志位不是采样率，它只表达“上游是否已经决定记录这次链路”。因此子服务不能自作主张改成 `01`，否则会出现父子链路一半有一半无的碎片。

### 4.2 与 OTel 的格式对齐

OpenTelemetry 的 `TraceContextTextMapPropagator` 用的正是这套格式，所以自研中间件只要字段对齐，后续接入 Collector 无需重写逻辑。

推荐策略：优先解析 `traceparent`，缺失时退回 `x-request-id`，两者都没有才新生成，并把新值同时写进响应头。

### 4.3 用手工请求验证

```bash
# 携带 traceparent 与自定义 rid 复现一次调用
curl -s -D - http://127.0.0.1:8000/api/orders/42 \
  -H 'traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01' \
  -H 'x-request-id: bug-20261210-01'
```

响应头应回显 `x-request-id: bug-20261210-01`，日志里也必须是同一个值。两者不一致，说明中间件与日志过滤器读的不是同一个 `ContextVar`。

### 4.4 三个 ID 各管什么

| 标识 | 长度 | 来源 | 主要用途 |
| :--- | :--- | :--- | :--- |
| `trace_id` | 32 位十六进制 | 入口生成或上游传入 | 串联跨服务调用树 |
| `parent_id` | 16 位十六进制 | 每一跳重新生成 | 标记当前 span 的父子关系 |
| `request_id` | 通常 16 位 | 可直接复用 `parent_id` | 人肉检索单次请求 |

别把 `trace_id` 当业务主键写进数据库，它是可观测字段，不是领域标识，采样后还可能整段缺失。

---

## 五、request_id 如何进日志

### 5.1 一个 Filter 就够了

`logging.Filter` 会在每条记录落盘前被调用，可以把 `ContextVar` 里的值塞进 `record.__dict__`，之后格式串就能直接引用 `%(request_id)s`。

过滤器要挂在 handler 或 root logger 上，否则第三方库（httpx、sqlalchemy、uvicorn）的日志不会经过它，你会得到一半有 rid、一半没有的割裂输出。

过滤器内部要足够轻：只做一次 `get()` 和一次字典赋值，不要读配置、不要格式化字符串、更不要发网络请求，它会在每一条日志上被调用。

### 5.2 dictConfig 片段

```yaml
version: 1
disable_existing_loggers: false
formatters:
  json:
    format: >-
      {"ts":"%(asctime)s","lvl":"%(levelname)s",
       "rid":"%(request_id)s","path":"%(name)s","msg":"%(message)s"}
filters:
  ctx:
    (): log_ctx.ContextFilter
handlers:
  out:
    class: logging.StreamHandler
    formatter: json
    filters: [ctx]
loggers:
  uvicorn.access:
    handlers: [out]
    propagate: false
root:
  level: INFO
  handlers: [out]
```

`(): log_ctx.ContextFilter` 是 `dictConfig` 的工厂语法，等价于动态 import 后实例化，比手写 `addFilter` 更适合多环境配置。

### 5.3 JSON 行日志更适合检索

```json
{"ts":"2026-12-10T02:14:07+08:00","lvl":"ERROR","rid":"a3f9c1d2e4b60785","path":"app.api.orders","msg":"upstream timeout","cost_ms":3001}
```

结构化日志的价值在于过滤：在 Loki 或 ES 里按 `rid` 精确匹配，比全文检索“订单列表超时”快一个数量级，也能顺手做按接口的耗时聚合。

### 5.4 访问日志也要带 rid

uvicorn 的 access logger 默认不经过 root，必须像上面那样单独挂 handler 并关闭 `propagate`，否则访问日志永远缺 rid，排查 4xx 时非常难受。

生产上更省事的做法是关闭 access log，改由中间件输出一条包含方法、路径、状态码、耗时与 rid 的汇总行。

---

## 六、下游调用与后台任务延续

### 6.1 httpx 的请求钩子

只要客户端是同一个实例，事件钩子就能给每一次出站请求自动补头，业务代码完全无感。

```python
import httpx
from ctx import current_request_id, current_traceparent

def inject(request: httpx.Request) -> None:
    request.headers["x-request-id"] = current_request_id()
    request.headers["traceparent"] = current_traceparent()

client = httpx.AsyncClient(event_hooks={"request": [inject]}, timeout=5.0)
```

`requests` 用 `Session.hooks["response"]` 或自定义 `AuthBase`，`aiohttp` 用 `trace_configs`，思路完全一致：在发出前统一注入。

### 6.2 数据库语句带上注释

把 rid 写进 SQL 注释，慢查询日志就能直接 grep 到具体请求：`/* rid=a3f9c1d2e4b60785 */ SELECT ...`。

SQLAlchemy 可以在 `execution_options` 里加 `comment`，或直接用事件钩子给 `cursor.execute` 拼前缀，成本极低但排障收益很大。

注释要短，只放 rid 与路由模板即可。把整个 JSON 塞进 SQL 会让慢查询日志膨胀几倍，反而拖慢日志系统的写入。

### 6.3 后台任务必须显式复制

`BackgroundTasks` 在响应返回后才执行，此时请求上下文可能已经 reset，不复制就会丢 rid。

```python
from contextvars import copy_context
from fastapi import BackgroundTasks

def enqueue(bg: BackgroundTasks, fn, *args, **kwargs) -> None:
    ctx = copy_context()
    bg.add_task(ctx.run, fn, *args, **kwargs)

# 调用侧：日志里仍然带着当前请求的 rid
enqueue(background_tasks, write_audit_log, "order_paid", 42)
```

### 6.4 消息队列是天然断点

跨进程之后 `ContextVar` 无法自动传递，必须显式把 rid 写进消息头，消费端在 worker 启动时 `set` 一次。

Celery 用 `headers`，Kafka 用 record headers，RocketMQ 用 user properties；规则只有一条：生产端写、消费端读，别指望框架帮你补。

---

## 七、采样策略与可观测成本

### 7.1 头部采样的取舍

在入口按比例决定是否记录完整链路，一次决策、全程一致，实现简单且开销可控。

缺点是决策时还不知道这次请求会不会出错，低频故障很容易被采样率抹掉，线上排查时最想看的请求恰好没留。

所以头部采样只适合“流量大、故障可复现”的场景，一旦你的问题需要靠个案复盘，就必须换策略。

### 7.2 尾部采样的代价

先全量收集 span，再在 Collector 侧按错误、耗时、特定用户决定保留，命中率最高，但要付出全量传输与缓冲的存储成本。

它的前提是 Collector 能拿到完整 trace，因此应用侧不能提前丢数据；对自建小集群来说，缓冲队列往往比采样算法更容易成为瓶颈。

### 7.3 两种策略的成本对照

| 维度 | 头部采样 | 尾部采样 |
| :--- | :--- | :--- |
| 决策时机 | 请求入口 | 链路结束后 |
| 存储开销 | 低，按比例削减 | 高，需先缓存全量 |
| 异常捕获率 | 依赖概率 | 可做到错误必留 |
| 实现复杂度 | 一个随机数 | 需要 Collector 规则 |
| 适用规模 | 中小流量 | 大流量且故障成本高 |

### 7.4 混合采样的落地建议

工程上通常混用：错误与 5xx 全留，慢于 P99 的请求全留，其余按 5% 到 10% 采样。

同时保留 `request_id` 的完整生成逻辑，即使这次不采样，日志里也要有 rid，否则客户报障时你连一条日志都捞不到。

---

## 八、中间件顺序的隐藏副作用

### 8.1 中间件的洋葱模型

`add_middleware` 是后加的在最外层，请求先穿过最后注册的中间件。顺序排错，追踪就会整段缺失，而且现象非常隐蔽。

判断顺序最简单的办法是打一条启动日志，把 `app.user_middleware` 里的类名按序打印出来，比凭记忆推断可靠得多。

### 8.2 CORS 与预检请求

如果 CORS 在 Trace 外层，`OPTIONS` 预检不会进追踪，这通常可以接受，因为预检没有业务语义。

反过来，若 Trace 在最外而 CORS 在里，预检失败时你会看到大量没有 rid 的 4xx，排查时无从下手；建议 Trace 放最外层，宁可多记几条预检日志。

### 8.3 GZip 与流式响应

GZip 会缓冲响应体再压缩，放在 Trace 内层会让“响应耗时”统计包含压缩时间，从而高估接口本身的延迟。

流式接口更危险：压缩中间件会让 `send` 的分片被合并，SSE 的心跳被吞掉，表现为客户端长时间收不到任何字节。

### 8.4 推荐的注册顺序

| 由外到内 | 中间件 | 理由 |
| :--- | :--- | :--- |
| 1 | Trace | 最先建立上下文，兜住所有异常 |
| 2 | 访问日志与指标 | 能统计到鉴权失败与限流 |
| 3 | CORS | 预检尽早短路，减少下游穿透 |
| 4 | 鉴权与限流 | 拒绝时也带 rid |
| 5 | GZip | 最贴近响应，避免影响计时 |

---

## 九、异常路径也要留下痕迹

### 9.1 全局异常处理器

未捕获异常会走 `ServerErrorMiddleware`，此时响应体是纯文本 500，客户端拿不到 rid，只能来问你。

```python
import logging
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from ctx import current_request_id

log = logging.getLogger("app")
app = FastAPI()

@app.exception_handler(Exception)
async def on_error(request: Request, exc: Exception) -> JSONResponse:
    rid = current_request_id()
    log.exception("unhandled rid=%s path=%s", rid, request.url.path)
    return JSONResponse(
        {"code": 500, "message": "internal error", "request_id": rid},
        status_code=500,
    )
```

把 rid 返回给客户端，是整套方案里性价比最高的一步：用户报错时截图里就有线索。

### 9.2 422 也要带 rid

`RequestValidationError` 需要单独注册处理器，在返回体里附上 `request_id`。参数校验失败往往被前端当成“接口坏了”，没有 rid 就只能靠时间点猜。

处理器要在注册路由之前挂上去，且返回体结构要和正常错误保持同构，否则前端得写两套解析逻辑。

### 9.3 finally 里只做清理

`finally` 里只做 `reset`，不要 `return`、不要 `raise` 新异常，否则会覆盖原始堆栈，日志里只剩一句莫名其妙的包装错误。

---

## 十、六个高频坑与上线清单

### 10.1 六个真实高频坑

1. **用 `BaseHTTPMiddleware` 做追踪**：响应被中转，流式接口出现内容截断或延迟翻倍。
2. **在子任务里直接 `set` 而不复制**：子协程写回的值污染父上下文，导致日志出现“串号”。
3. **过滤器只挂业务 logger**：httpx、sqlalchemy 的日志缺 rid，排查下游问题时断链。
4. **忘记回写响应头**：前端与网关拿不到 rid，跨团队协作时对不上号。
5. **把 rid 拼进 f-string 后缓存**：模块级缓存的字符串不会随上下文变化，日志永远是第一条请求的 ID。
6. **健康检查也生成 rid**：探活流量刷满日志，真正的业务请求被淹没。

这六个坑里，前三个属于配置问题，改一行就能修；后三个属于习惯问题，往往要等一次真实的故障复盘才会被重视。

### 10.2 上线前的核对清单

- [ ] 入站解析 `traceparent`，缺失时回退 `x-request-id`
- [ ] 用纯 ASGI 中间件实现，`try/finally` 保证 `reset`
- [ ] 响应头回写 `x-request-id`，异常响应也带
- [ ] root handler 挂 `ContextFilter`，uvicorn access log 单独配置
- [ ] 线程池与后台任务统一走 `copy_context().run`
- [ ] httpx 客户端统一注入，队列消息头写入 rid
- [ ] 健康检查与静态资源路径排除，避免日志噪音
- [ ] 采样规则覆盖错误与慢请求，保留 rid 生成

### 10.3 一次最小验收

启动服务后连打三条并发请求，检查三件事：响应头 rid 互不相同、日志里同一次请求的所有行 rid 一致、下游服务收到的 `traceparent` 与本服务一致。

三件事都通过，这套追踪才算真的可用；只要有一项对不上，先查线程切换，再查中间件顺序。

回头看，这套方案的成本其实很低：一个中间件、一个上下文模块、一个日志过滤器，加起来不到两百行代码。它换来的却是排障方式的改变——从“按时间猜”变成“按请求查”，这才是链路追踪真正的价值。
