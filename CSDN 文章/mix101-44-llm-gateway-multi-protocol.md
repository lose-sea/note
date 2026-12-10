# 推理网关多协议适配实战：OpenAI/Anthropic 兼容

> 网关上线第一周，我们收到 17 个「模型答非所问」的工单，日志里没有一个 5xx。
> 最后一查，全是字段在翻译层被默默丢掉了：`system` 没发出去，`tool_choice` 变成了 auto，`max_tokens` 被默认成 512。
> 这篇文章把两套协议的字段映射、流式事件、错误码和别名路由全部摊开，附可直接跑的自检脚本。

接入大模型最贵的不是推理，是协议。

我们最初以为把 `base_url` 指到网关就完事了。结果每个客户端都要单独开一个适配分支：Python SDK 发 `messages` 数组，Claude 客户端把系统提示放在顶层 `system`，还有一个老 RAG 服务坚持把历史塞进一个叫 `prompt` 的字符串。

三个月里网关从 200 行 if-else 长到 3400 行，兼容测试用例从 3 个涨到 186 个。

这篇文章不讨论「该不该自研网关」，只讲一件事：当你必须同时兼容 OpenAI 与 Anthropic 两套协议时，哪些字段绝对不能糊弄，哪些差异可以优雅地假装不存在。

## 一、协议不统一带来的连锁反应

### 1.1 三套协议各自长什么样

OpenAI 把 system 当普通消息放进数组，Anthropic 把它拎成顶层字符串；OpenAI 的图片是 `image_url`，Anthropic 是 `source.base64`；OpenAI 的工具结果是 `role: tool`，Anthropic 是 `tool_result` 内容块。

差异不只在语法，更在语义。`max_tokens` 在 OpenAI 是可选的，在 Anthropic 是必填项；少传这一个字段，前者跑得好好的，后者直接 400。

我把三类客户端的真实特征列在下面，这张表后来成了我们路由策略的依据：

| 客户端类型 | 主要协议 | 典型字段习惯 | 迁移成本 |
| --- | --- | --- | --- |
| 移动端 App | OpenAI Chat | 只用 `stream: true` 与 `max_tokens` | 低 |
| 内部 Agent 平台 | Anthropic Messages | 依赖 `tool_use` 内容块与 `stop_reason` | 高 |
| 老 RAG 服务 | 纯文本补全 | 单个 `prompt` 字符串、无角色概念 | 中 |

### 1.2 一次截断事故的复盘

去年 11 月，客服反馈「回答只有半句就断了」，但前端显示一切正常。

翻日志才发现：客户端没传 `max_tokens`，网关给 Anthropic 补了默认 512；上游返回 `stop_reason: "max_tokens"`，翻译层却把任何非 `tool_use` 的结束原因一律映射成 `finish_reason: "stop"`。

前端看到 `stop` 就认为正常结束，于是没有任何告警。真正的问题被两层协议各自「合理」的默认值合谋藏了起来。

那次之后我立了一条规矩：凡是网关补的默认值，必须在日志里显式打出来，谁补的、补了什么都要可查。

### 1.3 网关该做什么不该做什么

网关只做四件事：协议翻译、别名解析、错误归一、配额与限流。

它不该做 RAG 检索、不该做 prompt 模板渲染、不该做业务级重试。我们第一版把 prompt 模板塞进网关，结果一次模板改动要让 5 个团队同步回归，代价远大于收益。

边界一旦模糊，网关就会变成第二个业务系统，而所有人都会开始绕过它——这才是最坏的结果，因为你失去了唯一的可观测入口。

我们还额外加了一条反向约束：客户端不得在请求里携带任何上游厂家的私有字段。曾经有人传了 `anthropic_beta` 想试验新特性，网关直接拒绝，宁可让他改代码，也不让协议表里长出一棵野草。

## 二、请求字段映射的硬骨头

### 2.1 消息与角色的字段映射

先把两套协议的字段摊平成一张对照表，是所有实现的第一步。这张表我们维护在 `docs/protocol-map.md`，改一行就要跑一次兼容测试集。

