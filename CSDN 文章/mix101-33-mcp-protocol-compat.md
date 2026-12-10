# MCP 多版本协议兼容实战

> 上周三凌晨两点，客服群里开始刷同一条报错：`Server rejected initialize: unsupported protocolVersion`。
> 我们的知识库 MCP 服务端没挂，监控一片绿，可接进来的 Agent 客户端在十分钟内全部握手失败。
> 根因是客户端 SDK 自动升级到了 `2025-06-18`，而服务端还停在 `2024-11-05`，中间隔了两代协议。
> 这篇文章把那次事故之后我们做的全部改造摊开讲：能力协商、可选字段、适配层、测试矩阵、灰度路径。

## 一、版本不一致的真实故障现场

MCP 的版本号是日期字符串，看起来人畜无害，实际是一份硬契约，比大多数 REST API 的 `v1/v2` 严格得多。

协议在 `2024-11-05`、`2025-03-26`、`2025-06-18` 三个节点上都动过结构，而且改的不只是字段，传输层和语义层一起变。

我们当时的服务端只认第一个版本。客户端 SDK 在某个 patch 版本里把默认版本号提到了最新，`initialize` 里带的就是新版本。

按规范，服务端遇到不支持的版本不能报错退出，只能回一个自己支持的最高版本。这一步的"礼貌"恰恰是坑的起点。

### 1.1 三个时间点的协议差异

三份协议的差异不是"多几个字段"这么简单。下表是我们内部对齐时用的速查表，每次升级前都要逐行过一遍。

| 版本 | 传输方式 | 关键变化 | 我们的处置 |
| --- | --- | --- | --- |
| 2024-11-05 | HTTP + SSE 双端点 | 首版规范，工具只返回文本 content | legacy 池长期保留 |
| 2025-03-26 | Streamable HTTP 单端点 | OAuth 2.1、工具注解、批量 JSON-RPC | 新服务默认版本 |
| 2025-06-18 | Streamable HTTP | 移除批量、新增 structuredContent、elicitation | 灰度中，强制版本头 |

表里最容易被忽略的是第三行。`2025-06-18` 要求每个 HTTP 请求都带 `MCP-Protocol-Version` 头，缺了直接 400。

而 `2025-03-26` 之前的服务端根本不看这个头。所以"服务端不校验"这件事本身，就成了老服务端能容忍新客户端的假象。

### 1.2 报错长什么样

真正的坑是报错信息不一致。同一个不兼容，三种客户端给你三种提示，排查路径完全不同。

第一类是显式拒绝：服务端返回 `-32602 Invalid params`，消息里带版本号。这种最好查，五分钟能定位。

第二类是静默降级：服务端回了老版本，客户端没校验返回值，照常发 `tools/call`，但字段语义已经变了。

第三类最阴：传输层就挂了。新客户端用 Streamable HTTP 打单端点，老服务端只监听 `/sse`，直接 404。

我们那晚遇到的是第二类。日志里没有任何 error，只有业务侧的空结果，直到有人发现返回里少了 `structuredContent`。

### 1.3 谁该为不兼容负责

这个问题在团队里吵了一晚上。我的结论是：**客户端必须校验，服务端必须声明，网关必须可观测**，三方都不能指望对方兜底。

客户端校验成本极低，就是比较一下 `result.protocolVersion` 和自己能处理的集合，不匹配就主动断开。

服务端要做的不是"尽量兼容"，而是把支持版本列表显式暴露出来，让探活请求一秒钟能问出来。

网关层要记录每次握手的 `(client_ver, server_ver)` 组合。这个二维计数是后面所有灰度决策的数据基础。

## 二、能力协商到底协商了什么

很多人把 `initialize` 当成一个握手寒暄，实际上它是整条会话的能力契约，后面每个调用都受它约束。

协商结果由三部分组成：协议版本、双方能力位（capabilities）、身份信息（clientInfo / serverInfo）。

版本决定"语法"，能力位决定"词汇"。两者必须同时匹配，只对一个照样会炸。

