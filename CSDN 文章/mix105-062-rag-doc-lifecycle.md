# RAG 文档生命周期治理实战：软删除、版本过期与死链巡检

> 去年双十一前，一位财务同事拿到的旧版报销制度被写进了知识库，可制度早在三个月前就更新了。RAG 卡片信心满满地引用了作废条款，导致 14 笔差旅报销退单，客诉直接捅到管理层。复盘才明白：我们花大力气做检索重排，却没人管文档进来之后怎么退场。这篇记录我们如何补齐 RAG 文档全生命周期治理：状态机、软删除过滤、版本切流与每日死链巡检。

---

## 一、过期手册引发的线上事故

### 1.1 故障根因拆解

事故当天我们拉了检索日志逐条回放，发现“差旅住宿标准”这个问题 Top 3 结果里竟然有 2 条来自 2024 年的旧版 PDF，占比高达 41%。更离谱的是，旧版文件对应的上游内网页面其实早就返回 404 了，可向量库里那 386 个 chunk 还安安稳稳躺在那里。

根因并不复杂，一共四层失守。第一，入库任务只做新增和覆盖，根本没有软删除或下线机制；第二，旧版与新版的 `doc_id` 不同，文件名也只差后缀，无法自动判断“这是替代关系”。

第三，向量检索时没有过滤文档有效状态，因为当初没设计 `expires_at` 和 `deleted_at` 字段；第四，也没人定时巡检上游链接是否还活着、内容哈希有没有被静默改写。结果知识库看起来条数很丰富，实际每隔几个月就会混进一批过期垃圾。

### 1.2 治理目标与约束

这次治理我们定了四条硬约束：**任何下线操作先软删除再延迟物理回收，检索侧必须做到已删文档泄露率为零，同主题新版本上线期间允许检索抖动为 0，每日上游死链巡检误杀内网鉴权页为 0**。

同时不能牺牲线上响应速度。我们给检索接口定的 p95 上限是 180 毫秒，因此过滤条件必须尽量走向量库原生标量索引或分区裁剪，不能把所有结果拉回内存再靠 Python 过滤。

下面先看文档在整个系统中流转的状态机设计，所有其它机制都围绕这套状态和元数据字段展开，保证各个后台任务遵循同一份真相。

---

## 二、文档生命周期状态机设计

### 2.1 七态流转与宽限期

为了兼顾合规审计和应急回滚，我们取消了“删了就是没了”的物理删除语义，改造成七态生命周期。正常入库先进入 `draft`，分片与索引校验通过后切换为 `active`；新版本替换旧版本时，旧版进入 `superseded` 并保留 30 天供审计追溯。

当文档到达有效期或收到业务下线指令时，先进入 `soft_deleted`，此时它立刻从检索过滤中消失，但向量数据仍留在库里。宽限期设为 24 小时，期间运营误删可一键恢复；超过 24 小时后由异步回收任务进入 `purged` 并物理清理向量与分片原文。

如果上游页面变成死链或解析出错，文档先转 `expired` 并挂告警，由内容负责人确认是迁移还是彻底废弃。这套状态机用乐观锁 `version` 控制并发流转，避免两个后台任务同时修改同一文档状态。

```mermaid
stateDiagram-v2
    [*] --> draft: 上传或抓取
    draft --> active: 分片与抽样校验通过
    active --> superseded: 新版发布原子切流
    active --> soft_deleted: 业务下线或确认404
    active --> expired: 过期或连续校验异常
    superseded --> purged: T+30d 审计期满
    soft_deleted --> active: 24h宽限期内误删恢复
    soft_deleted --> purged: T+24h 异步物理回收
    expired --> active: 恢复有效或重新抓取
    expired --> soft_deleted: 人工确认废弃
    purged --> [*]
```

### 2.2 状态字段与可见规则

我们的原则很简单：**检索可见性完全由元数据表单一列决定，绝不依赖向量库里的注释文本或 tag 字符串**。向量库每条记录都冗余保存 `doc_id`、`tenant_id`、`doc_version`、`lifecycle_state`、`expires_at` 五个标量字段。

