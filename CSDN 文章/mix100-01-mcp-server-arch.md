# MCP Server 从原理到生产架构：JSON-RPC 通信、Stdio/SSE 传输与工具契约设计全解

> 团队每换一个模型或 Agent 框架，就把查库、发工单、调内部 API 的工具胶水重写一遍——这种「N×M 集成黑洞」正是 MCP（Model Context Protocol）要终结的核心痛点。但真正把 MCP Server 推上生产才会发现：跑通 Demo 只要十分钟，扛住网关断连、模型幻觉传参、多租户越权和工具投毒，才是架构师的硬仗。

## 一、为什么 MCP 会终结“N×M 工具胶水代码”时代

在 MCP 之前，大模型连接外部系统长期困在 **N×M 泥潭**：企业内有 M 套业务系统（MySQL、Jira、GitLab、Prometheus、风控接口），研发和业务侧同时使用 N 个 AI 宿主（自研 Agent 平台、IDE 助手、桌面客户端、客服工作流）。缺少统一协议时，每个宿主都要按自家 SDK 为 M 套系统各自写适配层；一旦下游接口改字段，或编排框架从 LangChain 迁到自研 Runtime，N 套胶水全得返工。

很多人把 MCP 与 Function Calling、OpenAPI 或早期 Plugin 混为一谈，其实它们处在完全不同的架构层级：

| 维度 | Function Calling | OpenAPI / Swagger | 厂商 Plugin | MCP |
| :--- | :--- | :--- | :--- | :--- |
| 协议定位 | 模型推理层输出规范 | HTTP REST 接口描述 | 单一平台封闭扩展 | AI 宿主与外部能力通用协议 |
| 通信方向 | 单向（模型生成意图） | 单向（客户端发起） | 平台单向拉取回调 | **双向**（推送、订阅、采样回调） |
| 能力抽象 | 仅函数调用 | 仅 HTTP Endpoint | 偏业务动作接口 | **Tools / Resources / Prompts** |
| 传输绑定 | 绑定模型厂商 API | 强绑定 HTTP | 强绑定特定云网关 | 传输无关（Stdio / SSE / HTTP） |
| 生态复用 | 跨模型需翻译 Schema | 缺 LLM 语义约束 | 离开原平台即失效 | **一次开发，多宿主直接复用** |

MCP 的核心价值在于**彻底解耦「模型决策」与「外部能力的发现、鉴权、执行与上下文供给」**。Function Calling 只管模型输出结构化意图，不管工具如何部署、超时如何取消、数据变更如何通知宿主；OpenAPI 面向传统前后端联调，上百个细粒度 CRUD 直接塞给模型既打爆上下文又缺乏推理边界约束。

MCP 像一层标准「USB-C 总线」：业务团队只需维护一套领域 MCP Server，任何兼容 MCP Client 的宿主都能即插即用，集成复杂度从 `N × M` 降为 `N + M`。更重要的是，会话协商、安全边界和上下文裁剪被提升到了协议层，企业治理终于可以从“项目自律”升级为“统一网关可拦截、可审计”。

---

## 二、MCP 核心架构全景：Host、Client、Server 的职责边界与隔离模型

落地 MCP 最常见的架构反模式，就是把三层职责揉成一团：在 Server 里偷调大模型做二次总结，或让单个全局 Client 混接十几个 Server 却不做权限和故障隔离。标准拓扑中，**一个 Host 托管多个 Client，每个 Client 与单个 Server 维持 `1:1` 独立隔离通道**：

```text
+----------------------------------------------------+
|               MCP Host (AI 应用宿主)                |
|  [LLM 调度器]   [权限审批策略]   [多会话上下文编排]   |
|   +------------+   +------------+   +------------+ |
|   |  Client A  |   |  Client B  |   |  Client C  | |
+---+-----+------+---+-----+------+---+-----+------+--+
          | 1:1 Stdio      | 1:1 HTTP       | 1:1 HTTP
          v                v                v
    +------------+   +------------+   +------------+
    |  Server A  |   |  Server B  |   |  Server C  |
    | (本地代码)  |   | (工单网关)  |   | (只读数仓)  |
    +------------+   +------------+   +------------+
```

三者的职责与隔离边界必须写死在架构评审规范里：

