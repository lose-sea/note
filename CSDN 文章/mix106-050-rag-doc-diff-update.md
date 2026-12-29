# RAG 段落级增量更新实战：文档 diff 与最小索引写入

> 内部知识库有 18,000 篇文档、约 5.2 万个段落 chunk，早期每次内容更新都重建整套向量索引，单次全量跑 6 小时、烧掉 20 万次 embedding 调用。
>
> 后来改成整文件删除重写，结果一份 300 页手册只改了两段，却重算了 1,860 个 chunk，还把未改段落的向量 ID 全部换掉，线上引用大面积 404。
>
> 这篇记录我把链路改成段落级 diff 最小写入的完整过程：稳定指纹、移动块对齐、先写后删与原子切换，以及实测写入量下降 94% 的细节。

## 一、全量重建索引的代价账

### 1.1 一次全量重建的账单

内部知识库有 18,000 篇文档，切分后约 5.2 万个段落 chunk，最初没有增量更新概念。定时任务每晚扫全量，只要白天改过内容就整库重跑。

一次全量构建耗时 6 小时 12 分，触发 5.2 万次 embedding 请求，费用与配额都很难看。更难受的是检索服务要挂出“索引更新中”提示，白天改的文档要到第二天早晨才能被搜到。

某次只改了 37 篇文档，其中一份 300 页产品手册动了两段，链路还是把 5.2 万个 chunk 重算了一遍。写入放大 470 倍，这笔账我很快就决定不容忍。

### 1.2 增量更新的四个目标

改造前我给链路定了四条硬目标：单次日常更新 5 分钟内完成、embedding 调用量贴近实际改动量、未改段落的 chunk_id 与向量保持不变、删除或改写后旧向量立刻不可检索。

四条里面第四条实现起来最麻烦。向量写入和检索之间不是强事务关系，删旧块和写新块之间只要出现几百毫秒空窗，恰好落在窗口里的查询就会拿到不完整结果，所以写入顺序和可见性控制必须在设计阶段定下来。

前三条决定成本与引用稳定性，第四条决定正确性。很多增量系统只做前三步，漏掉旧向量清理，结果新旧答案同时返回，模型引用过气条款。

拿我们自己的账单算，一次全量重建的 embedding 费用大约 60 美元，算力配额还要占掉当天额度的大半。按每天平均 38 次内容更新估算，如果能压到改动量级，年度费用可以从两万多美元降到一千美元以内，这是我推动改造最直接的动力。

| 更新策略 | 单次写入 chunk 数 | 平均耗时 | chunk_id 稳定性 | 主要风险 |
| --- | --- | --- | --- | --- |
| 全量重建 | 52,000 | 6 小时 12 分 | 每次全变 | 配额与成本失控 |
| 整文件替换 | 约 1,900 | 18 分钟 | 文件内全变 | 小改动放大重算 |
| 按标题哈希分块替换 | 约 420 | 6 分钟 | 本章节变 | 改标题误伤整节 |
| 段落级 diff 增量 | 约 112 | 53 秒 | 仅变更段变化 | 对齐逻辑复杂 |

表格里的“按标题哈希分块替换”已经能省不少成本，但产品手册喜欢微调标题措辞，只要标题一动，整节 40 个段落全部重算。对文档结构经常重排的团队，段落级 diff 才是一步到位。

还有容易被忽视的维度是引用稳定性。RAG 答案里通常带 `chunk_id` 和锚点链接，前端靠它在原文档里高亮出处。ID 每次更新都变，历史对话里的引用就会全部失效，用户点开看到 404，这在客服知识库里几乎等于功能不可用。

## 二、段落切分与稳定指纹设计

### 2.1 结构感知切分策略

切分不能直接按固定 512 token 硬切，否则会把列表、代码块和表格切成半截。我保留 Markdown 标题层级，先按 H2/H3 切出语义节，再在节内按段落聚合，每块 200～450 token。

过短的段落不单独成块，用同节相邻段落拼到 120 token 下限；代码块整块保留，不在中间断开。chunk 的元数据保存 `doc_id`、标题路径、段落序号与链接锚点。

实测下来 200～450 token 的块在召回效果上比较平衡：再小会把上下文切碎，答案容易断章取义；再大则一块里混进太多主题，召回后还要靠重排二次筛选。代码块和表格单独成块、不做拼接，因为它们的语义边界本身就是完整的。