为什么要把 `lifecycle_state` 冗余进向量库？因为查询链路是直连 Milvus 或 PGVector 的，如果每次都要先查关系库拿有效 `doc_id` 列表再做 `IN` 过滤，当有效文档超过 2000 条时表达式会过长，延迟飙升到 400 毫秒以上。

因此切流时必须在同一个协调流程里同步更新关系库和向量库两条记录。对于强合规要求的租户，我们还额外要求 `expires_at > now()` 与 `lifecycle_state == 'active'` 双条件同时成立，绝不允许空值放行。

| 状态 | 是否可被检索 | 向量与原文保留 | 允许流转目标 | 典型触发场景 |
| --- | --- | --- | --- | --- |
| `draft` | 否（仅测试索引） | 临时索引区保留 | `active` / `purged` | 新文档批量导入中 |
| `active` | 是 | 永久索引区保留 | `superseded` / `soft_deleted` / `expired` | 正常在线服务 |
| `superseded` | 否 | 保留 30 天后清理 | `purged` | 新版本成功切流 |
| `soft_deleted` | 否 | 宽限 24 小时后清理 | `active` / `purged` | 业务下线或连续 404 |
| `expired` | 否 | 保留等待确认 | `active` / `soft_deleted` | 超过有效期或巡检告警 |
| `purged` | 否 | 全部物理删除 | 无（仅保留摘要审计） | 回收任务完成 |

---

## 三、租户隔离与向量软删除过滤

### 3.1 元数据与向量表结构

多租户知识库最怕跨租户误删和过滤漏项。我们在 PostgreSQL 里建三张核心表：文档主表 `rag_documents` 存租户、版本、状态、过期时间与内容哈希；分片表 `rag_chunks` 存稳定分片 ID 与向量库主键映射；事务发件箱 `rag_outbox` 保证删除与切流事件可靠外发。

分片 ID 的生成规则是整个版本治理的地基。我们不再用自增主键，而是用 `sha256(doc_id + ":" + chunk_index + ":" + content_sha256)[:24]` 生成稳定 ID，这样在增量更新时能直接比对差集，同一篇文档里未改动的段落无需重复调用 Embedding 接口。

关系库里的 `deleted_at` 和 `expires_at` 只做审计和调度依据，真正的检索过滤字段同步到向量库。为了防止两张库状态短暂不一致，所有状态变更必须通过发件箱异步确认或受控双写，禁止业务脚本手工改一边不管另一边。

