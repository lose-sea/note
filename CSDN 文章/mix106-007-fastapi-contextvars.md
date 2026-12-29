# FastAPI 请求上下文变量实战：contextvars 透传 trace_id

同一个 FastAPI 接口在路由里能读到 `trace_id`，调用同步校验函数时却可能得到空值。判断原因需要区分两件事：标识存放在哪里，以及调用校验函数的执行环境如何取得这个标识。

例如，`await asyncio.to_thread(verify)` 和 `await loop.run_in_executor(None, verify)` 都能把同步函数交给线程池。前者会传播当前上下文，后者没有这项保证。即使两次调用恰好使用同一条工作线程，结果也可能不同。

以下以订单校验为例，约定一次请求的入口、同步校验、响应头和审计日志使用同一个关联标识。示例采用 Python 3.11 及以上版本、asyncio 后端，以及通过 AnyIO 执行同步函数的 Starlette 实现。

## 一、从请求交错分析标识的归属

### 同一线程上的两次写入

假设两个请求 A、B 在同一事件循环线程中执行，各自持有独立的任务。入口依次把 `order-A1` 和 `order-B2` 写入模块级字典的同一个键。A 等待库存查询，B 等待价格查询，两次等待都实际让出了执行权。

下表指定一种调度顺序。复现时可用两个 `asyncio.Event` 控制进度：A 写入后通知 B，B 覆盖后唤醒 A，等 A 读取完毕再允许 B 清理。这样无需依赖网络速度或特殊的并发量。

| 执行步骤 | 共享字典的当前值 | A 的独立上下文 | B 的独立上下文 |
| --- | --- | --- | --- |
| A 写入并挂起 | `order-A1` | `order-A1` | 尚未绑定 |
| B 写入并挂起 | `order-B2` | `order-A1` | `order-B2` |
| A 恢复并读值 | 读到 `order-B2` | 读到 `order-A1` | `order-B2` |
| A 清理后 B 读值 | 键已删除 | 已恢复 | 读到 `order-B2` |

对字典的每次写入单独加锁，仍允许 B 在 A 的写入和读取之间修改该键。若把锁一直持有到 A 的查询结束，B 又必须等待与自身无关的查询。问题出在两个请求使用了同一个存储位置。

`threading.local()` 按线程选择存储位置。上述四步都在同一线程执行，切换任务时不会切换线程局部属性。反过来，工作线程也不会因为接收了一个函数，就自动得到提交线程的局部属性。

### 显式参数与隐式上下文

`request.state` 保存的是与请求作用域关联的数据。只要传入的是同一个请求对象，同步函数仍可访问这些属性。任务切换不会删除属性，但没有接收请求对象的日志过滤器也没有直接读取这些属性的入口。

订单号、金额、授权结果会改变业务计算，应通过函数参数或 FastAPI 依赖明确提供。依赖还可以声明子依赖，框架负责解析这棵依赖树，普通函数调用则不会自动触发依赖解析。

关联标识只用于解释某条记录属于哪次调用。把它绑定到当前执行上下文后，日志组件无需依赖 HTTP 请求对象，命令行脚本和队列消费者也能在各自的入口建立同样的日志字段。

| 存储方式 | 读取依据 | 适用数据 | 跨边界时的处理 |
| --- | --- | --- | --- |
| 函数参数 | 调用方传入的值 | 订单号、校验规则 | 在接口签名中声明 |
| `request.state` | 请求作用域 | 路由与依赖共享的解析结果 | 传递请求或提取所需字段 |
| `threading.local` | 当前线程 | 线程专属资源 | 在工作线程独立初始化 |
| `ContextVar` | 当前上下文中的变量绑定 | 日志关联标识 | 根据调度接口确认传播语义 |

## 二、上下文绑定如何建立与恢复

### 变量对象和当前值

按照 PEP 567 的模型，`ContextVar` 对象相当于一个键，当前 `Context` 决定这个键对应的值。模块级定义共享的是键的身份；每次请求调用 `set()`，改变的是当前上下文里的绑定。

两个同名的 `ContextVar` 是两个不同的键。若中间件和日志模块分别创建名为 `trace_id` 的变量，写入端和读取端不会对应。公共模块应只定义一次变量，其余组件引用同一实例。

