# LangChain 精确 Token 统计实战：流式计数、缓存命中与预算告警

> 上个月线上值班，财务团队发来一张账单核对表：平台侧统计的总消耗比模型厂商账单少了 38%，其中流式对话接口偏差接近一半，开启提示词缓存后误差更是被拉大到两倍以上。
>
> 预算告警明明配置了 80% 预警线，却直到超额停机才触发第一条通知。复盘下来，问题不在扣费单本身，而在 LangChain 调用链里 Token 统计口径、流式事件合并和缓存字段读取三处全部存在盲区。本文记录我从零重做一套精确统计与预算熔断链路的完整过程。

在长会话、多租户和流式聊天场景下，Token 统计绝不是调用一次 `get_num_tokens` 就能搞定的小功能。它横跨请求入参构造、模型流式事件解析、提示词缓存计费、账单落库核对以及高并发下的额度预扣，每一个环节漏掉一步，账单就会失真。

这篇笔记不讲抽象概念，只分享我们在生产环境踩过的真实坑、落地的数据结构、可执行的代码片段以及压测后的参数取舍。

## 一、告警失真背后的统计断层

### 1.1 账单翻倍的线上故障

故障发生在周三晚间高峰期，一个内部知识库客服租户连续发起长上下文流式对话。单次请求携带了 2.4 万 Token 的系统提示词和历史摘要，单日请求量大约 1.8 万次。

到了次日对账，该租户的后台消耗只有厂商账单的六成左右。我们最初怀疑是某些异常请求绕过了回调，翻查网关日志后却发现请求量完全一致，真正的原因是统计逻辑拿错了数字字段。

更糟糕的是，由于统计值偏低，预算告警始终停留在 64% 的“安全区间”，直到网关账户余额归零被供应商限流，业务方才知道额度早已击穿。

### 1.2 三类统计口径的漂移

排查之后，我把所有偏差归为三类口径漂移。第一类是只统计了最终 `AIMessage` 的 `token_usage`，却忽略了流式模式下 LangChain 在不同版本里对 `AIMessageChunk` 的合并行为。

第二类是把提示词前置输入和工具调用返回算成了固定常量，没有纳入每次追加的 `ToolMessage` 与检索片段。长对话里工具结果往往比用户问题大十倍，漏算后误差极为夸张。

第三类则是缓存字段未参与成本折算。不同模型厂商对命中缓存的输入 Token 给出不同倍率折扣，若继续按原价或按零价计算，核算结果必然南辕北辙。

下表对比了我们调研并实测过的三种统计方案，最终选择以回调事件为主、本地分词兜底为辅的混合架构。

| 统计方案 | 数据来源 | 准确度 | 流式支持 | 缓存拆分能力 | 额外延迟 |
| --- | --- | --- | --- | --- | --- |
| 响应对象事后读取 | `AIMessage.response_metadata` | 中 | 合并易漏 | 仅限新版字段 | 无 |
| 本地分词器估算 | `tiktoken` / 厂商 Tokenizer | 中低 | 全支持 | 无法识别 | 中等 |
| 平台账单异步拉取 | 厂商 Usage API | 高 | 全支持 | 完整 | T+1 滞后 |
| 自定义回调实时聚合 | `BaseCallbackHandler` + `usage_metadata` | 高 | 全支持 | 完整 | 极低 |
| 网关代理层拦截 | LLM Gateway 计费中间件 | 高 | 全支持 | 完整 | 网络多一跳 |

综合延迟、实时性和可观测性，我们在应用侧引入自定义回调处理器，流式分片期间用轻量本地估算实时扣减，收到结束事件后再用厂商返回的精确用量做一次校准。

## 二、回调钩子捕获流式用量

### 2.1 同步与流式的数据差异

同步调用 `invoke` 时，模型返回体的 `response_metadata` 通常已经带有完整用量。但切到 `stream` 之后，前十几个分片中的 `usage_metadata` 往往是 `None`，真正的汇总数据有时出现在倒数第二个分片，有时只在 `on_llm_end` 事件里以聚合对象的形式出现。

LangChain 较新版本会把分片累加到最终的 `AIMessageChunk` 上，可一旦业务代码在 `for chunk in llm.stream(...)` 中提前 `break` 或发生客户端断连，最后几个分片根本不会到达应用层。

