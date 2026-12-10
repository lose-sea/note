# LangGraph 条件路由的可测试性实战

> 上周排查一个线上事故：同一句用户话术，昨天进了人工复核分支，今天直接自动回复发了出去。
> 打开 `route_after_classify` 一看，判定逻辑里嵌着一次 `ChatOpenAI` 调用，`temperature` 还是默认的 0.7。
> 测试同学本地跑了十遍都复现不了——每次模型返回的措辞都不一样。

## 一、路由函数为什么一测就崩

### 1.1 一个真实故障现场

出问题的那段代码大约 40 行，函数名 `route_after_classify`。它读 `state["category"]`，查一次 Redis 缓存，未命中就调小模型判「是否需人工」，再拿置信度跟 0.65 比大小，最后三路分叉返回字符串。

第 23 行长这样：`if llm.invoke(prompt).content.strip() == "yes":`。更糟的是，prompt 里还拼了 `time.time()` 和当前值班人姓名。

于是同一份 state，换分钟跑、换人跑，结论都可能变。CI 里那条断言写的是「最终回复包含已处理」，属于端到端冒烟，压根没触到路由。

真正致命的是回归：模型供应商半夜升级了版本，`yes` 变成 `Yes`，`.strip()` 挡不住大小写，整条判定滑向自动回复。

监控当时只看到自动回复率上升，告警没响，因为阈值设的是绝对条数而不是比例。等客服反馈「我们的工单没人接」，已经过去 36 小时。

止损方案是回滚模型版本，并把 `temperature` 降到 0，代价是分类准确率掉了 4 个百分点。用调参换稳定性，本质上是承认测试缺位。

### 1.2 难测的四个来源

复盘时我把原因归成四类。两年下来，这套分类几乎覆盖了我踩过的所有路由坑：

- **模型在环**：判定依赖生成式输出，非确定性没法彻底消除，只能替换或钳制。
- **状态耦合**：签名是 `state -> str`，内部却读 `state["history"][-1]["raw"]` 这类隐式字段。
- **副作用混合**：一个函数里既打日志、又写缓存、又上报 metrics，测一次要备三套替身。
- **阈值硬编码**：`0.65`、`0.3`、`3` 散落在七八个 `if` 里，改一处要背一遍全文。

四类里，模型在环最容易被当成「没法测」而放弃。事实是只要把模型输出当成参数，非确定性立刻退化成有限集合，测起来和普通分支没有区别。

| 来源 | 典型症状 | 根因 | 处置动作 |
| --- | --- | --- | --- |
| 模型在环 | 同输入不同结论 | 采样随机 + 版本漂移 | 抽纯函数，模型产物当入参 |
| 状态耦合 | 造不出合法 state | 隐式读写深层字段 | 显式定义路由输入结构 |
| 副作用混合 | 单测要 mock 一堆 | IO 与判定同函数 | 判定在前，副作用在后 |
| 阈值硬编码 | 改阈值回归一片红 | 常量散落各处 | 收进配置对象并快照 |

### 1.3 测试目标到底是什么

先把目标说清楚：路由测试要证明的是「给定状态，返回的分支名唯一确定」，不是「整条 graph 能跑通」。

前者的输入是纯数据，输出是字符串枚举；后者牵扯模型、数据库、网络。目标定错，后面所有投入都会打在棉花上。

我给过一个经验值：中等复杂度的客服 graph，路由相关回归用例应占总用例六成以上，且全部在 200ms 内跑完。达不到，通常就是有模型或 IO 漏进了判定层。

更常见的偷懒写法是「跑一遍 graph，断言没有异常」。这种用例只在代码彻底崩掉时才有信号，对分支逻辑的缓慢漂移完全无感。

## 二、把判定逻辑抽成纯函数

### 2.1 内嵌调用的坏味道

判断坏味道很简单：函数体里出现 `invoke(`、`requests.`、`redis.`、`time.time()` 任一项，它就不是可测的路由。

改造方向只有一句话——把「取数」和「判定」劈开。取数层可以慢、可以失败、可以 mock；判定层必须快、必须纯、必须能穷举。

拆分有副作用：原本一次调用完成的事，现在多了一层数据传递。这点成本值得付，因为它把不可控范围压缩到了 `judge.needs_review` 这一行。

