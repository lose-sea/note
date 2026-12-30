# FastAPI 流式响应断连感知解析：客户端取消检测与资源回收

> 在模型令牌流式输出、服务端事件推送（SSE）和大文件分片导出场景中，HTTP 连接常持续数十秒至数十分钟。若客户端中途取消而服务端未及时回收计算与句柄，极易耗尽上游连接池与工作线程。本文基于 ASGI 协议、Starlette 调度机制与代理链路，系统解析断连感知原理与资源回收实践。

## 一、流式响应断连感知的底层链路机制

流式响应的取消并非单一框架层的局部动作，而是贯穿传输层套接字、ASGI 服务器、Web 框架调度器与应用生成器的完整信号链。明确各层边界，才能准确定位断连信号受阻的环节。

### 1.1 ASGI 协议断连事件定义

FastAPI 底层基于 Starlette，遵循 ASGI 规范。在 HTTP 请求周期内，服务器向应用提供 `scope`、`receive` 与 `send` 三个核心接口。

请求体读取结束后，`receive` 协程仍持续监听连接状态。一旦服务器检测到对端关闭套接字或重置流，便通过 `receive()` 投递 `{"type": "http.disconnect"}` 事件。

应用层则通过 `send()` 分片发送 `http.response.body` 消息，在非末片设置 `more_body=True`。若通道已断开，后续写操作同样会向上反馈传输异常。

### 1.2 框架层双任务并发调度

Starlette 的 `StreamingResponse.__call__` 借助 `anyio.create_task_group()` 创建结构化并发任务组，同时运行两条协程。

一条协程执行 `stream_response(send)`，迭代 `body_iterator` 并写出分片；另一条执行 `listen_for_disconnect(receive)`，等待 `http.disconnect` 到达。

两条协程均包裹在统一取消封装内。只要任意一侧先结束，任务组立即触发 `cancel_scope.cancel()`，中断另一侧协程，从而实现流式输出与断连监听的实时联动。

```mermaid
flowchart TD
    A["客户端取消或断开连接"] --> B["反向代理转发 FIN 或 RST"]
    B --> C["Uvicorn 触发断连回调"]
    C --> D["ASGI receive 投递 http.disconnect"]
    D --> E["listen_for_disconnect 退出"]
    E --> F["AnyIO 触发 cancel_scope.cancel"]
    F --> G["stream_response 收到 CancelledError"]
    G --> H["生成器执行 finally 回收资源"]
```

### 1.3 客户端取消引发的泄露风险

若流式接口缺少取消感知与确定性清理，客户端离开后后端任务仍会持续空跑。典型泄露对象包括上游 HTTP 长连接、数据库服务端游标、文件描述符、推理引擎显存槽位与内存队列。

此外，同步线程池包装器或非流式中间件可能阻断或延迟取消信号传递。设计流式接口时，必须把应用代码、框架中间件与外围代理纳入同一链路统筹评估。

## 二、协议层与服务器层的断连信号传递

ASGI 应用能否及时收到 `http.disconnect`，取决于传输协议语义与服务器事件循环的底层状态机。

### 2.1 不同协议版本的断连信号

在 HTTP/1.1 中，请求与 TCP 连接强绑定。客户端取消流式读取时，需主动关闭 TCP 连接并发送 `FIN` 或 `RST` 报文。

若客户端仅停止读取接收缓冲而未关闭套接字（静默半开连接），内核在写缓冲填满前无法感知异常，服务端只能依赖写超时或应用层心跳探活。

在 HTTP/2 中，单条 TCP 连接复用多条逻辑流。客户端取消单路流只需发送对应 Stream ID 的 `RST_STREAM` 帧，不影响同连接其他请求，服务端能以更低开销精准识别取消。

### 2.2 服务层连接状态机流转

以 Uvicorn 为例，底层 `H11Protocol` 或 `HttpToolsProtocol` 会监听传输层的 `eof_received` 与 `connection_lost` 回调。内核通过 `epoll` 或 `kqueue` 通知对端关闭后，协议对象立即标记当前周期为断连。

随后，Uvicorn 唤醒挂起在 `receive()` 上的等待事件，使 `await receive()` 返回 `http.disconnect`。整个过程完全在事件循环内完成，无需轮询。

