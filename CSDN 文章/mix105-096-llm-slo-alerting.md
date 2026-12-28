# 大模型推理 SLO 告警体系实战：基于 TTFT、TPOT 与错误预算

> 凌晨两点，值班群接连弹出十几条“推理延迟超阈值”告警，可真正卡死的长上下文对话却淹没在全局 P99 噪声里。
> 大模型推理没法照搬传统 Web 的响应时间告警，必须把排队等待、首字延迟、逐字吞吐和错误预算绑成一套可决策的 SLO 体系。
> 这篇文章复盘我在日均 310 万请求的推理集群里，用三个月把误报率压到 4% 以下的完整改造过程。

## 一、传统延迟告警为何在推理集群失灵

我们团队负责一套同时托管 8B 与 72B 模型的在线推理平台，日均请求约 310 万次，涵盖智能客服、知识库问答、代码助手和离线摘要四类流量。过去我们直接沿用 Web 服务的 P99 响应时间告警，结果每次流量波动都带来一场告警风暴。

### 1.1 一次凌晨误报风暴复盘

今年早春的一个交易高峰日，从 09:40 到 11:40 的两个小时里，告警群连续触发了 47 次 P99 延迟告警，值班同学在十几个面板间来回切换，几乎无法定位根因。事后拉取网关日志与引擎轨迹复盘，仅有 2 次属于真实可用性事故，其余 45 次全部由少量长上下文请求拉高全局分位引发。

当时 72B 实例在连续批处理模式下配置了 `max_num_seqs=64`，当一条 32K 提示词进入预填充阶段时，单步占用 GPU 算力约 2.4 秒。与它同批调度的二十多条短对话端到端耗时从 1.8 秒升到 5.6 秒，但短对话的首字延迟仍在 800 毫秒以内，前端甚至没有出现明显卡顿。

相反的情况同样危险。某次显存碎片堆积导致 1% 的长对话首字延迟飙升到 15 秒，引发客户端超时重试，重试请求又占满并发槽位，形成雪崩式排队。当时 P95 延迟依然平稳，传统静态阈值直到系统大面积超时才姗姗来迟。

### 1.2 均值陷阱与排队放大效应

传统监控习惯看平均值和单点分位数，但在大模型推理里，这两者都会严重失真。一次 3 秒的流式生成包含一个首字等待和几十上百个解码步，平均值会把排队尖峰完全抹平。

更隐蔽的是请求权重偏差。一个用户等待 12 秒生成 2000 个 Token，其体感恶化远大于 100 个 300 毫秒完成的短请求；而在按请求数统计的均值里，长输出请求只占 2%，几乎不影响大盘指标。

| 指标 | 真实反映的问题 | 传统告警表现 | 推理场景局限 | 建议定位 |
| --- | --- | --- | --- | --- |
| 端到端 P99 | 全链路尾延迟 | 频繁误报与漏报 | 混杂排队、预填充与解码时长 | 仅作大盘辅助观察 |
| 平均耗时 | 整体吞吐走势 | 长期稳定无感 | 掩盖长尾与重试风暴 | 用于容量趋势分析 |
| 首字延迟 TTFT | 排队与预填充压力 | 未单独拆分 | 受输入长度和批调度强耦合 | 作为核心 SLI 分层监控 |
| 逐字延迟 TPOT | 解码阶段稳定性 | 几乎不采集 | 短输出样本噪声大 | 按输出长度加权建模 |
| 队列等待时间 | 并发槽位是否打满 | 通常缺失 | 需网关与引擎时间戳对账 | 触发扩容或分级摘流 |
| 预填充耗时 | 长提示词算力争抢 | 通常缺失 | 需与 chunked prefill 对齐 | 指导长上下文隔离策略 |

把这张表贴进团队复盘材料后，大家很快达成共识：告警必须从端到端总时长退回底层阶段，先看清首字和逐字，再谈整体服务质量。

## 二、拆解首字延迟与逐字吞吐核心指标

要建立可信的 SLO，第一步是把延迟拆成可行动的分段指标。对大模型流式接口而言，用户感知的核心只有两段：什么时候看到第一个字，以及之后吐字是否顺滑。

