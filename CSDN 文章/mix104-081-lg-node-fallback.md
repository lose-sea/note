# LangGraph 异常兜底与降级图实战：节点级 Fallback 与熔断恢复

> 凌晨三点半，企业客服 Agent 集群的 504 告警突然炸屏：上游大模型网关一次 12 秒的抖动，拖垮了整条 LangGraph 执行链，用户会话全部白屏，单小时流失了 430 多笔工单。
> 复盘后我们发现，问题不在模型偶尔超时，而在整张图没有任何隔离边界：一个节点炸了，全局跟着重试、雪崩、耗尽连接池。这篇结合我们线上 180 天的治理实践，把节点级 Fallback、三态熔断器和检查点定向恢复拆透。

## 一、一次线上雪崩暴露的裸图风险

很多团队上线 LangGraph 的第一版都是“裸图”：节点里直接调大模型或业务 API，外层包一个 `try/except` 返回一句“系统繁忙”。小流量下很稳，一旦遇到上游抖动或限流，整套系统就会放大故障。

### 1.1 三点半的超时告警复盘

那次事故的诱因其实非常普通：主模型供应商某个可用区出现网络丢包，平均首字延迟从 900ms 飙到 11s，错误率涨到 34%。当时我们的图有 6 个串行节点，每个节点默认客户端超时 30s、内置重试 3 次。

结果最惨的请求在链路里卡了将近 110 秒才报错。更糟的是，前端 15s 超时后用户反复刷新，QPS 在 8 分钟内从 42 翻倍到 96，直接把 Redis 连接池和 Celery Worker 全部占满。

事后拉出追踪日志看，真正依赖主模型深度推理的节点其实只有 2 个。其余像意图分类、摘要压缩、格式校验这些轻节点，用小模型或规则兜底完全能扛过去，根本没必要陪着一起死。

### 1.2 为何单靠全局重试不够

不少人第一反应是在入口给 `graph.invoke()` 外面套一个指数退避重试。但在多节点图里，全局重试往往是毒药：它既不区分故障类型，也不知道前面的节点是否已经产生过写入副作用。

假设你的图在节点 2 已经给用户创建了售后草稿，节点 4 调模型返回了 429 限流。如果直接重跑整张图，轻则多花 3 倍 Token 费用，重则重复建单、重复发短信通知。

另外，同步全局重试还会锁死工作线程，让本来只影响 20% 节点的局部异常扩散成 100% 服务不可用。工程上正确的姿势只有一条：把容错下沉到节点边界，用状态驱动降级，用熔断切断级联雪崩。

## 二、兜底降级图的分层拓扑与状态设计

设计容错图之前，我习惯先画清四条边界：重试边界、节点替换边界、服务熔断边界和最终兜底边界。只有分层明确，排查线上告警时才能一眼看出请求究竟在哪一层被接住了。

### 2.1 四层容错路由总览

我们把每张生产图都改造成“主路径 + 局部备选 + 轻量子图 + 人工/静态兜底”的四层结构。正常情况下流量走主模型与完整工具链；局部异常时尽量在当前节点内消化，避免惊动整张图。

```mermaid
flowchart TD
    A[入口请求] --> B{熔断状态检查}
    B -->|OPEN| F[轻量子图降级]
    B -->|CLOSED/HALF_OPEN| C[主节点执行]
    C -->|成功| D[写入正常状态]
    C -->|可重试异常| R[退避重试 1-2 次]
    R -->|仍失败| E[节点级 Fallback]
    E -->|备模型成功| D
    E -->|全部失败| F
    F --> G[规则/模板兜底输出]
    D --> H[下一节点或结束]
    G --> H
```

这张图的关键在于“早失败、早分流”。当某下游的熔断器处于 `OPEN` 状态时，请求根本不会再打向慢接口，而是直接在毫秒级切入轻量子图，把 P99 延迟死死锁在 1.8 秒以内。

### 2.2 状态契约与降级元数据

在 LangGraph 里，节点之间靠 `State` 传递信息。如果节点异常被吞掉后只返回一个字符串，下游节点根本不知道刚才发生过降级，更无法决定要不要减少工具调用或加上“结果来自简化模式”的提示。

因此，我们在所有业务图的公共基类里强约束了四个容错字段：`degrade_level`（0 正常、1 备选模型、2 轻量子图、3 静态兜底）、`error_trace`（脱敏异常轨迹）、`attempt_map`（各节点尝试次数）和 `skip_nodes`（本次运行需跳过的可选节点）。