需要注意的是，Starlette 的 `BaseHTTPMiddleware` 会在服务器与路由间插入内存流管道缓冲响应体，容易延迟断连信号向内层传导。生产级流式路由应优先采用纯 ASGI 中间件。

### 2.3 断连延迟与占用的推导

借助排队论利特尔法则（`L = λ × W`）可量化断连回收对并发槽位的影响。以下数值均为用于推导演示的假设输入，不代表特定线上系统的观测结果。

假设接口请求到达率 `λ = 20 req/s`，完整流耗时 `T_full = 30 s`，比例 `p = 0.4` 的客户端在 `T_abort = 3 s` 时取消：

- **具备即时回收**：平均资源占用时长 `W_cancel = 0.6 × 30 + 0.4 × 3 = 19.2 s`，平均并发槽位 `L_cancel = 20 × 19.2 = 384`。
- **缺失断连回收**：所有请求均占满 `W_leak = 30 s`，平均并发槽位 `L_leak = 20 × 30 = 600`，相比即时回收高出 `56.25%`。

若假设输入调整为高取消率场景（`λ = 10 req/s`，`T_full = 60 s`，`p = 0.7`，`T_abort = 2 s`），即时回收下并发槽位为 `194`，而缺失回收时高达 `600`，资源占用扩大至 3 倍以上。

| 维度 | HTTP/1.1 取消机制 | HTTP/2 取消机制 | 客户端静默挂起 |
| --- | --- | --- | --- |
| 传输层信号 | TCP `FIN` 或 `RST` | 单流 `RST_STREAM` 帧 | 无显式关闭报文 |
| 连接复用影响 | 整条 TCP 连接关闭 | 其他逻辑流不受影响 | 连接保持至超时 |
| ASGI 感知触发 | 读关闭回调投递断连 | 流重置回调投递断连 | 写缓冲满或心跳失败 |
| 典型缓解手段 | 关闭代理缓冲与忽略中止 | 启用代理 HTTP/2 透传 | 周期发送 SSE 注释心跳 |

## 三、基于异步生成器的取消与清理模式

在 FastAPI 中，异步生成器是与 `StreamingResponse` 配合最直接的载体。正确处理其中的取消异常与清理作用域，是避免泄露的关键。

### 3.1 取消异常触发与清理语义

当任务组取消 `stream_response` 时，若异步生成器正挂起在内部 `await` 点，该位置会直接抛出 `asyncio.CancelledError`。

在 Python 3.8 及以上版本中，`asyncio.CancelledError` 继承自 `BaseException`，常规 `except Exception:` 不会误捕它，而 `finally:` 块会在异常传播过程中执行。

若需在断连时写日志或上报指标，可显式捕获 `asyncio.CancelledError` 并在记录后重新 `raise`，切勿静默吞掉异常导致协程滞留。

### 3.2 显式轮询与被动取消对比

部分代码会在生成器内循环调用 `await request.is_disconnected()`。但在 `StreamingResponse` 场景下，框架已启动 `listen_for_disconnect(receive)`，两者同时读取 ASGI `receive` 通道会引发竞争且逻辑冗余。

| 检测机制 | 触发原理 | 适用场景 | 主要局限 |
| --- | --- | --- | --- |
| `StreamingResponse` 自动取消 | 任务组监听 `http.disconnect` 并取消发送 | 标准异步生成器流式接口 | 停在 `yield` 时依赖关闭时机 |
| `request.is_disconnected()` | 主动查询缓存并探测 `receive` | 非 `StreamingResponse` 长轮询 | 与 `StreamingResponse` 混用存在竞争 |
| `anyio.CancelScope` 显式管理 | 结构化并发作用域统一取消子任务 | 多路聚合流与上游竞速 | 清理阶段必须显式屏蔽取消 |
| 原始 ASGI `receive` 监听 | 自定义 ASGI 应用消费事件字典 | 底层中间件与自研协议 | 脱离路由依赖注入体系 |

### 3.3 清理块中的屏蔽与超时

Starlette 使用 AnyIO 任务组管理取消状态。一旦外层 `cancel_scope.cancel()` 生效，该作用域会持续处于已取消状态。