### 2.1 首字延迟到底包含哪些段

首字延迟 TTFT 指从用户发出请求到收到第一个非空 Token 的时间，真实链路拆开共有五段。它们分别是网关鉴权与限流、分词编码、调度排队、预填充计算，以及首个 Token 采样与反序列化输出。

在我们的 L20 推理集群上，8B 模型处理 1K 输入的分词约 12 毫秒，预填充约 110 毫秒；同一模型处理 16K 输入时预填充涨到 1.15 秒，72B 模型还要再放大约 3.5 倍。若输入没有做长度分桶，长文本只要占 3%，全局 TTFT 分位数就会整体漂移。

拆段最大的收益是决定止损动作。如果 `queue_wait_ms` 占 TTFT 的 70% 以上，说明并发槽位打满，扩容或摘流批处理任务即可见效；如果 `prefill_ms` 占大头，则要检查是否混入了超长上下文或 CPU 抢占。

### 2.2 逐字延迟必须按吐字加权

逐字延迟 TPOT 的标准定义是首字之后到末字之间，平均每个输出 Token 的间隔。它通常配合 ITL 使用，ITL 反映相邻两个 Token 的抖动尖峰，TPOT 反映整段流式输出的平均顺滑度。

短输出场景需要格外小心。只吐 1 个 Token 的请求不存在 TPOT，只吐 2 个 Token 的请求则完全由一次调度抖动决定，直接计入分母会污染分位数。我的做法是对输出不足 2 个 Token 的请求只评 TTFT，同时把长输出按 Token 数量分层统计。

此外，随着 KV Cache 越长，解码阶段的注意力计算代价越高，同一批请求里 2K 输出与 50 输出混跑时，后者 TPOT 往往更稳。把两者简单取平均会掩盖长文用户的实际卡顿。

因此我们在做错误预算汇总时坚持双轨观察：请求数口径用于计账和门禁，Token 吐字量口径用于排序排障。若某天请求成功率达到 99.6%，但长输出流贡献了 64% 的违约 Token，团队依然必须排查解码侧问题，不能因为收支账面好看就宣告过关。

下面这段判定逻辑把我们线上使用的轻量 SLO 分类器还原了出来，所有网关和离线回放共用同一套阈值表。

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class SloPolicy:
    ttft_ms: float
    tpot_ms: float
    min_tokens: int = 2

POLICIES = {
    "chat":  SloPolicy(800, 45),
    "rag":   SloPolicy(1500, 60),
    "agent": SloPolicy(600, 35),
    "batch": SloPolicy(8000, 120),
}

def judge_slo(tier: str, ttft_ms: float, tpot_ms: float, out_tok: int) -> str:
    p = POLICIES[tier]
    ttft_bad = ttft_ms > p.ttft_ms
    tpot_bad = out_tok >= p.min_tokens and tpot_ms > p.tpot_ms
    if ttft_bad and tpot_bad:
        return "burn:ttft+tpot"
    if ttft_bad:
        return "burn:ttft"
    if tpot_bad:
        return "burn:tpot"
    return "good"