```sql
CREATE TABLE rag_documents (
    doc_id VARCHAR(64) PRIMARY KEY,
    tenant_id VARCHAR(32) NOT NULL,
    source_url TEXT,
    title TEXT NOT NULL,
    version INT NOT NULL DEFAULT 1,
    state VARCHAR(16) NOT NULL,
    content_sha256 CHAR(64) NOT NULL,
    expires_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_docs_active ON rag_documents(tenant_id, state) WHERE state = 'active';

CREATE TABLE rag_chunks (
    chunk_id VARCHAR(24) PRIMARY KEY,
    doc_id VARCHAR(64) NOT NULL,
    doc_version INT NOT NULL,
    chunk_index INT NOT NULL,
    content_sha256 CHAR(64) NOT NULL,
    state VARCHAR(16) NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

### 3.2 检索前置过滤表达式

很多团队以为向量库“支持过滤”就等于没性能损失，实际压测里我把过滤条件放到 Milvus 的 `filter` 参数后，发现不建标量索引会导致全表扫描上下文，p95 直接翻倍。因此在建 collection 时，必须为 `tenant_id`、`lifecycle_state`、`expires_at` 建好标量索引，并开启分区键。

对于 PGVector 场景，过滤条件放在 SQL 的 `WHERE` 子句，PostgreSQL 查询优化器有时会先过滤再算距离，如果过滤后候选太少反而可能漏召回，所以我们在 `hnsw.ef_search` 之外配合 `iterative_scan = relaxed_order` 控制回表迭代上限。

我抽离了一个统一的过滤表达式构造器，业务侧只能传 `tenant_id` 和当前时间，绝不允许绕过它直接写裸查询。表达式每次拼装后还会做单元测试校验：只要 `state != active` 或 `expires_at <= now()`，召回集里必须一条都混不进来。

| 向量淘汰方案 | 删除生效延迟 | p95 检索延迟影响 | 索引膨胀控制 | 推荐适用场景 |
| --- | --- | --- | --- | --- |
| 立即物理 `DELETE` | 秒级但触发 compact | 高峰期抖动 30～80ms | 墓碑标记堆积明显 | 每日删除量 <500 条 |
| 软删除标量过滤 | 毫秒级（双写后） | 建好标量索引后 <8ms | 需定时批量物理回收 | 多租户在线高频读写 |
| 按时间分区整片 Drop | 分钟级（分区切换） | 几乎无影响 | 极其干净 | 按日/按月过期的归档库 |
| 独立索引双库切换 | 秒级（别名切换） | 切换瞬间无感 | 旧索引整库销毁 | 全量制度库集中改版 |

```python
# 检索前置过滤构造：强制绑定 tenant_id 与生命周期可见性
def build_milvus_filter(tenant_id: str, now_ts: int) -> str:
    if not tenant_id or not tenant_id.isalnum():
        raise ValueError("invalid tenant_id")
    return (
        f'tenant_id == "{tenant_id}" '
        'and lifecycle_state == "active" '
        f"and (expires_at == 0 or expires_at > {now_ts})"
    )

def build_pgvector_where(tenant_id: str, now_ts: int) -> str:
    return (
        f"tenant_id = '{tenant_id}' "
        "AND lifecycle_state = 'active' "
        f"AND (expires_at IS NULL OR expires_at > to_timestamp({now_ts}))"
    )
```

---

## 四、版本切流与增量替换策略

### 4.1 内容哈希与分片差集

制度文件改版时，往往只改其中两三段文字，其余 95% 内容压根没动。过去我们图省事，每次上传新版都整篇重切、全量调 Embedding，一份 180 页的手册花掉 6 分钟和 42 万 Token。

现在入库前先做规范化预处理：去页眉页脚、统一全半角与空白，计算整篇 `content_sha256`。如果整篇哈希与最新版本一致，直接判定为重复上传，只刷新 `source_checked_at` 就结束，连切分都不做。

若整篇有变化，再按段落切块并计算每个 chunk 的 `content_sha256`。对比上一版的 `active` 分片集合，只对新增和变更的 chunk 重新生成向量，未变分片直接复用原有 `chunk_id` 和向量，同时补齐最新 `doc_version` 映射。

### 4.2 蓝绿切流与原子切换

一个常见坑是边写边切流：旧版还在检索，新版先塞进了库。结果同一秒内新老条文都被召回，模型拼出前后矛盾的答案。为避免半成品污染，我们采用蓝绿版本切流，新版所有分片先以 `draft` 状态写入并绑定新的 `doc_version`。

写入完成后做三道自动校验：分片数不低于旧版的 80%；抽样 5 个固定问题走一版召回确认相关性；确认落库条数在向量库和关系库完全一致。三项全绿后，执行一次原子指针更新，把 `active_version` 从 N 切到 N+1。

原子切换的同时，旧版本所有分片的 `lifecycle_state` 改为 `superseded`，向量检索瞬间屏蔽旧版，又保留了未来 30 天的回滚能力。如果切换后发现新版本召回质量下降，只需把指针指回旧版本，一秒完成回退。

```python
# 增量分片差集计算与新版草稿写入
import hashlib

def diff_chunks(old_chunks: dict, new_texts: list[str], doc_id: str) -> tuple[list, list]:
    to_insert, to_reuse = [], []
    for idx, text in enumerate(new_texts):
        h = hashlib.sha256(text.strip().encode("utf-8")).hexdigest()
        cid = hashlib.sha256(f"{doc_id}:{idx}:{h}".encode()).hexdigest()[:24]
        if cid in old_chunks:
            to_reuse.append({"chunk_id": cid, "content_sha256": h, "index": idx})
        else:
            to_insert.append({"chunk_id": cid, "text": text, "content_sha256": h, "index": idx})
    return to_insert, to_reuse
