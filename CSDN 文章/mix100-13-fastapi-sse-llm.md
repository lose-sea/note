# FastAPI 对接大模型流式输出：SSE 协议实战、断连取消与背压控制

> 大模型推理动辄耗时数十秒甚至数分钟，若采用传统同步等待模式，网关超时、白屏焦虑与算力空转将接踵而至。构建生产级 FastAPI SSE 流式网关，真正的难点从不是返回几行文本，而是将客户端断连实时传导至上游推理引擎、在慢消费下守住内存红线，并穿透多层反向代理的缓冲陷阱。

在企业级 AI 应用落地中，交互体验高度依赖「首字延迟（TTFT）」与「增量吐字稳定性」。很多团队原型期仅凭几行 `StreamingResponse` 就能跑通演示，一旦接入真实流量，便会遭遇页面卡死后整段文本突然弹出、用户关闭页面后 GPU 仍在空跑生成上千 Token、或高并发下网关内存暴涨等故障。本文从底层协议、ASGI 运行时到反向代理调优，系统拆解 FastAPI 流式网关的工程实践。

---

## 一、大模型流式为何首选 SSE

在为大模型对话接口选型流式传输协议时，架构师通常会在短轮询、WebSocket 与 Server-Sent Events（SSE）之间权衡。由于大模型推理在单轮对话中具有鲜明的「请求一次、单向连续推送、结束后连接即收口」特征，协议的匹配度直接决定了服务端连接管理复杂度与基础设施成本。

| 评估维度 | HTTP 短轮询 | WebSocket | Server-Sent Events（SSE） |
| :--- | :--- | :--- | :--- |
| **通信方向** | 客户端单向拉取 | 全双工双向通信 | 服务端向客户端单向推送 |
| **传输载体** | 标准 HTTP 请求 | 协议升级为独立 TCP 帧 | 标准 HTTP 持久响应流 |
| **鉴权与兼容** | 原生兼容所有请求头 | 浏览器原生传 Header 受限 | 可结合 `fetch` 自由携带 `Authorization` |
| **多路复用** | 受限于短连接建连开销 | 每条连接独立占用长连接 | 原生享受 HTTP/2 多路复用 |

### 1.1 短轮询与长连接痛点

若采用短轮询，客户端每隔数百毫秒就需向后端询问最新文本片段。这种模式在推理初期制造大量空转请求、放大 TLS 握手与鉴权开销，并在多副本扩容时迫使服务频繁把中间 Token 写入 Redis，平白增加网络跳数与延迟抖动；长轮询虽减少了空包，但每次分片返回后仍需重建请求上下文，高并发下负担依然沉重。

### 1.2 协议对比与 HTTP/2

WebSocket 虽然支持全双工双向通信，但对于严格遵循「提问—生成」模型的文本对话场景而言，双向通道显得过重且缺乏必要性。浏览器原生的 `WebSocket` 构造函数无法直接自定义 `Authorization` 请求头，工程上常被迫把令牌放进 URL 查询参数，极易在网关访问日志与代理记录中泄露敏感凭据；此外，WebSocket 依赖负载均衡器配置 `Upgrade` 协议升级和有状态连接粘滞，一旦遇到不支持协议升级的老旧企业防火墙或透明代理，握手就会直接失败。

### 1.3 HTTP/2 多路复用优势

SSE 本质上就是一个响应头声明为 `text/event-stream` 的标准 HTTP 响应流。在 HTTP/1.1 时代，浏览器对同一域名通常存在 6 个并发连接限制，用户在多个标签页同时发起对话或并发加载附件接口时，极易触发队头阻塞；而升级至 HTTP/2 后，多个 SSE 流可以在同一条底层 TCP 连接上通过独立的 Stream ID 多路复用（通常支持上百个并发流），既彻底消除了连接上限瓶颈，又免去了重复的 TLS 慢启动开销，还能无缝复用现有的 Bearer Token 鉴权、限流与链路追踪中间件。

---

## 二、SSE 线缆格式与响应头设计

理解 SSE 的线缆格式（Wire Format）是排查前端解析异常、事件丢失与代理截断的基础。SSE 并非二进制协议，而是一种严格依赖换行符分隔的纯文本流格式，每一条完整消息由若干字段行组成，并以两个连续换行符 `\n\n` 作为单次事件的结束边界。

### 2.1 四大标准字段语义解析