```python
def route_after_classify(state):
    text = state["messages"][-1].content
    cached = redis.get(f"cls:{hash(text)}")
    if cached:
        return "auto"
    out = llm.invoke(PROMPT.format(t=time.time())).content
    if out.strip() == "yes" and state["conf"] > 0.65:
        return "human"
    return "auto"
```

抽完之后，判定层只剩纯数据到枚举的映射：

```python
from dataclasses import dataclass
from typing import Literal

Route = Literal["auto", "human", "escalate"]

@dataclass(frozen=True)
class RouteInput:
    category: str
    confidence: float
    needs_review: bool
    vip: bool = False

def decide_route(r: RouteInput, cfg: "RouteConfig") -> Route:
    if r.vip and r.confidence < cfg.vip_floor:
        return "escalate"
    if r.needs_review and r.confidence < cfg.review_floor:
        return "human"
    return "auto"
```

这段 18 行、零 IO、零随机。给它任意一组字段组合，返回值都是确定的，测试不再需要等待、重试或跳过。

### 2.2 纯函数的三条契约

契约一：**不看时钟、不读环境**。所有外部量都走参数进来，包括阈值、当前时间、灰度开关。

契约二：**返回枚举而非布尔**。返回 `"human"` 比返回 `True` 好断言，也天然防止调用方猜语义。

契约三：**单函数单职责**。`decide_route` 最多 15 行；超了说明两级判定混在一起，拆成 `decide_route` 加 `decide_priority`。

三条契约换来的好处是可穷举性：字段有限、取值离散，理论上能把组合跑全。这比「让模型稳一点」这种祈祷式手段可靠得多。

补两点容易忽略的细节。纯函数不等于无状态类方法——把 `cfg` 挂到 `self` 上再读，测试又得构造对象；用参数传，测试就只是一次函数调用。

返回枚举还有个额外好处：路由名能被 `path_map` 直接消费，名字写错启动就报错，不必等跑到那条分支才发现。

### 2.3 适配层要薄到能一眼看完

graph 里的路由回调仍要读 state、要调模型，但它只做搬运，不做判断：

```python
def make_router(cfg: RouteConfig, judge: Judge):
    def router(state: dict) -> str:
        needs = judge.needs_review(state["messages"][-1].content)
        r = RouteInput(
            category=state["category"],
            confidence=float(state.get("confidence", 0.0)),
            needs_review=needs,
            vip=state.get("user_tier") == "vip",
        )
        return decide_route(r, cfg)
    return router
```

适配层 13 行，全是字段映射，一个 `if` 都没有。即使它没被测到，风险也只剩「字段名写错」，而字段名可以由一次 schema 校验兜住。

如果适配层里出现第二个 `if`，说明判定正在往回长。这时该停下加测试的手，先去拆函数。

```mermaid
flowchart TD
    S[state 进入] --> A[适配层：字段映射]
    A --> J[Judge：模型判定 needs_review]
    J --> D[decide_route 纯函数]
    D -->|escalate| E[人工升级节点]
    D -->|human| H[人工复核节点]
    D -->|auto| U[自动回复节点]
    subgraph 测试边界
      D
    end
```

图里那个边界框很重要：只有 `decide_route` 需要穷举用例，`Judge` 用固定样本回归，适配层用一次 schema 校验。三者的投入产出比差了十倍。

## 三、路由决策表怎么落地

### 3.1 决策表的四个字段

决策表别写 Excel，写成受版本控制的 YAML，跟代码一起 review。每行至少四列：输入、期望分支、用例 ID、来源。

「来源」这列是我加的私货：`spec` 表示产品文档定义，`bug` 表示事故回流，`edge` 表示边界推演。review 时一眼能看出覆盖率偏科，比看总数字有用。

决策表还有个隐性价值：产品、算法、测试能对着同一张表讨论。以前争论「这种情况该不该转人工」，现在变成「这行写 human 还是 escalate」，会议从 40 分钟缩到 10 分钟。

```yaml
# tests/router/cases.yaml
- id: R-001
  source: spec
  input: {category: refund, confidence: 0.92, needs_review: false, vip: false}
  expect: auto
- id: R-002
  source: bug      # 2026-03 事故：VIP 低置信被自动回复
  input: {category: refund, confidence: 0.41, needs_review: false, vip: true}
  expect: escalate
- id: R-003
  source: edge     # 置信度正好压线
  input: {category: tech, confidence: 0.65, needs_review: true, vip: false}
  expect: auto
```