```

## 三、按业务场景划分分级服务水平目标

同一套模型服务混跑四类业务时，用统一阈值只会两头不讨好：拿批处理标准考核在线对话会漏掉卡顿，拿对话标准约束长摘要则会淹没在合理排队里。

### 3.1 四类典型业务的延迟预算

我们把流量明确拆成四个档位，每个档位独立签署 SLO 合同，互不稀释。在线对话要求 TTFT 95 分位不超过 800 毫秒、TPOT 95 分位不超过 45 毫秒，月度可用目标定为 99.5%。

知识库问答通常携带 4K 到 8K 的检索上下文，预填充天然更重，因此 TTFT 阈值放宽到 1.5 秒，TPOT 放宽到 60 毫秒。代码补全与 Agent 工具调用对首字极敏感，阈值收紧到 600 毫秒和 35 毫秒，同时对 ITL 尖峰设置单独告警。

离线长文档摘要允许异步排队，我们把 TTFT 上限放到 8 秒、TPOT 上限放到 120 毫秒，月度目标定为 99.0%。四类档位分开统计后，错误预算的消耗速度终于能真实反映各自的用户体验。

月度 99.5% 意味着 0.5% 的失败预算，折算成时间约为每月 216 分钟，折算成请求则是每百万次允许 5000 次违约。一次请求只要 TTFT 或 TPOT 任意一项越界，即记入一次预算消耗，同时记录具体越界类型便于归因。

### 3.2 流式断流与截断错误口径

流式接口最容易出现口径扯皮的地方在于“哪些失败算服务端违约”。我们最终参考了四个明确边界，并全部写进网关埋点规范里，避免事后各说各话。

用户主动点击停止或关闭页面产生的 499 断连，不计入服务端违约，直接从 SLI 分母剔除。但如果是服务端 5 秒内无首包超时、SSE 中途异常断开或 `finish_reason` 缺失，则必须记作一次严重违约。

触发上下文超长截断、输出达到 `max_tokens` 上限以及安全护栏拒答，属于业务策略分支，单独记质量指标而不计入延迟 SLO。限流返回的 429 计入准入 SLO，用来指导配额与扩容，避免与模型推理质量混为一谈。

| 业务档位 | TTFT 95 分位 | TPOT 95 分位 | 月度 SLO | 月错误预算占比 | 典型输入规模 |
| --- | --- | --- | --- | --- | --- |
| 在线对话 Chat | ≤ 800 ms | ≤ 45 ms | 99.5% | 0.5% | 500～2K |
| 知识库问答 RAG | ≤ 1500 ms | ≤ 60 ms | 99.5% | 0.5% | 4K～8K |
| 代码与 Agent | ≤ 600 ms | ≤ 35 ms | 99.8% | 0.2% | 1K～6K |
| 离线摘要 Batch | ≤ 8000 ms | ≤ 120 ms | 99.0% | 1.0% | 16K～32K |

确认口径之后，下一步是在不拖慢推理热路径的前提下，把这些字段稳定地采集出来。我们用 Prometheus 记录各档位滚动成功率，作为燃烧率计算的底座。

```yaml
groups:
  - name: llm_slo_recording
    interval: 30s
    rules:
      - record: sli:llm_ttft_good:ratio_1h
        expr: sum(rate(llm_ttft_good_total{phase="live"}[1h])) / clamp_min(sum(rate(llm_req_total{phase="live"}[1h])), 1e-9)
      - record: sli:llm_ttft_good:ratio_5m
        expr: sum(rate(llm_ttft_good_total{phase="live"}[5m])) / clamp_min(sum(rate(llm_req_total{phase="live"}[5m])), 1e-9)
      - record: burn:chat_ttft:1h
        expr: (1 - sli:llm_ttft_good:ratio_1h{tier="chat"}) / 0.005
      - record: burn:chat_ttft:5m
        expr: (1 - sli:llm_ttft_good:ratio_5m{tier="chat"}) / 0.005
```

## 四、构建网关到引擎的统一观测链路

大模型推理的指标分散在网关、调度器和推理引擎三处。只看 vLLM 自带指标会丢掉鉴权与网关排队耗时，只看网关代理耗时又分不清预填充和逐字抖动。

### 4.1 指标分段与标签基数控制

我们把观测链路固定为两级：高基数明细进 ClickHouse，低基数聚合进 Prometheus。网关在收到请求时生成或透传 `request_id`，并把入站时间戳写入请求头，引擎完成首包与末包后回传事件。

Prometheus 指标里严禁放 `request_id`、用户标识或提示词哈希。曾经有同事在指标标签里加了租户会话标识，单指标时间序列从 8000 条暴涨到 14 万条，半小时内直接把抓取节点内存打满。

最终保留的标签只有五个低基数维度：业务档位、模型族、输入长度桶、状态分类和部署版本。输入长度按 `≤1K`、`1K-4K`、`4K-16K`、`16K+` 四桶切分，既看得清归因又不会失控。

整体数据流如下所示，从网关首包时间到多窗口燃烧率再到发布门禁，全部基于同一套 `request_id` 关联。

```mermaid
flowchart LR
    A["客户端流式请求"] --> B["Nginx/Lua 网关"]
    B --> C["准入队列与优先级调度"]
    C --> D["Prefill 阶段"]
    D --> E["首包输出 TTFT"]
    E --> F["Decode 逐字流 TPOT"]
    B -. "请求元数据与入站时间" .-> G["OTel Collector"]
    E -. "首包时间戳" .-> G
    F -. "结束原因与取消标记" .-> G
    G --> H["Prometheus 低基数指标"]
    G --> I["ClickHouse 明细归因"]
    H --> J["多窗口燃烧率计算"]
    J --> K["Alertmanager 分流与抑制"]
    K --> L["值班面板与发布门禁"]
    I --> L
