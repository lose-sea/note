# LangChain 文档元数据补全实战：来源、时间与权限字段

> 上周五凌晨，知识库问答突然出现大量越权引用与过期条文，排查后发现向量库里七成 Document 缺少来源路径、生效时间与部门权限字段。检索召回只看文本相似度，后端过滤条件全失效，最终把不该看的合同片段喂进了回答。这次事故迫使我彻底重做元数据补全链路。

## 一、线上元数据缺失事故复盘

那晚的告警来自合规审计：三名普通客服用自然语言提问，模型竟然复述了内部薪酬方案。我第一时间拉了 Milvus 和 PG 的对照数据，发现这批文档在入库时只写了 `source` 文本，完全没有 `acl_groups` 和 `effective_from` 字段。

更隐蔽的是，LangChain 的 `Document.metadata` 默认允许空字典，很多加载器如 `TextLoader` 和自定义 `DirectoryLoader` 不会报错。等到检索阶段拼过滤语法时，代码逻辑判断 `acl` 缺失就退化为全量放行，于是隐患彻底爆发。

| 元数据字段 | 事故文档缺失率 | 业务风险等级 | 掩盖的根源 |
| --- | --- | --- | --- |
| source | 72.4% | 高 | 批量 Excel 导入未透传文件路径 |
| effective_from | 68.1% | 高 | 旧版爬虫只抓正文未解析发布日期 |
| acl_groups | 81.5% | 极高 | 多租户共用库时未做权限栅栏 |
| doc_version | 54.0% | 中 | 覆盖更新时未保留旧版本号 |
| owner | 39.2% | 低 | 离线脚本缺少责任人登记 |

复盘得到的第一个结论很明确：元数据不能靠上游自觉填写，必须当成强类型契约在建链阶段统一补齐，不允许任何字段静默降级为空。第二个结论是，历史和增量链路必须走同一套校验器，否则旧数据会长期污染检索结果。

事后的损失核算并不轻。我们在两天内抽检了 460 条历史问答记录，确认有 19 条回答包含了跨部门敏感条款，不得不暂停问答入口 4 小时做全量比对，并重新清洗了 14.2 万份存量文档。

### 1.1 事故时间线与定位过程

当晚 01:20 监控显示问答平均延迟正常，但人工抽检连续 5 个问题命中无权限文档。我们通过 `run_id` 回查向量检索日志，发现 `expr` 过滤器居然被拼成了空字符串，导致 `search` 请求在全库范围内直接返回 Top10。

我很快定位到根因：源自 Python 的 `dict.get("acl_groups")` 返回了 `None`，拼接表达式时被当成“不需要限制”。这暴露了代码容错过度的问题，把安全边界也一起容错了。

凌晨 02:05 我们紧急给检索层打了一个只读补丁，把缺失 `acl_groups` 的片段全部强制拦截，先把越权面止血。第二天上午再顺着写入日志逐批溯源，发现脏数据来自三个互不协同的入口脚本。

## 二、文档元数据统一数据模型

要根治碎片化，先把散落在 Markdown 头、文件名、JSON 配置和数据库里的信息收敛成固定 Schema。我用 Pydantic 定义了一套与 LangChain `Document` 解耦的元数据模型，要求所有字段在进入切分器之前必须先通过校验。

模型字段分为四大类：来源溯源（`source`、`source_type`、`source_hash`）、时间属性（`effective_from`、`effective_to`、`ingested_at`）、权限栅栏（`tenant_id`、`acl_groups`、`classification`）以及血缘信息（`doc_version`、`owner`、`chunk_index`）。

这种分层好处在于，向量库过滤只需要标量字段，复杂对象则落库到业务表。LangChain 的 `Document` 可以在 `metadata` 中保留标量索引，同时把完整结构存进外部 Payload，避免检索端序列化膨胀。

```mermaid
flowchart LR
    A[原始文档 loader] --> B[字段抽取与归一化]
    B --> C{Schema 强校验}
    C -->|缺失必填| D[规则推断队列]
    D -->|路径或正文解析| B
    D -->|仍无法确认| E[人工复核隔离区]
    C -->|通过| F[Document 切分]
    F --> G[继承父级来源时间权限]
    G --> H[写向量库 + PG 元数据表]
    H --> I[每日漂移巡检]
```

