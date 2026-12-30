# LangChain LCEL RunnableBranch 路由解析：条件分发与默认兜底

> 在基于大语言模型的多技能应用中，单一提示词模板难以兼顾代码生成、SQL 查询、知识库检索与拒答引导等差异化诉求。LangChain 表达式语言（LCEL）提供的 `RunnableBranch` 通过声明式条件谓词与强制默认兜底机制，将多意图请求按规则拆解至独立子链，兼顾提示词隔离、流式输出透传与可控降级。

## 一、条件路由的架构定位与典型场景

企业级问答、智能客服与研发辅助系统常同时承接多领域请求，不同任务对模型参数、上下文与输出格式要求各异，链路入口的精准分流是架构设计的关键。

### 1.1 多意图场景的链路拆分需求

当系统同时处理技术排障、指标查询与文档咨询时，任务依赖的工具链与约束截然不同。数据查询需注入表结构并输出严格 SQL，文档咨询则依赖向量检索并要求标注来源。

将全部业务规则塞进单一提示词会抬高 Token 开销并引发指令冲突。通过前置路由分发至专用子链，可实现提示词隔离与模型规格按需匹配，兼顾响应质量与推理成本。

### 1.2 静态串联链路的表达局限

LCEL 通过管道符 `|` 将提示词、模型与解析器组合成线性流，适合固定路径任务，但缺乏运行期分支跳转能力。当分支需调用外部工具或切换 Schema 时，静态管道无法在编排层拦截。

`RunnableBranch` 补齐了线性管道的条件控制能力。作为标准 `Runnable`，它可直接嵌入 `|` 管道，并完整继承 `invoke`、`batch`、`stream` 及异步协议。

## 二、LCEL分支路由原理与短路机制

理解 `RunnableBranch` 的核心在于把握其二元组顺序求值模型、构造参数校验规则以及运行期输入透传行为。与传统编程语言的 `if-elif-else` 结构类似，该组件在 LCEL 图谱中承担声明式多路开关的角色。

### 2.1 二元组列表与顺序求值模型

`RunnableBranch` 接收若干 `(condition, branch)` 二元组与一个末尾必选的 `default` 可运行对象。执行时，组件按注册顺序依次将原始输入交给各分支的 `condition` 进行求值，并判断返回结果的布尔真值。

一旦某个条件返回 `True`（或等价真值），调度器立即触发对应的 `branch` 处理同一份原始输入，并终止对后续所有条件的求值。这种短路特性意味着排在前面的高优先级规则可以完全屏蔽后续分支。

```mermaid
flowchart TD
    A["原始输入 (dict)"] --> B["前置特征提取 / 意图分类"]
    B --> C{"条件1: 代码类意图?"}
    C -- "是 (短路命中)" --> D["代码专用子链"]
    C -- "否" --> E{"条件2: SQL 查询意图?"}
    E -- "是 (短路命中)" --> F["SQL 生成子链"]
    E -- "否" --> G["默认兜底分支 (default)"]
    D --> H["统一结构化输出"]
    F --> H
    G --> H
```

上述流程图展示了典型的短路分发拓扑。前置节点仅负责为输入附加路由依据字段，下游 `RunnableBranch` 严格按既定顺序匹配，确保任意合法输入都存在唯一确定的执行路径。

### 2.2 构造参数约束与输入透传规则

在 `langchain_core.runnables.branch` 中，`RunnableBranch` 初始化至少需要两个位置参数：至少一组 `(condition, runnable)` 二元组与末尾的 `default` 默认分支，否则抛出 `ValueError`。

所有参数均经 `coerce_to_runnable` 转为标准对象，因此支持直接传入函数、`lambda`、LCEL 管道或字典。条件谓词的返回值仅用于布尔判定，目标分支始终接收进入节点时的完整原始输入。

```python
from langchain_core.runnables import RunnableBranch, RunnableLambda

def is_sql(d: dict) -> bool:
    return d.get("intent") == "sql"

def is_code(d: dict) -> bool:
    return d.get("intent") == "code"

sql_chain = RunnableLambda(lambda d: f"[SQL] {d['question']}")
code_chain = RunnableLambda(lambda d: f"[CODE] {d['question']}")
default_chain = RunnableLambda(lambda d: f"[FALLBACK] {d['question']}")

router = RunnableBranch((is_sql, sql_chain), (is_code, code_chain), default_chain)
print(router.invoke({"intent": "sql", "question": "统计昨日订单量"}))
```

