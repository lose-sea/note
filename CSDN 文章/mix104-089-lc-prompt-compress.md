# LangChain 提示词压缩优化实战：长模板瘦身与 Token 预算控制

> 去年十月我们把客服知识库 Agent 升到多工具路由后，单次调用平均输入 Token 从 2,800 飙升到 14,800。月底账单一出，模型费用从 ¥18,000 涨到 ¥64,000，首字延迟（TTFT）从 1.1s 拉长到 3.8s，高峰期还频繁撞上上下文超限 400。
> 真正扎心的不是模型变贵了，而是事后复盘发现超过 58% 的输入 Token 对最终回答毫无贡献。这篇记录我用两周时间完成长模板瘦身、上下文分层压缩和动态 Token 预算控制的完整实战。

## 一、先量清成本结构与膨胀来源

动手压缩前，我先按住团队想直接“换小模型”或“让 LLM 帮我缩短提示词”的冲动。没有计量基线就做裁剪，最常见的结果是省下 15% 的账单，却换来 8% 的回答退化，连哪里改坏了都查不出来。

### 1.1 拆解一次调用账单

我拉取了线上连续 7 天的 42,000 条 Trace，把每次传给主模型的完整 payload 按组件拆开统计。很快看清了真正吃掉预算的并不是用户问题本身。

用户问题平均只有 86 个 Token，占比不到 0.6%。反而是系统规则、工具 JSON Schema、历史对话和 RAG 召回文档叠加在一起，硬生生把请求撑到 14,800 Token。

| 提示词组件 | 优化前均值（Token） | 占比 | 波动范围 | 可压缩空间评估 |
| --- | ---: | ---: | --- | --- |
| System 角色与业务规则 | 2,150 | 14.5% | 1,900～2,400 | 高（重复约束与客套话多） |
| Few-shot 示例集 | 1,680 | 11.4% | 1,680（固定） | 高（固定塞入 6 条长示例） |
| Tools JSON Schema | 2,420 | 16.4% | 2,420（固定） | 中（描述啰嗦且未按需挂载） |
| RAG 召回上下文 | 6,350 | 42.9% | 1,800～10,500 | 极高（大量跨块重复与无关段落） |
| 多轮对话历史 | 1,410 | 9.5% | 0～4,200 | 高（含冗长工具原始返回） |
| 系统输出预留空间 | 704 | 4.8% | 512～1,024 | 低（不可随意压缩） |
| 用户本轮提问 | 86 | 0.6% | 18～420 | 零（必须原样保留） |

这张表一拉出来，优先级瞬间清晰了。优化重心应该放在占比 42.9% 的召回上下文和合计 42.3% 的静态大模板上，而不是去抠用户提问里的停用词。

### 1.2 定位四类隐形膨胀

顺着高耗费样本往下翻，我归类出四类最容易在迭代中被忽视的膨胀源头。它们大多是不同同学在不同阶段各自“打补丁”留下来的历史债。

第一类是**叠加式规则补丁**。每逢线上出现一次 bad case，就有人往 System Prompt 末尾补一句“切记不要……”，半年下来同一条禁止条款换了四种说法重复出现。

第二类是**全量工具静态绑定**。我们共有 19 个后端工具，哪怕用户只是问“退货几天到账”，依然把全部 19 个工具的字段说明和示例枚举一股脑塞进请求体。

第三类是**切块重叠未去重**。知识库使用 `chunk_size=600`、`chunk_overlap=120`，一次召回 Top-8 后相邻块原封不动拼进 Prompt，光重叠文本就浪费 960 个 Token 左右。

第四类是**原始工具响应直塞历史**。订单查询接口返回 38 个字段的 JSON，实际上 LLM 只需要其中 6 个字段；连续查三次订单，历史记录里就躺着三份冗余 JSON。

### 1.3 建立压缩基线指标

在改动任何一行模板前，我们先固定了一套 300 条黄金评测集，覆盖高频咨询、复杂多跳、拒答边界和工具参数抽取四类场景。

