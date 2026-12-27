# RAG 增量索引同步实战：CDC 变更捕获与过期片段清理

> 去年 Q4 我们的企业知识库刚上线 RAG 问答，就因为法务同事删除了一条已作废的报销条款，而全量重建任务要等到凌晨 3 点才跑完，整个下午客服 Bot 都在引用旧条款指导员工提交错误单据。
> 更糟糕的是，后来我们改成每 10 分钟轮询增量后，因为漏掉硬删除与文档重分块差集，向量库里沉淀了 37 万条「幽灵片段」，召回准确率从 86% 悄悄掉到 61%。
> 这篇文章记录我用 CDC 变更捕获 + 分块指纹幂等 + 墓碑回收重做 RAG 增量索引的完整工程实践。

## 一、全量重建失灵与幻觉事故复盘

### 1.1 定时全量任务的三大死穴

在知识库文档只有 5 千篇的早期阶段，每天凌晨跑一次全量切片、调用 Embedding 接口并重建索引，确实简单粗暴又不容易出错。但文档规模一旦越过 5 万篇、日更频次突破 3,000 次，全量模式就会同时撞上三堵墙。

第一堵墙是**时效性灾难**。业务侧改了一个价格表或下架了一份政策通知，员工最晚可能要等 24 小时才能搜到新答案，这在电商促销和合规问答里完全不可接受。

第二堵墙是**算力与费用失控**。我们 92% 的文档在一个月内根本没有改过哪怕一个字，却每天都要重新切块并送去算向量。全量跑一遍要烧掉 1.4 亿个 Embedding Token，账单里有超过九成都是纯浪费。

第三堵墙是**切换窗口抖动**。全量重建期间如果不做双索引别名切换，线上检索会看到半新半旧的残缺召回；而如果维护双索引，向量库内存成本又直接翻倍。

### 1.2 增量同步方案横向对比

在决定上 CDC 之前，我们评估过三种主流同步思路。很多人第一反应是「在业务代码里写完 MySQL 顺便双写向量库」，但我踩过太多次事务不一致的坑后，坚决把双写划出了备选清单。

| 同步方案 | 典型端到端延迟 | 删除感知能力 | 对业务代码侵入 | 失败重放与对账 | Embedding 浪费率 | 适用规模 |
| --- | --- | --- | --- | --- | --- | --- |
| 每日全量重建 | 12～24 小时 | 完整（依赖重建） | 无 | 整体重跑即可 | 85%～95% | < 1 万篇低频库 |
| 业务层双写 | 0.5～2 秒 | 容易漏删 | 高（侵入多处） | 难，易丢消息 | 低 | 极简单单体项目 |
| 定时 `updated_at` 轮询 | 5～15 分钟 | 漏硬删、漏改权 | 低 | 依赖位点可靠性 | 中 | 1～5 万篇中频库 |
| CDC + 指纹 + 墓碑 | 1.5～10 秒 | 完整覆盖增删改 | 几乎为零 | 强（Kafka 可回放） | < 5% | 中大型生产 RAG |

这张表把问题讲得很透：只要知识库同时存在「高时效要求 + 多入口修改 + 严格权限/删除一致性」，CDC 就是目前工程性价比最高的解耦方案。

## 二、增量同步链路与核心架构设计

### 2.1 端到端数据流拓扑图

整条链路遵循一个核心原则：**以关系型数据库事务日志为唯一事实源（Single Source of Truth）**。不管是后台人工编辑、定时爬虫落库，还是其他微服务批量导入，只要改了源表，就会被统一捕获。

```mermaid
flowchart LR
    A["业务系统 / 后台编辑"] --> B["PostgreSQL 文档主表"]
    B -->|"WAL 逻辑复制"| C["Debezium Connector"]
    C --> D["Kafka 变更主题 (按 doc_id 分区)"]
    D --> E["Sync Worker (解析 + 清洗)"]
    E --> F{"分块 SHA-256 指纹对比"}
    F -->|"新增/变化分块"| G["Embedding 服务"]
    F -->|"未变化分块"| H["跳过重算"]
    G --> I["向量库幂等 Upsert"]
    E -->|"删除/过期旧分块"| J["墓碑标记 / 按版本回收"]
    I --> K["在线 RAG 检索服务"]
    J --> K
    D -->|"重试超限"| L["DLQ 死信队列 + 告警"]
```