上述示例展示了声明式构造方式：三个下游分支直接读取原始 `question`，谓词仅返回布尔值，实现路由判断与业务逻辑解耦。

### 2.3 运行期短路匹配执行时序

运行期 `RunnableBranch` 按序遍历 `self.branches` 并透传父级 `RunnableConfig`，使回调追踪与超时设置在条件判定阶段同样生效。

最坏情况下评估次数等于分支数 $k$，因此高命中率且低开销的规则应前置。多条件重叠时仅命中首个分支，工程中应以单元测试锁定优先级顺序，避免调整顺序引发路由漂移。

## 三、条件谓词设计与数据结构规范

`RunnableBranch` 本身不限制条件谓词的内部实现，但上游输入结构是否规范、谓词是否具备防御性，直接决定了整个路由系统的稳定性与可维护性。

### 3.1 规则谓词与语义标签路由

在生产架构中，路由谓词通常分为确定性规则与语义判定两大类。确定性规则依据请求头元数据、前缀指令或正则特征快速匹配；语义判定则依赖前置分类模型输出的标签或向量相似度得分。

| 谓词类型 | 典型输入依据 | 额外延迟特征 | 误判风险来源 | 适用业务场景 |
| --- | --- | --- | --- | --- |
| 显式指令/字段匹配 | `command`、租户标识、固定前缀 | 极低（微秒级本地内存判断） | 上游字段缺失或大小写不一致 | 斜杠命令、多租户强制隔离、灰度分流 |
| 正则与关键词规则 | 报错栈特征、SQL 关键字、单号格式 | 极低（本地字符串扫描） | 跨领域词汇歧义引发误匹配 | 固定格式工单分派、安全敏感词前置拦截 |
| LLM 结构化分类标签 | 前置分类器输出的枚举字段与置信度 | 较高（需一次轻量模型推理） | 提示词边界模糊、低置信度幻觉 | 开放域自然语言多意图识别与分发 |
| 向量语义相似度阈值 | 问题嵌入向量与意图原型余弦距离 | 中等（嵌入推理加内存点积） | 短文本语义稀疏、阈值漂移 | 高频固定 FAQ 路由、多垂直知识库分流 |

综合来看，混合分层路由往往更具性价比：先由轻量规则谓词拦截明确指令与敏感内容，未命中后再交由语义标签判断。这种两级过滤能够在不牺牲泛化能力的前提下压缩平均响应时间。

### 3.2 透传字典与上游键名对齐

由于 `RunnableBranch` 会原样透传输入，上游链路须用结构化字典承载全量上下文，切忌仅向下传递单个分类标签而丢失原始提问与历史对话。

LCEL 的 `RunnablePassthrough.assign(...)` 可在保留原字典全部键值对的前提下，并行计算并追加 `route_info` 字段。建议用 `TypedDict` 或 Pydantic 统一约定 `question`、`intent` 与 `confidence` 键名，避免 `KeyError`。

### 3.3 谓词函数异常处理边界

条件谓词内部若发生未捕获异常（如对 `None` 调用 `.lower()`），异常会直接中断整条链路，不会自动落入默认分支。因此谓词须做防御式校验：统一使用 `.get()`、校验数值范围，并将非法输入收敛为 `False`。

```python
from typing import Any
from langchain_core.runnables import RunnablePassthrough

def safe_match(target: str, min_conf: float = 0.75):
    def _pred(payload: Any) -> bool:
        if not isinstance(payload, dict):
            return False
        route = payload.get("route") or {}
        intent = str(route.get("intent", "")).strip().lower()
        try:
            conf = float(route.get("confidence", 0.0))
        except (TypeError, ValueError):
            return False
        return intent == target and conf >= min_conf
    return _pred

enrich = RunnablePassthrough.assign(
    route=lambda x: {"intent": x.get("tag", ""), "confidence": x.get("score", 0.0)}
)
```

该工厂函数将意图匹配与置信度门槛封装为可复用闭环，对非字典输入、空对象与非法浮点值均安全返回 `False`，使异常数据平滑交由后续规则或默认分支处理。

## 四、默认兜底分支与降级策略实现

在条件分发体系中，默认分支不仅是语法层面的必填参数，更是系统面对长尾输入、低置信度意图与外部依赖异常时的最后一道安全防线。

### 4.1 强制默认分支的设计语义