### 3.2 边界用例的构造法

边界不是拍脑袋，边界就是阈值本身。工程上我固定生成四类，每类都有明确意图：

第一类是**恰等于阈值**。`confidence == 0.65` 该走 `auto` 还是 `human`，必须在文档写死，代码里用 `<` 或 `<=` 显式表达。

第二类是**浮点误差邻域**。`0.65 - 1e-9` 和 `0.65 + 1e-9` 各来一条，防止有人把 `<` 改成 `<=` 之后靠肉眼比对看不出来。

第三类是**优先级冲突**。`vip=True` 且 `needs_review=True` 且两者置信度都低，谁赢？这类组合最容易在重构换序后悄悄改变。

第四类是**缺字段**。`confidence` 缺失时默认 0.0，会把全部流量推向 `human`，灰度时是灾难。

四类跑完的结果如下，最后一行的行为值得警惕：

| 用例 | 输入要点 | 期望分支 |
| --- | --- | --- |
| R-010 | conf=0.650000000 | auto |
| R-011 | conf=0.649999999 | human |
| R-012 | conf=0.650000001 | auto |
| R-013 | conf 缺失（取 0.0） | human，待改 |

R-013 暴露的是一个反直觉后果：置信度缺失时默认 0.0，整批流量被判成低置信，全部涌向人工。

这类兜底值必须在决策表里显式占一行，否则它只活在代码的 `state.get("confidence", 0.0)` 里，谁 review 都不会注意到。

我最终选的是缺失即 `escalate`：代价是偶尔多派一次值班，收益是绝不把不确定的工单直接自动回复。

边界用例也别手写坐标，按阈值用脚本生成再人工筛，能省掉一半漏项。

## 四、模拟模型输出的注入点

### 4.1 三层注入优先级

模型从判定里摘出去后，「模型输出」就变成可注入参数。但很多人又走偏：直接 mock `ChatOpenAI` 类，框架升一次级，mock 全废。

我的优先级是**数据夹具 > 依赖替换 > 网络拦截**：

| 层级 | 做法 | 稳定性 | 适用场景 |
| --- | --- | --- | --- |
| L1 数据夹具 | 历史输出存 JSON，当入参喂进去 | 最高 | 99% 的路由用例 |
| L2 依赖替换 | 覆盖 `judge.needs_review` 实现 | 中 | 验证重试、超时分支 |
| L3 网络拦截 | 拦 HTTP 或用 `respx` | 低 | 仅验证客户端解析 |

原则很硬：能用 L1 绝不用 L2，能用 L2 绝不用 L3。L3 只在验证 SDK 解析时出现，且不超过 5 条用例。

关于 L2 的边界：替换方法只替换返回值，不要连带替换异常行为。超时、限流这类路径应由单独用例显式构造，混进正常夹具会让人误以为已经覆盖。

### 4.2 假模型返回什么

夹具别自己编，从线上真实输出里随机抽 200 条脱敏入库。编出来的 `"yes"` 太干净，掩盖不了真实脏数据。

```json
{
  "fixtures": [
    {"raw": "yes", "needs_review": true, "note": "标准正例"},
    {"raw": "Yes.", "needs_review": true, "note": "大小写加标点，历史事故"},
    {"raw": "是", "needs_review": true, "note": "中文输出，prompt 漂移"},
    {"raw": "", "needs_review": null, "note": "空返回，解析失败"},
    {"raw": "I think yes but not sure", "needs_review": null, "note": "长文本待截断"}
  ]
}
```

`null` 是刻意留的：它代表「模型没给可用结论」。路由必须能处理这种三值语义，而不是硬塞成 `False`。

夹具里的 `note` 别省。半年后回看，只有它能说明这条为什么被加进来，`raw` 本身看不出意图。

```python
def test_needs_review_parsing(fixture):
    with patch.object(judge, "_call", return_value=fixture["raw"]):
        assert judge.needs_review("任意文本") == fixture["needs_review"]
```

这段替换的是最内层 `_call`，不是整个类。所以 LangChain 升级 `ChatOpenAI` 签名时，这些用例一行都不用改。

### 4.3 夹具多久更新一次

夹具会腐化。模型升级后输出风格变了，旧夹具还在测一年前的措辞，覆盖率数字好看，实际早失效。

我的节奏是每季度重抽一次，并且目录跟着模型版本走：`fixtures/2026-q4-gpt-x/`。版本目录并存，回溯历史事故时能对上当时的输入分布。