W3C EventSource 规范定义了四个核心字段，大模型网关通常重点使用前两个，并在需要断点续传或精细控制重连策略时补充其余字段：

1. **`data:` 字段**：承载核心业务负载。OpenAI 兼容接口通常将每个增量分片序列化为单行 JSON 置于 `data: ` 之后。若单条文本本身包含物理换行符，协议要求拆分为多行连续的 `data:`，接收端会自动用换行符将其拼接还原；因此服务端应始终禁用 JSON 缩进换行，以降低额外字符串切片开销。
2. **`event:` 字段**：指定自定义事件类型名称，例如 `delta`、`tool_call`、`error` 或 `done`。若省略该字段，客户端默认将其归类为 `message` 事件。在复杂智能体场景下，利用 `event:` 区分「正文输出」与「工具调用中间态」，能让前端无需反序列化整条报文即可完成状态路由。
3. **`id:` 字段**：为当前事件赋予全局唯一或单调递增序号。当移动网络发生闪断并触发自动重连时，客户端会在新请求的 HTTP 头中携带 `Last-Event-ID`，使服务端能够从缓存中精准补发断线期间漏掉的增量切片。
4. **`retry:` 字段**：以毫秒为单位告知客户端断线后的默认重连等待时间。需要注意的是，由于对话上下文往往超出 URL 长度限制，业内普遍采用 POST 请求配合 `fetch` 读取 `ReadableStream` 来解析 SSE，此时重连逻辑由业务代码接管，服务端仍应在关键异常前显式关闭流以阻止无意义重试。

### 2.2 注释心跳与重连退避

SSE 规范明确规定，所有以英文冒号 `:` 开头的行均为注释行，接收端解析器会直接静默丢弃，不会触发任何业务事件回调。这一设计恰恰是实现无侵入式心跳保活的理想机制。

当推理模型进入长思考阶段（例如先生成数千字隐式推理过程，或等待外部检索与数据库查询返回）时，上游在 20 至 40 秒内可能不会向前端吐出任何有效文本。若此时下游通道完全没有字节流动，浏览器、Nginx 或云厂商四层负载均衡器的空闲超时定时器就会被触发并强行切断连接。通过定时器每隔 10 至 15 秒向下游发送一行 `: keep-alive\n\n`，既能刷新沿途所有中间节点的活跃计时器，又不会污染前端的 Markdown 渲染缓冲区。

### 2.3 响应头与 MIME 规范

在 FastAPI 中使用 `StreamingResponse` 返回流式数据时，仅仅指定 `media_type="text/event-stream"` 远远不够，生产环境必须显式补齐一组控制编码、缓存与代理行为的响应头：

- **`Content-Type: text/event-stream; charset=utf-8`**：强制声明 UTF-8 字符集，防止部分老旧代理对中文多字节字符按默认编码错误解码。
- **`Cache-Control: no-cache, no-transform`**：`no-cache` 阻止中间代理或浏览器缓存分片响应；`no-transform` 则禁止 CDN 和优化中间件对响应体进行内容改写或二次打包。
- **`Connection: keep-alive`**：在 HTTP/1.1 回源链路上显式维持长连接语义，降低回源端口频繁进入 TIME_WAIT 状态的概率。
- **`X-Accel-Buffering: no`**：专门针对 Nginx 及其衍生网关的控制头，直接从应用层关闭当前响应的缓冲开关。

---

## 三、断连检测与上游推理取消传播

在按 Token 计费或自建 GPU 集群提供推理服务的场景下，客户端断连检测是关乎真实算力成本的核心防线。假设用户发起了一个需要生成两千字长文的请求，在输出到第一百字时觉得回答跑偏，便直接点击「停止生成」按钮或关闭了浏览器标签页。如果 FastAPI 服务端没有把中止信号及时传播给上游推理引擎（如 OpenAI API、vLLM 或 TGI），后端异步生成器依然会把剩余全部 Token 拉取完并丢进无人读取的套接字缓冲区，白白浪费昂贵的 GPU 计算周期与显存 KV Cache 槽位。

### 3.1 轮询断连的固有盲区

FastAPI 基于 Starlette 构建，其 `Request` 对象提供了 `await request.is_disconnected()` 方法。很多早期教程会建议在 `async for chunk in upstream:` 循环体每次迭代前检查一次 `is_disconnected()`。这种写法在高频吐字期间看似有效，实则存在致命盲区：如果客户端在服务器苦等上游吐出第一个 Token（即 TTFT 阶段）时就已经取消了请求，外层协程此时正死死阻塞在 `await upstream.__anext__()` 的网络读取上，循环体根本没有机会推进到下一轮检查，整条链路只能硬生生等到首包返回甚至上游超时后才能察觉客户端早已离开。