此时若在 `finally:` 块内直接 `await` 异步释放操作（如关闭上游连接或回滚事务），这些调用会立刻再次抛出 `CancelledError`，导致清理中途失败。

标准解法是在 `finally:` 中使用带超时上限的屏蔽作用域 `anyio.move_on_after(seconds, shield=True)`，既阻隔外层取消信号，又防止清理自身无限挂起。

```python
import asyncio
import anyio
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

async def token_stream(task_id: str):
    try:
        for idx in range(100):
            await asyncio.sleep(0.5)
            yield f"data: {task_id}-{idx}\n\n"
    except asyncio.CancelledError:
        print(f"cancelled: {task_id}")
        raise
    finally:
        with anyio.move_on_after(2.0, shield=True):
            await asyncio.sleep(0.05)
            print(f"released: {task_id}")

@app.get("/stream/{task_id}")
async def stream_endpoint(task_id: str):
    return StreamingResponse(
        token_stream(task_id),
        media_type="text/event-stream",
    )
```

补充一点：若取消恰好发生在 `await send(...)` 阶段，生成器正停留在 `yield` 处，需等到外部调用 `aclose()` 或垃圾回收时才会抛出 `GeneratorExit`。对持有高价值外部句柄的场景，建议结合 `contextlib.aclosing` 或上下文栈显式托管关闭时机。

## 四、慢速上游阻塞场景的主动断连探测

当流式数据源自长思维链模型、慢速消息队列或跨区检索接口时，生成器可能长时间无分片产出，断连检测需要额外配合心跳与上下文管理。

### 4.1 生成器挂起导致取消失效

只要上游完全采用异步非阻塞 I/O（如 `httpx.AsyncClient`、`asyncpg`），客户端发出 TCP 关闭后，`listen_for_disconnect` 仍能立即向挂起中的 `await` 注入取消异常。

但在两类情况下被动取消会失灵：一是客户端静默断网未发送 `FIN/RST`，服务端长期无数据写出从而无法触发写失败；二是在异步协程内误用同步阻塞网络库，锁死事件循环使断连监听协程无法获得调度。

### 4.2 慢速队列的心跳探活模式

针对长时间等待上游事件的 SSE 路由，可通过 `asyncio.wait_for` 设置等待超时，超时后发送以冒号开头的 SSE 注释帧（`: keepalive\n\n`）。标准客户端会忽略注释帧，但底层写出动作可促使内核与代理及时发现死连接。

```python
import asyncio
import anyio

async def queue_sse_stream(queue: asyncio.Queue[str | None]):
    try:
        while True:
            try:
                item = await asyncio.wait_for(queue.get(), timeout=15.0)
            except asyncio.TimeoutError:
                yield ": keepalive\n\n"
                continue
            if item is None:
                break
            yield f"data: {item}\n\n"
    except asyncio.CancelledError:
        raise
    finally:
        with anyio.move_on_after(1.5, shield=True):
            await asyncio.sleep(0)
```

若接口采用非 `StreamingResponse` 的自定义长轮询，则可将“上游等待任务”与“断连监听任务”放入 `asyncio.wait(..., return_when=asyncio.FIRST_COMPLETED)` 中竞速，断连胜出后立即取消上游任务并等待其收尾。

### 4.3 流式代理与上下文栈协同

在网关或 AI 代理服务中，常见错误是在路由函数内用 `async with client.stream(...)` 打开上游流后直接返回 `StreamingResponse`，导致响应体尚未迭代就被上下文提前关闭；若手动打开却漏关，则会在断连时造成连接泄露。

使用 `contextlib.AsyncExitStack` 可实现两段式托管：先在路由层打开流并校验状态码，失败则立刻 `aclose()`；校验通过后将 `stack` 移交至内部生成器，由 `finally` 块在结束或取消时统一关闭上游流。

