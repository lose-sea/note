# RAG 权限过滤检索实战：ACL 模型、向量过滤与实时同步

> 检索系统最贵的故障不是答不出来，而是答出了用户本不该看的那一段。

## 一、后置过滤的三个致命问题

先还原一个线上场景：企业知识库共 210 万个 chunk，某位财务同事提问，检索 top-10 之后，程序在返回前用 ACL 把无权文档剔除，最后只剩 2 条，模型基于这 2 条作答。

看似没问题。真正的问题是：被剔除的那 8 条去了哪里？

### 1. 检索后才裁剪

后置过滤的做法是先召回再删，检索器根本不知道用户能看什么。它按向量相似度老老实实给出最像的 10 条，其中 8 条属于别的部门。

这 8 条已经进入了应用进程。任何一处没管住的日志、埋点、缓存、debug 打印，都可能把它们的内容带出去。权限故障于是从"少看见一条"升级成"多泄露一条"。

更糟的是重排。你把 10 条送进 cross-encoder 打分，分数最高的恰好是那份薪酬表，然后才被 ACL 删掉，这次 GPU 时间和 token 预算全部打水漂。

### 2. top-k 被越权挤占

第二个坑更隐蔽，叫召回塌陷。

假设用户可见的文档只占全库 3%，top-k 取 10，那么期望可见命中只有 0.3 条，注意这个数小于 1。也就是说七成以上的查询会直接返回空。

用二项近似写清楚：`P(空结果) = (1-p)^k = 0.97^10 ≈ 0.74`。

我们做过一次对照压测：同一个"报销标准是多少"的问题，窄权限账号在 k=50 时，后置过滤的 recall@5 只有 0.41，前置过滤能到 0.88。差距不在模型，也不在 embedding，而在过滤器放在了哪一层。

### 3. 泄露面被放大

第三点是工程代价。后置过滤永远回答不了一个基本问题：这条 chunk 到底有没有可能被当前用户看到？

于是你只能在业务层到处补 if。缓存键忘记带用户维度，命中率虚高，跨用户串味。这类 bug 往往在上线半年后才被安全审计翻出来。

| 维度 | 后置过滤 | 前置过滤 |
| --- | --- | --- |
| 实现成本 | 低，改业务层即可 | 中，要改入库与检索 |
| 越权暴露面 | 进入应用内存与日志 | 停留在存储层 |
| 召回稳定性 | 随可见比例塌陷 | 与可见比例无关 |
| 延迟 | 检索快、重排浪费 | 检索略慢、无浪费 |
| 适用场景 | 单租户小库、演示 | 多租户、合规场景 |

结论很直接：权限必须下推到检索，而不是在检索之后打补丁。剩下的问题，是怎么把 ACL 建模、编码、同步这三件事做对。

## 二、ACL 数据模型与权限位

ACL 建模只需要回答两件事：谁（principal），能对什么（resource）做什么（permission）。

"谁"不要只存 user_id。真实组织里权限几乎都来自组和角色，直接给人授权是例外而不是常态。

### 1. 主体与组的继承

主体统一编码成带前缀的字符串，好处是同一份 payload 里可以混存不同粒度的授权：`user:u-7`、`group:fin`、`role:analyst`、`tenant:t-42`。

组要支持继承。财务分析组继承自财务组，用闭包表存 `(child, parent, depth)`，一次查询就能展开用户所有父组。展开后的集合就是这个用户的主体集合，通常在 5 到 20 个之间。

闭包表的深度要设上限，一般 4 层足够。超过 4 层的组织架构，多半是权限设计没收敛，硬撑下去每次变更都要重算几千条文档。

主体集合在写入 payload 前必须排序去重。否则每次重算顺序不同，向量库里的 payload 哈希一直变，增量同步的 diff 就全是噪声。

### 2. 客体与权限位

客体是文档，文档上挂 `acl_entry(principal, perm)`。权限用位掩码表达，读、写、管理三档足够覆盖绝大多数知识库。

| 位 | 值 | 含义 | 典型持有者 |
| --- | --- | --- | --- |
| read | 1 | 可检索、可引用 | 全员或指定组 |
| write | 2 | 可编辑、可重索引 | owner 与协作组 |
| admin | 4 | 可改 ACL、可删除 | 部门管理员 |
| 组合 | 7 | 完全控制 | 知识库管理员 |

检索永远只关心 read 位，所以向量库里只存 read 相关的集合。write 与 admin 留在业务库，避免 payload 膨胀。

### 3. 拒绝优先原则

allow 与 deny 必须分开存，deny 优先于 allow。这是文件系统、S3、K8s RBAC 共同的结论。