这样做有两个收益：块内的语义完整度更高，且段落级修改通常只影响 1～3 个块，为后续 diff 提供天然最小单位。

切分结果会持久化一份段落清单，包含块序号、原文偏移、指纹与 token 数。后续每次更新都拿新清单与旧清单对比，而不是重新读一遍全文再猜位置，这样即使上游解析器升级，也能用清单里的指纹做校验，发现解析漂移立刻告警。

### 2.2 文本归一化与指纹

指纹要解决两个问题：同一内容在不同时间生成相同标识，内容变动时标识跟着变。我的做法是先做保守归一化，再对归一化文本算 SHA-256，取前 16 位作为内容指纹。

归一化只处理换行符、全角空格、行尾空白和连续空行。**绝不删标点、不转小写语义符号、不剥连字符**，因为 `3.5%` 与 `35%`、`foo-bar` 与 `foobar` 语义完全不同。

归一化白名单我写在单元测试里锁死，新增规则必须同时补对应反例，比如全角逗号不能被替换成半角、连续空格不能折叠。这套测试在后续两次升级里拦住了同事顺手引入的「智能清洗」，避免了又一轮隐蔽漏更新。

chunk_id 由 `doc_id + content_hash + 同文本出现序号` 组成。相同文本在同一文档出现两次时用序号区分，段落挪位置也不改变 chunk_id，天然稳定。

16 位十六进制即 64 位指纹，对单篇 1200 段的规模来说碰撞概率可以忽略，我做过一次 5.2 万 chunk 的全库统计，没有出现一对碰撞。需要警惕的是同文本重复：文档里如果有两条完全相同的提示语，序号必须按出现顺序稳定分配，否则块移动时序号会互换，把 MOVE 判断弄乱。

```python
import hashlib, re

def normalize(text: str) -> str:
    text = text.replace("\r\n", "\n").replace("\r", "\n")
    text = text.replace("\u3000", " ").replace("\xa0", " ")
    text = "\n".join(line.rstrip() for line in text.split("\n"))
    return re.sub(r"\n{3,}", "\n\n", text).strip()

def fingerprint(text: str) -> str:
    raw = normalize(text).encode("utf-8")
    return hashlib.sha256(raw).hexdigest()[:16]

def split_paragraphs(md: str):
    blocks, heading = [], ""
    for raw in md.split("\n\n"):
        raw = raw.strip()
        if raw.startswith("#"):
            heading = raw.lstrip("#").strip()
        elif len(raw) >= 60:
            blocks.append({"heading": heading, "text": normalize(raw)})
    return blocks
```

这里没有把标题路径拼进指纹，只把它放进元数据。原因很直接：改一次章节名不应该导致下面 40 个段落全部失效，而段落正文的变更才是真正需要重算向量的部分。

这个决定还影响到删除逻辑。如果旧版块只是标题变了、正文没变，指纹保持一致，chunk_id 也不变，写入端只需要执行一次元数据更新，不必先删旧向量再写新向量，既省了 embedding 调用，也少了一个不必要的可见性窗口。

## 三、文档级差异对比算法选型

### 3.1 从行级到块级差异

很多人上来用 `difflib.unified_diff` 对全文做行级 diff，再按行号映射段落，这在长文档上既慢又脆弱。行一改，后面的段落全部错位，最后退化成整篇删除加整篇新增。

我直接在段落指纹序列上做块级 diff：把旧文档指纹列表与新文档指纹列表交给 `SequenceMatcher`，得到 equal、delete、insert、replace 四类操作，输出到段落级指令。

`SequenceMatcher` 最坏复杂度是平方级，但单篇文档通常不超过 1,200 段，实测 300 页手册 diff 耗时 80 毫秒，完全够用。超过 3,000 段的文档改用分节先做锚点、再节内 diff。

调用 `SequenceMatcher` 时我强制传了 `autojunk=False`。默认的自动去重会把出现频率超过 1% 的元素当成大众元素忽略，长文档里重复的空行占位、相同的小标题恰好会触发这个机制，结果 diff 被切得支离破碎，改一段却报出十几处替换。

### 3.2 算法选型与误判边界

我也试过用 Embedding 余弦相似度判断段落是否等价。结果一次价格条款从 `99 元` 改成 `199 元`，余弦相似度 0.982，被算法判成未变更，风控知识库直接漏更新。