同时我们在 LangChain 回调层接入了统一计量，每次调用都会记录各组件精确 Token 数、前缀命中情况和首字耗时。整体压缩与预算控制链路如下所示：

```mermaid
flowchart TD
    A[用户请求与会话ID] --> B[静态模板精简与工具按需路由]
    B --> C[RAG召回 Top-K]
    C --> D[去重与相关性硬裁剪]
    D --> E[句级过滤或轻摘要压缩]
    E --> F[Token预算分配器]
    F --> G{是否超总预算}
    G -->|否| H[稳定前缀对齐PromptCache]
    G -->|是| I[触发降级链裁剪历史与低分块]
    I --> H
    H --> J[调用主模型并记录分项计量]
```

下面这段 Python 中间件挂在 LangChain 的调用前钩子上，用真实分词器把每个区域的 Token 拆出来打日志，方便定位是谁突然变肥了。

```python
import tiktoken
from dataclasses import dataclass

@dataclass
class PromptBreakdown:
    system: int
    tools: int
    docs: int
    history: int
    user: int

    @property
    def total(self) -> int:
        return self.system + self.tools + self.docs + self.history + self.user

def measure_prompt(parts: dict[str, str], model: str = "gpt-4o-mini") -> PromptBreakdown:
    enc = tiktoken.encoding_for_model(model)
    def count(text: str) -> int:
        return len(enc.encode(text or ""))
    return PromptBreakdown(
        system=count(parts.get("system", "")),
        tools=count(parts.get("tools", "")),
        docs=count(parts.get("docs", "")),
        history=count(parts.get("history", "")),
        user=count(parts.get("user", "")),
    )
```

这里要提醒一个中文场景的细节：如果线上走的是 Qwen、DeepSeek 或 GLM 系列模型，**不要直接拿 `cl100k_base` 当最终账单数**。不同词表对中文分词密度差距可达 20%～35%，必须在离线脚本里用对应模型的 tokenizer 校对一遍换算系数。

## 二、系统提示词与指令瘦身策略

系统提示词是最先该收拾的“静态税收”，因为它每来一次请求都要全额交一次钱。我们的目标是把 System + Few-shot + Tools 三块总开销从 6,250 Token 压到 2,100 Token 以内，同时保证工具调用准确率不掉。

### 2.1 删除客套与重复约束

很多老模板喜欢写大段铺垫，比如“请你作为一名经验丰富、耐心细致、始终保持礼貌和专业精神的资深售后服务专家……”这类形容词对指令遵循几乎没有帮助，反而稀释了后面硬约束的注意力权重。

我把整个 System Prompt 按“角色、目标、边界、输出格式”四段重写。凡是表达同一个意思的补充说明全部合并成单条原子规则，把 2,150 Token 直接砍到了 680 Token。

在评测集上跑下来，任务完成率不但没降，反而从 91.2% 微升到 92.6%。原因很简单：模型不用再在两千多字的啰嗦散文里猜哪条约束优先级最高。

### 2.2 改写长句子为结构规则

自然语言排比句往往比键值对或短清单多消耗 35%～50% 的 Token，而且更容易出现歧义。把长段禁令改写成短条结构化规则后，不仅更省钱，人工 review 也轻松很多。

| 维度 | 压缩前写法（节选） | 压缩后写法 | Token 降幅 | 评测集准确率变化 |
| --- | --- | --- | ---: | ---: |
| 角色定义 | 三段共 180 字描述专业、耐心、 empathetic 的客服人设 | `角色：电商售后助手，语气简明客观。` | -78% | +0.3% |
| 拒答边界 | 散落四处重复“不要编造政策、不知道就转人工” | `边界：无依据直接答“未查到，建议转人工”。` | -69% | +1.1% |
| 引用格式 | 反复举例说明括号位置与编号样式（260 字） | `引用：句末标 [D1]，仅引实际出现的片段。` | -74% | +0.4% |
| Few-shot | 固定挂 6 条完整对话示例（1,680 Token） | 按意图动态挑 2 条最短示例（≤320 Token） | -81% | -0.2% |