```

```yaml
# 向量索引与生命周期过滤调优配置
vector_store:
  backend: milvus
  collection: rag_chunks_v2
  index:
    metric_type: COSINE
    params: { index_type: HNSW, M: 16, efConstruction: 200 }
  search:
    ef: 64
    scalar_indexes: [tenant_id, lifecycle_state, expires_at]
  lifecycle:
    soft_delete_grace_hours: 24
    superseded_retention_days: 30
    purge_batch_size: 500
    max_retry_attempts: 3
```

---

## 五、软删除同步与延迟回收队列

### 5.1 事务发件箱与异步回收

直接在一个 HTTP 接口里既改 PostgreSQL 又删 Milvus 向量，是最容易留下脏数据的写法：一旦删到第 120 条超时，关系库已标记删除，向量库只删了一半。我们改用事务发件箱模式，业务侧只在一个本地数据库事务里更新 `rag_documents.state` 并插入一条 `rag_outbox` 记录。

独立回收 Worker 每 5 秒轮询未处理发件箱，按 `doc_id` 和 `old_version` 分批扫描对应分片。每批删除 500 条向量，删除前先核对向量库版本与预期版本一致，删除后以幂等方式更新分片状态与发件箱 `processed_at`。

对于超时 24 小时仍未回收的 `soft_deleted` 文档，Worker 每次启动都会扫一遍 `deleted_at < now() - interval '24 hours'` 的补偿队列，确保哪怕发件箱消息丢失，延迟回收依然能兜底完成。

### 5.2 每日对账与孤儿清理

异步链路再稳也会有边界情况，比如人工误操作直接往向量库插了数据，或者某次发布中断导致状态漂移。我们写了一个每天凌晨 02:30 执行的对账脚本，双向比对关系库有效 `chunk_id` 集合与向量库实际存在的 `chunk_id` 集合。

对账输出两个指标：一是 `missing_vectors`，即关系库标记 `active` 但向量库查不到的“断腿文档”，触发自动重建；二是 `orphan_vectors`，即向量库里还活着但关系库已不存在或非 `active` 的“孤儿向量”，直接生成待清理清单并发给回收 Worker。

脚本同时把对账结果写入监控指标，如果孤儿向量数单日超过 20 条，立即推企业微信告警给值班同学。有次上游同步脚本漏了清理字段，正是对账指标在早上 02:35 抓出了 38 条脏向量。

```python
# Outbox 异步软删除回收 Worker（幂等分批物理清理）
def process_purge_task(store, meta_db, doc_id: str, target_versions: list[int]):
    total_deleted = 0
    for ver in target_versions:
        while True:
            ids = meta_db.fetch_chunk_ids(doc_id, ver, state="soft_deleted", limit=500)
            if not ids:
                break
            store.delete_vectors(ids)
            meta_db.mark_chunks_purged(ids, state="purged")
            total_deleted += len(ids)
    meta_db.mark_doc_purged(doc_id)
    return total_deleted
```

```bash
# 每日对账：导出有效分片清单与向量库统计数，核对孤儿向量
python scripts/reconcile_lifecycle.py \
  --tenant all \
  --mode diff \
  --batch-size 1000 \
  --output /var/log/rag/reconcile-$(date +%Y%m%d).json