| 字段类别 | 关键字段名 | 数据类型 | 向量库可过滤 |
| --- | --- | --- | --- |
| 来源溯源 | source / source_hash | string | 仅 source 前缀 |
| 时间属性 | effective_from / effective_to | int64(epoch) | 是 |
| 权限栅栏 | tenant_id / acl_groups | string / array | 是 |
| 血缘信息 | doc_version / owner | int / string | doc_version |

```json
{
  "doc_id": "policy-hr-2026-041",
  "source": "s3://wiki-prod/hr/policy_2026.md",
  "source_type": "markdown",
  "effective_from": 1767225600,
  "effective_to": null,
  "tenant_id": "corp-cn",
  "acl_groups": ["hr:all", "legal:audit"],
  "classification": "internal",
  "doc_version": 3,
  "ingested_at": 1774836000
}
```

### 2.1 字段归一化与类型约束

原始数据经常混杂字符串时间、相对路径和数组逗号串，我统一在装载器出口做归一化。时间一律转 UTC 秒级时间戳，权限组统一小写并去除空白项，空时间用 `0` 和 `4102444800` 表示起止哨兵值。

权限数组必须去重排序后再落库，避免同一文档出现 `["HR:All", "hr:all "]` 这类看似不同实则同义的脏权限，给后续索引与审计带来额外噪声。

这样检索过滤器就不必处理空值分支，直接写成 `effective_from <= now and effective_to >= now`，既减少拼接错误，也让底层索引能稳定利用范围扫描。

为了让后续升级可追踪，我在每个 Document 里写入 `meta_schema_version=2`。旧版没有该字段的记录会在首次回表补全时自动升级，避免线上线下字段口径悄悄分叉。

## 三、来源与时间字段的自动补全

面对历史脏数据，我把补全顺序设计为“显式声明优先、路径规则次之、内容头兜底、最后人工队列”。每补全一条字段，都会记录来源证据和置信度，便于后续抽检，而不是随手塞个默认值蒙混过关。

来源字段我要求保留可定位 URI，绝不接受裸文件名。如果是本地目录扫描，就结合存储前缀拼成 `s3://` 或 `git://` 链接；网页抓取则剥掉追踪参数只留 canonical URL，同时计算内容 SHA256 作为 `source_hash`，方便去重。

时间字段最容易出错的是默认把入库时间当成生效时间。我拆成两步：先从 YAML front-matter、文件名中的 `2026-04` 或正文首段日期做正则抽取；如果确实找不到，则标记 `time_inferred=1` 并进入待复核清单，绝不让它静默冒充核准时间。

```python
import hashlib, re, time
from datetime import datetime, timezone

DATE_RE = re.compile(r"(20\d{2})[-/_年](\d{1,2})(?:[-/_月](\d{1,2}))?")

def parse_date(raw: str) -> tuple[int, int]:
    m = DATE_RE.search(raw or "")
    if not m:
        return 0, 0
    y, mo, d = int(m.group(1)), int(m.group(2)), int(m.group(3) or 1)
    ts = int(datetime(y, mo, d, tzinfo=timezone.utc).timestamp())
    return ts, 1

def build_source_meta(uri: str, content: bytes, declared: dict) -> dict:
    sha = hashlib.sha256(content).hexdigest()[:16]
    ef, flag = parse_date(declared.get("effective_from", ""))
    ingress = int(time.time())
    return {"source": uri.strip(), "source_hash": sha,
            "effective_from": ef or ingress, "time_inferred": flag}
```

### 3.1 文件名与目录前缀映射

我们仓库的文档路径遵守 `dept/year/category/name` 约定，例如 `hr/2026/q2/leave_rules.md`。利用规则表把 `hr` 映射成部门权限组 `hr:all`，把 `legal` 映射成 `legal:all`，能自动补齐七成历史文档权限。

但这条捷径必须接白名单校验：凡路径不在登记目录清单内的文件，一律标为 `classification=unclassified` 并禁止进入生产索引，避免测试草稿误混进正式知识库。

### 3.2 时区边界与生效窗口核对

国内业务规则常写“2026 年 4 月 1 日生效”，如果按 UTC 零点转换，会比北京时间晚 8 小时生效，导致当天上午的问答引用到旧制度。我把无时区日期显式绑定到 `Asia/Shanghai` 再转秒级时间戳。

对比文档时我发现，制度废止类文档往往没有显式结束时间，如果统一设成永久有效，会与新版本同时被检索。我的做法是在导入新版本时自动把同源上一版 `effective_to` 回填为新版 `effective_from - 1`。