原因很现实：员工转岗后，旧的组授权往往来不及清理。只有 allow 时你只能删授权；有了 deny，可以立刻把人拉黑，等权限系统清理完再撤 deny。

deny 建议带 `expires_at`，默认 7 天。到期自动失效，避免临时拉黑变成永久黑名单，半年后没人记得为什么这个人看不到财务库。

```sql
CREATE TABLE doc_acl (
  doc_id     BIGINT      NOT NULL,
  principal  VARCHAR(64) NOT NULL,
  perm       SMALLINT    NOT NULL DEFAULT 1,
  effect     TINYINT     NOT NULL DEFAULT 1,  -- 1 allow, 0 deny
  expires_at DATETIME    NULL,                -- deny 常用，allow 留空
  PRIMARY KEY (doc_id, principal, effect)
);

CREATE TABLE group_closure (
  child_id  VARCHAR(64) NOT NULL,
  parent_id VARCHAR(64) NOT NULL,
  depth     SMALLINT    NOT NULL,
  PRIMARY KEY (child_id, parent_id)
);
```

有了这两张表，用户的主体展开和文档的授权展开都是单表或单 join 能算完的事，不需要在应用层来回往返。

```python
ALLOW, DENY = 1, 0

def principals(uid: str, groups: list[str], roles: list[str]) -> set[str]:
    out = {f"user:{uid}", f"tenant:{uid.split('-')[0]}"}
    out |= {f"group:{g}" for g in groups}
    out |= {f"role:{r}" for r in roles}
    return out

def build_acl(entries, mine: set[str]) -> tuple[list[str], list[str]]:
    allow, deny = set(), set()
    for e in entries:
        if e["principal"] not in mine or not e["perm"] & 1:
            continue                       # 无 read 位的授权直接跳过
        (allow if e["effect"] == ALLOW else deny).add(e["principal"])
    return sorted(allow - deny), sorted(deny)   # deny 覆盖同主体的 allow
```

`allow - deny` 这一行是整套模型的灵魂。把优先级写进集合运算，任何一个调用方都不可能漏掉拒绝规则。

## 三、权限写进向量库元数据

入库时把 ACL 展开成"该 chunk 的可见主体列表"，检索时用过滤表达式命中。这一步决定了后面所有性能与运维成本。

### 1. 冗余写入的策略

chunk 从文档切出来时继承文档 ACL；如果 chunk 自身带字段级限制，再取交集（第六节展开）。

写入 payload 的字段要固定下来：`tenant`、`doc_id`、`acl_read`、`acl_deny`、`acl_version`。命名一旦定下就别改，改一次等于全库重刷。

不要在检索时做 join。向量库的过滤发生在 HNSW 遍历过程中，它只看 payload，不会回表查 MySQL。

### 2. 数组优于位图

两种常见编码：主体数组，或者把组映射成 bit 位图。

位图在定长主体集上很快，但组数过千、或者要表达 deny 时，位图就变成运维噩梦：任何一次组织架构调整都要重算所有 chunk。数组是稀疏的，增量更新只影响相关文档。

体积也要算清楚。平均每 chunk 挂 4 个主体，每主体约 12 字节，加 JSON 开销约 60 字节；200 万 chunk 大约 120 MB payload。这个成本可以接受，还能换来纳秒级的过滤判断。

字段级覆盖的写法很朴素：chunk 自己带 ACL 就用自己的，否则整份继承文档。去重的 denying 集合直接取并集，因为拒绝只会更多，不会更少。

### 3. 过滤表达式方言

各家向量库的过滤语法不同，但能力骨架一致：等值、集合包含、区间、布尔组合。

Qdrant 用 JSON 结构的 filter，注意 `must_not` 与 `must` 是平级的，嵌错了就变成"永远不命中"：

```json
{
  "must": [
    {"key": "tenant", "match": {"value": "t-42"}},
    {"key": "acl_read", "match": {"any": ["group:fin", "role:analyst", "user:u-7"]}},
    {"key": "acl_version", "range": {"gte": 11}}
  ],
  "must_not": [
    {"key": "acl_deny", "match": {"any": ["user:u-7"]}}
  ]
}
```

Milvus 侧是字符串表达式，写法形如 `tenant == "t-42" and ARRAY_CONTAINS(acl_read, "group:fin") and not ARRAY_CONTAINS(acl_deny, "user:u-7")`。

注意 `ARRAY_CONTAINS` 要求字段声明为 `ARRAY<VARCHAR>` 并建 inverted index，否则会退化成逐条判断，延迟直接翻倍。