# 若孤儿向量 > 20，直接生成回收工单并触发告警
jq '.orphan_count' /var/log/rag/reconcile-$(date +%Y%m%d).json
```

---

## 六、上游死链与内容失效巡检

### 6.1 死链判定与静默改写

文档下线不光靠人工指挥，上游源站本身也会悄悄变化。我们每天定时对 `active` 文档里配置了 `source_url` 的条目做健康巡检，重点关注四类异常：HTTP 状态码 404/410、重定向超过 5 跳或跳转外域、TLS 证书 7 天内过期、以及页面返回 200 但正文 SHA-256 哈希与库内不一致。

前两类属于硬死链，发现后记录状态码和最后可用时间。第四类最隐蔽，叫“静默改写”：页面地址没变，可里面的收费标准已经改了，这时光看 HTTP 200 根本发现不了，必须提取正文并做规范化哈希比对。

内网很多 OA 和知识库文档带登录态或反爬，匿名抓取常返回 401、403 或 302 跳转登录页。如果直接把这些状态码当死链自动删库，误杀率会很高，所以必须做分级处置而不是一刀切。

### 6.2 分级处置与防误杀

我们把巡检结果分成四级：`P0` 连续两次 404/410 确认永久失效，自动转 `soft_deleted` 并通知内容负责人；`P1` 内容哈希漂移（200 但内容变了），自动触发增量重建并标记版本更新；`P2` 连续三次 403/超时，只告警不自动删除，等待人工复核凭证；`P3` 频控或 429 限流，直接跳过本轮、下轮重试。

重试次数和冷却时间也做了精细设计：巡检任务按域名分桶，同一域名并发不超过 2，请求间隔 500 毫秒，避免把合作方接口打挂。单文档超时 3 秒即放弃，不拖慢整批巡检窗口。

| 巡检异常码 | 判定条件 | 自动处置动作 | 是否通知人工 | 防误杀保护 |
| --- | --- | --- | --- | --- |
| `HTTP_404_410` | 连续 2 次返回 404 或 410 | 转 `soft_deleted` 进入宽限期 | 是，抄送负责人 | 两次间隔 >6 小时 |
| `CONTENT_DRIFT` | 200 且正文 SHA 变化 | 入队增量重建并切蓝绿版本 | 是，附差异摘要 | 忽略仅时间戳/页脚变动 |
| `AUTH_403_TIMEOUT` | 连续 3 次 403 或 3s 超时 | 仅记录并保留 `active` | 是，高优告警 | 需鉴权域名白名单走 Cookie |
| `REDIRECT_LOOP` | 跳转 >5 跳或跨租户域名 | 暂停巡检并转 `expired` | 是，人工确认新地址 | 不直接物理删除 |
| `RATE_LIMIT_429` | 返回 429 或 Retry-After | 退避 30 分钟后重试 | 否 | 不累计死链计数 |

```json
{
  "patrol_job": "rag_deadlink_daily",
  "schedule": "0 3 * * *",
  "concurrency_per_domain": 2,
  "request_timeout_sec": 3,
  "redirect_max_hops": 5,
  "rules": [
    { "code": "HTTP_404_410", "threshold": 2, "action": "soft_delete", "notify": true },
    { "code": "CONTENT_DRIFT", "threshold": 1, "action": "trigger_reindex", "notify": true },
    { "code": "AUTH_403_TIMEOUT", "threshold": 3, "action": "alert_only", "notify": true },
    { "code": "RATE_LIMIT_429", "threshold": 1, "action": "backoff_retry", "notify": false }
  ]
}
```

---

## 七、检索质量守护与灰度观测

### 7.1 金标集与泄露率门禁

生命周期治理最容易陷入“后台状态很干净、线上回答依然翻车”的盲区。因此我们维护了一套 200 条金标问答集，覆盖高频制度、产品手册与常见修订点，每次切流、清理策略变更或索引重建后都自动跑一遍离线评测。

评测侧重点不是单纯的召回率绝对值，而是两个红线指标：**过期已删文档泄露率必须严格为 0**，只要召回集里出现任意一条 `lifecycle_state != active` 的 chunk，发布流水线直接阻断；**金标文档召回率（Recall@5）不得比基线下降超过 1.5 个百分点**。

除此之外我们还监控“新鲜度延迟”：上游页面内容发生变更到新版本进入 `active` 的中位耗时。实测接入增量重建和蓝绿切流后，从 26 小时压缩到 18 分钟，彻底消除了旧制度跨周残留的问题。

### 7.2 引用审计与回滚机制

为了应对年底合规审计，我们在每次模型回答落盘时同步记录引用元数据：`doc_id`、`doc_version`、`chunk_id`、`expires_at` 和 `lifecycle_state` 快照。这样一来，哪怕某篇文档三个月后已经 `purged`，审计日志依然能完整还原当时模型引用的是哪一版、什么时候生效。

同时我们为每次版本切流保留 `doc_version` 指针配置，遇到新版切分异常或排版误伤导致检索质量下滑，只需把 `active_version` 回滚到上一版并重新发布一次过滤标记，整个过程可在 30 秒内完成，不影响其它文档。

下面这段守护脚本就是我们在发布门禁里跑的核心校验，样本量很小，跑完只要 12 秒，却能挡住 90% 以上的生命周期配置失误。

```python
# 检索质量与已删泄露率守护校验
def check_retrieval_guardrail(retriever, golden_cases, baseline_recall):
    leaks, hits = 0, 0
    for case in golden_cases:
        chunks = retriever.search(case["query"], tenant_id=case["tenant_id"], top_k=5)
        for c in chunks:
            if c["lifecycle_state"] != "active":
                leaks += 1
        hit_ids = {c["doc_id"] for c in chunks}
        if case["expected_doc_id"] in hit_ids:
            hits += 1
    recall = hits / len(golden_cases)
    if leaks > 0:
        raise RuntimeError(f"BLOCK: deleted/expired leak={leaks}")
    if recall < baseline_recall - 0.015:
        raise RuntimeError(f"BLOCK: recall drop {baseline_recall:.3f} -> {recall:.3f}")
    return {"leaks": 0, "recall": round(recall, 4)}
