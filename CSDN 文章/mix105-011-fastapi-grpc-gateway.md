# FastAPI 对接 gRPC 服务实战：异步 Stub 池化与错误码映射

订单网关收到一笔金额为 `"19.90"` 的创建请求，需要向订单服务发送整数 `1990`。如果订单已经提交，但回包晚于截止时间，网关只能说明等待超时，不能据此断定创建失败。

这个例子涉及三个相互独立的问题：异步调用怎样共享连接，协议转换怎样保留字段含义，以及 HTTP 错误怎样表达下游执行结果。增加 Stub 数量只能改变调用分配方式，不能解决金额精度或重复下单问题。

## 一、从订单请求看异步调用边界

### 请求和响应的两条路径

示例限定为一元 RPC，即一次调用发送一条请求消息，成功时收到一条响应消息。HTTP 入口是 `POST /v1/orders`，下游方法为 `trade.v1.OrderService/CreateOrder`，订单服务负责持久化和幂等判断。

```mermaid
flowchart TD
    A["HTTP 请求进入网关"] --> B["记录截止时间并校验字段"]
    B -->|无效| C["返回 422"]
    B -->|有效| D["转换金额并计算剩余预算"]
    D -->|耗尽| E["本地返回 504"]
    D -->|可用| F["选择异步 Stub 并等待 CreateOrder"]
    F -->|成功| G["校验订单回包并生成 JSON"]
    F -->|RPC 异常| H["按错误来源选择 HTTP 状态"]
    G -->|契约异常| I["返回 502"]
    G -->|有效| J["返回 200 和订单表示"]
```

图中两处超时的区别在于调用是否已经开始。网关在创建调用对象之前拒绝请求，可以确定该次请求没有通过这条路径发往订单服务。进入调用之后，单靠超时状态无法判断服务端执行到了哪一步。

这一区别也影响监控口径。入口请求数应包含校验失败和本地超时，逻辑 RPC 数只统计实际发起的调用。若客户端库还执行了重试，传输尝试次数可能更高，三种计数不能共用同一个分母。

### 异步等待与线程阻塞

生成的 Python Stub 把方法路径、序列化器和反序列化器交给 Channel。使用 `grpc.aio` 通道时，一元方法返回可等待的调用对象。协程等待网络结果期间，事件循环可以继续调度同一线程上的其他任务。

在 `async def` 路由中直接执行同步 Stub 的阻塞式方法，线程会停在方法调用处。即使在表达式前加上 `await`，Python 仍要先执行同步方法，得到的普通消息对象也不能作为异步调用等待。

假设一个工作进程只有一个事件循环，某个同步调用连续占用线程 200 毫秒。若健康检查任务在第 30 毫秒就绪，且没有其他调度开销，则至少还要等待 170 毫秒。这个差值来自线程占用，与探针自身耗时无关。

异步网络接口也不会自动把大对象转换移到后台线程。区分两类问题的方法是同时记录事件循环调度延迟与 RPC 耗时。若调用已结束而响应迟迟未发送，还需单独计量模型校验、序列化和发送等待。

## 二、区分通道复用与并发控制

### 通道和物理连接的关系

Stub 是调用接口，Channel 是逻辑通信通道，子通道表示通向具体地址的连接管理单元。底层 HTTP/2 连接能够同时承载多条流。创建两个绑定到相同 Channel 的 Stub，并不会因此获得两组独立传输资源。

反过来，一个 Channel 也可能通过负载均衡策略同时连接多个地址。部分实现还会在参数相同的 Channel 之间共享子通道。以池大小推断物理连接数，既可能高估也可能低估资源需求。

| 调整动作 | 直接改变的对象 | 需要验证的指标 |
| --- | --- | --- |
| 每个请求重新构造 Stub，复用通道 | Python 对象分配次数 | 构造耗时、内存分配量 |
| 每个工作进程常驻一个通道 | 通道生命周期 | 首次调用耗时、稳定期连接数 |
| 同一目标建立多个通道 | 可选的逻辑调用入口 | 活跃传输数、流排队时间 |
| 为不同方法设置并发配额 | 允许同时执行的调用数 | 等待时间、拒绝数、后端饱和度 |
| 由七层代理选择后端 | 路由决策所在位置 | 代理排队、各实例请求分布 |