`RunnableBranch` 强制要求默认分支，目的是杜绝悬空输入引发空响应。常见落入默认分支的场景包括超范围请求（Out-Of-Domain）、置信度低于阈值或上游字段缺失。

默认分支不宜直接透传给无约束通用模型，否则易引发越权承诺或格式破坏；同样需要设定清晰的提示词边界与结构化输出协议。

### 4.2 兜底响应与澄清引导模板

面对模糊或低置信度请求，默认分支应返回包含 `route_status`、`fallback_reason` 与 `suggested_actions` 的统一 JSON 契约，供调用方渲染澄清选项或统计兜底命中率。

```json
{
  "route_status": "fallback",
  "matched_branch": "default_clarification",
  "fallback_reason": "low_intent_confidence",
  "confidence": 0.42,
  "message": "当前请求涉及多个领域，请补充查询对象或选择目标模块。",
  "suggested_actions": ["代码排错", "SQL 指标查询", "内部文档检索"]
}
```

结构化兜底契约既能防止前端解析异常，也便于监控系统在默认命中率突增时及时识别意图漂移或分类器退化。

### 4.3 结合模型回退实现双层容错

路由兜底与执行回退属于两个正交维度：`RunnableBranch` 的 `default` 负责未命中条件时的路径收口，而 `with_fallbacks(...)` 负责已命中子链遭遇超时、限流或解析失败时的故障切换。

```python
from langchain_core.runnables import RunnableBranch, RunnableLambda

def primary_sql(d: dict) -> dict:
    if d.get("simulate_timeout"):
        raise TimeoutError("主模型超时")
    return {"branch": "sql", "answer": "SELECT COUNT(*) FROM orders;"}

backup_sql = RunnableLambda(lambda d: {"branch": "sql_backup", "answer": "已切换模板查询"})
resilient_sql = RunnableLambda(primary_sql).with_fallbacks(
    [backup_sql], exceptions_to_handle=(TimeoutError, ValueError)
)
default_fallback = RunnableLambda(lambda d: {"branch": "default", "answer": "请补充意图说明"})
safe_router = RunnableBranch((lambda d: d.get("intent") == "sql", resilient_sql), default_fallback)
```

通过 `exceptions_to_handle` 限定仅对超时与解析错误降级，既避免掩盖逻辑缺陷，又让单分支故障隔离在局部。

## 五、结构化分类器联动路由编排实践

在开放域自然语言场景中，最常见的生产模式是将“结构化意图分类器”与 `RunnableBranch` 串联，形成“识别—透传—分发—专用生成”的标准四段式管道。

### 5.1 枚举化分类输出的约束设计

若分类器返回自由文本，下游谓词只能依赖脆弱的子串匹配。更稳健的做法是用 Pydantic 定义 `Literal` 枚举模型并配合 `llm.with_structured_output(...)` 强制输出 `intent`、`confidence` 与 `reason`。

分类提示词应显式定义 `unknown` 类别，鼓励模型在信息不足时如实降级输出低置信度，从而将不确定请求安全导流至默认澄清分支。

### 5.2 分类路由与提示词隔离组装

通过 `RunnablePassthrough.assign` 写入结构化分类结果，再以 `|` 管道对接 `RunnableBranch`，各业务分支仅维护自身提示词与解析器，彼此完全隔离。

```python
from typing import Literal
from pydantic import BaseModel, Field
from langchain_core.runnables import RunnableBranch, RunnablePassthrough

class Decision(BaseModel):
    intent: Literal["code", "sql", "unknown"]
    score: float = Field(ge=0.0, le=1.0)

def classify(d: dict) -> Decision:
    q = d.get("question", "").lower()
    if "select" in q:
        return Decision(intent="sql", score=0.91)
    if "python" in q:
        return Decision(intent="code", score=0.88)
    return Decision(intent="unknown", score=0.35)

hit = lambda d, k: d["dec"].intent == k and d["dec"].score >= 0.7
pipe = RunnablePassthrough.assign(dec=classify) | RunnableBranch(
    (lambda d: hit(d, "sql"), lambda d: "SQL子链"),
    (lambda d: hit(d, "code"), lambda d: "代码子链"),
    lambda d: "默认兜底",
)
```

上述示例用确定性函数模拟结构化分类契约；接入真实模型时，只需将 `classify` 替换为 `prompt | llm.with_structured_output(Decision)`，下游路由拓扑无需改动。

### 5.3 路由规则配置化外置方案

