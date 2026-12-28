# LangGraph 轨迹录制与回放测试实战：用 Mock 工具跑确定性 CI

> 上个季度我们给订单风控 Agent 新增了“自动补查物流与支付校验”分支，本地单元测试全部通过，上线第二天却在真实环境连续触发 7 次支付网关超时。
> 根因并非 StateGraph 条件边写错，而是 CI 直连真实大模型和外部工具，温度漂移、限流波动与随机重试让回归测试形同虚设。
> 后来我们把 LangGraph 每次节点执行轨迹完整录制为可回放磁带，并将模型输出与工具结果全部切入确定性 Mock 层，夜间全量回归从 38 分钟、单次 180 美元压到 92 秒、0 美元，连续 120 次构建零抖动。

## 一、真实事故与确定性测试困局

### 1.1 从线上抖动追溯测试盲区

那次支付网关故障排查完我才发现，CI 流水线已经连续两周处于“假绿”状态。只要大模型没有返回语法报错，测试就放行，哪怕模型临时选择跳过风控节点或者重复调用退款工具。

我们的风控图包含 6 个节点和 3 条条件边，原本用 `temperature=0.2` 直接跑真实模型。一次夜间构建花掉 180 美元，还因为 429 限流随机失败 4 次，研发逐渐默认“重跑一次就能过”。

更隐蔽的风险来自工具的非幂等行为。测试环境里的查询接口偶尔返回空列表，图逻辑就会走到兜底分支并写入一条待人工复核记录；等接口恢复返回数据，下一次构建的路径又变了，导致真正的分支退化被噪声淹没。

### 1.2 为什么不能直接录真实响应

很多人第一反应是把线上大模型的响应原文存成 JSON，在 CI 里照读。但实测两周后我们发现，这种做法只能覆盖最简单的单轮问答，一碰复杂 Agent 就会崩。

首先是键值失配问题。只要提示词多了一个空格、工具描述改了两个字，或者动态注入了当前日期，整条录制的输入哈希就会变化，回放瞬间全部失效。其次是外部工具副作用，录制里包含真实订单 ID 与带时效签名的下载链接，直接放到 CI 仓库既跑不通又泄露业务数据。

最后是图状态的连续性。LangGraph 依赖 checkpoint 在中断后恢复，回放若只返回最终文本而不还原中间 `ToolMessage`、`AIMessage` 和 `state` 增量，条件边就会走偏，测试看似通过却根本没验证到目标分支。

## 二、轨迹数据模型与录制边界设计

### 2.1 录制粒度与边界对比

确定方案前，我拿 20 条生产脱敏会话做了三种录制粒度的对照实验。最终结论是必须同时保存“模型决策 + 工具观测 + 节点状态增量”，但流式分片要折叠为聚合消息，防止框架升级导致格式抖动。

| 录制粒度方案 | 复现稳定性 | 维护与脱敏成本 | 适用场景 | 结论 |
| --- | --- | --- | --- | --- |
| 仅录最终回答文本 | 极低，中间分支无法校验 | 低，仅需文本脱敏 | 固定问答模板 | 弃用 |
| 仅录模型输出 | 中，工具超时仍会抖动 | 中，需维护 Prompt 哈希 | 纯对话型节点 | 不推荐 |
| 模型+工具+完整状态快照 | 高，可复现全部条件边 | 中高，需按白名单脱敏 | 复杂 Agent 回归 | 采用 |
| 全链路含原始流式分片 | 低，chunk 边界随网络变化 | 极高，存储膨胀 3 倍 | 网络压测专用 | 仅排障 |

### 2.2 规范化键值与脱敏策略

轨迹录制的核心是“录制与回放共用同一套键值生成函数”。我们会把节点名、输入消息列表、工具参数按 `sort_keys=True` 做规范化 JSON，剔除 `request_id`、`traceparent`、`x-timestamp` 等易变请求头，再计算 SHA-256 得到查找键。

脱敏不能只靠事后正则替换，而要放在落盘前。手机号、身份证、银行卡统一替换为带前缀的稳定占位符，例如把尾号保留并在同一条轨迹内保持映射一致，这样回放断言里依然能关联“同一用户查了两次订单”。

对于单次响应超过 64KB 的网页正文或日志块，我们把原文剥离到 `traces/blobs/<sha256>.txt`，磁带里只保留摘要哈希与截断后前 512 字符，既能把单条轨迹压到 80KB 以内，也避免 Git 仓库被大块文本撑爆。