```python
from contextlib import AsyncExitStack
import anyio, httpx
from fastapi import FastAPI, HTTPException
from fastapi.responses import StreamingResponse

app = FastAPI()
client = httpx.AsyncClient(timeout=30.0)

@app.get("/proxy")
async def proxy(url: str):
    stack = AsyncExitStack()
    resp = await stack.enter_async_context(client.stream("GET", url))
    if resp.status_code >= 400:
        await stack.aclose()
        raise HTTPException(status_code=resp.status_code)

    async def body():
        try:
            async for chunk in resp.aiter_bytes(4096):
                yield chunk
        finally:
            with anyio.move_on_after(2.0, shield=True):
                await stack.aclose()

    return StreamingResponse(body(), media_type="text/event-stream")
```

## 五、同步生成器与线程池任务的取消困境

在集成传统同步 SDK（如阻塞式数据库驱动、同步对象存储或压缩库）时，常会将普通同步生成器传入 `StreamingResponse`，这会引入独特的取消盲区。

### 5.1 线程池迭代为何难强制取消

Starlette 识别到同步迭代器后，会通过 `iterate_in_threadpool` 将每次 `next(iterator)` 提交给 `anyio.to_thread.run_sync` 执行，以避免阻塞事件循环。

客户端断开后，事件循环侧的协程会被取消，但 Python 操作系统线程无法从外部安全强杀。正在执行阻塞 I/O 的工作线程只能继续跑完当前这一次 `next()` 调用。

AnyIO 默认线程池容量为 40。若单次 `next()` 阻塞数十秒，高频断连重试会迅速耗尽全部工作线程，波及同进程内其他同步依赖与文件操作。

### 5.2 基于共享标志的协作中断

短期无法替换为异步驱动时，应将长时间阻塞拆分为短超时分片，并通过 `threading.Event` 在异步包装层与工作线程之间建立协作中断，同时在 `finally` 中显式关闭同步生成器。

```python
import asyncio, threading, anyio

def sync_producer(stop_ev: threading.Event):
    idx = 0
    try:
        while idx < 50 and not stop_ev.is_set():
            if stop_ev.wait(0.5):
                break
            yield f"chunk-{idx}\n".encode()
            idx += 1
    finally:
        print(f"closed: {idx}")

async def bridged_stream():
    stop_ev = threading.Event()
    gen = sync_producer(stop_ev)
    try:
        while (chunk := await anyio.to_thread.run_sync(next, gen, None)):
            yield chunk
    except asyncio.CancelledError:
        stop_ev.set()
        raise
    finally:
        stop_ev.set()
        with anyio.move_on_after(2.0, shield=True):
            await anyio.to_thread.run_sync(gen.close)
```

在 `finally` 块中通过线程池调用 `gen.close()` 十分关键：即便同步线程刚产出分片就遭遇取消，显式关闭仍能确保同步侧清理逻辑即刻触发。

### 5.3 队列桥接与背压控制思路

当同步数据源以回调推送而非生成器暴露时，可引入有界线程安全队列（`queue.Queue(maxsize=N)`）作为缓冲边界。

客户端读取变慢或断开后，队列写满会迫使生产者在 `put(..., timeout=0.5)` 超时并检查 `stop_ev`，既实现天然背压，又防止数据在内存中无限堆积。

## 六、上游连接池与文件句柄资源回收方案

断连感知的最终目标是后端资源的确定性归还。不同外部组件对连接中止的语义存在差异，仅退出生成器往往不够。

### 6.1 数据库游标与连接归还

大批量流式导出常在数据库事务内开启服务端游标，按批 `fetchmany` 输出为 CSV 或 NDJSON。由于流式响应在路由返回后才开始迭代，将数据库会话与游标的生命周期直接绑定在异步生成器内部管理，比依赖隐式请求级依赖退出顺序更为稳妥。

使用 `asyncpg` 等原生异步驱动时，取消挂起中的查询会向数据库发送查询取消请求。清理块内务必完成游标关闭、事务回滚与连接归还，防止遗留 `idle in transaction` 连接阻塞表锁与后台清理进程。

### 6.2 推理会话与后台任务治理

对于 vLLM 等流式推理引擎，只有当 FastAPI 真正关闭上游 HTTP 流连接时，服务端才会感知写失败并释放对应的 KV Cache 与调度槽位。因此必须确保上游流对象被显式 `aclose()`。