```

### 4.2 避免引擎层锁竞争的埋点

第二个深刻教训是不要在推理引擎的逐 Token 热路径上做同步打点。早期我们在 Python 生成循环里每个 Token 写一次日志文件并打点，压测发现 TPOT 从 42 毫秒退化到 68 毫秒，额外多出 62% 的尾延迟。

后来我们改为“网关流式观测为主、引擎异步聚合为辅”。网关侧记录请求入站时间和 TTFB，引擎侧只在每 50 毫秒或每 16 个 Token 批量刷新一次异步队列，链路追踪数据以 2% 采样写入 ClickHouse。

下面这段 OpenResty 网关脚本只做轻量透传和状态归类，确保不阻塞上游 SSE 流。

```lua
-- nginx: access_by_lua_block 记录入站时间并补全请求标识
local req_id = ngx.var.http_x_request_id
if not req_id or req_id == "" then
    req_id = ngx.var.request_id
end
ngx.ctx.gw_in_ms = math.floor(ngx.now() * 1000)
ngx.req.set_header("X-Request-Id", req_id)
ngx.req.set_header("X-GW-In-Ms", tostring(ngx.ctx.gw_in_ms))

-- 无需在 body_filter 中逐 Token 写日志；
-- 仅在 log_by_lua_block 汇总首包时间、token 数与取消原因
local function emit_slo_tag()
    local is_cancel = ngx.status == 499
    ngx.log(ngx.WARN, "slo_tag req=", req_id,
        " gw_in=", ngx.ctx.gw_in_ms,
        " status=", ngx.status,
        " client_cancel=", tostring(is_cancel))
end
```

## 五、用多窗口燃烧率替代单点静态阈值

过去我们设置“5 分钟错误率超过 1% 就告警”，结果一方面对短暂预填充尖峰极度敏感，另一方面遇到缓慢恶化时又要等半小时才发现。引入画面一致的错误预算燃烧率后，这两个问题同时得到解决。

### 5.1 燃烧率公式与多窗口组合

燃烧率等于当前错误率除以允许错误率。以在线对话 99.5% 目标为例，允许错误率是 0.5%，若 1 小时内错误率达到 7.2%，燃烧率就是 14.4 倍，按此速度 1 小时就烧掉月度预算的 2%。

我们采用长短窗双条件触发：只有长窗证明问题持续存在、短窗证明问题当下仍在发生时，才升级到电话或页面告警。长窗防抖动，短窗防告警恢复延迟，两者缺一不可。

具体分成三档：14.4 倍配 1 小时与 5 分钟窗口触发 P0/P1 即时告警；6 倍配 6 小时与 30 分钟窗口触发 P1/P2 告警；1 倍配 3 天与 6 小时窗口生成工单提示。每档同时监控 TTFT 与 TPOT 两条曲线，分别对应排队瓶颈和解码劣化。

| 燃烧倍率 | 长窗 | 短窗 | 预算消耗速度 | 告警级别 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 14.4x | 1h | 5m | 2% / 1h | 电话 + 群 P0 | 大面积超时或重试风暴 |
| 6.0x | 6h | 30m | 5% / 6h | 群 P1 告警 | 模型劣化或持续排队 |
| 1.0x | 3d | 6h | 10% / 3d | 工单复盘 | 缓慢漂移或长文本增长 |
| 预热抑制 | 15m | — | 不计入预算 | 静默 | 权重加载与图捕获阶段 |
| 缺数兜底 | 15m | — | 停止评估 | 群 P1 告警 | 指标抓取中断防盲区 |

### 5.2 预热窗口与闹钟自动复位

每次模型发版时，72B 权重从对象存储加载约需 6 分钟，CUDA Graph 捕获还要再花 2 分钟。如果这段时间的启动探测和少量灰度请求照常计入 SLI，每次发布都会凭空烧掉 8% 左右的月度预算并误触发电话。

我们在引擎侧暴露 `llm_deploy_warmup` 指标，预热期间请求全部打标 `phase="warmup"` 并被记录规则排除。只有连续 10 个预热探测请求的 TTFT 与 TPOT 均落入目标值后，才自动切回 `phase="live"` 开始计账。

缺数兜底同样关键。抓取组件挂掉时，错误率表达式会因为分母为零变成无数据，观感上反而像是“零错误”。我强制配置 15 分钟无样本触发 `absent_over_time` 告警，杜绝监控盲区。

另外提醒一点，多窗口阈值必须随 SLO 目标同步缩放，不要写死绝对错误率。一旦某个新模型档位从 99.5% 提升到 99.8%，允许错误率缩小四倍，原本的 14.4 倍燃烧率会自动从 7.2% 降到 2.88%，若规则仍写死百分比就会迟钝四倍。

值班随手敲一句命令即可看到当前服务在各时间窗的燃烧状态与主要违约维度，如下是真实的终端输出样式。

```text
$ slo-cli check --service chat-72b --model deepseek-r1-distill-72b

