# LangGraph 长期跨会话记忆实战：Store 命名空间与画像更新

> 上线智能客服第三周，用户换了个新会话问“还是按上次说的地址发”，Agent 一脸茫然地重新追问省市区——短期 `Checkpointer` 只保住了当前对话线程，跨会话的人设、偏好和历史承诺全丢了。更惨的是，我们第一版硬上长期记忆后，又因为命名空间漏带租户 ID，导致 A 公司的审批偏好串到了 B 公司的对话里。

做企业级 Agent 时，很多人把“有记忆”等同于“把历史塞进 `Checkpointer`”。短期线程状态和跨会话长期记忆是两套不同的存储模型，强行混用，不是上下文爆表，就是换个 `thread_id` 彻底失忆。

本文拆解我在 LangGraph 生产项目落地 `Store` 长期记忆的完整方案：三段式命名空间、带向量检索的 `PostgresStore`、旁路异步更新、可观测指标与合规擦除。

## 一、为什么短期检查点扛不住跨会话记忆

很多人搭完图就给 `compile(checkpointer=...)` 配上 Postgres 检查点表，以为记忆问题解决了。这只在单次会话里成立；一旦用户明天重开新会话，`thread_id` 一变，图状态立刻归零。

### 1.1 线上会话断裂的真实账单

去年 Q4 我们在 B 端采购 Copilot 上统计过：单周 18,400 个会话里，63% 的活跃用户会在 72 小时内开启新线程。每次都要重新确认“默认币种、供应商黑名单、审批抄送人”，平均多出 2.8 轮无效追问。

按每轮 3,200 输入 Token、日均 2,600 会话算，光是重复确认偏好每月就多烧约 4,100 元调用费，首轮任务完成率掉了 14.6%。更麻烦的是“隐性承诺丢失”，比如“报销超 5,000 元自动标记财务复核”这种规则不该死在旧 `thread_id` 里。

### 1.2 短期与长期存储职责边界

在 LangGraph 里，`Checkpointer` 和 `Store` 是正交组件。前者按 `checkpoint_id` 串联单条线程快照，支持断点续跑与人工介入；后者是跨线程的键值加语义文档库，按 `namespace` 元组做逻辑隔离。

若硬用 `Checkpointer` 拉最近 5 个线程的历史拼进 prompt，不同会话的旧指令会打架，首字延迟（TTFT）也会从 680ms 飙到 2.9s。

```mermaid
flowchart LR
    U[用户请求] --> G[LangGraph 主图]
    G <--> CP[(Checkpointer\nthread_id 级状态)]
    G -->|按需 recall| ST[(Store 长期记忆\nnamespace 隔离)]
    G --> R[返回用户响应]
    G -.->|异步事件| W[旁路画像提取 Worker]
    W -->|校验与合并| ST
```

边界划清后主链路立刻清爽：短期对话靠 `Checkpointer`，长期事实与用户画像全进 `Store`。下表是我们用来统一口径的职责对照表。

| 对比维度 | Checkpointer（短期状态） | Store（长期记忆） |
| --- | --- | --- |
| 核心主键 | `thread_id` + `checkpoint_id` | `namespace` 元组 + `key` |
| 生命周期 | 随单次会话结束归档，通常 7～30 天 | 跨会话持续演化，按策略 TTL 或显式删除 |
| 查询方式 | 精确读取最新快照或回放历史步 | 精确 `get` / 前缀 `list_namespaces` / 向量 `search` |
| 写入时机 | 每个图节点执行后同步落盘 | 主流程按需显式写，或旁路队列异步合并 |
| 典型内容 | `messages`、中间工具返回值、审批暂停态 | 用户画像、硬性偏好、项目术语表、历史纠偏结论 |
| 单条体积建议 | 允许随对话增长，定期裁剪摘要 | 严格控制在 300～1,500 字符的原子文档 |

这也决定了合规删除粒度：用户注销时只需按 `namespace` 前缀精准擦除长期记忆，检查点表则交由定时过期清理。

## 二、分层架构与命名空间设计规范

`Store` 只有 `put`、`get`、`delete`、`search` 四个核心方法。正因过于自由，前期团队最容易把 `namespace` 拼得五花八门，半年后根本查不清哪条记忆归谁。