默认值并非必填。没有绑定也没有任何默认值时，`get()` 抛出 `LookupError`。下例用 `None` 表示未绑定，便于启动日志正常输出；必须存在标识的操作则应显式检查空值。

以下 Python 片段按顺序放在同一模块中。第一个函数演示嵌套绑定如何恢复外层值，后续中间件沿用相同的令牌管理方式。

```python
from contextvars import ContextVar

trace_id = ContextVar[str | None]("trace_id", default=None)


def check_restore():
    before = trace_id.get()
    outer = trace_id.set("order-A1")
    try:
        inner = trace_id.set("probe-01")
        try:
            assert trace_id.get() == "probe-01"
        finally:
            trace_id.reset(inner)
        assert trace_id.get() == "order-A1"
    finally:
        trace_id.reset(outer)
    assert trace_id.get() == before
```

`Token` 保存一次写入之前的状态。若当时没有绑定，恢复会移除新增绑定。此时 `get()` 可以返回变量的默认值，但上下文映射里并没有对应条目。直接执行 `set(None)` 则会留下一个值为 `None` 的条目。

这个差异可用 `trace_id.get("fallback")` 观察：没有绑定时得到调用处提供的字符串，显式绑定了 `None` 时得到 `None`。因此，仅比较两次不带参数的读取结果，无法区分这两种状态。

### 令牌的使用范围

令牌必须交还给生成它的变量，并且在原上下文中使用。用错变量或上下文会引发 `ValueError`，重复使用已消费的令牌会引发 `RuntimeError`。子任务即使读到相同字符串，也不能替父任务恢复绑定。

后进先出的顺序用于保证恢复结果正确。假设初始值为空，先写 A 再写 B，若先恢复外层令牌再恢复内层令牌，最后可能留下 A。错误的顺序未必触发异常，测试需要核对最终值。

请求入口用 `try/finally` 包围整个下游调用，正常返回和异常展开都能执行恢复。复用一条 HTTP 连接并不能证明两个请求复用了同一上下文；清理是否正确应在调用返回的原执行环境里验证。

```mermaid
flowchart TD
    A["HTTP 入口校验标识"] --> B["绑定 trace_id 并保留令牌"]
    B --> C["调用下游 ASGI 应用"]
    C --> D["发送响应头时写入入口标识"]
    D --> E["发送响应体并执行附加后台任务"]
    C --> F["调用抛出异常或被取消"]
    E --> G["应用调用结束"]
    E --> F
    F --> H["finally 恢复入口之前的绑定"]
    G --> H
```

## 三、在请求入口统一处理关联标识

### 确定请求头信任边界

示例采用私有请求头 `X-Trace-Id`。假设内部网关先删除外部同名字段，再写入经过分配的标识，应用只接受来自该网关的流量。在这个前提下，应用可以沿用合法的单个字段值。

若服务直接面对公网，格式合法也无法证明来源可信。外部调用方可以反复使用同一个合法值，使无关请求聚合到一起。此时入口应生成内部标识，如需保留外部编号，可另设受限的关联字段。

示例协议允许 8 至 36 个 ASCII 字母、数字、下划线或连字符。缺失、重复、超长或包含其他字符的输入一律换成随机标识。截断可能把两个不同值变成相同前缀，因此不作为修复策略。

```python
import re
from uuid import uuid4

HEADER = b"x-trace-id"
VALID = re.compile(rb"[A-Za-z0-9_-]{8,36}")


def select_id(headers):
    values = [v for k, v in headers if k.lower() == HEADER]
    if len(values) == 1 and VALID.fullmatch(values[0]):
        return values[0].decode("ascii")
    return uuid4().hex
```

ASGI 将请求头表示为字节对序列。转换成字典会丢失重复项，从而使校验结果依赖字段顺序。若代理已将多个值合并成带逗号的字符串，完整匹配也会拒绝该字符串。

合法标识只具有关联意义，不能用来判断用户身份、租户归属或订单访问权限。回写响应时只暴露已选定的标识，不附带身份凭据、原始请求头和用于授权的内部数据。

### 将绑定限定在调用之内

纯 ASGI 中间件直接接收 `scope`、`receive` 和 `send`。中间件实例可以同时服务多个请求，因此实例只保存下游应用引用；标识、令牌及响应包装函数都属于单次调用的局部状态。

