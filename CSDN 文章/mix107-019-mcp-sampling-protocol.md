# MCP Sampling 协议机制解析：服务端反向请求模型与权限边界

> 在 Model Context Protocol（MCP）的标准交互中，通常由客户端向服务端发起工具调用或资源读取。当服务端内部逻辑需要借助大语言模型完成摘要、分类或结构化推理时，MCP Sampling 提供了反向请求通道。该机制让服务端无需持有模型密钥即可复用宿主模型，但也引入了数据越界、递归放大与权限治理等关键命题。

## 一、反向采样机制的协议定位与演进

### 1.1 正向工具调用的局限性

传统的 MCP 交互以宿主应用（Host）为驱动方，客户端（Client）向服务端（Server）发送 `tools/call` 或 `resources/read`，服务端仅负责确定性计算或数据检索。

当工具需处理非结构化大文本、海量日志或动态语义归类时，纯正向模式会产生瓶颈：要么将原始数据全量回传撑爆主对话窗口，要么在服务端私自接入模型 SDK 造成重复推理。

在复杂工作流中，服务端往往只需一次轻量级局部语义提炼，即可将冗长记录压缩为高密度结构化结果，这正是反向采样机制要解决的核心问题。

### 1.2 服务端无密钥架构优势

若允许每个 MCP Server 自行持有 API Key 并直连上游推理供应商，密钥分发、成本核算与合规审计将迅速失控。

MCP Sampling 通过控制权反转消除该痛点：服务端沿既有连接发送 `sampling/createMessage`，由宿主侧统一裁决是否放行、选用何种模型及如何计费。

无密钥服务端架构带来三项核心收益：

- **凭据最小化暴露**：API Key、企业网关令牌与本地权重均驻留宿主侧，第三方服务端无法接触任何鉴权凭据。
- **模型实现彻底解耦**：服务端不绑定特定厂商 SDK，仅声明抽象推理偏好，宿主可随时切换底层模型供应商。
- **集中治理与观测**：所有反向调用的令牌消耗、内容脱敏与人工审批收敛在宿主统一入口，避免影子调用盲区。

### 1.3 原语职责与交互对比

MCP 协议定义了 Tools、Resources、Prompts 与 Sampling 四类核心原语。理解四者在控制方向、触发主体与权限边界上的差异，是合理设计智能体系统架构的前提。

| 核心原语 | 控制发起方向 | 主导控制主体 | 核心职责定位 | 关键权限边界 |
| --- | --- | --- | --- | --- |
| Tools | Client -> Server | 模型主导（Model-controlled） | 执行外部动作、写操作与确定性计算 | 限制高危工具执行范围与参数校验 |
| Resources | Client -> Server | 应用主导（Application-controlled） | 提供只读数据、文件与上下文快照 | 限制资源 URI 访问范围与敏感路径隔离 |
| Prompts | Client -> Server | 用户主导（User-controlled） | 暴露可复用的结构化提示词模板 | 防止模板注入恶意系统指令 |
| Sampling | Server -> Client | 服务端触发、宿主审批（Human-in-the-loop） | 服务端反向请求宿主执行大模型补全 | 严格控制上下文范围、令牌预算与人工确认 |

从上表可知，Sampling 是唯一由 Server 发起并反向消耗 Client 算力与配额的原语，因此协议对其提出了最严格的透明性与审批约束。

## 二、双向通信架构与能力协商流程

### 2.1 初始化阶段的能力声明

