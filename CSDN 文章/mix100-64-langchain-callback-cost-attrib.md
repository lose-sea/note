# LangChain 回调与成本归因实战：按租户与工具拆分账单

> 财务把月度账单发过来时，你只能看到一个六位数总额。
> 但真正需要回答的是：哪个租户、哪条链路、哪个工具在花钱。
> 这篇把 LangChain 的回调钩子改造成计费探针，一路做到聚合 SQL 与预算告警。

## 一、一张月度账单为什么没用

月初看账单，很多团队的动作是一样的：打开云厂商后台，看到本月模型费用比上月涨了 40%，然后开始猜。

猜的过程通常很痛苦。“是不是新上线的摘要功能？”“是不是那个大客户在用？”“是不是重试把额度打爆了？”

**问题的根源不是账单不准，而是账单没有维度。** 一张总额数字，把所有租户、所有功能、所有模型混在一个桶里。

举一个真实的排查场景。某 SaaS 产品月账单 8,600 美元，环比涨了 3,200。团队先怀疑是自己新加的 Agent 工具调用太频繁。

花了两天才发现，是一个企业客户把批量导入脚本接进了聊天接口，单次请求触发 40 轮工具调用，而且全程走最贵的那个模型。

如果账单能按租户和工具拆开，这个结论一眼就能看出来，根本不需要两天。

| 账单粒度 | 能回答的问题 | 回答不了的问题 |
|---|---|---|
| 月度总额 | 这个月超预算了吗 | 谁超的 |
| 按模型 | 哪个模型最贵 | 哪个功能在用这个模型 |
| 按租户 | 哪个客户消耗高 | 客户在哪个步骤消耗高 |
| 按租户 + 工具 | 哪条链路在烧钱 | 为什么这条链路这么贵 |

### 1.1 三个必须回答的问题

任何成本归因系统，最终都要回答三个问题，缺一个就不算闭环。

第一是**谁**。租户 ID、业务线、环境，少一个就没法跟商务和财务对账。

第二是**哪一步**。一次请求里，查询改写、检索重排、主回答、摘要、标题生成，都在花不同的钱。

第三是**为什么贵**。是输入太长、输出太长、缓存没命中，还是重试打了三遍。

这三个问题对应三组不同字段，也对应三条不同的排查路径。

只统计总额的系统，三个问题一个都答不了，最后只能靠翻日志人工拼。

### 1.2 成本为什么天然分散

LangChain 应用的成本分散程度，往往超出开发者的预期。

一个“简单”的问答请求，内部可能包含：改写查询的小模型、重排结果的模型、主回答的大模型、生成标题的小模型，外加失败重试。

每一处调用都有独立的 token 用量、独立的单价、独立的计费口径。

更隐蔽的是重试和降级。主模型超时后切备用模型，两次调用都真实计费，但业务日志里往往只留了一条成功记录。

**如果计费探针挂在业务层而不是框架层，这类调用会全部漏掉。** 这正是选择回调钩子作为采集点的核心原因。

框架层能看到每一次真实的模型调用，业务层只能看到它愿意记录的那些。

## 二、回调钩子的分类与成本来源

LangChain 的回调系统把一次运行拆成一组事件，每个事件都带 `run_id` 与 `parent_run_id`。

这两个 ID 构成了成本归因的地基：它们让你能还原父子树，而不是只看到一堆平铺的调用。

回调大致分四类，覆盖链路、工具、模型与流式分片。真正跟钱相关的是模型类的结束事件。

| 钩子 | 触发时机 | 能拿到的关键信息 |
|---|---|---|
| `on_chain_start` | 链或图节点开始 | inputs、metadata、parent_run_id |
| `on_chain_end` | 链结束 | outputs、run_id |
| `on_tool_start` | 工具调用开始 | 工具名、入参、metadata |
| `on_tool_end` | 工具返回 | 输出、run_id |
| `on_chat_model_start` | 聊天模型开始 | messages、metadata |
| `on_llm_start` | 文本模型开始 | prompts、metadata |
| `on_llm_end` | 模型结束 | `LLMResult`（含用量） |
| `on_llm_new_token` | 流式分片 | 单个 token |

### 2.1 用量从哪里读

成本只在 `on_llm_end` 里读，因为只有那里能拿到 `LLMResult`。

`LLMResult` 里有两个位置可能有用量：`llm_output["token_usage"]` 和每条 generation 的 `message.usage_metadata`。