```python
class TraceMiddleware:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        tid = select_id(scope.get("headers", ()))

        async def emit(message):
            if message["type"] == "http.response.start":
                pairs = [(k, v) for k, v in message.get("headers", ())
                         if k.lower() != HEADER]
                pairs.append((HEADER, tid.encode("ascii")))
                message = {**message, "headers": pairs}
            await send(message)

        token = trace_id.set(tid)
        try:
            await self.app(scope, receive, emit)
        finally:
            trace_id.reset(token)
```

`emit` 使用入口确定的局部变量 `tid`。即使下游在临时作用域里改变绑定，响应仍返回入口标识。重建字段列表只移除同名项，多个 `Set-Cookie` 字段的相对顺序保持不变。

HTTP 响应开始消息与响应体消息分开传递。流式响应可能发送许多数据块，标识只需在开始消息里写入一次。若发送途中出错，已提交的响应头不能通过补发第二条开始消息来修改。

### 异常处理所在的层次

后续示例在 FastAPI 实例之外再包一层 `TraceMiddleware`。这样，框架内部错误处理器生成的响应也会经过 `emit`。如果异常直接越过包装层，服务器在外部生成的错误响应就不经过该函数。

通过 `add_middleware` 注册时，用户中间件位于 Starlette 的服务器错误处理中间件之内。两种写法在普通成功响应上可能表现相同，验证错误路径时需要区分应用返回的错误和服务器生成的错误。

`BaseHTTPMiddleware` 可能在不同任务里运行下游应用。上游可以先绑定标识供下游继承，却不能依靠下游的重新绑定反向更新上游。若需要收集响应状态码，直接观察开始消息比在路由里改写上下文更合适。

## 四、异步任务与线程池的传播规则

### 创建任务时捕获的值

直接 `await` 一个普通协程时，协程在当前任务内执行。若被调用方修改绑定且没有恢复，调用方继续执行时能看到修改。发生挂起并不意味着创建了新的任务，也不意味着复制了上下文。

`asyncio.create_task()` 默认在创建任务时复制当前上下文。下例用事件阻止子任务提前读取，直到父任务已恢复原值才放行。即使子任务开始运行的时机不同，断言所依赖的先后关系也保持不变。

```python
import asyncio


async def check_snapshot():
    ready = asyncio.Event()
    before = trace_id.get()

    async def read_later():
        await ready.wait()
        return trace_id.get()

    token = trace_id.set("order-A1")
    try:
        child = asyncio.create_task(read_later())
    finally:
        trace_id.reset(token)
    ready.set()
    assert await child == "order-A1"
    assert trace_id.get() == before
```

创建协程对象与创建任务还存在时间差。若先调用 `job = asyncio.to_thread(trace_id.get)`，随后改变绑定，再执行 `await job`，复制发生在 `to_thread` 协程开始运行时，读取的是改变后的值。

若在改变绑定之前就执行 `asyncio.create_task(job)`，新任务先捕获当时的上下文。之后 `to_thread` 从这个任务复制上下文，工作线程看到的是改变前的值。两种写法的区别在于哪一个任务启动了协程。

### 同步函数的调用路径

FastAPI 处理普通 `def` 路由和同步依赖时，会借助线程池执行相应函数。当前常见的 Starlette `run_in_threadpool` 实现调用 `anyio.to_thread.run_sync`，后者会把调用方的上下文复制到工作线程。

同步依赖若在工作线程内设置租户字段，异步路由不会因此获得新绑定。更可靠的接口是让同步依赖返回解析结果，再由异步调用方决定是否绑定以及何时恢复。线程里的返回值和上下文写入是两条不同的数据通道。

| 调用方式 | 被调用方开始时的绑定 | 重新绑定是否影响调用方 |
| --- | --- | --- |
| 同一任务直接 `await` 协程 | 当前绑定 | 未恢复的修改可见 |
| 默认 `create_task` | 创建任务时的副本 | 不自动回传 |
| `asyncio.to_thread` | 协程执行时复制 | 不自动回传 |
| 基于 AnyIO 的 `run_in_threadpool` | 调用任务的上下文副本 | 不自动回传 |
| 原生线程池 `run_in_executor` | 不保证传播提交方上下文 | 不能依赖工作线程状态 |