逐请求创建并关闭 Channel 会反复执行初始化与清理，也可能导致重复解析和握手。是否发生新建连接取决于底层复用行为。排查文件描述符不足时，应查看进程实际打开的描述符及其类型。

`TIME_WAIT` 表示已关闭连接的协议状态，不能直接计入应用当前持有的文件描述符。持续增长的打开套接字、未回收的调用任务和短时间内大量主动关闭连接，需要分别采样判断。

### 用平均在途量估算压力

假设稳定期每秒完成 600 次调用，从发起到结束的平均时长为 80 毫秒。按利特尔定律，平均在途量为 `600 × 0.08 = 48`。这里的时间包含客户端排队，因此结果不能直接解释为正在传输的流数。

若单独测得每次占用流的平均时间为 50 毫秒，且一次调用只使用一条流，在相同吞吐下平均占用量为 30 条。两种计算相差的 18 个在途调用可能还在等待连接，也可能正在进行本地处理。

另设只有一条可用连接，对端允许同时打开 40 条流。假设 60 个调用同时到达且前 40 条流均未结束，则至少有 20 个调用暂时无法在这条连接上开流。平均占用量低于上限仍可能出现突发排队。

限制并发需要独立的准入机制。例如在每个进程内为创建订单设置异步信号量，获取许可时限制等待时间，在调用结束或取消后释放许可。信号量只限制持有者数量，等待队列仍需设置上限或采取快速拒绝策略。

## 三、定义订单协议与字段转换规则

### 编译路径和版本约束

以下契约假设文件名为 `order.proto`，金额单位固定为人民币分。请求金额必须为正，回包金额使用显式存在性，以便检测下游漏填字段。创建时间可以缺省，状态允许后续增加新枚举值。

```protobuf
syntax = "proto3";
package trade.v1;
import "google/protobuf/timestamp.proto";

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;
  ORDER_STATUS_PENDING = 1;
  ORDER_STATUS_PAID = 2;
}

message CreateOrderRequest {
  string idempotency_key = 1;
  string user_id = 2;
  int64 amount_cents = 3;
}

message OrderReply {
  string order_id = 1;
  OrderStatus status = 2;
  optional int64 amount_cents = 3;
  google.protobuf.Timestamp created_at = 4;
}

service OrderService {
  rpc CreateOrder(CreateOrderRequest) returns (OrderReply);
}
```

在协议所在目录执行 `python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. order.proto`，生成消息模块和服务模块。示例假设该目录在 Python 模块搜索路径内，且编译环境能找到标准时间戳定义。

协议中的 `package trade.v1` 参与构造完整服务名，不会自动创建同名 Python 包。若源文件放在子目录，生成代码中的导入路径还取决于输入文件相对包含目录的位置，单独移动生成文件可能导致导入失败。

构建阶段应记录生成器、`grpcio` 与 `protobuf` 的兼容版本组合，在目标运行环境导入两个生成模块，再执行消息往返序列化测试。导入成功只能说明基本依赖可用，不能证明远端已经注册相同的方法路径。

协议演进时，删除字段需要保留原编号，避免旧字节被解释为新含义。即便字段编号和类型都未改变，把金额单位从分改成元仍会造成语义不兼容，必须通过新字段或新版本显式迁移。

### 入口金额的精确表示

以下 Python 片段按出现顺序组成同一模块，使用 Python 3.11 和 Pydantic 2。示例仅用于本地回环地址，假设身份已经由可信入口核验。公开接口应从认证上下文提取账户标识，不能直接信任请求体中的账户归属。

```python
from pydantic import BaseModel, ConfigDict, Field
import order_pb2 as pb
from order_pb2_grpc import OrderServiceStub

class CreateBody(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)
    user_id: str = Field(pattern=r"^[A-Za-z0-9_-]{1,64}$")
    idempotency_key: str = Field(pattern=r"^[A-Za-z0-9_-]{8,64}$")
    amount_yuan: str = Field(pattern=r"^(0|[1-9][0-9]{0,15})[.][0-9]{2}$")

    def to_rpc(self):
        cents = int(self.amount_yuan.replace(".", ""))
        return pb.CreateOrderRequest(
            user_id=self.user_id, amount_cents=cents,
            idempotency_key=self.idempotency_key,
        )
```