前者是早期字段，键名是 `prompt_tokens` / `completion_tokens`，各家集成实现并不统一。

后者是新版标准，键名是 `input_tokens` / `output_tokens`，还能带缓存与推理的明细。

一个最小可用的计费 handler 长这样：

```python
from langchain_core.callbacks import BaseCallbackHandler

class CostHandler(BaseCallbackHandler):
    def __init__(self, sink):
        self.sink, self.runs = sink, {}

    def on_chat_model_start(self, serialized, messages, *, run_id,
                            parent_run_id=None, metadata=None, **kw):
        self.runs[str(run_id)] = {
            "parent": str(parent_run_id) if parent_run_id else None,
            "meta": dict(metadata or {}),
        }

    def on_llm_end(self, response, *, run_id, **kw):
        info = self.runs.pop(str(run_id), {})
        self.sink.emit({
            "run_id": str(run_id),
            "parent_run_id": info.get("parent"),
            "meta": info.get("meta", {}),
            "usage": usage_of(response),
        })
```

三个动作值得单独说：开始钩子存 metadata 与 parent，结束钩子 `pop` 出来合并，`emit` 交给异步通道。

用 `pop` 而不是 `get`，是为了让字典随请求自然收缩；流式长连接里只增不减会一直吃内存。

`usage_of` 内部同样用 `or` 做兜底：`meta.get("input_tokens") or usage.get("prompt_tokens", 0)`。

用量为 0 时回退到另一个字段，通常更安全，不至于记成空值。

真正危险的是两个字段都缺失。这时不能默认记 0，而应写一条 `unknown` 事件并打点告警。

静默记 0 的系统，问题会在季度结算时集中爆发，那时候已经无法回溯。

### 2.2 结束钩子的元数据缺口

很多人第一次写 handler 时会这样想：在 `on_llm_end` 里读 `metadata["tenant_id"]` 不就行了？

实际签名里没有 `metadata`。开始类钩子（`on_llm_start`、`on_chat_model_start`、`on_tool_start`、`on_chain_start`）才会带。

结束类钩子只给 `run_id`、`parent_run_id`、`tags` 和响应对象。

**所以正确做法是：开始钩子把 metadata 和工具名存进按 `run_id` 索引的字典，结束钩子再取出来。**

这个字典是 handler 实例级的，而 handler 常被多个请求共享，并发安全必须考虑。

CPython 里对 dict 单键赋值是原子的，够用；但“读—改—写”复合操作不安全，别在里面做累加。

如果需要更严格，可以给每个请求生成独立 handler 实例，再挂到 config 的 `callbacks` 上。

## 三、租户与链路的上下文透传

租户信息不该靠函数参数一层层往下传，那样每个工具都得改签名，改漏一个就断链。

LangChain 提供了更合适的通道：`RunnableConfig` 的 `metadata`，它会随调用树自动向下传播。

```python
from langchain_core.runnables import RunnableConfig

def build_config(tenant_id: str, trace_id: str, feature: str) -> RunnableConfig:
    return {
        "metadata": {
            "tenant_id": tenant_id,
            "trace_id": trace_id,
            "feature": feature,
        },
        "tags": ["prod", feature],
        "run_name": "chat_root",
    }

answer = agent.invoke({"question": q}, config=build_config("acme", "tr_7c1e", "qa"))
```

只要根调用带上这份 config，链里的每个子步骤、每个工具、每次模型调用都会继承同一份 metadata。

这一点很关键：**你不需要改任何工具代码，就能让所有下游调用自动带上租户标签。**

### 3.1 metadata 的三个坑

第一个坑是覆盖。子调用如果自己传 `config={"metadata": {...}}`，可能把父级字段冲掉。

安全做法是子调用只补字段、不重建整个 dict，或者统一用一个小函数做合并。

第二个坑是位置不对。把租户塞进 `tags` 也能看到，但 `tags` 会拼接和继承，容易出现脏值。

`tags` 适合放“生产/灰度”“链名”这类可枚举维度，`metadata` 适合放各类 ID。

第三个坑是敏感信息。metadata 会出现在回调、日志和追踪系统里，不要把手机号、邮箱塞进去。

只放内部 ID，需要展示时回表查询，这是最省事的合规姿势。

### 3.2 归因缺失的双重校验

线上出现过 `tenant_id` 为空的事件，原因是某个入口用了 `ainvoke` 却没传 config。