### 3.2 ASGI 断连事件监听

要做到毫秒级零延迟感知断连，必须利用 ASGI 协议的底层事件通道。在 ASGI 规范中，当客户端关闭 TCP 连接（发送 FIN 或 RST 包）时，Uvicorn 或 Hypercorn 等 ASGI 服务器会立刻向请求的 `receive` 队列投递一条类型为 `{"type": "http.disconnect"}` 的消息。因此，更严谨的架构是将「监听断连信号」与「消费上游模型流」拆分为两个并发协程任务：

1. 启动专用的看门狗协程（Watcher），持续等待 `await request.is_disconnected()` 返回 `True`（其底层即在检测 `http.disconnect` 事件），一旦触发便立即向生产任务发起取消请求。
2. 主生产协程（Producer）专心拉取上游模型流，将格式化后的事件投递给内部通信队列。
3. 当看门狗检测到客户端离开，或者响应生成器自身因连接关闭被框架抛入 `CancelledError` 时，立即调用 `prod_task.cancel()` 打断正在挂起的网络等待。

### 3.3 取消上游流止损算力

仅仅取消本地 Python 协程还不够，必须在 `try ... finally` 代码块中显式关闭底层 HTTP 客户端的流对象与连接句柄，例如调用 `await stream.aclose()` 或依赖 `async with client.stream(...)` 退出上下文释放连接。一旦 FastAPI 网关向自建的 vLLM、SGLang 或 Ollama 引擎主动发送 TCP FIN 报文，推理引擎的 HTTP 服务层便会感知下游断开，进而从连续批处理调度队列中将该请求对应的 Sequence 标记为 `ABORTED`，立刻回收占用的显存 KV Cache 块供其他并发用户使用。实测表明，在长文本生成业务中落地全链路取消传播，通常能直接节省 15% 至 30% 的无效 GPU 算力消耗。

---

## 四、背压控制与慢消费者内存防护

在流式网关架构中，「上游生产快、下游消费慢」是引发服务容器 OOM（内存溢出）的头号元凶。大模型推理引擎在生成常规文本时，吐出速度可达每秒 80 至 150 个 Token；而处于地铁弱网环境的移动客户端，或是正在执行复杂 Markdown 语法树重绘与代码高亮的浏览器标签页，其消耗 TCP 接收窗口的速度往往远低于服务端生产速度。

### 4.1 慢消费引发内存膨胀

当下游消费者读取速度变慢时，客户端操作系统的接收窗口迅速缩小，进而填满服务端内核的 TCP 发送缓冲区（`SO_SNDBUF`）。此时在异步框架层面，`StreamingResponse` 底层向 Uvicorn 写入数据时触发流控阈值（`transport.pause_writing()`），写协程开始挂起等待。然而，如果业务代码在接入上游流时，先用无界列表或无界 `asyncio.Queue()` 把上游吐出的数据一股脑全拉进进程内存，再试图慢慢转发给客户端，内存中就会瞬间堆积成百上千个待发送的文本块。当几百个慢速用户同时在线请求长文生成时，Worker 进程的堆内存会在数十秒内飙升至数 GB，最终触发容器平台的 OOM Killer 强行杀掉整个进程，连带影响同一实例上的所有正常对话。

### 4.2 有界队列与背压传导

解决慢消费者问题的核心原则是建立端到端的背压传导机制（Backpressure Propagation），绝不允许上游拉取速度脱离下游消费能力而无限超前。架构上应当通过一个**固定容量的有界异步队列（`asyncio.Queue(maxsize=N)`）**将「上游拉取」与「下游发送」隔离：

```text
[上游 LLM] --(流式拉取)--> [生产协程] --(满则阻塞)--> [有界 Queue(32)] --> [SSE 生成器]
                               ^                                               |
                               +--------(断连触发 cancel 信号)-----------------+
```

在这套模型中，一旦下游客户端停止消费导致队列迅速达到 `maxsize`（例如 32 个分片），生产协程便会优雅地挂起在 `await queue.put(item)` 上并让出事件循环，暂停从底层 `httpx` 套接字读取下一个数据包。随后内核接收缓冲区填满，TCP 协议栈通过零窗口通告把背压自然地反向传导给上游网关乃至推理引擎，将单条并发连接的内存占用死锁在数百 KB 的常数级别。