教训很明确：语义相似度只能辅助识别移动或疑似重排，绝不能替代内容哈希做“未变”判定。只要文本指纹不同，哪怕只差一个数字，也必须重新 embedding。

| 方案 | 时间复杂度 | 对小改的判定 | 能否识别移动 | 误判风险 |
| --- | --- | --- | --- | --- |
| 行级 unified_diff | 线性 | 行号偏移易连带改块 | 弱 | 高 |
| 段落指纹 SequenceMatcher | 平均近线性，最坏 O(n²) | 精准到段 | 中，可二轮归并 | 低 |
| SimHash 海明距离 | 线性 | 近似内容可能误判 | 强 | 中 |
| Embedding 余弦相似度 | 需推理开销 | 数字改动易漏判 | 强 | 高 |

我的组合策略是：指纹精确匹配负责判定未变，`SequenceMatcher` 负责块级 delete/insert，第二轮用指纹集合交集识别移动段落；SimHash 只用于告警观察，不进入写入决策。

三层拆开的好处是职责单一、可测试。指纹层可以单独写单测；块级对齐层只关心序列操作；移动识别层只做集合运算。线上出问题时能快速定位是哪一层判断错了，而不是对着一团相似度分数猜。

## 四、段落对齐与移动块识别

### 4.1 移动段落不等于重写

文档改版经常只调整章节顺序，把“风控条款”从第 6 章挪到第 9 章。块级 diff 看到的是第 6 章整段删除、第 9 章整段新增，如果照单全收，向量会白白重算一遍。

我的对齐规则是：第一轮拿到 delete 集合和 insert 集合后，按内容指纹做交集。交集里的段落标记为 `MOVE`，只更新元数据里的标题路径和顺序号，向量原样保留。

这里有个设计取舍：embedding 输入只用段落正文，不把标题路径拼进去，否则章节一挪输入就变，又得重算。标题路径用于检索过滤与引用展示，不用来影响向量。

代价是脱离上下文的代词段落（如“上述条款适用于……”）语义会弱一些。我们的补救是检索融合 BM25 关键词召回，并只对以指代词开头的短段追加前一段标题做上下文增强。

这套补救上线前后做过对比：不拼标题时，代词段落命中率下降约 4%，加上 BM25 融合后回到原水平，同时省掉了章节改名时的大面积重算。结论是宁可接受少量语义损失，也不要把易变元数据塞进向量输入。

### 4.2 合并拆分与包含度判定

段落合并和拆分无法只靠哈希命中。比如原文两段 30 字合并成一段 70 字，或长段被拆成两段，直接按 delete + insert 处理最安全。

我额外算一个字符 3-gram Jaccard 包含度用于统计口径和告警：包含度 ≥ 0.8 判为疑似改写，记录到报表；但索引写入仍按删除旧块、写入新块执行，宁可多一次 embedding，不冒漏更新风险。

这样既可量化“改写型变更占比”，又不会因为相似度启发式规则省成本而破坏检索正确性。

周报里我固定展示三个比例：纯新增块占比、改写块占比和移动块占比。连续几周改写占比超过 30%，通常说明上游文档在系统性改版，这时候该提醒文档团队做整篇归档，而不是让增量链路天天走大改分支。

```python
from difflib import SequenceMatcher

def plan_changes(old_b, new_b):
    old_h, new_h = [b["fp"] for b in old_b], [b["fp"] for b in new_b]
    sm = SequenceMatcher(None, old_h, new_h, autojunk=False)
    deleted, inserted, kept = [], [], []
    for tag, i1, i2, j1, j2 in sm.get_opcodes():
        if tag == "equal":
            kept.append((i1, i2, j1, j2)); continue
        if tag in ("delete", "replace"):
            deleted += old_b[i1:i2]
        if tag in ("insert", "replace"):
            inserted += new_b[j1:j2]
    ins_set = {b["fp"] for b in inserted}
    moved = [b for b in deleted if b["fp"] in ins_set]
    real_add = [b for b in deleted if b["fp"] not in ins_set]
    return {"kept": kept, "deleted": deleted, "moved": moved, "added": real_add}
```

```text
doc: manual-v3.md  old_fp=8a31... new_fp=c09e...
KEEP   412 blocks   (fingerprint equal, no write)
MOVE    18 blocks   (id unchanged, metadata path updated)
DEL     36 blocks   (vectors scheduled for delete)
UPD     22 blocks   (delete old 22, embed new 22)
ADD      9 blocks   (embed new 9)
PLAN    -> embed=31, delete=58, metadata_update=18, moved=18
elapsed=74ms  changed_ratio=4.8%
```