若必须使用指定的线程执行器，可以在提交之前复制上下文。下例用普通函数提交任务，因此复制发生在调用 `submit_check` 时，而非将来等待返回的 Future 时。

```python
from contextvars import copy_context
from starlette.concurrency import run_in_threadpool


def submit_check(pool, fn, *args):
    loop = asyncio.get_running_loop()
    ctx = copy_context()
    return loop.run_in_executor(pool, ctx.run, fn, *args)


async def check_threads():
    token = trace_id.set("order-B2")
    try:
        assert await run_in_threadpool(trace_id.get) == "order-B2"
        assert await asyncio.to_thread(trace_id.get) == "order-B2"
        assert await submit_check(None, trace_id.get) == "order-B2"
    finally:
        trace_id.reset(token)
```

一个 `Context` 退出 `run()` 后可以再次进入，但无法在仍被进入时递归进入或由另一条线程同时进入。每次提交各自复制，还能避免某次调用留下的绑定影响下一次提交。

这个包装函数面向同步可调用对象。将异步函数传给 `ctx.run` 只会在目标上下文里创建协程对象，不会执行协程体。需要指定异步执行环境时，可在 Python 3.11 及以上版本使用 `create_task` 的 `context` 参数。

### 工作线程排队的影响

在异步路由里直接调用阻塞式同步函数，FastAPI 不会自动拦截这次普通调用。即使日志能读到正确标识，阻塞操作仍会占用事件循环线程，延迟其他任务的恢复。

AnyIO 的线程容量限制器和事件循环的默认线程执行器属于不同机制。调整其中一处并不能保证另一处的并发度随之变化。排队分析需要分别记录提交时刻、工作函数开始时刻和函数返回时刻。

假设一次调用在第 5 毫秒提交，第 35 毫秒进入函数，第 47 毫秒结束。提交到开始相差 30 毫秒，函数运行只有 12 毫秒。前一段包含调度与等待，不能全部计入同步函数内部的数据库查询时间。

## 五、后台任务的生命周期与内存占用

### 响应结束后的执行环境

Starlette 响应对象附带的后台任务通常在响应体发送完毕后执行，响应调用会等待这些任务。对于前述外层包装，发送完最后一块数据和执行 `finally` 之间仍可能有一段后台处理时间。

异步后台函数由响应处理代码等待，同步后台函数通常走线程池。注册函数时并不意味着框架已替该函数永久保存了注册时的所有绑定。若业务要求使用注册时的标识，可将字符串作为任务参数传入。

例如，路由在临时绑定 `probe-01` 的范围内登记任务，返回响应前恢复为 `order-A1`。若任务执行时才读取当前值，读到的可能是后者；若登记时传入 `trace_id.get()` 的结果，参数保留前者。

独立创建的异步任务则可能在中间件退出后继续运行。父任务恢复绑定不会撤销子任务持有的副本。需要随请求完成的并发工作可交由 `asyncio.TaskGroup` 管理，退出任务组时等待成员结束并处理异常。

若任务必须在服务重启后继续执行，进程内任务并不提供持久化保证。队列消息应携带业务主键、关联标识和独立的消息编号，消费者校验字段后建立本地绑定，并在每次消费结束时恢复。

### 浅拷贝与引用保留

`copy_context()` 的时间复杂度为 O(1)，它不会递归复制请求体。复制后父子上下文可以分别把同一个变量重新绑定到不同对象，但原先绑定的对象仍可能被多个上下文共同引用。

假设变量保存字典，子任务执行 `data.get()["stage"] = "paid"`，改变的是字典内部内容。父任务没有重新绑定也能观察到变化。即便字典放在冻结的数据类里，冻结也不会递归禁止字典修改。

当字段需要独立更新时，可以使用多个具有不同作用域的变量，或构造只含不可变字段的新记录再调用 `set()`。尤其要避免把空字典用作默认值，因为所有未绑定的读取都可能得到同一对象。

假设 100 个请求各自绑定一份不同的 2 MiB 字节串，每个请求都有一个长时间挂起的子任务保留该引用。即使父任务都已结束，仍有约 200 MiB 的有效载荷可达，尚未计入对象头和任务本身。