### 4.3 微批合并与心跳保活

除了有界队列，在高频吐字场景下还需防范「小包风暴」带来的调度损耗。部分自建引擎会逐个 Token 甚至逐个字节推送分片，若每个单字符都封装一次完整 JSON 并触发一次 ASGI `send()` 调用，序列化与上下文切换开销会急剧放大。工程上可在消费端引入轻量级微批合并（Micro-batching）：当发现队列中已有积压数据时，将 20 至 40 毫秒内到达的连续纯文本 Delta 合并为单条 `event: delta` 发送，既不引起人眼可察觉的卡顿，又能成倍降低网络包数量；同时利用 `await asyncio.wait_for(queue.get(), timeout=15.0)` 捕获空闲超时，顺手输出 `: keep-alive\n\n` 心跳包，兼顾低延迟与长连接保活。

---

## 五、反向代理缓冲与网关超时陷阱

许多团队在本地直接连接 `localhost:8000` 调试 FastAPI SSE 时，打字机效果丝滑流畅；可代码一旦部署至测试或生产环境，前端页面就像冻结了一样，静默十几秒甚至几十秒后把整段长文一瞬间全量渲染出来。这类故障几乎百分之百是由沿途的反向代理、负载均衡器或 CDN 启用了响应缓冲所致。

### 5.1 Nginx 缓冲导致整段吐出

Nginx 默认开启 `proxy_buffering on`。在这一模式下，Nginx 会先把后端 FastAPI 发来的几十字节 SSE 事件攒在内存缓冲区（通常为 4KB 或 8KB），甚至在超出内存阈值时落盘写入临时文件，直到缓冲区被填满或者后端主动关闭连接，才一次性刷写给客户端。虽然前文在 FastAPI 响应头中加上了 `X-Accel-Buffering: no`，但为避免业务代码改动误删响应头并统一约束超时策略，生产环境的 Nginx 路由仍应显式锁定以下代理参数：

```nginx
location /api/v1/chat/stream {
    proxy_pass http://fastapi_upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    gzip off;
    chunked_transfer_encoding on;
    proxy_read_timeout 300s;
}
```

### 5.2 Gzip 压缩与超时配置

除缓冲开关外，`gzip` 与 Brotli 动态压缩是另一个极易被忽略的「隐形缓冲器」。无损压缩算法为了保证压缩率，内部必须维护一定大小的滑动字典窗口，攒够成块字节后才会输出压缩后的比特流。这意味着即便关闭了 `proxy_buffering`，只要代理层或 CDN 对 `text/event-stream` 类型开启了动态压缩，前端的逐字吐出效果依然会退化为间歇性的整块爆发。因此必须对流式路径明确配置 `gzip off;`，并确保全局 `gzip_types` 排除事件流类型。同时，Nginx 默认的 `proxy_read_timeout` 仅为 60 秒，应配合前文的 15 秒注释心跳将读超时适度放宽至 180 秒或 300 秒，防止大模型长思考期间被误判超时切断。

### 5.3 CDN 与七层网关调优

当流量穿过云原生网关或 CDN 时，需逐跳排查底层组件：Kubernetes Ingress-Nginx 须补充 `nginx.ingress.kubernetes.io/proxy-buffering: "off"` 注解；Envoy 或 Istio 网格下，流式路由须绕过会全量缓存响应体的 Lua 或 Wasm 审计插件；部分 CDN 的自动代码压缩功能也会缓存完整文本流，需在路径规则中关闭内容改写。此外，内网交付场景还应提前实测终端安全软件对明文长连接流的扫描行为。

---

## 六、结构化事件与流中异常封装

真实智能体系统很少只输出纯粹的平铺文本，通常需要在同一条流里交叉下发思考过程、工具调用参数、知识库引用来源与正文内容。清晰规范的事件分帧协议，能够大幅降低前端状态机的维护成本与边界异常率。

### 6.1 增量文本与工具调用

在多阶段输出场景中，建议采用「`event:` 事件分流 + 扁平化 JSON 信封」的组合设计：使用 `event: thinking` 承接深度推理模型的思考过程片段，供前端放入可折叠面板；使用 `event: delta` 承接最终正文的增量文本块；当模型触发外部函数调用时，通过 `event: tool_call` 透传包含 `index` 与 `arguments` 增量字符串的片段，方便下游按索引位置拼接出完整参数，若工具由服务端代为执行，还可额外推送 `event: tool_status` 告知前端「正在检索外部接口」，显著缓解空白等待带来的交互焦虑。