| 语义 | OpenAI Chat | Anthropic Messages | 备注 |
| --- | --- | --- | --- |
| 系统提示 | `messages[0].role=system` | 顶层 `system` | 多个 system 需拼接 |
| 用户文本 | `content: "..."` | `content: [{type:"text"}]` | 字符串要包成块 |
| 图片输入 | `content[].image_url.url` | `source.base64 + media_type` | base64 前缀要剥 |
| 工具定义 | `tools[].function` | `tools[]{name,input_schema}` | schema 直接搬 |
| 工具结果 | `role:"tool"` | `type:"tool_result"` | 需回填 `tool_use_id` |
| 最大输出 | `max_tokens` | `max_tokens`（必填） | 缺省补 1024 |

注意最后一行：我们把默认值从 512 调到 1024，并把「是否显式传入」写进日志字段 `max_tokens_source`，取值 `client` 或 `default`。

这条看似啰嗦的日志，后来帮我们区分了 3 次「模型变笨」的误报——实际都是客户端没传参数。

拼接前的原始请求长这样，三种写法在网关入口必须能同时被正确解析：

```text
# OpenAI
{"model":"gpt-4o","messages":[{"role":"system","content":"你是助手"},
 {"role":"user","content":"hi"}],"max_tokens":512}
# Anthropic
{"model":"claude-3-5-sonnet","system":"你是助手",
 "messages":[{"role":"user","content":"hi"}],"max_tokens":512}
```

### 2.2 system 消息的三个坑

第一个坑是多条 system。OpenAI 允许 messages 里出现多条 system，Anthropic 只有一个顶层字段，必须按顺序用两个换行拼接。

第二个坑是空 system。传空字符串和不传是两回事：前者会让 Anthropic 报 400，后者才是合法请求。我们的做法是 `strip()` 后为空就整段丢掉。

第三个坑是 system 里的工具说明。有些客户端把工具描述塞进 system 文本，又在 `tools` 里重复定义一遍，模型会同时看到两份互相矛盾的说明，工具调用率直接掉一半。

处理方式是只在 `tools` 里保留结构化定义，system 里的重复段剔除并记一条 warning。这条规则是我们从一次「模型突然不会调工具」的故障里总结出来的。

下面这段映射函数是线上跑了两周的版本，去掉业务耦合后可以直接用：

```python
def to_anthropic(body: dict) -> dict:
    msgs, system = [], []
    for m in body.get("messages", []):
        if m["role"] == "system":
            txt = (m.get("content") or "").strip()
            if txt:
                system.append(txt)
            continue
        msgs.append({"role": m["role"], "content": as_blocks(m)})
    out = {
        "model": body["model"],
        "messages": msgs,
        "max_tokens": body.get("max_tokens") or 1024,
    }
    if system:
        out["system"] = "\n\n".join(system)
    return out
```

`as_blocks` 负责把字符串内容包成 `[{"type": "text", "text": ...}]`，图片则转成 `source` 结构。这两个函数都必须无副作用，因为我们要在测试里反复调用它们做对比。

### 2.3 采样参数的换算表

`temperature`、`top_p`、`top_k` 三家都支持，但范围与默认值不一致。Anthropic 的 `temperature` 上限是 1.0，OpenAI 是 2.0。

如果客户端传了 1.5，直接透传会被 Anthropic 拒绝，静默截断又会让输出风格突变。

我们的选择是超过 1.0 就按比例压缩，并在响应头里回一个 `x-gateway-param-adjusted: temperature`，让调用方能看见这次「善意篡改」。

顺带一提，`top_p` 与 `temperature` 同时非默认值时，上游行为不可预测。网关在这种情况下只保留 `temperature`，另一个置空并记日志。

`stop` 序列是另一个容易翻车的地方。OpenAI 接受最多四个字符串，Anthropic 只接受一个；我们把多余的部分丢掉，并在响应头里告知调用方，免得他以为是模型不听话。

## 三、响应体与工具调用的对齐

### 3.1 结束原因的语义收敛

`finish_reason` 是协议翻译里最容易出错的地方，因为它直接影响客户端的控制流。

我们把所有上游取值归到四个枚举：`stop`、`length`、`tool_calls`、`content_filter`。任何无法识别的值都落到 `stop`，但同时打 `unknown_finish_reason` 计数，方便发现新版本引入的新取值。

`stop_reason: "max_tokens"` 必须映射成 `length`，这是我用一次事故换来的规则。反过来，Anthropic 的 `end_turn` 才是 `stop`，两者看着像，语义差得很远。

`content_filter` 这一档最麻烦：有的上游只给一个布尔标记，有的直接返回空内容。我们的约定是，只要内容为空且无工具调用，一律归为 `content_filter` 并回一条固定文案，免得前端渲染出一片空白。

