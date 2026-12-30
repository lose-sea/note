# FastAPI SSE 服务端推送原理解析：事件编号、断线重连与心跳保活

> 在大模型流式输出、实时任务进度播报与状态监控等场景中，服务端需要持续向客户端单向推送增量数据。Server-Sent Events（SSE）基于标准 HTTP 长连接实现文本事件流，但在生产链路中若缺少事件编号、断点续传、退避重连与心跳保活设计，连接一旦经过代理超时或网络闪断，就会出现数据丢失、静默假死或重连风暴。本文围绕协议机制、FastAPI 异步实现与工程边界展开客观解析。

## 一、SSE 协议本质与长连接传输特征

Server-Sent Events 是 HTML5 规范定义的单向实时通信协议，底层复用标准 HTTP/1.1 或 HTTP/2 连接，无需像 WebSocket 那样执行协议升级握手。服务端只需将响应头 `Content-Type` 设为 `text/event-stream`，即可通过持久连接分块持续输出事件文本。

SSE 的定位是“服务端到客户端”的单向增量推送通道，天然适合状态通知、日志流、AI 逐字输出与行情广播。客户端的反向控制请求仍通过常规 RESTful 接口发送，从而保持无状态网关鉴权与路由体系的统一。

### 1.1 协议帧格式与单向推送模型

SSE 协议采用纯文本行流编码，每条完整事件由若干字段行组成，并以两个连续换行符 `\n\n` 作为事件边界。字段名与字段值之间使用英文冒号分隔，若冒号后紧跟单个空格则该空格会被解析器自动忽略。

协议定义了四个标准字段与一种注释行，其中 `id` 决定游标位置，`event` 决定前端监听器路由，`retry` 决定基础重连间隔，`data` 承载实际消息载荷，而以冒号开头的行则被客户端静默丢弃并可用于保活。

```text
retry: 3000
id: 10042
event: task_progress
data: {"task_id": "job-91", "percent": 65}

: heartbeat 2026-12-30T10:00:00Z

id: 10043
event: task_done
data: {"task_id": "job-91", "status": "ok"}
```

多行文本消息可以通过连续多个 `data:` 行拼接发送，客户端解析器会自动用换行符 `\n` 将同一事件内的多行 `data` 合并后再触发回调。若传输 JSON 数据，通常先序列化为单行紧凑字符串，以避免换行符拆分导致的格式歧义。

### 1.2 三种实时推送方案对比

在选型阶段，工程架构常在 HTTP 长轮询、SSE 与 WebSocket 之间权衡协议开销、代理兼容性与双向通信能力。下表从通信方向、协议层开销、重连机制与网关穿透特性四个维度进行对比。

| 对比维度 | HTTP 长轮询 | Server-Sent Events | WebSocket |
| --- | --- | --- | --- |
| 通信方向 | 半双工轮询模拟 | 服务端向客户端单向推送 | 全双工双向实时通信 |
| 握手与协议 | 每次重连携带完整请求头 | 标准 HTTP，复用现有鉴权 | 需 101 Switching Protocols |
| 断线重连能力 | 依赖业务代码手动实现 | 协议原生支持 `Last-Event-ID` | 协议无内置游标，需自行设计 |
| 代理与防火墙穿透 | 兼容性最高，易受请求频率限制 | 基于 HTTP 流，需关闭响应缓冲 | 部分企业代理会拦截 Upgrade 头 |
| 典型适用场景 | 低频通知与极简兼容场景 | AI 流式输出、进度推送、监控流 | 实时协同编辑、在线对战与IM |

从表中对比可知，当业务核心诉求为服务端单向流式下发且希望沿用既有 HTTP 负载均衡与 JWT 鉴权体系时，SSE 在实现复杂度与协议规范性之间具备明显优势。

## 二、FastAPI 流式响应传输链路

FastAPI 构建在 Starlette 与 ASGI（Asynchronous Server Gateway Interface）规范之上，原生通过 `StreamingResponse` 承接异步生成器，将服务端产生的字节流逐块交付给 Uvicorn 或 Hypercorn 等 ASGI 服务器。