在这个拓扑里，按 `doc_id` 做 Kafka 分区键是至关重要的一笔。它能保证同一篇文档的「先创建 → 再修改 → 后删除」事件严格落在同一个分区里顺序消费，从源头上消灭了跨分区并发乱序覆盖的大半风险。

### 2.2 五类变更事件处理契约

很多增量同步系统之所以越跑越脏，是因为设计之初只想着处理「新增」和「正文修改」，忽略了权限变更、状态撤回和物理删除。上线前我把全部事件拆成五类，逐一明确向量库动作。

| 事件类型 | 源库触发特征 | Embedding 调用 | 向量库写入动作 | 是否需即时生效 |
| --- | --- | --- | --- | --- |
| `INSERT` | 新行落库且状态已发布 | 全部有效分块 | 幂等 Upsert 新分块 | 是（≤ 10 s） |
| `UPDATE_CONTENT` | 正文或标题哈希变化 | 仅变动分块 | 写入新版本 + 标记旧分块失效 | 是（≤ 10 s） |
| `UPDATE_META` | 仅标签/部门/权限变更 | **零调用** | 原地更新 Payload 元数据 | 是（≤ 5 s） |
| `SOFT_DELETE` | `status=archived` 或 `deleted_at` 非空 | **零调用** | 按 `doc_id` 标记墓碑或逻辑删 | 是（≤ 3 s） |
| `HARD_DELETE` | 物理 `DELETE`（保留 tombstones） | **零调用** | 按 `doc_id` 删除全部分块 | 是（≤ 3 s） |

特别提醒 `UPDATE_META` 这一类。企业知识库里经常出现「把某份文档从公开改为仅限财务部可见」，此时正文一字未改，如果走重切片重算向量不仅浪费算力，还会拉长权限收紧的窗口期，原地更新标量元数据才是正解。

## 三、CDC 变更捕获与位点可靠性

### 3.1 源库表结构与复制槽设计

在 PostgreSQL 上启用逻辑复制（`wal_level = logical`）时，源表设计决定了下游 Worker 的实现难度。

建议主表显式维护 `doc_version`（单调版本）和 `content_hash`（归一化摘要），并把 `REPLICA IDENTITY` 设为 `FULL`。

```sql
CREATE TABLE kb_documents (
    doc_id        BIGINT PRIMARY KEY,
    title         TEXT NOT NULL,
    body_md       TEXT NOT NULL,
    acl_roles     TEXT[] NOT NULL DEFAULT '{}',
    content_hash  CHAR(64) NOT NULL,
    doc_version   INTEGER NOT NULL DEFAULT 1,
    status        VARCHAR(24) NOT NULL DEFAULT 'published',
    deleted_at    TIMESTAMPTZ,
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

ALTER TABLE kb_documents REPLICA IDENTITY FULL;
CREATE PUBLICATION rag_cdc_pub FOR TABLE kb_documents;
```

之所以给 `kb_documents` 加上 `REPLICA IDENTITY FULL`，是因为这样 WAL 日志里的 `before` 字段会完整带出变更前的主键和版本号，方便下游在 `UPDATE` 时判断到底是正文变了还是仅仅改了个更新时间，也方便做审计对比。

但这里有一个血淋淋的生产警告：PostgreSQL 逻辑复制槽如果因为 Debezium 挂掉而长时间无人消费，会阻止旧 WAL 文件回收，严重时 48 小时就能把源库磁盘写爆导致全库只读！生产环境必须同步配置 `max_slot_wal_keep_size`（例如 20 GB），并挂上复制槽堆积告警。

### 3.2 Debezium 关键配置

接入 Debezium 时，我最常踩的坑是默认把大字段或无用历史事件全塞进 Kafka，或者忘了配置 `tombstones.on.delete` 导致物理删除没有留下可压缩的空消息。

下面是我现在在生产环境稳定运行了一年的核心配置模板，过滤掉了无意义的无关表，并且把心跳查询打开防止复制槽在空闲表上推进受阻：

```json
{
  "name": "rag-kb-pg-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "pg-primary.internal",
    "database.dbname": "knowledge_base",
    "plugin.name": "pgoutput",
    "slot.name": "rag_cdc_slot",
    "publication.name": "rag_cdc_pub",
    "table.include.list": "public.kb_documents",
    "tombstones.on.delete": "true",
    "heartbeat.interval.ms": "10000",
    "heartbeat.action.query": "UPDATE public.cdc_heartbeat SET ts = now() WHERE id = 1",
    "snapshot.mode": "initial"
  }
}
```