pgvector 那边就是 SQL，`@>` 与 `not exists` 组合，好处是计划器会帮你选索引，坏处是过滤与向量检索的耦合要靠人调。

| 能力 | Qdrant | Milvus | pgvector |
| --- | --- | --- | --- |
| 集合包含 | match.any | ARRAY_CONTAINS | @> |
| 否定过滤 | must_not | not | not exists |
| 区间 | range | 比较运算符 | between |
| 过滤时机 | HNSW 遍历中 | 标量索引预过滤 | SQL 计划器 |

上生产前先给 `acl_read` 和 `tenant` 建 payload 索引。没索引时 Qdrant 会退化成暴力扫描，2 万以下的库看不出来，200 万时一次查询能到几秒。

## 四、前置过滤的召回率算术

前置过滤把权限塞进检索条件，代价是候选变少。所以要估算可见比例，并据此调整 k。

```mermaid
flowchart LR
  Q["用户提问"] --> I["注入主体集合"]
  I --> F{"检索 + ACL 过滤"}
  F -->|"命中"| P["候选 chunk"]
  F -->|"全被过滤"| E["返回空 + 记审计"]
  P --> R["重排与截断"]
  R --> C["作答前二次校验"]
  C --> L["大模型生成"]
```

### 1. 可见比例估计

p 不需要精确。按租户、按部门做滑动窗口统计：过去一小时检索中，通过 ACL 的候选占召回总数的比例，就是 p 的经验值。

冷启动时没有历史，先取 0.3 兜底，跑够 200 次查询再切到实测值。p 掉到 0.05 以下要告警：说明这个用户权限很窄，任何固定 k 都会频繁返回空。

### 2. 过采样的上限控制

设目标有效条数 t，可见比例 p，则 k 约为 `t / p` 再乘安全系数 1.3，同时给一个硬上限防止延迟失控。

上限怎么定？看 p99。检索延迟随 k 近似线性增长，如果 k=200 时 p99 已经 180ms，那就把上限压到 120，让业务在"召回少一点"和"慢一点"之间选。

```python
import math

def oversample_k(target: int, p: float, cap: int = 200) -> int:
    p = max(p, 0.01)                 # 防除零，也防 k 爆炸
    return min(math.ceil(target / p * 1.3), cap)

for p in (0.5, 0.2, 0.05, 0.01):
    print(f"p={p} -> k={oversample_k(5, p)}")
```

p 等于 0.05 时要 130 条候选才能凑出 5 条有效。这就是为什么很多团队最后放弃"窄权限 + 大 k"，转去做权限分区。

| 可见比例 | 目标条数 | 建议 k | 空结果概率 |
| --- | --- | --- | --- |
| 50% | 5 | 13 | 0.02% |
| 20% | 5 | 33 | 0.06% |
| 5% | 5 | 130 | 0.13% |
| 1% | 5 | 200（封顶） | 13% |

### 3. 排序失真的代价

前置过滤还有一个隐性好处：返回候选天然都可读，重排与截断都在干净集合上做，排序质量不受影响。

后置过滤相反，它先按全库相似度排序，再删掉大半，剩下的顺序其实已经偏离该用户视角下的最优。业务反馈"答得怪"，根因常在这里。

## 五、权限变更传播的延迟问题

这是最容易被低估的一节。权限系统改一条 ACL 只要几毫秒，向量库更新 200 万 chunk 里的 300 条要几秒到几分钟。

### 1. 越权窗口来源

窗口来自三处叠加：业务库提交、变更消息投递、向量库 payload 更新。再加上检索侧的 ACL 缓存 TTL，最坏情况能到 5 分钟以上。

对一个刚被移出财务组的员工，这 5 分钟里他仍然能检索到薪酬文档。合规审计不会接受这个解释。

### 2. 版本向量比对

给每个租户维护单调递增的 `acl_epoch`，每条 chunk 记录写入时的 `acl_version`。检索请求带上 `min_version`，用区间过滤把过期 payload 排除。

更严格的做法是双读校验：向量库返回候选后，用业务库最新 ACL 复核一遍。这层复核很便宜，只查 50 条，但能把窗口压到毫秒级。

消息可能乱序。消费端只接受比本地更大的 epoch，旧消息直接丢弃，否则一次重投就能把刚撤销的权限又写回去。

### 3. 墓碑先行落地

撤销永远比授予更急，所以变更路径要拆成两条。deny 墓碑同步写 Redis 黑名单并立即更新 payload，秒级生效；allow 授予走异步批量刷新，允许分钟级延迟。