这类问题靠代码评审很难拦住，只能靠数据校验。

做法很简单：handler 写事件前检查必填字段，缺失就落一条 `attribution_missing` 记录并打日志。

这条记录本身不进账单，但它的数量是一个很好的健康指标。

归因缺失率长期为 0，才说明探针真的覆盖了所有入口。

## 四、嵌套链路的成本上卷口径

一次请求的成本不是所有事件相加那么简单，因为父子事件会重叠。

如果一个链自己记 100，它下面两次模型调用各记 30 和 40，直接全表求和得到 170，而真实成本是 70。

**重复计算是成本归因最常见的事故，而且往往到月底对账才发现。**

| 口径 | 定义 | 用途 |
|---|---|---|
| self cost | 该 run 自身模型调用的成本 | 定位贵在哪一步 |
| rolled cost | 自身 + 所有后代的成本 | 回答“这条链路多少钱” |
| self time | 总耗时减去子 run 耗时 | 定位串行瓶颈 |

注意 token 和时间不一样。token 只在叶子（模型调用）上产生，链和工具本身不烧 token。

所以成本上卷只需做加法，而耗时上卷必须做减法，才能得到 self time。

下面是一个典型的三层结构，成本只标在叶子上：

```mermaid
flowchart TD
    A[chain chat_root] --> B[chain retrieve]
    A --> C[tool search_invoices]
    C --> D[llm 4o-mini 1.8k in]
    C --> E[llm 4o-mini 2.4k in]
    A --> F[llm summary]
    D --> G[cost 268]
    E --> H[cost 96]
    F --> I[cost 31]
```

按图算，`search_invoices` 的 rolled cost 是 364，整条 `chat_root` 是 395。

如果工具层也顺手记一条汇总事件，全表求和就会变成 759，翻倍且不易察觉。

### 4.1 上卷的实现方式

最省事的写法是从每个叶子往上爬，把成本累加到所有祖先。

```python
def rollup(events):
    parent = {e["run_id"]: e.get("parent_run_id") for e in events}
    rolled = {e["run_id"]: e["cost_micros"] for e in events}
    for e in events:
        p = parent.get(e["run_id"])
        while p:
            rolled[p] = rolled.get(p, 0) + e["cost_micros"]
            p = parent.get(p)
    return rolled
```

这段代码的前提是：`events` 里只有叶子事件，或者所有事件都已算过 self cost。

如果混着父事件，父事件既被自己加了 self、又被子事件加了 rolled，就会翻倍。

所以工程上更稳的做法是：**明细表只存叶子事件，父级成本在查询时用递归或应用层计算。**

存叶子还有一个好处：幂等。同一个 `run_id` 重复写入不会产生双倍成本。

### 4.2 深度与环的防护

生产数据里出现过 `parent_run_id` 指向自己的脏记录，原因是一次手工修数据。

如果没有防护，上面的 `while` 就是一个死循环，会直接把 worker 卡住。

加两行保护就够了：限制最大深度（比如 32 层），以及维护一个已访问集合。

链路深度超过 32 层本身也是信号，说明要么有递归 Agent，要么数据有问题。

## 五、工具内部调用模型的计价

工具会调模型，这是 Agent 时代成本失控的主要来源。

一个“搜索并总结”的工具，内部可能调两次模型：一次重写查询，一次压缩结果。

从回调树的视角看，这两次模型调用的 `parent_run_id` 指向工具，而不是主链。

所以归属规则很明确：**从叶子往上找，遇到的第一个 tool 类型的祖先，就是这个叶子所属的工具。**

找不到就归到 `__chain__`，表示这是主链直接产生的成本。

### 5.1 工具的归属规则

| 场景 | parent 链 | 归属结果 |
|---|---|---|
| 主链直接调模型 | llm → chain | `__chain__` |
| 工具内调一次模型 | llm → tool | 工具名 |
| 工具内套链再调模型 | llm → chain → tool | 工具名 |
| 工具调子 Agent | llm → agent → tool | 工具名 |
| 无 parent | llm | `__orphan__` |

`__orphan__` 的比例是一个很有用的指标，它升高通常意味着有入口绕过了统一的 config 构建。

实现上不需要写入时递归查找。`on_llm_end` 那一刻向上走一遍内存里的 run 字典就够了。

向上走时一定要带深度上限，否则脏数据会让查找变成死循环。