配置里的 `heartbeat.interval.ms` 和 `heartbeat.action.query` 非常容易被新手删掉。如果文档主表在周末或半夜连续十几个小时没有写入，而同一个数据库的其他业务表在狂写，没有心跳的复制槽会一直卡在旧 LSN 上，导致源库无法释放 WAL。

### 3.3 变更位点与主题参数调优

Debezium 采集过来的事件进入 Kafka 后，主题配置同样决定了吞吐量与容错能力。下面是我们按日增 10 万条变更估算并调优后的核心 YAML 参数。

```yaml
kafka:
  topics:
    rag_doc_cdc:
      partitions: 12
      replication_factor: 3
      retention_ms: 604800000      # 保留 7 天，便于回放补数据
      cleanup_policy: delete
      max_message_bytes: 2097152   # 2 MB，防止超长文档卡死
    rag_doc_dlq:
      partitions: 3
      retention_ms: 2592000000     # 死信保留 30 天供人工排查
worker:
  batch_size: 32
  max_poll_interval_ms: 300000
  retry_backoff_ms: [2000, 5000, 15000]
```

注意 `max_poll_interval_ms` 设为 5 分钟（300000 ms）。长 PDF 切块加 Embedding 可能耗时十几秒。

一批 32 篇若并发不当会触发 Rebalance，引发「重复消费 → 超时 → 再 Rebalance」的死循环。

## 四、分块指纹计算与幂等写入策略

### 4.1 确定性分块 ID 与差异判定

增量索引最忌讳使用随机 UUID 作为向量库里的 `chunk_id`。一旦用了随机 ID，同一篇文档重跑一次就会写入两份一模一样的向量，召回结果里全是重复段落，挤占掉宝贵的 Top-K 名额。

我的解法是用**确定性哈希**给每个分块编指纹：`chunk_id` 由 `doc_id` 和切片序号（或归一化文本指纹）共同决定，而内容是否变更则由 `chunk_hash = sha256(归一化正文)` 判定。

```python
import hashlib, re
from typing import Dict, List, Tuple

def norm_text(text: str) -> str:
    return re.sub(r"\s+", " ", text.strip())

def diff_chunks(doc_id: int, new_texts: List[str], existing: Dict[str, str]) -> Tuple[List[dict], List[str]]:
    to_embed, keep_ids = [], set()
    for idx, raw in enumerate(new_texts):
        cleaned = norm_text(raw)
        c_hash = hashlib.sha256(cleaned.encode("utf-8")).hexdigest()[:16]
        cid = f"{doc_id}:{c_hash}"
        keep_ids.add(cid)
        if cid not in existing:
            to_embed.append({"chunk_id": cid, "idx": idx, "text": cleaned, "hash": c_hash})
    stale_ids = [cid for cid in existing.keys() if cid not in keep_ids]
    return to_embed, stale_ids
```

仔细看这段代码里的巧妙之处：`cid` 直接拼入内容短哈希 `doc_id:c_hash`。这样即使一篇 50 段的技术文档只在第 3 段改了两句话，剩下的 49 个分块指纹完全一致，可以直接复用旧向量，**只有那 1 个新分块需要花钱调用 Embedding 模型**！

唯一的边角坑是：如果文档内部存在两段一模一样的免责声明文字，`doc_id:c_hash` 会去重合并。如果业务要求保留精确段落位置，就在计算 `cid` 时加上出现序数，比如 `f"{doc_id}:{c_hash}:{occ}"`。

### 4.2 不同分块策略的指纹成本测算

在实际项目里，我对比过固定长度滑窗切块与按语义标题/段落边界切块在增量修改场景下的重算比例，差距非常惊人。

| 分块策略 | 单篇改 1 段后重算率 | 10 万篇日更 Embedding 消耗 | 上下文完整性 | 推荐指数 |
| --- | --- | --- | --- | --- |
| 固定 500 字滑窗（重叠 100） | 45%～80%（整体位移） | 约 1,850 万 Token/天 | 一般，常截断句子 | 较低 |
| 按段落/标题结构切分 | 3%～12%（局部失效） | 约 190 万 Token/天 | 强，标题可作前缀 | **强烈推荐** |
| 句边界 + 语义合并 | 10%～22% | 约 380 万 Token/天 | 强 | 推荐 |

原因很直观：固定长度滑窗一旦在文档开头插入 20 个字，后面所有切片的起止偏移量全部跟着错位，导致几乎所有分块哈希全变！改成按 Markdown 标题或自然段边界切分后，局部编辑的影响被牢牢锁死在当前段落，仅此一项改动就让我们每月的向量化账单降了 89%。