### 2.1 三段式命名空间核心约定

三次重构后，我们把 `namespace` 收敛为规范结构：`(<tenant_id>, <scope>, <owner_id>, <category>)`。每段都必须是小写 ASCII 字符串，严禁放入昵称、邮箱原文或斜杠。

第一段必须是 `tenant_id`：同一自然人可能同时属于两家客户公司，漏带租户边界的前缀检索会直接造成跨租户数据泄露。

```python
from dataclasses import dataclass
import re

SEG_RE = re.compile(r"^[a-z0-9][a-z0-9_-]{0,47}$")

@dataclass(frozen=True)
class MemoryScope:
    tenant_id: str
    scope: str        # user | team | project
    owner_id: str
    category: str     # profile | preference | fact | episodic

    def to_namespace(self) -> tuple[str, str, str, str]:
        parts = (self.tenant_id, self.scope, self.owner_id, self.category)
        for seg in parts:
            if not SEG_RE.match(seg):
                raise ValueError(f"非法 namespace 段: {seg!r}")
        if self.scope not in {"user", "team", "project"}:
            raise ValueError(f"不支持的 scope: {self.scope}")
        return parts
```

这层正则校验帮我们在评审前拦掉了十几次低级失误，尤其能防住 `tenant_id=""` 或通配符 `*` 退化到全局空间。

### 2.2 租户隔离与键名防冲突设计

很多同学图省事用 UUID 当 `key`，每次提到“偏好简体中文”都新插一条，两周后同一用户底下堆出 40 条重复偏好，Top-5 全被占满。

我们的策略很清晰：**单槽位画像**用固定键（如 `core_profile`、`approval_rule`）；**多条目事实**用确定性哈希键 `sha256(f"{subject}:{predicate}")[:16]`。

| 记忆类别 | namespace 示例 | key 生成策略 | 写入模式 | 推荐 TTL |
| --- | --- | --- | --- | --- |
| 基础画像 | `("acme", "user", "u_1024", "profile")` | 固定键 `core_profile` | 合并更新 | 永久（随注销删） |
| 表达偏好 | `("acme", "user", "u_1024", "preference")` | `pref_<topic>` 固定键 | 置信度覆盖 | 180 天未更新衰减 |
| 业务事实 | `("acme", "project", "p_88", "fact")` | 属性哈希 `f_<hash16>` | 增量新增+纠偏失效 | 90 天复核 |
| 情景摘要 | `("acme", "user", "u_1024", "episodic")` | `ep_<yyyymmdd>_<tid8>` | 只追加不覆盖 | 30～60 天过期 |
| 团队规范 | `("acme", "team", "t_fin", "fact")` | 制度编码 `policy_<code>` | 仅管理员可写 | 按文档版本 |

这样写入天然幂等，队列抖动重投 3 次也只会命中同一条记录，不会悄悄膨胀。

### 2.3 多类型记忆目录横向对比

文档 `value` 别只塞一句 `{"text": "..."}`，否则后续做时间衰减、溯源和人工纠偏根本无从下手。线上要求所有记忆必须携带最小元数据字段。

```json
{
  "content": "报销单超过 5000 元时需默认提醒抄送财务总监，输出用要点列表。",
  "slot": "approval_rule",
  "memory_type": "preference",
  "confidence": 0.92,
  "hit_count": 7,
  "status": "active",
  "source_thread_id": "th_9f3c2a1b",
  "updated_at": "2026-12-18T09:15:30Z",
  "expires_at": "2027-06-16T09:15:30Z",
  "version": 3
}
```

关键是 `status` 和 `confidence`：旧偏好被推翻时不要硬删，标为 `superseded` 并递增 `version`，排障时能一眼看出变更轨迹。

## 三、生产级存储部署与语义检索配置

开发用 `InMemoryStore` 很爽，生产必须上持久化后端。官方 `langgraph-checkpoint-postgres` 内置 `AsyncPostgresStore`，装好 `pgvector` 就能在一个库里同时搞定精确读写和向量召回。

### 3.1 表结构初始化与向量索引

很多人只调了 `await store.setup()` 却忘了传 `index` 参数，导致 `asearch(..., query=...)` 退化或报错。线上我们用 1024 维中文 Embedding，并把 `index.fields` 限定在 `["content"]`，避免元数据污染向量距离。

