# Agent 中间思考与草稿本管理实战：外部化存储防上下文污染

> 线上多步 Agent 跑到第 12 步突然把第 4 步废弃的 SQL 条件重新拼进了终稿，排查发现上下文已经膨胀到 96k Token，中间思考、失败工具返回和草稿脚本全部混在对话流里。
> 把临时草稿从主上下文剥离、迁入外部草稿本存储后，单任务 Token 成本下降 80%，TTFT 从 4.7 秒压回 1.1 秒，误执行率从 23.5% 降到 5.1%。
> 下面复盘这套外部化草稿本的架构设计、索引策略、并发冲突处理与上线避坑清单。

## 一、上下文污染的真实故障复盘

去年双十一前的数据巡检 Agent 上线后，前 6 步运行稳定，一旦步骤超过 10 步就开始出现“失忆”和“复读”。最典型的一单：Agent 在步骤 4 发现原始订单表缺少退款字段，写了一段草稿推导改用临时聚合表；步骤 6 确认正式数仓已经有 `refund_amount` 字段并放弃旧方案，但步骤 12 生成最终报表时却把两套口径混在了一起。

### 1.1 故障现场与指标异常

我们拉了 120 条失败样本做链路回放，发现所有异常都集中在上下文长度突破 64k Token 之后。主路径上每调用一次工具，系统就无条件把完整 JSON 返回、思维链草稿、错误堆栈和修脚本记录全部追加进 `messages`，单步平均新增 7,800 Token。

到了第 15 步，72k～112k Token 的长上下文既拖慢了 Prefill 阶段，又让模型对中段“已作废结论”的注意力权重迅速衰减。实测指标上，单任务平均成本从 0.03 美元涨到 0.19 美元，P99 首字延迟飙到 4.7 秒，错误率则由 4.2% 恶化到 23.5%。

更隐蔽的代价在排查端。因为所有草稿和报错都揉成一团纯文本，复盘单条失败任务平均要花 45 分钟人工翻消息，连模型自己都在错误位置引用旧表字段，日志里根本看不出“旧假设何时失效、新证据何时到位”。

### 1.2 污染传播链路拆解

问题根源并不是模型能力不足，而是“把工作白板直接摊在正式会议桌上”。中间猜想、试错日志与最终决策共享同一条消息序列，既缺少状态标记，也没有生命周期淘汰，导致旧草稿不断稀释有效指令。

```mermaid
flowchart LR
  subgraph Old["旧方案：全量塞入上下文"]
    A1[User Goal] --> A2[Thought + ToolRaw + Error]
    A2 --> A3[Abandoned Draft]
    A3 --> A4[Context > 96k Tokens]
    A4 --> A5[State Bleed / High Cost]
  end
  subgraph New["新方案：外部草稿本隔离"]
    B1[User Goal] --> B2[Scratchpad Store]
    B2 --> B3[Status: draft/superseded/verified]
    B3 --> B4[Whitelist Injector]
    B4 --> B5[Compact Main Context <= 14k]
  end
```

分离之后，主上下文只保留目标和经过校验的结论，草稿本按步骤落盘并打上状态标签。需要回忆中间过程时，由检索器按标签拉回局部切片，不再所有历史一股脑灌进提示词。

第一次改造只是粗暴加了“每 5 步摘要一次”，结果首周就翻了车：摘要模型把未核验的猜测润色成了确定结论，步骤 8 直接拿着错误口径去查库。那次故障让我彻底放弃“纯靠上下文内压缩”的幻想，转向外部草稿本。

外部化的判断标准很朴素：凡是只在中间推导用到、最终不需要进终稿的文本，一律不许常驻主消息列表。主上下文只留不可替代的决策状态，其余全进外置存储并由代码严格控制回流。

## 二、外部化草稿本的分层存储模型

把草稿外置听起来像简单建张表，实际落地时必须按访问频率和一致性要求分层。我们踩过的坑是把实时步骤状态和跨天历史日志混在 Redis 里，结果重启丢了一半任务，复盘又查不到中间推理链路。

### 2.1 四层外部记忆划分

经过三轮重构，我把草稿本拆成四个明确层次：瞬态便签层存放当前步临时变量与 SQL 草稿，24 小时后清理；任务清单层记录计划节点与完成状态，必须强一致；事实卡片层沉淀经过工具校验的字段映射和口径；归档轨迹层用于事后审计与评测集回放。