若每个请求再创建四个子任务，且都只引用原字节串，载荷仍是这 100 份。真正改变可回收时间的是最后一个引用何时释放。内存分析应同时观察存活任务、队列积压和对象引用关系，不能直接用任务数乘以请求体大小。

## 六、日志记录与服务之间的字段传递

### 在产生日志时读取标识

日志处理器收到 `LogRecord` 后，过滤器可以将当前标识写入记录。下例只配置独立的 `orders` 日志器，关闭向上游传播，避免同一条记录又被根处理器输出。配置代码只在应用初始化时执行一次。

```python
import json
import logging


class TraceFilter(logging.Filter):
    def filter(self, record):
        record.trace_id = trace_id.get()
        return True


class JsonLine(logging.Formatter):
    def format(self, record):
        item = {"trace_id": record.trace_id, "level": record.levelname,
                "message": record.getMessage()}
        if record.exc_info:
            item["exception"] = self.formatException(record.exc_info)
        return json.dumps(item, ensure_ascii=False)


log = logging.getLogger("orders")
handler = logging.StreamHandler()
handler.addFilter(TraceFilter())
handler.setFormatter(JsonLine())
log.addHandler(handler)
log.setLevel(logging.INFO)
log.propagate = False
```

字符串模板直接拼接 JSON 时，消息中的引号和换行会破坏结构。序列化器负责转义这些字符，未绑定的标识输出为 `null`。异常文本仍可能包含敏感参数，序列化本身不具备脱敏能力。

过滤器只处理经过该处理器的记录。服务器访问日志、第三方库日志和独立进程输出可能走其他处理器。若访问日志在应用退出后生成，此时读取上下文可能已经太晚，可在应用边界单独记录请求完成事件。

使用 `QueueHandler` 和 `QueueListener` 时，过滤器应在生产端入队之前写入标识。监听线程消费记录时没有原请求的执行环境，若再次无条件读取上下文，反而可能把已保存的字段覆盖为空值。

### 下游调用与审计存储

HTTP 客户端不会因为本地存在 `ContextVar` 就自动发送同名请求头。调用可信内部服务时，可在构造单次请求的 `headers` 参数时读取标识。共享客户端的默认头属于公共状态，逐请求改写会重新引入覆盖问题。

例如，两个订单复用一个连接池，各自构造独立的请求头字典即可共享连接而不共享标识。若允许跨域重定向，还需确认目标是否仍在信任范围内，避免把内部关联字段发往无关服务。

私有的 `X-Trace-Id` 不等同于 W3C Trace Context。标准 `traceparent` 还包含版本、父跨度标识和标志位，且对十六进制格式与全零值有明确约束。采用标准追踪时应由相应传播器解析和注入这些字段。

审计表若沿用示例私有协议，标识列需要容纳 36 个字符并区分大小写。只按本地生成的 32 位十六进制字符串定义列宽，会使合法的网关输入超出列宽，大小写不敏感的比较也可能合并不同标识。

同一调用链可能包含多次重试，每次重试都可以产生独立事件。因此关联标识适合作为检索条件，不宜直接作为审计表唯一键。按事件编号去重、按关联标识聚合，能够保留同一次请求的多次尝试。

## 七、用并发请求验证传播与清理

### 构造可控的交错顺序

下面的测试应用只提供一条校验路由。两个请求都完成入口绑定后，屏障才允许它们进入同步校验。路由返回线程读值与任务读值，响应头则来自入口局部变量，三个观测点可以分别核对。

```python
from fastapi import FastAPI


def build_app():
    api = FastAPI()
    gate = asyncio.Barrier(2)

    def verify():
        log.info("verify")
        return trace_id.get()

    @api.get("/verify")
    async def route():
        await asyncio.wait_for(gate.wait(), timeout=3)
        worker = await run_in_threadpool(verify)
        log.info("done")
        return {"worker": worker, "route": trace_id.get()}

    return TraceMiddleware(api)
```

屏障只用于成对的测试请求。单独访问这条路由会因缺少第二个参与者而超时。超时用于让不完整的测试尽快失败，不是对接口延迟的性能要求。每轮重新构建应用可以避免不同事件循环共享同一屏障。