## 五、过期片段清理与墓碑回收机制

### 5.1 四种清理策略的工程取舍

如果说「增量写入」解决了有没有的问题，那「过期片段清理」就决定了检索准确率能不能长期维持在 85% 以上。我们团队曾经把旧分块留在线上库里靠应用层二次过滤，结果拖慢了 Top-K 召回质量——因为前 10 个最相似的结果里可能有 6 个是作废版本，过滤后真正有效的答案只剩 4 条。

| 清理策略 | 检索即刻无脏数据 | 写入窗口期一致性 | 写放大与碎片 | 回滚便利度 | 适用向量库 |
| --- | --- | --- | --- | --- | --- |
| 先删后插 | 差（空窗期搜不到） | 低 | 高 | 差 | 不推荐线上使用 |
| 先插新后删旧 | 好 | 中（短时重复） | 中 | 中 | Milvus / Qdrant / pgvector |
| 墓碑软删 + 定时 GC | 好（查询带过滤） | **极高** | 低 | **高** | 全系向量库均推荐 |
| 文档级双版本切换 | 好 | 极高 | 较高（需双倍存） | 极高 | 高合规低频改库 |

我线上最终采用的是**「先插新、再按版本号原子切墓碑、凌晨定时物理 GC」**的组合方案。新分块全部落库成功前，旧版本依然对外服务，绝不出现「文档瞬时蒸发的检索空窗」。

### 5.2 幂等写入与墓碑回收实现

在具体代码层面，写入新分块和清理旧分块必须严格遵守先后顺序，并且每一步都要带 `doc_version` 单调递增校验，防止旧事件晚到把新状态覆盖掉。

```python
async def sync_doc(store, emb, doc_id: int, ver: int,
                   chunks: list[str], acl: list[str]) -> dict:
    cur = await store.get_doc_version(doc_id)
    if cur is not None and ver < cur:
        return {"status": "skip_stale", "doc_id": doc_id}
    existing = await store.list_active_hashes(doc_id)
    to_emb, stale = diff_chunks(doc_id, chunks, existing)
    if to_emb:
        vecs = await emb.embed_batch([x["text"] for x in to_emb])
        await store.upsert_chunks(doc_id, ver, to_emb, vecs, acl)
    if stale:
        await store.mark_tombstone(doc_id, stale, del_ver=ver)
    await store.update_doc_version(doc_id, ver)
    return {"status": "ok", "add": len(to_emb), "del": len(stale)}
```

软删和硬删必须走同一套幂等函数：收到 `HARD_DELETE` 时传入 `chunks=[]`，即可把全部旧分块自动打上墓碑。

凌晨 04:00 的 GC 任务再扫描 `is_deleted = true AND deleted_at < now() - interval '24 hours'` 分批物理删除，保留 24 小时回滚缓冲。

### 5.3 在线检索过滤的避坑要点

使用墓碑软删时，在线 RAG 检索查询**必须**强制加上 `is_deleted = false` 过滤条件。我在评审下游代码时就抓到过一次 bug：某个新接入的推荐接口为了复用工具函数，绕过统一 Retriever 直接查了底层集合，结果把 3 万条已经作废的促销话术全召回出来了。

把这层过滤收口到向量库封装层（甚至建一个只暴露活跃记录的 View 或强制拦截器），远比靠开发口头约定可靠。同时在向量库标量索引上给 `is_deleted`、`doc_id` 和 `acl_roles` 建好倒排索引，避免过滤条件退化成全表扫描。

## 六、并发乱序与双写一致性保障

### 6.1 幽灵覆盖的三种典型成因

哪怕已经按 `doc_id` 做了 Kafka 分区，在线上复杂场景里仍旧会冒出乱序和重复问题。我们复盘过三次数据漂移事故，根源分别是：

1. **Worker 重平衡双消费**：旧消费者刚调完 Embedding 准备写向量库时发生 GC 卡顿被踢出消费组，新消费者接手同一消息，两份并发请求同时写入。
2. **手工补数与实时流撞车**：运营同学跑一次性回填脚本重灌了 1 万篇旧文档，把源库刚修改完的新版本覆盖了。
3. **死信队列延时重放**：某篇文档在 10:00 因为 Embedding 接口抖动进了 DLQ，10:05 同一篇文档的新版本正常成功了；10:30 运维手动重放 DLQ，结果 10:00 的老正文覆写了 10:05 的新正文。