每层都有独立的写入接口和容量上限。高并发写只进瞬态层和任务清单层，事实卡片层走校验后提交，归档层异步落冷存，避免单次 Replay 把数据库拖垮。

落地时我给每层都设了明确的责任边界。瞬态便签层允许高频覆盖写，延迟压在 2ms 内；任务清单层必须走状态机流转；事实卡片层写入前附上工具证据 ID；归档轨迹层只允许只读查询，不允许被线上 Agent 直接改写。

这样拆分后，哪怕某一步工具疯狂吐出 200KB 原始 JSON，也只会撑大对象存储桶，不会把主提示词冲爆；需要给模型看时，只取前面 600 字符做截断预览，并标注可调用工具拉取全文。

### 2.2 存储引擎选型取舍

最早用纯本地 JSON 文件，单机调试很爽，但多 Worker 并发写直接互相覆盖。后来全切 Redis，又遇到持久化窗口丢任务状态、无法做复杂标签过滤的问题。最终我选择了“Redis 缓存热态 + PostgreSQL 主存 + FTS 检索”的组合方案。

| 存储方案 | 写入延迟 | 并发与事务 | 检索能力 | 适用场景 |
| --- | --- | --- | --- | --- |
| 本地 JSON 文件 | <1ms | 无锁易覆盖 | 仅全量读 | 单机原型 |
| Redis String/Hash | 1～2ms | 轻事务 | 无二级索引 | 热态锁与极速读写 |
| SQLite + WAL | 3～5ms | 单写多读 | 支持 FTS5 | 单机持久化与评测 |
| PostgreSQL + JSONB | 8～15ms | MVCC 完整事务 | JSONB 路径加全文索引 | 生产多实例共享草稿本 |

生产上我们把锁和最近 3 步草稿缓存在 Redis，关键状态和事实卡片落到 PostgreSQL。查询时先用 `task_id + tags + status` 过滤，再对候选集做本地重排，把单次召回耗时压在 25ms 以内。

为什么还要保留 Redis？因为并发抢占任务锁和读取最近两步草稿属于亚毫秒级热点，直接打 PostgreSQL 会让连接池在早高峰瞬间打满。我们实测把热点读写前置到 Redis 后，单节点 QPS 从 180 提到 420，P99 写延迟仍稳定在 6ms 以下。

```yaml
scratchpad:
  hot_cache:
    backend: redis
    ttl_seconds: 1800
    lock_timeout_ms: 3000
  primary_store:
    backend: postgres
    table: agent_scratchpad_events
    max_entry_tokens: 1200
  retention:
    ephemeral_ttl: 24h
    archive_after_days: 14
  injection:
    whitelist_status: [verified, active]
    max_injected_tokens: 4200
    top_k_recall: 4
```

## 三、思考轨迹的结构化写入与索引

草稿本能不能真正防污染，关键看写入时有没有“故意丢信息”。只把一段自由文本塞进库里，后面检索依然会捞出一堆含糊废话；必须强制按事件类型、作用域、状态和置信度拆成结构化记录。

### 3.1 事件表结构与原子追加

我们采用只追加事件表配合状态投影视图，而不是原地更新历史行。每次 Agent 产生中间推理或修正旧判断时，写入一条新事件，同时把被替代的旧事件状态标成 `superseded`。这样不仅能防污染，回放排查时还能完整还原模型为何改口。

`event_id` 用业务幂等键做唯一约束，防止重试重复刷屏；`token_count` 在写入前用轻量分词估算并落库，便于后续按预算裁剪。索引重点建在 `(task_id, status, created_at)` 和 `payload` 的 JSONB 路径上，避免全表扫描。

事件表上线后，最先尝到甜头的是回放测试。以前改一次提示词只能肉眼看效果好坏；现在按 `task_id` 拉出按时间排布的状态链，哪一步注入了哪种卡片导致退化一目了然。我们每周从线上抽 50 条高成本任务回归，平均 3 天就能定位一个提示词退化点。