金额字符串限定为最多十六位整数和恰好两位小数。去掉小数点后最多十八位，最大值为 `10^18 - 1`，小于有符号 `int64` 上限。这个上限是接口约束，不代表订单系统应允许如此大的交易金额。

格式检查和业务检查分开执行。`"0.00"` 满足格式，但创建路由会拒绝零金额；`"1.2"`、`"01.20"` 和数字类型的 `1.2` 在模型校验阶段即被拒绝。这样不会引入隐式补位或舍入规则。

如果协议允许三位以上小数，删除小数点就不再等价于换算成分。此时应从原始十进制字符串构造 `Decimal`，先按业务约定拒绝多余精度或执行指定舍入，再检查换算结果是否超出存储范围。

### 回包中的缺省与未知值

ProtoJSON 对 `int64` 默认使用十进制字符串，以降低某些语言解析大整数时的精度损失。这里的 HTTP 契约还要求换算单位、重命名字段并保留空时间，因此仅调整 `MessageToDict` 的字段命名选项并不充分。

```python
class BadReply(Exception):
    pass

def as_order(r, expected):
    if not r.order_id or not r.HasField("amount_cents"):
        raise BadReply()
    if r.amount_cents != expected:
        raise BadReply()
    yuan, cents = divmod(r.amount_cents, 100)
    status = {pb.ORDER_STATUS_PENDING: "pending",
              pb.ORDER_STATUS_PAID: "paid"}.get(r.status, "unknown")
    try:
        stamp = r.created_at.ToJsonString() if r.HasField("created_at") else None
    except (ValueError, OverflowError) as exc:
        raise BadReply() from exc
    return {"order_id": r.order_id, "amount_yuan": f"{yuan}.{cents:02d}",
            "status": status, "created_at": stamp}
```

本例约定返回原始下单金额，所以回包必须与请求一致。如果服务端负责优惠计算，订单原价、优惠额和应付额应分成不同字段，不能把应付额与请求原价直接比较，否则正常折扣也会被判为协议错误。

普通 proto3 枚举字段未设置时读到零值，不能据此区分显式赋零和未赋值。零值和未识别的数字都映射为 `unknown`，仅用于展示。涉及发货或结算的逻辑只能接受明确允许的状态。

时间戳属于消息字段，支持 `HasField`。缺省时间输出 JSON 的 `null`，显式设置的零秒零纳秒则表示 Unix 纪元。`ToJsonString()` 输出 UTC 时间字符串，避免经 Python `datetime` 转换丢失纳秒尾数。

## 四、在工作进程内管理异步资源

### 启动与关闭的对称性

通道应在实际运行请求的事件循环内创建。多进程部署时，每个工作进程执行独立的 `lifespan`。模块顶层只定义应用和函数，不在主进程预先创建准备交给子进程使用的异步通道。

```python
import grpc
from contextlib import AsyncExitStack, asynccontextmanager
from itertools import cycle
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app):
    size = 1
    if size < 1:
        raise ValueError("empty pool")
    async with AsyncExitStack() as stack:
        stubs = []
        for _ in range(size):
            ch = grpc.aio.insecure_channel("127.0.0.1:9090")
            stack.push_async_callback(ch.close, grace=2.0)
            stubs.append(OrderServiceStub(ch))
        app.state.orders = cycle(stubs)
        yield

app = FastAPI(lifespan=lifespan)
```

每次创建通道后立即注册关闭回调。如果随后的 Stub 初始化失败，退出上下文时仍能清理已经创建的通道。示例采用惰性连接，构造完成不代表服务器可达，首次调用可能还要承担建立连接的时间。

若订单服务是启动的必需依赖，可在 `yield` 前为 `ch.channel_ready()` 设置有限等待时间。通道就绪仅说明存在可用传输路径，无法确认目标方法已经注册，也不能替代业务依赖的就绪检查。

在线程和事件循环均相同的前提下，`next(app.state.orders)` 按顺序选择 Stub，选择过程中没有异步挂起点。调用结束后无需归还对象；下一个请求可以在前一个调用完成前再次选中同一个 Stub。

### 资源预算与停机顺序

假设网关有六个副本，每个副本四个工作进程，池大小为四，则每个副本有十六个逻辑通道，整个部署共有九十六个。滚动更新期间若额外运行两个同配置副本，逻辑通道数会暂时增至一百二十八个。