在常规请求处理中，视图函数返回完整对象后框架才会计算 `Content-Length` 并一次性写出响应。而在流式响应模式下，响应采用 HTTP/1.1 的 `Transfer-Encoding: chunked` 分块传输或 HTTP/2 DATA 帧流式发送，连接在生成器退出前始终处于打开状态。

### 2.1 ASGI 流式发送驱动机制

ASGI 规范将 HTTP 响应拆分为 `http.response.start` 与多次 `http.response.body` 事件消息。当生成器每 `yield` 出一段数据块时，Starlette 会调用 ASGI 的 `send` 协程，附带 `more_body=True` 标志指示底层协议栈立即刷出当前分块。

下面的时序图展示了从客户端发起 `EventSource` 请求，经过反向代理与 ASGI 服务器，再到异步生成器持续推送事件与心跳帧的完整调用链路。

```mermaid
sequenceDiagram
    participant C as "客户端 (EventSource)"
    participant P as "反向代理 (Nginx/Gateway)"
    participant A as "ASGI 服务器 (Uvicorn)"
    participant F as "FastAPI 异步生成器"
    C->>P: "GET /events (Last-Event-ID)"
    P->>A: "转发流式请求"
    A->>F: "触发 StreamingResponse 迭代"
    F-->>A: "http.response.start (200 text/event-stream)"
    A-->>C: "返回响应头并保持长连接"
    loop "事件循环驱动"
        F-->>A: "yield 事件帧或心跳注释帧"
        A-->>C: "发送分块数据 (more_body=True)"
    end
```

若异步生成器内部执行了同步阻塞 I/O（例如未异步化的数据库驱动或 `time.sleep`），会直接卡死所属 Worker 的事件循环，导致同一进程内所有并发 SSE 连接的心跳与数据推送同时停滞。因此生成器内必须全程使用 `async/await` 非阻塞接口。

### 2.2 响应头配置与缓冲控制

要使事件帧在生成瞬间直达浏览器而不是滞留在中间缓冲层，响应头必须显式声明禁用缓存与代理缓冲。此外，建议在返回头中明确字符编码为 `utf-8`，防止旧版客户端出现中文解码乱码。

下面这段代码封装了标准 SSE 帧格式化函数，并在 FastAPI 路由中返回带有防缓冲响应头的 `StreamingResponse` 实例。

```python
import json
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

def format_sse(data: dict, event: str = "message", event_id: str | None = None) -> str:
    lines = [f"id: {event_id}"] if event_id is not None else []
    if event:
        lines.append(f"event: {event}")
    payload = json.dumps(data, ensure_ascii=False, separators=(",", ":"))
    return "\n".join([*lines, f"data: {payload}"]) + "\n\n"

@app.get("/events")
async def sse_endpoint():
    headers = {"Cache-Control": "no-cache", "X-Accel-Buffering": "no"}
    return StreamingResponse(event_stream(), media_type="text/event-stream", headers=headers)
```

在路由层组装 `StreamingResponse` 时，除了指定 `media_type="text/event-stream"`，还需附加 `Cache-Control: no-cache`、`Connection: keep-alive` 以及针对 Nginx 的 `X-Accel-Buffering: no`。

对于 HTTP/2 部署场景，需要注意规范禁止响应头中包含 `Connection: keep-alive` 等逐跳（Hop-by-Hop）头部字段。若网关严格校验 HTTP/2 头部合规性，应交由反向代理统一剥离或仅在 HTTP/1.1 场景下附加该头部。

## 三、事件编号设计与断点续传机制

网络闪断、移动端切换基站或客户端页面刷新都会造成 SSE 连接中断。如果服务端只推送内存中的实时广播流而不保存历史事件窗口，客户端重连期间产生的所有状态变更都将永久丢失。

SSE 协议内置的断点续传机制依赖 `id` 字段与 `Last-Event-ID` 请求头配合完成。每次客户端收到带有 `id` 的事件后，会在内部更新最新游标；一旦发生非正常断开并自动重连，客户端会在新请求的 HTTP 头中自动携带 `Last-Event-ID`。

