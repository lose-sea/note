# LangGraph 图版本迁移实战：状态兼容与灰度

> 那个客服 Agent 已经连续跑了 4 个月，检查点表里躺了 210 万行数据。上周我只是把 `router` 节点改名成 `dispatcher`、给状态补了一个 `locale` 字段，灰度 11 分钟后，37 个在途会话全部抛 `KeyError`。
> 更难受的是回滚也不干净：旧图读到新检查点，直接进了死循环。这篇把那次事故的复盘，整理成一套可以重复执行的迁移流程。

先说一个反直觉的结论：LangGraph 的检查点不是"状态快照"，而是**按通道增量追加的日志**。你改图，本质上是改了通道的名字和数量，旧日志读不出来是必然的，不是偶发。

所以迁移的重点不在于"让新图兼容旧数据"，而在于"给数据打版本，按版本分流"。下面按我实际落地的顺序讲：先看清崩在哪里，再谈字段、节点、版本号、灰度、回滚和演练。

先把规模说清楚，因为它决定了后面每个取舍。我们这套 Agent 有 9 个节点、2 个子图，日均 4.2 万次调用，平均每个会话 7.3 轮。检查点表 210 万行、3.1 GB，最大的单线程存了 68 个检查点。

在这个体量下，"停机迁移"是不可接受的。所以整套方案的前提是：旧数据原地不动，新数据另起炉灶，中间靠版本号和一层的映射函数连接。

## 一、改图之后旧检查点为何崩

### 1.1 检查点是按通道存的

很多人以为 `graph.get_state(config)` 返回的是整份 state。其实它返回的是 `channel_values` 加一串 `pending_writes`，每个键就是一条通道。

编译图的时候，LangGraph 会按**节点名**和**状态 schema**生成通道列表。旧检查点里存的键，是你旧图那批节点名。

新图里没有 `router` 这个通道，反序列化时就缺键。缺键在 `TypedDict` 下不会自动补默认值，于是抛异常。

我在 0.3 上抓到的栈大致是这样，注意最后一行才是真正的原因：

```text
Traceback (most recent call last):
  File "app/graph.py", line 88, in resume
    state = graph.get_state(cfg).values
  File ".../langgraph/pregel/__init__.py", line 1412, in get_state
    values = channels_from_checkpoint(spec, chkpt)
  File ".../langgraph/channels/base.py", line 61, in from_checkpoint
    return self.FromRestored(loads(blob))
KeyError: 'dispatcher'
ValueError: Channel 'router' not found in state schema
```

### 1.2 一个真实的报错栈

把范围缩小到最小的复现：一张两节点的图，`router` 分流到 `answer`，用 `SqliteSaver` 持久化。

```python
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages

class AgentState(TypedDict):
    messages: Annotated[list, add_messages]
    user_id: str
    intent: str

def build_v1(checkpointer):
    g = StateGraph(AgentState)
    g.add_node("router", route_node)        # 旧名字
    g.add_node("answer", answer_node)
    g.set_entry_point("router")
    g.add_conditional_edges("router", pick, {"answer": "answer", "end": END})
    return g.compile(checkpointer=checkpointer)
```

这张图跑出来的检查点，`channel_values` 里同时有 `router` 和 `answer` 两个键。你把节点改名为 `dispatcher`，新图的通道变成 `dispatcher`，旧键就成了"孤儿"。

孤儿键不会报错，但**缺失的键会**。更麻烦的是它不一定在读取时报，有些后端把校验推迟到写入那一刻，于是故障点从"请求入口"漂移到"执行中间"，堆栈里全是框架内部帧。

我们第一次定位花了 40 分钟，就是因为日志里只有 `KeyError`，没有线程号和版本号。后来我在所有异常里补了 `thread_id` 和 `schema_version` 两个字段，同类问题的定位时间降到 3 分钟以内。

真正的故障面比想象中大：