当分支增多且阈值需按版本微调时，可将路由优先级与置信度门槛外置为 YAML 配置，在启动或热加载阶段按 `priority` 升序动态装配 `RunnableBranch`。

```yaml
routing_policy:
  version: "1.2"
  default_branch: "general_clarification"
  global_timeout_ms: 8000
  branches:
    - name: "security_block"
      priority: 1
      match_type: "keyword_rule"
      min_confidence: 1.0
      target_chain: "policy_refusal_chain"
    - name: "sql_analytics"
      priority: 2
      match_type: "llm_intent"
      intent_label: "sql"
      min_confidence: 0.75
      target_chain: "sql_expert_chain"
    - name: "code_assistant"
      priority: 3
      match_type: "llm_intent"
      intent_label: "code"
      min_confidence: 0.70
      target_chain: "code_expert_chain"
```

外置策略使开发、预发与生产环境可独立调节兜底灵敏度，避免因修改阈值频繁重新发版。

## 六、路由与动态函数及图编排对比

在 LangChain 生态中，条件分发并非只有 `RunnableBranch` 一种实现路径。面对不同复杂度的业务需求，开发者需要在 `RunnableBranch`、`RunnableLambda` 动态路由函数、`ConfigurableAlternatives` 与 LangGraph 条件边之间做出合理取舍。

### 6.1 三种条件路由方案横向对比

官方维护文档曾指出，对于高度灵活的自定义路由逻辑，直接返回目标子链的 `RunnableLambda` 往往比 `RunnableBranch` 更易于调试与类型标注；而在需要多轮状态回环的智能体场景下，LangGraph 则具备不可替代的优势。

| 对比维度 | `RunnableBranch` | `RunnableLambda` 动态返回子链 | `ConfigurableAlternatives` | LangGraph `add_conditional_edges` |
| --- | --- | --- | --- | --- |
| 路由表达范式 | 声明式二元组列表加必选默认分支 | 命令式 Python 函数（`if/elif` 或字典查表） | 运行期 `configurable` 参数静态切换 | 有向状态图与显式条件边映射 |
| 匹配时间复杂度 | $O(k)$ 顺序短路遍历 | 支持 $O(1)$ 哈希字典映射查找 | $O(1)$ 键名直接查表 | $O(1)$ 边路由表查表 |
| 默认兜底机制 | 构造期强制校验，缺失即报错 | 依赖开发者手动编写 `else` / `.get()` | 依赖主实例作为默认实现 | 需在路由函数与边映射中显式定义终态 |
| 循环与重试支持 | 不支持（严格单向有向无环管道） | 仅支持局部函数内重试，无图状态持久化 | 不支持循环 | 原生支持多轮循环、检查点与人工介入 |
| 适用场景边界 | 中小型固定多路分支、声明式配置生成 | 复杂业务判断、高频字典分发、易单测场景 | A/B 实验、多租户模型/提示词版本切换 | 多智能体协作、自省修正与长周期工作流 |

从工程选型角度出发，如果分支数量适中（例如 2 至 8 条）、强调强制默认兜底且希望路由结构可被静态遍历与序列化展示，`RunnableBranch` 具有直观清晰的声明优势。

反之，若分支数量达到数十个且均按精确枚举值分发，利用 `RunnableLambda` 配合字典映射 `BRANCH_MAP.get(intent, default_chain)` 不仅时间复杂度降至 $O(1)$，而且静态类型检查器（如 mypy/pyright）的推导体验也更加友好。

### 6.2 复杂循环状态下的演进边界

`RunnableBranch` 严格遵循单次前向分发语义，一旦选定子链并产出结果，链路便直接向后推进，无法将子链的执行失败或低质量输出再次回流至上游分类器重新决策。

当业务出现以下特征时，即标志着已触及 LCEL 条件路由的架构边界，应平滑迁移至 LangGraph `StateGraph`：

- 子链执行结果需要经过质量评估节点校验，未达标时须携带修正意见回退至其他分支重跑；
- 单次用户请求包含复合意图，需要跨多个工具节点动态循环调用并持续累积中间状态；
- 兜底分支需要挂起当前会话，等待外部审批或用户补充输入后再从断点恢复执行。

在早期阶段将各个业务子链独立封装为标准 `Runnable`，不仅适配 `RunnableBranch`，后续迁移至 LangGraph 节点时也能直接复用，避免推倒重来。

## 七、并发异步流式输出与延迟推导