### 3.1 事件编号单调递增约束

事件编号（Event ID）不仅用于唯一标识一条消息，更关键的作用是在重连时确定“从何处继续追平”。因此事件编号必须在一个订阅主题或业务流内满足严格单调递增特性，避免使用随机 UUID 充当游标。

在单机单进程场景下，自增整数序列即可满足需求；但在多 Worker 或分布式集群部署下，若请求落到不同实例，必须依靠集中式序列生成器（如数据库自增主键、Redis Streams ID 或全局单调时间戳加序列号）保证有序性。

同时需注意，SSE 规范规定空字符串 `id:` 会清空客户端记录的最后事件编号，而非保留旧值。若某条控制消息无需推进游标，应直接省略 `id:` 字段行，而不是发送空的 `id:` 行。

### 3.2 基于游标的断点续传

当服务端收到携带 `Last-Event-ID` 请求头的连接时，处理流程应当分为“历史补发（Replay）”与“实时订阅（Live）”两个阶段。若业务客户端不支持原生 `EventSource`（例如使用自定义 `fetch` 流式客户端），则可同时兼容从查询参数读取游标。

以下代码演示了将事件持久化到关系型数据库事件表作为游标账本的 SQL 表结构与增量追平查询语句，适用于需要跨进程重启保留历史事件的场景。

```sql
CREATE TABLE sse_event_log (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    stream_key VARCHAR(128) NOT NULL,
    event_name VARCHAR(64) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_sse_event_log_key_id
    ON sse_event_log (stream_key, id ASC);

-- 客户端重连后按游标查询增量补发事件
SELECT id, event_name, payload
FROM sse_event_log
WHERE stream_key = :stream_key
  AND id > :last_event_id
ORDER BY id ASC
LIMIT 200;
```

从历史补发切换到实时订阅的瞬间存在典型的“并发交界竞态”：如果在执行历史查询之后、挂载实时订阅器之前恰好产生新事件，就会造成漏推；若先挂载订阅器再查库，则可能发生重复推送。

解决该竞态的标准模式是“先订阅、再回放、按 ID 去重”。服务端先注册实时通道缓存队列，随后查询数据库历史记录并输出，记录已下发的最大编号 `cursor_id`；进入实时消费阶段时，凡是编号小于等于 `cursor_id` 的实时消息直接跳过即可。

```python
async def replay_and_stream(stream_key: str, last_id: int, live_queue, repo) -> AsyncGenerator[str, None]:
    cursor_id = last_id
    async with subscribe_channel(stream_key, live_queue):
        missed_events = await repo.fetch_after(stream_key, cursor_id)
        for ev in missed_events:
            if ev.id > cursor_id:
                cursor_id = ev.id
                yield format_sse(ev.payload, ev.event_name, str(ev.id))
        while True:
            ev = await live_queue.get()
            if ev.id <= cursor_id:
                continue
            cursor_id = ev.id
            yield format_sse(ev.payload, ev.event_name, str(ev.id))
```

### 3.3 多节点事件存储选型

在实际分布式架构中，历史事件窗口并非需要无限期保存，通常只需覆盖短暂断线窗口（例如数分钟至数小时）即可。因此可依据数据保留周期与吞吐特征选择不同的存储介质。

若系统已引入 Redis，利用 `Redis Streams` 的 `XADD` 与 `XREAD`/`XRANGE` 天然契合 SSE 模型：Redis 自动生成的 `<millisecondsTime>-<sequenceNumber>` 满足全局递增，且 `MAXLEN ~` 支持近似裁剪，避免内存无限膨胀。

若消息需要结合事务一致性（如订单状态变更必须与事件发送同库提交），则采用数据库 Outbox 事件表配合定时清理任务更为稳妥，能够彻底杜绝数据库提交成功但消息总线投递失败引发的幽灵状态。

## 四、断线重连策略与退避抖动控制