Few-shot 的取舍很关键。我们不是一刀切删光示例，而是按路由意图做动态挂载：简单FAQ给 0 条，复杂退换货多步骤推理给 2 条最小完备示例。仅这一项就平均省下 1,360 Token。

### 2.3 工具描述与模式精简

工具 Schema 是团队最容易忽略的预算黑洞。19 个工具里每个参数都有两行中文解释、一个 `examples` 数组和一段冗余 `title`，光是 JSON 键名和引号就占掉不少 Token。

我做了两层改造：第一层先按用户意图粗路由，每次请求只挂载 Top-4 候选工具（兜底保留 1 个通用查询工具）；第二层精简 `description`，只保留“什么时候调”和“字段取值含义”，删掉重复的字段标题和无效示例。

注意一点：**枚举值 `enum` 的简短业务含义不能全删**。我们曾为了省 90 Token 删掉 `refund_type` 枚举 `1/2/3` 的中文映射，结果模型把“仅退款”和“退货退款”传反了，当天就引发 14 笔工单错派。

我们把模板版本、动态示例上限和预算开关统一收敛到 YAML 配置里，上线后不用改代码就能做 A/B 对比：

```yaml
prompt_profile: support_agent_v4
system_budget: 750
few_shot:
  strategy: intent_dynamic
  max_examples: 2
  max_tokens: 340
tools:
  routing: embedding_top_k
  max_bound: 4
  strip_titles: true
  keep_enum_desc: true
cache:
  align_prefix: true
  static_ttl_minutes: 60
```

配合这套配置，static 部分从 6,250 Token 压到 1,840 Token，降幅达到 70.6%。更重要的是，System 前缀保持稳定不变，后面接 Prompt Cache 时命中率稳步抬升。

## 三、上下文窗口与检索内容压缩

静默成本最高的还是占了 42.9% 的 RAG 召回文档。这一层不能靠手改文字解决，必须用自动化的分层压缩管线，在保证关键证据不丢的前提下把水分挤干。

### 3.1 去重与相关性硬裁剪

我先做的是“零 LLM 成本”的确定性清洗。这一步延迟通常低于 15ms，却能稳定干掉 25%～35% 的无效文本。

具体包含三个动作：按文档 ID 与相邻 chunk 偏移量合并重叠段落；用 MinHash 或余弦相似度（阈值 0.92）去除多源重复片段；按重排分数设硬门槛（如 Reranker 分数 `< 0.35` 直接丢弃，宁可少给也不要塞噪声）。

以前我们为了保险，总习惯把 Top-8 塞满，哪怕第 6～8 条相似度只有 0.2。实测发现低分噪声不仅白烧 Token，还会拉高幻觉率，让模型把无关规则张冠李戴。

### 3.2 句子级过滤与重排

清洗完块级噪声后，长文档块里依然只有一两句话真正回答用户问题。LangChain 原生的 `ContextualCompressionRetriever` 非常适合在这里挂一层句子级压缩器。

我们对比了三种主流压缩方案在 300 条评测集上的表现，包括成本、额外延迟、压缩率以及事实召回率：

| 压缩方案 | 平均压缩率 | 额外 P95 延迟 | 单次压缩成本 | 事实召回率 | 适用场景 |
| --- | ---: | ---: | ---: | ---: | --- |
| 块级去重 + Rerank 硬裁剪 | 34% | 18ms | 近乎 0 | 96.4% | 所有在线链路必开的第一层 |
| `EmbeddingsFilter` 句级过滤 | 52% | 65ms | 极低 | 92.8% | 规则文档与 FAQ 片段过滤 |
| `LLMChainExtractor` 抽句 | 68% | 1,450ms | 中（需小模型） | 94.1% | 异步离线分析或复杂合同 |
| 混合分层（去重+句滤+按需摘要） | 64% | 110ms | 低 | 95.3% | 在线高并发客服与问答 |