在高并发在线服务中，条件路由层的异步兼容性、流式首字延迟（TTFT）特征以及批量并发控制直接影响用户体验与系统吞吐上限。

### 7.1 异步调用与流式事件透传机制

`RunnableBranch` 完整支持异步与流式协议：调用 `ainvoke` 时自动非阻塞求值异步谓词；调用 `stream` / `astream` 时先完成路由判定，再将流式生成器无缝桥接至目标分支，保持逐 Token 输出。

若在 `RunnableLambda` 中误调用 `selected_chain.invoke(x)` 而非直接返回子链对象，流式通道会退化为整段返回；`RunnableBranch` 由框架自动代理流式调用，可规避此类失误。

```python
import asyncio
from langchain_core.runnables import RunnableBranch, RunnableLambda, RunnableConfig

async def astream_code(d: dict):
    for chunk in ["def ", "solve():\n", "    return True"]:
        await asyncio.sleep(0.01)
        yield chunk

router = RunnableBranch(
    (lambda d: d.get("intent") == "code", RunnableLambda(astream_code)),
    RunnableLambda(lambda d: "默认兜底输出"),
)

async def main():
    async for tok in router.astream({"intent": "code"}):
        print(tok, end="", flush=True)
    res = await router.abatch([{"intent": "code"}, {"intent": "other"}], RunnableConfig(max_concurrency=4))
    print("\n批量:", res)

asyncio.run(main())
```

上述代码展示了 `astream` 增量消费与 `abatch` 配合 `max_concurrency=4` 进行批量并发限流的标准写法。

### 7.2 路由开销与端到端延迟推导

引入前置分类器与 `RunnableBranch` 会增加一次路由判定开销，但同时又能通过精准分流降低下游模型成本与无效上下文长度。以下采用明确标注的**假设输入（仅用于公式推导演示）**量化单层路由与混合预过滤路由的首字延迟差异。

假设某在线问答系统的各阶段耗时参数如下（全部为假设输入）：

- 本地规则谓词评估耗时 $T_{\text{rule}} = 0.5\text{ ms}$；
- 轻量 LLM 意图分类器单次完整响应耗时 $T_{\text{cls}} = 280\text{ ms}$；
- 命中目标专业子链后的模型首字延迟 $T_{\text{ttft}} = 420\text{ ms}$；
- 在全部请求中，能够被本地确定性规则直接拦截分流的占比为 $p = 0.4$（40%）。

若所有请求一律先经 LLM 分类器再进入 `RunnableBranch`，任意请求的预期首字延迟为：

$$\text{TTFT}_{\text{llm\_only}} = T_{\text{cls}} + T_{\text{ttft}} = 280 + 420 = 700\text{ ms}$$

若在 `RunnableBranch` 外层或前置分支引入规则短路预过滤（仅对未命中本地规则的 $1 - p = 0.6$ 流量调用 LLM 分类器），则预期平均首字延迟推导为：

$$\text{TTFT}_{\text{hybrid}} = p \cdot (T_{\text{rule}} + T_{\text{ttft}}) + (1 - p) \cdot (T_{\text{cls}} + T_{\text{ttft}})$$

代入上述假设输入计算可得：

$$\text{TTFT}_{\text{hybrid}} = 0.4 \times 420.5 + 0.6 \times 700 = 168.2 + 420.0 = 588.2\text{ ms}$$

由此可见，在该假设输入条件下，将高确定性规则短路前置，不仅使平均首字延迟下降约 111.8 ms（降幅约 16.0%），还能直接削减 40% 的分类模型调用量。实际工程部署前，应结合业务真实流量占比与模型延迟分布重新代入公式评估收益。

### 7.3 并发批量分发与资源隔离

批量路由异构请求时，顶层 `max_concurrency` 仅限制总并发，无法防止慢速分支（如 SQL 查询）瞬间打满数据库连接池。建议在重型分支内叠加 `asyncio.Semaphore` 与 `with_retry` 退避策略，实现分支级舱壁隔离。

## 八、路由可观测性排障与上线清单

条件路由投入生产运行后，若缺乏细粒度埋点与回调追踪，排障人员将难以快速区分究竟是分类误判、阈值过严还是下游子链本身异常。

### 8.1 回调标签与链路追踪配置

建议为各子链及默认分支绑定 `with_config(run_name=..., tags=...)`，按名称聚合调用量、P95 延迟与兜底占比，并借助 `BaseCallbackHandler` 记录路由前后的 `intent` 与 `confidence` 快照。

