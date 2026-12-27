# RAG 知识图谱混合增量更新实战：实体消歧与关系失效治理

> 去年底我们上线了企业级制度与产品 GraphRAG 问答库，累计 12 万篇文档、48 万实体节点和 130 万条关系边。初期跑得挺美，直到业务进入高频发版期：每次改几条 SLA 规则都要全量重建图谱，耗时 11 小时、烧掉 ¥1,600 抽取费。
> 更要命的是，一次新旧版本并行更新没清掉旧边，Neo4j 里同时躺着两条互相冲突的赔付比例，线上助手连续三天向客户报出已废止的旧标准。这篇复盘我们落地的混合增量更新、多级实体消歧和双时态关系失效治理方案。

## 一、全量重建瓶颈与增量更新边界

早期很多团队搭完 GraphRAG 都习惯靠“夜间全量重跑”糊弄过去。数据量只有几千篇文档时确实省事，一旦突破十万级文档且业务每周都有修订，全量重建立刻会变成研发和业务共同的噩梦。

### 1.1 盘点业务变更三类源头

我把线上连续 30 天的 6,400 次知识变更拉出来归类，发现真正需要“整篇推翻重抽”的比例其实非常低。

第一类是**局部文案修订**（占 61%）：比如修改联系人、调整措辞或补一个附件说明，只有 1～2 个切片内容变化，涉及实体通常不超过 5 个。

第二类是**条款替代与版本升级**（占 27%）：例如《2026 企业版 SLA》替代旧版，数值关系变了，必须精准让旧边失效、挂上新边，否则检索时必出矛盾回答。

第三类是**新增与整篇下线**（占 12%）：新产品上线要补子图；已废止公告要撤回它支撑的关系，但不能误伤被其他有效文档共同印证的共享实体。

### 1.2 量化全量重建真实代价

在立项改增量之前，我算了一笔硬账，直接用数据对比说服团队放弃“夜间全量跑批”思路：

| 对比维度 | 全量重建（改造前） | 混合增量更新（改造后） | 改善幅度 |
| --- | ---: | ---: | ---: |
| 日均变更处理耗时 | 11.2 小时 | 8.5 分钟（P95 14 分钟） | -98.7% |
| 单日实体关系抽取费 | ¥1,600 | ¥72 | -95.5% |
| 知识生效延迟（发布到可查） | T+1 次日凌晨 | ≤ 15 分钟 | 从天级到分钟级 |
| 旧规则冲突残留率 | 4.8% | 0.2% | 降低 95.8% |
| 支持精确回滚到历史时点 | 不支持 | 支持双时态回溯 | 满足审计要求 |

全量方案还有一个隐蔽的坑：抽取大模型本身存在非确定性，每次全量重跑都会把原本已经稳定对齐的实体 ID 洗一遍，导致下游手工标注的别名表和评估基线反复失效。

### 1.3 划分图与向量双写边界

做混合增量更新，最容易踩的坑是试图让向量库（Milvus/Qdrant）和图库（Neo4j）强行共享一套分布式两阶段事务。实践中这会让吞吐雪崩且极难运维。

我的做法是**以 PostgreSQL 变更账本为唯一事实源（Source of Truth）**，采用事件驱动的最终一致架构：文档切块后先写变更事件和内容哈希，再异步扇出到向量索引、图谱三元组抽取与社区摘要局部刷新。

```mermaid
flowchart TD
    A[文档变更事件] --> B[切块级SHA256差分]
    B --> C{变更类型}
    C -->|无变化| D[跳过并记审计]
    C -->|新增/修改| E[向量库UPSERT与三元组抽取]
    C -->|删除/撤回| F[标记来源引用失效]
    E --> G[三级实体消歧与别名对齐]
    G --> H[Neo4j双时态写入新边]
    F --> I[冲突边与孤儿节点软失效]
    H --> I
    I --> J[受影响社区局部重算摘要]
    J --> K[图与向量一致性对账]
```

整条链路里，任何一步失败都可以凭幂等键单独重放，不会把另一侧写脏。而且查询端只读 `status='active'` 且落在有效时间窗口内的数据，天然屏蔽半成品中间态。

## 二、文档指纹与变更捕获流水线

增量更新能不能省钱，第一道闸门就在“别重复抽取没变的内容”。我们把指纹粒度从“整篇文档”下沉到了“语义切块”，抽取成本直接先砍掉一大半。