### 2.1 三段式握手的关键字段

标准流程是 `initialize` 请求 → `initialize` 响应 → `notifications/initialized` 通知，三步缺一不可。

第三步那个通知特别容易被漏。漏了之后，服务端认为客户端还没准备好，部分实现会拒绝后续所有请求。

请求体里真正起作用的只有四个字段，其余都是可选的装饰。我把它们列在下表，标注了必填性。

| 字段 | 方向 | 必填 | 说明 |
| --- | --- | --- | --- |
| protocolVersion | C→S | 是 | 客户端支持的最新版本，服务端据此裁决 |
| capabilities | C→S | 是 | 客户端能接收的能力，如 roots、elicitation |
| clientInfo | C→S | 是 | 名称与版本，用于排障与灰度分流 |
| protocolVersion | S→C | 是 | 服务端最终选定的版本，客户端必须复核 |
| capabilities | S→C | 是 | 服务端实际提供的能力，是"可用集合" |

最后一行值得强调：服务端返回的 `capabilities` 才是权威。客户端自己声明的能力，只代表"我能处理"。

### 2.2 服务端拒绝的正确姿势

如果双方版本集合完全无交集，服务端应该返回错误而不是降级到任意版本。

我们的做法是先裁决再应答，把"降级"和"拒绝"分成两条路径，日志里用不同 level 记录。

```json
// 1) 客户端发起握手
{"jsonrpc":"2.0","id":1,"method":"initialize",
 "params":{"protocolVersion":"2025-06-18",
           "capabilities":{"elicitation":{},"roots":{"listChanged":true}},
           "clientInfo":{"name":"ops-agent","version":"2.4.0"}}}

// 2) 服务端只支持到 2025-03-26 时的合法应答
{"jsonrpc":"2.0","id":1,
 "result":{"protocolVersion":"2025-03-26",
           "capabilities":{"tools":{"listChanged":true}},
           "serverInfo":{"name":"kb-server","version":"1.9.2"}}}
```

注意第二段：服务端没有报错，它只是把版本降到自己能给的最高值。这是规范要求的"礼貌降级"。

礼貌降级的代价是客户端必须自己发现降级。所以我们在客户端加了强制断言，不等业务代码报错。

### 2.3 能力位的依赖关系

能力位之间不是平级的，有隐含依赖。最典型的是 `elicitation` 依赖 `tools`，没有工具就没东西可问。

还有 `resources.subscribe` 依赖 `resources`。只声明订阅不声明资源，部分实现会直接抛异常。

我在适配层里写了一张依赖图，启动时做一次拓扑校验，缺父能力就自动裁掉子能力。

```mermaid
flowchart TD
    A["Client 发起 initialize<br/>protocolVersion=2025-06-18"] --> B{"Server 支持该版本?"}
    B -- 是 --> C["返回同版本 + capabilities"]
    B -- 否 --> D["返回自身最高支持版本"]
    D --> E{"Client 能否处理该版本?"}
    E -- 是 --> F["降级会话, 打 compat=downgraded 标记"]
    E -- 否 --> G["主动断开, 记录 -32602"]
    C --> H["发送 notifications/initialized"]
    F --> H
    H --> I["进入业务调用阶段"]
    I --> J{"能力位是否满足?"}
    J -- 否 --> K["裁剪功能, 走文本降级"]
    J -- 是 --> L["正常结构化返回"]
```

这张图的重点在最后两个分支。很多团队只做了版本协商，没做能力裁剪，结果功能开关形同虚设。

## 三、可选字段与向后兼容的边界

协议演进的基本规则是"加字段不算破坏"，但现实里加字段照样能让老客户端崩溃。

原因通常不是字段本身，而是客户端用了严格反序列化，或者用 `isinstance` 做了全等判断。

### 3.1 加字段与删字段

加字段是安全的，前提是接收方忽略未知字段。Python 的 `dataclass` 默认就做不到，`pydantic` 要显式配置。