上面这份计划里，`moved` 的 18 个块只是从旧章节挪到新章节，不产生 embedding 调用；真正要重算的只有更新 22 块加新增 9 块，合计 31 次。

计划对象的字段名与实际写库动作一一对应：`deleted` 里的块最终转成删除请求，`moved` 只更新元数据，`added` 走 upsert。计划和执行分开还有一个好处，可以先 dry-run 打印计划，人工确认无误再真正发 embedding 请求。

## 五、最小写入与原子索引切换

### 5.1 向量库最小写入协议

最小写入不是只发几个请求，而是保证删、改、增三个阶段对线上检索都安全。我的顺序是：先写入新增与更新后的新块，确认可见，再删除被更新和删除的旧块。

如果先删后写，线上会出现约 30～60 秒的检索缺口，用户提问正好命中该文档时会答“知识库无相关资料”。先写后删则期间可能短暂看到新旧两条，权重相同时影响可控。

为了幂等，写入一律用确定性 `chunk_id` 配合 upsert，而不是随机 UUID。重试多少次都落到同一个主键上，不会产生重复向量。

软删除窗口是这样做的：更新时先写入新块，旧块只标记 `retired_at` 而不立刻物理删除，检索默认过滤掉该字段非空的记录，后台清理任务每 2 分钟扫一遍超过窗口的旧块再做物理删除。这样即使新块写入后发现异常需要回滚，旧块也还在。

```json
{
  "doc_id": "manual-v3",
  "source_hash": "c09e1b7f...",
  "index_version": 42,
  "delete_ids": ["manual-v3:8a31c0:0", "manual-v3:4f92ab:1"],
  "upsert": [
    {
      "chunk_id": "manual-v3:c09e1b:0",
      "heading_path": ["风控条款", "准入规则"],
      "text_hash": "c09e1b7f92a4",
      "anchor": "#admission-rule"
    }
  ],
  "move_ids": ["manual-v3:77aa01:0"]
}
```

```python
def apply_delta(store, delta, embed_fn):
    # 1. 先写新增与更新块（upsert 幂等）
    payloads = []
    for item in delta["upsert"]:
        vec = embed_fn(item["text"])
        payloads.append({**item, "vector": vec})
    for i in range(0, len(payloads), 64):
        store.upsert(payloads[i:i + 64])
    # 2. 移动段落只改元数据，不重算向量
    if delta["move_ids"]:
        store.update_metadata(delta["move_ids"], heading_path=delta["heading_path"])
    # 3. 确认新块可见后再删旧块
    ids = delta["delete_ids"]
    for i in range(0, len(ids), 128):
        store.delete(ids=ids[i:i + 128])
    return {"embedded": len(payloads), "deleted": len(ids)}
```

### 5.2 原子切换与大改阈值

小比例改动直接做批量 upsert/delete 足够稳；但如果一篇文档改动比例超过 40%，零散更新很容易产生中间态不一致，我会改为构建 `collection_vN+1` 后通过别名原子切换。

大改阈值还有个经验修正：如果改动集中在某几个章节、整体比例刚过 40%，直接新建集合反而更省事。因为在同一集合里混合写删，要么加分布式锁，要么接受一段较长的半新半旧状态，两种做法复杂度和排查成本都明显高于整集切换。

判断阈值不能只看块数，还要看是否涉及模型升级。只要 embedding 模型版本变了，旧向量全部失效，必须整库重建，这时段落 diff 只能用来节省文本解析时间。

| 改动比例 | 变更类型 | 写入策略 | 线上可见性 | 回滚方式 |
| --- | --- | --- | --- | --- |
| 0% | 无变化 | 仅更新版本号 | 无感知 | 无需 |
| < 15% | 局部修正 | 先写后删 + 唯一 ID | 秒级生效 | 重放上版本 delta |
| 15%～40% | 章节改版 | 分批写删 + 限速 | 1～2 分钟 | 切回旧快照 |
| > 40% | 大改/重写 | 新建 collection 后切别名 | 原子切换 | 别名指回旧版 |
| 模型升级 | 全局 | 全量重建新集合 | 原子切换 | 保留上一版本 |