```python
from enum import Enum
from typing import Annotated, TypedDict
import operator

class ErrorClass(str, Enum):
    RETRYABLE = "retryable"      # 超时、429、临时 5xx
    NON_RETRY = "non_retry"      # 鉴权失败、参数非法
    PARSE_ERR = "parse_err"      # 结构化输出解析失败
    BUDGET_OUT = "budget_out"    # 单次调用成本超预算

class FallbackState(TypedDict, total=False):
    query: str
    answer: str
    degrade_level: int
    route_reason: str
    error_trace: Annotated[list[dict], operator.add]
    attempt_map: dict[str, int]
    idempotency_key: str
```

这里专门用 `Annotated[list[dict], operator.add]` 做异常轨迹的累加归约，避免并行分支互相覆盖日志。同时保留 `idempotency_key`，让任何带副作用的工具节点在重试前都能先查重。

### 2.3 异常分类与恢复矩阵

不是所有异常都值得重试。我见过有团队把 `401 Invalid API Key` 和 `400 Context Length Exceeded` 也放进重试队列，白白浪费几十秒还刷爆了日志盘。上线前必须把常见异常分成可重试、可修复、需降级和需直报四档。

| 异常类型 | 典型信号 | 是否节点重试 | 推荐兜底动作 | 是否计入熔断失败 |
| :--- | :--- | :--- | :--- | :--- |
| 网络/读取超时 | `TimeoutError`、`504` | 是（最多 1 次） | 切备选模型或缩短上下文 | 是 |
| 平台限流 | HTTP `429`、`rate_limit` | 是（按 `Retry-After`） | 切异构厂商备选模型 | 是 |
| 上游服务抖动 | HTTP `500/502/503` | 是（抖动退避） | 连续 2 次失败则走轻量子图 | 是 |
| 结构化解析失败 | `ValidationError` | 否（改用修复提示） | 降级为自由文本+正则抽取 | 否 |
| 上下文超长 | HTTP `400` token 超限 | 否 | 触发裁剪节点缩至 60% | 否 |
| 鉴权/配额耗尽 | HTTP `401/403`、余额 0 | 否 | 立即切备选厂商并 P0 告警 | 是（长冷却） |
| 业务逻辑校验错 | 自定义业务异常 | 否 | 直接返回友好说明与工单入口 | 否 |

这张表最容易被忽略的是最后一列。像参数错误、用户输错格式、解析失败这类问题并不代表下游服务挂了，如果也计入熔断器，几个异常用户输入就能把全站主模型误熔断，这在生产环境非常致命。

## 三、节点级兜底与局部重试实现

理清状态和异常分类后，下一步是把容错逻辑封装成可复用的节点装饰器。不要在每个业务节点里复制粘贴 `try/except`，否则三个月后策略调整时根本改不过来。

### 3.1 包装器隔离异常边界

我们的做法是统一提供 `with_fallback` 包装器，它按固定顺序执行：先查熔断状态，再带超时执行主函数，遇到可重试异常做带随机抖动的短退避，耗尽次数后立刻切备选函数，并向状态里写回 `degrade_level` 和 `error_trace`。

```python
import random, time

def with_fallback(node, backup, cb, retries=1):
  def deco(fn):
    def wrap(s):
      if not cb.allow(node):
        return {**backup(s), "degrade_level": 2, "route_reason": f"{node}:open"}
      for i in range(retries + 1):
        try:
          out = fn(s)
          cb.ok(node)
          return out
        except Exception as e:
          cb.fail(node, e)
          if i < retries and is_retryable(e):
            time.sleep(0.3 * 2**i + random.uniform(0, 0.2))
            continue
          err = [{"n": node, "e": type(e).__name__}]
          return {**backup(s), "degrade_level": 1, "error_trace": err}
    return wrap
  return deco
```

实际工程里还要给 `primary_fn` 加上独立超时控制（比如 `asyncio.wait_for`），避免 SDK 内部连接挂死拖穿整个包装器。另外，退避时间一定要加 `random.uniform` 抖动，否则几百个并发请求会在同一毫秒再次砸向上游，形成二次惊群。

### 3.2 备选模型与快慢切换

选备选模型时，千万别用“同一家厂商的另一个地域”充数。上次某云平台全区网关故障时，同一家的备用模型照样全挂，真正救命的是跨厂商的异构备选池。