删字段和改语义是破坏性的，这两种只能靠版本门槛挡住，不能靠"宽容解析"糊过去。

我们在评审时用一条硬规则：**只在 minor 版本内加可选字段，删改必须跨版本**。

下面这段是我们服务端的版本裁决函数，逻辑很短，但它决定了整条链路的兼容边界。

```python
SUPPORTED = ("2024-11-05", "2025-03-26", "2025-06-18")

def negotiate(client_ver: str, server_ver: str) -> str:
    if client_ver not in SUPPORTED:
        raise ValueError(f"unknown client version {client_ver}")
    if client_ver == server_ver:
        return client_ver
    # 取双方都支持的最大版本，不要盲目采信服务端返回值
    common = [v for v in SUPPORTED if v <= client_ver and v <= server_ver]
    if not common:
        raise RuntimeError(f"no common version: {client_ver} vs {server_ver}")
    chosen = max(common)
    log.warning("version downgraded %s -> %s", client_ver, chosen)
    return chosen
```

日期字符串按字典序比较正好等于按时间比较，这是这套协议版本号设计得聪明的地方，省掉一个解析器。

但别在别处滥用这个巧合。一旦有人把版本号改成 `v2.1` 这种形式，这段代码立刻失效。

### 3.2 结构化输出的降级路径

`2025-06-18` 引入 `structuredContent`，让工具可以同时返回人类可读文本和机器可解析结构。

老版本没有这个字段，只能把 JSON 序列化进 `content` 的 text 块里。这个降级必须由服务端做。

我们第一版让客户端自己做降级，结果每个客户端实现一遍，行为还不一致，最后统一收回到服务端。

### 3.3 未知字段的容忍策略

容忍未知字段是有边界的。容忍到"什么都收"的程度，等于放弃了契约校验，问题会推迟到更难查的地方。

我的建议是三层策略：传输层全收，适配层白名单校验，业务层只拿强类型对象。

这样未知字段不会导致解析失败，但也不会静默流进业务逻辑，出问题时有明确的拦截点。

## 四、版本适配层的分层设计

事故之后我们抽了一个适配层。它的目标不是"支持所有版本"，而是让版本差异只出现在一个文件里。

这条约束很关键。差异一旦散落到业务代码，半年后就没人敢升级协议了。

### 4.1 四层结构与职责

从上到下是业务层、适配层、传输层、连接层。业务层完全不知道协议版本的存在。

适配层负责三件事：版本裁决、字段映射、能力裁剪。它对外只暴露一个 `McpAdapter` 接口。

传输层处理 Streamable HTTP 与 SSE 的差异，连接层管重连、心跳和超时。

| 层 | 职责 | 是否感知版本 | 改动频率 |
| --- | --- | --- | --- |
| 业务层 | 工具编排、结果渲染 | 否 | 高 |
| 适配层 | 裁决、映射、裁剪 | 是 | 中 |
| 传输层 | 端点、头部、流式解析 | 部分 | 低 |
| 连接层 | 重连、心跳、限流 | 否 | 极低 |

这张表的价值在于定责。任何"新版本不兼容"的工单，先看它落在哪一层，再决定谁去改。

### 4.2 特性开关的命名

特性开关不要用版本号命名，要用能力名命名。`enable_2025_06_18` 这种写法三个月后就是灾难。

正确的写法是 `has_structured_content`、`supports_elicitation`，让开关的语义和协议版本解耦。

```python
class McpAdapter:
    """把不同协议版本的差异收敛在一个薄层里。"""
    def __init__(self, version: str, caps: dict):
        self.version = version
        self.caps = caps

    @property
    def has_structured(self) -> bool:
        return self.version >= "2025-06-18"

    def tool_result(self, payload: dict) -> dict:
        if self.has_structured:
            return {"content": payload["content"],
                    "structuredContent": payload["data"]}
        # 老版本：把结构化数据塞进文本块，保证下游解析不炸
        return {"content": payload["content"] + [
            {"type": "text", "text": json.dumps(payload["data"])}]}
```