看数据很清楚：直接上 `LLMChainExtractor` 虽然压得狠，但额外 1.45 秒的串行等待直接把 TTFT 拖垮了。在线高并发链路更适合“块级去重 + 句级 Embedding 过滤 + 超长再触发轻摘要”的混合分层架构。

### 3.3 摘要压缩与缓存复用

对于合同、公告这类单段动辄 1,200 字的长文档，单靠句级过滤容易把跨句指代（例如“上述条款不适用于”）切丢，导致断章取义。

我们在离线入库阶段为长文档额外生成一份带数字和边界条件的“压缩要点版”（目标 200～260 Token），与原文块一起索引。在线预算宽裕时优先送原文关键句，预算紧张时自动切到要点版，既保指代完整又免去在线跑摘要模型的延迟。

下面这段 Python 代码展示了用 LangChain 组装的两层压缩检索管线，先合并去重，再做句子级相似度筛选：

```python
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import (
    DocumentCompressorPipeline, EmbeddingsFilter,
)
from langchain_community.document_transformers import EmbeddingsRedundantFilter

def wrap_retriever(base_retriever, embeddings, sim_th=0.72, dup_th=0.92):
    dedup = EmbeddingsRedundantFilter(embeddings=embeddings, similarity_threshold=dup_th)
    filt = EmbeddingsFilter(embeddings=embeddings, similarity_threshold=sim_th, k=6)
    pipe = DocumentCompressorPipeline(transformers=[dedup, filt])
    return ContextualCompressionRetriever(base_compressor=pipe, base_retriever=base_retriever)
```

把 `dup_th` 设在 `0.92`、`sim_th` 设在 `0.72` 后，我们的 RAG 召回均值从 6,350 Token 降到 2,180 Token，额外耗时 P95 控制在 90ms 以内。需要注意的是，**专有名词、订单号、错误码类查询**建议把 `sim_th` 下调到 `0.62` 或走 BM25 旁路保留，防止语义向量把精确编号误过滤。

## 四、动态预算分配与截断优先级

单靠“每个模块尽量压一压”还不够，因为用户问题长度、文档数量和对话轮数每天都在波动。如果不做全局总预算兜底，高峰期遇到长文档+长历史叠加，依然会突然爆窗。

### 4.1 制定固定配额计算式

我为在线主链路定了一条清晰的总预算方程，核心原则是**先保底再按权重切蛋糕**：

`可用输入预算 = 模型硬上限 - 输出预留 - 安全余量`

以我们线上主用的 128K 上下文模型为例，虽然物理窗口很大，但我主动把业务软预算卡死在 `6,000` Token（其中输出预留 `800`，安全余量 `200`，实际可分配输入 `5,000`）。

为什么要主动卡软预算？因为大窗口只是“能塞进去”，不代表“塞进去又便宜又准”。实践里超过 6,000 Token 后，边际回答质量几乎走平，而计费和 TTFT 却线性上升。

### 4.2 实现超限自动降级链

当某次请求各模块实际之和超过 `5,000` Token 时，预算分配器不能随机截断末尾，而要按明确的价值顺序逐级降级：

第一顺位压**历史对话**：保留最近 2 轮原文，更早轮次替换为压缩摘要或直接丢弃工具原始返回。

第二顺位压**RAG 低分文档**：从排序最末的片段开始剔除，或者把第 3 名以后的块切换成离线要点版。

第三顺位压**Few-shot 示例**：动态示例从 2 条缩到 1 条，极端情况下缩到 0 条，但 System 核心边界规则绝不动。

第四顺位才考虑**升级长窗模型**：如果连最核心的 2 篇证据加用户提问都装不下，直接路由到高预算兜底通道并打上告警标记，避免硬截断导致答非所问。

下面这段代码实现了这套确定性的预算分配与降级裁剪器，在线上运行了三个月未发生过一次上下文超限 400：