文件描述符预算还包括入口连接、日志文件和监控套接字。实际核算应在相同时间窗口读取各进程的打开文件数、下游的连接数和地址列表，区分常驻连接与重连期间短暂并存的新旧连接。

关闭时先停止接收新流量，再等待已接收的 HTTP 请求结束，最后释放通道。示例中的退出栈按注册逆序逐个关闭，四个通道若各用满两秒宽限期，光是等待调用就可能占用约八秒，尚未计入其他清理步骤。

若停机窗口不足，可改为并发关闭并收集每个通道的异常。宽限期到达后仍可能取消在途调用，因此服务端需要在可中断位置检查取消信号。已经提交的事务不因连接关闭而自动撤销。

## 五、从入口时间推导调用截止时间

### 预算的起点和扣减方式

示例以中间件收到请求为起点，给网关分配 1.2 秒，预留 50 毫秒用于回包，单次 RPC 最多等待 800 毫秒。所有值都是演算参数，适用范围取决于实际的入口约束和下游延迟分布。

```python
from time import monotonic
from uuid import uuid4

class BudgetExpired(Exception):
    pass

@app.middleware("http")
async def mark_start(request: Request, call_next):
    request.state.end = monotonic() + 1.2
    request.state.rid = uuid4().hex
    response = await call_next(request)
    response.headers["x-request-id"] = request.state.rid
    return response

def rpc_timeout(end, now):
    remaining = end - now - 0.05
    if remaining <= 0:
        raise BudgetExpired()
    return min(remaining, 0.8)
```

单调时钟适合在同一进程内计算时间差，但其数值没有跨主机的统一起点。客户端通过 `timeout` 传入剩余秒数，服务端若继续发起下游调用，还需读取当前上下文剩余时间并扣除本地开销。

| 假设调用前已耗时 | 扣除预留后的余量 | 本次 timeout | 处理结果 |
| --- | --- | --- | --- |
| 100 毫秒 | 1050 毫秒 | 800 毫秒 | 受单次上限约束 |
| 650 毫秒 | 500 毫秒 | 500 毫秒 | 受剩余时间约束 |
| 1140 毫秒 | 10 毫秒 | 10 毫秒 | 仍允许发起调用 |
| 1170 毫秒 | 负 20 毫秒 | 不创建调用 | 本地返回 504 |

表中各行是独立输入。用 `rpc_timeout(1.2, 0.65)` 可验证第二行，浮点结果应按容差比较。若已知完成一次调用至少需要一定时间，还可单独设置最小可用预算，避免发起几乎不可能完成的请求。

中间件只记录时间，并未强制中断整个 HTTP 生命周期。请求体读取过慢、CPU 密集型校验以及向慢客户端发送响应，都可能突破预留值。代理的相邻两次读取间隔限制也不能直接当作端到端截止时间。

### 路由调用与取消传播

路由在构造消息后才计算剩余时间。如果增加身份查验或并发许可等待，计算位置应保留在这些步骤之后。示例使用网关生成的请求关联标识，不转发外部传入的任意请求头。

```python
from fastapi.responses import JSONResponse

def failure(req, status, code):
    return JSONResponse(status_code=status, content={
        "code": code, "request_id": req.state.rid,
    })

@app.post("/v1/orders")
async def create_order(body: CreateBody, request: Request):
    msg = body.to_rpc()
    if msg.amount_cents <= 0:
        return failure(request, 422, "INVALID_AMOUNT")
    stub = next(request.app.state.orders)
    reply = await stub.CreateOrder(
        msg, timeout=rpc_timeout(request.state.end, monotonic()),
        metadata=(("x-request-id", request.state.rid),),
    )
    return as_order(reply, msg.amount_cents)
```

成功创建和幂等回放均返回订单表示，示例统一采用 HTTP 200。若接口要求首次创建返回 201，回放返回 200，下游需要提供明确的创建标记，不能根据响应耗时或订单时间戳推断是否为首次创建。

请求标识用于关联单次 HTTP 处理记录，幂等键用于识别同一业务操作。一次超时后的再次提交应产生新的请求标识，同时沿用原幂等键。分布式追踪则应由追踪组件校验上下文并为下游调用建立子跨度。