这段代码只有二十来行，却挡住了我们 90% 的版本差异。剩下的 10% 在传输层。

### 4.3 适配层的失败兜底

适配层自己也会失败，尤其是版本号格式异常、能力位缺失这类脏数据。

兜底策略是"降级到最保守版本"，而不是抛异常。保守版本意味着只有文本 content，没有结构化输出。

但降级必须打标记。我们在响应里塞 `compat` 字段，监控按这个字段聚合，能立刻看出降级比例。

降级比例超过 5% 就告警。这个阈值是我们踩了两次坑之后定的，低于 5% 属于正常的长尾客户端。

## 五、兼容性测试矩阵怎么搭

兼容性测试最忌讳"只测最新对最新"。真实流量的版本组合是错配的，测试必须覆盖错配。

### 5.1 版本维度的组合爆炸

三个版本、两种传输，笛卡尔积就是 3×3×2 共 18 组。加上认证模式还能翻倍。

18 组并不算多，一组跑十秒，三分钟能跑完。真正的问题是这 18 组里只有一部分有业务意义。

我们的做法是保留全部 18 组做冒烟，再挑 6 组做完整功能回归。冒烟看握手，回归看工具调用。

### 5.2 契约测试的断言点

断言点不要写"返回 200"，要写具体的结构约束。我列了五个必查项，缺一个都算不通过。

第一，`protocolVersion` 必须在双方支持集合的交集内。第二，`capabilities` 必须是非空对象。

第三，`notifications/initialized` 必须被服务端接受。第四，工具列表的 `inputSchema` 必须是合法 JSON Schema。

第五，错误路径必须返回标准 JSON-RPC 错误码，而不是 HTTP 500 加一段 HTML。

### 5.3 用矩阵表驱动 CI

矩阵配置写在 CI 里，用 YAML 展开，跑完把结果写库。这样能画出"哪两个版本组合最容易出问题"的热力图。

```yaml
# .github/workflows/compat.yml 片段
strategy:
  fail-fast: false
  matrix:
    client: ["2024-11-05", "2025-03-26", "2025-06-18"]
    server: ["2024-11-05", "2025-03-26", "2025-06-18"]
    transport: ["streamable-http", "sse"]
steps:
  - run: |
      python -m compat.run \
        --client ${{ matrix.client }} \
        --server ${{ matrix.server }} \
        --transport ${{ matrix.transport }} \
        --report out/${{ matrix.client }}_${{ matrix.server }}.json
```

`fail-fast: false` 是必须的。默认的快速失败会让你只看到第一个报错，而兼容性问题往往是成组出现的。

结果落库之后，用一条 SQL 就能捞出近七天所有失败组合，比翻 CI 日志快得多。

```sql
-- 兼容性矩阵落库，CI 每次跑完写入一行
CREATE TABLE compat_matrix (
  id          BIGSERIAL PRIMARY KEY,
  client_ver  TEXT NOT NULL,
  server_ver  TEXT NOT NULL,
  transport   TEXT NOT NULL,
  case_name   TEXT NOT NULL,
  passed      BOOLEAN NOT NULL,
  latency_ms  INT,
  run_at      TIMESTAMPTZ DEFAULT now()
);

SELECT client_ver, server_ver,
       count(*) FILTER (WHERE NOT passed) AS failed
FROM compat_matrix
WHERE run_at > now() - interval '7 days'
GROUP BY 1, 2
HAVING count(*) FILTER (WHERE NOT passed) > 0
ORDER BY failed DESC;
```

这张表跑了三个月，最常失败的是 `2025-06-18` 客户端配 `2024-11-05` 服务端，占了全部失败的六成。

原因就是前面说的第三类故障：单端点打双端点，直接 404。这条数据直接决定了我们灰度时的拦截规则。

## 六、灰度升级路径与回滚开关

兼容性做得好不好，最终体现在"能不能安全升级"。升级顺序错了，测试再全也白搭。