### 2.1 内容哈希与切块级差分

过去一篇 30 页的白皮书只改了第 2 页的一个错别字，整篇文档 MD5 就变了，触发全部 45 个切片重跑 LLM 抽取。

改成切块级差分后，我们对每个切片先做轻量规范化（去首尾空白、统一全半角标点、忽略页眉页脚动态日期），再算 SHA-256 指纹。与上次版本的指纹集合做差集，只把真正 `added` 的新块送去抽取，把 `removed` 的旧块送进来源引用回收队列。

这里有个小经验：为了避免第 2 段加了两句话导致第 3～45 段偏移错位、哈希全变，我们优先按**标题章节树**切块（Markdown H2/H3 或 Word 大纲级别），而不是死板地按固定 500 字符滑窗硬切。

### 2.2 抽取任务幂等键设计

消息队列里难免出现网络抖动导致的重复投递。如果抽取任务不带幂等键，同一切片被消费两次就会烧两份钱，还可能往图谱里插两条一模一样的关系边。

我规定每条变更任务的幂等键由 `doc_id + doc_version + chunk_hash + extractor_ver` 拼接而成。其中加上 `extractor_ver` 非常重要：以后升级抽取提示词时，只需要递增版本号就能精确重跑指定范围，不会和历史缓存撞车。

下面这段 Python 代码实现了切块级规范化差分，并生成带幂等键的增删事件列表：

```python
import hashlib, re

def chunk_hash(text: str) -> str:
    norm = re.sub(r"\s+", " ", text.replace("\u3000", " ").strip())
    return hashlib.sha256(norm.encode("utf-8")).hexdigest()[:24]

def diff_chunks(doc_id: str, ver: int, old_h: set[str], new_texts: list[str], ext="e3"):
    new_h = {chunk_hash(t) for t in new_texts}
    up = [("upsert", doc_id, ver, h, f"{doc_id}:v{ver}:{h}:{ext}") for h in new_h - old_h]
    rv = [("revoke", doc_id, ver, h, f"{doc_id}:v{ver}:{h}:rev") for h in old_h - new_h]
    return up + rv
```

线上跑下来，日常改版文档平均只有 14% 的切片命中 `upsert`，86% 的未改动切片在入队前就直接被跳过，连嵌入模型都不用调。

### 2.3 死信重试与版本水位

并发更新同一篇文档时，最怕乱序问题：用户刚发了 `v11`，结果网络重试把慢吞吞的 `v10` 晚了半分钟投进去，把新规则又给覆盖回去了。

我们在每条变更事件里强校验 `doc_version` 单调水位。消费者落库前先查 PostgreSQL 账本里的 `current_version`：凡是 `event.version < current_version` 的旧事件，直接记入审计表并丢弃，绝不允许回退覆盖。

下面是一条生产环境标准的增量变更事件 JSON 载荷，包含溯源字段、水位版本和失效策略提示：

```json
{
  "idem_key": "pol_sla_2026:v12:9f3a81c0d4e2:e3",
  "doc_id": "pol_sla_2026",
  "doc_version": 12,
  "supersedes_doc_id": "pol_sla_2025",
  "action": "upsert",
  "effective_from": "2026-10-01T00:00:00Z",
  "chunk_id": "sec-4.2-p1",
  "chunk_hash": "9f3a81c0d4e2",
  "extractor_ver": "e3",
  "retry_count": 0
}
```

对于单次抽取连续失败超过 3 次（比如 JSON 格式畸形或模型限流）的切片，不要无限堵在主队列，而是自动路由进死信队列并触发告警，确保同一批次里其余 99% 的正常切片先完成更新。

## 三、多阶段实体消歧与合并策略

增量更新如果不做实体消歧，三个月后你的知识图谱里就会同时躺着 `阿里云OSS`、`Aliyun OSS`、`对象存储OSS` 和 `OSS服务` 四个孤立节点。图遍历一断，GraphRAG 的多跳优势直接归零。

### 3.1 规范化归一化与别名表

我把实体消歧拆成漏斗式的三级流水线，越往后越精准也越贵，让低成本层尽量吃掉 80% 以上的流量。

第一层是**规则归一化 + 企业别名表**。抽取结果先过大小写统一、括号简称拆解（如 `检索增强生成（RAG）` → 主名+别名）和全半角清洗，再查 PostgreSQL 维护的标准别名词典。命中唯一标准 ID 时直接对齐，延迟不到 2ms。