```python
import json, time, redis

r = redis.Redis()

def revoke(uid: str, doc_id: int):
    epoch = r.incr("acl:epoch")
    r.set(f"acl:tomb:{uid}:{doc_id}", epoch, ex=86400)
    r.publish("acl:change", json.dumps({
        "op": "deny", "user": uid, "doc": doc_id,
        "epoch": epoch, "ts": int(time.time()),
    }))
```

同步侧要能回答"这次组织调整影响哪些文档"，一条 SQL 就够：

```sql
SELECT DISTINCT a.doc_id
FROM doc_acl a
JOIN group_closure g ON a.principal = CONCAT('group:', g.child_id)
WHERE g.parent_id = 'fin'
  AND a.perm & 1 = 1
  AND a.doc_id NOT IN (
    SELECT doc_id FROM reindex_queue WHERE status = 'pending'
  );
```

重刷动作本身也建议做成显式的运维脚本，跑完看返回的排队数，而不是默默等异步任务：

```bash
#组织调整后重刷受影响文档的 ACL payload
curl -s -X POST "http://kb-ingest:8080/reindex" \
  -H "Content-Type: application/json" \
  -d '{"tenant":"t-42","doc_ids":[881,902,913],"reason":"group_fin_change"}' \
  | jq '.queued, .skipped'
redis-cli -h cache-01 SET acl:epoch "71" EX 86400
```

缓存键必须带 epoch，一次 epoch 递增就把旧缓存全部逻辑失效，不用扫描删除：

```python
def cached_principals(uid: str) -> set[str]:
    epoch = (r.get("acl:epoch") or b"0").decode()
    key = f"acl:{epoch}:u:{uid}"
    hit = r.smembers(key)
    if hit:
        return {x.decode() for x in hit}
    ps = load_principals(uid)          # 回源业务库
    pipe = r.pipeline()
    pipe.sadd(key, *ps)
    pipe.expire(key, 300)
    pipe.execute()
    return ps
```

| 机制 | 生效延迟 | 成本 | 正确性 |
| --- | --- | --- | --- |
| 仅缓存 TTL | 最长 300s | 最低 | 有明显越权窗口 |
| 版本向量过滤 | 秒级 | 中，多一次区间条件 | 好，依赖 epoch 单调 |
| deny 墓碑 | 亚秒级 | 中，多一次黑名单查 | 最好，撤销优先 |
| 双读复核 | 毫秒级 | 高，多一次回源 | 最稳，适合合规场景 |

工程上通常是墓碑 + 版本向量 + 缓存键三段组合，双读复核只在敏感租户开启。

## 六、字段级权限的切割粒度

文档级 ACL 是最小可用方案，但在人事、财务、法务场景经常不够：同一份合同，金额条款只给财务看，履约条款给业务看。

### 1. 文档级最简单

chunk 全量继承文档 ACL，检索端只有一个过滤条件。运维成本最低，payload 最小，是默认选择。

缺点是粒度粗。一份 40 页的尽调报告，只有 2 页含敏感股权结构，另外 38 页对其他部门完全无害，却整份都被藏起来。

遮蔽过度本身也是故障。业务方会觉得"这个库什么都有，就是搜不到"，然后转去私下传文件，权限体系反而被绕过。

### 2. 字段级切分更细

字段级 ACL 要求切分时就绑定权限。表格行、合同条款、简历段落都可以成为权限单元。

关键约束：权限单元必须是切分边界的超集。如果切分把一个敏感条款劈成两半，一半带 ACL 一半不带，那就是确定的数据泄露。

实现上让解析器输出带 `span` 的权限标注，切块时按 span 对齐，跨 span 的 chunk 取交集的 ACL。这一步做完，后面所有环节都只看 chunk 级结果。

### 3. 交集而非并集

混合模型下，chunk 最终可见集合是文档 ACL 与字段 ACL 的交集：`acl_read = doc.acl_read ∩ field.acl_read`，而 `acl_deny = doc.acl_deny ∪ field.acl_deny`。

允许取交集、拒绝取并集，方向搞反一个就是事故。检索端不需要知道交集怎么来的，它只看 chunk payload，所以任何 ACL 变更都必须触发 chunk 级重算。

评估粒度是否合适，看两个指标：过度遮蔽率（本可回答却因过滤变空的比例）和泄露率（应过滤却出现的内容占比）。前者靠抽样，后者只能是零。

| 维度 | 文档级 ACL | 字段级 ACL |
| --- | --- | --- |
| 粒度 | 整篇可见或不可见 | 段落、表格行、条款 |
| payload 体积 | 小 | 中，每 chunk 单独存 |
| 变更触发范围 | 文档下全部 chunk | 仅受影响 chunk |
| 切分要求 | 无 | 权限单元对齐切分边界 |
| 典型场景 | 部门知识库 | 合同、简历、财报 |