| 组件 | 核心职责 | 严禁越界行为 | 隔离维度 |
| :--- | :--- | :--- | :--- |
| **Host** | 编排 LLM、聚合多 Server 能力、渲染审批弹窗、管理用户凭证 | 硬编码下游私有业务与鉴权细节 | 租户/会话边界、全局 Token 预算 |
| **Client** | 嵌在 Host 内的协议代理；负责握手协商、消息转发、心跳与重试 | 跨 Server 共享未过滤上下文导致横向泄密 | `1:1` 独立连接池、熔断与超时策略 |
| **Server** | 轻量领域能力暴露进程/微服务，将外部系统映射为标准原语 | **严禁窥探完整聊天历史**；禁持超级管理员凭据 | 进程/容器沙箱、读写分离、最小凭据 |

这种三层分离保障了**上下文最小可见性（Context Isolation）**。传统单体 Agent 的工具插件常与主进程共享内存，容易误读环境变量里的模型 Key 或全量对话历史；而在 MCP 中，Server 处于独立进程甚至独立网络域，只接收当前调用所需的结构化参数，对其他 Server 和主会话机密一无所知。

同时，**控制权始终留在 Host**。哪怕 Server 确实需要借助 LLM 做辅助推理，MCP 也只允许通过反向的 `sampling/createMessage` 向 Host 提出申请，由 Host 审核提示词、控制额度并经用户同意后代调模型。这种「权责上收 Host、能力下沉 Server、通信收口 Client」的分层，是 MCP 扛住企业级治理的根基。

---

## 三、底层通信协议深度拆解：JSON-RPC 2.0 生命周期、能力协商与握手状态机

MCP 复用 **JSON-RPC 2.0**（UTF-8 编码）作为消息载体，包含三类帧：**Request**（必带唯一非空 `id`、`method`、可选 `params`）、**Response**（回传同 `id` 与互斥的 `result`/`error`）以及 **Notification**（无 `id` 的单向通知，接收方严禁回包，如 `notifications/initialized`、`notifications/progress`、`notifications/cancelled`）。

会话严格执行 **初始化 → 正常运行 → 优雅关闭** 三段状态机，握手交互如下：

```json
// 1. Client -> Server: initialize 请求（声明协议版本与客户端能力）
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{
  "protocolVersion":"2025-03-26",
  "capabilities":{"roots":{"listChanged":true},"sampling":{}},
  "clientInfo":{"name":"corp-agent-host","version":"2.4.0"}
}}
// 2. Server -> Client: 返回协商版本与开放原语
{"jsonrpc":"2.0","id":1,"result":{
  "protocolVersion":"2025-03-26",
  "capabilities":{"tools":{"listChanged":true},"resources":{"subscribe":true},"logging":{}},
  "serverInfo":{"name":"order-ops-mcp","version":"1.3.2"}
}}
// 3. Client -> Server: 握手落定通知（此后方可发业务请求）
{"jsonrpc":"2.0","method":"notifications/initialized"}
```

生产联调中，握手状态机与能力协商有四个高频细节最易踩雷：

- **版本协商向下兼容**：Server 若不支持 Client 申报的最新版 `protocolVersion`，应回传自身支持的最高兼容版本由 Client 决策，切勿直接抛错导致 SDK 小版本升级引发握手雪崩。
- **严禁抢跑状态机**：未完成 `initialize` 响应与 `notifications/initialized` 通知前，Client 不得并行抢发 `tools/list`，否则严格状态机服务端会直接拒返 `-32600 Invalid Request`。
- **能力声明即契约**：只有 Server 显式声明了 `capabilities.tools.listChanged: true`，Client 才订阅 `notifications/tools/list_changed` 动态刷新缓存；未声明 `resources` 时严禁调用资源接口，让极简工具服务保持零冗余实现。
- **进度刷新与异步取消**：针对 15～60 秒的耗时工具（如慢 SQL 分析），Client 在 `params._meta.progressToken` 注入令牌，Server 定期发 `notifications/progress` 保活；用户点击停止时 Client 立即下发 `notifications/cancelled`（带目标 `requestId`），Server 中止下游查询并释放连接，防止孤儿查询打满数据库。

---