```mermaid
flowchart LR
    subgraph Record["录制模式 (RECORD)"]
        A1["LangGraph 业务节点"] --> A2["录制代理层"]
        A2 --> A3["真实 LLM / 真实工具"]
        A3 --> A4["脱敏与哈希"] --> A5["cassette.jsonl"]
    end
    subgraph Replay["回放模式 (REPLAY)"]
        B1["LangGraph 业务节点"] --> B2["回放代理层"]
        B2 --> B3["cassette 精确匹配"]
        B2 --> B4["Mock 工具注册表"]
        B3 --> B5["还原消息与 state"]
        B4 --> B5 --> B6["路径与断言校验"]
    end
```

### 2.3 磁带版本与兼容边界

我们在每条磁带头部记录 `graph_version`、`prompt_version`、`schema_version` 三个字段。只要图拓扑或输出结构改动，CI 会显式报告哪些磁带需要重录，而不是静默失配。

这里有个取舍：不要试图做到“跨版本自动兼容旧磁带”。如果强行让旧录制适配新提示词，你测到的其实是过期的模型决策；更健康的做法是给每条磁带打上 `compat` 标记，仅在未改动节点上复用，改动节点重录 5 到 10 条种子轨迹。

## 三、基于代理的录制中间件实现

### 3.1 包装模型与工具边界

为了不改动业务图代码，我们在模型与工具工厂处加了一层薄代理。LangGraph 节点依然调用 `model.ainvoke(messages)` 和 `tool.ainvoke(args)`，底层由模式开关决定走真实服务还是读取磁带。

代理层只拦截三类边界：聊天模型调用、结构化输出解析、以及 `BaseTool` 执行。图节点里的纯 Python 计算函数不录制，因为它们是确定性的，直接执行不仅更快，还能验证新代码逻辑是否引入计算错误。

### 3.2 落盘结构与哈希键生成

单步录制结果存成一行 JSONL，包含节点名、调用序号、规范化输入摘要、模型返回内容和工具观测。工具调用会保留原始 `tool_call_id` 映射，防止并行工具返回乱序。

```json
{
  "schema_version": 2,
  "run_id": "rec-20261218-0042",
  "graph_version": "risk-v3.4",
  "node": "risk_check",
  "call_index": 0,
  "input_hash": "9f2c7a1e5b44d0c8",
  "model_output": {
    "content": "",
    "tool_calls": [
      {"id": "call_pay_1", "name": "query_payment", "args": {"order_id": "ORD_PLACEHOLDER_17"}}
    ],
    "usage": {"input_tokens": 812, "output_tokens": 64}
  },
  "tool_result": {"ok": true, "risk_level": "low", "delay_ms": 42},
  "state_delta": {"risk_checked": true, "next_node": "formatter"}
}
```

下面的录制包装器把所有易变字段剥离后生成键值，并按 `(graph_version, node, canonical_key)` 追加写入对应轨迹文件。注意 `call_index` 用来区分同一节点内的重试与并行调用，避免同输入多次调用互相覆盖。

```python
import hashlib, json

VOLATILE = {"request_id", "traceparent"}

def canonical_key(node, p):
    c = {k: v for k, v in p.items() if k not in VOLATILE}
    raw = json.dumps({"n": node, "d": c}, sort_keys=True)
    return hashlib.sha256(raw.encode()).hexdigest()[:16]

class ReplayModel:
    def __init__(self, inner, store, mode="replay"):
        self.inner, self.store, self.mode = inner, store, mode

    async def ainvoke(self, messages, **kwargs):
        p = {"m": [m.model_dump() for m in messages], "k": kwargs}
        key = canonical_key("model", p)
        if self.mode == "replay":
            return self.store.load(key)
        resp = await self.inner.ainvoke(messages, **kwargs)
        self.store.save(key, resp.model_dump())
        return resp
```

### 3.3 代理层轻量约束

我发现代理层越薄越稳，所以刻意限制它只做“读写与键值计算”，不内置重试、限流和熔断。重试策略应该留在业务图节点里，这样回放才能真实测到 `max_retries=2` 的重试路径。

另外，代理层要显式透传 `usage_metadata`。我们有一组门禁专门检查单任务 token 预算（5000 tokens 上限），如果回放时把用量清零，预算超标就测不出来，最终会在账单上集中爆发。

实际落地时，我还建议在代理层记录每个节点当前的调用序号，并在回放阶段做一次轻量的次数比对。如果同一节点在回放里比磁带多调用了一轮，哪怕命中了相似的响应键，也应当立即告警并中止。

这样做能拦住新增循环逻辑导致的隐性重跑，避免测试因为“刚好有近似磁带”而误判通过。

## 四、确定性回放器与状态图校验

### 4.1 严格回放与失配策略