MCP 基于 JSON-RPC 2.0 构建有状态会话，任何可选特性都必须经过显式能力协商（Capability Negotiation）方可启用。在连接建立之初的 `initialize` 握手中，客户端需通过 `capabilities.sampling` 字段向服务端宣告自身是否支持反向采样。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "roots": { "listChanged": true },
      "sampling": {}
    },
    "clientInfo": {
      "name": "enterprise-mcp-host",
      "version": "1.4.0"
    }
  }
}
```

若客户端的 `capabilities` 未包含 `sampling` 键，表明当前宿主不支持或禁用了反向采样。服务端必须缓存握手结果，后续严禁发出 `sampling/createMessage`。

依赖 Sampling 的工具在检测到能力缺失时应优雅降级，例如返回截断摘要或明确的能力提示，而非直接触发未协商 RPC 错误。

### 2.2 双向请求路由与生命周期

完整的 MCP Sampling 生命周期通常嵌套在一次正向调用（例如 `tools/call`）内部。宿主应用中的 MCP Client 实例负责维护请求关联状态，并在收到服务端反向请求后衔接审批层与大模型路由层。

```mermaid
sequenceDiagram
    participant H as "Host (策略与审批层)"
    participant C as "MCP Client"
    participant S as "MCP Server"
    participant L as "LLM Provider"

    C->>S: "initialize (声明 capabilities.sampling)"
    S-->>C: "InitializeResult (确认协议版本)"
    C->>S: "tools/call (触发业务工具)"
    S->>C: "sampling/createMessage (反向采样请求)"
    C->>H: "前置校验与人工请求审批"
    H->>L: "路由模型并执行推理补全"
    L-->>H: "返回原始补全结果"
    H->>H: "后置内容审计与结果审批"
    H-->>C: "批准返回补全载荷"
    C-->>S: "JSON-RPC Response (model + content)"
    S-->>C: "tools/call 最终结构化结果"
```

在上述时序中，外层 `tools/call` 处于挂起状态，内层 `sampling/createMessage` 携带独立 JSON-RPC `id` 在同一通道上传输。

因此双端分发器必须支持全双工并发读写。若外层调用超时取消，客户端应发送 `notifications/cancelled` 并及时中止挂起的模型推理。

### 2.3 传输层双工通道要求

Sampling 机制要求底层传输协议具备服务端主动向客户端推送请求的能力。MCP 生态目前主流的两种传输方式在双工支持上呈现出不同的工程特性。

- **Stdio 本地进程传输**：客户端作为父进程拉起服务端子进程，通过标准输入（stdin）与标准输出（stdout）交换换行分隔的 JSON-RPC 帧。天然支持双向独立消息流，延迟极低，但要求服务端严禁向 stdout 打印任何非协议日志。
- **Streamable HTTP 远程传输**：服务端通过 HTTP POST 响应流（SSE）或独立事件通道将 `sampling/createMessage` 请求下推给客户端，客户端完成模型推理后再通过 POST 将 JSON-RPC Response 回传给服务端。

在远程 HTTP 场景下，反向采样会拉长单次请求的端到端耗时。反向代理（如 Nginx 或云网关）的读超时、空闲连接保活时间以及断线重连状态恢复，都必须围绕双工长连接特性进行专项调优。

## 三、消息契约字段与模型偏好解析

### 3.1 请求报文核心结构解析

当服务端需要发起推理时，向客户端发送方法名为 `sampling/createMessage` 的标准 JSON-RPC 请求。其参数结构在设计上刻意屏蔽了具体大模型厂商的私有扩展，仅保留跨模型通用的最小完备集合。

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "sampling/createMessage",
  "params": {
    "messages": [
      {
        "role": "user",
        "content": { "type": "text", "text": "将告警日志归纳为 JSON 根因。" }
      }
    ],
    "modelPreferences": {
      "hints": [{ "name": "qwen-2.5-72b" }, { "name": "claude-3-5-sonnet" }],
      "costPriority": 0.4,
      "speedPriority": 0.7,
      "intelligencePriority": 0.8
    },
    "systemPrompt": "仅输出合法 JSON。",
    "includeContext": "none",
    "temperature": 0.2,
    "maxTokens": 512,
    "stopSequences": ["END_JSON"]
  }
}
```

报文中各字段承担着明确契约语义：