## 四、权限字段继承与隔离设计

多租户知识库最忌只靠应用层拼 SQL 过滤。我给每个文档片段强制写入 `tenant_id` 与 `acl_groups`，并在向量检索调用侧用参数化表达式构造护栏，确保租户边界和文档级权限同时生效，绝不依赖提示词约束。

权限组设计遵循最小可见原则：拆成“公开只读组、部门组、专项授权组”三级。`acl_groups` 列表在存入向量库时转为小写字符串数组，检索时用 `ARRAY_ANY` 或 Qdrant 的 `MatchAny` 条件，避免后台 N+1 次单独查询。

针对父文档切分出来的子片段，我的补全器强制继承父级的 `acl_groups`、`tenant_id` 和 `effective_to`，同时不允许子片段自行扩权。新增片段若试图写入更宽的组，校验器直接拒绝并把文档送入隔离区。

```sql
-- 每晚核对权限继承结果：拦截子片段越权扩权的记录
WITH parent_acl AS (
  SELECT doc_id, tenant_id, acl_groups
  FROM doc_metadata
  WHERE chunk_index = 0
)
SELECT c.doc_id, c.chunk_index, c.acl_groups AS child_acl,
       p.acl_groups AS parent_acl, c.tenant_id
FROM doc_metadata c
JOIN parent_acl p ON p.doc_id = c.doc_id
WHERE c.tenant_id <> p.tenant_id
   OR NOT (c.acl_groups <@ p.acl_groups)
LIMIT 200;
```

| 权限场景 | 存储字段取值 | 检索过滤表达式 | 失败处置 |
| --- | --- | --- | --- |
| 跨租户隔离 | tenant_id=corp-cn | tenant_id == $tid | 强制加锁禁止透传 |
| 部门范围 | acl_groups=["hr:all"] | acl_groups ∩ user_groups | 空结果返回提示 |
| 绝密临时授权 | classification=secret | 双重校验 + 审计日志 | 降级人工审批 |
| 缺失字段脏数据 | acl_groups=[] | 默认全部拦截 | 写死拒绝分支 |

### 4.1 空权限字段的失败闭环

我在检索封装层的入口写了刚性断言：只要 `acl_groups` 为空、类型不是列表或不包含 `tenant_id`，立刻抛出 `MetadataGuardError` 而不是继续往下查。这个改动在上线灰度期间拦截了 143 次旧脚本写入请求，直接堵住了越权口子。

同时配合只读审计表记录每次拒绝，运维人员按批次修正后再重放，不会因为“怕报错”又把容错逻辑加回去。

对于人员调岗或离职，权限变更必须做到 15 秒内生效。我在检索前缓存用户组列表时只留 10 秒短 TTL，并在组变更事件里主动失效相关租户缓存，避免旧权限还在继续放过已调岗员工的查询。

## 五、批量补全管道与幂等策略

存量有 18 万份文档，如果逐份调接口加锁耗时会超过十小时。我采用两阶段批处理：先离线扫描元数据差异生成待修复清单，再按 `docs_content_hash` 分片异步补全，每批控制在 500 个 `Document`，单次耗时稳定在 18 秒左右。

补全动作必须幂等。重复执行同一条记录时，以内容哈希和版本号做乐观校验：已补齐且哈希未变则直接跳过，哈希变了但版本号回退则报警而不是覆盖，防止旧备份任务把新补丁冲掉。

整个流程包含四个环节：解析原始记录、合并推断结果、Schema 严格校验、写回向量库与关系库。只有向量库和 PG 元数据表都提交成功才标记该批次完成，避免两边漂移。

```lua
-- Redis 分片幂等锁：防止两个 worker 同时回写同一 doc_id
local key = KEYS[1]
local token = ARGV[1]
local ttl = tonumber(ARGV[2])
local ok = redis.call('SET', key, token, 'NX', 'PX', ttl)
if ok then
  return 1
end
local cur = redis.call('GET', key)
if cur == token then
  redis.call('PEXPIRE', key, ttl)
  return 1
end
return 0
```

| 批次规模 | 并发度 | 单批耗时 | 内存占用 | 失败重试策略 |
| --- | --- | --- | --- | --- |
| 100 文档 | 4 | 4.6s | 120MB | 指数退避 3 次 |
| 500 文档 | 8 | 18.2s | 410MB | 仅重放失败项 |
| 2000 文档 | 16 | 74.0s | 1.5GB | 断点续跑 + 死信表 |
| 全量 18 万 | 8 | 1.9h | 420MB | 分片游标持久化 |