另外这个字典需要定期清理。流式长连接可能持续几分钟，不清会一直涨。

### 5.2 工具耗时的另一种价值

工具不仅产生 token 成本，还产生延迟成本。

一个工具调了 3 次模型、花了 9 秒，在成本表里它只是几百 micros，但在体验上它是主要瓶颈。

所以成本表里最好同时存 `latency_ms`（本节字段表从略），这样一张表能回答两类问题。

只存钱不存时间的表，排查“慢且贵”的链路时会很吃力。

## 六、缓存命中与推理加价差异

同样是 1,000 个输入 token，价格可能差 3 到 10 倍，取决于命中了什么。

主流厂商现在普遍区分几种输入：普通输入、缓存写入、缓存读取。

输出侧也在分化：普通输出和推理输出，后者通常按更高价计。

| token 类型 | 计费特点 | 常见价格关系 |
|---|---|---|
| 普通输入 | 全价 | 基准 1x |
| 缓存写入 | 略高于普通输入 | 1.1x ~ 1.25x |
| 缓存读取 | 大幅折扣 | 0.1x ~ 0.5x |
| 普通输出 | 全价且单价高 | 3x ~ 5x |
| 推理输出 | 通常与输出同价或更高 | 相对输出 1x ~ 2x |

如果只按 `total_tokens` 乘一个单价，缓存带来的折扣会被完全抹掉。

后果很直观：账单在降，系统算出来的成本不变，归因数据于是失去可信度。

更糟的是反向情况——推理输出被当成普通输出计，成本被低估，预算告警迟迟不触发。

### 6.1 三类 token 的价差

写价目表必须带版本号，并且要能回溯。

价格会变，历史数据不能被新价格重算，否则上个月的报表这个月就对不上。

所以每条成本事件都要带 `price_version`，价目表本身也要存档到仓库里。

一个实用的约定是：价目表按“生效日期”版本化，版本号里带日期。

计费时用事件发生时刻去匹配当时生效的版本，而不是用“当前版本”。

如果要按新价格重算做分析，必须和历史对账口径分开，两者混用会引发无休止的争论。

### 6.2 计价版本与生效时间

```yaml
version: "2026-12-01"
currency: USD
unit: per_1m_tokens
models:
  gpt-4o-mini:
    input: 0.15
    cached_input: 0.075
    output: 0.60
  claude-sonnet:
    input: 3.00
    cache_write: 3.75
    cache_read: 0.30
    output: 15.00
  o4-mini:
    input: 1.10
    cached_input: 0.275
    output: 4.40
    reasoning_output: 4.40
on_unknown_model: reject
```

`on_unknown_model: reject` 是有意为之：没登记价格的模型，宁可拒绝写入也不要按 0 记。

按 0 记的后果是静默漏账，而这种漏账通常在季度结算时才被发现。

价目未命中的正确姿势是：打一条告警，按该模型历史最高价做保守估算，并标记 `estimated=true`。

## 七、异步回调与非阻塞写入

回调执行在请求链路里，任何阻塞都会直接变成用户可感知的延迟。

如果在 `on_llm_end` 里同步写数据库，每次模型调用就多 2 到 5 毫秒，工具密集的链会放大成几十毫秒。

网络抖动时更糟，一次慢查询能把整个请求拖到超时。

**计费是旁路逻辑，绝不该影响主流程的成功率。**

正确姿势是：回调只做最小加工，把事件丢进有界队列，由后台 worker 批量落库。

```python
import asyncio, orjson

class AsyncCostSink:
    def __init__(self, queue, dropped):
        self.q, self.dropped = queue, dropped

    def emit(self, record):
        try:
            self.q.put_nowait(orjson.dumps(record))
        except asyncio.QueueFull:
            self.dropped["cost_dropped"] += 1

async def writer(q, insert_many, batch_size=200, flush_s=1.0):
    buf = []
    while True:
        try:
            buf.append(await asyncio.wait_for(q.get(), timeout=flush_s))
        except asyncio.TimeoutError:
            pass
        while len(buf) < batch_size and not q.empty():
            buf.append(q.get_nowait())
        if buf:
            await insert_many(buf)
            buf.clear()
```

队列必须有上限，满了就丢并计数。看起来反直觉，但这是对的。

无界队列在高峰期会把内存吃光，最后连主服务一起拖死；丢几条计费事件的损失远小于服务雪崩。

### 7.1 队列与批量落库