```yaml
rag_incremental:
  splitter:
    max_tokens: 450
    min_tokens: 120
    keep_code_block: true
  normalize:
    strip_trailing_space: true
    keep_punctuation: true
  diff:
    engine: sequence_matcher
    detect_move: true
    min_jaccard_for_rewrite_log: 0.8
  writer:
    batch_upsert: 64
    batch_delete: 128
    order: write_then_delete
    full_rebuild_threshold: 0.40
  embed_model: text-embedding-3-large
  index_alias: kb_active
```

## 六、增量链路状态机与幂等重试

### 6.1 状态机与幂等键设计

每篇文档的更新时间线都挂一个状态机：`PENDING → PARSED → DIFFED → WRITING → VERIFIED → ACTIVE`，任一步失败进入 `FAILED` 并按退避重试，大改走 `REBUILDING` 分支。

状态机落库用的是单行更新加版本号乐观锁，避免两个 worker 同时处理同一篇文档造成重复写。每次状态变更都带上 `updated_at` 与 `worker_id`，排查卡单时直接看哪一步停了超过 5 分钟即可。

幂等键用 `doc_id + source_hash + embed_model`。同一个版本重试多次只会命中已有记录，不会重复发 embedding；如果 worker 在写了一半崩溃，下次从 `WRITING` 状态读取 delta 日志继续。

```mermaid
stateDiagram-v2
    [*] --> PENDING: 检测到文档变更
    PENDING --> PARSED: 解析标题与段落
    PARSED --> DIFFED: 生成指纹并块级对齐
    DIFFED --> WRITING: 变更比 <= 40%
    DIFFED --> REBUILDING: 变更比 > 40%
    WRITING --> VERIFIED: 校验计数与向量维度
    REBUILDING --> VERIFIED: 新集合质检通过
    VERIFIED --> ACTIVE: 别名切换或提交版本
    WRITING --> FAILED: 网络或限流异常
    REBUILDING --> FAILED: 配额或超时
    FAILED --> DIFFED: 退避重试 3 次
    ACTIVE --> [*]
```

### 6.2 写入日志与失败重试

写向量库前先把 delta 计划写进 `rag_chunk_delta` 日志表，记录每个 chunk 的动作和重试次数。worker 失败重启后先读这张表，而不是重新做一次 embedding，防止重复计费和状态漂移。

重试策略按错误类型区分：连接超时和 429 限流退避 2s、8s、20s 重试；维度不匹配或模型名错误属于确定性失败，直接进死信队列并告警，不做无效重试。

这里有个我吃过亏的细节：429 响应通常带 `Retry-After`，最初我没读这个头，固定按自己的退避时间重试，在配额紧张的时段连续撞线，最后被接口封了 10 分钟。改成优先尊重响应头、再叠加自身退避之后才稳定下来。

```sql
CREATE TABLE rag_chunk_delta (
  delta_id      BIGINT PRIMARY KEY AUTO_INCREMENT,
  doc_id        VARCHAR(64) NOT NULL,
  source_hash   VARCHAR(64) NOT NULL,
  embed_model   VARCHAR(64) NOT NULL,
  chunk_id      VARCHAR(128) NOT NULL,
  action        ENUM('UPSERT','DELETE','MOVE') NOT NULL,
  state         ENUM('PENDING','DONE','FAILED') DEFAULT 'PENDING',
  retry_count   TINYINT DEFAULT 0,
  updated_at    DATETIME DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY uk_doc_hash_chunk (doc_id, source_hash, chunk_id)
);
```

日志表用状态而不是布尔值标记完成，是为了让运维一眼分清“还没写”和“写完没确认”。同一 `doc_id + source_hash + chunk_id` 唯一，写入端重放也不会多出行，排查时直接按 `state='FAILED'` 筛。

delta 日志还有一个用处是审计。任意一天想知道某篇文档到底写了多少块、删了哪些旧块，按 `doc_id` 和时间范围查这张表就能还原全过程，不用去翻对象存储或者找模型供应商要调用记录。

## 七、效果验证与真实故障复盘

### 7.1 写入量与召回率对比

改造后连续统计了 14 天：日均更新 40 篇文档，旧全量重建每天平均触发 3.8 次、单次 6 小时；新链路平均单篇 1.4 秒，日均新增与重算 embedding 仅 3,100 次，写入量下降 94.2%。