响应体的骨架映射如下，注意 `content` 是块数组，不能当字符串处理：

```json
{"id":"chatcmpl-9f2","object":"chat.completion","model":"gpt-4o",
 "choices":[{"index":0,"finish_reason":"length",
   "message":{"role":"assistant","content":"这是被截断的回"}}],
 "usage":{"prompt_tokens":48,"completion_tokens":512,"total_tokens":560}}
```

### 3.2 工具调用的双向转换

工具调用是两套协议差距最大的部分。OpenAI 用平铺的 `tool_calls` 数组，参数是 JSON 字符串；Anthropic 用 `tool_use` 内容块，参数是对象。

| 环节 | OpenAI | Anthropic | 转换要点 |
| --- | --- | --- | --- |
| 模型发起调用 | `message.tool_calls[]` | `content[].type=tool_use` | id 需生成并保持稳定 |
| 参数格式 | `function.arguments` 字符串 | `input` 对象 | 双向 `json.loads/dumps` |
| 结果回传 | `role:"tool", tool_call_id` | `tool_result` 块 + `tool_use_id` | id 必须严格配对 |
| 并行调用 | 同一轮多个 `tool_calls` | 同一轮多个 `tool_use` | 顺序要保序 |

id 的稳定性是隐藏杀手。OpenAI 客户端会把 `tool_call_id` 原样回传，如果网关在每次转换时重新生成 id，回传就对不上，上游会直接报「找不到对应的 tool_use」。

我们的做法是外部 id 一律由网关生成，格式 `call_` 加 8 位哈希，并在 Redis 里保存 30 分钟的映射关系，过期即视为非法请求。

```python
def to_openai_tool_calls(blocks, req_id):
    calls = []
    for b in (x for x in blocks if x["type"] == "tool_use"):
        calls.append({
            "id": f"call_{hash8(req_id, b['id'])}",
            "type": "function",
            "function": {
                "name": b["name"],
                "arguments": json.dumps(b["input"], ensure_ascii=False),
            },
        })
    return calls
```

### 3.3 用量统计的口径对齐

两家的 `usage` 字段名不同，`prompt_tokens` 对 `input_tokens`。更要命的是缓存计费：Anthropic 把 `cache_read_input_tokens` 单独列出，OpenAI 把它藏在 `prompt_tokens_details` 里。

如果只统计总量，账单会对不上。我们在响应里同时回四个数：输入、输出、缓存命中、缓存写入，前端按这个口径做成本看板。

差异超过 3% 就触发对账告警。这条规则抓出过一次上游重复计费，追回了两万多块钱。

流式场景下的用量更难办：多数上游只在最后一个事件里给总账，中途断流就什么都没有。我们的兜底是按字符数粗估，并在字段上标记 `usage_estimated: true`，宁可标注不准，也不假装精确。

## 四、流式事件的三种格式差异

### 4.1 流式骨架其实一样

三家都用 SSE，都以 `data:` 开头，都以 `data: [DONE]` 或 `message_stop` 收尾。真正的差别在事件粒度。

OpenAI 每个 chunk 是一个完整 JSON，靠 `delta` 做增量；Anthropic 用 `event:` 行区分 `message_start`、`content_block_delta` 等 7 种类型，客户端必须自己维护状态机。

还有一个不起眼的差别：OpenAI 的每个 chunk 都带 `id` 与 `model`，Anthropic 只在首帧给一次。若原样转发，客户端中途改读 `model` 字段就会拿到空值，于是我们在每一帧都补齐这两个字段。

### 4.2 事件序列的逐帧对照

下面这张时序图是我们抓包整理出的实际顺序，注意 `ping` 在长思考时会出现多次，而它并不携带任何内容。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant G as 网关
    participant U as 上游
    C->>G: POST 流式请求
    G->>U: 转成 messages 协议
    U-->>G: message_start
    G-->>C: 只含 role 的 chunk
    U-->>G: content_block_delta
    G-->>C: delta chunk
    U-->>G: ping
    G-->>C: 不转发但续保
    U-->>G: message_stop
    G-->>C: finish_reason 与 DONE