在 PR 门禁上，我们默认开启严格模式：只要回放时找不到对应 `canonical_key`，立即抛出 `CassetteMissError` 并终止构建，极其清晰地提示哪条节点发生了变化。

不同环境对失配的处理并不相同，盲目开启“自动回退真实模型”反而会拖垮 CI 稳定性。下面这张表记录了我们踩坑后定下的四档策略。

| 回放失配策略 | 典型用途 | 反馈耗时 | 风险点 | 生产建议 |
| --- | --- | --- | --- | --- |
| strict-fail 严格失败 | PR 回归、发布门禁 | 小于 1 秒 | 改提示词需补录磁带 | 默认开启 |
| record-on-miss 缺则录制 | 新增节点时生成基线 | 约 8 到 20 秒 | 易混入不稳定输出 | 仅离线人工触发 |
| fuzzy-patch 模糊修补 | 仅改日志或无关字段 | 约 2 秒 | 掩盖真实语义漂移 | 仅限非关键字段 |
| shadow-diff 双跑对比 | 灰度验证新提示词 | 约 15 秒 | 消耗真实 token | 发布前抽样 |

### 4.2 图结构断言与回归门禁

回放时最值得断言的不是大模型逐字文本，而是“走过的路径元组”与“状态关键不变量”。例如风控单必须经过 `planner -> risk_check -> formatter`，若模型改走 `manual_review`，就算文案看起来通顺也要判失败。

下面的回放读取器负责按序号取回模型调用记录，并在工具层根据记录结果决定返回成功还是模拟异常。这样同一条磁带既能验证正常路径，也能验证错误回退。

```python
class CassetteStore:
    def __init__(self, items: dict):
        self.items = items
        self.hits = 0

    def load_message(self, key: str):
        rec = self.items.get(key)
        if rec is None:
            raise CassetteMissError(f"卡带缺失 key={key}")
        self.hits += 1
        return RecordedAIMessage.from_dict(rec["response"], rec["usage"])

def assert_trajectory(res: dict, expected_path: tuple):
    assert tuple(res["visited_nodes"]) == expected_path, (
        f"路径漂移: got={res['visited_nodes']} want={expected_path}"
    )
    assert res["state"]["risk_checked"] is True
    assert "二选一确认" in res["answer"]
```

### 4.3 动态字段归一化断言

真实业务里输出难免带时间戳或随机工单号，直接字符串全等比对必然误报。我们在断言层引入字段白名单归一化：对 `order_no` 这类字段只校验正则格式 `^ORD-\d{8}$`，对金额与风险等级做精确比对。

一次实测中，我们把 180 条历史故障轨迹全部纳入回放门禁，回归时间仅 92 秒。其中 6 条立刻暴露了旧代码里 `risk_level == "HIGH"` 大小写判断漏洞，修复后发布再无同类回滚。

另外，我们在每次回放结束时还会生成一份精简摘要，记录命中轨迹条数、最慢单步耗时以及 token 总消耗相对基线的变化。只要 token 总量上涨超过 15%，即使所有路径断言都通过，也会被标记为待复核。

提示词膨胀往往不会马上报错，却会在几个月后把账单悄悄抬高。把用量基线放进确定性门禁，相当于给每次改动加了一道成本刹车。

## 五、用 Mock 工具拦截外部副作用

### 5.1 工具契约与幂等响应

所有外部工具都必须通过注册表声明契约，包括入参 schema、是否允许在回放期命中缓存、默认超时以及脱敏规则。任何未在 YAML 注册表登记的工具，在回放模式下调用都会直接抛错，彻底隔绝真实支付与数据库写入。

```yaml
replay:
  network_guard: enforce_block
  timeout_ms: 800
  tool_registry:
    query_payment:
      source: cassette
      idempotent: true
      sensitive_fields: [card_no, bank_account]
    search_logistics:
      source: fixture
      fixture_file: fixtures/logistics_snapshot.json
    create_refund:
      source: mock_device
      default_result: {ok: false, code: "MOCK_READONLY"}
```

### 5.2 错误分支主动回放演练

只回放成功路径远远不够，Agent 的绝大多数线上事故都发生在错误分支。我们会针对关键工具手工构造三类故障磁带：连接超时（`TimeoutError`）、限流（429 带 `Retry-After`）以及空数据返回。

去年一次重构中，我们在回放里注入了 `query_payment` 连续两次 429 的磁带，发现图里的重试计数把返回值 `ok=False` 当成成功继续往下走，结果拿空风控结果直接放行。修复仅在 12 秒回放里完成，没让它流到预发环境。

### 5.3 网络围栏兜底保护