```

---

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频坑复盘

这套生命周期治理落地半年，把过期文档命中率从 11.8% 压到了 0.02% 以下，期间也不是没踩坑，下面六个问题几乎每个 RAG 团队都会遇到，提前处理好能少熬好几个通宵。

| 序号 | 高频坑现象 | 根本原因 | 规避方案 |
| --- | --- | --- | --- |
| 1 | 软删除后仍被检索命中 | 只改了关系库状态，未同步向量库标量字段 | 强制走发件箱同步并每日对账 |
| 2 | 新版本切流期间新旧条文混答 | 先写新版后下旧版，中间存在双活窗口 | 蓝绿写入 + 校验通过后原子切换 |
| 3 | 巡检误删内网鉴权文档 | 匿名抓取 403 被直接判成死链 | 403/超时只告警，需人工确认或带凭证 |
| 4 | 制度只改了一行却全量重算 | 未做 chunk 级哈希差集复用 | 以 content_sha256 复用未变分片 |
| 5 | 向量库物理删除后查询变慢 | 频繁 DELETE 产生大量墓碑导致合并抖动 | 软删宽限 24h 后低峰批量清理 |
| 6 | 向量检索加过滤后延迟翻倍 | 标量过滤字段未建索引，退化为全扫 | 为 tenant/state/expires 建标量索引 |

### 8.2 上线前检查清单

每次新增知识库来源或升级向量库版本前，我们都会按这份清单逐项核验，尤其是涉及软删除和版本替换的改动，必须过完全部检查才可以对业务方开放。

- [ ] 确认所有入库路径统一写入 `rag_documents`，无任何脚本绕过状态机直接写向量库。
- [ ] 核对向量库已为 `tenant_id`、`lifecycle_state`、`expires_at` 建立标量索引，并发压测无全扫退化。
- [ ] 软删除宽限期设为 24 小时且支持恢复操作，物理回收 Worker 具备幂等重试和分片批删能力。
- [ ] 每日凌晨对账任务正常产出 `missing_vectors` 与 `orphan_vectors` 报告并接入告警。
- [ ] 上游巡检对 404/410、内容哈希漂移、403 鉴权页分别配置好分级处置与防误杀白名单。
- [ ] 金标集守护脚本实测已删文档泄露率为 0，且 Recall@5 相对基线下降不超过 1.5%。