我们在 YAML 配置里按节点重要性拆开了策略：关键推理节点主备都用强模型（主选国产旗舰、备选另一家同级模型）；压缩、路由、改写等轻节点则直接配超快小模型，最后一级才退回规则模板。

```yaml
nodes:
  intent_router:
    timeout_ms: 1500
    max_retry: 1
    primary: "qwen-plus"
    fallback: "deepseek-chat"
    static_fallback: "keyword_rule_router"
    breaker: {window_s: 30, min_calls: 15, fail_rate: 0.5, cooldown_s: 45}
  rag_synthesizer:
    timeout_ms: 6000
    max_retry: 1
    primary: "deepseek-v3"
    fallback: "qwen-max"
    degrade_graph: "extractive_summary"
    breaker: {window_s: 60, min_calls: 10, fail_rate: 0.4, cooldown_s: 60}
```

把策略抽到 YAML 还有个实实在在的好处：遇到某家供应商公告维护时，运维改完配置热加载就能提前把流量切走，不用重新打包镜像发版，平均切流耗时从 12 分钟压缩到 20 秒以内。

### 3.3 幂等键防止重复副作用

凡是涉及写数据库、创建工单、发通知的工具节点，在包装器里重试之前必须先过幂等闸门。我们生成幂等键的规则很简单：`hash(thread_id + node_name + step_version)`，在 Redis 里写入 `SET key 1 NX EX 300`。

拿到锁再执行外部写入，完成后把返回值序列化存到 Redis；如果重试或重放进来发现状态是已完成，直接复用缓存结果并返回。这套机制上线半年后，重复工单率从万分之八降到了真正的零。

## 四、三态熔断器与半开探针恢复机制

只有节点级 Fallback 还不够。如果主模型已经彻底挂死，每次请求都先白等 6 秒超时再切备选，吞吐量依然会腰斩。熔断器的意义，就是帮系统学会“暂时死心”，在确认故障时跳过无效等待。

### 4.1 熔断状态机与阈值选取

经典三态熔断器包含关闭（`CLOSED`）、打开（`OPEN`）和半开（`HALF_OPEN`）三种状态。当滚动窗口内的请求数达到最小样本量且失败率越过阈值时，状态从 `CLOSED` 跳到 `OPEN`，后续请求在冷却期内直接走降级。

冷却期结束，状态切入 `HALF_OPEN`，只放行少量探测请求（比如 3 个）去试探主节点。如果探测全部成功，说明下游已恢复，熔断器复位回 `CLOSED`；只要有一次失败，就重新跳回 `OPEN` 并重置冷却计时。

下面这张参数对照表，是我们调优三个月后定下的各类型节点默认值，供你起步参考。

| 节点类型 | 单次超时 | 窗口时长 | 最小样本量 | 失败率阈值 | 冷却时间 | 半开探针数 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 意图路由节点 | 1.5s | 30s | 15 | 50% | 45s | 3 |
| 向量检索节点 | 1.2s | 30s | 20 | 40% | 30s | 5 |
| 核心生成节点 | 6.0s | 60s | 10 | 40% | 60s | 2 |
| 外部业务工具 | 3.0s | 60s | 10 | 35% | 90s | 2 |
| 合规审校节点 | 2.0s | 30s | 15 | 30% | 60s | 3 |

你会发现合规审校节点的失败率阈值最敏感（30%）。因为审校失败通常不能静默放行，越早切到“严格规则词典+人工复核队列”，线上风险越可控。

### 4.2 Redis 共享熔断计数

单进程内存里的熔断器在多副本部署时有个大坑：如果你开了 12 个 Pod，每个 Pod 都要自己攒够 10 次失败才熔断，上游已经挂得透透的，集群还得硬吃 120 次超时才能止血。

因此我们把熔断状态放进了 Redis，并用一段轻量 Lua 脚本保证“读状态、滑窗清理、计数、触发切换”的原子性，单次检查额外开销只有 0.4ms 左右。