| 改动类型 | 旧检查点表现 | 是否立刻报错 | 处理难度 |
| --- | --- | --- | --- |
| 节点改名 | 旧通道成孤儿，新通道缺键 | 是，`KeyError` | 中，需重映射 |
| 新增字段 | 反序列化缺键 | 是，取决于是否 `NotRequired` | 低，补默认值 |
| 删除字段 | 残留键被忽略或校验失败 | 否，延迟到下一次写入 | 中，需清理 |
| 改枚举值 | 路由函数返回未知目标 | 是，`InvalidUpdateError` | 高，需白名单 |
| 拆子图 | `checkpoint_ns` 变化 | 否，状态"消失" | 高，需重建线程 |

## 二、状态字段增删的兼容策略

### 2.1 新增字段必须带默认

加字段是最常见的改动，也是最容易被忽略的。`TypedDict` 里写 `locale: str`，旧检查点没有这个键，反序列化就炸。

正确做法是全部用 `NotRequired`，并且在加载后统一补默认值。别指望 `dataclass` 的 `default`，检查点反序列化不走构造器。

```python
from typing import TypedDict, Annotated, NotRequired
from langgraph.graph.message import add_messages

class AgentStateV2(TypedDict):
    messages: Annotated[list, add_messages]
    user_id: str
    intent: str
    locale: NotRequired[str]                 # 新增：允许缺省
    schema_version: NotRequired[int]
    trace: Annotated[list[str], lambda a, b: (a or []) + (b or [])]

DEFAULTS = {"locale": "zh-CN", "schema_version": 2, "trace": []}
```

注意 `trace` 用了自定义 reducer。reducer 要写成幂等且能接受 `None` 的形式，否则并发写入时 `None + list` 又是一次线上故障。

这里有个容易被忽略的细节：`add_messages` 本身是幂等的（按 `id` 去重），但你自己写的 reducer 通常不是。我们那版 `trace` 一开始写成 `a + b`，重试一次就多出一倍条目，监控图上直接出现尖刺。

我们线上那条规则是：**任何新增字段，必须同时提供 `NotRequired` 标注和 `DEFAULTS` 里的兜底值，两者缺一不可**。评审时只看这两点。

### 2.2 删除字段先降级再删

删字段比加字段危险得多，因为它是**静默失败**。旧检查点里残留 `legacy_hint`，新 schema 不认这个键，通常被丢掉，看起来没事。

问题是写入路径。有些 checkpoint 后端会把 `channel_values` 整体回写，残留键会在下一次 `put` 时被带上，然后在严格校验的节点里炸掉。

我的顺序是三步走，跨两个发布周期：

1. 第一个版本：字段标 `deprecated`，节点内部不再读取，但 schema 保留。
2. 第二个版本：加 `upcast` 时 `pop` 掉该键，观察 7 天无引用。
3. 第三个版本：从 schema 删除，同时清理存量检查点。

中间那个周期最关键。`pop` 要在 `upcast` 里做，而不是在节点里做，因为节点只处理"当前这一次执行"，它管不到历史检查点。

我们曾经图省事，在节点里 `state.pop("legacy_hint", None)`，结果新检查点干净了，老检查点照样脏，等到三个月后回滚才发现问题。

用表对比一下三种字段改动的风险，这张表我贴在团队 wiki 首页：

| 改动 | 建议窗口 | 必须做的事 | 回滚代价 |
| --- | --- | --- | --- |
| 新增字段 | 单次发布 | `NotRequired` + 默认值 | 极低，可原地回滚 |
| 重命名字段 | 两个周期 | 双写 + upcast 映射 | 中，需反查映射表 |
| 删除字段 | 三个周期 | 停读 → `pop` → 清库 | 高，需从备份恢复 |

## 三、节点重命名与路由映射

### 3.1 通道名等于节点名

这条是 LangGraph 的隐含契约，文档里不显眼，但决定了迁移成本。你给节点起名 `router`，通道就叫 `router`。

所以"重命名节点"在存储层等价于"删一个通道 + 加一个通道"。理解了这一点，很多奇怪现象就说得通了。