安装 FastAPI 和 HTTPX 后，以下代码可在同一模块中通过内存 ASGI 传输执行。每个请求协程预先绑定一个外层哨兵值，返回后立即在该协程内检查，避免只在 `gather` 的父任务中检查而漏掉清理错误。

```python
import httpx


async def test_pair():
    transport = httpx.ASGITransport(app=build_app())
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as c:
        async def one(tid):
            token = trace_id.set("outside")
            try:
                r = await c.get("/verify", headers={"X-Trace-Id": tid})
                r.raise_for_status()
                assert r.headers.get_list("x-trace-id") == [tid]
                assert r.json() == {"worker": tid, "route": tid}
                assert trace_id.get() == "outside"
            finally:
                trace_id.reset(token)

        await asyncio.gather(one("order-A1"), one("order-B2"))
```

若把同步校验改成读取同一个模块级字符串，并在两个请求到达屏障前分别覆盖该字符串，则放行时最多只有一个值匹配。对照实验说明，即便返回的两个响应头都正确，也不能证明内部日志没有交叉。

### 异常退出与输入边界

错误路径可以用一个直接抛出异常的 ASGI 应用验证，不依赖框架是否把异常转换成响应。下例的下游不接收也不发送消息，因此两个通道用空值占位。实际响应测试需要提供完整的收发函数。

```python
async def check_error():
    async def fail(scope, receive, send):
        assert trace_id.get() == "order-A1"
        raise RuntimeError("probe")

    scope = {"type": "http", "headers": [(HEADER, b"order-A1")]}
    token = trace_id.set("outside")
    try:
        try:
            await TraceMiddleware(fail)(scope, None, None)
        except RuntimeError as exc:
            assert str(exc) == "probe"
        else:
            raise AssertionError("missing error")
        assert trace_id.get() == "outside"
    finally:
        trace_id.reset(token)


async def main():
    check_restore()
    await check_snapshot()
    await check_threads()
    await test_pair()
    await check_error()


if __name__ == "__main__":
    asyncio.run(main())
```

输入边界可以直接调用 `select_id` 验证，不需要通过真实服务器发送非法 HTTP 字节。对回退路径，断言结果符合 32 位小写十六进制格式；若要精确验证生成次数，可在测试中替换该模块引用的 `uuid4` 函数。

| 测试输入或操作 | 预期行为 | 验证重点 |
| --- | --- | --- |
| 分别传入 8 位和 36 位合法值 | 原样返回 | 长度上下界均包含在内 |
| 分别传入 7 位和 37 位值 | 生成新值 | 不截取合法前缀 |
| 两个相同的合法请求头 | 生成新值 | 重复项不能被字典转换掩盖 |
| 字段中包含换行或非 ASCII 字节 | 生成新值 | 先匹配字节再解码 |
| 下游设置两个 Cookie 和旧标识 | 保留两个 Cookie，替换旧标识 | 响应列表未被合并 |
| 发送响应体期间抛出异常 | 原上下文恢复，异常向上传播 | 清理不依赖成功发送 |

### 区分日志缺失与标识错配

并发测试若始终使用相同的请求头，只能观察字段是否存在。要检验归属，需要在测试端为每个请求分配独立编号，并在校验事件中额外记录由测试参数传入的编号，作为不依赖上下文的对照值。

例如，假设发出 100 个请求，约定每个请求产生一条校验事件和一条完成事件。以请求编号和事件类型组成预期键集合，共有 200 个键。先按键分组，再核对每组记录数及标识，重复事件不能抵消缺失事件。

假设其中 3 个键没有记录，另有 2 个键各出现一条标识错误的记录，其余键各有一条正确记录。事件覆盖率为 197/200，即 98.5%；正确关联率为 195/200，即 97.5%。这两个比率回答的是不同问题。

若还需统计完整请求比例，必须检查这 5 个异常键分布在哪些请求上。每个请求有两个键，因此受影响的请求数可能是 3 至 5 个，完整请求比例介于 95% 和 97% 之间，无法仅凭事件总数确定唯一结果。

定位时可按入口选值、路由读取、线程读取、日志入队、最终存储的顺序比较同一事件。若线程读值正确而落库字段为空，检查范围就缩小到日志格式化、队列传输和字段映射，无需改变请求上下文的传播方式。