```yaml
memory_store:
  backend: postgres
  dsn_env: LG_STORE_PG_DSN
  pool:
    min_size: 4
    max_size: 20
    max_idle_sec: 300
    command_timeout_ms: 1500
  index:
    dims: 1024
    embed_model: bge-m3-internal
    fields: ["content"]
    distance: cosine
  recall:
    top_k: 6
    min_score: 0.62
    max_chars: 1800
    half_life_days: 45
```

建表和建索引应放在发布流水线迁移脚本里执行一次，切忌多 Pod 启动时并发 `setup()`。我们曾在 8 个 Pod 滚动扩容时撞上 DDL 锁等待，导致 3 个 Pod 探针超时重启。

### 3.2 连接池与读写超时调优

下面这段初始化封装重点做好三件事：异步连接池上限、单次 SQL 超时，以及兼容 PgBouncer 的 `prepare_threshold=0`。

```python
from langgraph.store.postgres.aio import AsyncPostgresStore
from psycopg_pool import AsyncConnectionPool

async def build_store(dsn: str, embed_fn) -> AsyncPostgresStore:
    pool = AsyncConnectionPool(
        conninfo=dsn,
        min_size=4,
        max_size=20,
        open=False,
        kwargs={
            "autocommit": True,
            "prepare_threshold": 0,
            "connect_timeout": 3,
            "options": "-c statement_timeout=1500",
        },
    )
    await pool.open(wait=True)
    store = AsyncPostgresStore(
        conn=pool,
        index={"dims": 1024, "embed": embed_fn, "fields": ["content"]},
    )
    return store
```

加上 `-c statement_timeout=1500` 至关重要。记忆召回允许降级，PG 抖动超过 1.5 秒就果断跳过注入，保住主对话延迟。以下是 100 万条记忆、50 并发的压测对比。

| 存储方案 | 精确读 P99 | 语义检索 P99 | 单租户百万级成本 | 运维复杂度 |
| --- | --- | --- | --- | --- |
| `InMemoryStore` | 0.2ms | 不适用 | 进程重启即丢 | 无（仅限单测） |
| Postgres + HNSW | 4.8ms | 28.5ms | 低（复用业务 PG） | 低 |
| Postgres + IVFFlat | 5.1ms | 41.2ms | 低 | 中（需调 `lists`） |
| 独立向量库 + KV 双写 | 2.6ms | 16.0ms | 高（两套集群） | 高（一致性难保障） |

日活 10 万以内的 Agent 首选 Postgres + `pgvector` HNSW，省掉双写一致性，也能一条 SQL 搞定审计清理；总条数破 2,000 万且并发超 500 QPS 再考虑拆独立向量库。

## 四、用户画像异步提取与幂等合并策略

我们踩过的第一个大坑，是在主图末尾串行挂 LLM 抽取节点——原本 1.2 秒返回的回复，硬是多等 2.6 秒写完画像，体感直接崩溃。

### 4.1 旁路抽取避免主链路抖动

正确姿势是“主链路只读、旁路异步只写”：主回复落盘后，向 Redis Stream 或 Kafka 发一条轻量事件（耗时 `< 2ms`），再由独立 Worker 消费。

消费端我们加了三层预筛，避免每轮无脑调模型烧钱：

- **长度预筛**：纯寒暄或不足 12 字的轮次直接丢弃，过滤约 48% 无效事件。
- **防抖聚合**：同一 `thread_id` 在 60 秒内多轮追问合并抽取，避免写入半成品。
- **窗口限长**：仅喂最近 3 轮对话加已有画像摘要，输入控制在 1,200 Token 内。

三层叠加后，旁路提取的日均 Token 成本降了 71%，记忆信噪比反而更高。

### 4.2 画像增量合并与冲突裁决

最怕模型把临时指令误判成长期偏好，比如“这段翻成中文”覆写掉“用户惯用英语汇报”。因此合并逻辑必须写死在确定性代码里，而非全交给 LLM 拍板。