```sql
CREATE TABLE agent_scratchpad_events (
  event_id      TEXT PRIMARY KEY,
  task_id       TEXT NOT NULL,
  step_no       INT NOT NULL,
  kind          TEXT NOT NULL,
  status        TEXT NOT NULL DEFAULT 'draft',
  supersedes_id TEXT,
  tags          TEXT[] NOT NULL DEFAULT '{}',
  payload       JSONB NOT NULL,
  token_count   INT NOT NULL,
  version       INT NOT NULL DEFAULT 1,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_sp_task_status ON agent_scratchpad_events(task_id, status, step_no);
CREATE INDEX idx_sp_tags ON agent_scratchpad_events USING GIN(tags);
```

### 3.2 标签索引与检索裁剪

光靠向量检索很容易把“步骤 4 废弃的旧字段口径”当成相似语义召回进来。我的做法是在写入草稿时同步打上两类标签：领域标签（如 `billing`、`refund`、`schema_check`）和状态标签（`draft`、`verified`、`rejected`）。注入器默认过滤掉 `rejected` 与 `superseded`。

一条标准的中间思考记录通常控制在 80～260 Token，只存结论摘要、关键实体和关联证据指针，不存大段原始工具输出。原始大 JSON 放进对象存储，草稿里只留 `artifact_uri` 和抽样字段。

我踩过一次只靠向量库存草稿的坑：同一张订单表在步骤 3 被误判为日期格式合格，步骤 9 修正为字符串格式，但向量空间里两段话几乎重合，检索总分高达 0.94 和 0.93。后来改成“先按状态与标签做硬过滤，再对候选做轻量关键词打分”，旧结论再也没混进注入列表。

另外，每条草稿都要强制附上 `source_tool` 与 `confidence` 字段。凡是置信度低于 0.7 的未校验假设，模型在后文必须清楚区分，不允许直接拿来生成最终结论或对外汇报。

```json
{
  "event_id": "sp_8f2a_step04_schema",
  "task_id": "audit_20261219_009",
  "step_no": 4,
  "kind": "draft_hypothesis",
  "status": "superseded",
  "supersedes_id": null,
  "tags": ["refund", "schema_check", "order_dwd"],
  "payload": {
    "claim": "dwd_order_missing_refund_col",
    "rejected_reason": "confirmed refund_amount exists in dwd_order_v2",
    "evidence_uri": "oss://agent-trace/audit009/step4_tool.json"
  },
  "token_count": 46
}
```

## 四、读写隔离与上下文注入策略

不少团队搭完草稿本后，习惯每一步都把整张草稿本逼成摘要再塞回 Prompt，结果省了 Token 却丢了精确字段。读写隔离的核心是“写时宽、读时严”，主上下文永远只拿最小够用切片。

### 4.1 主上下文白名单注入

我们在组装新一步 Prompt 时拆成四个固定槽位：系统约束、当前计划进度、白名单事实卡片、最近 2 步活跃草稿。只有 `status == verified` 或 `status == active` 的条目才允许进入槽位，且单条超过 300 Token 时强制先压缩成字段清单。

这个策略最明显的收益是显著降低了“模型自己推翻自己”的概率。改造前，模型经常在第 10 步重新校验第 3 步已经验证完的表结构；开启白名单注入后，已核验事实以紧凑结构化条目常驻，重复调工具次数下降了 44%。

注入槽位的排列顺序也有讲究。我的顺序固定为：系统安全约束、当前步骤目标、白名单已核验事实、最近两步活跃草稿。把稳定事实放在靠前位置，不仅能提高模型遵循度，还更容易命中推理框架的前缀缓存，实测首字延迟还能再省约 140ms。

### 4.2 冷热分离与按需检索

遇到需要跨多步回溯某个局部细节（例如某次接口报错的 HTTP 状态码），我不再预加载全文，而是给 Agent 暴露一个只读工具 `recall_scratchpad(query, tags, status)`。模型显式请求时，检索器按标签过滤后再截取最多 4 条、总量不超过 1,500 Token 的片段返回。

```python
def build_injected_context(store, task_id: str, current_step: int) -> list[dict]:
    verified = store.query(
        task_id=task_id,
        statuses=("verified", "active"),
        limit=12,
    )
    recent = store.query(
        task_id=task_id,
        statuses=("draft", "active"),
        min_step=max(1, current_step - 2),
        limit=4,
    )
    picked, budget = [], 4200
    seen = set()
    for item in verified + recent:
        if item["event_id"] in seen:
            continue
        cost = min(item["token_count"], 240)
        if cost > budget:
            continue
        seen.add(item["event_id"])
        budget -= cost
        picked.append({"id": item["event_id"], "status": item["status"], "body": item["payload"]})
    return picked
```