### 3.2 向量召回与上下文裁决

没命中词典的新实体，进入第二层**向量相似度召回**。我们拼装 `实体名 + 实体类型 + 简短上下文描述` 编码成向量，在同类型约束下召回 Top-5 候选实体。

这里一定要加**类型强约束**：例如 `产品` 不能和 `机构` 随意合并，`错误码` 不能和 `指标名` 混为一谈。加上约束后，假阳性候选立刻少了六成。

| 消歧层级 | 匹配方式 | 典型占比 | 精确率 | 单次耗时 | 决策动作 |
| --- | --- | ---: | ---: | ---: | --- |
| L1 词典与规则层 | 规范化 + 别名表精确匹配 | 54% | 99.3% | < 2ms | 直接绑定 `canonical_id` |
| L2 向量相似度层 | 同类型 Top-5 向量 + 字符相似度 | 29% | 96.8% | 18ms | `score ≥ 0.90` 自动合并 |
| L3 LLM 上下文裁决 | 灰区（0.76～0.90）对比两侧证据句 | 14% | 94.5% | 620ms | 高置信合并，否则新建 |
| L4 人工复核队列 | 高影响力实体（度数 > 50）冲突 | 3% | 99.8% | 异步 | 暂存待审，防级联误合并 |

从表里能看出，把高影响力实体（节点度数大于 50 的核心产品或大客户）在灰区时拦截进人工复核非常值。普通边缘节点合错了影响面很小，但核心节点一旦误合并，相当于瞬间把两张完全不相关的子图焊在一起。

### 3.3 合并日志与可逆拆分

早期我犯过一个错误：发现 `A` 和 `B` 是同一个实体，就直接把图上的边改挂到 `A` 并删掉 `B`。后来发现其实 `A` 是集团总公司、`B` 是独立子公司，想拆回去时根本分不清哪条边原本属于谁。

现在我们每次合并都会保留一条不可变的 `entity_merge_log`，并把每条边的原始抽取提及名 `raw_subject / raw_object` 固化在边属性里。真发生误合并时，按日志即可无损拆分回原状。

```python
def resolve_entity(mention: dict, dict_fn, vec_fn, llm_fn):
    hit = dict_fn(mention["norm_name"], mention["entity_type"])
    if hit:
        return hit, "L1_DICT"

    cands = vec_fn(mention["embed_text"], entity_type=mention["entity_type"], top_k=5)
    if not cands or cands[0]["score"] < 0.76:
        return None, "NEW_ENTITY"
    if cands[0]["score"] >= 0.90:
        return cands[0]["canonical_id"], "L2_VEC_AUTO"

    v = llm_fn(mention, cands[:3])
    if v["match"] and v["confidence"] >= 0.85:
        return (None, "PENDING_REVIEW") if v.get("target_degree", 0) > 50 else (v["canonical_id"], "L3_LLM")
    return None, "NEW_ENTITY"
```

灰区阈值 `0.76～0.90` 不是拍脑袋定的，我们拿 400 对人工标注的实体对画出精确率-召回率曲线后选的平衡点。换不同行业的语料（如医药缩写密集区），建议重新校准一次。

## 四、关系双时态建模与失效治理

增量更新里最容易出线上事故的不是“加不进去”，而是“旧的退不干净”。开头提到连续三天报出旧 SLA 赔付比例，根因就是图谱只有 `CREATE/MERGE` 逻辑，没有完整的关系失效与双时态模型。

### 4.1 区分生效期与入库时间

我把所有关系边改造成**双时态（Bi-temporal）结构**，每条边至少携带四个核心时间与状态属性：`valid_from`（业务生效时间）、`valid_to`（业务失效时间，空值表示当前有效）、`tx_time`（系统入库时间）、`status`（`active` / `superseded` / `revoked`）。

为什么要同时存业务时间和系统时间？因为企业经常提前一周发布下月才生效的新制度。只靠入库时间，会在发布当天就错误覆盖掉仍在生效期的现行政策。

### 4.2 冲突边检测与软失效

并不是所有关系都是“一对多可共存”的。像 `产品 — 包含组件 → 模块` 可以同时挂十条，但 `产品 — SLA赔偿比例 → 数值` 这种**函数型（单值）关系**，在同一生效窗口内绝不能同时存在两条不同取值。