因此不能在业务循环内部随手累加 `chunk.usage_metadata`，而应把统计职责收敛到 LangChain 的 `CallbackHandler` 生命周期里。即使调用被取消，`on_llm_error` 也能拿到已经消耗的中间状态。

下面这张流程图概括了我们在生产环境落地的双阶段统计与对账闭环，后续每个章节都会展开其中一段关键链路。

```mermaid
flowchart TD
    A["请求进入网关"] --> B["估算 Prompt Token"]
    B --> C["Redis Lua 原子预扣冻结"]
    C --> D["LangChain 流式调用"]
    D --> E["分片增量本地估算"]
    D --> F["on_llm_end 返回 usage_metadata"]
    F --> G["区分普通与缓存读写及输出"]
    G --> H["写入 Kafka 明细落库"]
    E --> I["中途断连按已生成结算"]
    H --> J["ClickHouse 日对账与告警"]
    I --> J
    J --> K{"偏差是否超 1.5%"}
    K -- 是 --> L["触发排障与人工核验"]
    K -- 否 --> M["结算冻结并归档"]
```

### 2.2 自定义回调拦截用量

我们封装了一个无状态路由层、有状态聚合层的回调类。它按 `run_id` 维护本次调用的累计输入输出字数，并在结束或出错时统一投递到消息队列，避免慢速数据库写入阻塞主链路。

下面这段代码兼容 `usage_metadata` 与旧的 `token_usage` 两种结构，同时提取缓存命中字段。

```python
from langchain_core.callbacks import BaseCallbackHandler

class TokenLedgerCallback(BaseCallbackHandler):
    def __init__(self, sink, tenant: str, model: str):
        self.sink, self.tenant, self.model = sink, tenant, model

    def on_llm_end(self, resp, *, run_id, **kw):
        msg = resp.generations[0][0].message
        u = msg.response_metadata.get("token_usage") or {}
        um = getattr(msg, "usage_metadata", None)
        if um:
            d = um.get("input_token_details") or {}
            u = {"in": um.get("input_tokens", 0),
                 "out": um.get("output_tokens", 0),
                 "cr": d.get("cache_read", 0),
                 "cw": d.get("cache_creation", 0)}
        self.sink.emit(run_id, self.tenant, self.model, u)
```

这里有个细节必须强调：`token_usage` 里的键名在不同适配器下可能是 `prompt_tokens` 也可能是 `input_tokens`。写入前一定要做归一化映射，否则下游 SQL 聚合时会出现大量 `NULL` 空值。

还有一个容易漏掉的场景是异步流式回调的线程安全。如果多个并发请求共用一个回调实例，去重用的 `run_id` 必须显式隔离，最好在实例初始化时按请求绑定，避免高并发下把 A 会话的输入 Token 记到 B 租户头上。

## 三、拆解缓存命中的计费口径

### 3.1 提示词缓存字段结构

开启提示词缓存后，一次请求的总输入 Token 会被拆成三部分：普通未命中输入、缓存读取命中、缓存写入成本。不同厂商返回的 JSON 字段嵌套层次差异很大，必须先原样落盘，再在解析层统一映射。

下面是一段来自流式响应最后一个分片的真实元数据示例，包含缓存读写明细。

```json
{
  "id": "msg_01J9X4K2A7F8",
  "model": "claude-3-5-sonnet-20241022",
  "usage": {
    "input_tokens": 412,
    "output_tokens": 286,
    "cache_creation_input_tokens": 18400,
    "cache_read_input_tokens": 5120
  },
  "normalized_usage": {
    "prompt_tokens": 23932,
    "completion_tokens": 286,
    "total_tokens": 24218,
    "cache_read_tokens": 5120,
    "cache_write_tokens": 18400,
    "uncached_prompt_tokens": 412
  }
}
```

请注意，Anthropic 协议里的 `input_tokens` 通常**不包含**缓存读写部分，而 OpenAI 协议的 `prompt_tokens` 往往把缓存命中包含在内，同时用 `prompt_tokens_details.cached_tokens` 单独标出。适配器层如果不做统一，直接相加就会重复计数。

### 3.2 分模型成本折算公式

为了避免每次改价都改代码，我们把单价做成配置表，计算公式固定为四项加权求和：未命中输入乘标准价、缓存读取乘折扣价、缓存写入乘写入倍率、输出乘输出单价。