```python
def fit_budget(parts: dict, limits: dict, max_in: int = 5000, count_fn=len):
    fixed = sum(count_fn(parts[k]) for k in ("system", "tools", "user"))
    remain = max_in - fixed
    if remain <= 0:
        raise ValueError(f"fixed exceeds budget: {fixed} > {max_in}")

    out = {k: parts[k] for k in ("system", "tools", "user")}
    for key in ("docs", "history", "few_shot"):
        cap = min(limits[key], remain)
        text = parts.get(key, "")
        while text and count_fn(text) > cap:
            lines = text.splitlines()
            text = "\n".join(lines[:-1]) if len(lines) > 1 else text[: int(len(text) * 0.85)]
        out[key] = text
        remain -= count_fn(text)
    return out
```

生产中建议把 `while` 循环里的截断单位换成“文档块列表 / 对话消息列表”而不是纯按行切，这样不会把一段 JSON 或 Markdown 表格从中间劈开造成语法损坏。

### 4.3 保留尾部关键约束位

长上下文还有一个著名的“中间迷失”（Lost in the Middle）现象：同样一段规则，放在 5,000 Token 的正中间，遵循率往往比放在头部或尾部低 10%～15%。

因此我们在拼装最终 Prompt 时，把静态角色和工具说明固定在最前面（兼顾缓存前缀），中间放压缩后的 RAG 证据与摘要历史，紧贴用户提问前再放一条极短的**尾部锚点指令**（不超过 45 Token，例如“仅依据上方 [D*] 作答；缺依据答未查到；输出不超过 3 点”）。

为了方便不同业务线各自控成本，我们把预算配额做成了分场景 JSON 配置，直接挂在配置中心热更新：

```json
{
  "profiles": {
    "faq_fast": {
      "max_input_tokens": 3200,
      "reserve_output_tokens": 512,
      "caps": { "docs": 1400, "history": 400, "few_shot": 0 },
      "fallback_model": "qwen-plus"
    },
    "support_agent": {
      "max_input_tokens": 5000,
      "reserve_output_tokens": 800,
      "caps": { "docs": 2200, "history": 900, "few_shot": 340 },
      "fallback_model": "gpt-4o"
    }
  }
}
```

不同场景不再共用一刀切的 16K 配置。简单 FAQ 走 `faq_fast` 档位后，单次均值直接压到 2,100 Token 左右，P95 响应也降到了 1.2s 内。

## 五、多轮对话历史与工具输出折叠

很多 Agent 在第 1 轮表现克制，聊到第 5 轮账单就开始指数级爆炸。原因不是用户爱打字，而是每次工具调用返回的巨型 JSON 都被原封不动塞进了消息历史，之后每一轮还要反复重算一遍。

### 5.1 滑动窗口与关键事实槽

我把多轮历史拆成“短期原文窗口”和“长期事实槽”两层。原文窗口只保留最近 2 轮完整问答（用户 + 助手），让指代消解和语气衔接保持自然。

更早的轮次不再保留冗长解释，而是用极短的正则或小模型提取出结构化事实槽，例如 `order_id=20261012883`、`issue=破损补寄`、`verified=true`。五个事实槽加起来不到 45 Token，却能稳稳支撑后续 10 轮对话不丢关键上下文。

### 5.2 工具返回字段级投影

这是我在 Agent 改造里性价比最高的一刀。我们线上 6 个高频查询接口的原始响应平均在 620～1,400 Token，里面塞满了 `trace_id`、内部状态码、冗余时间戳和后台审核备注。

我在 LangChain 的 Tool 包装层统一加了一层白名单字段投影：模型只看到与用户答复直接相关的 5～8 个字段，并且把空值字段、长 URL 签名串全部过滤掉。

```python
TOOL_PROJECTIONS = {
    "get_order_detail": ("order_no", "status_text", "paid_amount", "shipped_at", "eta"),
    "get_refund_policy": ("category", "window_days", "fee_rule", "exception_note"),
}

def project_tool_output(tool_name: str, payload: dict) -> dict:
    allow = TOOL_PROJECTIONS.get(tool_name)
    if not allow:
        return {k: v for k, v in payload.items() if v not in (None, "", [], {})}
    return {
        k: payload[k]
        for k in allow
        if k in payload and payload[k] not in (None, "", [], {})
    }
```