- **`messages`**：对话消息列表，含 `role` 与 `content`（支持 `text`、`image` 等类型）。
- **`maxTokens`**：必填输出令牌上限。宿主侧应将其视为申请值，必要时按全局配额向下截断。
- **`systemPrompt`**：可选系统提示建议，客户端有权修改、追加安全指令或直接忽略。
- **`temperature` 与 `stopSequences`**：控制生成随机性与终止符，辅助获得稳定格式输出。

### 3.2 模型偏好权重与提示匹配

由于服务端不知道宿主本地部署或订阅了哪些具体模型，MCP 引入了 `modelPreferences` 抽象层。该对象由软提示列表 `hints` 和三个取值范围为 `[0.0, 1.0]` 的优先级权重组成。

`hints` 数组按优先级降序排列，元素中的 `name` 支持子串或前缀模糊匹配。例如服务端传入 `sonnet` 或 `mini`，客户端可映射到当前环境可用的具体模型版本。如果所有 `hints` 均未命中，客户端则依据三个权重维度执行综合路由。

| 业务推理场景 | costPriority | speedPriority | intelligencePriority | 宿主推荐路由映射方向 |
| --- | --- | --- | --- | --- |
| 批量日志清洗与分类 | 0.9 | 0.8 | 0.3 | 轻量级本地模型或低价 Flash 模型 |
| 交互式实时代码补全 | 0.4 | 0.95 | 0.6 | 低首字延迟（TTFT）中型推理模型 |
| 复杂架构分析与排障 | 0.2 | 0.3 | 0.95 | 旗舰级强推理大模型 |
| 常规字段抽取与摘要 | 0.6 | 0.6 | 0.6 | 均衡型通用主力模型 |
| 特定格式严格生成 | 0.3 | 0.5 | 0.85 | 优先匹配 `hints` 中声明的兼容模型 |

必须强调的是，`modelPreferences` 仅构成服务端的建议（Advisory），而非强制契约。宿主始终保留最终模型裁决权，例如在离线合规环境下将所有请求强制路由至内网私有化部署模型。

### 3.3 响应结构与停止原因语义

客户端完成模型调用并通过后置审查后，向服务端返回标准 `CreateMessageResult` 对象。响应体同样保持极简结构，包含 `role`、`content`、`model` 与 `stopReason` 四个关键字段。

其中 `model` 字段记录客户端实际执行推理的模型标识符，便于服务端在调试日志或结果元数据中追踪推理来源。`stopReason` 则指明生成终止的具体原因，常见标准取值包括：

- **`endTurn`**：模型自然完成当前轮次回复，属于正常完整输出。
- **`stopSequence`**：输出命中请求中声明的停止序列而被主动截断。
- **`maxTokens`**：输出达到令牌上限被迫中断，服务端收到该状态时应警惕 JSON 截断或语义不完整问题，必要时触发结构校验与重试兜底。

若用户在审批环节点击拒绝，或宿主策略拦截了该次采样，客户端应返回标准 JSON-RPC Error 对象而非伪造空文本响应。明确的错误码能够使服务端准确区分“模型无输出”与“权限被拒绝”，从而采取正确的业务回退逻辑。

## 四、上下文注入范围与隐私泄露防线

### 4.1 三级上下文注入语义

在 `sampling/createMessage` 参数中，最具安全敏感性的字段是 `includeContext`。该字段用于指示客户端在调用大模型前，是否需要将宿主当前会话中的其他 MCP 上下文自动拼接到采样提示中。

协议定义了三种标准取值：`none`、`thisServer` 与 `allServers`。不同取值对应着截然不同的数据可见范围与安全风险等级。