### 6.1 服务端先行还是客户端先行

我们的结论是：**服务端必须先行，且必须向下兼容至少一个版本**。反过来做必然出事故。

服务端先支持新版本，老客户端不受影响。等新版本稳定运行两周，再放新客户端进来。

客户端后行，是因为客户端不可控。SDK 自动升级、用户自己打包，你没法保证版本分布。

服务端可控，可以按客户端版本分流。这就是为什么顺序不能反。

### 6.2 按版本分流的网关策略

网关拿到 `clientInfo.version` 和 `protocolVersion` 之后，按版本把请求打到不同的服务池。

老客户端进 legacy 池，新客户端按比例进新版池。比例从 1% 开始，每天翻倍。

```python
def pick_server(version: str, client_id: str) -> str:
    """按协议版本分流：老客户端进 legacy，新客户端按 5% 灰度进 v2。"""
    if version < "2025-03-26":
        return "kb-server-legacy"
    bucket = int(hashlib.sha1(client_id.encode()).hexdigest()[:8], 16) % 100
    if bucket < CANARY_PCT:      # CANARY_PCT 从 1 起，每天翻倍
        return "kb-server-v2"
    return "kb-server-v1"
```

用 `client_id` 哈希而不是随机数，是为了保证同一个客户端始终落同一个池。否则用户会看到时好时坏。

这个细节在排查时特别重要。随机会让复现变成碰运气，哈希能让复现变成必然。

版本头不要在客户端拼。客户端五花八门，总有人漏，交给网关统一注入最省事，也最容易审计。

```nginx
# http 块中：缺头时按服务端默认版本兜底，避免老客户端直接被 400
map $http_mcp_protocol_version $mcp_ver {
    default        "2025-03-26";
    "2024-11-05"   "2024-11-05";
    "2025-03-26"   "2025-03-26";
    "2025-06-18"   "2025-06-18";
}

location /mcp {
    proxy_set_header MCP-Protocol-Version $mcp_ver;
    proxy_pass http://kb_upstream;
    proxy_buffering off;          # 流式响应必须关缓冲，否则前端收不到增量
    proxy_read_timeout 300s;
}
```

`proxy_buffering off` 这行也踩过坑。开着缓冲时，SSE 的事件会被网关攒着，客户端表现为「卡住不动」。

超时也要单独放宽。工具调用超过默认的 60 秒很常见，网关先超时断开，日志里只会看到客户端报错。

### 6.3 回滚必须是一分钟级

回滚开关不能依赖发版。我们的做法是把 `CANARY_PCT` 放在配置中心，改成 0 即刻生效。

回滚的判定条件要写死，不要靠人判断。我们定的是：新池错误率超过 3%，或 P95 延迟上涨 50%，自动回滚。

自动回滚触发后，配置中心改值，网关在十秒内全部生效，存量连接自然超时退出。

这条链路我们演练过四次，最快一次从告警到全量回滚用了 47 秒。

## 七、六个高频坑与排障手册

下面六个坑是我们这一年真实踩过的，按踩到的次数排序。每个都附了复现条件。

### 7.1 六个高频坑的复现条件

| 坑 | 复现条件 | 后果 | 规避手段 |
| --- | --- | --- | --- |
| 漏发 initialized | 客户端自行实现握手 | 服务端拒绝全部请求 | 握手后强制断言 |
| 缺版本头 | 用 2025-06-18 但没加头 | HTTP 400 | 传输层统一注入 |
| 严格反序列化 | pydantic 未开 extra=allow | 新字段导致解析失败 | 适配层白名单 |
| 批量请求 | 沿用 2025-03-26 的数组 | 新版直接报错 | 单条发送 |
| Accept 不全 | 只声明 application/json | 流式响应被拒 | 同时声明两种 |
| 能力位空对象 | 服务端返回 {} | 客户端误判无工具 | 校验非空 |

第三行那个坑最隐蔽。它不会在握手阶段暴露，而是在某次工具返回新增字段时才炸，时间差可能有好几天。