浏览器原生 `EventSource` 对象内置自动重连能力，当连接非服务端主动返回 HTTP 204 或客户端调用 `.close()` 关闭时，客户端会在等待一段间隔后自动发起新连接。

然而，默认值往往不能适配大规模并发场景。若服务端发生短暂重启或网关配置热加载导致大量连接同时断开，统一固定间隔重连会瞬间制造与原连接规模相当的并发建连脉冲，引发服务雪崩。

### 4.1 原生 retry 重连机制

服务端可以在流式响应的首条消息或任意事件中下发 `retry: <milliseconds>` 字段，动态覆盖客户端的重连等待时间。客户端收到该指令后，会更新内部重连计时器直至下一次收到新的 `retry` 值或连接销毁。

需要注意的是，当服务端判定业务任务已彻底完结（例如推理结束或任务终止）且不再需要客户端重连时，单纯断开连接并不能阻止 `EventSource` 发起重试。此时通常采用两种规范做法：一是下发终结事件由客户端主动调用 `close()`；二是在重连请求到达时若识别任务已完结，直接返回状态码 `204 No Content`，原生 `EventSource` 收到 204 后会永久停止重连。

### 4.2 指数退避与随机抖动

浏览器原生 `retry` 只能设置静态间隔，无法自主实现指数退避。针对自定义 `fetch` + `ReadableStream` 客户端，或需在服务端配合限流保护的场景，必须在重连算法中引入指数退避（Exponential Backoff）与随机抖动（Jitter）。

假设一个推导演示场景：某服务节点当前承载 2,000 个在线 SSE 连接，因节点滚动更新同时断开。若全部客户端固定使用 `retry: 3000`（3 秒），则在断线后的第 3 秒瞬间将涌入 2,000 个带鉴权与历史补发查询的建连请求，峰值建连速率达到 2,000 req/s。

若改用上限为 30 秒的指数退避叠加 Full Jitter 抖动策略（首轮基础间隔 2 秒，抖动范围 `[0, 2000ms]` 均匀分布，随后逐轮翻倍），同样在假设均匀分布的推导演示下，首轮 2,000 个重连请求将分散在 2 秒窗口内，平均建连速率降至 1,000 req/s；若初始窗口设为 5 秒，则可进一步平滑至 400 req/s，大幅降低网关与数据库补发查询的瞬时冲击。

服务端也可以在握手阶段或控制事件中向客户端下发结构化的重连策略参数，以下 JSON 配置展示了推荐的策略契约结构。

```json
{
  "reconnect_policy": {
    "base_delay_ms": 1500,
    "max_delay_ms": 30000,
    "backoff_multiplier": 2.0,
    "jitter_ratio": 0.4,
    "max_retries": 12
  },
  "cursor_expired_action": "full_snapshot_reload"
}
```

### 4.3 失效游标与重连边界

由于历史事件日志通常设有过期时间（TTL）或最大保留条数限制，长时间断线的客户端携带的 `Last-Event-ID` 可能已被服务端清理。如果服务端未加校验直接将其视作有效起点继续推送最新消息，客户端就会在毫无察觉的情况下跳过中间缺失的大量状态变更。

工程上的严谨做法是在重连入口比对客户端传入的 `Last-Event-ID` 与当前存储中仍保留的最早可用编号 `min_available_id`。一旦发现 `last_id < min_available_id - 1`，服务端应立即下发一条特殊的 `event: cursor_expired` 控制帧，通知客户端执行全量快照接口拉取最新基线状态后再恢复增量订阅。

## 五、心跳保活机制与连接生命周期

一条处于空闲等待状态的 SSE 连接在网络层面上没有任何数据包交互。若业务事件产生间隔较长（例如等待异步任务执行或用户长时间无新消息），链路中的防火墙、NAT 网关或负载均衡器会认为该连接已死，并在 30 秒至 60 秒后静默切断 TCP 连接。

静默断连的危害在于两端认知不同步：代理已清理会话表项，客户端却仍在死等下一个事件，服务端协程也持续挂起占用内存。因此必须引入定时心跳保活与双向断连感知机制。