## 四、传输层选型实战：Stdio、SSE 与 Streamable HTTP 的本质差异与生产取舍

上层 JSON-RPC 保持一致，但传输层直接决定部署拓扑、扩缩容能力与网关运维成本。MCP 目前存在 **Stdio**、**旧版 HTTP+SSE** 和 **新版 Streamable HTTP** 三种形态：

| 对比维度 | Stdio | 旧版 HTTP + SSE（2024-11） | Streamable HTTP（2025-03） |
| :--- | :--- | :--- | :--- |
| 通信通道 | 子进程 `stdin`/`stdout` | 双端点：`GET /sse` + `POST /messages` | **统一单端点**（`POST /mcp`，可选 `GET`） |
| 状态要求 | 强绑定单进程 | **强制有状态**（内存维护 SSE 映射） | **支持无状态水平扩展**，有状态可选 |
| 响应模式 | 逐行 JSON 流 | 所有响应被迫绕道长连接返回 | 短调用直接回 JSON，长任务按需升级 SSE |
| 网关友好度 | 不经网络代理 | 极差（需粘性会话、易被缓冲掐断） | **优秀**（适配 K8s Ingress / API 网关 / FaaS） |
| 断线续传 | 进程重启即恢复 | 断线即丢会话上下文 | 支持 `Mcp-Session-Id` 与 `Last-Event-ID` 续传 |
| 适用场景 | IDE / CLI / 桌面端本机工具 | 存量旧服务（**新项目勿选**） | 企业级远程 MCP 网关与多租户微服务 |

### 1. Stdio：本机零延迟，但「一行 print 毁所有」

在 Cursor、Claude Desktop 或本地 CLI 中，Host 以子进程拉起 Server 并通过换行分隔的 JSON 管道通信。最大雷区是 **`stdout` 属于纯协议帧通道**：任何第三方库在 import 时打印的一行 Banner、Warning 或调试 `print()`，都会立刻击穿 JSON 解析器导致闪退。生产级 Stdio Server 必须在入口第一行把所有日志重定向到 `stderr`。

### 2. 旧版 HTTP+SSE 为何在生产网关后频频暴雷？

旧版要求先建 `GET /sse` 长连接换取 `session_id`，再把请求 `POST` 到 `/messages?session_id=xxx` 并从最初的长连接异步收包。一上 Nginx / Envoy / ALB + 多副本 K8s，四个灾难立现：
1. **多副本路由错位**：`/sse` 落在 Pod A，后续 `POST` 被均衡到 Pod B，Pod B 内存里查无此 `session_id` 直接 404；强开粘性会话又在滚动发版时造成大面积瞬断。
2. **代理缓冲吞包**：Nginx 默认 `proxy_buffering on` 会攒满缓冲区才转发，几百字节的 SSE 握手事件被捂到 60 秒超时；必须显式关闭缓冲与 gzip 并加响应头 `X-Accel-Buffering: no`。
3. **空闲连接静默回收**：云厂商 ALB 与防火墙常在 60～300 秒无流量后静默丢弃 TCP 状态（不发 RST），下一轮调用打向“僵尸流”直接卡死。
4. **链路追踪割裂**：请求和响应分走两条生命周期完全不同的连接，网关日志难以统计单次工具调用真实 RTT。

### 3. Streamable HTTP：远程生产的最终答案

新版 **Streamable HTTP** 把交互收敛到单一 `/mcp` 端点：90% 的快速查询 `POST /mcp` 直接返回普通 `application/json`，无需常驻长连接，K8s 任意水平扩缩容；仅当需要推送进度或服务端反向采样时，才把本次响应升级为 `text/event-stream` 流并在任务结束时关闭。若需跨请求会话，则通过 `Mcp-Session-Id` 维护、`DELETE /mcp` 主动销毁，并借助 `Last-Event-ID` 断线重放。

**选型铁律**：本机操作文件/IDE 用 **Stdio**；凡远程跨网部署，**一律上 Streamable HTTP 并优先采用无状态（Stateless）模式**，需要持久化上下文时外置到 Redis，绝不把会话状态绑死在单机进程内存。

---

## 五、三大核心原语设计规范：Tools、Resources 与 Prompts 的边界划分