公式看似简单，但缓存写入倍率常被忽略。以 Anthropic 为例，5 分钟缓存写入按 1.25 倍输入价计费，1 小时缓存写入高达 2 倍；OpenAI 的自动缓存读取则按 0.5 倍计费；DeepSeek 上下文硬盘缓存命中约为标准输入价的 0.1 倍。

| 模型/协议族 | 输入标准倍率 | 缓存命中倍率 | 缓存写入倍率 | 输出倍率 | 关键返回字段 |
| --- | --- | --- | --- | --- | --- |
| Claude 3.5 / 3.7 Sonnet | 1.0 | 0.1 | 1.25（短缓存） | 5.0 | `cache_read_input_tokens` |
| Claude 长缓存 1h | 1.0 | 0.1 | 2.0 | 5.0 | `cache_creation_input_tokens` |
| OpenAI GPT-4o 系列 | 1.0 | 0.5 | 1.0（自动） | 3.0 | `prompt_tokens_details` |
| DeepSeek V3 缓存版 | 1.0 | 0.1 | 1.0 | 2.0 | `prompt_cache_hit_tokens` |
| Gemini 1.5 Pro | 1.0 | 0.25 | 1.0（按存储另算） | 2.5 | `cached_content_token_count` |

如果早期没有按模型区分倍率，仅把缓存命中当成普通输入，高命中场景下费用会被高估 5 到 10 倍；反之若把缓存写入当零元，账单又会阶段性地大幅低估。

我们在一个真实客服项目上做过七周对照：同一批 2,000 条长对话，只把命中倍率从 1.0 修正为 0.1、把缓存写入按 1.25 计费后，月度对账误差从正 41% 回到 0.8% 以内。单价表也会随供应商季度调整而变化，因此必须记录生效时间窗口。

## 四、流式首包前的精准兜底估算

### 4.1 首块到达前的增量估算

真实体验里，用户最反感的是“扣费无提示”或“聊到一半突然弹窗说额度不足”。如果必须等整轮回答结束拿到 `on_llm_end` 才扣减额度，高并发下几十个并发请求可能同时穿透同一份剩余预算。

我的做法是双阶段记账：调用模型前先同步估算输入侧 Token 并做预冻结；流式输出过程中按每秒约一次的频率更新已生成字符数并折算输出开销；结束后用真实用量结算冲销临时冻结。

针对多模态与中文混合文本，我们经验性地采用分层估算策略：纯中文约每 1 字折合 0.65 Token，中英混排取宽松上限，代码块与 JSON 字符串按每 3.2 字符折合 1 Token 处理，最后额外加 4% 安全冗余。

### 4.2 避免重复累加的合并键

流式输出过程中，很多模型会分片推送工具调用参数，同一个 `tool_call_id` 的参数片段并不是完整文本覆盖，而是增量拼接。如果统计回调把每个分片的 `content` 和 `tool_calls` 都独立相加，最终字数会虚高两三倍。

我们在一次线上故障里就吃过这个亏：一个带四轮检索的工具代理，把每轮分片累计后，单次请求被记成 9.6 万 Token，实际账单只有 3.1 万。后来明确一条铁律：分片阶段只做心跳级预检，绝不把中间增量当最终结果写进账本。

下面这段兜底估算逻辑只保留最终结算口，当厂商已经返回精确 `usage_metadata` 时，以精确值为准，仅当厂商缺字段或流中途取消时回退到本地计数。