```lua
-- KEYS[1]: cb:{node}:state, KEYS[2]: cb:{node}:ok, KEYS[3]: cb:{node}:err
-- ARGV[1]: now_ms, ARGV[2]: fail_rate, ARGV[3]: min_calls, ARGV[4]: cooldown_ms
local st = redis.call('GET', KEYS[1]) or 'CLOSED'
if st == 'OPEN' then
  local ttl = redis.call('PTTL', KEYS[1])
  if ttl > 0 then return 'OPEN' end
  redis.call('SET', KEYS[1], 'HALF_OPEN', 'PX', 15000)
  return 'HALF_OPEN'
end
local ok = tonumber(redis.call('GET', KEYS[2]) or '0')
local err = tonumber(redis.call('GET', KEYS[3]) or '0')
local total = ok + err
if total >= tonumber(ARGV[3]) and (err / total) >= tonumber(ARGV[2]) then
  redis.call('SET', KEYS[1], 'OPEN', 'PX', ARGV[4])
  return 'OPEN'
end
return st
```

如果 Redis 本身也抖动了怎么办？客户端一定要配置 `socket_timeout=0.05s` 并捕获异常，Redis 失联时默认退回到进程内本地熔断器继续兜底，千万不能因为保护组件挂了反而拖垮主业务。

### 4.3 半开流量控制与自动愈合

半开阶段最怕“恢复瞬间被洪峰再次打趴”。我们给 `HALF_OPEN` 单独加了一个 `INCR` 并发计数锁，限制同一秒最多只有 2 个真实请求作为探针去碰主节点，其余请求继续走备选或轻量子图。

同时我们设置了渐进式恢复：只有连续 3 个探针都在 80% 超时阈值以内成功返回，才真正切回 `CLOSED`。这样就算上游只是短暂回光返照、延迟依然偏高，系统也不会急着把全量流量压上去。

## 五、条件边降级路径与检查点回滚

节点级 Fallback 处理的是“单点替代”，但如果上游连续多个依赖同时不可用，比如向量库和主模型一起抖动，就需要靠 LangGraph 的条件边切到完全不同的子图拓扑。

### 5.1 条件边路由到轻量子图

LangGraph 的 `add_conditional_edges` 非常擅长表达降级分支。每次关键节点跑完后，路由函数不光看意图标签，还要检查 `state["degrade_level"]` 和全局剩余延迟预算 `remaining_budget_ms`。

一旦发现剩余预算不足 1500ms，或者 `degrade_level >= 2`，就立刻跳过多轮反思、重排和润色这些锦上添花的重节点，直接把控制权交给 `fast_answer` 轻量子图，保住核心回答不白屏。

```python
from langgraph.graph import StateGraph, END

def route_after_retrieve(state: FallbackState) -> str:
    if state.get("degrade_level", 0) >= 2:
        return "rule_summary"
    if state.get("budget_ms", 8000) < 1500:
        return "fast_answer"
    return "deep_synthesize"

g = StateGraph(FallbackState)
g.add_node("retrieve", retrieve_node)
g.add_node("deep_synthesize", deep_node)
g.add_node("fast_answer", fast_node)
g.add_node("rule_summary", rule_node)
g.add_conditional_edges("retrieve", route_after_retrieve, {
    "deep_synthesize": "deep_synthesize",
    "fast_answer": "fast_answer",
    "rule_summary": "rule_summary",
})
g.add_edge("deep_synthesize", END)
g.add_edge("fast_answer", END)
g.add_edge("rule_summary", END)
```

这里有个很实用的体验细节：降级后的回答要在输出里带一个结构化徽标（如 `mode: "simplified"`），让前端优雅地提示“当前咨询人数较多，已为您加速生成简版回复”，同时附上人工客服入口，用户的容忍度会高出不少。

### 5.2 检查点快照与定向重放

对于审批、数据分析报告这类耗时较长的异步图，用户并不希望因为最后一步格式渲染超时就前功尽弃。借助 LangGraph 的持久化 Checkpointer（生产建议 PostgreSQL 而非内存），每个节点执行完都会留下快照。

我们把恢复方式拆成三种，按场景各取所需：

| 恢复方式 | 适用场景 | 状态保留程度 | 额外成本 | 最大风险 |
| :--- | :--- | :--- | :--- | :--- |
| 整图重新执行 | 无状态短问答、耗时 <2s | 无保留 | 最高（可能重复调工具） | 产生重复写入副作用 |
| 定向检查点重放 | 长链路异步任务、后半段失败 | 保留上游全部产物 | 低（仅重跑失败节点） | 历史快照 Schema 变更不兼容 |
| 轻量子图降级 | 实时在线会话、上游雪崩 | 保留检索/已算字段 | 极低 | 回答深度与文风略下降 |