SLO target=99.5%  window=30d  budget_left=18.4%  status=WARN

[TTFT burn rate]  1h=9.8x  5m=11.4x   6h=2.1x   30m=1.6x
[TPOT burn rate]  1h=1.3x  5m=0.8x    6h=0.9x   30m=0.7x

Top violating dimension (last 60m):
  input_len_bucket="16k+"   share=71.2%   p95_queue_wait=6420ms
  tier="batch"              share=18.5%   p95_prefill=2150ms
  tp=8 replica-03           share=10.3%   p95_tpot=92ms

Verdict: FREEZE_NON_EMERGENCY_ROLLOUT
Action:  drain batch tier -> verify chat TTFT 5m burn < 2.0x
```

## 六、错误预算驱动的分级告警与降噪

有了燃烧率只是开始，如果每次抖动仍推送十几条重复通知，值班同学很快就会对告警脱敏。我们围绕根因分流和强抑制规则重组了整个通知链路。

### 6.1 告警分流与抑制规则设计

首先把 TTFT 燃烧和 TPOT 燃烧拆成独立告警源。TTFT 燃烧多半意味着准入队列积压、长提示词混批或实例冷却缩容；TPOT 燃烧则更像解码显存饱和、KV Cache 碎片化或节点降频。

其次配置三层抑制：同一实例集群的 P0 故障自动抑制所有 P2/P3 慢速燃烧工单；扩容调度的短暂排队在 5 分钟内且未超过硬超时阈值时只记事件不电话打扰；已有活跃主事故期间，同服务同档位的衍生告警只聚合进主消息。

归因查询则落在 ClickHouse 明细表上，每次告警附带一段按输入桶统计的 Top 违约分布，避免值班同学先花十分钟做分面筛选。

```sql
SELECT
    input_len_bucket,
    count() AS total_req,
    round(countIf(ttft_violated = 1) / count() * 100, 2) AS ttft_bad_pct,
    round(quantile(0.95)(queue_wait_ms), 0) AS p95_queue_ms,
    round(quantile(0.95)(prefill_ms), 0) AS p95_prefill_ms,
    round(quantile(0.95)(tpot_ms), 1) AS p95_tpot_ms
FROM llm_request_spans
WHERE service = 'chat-72b'
  AND event_time >= now() - INTERVAL 60 MINUTE
  AND client_cancel = 0