批量写入要控制单批大小。MySQL 单条 `INSERT` 行数太多会撞 `max_allowed_packet`，200 到 500 行比较稳。

落库失败要有重试，但重试必须幂等，靠 `event_id` 唯一约束兜底。

丢事件、写失败、重复写这三件事，都要有独立计数器，否则你无法判断报表的可信度。

进程退出时还要 flush 一次，用优雅关闭钩子把缓冲区刷完，否则每次发布都会丢一批尾巴数据。

## 八、成本明细表与聚合查询

表设计决定后面所有查询的难易。核心原则是：一行一个叶子模型调用。

不要把一次请求压成一行，那样工具级归因就没了；也不要存父级汇总，那样必然重复计数。

| 字段 | 类型 | 说明 |
|---|---|---|
| `event_id` | CHAR(36) | 幂等主键 |
| `occurred_at` | DATETIME(3) | UTC 时间 |
| `trace_id` | VARCHAR(64) | 一次请求 |
| `run_id` | VARCHAR(64) | 一次 run |
| `parent_run_id` | VARCHAR(64) | 归属用 |
| `tenant_id` | VARCHAR(32) | 对账维度 |
| `tool_name` | VARCHAR(64) | 工具维度 |
| `model` | VARCHAR(64) | 计价维度 |
| `prompt_tokens` | INT | 输入总量 |
| `cached_tokens` | INT | 命中缓存 |
| `output_tokens` | INT | 输出总量 |
| `reasoning_tokens` | INT | 推理输出 |
| `cost_micros` | BIGINT | 金额，微美元 |
| `price_version` | VARCHAR(16) | 口径版本 |

金额用整数 micros 存，不用 `FLOAT`，也不必用 `DECIMAL`。浮点累加有误差，整数永远可对账。

```sql
CREATE TABLE llm_cost_event (
  event_id        CHAR(36)    NOT NULL,
  occurred_at     DATETIME(3) NOT NULL,
  trace_id        VARCHAR(64) NOT NULL,
  run_id          VARCHAR(64) NOT NULL,
  parent_run_id   VARCHAR(64) NULL,
  tenant_id       VARCHAR(32) NOT NULL,
  tool_name       VARCHAR(64) NULL,
  model           VARCHAR(64) NOT NULL,
  prompt_tokens   INT         NOT NULL,
  cached_tokens   INT         NOT NULL DEFAULT 0,
  output_tokens   INT         NOT NULL,
  cost_micros     BIGINT      NOT NULL,
  price_version   VARCHAR(16) NOT NULL,
  PRIMARY KEY (event_id),
  KEY idx_tenant_time (tenant_id, occurred_at),
  KEY idx_trace (trace_id)
) ENGINE=InnoDB;
```

### 8.1 明细表字段设计

索引只需要两个：`(tenant_id, occurred_at)` 支撑按租户按日的范围扫描，`trace_id` 支撑单请求追查。

不要给 `model` 或 `tool_name` 建单列索引，它们区分度低，反而拖慢写入。

如果单表增长很快，按 `occurred_at` 做月度分区是最省事的水平扩展方式。

下面这条记录就是一行真实的落库内容，字段和上面完全对齐：

```json
{
  "event_id": "9f2c7a41-5d0e-4b3a-8f16-2c7e9d0a4b51",
  "occurred_at": "2026-12-10T09:12:41.318Z",
  "trace_id": "tr_7c1e",
  "run_id": "run_4b9a",
  "parent_run_id": "run_2f10",
  "tenant_id": "acme",
  "tool_name": "search_invoices",
  "model": "gpt-4o-mini",
  "prompt_tokens": 1820,
  "cached_tokens": 1536,
  "output_tokens": 214,
  "cost_micros": 268,
  "price_version": "2026-12-01"
}
```

### 8.2 每日聚合查询

聚合要按租户本地时区算“日”，否则跨时区客户的对账永远差一天。

把时区偏移存在租户表里，查询时做加法，比在应用层循环简单得多。

```sql
SELECT t.tenant_id,
       DATE(c.occurred_at + INTERVAL t.utc_offset_min MINUTE) AS stat_day,
       COALESCE(c.tool_name, '__chain__') AS tool,
       SUM(c.prompt_tokens - c.cached_tokens) AS fresh_in,
       SUM(c.cached_tokens)                   AS cached_in,
       SUM(c.output_tokens)                   AS out_tok,
       ROUND(SUM(c.cost_micros) / 1000000, 4) AS cost_usd
FROM llm_cost_event c
JOIN tenant t ON t.tenant_id = c.tenant_id
WHERE c.occurred_at >= '2026-12-09 16:00:00'
  AND c.occurred_at <  '2026-12-10 16:00:00'
GROUP BY t.tenant_id, stat_day, tool WITH ROLLUP;
```