### 5.1 断点续跑与死信兜底

任务状态记在 Redis 游标键里，每个分片记录 `last_doc_id` 与 `retry_count`。遇到解析异常或上游 S3 超时，超过 3 次就落入死信表并继续下一批，保证长任务不被单条脏数据卡死。

每天凌晨增量任务还会做一次“上游存在但向量元数据缺失”的对账扫描，把漏网文档自动送进修复队列，实现闭环而不是一次性救火。

死信表每两小时触发一次重放，重放前先检查依赖服务健康度。若某类错误连续 10 分钟翻倍，就自动降并发到 2 并暂停新分片消费，避免补全任务反过来打垮在线检索集群。

## 六、向量库检索过滤与索引调优

补全完字段后，性能问题紧跟着出现。Post-filter 方式先取 Top20 再按 ACL 过滤，结果在部门成员查询时经常只剩 2 条，甚至有召回为零的情况。于是我改用向量库原生 pre-filter，把 `tenant_id`、`acl_groups` 和 `effective_from` 建成 payload 索引。

以 Qdrant 和 Milvus 为例，我在集合初始化时显式给标量字段建索引：keyword 型给 `tenant_id` 与 `acl_groups`，integer 型给 `effective_from` 与 `effective_to`，布尔/小整型给 `is_deleted`。少建一个索引，高并发下就会退化成全表扫描。

使用 LangChain 封装检索器时，我不让大模型自行拼 filter，而是由鉴权中间件生成固定的 `QdrantFilter` 对象传进去。每个请求只生成一次过滤条件并同时作用于 dense 与 sparse 两路召回，确保混合检索口径完全一致。

| 检索模式 | P50 延迟 | P99 延迟 | 权限召回准确率 | 适用场景 |
| --- | --- | --- | --- | --- |
| 无过滤取 Top10 后过滤 | 28ms | 62ms | 84.0% | 严禁生产使用 |
| payload 索引前置过滤 | 34ms | 79ms | 99.6% | 主检索默认 |
| 两阶段宽召回再重排 | 91ms | 210ms | 99.4% | 高风险审计场景 |
| 仅元数据回表过滤 | 120ms | 340ms | 98.8% | 低频管理后台 |

### 6.1 过滤基数过大时的分片技巧

当某个大部门拥有数万文档、但具体用户组很窄时，单条件 `MatchAny` 依然可能扫描过多候选。我会优先用小基数条件 `tenant_id` 与 `department_code` 缩圈，再把大范围组查询留给后续精确判断，把 P99 从 190ms 压回了 82ms。

另外，给每个 `Document.metadata` 只放可过滤标量，把正文摘要和长路径放进 `page_content` 元信息或引用字段。这样索引体积减少约 23%，写入吞吐也稳定上升。

为了避免每次请求重复构造嵌套过滤器对象，我在鉴权中间件里按“租户加用户组哈希”做了 10 秒短缓存。命中缓存时过滤对象零拷贝复用，高并发压测中过滤器构造开销从 6ms 降到了 0.3ms。

## 七、治理审计与漂移监控落地

字段补全不是一次性工程，新业务接入又会带来新格式。为此我配置了每日元数据健康度巡检：统计缺失率、默认值占比、时间越界分布和权限组异常率，任一指标超过阈值就直接告警到值班群。

我还设置了元数据版本号基线，任何不合规写入在发布前由 CI 检查器阻断。如果有人绕过管道手工写库，夜间比对会对差异文档自动冻结，避免脏数据悄悄参与线上检索。

每周五我们还会固定抽取 200 份文档做人工复核，重点检查日期推断样本与新增权限组是否合理。复核结果写回规则库，用来修正路径映射表，让人工投入随着规则完善逐步下降。

```yaml
metadata_guard:
  required_fields: [source, source_hash, effective_from, tenant_id, acl_groups]
  max_missing_rate: 0.005
  max_inferred_time_rate: 0.08
  allowed_acl_prefixes: ["hr:", "legal:", "fin:", "public:all"]
  freeze_on_violation: true
  audit_exporter:
    type: prometheus
    metrics:
      - doc_meta_missing_total
      - doc_meta_inferred_total
      - doc_meta_guard_reject_total
```

### 7.1 告警分级与值班联动