GROUP BY input_len_bucket
HAVING total_req >= 50
ORDER BY ttft_bad_pct DESC
LIMIT 8;
```

### 6.2 撕裂面板与值班动作收敛

最耗时的是所谓“撕裂面板”：十二张延迟折线图加四张错误率柱状图铺满整屏，新值班同学看完也未必知道该先关哪个开关。后来我们把面板收敛成一屏五块的决策视图。

顶部只看剩余错误预算和两条燃烧率趋势，中间只展示 Top 3 违约维度及其占比，底部固定三条可执行按钮命令：摘流批处理档位、降级至 8B 模型、回滚最近一次提示词版本。

每条告警通知也必须自带首步排查命令和维度的 JSON 载荷，让值班人在手机或桌面通知里一眼判断优先级，而不是只看到一句笼统的“延迟偏高”。

```json
{
  "receiver": "llm-slo-pager",
  "status": "firing",
  "alerts": [
    {
      "labels": {
        "alertname": "LLMTTFTBudgetFastBurn",
        "service": "chat-72b",
        "tier": "chat",
        "severity": "page"
      },
      "annotations": {
        "summary": "chat-72b TTFT 快速燃烧（1h=9.8x, 5m=11.4x）",
        "budget_left": "18.4%",
        "top_dimension": "input_len_bucket=16k+ (71.2%)",
        "runbook_cmd": "slo-cli diagnose --svc chat-72b --metric ttft --window 60m"
      },
      "startsAt": "2026-12-18T02:14:10Z",
      "fingerprint": "a6c91f3e82b4"
    }
  ]
}
```

## 七、把预算消耗接入发布门禁与降级

如果错误预算只在事后用来写周报，体系价值会大打折扣。我们把它直接接到 CI 发布门禁和线上自动降级，让预算真正约束每一次变更。

### 7.1 预算冻结与灰度放行门禁

规则很直接：剩余预算高于 50% 时允许正常金丝雀发布，最多放 25% 流量；剩余在 10% 到 50% 之间只允许影子流量观测，灰度上限压到 10%；低于 10% 或 1 小时燃烧率超过 14.4 倍时，冻结全部非紧急变更。

代码变更好理解，真正容易漏掉的是提示词、系统模板和推理参数调整。我们曾给客服机器人加了一段 2000 Token 的系统指令，代码没动一行，但预填充计算量翻倍，三天就烧掉 23% 的 TTFT 预算，从那以后提示词变更也全部走同一套门禁。

下面这段发布放行函数被直接嵌入部署流水线，所有大模型镜像、提示词包和采样配置共用同一份判定标准。

```python
from dataclasses import dataclass

@dataclass
class GateDecision:
    action: str
    max_canary_pct: int
    reason: str

def decide_rollout(
    budget_left: float,
    burn_1h: float,
    burn_6h: float,
    active_incident: bool,
) -> GateDecision:
    if active_incident or burn_1h >= 14.4:
        return GateDecision("FREEZE", 0, "fast_burn_or_incident")
    if budget_left < 0.10 or burn_6h >= 6.0:
        return GateDecision("FREEZE", 0, "low_budget_or_medium_burn")
    if budget_left < 0.50:
        return GateDecision("SHADOW_ONLY", 10, "budget_below_50pct")
    return GateDecision("CANARY", 25, "budget_healthy")
```

### 7.2 自动降级与容量弹性策略

门禁之外还要准备好降级杠杆。当快窗燃烧率触发时，调度系统会自动把离线摘要类长请求迁到独立批处理队列，并收紧在线档位的并发上限，优先保住实时对话的 TTFT。

参数取舍同样要服务于 SLO。在 L20 节点上把 `max_num_batched_tokens` 从 4096 调到 8192 后，吞吐提升约 18%，但混合流量下 ITL 的 99 分位从 68 毫秒恶化到 110 毫秒；最终我们保留 2048 至 4096 并配合 chunked prefill，把 32K 任务全部隔到专用池。

若预算持续承压且上游允许一定质量折损，网关可按租户档位把部分请求切到 8B 蒸馏模型。我要求每次降级都带自动恢复开关，修复后仍需人工确认模型质量回归，避免长期静默降级。

每次调整监控规则或推理参数前，CI 都会跑一遍静态检查和影子回放脚本，防止新配置把告警口径改偏。

```bash
#!/usr/bin/env bash
set -euo pipefail