有同事问过为什么不做“全量自动摘要回填”。答案很简单：业务报表里的过滤条件、币种舍入位和表名大小写，一旦被模型压成模糊自然语言就容易走样。按需检索保留的是原始结构化字段，只有任务结束生成人类汇报时才做语义润色。

| 注入模式 | 平均上下文 | 关键事实保留率 | 单步成本 | 适用阶段 |
| --- | --- | --- | --- | --- |
| 全量追加对话 | 89k Token | 61.2% | 高 | 仅 2～3 步短任务 |
| 固定滚动窗口 | 16k Token | 68.5% | 中 | 追问型客服 |
| 白名单加最近两步 | 13.4k Token | 94.8% | 低 | 多步数据 Agent |
| 仅摘要回填 | 8.2k Token | 77.0% | 极低 | 长文浏览与摘要 |

## 五、并发场景下的冲突与幂等控制

线上并非单步串行执行：子任务并行分支、用户中途插话修正、工具超时重试都会同时触碰同一份草稿本。没有并发控制时，最容易出现“旧分支把主链已确认的结论覆盖回草稿态”。

### 5.1 乐观锁与版本号隔离

我们在每次读取任务主状态时都带回 `version`，更新计划节点或事实卡片时采用 `UPDATE ... WHERE task_id = %s AND version = %s` 的乐观锁。若影响行数为 0，说明期间有并行分支提交了新状态，服务层立刻重新拉取最新投影并把冲突记入事件流，由协调节点决定合并还是分叉。

对于普通思考草稿则不做全局锁，而是按 `branch_id` 分区写入。只有分支收敛时执行一次显式合并，把胜出分支的状态提升为 `verified`，失败分支全部标成 `superseded`。

为了让并行分支不至于互相踩脚，我们在任务元数据里额外维护了一个线性递增的协调修订号。所有写入事件都附带修订号，注入器读取时以高修订号视图为准；低修订号迟到的更新会被标记成 `late_rejected` 进黑名单观察，避免慢 Worker 拖累主流程。

### 5.2 幂等键与重试去重

工具调用超时 8 秒后经常触发自动重试，如果重试把同一段草稿重复写三遍，后面召回就会带上三份重复污染。为此我强制所有草稿写入携带确定性的幂等键：`sha256(task_id + step_no + kind + branch_id)`。

写入前先走 Redis `SET NX` 短暂去重，再依靠数据库主键 `ON CONFLICT DO NOTHING` 兜底。实测引入幂等键后，重试产生的冗余草稿条数几乎清零，单任务事件数从平均 41 条降到 19 条。

还有一个容易忽略的细节是排序基准。分布式 Worker 之间时钟漂移如果超过 2 秒，按 `created_at` 排序召回草稿时就可能把先后顺序排反。最终我们改为以服务端单调递增的 `step_no` 为主键排序，时间戳只作审计展示。

```python
import hashlib

def write_scratchpad(store, task_id: str, step_no: int, kind: str, payload: dict, expected_ver: int | None = None):
    idem_key = hashlib.sha256(f"{task_id}:{step_no}:{kind}".encode()).hexdigest()[:16]
    event_id = f"sp_{idem_key}"
    if store.exists(event_id):
        return {"deduped": True, "event_id": event_id}
    if kind == "plan_update" and expected_ver is not None:
        ok = store.cas_update_plan(task_id, expected_ver, payload)
        if not ok:
            raise RuntimeError("version_conflict: reload_projection")
    store.insert_event(event_id=event_id, task_id=task_id, step_no=step_no, kind=kind, payload=payload)
    return {"deduped": False, "event_id": event_id}
```

## 六、草稿本压缩淘汰与归档机制

如果草稿本只增不删，过了一周单任务事件动辄上千条，召回延迟和数据库膨胀就会反噬推理链路。淘汰机制必须写得像日志保留策略一样可配置、可回滚。

### 6.1 滑动窗口淘汰策略