我们维护了一份单值关系白名单。每当新边写入时，先查同起点、同关系类型且 `status='active'` 的旧边；如果发现取值冲突且新文档版本更高或声明了 `supersedes_doc_id`，就把旧边软失效（标 `superseded` 并填上 `valid_to`），再挂入新边。

| 关系失效场景 | 判定条件 | Neo4j 处置动作 | 检索默认可见性 |
| --- | --- | --- | --- |
| 直接替代（新旧冲突） | 单值关系白名单且新值 ≠ 旧值 | 旧边标 `superseded`、填 `valid_to`，写 `REPLACED_BY` | 仅新边可见 |
| 多版本并存 | 明确属于不同适用期或不同套餐 | 两条边均保持 `active`，用 `valid_from/to` 区分 | 按提问日期过滤 |
| 来源文档撤回 | 某边 `source_chunks` 清空（无其它文档佐证） | 边标 `revoked`、记录撤回原因 | 默认不可见 |
| 延迟冷归档 | 失效超过 180 天且无审计热点查询 | 导出对象存储 Parquet 后移出热图 | 仅离线审计可查 |

这套规则落地后，既避免了物理 `DELETE` 破坏审计追溯，又让默认检索彻底告别了新旧口径打架。

### 4.3 孤儿节点与悬空边回收

文档持续下线半年后，图里会出现不少度数为 0 的孤儿节点。我们不建议在每次增量事务里实时删节点（容易误删正被并发任务引用的新节点），而是每天凌晨跑一次幂等回收任务。

下面这段 Cypher 语句同时完成了单值冲突边的软失效与新边挂载，保证写入逻辑原子可执行：

```cypher
MATCH (s:Entity {id: $src_id})
OPTIONAL MATCH (s)-[old:REL {type: $rel_type, status: 'active'}]->(o:Entity)
WHERE $is_functional = true AND o.id <> $dst_id
  AND coalesce(old.doc_version, 0) <= $doc_version
SET old.status = 'superseded',
    old.valid_to = $valid_from,
    old.superseded_by = $new_edge_id
WITH s
MATCH (d:Entity {id: $dst_id})
MERGE (s)-[n:REL {edge_id: $new_edge_id}]->(d)
SET n.type = $rel_type,
    n.status = 'active',
    n.valid_from = $valid_from,
    n.doc_version = $doc_version,
    n.source_chunks = $chunks,
    n.tx_time = datetime();
```

这里顺带提醒一句：**共享边必须做多来源引用计数（`source_chunks` 集合）**。只有当某个切片被撤回后，移出该切片导致 `source_chunks` 彻底变空，才允许把这条边标为 `revoked`。

## 五、向量库与图索引的一致性协调

混合 RAG 的回答同时依赖向量检索的文本块和图谱遍历的子图摘要。如果图谱里某条旧关系已经失效，但向量库里还躺着旧切片，或者 GraphRAG 的社区摘要还是上个月生成的，大模型照样会被旧数据带偏。

### 5.1 事务外发与两阶段提交

为了避免双写一半崩溃，我们在 PostgreSQL 变更账本里采用标准的 **Outbox 外发模式**。业务数据变更和待发送任务写在同一个本地事务里，后台调度器轮询未确认事件，分别推动向量库 UPSERT 和图谱更新。

只有两侧都回传了相同的 `doc_version` 确认位，任务状态才推进到 `synced`。在此之前，如果用户正好发起查询，查询层会优先按版本号一致的快照过滤，降低新旧夹杂的概率。

### 5.2 图谱社区摘要局部刷新

如果你用的是 Microsoft GraphRAG 或类似的 Leiden 社区摘要架构，增量更新最大性能瓶颈往往不是抽取实体，而是**每次更新都重跑全图社区聚类和摘要生成**。

我们的优化办法是记录每个社区的受影响实体集合（脏标记机制）：

- 当次增量变动影响的节点数 `< 30` 且未破坏社区桥接边时，只把关联的 1～3 个社区标为 `dirty`，异步重生成这几个社区的文本摘要。
- 仅当脏社区占比超过 15% 或每周日低峰期，才触发一次全图 Leiden 社区重划分，把日常刷新耗时从 40 分钟压到了 3 分钟以内。