比如你把 `answer` 改成 `responder`，然后发现历史消息"少了一半"。不是消息丢了，是 `answer` 通道的 `messages` 还在，但新图只读 `responder`。

顺带提醒一句：`messages` 这类带 reducer 的通道，孤儿化之后不会自动合并。你必须在 `upcast` 里显式把它搬到新键上，否则模型看到的就是一份被截断的对话。

我们那 37 个报错会话里，有 11 个属于这一类：不报错，但回答明显跑偏。这类"软故障"比硬报错更难发现，只能靠影子回放比对。

### 3.2 路由返回值的白名单

条件边返回的目标必须存在于图中。改名之后，`pick()` 里硬编码的 `"answer"` 就变成了未知目标，报 `InvalidUpdateError`。

我的做法是把映射提到常量表，路由函数只返回逻辑名，编译时再翻译成物理节点名。这样改名只改一处。

```python
ROUTE_MAP = {"answer": "responder", "handoff": "human_handoff"}

def pick(state: AgentStateV2) -> str:
    logical = "handoff" if state.get("intent") == "complain" else "answer"
    return ROUTE_MAP.get(logical, "responder")   # 物理名集中在这里

def build_v2(checkpointer):
    g = StateGraph(AgentStateV2)
    g.add_node("dispatcher", route_node)
    g.add_node("responder", answer_node)
    g.add_node("human_handoff", handoff_node)
    g.set_entry_point("dispatcher")
    g.add_conditional_edges("dispatcher", pick,
                            {"responder": "responder",
                             "human_handoff": "human_handoff"})
    return g.compile(checkpointer=checkpointer)
```

顺带一个坑：`add_conditional_edges` 的第三个参数如果传了字典，返回值**不在字典里**会直接报错，不会走默认分支。所以 `ROUTE_MAP.get` 的兜底值必须和字典的键对齐。

还有一个更隐蔽的：子图的命名空间是 `父节点:子节点` 拼出来的。你把父节点从 `router` 改成 `dispatcher`，子图的历史状态会整体变成"另一个线程"，读出来是空的。

这种情况没有便宜的解法。要么重建线程（丢掉历史，重放最近 3 轮），要么写一段迁移脚本，按旧 `checkpoint_ns` 前缀批量改键。我们选了前者，因为子图状态本来就只保留最近 5 轮。

## 四、检查点版本号与迁移标记

### 4.1 把版本写进状态

没有版本号，你就无法判断一条检查点该由哪张图消费。这是我们第一次事故的根本原因：新旧检查点混在一张表里，谁也分不清。

从 v2 起，我在 state 里固定放 `schema_version`，并且要求**每次写入都带上**。读取时先看版本，再决定加载路径。

线程级元数据也要存一份，因为 state 里的版本只在成功反序列化之后才拿得到。我们在 `thread_meta` 表里冗余存一份，作为快速判定依据。

这份冗余必须和检查点写入在同一个事务里，否则会出现"元数据说 v2、检查点还是 v1"的错位。错位的后果是加载路径选错，然后报一个和根因完全无关的错。

判定顺序我固定为：先读 `thread_meta`，拿不到再退回读 `checkpoint` 里的 `schema_version`，两者都没有就按 v1 处理并打告警。宁可慢一点，也不要猜。

### 4.2 一次性的 upcaster

真正把旧数据搬过来的，是一个纯函数。它只做键重映射和默认值填充，不碰业务逻辑。

纯函数的好处是可测试、可重放、可回滚。我把 5 万条生产检查点导出成 fixture，单测里跑全量断言。

```python
RENAME = {"router": "dispatcher", "answer": "responder"}
DROP = {"legacy_hint", "retry_budget"}

def upcast(channel_values: dict, version: int) -> dict:
    if version >= 2:
        return channel_values
    out = {RENAME.get(k, k): v for k, v in channel_values.items()}
    out.setdefault("locale", "zh-CN")
    out.setdefault("schema_version", 2)
    out.setdefault("trace", [])
    for k in DROP:
        out.pop(k, None)          # v1 废弃字段，显式清理
    return out
```