我把异常分成三级：单文档失败记入死信不打扰值班；批次缺失率超 5% 发企业微信提醒；权限字段异常或疑似跨租户写入则触发 P1 电话告警并自动切到只读快照索引。

上线两周里，这套阈值捕获了 3 次上游爬虫改版导致的日期全空事故，都在 6 分钟内自动回滚批次，没有再污染线上查询。

Prometheus 指标标签只保留租户与来源类型两个维度，严禁把 `doc_id` 塞进 label，否则时序基数会瞬间失控。具体异常文档清单放到日志归档里按需查询，既轻量又不丢现场。

## 八、性能压测与上线切换验证

正式切换前，我用回放流量做了 30 分钟压测：同时模拟 60 QPS 检索与 2000 docs/min 批量入库。补全管道开启严格校验后，入库 CPU 上升约 11%，但换来的是零越权召回。

切换采用双写影子比对：新旧索引同时接受查询，ES 只读影子集群对比前 20 条结果集。连续 48 小时抽样 1200 条请求，权限差异全部为预期的拦截项，延迟 P99 保持在 85ms 以内才正式切流。

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY etl/ ./etl/
ENV ENRICH_BATCH_SIZE=500
ENV ENRICH_CONCURRENCY=8
ENV META_SCHEMA_VERSION=2
ENV PYTHONUNBUFFERED=1
CMD ["python", "-m", "etl.worker", "--strict-schema"]
```

```bash
#!/usr/bin/env bash
set -euo pipefail
# 1) 抽检待补全样本，确认来源与权限字段非空
python -m etl.enrich \
  --input s3://wiki-prod/hr/policy_2026.md \
  --dry-run --emit-report /tmp/enrich_sample.json
# 2) 严格校验 Schema，任何缺失直接非零退出
jq -e 'all(.[]; (.source|length>0) and (.acl_groups|length>0))' \
  /tmp/enrich_sample.json
# 3) 小批灰度回放 200 条并核对过滤命中
python -m rag.replay_eval --batch 200 --check-acl --max-p99-ms 90
```

### 8.1 回滚预案与数据快照

每次批量切换前，我都会在集合维度打只读快照并记录 collection alias 版本号。如果线上出现召回断崖或权限误放，只需把 alias 切回上一版，5 分钟内即可恢复，而不是手忙脚乱逐条回滚文档。

压测后我们定下三条硬门槛：全字段缺失率低于 0.5%，权限过滤命令覆盖 100% 请求，单条补全 P99 不超过 45ms，全部达标之后才进入第二批次主题库扩容。

容器部署时将 worker 内存上限设为 2GiB，并设置 OOM 后只退避不无限重启的探针策略。容器启动后先跑 100 条干跑自检，只有 Schema 与权限白名单全部通过才开启消费队列。

## 六个高频坑

1. **把入库时间当生效时间**：历史法规被误标为今天生效，导致过期条款重新生效；必须区分 `effective_from` 与 `ingested_at`。
2. **空字段默认放行**：`acl_groups` 缺失时拼出空过滤表达式，直接击穿多租户隔离；入口必须硬断言拒止。
3. **只备份向量不备份元数据**：重建索引时权限全靠猜；元数据关系库与向量库必须成对版本化。
4. **子片段自行扩权**：切分器复制元数据时误把父级内部组降成 public；继承规则要单向收窄，禁止扩权。
5. **过滤字段未建 payload 索引**：数据涨到 20 万条后 P99 飙升四倍；上线前必须核对标量索引清单。
6. **白名单路径外文件漏网**：临时草稿进入生产库并继承默认权限；未登记目录一律隔离拦截。

## 上线前检查清单

| 检查项 | 验收标准 | 责任人 |
| --- | --- | --- |
| 必填字段完整性 | source/source_hash/effective_from/tenant_id/acl_groups 100% 非空 | 数据工程 |
| 时间字段合理性 | 生效起止时间误差 <= 24h，推断面占比 <= 8% | 知识运营 |
| 权限隔离回归 | 跨租户与跨部门抽样用例全部拦截 | 安全测试 |
| 向量索引就绪 | payload 标量索引全部命中，P99 <= 90ms | 平台研发 |
| 幂等重放验证 | 重复跑同批任务无重复入库、无版本回退 | ETL 负责人 |
| 告警与回滚演练 | 快照 alias 可在 5 分钟内切回且告警可达值班 | SRE |