```yaml
incremental_pipeline:
  batch_window_seconds: 120
  chunk_diff:
    strategy: heading_tree
    normalize_punctuation: true
  disambiguation:
    vec_auto_merge: 0.90
    llm_gray_zone: [0.76, 0.90]
    protect_degree_gt: 50
  community_refresh:
    dirty_only_mode: true
    full_recluster_dirty_ratio: 0.15
    weekly_cron: "0 3 * * 0"
  consistency:
    outbox_poll_seconds: 5
    max_retry: 3
```

### 5.3 查询端时态与版本过滤

很多团队辛辛苦苦做好了双时态标记，结果在写检索查询时忘记带上 `status = 'active'` 和时间窗条件，白忙活一场。

我建议把时态过滤直接封装进统一的图查询网关里，不允许业务代码裸写 `MATCH (a)-[r]->(b)`。同时用 PostgreSQL 维护一张轻量审计账本，随时能核查某篇文档或某类关系的状态漂移：

```sql
SELECT
    r.rel_type,
    r.status,
    COUNT(*) AS edge_cnt,
    SUM(CASE WHEN r.source_chunks_cnt = 0 AND r.status = 'active' THEN 1 ELSE 0 END) AS ghost_active_cnt,
    MAX(r.tx_time) AS latest_tx
FROM kg_edge_ledger r
WHERE r.updated_at >= NOW() - INTERVAL '7 days'
GROUP BY r.rel_type, r.status
ORDER BY ghost_active_cnt DESC, edge_cnt DESC;
```

重点盯 `ghost_active_cnt`（引用来源已经归零但状态还是 `active` 的幽灵边）。正常情况下这个数字必须恒等于 `0`，一旦大于 0 就说明撤回链路漏消费了。

## 六、冲突回放压测与一致性对账

增量系统最怕“平时跑着挺顺，连更十个版本后图谱悄然腐烂”。上线前我们专门设计了一套可重复回放的冲突压测与日常对账机制。

### 6.1 构造四类典型回归用例

我们在预发环境建了 200 篇模拟制度文档，编排了四类最容易打挂增量管线的并发剧本：

1. **乱序投递**：故意先投 `v5`、隔 2 秒再投 `v4`，断言最终图谱和向量库仍以 `v5` 为准。
2. **多源共引撤回**：文档 A 与 B 同时支撑一条事实边，仅删除 A，断言该边保持 `active`；再删 B，断言该边立刻变 `revoked`。
3. **跨文档数值替代**：新文档声明替代旧文档并修改 SLA 百分比，断言旧边变 `superseded` 且线上问答仅引用新数值。
4. **同名异义干扰**：故意混入同简称但不同 `entity_type` 的新实体，断言不会发生误合并。

每次改动消歧阈值、Cypher 模板或抽取提示词，都要跑完这套剧本才允许合入。

### 6.2 自动化对账与漂移告警

线上我们每天凌晨用巡检脚本抽样核对三方状态：PostgreSQL 账本（已发布有效文档）、向量库（对应 `doc_version` 的活跃切片）以及 Neo4j（对应活跃边数与无孤儿状态）。

```bash
set -euo pipefail
echo "[1/3] running pg vs vector vs neo4j parity check..."
python scripts/kg_parity_check.py \
  --sample-docs 500 \
  --max-drift-rate 0.005 \
  --report reports/parity_$(date +%F).json

echo "[2/3] checking ghost active edges..."
python scripts/check_ghost_edges.py --fail-on-nonzero

echo "[3/3] verifying replay golden scenarios..."
pytest tests/test_kg_incremental_replay.py -q
```

如果抽样漂移率超过 `0.5%`，脚本直接发企业微信告警并附带缺失的 `doc_id` 列表，运维同学一条命令就能针对这些脏文档触发幂等重放修复。

```python
def compare_doc_parity(doc_id: str, pg_state: dict, vec_chunks: set[str], kg_chunks: set[str]) -> dict:
    expected = set(pg_state["active_chunk_hashes"])
    missing_in_vec = expected - vec_chunks
    stale_in_vec = vec_chunks - expected
    missing_in_kg = expected - kg_chunks
    stale_in_kg = kg_chunks - expected
    ok = not (missing_in_vec or stale_in_vec or missing_in_kg or stale_in_kg)
    return {
        "doc_id": doc_id,
        "ok": ok,
        "missing_vec": len(missing_in_vec),
        "stale_vec": len(stale_in_vec),
        "missing_kg": len(missing_in_kg),
        "stale_kg": len(stale_in_kg),
    }
```

