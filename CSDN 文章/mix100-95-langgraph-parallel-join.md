# LangGraph 并行分支与结果聚合实战：Send 与 reducer

> 并行链路真正难的不是"同时跑起来"，而是分支数在规划之前就是未知数、汇合点只有一次机会、状态字段选错一个 reducer 就静默丢数据。Send、reducer、超步语义、局部重试，这四件事必须一起想，缺一个就会在线上以最难排查的方式暴露。

## 一、动态扇出：静态边为什么不够

很多人的第一版并行图是这么画的：从 START 拉三条 `add_edge` 打到三个节点，再各自连到一个汇总节点。图能跑，演示也好看，但它把**分支数写死在了拓扑里**。

真实的调研、批处理任务不长这样。用户说"对比这三个方案的生态、性能和迁移成本"，规划器可能拆出 3 个子问题；换一个问题，同一张图要拆出 9 个。分支数在运行时才确定，而 `add_edge` 在编译期就固化了。

### 编译期就固定的代价

静态并行边有三个绕不过去的限制，而且都不是"多写几行代码"能弥补的：

- 分支数硬编码，多一路少一路都要改图、重新编译、重新测试；
- 同一个节点在一个超步里只能被调度一次，想跑 5 份同样的 worker 做不到；
- 每条分支收到的输入是同一份完整 state，无法给分支 A 派任务一、给分支 B 派任务二。

第三条最致命。并行分支的价值恰恰在于**每支拿到不同的输入**，静态边从机制上就给不了。

```python
# 分支数写死在拓扑里：想跑四路就得改图
g.add_edge("plan", "worker_a")
g.add_edge("plan", "worker_b")
g.add_edge("plan", "worker_c")
g.add_edge("worker_a", "join")
g.add_edge("worker_b", "join")
g.add_edge("worker_c", "join")
```

所以判断标准很简单：如果分支数来自"代码里写好的常量"，静态边够用；如果分支数来自"模型或配置在运行时算出来的数字"，就必须上动态扇出。

更现实的一点是维护成本。静态图每加一路分支，就要同步改拓扑、改测试、改监控面板里的分支列表；动态扇出的分支列表是数据，加一路只是规划器多吐一条，图本身不动。短期看静态图省事，长期看它把变化点从数据挪回了代码里。

还有一种变种很容易骗过自己：把三路任务塞进一个节点的 for 循环，看起来分支数可以变了。但它拿到的是串行执行，没有独立的 checkpoint，没有单分支的重试与进度，一个分支报错就把同批其他分支的结果一起丢了。这是把并行假象当成了并行。

| 写法 | 分支数 | 每支独立输入 | 同节点多实例 | 适用场景 |
|---|---|---|---|---|
| 静态并行边 | 编译期固定 | 否 | 否 | 固定两到三路，如摘要加关键词 |
| `Send` 动态扇出 | 运行时决定 | 是 | 是 | 子问题数不定的调研、批量处理 |
| 子图 map | 运行时决定 | 是 | 是 | 每支需要独立 checkpoint |

## 二、Send 分发与静态并行边的取舍

`Send(node, payload)` 是 LangGraph 给的动态扇出原语。它不写在 `add_node` 里，而是在**条件边函数**里被返回：一次返回一个列表，列表里每个元素就是一条调度指令，说明去哪个节点、带什么输入。

关键在于 payload 的含义。它不是主图的 state，而是**目标节点这一次运行的输入**。节点拿到的就是这份 payload，节点返回的增量再按 reducer 写回主 state。这个"一进一出"的分离，是动态扇出所有灵活性的来源。

```mermaid
flowchart TD
    A[START] --> B["plan 拆子问题"]
    B --> C{"扇出数截断"}
    C -->|Send| D1["worker s0"]
    C -->|Send| D2["worker s1"]
    C -->|Send| D3["worker sN"]
    D1 --> J["join 归一聚合"]
    D2 --> J
    D3 --> J
    J -->|可重试失败| R["route 重派"]
    R -->|Send 仅失败分支| D2
    J -->|全部完成| E[END]
```

图里那条从 route 回到 worker 的虚线箭头，是整张图里唯一容易被忽略的部分：它让"部分失败"变成了可控的第二次扇出，而不是整图重跑。