```python
from datetime import datetime, timezone

def merge_profile(old: dict | None, fact: dict) -> dict | None:
    if fact.get("confidence", 0) < 0.72 or fact.get("is_temporary"):
        return None
    now = datetime.now(timezone.utc).isoformat()
    if old is None:
        return {**fact, "version": 1, "hit_count": 0, "updated_at": now}
    if old["content"].strip() == fact["content"].strip():
        return {**old, "hit_count": old["hit_count"] + 1, "updated_at": now}
    if fact.get("explicit") or fact["confidence"] >= old["confidence"] + 0.08:
        return {**fact, "prev": old["content"], "version": old["version"] + 1, "updated_at": now}
    return old
```

两个阈值都是线上磨出来的：`0.72` 是最低准入置信度，`0.08` 是覆盖缓冲带，用来防措辞微调引发的反复抖动。

### 4.3 覆盖写与版本归档对比

关于“旧记忆怎么留底”，团队曾争论过要不要全量做双时间线（bi-temporal）图谱。结合我们自己的运维负担，下表对比了三种常见的更新策略，供你按业务合规等级取舍。

| 策略名称 | 存储开销 | 可追溯性 | 冲突修复成本 | 适用场景 |
| --- | --- | --- | --- | --- |
| 直接全量覆写 | 1× 最低 | 无（旧值即丢） | 高（误写难回滚） | 轻量个人助理、非关键偏好 |
| 槽位+`prev_content` | 1.3× 较低 | 可回溯上一版 | 低（单条即可还原） | 企业 Copilot、客服画像 |
| 完整版本链/双时间线 | 3×～6× 较高 | 完整审计轨迹 | 极低 | 金融、医疗、强审计业务 |

对大多数工程团队而言，第二种“槽位覆写 + 保存 `prev_content` 和 `version`”是最甜的平衡点。真遇上某个用户反馈“Agent 突然变傻了”，直接看一眼上一版内容就能定位是不是某次旁路提取误判。

## 五、记忆召回预算控制与注入提示词规范

长期记忆不是“查出来越多越好”。我们曾经在测试环境把 `top_k` 从 5 调到 20，结果模型反而更容易被半年前一条无关紧要的边缘事实带偏，甚至在回答当前问题时硬把用户的老爱好扯进来，显得很诡异。

### 5.1 混合打分与时间衰减策略

原始余弦分忽略了新旧和确定性。我们从 `asearch` 捞 `limit=12` 候选后做二次重排：`综合分 = 0.65×相似度 + 0.20×时间衰减 + 0.15×置信度`。衰减半衰期取 45 天，标注 `pinned: true` 的硬规则跳过衰减。

### 5.2 字符预算与相关性硬阈值

入 prompt 前过两道硬闸门：低于 `0.62` 直接丢弃（宁可不注也不注噪声）；总字符硬截断在 `1,800` 以内（约 600～850 个中文 Token）。

```python
import math
from datetime import datetime, timezone

def select_memories(items, limit=1800, min_sim=0.62):
    now, ranked = datetime.now(timezone.utc), []
    for it in items:
        s, v = float(it.score or 0), it.value
        if s < min_sim or v.get("status") != "active": continue
        ts = datetime.fromisoformat(v["updated_at"].replace("Z", "+00:00"))
        age = max((now - ts).total_seconds() / 86400, 0)
        dec = 1 if v.get("pinned") else math.exp(-0.693 * age / 45)
        w = 0.65*s + 0.2*dec + 0.15*v.get("confidence", 0.8)
        ranked.append((w, f"- {v['content']}"))
    out, n = [], 0
    for _, ln in sorted(ranked, reverse=True):
        if n + len(ln) + 1 > limit: break
        out.append(ln); n += len(ln) + 1
    return "\n".join(out)
```

注入时记得用明确分隔符包裹，并声明“本轮显式指令优先于历史记忆”，避免模型死守旧偏好顶嘴。

## 六、线上记忆漂移事故排查与可观测指标

长期记忆上线后最怕两类故障：一类是“记错了人”，另一类是“慢慢变蠢”。前者是硬伤，一旦发生就是安全事故；后者是软伤，往往在几周内悄悄腐蚀问答质量，等业务方投诉时表里早就塞满了垃圾条目。

### 6.1 一次串户事故完整复盘