### 5.1 注释帧心跳与超时选型

SSE 协议规范允许发送以英文冒号 `:` 开头的注释行（例如 `: ping\n\n`）。浏览器原生 `EventSource` 在底层收到注释行后会重置读取超时状态并识别 TCP 链路存活，同时不会触发任何 `onmessage` 或自定义事件回调，从而实现业务零侵入的保活效果。

部分自定义客户端库（如基于 `fetch` 自行解析行流的封装）如果未过滤注释行或需要感知服务端存活状态，则可约定轻量级的 `event: heartbeat` 心跳事件，由客户端解析层统一拦截丢弃并刷新本地看门狗定时器。

心跳周期的选择必须严格小于全链路中最短的空闲读超时阈值，并留出足够的网络延迟与事件循环调度余量。下表以常见组件默认值与假设边界为例，展示各层级超时的联动关系。

| 链路层级 | 典型默认空闲超时 | 推荐配置策略 | 与心跳周期联动关系 |
| --- | --- | --- | --- |
| 云厂商 SLB / ALB | 60 秒 | 上调至 120～300 秒 | 心跳间隔需小于该值的 1/3 |
| Nginx 反向代理 | `proxy_read_timeout 60s` | 根据业务调至 120～300 秒 | 连续丢失 2～3 次心跳后才允许超时 |
| Uvicorn ASGI 层 | `--timeout-keep-alive 5s` | 仅作用于请求间隙，流中不中断 | 仍建议保持适度值防半开连接堆积 |
| FastAPI 应用心跳 | 无默认心跳 | 固定 15～20 秒发送 `: ping\n\n` | 保证远小于 60 秒最小代理超时门槛 |

### 5.2 双向感知客户端断开连接

当浏览器标签页关闭或移动端切入后台杀死进程时，客户端若正常发送 TCP FIN 包，ASGI 服务器会触发 `http.disconnect` 消息。FastAPI 可通过 `await request.is_disconnected()` 轮询或依赖 Starlette 的内部断连监听感知连接终止。

需要特别留意的是，在结合 `asyncio.wait_for` 等待业务队列期间，如果业务长期无消息且尚未到心跳触发时间，仅靠单次 `await queue.get()` 无法及时响应客户端关闭。采用较短的心跳周期（如 15 秒）配合 `request.is_disconnected()` 检查，能够确保孤儿协程在最多一个心跳周期内被清理回收。

下面展示一段兼具定时心跳、断连检测以及应用级优雅停机信号感知的 FastAPI 异步生成器核心实现。

```python
import asyncio
from fastapi import Request

async def sse_event_generator(request: Request, queue: asyncio.Queue, shutdown_event: asyncio.Event):
    heartbeat_interval = 15.0
    try:
        while not shutdown_event.is_set():
            if await request.is_disconnected():
                break
            try:
                msg = await asyncio.wait_for(queue.get(), timeout=heartbeat_interval)
                yield format_sse(msg["data"], msg["event"], str(msg["id"]))
            except asyncio.TimeoutError:
                yield ": ping\n\n"
    finally:
        await release_subscription(queue)
```

### 5.3 优雅停机与资源回收

当服务执行滚动发版或接收到 `SIGTERM` 信号时，Uvicorn 会等待正在进行的请求在 `--timeout-graceful-shutdown` 规定时间内完成。然而 SSE 本质上是长生命周期甚至无限期的流，如果不主动退出生成器循环，就会直接拖垮停机流程，最终被容器编排平台用 `SIGKILL` 强制杀灭。

正确的设计是在 FastAPI 的 `lifespan` 生命周期钩子中维护一个全局 `asyncio.Event` 作为停机信号。收到 `SIGTERM` 时立即置位该事件，并向各活跃队列广播结束唤醒或等待极短超时退出；同时在 `finally` 块中完成订阅注册表摘除、数据库连接归还与内存队列清空，确保客户端得以有序重连至新版本节点。

## 六、反向代理缓冲与网关穿透配置