重放时一定要给状态字段做好版本兼容。给新加字段设定默认值，不要随手删改已有键名，否则旧检查点在恢复时会直接抛 `KeyError`，把本来能救回来的任务彻底报废。

## 六、容错指标观测、告警与故障演练

没有观测的降级就是盲飞。最危险的线上事故往往不是报错满天飞，而是系统“悄悄降级了三天”，回答质量一路滑坡，直到客户投诉才被人发现。

### 6.1 核心指标与告警阈值

每次触发 Fallback 或熔断状态切换，我们都会打印一条固定格式的结构化 JSON 事件，并同步上报 Prometheus 计数器与直方图。这样在 Grafana 上就能一眼看到每个节点的降级率趋势。

```json
{
  "ts": "2026-12-24T14:22:08Z",
  "trace_id": "tr_91f0a8c3",
  "thread_id": "th_55201",
  "node": "rag_synthesizer",
  "event": "node_fallback",
  "from_target": "deepseek-v3",
  "to_target": "qwen-max",
  "err_class": "retryable",
  "err_code": "http_429",
  "degrade_level": 1,
  "elapsed_ms": 1840
}
```

结合这些日志，我们在 PostgreSQL 的审计表里每天早晚各跑一次核查 SQL，统计各节点的降级占比与耗时分位值，及时揪出“慢性退化”的依赖。

```sql
SELECT
  node_name,
  COUNT(*) AS total_calls,
  ROUND(100.0 * SUM(CASE WHEN degrade_level > 0 THEN 1 ELSE 0 END) / COUNT(*), 2) AS fallback_pct,
  PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY elapsed_ms) AS p95_ms
FROM langgraph_node_audit
WHERE created_at >= NOW() - INTERVAL '1 hour'
GROUP BY node_name
HAVING SUM(CASE WHEN degrade_level > 0 THEN 1 ELSE 0 END) > 0
ORDER BY fallback_pct DESC;
```

告警阈值我们按“可感知而非骚扰”的原则定了四条底线，避开了每次偶发超时就半夜叫醒值班同事的毛病。

| 监控指标 | Warning 阈值（飞书群） | Critical 阈值（电话） | 持续窗口 | 排查第一动作 |
| :--- | :--- | :--- | :--- | :--- |
| 单节点 Fallback 率 | > 5% | > 20% | 3 分钟 | 检查主厂商延迟与 429 率 |
| 熔断器 `OPEN` 节点数 | >= 1 个非核心 | >= 1 个核心节点 | 立即 | 确认异构备选池配额余量 |
| 静态兜底占比（Level 3） | > 1% | > 5% | 5 分钟 | 核查是否主备双挂或 Redis 异常 |
| 端到端 P99 耗时 | > 6.5s | > 10s | 3 分钟 | 检查是否漏配超时或发生退避堆积 |

### 6.2 混沌演练注入与验收

兜底代码如果不真正演练过，大概率会在真出事那天给你一个惊喜。我们每月在预发环境跑一次故障注入，方法不需要太花哨，直接通过环境变量让测试网关返回 `429`、`504` 或延迟 10 秒，验证图的行为是否符合预期。

```bash
# 注入主模型 100% 返回 504，并发 20 请求验证熔断与降级 SLA
export CHAOS_NODE=rag_synthesizer
export CHAOS_MODE=http_504
export CHAOS_RATE=1.0

pytest tests/test_graph_fallback.py -k "circuit_open_and_recover" -v
hey -n 40 -c 10 -m POST -T "application/json" \
  -d '{"query":"退款进度怎么查"}' http://127.0.0.1:8000/v1/chat
```

验收标准卡得很死：前 10~15 次请求内必须完成熔断切换；熔断打开后的请求 P95 延迟必须低于 1.5s；关闭注入并在等待冷却期后，探针请求必须能自动把熔断器复位回 `CLOSED`，整个过程不能丢一条会话状态。

## 七、生产落地中的六个高频坑总结

过去半年我们在十多个 Agent 工作流里推广这套方案，踩了不少隐蔽但杀伤力极大的坑。下面把最容易中招的六个整理出来，上线前挨个对照能省好几次熬夜。

### 7.1 错误吞并导致静默失真

最隐蔽的问题不是崩溃，而是 `except Exception:` 把异常吞掉后返回一个空字典，图继续往下跑到结束，监控上显示 HTTP 200 成功率 100%，实际上给用户吐出了一段毫无根据的模板废话。

### 7.2 降级死循环与成本放大