`upcast` 必须幂等。同一条检查点跑两次，结果要完全一致，否则重试会把数据写坏。上面这段是幂等的，因为 `setdefault` 和 `pop` 都不会改变已有值。

反例很好构造：如果你写成 `out["retry_count"] = out.get("retry_count", 0) + 1`，那重试一次就多加一次，最终数据取决于跑了几遍。这类 bug 在测试环境永远复现不了，因为测试环境不重试。

我的做法是给 `upcast` 配一个属性测试：随机生成 200 份检查点，每份跑 3 次，断言三次结果字节级相等。这个测试 12 秒跑完，但拦下过两次真实回归。

## 五、双版本并行与灰度切流

### 5.1 两条图同时编译

灰度不是"发一个新版本"，而是"同时在线两张图，按线程分流"。这就要求两张图在同一个进程里都能编译。

我给每个版本一个独立模块，`build(checkpointer)` 签名统一，配置里声明权重。进程启动时全部编译一次，避免请求时才 import 造成抖动。

```yaml
graph:
  versions:
    v1: {module: app.graph_v1, weight: 0}
    v2: {module: app.graph_v2, weight: 100}
  cutover:
    enabled: true
    canary_pct: 5              # 先 5%
    step: [5, 20, 50, 100]
    min_samples: 200           # 每档至少 200 次调用
    rollback_on_error_rate: 0.02
  checkpointer:
    backend: postgres
    table: lg_checkpoints
    dual_write: true
```

`dual_write` 只对新线程生效。老线程不双写，因为两套通道名同时写会让检查点体积翻倍，而老线程迟早会被排空。

排空靠的是自然过期：我们把会话 TTL 设成 72 小时，超过就归档。按日均 4.2 万次调用算，72 小时后存量线程不到峰值的 4%，这时候再切 100% 几乎没有风险。

`min_samples: 200` 这个值不是拍脑袋。按 5% 灰度，200 次调用大约需要 40 分钟，足够覆盖一个完整的"咨询—追问—结束"周期。样本太少时，错误率的分母太小，一次失败就能把曲线拉到 50%。

### 5.2 按百分比切流

分流键用 `thread_id` 而不是 `user_id`。同一线程必须始终走同一张图，否则状态会被两个 schema 交替覆盖，那是数据损坏。

哈希取模比随机数好，因为它是确定性的：重放同样的请求，落点一致，方便排障。

具体实现是 `crc32(thread_id) % 100 < canary_pct`。别用 Python 内置的 `hash()`，它对字符串加了随机盐，进程重启后落点会变，等于每次发布都重新洗牌。

这个坑我们在另一个服务上踩过：灰度 20%，重启后同一批用户被分到不同版本，监控曲线出现两倍抖动，查了两天才发现是 `hash()` 的问题。

```mermaid
flowchart TD
    A[请求进入] --> B{读 thread_meta}
    B -->|version=1| C[编译 v1 图]
    B -->|version=2| D[编译 v2 图]
    C --> E[upcast 旧检查点]
    D --> F[直接加载]
    E --> G[执行]
    F --> G
    G --> H[写回带 schema_version 的检查点]
    H --> I{错误率 > 2%?}
    I -->|是| J[回滚 v1 并冻结线程]
    I -->|否| K[提升灰度比例]
```

每档灰度我盯四个指标，任何一个破线就停：

| 指标 | 计算方式 | 阈值 | 破线动作 |
| --- | --- | --- | --- |
| 恢复失败率 | `resume_error / resume_total` | > 0.5% | 立即回滚 |
| 首字节延迟 P99 | 图执行入口到首次产出 | > 1.8s | 暂停提量 |
| 检查点写入失败 | `put_error / put_total` | > 0.1% | 暂停提量 |
| 孤儿通道数 | 不在 schema 中的通道键 | > 0 | 冻结并排查 |

## 六、回滚时的检查点处理策略

### 6.1 只追加不覆盖

回滚能做，前提是**旧检查点从来没被覆盖过**。所以我在迁移设计里有一条硬规则：upcast 不写回原行，而是写新行，`thread_id` 加后缀 `-v2`。