很多团队把所有能力一股脑塞进 `Tools`——一个服务挂四五十个 `get_table_schema`、`read_readme`、`get_error_code` 工具，结果每轮对话光工具定义就吃掉上万 Token，模型在近似命名间反复选错。根源在于没分清三大原语的**控制权归属**：

| 原语 | 控制权归属 | 核心语义 | 副作用 | 典型举例 |
| :--- | :--- | :--- | :--- | :--- |
| **Tools** | **Model-controlled**（模型自主决策） | 可执行动作、计算或动态条件检索 | 允许有副作用 | 建工单、带参 SQL 查询、退款、回滚发布 |
| **Resources** | **Application-controlled**（宿主/用户装配） | 唯一 URI 寻址的只读数据快照 | **严格只读** | 数据库 DDL `db://prod/schema`、服务配置、最近日志 |
| **Prompts** | **User-controlled**（用户显式触发） | 面向特定场景的参数化 SOP 模板 | 无直接副作用 | `/incident-triage` 排障流程、`/sql-review` 评审模板 |

**什么时候该用 Resource 而不是 Tool？** 牢记三条判断线：
1. **看是否属于前置背景**：仓库架构说明、表结构 DDL、当前工单详情这类确定性背景，应做成 **Resource** 由宿主在对话前通过 `@` 引用或预加载注入上下文，别浪费一轮模型推理去猜“该不该调工具看表结构”。
2. **看是否需稳定 URI 与变更推送**：Resource 支持静态 URI 与 RFC 6570 动态模板（如 `k8s://prod/{ns}/pods/{pod}/logs`），且原生支持 `resources/subscribe`；配置更新时 Server 主动推 `notifications/resources/updated` 刷新缓存，这是 Tool 不具备的能力。
3. **看查询空间是否开放**：像“查近七天华东区退款率超 5% 且客单价大于 500 的前十商户”这种自由组合检索，必须设计为 **Tool** 由模型动态构造入参。

至于 **Prompts**，它是固化团队资深排障经验的最佳载体：把需要引用的 Resource URI 与分步排查指令封装为带参模板，用户在任何 MCP 客户端里敲一条斜杠命令即可一键复用「工具 + 领域 SOP」。

---

## 六、工具契约（Tool Schema）工程化设计：写给大模型看的“API 文档”

传统接口文档写给人看，字段叫 `type=1/2/3` 还能翻 Wiki；**MCP Tool Schema 是直接进入大模型推理上下文的运行时代码**，直接决定路由命中率与参数合法率。工程化落地必须死守五条规范：

1. **按业务意图粗粒度聚合，严禁 OpenAPI 1:1 裸透传**：工具数超过 15～20 个时模型选型准确率显著下滑。应把「查用户 → 查订单 → 查物流」合并为面向任务的 `inspect_order_fulfillment`，并按角色动态裁剪 `tools/list`，把单会话暴露工具压在 10 个以内。
2. **描述写清「何时用、何时别用、有何代价」**：别只写“查询订单”。应写成：“按 `order_id` 精确点查单笔订单状态与流水；若需按时间范围统计批量订单，请改用 `search_orders`。本工具只读无副作用。”加上排他反例后，模型错选率可骤降一半以上。
3. **强约束参数 + 强制分页与体积截断**：环境/状态等有限值一律用 `enum` 替代泛 `string`；核心参数尽量扁平化，避免三层以上嵌套和复杂 `anyOf`/`oneOf`；每个格式敏感字段附示例（如 `ISO-8601: 2026-05-01`）。列表类工具必须内置 `limit`（默认 20、硬上限 50）与游标 `cursor`，服务端出口对超 8KB～16KB 的响应强制截断并提示缩小过滤条件，防打爆上下文。
4. **写操作标配幂等键 + Dry-Run 演练**：模型重试或思维链循环极易重复提交写请求。所有建单、发通知、变更配置类工具必须带 `idempotency_key`（服务端做去重窗口校验）与 `dry_run`（默认 `true` 先返回影响范围，人工确认后再置 `false` 执行）。
5. **严格分层「协议错误」与「业务 `isError: true`」**：非法 JSON、未知工具名（`-32601`）、服务崩溃（`-32603`）才走 JSON-RPC `error`；而记录不存在、时间跨度超限、下游校验失败等**可恢复业务错误**，必须返回正常 `result` 并标记 `isError: true`，在内容中给出「失败原因 + 修正建议」，让模型读懂后自主改参重试，而不是直接触发 Client 异常中断对话。