```

我们在网关里维护了一个状态机：收到 `message_start` 先补发一个只含 role 的 chunk，因为不少 OpenAI 客户端会等 role 出现才开始渲染首屏。

收到 `ping` 不转发，但会重置内部空闲计时器，避免长思考被误判成超时。这个细节让 30 秒以上的推理请求失败率下降了一个数量级。

```python
def translate_event(ev: dict, state: dict) -> list[dict]:
    t = ev.get("type")
    if t == "message_start":
        state["role"] = ev["message"]["role"]
        return [chunk({"role": state["role"]})]
    if t == "content_block_delta":
        d = ev.get("delta", {})
        if d.get("type") == "text_delta":
            return [chunk({"content": d["text"]})]
    if t == "message_stop":
        return [chunk({}, finish="stop"), done_marker()]
    return []
```

### 4.3 代理层必须关掉缓冲

流式最典型的故障是「一次性吐出全部内容」。原因几乎总是 Nginx 的 `proxy_buffering`，它默认开启，会把小块攒成大块再发。

这段配置现在是我们所有网关的模板，缺一行就会退化成伪流式：

```nginx
location /v1/ {
    proxy_pass http://gateway_upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    chunked_transfer_encoding on;
    proxy_read_timeout 600s;
    proxy_send_timeout 600s;
}
```

另外 `X-Accel-Buffering: no` 也要在网关响应头里带上，因为有些云厂商的 SLB 会在 Nginx 之前再缓冲一次，这一层你改配置也关不掉。

我们排查过一起「首字节 12 秒」的问题，最后定位到是 SLB 的 `least_time` 策略把长连接排到了慢节点。

## 五、错误码统一与重试语义

### 5.1 统一错误信封设计

Anthropic 的错误体是 `{"type":"error","error":{"type":...}}`，OpenAI 是 `{"error":{"message":...,"type":...}}`，HTTP 状态码也不完全对应。

我们统一成 OpenAI 形态，因为客户端生态更大，并在 `error` 里额外加三个字段：`upstream_status`、`request_id`、`retryable`。

`request_id` 必须同时出现在响应头和响应体里。有过一次线上问题，客户端只打了头里的 id，我们却按体里的查，硬是多花了 20 分钟。

### 5.2 可重试与不可重试

错误归一最大的价值不是好看，而是让客户端知道该不该重试。这一列是我们和 SRE 一起定的：

| 上游状态 | 原始含义 | 归一后 | 可重试 |
| --- | --- | --- | --- |
| 429 | 配额超限 | `rate_limit_exceeded` | 是，退避 1s 起 |
| 529 | 上游过载 | `overloaded` | 是，退避 3s 起 |
| 400 | 参数非法 | `invalid_request_error` | 否 |
| 401 | 密钥无效 | `authentication_error` | 否 |
| 500 | 内部错误 | `api_error` | 是，最多 2 次 |

注意 529 是我们特意保留的：Anthropic 用它表示过载，和 429 的退避策略完全不同，混在一起会让雪崩更严重。

```yaml
error_map:
  "529": {code: overloaded, retryable: true, backoff_ms: 3000}
  "429": {code: rate_limit_exceeded, retryable: true, backoff_ms: 1000}
  "400": {code: invalid_request_error, retryable: false}
  "401": {code: authentication_error, retryable: false}
```

### 5.3 超时预算怎么分配

我们给一个请求的总预算 120 秒，切成三段：连接 5 秒、首字节 60 秒、流式传输 55 秒。

流式传输用「空闲超时」而不是总超时，否则长文生成会被硬切断。这个改动让长文失败率从 4.1% 降到 0.3%。

预算还要和上游的限流对齐。如果上游 429 的重试退避比我们的总预算还长，那就等于白等，不如直接降级到备用模型。

客户端断连的处理也要写清楚：用户关掉页面后，网关必须立刻取消上游请求，否则那笔 token 照样计费。我们靠监听 `request.is_disconnected()` 做取消，一个月省下的无效调用约占总量的 6%。

## 六、模型别名与灰度路由设计

### 6.1 别名分三层落地

客户端不该知道真实模型名，这是网关存在的一半理由。我们分三层：业务别名（`chat-default`）、能力别名（`reasoning-high`）、物理模型（`claude-3-5-sonnet-20241022`）。

```yaml
routes:
  chat-default:
    primary: claude-3-5-sonnet-20241022
    fallback: [gpt-4o-mini]
    weights: {claude-3-5-sonnet-20241022: 90, gpt-4o-mini: 10}
  reasoning-high:
    primary: claude-3-7-sonnet
    fallback: [chat-default]
