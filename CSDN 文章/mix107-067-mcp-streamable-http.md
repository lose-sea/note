# MCP Streamable HTTP 传输层解析：会话标识、流式响应与断线恢复

> 在模型上下文协议（MCP）的远程通信演进中，早期基于双端点的 HTTP+SSE 传输方案在无状态网关适配与断线续传方面存在明显短板。Streamable HTTP 传输层通过单端点多路复用、显式会话标识与基于事件序号的重放机制，将双向异步通信整合到标准 HTTP 语义之中。

## 一、协议演进与单端点统一架构

### 1.1 传统双通道架构的局限

在早期 MCP 远程传输规范中，客户端需要先向 `/sse` 端点发起长连接请求，随后从首帧事件中获取专属的消息提交地址。

这种请求与响应分离的双通道模型，要求服务端在内存中长期维持一条未闭合的 SSE 下行通道。在引入多节点负载均衡器时，如果后续的 `POST` 请求被路由到另一台无状态实例，服务端便无法通过原通道将结果回传给客户端。

此外，部分企业级 API 网关对长连接空闲超时与并发挂起连接数有严格限制。双端点设计导致连接生命周期与业务会话强绑定，一旦网络发生瞬断，整个工具调用上下文便会丢失，客户端只能重新初始化会话。

### 1.2 单端点多路复用设计思想

Streamable HTTP 将所有通信收拢至单一的 MCP 端点（通常为 `/mcp`），通过 HTTP 方法与请求头语义区分通信方向与响应形态。

客户端发起工具调用、资源读取或采样请求时，统一向该端点发送 `POST` 请求；服务端可根据任务耗时自主决定返回普通 `application/json` 单次响应，或将其升级为 `text/event-stream` 流式响应。

当需要接收服务端主动推送的进度通知或工具列表变更事件时，客户端可按需向同一端点发起 `GET` 请求建立下行事件流。这种按需升级的机制使纯请求-响应场景不再强制依赖长连接，大幅降低了无状态部署的复杂度。

### 1.3 协议传输架构流转全景

以下流程图展示了 Streamable HTTP 在单端点模型下的核心请求分发与生命周期流转路径：

```mermaid
flowchart TD
    C["客户端 (MCP Client)"] -->|"POST /mcp (initialize)"| E["统一端点 (/mcp)"]
    E -->|"返回 Mcp-Session-Id"| C
    C -->|"POST /mcp (带 Session-Id 与 Accept)"| E
    E -->|"短任务: application/json"| R1["单次 JSON 响应"]
    E -->|"长任务: text/event-stream"| R2["SSE 流式分帧推送"]
    C -->|"GET /mcp (Last-Event-ID)"| E
    E -->|"断线重放或主动通知流"| R2
    C -->|"DELETE /mcp (带 Session-Id)"| E
    E -->|"HTTP 200/204 销毁上下文"| D["会话终结"]
```

通过将连接维度与会话维度解耦，底层 TCP 连接的重建不再等同于上层协议状态的清零，为后续的断线恢复奠定了架构基础。

## 二、会话标识生成与生命周期管理

### 2.1 初始化握手与头部协商

当服务端支持有状态会话管理时，会在初始化阶段通过 HTTP 响应头向客户端颁发全局唯一的会话标识 `Mcp-Session-Id`。

客户端首先向 `/mcp` 发送 `initialize` 请求，并在 `Accept` 头中声明同时支持 `application/json` 与 `text/event-stream`。服务端校验协议版本与能力集后，在响应头中写入 `Mcp-Session-Id`。