清理规则也简单：连续两个季度没被任何用例引用的夹具直接删。留着只会让 `pytest --collect` 变慢，还给人「覆盖很全」的错觉。

## 五、快照测试与路径覆盖

### 5.1 快照该断言哪些字段

快照最容易犯的错是把整个 state 序列化进去。state 里有时间戳、trace_id、随机 UUID，快照每次都变，团队三周后就把它关掉了。

正确做法是只快照**路由相关投影**：进哪个节点、带哪些判定依据、命中哪条用例。

```python
def snapshot_route(router, state):
    return {
        "route": router(state),
        "category": state["category"],
        "conf_bucket": round(state.get("confidence", 0.0), 2),
    }

def test_route_snapshot(snapshot):
    state = load_state("tests/router/states/refund_042.json")
    assert snapshot_route(make_router(CFG, FakeJudge()), state) == snapshot
```

`conf_bucket` 取两位小数是刻意降精度：避免 0.6499999 和 0.6500001 引发无意义 diff，同时保留「在阈值附近」这个信号。

快照的另一个用法是防误改。把 30 条代表性 state 冻结，任何人调整阈值比较符，diff 会精确指出哪几条翻转，比读 review 里的 `>` 靠谱。

快照数量也要克制：每个路由保留 20～40 条即可，超过这个量通常说明你在用快照替代用例设计。

### 5.2 路径覆盖怎么量化

分支覆盖对路由不够用，它只看代码行，看不出**输入组合**有没有走全。我用的是「决策表行覆盖 + 阈值二分覆盖」。

```sql
SELECT c.expect AS route,
       COUNT(*) AS cases,
       SUM(CASE WHEN r.passed = 1 THEN 1 ELSE 0 END) AS passed,
       GROUP_CONCAT(CASE WHEN r.passed = 0 THEN c.id END) AS failed_ids
FROM   cases c
LEFT   JOIN results r ON r.case_id = c.id AND r.run_id = :run_id
GROUP  BY c.expect
HAVING passed < cases
ORDER  BY failed_ids DESC;
```

这条查询每晚在 CI 后跑一次，`failed_ids` 直接贴进日报。两年来它抓到过 7 次「改了阈值忘了改用例」的静默回归，其中两次已经发到线上。

要注意它只统计「跑了但失败」，不区分「压根没跑」。所以我另存一张 `results` 表并带 `run_id`，未执行的用例单独查一遍。

未执行查询比失败查询更值钱。失败会响，漏跑不会响，而漏跑的后果就是上线前那块空白区。

覆盖率门槛我设三档：决策表行覆盖 100%，阈值邻域覆盖 100%，夹具抽样回归 20%。剩下的靠灰度兜。

另外，百分比的分子要算「按层裁剪后的执行集」。CI 只跑 `not model` 时，模型相关用例整体不参与，报告里必须标注范围，否则很容易被误读成全量覆盖。

## 六、回归用例集的长期维护

### 6.1 用例分层与命名

用例一多就烂，根因是分层不清。我按来源分三层，命名带前缀，跑 CI 时可按层裁剪：

| 层 | 前缀 | 数量级 | 触发时机 | 允许失败 |
| --- | --- | --- | --- | --- |
| 规格层 | `R-` | 30～60 | 每次提交 | 否 |
| 事故层 | `B-` | 20+ | 每次提交 | 否 |
| 探索层 | `E-` | 100+ | 每晚 / 发布前 | 是，仅告警 |

事故层只增不删，这条我写进了团队约定：每修一个路由 bug，必须新增一条 `B-` 用例，PR 描述里贴出用例 ID。

数量级别贪多。规格层超过 80 条基本说明判定逻辑该拆了；事故层稳定在 20～40 条是健康区间；探索层可以多，但必须允许失败。

有人问过为什么不删——因为同一个 bug 的连接条件往往埋在别人想不到的字段组合里，删掉等于把那次事故的知识一起删掉。

### 6.2 失败样本回流机制

线上永远有新话术。回流路径要自动化，靠人自觉一定会断。

我的做法是给路由加旁路采样：`escalate` 分支 100% 落样本，`human` 分支 5%，`auto` 分支 0.5%。样本脱敏后进对象存储，每周由脚本转成候选夹具。