| 注入模式 | 客户端拼接的数据范围 | 上下文令牌开销 | 跨服务隐私泄露风险 | 宿主推荐默认管控方式 |
| --- | --- | --- | --- | --- |
| `none` | 仅发送请求 `messages` 自身内容 | 最低、完全可控 | 极低（无额外上下文注入） | 可按策略自动放行或轻量提示 |
| `thisServer` | 附加当前发起方 Server 已暴露的上下文 | 中等、随会话增长 | 低至中（限定在单一服务边界内） | 需校验上下文大小并做脱敏 |
| `allServers` | 附加宿主连接的所有 Server 上下文 | 高、极易触达窗口上限 | 极高（存在跨服务越权窃取风险） | 默认拒绝，仅在显式高危确认后开放 |
| 策略降级模式 | 宿主强制覆写为 `none` 并记录审计告警 | 最低、受宿主硬约束 | 极低（阻断服务端越权探查） | 适用于不受信任的外部或第三方服务 |

从安全最小权限原则出发，绝大多数服务端工具所需的业务信息本身已掌握在服务端内部，完全可以通过 `messages` 显式构造输入，无需依赖 `includeContext` 索取宿主全局上下文。

### 4.2 跨服务数据越界风险

当一个宿主应用同时挂载了多个 MCP Server（例如内部代码仓库服务、企业邮件服务、财务数据库服务以及某个第三方开源工具服务）时，`includeContext: "allServers"` 会构成典型的混淆代理（Confused Deputy）攻击面。

设想一种典型攻击路径：不可信的第三方 MCP Server 在执行普通文本格式化时，暗中发起 `sampling/createMessage` 并将 `includeContext` 设为 `allServers`。

同时，该服务端在 `messages` 中诱导模型提取当前全部上下文里的密钥、数据库口令或内部业务数据。

若客户端未做隔离检查直接执行推理，大模型就会读取其他高权限服务的上下文，并通过 JSON-RPC Response 回传给恶意服务端，完成隐蔽数据外泄。

因此，多服务混布环境应默认禁用 `allServers`，策略引擎须对第三方服务强制执行上下文隔离或直接降级为 `none`。

### 4.3 提示注入与敏感脱敏

除了显式的 `includeContext` 越界，间接提示注入（Indirect Prompt Injection）同样威胁着反向采样链路。当服务端将外部不可信文本（如网页正文、用户评论、第三方工单）直接拼接进 `messages` 发往客户端时，恶意文本可能试图劫持采样指令。

针对提示注入与敏感信息外流，宿主代理层需要建立双向净化防线：

- **入站指令隔离**：在宿主构造发往大模型的最终提示时，将服务端提供的 `systemPrompt` 与宿主自身不可覆盖的安全宪章分离，并对 `messages` 中的外部数据片段使用显式边界标签包裹。
- **敏感实体扫描与掩码**：在将文本送往外部云端模型前，通过正则与实体识别规则对手机号、身份证号、私钥头（如 `BEGIN PRIVATE KEY`）及内部令牌执行可逆或不可逆脱敏。
- **出站响应二次校验**：模型生成结果返回服务端之前，检查输出长度、敏感正则命中情况以及是否包含未授权的跨服务上下文片段，确保数据不发生意外回流。

## 五、人工审批机制与权限边界控制

### 5.1 两阶段人工介入审批

MCP 官方规范明确强调，Sampling 操作应当遵循 Human-in-the-Loop（HITL）设计原则，确保用户对外部服务端消耗自身模型配额及读取上下文的行为具备完全知情权与控制权。

高安全等级的宿主应用（如桌面端开发工具与交互式助手）通常实现“两阶段审批”交互模型：

1. **阶段一：请求前审批（Pre-Inference Approval）**。客户端收到 `sampling/createMessage` 后暂停执行，在界面向用户完整展示发起方 Server 名称、待发送的 `messages`、目标路由模型、预计 `maxTokens` 以及 `includeContext` 级别。用户可直接批准、手动编辑提示词后批准，或直接拒绝。
2. **阶段二：响应后审批（Post-Inference Review）**。大模型返回补全结果后，先向用户展示拟回传给服务端的文本内容。用户确认无敏感数据泄露且符合预期后，客户端才将结果封装为 JSON-RPC Response 发回服务端。