此外，Starlette 的 `StreamingResponse.__call__` 在任务组受控取消后仍会执行挂载的 `BackgroundTasks`。若后台任务承担计费、状态完结或通知职责，必须通过共享状态对象区分“完整发送”与“中途取消”。

```python
import asyncio, anyio
from fastapi import BackgroundTasks, FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

async def audit(tid: str, st: dict):
    tag = "done" if st["done"] else "aborted"
    print(f"audit={tid} status={tag} n={st['n']}")

@app.get("/export/{tid}")
async def export(tid: str, bg: BackgroundTasks):
    st = {"done": False, "n": 0}
    async def rows():
        try:
            for i in range(20):
                await asyncio.sleep(0.2)
                st["n"] += 1
                yield f"row-{i}\n"
            st["done"] = True
        finally:
            with anyio.move_on_after(1.0, shield=True):
                await asyncio.sleep(0)
    bg.add_task(audit, tid, st)
    return StreamingResponse(rows(), media_type="text/plain")
```

观测层面建议暴露两类指标：活跃流数量 Gauge（进入 `+1`，`finally` 时 `-1`）与终止原因 Counter（按 `completed`、`cancelled`、`error` 分类）。若活跃流 Gauge 持续攀升且不回落，即可提前预警清理泄露。

## 七、反向代理与容器编排对断连传递的影响

即使应用代码完整实现了取消清理，前置代理或编排层的默认配置仍可能吞并断连信号，导致上游应用毫不知情。

### 7.1 代理缓冲吞并断连的成因

Nginx 默认开启 `proxy_buffering on`，会先将上游响应攒入代理内存再按客户端速度下发。在流式场景下，这不仅增加首字节与分片延迟，还会削弱客户端关闭与上游连接之间的即时联动。

更隐蔽的风险来自 `proxy_ignore_client_abort`。若历史配置模板将其设为 `on`，Nginx 在客户端断连后会刻意忽略中止信号并维持上游连接，使 FastAPI 永远无法提前收到 `http.disconnect`。

### 7.2 反向代理透传参数配置

面向流式接口的代理配置应明确关闭缓冲、禁用忽略客户端中止、使用 HTTP/1.1 并清空 `Connection` 头，同时结合业务最大时长配置读超时。FastAPI 响应头也可附加 `X-Accel-Buffering: no` 与 `Cache-Control: no-cache` 作为双重保障。

```nginx
location /api/stream/ {
    proxy_pass http://fastapi_upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;

    # 关闭缓冲并向后端透传客户端断连
    proxy_buffering off;
    proxy_cache off;
    proxy_ignore_client_abort off;
    chunked_transfer_encoding on;

    proxy_read_timeout 300s;
    proxy_send_timeout 300s;
}
```

下表汇总了反向代理与运行时中直接影响流式断连感知与资源排空的核心参数。

| 组件层 | 参数或选项 | 推荐配置 | 作用机制 |
| --- | --- | --- | --- |
| Nginx | `proxy_buffering` | `off` | 禁用分片攒批，实时暴露写状态 |
| Nginx | `proxy_ignore_client_abort` | `off` | 客户端断开时同步关闭上游 TCP 连接 |
| Nginx | `proxy_read_timeout` | 大于心跳间隔或单流上限 | 避免流式静默期被代理误杀 |
| Uvicorn | `--timeout-graceful-shutdown` | 按业务排空时长设定（如 `30`） | 控制停机阶段等待活跃流收尾上限 |
| Kubernetes | `terminationGracePeriodSeconds` | 大于 `preStop` 与优雅停机之和 | 防止 `SIGKILL` 打断 `finally` 清理 |

### 7.3 优雅停机与宽限期协同

滚动发布触发 `SIGTERM` 时，Uvicorn 会停止接收新连接，但未结束的长连接流会一直阻塞进程退出直至超时强杀。