代价是存储翻倍，收益是回滚只需要把流量切回去，一行数据都不用动。210 万行的表，多一份也就 3.2 GB，比事故恢复便宜太多。

原行保留 30 天，之后按 `schema_version` 批量归档到冷表。

归档脚本要按 `thread_id` 分批，每批 500 条，每批一个事务。千万别一条 `DELETE` 扫全表，210 万行的表锁一次就是分钟级，业务侧会直接超时。

存储余量我要求至少 2 倍。这个数字来自一次教训：回滚当天正好赶上磁盘到 91%，新检查点写不进去，回滚变成了"回滚 + 扩容"两个动作，恢复了 26 分钟。

### 6.2 阻断旧图读取新检查点

最隐蔽的故障是"回滚后旧图读到新检查点"。它不报错，而是把 `dispatcher` 当孤儿丢掉，然后从空状态重新开始跑。

表现是用户发现"客服忘了刚才说的话"。日志里干干净净，什么都查不到。

我在恢复入口加了版本闸门，只允许"图版本 ≥ 检查点版本"的组合通过：

```python
class VersionGate:
    def __init__(self, store):
        self.store = store

    def can_resume(self, thread_id: str, graph_version: int) -> bool:
        meta = self.store.get_thread_meta(thread_id)
        if meta.schema_version > graph_version:
            # 新检查点不能被旧图消费，冻结并转人工
            self.store.freeze(thread_id, reason="downgrade_blocked")
            return False
        return True
```

被冻结的线程不是丢弃，而是转人工队列。我们那 37 个会话最后就是这么捞回来的，平均补了 2 轮对话。

闸门必须放在恢复入口，而不是放在节点里。放在节点里意味着图已经开始执行、已经写了部分 `pending_writes`，这时候再拒绝，检查点就处于半写状态。

半写状态比报错更麻烦：它看起来能读，但下一次恢复会缺一步。我们的处理方式是给这类线程打 `suspect` 标记，禁止自动恢复，只允许人工重放。

## 七、迁移演练与压测的完整步骤

### 7.1 影子回放的对比口径

正式切流之前，一定要做影子回放：把最近 7 天的真实请求喂给 v2 图，**不写库**，只对比输出。

对比维度我只看三个：最终 intent 是否一致、`messages` 长度差是否在 1 以内、耗时是否劣化超过 20%。

不一致的样本全部落盘，人工看前 50 条。这一步帮我们提前发现了 6 个路由映射错误，全是改名漏改的。

影子回放的成本比想象中低。500 条样本、串行执行、每条平均 1.4 秒，12 分钟跑完。比起上线后回滚一次，这个投入几乎可以忽略。

但要注意：回放不能真的调用外部工具。我们在 `--dry-run` 下把所有 `tool` 节点替换成录制好的返回，否则会给真实工单系统发 500 条消息。这个开关做在配置里，不靠人记。

### 7.2 演练脚本与阈值

演练脚本我固化成四条命令，谁都能跑，避免"只有某个人会迁"的局面。

```bash
# 1) 只读盘点：多少线程还停在 v1
psql "$DSN" -c "select schema_version, count(*) from lg_checkpoints group by 1;"

# 2) 影子回放，不写库
python -m app.migrate replay --from v1 --to v2 --limit 500 --dry-run

# 3) 小批量 upcast 写回，带事务
python -m app.migrate upcast --thread-prefix cs --batch 200 --commit

# 4) 校验：v2 线程不应再有旧通道名
python -m app.migrate verify --forbid-channels router,answer
```

第 4 步是关键。很多人做完 upcast 就不管了，残留的旧通道键会一直在表里，直到某次写入触发校验失败。

巡检 SQL 我放在 Grafana 里，每 10 分钟跑一次，扫出"仍在 v1 格式且 24 小时内有活动"的线程：