### 6.2 结束哨兵与断点续传

OpenAI 规范惯用纯文本 `data: [DONE]\n\n` 作为流尾哨兵，但混合纯文本与 JSON 字符串往往会迫使前端在每次解析前额外编写特判分支，且在连接意外腰斩时无法区分正常收口与异常断线。更优雅的工程实践是在末尾先发一条包含 Token 用量统计（配合 `stream_options` 开启）及 `finish_reason` 的 `event: meta` 事件，再发送结构化的 `event: done` 事件（必要时按生态兼容需求保留 `[DONE]`）。配合递增的 `id:` 字段与 Redis 短期分片缓存，当弱网客户端携带 `Last-Event-ID` 重连时，网关即可迅速补齐断线缺口并无缝切回实时流。

### 6.3 响应已发出后异常封装

这是流式接口开发中最容易踩中的逻辑陷阱：当 FastAPI 刚开始向客户端输出 `StreamingResponse` 时，HTTP `200 OK` 状态码与响应头就已经作为首包数据发往网络了。如果在生成到第五十个 Token 时，突然遭遇上游 API 触发限流（429）、内容安全审查拦截、上下文窗口溢出或下游工具超时，服务端**绝对不可能再把已经发出的 HTTP 状态码改写为 `500` 或 `502`**。如果此时在生成器内直接抛出未捕获异常，Uvicorn 只能打印堆栈并粗暴切断底层 TCP 连接，客户端根本无法区分这是本地断网还是模型报错，甚至可能触发浏览器自动重连造成雪崩。正确的做法是在生产协程内层捕获所有业务异常，先打印包含 `trace_id` 的完整日志，再向下游推送一条标准 `event: error` 事件携带错误码与友好提示语，最后平稳结束生成器并回收全部连接资源。

---

## 七、生产级 FastAPI 流式端点

下面将断连看门狗、有界背压队列、空闲心跳保活与流中异常封装整合为一个紧凑且可直接投产的 FastAPI 端点骨架，所有并发原语均隔离在单次请求作用域内，不存在跨请求状态污染风险。

### 7.1 断连感知与任务取消

```python
import asyncio, json
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse

app = FastAPI()

def sse_pack(event: str, data: dict, eid: int | None = None) -> str:
    id_row = f"id: {eid}\n" if eid is not None else ""
    return f"event: {event}\n{id_row}data: {json.dumps(data, ensure_ascii=False)}\n\n"

@app.post("/api/v1/chat/stream")
async def chat_stream(request: Request):
    q: asyncio.Queue[str | None] = asyncio.Queue(maxsize=32)

    async def producer():
        stream = mock_upstream()  # 生产环境替换为 AsyncOpenAI / httpx 流
        try:
            idx = 0
            async for chunk in stream:
                idx += 1
                await q.put(sse_pack("delta", chunk, idx))
            await q.put(sse_pack("done", {"finish_reason": "stop"}))
        except asyncio.CancelledError:
            raise
        except Exception as e:
            await q.put(sse_pack("error", {"code": "STREAM_ERR", "msg": str(e)}))
        finally:
            await stream.aclose()
            await q.put(None)

    async def watcher(target: asyncio.Task):
        while not await request.is_disconnected():
            await asyncio.sleep(0.2)
        target.cancel()

    async def event_gen():
        prod = asyncio.create_task(producer())
        watch = asyncio.create_task(watcher(prod))
        try:
            while True:
                try:
                    item = await asyncio.wait_for(q.get(), timeout=15.0)
                except asyncio.TimeoutError:
                    yield ": keep-alive\n\n"
                    continue
                if item is None:
                    break
                yield item
        finally:
            watch.cancel()
            prod.cancel()
            await asyncio.gather(watch, prod, return_exceptions=True)

    headers = {"Cache-Control": "no-cache, no-transform", "X-Accel-Buffering": "no"}
    return StreamingResponse(event_gen(), media_type="text/event-stream", headers=headers)
```

这段实现的关键防御点在于 `event_gen()` 外层的 `finally` 清理逻辑：无论客户端是在等待首包前秒关连接，还是在传输中途主动断开，Starlette 一旦停止消费生成器，就会进入 `finally` 同步取消 `watch` 与 `prod`，进而触发 `producer()` 内的 `await stream.aclose()`，确保上游 HTTP 连接与模型槽位在毫秒级完成释放。