这一改动上线后，工具输出在历史消息中的占比直接从 38% 跌到 9%。而且因为干扰字段消失，模型误读旧时间戳或内部备注的概率也明显下降了。

### 5.3 异步滚动摘要触发线

如果业务确实需要长对话回忆（比如连续 15 轮排障），不要在用户发消息的那一刻同步跑摘要。我把它改成异步旁路触发：当历史消息累计超过 `900` Token 时，在上一轮回答发给用户之后，异步起一个轻量任务把较早的 4 轮压成不超过 `180` Token 的中文要点写回 Redis。

这样用户体感零等待，下一轮读取时直接拿摘要替掉老消息。如果异步摘要还没落库就来了下一句，就先走滑动窗口兜底，绝不阻塞主请求。

## 六、提示缓存协同与批量压测验证

做完前面五步，你可能已经把输入 Token 砍掉一大半。别忘了还有最后一公里：让剩下来的静态 Token 尽量命中大模型服务商的 Prompt Cache，把单价再打一次折。

### 6.1 稳定前缀对齐缓存命中

很多团队压缩完发现 Prompt Cache 命中率还是个位数，查下来往往是因为把“动态变量”放在了最前面。比如在 System Prompt 开头拼了 `当前时间：2026-10-18 14:23:05` 或 `user_id=95271`。

缓存是按**严格前缀匹配**工作的，哪怕开头变了一个数字，后面整段 1,800 Token 的规则和工具定义全部失效。

我们的做法是把请求体严格分成两截：前半截只放绝对静态的 System 规则、稳定输出约定和按固定字典序排列的工具定义；把当前日期、用户信息、动态 Few-shot、RAG 证据、对话历史全部挪到后半截。调整顺序当天，前缀缓存命中率就从 9% 跃升到了 71%。

### 6.2 离线回归与质量门禁

任何压缩改动想合进主干，必须通过离线评测脚本的硬门禁。我们把成本、延迟和答案质量绑在同一条命令里跑，避免“只看省钱不看掉点”：

```bash
set -euo pipefail
python eval/run_prompt_bench.py \
  --dataset eval/gold_300.jsonl \
  --profile support_agent_v4 \
  --baseline eval/baselines/v3_metrics.json \
  --max-acc-drop 0.01 \
  --min-token-reduction 0.35 \
  --output reports/bench_v4.json
cat reports/bench_v4.json | jq '.summary'
```

只有同时满足“准确率跌幅 ≤ 1%、总输入 Token 降幅 ≥ 35%、工具参数解析错误率 ≤ 0.5%”，流水线才会放行进入 10% 灰度流量。

### 6.3 线上灰度监控与告警

灰度期间我们盯了整整 14 天，以下是优化前（v3）与全量切到压缩方案（v4）后核心生产指标的真实对照：

| 生产核心指标 | 优化前（v3 基线） | 优化后（v4 全量） | 变化幅度 | 备注说明 |
| --- | ---: | ---: | ---: | --- |
| 单次输入均值（Token） | 14,800 | 4,320 | -70.8% | 静态+动态双层瘦身 |
| 输入 Token P95 | 21,400 | 5,680 | -73.5% | 受硬预算 5,000～6,000 兜底 |
| Prompt Cache 命中率 | 9.2% | 71.4% | +62.2pct | 稳定前缀固定字典序 |
| TTFT 首字延迟 P95 | 3.8s | 1.35s | -64.5% | 含句级压缩 90ms 开销 |
| 黄金集任务准确率 | 91.2% | 92.1% | +0.9pct | 去除噪声后反而更稳 |
| 月度 LLM 账单 | ¥64,000 | ¥16,900 | -73.6% | 叠加缓存折扣后的实付 |