另一个高频翻车点是“多层叠加重试”：SDK 自己重试 3 次，包装器又重试 2 次，外层网关再重试 2 次，一次抖动被乘成 18 次真实调用，不仅拖死连接池，月末账单还会多出一大截。

| 序号 | 高频坑名 | 线上典型症状 | 根因定位 | 根治方案 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 错误吞并静默降级 | 成功率 100% 但用户频频投诉答非所问 | 兜底函数没写 `degrade_level` 和告警日志 | 强制写回降级标记并监控 Level>=1 占比 |
| 2 | 多层重试风暴放大 | 上游刚抖 5 秒，下游流量直接翻 10 倍 | SDK、装饰器、网关三层各自配置重试 | 关掉 SDK 内置重试，只在节点包装器保留 1 次 |
| 3 | 非下游异常误熔断 | 几个坏输入把正常主模型切进 `OPEN` | 解析失败、400 超长也计入熔断错误数 | 严格按异常分类表，仅将网络/429/5xx 计入失败 |
| 4 | 同厂商伪异构兜底 | 切了备选模型依然 100% 超时 | 主备都在同一云厂商同一接入网关下 | 主备必须跨厂商或跨独立网络入口部署 |
| 5 | 重试引发重复副作用 | 用户收到两份相同工单或三条扣费通知 | 写操作工具节点重试前没做幂等校验 | 引入 `thread_id+node+step` 幂等锁与结果缓存 |
| 6 | 降级后未裁剪预算 | 切到备选后整体耗时仍超过网关超时 | 未跟踪剩余 `budget_ms`，下游继续跑重节点 | 入口初始化延迟预算，低于阈值直切轻量子图 |

排查时可以优先抓第 2 条和第 4 条，它们几乎占了我们复盘事故的六成以上。只要把 SDK 重试关掉、备选模型真正跨厂商配好，系统抗抖动能力立刻能上一个台阶。

## 八、上线前检查清单与分阶段灰度

容错体系不要一口气全量切流。我们通常按“先加观测只打标 → 灰度 10% 跑节点 Fallback → 预发演练熔断 → 全量开启自动恢复”的节奏推进，每一步稳定观察至少 48 小时。

下面是我们团队上线任何 LangGraph 生产图前必签的一份检查清单，覆盖状态设计、超时熔断、异构备选与演练验证。

| 分类 | 检查项 | 可执行验收标准 | 是否完成 |
| :--- | :--- | :--- | :--- |
| 状态契约 | 公共状态含 `degrade_level` 与 `error_trace` | 并行分支归约不覆盖，脱敏无用户隐私 | [ ] |
| 超时重试 | SDK 默认重试已关闭 | 全链路单节点最多重试 1 次且带随机抖动 | [ ] |
| 异常分类 | 熔断器只统计下游故障 | 单测验证 `400/ValidationError` 不触发熔断 | [ ] |
| 异构备选 | 核心节点主备跨厂商配置 | 断掉主厂商域名后备选节点 100% 接管 | [ ] |
| 共享熔断 | Redis 故障时能退回本地熔断 | 模拟 Redis 超时 50ms，主业务不受阻断 | [ ] |
| 幂等保护 | 所有写工具节点校验幂等键 | 连续重放同一节点 3 次，下游仅落库 1 条 | [ ] |
| 预算保护 | 条件边读取剩余 `budget_ms` | 预算低于 1.5s 自动跳过反思与深度润色 | [ ] |
| 观测告警 | 接入降级率与 `OPEN` 状态告警 | 演练触发后 3 分钟内收到结构化告警通知 | [ ] |
| 恢复演练 | 完成至少 1 次半开自动愈合测试 | 故障撤销后 2 个冷却周期内回到 `CLOSED` | [ ] |
| 兼容检查 | 检查点新字段均有默认值 | 回放旧版本快照不报 `KeyError` 异常 | [ ] |

回到开头那次三点半的雪崩：改造完这套节点级 Fallback 与三态熔断之后，两个月后另一家大模型厂商突发 25 分钟地域性故障。那晚的值班群只响了一条 Warning，自动切流在 18 秒内完成，99.4% 的用户会话零报错通过，P99 延迟稳在 2.9 秒以内——值班同事甚至没被电话叫醒。

对于工程化的 Agent 来说，真正的稳定性不是寄希望于上游永远不挂，而是把每一次异常都变成一张可预期、可观测、可恢复的确定路径。