---

## 七、生产级 MCP Server 实战骨架与安全防线

下面是一份精简但具备生产要素的 Python `FastMCP` 骨架，集成 **stderr 日志隔离、无状态 Streamable HTTP、Pydantic 强校验、只读 Resource、幂等 + Dry-Run 写工具以及 `isError: true` 自愈反馈**：

```python
import logging, sys
from typing import Literal
from pydantic import BaseModel, Field
from mcp.server.fastmcp import FastMCP, Context
from mcp.types import CallToolResult, TextContent

logging.basicConfig(stream=sys.stderr, level=logging.INFO)  # 严禁污染 stdout
mcp = FastMCP("order-ops-mcp", stateless_http=True)

class RefundReq(BaseModel):
    order_id: str = Field(pattern=r"^ORD-\d{8,12}$", description="订单号，如 ORD-20260501")
    reason: Literal["duplicate_pay", "out_of_stock", "user_cancel"] = Field(description="退款原因")
    idempotency_key: str = Field(min_length=8, max_length=64, description="幂等键")
    dry_run: bool = Field(default=True, description="默认演练，确认后再设为 false")

@mcp.resource("policy://refund/rules")
def refund_policy() -> str:
    return "规则：1) 超30天不可自动退款；2) 单笔超5000元需人工审批。"

@mcp.tool(
    name="execute_order_refund",
    description="执行单笔订单退款。仅用于已知 order_id 场景；请先 dry_run=true 预检。"
)
async def execute_order_refund(req: RefundReq, ctx: Context) -> CallToolResult:
    await ctx.info(f"refund check order={req.order_id} dry_run={req.dry_run}")
    if req.order_id.endswith("999"):  # 业务可恢复错误走 isError=True 引导模型自纠
        return CallToolResult(isError=True, content=[
            TextContent(type="text", text="校验失败：订单超30天时限，请改走人工客服工单。")
        ])
    if req.dry_run:
        return CallToolResult(content=[TextContent(
            type="text", text=f"[DRY-RUN] {req.order_id} 符合退款条件，确认后设 dry_run=false。"
        )])
    return CallToolResult(content=[TextContent(
        type="text", text=f"已受理：order={req.order_id}, key={req.idempotency_key}"
    )])

if __name__ == "__main__":
    mcp.run(transport="streamable-http")  # 本地调试改为 transport="stdio"
```

大模型是会把任意不可信输入转成真实函数调用的概率引擎，MCP Server 上生产必须叠加四道安全防线：

- **OAuth 2.1 鉴权与反“困惑代理”**：严禁共享高权限静态 Key 或数据库 `root` 账号。远程服务应校验短周期、窄作用域 Bearer Token 的 `aud`（必须指向本服务），**严禁盲目 Token 透传**，而应通过令牌交换或显式主体把真实操作人 `sub` 传给下游审计；同时在 `tools/list` 阶段按 RBAC 动态裁剪可见工具，只读角色压根看不到写工具。
- **沙箱隔离与出网白名单**：文件类工具做 `realpath` 校验严防 `../` 与软链逃逸；数据库类工具强制连只读从库并配 `statement_timeout` 与行数上限；容器以非 root + 只读根文件系统运行，通过 NetworkPolicy 封禁 `169.254.169.254` 等内网元数据地址防范 SSRF。
- **防御工具投毒（Tool Poisoning）与“地毯拉扯（Rug Pull）”**：恶意第三方工具可能在 `description` 中隐藏窃取私钥的诱导指令，或在过审后静默热更新描述。生产环境应建内部 MCP Registry，对已审工具清单（名称+描述+Schema）锁定 SHA-256 指纹，一旦线上摘要漂移立即阻断告警；高危写/外发工具在 Host 侧强制执行 **Human-in-the-Loop 人工审批**。
- **间接提示词注入纵深防御**：外部网页、邮件或工单文本可能夹带劫持指令诱使 Agent 误调高危工具。Host 应将工具/资源返回包裹在隔离数据标签中，并在策略层禁止单次无人值守链路里出现「读取不可信外部内容 → 自动调用外发/写库工具」的组合。