即使工具层做了 Mock，第三方 SDK（比如埋点上报或 HTTP 追踪器）仍可能在后台偷发请求。我们在 `conftest.py` 里把 `socket.socket.connect` 替换成拦截器，除本地回环外一律抛出 `NetworkBlockedDuringReplay`。

这个小小围栏帮我们抓出过两次隐蔽问题：一次是某日志收集器在异常分支同步上报，另一次是 SDK 自动拉取远程配置导致回放时长波动 9 秒。

## 六、轨迹存储检索与 CI 流水线集成

### 6.1 轨迹台账建表与检索

当磁带积累到 300 多条后，靠文件名翻找已经很难定位退化样本。我们在 CI 侧维护了一张轻量 SQLite 轨迹台账，每次发布前自动将最新录制与黄金集关联，方便按节点、错误码与耗时筛出必跑子集。

```sql
CREATE TABLE IF NOT EXISTS trajectory_runs (
  run_id TEXT PRIMARY KEY,
  graph_version TEXT NOT NULL,
  prompt_version TEXT NOT NULL,
  tape_file TEXT NOT NULL,
  scenario TEXT NOT NULL,
  node_count INTEGER NOT NULL,
  token_total INTEGER NOT NULL,
  is_golden INTEGER DEFAULT 0,
  created_at TEXT DEFAULT CURRENT_TIMESTAMP
);

SELECT run_id, scenario, token_total
FROM trajectory_runs
WHERE is_golden = 1 AND node_count >= 4
ORDER BY token_total DESC LIMIT 12;
```

### 6.2 分级门禁与容器化执行

CI 不可能每次提 PR 都跑全量 180 条轨迹，那样反馈太慢也会拖垮团队耐心。我们把门禁拆成三档：PR 跑 12 条高价值核心轨迹，合并到主干跑 45 条，夜间全量跑 180 条外加 30 条异常注入磁带。

| CI 触发档位 | 磁带样本量 | 预计耗时 | 真实费用 | 拦截目标 |
| --- | --- | --- | --- | --- |
| PR 快速门禁 | 12 条黄金集 | 约 14 秒 | 0 元 | 核心路径、输出结构崩坏 |
| 主干合并门禁 | 45 条核心+边界集 | 约 38 秒 | 0 元 | 条件边漂移、工具协议变更 |
| 夜间全量回归 | 180 条全量+30 异常 | 约 92 秒 | 0 元 | 长尾回退、token 膨胀 |
| 发布后影子复核 | 线上抽样 20 条 | 约 25 秒 | 0 元 | 新版本解析兼容性验证 |

本地调试只需要三条固定命令，录制新轨迹时强制要求附带场景标签，避免出现 `tape_001.jsonl` 这种无人知道测什么的脏文件。

```bash
export LG_TRACE_MODE=record
export LG_TAPE_ID=refund_timeout_case
python -m agent.cli run --scenario refund --timeout-ms 1500

export LG_TRACE_MODE=replay
pytest tests/replay -q --tape-dir traces/golden --strict-miss
python scripts/tape_diff.py traces/base traces/candidate --ignore latency_ms
```

在 GitHub Actions 里，我们把磁带目录通过 `actions/cache` 缓存到 runner，并用固定版本的基础镜像跑回放。下面的工作流片段在 PR 阶段只跑快速门禁，主分支才触发全量回归。

```yaml
name: langgraph-replay-ci
on:
  pull_request:
    paths: ["agent/**", "prompts/**", "traces/golden/**"]
  push:
    branches: [main]
jobs:
  replay-gate:
    runs-on: ubuntu-24.04
    env:
      LG_TRACE_MODE: replay
      PYTHONDONTWRITEBYTECODE: "1"
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "3.11"}
      - run: pip install -r requirements-test.txt
      - name: Run smoke tapes on PR
        if: github.event_name == 'pull_request'
        run: pytest tests/replay -q --tier smoke --strict-miss
      - name: Run full tapes on main
        if: github.event_name == 'push'
        run: pytest tests/replay -q --tier full --strict-miss
```

为了防止不同机器因 Python 小版本或依赖变动导致反序列化差异，回放镜像只装确定性依赖，并且以非 root 用户运行 pytest。

```dockerfile
FROM python:3.11.9-slim-bookworm
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    LG_TRACE_MODE=replay
COPY requirements-test.txt .
RUN pip install --no-cache-dir -r requirements-test.txt \
    && useradd -m runner
COPY --chown=runner:runner . .
USER runner
CMD ["pytest", "tests/replay", "-q", "--strict-miss"]
```

## 七、六个高频坑与避坑实践