上线第二个月，客服值班群突然炸了：有客户反馈助手回答里提到了另一家公司的内部结算账期。我们立刻拉取该 `thread_id` 的 Trace，顺着召回节点查日志，10 分钟就抓住了真凶。

```text
2026-11-04 14:22:08.412 WARN  memory.recall empty_tenant_fallback thread=th_8c21a user=u_559
2026-11-04 14:22:08.439 INFO  memory.recall namespace=("default","user","u_559","fact") hits=4
2026-11-04 14:22:08.440 WARN  memory.recall score_top1=0.81 src_key=f_91a0e32d ttl_left=74d
2026-11-04 14:22:08.441 ALERT audit.tenant_mismatch expected=acme got=default action=BLOCKED
```

根因让人哭笑不得：某个灰度接口忘了把网关 Header 里的 `tenant_id` 透传进 LangGraph 的 `RunnableConfig.configurable`，而老代码为了“容错”写了一句 `configurable.get("tenant_id", "default")`。更要命的是，几个内部测试账号在多个租户下复用了同一个 `user_id` 字符串，结果全部掉进了 `("default", "user", ...)` 这个共享池里互相读取。

事故复盘后，我们立下了一条铁律：**在多租户上下文解析里彻底禁止任何默认值兜底**。缺失 `tenant_id` 或 `owner_id` 时直接抛错阻断并打红点告警，绝对不允许回退到 `"default"` 或空元组。

### 6.2 核心监控指标与告警阈值

除了防串户，日常巡检我们还靠一组固定 SQL 盯着命名空间膨胀和低置信度脏记录。每晚凌晨跑一次，把超过阈值的大户和异常前缀推给运维看板。

```sql
SELECT
  prefix,
  count(*) AS total_docs,
  count(*) FILTER (WHERE (value->>'confidence')::float < 0.72) AS low_conf_docs,
  pg_size_pretty(sum(pg_column_size(value))) AS payload_size
FROM store
GROUP BY prefix
HAVING count(*) > 500
   OR count(*) FILTER (WHERE (value->>'confidence')::float < 0.72) > 20
ORDER BY total_docs DESC
LIMIT 20;
```

把监控指标拆到具体阈值上，才不会流于形式。下面这张表是我们在 Grafana 看板里实际配的告警线，团队值班直接按表处置。

| 监控指标 | 正常基线 | 告警阈值 | 处置动作 |
| --- | --- | --- | --- |
| `memory_recall_p99_ms` | 25～40ms | `> 120ms` 持续 3m | 检查 PG 连接池与 HNSW 缓存命中率 |
| `memory_recall_timeout_rate` | `< 0.1%` | `> 1%` 持续 5m | 开启召回熔断降级，保主对话延迟 |
| `memory_empty_tenant_errors` | `0` | `>= 1` 立即 | 阻断发布并定位漏传 `configurable` 入口 |
| `memory_docs_per_user_p99` | `< 120` | `> 400` | 检查哈希键去重与抽取防抖是否失效 |
| `memory_overwrite_conflict_rate` | `< 6%` | `> 15%` | 抽样核查提示词是否把临时指令误抽成画像 |

这套指标跑起来之后，我们再没等到用户投诉才发现问题。上个月有一次抽取模型微调升级后，冲突覆盖率在 2 小时内从 4.2% 跳到了 18.7%，告警直接拉住，立刻回滚了新提示词版本。

## 七、隐私合规删除与记忆生命周期治理

只要你把用户画像长期存在了数据库里，就必须回答合规团队的灵魂拷问：“用户发邮件要求彻底忘掉我，你怎么证明删干净了？”靠人工临时写 SQL 改库不仅慢，还很容易漏掉向量表或备份索引里的残留。

### 7.1 按命名空间级联擦除

我们把“遗忘权”做成了标准的内部管理接口，输入 `tenant_id` 与 `user_id` 即可同步清除 `store` 精确键值和 `store_vectors` 对应嵌入行，同时把该用户的记忆缓存 key 从 Redis 驱逐。最后还要再查一次确认计数归零，并把删除回执写进审计表。