对每个活跃任务，我设置了两道水位线：活跃草稿超过 30 条或累计超过 12k Token 时，把最早的 `draft` 及 `superseded` 记录移出热态投影，仅保留最后 6 步原始事件和所有 `verified` 事实卡片。状态为 `draft` 的条目 24 小时自动过期，避免僵尸占位。

需要特别注意的是，`verified` 条目绝不按条数硬删，而是按“被新事实覆盖”才允许降级。我们在一次灰度中曾误把 7 天前的 `verified` 条目一起清掉，导致老任务续跑时丢失了汇率表口径，最终不得不加上严格状态保护。

淘汰任务也不能直接同步跑在请求主链路上。我们曾经在请求尾部直接同步执行删除动作，结果大任务清理超 800ms 把客户端连接拖超时。后来改成独立低优先级定时任务并限制每批 500 行，数据库锁等待立刻降了一个数量级。

### 6.2 摘要压缩与冷备归档

移出热区的历史事件不直接物理删除，而是由任一成功结束的任务触发异步归档：把同一步骤的思考、工具参数和报错聚合成结构化摘要，写入冷存表并保留原始 `event_id` 映射。归档完成后清理热表旧行，定期执行死元组回收。

```bash
#!/usr/bin/env bash
set -euo pipefail
ARCHIVE_DATE="${1:-$(date -d '1 day ago' +%F)}"

psql "$SCRATCH_DB_DSN" <<SQL
WITH moved AS (
  DELETE FROM agent_scratchpad_events
  WHERE task_id IN (
    SELECT task_id FROM agent_tasks WHERE status = 'completed' AND updated_at < now() - interval '7 days'
  )
  AND status IN ('draft', 'superseded')
  AND created_at < '${ARCHIVE_DATE} 00:00:00+00'
  RETURNING *
)
INSERT INTO agent_scratchpad_archive
SELECT event_id, task_id, step_no, kind, status, payload, token_count, created_at FROM moved;
SQL
echo "[archive] finished for $ARCHIVE_DATE"
```

归档内的数据同样做了脱敏与生命周期管理：敏感手机号、邮箱只保留哈希前缀，原始大内容转存对象存储并设置 90 天自动过期。近一年线上排查中，真正需要查询超过 7 天原始草稿的次数不到 3 次，但留档还是帮我们保住了一次计费口径审计。

| 参数项 | 初始配置 | 调优后配置 | 调整依据 |
| --- | --- | --- | --- |
| 单条草稿 Token 上限 | 4,000 | 1,200 | 截断冗长工具 JSON 后召回准确率反升 6.8% |
| 热区最大活跃条数 | 80 | 30 | 30 条以上时检索噪声显著增加 |
| 主上下文注入预算 | 18,000 | 4,200 | 占 32k 窗口 13%，留足生成余量 |
| 瞬态草稿 TTL | 168h | 24h | 超期草稿在续跑中误触发率超 12% |
| 冷归档触发周期 | 30 天 | 7 天 | 7 天归档后热表体积稳定在 4.2GB 内 |

## 七、六个高频坑与排障经验汇总

这套机制在 6 个业务 Agent 上线后，踩过的坑几乎都绕不开“元数据没写对”和“别人绕过草稿本偷偷写主上下文”这两类。下面是我整理的真实排障对照，每一条都直接对应线上告警。

我特别想强调第三坑和第五坑：很多团队以为只要把文本挪出上下文就算隔离，却忘了检索结果顺序也会影响模型判断。每次注入时一定要把 `verified` 事实放在最近草稿之前，并明确标注 `[SUPERSEDED]` 供模型显式可见地拒绝旧假设。

另一个常见误区是用模型自己总结草稿本。模型摘要往往会把“暂未确认”润色成肯定句，导致未校验结论被污染成事实。最终我改成代码规则抽取实体与字段，只有长文本复盘才交给模型压缩。

以坑 4“重试写重复草稿”为例，我们最初的告警只盯写入 QPS，结果重试风暴把事件表撑大 4 倍都没触发阈值。后来把去重命中占比与单任务平均事件数纳入周报，连续两批超过 25 条就自动抽样排查，问题很快就收敛了。

### 7.1 六个高频坑排障表