解法就一句话：**所有写入必带单调递增的 `(doc_version, source_lsn)`，存储侧用条件更新拒绝低版本写入**。

这正是前面 `ver < cur` 检查的意义；在 pgvector 中也可直接把版本比较写进 `ON CONFLICT ... WHERE` 实现原子门卫。

### 6.2 跨库分块级抽样对账 SQL

没有任何同步链路能永远宣称 100% 零差错，我每周都会跑一次自动化对账脚本，比对源库与向量库之间的文档总数、最新版本分布以及是否存在孤儿分块（源库已删除但向量库仍活跃）。

如果你用的是 PostgreSQL + `pgvector`，直接一条 SQL 就能把所有幽灵分块和版本滞后的文档揪出来：

```sql
-- 1. 查找源库已删除或归档，但向量库仍处于活跃状态的幽灵文档
SELECT v.doc_id, count(*) AS ghost_chunks, max(v.doc_version) AS vec_ver
FROM rag_chunks v
LEFT JOIN kb_documents d ON d.doc_id = v.doc_id
WHERE v.is_deleted = false
  AND (d.doc_id IS NULL OR d.deleted_at IS NOT NULL OR d.status <> 'published')
GROUP BY v.doc_id
LIMIT 100;

-- 2. 查找版本落后源库的文档（排除 60 秒内仍在流转的变更）
SELECT d.doc_id, d.doc_version AS src_ver, max(v.doc_version) AS vec_ver
FROM kb_documents d
LEFT JOIN rag_chunks v ON v.doc_id = d.doc_id AND v.is_deleted = false
WHERE d.status = 'published' AND d.updated_at < now() - interval '60 seconds'
GROUP BY d.doc_id, d.doc_version
HAVING COALESCE(max(v.doc_version), 0) < d.doc_version;
```

这套对账 SQL 每次大促前都会跑一遍。

若是独立向量库（Qdrant / Milvus），则由 Python 定时拉取源库主键与 `doc_version` 做差集对比，缺失项重投 Kafka 补偿。

## 七、压测数据、延迟监控与回放方案

### 7.1 不同规模下的 SLA 与成本

切换新架构后，我对 5 万、20 万、100 万文档三个规模档位做了持续压测和线上灰度跟踪，得到下面这组比较扎实的数据口径，供评估硬件预算参考。

| 文档总规模 | 日均变更量 | 端到端 P50 延迟 | 端到端 P99 延迟 | 日 Embedding 消耗 | 幽灵片段占比（运行 30 天） |
| --- | --- | --- | --- | --- | --- |
| 5 万篇 | 3,000 次 | 1.8 秒 | 4.6 秒 | 约 18 万 Token | < 0.02% |
| 20 万篇 | 15,000 次 | 2.6 秒 | 7.9 秒 | 约 92 万 Token | < 0.04% |
| 100 万篇 | 60,000 次 | 4.1 秒 | 14.2 秒 | 约 360 万 Token | < 0.05% |

对比改造前每天全量重建烧掉 1.4 亿 Token、延迟动辄十几个小时的状态，现在不仅成本降了九成以上，而且文档删除与权限收紧基本都能在 5 秒内对在线检索生效。

### 7.2 运维巡检与故障诊断命令

平时值班最怕「知道同步好像变慢了，但不知道卡在源库、Debezium、Kafka 还是 Embedding 接口」。我把链路分段排查固化成下面这组 Bash 命令，2 分钟内就能定位瓶颈在哪一段。

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== 1. Debezium 连接器运行态 ==="
curl -sS "http://debezium-connect:8083/connectors/rag-kb-pg-connector/status" | jq .

echo "=== 2. Kafka 消费组堆积 (Lag) ==="
kafka-consumer-groups.sh --bootstrap-server "$KAFKA_BROKERS" \
  --describe --group rag-sync-worker