HTTP 连接断开与协程取消是两个事件。若框架没有自动取消处理任务，单纯等待 Stub 可能持续到调用截止。需要主动中止时，可保留调用对象，在确认断开后执行 `call.cancel()`，同时清理断开监听任务。

协程收到 `asyncio.CancelledError` 时，清理资源后应继续传播取消。将它吞掉并生成普通错误响应，既可能延长关停过程，也会把已经没有接收方的请求计入下游故障。

## 六、按错误来源设计状态码映射

### 协议状态和业务含义

gRPC 定义了包括 `OK` 在内的十七种标准状态。HTTP 映射取决于错误责任和公开契约，并不存在适用于所有接口的一一对应关系。以下约定订单服务使用网关的服务身份，外部账户校验由入口完成。

| 下游状态 | 示例 HTTP 状态 | 解释及处理边界 |
| --- | --- | --- |
| `INVALID_ARGUMENT`、`OUT_OF_RANGE` | 400 | 已约定表示外部请求内容错误 |
| `NOT_FOUND` | 404 | 允许公开的关联资源不存在 |
| `ALREADY_EXISTS`、`ABORTED` | 409 | 幂等键冲突或事务竞争，需核实当前状态 |
| `FAILED_PRECONDITION` | 409 | 订单当前状态不允许该操作 |
| `RESOURCE_EXHAUSTED`、`UNAVAILABLE` | 503 | 假设为共享容量不足或服务不可用 |
| `DEADLINE_EXCEEDED` | 504 | 已发起调用，提交结果可能未知 |
| `UNAUTHENTICATED`、`PERMISSION_DENIED` | 502 | 本例指网关访问内部服务的身份异常 |
| `INTERNAL`、`UNKNOWN`、`DATA_LOSS` | 502 | 下游未能提供可信结果 |
| `UNIMPLEMENTED`、远端 `CANCELLED` | 502 | 方法不匹配或远端取消，另行记录原因 |

如果下游验证的是最终访问者的令牌，认证失败可以映射为 401，并按认证方案附带 `WWW-Authenticate`；身份有效但缺少权限时可返回 403。内部服务证书失效则不应引导访问者反复刷新令牌。

资源耗尽同样需要区分来源。针对指定账户的频率限制可以返回 429，所有账户共享的工作队列饱和则更适合返回 503。只有存在可靠恢复时间时才附加 `Retry-After`，避免提供没有依据的等待时长。

### 统一响应和内部诊断

异常处理器将公开错误码限制在预定义集合内。即使是参数错误，也不直接输出 `details()` 或任意尾部元数据。下游文本可能包含内部路径、查询片段或原始输入，HTTP 状态为四百段并不能保证内容安全。

```python
from grpc import StatusCode as S

rules = {
    S.INVALID_ARGUMENT: (400, "BAD_INPUT"),
    S.OUT_OF_RANGE: (400, "BAD_INPUT"),
    S.NOT_FOUND: (404, "MISSING_RESOURCE"),
    S.ALREADY_EXISTS: (409, "KEY_CONFLICT"),
    S.ABORTED: (409, "TRANSACTION_CONFLICT"),
    S.FAILED_PRECONDITION: (409, "STATE_CONFLICT"),
    S.RESOURCE_EXHAUSTED: (503, "OVERLOADED"),
    S.UNAVAILABLE: (503, "UNAVAILABLE"),
    S.DEADLINE_EXCEEDED: (504, "RPC_TIMEOUT"),
}

@app.exception_handler(grpc.aio.AioRpcError)
async def rpc_error(req, exc):
    status, code = rules.get(exc.code(), (502, "UPSTREAM_ERROR"))
    return failure(req, status, code)
```

同一状态在不同方法中可能有不同含义。例如创建订单的 `ALREADY_EXISTS` 在本例专指相同键对应不同请求内容。如果还需要表示订单号重复，应由服务端给出稳定的结构化原因，再按方法和原因联合映射。

本地校验错误、预算不足和回包异常并不属于 `AioRpcError`。分别注册处理器，可以保留发生阶段，同时避免框架默认校验响应回显提交的账户或幂等键。