```sql
SELECT thread_id,
       count(*)                                  AS ckpts,
       max(checkpoint_id)                        AS last_ckpt,
       max((checkpoint->>'ts'))::timestamptz     AS last_seen
FROM lg_checkpoints
WHERE schema_version IS DISTINCT FROM 2
  AND (checkpoint->>'ts')::timestamptz > now() - interval '24 hours'
GROUP BY thread_id
HAVING count(*) > 1
ORDER BY last_seen DESC
LIMIT 50;
```

`IS DISTINCT FROM` 而不是 `<>`，是因为早期有一批行 `schema_version` 是 `NULL`。用 `<>` 会漏掉它们，我们就漏过一次。

演练的验收标准我定得很死：影子回放一致率 ≥ 99.5%，upcast 幂等测试全绿，回滚演练一次成功，三条全过才允许提量。

演练频率是每个大版本一次，小改动只在预发环境跑第 1、2 步。判断"大版本"的标准很简单：只要动了节点名、状态字段或子图结构，就算大版本。

这套流程跑顺之后，一次完整迁移从 3 天压缩到 4 小时。真正花时间的不是执行，而是准备 fixture 和复核影子回放的差异样本。

## 八、六个坑与上线检查清单

### 8.1 六个高频坑的成因

下面这六条，是我们和另外两个团队踩过的合集，按踩到频率排序：

| # | 坑 | 现象 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 节点改名未映射 | `KeyError: 'xxx'` | 维护 `RENAME` 表并 upcast |
| 2 | 新增字段无默认 | 反序列化失败 | `NotRequired` + `DEFAULTS` |
| 3 | 回滚读新检查点 | 上下文"失忆" | 版本闸门 + 冻结线程 |
| 4 | 分流键用 user_id | 同线程跨 schema 抖动 | 一律用 `thread_id` 哈希 |
| 5 | upcast 非幂等 | 重试写坏数据 | 只用 `setdefault` / `pop` |
| 6 | 子图重命名 | 状态"消失" | 重建线程或迁移 `checkpoint_ns` |

第 6 条最容易被低估。子图的检查点命名空间是 `父节点:子节点` 拼出来的，任何一层改名，历史状态就彻底对不上，只能重建线程。

第 4 条则是我在另一个项目里栽的。用户换了设备，`user_id` 没变但走了不同分片，同一个线程被两张图交替写，最后检查点里两套通道名混在一起，修了整整一天。

第 5 条值得单独说一句：幂等不是"看起来对"，而是"跑 N 次结果一样"。判断标准只有测试，没有直觉。

这六条里，第 1、2 条属于"改图必踩"，第 3、4 条属于"回滚必踩"，第 5、6 条属于"上线后才踩"。按这个顺序做检查，能覆盖八成故障。

### 8.2 上线前检查清单

这张清单我做成 PR 模板的勾选项，不勾完不允许合入：

- [ ] state 里所有新增字段都是 `NotRequired`，且在 `DEFAULTS` 中有兜底值
- [ ] 节点改名已同步更新 `RENAME`、`ROUTE_MAP` 和条件边的目标字典
- [ ] `upcast` 有幂等单测，且用真实检查点 fixture 跑过全量
- [ ] `thread_meta` 冗余存了 `schema_version`，读取路径先查版本
- [ ] 恢复入口有版本闸门，降级时冻结线程并转人工，不静默重跑
- [ ] 灰度按 `thread_id` 哈希分流，四档提量，每档至少 200 次调用
- [ ] 巡检 SQL 已接入监控，`schema_version IS NULL` 的行也在统计内
- [ ] 回滚演练做过一次，确认旧检查点未被覆盖、存储余量 ≥ 2 倍
- [ ] 影子回放一致率 ≥ 99.5%，不一致样本已人工复核

最后说一句实话：图版本迁移的难点从来不是写代码，而是**承认旧数据不会自己变好**。你把 `upcast` 当成一次性的数据工程任务去做，而不是当成一个兼容层去糊，后面所有事都会顺。

反过来，如果你想着"反正 `TypedDict` 会忽略多余键"，那 37 个会话的 `KeyError` 迟早会再来一次。