| 坑位 | 典型现象 | 根本原因 | 可执行修复 | 实测降幅 |
| --- | --- | --- | --- | --- |
| 1. 工具大返回直塞 | 单步上下文暴涨 30k | 未剥离原始 JSON 只存指针 | 仅在草稿留摘要与 URI | 单步 Token 降 82% |
| 2. 旧草稿未标作废 | 跨步指标口径打架 | 原地覆盖丢了状态标签 | 改用追加事件加 supersedes_id | 口径错误降 91% |
| 3. 检索无状态过滤 | 召回已放弃的旧方案 | 向量相似度高于状态权重 | 强制先按 status 过滤再排序 | 无效召回降 76% |
| 4. 重试写重复草稿 | 同一结论出现 3 遍 | 缺少幂等键与唯一约束 | 写前 SET NX 加主键防重 | 冗余事件降 95% |
| 5. 模型自摘要失真 | 猜测被写成已核验 | 摘要器丢失不确定性标记 | 规则提取加独立 verified 字段 | 幻觉率降 68% |
| 6. 归档误删核心事实 | 续跑丢失关键映射 | 按时间一刀切清空旧行 | verified 卡片豁免时间清理 | 续跑故障清零 |

## 八、上线前检查清单与成本收益

从 2 个试点任务扩到 14 个生产 Agent，我们沉淀了一份可在 CI 与发布评审中直接勾选的检查清单。凡是改动 Prompt 组装或草稿本接口的提交，都要先跑完本地回放集再放量。

### 8.1 上线前检查清单

- [ ] 确认所有写入均带 `task_id`、`step_no`、`status` 与确定性幂等键。
- [ ] 确认主上下文组装只读取白名单状态，禁止把整张草稿表字符串化拼接。
- [ ] 确认大体积工具输出已转存对象存储，草稿内仅留摘要和可追溯 URI。
- [ ] 确认召回工具默认过滤 `superseded` 与 `rejected`，且返回总量受 Token 预算硬截断。
- [ ] 确认计划状态更新走版本乐观锁，冲突时重载投影而非盲写覆盖。
- [ ] 确认 `verified` 事实卡片不受定时清理影响，历史归档保留完整回放索引。
- [ ] 确认监控大盘同时统计上下文 Token 分位、草稿写入失败率与召回命中延迟。
- [ ] 确认保留 30 条真实线上故障样本做回归，验证新旧版本状态一致后再全量切换。

这些检查项已经固化成了发版前脚本。其中白名单注入和回放回归两条最好用自动化断言兜底：CI 阶段直接对新版本提示词跑 30 条历史样本，统计注入 Token 分位与关键事实保留率，不达标立即阻断发版，不再依赖人工目测。

下面是一段上线后的标准诊断输出样例，方便运维一眼判断草稿本是否健康：

```text
[scratchpad-health] task=audit_20261219_009 status=ok
  active_drafts=9  verified_facts=14  superseded=21
  hot_tokens=2740  injected_tokens=3310  budget_limit=4200
  recall_p95_ms=21.4  write_p99_ms=14.8  dedup_hits_today=37
  last_archive_run=2026-12-27T02:15:00Z
```

### 8.2 改造成本与实测收益

引入草稿本模块总共写了约 1,150 行核心代码，包括事件表、幂等写入、白名单注入器和归档脚本，开发与压测周期 9 个工作日。对一个日跑 4.5 万次多步任务的 Agent 平台来说，投入很快就被算力和延迟收益覆盖。

改造前后对比非常直观：平均主上下文从 89k Token 降到 13.4k Token，单任务成本从 0.19 美元降到 0.038 美元；首字延迟 P99 从 4.7 秒降到 1.1 秒，端到端任务成功率由 76.5% 提升到 94.9%。

最后提醒一句成本审计口径。只看平均成本容易被长尾大任务掩盖，我在周报里特意同时列出 P50 与 P95 单任务成本：改造后 P50 从 0.04 美元降到 0.011 美元，P95 从 1.12 美元降到 0.19 美元，月度推理账单实打实降了 73%。

最让我意外的是调试体验的改善。过去定位一次脏数据事故得翻几十轮对话日志，现在按 `task_id` 拉出结构化草稿时间线，哪一步推导、何时推翻、依据什么证据一目了然。只要坚持“主上下文最小化、外部草稿结构化、状态流转强约束”这三条原则，Agent 跑得再深也不会变成一锅粥。