RULES_DIR="deploy/monitoring/llm-slo"
SERVICE="${1:-chat-72b}"

# 1. 静态校验记录与告警规则语法
promtool check rules "${RULES_DIR}/recording.yaml" "${RULES_DIR}/alerts.yaml"

# 2. 用影子流量回放 60 分钟样本，核对门禁与燃烧率
slo-cli replay --fixture "./traces/${SERVICE}-60m.jsonl" \
  --policy "${RULES_DIR}/policies.yaml" \
  --assert-ratio-within 0.02

# 3. 确认低基数标签与缺数兜底告警已生效
slo-cli audit-cardinality --service "${SERVICE}" --max-series 5000
slo-cli dry-run-alert --service "${SERVICE}" --inject "missing_data_15m"
```

## 八、六个高频坑与上线前检查清单

这套体系从零搭到稳态大约花了两个季度，真正耗费周折的不是写规则，而是踩中那些隐蔽的口径与工程坑。我把团队踩得最痛的六个坑整理成表，逐条列出根因和修复动作。

### 8.1 六个高频坑对照复盘

下面六个问题几乎每次同行交流都会被问到。它们要么直接导致误报风暴，要么把真实故障藏进指标盲区，上线前值得逐条核对。

| 高频坑 | 典型现象 | 真实根因 | 修复动作 |
| --- | --- | --- | --- |
| 用均值或中位数当 SLI | 用户投诉很久大盘却正常 | 长尾超时被均值稀释 | 改用请求级判定加燃烧率 |
| 忽略输出长度对 TPOT 权重 | 长文答者极慢但整体漂亮 | 短回复占 85% 拉低均值 | 按输出长度分层统计 |
| 用户主动停止计入断流错误 | 错误预算莫名快速烧穿 | 客户端 499 被当成服务端失败 | 网关区分取消与异常断开 |
| 指标标签混入请求级字段 | Prometheus 内存暴涨告警中断 | 高基数引发时间序列爆炸 | 仅留低基数标签，明细落库 |
| 预热与发版未做抑制 | 每次发版都触发电话告警 | 权重加载耗时计入了 SLI | 预热门控打标并排除统计 |
| 引擎逐字同步打点写日志 | 峰值 TPOT 整体退化三成 | 生成热路径同步 I/O 锁竞争 | 网关采首包加引擎异步刷盘 |

### 8.2 上线前检查清单

每次新模型接入或新增业务档位前，我们都会按下面这张清单逐项验收。没有通过全部检查项之前，不允许把新服务纳入正式值班告警。

| 检查域 | 检查项 | 通过标准 | 核验方式 |
| --- | --- | --- | --- |
| 指标口径 | TTFT/TPOT 分段且扣除客户端取消 | 与网关样本误差低于 3% | 影子流量回放对账 |
| 分级目标 | 四档业务 SLO 与预算已有基线 | 每档至少采集 48 小时 | 发布评审签署确认 |
| 基数控制 | 所有 Prometheus 标签值域受控 | 单指标序列数低于 5000 | `slo-cli audit-cardinality` |
| 多窗口告警 | 长短窗双条件加 15m 缺数兜底 | 注故障 5 分钟内触发并复位 | 混沌演练与规则单测 |
| 告警降噪 | 根因抑制与聚合规则生效 | 单次集群故障只出一条主告警 | 告警风暴历史回放 |
| 发布门禁 | 低预算自动冻结全部推理变更 | 提示词与镜像共用同一门禁 | 流水线单测加演练 |
| 降级预案 | 离线批处理支持一键摘流 | 摘流后在线 TPOT 回到目标区 | 季度容量应急演练 |

这套改造落地半年后，平均每月误报告警从 180 余条降到不足 8 条，两次真实长文本抢占故障都在 4 分钟内被快速定位并完成摘流。先花时间把口径和真实用户感知对齐，再决定阈值与告警级别，永远比一味调高告警门槛更有效。