```python
from langgraph.graph import StateGraph, START, END
from langgraph.types import Send

def fan_out(state):
    subs = state["subs"][:MAX_FANOUT]
    return [Send("worker", {"sub": s, "root_id": state["root_id"]}) for s in subs]

g = StateGraph(ResearchState)
g.add_node("plan", plan)
g.add_node("worker", worker)
g.add_node("join", join)
g.add_edge(START, "plan")
g.add_conditional_edges("plan", fan_out, ["worker"])
g.add_edge("worker", "join")
g.add_edge("join", END)
graph = g.compile()
```

### Send 到底做了什么

它把"边"从静态声明变成了运行时的任务清单。函数返回 6 个 `Send`，运行时就在同一个超步里创建 6 个 worker 任务并发执行；返回 3 个就只跑 3 个。没有魔法，也没有隐式的线程池管理。

理解这一点之后，后面所有的坑都能自己推出来：既然分支是同一超步里的多个任务，那它们的完成顺序天然不定、它们的写回必须靠 reducer、它们的汇合靠超步屏障。换句话说，`Send` 只是开了口子，剩下三件事得你自己负责。

还有一个使用习惯上的差异：payload 里要什么就得显式带什么。worker 里需要租户 ID、根任务 ID 这类上下文时，必须在 Send 时就塞进去，不能指望从主 state 里读到——它拿到的是 payload，不是 state。很多"字段莫名丢失"的 bug 就出在这里。

## 三、状态 reducer 的合并语义与陷阱

多个任务在同一超步写同一个 key，框架必须知道怎么合并。默认行为是覆盖，两个任务同时写同一个 key 会直接抛 `InvalidUpdateError`。要让并行结果累加，就得在 state 字段上声明 reducer。

```python
import operator
from typing import Annotated, TypedDict

def merge_by_id(a: dict, b: dict) -> dict:      # 同 id 覆盖，天然去重
    return {**a, **b}

class ResearchState(TypedDict):
    root_id: str
    subs: list[dict]                            # 规划器单写，别挂 reducer
    results: Annotated[dict, merge_by_id]       # sub_id -> 结果
    errors: Annotated[dict, merge_by_id]
    usage: Annotated[dict, merge_by_id]
```

`Annotated[list, operator.add]` 是最常见的写法：每个分支返回 `{"results": [item]}`，合并时把列表拼起来。注意这里有个极易踩的点——**返回的必须是列表**。返回单个字典时，reducer 会尝试执行 `list + dict`，在第一次并行写回时就崩掉，而报错位置离真正的原因很远。

### 为什么字典加不起来

`operator.add` 调的是 `a + b`，而 `{"x": 1} + {"y": 2}` 在 Python 里是 `TypeError`。所以 `Annotated[dict, operator.add]` 必定在第一次并行写回时炸掉，没有任何例外。

换成 `operator.or_` 也不行：它是浅合并，第一层的 key 合并了，但嵌套字典会被整块替换，历史字段直接丢失。要按 id 做"最新覆盖"，只能自己写合并函数。

| reducer | 语义 | 隐患 |
|---|---|---|
| `operator.add` 加 list | 追加 | 重试会重复追加，长度无界 |
| `operator.add` 加 dict | 直接报错 | dict 不支持加号 |
| `operator.or_` 加 dict | 浅合并 | 嵌套字段被整块覆盖 |
| 自定义 `merge_by_id` | 按 id 覆盖 | 依赖稳定的 id |
| 不声明 reducer | 覆盖 | 并行写同 key 抛异常 |

结论很直接：需要"按分支去重"的状态，用 dict 加自定义合并；只有真正想保留全部历史时才用 list，而且要同步想好裁剪策略。

还有一层语义要想清楚：reducer 只负责"怎么合"，不负责"幂等"。同一个分支因为重试被跑了两遍，用 list 加 `operator.add` 就会得到两条内容相同的结果，下游会把它当成两个子问题来引用。这类重复不会报错，只会在最终报告的引用列表里多出一条莫名其妙的条目。

## 四、汇合节点与超步完成判定

几乎所有"并行图卡死"的问题，都源于对汇合的错误建模。常见写法是在 state 里放一个计数器，每个分支加一，加到 N 就往下走。这既多余，又会在重试场景下彻底错乱。

### 超步本身就是屏障

LangGraph 的执行模型是 Pregel 式的超步：第 k 步的所有任务全部结束后，第 k+1 步才开始。所以 `g.add_edge("worker", "join")` 里的 join，天然在**所有** worker 任务完成后才运行一次。