应在 FastAPI 的 `lifespan` 中维护全局 `shutdown_event = asyncio.Event()`。停机阶段置位该事件后，活跃流主动发送收尾帧并退出，再配合 `preStop` 等待流量摘除与宽限期配置，确保清理块完整执行。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapi-stream-svc
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: app
          image: registry.example.com/fastapi-stream:1.0.0
          args:
            - uvicorn
            - main:app
            - --host=0.0.0.0
            - --port=8000
            - --timeout-graceful-shutdown=30
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]
```

上述配置中 `preStop` 休眠 5 秒等待负载均衡摘除节点，Uvicorn 最多等待 30 秒排空活跃流，合计 35 秒小于 `terminationGracePeriodSeconds` 的 45 秒，为资源回收留出安全余量。

## 八、可复现验证方案与生产上线检查清单

流式断连行为受运行时版本、中间件与网关配置共同影响，上线前应通过可复现的中断测试进行端到端核验。

### 8.1 本地最小可复现验证步骤

本地可分“直连 Uvicorn”与“经由 Nginx 代理”两步验证。利用 `curl` 的 `--no-buffer` 与 `--max-time` 参数模拟客户端在接收部分分片后主动断开连接，并观察服务端日志与连接池状态。

```bash
# 1. 启动 FastAPI 流式服务
uvicorn main:app --host 127.0.0.1 --port 8000 --log-level info

# 2. 直连模拟客户端 2 秒后强制取消
curl -i --no-buffer --max-time 2 \
  http://127.0.0.1:8000/stream/demo-001

# 3. 经由代理链路验证响应头与断连透传
curl -sS -D - --no-buffer --max-time 2 \
  http://127.0.0.1:8080/api/stream/demo-001
```

核验时重点关注三项现象：第一，客户端超时退出后，服务端日志应立刻打印取消与资源释放记录；第二，存在上游代理目标时，上游应同步收到断连而中止计算；第三，连续执行多轮并发中断后，文件描述符数与连接池活跃数应稳定回落。

### 8.2 核心技术要点客观总结

1. **框架原生双任务机制**：Starlette `StreamingResponse` 通过 AnyIO 任务组并行执行流输出与 `http.disconnect` 监听，标准异步生成器无需再调用 `request.is_disconnected()`，避免竞争 `receive` 通道。
2. **清理阶段必须屏蔽取消**：处于已取消的 AnyIO 作用域时，直接 `await` 清理逻辑会二次触发 `CancelledError`，应使用 `anyio.move_on_after(..., shield=True)` 设定有限清理窗口。
3. **同步生成器需协作中断**：线程池中的阻塞 `next()` 无法被强制打断，必须通过 `threading.Event`、短超时轮询与显式 `gen.close()` 防止耗尽默认工作线程池。
4. **上下游与后台任务协同**：代理上游流应使用 `AsyncExitStack` 统一管理关闭时机；`BackgroundTasks` 在客户端断连后仍会运行，需通过状态字段隔离未完成请求。
5. **全链路配置决定可达性**：代理层须关闭缓冲并启用断连透传，编排层须协同配置 `preStop`、优雅停机超时与终止宽限期，确保断连与停机两种中断场景均能安全回收。

### 8.3 生产环境上线核查清单

- **异步与异常规范**：确认流式路由采用原生异步生成器，不存在阻塞事件循环的同步调用；`except asyncio.CancelledError` 未静默吞掉取消异常。
- **屏蔽与超时保护**：确认 `finally` 中所有异步关闭调用（HTTP 流、数据库游标、队列订阅）均位于 `anyio.move_on_after(..., shield=True)` 保护块内。
- **中间件链路审查**：排查流式路由是否经过 `BaseHTTPMiddleware`，必要时替换为纯 ASGI 中间件，避免内存缓冲延迟断连传递。
- **后台任务状态隔离**：核对 `StreamingResponse` 挂载的 `BackgroundTasks`，确认计费、归档与回调逻辑已准确区分正常结束与客户端取消。
- **网关与代理参数**：确认 Nginx 或 Ingress 已配置 `proxy_buffering off`、`proxy_ignore_client_abort off` 与合理超时，响应头附带 `X-Accel-Buffering: no`。
- **心跳探活与观测**：慢速流接口已配置周期性 SSE 注释心跳帧；监控面板已接入活跃流 Gauge 与终止原因 Counter，并设置异常驻留告警。
- **优雅停机对齐**：确认 `lifespan` 已注册停机事件主动排空长连接，且 `terminationGracePeriodSeconds` 大于 `preStop` 休眠与 `--timeout-graceful-shutdown` 之和。