```python
from fastapi.exceptions import RequestValidationError

@app.exception_handler(RequestValidationError)
async def invalid_input(req, exc):
    return failure(req, 422, "INVALID_REQUEST")

@app.exception_handler(BudgetExpired)
async def no_budget(req, exc):
    return failure(req, 504, "NOT_DISPATCHED")

@app.exception_handler(BadReply)
async def invalid_reply(req, exc):
    return failure(req, 502, "INVALID_REPLY")
```

网关内部的程序错误仍应单独记录为本地故障，不能用宽泛的异常捕获统一改写为 502。诊断日志适合保留请求标识、方法名、处理阶段、原始状态和耗时，指标标签则只使用取值范围有限的维度。

## 七、处理写入超时和幂等回放

### 提交与回包之间的空隙

假设本次 RPC 的时限为 800 毫秒，订单服务在第 730 毫秒提交事务，响应在第 850 毫秒才可能到达。即使网关按时返回 504，订单仍然存在。若第二次提交改用新键，服务端可能将其识别为另一笔订单。

幂等记录可以按账户、操作类型和幂等键建立唯一约束。记录中保存规范化请求摘要与订单标识，摘要覆盖所有影响交易结果的字段，不包含每次变化的请求标识。金额应按统一单位参与比较。

对于能够在同一数据库事务中完成的创建操作，订单与幂等结果应一并提交。两个并发请求同时尝试写入同一键时，由唯一约束决定写入者；另一方按数据库隔离规则等待或回滚，再读取已提交的结果。

| 已有记录 | 新请求与原请求的关系 | 服务端行为 | 网关观察结果 |
| --- | --- | --- | --- |
| 不存在 | 首次提交 | 在事务内创建并登记结果 | 返回订单表示 |
| 已完成 | 内容相同 | 读取已保存的结果 | 返回相同订单标识 |
| 已完成 | 金额不同 | 拒绝复用该键 | 409，键冲突 |
| 独立登记为处理中 | 内容相同 | 按约定报告处理中 | 409，状态冲突 |

表中最后一行适用于分阶段提交的长任务。若处理中标记已经独立提交，执行进程随后退出，必须有超时接管与结果核对机制。仅删除超时记录可能使已经发生的外部扣款再次执行。

跨系统副作用不能由本地唯一约束单独保护。订单事务可以同时写入待投递事件，由后台任务投递；消费端仍需按事件标识去重。若支付接口支持幂等键，重投时也必须保持同一支付操作的键不变。

### 重试次数与剩余时间

假设入口最多尝试两次，网关每次最多发起两次逻辑调用，客户端库每次逻辑调用最多执行三次传输尝试。若所有层都满足重试条件且预算充足，单笔操作最多产生 `2 × 2 × 3 = 12` 次传输尝试。

这个计算把首次尝试计入上限，且只描述假设中的显式策略。实际配置需要核对代理、服务配置和应用代码各自的重试条件。示例路由没有编写重试循环，不能据此推断传输层一定只发出一次请求。

若剩余时间为 180 毫秒，预留回包时间为 50 毫秒，退避等待为 100 毫秒，则第二次调用最多只剩 30 毫秒。若策略要求至少有 60 毫秒才允许重试，就应结束等待并返回当前错误，而非重新分配完整时限。

幂等记录的保存周期须覆盖允许的再次提交窗口。记录过期后，相同键可能重新被当作首次提交。对于不能接受重复执行的操作，还需保留长期业务唯一标识，或提供根据原始业务编号查询结果的能力。

## 八、验证服务发现与流量分配

### 地址列表与均衡策略

普通 Kubernetes ClusterIP 在典型四层转发模式下按连接选择后端。若一个持久连接上的多条流都到达同一实例，轮询多个绑定到该连接的 Stub 不会改变目标。首先需要确认解析器实际获得了哪些地址。

假设集群域为 `cluster.local`，命名空间为 `trade`，无头服务名为 `orders`，后端监听 9090 端口。使用 `dns:///orders.trade.svc.cluster.local:9090` 时，可通过解析结果核对就绪端点是否已经公布。

当运行时支持相应策略时，可通过 `grpc.service_config` 传入 `{"loadBalancingConfig":[{"round_robin":{}}]}`，使客户端在可用子通道间轮询。地址出现在 DNS 回答中，不代表客户端已经刷新列表并完成握手。