脚本会重跑一遍 `decide_route`，凡是「线上实际分支 ≠ 离线决策表推导分支」的样本，自动开 issue 并附决策表行草稿，等人 review 后合入。

这一步收益远大于写更多用例：它让用例集跟着真实流量长，而不是跟着工程师的想象力长。

采样率是拍出来的，但要有依据。`escalate` 给 100% 是因为它样本最少且最值钱，`auto` 给 0.5% 是因为容量大、边际信息少。每天总量压在 2,000 条内，存储成本可以忽略。

## 七、CI 门禁与配额控制

### 7.1 时延预算与执行策略

纯函数化之后，路由用例全是内存计算，单条 1～3ms。300 条跑完不到 1 秒，可以无条件塞进每次提交的门禁。

需要模型参与的用例走另一条通道：每晚跑，限 200 条，串行加 350ms 间隔，防止触发供应商速率限制，也避免账单突然飙高。

```bash
# 提交门禁：只跑纯函数层
pytest tests/router -m "not model" -q --maxfail=5
# 夜间：带真模型的抽样回归
pytest tests/router -m model --sample=200 --retry=2 --report-out=artifacts/route.json
```

`--maxfail=5` 不是随手写的：路由用例失败通常成片出现，跑完全部只是浪费时间，5 条足够定位根因。

350ms 的间隔也有出处：供应商给的是每分钟 200 次，200 条跑完约 70 秒，正好留一倍余量。夜间任务若跑在共享 runner 上，还要把并发进程压到 1，否则限流会被打满。

### 7.2 门禁阈值怎么定

门禁只用三条硬指标，多了没人看：

1. 规格层与事故层通过率必须 100%，失败直接阻断合并。
2. `decide_route` 行覆盖 ≥ 95%，分支覆盖 100%。
3. 路由用例总耗时 ≤ 5s，超过就说明有人把网络调用塞进了单测。

探索层那 20% 抽样不进硬门禁，但连续两晚失败会在群里点名值班。经验上那通常意味着模型版本漂移，而不是我们的代码坏了。

门禁最怕加第四条。每加一条就有人开始绕，最常见的手法是标 `skip`。所以「禁止无理由 skip」写进了 lint：`skip` 必须带 issue 链接。

## 八、六个高频坑与上线清单

### 8.1 六个高频坑的复盘

| # | 坑 | 现象 | 规避 |
| --- | --- | --- | --- |
| 1 | 快照里塞整个 state | 天天 diff，三周后关掉 | 只投影路由字段并降精度 |
| 2 | mock 整个 LLM 类 | 升级即失效 | 替换最内层调用 |
| 3 | `<` 与 `<=` 混写 | 边界行静默翻转 | 决策表写明边界归属 |
| 4 | 缺字段默认 False | 灰度时全量涌向人工 | 缺失回落 escalate |
| 5 | 事故用例不跟进代码 | 同 bug 复现两次 | B 层只增不删 |
| 6 | 探索层失败无人看 | 真回归藏在告警里 | 连续两晚失败必点名 |

第 3 条再补一句：把阈值比较抽成 `below(conf, floor)` 这类语义函数，比每处手写比较号安全得多，改语义只改一处。

第 5 条我吃过两次。第一次是 2025 年 11 月的工单，第二次是同一个条件换了个字段名。事故用例库里当时没有它，两次都从零排查。

### 8.2 上线前检查清单

- 路由回调体内无 `invoke`、无 `requests`、无 `time.time()`，只有字段映射。
- `decide_route` 返回 `Literal` 枚举，调用方不再出现字符串魔法值。
- 每个阈值至少三条邻域用例（-1e-9 / 等于 / +1e-9），且决策表写明归属。
- 缺字段、空返回、模型拒答三种异常输入都有明确分支，默认值经过评审。
- 快照只含路由投影字段，且经过一次真实重构验证不会误报。
- 提交门禁跑完路由层 ≤ 5s；夜间模型抽样 ≤ 200 条且有退避。
- 本次改动若涉及阈值，PR 中附决策表 diff 与新增用例 ID。

清单七条，我建议贴进 PR 模板，而不是写进 wiki。写进 wiki 的东西，三个月后没人看第二遍。

最好再配一条自动化校验：用 AST 脚本扫 `route*` 函数，出现禁用调用就 fail。靠人记清单，执行率大概七成。

最后一句经验：可测试性是设计出来的，不是补测出来的。路由写歪了，后面加十倍用例也只能补救六成。