```bash
# 1. 触发业务侧级联擦除接口（含 store + store_vectors + 缓存）
curl -sf -X DELETE "https://internal-agent.example/v1/memory/acme/u_1024" \
  -H "Authorization: Bearer ${ADMIN_TOKEN}" \
  -H "X-Reason: gdpr_user_erasure"

# 2. 直连只读从库核验前缀与向量残留必须为 0
psql "${PG_RO_DSN}" -v ON_ERROR_STOP=1 -c \
  "SELECT count(*) AS left_docs FROM store WHERE prefix LIKE 'acme.user.u_1024.%';"
```

有一点需要提前和法务对齐：数据库底层的物理备份快照通常保留 7～14 天，无法实时改写单个行。因此回执里要写明“主从库及检索索引已即时不可见，冷备随滚动周期自然淘汰”，避免合规口径自相矛盾。

### 7.2 过期归档与冷热分层策略

不删旧记忆，数据库迟早会变成垃圾堆。我们按 `memory_type` 设计了分级生命周期：情景摘要（`episodic`）默认 45 天硬过期；普通业务事实（`fact`）90 天未命中（`hit_count` 未增长）则降级为 `archived` 不再参与默认召回；核心画像和团队规范保留常驻。

定期任务每晚分批删除（每批 `LIMIT 5000`，间隔 200ms），避免大事务 `DELETE` 把 PG 的 WAL 打满或触发长时间锁表。删除完顺便观察 `store_vectors` 的膨胀率，必要时在业务低峰执行 `VACUUM (ANALYZE)`，让 HNSW 索引的检索速度维持在稳态。

## 八、六个高频坑与上线前检查清单

整篇文章收尾前，我把项目里真正交过学费的六个坑压缩成一张速查表，并附上一份能直接带进评审会的上线前检查清单。

### 8.1 长期记忆六个高频坑

| 序号 | 高频坑现象 | 根因定位 | 推荐修复方案 |
| --- | --- | --- | --- |
| 1 | 不同租户或用户互相串记忆 | `namespace` 漏带 `tenant_id` 或用了 `"default"` 兜底 | 强制三段/四段式校验，缺失字段直接抛错阻断 |
| 2 | `asearch` 查不出语义相似结果 | 创建 `AsyncPostgresStore` 时漏传 `index` 配置 | 显式声明 `dims`、`embed` 和 `fields: ["content"]` |
| 3 | 主对话首字延迟翻倍变慢 | 在主图末尾同步调用 LLM 提取并写库 | 改为对话结束后发队列事件，由旁路 Worker 异步合并 |
| 4 | 同一偏好在库里重复堆几十条 | 用随机 UUID 当 `key` 且无抽取防抖 | 固定语义键 + 属性确定性哈希键，加 60s 聚合窗口 |
| 5 | 临时任务指令覆写了长期偏好 | 无置信度阈值和临时意图识别 | 过滤 `< 0.72` 与 `is_temporary=true`，设 `0.08` 覆盖缓冲 |
| 6 | PG 滚动扩容或抖动拖死主服务 | 多 Pod 并发跑 `setup()` 且无 `statement_timeout` | 迁移脚本预建表，连接池强制加 `1500ms` 超时与熔断 |

### 8.2 生产上线前检查清单

- **命名空间校验**：已启用正则与枚举白名单校验，全局代码中搜索不到 `"default"` 作为 `tenant_id` 兜底。
- **表与索引预建**：`store` 与 `store_vectors` 已通过独立迁移脚本初始化，确认向量维度与模型输出严格一致。
- **连接池与降级**：已配置 `max_size`、`statement_timeout=1500ms`、`prepare_threshold=0`，超时可降级为无记忆回复。
- **旁路异步隔离**：画像提取运行在独立队列消费组，具备 12 字过滤、60s 防抖及重试幂等键。
- **召回预算闸门**：`min_score`、`max_chars` 和时间衰减均已开启，提示词里已声明“本轮指令优先于历史记忆”。
- **合规与审计**：已实测级联擦除接口，验证精确文档、向量索引及缓存同步归零，并配置好异常告警线。

做到这一步，你的 LangGraph 长期记忆就不再是演示 Demo 里的“偶尔记起一句话”，而是一套能抗多租户隔离、扛高并发抖动、经得起合规审计的生产子系统。下一步如果业务发展到需要跨 Agent 共享经验，只要在这套命名空间里再扩一个 `org` 层级，整个架构依然稳得住。