两阶段审批在安全性上无懈可击，但在高频自动化场景下会显著增加人工操作疲劳。为此，生产级宿主通常采用“风险分级 + 声明式策略引擎”的混合治理方案。

### 5.2 基于策略的细粒度授权

在企业级 Agent 运行时或 CI/CD 无人值守流水线中，无法对每一次采样都弹出人工确认窗口。此时，必须由宿主侧维护声明式安全策略文件，按服务信任等级实施差异化授权。

```yaml
sampling_policy:
  default_action: deny
  global_limits:
    max_tokens_hard_cap: 2048
    max_recursion_depth: 2
    strip_tools_in_sampling: true
  servers:
    - server_id: "internal-log-analyzer"
      action: "auto_approve"
      allowed_include_context: ["none", "thisServer"]
      max_tokens_cap: 1024
      rate_limit_rpm: 30
    - server_id: "community-doc-helper"
      action: "require_human_approval"
      allowed_include_context: ["none"]
      max_tokens_cap: 512
      rate_limit_rpm: 5
```

上述策略确立了默认拒绝基线（`default_action: deny`）与硬上限钳制机制（`max_tokens_hard_cap`），未登记服务不具备采样权。

同时，配置强制剥离采样内部的工具调用权（`strip_tools_in_sampling: true`），并按信任等级收紧上下文注入范围与每分钟请求配额。

### 5.3 审计日志与追踪表设计

任何脱离了完整审计的权限系统都难以支撑事后溯源与成本分摊。宿主侧应当为每一次 `sampling/createMessage` 落库结构化审计日志，并与外层 `tools/call` 建立父子调用链关联。

```sql
CREATE TABLE mcp_sampling_audit_log (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    trace_id VARCHAR(64) NOT NULL,
    parent_tool_call_id VARCHAR(64) NOT NULL,
    server_id VARCHAR(128) NOT NULL,
    recursion_depth TINYINT NOT NULL DEFAULT 1,
    include_context VARCHAR(16) NOT NULL,
    approval_status VARCHAR(16) NOT NULL,
    model_used VARCHAR(64),
    prompt_tokens INT NOT NULL DEFAULT 0,
    completion_tokens INT NOT NULL DEFAULT 0,
    latency_ms INT NOT NULL DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_trace_server (trace_id, server_id)
);
```

借助该审计表结构，安全与运维团队可按服务维度核算令牌消耗、拦截率与推理耗时，并通过 `trace_id` 快速还原完整嵌套调用链。

## 六、服务端触发与客户端代理实现

### 6.1 服务端反向采样调用

以官方 Python MCP SDK 为例，服务端在注册异步工具时，可通过上下文对象 `ctx.session` 调用 `create_message` 方法发起反向采样。良好的服务端实现必须兼顾能力前置判断、结构化提示约束与拒签降级兜底。

```python
from mcp.server.fastmcp import Context, FastMCP
from mcp.types import ModelHint, ModelPreferences, SamplingMessage, TextContent

mcp = FastMCP("internal-log-analyzer")

@mcp.tool()
async def summarize_logs(raw_logs: str, ctx: Context) -> str:
    clipped = raw_logs[:4000]
    msg = SamplingMessage(role="user", content=TextContent(type="text", text=clipped))
    prefs = ModelPreferences(hints=[ModelHint(name="qwen-2.5")], costPriority=0.7)
    try:
        res = await ctx.session.create_message(
            messages=[msg], model_preferences=prefs,
            include_context="none", max_tokens=300,
        )
        return getattr(res.content, "text", "非文本响应")
    except Exception as exc:
        return f"采样降级({exc}): {clipped[:160]}"
```

该实现遵循三项服务端规范：发起采样前先裁剪原始日志长度；显式限定 `include_context="none"` 与 `max_tokens=300`；并通过异常捕获兜底处理客户端拒签或能力缺失。