### 6.3 线上切换与回滚演练

切换期我们采用“双写影子期 7 天”策略：旧全量图库继续承接 100% 线上问答，增量新图库同步吃实时变更事件并每日比对答案一致性。确认新图库在冲突回答率、多跳召回率和延迟三项均占优后，才按 10% → 50% → 100% 分三步切流。

以下是混合增量方案全量上线后 30 天的实际运行数据：

| 30 天运行指标 | 目标阈值 | 实际观测值 | 达标情况 |
| --- | --- | --- | --- |
| 变更发布到双库可见 P95 | ≤ 15 分钟 | 11.4 分钟 | 达标 |
| 实体自动消歧精确率（抽检） | ≥ 95.0% | 96.6% | 达标 |
| 冲突/过时规则答复率 | ≤ 0.5% | 0.2% | 达标 |
| 图与向量抽样漂移率 | ≤ 0.5% | 0.14% | 达标 |
| 单日 LLM 抽取平均花费 | ≤ ¥150 | ¥78 | 远低于预算 |
| 局部社区摘要刷新耗时 P95 | ≤ 5 分钟 | 2.8 分钟 | 达标 |

## 七、落地中避开的六个高频踩坑

整个改造过程里，团队实打实踩过下面六个坑，整理成表供后续同学避雷：

| 编号 | 高频坑现象 | 根因定位 | 可执行规避方案 |
| --- | --- | --- | --- |
| 1 | 核心子图被误焊在一起 | 向量阈值过低且未拦高热度节点，把同名子公司合进母公司 | 强制加 `entity_type` 过滤；度数 > 50 节点灰区必须走人工复核 |
| 2 | 软删除后线上仍答旧规则 | Cypher 与向量检索接口漏带 `status='active'` 和时间窗 | 把过滤收拢到统一查询网关，禁止业务层裸写图查询 |
| 3 | 改一句导致全篇重抽 | 固定字数滑窗切块导致后续所有切片偏移与哈希全变 | 改为按 Markdown/Word 标题章节树切块，规范化后再算 SHA-256 |
| 4 | 重试任务覆盖了最新版本 | 消费者未校验 `doc_version` 单调水位，乱序消息回写旧值 | 入库前强校验 `event.version >= current_version`，旧版本直接丢弃审计 |
| 5 | 图谱更新了但宏观问答没变 | 只更新了点边，忘记把关联 GraphRAG 社区标 `dirty` 重算摘要 | 维护受影响社区脏标记队列，增量后只局部重算受影响社区 |
| 6 | 删文档误伤其它有效事实 | 物理删除了被多篇文档共同佐证的共享边或共享节点 | 每条边维护 `source_chunks` 集合，仅集合归零时才标 `revoked` |

## 八、增量上线前的完整检查清单

在把 RAG + 知识图谱增量更新切到生产流量之前，建议逐条核对以下八项检查：

- [ ] **唯一事实源确立**：PostgreSQL 变更账本同时记录 `doc_version`、切块哈希和 Outbox 投递状态。
- [ ] **幂等键含抽取版本**：任务幂等键包含 `extractor_ver`，防止后续升版与历史缓存冲突。
- [ ] **章节级切块差分**：已去掉空白与动态页脚噪音，验证改 1 段不会导致后续切片全量重抽。
- [ ] **实体消歧分级保护**：L1/L2/L3 阈值已在样本集校准，且每次合并均落 `entity_merge_log` 支持拆分。
- [ ] **双时态与单值冲突就绪**：边属性含 `valid_from/to`、`tx_time` 与 `status`，单值关系白名单已配置。
- [ ] **多来源引用防误删**：撤回仅移除对应 `source_chunks`，引用归零才软失效为 `revoked`。
- [ ] **查询端默认强过滤**：图查询和向量检索网关均默认过滤失效状态及非生效时间窗。
- [ ] **对账与回滚可演练**：每天自动运行三方漂移对账脚本，并验证过按 `doc_id` 幂等重放修复流程。

从全量重建切到混合增量更新后，最大的收获其实不只是省下 95% 的抽取账单，而是业务终于敢高频更新规则了——改完制度十几分钟就能精准生效、旧口径自动下线、出了误合并也能可逆拆分，这才是生产级 GraphRAG 真正站得住脚的地方。