若有七层代理终止 HTTP/2 连接，客户端可能只看见一个代理地址，实际后端由代理逐次选择。此时应从代理侧查看请求分布，不能仅根据网关侧的套接字目标判断订单副本是否均衡。

跨主机部署还需要把回环明文通道替换为安全通道，校验证书信任链和目标服务名。发现结果为多个实例地址时，证书校验依据仍需与配置的服务身份一致，不应为了连通而关闭身份验证。

### 保活与健康检查的区别

HTTP/2 PING 用于检查传输路径是否仍有响应，不能证明数据库可写或订单服务能够完成事务。若连接在代理处终止，成功的探测甚至只能说明网关到代理这一段路径可用。

启用空闲探测前，需要核对服务端是否允许无调用时发送探测、最小发送间隔和违规处理规则。过于频繁的探测可能收到带有 `too_many_pings` 的 GOAWAY。调整间隔时还要考虑中间设备怎样计算空闲时间。

服务端限制连接寿命可以促使旧连接逐步退出，但不保证重连立即刷新 DNS，也不保证新连接选择不同后端。配置需要由对应语言的服务端实现读取，任意声明同名环境变量并不会自动改变运行行为。

## 九、用可复现实验定位排队位置

### 固定输入验证协议分支

本地测试可使用实现相同契约的异步测试服务，监听示例中的回环地址。固定账户为 `u1`，幂等键为 `order-001`，金额为 `"19.90"`。每个独立用例开始前重置测试服务的调用计数和订单记录。

- **正常回包**：服务端断言收到 `1990` 分，返回订单号 `A1`、相同金额和待支付状态，不设置时间。预期响应金额为 `"19.90"`，状态为 `pending`，创建时间为 `null`。
- **入口拒绝**：将金额分别换成 `"19.9"` 与 `"0.00"`，预期均返回 422。前者对应 `INVALID_REQUEST`，后者对应 `INVALID_AMOUNT`，服务端调用数均为零。
- **缺失金额**：保留订单号但不设置回包金额，预期返回 502 和 `INVALID_REPLY`。再显式写入零值，存在性检查应通过，但请求金额一致性检查仍应拒绝该回包。
- **未知状态**：回包状态写入未定义的数字 `99`，同时把时间显式设置为零秒。预期状态为 `unknown`，时间为 `1970-01-01T00:00:00Z`，不能与缺省时间混淆。

验证超时回放时，测试服务先提交订单并发出已提交信号，再阻塞首次响应。测试端等待网关返回 `RPC_TIMEOUT` 后解除阻塞，随后携带相同请求再提交一次，断言订单表只有一条记录且返回原订单号。

这种同步方式把提交和响应的先后关系固定下来，不依赖某次调度恰好延迟指定毫秒数。测试仍需设置独立的总超时，以便在信号未触发时报告失败，避免把测试进程长期挂起。

### 控制变量比较通道数量

容量实验可固定一个工作进程、一个测试后端和固定大小的回包，让服务端在每次调用中异步等待 50 毫秒。设置每条连接最多允许 20 条并发流，分别用 10、20、40 个持续发送请求的并发任务测试。

每个任务收到响应后再发下一次请求，使用独立幂等键，避免命中回放分支。先固定池大小为一，再将池大小改为二，其他条件保持不变。若要研究纯传输行为，测试后端应省略数据库写入并明确标记实验范围。

在只有一条传输连接、每条流占用至少 50 毫秒的理想条件下，流容量给出的稳态吞吐上界为 `20 ÷ 0.05 = 400` 次每秒。这个上界没有计入编码、网络和调度成本，也不能当作真实订单服务的性能指标。

若增加通道后传输连接数没有变化，先检查子通道共享和地址选择。若连接数增加而吞吐不变，再比较后端执行时间、事件循环延迟和并发许可等待。只有确认流排队是主要限制，扩大池才有明确的技术依据。

每组可以预热十秒、采样六十秒并重复三次，分别记录成功数、失败数、延迟分位数和各实例处理量。固定并发实验中，响应越慢，发送速率也会下降；验证固定到达率下的积压还需另设独立的发包时钟。

比较结果时应同时报告超时请求和成功请求的延迟。若慢请求都在截止时间被取消，仅统计成功样本可能出现分位数下降而失败率上升的现象。判断配置是否有效，最终要看相同负载下按时完成的有效订单数。