```

别名一旦对外发布就不能删，只能标记 `deprecated` 并保留 90 天。我们有过一次直接改名的教训：三条业务线在凌晨同时 404，值班同学以为是上游挂了。

### 6.2 灰度权重与降级链

权重灰度要按请求 id 哈希，不能用随机数，否则同一个用户会在两种模型之间反复跳变，体验像精神分裂。

降级链最多两层，且最好同协议族。跨协议降级要重新做字段映射，延迟会多 40 毫秒左右，我们只在主模型完全不可用时才启用。

降级还要带熔断：连续 10 次 5xx 就把主模型摘掉 60 秒，否则每个请求都要先错一次再降级，用户感知特别差。

灰度期间必须按别名维度看指标，而不是按物理模型。否则两个模型同时承压时，你分不清是哪个别名出了问题，只能把整条链路回滚。

## 七、兼容性测试集的搭建方法

### 7.1 用例矩阵怎么切分

测试集不按接口切，按「语义特征」切：多轮、工具、图片、超长、空 system、并行工具，六个维度交叉出 24 个基础用例。

每个用例都录一份上游真实响应做回放，避免测试依赖网络和额度。CI 里跑 186 个用例，全量 47 秒。

矩阵里最值钱的是「越界用例」：超长上下文、空工具列表、并行八个工具、图片尺寸超限。它们在正常流量里几乎不出现，却贡献了我们 60% 以上的线上故障。

### 7.2 断言与录制回放

断言分三层：结构断言（字段存在）、语义断言（结束原因、工具 id 配对）、渲染断言（拼回的文本与预期一致）。

```bash
#!/usr/bin/env bash
set -euo pipefail
python -m pytest tests/compat -k "openai or anthropic" -q \
  --replay-dir tests/fixtures --maxfail=1
python scripts/check_alias.py --routes config/routes.yaml
```

回放模式由 `--replay-dir` 开关控制，CI 里必须开启，否则测试结果不可重复。

我们把「同一个用例跑两遍结果必须一致」也写成了断言，这条抓出过两次非确定性 bug，都是因为映射函数里用了全局缓存。

测试集还要定期从线上抓取真实请求补充，每月大概新增 8 到 12 个用例。靠人想象出来的边界，永远比不上用户真正发过来的怪请求。

抓取时要脱敏，只保留字段结构与长度分布，不保留任何正文。这一步不做，测试集就会变成第二个日志库，谁也不敢往里加东西。

## 八、六个高频坑与上线检查

### 8.1 六个高频坑清单

| 序号 | 坑 | 现象 | 处理 |
| --- | --- | --- | --- |
| 1 | 默认 `max_tokens` 过小 | 回答半句被截断 | 补 1024 并记来源 |
| 2 | 结束原因一律映射成 stop | 截断无告警 | 单独区分 length |
| 3 | 工具 id 每次重生成 | 结果回传对不上 | Redis 保 30 分钟映射 |
| 4 | Nginx 缓冲未关 | 伪流式，一次吐完 | `proxy_buffering off` |
| 5 | system 多条直接透传 | 上游直接 400 | 拼接成单字段 |
| 6 | 别名直接改名 | 凌晨批量 404 | 只标 deprecated 不删 |

### 8.2 上线前检查清单

| 检查项 | 通过标准 | 责任人 |
| --- | --- | --- |
| 字段映射 | 24 个基础用例全绿 | 网关 Owner |
| 流式首字节 | P95 小于 800ms | 后端 |
| 错误归一 | 5 类错误码全覆盖 | 后端 |
| 别名路由 | 降级演练成功一次 | SRE |
| 用量对账 | 日差异小于 3% | 接口人 |
| 回滚方案 | 一键切回旧网关 | SRE |

上线那天的顺序也很重要：先开 5% 流量观察 30 分钟，再放到 50%，最后全量。跳过灰度直接全量，我们试过一次，代价是 40 分钟的对外故障。

回滚按钮必须在发布前就演练过一遍，而且要真的点下去。图纸上的回滚方案，在凌晨三点通常是不可用的。

协议适配看起来是枯燥的字段搬运，但每一个字段背后都对应着一条客户端的控制流。把这些差异显式写进表格、写进测试、写进日志，比写一整套「智能适配框架」靠谱得多。

真正稳定的网关，从来不是兼容得最多，而是把每一次妥协都记录得最清楚。