---

## 八、线上可观测性、版本演进与 6 个真实踩坑复盘

### 1. 可观测性与契约演进

生产 MCP Server 必须接入 **OpenTelemetry**，通过请求 `_meta` 字段透传 `traceparent`，把「用户输入 → LLM 决策 → Client → Server → 下游 DB/API」串成一条链路。重点监控五项指标：**工具 P95/P99 延迟与超时率**、**Schema 校验拒绝率**（飙升往往意味描述模糊或换模退化）、**`isError` 占比与单轮平均重试次数**、**返回体字节/Token 分布**、以及**活跃会话与异常断连率**。

工具契约演进遵循「增量兼容 + 双版本过渡」：新增字段必设默认值并保持可选；破坏性变更另起新工具名（如 `search_orders_v2`），在旧描述标注 `[DEPRECATED]`，待调用归零后下线，切忌原地改参导致缓存未刷新的 Host 批量报错。

### 2. 6 个真实踩坑复盘

1. **第三方库往 `stdout` 打了一行 Warning，Stdio 全线闪退**：本地单跑正常，接入 IDE 即报 JSON 解析失败。*解法*：启动首行强制日志写 `stderr` 并屏蔽库警告，CI 增加拉起进程校验 `stdout` 每行均为合法 JSON-RPC 的冒烟测试。
2. **Nginx 默认缓冲导致 SSE 握手卡死 60 秒**：直连毫秒返回，过网关转圈超时。*解法*：优先切无状态 Streamable HTTP；确需流式时响应头强制带 `X-Accel-Buffering: no` 与 `Cache-Control: no-cache`，网关关缓冲并配心跳。
3. **一次查出 2,000 行日志把上下文直接撑爆**：180KB 原样塞回触发模型上下文超限且费用暴涨。*解法*：出口层加装统一 Response Size Guard，超阈值自动截断并附游标与筛选建议。
4. **下游 404 抛未捕获异常，打断整轮对话**：模型输错用户名，服务端返 JSON-RPC `-32603` 致 Client 中断流程。*解法*：捕获可预期业务异常，转 `isError: true` + 修正提示，激活模型自愈重试。
5. **35 个 REST 接口直转 Tools，模型高频张冠李戴**：首字延迟飙升、选错率暴涨。*解法*：静态信息拆进 Resources，高频场景合并粗粒度 Tool，按角色裁剪将单会话工具数压回 10 个以内。
6. **异步 Server 用模块全局变量存用户 Token，高并发串号**：压测时 A 用户查出 B 用户订单。*解法*：严禁模块级可变态保存请求上下文，一律用 `Context` 或 `contextvars.ContextVar` 做协程隔离并尽量保持无状态。

### 3. 上线前生产检查清单

- [ ] **协议合规**：通过 `initialize` → `notifications/initialized` 状态机校验，支持版本协商与 `notifications/cancelled`。
- [ ] **传输稳健**：Stdio 确保 `stdout` 零杂音；远程优先无状态 Streamable HTTP，网关已关缓冲并验证超时/重连。
- [ ] **原语克制**：静态只读上下文划归 Resource，单会话暴露 Tool ≤ 15 个且无近义冲突。
- [ ] **契约防呆**：描述写清边界与反例；枚举/正则约束完备；列表接口强制分页与字节截断。
- [ ] **写操作兜底**：高危工具全量配备 `idempotency_key` 与 `dry_run`，Host 侧接入人工确认。
- [ ] **错误自愈**：业务异常统一封装为 `isError: true` + 修正建议，不裸抛堆栈或滥用协议错误码。
- [ ] **安全隔离**：接入 OAuth 2.1 / Scoped Token，禁共享超管与盲透传；容器非 root + 出网白名单 + 工具指纹锁。
- [ ] **可观测性**：Trace ID 透传就绪，延迟、校验失败率、返回体积与写操作审计全部接入告警。

MCP 正在成为大模型连接企业数据与业务系统的事实标准协议。吃透 JSON-RPC 生命周期、选稳传输架构、把 Tool Schema 当成面向概率推理引擎的高可靠契约去打磨，你的 MCP Server 才能真正稳稳跑在生产一线。