你要做的不是"检测全部完成"，而是**别让 join 等一个永远不会被调度的分支**：

- 某个分支有条件直接跳 END，join 永远等不到它，最后在 `recursion_limit` 处报错；
- 分支里用了 `interrupt` 等人审批，join 会一直挂着；
- 某个分支自己进了循环，超步永远不结束。

```python
def normalize(results):
    latest = {}
    for r in results:
        if r["attempt"] >= latest.get(r["id"], {}).get("attempt", -1):
            latest[r["id"]] = r
    return sorted(latest.values(), key=lambda r: r["idx"])

def join(state):
    rows = normalize(state["results"].values())
    return {"report": render(rows), "ok_count": len(rows),
            "fail_count": len(state["errors"])}
```

顺带说一个反直觉的现象：join 拿到的 results 未必按分支数排齐，也未必齐全，它只是一份"当前快照"。所以 join 内部必须先归一化再渲染，不能在渲染函数里假设下标对齐。

还有一个隐蔽的坑：join 里**不要回写带 reducer 的字段**。如果它顺手把 `usage` 原样返回，`merge_by_id` 会把累计值再合并一次，token 统计凭空翻倍。数字慢慢偏大、没人报错、排查极费时间，这类问题在并行图里非常典型。

## 五、分支失败后的局部补偿

默认情况下，一个分支抛异常会让整个图失败。前面五个分支跑出来的结果全部作废，重跑一次就是全量扇出，前面花的钱等于白花。

### 只重跑失败的分支

正确做法是**把异常降级成数据**：worker 内部 catch，返回一条 error 记录，让超步正常结束；join 之后用条件边判断，只对失败的分支重新 `Send`。

```python
def worker(payload):
    sub, at = payload["sub"], payload.get("attempt", 0)
    try:
        text = summarize(sub["q"])
        return {"results": {sub["id"]: {"idx": sub["idx"], "attempt": at, "text": text}}}
    except Exception as e:
        return {"errors": {sub["id"]: {"idx": sub["idx"], "attempt": at,
                                       "error": type(e).__name__}}}

def route(state):
    bad = [e for e in state["errors"].values() if e["attempt"] < MAX_ATTEMPT]
    if not bad:
        return END
    return [Send("worker", {"sub": SUBS[e["idx"]], "attempt": e["attempt"] + 1})
            for e in bad]
```

局部补偿的收益可以量化。八个分支里挂一个，全量重跑的代价是九次调用，局部重派的代价是一次；如果每支平均两秒，用户等待就从约十八秒降到两秒多。分支越多，差距越大。

代价也要认：局部重派多了一个超步，图的总步数增加，`recursion_limit` 要相应放宽。把上限设成刚好等于扇出步数的话，第一次重试就会撞墙。

这里有个语义细节必须想清楚：重试成功后，同一 id 的旧 error 记录仍留在 `errors` 里，因为 reducer 只是覆盖同名 key，不会删除。所以判断"最终是否失败"，要看**结果集里是否缺席**，不能只看 errors 非空。

| 失败策略 | 行为 | 代价 | 建议 |
|---|---|---|---|
| 默认抛出 | 全图失败 | 全量重跑 | 仅关键路径 |
| 节点 retry_policy | 单节点内部重试 | 无状态损失 | 适合瞬时抖动 |
| 降级成 error 加重派 | 只补失败分支 | 一次额外超步 | 生产首选 |
| 静默跳过 | 少数据也当成功 | 结果不可信 | 禁止使用 |

## 六、顺序不定的确定性聚合

并行任务的完成顺序不确定，append 出来的列表顺序也就不确定。这会引发一连串问题：同样输入，模型看到的分支顺序不同，最终报告就不同；单测偶发失败；线上问题永远复现不了。

### 排序键必须来自规划器

不要按完成时间排，也不要依赖字典的插入顺序——那恰好就是完成顺序。排序键必须在拆子问题时由规划器分配，比如给每个子问题一个 `idx`，一路带在 payload 里。

聚合函数往往还要顺手做两件事：按 `sub_id` 去重（重试会产生多条）、保留最新一次 attempt。做完这三步，输出才成为**输入的函数**，而不是时序的函数。