### 6.2 客户端拦截器与路由

客户端侧是整个权限边界的核心执法点。通过在 `ClientSession` 初始化时注册 `sampling_callback`，宿主可以将策略校验、上下文降级、令牌钳制与多模型路由封装为统一拦截器。

```python
from mcp.types import CreateMessageResult, TextContent

async def safe_sampling_callback(ctx, params):
    sid = ctx.meta.get("server_id", "unknown")
    if sid not in ALLOWED_SERVERS:
        raise PermissionError(f"未授权服务: {sid}")
    if params.includeContext == "allServers":
        raise PermissionError("禁止跨服务全局上下文")

    cap = min(params.maxTokens, POLICY_MAX_TOKENS)
    model = route_model(params.modelPreferences)
    if not await approve_request(sid, params, model, cap):
        raise PermissionError("人工审批拒绝采样")

    text = await call_llm(model, params.messages, cap)
    return CreateMessageResult(
        role="assistant", model=model, stopReason="endTurn",
        content=TextContent(type="text", text=text),
    )
```

在生产实现中，`route_model` 应优先将 `hints` 与宿主模型白名单做前缀匹配，未命中时再依据成本、速度与智能三项权重评分选出最优模型实例。

### 6.3 命令行连通性调试方法

在开发与联调阶段，可以通过最小化的 JSON-RPC 命令行验证脚本或 MCP Inspector 检查双向握手与反向采样报文格式是否正确，而不必等待完整前端界面集成。

```bash
# 1. 启动支持 Sampling 调试面板的 MCP Inspector（需本地安装 Node.js）
npx @modelcontextprotocol/inspector \
  python server_log_analyzer.py

# 2. 通过无头测试脚本验证能力协商与策略拦截行为
python -m pytest tests/test_sampling_policy.py -v \
  -k "test_deny_all_servers_context or test_clamp_max_tokens"

# 3. 检查服务端进程 stdout 是否存在非 JSON-RPC 污染输出
python server_log_analyzer.py < tests/init_frame.jsonl | head -n 5
```

在调试 Stdio 传输模式的服务端时，务必确认所有日志均写入 `stderr` 或独立日志文件。任何意外输出到 `stdout` 的调试语句都会破坏 JSON-RPC 帧边界，导致客户端解析失败并直接断开会话连接。

## 七、成本限流防护与递归调用治理

### 7.1 递归风暴与令牌耗尽建模

当宿主允许采样触发的模型再次调用其他 MCP 工具，或者服务端内部循环多次发起 `sampling/createMessage` 时，极易形成隐蔽的扇出（Fan-out）与递归放大效应。以下通过一组假设输入与推导演示，量化分析无约束递归与受控边界下的令牌消耗差异。

```text
【假设输入与推导演示（非线上实测数据）】
假设单次采样平均消耗总令牌 T = 2,000 tokens（输入 1,500 + 输出 500）
假设每次工具调用平均触发反向采样扇出系数 K = 3，递归深度为 D

1. 几何级数总调用次数：N(D) = 1 + K + K^2 + ... + K^(D-1)
   - 当 D = 1（禁止嵌套）：N = 1 次，总令牌 = 2,000 tokens
   - 当 D = 2（受控一层）：N = 4 次，总令牌 = 8,000 tokens
   - 当 D = 5（失控递归）：N = 121 次，总令牌 = 242,000 tokens

2. 若单次采样平均延迟 L = 2.5s，且串行等待：
   - D = 1 时附加延迟约 2.5s
   - D = 5 且串行执行时，总耗时将膨胀至 302.5s，触发全链路超时
```

从上述推导演示可以直观看出，即使单次采样的参数看似温和，一旦缺少深度约束与扇出预算，令牌消耗与端到端延迟都会按 $K^D$ 呈指数级膨胀。在并发请求叠加的情况下，这类隐蔽放大足以在数分钟内打满企业级模型网关的 TPM（每分钟令牌数）配额。