即使跑通了整套回放框架，我们在前三个月仍然被几个细节绊住。这里把最耗费排查时间的六个坑整理出来，每个都对应我们上线后实际修补的规则。

| 高频坑 | 典型现象 | 根因分析 | 落地规避方案 |
| --- | --- | --- | --- |
| 键值包含时间戳 | 隔天回放 100% 失配 | Prompt 动态注入 `today` 或 `trace_id` | 键值生成前剥离易变字段，日期改为注入参数 |
| 多工具并发乱序 | 偶发取错另一条工具结果 | 按列表下标匹配而非 `tool_call_id` | 强制以 `tool_call_id + name` 双键索引 |
| 混淆 Mock 与真实网络 | CI 偶尔能连外网放过回归 | 单测未禁用 socket 导致走真接口 | 回放模式默认装载 NetworkGuard 拦截外连 |
| 漏录异常与重试分支 | 正常路径全绿上线即死循环 | 只录成功轨迹，未设 `max_retries` 断言 | 为关键工具补齐 429/超时/空结果磁带 |
| 磁带夹带敏感原文 | 审计扫出手机号与地址 | 仅对最终回答脱敏，忽略工具入参 | 落盘前做全字段脱敏，CI 增加正则扫描 |
| 图版本变更复用旧带 | 测试通过但线上逻辑缺失 | 节点改名后旧哈希碰撞或跳过 | 磁带头部绑定 `graph_version`，升版强制审阅 |

### 7.1 对键值生成保持克制

除了上述六项，我还特别想强调“不要把模型温度与随机种子塞进键值”。很多人把 `seed` 也放进哈希，结果换一台机器或框架升级默认 seed 就全量失配，反而破坏跨环境复现。

### 7.2 为回放失败提供诊断证据

每次严格失配报错时，我们都会同时打印“期望键值、最相近的前 3 条已录键值以及差异字段路径”。这一小段诊断输出把定位提示词改动的时间从 15 分钟缩短到了 20 秒。

还有一个小细节值得坚持：为每条严格失败用例输出一行可直接复制的本地复现命令。研发拿到报错后不必重新跑整条流水线，在工位上两秒就能复现并查看键值差异。

诊断路径越短，团队越愿意在提 PR 前主动运行回放门禁；否则再严密的测试规则，最终也可能被大家用重跑按钮绕过。

## 八、上线前检查清单与演进建议

### 8.1 上线前检查清单

在把轨迹回放门禁接入团队主干流水线之前，建议对照下面这份清单逐项验收，确保它不是只在玩具 Demo 里能跑通：

- [ ] **磁带入库与体积门禁**：黄金集样本数量不少于 20 条，单条磁带小于 120KB，仓库总增量小于 5MB。
- [ ] **脱敏扫描通过**：使用正则与字段白名单双重扫描，确认手机号、邮箱、证件号、Token 均无明文残留。
- [ ] **网络围栏开启**：在离线容器内执行 `pytest`，确认无任何外网访问仍能全绿通过。
- [ ] **异常磁带覆盖**：至少覆盖超时、429 限流、空结果、工具字段缺失 4 类错误分支。
- [ ] **状态与路径双断言**：校验访问节点顺序元组、关键状态字段类型及输出格式，不只比字符串。
- [ ] **预算与耗时门禁**：单条轨迹 token 用量阈值已固化，PR 级门禁耗时控制在 30 秒以内。
- [ ] **失配归因可读**：严格模式失败时输出具体 `node`、键值与最近邻差异，不用人工盲查。
- [ ] **重录流程明确**：文档写明 `LG_TRACE_MODE=record` 触发方式与评审责任人，防止随意覆盖黄金磁带。
- [ ] **容器镜像锁定**：回放镜像固定 Python 小版本与核心依赖锁定文件，避免环境差异引入假失败。
- [ ] **告警不静默跳过**：磁带缺失时直接阻断构建，禁止配置 `continue-on-error: true` 糊弄过关。

### 8.2 下一步演进方向

落地回放门禁半年后，我们最大的体会是：确定性测试不是为了省掉真实评测，而是把“回归验收”和“能力探索”彻底解耦。确定性回放负责在每次提交时守住底线，真实模型评测则留在周级基准测试里专门观察表达质量与开放问题推理。

如果你们团队也在为 LangGraph 或复杂 Agent 的 CI 抖动发愁，建议先从 10 条最痛的线上故障轨迹开始录制，先跑通严格回放和网络围栏，再逐步补齐多工具并发与错误注入。只要第一步把磁带契约立住，后面的分级门禁与成本优化都会顺理成章。