第四行也值得说：批量请求在 `2025-06-18` 被移除了。如果你的代码里有 `jsonrpc` 数组，升级时会全军覆没。

### 7.2 排障的固定顺序

排障不要凭直觉。我整理了一个固定顺序，五步之内基本能定位到根因。

```text
握手失败排查顺序（30 秒内可定位）
1. 抓 initialize 的 request/response，比对两边 protocolVersion
2. 检查 HTTP 头是否带 MCP-Protocol-Version（2025-06-18 起必填）
3. 检查 Accept 是否同时声明 application/json 与 text/event-stream
4. 看服务端 capabilities 里有没有 tools / resources / prompts
5. 确认是否误用了 JSON-RPC 批量数组（2025-06-18 已移除）
```

第一步就能解决七成问题。因为大多数不兼容，本质就是版本号没对上，后面的步骤只是补充。

如果五步都过了还是不通，问题通常不在协议层，而在网络或认证，直接去看网关日志。

用 curl 探测对端实际支持的版本，比读文档快，也比问同事准。

```bash
# 探测对端实际支持的协议版本（Streamable HTTP）
curl -sS -X POST "$MCP_URL" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize",
       "params":{"protocolVersion":"2025-06-18","capabilities":{},
                 "clientInfo":{"name":"probe","version":"0"}}}' \
  | jq -r '.result.protocolVersion'

# 后续每个请求都必须带版本头，否则新版服务端会直接 400
curl -sS -X POST "$MCP_URL" \
  -H 'MCP-Protocol-Version: 2025-03-26' ...
```

这个探测脚本我放在了运维工具箱里，任何人接手都能一条命令问出对端版本，不用读代码。

## 八、上线前必做的检查清单

每次协议升级前，我们要求负责人逐项打勾，缺一项不许发。这张清单救过我们至少三次。

### 8.1 清单逐项确认

| 检查项 | 判定标准 | 责任人 |
| --- | --- | --- |
| 版本集合一致 | 客户端与服务端 SUPPORTED 有交集 | 客户端 owner |
| 握手断言 | 校验 protocolVersion 与 capabilities | 客户端 owner |
| 版本头注入 | 所有请求带 MCP-Protocol-Version | 网关 owner |
| 矩阵全绿 | 18 组冒烟 + 6 组回归通过 | 测试 owner |
| 降级可观测 | compat 标记进监控，阈值 5% | SRE |
| 回滚可用 | 配置中心改值，一分钟内生效 | SRE |

第二项和第三项是硬门槛。这两项没做，其他都白做，因为它们是唯一能在生产挡住问题的两道闸。

第五项经常被跳过。没有降级监控，你根本不知道有多少流量在走兼容路径，也就无法判断升级是否真的成功。

### 8.2 灰度放量的节奏

放量节奏我们固定成 1% → 5% → 20% → 50% → 100%，每一档至少观察两小时，跨一个业务高峰。

不要一天走完。很多兼容问题只在特定客户端版本加特定工具组合下出现，需要时间才能暴露。

每档放量后必看三个指标：握手失败率、降级标记比例、工具调用错误率。

三个指标任意一个异常，立刻回退到上一档，不要试图在灰度中修 bug。

### 8.3 长期维护的三条约定

最后留三条约定给半年后的自己。第一，新增版本时必须同步更新 SUPPORTED 元组和测试矩阵，两处一起改。

第二，任何破坏性变更必须提前两个版本公告，并在公告里给出具体的迁移代码。

第三，legacy 池不是永久设施。我们给每个老版本设了退役日期，到期前一个季度开始推动客户端升级。

这三条写进了团队的技术债看板，每季度复盘一次。协议兼容这件事，靠的不是聪明，是纪律。

回头看那晚的事故，最贵的不是修 bug 的两小时，而是之前三个月没人意识到版本号是一份契约。

只要把协商做对、把差异收进一个适配层、把矩阵跑起来，多版本共存就不再是负担，而是常态。