规范要求该标识仅包含可见 ASCII 字符（十六进制编码范围 `0x21` 至 `0x7E`），通常采用加密级随机数生成器生成 UUIDv4 或高熵随机串，以防止会话标识被枚举猜测。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "roots": { "listChanged": true }
    },
    "clientInfo": {
      "name": "mcp-http-client",
      "version": "1.2.0"
    }
  }
}
```

客户端在收到该响应头后，必须在后续发往同一端点的全部 `POST`、`GET` 与 `DELETE` 请求中附带 `Mcp-Session-Id` 请求头。若服务端采用完全无状态的单次计算模式，则可省略颁发该头部。

### 2.2 会话状态机与显式销毁

会话一旦建立，便在服务端进入活跃状态，直到遭遇显式销毁、空闲超时过期或服务端节点主动驱逐。

当客户端完成全部交互流程时，应向 MCP 端点发送 `DELETE` 请求并携带对应的 `Mcp-Session-Id`。服务端收到请求后释放关联的后台协程、工具句柄与事件缓冲队列，并返回 `200 OK` 或 `204 No Content`。

若客户端在会话已过期或已被销毁后继续携带旧的 `Mcp-Session-Id` 发起请求，服务端应直接返回 `HTTP 404 Not Found`。客户端捕获 `404` 状态码后，必须丢弃旧会话标识并重新触发 `initialize` 握手流程。

如果客户端未携带必需的会话标识，或头部格式非法，服务端应返回 `HTTP 400 Bad Request`，避免后续解析流程触发空指针或状态混乱。

### 2.3 服务端会话存储表设计

在多实例部署架构中，会话元数据不能仅存放在单机进程内存中，而需要依托持久化存储或分布式缓存实现跨节点共享。

以下 SQL DDL 示例展示了支撑 Streamable HTTP 会话追踪与事件序号索引的基础表结构设计：

```sql
CREATE TABLE mcp_sessions (
    session_id      VARCHAR(128) PRIMARY KEY,
    protocol_ver    VARCHAR(32)  NOT NULL,
    client_name     VARCHAR(128) NOT NULL,
    status          SMALLINT     NOT NULL DEFAULT 1,
    last_event_seq  BIGINT       NOT NULL DEFAULT 0,
    expires_at      TIMESTAMP    NOT NULL,
    created_at      TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_mcp_sessions_expires
    ON mcp_sessions (expires_at, status);
```

通过将 `last_event_seq` 与 `expires_at` 纳入集中存储，任意后端副本均可验证请求合法性，并在超时清理任务中安全回收僵尸会话记录。

## 三、内容协商与流式响应分派机制

### 3.1 请求头协商与响应分支

Streamable HTTP 严格依赖标准 HTTP 内容协商头 `Accept` 来控制返回格式，客户端在发送 `POST` 请求时必须显式声明接受的媒体类型。

当客户端发送 JSON-RPC 请求（例如 `tools/call`）时，服务端解析请求体后存在两种合法输出路径：若工具可立即完成计算且无需中间进度通知，直接以 `Content-Type: application/json` 返回结果对象。

若任务执行耗时较长，或者服务端需要在执行过程中向客户端下发日志、采样（Sampling）或进度事件，则将响应头设为 `Content-Type: text/event-stream`，开启分段流式输出，并在最终结果写入完毕后关闭该 HTTP 响应流。

对于仅包含 JSON-RPC 通知（Notification）或响应（Response）且无需等待服务端新指令的 `POST` 请求，服务端在校验接收后直接返回 `HTTP 202 Accepted` 且不附带响应体。

### 3.2 单次响应与流式增量对比

合理选择同步 JSON 响应与 SSE 流式响应，直接影响系统的内存占用、首字节延迟与网关穿透能力。下表从多个工程维度对比两种返回形态的差异：

| 对比维度 | 单次 JSON 响应 | 流式 SSE 响应 | 工程选型建议 |
| --- | --- | --- | --- |
| 响应媒体类型 | `application/json` | `text/event-stream` | 根据任务预计耗时动态分派 |
| 连接占用时长 | 毫秒至秒级即断开 | 持续至末帧结果输出完毕 | 短查询优先走普通 JSON 响应 |
| 服务端反向请求 | 不支持中途插入新请求 | 可在同一流内穿插请求帧 | 需人工确认或采样时选流式 |
| 中间日志与进度 | 仅能返回最终静态结果 | 支持实时推送 progress 帧 | 大模型长推理与批量检索适用 |
| 代理缓冲敏感度 | 低，支持常规响应缓存 | 高，需关闭代理响应缓冲 | 流式响应须配置禁用缓冲头 |

在实际网关与服务端实现中，支持按请求维度动态升级响应格式，既能让轻量级元数据查询享受短连接的高并发吞吐，又能保障复杂工作流的实时交互体验。

### 3.3 服务端流式分派核心逻辑

以下 Python 异步示例代码演示了单端点 `POST` 处理器如何校验 `Accept` 与 `Mcp-Session-Id`，并根据任务属性分派 JSON 或 SSE 流式响应：

```python
async def handle_mcp_post(req, sessions, runner):
    accept = req.headers.get("accept", "")
    if "application/json" not in accept or "text/event-stream" not in accept:
        return json_resp(406, {"error": "Invalid Accept"})

    sid = req.headers.get("mcp-session-id")
    body = await req.json()
    if body.get("method") != "initialize" and not await sessions.exists(sid):
        return json_resp(404, {"error": "Session expired"})

    if runner.is_notify_only(body):
        await runner.dispatch(sid, body)
        return empty_resp(202)
    if runner.use_stream(body):
        return sse_resp(runner.stream_events(sid, body))
    return json_resp(200, await runner.run_sync(sid, body))
```

该分发逻辑将协议校验前置，若客户端遗漏了任一必需的 `Accept` 类型，服务端直接以 `406 Not Acceptable` 拒绝，防止后续流式升级出现语义歧义。

## 四、服务端主动推送与反向通道

### 4.1 GET挂起流与通知推送

在传统的请求-响应模式外，MCP 协议允许服务端在没有正在处理的 `POST` 请求时，主动向客户端推送通知或发起客户端能力调用（如 `roots/list`）。

为承载这类异步下行消息，客户端可向 `/mcp` 端点发起 `GET` 请求，并在 `Accept` 头中声明 `text/event-stream`。服务端验证 `Mcp-Session-Id` 有效后，保持该长连接打开并进入事件监听循环。

需要注意的是，同一会话可能存在多个并发的 SSE 流（例如一条来自 `GET` 挂起通道，另一条来自某个耗时较长的 `POST` 响应流）。服务端路由层必须遵循“每条消息仅投递至单一流”的原则，严禁将同一事件广播复制到多条连接上造成客户端重复执行。

### 4.2 请求标识与响应路由匹配

当服务端通过 SSE 流向客户端下发一条 JSON-RPC 请求（带有 `id` 字段）时，客户端在本地完成处理后，无法通过同一条单向 SSE 流回传结果，而是必须将其封装为一个新的 `POST /mcp` 请求提交给服务端。

服务端在收到该 `POST` 响应包后，提取其中的 JSON-RPC `id` 与 `Mcp-Session-Id`，在内部待决请求映射表（Pending Request Map）中唤醒对应的异步协程，从而闭环整条反向调用链路。

对于属于某次特定 `POST` 工具调用过程中触发的关联事件或反向请求，服务端应优先将该帧写入触发它的那条 `POST` SSE 响应流中；只有在无关联活跃 `POST` 流时，才回退投递至全局 `GET` 挂起流。

### 4.3 事件流格式与帧结构解析

每条通过 `text/event-stream` 下发的数据帧均严格遵守 W3C Server-Sent Events 文本编码规范，帧与帧之间以连续两个换行符分隔。

以下纯文本报文示例展示了一条带有恢复序号的进度通知帧与一条最终工具调用结果帧的原始编码格式：

```text
id: sess9f2a-00041
event: message
data: {"jsonrpc":"2.0","method":"notifications/progress","params":{"progressToken":"t1","progress":50,"total":100}}

id: sess9f2a-00042
event: message
data: {"jsonrpc":"2.0","id":7,"result":{"content":[{"type":"text","text":"task finished"}]}}

```

其中 `id` 字段携带本次事件在流内的唯一序号，`event` 字段固定为 `message`（或根据扩展保留），`data` 字段为单行序列化后的 JSON-RPC 报文。服务端在发送完对应 `POST` 请求的最终结果后，可主动关闭该响应流以释放文件描述符。

## 五、事件序号与断线重连恢复协议

### 5.1 全局唯一事件序号设计

断线恢复能力的核心前提是服务端为每条发出的 SSE 事件分配严格有序且在所属流或会话内唯一的标识符（Event ID）。

在单机单流场景下，简单的自增整型即可满足排序要求；但在多副本集群架构中，不同时间段建立的流可能落在不同实例上，因此通常采用“会话标识 + 单调递增序列号”或“流标识 + 逻辑偏移量”的组合格式。

规范建议服务端在发送任何业务事件之前，先落盘或写入分布式缓冲再刷出网络套接字，并确保每条带有业务载荷的事件帧均携带 `id:` 字段。空的心跳注释帧（如 `: keepalive`）不应占用业务序列号，以免重放逻辑产生序号空洞误判。

### 5.2 断线续传与事件重放机制

当底层 TCP 连接因移动网络切换、代理空闲超时或服务端滚动重启而意外中断时，客户端应立即启动指数退避重连机制，向 `/mcp` 发起 `GET` 请求。

该重连请求必须同时携带原有的 `Mcp-Session-Id` 与标准 HTTP 请求头 `Last-Event-ID`，其值为中断前客户端成功接收并处理完毕的最后一条事件的 `id`。

以下 Python 示例代码展示了服务端事件存储模块如何基于环形缓冲与有序索引实现 `Last-Event-ID` 的精准增量重放：

```python
class EventReplayBuffer:
    def __init__(self, max_events=500):
        self._store = {}
        self._max = max_events

    def append(self, stream_id, seq, payload):
        buf = self._store.setdefault(stream_id, [])
        buf.append((f"{stream_id}:{seq}", payload))
        if len(buf) > self._max:
            buf.pop(0)

    def replay_after(self, last_event_id):
        stream_id, _ = last_event_id.split(":", 1)
        buf = self._store.get(stream_id, [])
        for idx, (eid, _) in enumerate(buf):
            if eid == last_event_id:
                return buf[idx + 1:]
        return None
```

若 `replay_after` 返回非空切片，服务端先按序补发缺失的增量事件，再将连接转入实时订阅态；若返回 `None`，说明该游标已滑出历史窗口，服务端应明确拒绝续传或触发全量状态同步。

### 5.3 滑动窗口与容量推导演示

由于内存与缓存成本有限，服务端不可能永久保留全量历史 SSE 事件，必须结合并发会话规模合理设定保留窗口（Retention Window）。

以下通过一组假设输入演示环形缓冲内存占用的推导过程：假设系统维持 2,000 个并发活跃会话，单个会话在最近 5 分钟重连窗口内平均保留 120 条事件帧，每条事件的序列化 JSON 平均体积为 1,024 字节（1 KB），数据结构元数据开销按每条 128 字节估算。

根据上述假设参数进行推导计算：

1. 单会话事件缓冲总字节数 = `(1024 + 128) × 120 = 138,240` 字节（约 135 KB）。
2. 全集群 2,000 个并发会话的总内存占用 = `135 KB × 2,000 = 270,000 KB`（约 263.7 MB）。

由该推导演示可知，在中等规模并发下，保留数分钟级别的滑动窗口仅需数百兆内存即可承载；但若单条事件载荷包含大段文本上下文导致均体积攀升至 20 KB，总内存消耗将放大近 20 倍，此时应将历史载荷压缩或转存至带有 TTL 过期策略的 Redis Stream 中。

## 六、反向代理与网关超时适配方案

### 6.1 代理缓冲对流式帧的影响

在生产架构中，MCP 服务端通常部署在 Nginx、Envoy 或云厂商 API 网关之后。默认情况下，大多数反向代理出于提升吞吐量的目的会开启响应缓冲（Response Buffering）。

当代理开启缓冲时，服务端写入的 SSE 小数据帧会被暂存在代理内存块中，直到缓冲区攒满（常见默认阈值为 4 KB 或 8 KB）或上游连接完全关闭才一次性刷给客户端。这会导致流式进度通知完全失去实时性，甚至使客户端因长时间收不到首帧而判定连接超时。

因此，服务端在返回 `text/event-stream` 响应时，应在响应头中附带 `X-Accel-Buffering: no` 与 `Cache-Control: no-cache, no-transform`，从协议层主动指示下游代理禁用缓冲与内容压缩改写。

### 6.2 Nginx流式转发关键配置

除了上游响应头提示外，网关侧针对 `/mcp` 路径的精细化超时与长连接配置同样不可或缺。以下 Nginx 配置片段展示了适配 Streamable HTTP 的关键指令集：

```nginx
location /mcp {
    proxy_pass http://mcp_backend_pool;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    proxy_buffering off;
    proxy_request_buffering off;
    chunked_transfer_encoding on;

    proxy_read_timeout 300s;
    proxy_send_timeout 300s;
}
```

配置中清空 `Connection` 请求头并强制 `proxy_http_version 1.1`，可启用上游连接池复用并避免代理在转发期间意外降级为 HTTP/1.0 导致分块传输失败。

### 6.3 网关参数与故障表现对比

代理层参数配置偏差往往是流式传输异常的根源。下表梳理了常见网关参数误配引发的故障症状及对应的排查修正方案：

| 异常表现 | 潜在网关配置诱因 | 底层触发机制 | 推荐修正参数 |
| --- | --- | --- | --- |
| 进度通知卡顿后批量涌现 | `proxy_buffering on` | 代理等待缓冲块填满才下发 | 设置 `proxy_buffering off` 并透传禁缓冲头 |
| 恰好在 60 秒时连接中断 | `proxy_read_timeout 60s` | 上游无数据时代理主动切断连接 | 调大超时至 300s 并每 20s 发 SSE 注释心跳 |
| 客户端重连请求报 400 | 代理剥离自定义请求头 | 非标准头或下划线转发被过滤 | 确保允许透传 `Mcp-Session-Id` 与 `Last-Event-ID` |
| 大体积工具参数提交阻塞 | `proxy_request_buffering on` | 代理收完全部请求体才转发上游 | 按需关闭请求缓冲并调优请求体上限 |

对于中间空闲期较长的流式连接，服务端定时写入 `: ping\n\n` 注释帧既能刷新代理的空闲读超时计时器，又不会触发客户端的 JSON-RPC 解析器。

## 七、安全边界校验与高可用集群部署

### 7.1 跨源请求校验与防护

Streamable HTTP 端点常同时服务于本地开发工具、浏览器前端以及容器化代理，若服务端运行在本地环回地址或内网环境中，必须严格防范 DNS 重绑定（DNS Rebinding）攻击。

攻击者可通过恶意网页向本地监听的 `/mcp` 端点发起跨源请求，借此窃取会话或越权调用本地文件工具。因此，MCP 传输规范强制要求服务端对所有入站请求校验 `Origin` 请求头。

一旦发现 `Origin` 不在预设的受信任白名单内，服务端应立即返回 `HTTP 403 Forbidden`，不得执行任何 JSON-RPC 反序列化操作。同时，生产环境必须强制启用 HTTPS 传输加密，并结合 `Authorization: Bearer <token>` 完成租户级鉴权，严禁仅依赖 `Mcp-Session-Id` 作为唯一访问凭据。

### 7.2 多副本无状态路由架构

在多实例水平扩展场景下，客户端的初始 `POST`、挂起 `GET` 与断线重连请求可能被负载均衡器分发到完全不同的 Pod 节点。

要彻底消除单点会话绑定带来的路由限制，不应强依赖粘性会话（Sticky Session），而应构建“计算节点无状态 + 事件总线分布式化”的共享架构。以下 YAML 配置片段展示了一种基于网关路由与 Redis 共享事件流的服务部署编排示例：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mcp-http-gateway
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: mcp-server
          image: mcp-runtime:2.4.0
          env:
            - name: MCP_SESSION_BACKEND
              value: "redis://redis-cluster:6379/0"
            - name: MCP_EVENT_TTL_SECONDS
              value: "300"
            - name: MCP_ALLOWED_ORIGINS
              value: "https://console.internal.example"
```

在此架构下，任一实例收到 `POST` 工具执行请求并生成事件时，先将事件写入 Redis Stream 生成全局递增 ID 并发布至 Pub/Sub 频道；持有对应会话 `GET` 长连接的节点订阅该频道后即可实时将事件帧推送至客户端。

### 7.3 单机与集群部署模式对比

不同业务规模下的传输层部署形态在复杂度、故障恢复能力与运维成本上差异显著，下表总结了三种典型架构的适用边界：

| 部署模式 | 会话与事件存储 | 节点故障恢复表现 | 水平扩展能力 | 适用场景 |
| --- | --- | --- | --- | --- |
| 单机内存模式 | 进程内字典与环形队列 | 进程重启后全量会话失效 | 无，受限于单机句柄上限 | 本地调试、单租户轻量工具服务 |
| 粘性会话集群 | 本地内存 + 网关 Hash 路由 | 单节点宕机导致绑定会话丢失 | 中，扩缩容易引发哈希重分布 | 中等并发、可容忍重连重建场景 |
| 共享总线集群 | Redis Stream + 集中数据库 | 任意节点重启后可通过游标无损续传 | 高，计算层支持无缝弹性扩缩 | 高可用企业级 Agent 编排底座 |

采用共享总线架构后，即使底层执行节点触发滚动发布，客户端只需依托 `Last-Event-ID` 自动重连至健康节点，即可无缝衔接未完成的工具调用状态。

## 八、核心技术要点与上线检查清单

### 8.1 传输层核心机制梳理

Streamable HTTP 通过收敛端点路径与复用 HTTP 标准头，解决了早期 SSE 传输方案在无状态网关与断线恢复上的固有缺陷。

首先，单端点 `/mcp` 统一承载 `POST`、`GET` 与 `DELETE` 三类语义，使短耗时请求无需维持冗余长连接，大幅降低了服务端常驻连接压力。

其次，`Mcp-Session-Id` 将上层业务会话与底层 TCP 连接剥离，配合 `Last-Event-ID` 与有界事件缓冲，使网络抖动下的断点续传成为标准化的协议行为。

最后，借助 `Accept` 内容协商与代理禁缓冲配置，系统能够平滑兼顾低延迟单次响应与复杂的多轮流式交互。

### 8.2 生产环境上线检查清单

在将 Streamable HTTP 服务端部署至生产环境前，可通过以下命令序列对本地或预发端点的握手、续传与销毁链路进行端到端验证：

```bash
# 1. 初始化握手并提取 Mcp-Session-Id
curl -i -s -X POST https://api.example.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}'

# 2. 携带断点游标发起断线重连恢复
curl -N -H "Mcp-Session-Id: sess9f2a" \
  -H "Last-Event-ID: sess9f2a:40" \
  -H "Accept: text/event-stream" https://api.example.com/mcp

# 3. 显式销毁测试会话释放资源
curl -i -X DELETE -H "Mcp-Session-Id: sess9f2a" https://api.example.com/mcp
```

上线前还需逐项核对以下关键配置项，确保传输层在高压与弱网环境下稳定运行：

1. **头部透传校验**：确认入口 WAF、CDN 与 Ingress 网关均允许透传 `Mcp-Session-Id`、`Last-Event-ID` 及 `Origin` 请求头，且未执行大小写破坏或过滤。
2. **禁缓冲与心跳对齐**：验证 SSE 响应已返回 `X-Accel-Buffering: no`，且服务端心跳周期明显小于全链路最短的代理读超时阈值。
3. **重放窗口与降级策略**：明确事件缓存的 TTL 与最大条目上限，当客户端上报的 `Last-Event-ID` 已过期失效时，确保服务端返回明确的错误码引导客户端重置会话。
4. **安全与鉴权防线**：验证非法 `Origin` 请求被严格拦截返回 `403`，且过期或伪造的 `Mcp-Session-Id` 统一返回 `404` 或 `400`，不泄露内部状态栈信息。
5. **优雅停机流程**：在容器收到 `SIGTERM` 信号时，先停止接收新 `POST` 请求，向活跃 SSE 流发送终结通知并等待在途事件写入共享缓冲后再关闭进程。