这也是可测试性的前提。如果一份报告的顺序取决于哪次网络请求先回来，你就无法写"同样的输入必须产出同样的输出"这类断言，只能退化成人工核对，回归测试的成本会迅速失控。

顺带提醒：多分支并发写日志时，日志行本身的顺序同样不可信。排查时要按 `idx` 和 `attempt` 排序，而不是按打印时间读，否则很容易得出"分支三先于分支一完成"这类误导性结论。

还有一类常见的不确定来自 prompt 拼装：把分支结果直接拼成字符串时，一旦某个分支缺失，分隔符和编号会一起错位，模型读到的结构就变了。先补齐占位、再统一渲染，比事后调试模型输出要省事得多。

确定性还有一个副作用：它让缓存变得可用。同样输入得到同样输出，你就可以对"问题 + 分支集合 + 版本号"做哈希，命中缓存时直接返回上次的报告，连模型都不用调。如果聚合顺序随机，这个缓存从一开始就不可能做对。

## 七、并发上限与预算闸门设计

六个分支不代表可以同时打六个外部请求。并发要限，预算也要限，而且要**在扇出之前**就限住，等到跑了一半再截断，钱已经花出去了。

### 扇出数先截断

规划器最容易失控：模型一兴奋就拆出二十个子问题。所以在 plan 之后、Send 之前加一道硬截断，超出的合并进最后一个分支，并在日志里留一条截断记录，便于回头调规划提示词。

```yaml
research:
  max_fanout: 8            # 硬截断，超出合并到末支
  concurrency: 4           # 同时运行的 worker 上限
  recursion_limit: 25      # 重试循环的总步数上限
  budget:
    tokens_per_branch: 1800
    total_tokens: 12000
    on_exceeded: shrink    # shrink | fail | ask
  retry:
    max_attempt: 2
    backoff_ms: [400, 1200]
```

`recursion_limit` 最常被忽略。重试路由写错时，图会在 worker 与 join 之间无限循环，只有这个上限能兜住，否则表现为进程占满 CPU、日志疯狂刷屏。

### 两层并发控制

图级别的 `max_concurrency` 管的是超步内任务的并发度；节点内部的 `asyncio.Semaphore` 管的是外部 API 的瞬时压力。两层都要有，因为它们约束的不是同一个对象：前者决定同时有多少个分支在跑逻辑，后者决定同时有多少个请求打到下游。

```python
SEM = asyncio.Semaphore(CFG["research"]["concurrency"])

async def worker(payload):
    async with SEM:                                  # 卡住外部 API 并发
        if budget.left() < CFG["research"]["budget"]["tokens_per_branch"]:
            raise BudgetExceeded(payload["sub"]["id"])
        out = await call_llm(payload["sub"]["q"])
    budget.spend(out.usage)
    return {"results": {payload["sub"]["id"]: {"idx": payload["sub"]["idx"],
                                               "text": out.text}}}
```

预算判断放在锁内、请求发出之前，这样超支时返回的是明确的错误，而不是"跑完才发现账单爆了"。

更实用的做法是先估算再扇出：用规划器给出的子问题数乘每支的 token 预估，算出总预算，超过阈值就在 plan 之后直接降级——少拆几支，或者把每支换成更便宜的模型。这个判断必须发生在扇出之前，事后拦截只能止损，不能省钱。

## 八、边跑边推：分支增量流式

扇出八个分支，用户要等最慢的那一个。体验上必须做到每完成一分支就推一条进度，而不是憋到 join 才吐出全文。这个差别在感知上非常大：前者是"在干活"，后者是"卡住了"。

### 让前端看到进度

`graph.stream(..., stream_mode="updates")` 会在节点完成时吐一块增量。用 `Send` 扇出时，同一超步的多个 worker 会一起出现在同一个 chunk 里，按节点名聚合，所以一次可能拿到三条分支结果，正好可以一次性推三条。

```python
for chunk in graph.stream(inputs, stream_mode="updates", config=limits):
    for node, upd in chunk.items():
        for key, row in (upd.get("results") or {}).items():
            ui.push({"type": "branch", "id": key, "text": row["text"]})
        if node == "join":
            ui.push({"type": "final", "text": upd["report"]})
```

注意别顺手切到 `values` 模式：那会每次推完整 state，八分支场景下单条消息就能到几十 KB，前端渲染反而是瓶颈。