为了防止后续业务需求悄悄把 Prompt 又养胖，我在成本看板里配了一条每日巡检 SQL，一旦某个模板版本均值涨幅超过 15% 就往值班群发告警：

```sql
SELECT
    template_version,
    biz_line,
    COUNT(*) AS req_cnt,
    ROUND(AVG(input_tokens), 0) AS avg_in_tok,
    ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY input_tokens), 0) AS p95_in_tok,
    ROUND(AVG(cached_tokens * 1.0 / NULLIF(input_tokens, 0)), 3) AS cache_hit_rate,
    ROUND(SUM(cost_cny), 2) AS total_cost_cny
FROM llm_trace_metrics
WHERE dt >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY template_version, biz_line
ORDER BY total_cost_cny DESC;
```

## 七、生产环境常见六个高频踩坑

回看这两周改造，真正让人熬夜返工的往往不是算法有多复杂，而是下面这六个细节坑：

| 编号 | 高频坑现象 | 根因定位 | 可执行规避方案 |
| --- | --- | --- | --- |
| 1 | 压缩后拒答率突然翻倍 | 句级过滤阈值设太高（如 0.85），误删前提条件与数字 | 在评测集按“数字/编号类”单独分层，阈值先从 0.70～0.72 起调 |
| 2 | Prompt Cache 长期个位数 | 系统前缀夹带了秒级时间戳、请求 UUID 或随机工具顺序 | 静态块置顶且工具按名排序，动态信息全部后移到 User 段 |
| 3 | 加了压缩器延迟反而更高 | 在线同步调用 `LLMChainExtractor` 逐段抽句 | 在线只用零成本去重+Embedding 过滤，长文摘要前置到入库阶段 |
| 4 | 中文估算误差超 30% | 拿 `gpt-4` 词表去算 Qwen/DeepSeek 中文请求的 Token | 按目标模型绑定真实 tokenizer，或在代理层预留 1.25x 安全系数 |
| 5 | 工具参数频频传错枚举 | 瘦身 JSON Schema 时把 `enum` 的中文释义一并删光 | 保留极简值映射（如 `1=仅退款,2=退货`），只删长例子和冗余 `title` |
| 6 | 高峰期偶发输出被截断 | 预算只算了输入上限，忘记扣除 `reserve_output_tokens` | 用 `硬上限 - 输出预留 - 安全余量` 计算可用输入预算 |

## 八、灰度上线前的完整检查清单

每次上线新的模板版本或压缩参数前，建议逐项勾完下面这份清单，能避开九成以上的线上事故：

- [ ] **分项计量已埋点**：日志能按 `system / tools / docs / history / user` 独立统计 Token 数，且词表与目标模型一致。
- [ ] **重复与冗余已清**：System Prompt 无多处重复禁令，非高频工具改为按意图动态绑定（≤4 个）。
- [ ] **Schema 关键语义保留**：精简后的工具参数仍保留 `required` 和简短 `enum` 中文映射。
- [ ] **多层压缩有兜底**：RAG 压缩默认开启去重与 Rerank 硬门槛，精确编号类查询走 BM25 旁路保护。
- [ ] **全局预算强制生效**：设定软输入上限与输出预留，超限时按 `历史 → 低分文档 → 示例` 确定性降级。
- [ ] **缓存前缀严格对齐**：静态系统说明置顶且不含动态时间戳/UUID，工具列表顺序固定。
- [ ] **离线门禁已通过**：300 条黄金评测集上准确率跌幅 ≤ 1%，工具调用错误率无反弹。
- [ ] **回滚与告警就绪**：配置中心支持一键切回旧版模板，看板已配单版本均值涨幅超 15% 告警。

提示词压缩做到最后，其实拼的不是谁把字删得更狠，而是能不能让每个放进窗口的 Token 都有明确去向、可衡量收益和可逆的降级退路。先把计量表拉出来，再按占比从大到小逐刀切，往往三天就能看到账单和延迟同时掉下来。