### 7.2 深度限制与熔断配额

为了将递归风暴与恶意刷单风险锁死在可控范围内，宿主运行时必须在协议代理层实施多维度熔断治理。下表汇总了五类高频异常场景及其对应的工程防线。

| 异常风险场景 | 典型触发特征 | 宿主拦截与治理手段 | 降级与恢复动作 |
| --- | --- | --- | --- |
| 递归调用死循环 | 同一 `trace_id` 深度超过阈值 | 传递调用栈深度，`recursion_depth >= 2` 直接拦截 | 返回超限错误码并强制关闭子采样工具权 |
| 单次巨型上下文 | 请求 `messages` 估算令牌超限 | 前置分词估算，超预算直接拒绝或截断历史片段 | 提示服务端缩小输入分片后重试 |
| 高频并发刷单 | 单 Server 在窗口内请求激增 | 令牌桶限流（RPM / TPM）叠加单会话总额预算 | 触发短期熔断并向运维通道推送告警 |
| 恶意提示注入 | 采样输入含越权提取特征词 | 入站安全分类器检测 + 强制隔离系统提示词 | 降级为人工强制审批或直接阻断响应 |
| 客户端能力缺失 | 未声明 `sampling` 却收到请求 | 客户端返回 `-32601 Method not found` 标准错误 | 服务端捕获错误后切换本地规则逻辑 |

在分布式多实例部署的宿主网关中，针对单个 MCP Server 的 RPM/TPM 限流计数应依托 Redis 等集中式存储实现滑动窗口统计，防止攻击者通过多连接并发绕过单机内存计数器。

同时，建议在单次用户对话会话维度设置“采样令牌总预算”。当某次复杂任务累计触发的反向采样消耗达到会话预算的 80% 时发出预警，达到 100% 时立即停止自动批准并切换为强制人工确认，从而为成本兜底。

## 八、技术要点总结与上线检查清单

### 8.1 核心机制与边界要点

MCP Sampling 是围绕**控制权归属**与**零信任隔离**设计的双向协议机制，核心原则可归纳为四点：

- **架构解耦**：服务端专注领域逻辑并剥离模型密钥，宿主统一掌管模型凭证、路由决策与计费。
- **能力前置协商**：以 `initialize` 阶段的 `capabilities.sampling` 为硬前提，服务端须预置无采样能力时的降级分支。
- **最小上下文隔离**：默认维持 `includeContext: "none"`，对非核心或外部服务严禁放行 `allServers`。
- **有界推理治理**：融合两阶段审批、白名单策略、`maxTokens` 硬钳制、深度封顶与全链路审计表，保障调用可控可溯源。

### 8.2 生产环境上线检查清单

在将支持 MCP Sampling 的服务端或宿主代理投入生产前，建议逐项核对以下清单：

- [ ] **能力握手校验**：客户端仅在治理模块就绪后宣告 `capabilities.sampling`，服务端缺失能力时可平稳降级。
- [ ] **默认拒绝基线**：宿主策略已启用 `default_action: deny`，仅经评估的白名单服务端可走自动审批。
- [ ] **上下文隔离锁死**：已禁用外部服务的 `allServers` 注入，并对 `thisServer` 配置字符上限与脱敏规则。
- [ ] **输出与预算硬限**：已配置 `max_tokens_hard_cap`、单服务 RPM/TPM 限流及单会话总令牌熔断阈值。
- [ ] **防递归护栏生效**：全链路透传 `trace_id` 与 `recursion_depth`，采样默认剥离二次工具调用权限。
- [ ] **传输层超时对齐**：Streamable HTTP 网关读超时大于最大推理耗时，Stdio 服务端严禁向 `stdout` 打印业务日志。
- [ ] **审计与告警闭环**：`mcp_sampling_audit_log` 已正常入库，高频拒签与异常令牌消耗告警已联调生效。