echo "=== 3. Postgres 复制槽 WAL 滞留字节 ==="
psql "$PG_DSN" -c "SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_lag FROM pg_replication_slots;"
```

顺着这三步看下来思路很清晰：若 `wal_lag` 飙升且连接器 `FAILED`，立刻查源库权限或磁盘；若 `wal_lag` 正常但 Kafka `LAG` 上涨，瓶颈在 Worker 或 Embedding 限流。

如果两边都正常但仍搜到旧文档，直接跑上一节对账 SQL 核查是否漏了过滤条件。

### 7.3 监控指标与模型升级回放手册

为了避免半夜被无意义的瞬时抖动吵醒，我只把真正决定业务正确性的核心指标放进告警面板，并把切换 Embedding 模型时的全量重灌流程写成了标准 Runbook：

```text
核心监控面板与告警阈值：
1. cdc_end_to_end_lag_seconds (源库 updated_at 到向量库可见) -> P99 > 30s 告警
2. pg_replication_slot_lag_bytes -> > 5 GB Warning / > 15 GB Critical
3. kafka_dlq_messages_rate -> 5 分钟新增 > 10 条立即告警
4. rag_tombstone_ratio (墓碑分块占比) -> > 15% 告警检查 GC 任务
5. embedding_api_error_rate -> > 2% 持续 3 分钟触发限流退避

Embedding 模型升级回放 Runbook：
- Step 1: 新建独立 Collection (如 kb_chunks_v2)，保持旧集合在线服务。
- Step 2: 从当前 Kafka 位点记录起点，启动离线快照全量写入 v2。
- Step 3: 启动增量 Worker 追平起点至今的 CDC 事件（按 version 幂等去重）。
- Step 4: 执行抽样对账 SQL，确保差异率 < 0.05% 后原子切换检索别名。
```

这套流程的精髓在于「永不在旧集合上原地覆盖不同维度的向量」。哪怕新模型效果不如预期，也只需要把检索别名切回 `kb_chunks_v1`，30 秒内完成无损回滚。

## 八、六个高频坑与上线前检查清单

### 8.1 生产六个高频坑汇总

回顾从轮询改造到 CDC 稳态运行的全过程，我们交过不少学费。下面这张表汇总了六个最容易让团队翻车的高频坑。

| 序号 | 坑位 | 现象 | 根因 | 修复 |
| --- | --- | --- | --- | --- |
| 1 | 业务双写丢删 | 幽灵文档堆积、召回下滑 | 事务与向量非原子 | 改用 WAL/Binlog CDC |
| 2 | 随机 `chunk_id` | Top-K 充满重复片段 | 写入缺幂等主键 | 用 `doc_id:content_hash` |
| 3 | 复制槽爆盘 | WAL 写满 100% 变只读 | 断连/无心跳卡住 LSN | 心跳 + `max_slot_wal_keep_size` |
| 4 | 滑窗全局错位 | 改一句话全篇重算 | 偏移平移导致哈希全变 | 按标题/段落结构分块 |
| 5 | 乱序/DLQ 覆写 | 旧正文覆盖新版本 | 缺版本单调校验 | 写入带 `doc_version` 校验 |
| 6 | 漏加墓碑过滤 | 作废内容被召回 | 接口绕过统一 Retriever | 强制注入 `is_deleted=false` |

### 8.2 上线前检查清单

如果你正准备把 RAG 索引管道升级为 CDC 增量架构，上线切换前建议按这张清单逐项核对完再切流量：

| 类别 | 检查项 | 验收标准 | 状态 |
| --- | --- | --- | --- |
| 源库准备 | 复制槽、Heartbeat 与 `max_slot_wal_keep_size` | 空闲 1 小时 WAL 位点正常推进 | 必查 |
| 事件覆盖 | 增/改内容/改元数据/软删/硬删五类单测通过 | `UPDATE_META` 与删除零 Embedding 调用 | 必查 |
| 分块幂等 | 确定性 `chunk_id` 与结构化分块已上线 | 同一文档重复消费两次，分块数无增长 | 必查 |
| 清理安全 | 墓碑过滤收口到 Retriever + 24h 物理 GC | 在线查询无法召回软删与无权限片段 | 必查 |
| 乱序防御 | 所有写接口含 `doc_version` 单调校验 | 人工回放旧版事件被日志记录为跳过 | 必查 |
| 死信与监控 | DLQ、Lag、WAL 滞留告警已接入值班群 | 模拟断开 Worker 5 分钟能收到正确告警 | 必查 |
| 定期对账 | 每周自动执行一次跨库差异对账任务 | 差异文档能自动补发补偿事件并告警 | 必查 |

做好 RAG 增量同步，本质上是把传统数据工程里最成熟的那一套可靠性纪律——事务日志、分区有序、幂等键、版本门卫与定时对账——原原本本搬进大模型检索链路里。只要把这五道闸门扎稳，你的知识库就能在百万级规模下依然保持秒级鲜活、干净可控。