更关键的是 chunk_id 稳定率：同一月内未被修改的段落 100% 保留原 ID，之前整文件替换导致文档内引用锚点每天有 6% 断链，现在降到 0.1% 以下。

召回质量用 300 条人工标注意图评估集回归，recall@5 从前全量重建的 0.861 变为 0.859，差值在标注噪声内；重排后多路融合补偿了标题路径不入向量的损失。

| 指标 | 全量重建 | 整文件替换 | 段落级增量 |
| --- | --- | --- | --- |
| 单次平均耗时 | 6 小时 12 分 | 18 分钟 | 53 秒 |
| 日均 embedding 调用 | 约 197,000 | 约 7,200 | 约 3,100 |
| 未改段落 ID 变化率 | 100% | 约 98% | 低于 0.1% |
| 引用断链率 | 6.2% | 5.8% | 0.1% |
| 300 页手册小改写入 | 5,200 | 1,860 | 6 |

### 7.2 三个真实故障复盘

上线第一周出过漏更新事故：有同事为了把指纹算快，把归一化写成“删除所有空白再哈希”，结果代码块里 `a + b` 和 `a+b` 被当成同一段，一处表达式修正三天没生效。后来锁定归一化白名单，只动换行、全角和行尾空白。

第二次故障发生在写入顺序。早期实现先删后写，高峰期约 45 秒检索窗口里，用户问到正在更新的手册页面会得到“无相关内容”；改为先写后删并加 2 分钟旧块软删除宽限后消失。

第三次是重试导致重复写入。最初 chunk_id 用时间戳生成，worker 重试后同一段落写入两条向量，检索结果里出现重复引用。换成 `doc_id + content_hash + 序号` 后，重试验证 100 次均只保留一条记录。

日常排障我固化了四条命令，分别用于单篇重跑、查看计划、回滚与校验，避免每次手工进控制台点按钮。

```bash
# 单篇重新解析并走增量更新（幂等，可重复执行）
python -m rag.pipeline run --doc manual-v3.md --mode incremental
# 查看该文档待提交的 delta 计划
python -m rag.pipeline plan --doc manual-v3.md --show-diff
# 回滚到上一个索引版本（切换别名）
python -m rag.pipeline rollback --alias kb_active --to-version 41
# 核对 chunk 数与向量维度，发现缺片立即阻断
python -m rag.pipeline verify --doc manual-v3.md --min-chunks 120
```

## 八、六个高频坑与上线检查清单

结尾两张表来自我们踩过的真实工单与上线评审门禁，建议结合自家切分策略逐项核对，而不是只照抄阈值。

| 高频坑 | 典型现象 | 根本原因 | 处理建议 |
| --- | --- | --- | --- |
| 归一化过度清洗 | 微小修改漏更新 | 空白标点被当噪声抹掉 | 只归一换行与行尾空白 |
| 相似度代替哈希 | 数字改动被漏判 | 余弦接近但语义已变 | 只以精确哈希判未变 |
| 先删后写向量 | 更新窗口检索为空白 | 删除生效早于写入 | 先写后删并留软删除窗口 |
| 随机 chunk_id | 重试后重复向量 | 幂等键不稳定 | 用内容哈希加序号生成 ID |
| 标题拼入 embedding | 移动段落即重算 | 向量输入含易变路径 | 标题只放元数据做过滤 |
| 大改混走增量 | 中途状态半新半旧 | 零散写跨多批难一致 | 改动超过 40% 建新集切换 |

| 检查项 | 操作方法 | 通过标准 |
| --- | --- | --- |
| 段落指纹稳定性 | 同文重算两次并改换行格式 | 指纹一致且不依赖路径 |
| 移动识别抽检 | 调序 10 段后查看 plan | MOVE 命中且 embedding 为 0 |
| 删除旧块清理 | 改写一段后检索旧原文 | 旧 chunk_id 不可命中 |
| 写入顺序审计 | 检查 writer 日志阶段顺序 | upsert 确认后再 delete |
| 幂等重放测试 | 同 source_hash 重放 3 次 | 向量数与计费不翻倍 |
| 召回回归门槛 | 300 条黄金集对比上线前 | recall@5 下降不超 0.01 |

这套增量链路的核心不是复杂的 diff 技巧，而是把“什么算真的变了”写清楚：只有指纹变化才触发重算，只有向量维度或模型变化才触发全量。把这两条守死，5.2 万个 chunk 的知识库也能每天只写几千块。