本地与 CI 阶段可结合 `FakeListChatModel` 执行确定性单测与离线回归，验证追踪上报与默认分支触发边界。

```bash
export LANGCHAIN_TRACING_V2=true
export LANGCHAIN_PROJECT="lcel-branch-routing-ci"
pytest tests/test_branch_routing.py -v --tb=short
python -m scripts.eval_router_dryrun \
  --policy configs/routing_policy.yaml \
  --dataset tests/fixtures/routing_samples.jsonl \
  --max-concurrency 4
```

将上述命令接入 CI 后，每次调整提示词、阈值或路由优先级均可自动校验核心意图覆盖率。

### 8.2 常见路由失效场景排查表

下表汇总了 `RunnableBranch` 在开发与线上运行中最易出现的典型异常模式，供故障定界时逐项核对。

| 异常现象 | 典型根因分析 | 排查定位手段 | 标准修复策略 |
| --- | --- | --- | --- |
| 所有请求全部落入默认兜底分支 | 分类器输出含多余空白/大小写不符，或置信度字段类型非浮点 | 打印进入路由前的原始字典与各谓词布尔返回值 | 统一使用 `.strip().lower()` 归一化，并以 Pydantic 强校验分类输出 |
| 命中分支后抛出 `KeyError` | 上游链路直接返回分类标签字符串，丢弃了原始问题字典 | 检查管道上游是否误用直接映射替代字段追加 | 改用 `RunnablePassthrough.assign(...)` 保留完整上下文键名 |
| 前端流式输出退化为整段卡顿 | 在条件或子链包装 `RunnableLambda` 中手动调用了 `.invoke()` | 使用 `astream_events` 观察事件时间戳是否集中爆发 | 保持纯 `Runnable` 组合，或让异步生成器函数通过 `yield` 产出片段 |
| 非法输入直接崩溃而非走默认分支 | 某个前置谓词内部未做空值防护，触发 `AttributeError` 等异常 | 查看异常堆栈确认抛出点位于 `condition` 还是 `branch` | 为所有谓词添加类型与空值兜底，确保异常结构收敛为 `False` |
| 高优先级意图被误分至通用分支 | 宽泛条件排在精细条件之前，触发短路匹配屏蔽后续规则 | 核对 `RunnableBranch` 构造参数的二元组声明顺序 | 按“精确规则优先、宽泛语义靠后、默认兜底置底”原则重排并加单测 |

### 8.3 技术要点总结与上线清单

综合前文架构解析与工程实践，围绕 `RunnableBranch` 构建生产级条件路由的核心技术要点可归纳如下：

- **声明式短路语义**：按注册顺序线性求值，首次命中即短路执行目标分支，规则顺序决定最终优先级；
- **全量上下文透传**：条件谓词返回值仅用于布尔决策，结合 `RunnablePassthrough.assign` 可在附加路由元数据的同时无损透传原始输入；
- **双层容错保障**：以必选默认分支承接未知意图与低置信度输入，以内层 `with_fallbacks` 应对模型超时与限流异常；
- **混合分流优化**：优先通过低成本确定性规则拦截明确请求，再由结构化 LLM 分类器处理开放语义，平衡首字延迟与成本；
- **边界演进清晰**：单向多路分发适用 `RunnableBranch` 或字典型 `RunnableLambda`，涉及状态循环与多轮自省时迁移至 LangGraph。

在将基于 `RunnableBranch` 的路由链路投入生产环境前，建议逐项核验以下上线检查清单：

- [ ] **默认分支完备性**：确认末尾默认兜底分支已配置受控提示词与统一 JSON/文本响应结构，不存在裸模型无约束回复；
- [ ] **谓词防御测试**：针对空字典、`None`、超长文本、异常置信度类型编写单元测试，确保谓词绝不抛出未捕获异常；
- [ ] **优先级冲突回归**：对同时满足多条规则的边界样本执行断言测试，锁定短路命中顺序；
- [ ] **流式与异步验证**：通过 `astream` / `abatch` 验证选定分支具备真实逐 Token 透传能力，且已配置合理 `max_concurrency`；
- [ ] **监控与告警指标**：为每条分支配置独立 `run_name` 与标签，对默认兜底命中率突增及分类器延迟上升建立告警阈值；
- [ ] **降级演练开关**：确认模型超时与解析失败时能按预期切换至备用链，且路由策略配置支持快速回滚。