### 7.2 客户端主动中止演练

前端接入层建议统一使用标准 `AbortController` 配合 `fetch` 读取流，并在用户点击「停止」或路由切换组件卸载时主动触发中止，避免僵尸连接长期挂起：

```javascript
const ctrl = new AbortController();
const res = await fetch("/api/v1/chat/stream", {
  method: "POST", body: JSON.stringify({ prompt: "hello" }), signal: ctrl.signal
});
// 停止生成时执行 ctrl.abort()，服务端随即释放上游流
```

联调验证阶段，可在 `producer()` 的 `asyncio.CancelledError` 捕获分支打印一条包含 `request_id` 的日志，接着用 `curl -N` 发起流式请求，在终端输出三四行数据后直接按 `Ctrl+C` 终止客户端进程，观察服务端是否能在 200 毫秒内准确打出取消与 `aclose()` 回收日志。

---

## 八、压测核心指标与上线检查清单

流式生成接口的单次请求时长天然高达数十秒，性能压测不能简单套用传统短连接 API 只看 QPS 与 P99 总响应时间的评估体系，而应拆解出精准反映交互流畅度与长连接承载力的专项观测维度。

### 8.1 首字延迟与分片抖动

在全链路压测中需重点盯防三类指标：**TTFT（首字延迟）**衡量鉴权、上下文拼装与模型 Prefill 总耗时；**TPOT 与分片抖动（Chunk Jitter）**通过观测相邻分片间隔的 P95/P99 定位毛刺——若均值 30ms 而 P99 飙至数秒，往往存在代理微缓冲或同步阻塞调用；**取消收敛延迟**则量化客户端断连后服务端释放上游资源的响应速度。

### 8.2 文件描述符与并发上限

与短连接毫秒级归还句柄不同，SSE 网关高峰期常同时维持数千条长达数十秒的长连接，瓶颈极易暴露在文件描述符与连接池上。每条流至少占用下游与上游 2 个 Socket，单实例支撑数千并发需调大宿主机与容器的 `ulimit -n`（建议 `>= 65535`）及内核 `somaxconn`，并在 Uvicorn 中配置 `--limit-concurrency`。同时务必调大 `httpx.AsyncClient` 默认仅 `100` 的 `max_connections` 上限，避免协程排队拖垮 TTFT；纯 I/O 密集型网关将 Worker 数设为 CPU 核数 1 倍即可，盲目扩容进程只会割裂连接池并浪费内存。

### 8.3 生产上线十项检查表

在将 FastAPI 大模型流式接口正式切入生产流量前，建议逐条核对以下十项工程红线：

1. **禁用全量缓冲**：响应头已显式包含 `X-Accel-Buffering: no`，且 Nginx / Ingress 路由已配 `proxy_buffering off`。
2. **关闭动态压缩**：流式路径已禁用 `gzip` 与 Brotli 压缩，响应头严格包含 `Cache-Control: no-cache, no-transform`。
3. **心跳保活就绪**：生成器内已实现 15 秒级 `: keep-alive\n\n` 注释心跳，且周期小于沿途所有网关的最小空闲超时。
4. **断连取消传播**：已实测前端 `AbortController` 断开或客户端 `Ctrl+C` 时，服务端能在亚秒内 `aclose()` 上游流对象。
5. **有界队列防 OOM**：上下游之间采用固定容量的 `asyncio.Queue` 隔离背压，禁止用无界列表无限缓存待发分片。
6. **流中错误不裸奔**：`HTTP 200` 发出后的异常统一封装为 `event: error` 事件下发给前端，杜绝无提示静默断连。
7. **连接池已扩容**：`httpx.AsyncClient` 的 `max_connections` 与 `read` 超时已按峰值并发及慢思考最长耗时完成调优。
8. **事件循环零阻塞**：已全面排查流式链路中不存在同步 HTTP 调用、同步 ORM 查询或大文本同步阻塞计算。
9. **系统句柄充足**：宿主机与容器 `ulimit -n` 及内核 `somaxconn` 已扩容，并配置了平滑的过载并发保护阈值。
10. **审计与监控分离**：Token 计费统计与内容安全旁路审计置于非阻塞后台任务，监控看板已独立追踪 TTFT、P99 抖动与断连取消率。