```python
import re

CJK_RE = re.compile(r"[\u4e00-\u9fff]")
CODE_RE = re.compile(r"(?:`{3})[\s\S]*?(?:`{3})")

def estimate_tokens(text: str, safety: float = 1.04) -> int:
    if not text:
        return 0
    code_units = sum(len(m) for m in CODE_RE.findall(text))
    plain = CODE_RE.sub("", text)
    cjk = len(CJK_RE.findall(plain))
    base = cjk * 0.65 + (len(plain) - cjk) * 0.30 + code_units * 0.32
    return int(base * safety) + 12

def reconcile_usage(estimated: int, reported: dict) -> dict:
    exact = reported.get("prompt_tokens") or reported.get("input_tokens")
    if exact and exact > 0:
        return {"prompt_tokens": exact, "source": "provider_exact"}
    return {"prompt_tokens": estimated, "source": "local_estimate"}
```

上线后跟踪了 7 天抽样数据，这套兜底估算对中文长文本的误差控制在正负 8% 以内，足以支撑毫秒级预扣。而最终账单对账永远以 `provider_exact` 记录为准。

## 五、多租户成本归集与数据落表

### 5.1 明细表与聚合维度设计

为了保证账单可追溯，我们没有把单次调用明细只塞进 MySQL 单表。日增调用超过千万级后，单表写入很快拖垮在线库。最终采用原始事件进 Kafka、ClickHouse 落明细、PostgreSQL 保存配额与配置的分层架构。

明细表至少保留八个关键维度：请求追踪号、租户标识、项目标识、模型名称、业务场景、输入输出与缓存分项、单价版本以及状态标记。

这里特别提醒：单价版本必须随明细固化。哪怕三个月后厂商调价，历史日期的账单也必须按当时的单价复算，否则跨月调账会永远对不平。

### 5.2 缓存命中率的核对查询

财务每天早间会拉取前一天的算力成本日报，技术侧还需要按租户检查缓存命中率是否异常跌落。缓存命中率一旦下降超过 15 个百分点，往往意味着系统提示词被动态插入了时间戳或随机请求号，导致缓存键彻底失效。

下面这条 ClickHouse 聚合 SQL 用于同时计算单租户的 Token 结余、缓存命中率与估算误差。

```sql
SELECT tenant_id, model_name,
       sum(prompt_tokens) AS total_prompt,
       sum(completion_tokens) AS total_completion,
       sum(cache_read_tokens) AS cache_hit_tokens,
       round(sum(cache_read_tokens) / nullIf(sum(prompt_tokens), 0), 4) AS hit_rate,
       round(sum(cost_usd), 4) AS cost_usd,
       avgIf(abs(prompt_tokens - est_prompt) / est_prompt,
             source = 'provider_exact') AS est_err
FROM llm_usage_events
WHERE event_date = today() - 1
GROUP BY tenant_id, model_name
HAVING hit_rate < 0.20 OR cost_usd > 50
ORDER BY cost_usd DESC
LIMIT 50;
```

这个查询在单日 4000 万条明细上执行耗时约 0.9 秒。配合定时任务，每日 09:10 自动把异常租户推送至企业微信值班群。

## 六、分级预算阈值与原子扣减

### 6.1 预警黄色与熔断红色

仅仅有一个“超额停机”的阈值太粗暴。业务停机意味着用户投诉，不拦截又意味着账单失控。我在实际系统里把预算拆成四级：80% 黄色预警、90% 限速降级、100% 只读限制、120% 紧急熔断并转人工审批。

预警阶段只发通知不改体验，同时建议租户切换便宜模型或清理历史上下文；90% 阶段对非核心场景强制把输出上限从 4096 降到 1024；100% 后仅允许管理员会话和诊断接口调用；120% 才触发彻底阻断。

| 预算水位 | 触发条件 | 模型路由动作 | 并发与输出限制 | 通知渠道 |
| --- | --- | --- | --- | --- |
| 80% 预警 | 月度已用 ≥ 80% | 保持原模型 | 不限制 | 邮件 + 企微群 |
| 90% 限速 | 月度已用 ≥ 90% | 非核心降级小模型 | 并发减半，输出≤1024 | 企微 + 短信 |
| 100% 只读 | 月度已用 ≥ 100% | 仅管理员模型可用 | 普通租户拒流 | 值班电话 |
| 120% 熔断 | 月度已用 ≥ 120% | 全局阻断该租户 | 强制拒绝并审计 | 电话 + 工单 |
| 95% 保底 | 小时峰值 ≥ 95% | 触发缓存预热检查 | 限制单请求上限 | 值班群 |

阈值的设定需要预留 15% 到 20% 的浮窗。因为从模型返回分片到异步账单落库天然存在几秒到数分钟的延迟，指望异步聚合结果做硬拦截，一定会在高并发瞬间超卖。

### 6.2 原子预扣与并发防超卖

真正的硬限额必须放在 Redis。每次请求进入模型网关前，先用 Lua 脚本做一次“检查并预扣”：按预估输入加最大输出配额扣除冻结额度，若余额不足直接快速失败，返回标准的额度不足错误码。

下面这段 Lua 脚本保证了多条并发请求下的原子性，避免了先 GET 再 DECR 导致的竞态超卖问题。

```lua
-- KEYS[1]: budget key, ARGV[1]: reserve tokens, ARGV[2]: hard limit
local used = tonumber(redis.call('HGET', KEYS[1], 'used') or '0')
local reserved = tonumber(redis.call('HGET', KEYS[1], 'reserved') or '0')
local limit = tonumber(ARGV[2])
local need = tonumber(ARGV[1])
if used + reserved + need > limit then
  return {0, used, reserved}
end
redis.call('HINCRBY', KEYS[1], 'reserved', need)
redis.call('EXPIRE', KEYS[1], 2678400)
return {1, used, reserved + need}
```

请求正常结束时，再调用第二段脚本合并“扣减实际用量”与“释放冻结差额”。为防止进程崩溃导致冻结额度永久占坑，每个预扣键同时记录时间戳，后台另有定时任务清理超过 10 分钟未结算的孤儿冻结。

```python
import time

class BudgetGuard:
    def __init__(self, redis, limit: int):
        self.r, self.limit = redis, limit
        self.lua = redis.register_script(RESERVE_LUA)

    def reserve(self, t: str, prompt: int, cap: int) -> int:
        need = prompt + min(cap, 2048) + 64
        ok, used, rsv = self.lua(keys=[f"b:{t}"], args=[need, self.limit])
        if not ok:
            raise PermissionError(f"quota_exceeded {used}/{rsv}")
        self.r.zadd("inflight", {f"{t}:{time.time()}": time.time() + 600})
        return need

    def settle(self, t: str, frozen: int, actual: int) -> None:
        k, p = f"b:{t}", self.r.pipeline(transaction=True)
        p.hincrby(k, "reserved", -frozen)
        p.hincrby(k, "used", actual)
        p.execute()
```

这条链路改造完毕后，我们做了一次 500 QPS 的压测：99 分位网关延迟只增加了 3.2 毫秒，月度超额泄漏率从 38% 压到了 0.5% 以内。

## 七、六个高频坑与排障复盘

哪怕架构图画得很清晰，落地时依然踩了不少隐蔽的坑。下面这六个坑在我们的代码评审和故障复盘中反复出现，特别值得在联调阶段逐一排查。

| 高频坑 | 典型现象 | 根因分析 | 修复与规避措施 |
| --- | --- | --- | --- |
| 只算最终块忽略中间工具块 | 多轮 Agent 统计少 30% | 仅监听 `on_chain_end` | 在 LLM 与工具层统一挂载回调 |
| 缓存输入重复相加 | 开通缓存后费用虚高两倍 | 适配器字段口径未统一 | 强制拆出 `uncached_prompt` 字段 |
| 断连未释放预扣 | 客户端刷新后额度凭空减少 | 未注册取消与异常释放 | 记录冻结 TTL，定时清理孤儿键 |
| 提示词带时间戳破坏缓存 | 命中率长期低于 5% | 动态时间写入系统提示词 | 动态变量移出缓存前缀区 |
| 异步落库丢失上下文 | 并发高时租户归错账 | 全局变量存放租户 ID | 用 `RunnableConfig` 透传元数据 |
| 仅按字符数估中文 | 账单偏差达 1.8 倍 | 代码与中文字节分布不同 | 分类型估算并保留 4% 冗余 |

针对第四条“提示词带时间戳破坏缓存”，我印象最深。早期我们把“当前时间是 2026 年几月几日几点”放在系统提示词第一段，结果每次请求前缀都变，缓存命中率稳定在 0.3%。

把动态时间挪到用户消息末尾之后，同一租户的缓存命中率两天内跳升到 76%，对应输入成本直接下降了一半以上。这条经验后来成了我们接入任何新模型的必查项，新模型上线前先跑 200 次重复长提示词，验证前缀缓存真的生效。

另外，异步落库归错租户也是隐蔽杀手。在 FastAPI 和 Celery 混用环境里，如果回调通过 `ContextVar` 读租户 ID，但回调实际在子线程或异步任务池中执行，读出来的可能是默认值。正确做法是通过 `config={"metadata": {"tenant_id": tenant}}` 透传。

## 八、上线前检查清单与灰度步骤

### 8.1 压测对账与沙箱校验

任何计费或统计相关改动，绝对不能在线上直接切全量。我们固定执行三步校验：先离线用历史请求样本回放，对比新旧算法差值；再在沙箱用真实厂商账单跑 24 小时日对账；最后灰度 5% 流量观察指标。

对账时重点关注三个字段的绝对误差率：总输入 Token、总输出 Token、缓存读取 Token。单项误差超过 1.5% 就需要停下来定位字段映射，千万不要用“大概差不多”糊弄过去。

还有一个实用的小脚本，每天凌晨定时比对本地账本与厂商导出账单的差值，一旦绝对值超过阈值立即退出非零状态码并触发告警。

```bash
#!/usr/bin/env bash
set -euo pipefail
YESTERDAY=$(date -d "yesterday" +%F)
LOCAL=$(sqlite3 ledger.db "SELECT SUM(total_tokens) FROM usage WHERE day='${YESTERDAY}';")
VENDOR=$(cat "/data/bills/vendor_${YESTERDAY}.num")
DIFF=$(( LOCAL - VENDOR ))
ABS_DIFF=${DIFF#-}
RATE=$(awk -v d="$ABS_DIFF" -v v="$VENDOR" 'BEGIN { printf "%.4f", d/v }')
echo "[${YESTERDAY}] local=${LOCAL} vendor=${VENDOR} diff=${DIFF} rate=${RATE}"
if awk -v r="$RATE" 'BEGIN { exit !(r > 0.015) }'; then
  echo "ERROR: token reconciliation drift exceeded 1.5%" >&2
  exit 2
fi
```

注意脚本里使用了 `date -d "yesterday"`，在 Debian 容器可以正常运行；如果部署在 Alpine 或 macOS 上要改为对应 BSD 语法，建议在 CI 镜头上先跑一次 dry-run。

### 8.2 灰度切流与回滚预案

灰度期间我们采用影子记账模式：新链路只计算并写入旁路表，不直接参与预算熔断，先跑满 48 小时确认零毛刺，再把 `enforce_budget` 开关从 `false` 切到 `true`。

熔断开关和影子记账配置统一收在一份外部 YAML 中，通过配置中心热更新，遇到异常可以在 30 秒内回滚到旧口径，不需要重新发版。

```yaml
token_accounting:
  mode: shadow          # shadow | enforce
  reconcile_interval_s: 60
  estimate_safety_factor: 1.04
  reserve_ttl_seconds: 600
  model_rates:
    claude-3-5-sonnet:
      input: 3.0
      cache_read: 0.3
      cache_write: 3.75
      output: 15.0
    gpt-4o:
      input: 2.5
      cache_read: 1.25
      cache_write: 2.5
      output: 10.0
  alerts:
    yellow_ratio: 0.80
    throttle_ratio: 0.90
    hard_stop_ratio: 1.00
    emergency_ratio: 1.20
```

配置发布前必须做结构校验：单位统一按“美元每百万 Token”，缺少字段直接拒绝下发，避免一次拼写错误把所有模型的单价默认成零。

下面把上线前必须逐项勾选的检查点整理成清单，每次发布计费相关代码时对照执行。

| 检查项 | 验收标准 | 验证方式 |
| --- | --- | --- |
| 流式正常结束 | 输出与输入 Token 与厂商误差 ≤1.5% | 抽样 50 条长对话对账 |
| 流式中途断连 | 已生成 Token 可入账且释放冻结 | 客户端强杀连接复测 |
| 缓存命中识别 | 命中/写入分项非零且成本倍率正确 | 重复长前缀调用两次核对 |
| 多工具多轮调用 | 每轮工具返回均计入输入侧 | Agent 五轮循环压测 |
| 预算并发防超卖 | 200 并发压测无超额放行 | Redis Lua 原子验证 |
| 异步落库租户归属 | 100% 事件带正确 `tenant_id` | 随机抽检明细表无空值 |
| 告警降级策略 | 四级阈值按预期触发且可回滚 | 模拟账单水位演练 |
| 对账定时任务 | 差值超 1.5% 能稳定退出告警 | 人为灌入脏数据验证 |

整套精确统计体系跑稳之后，最直观的变化不是多了几条监控图表，而是财务再也没在早会上追问“为什么这个月又对不上账”。工程上把每一笔消耗都做成可回溯的账本，团队才敢放心开启缓存、放开长上下文和引入 Agent 多轮编排。