在本地开发环境直连 Uvicorn 端口时，SSE 流往往能即时吐出数据；一旦上线经过 Nginx、Envoy 或 Ingress 网关，常出现客户端长久无响应，直到缓冲区攒满或连接关闭才一次性涌出大量历史帧的现象。

这类问题的根源几乎全部集中在代理层的响应缓冲（Response Buffering）、压缩中间件缓冲以及超时切断配置三个方面。

### 6.1 代理缓冲导致首包阻塞

默认情况下，Nginx 为保护上游并发效率会开启 `proxy_buffering on`，先将上游吐出的响应体写入内存缓冲区（通常为 4KB 或 8KB），攒满一页或连接结束后再统一发送给客户端。对于每条仅百余字节的 SSE 消息而言，这意味着几十条事件会被死死扣在代理内存中。

除了在网关层显式关闭缓冲，若链路中存在 Gzip 或 Brotli 动态压缩中间件，压缩算法同样会为了追求压缩率而积攒足够字节块才输出帧。因此针对 `text/event-stream` 类型响应，必须同时禁用代理缓冲与响应体压缩。

在 Kubernetes Ingress 或 Nginx 注解与 FastAPI 启动参数协同配置中，推荐采用如下结构化声明。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fastapi-sse-ingress
  annotations:
    nginx.ingress.kubernetes.io/proxy-buffering: "off"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "180"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "180"
    nginx.ingress.kubernetes.io/enable-cors: "true"
    nginx.ingress.kubernetes.io/configuration-snippet: |
      gzip off;
      chunked_transfer_encoding on;
```

### 6.2 网关超时与连接保持

即使 FastAPI 返回了 `X-Accel-Buffering: no` 响应头，部分托管型云网关或安全 WAF 仍可能忽略该私有头部，仅认自身控制台的流式超时开关或全局空闲超时设置。因此上线前必须针对真实网关链路的端到端行为进行验证。

在命令行环境下，可以使用 `curl` 配合 `-N`（禁用本地输出缓冲）参数与 `-i` 查看真实响应头，并模拟传入 `Last-Event-ID` 验证断点续传和心跳注释行是否按期输出。

```bash
# 验证流式即时输出与响应头（禁止缓冲）
curl -N -i -H "Accept: text/event-stream" \
  "http://127.0.0.1:8000/api/v1/stream?topic=jobs"

# 模拟断线重连携带游标请求增量补发
curl -N -H "Accept: text/event-stream" \
  -H "Last-Event-ID: 10042" \
  "http://127.0.0.1:8000/api/v1/stream?topic=jobs"