`WITH ROLLUP` 会额外产出小计行，`tenant_id` 为 NULL 的那行就是全局合计。

用之前记得确认 `ONLY_FULL_GROUP_BY` 的影响，以及 `COALESCE` 与小计行的交互。

如果你更想要“每租户一行”的宽表，用条件聚合比多次查询便宜得多。

## 九、预算告警与调用前闸门

有了明细，告警就变成一次聚合查询的事。但告警设计本身有讲究：告警太多等于没有告警。

实践里分两级：软阈值（80%）只发通知，硬阈值（100%）触发限流或降级。

软阈值通知发给业务负责人，硬阈值动作由网关执行。

检查逻辑本身不复杂：按租户把当日 `cost_micros` 求和，与预算表 `join`，取比例超过阈值的行。

这条查询适合分钟级调度。注意它读的是“已发生”的成本，天然滞后一次调用的时间。

对于大额单次调用（一次 30 万 token 的长文档处理），事后告警意义不大。

所以硬阈值要在**调用前**判断：用估算 token 数乘单价，先做一次预扣。

预扣—实扣—回补这套账比事后统计复杂，但它几乎是唯一能真正拦住超额的手段。

### 9.1 软阈值与硬阈值

软阈值的关键是“可解释”。通知里要带租户、当日消耗、主要消耗工具。

只发一句“预算已用 82%”，业务方第一反应是来找你问原因。

硬阈值的关键是“可恢复”。直接封禁会误伤正常业务，建议降级到便宜模型或限制并发。

如果硬阈值必须拒绝请求，返回的文案要让用户知道是额度问题，而不是系统故障。

### 9.2 告警去重与静默

按天去重，别每小时都发一次同样的通知。

按租户维护一个“今日已通知”标记，比在告警系统里配静默规则更可靠。

## 十、六个坑与上线检查清单

踩过的坑比读过的文档更有价值，这里挑六个最常见的。

| 坑 | 现象 | 修法 |
|---|---|---|
| 双重计数 | 成本是账单的 2 倍 | 只存叶子事件 |
| 流式用量缺失 | 流式请求成本为 0 | 检查 `include_usage` |
| 时区混用 | 日报差一天 | 全存 UTC，查询换时区 |
| 重试漏记 | 失败调用不计费 | 挂 `on_llm_error` |
| 缓存未拆 | 成本虚高数倍 | 单独记 `cached_tokens` |
| 无价目兜底 | 新模型记 0 | reject + 保守估算 |

### 10.1 六个高频坑位

第一个是双重计数。父级汇总和叶子明细混存，是最常见的翻倍来源。

第二个是流式用量缺失。部分厂商的流式响应默认不带 usage，必须显式开启。

第三个是时区。库里存本地时间，跨时区租户的日报会漂移，月末对账必然吵架。

第四个是重试漏记。只挂 `on_llm_end` 会漏掉失败调用，而失败调用在很多厂商那里同样计费。

第五个是缓存未拆。把缓存命中当普通输入算，成本会虚高 3 到 10 倍。

第六个是无价目兜底。新模型上线没登记价格，静默按 0 记账，月底才发现缺口。

### 10.2 上线检查清单

- 每个入口都传了 `tenant_id` 与 `trace_id`，归因缺失率可观测
- 结束钩子从开始钩子取值，不依赖不存在的 metadata
- 明细表只有叶子事件，`event_id` 有唯一约束
- 流式路径验证过 usage 不为 0，且缓存字段有值
- 价目表有版本号，未知模型拒绝写入并告警
- 队列有上限，丢弃有计数，写入失败可重放
- 日报按租户时区聚合，与厂商账单做过一次抽样对账
- 软硬阈值分开配置，硬阈值走预扣而不是事后统计

最后一条尤其重要：**成本系统上线后的第一件事，是拿它跟真实账单对一次账。**

偏差在 2% 以内，说明归因链路是通的；偏差超过 10%，先查漏记，再查重复。

对账通过之前，不要用它做任何预算决策，否则你只是把猜测换成了更精致的猜测。