## 七、多租户隔离的落地形态

SaaS 场景下，租户之间的隔离强度直接决定你能不能签下大客户。

### 1. 独立集合硬隔离

每租户一个 collection，物理隔离。优点是过滤条件里永远不必写 tenant，杜绝"忘记带 tenant 条件"这类事故；备份、迁移、按租户删除都很干净。

代价是运维规模。500 个租户就是 500 个 collection，HNSW 索引内存碎片化，小租户空转浪费。冷租户的索引可以强制落盘，热租户常驻内存。

### 2. 分区与命名空间

折中做法是共享 collection 加 partition key 或 namespace。Milvus 的 partition key、Qdrant 的 payload 索引加别名路由都属于这一类。

它在隔离性与成本之间取平衡，但要求服务端强制注入 tenant 条件，客户端传什么 filter 都不作数。

### 3. 共享过滤最省

纯 payload 过滤成本最低，适合长尾小租户。风险也最高：一次 filter 拼装失误就是跨租户泄露，而且是静默的。

建议做三级分层：头部客户独立集合，腰部客户分区，长尾共享并加服务端断言。

```yaml
tenants:
  t-42:
    mode: collection          # 独立集合
    collection: kb_t42
  t-77:
    mode: partition           # 共享集合 + 分区
    collection: kb_shared
    partition_key: t-77
  default:
    mode: payload             # 长尾共享
    collection: kb_shared
    require_server_filter: true
    max_k: 60
```

拼装 filter 的最后一步加一条断言 `assert "tenant" in final_filter`，谁改代码都绕不过这条。

租户删除要单独设计。独立集合是一条 drop 命令的事；共享过滤模式下得按 tenant 扫全量删除，还得防漏，因为残留下一条向量就是一次数据泄露。

| 形态 | 隔离强度 | 成本 | 适用规模 |
| --- | --- | --- | --- |
| 独立 collection | 强，物理隔离 | 高 | 头部大客户 |
| 分区 / 命名空间 | 中 | 中 | 腰部客户 |
| payload 过滤 | 弱，依赖代码正确 | 低 | 长尾小租户 |

## 八、上线检查清单与踩坑复盘

### 1. 六个最典型的坑

一，缓存键漏了用户维度。同一 query 被不同权限的用户命中同一缓存，直接串数据。

二，只做 allow 没做 deny。转岗员工靠"删授权"清理，清理任务一失败就长期越权。

三，filter 里用了 should 而不是 must。Qdrant 里 should 是"或"，权限条件变成可选，等于没写。

四，ACL 更新只改了业务库。向量库 payload 还是旧的，检索照样命中，日志里一片正常。

五，信任客户端传入的 filter。前端改一个参数就能看别的租户，必须服务端覆盖。

六，空结果不区分"没有"与"无权"。日志里混在一起，排障与安全审计都做不下去。

### 2. 上线检查清单

| 检查项 | 通过标准 |
| --- | --- |
| 过滤位置 | ACL 条件在检索请求内，业务层无剔除逻辑 |
| deny 生效 | 黑名单主体 1 秒内检索不可见 |
| 缓存键 | 含 tenant、user、acl_epoch 三段 |
| 租户注入 | 服务端断言 tenant 条件存在 |
| 空结果分类 | deny_filtered 与 no_hit 分别埋点 |
| 压测基线 | p=0.05 场景下 k 与延迟曲线有记录 |
| 降级开关 | 可一键退化为"只放行 owner" |

审计不要只记成功。被拒绝的访问才是安全分析的主料，字段至少覆盖这几项：

| 字段 | 示例 | 用途 |
| --- | --- | --- |
| request_id | r-9f2c | 串起检索、重排、作答三段 |
| user / tenant | u-7 / t-42 | 定位主体与隔离域 |
| doc_id | d-881 | 判断是系统性规则还是个案 |
| reason | acl_deny | 区分 deny、无授权、版本过期 |
| latency_ms | 3 | 确认过滤没拖慢主链路 |

这五个字段加起来不到 80 字节，但能在事故复盘时省下几个小时。建议全部写入结构化日志，而不是拼在一段自由文本里。

最后提醒一句：任何一次"临时放开权限先让客户用起来"，都应该落到工单和到期时间上。权限系统的债不会自己消失，它只会以越权事故的形式结算。

> 权限不是检索的外挂装饰，而是索引结构的一部分。谁能看到什么，必须在召回发生的那一刻就被决定。