进度条的分母要用**实际扇出数**，不是 `max_fanout`。用上限当分母时，只扇出三支的任务会永远停在 37%，用户以为卡住了。这个细节在演示里翻车率很高，却只要一行代码就能避免。

失败的分支也要推，而且要推成可见的失败。只推成功结果时，用户看到的是"跑了五条就没了"，不知道第六条是失败还是还在跑。把 `attempt` 和 `error` 一并推上去，前端才能显示"正在重试二分之一"这类具体状态。

| 模式 | 每次产出 | 体积 | 主要用途 |
|---|---|---|---|
| `values` | 完整 state | 大 | 调试、离线分析 |
| `updates` | 节点增量 | 小 | 进度推送 |
| `custom` | 节点内自写 | 可控 | token 级打字机 |

## 九、状态膨胀与滚动摘要压缩

八个分支、每支两千字，state 里就多了约一万六千字。它会被反复序列化进 checkpoint，被塞进 join 的 prompt，还会跟着每一次重试再复制一遍。并行图的成本增长往往不在模型调用，而在**状态搬运**。

### 只留摘要不留原文

两条原则足够解决大部分问题：

- 分支只往 state 写摘要加引用，原文放对象存储，state 里只留 id；
- 循环型图（重试、多轮）用 dict 加 `merge_by_id`，让状态有界；用 list 加 `operator.add` 的状态会随轮次线性增长。

外部存储那一层要注意生命周期：分支原文如果跟着 run_id 走，就得有一条清理策略，否则一年后对象存储里躺着一堆没人读的中间结果，成本比模型调用还高。实践里给中间结果挂 TTL 是最省心的选择。

join 之后再做一层摘要：先按 `idx` 分组压缩到三百字以内，再合成最终报告。这样 state 的峰值是"分支数 × 摘要长度"，可预估、可压测，不会随着问题变复杂而突然翻倍。

摘要一定丢信息，所以得给丢的那部分留退路：每个分支保留两到五条引用片段（原文片段加来源 id），完整原文只在需要核对时才按 id 回查。这样报告能被审阅者验证，而 state 里又不需要装下所有原文。

## 十、六个高频陷阱与上线清单

| 陷阱 | 症状 | 修法 |
|---|---|---|
| dict 配 `operator.add` | 首次并行写回报 TypeError | 自定义 `merge_by_id` |
| 分支绕过 join | 跑到 recursion_limit 才报错 | 所有分支边收敛到 join |
| Send 目标没有回边 | join 永不触发 | 检查每个目标节点是否有出边 |
| 追加型状态无上限 | checkpoint 持续变大 | 改 dict 去重或定期裁剪 |
| join 回写累计字段 | token 统计翻倍 | join 只写普通字段 |
| 按完成顺序聚合 | 输出不可复现 | 用规划器给的 `idx` 排序 |

一次完整的运行记录，至少要能回答三个问题：哪个分支慢、哪个分支重试了几次、钱花在了哪里。缺了这份记录，并行图就是个黑盒。

它还有第二个用途：当回归基线。把每次发布的 run 记录存下来，对比扇出数、重试率、join 耗时的分位数，如果重试率从百分之二跳到百分之十五，不必看日志也能判定是一次退化。并发系统的性能问题往往不表现为报错，而表现为分布形状变了。

```json
{"run_id": "r-8f21", "fanout": 6, "max_fanout": 8, "concurrency": 4,
 "branches": [
   {"id": "s0", "idx": 0, "attempt": 0, "ms": 1180, "ok": true},
   {"id": "s3", "idx": 3, "attempt": 1, "ms": 2740, "ok": true},
   {"id": "s5", "idx": 5, "attempt": 2, "ms": 900, "ok": false, "error": "Timeout"}
 ],
 "join_ms": 320, "tokens": {"in": 9120, "out": 2210}, "status": "partial"}
```

### 上线前的自检

- 单分支失败时，图是否仍能产出带 errors 的报告，而不是整图报错；
- 只扇出 1 个分支、扇出到上限，两种情况是否都不报错；
- 同一输入连跑五次，report 是否逐字节一致；
- `max_fanout` 被击穿时，日志里是否有截断记录；
- checkpoint 体积是否随轮次平稳，而非线性上涨；
- 重试路由是否在达到 `max_attempt` 后确定性地走向 END。

把这六条做成自动化断言，动态扇出才算真正上线，而不是"本地跑通了一次"。