```

## 七、并发容量估算与背压治理思路

与常规短连接 API 的“请求即走”模型不同，SSE 长连接在服务端长期占用文件描述符、协程栈空间、订阅队列内存以及周期性心跳唤醒的 CPU 时间片。在规划集群容量时，评估维度必须从单纯的 QPS 转向“在线连接数（Concurrent Connections）× 事件扇出速率”。

如果缺乏连接上限控制与慢消费者隔离，少数网络阻塞的客户端会让服务端写出缓冲区不断堆积，最终引发整个 Worker 进程发生 OOM（Out Of Memory）崩溃。

### 7.1 单节点内存与句柄推导

下面通过一组明确的假设输入进行容量推导演示，以量化评估单机承载边界：假设单台 FastAPI 工作进程允许维持 5,000 个并发 SSE 连接，每个连接关联的异步协程上下文、Socket 缓冲区及固定长度内存队列合计占用约 24 KB 内存，且心跳间隔设为 15 秒。

在这组假设输入下，5,000 个连接的基础内存占用约为 `5,000 × 24 KB ≈ 117 MB`；同时每秒由空闲心跳唤醒的帧发送频率为 `5,000 / 15 ≈ 333` 帧/秒。若同时考虑 Python 进程基础运行时开销与并发业务计算缓冲，单 Worker 通常需预留 512 MB 以上安全内存，并且操作系统 `ulimit -n`（最大文件描述符限制）必须远大于单机总连接数与上游数据库连接池之和（例如设为 65535）。

需要注意的是，上述数字仅用于静态容量估算演示，实际运行中的内存峰值还高度依赖业务事件载荷大小、序列化频率以及序列化临时对象的 GC 回收周期。

### 7.2 慢消费者队列背压控制

在发布订阅（Pub/Sub）扇出模式下，如果向每个连接分配无界队列 `asyncio.Queue(maxsize=0)`，一旦某个客户端网络极差导致底层 TCP 发送窗口归零，ASGI `send` 就会阻塞，进而导致该连接的消费协程停止从队列读取数据，队列长度随即无限增长。

防范慢消费者拖垮全局的核心手段是使用有界队列并制定明确的丢弃或踢出策略。例如为每个连接配置 `asyncio.Queue(maxsize=100)`：当生产端向队列投递消息触发 `QueueFull` 时，视业务语义选择“丢弃最旧消息保留最新状态”（适合进度条与行情），或下发警告后主动断开该慢连接迫使其通过 `Last-Event-ID` 重新同步全量状态。

下表总结了 SSE 线上运行中常见异常现象、底层成因与对应的工程治理措施。

| 异常现象 | 底层根因分析 | 工程治理方案 |
| --- | --- | --- |
| 事件延迟数秒后批量到达 | Nginx `proxy_buffering` 或压缩中间件攒包 | 添加 `X-Accel-Buffering: no` 并在网关关闭缓冲与 Gzip |
| 空闲 60 秒后静默断连 | 防火墙或 SLB 空闲读超时小于静默间隔 | 每 15～20 秒发送 `: ping\n\n` 注释帧保持活跃 |
| 重连后丢失断线期间数据 | 未实现 `id` 编号或未按 `Last-Event-ID` 补发 | 接入单调递增游标与短期历史事件窗口回放机制 |
| 发布更新后连接不释放 | 阻塞在无限等待队列，未监听停机信号 | 引入 `shutdown_event` 并在 `lifespan` 通知生成器退出 |
| 服务内存随运行时间持续攀升 | 断连未清理订阅表或慢消费者无界队列堆积 | 使用有界队列与 `try...finally` 强制回收订阅句柄 |

## 八、核心技术要点与上线检查清单

FastAPI 结合 SSE 构建服务端推送系统时，稳定性并不取决于单一框架 API 的调用，而在于协议语义、代理链路、游标存储与协程生命周期四层之间的协同配合。

### 8.1 架构设计核心要点

- **传输层透明穿透**：确保全链路关闭响应缓冲与流式响应体压缩，响应头严格符合 HTTP/1.1 与 HTTP/2 协议规范。
- **游标语义严格递增**：避免使用无序标识充当事件编号，历史补发与实时流交界处必须遵循“先订阅、再回放、按 ID 去重”原则。
- **重连与保活防御性**：结合 `EventSource` 原生 `retry` 与自定义退避抖动平滑重连风暴；通过短周期注释帧心跳穿透中间件空闲超时限制。
- **资源边界可控**：强制采用有界订阅队列隔离慢消费者，配合 `is_disconnected()` 与停机事件实现毫秒级优雅退出。

### 8.2 生产上线前检查清单

- 确认 FastAPI 路由内所有数据查询与等待逻辑均为异步非阻塞实现，无同步阻塞调用卡死事件循环。
- 确认每条需断点续传的事件均携带单调递增 `id:` 字段，且已实现基于 `Last-Event-ID` 的历史回放与过期游标重置通知。
- 确认已实现定时 `: ping\n\n` 心跳帧（周期小于网关空闲超时 1/3），并在 `finally` 块中完成订阅队列注销与资源释放。
- 确认任务终结场景会返回明确结束事件或 HTTP 204 状态码，防止客户端在任务结束后无限发起无效重连。
- 确认负载均衡、Ingress、Nginx 与 CDN 层均已关闭响应缓冲并调大流式读超时，且已通过 `curl -N` 验证首包即时到达。
- 确认服务器与容器配置已调高 `ulimit -n` 文件描述符上限，并基于最大并发连接数设置内存限制与连接数保护阈值。
