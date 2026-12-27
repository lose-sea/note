# MCP 日志与审计合规实战：敏感参数脱敏与调用回溯链路

> 上个月做安全演练时，红队没靠漏洞拿权限，而是直接从 ELK 的 MCP 工具调用日志里搜出了三组明文数据库连接串、一段未脱敏的用户身份证号和一条带 Bearer Token 的 HTTP 请求头。
> 更尴尬的是，合规团队随后抽查一笔疑似越权退款的 Agent 调用，我们翻了四个服务的日志，居然拼不出“是哪个用户意图、经由哪次 Prompt、触发了哪个 MCP Tool、最终改了哪张表”。
> 下面把我把这套 MCP 审计链路推倒重做的过程、脱敏双引擎实现、回溯存储设计和线上踩坑完整摊开讲清楚。

## 一、先说一次线上泄露与审计失灵事故

去年底我们把 CRM、工单和报表封装为 MCP Server 接入三个 Agent，当时图省事直接打了 `logger.info(request.params)`。

某周三下午，运维排查超时时把完整 JSON-RPC 报文截图发进百人大群，`arguments` 里赫然躺着客户手机号、银行卡后六位和临时导出 URL。

连夜扫描 30 天索引发现，4,200 万条日志中约 11.4% 含未脱敏凭据或 PII，且分散在宿主、网关、工具三仓，字段口径完全割裂。

### 1.1 明文落盘带来的三重风险

第一重是**内部横向扩散**。研发、外包均有日志只读权限，一旦泄露下游 API Key 或 JWT，攻击面瞬间放大到整个日志集群。

第二重是**合规不通过**。按等保 2.0 三级规范，凭据禁止明文落盘，PII 须满足最小化留存、脱敏检索与访问审计。

第三重是**无法定责**。单次提问常触发 5～12 次工具调用，缺少统一因果链 ID 时，根本分不清是用户诱导、模型幻觉还是工具越权。

### 1.2 从排查盲区倒推建设目标

复盘会上我们放弃了“先补正则再说”的临时方案，定下了四条硬指标，作为重构 MCP 审计链路的验收红线。

第一，**默认零明文**：所有进出参数与返回值落盘前必过强制脱敏，杜绝漏标裸奔。

第二，**全链路可回溯**：任意副作用 3 秒内按 `trace_id` 串起用户、会话、子 Agent 与工具版本。

第三，**防篡改可举证**：依赖哈希链与 WORM 冷归档，私改记录会在巡检时暴露。

第四，**低损耗保主链**：中间件 P99 增幅 ≤5ms，审计后端抖动时绝不阻塞业务请求。

## 二、MCP调用审计的合规边界与采集模型

很多人一提“审计日志”，第一反应是把所有 RPC 报文原封不动塞进 ClickHouse。其实业务排障日志和合规审计日志完全是两回事，混在一起既浪费存储又拉高泄露概率。

排障日志关注堆栈、耗时、重试细节，通常保留 7 到 14 天；审计日志关注**谁（Who）、在什么时候（When）、通过哪个模型和代理（Via）、对哪个资源（Target）、做了什么操作（Action）、结果如何（Outcome）**，往往需要保留 180 天甚至 3 年。

### 2.1 对齐合规标准的字段边界

我们把监管要求和内部风控规则拆开对照，明确哪些字段必须采集、哪些只能存哈希摘要、哪些必须直接丢弃，避免过度采集变成新的数据负债。

| 合规域 | 核心要求 | 必须采集字段 | 脱敏与留存底线 |
| :--- | :--- | :--- | :--- |
| 等保 2.0 三级 | 操作可追溯、日志防篡改、留存 ≥180 天 | 主体ID、来源IP、工具名、操作时间、结果码、哈希链 | 敏感参数脱敏；热存 30 天 + 冷归档 180 天 |
| GDPR / 个保法 | 最小必要、可响应删除权、PII 隔离 | 匿名化用户令牌、字段分级标签、授权凭据版本 | 原文禁止进审计库；支持按 `subject_hash` 溯源 |
| SOC2 / 内控审计 | 变更审批关联、管理员越权告警 | `approval_id`、租户ID、工具版本、前后摘要Hash | 写操作记录变更 Diff 的字段级摘要 |
| 模型安全风控 | 提示词注入取证、工具越权拦截 | `session_id`、调用深度、策略命中规则、拦截原因 | 仅保留命中规则片段的掩码副本，不存整段原文 |

这张表落地后，我们砍掉了原日志里 62% 的无价值冗余字段，比如冗长的 HTML 返回体、二进制附件 Base64 内容以及重复的 Tool Schema 定义，单个事件的平均体积从 14.8KB 降到了 1.6KB。

### 2.2 四层采集点与职责划分

MCP 通信存在 stdio、SSE 和 Streamable HTTP 三种常见传输方式。如果只在单个 Tool 代码里打点，很容易漏掉框架层报错、鉴权失败以及被策略拦截的请求。

我们最终采用了“网关主采、宿主补上下文、Tool 补副作用摘要”的分层模型，整体数据流如下图所示：

```mermaid
flowchart LR
    U[终端用户/应用] --> H[Agent宿主层\n注入trace/session]
    H --> G[MCP统一网关\n鉴权+策略+脱敏]
    G --> T[MCP Server/Tool\n执行+回传副作用Hash]
    G --> Q[内存有界队列\n异步哈希链打包]
    Q --> C[OTel Collector\n二次兜底扫描]
    C --> CH[(ClickHouse热库\n30天查询)]
    C --> S3[(对象存储WORM\n180天+只读锁定)]
```

这套分工的核心是**让业务代码退出脱敏主路径**。新工具只要走网关，调用主体、策略判决与脱敏参数便会自动入流。本地 `stdio` 工具通过轻量 Sidecar Proxy 统一上报，口径完全一致。

## 三、全链路Trace与不可篡改事件结构

在 Agent 场景下，仅靠传统微服务的 `trace_id` 是不够的。因为一次长对话可能包含 20 个回合，每个回合里模型又可能并行发起 3 个工具调用，甚至委派给另一个子 Agent 去执行。

所以我们把回溯标识拆成了四个正交维度：`trace_id`（单次用户请求根链）、`session_id`（多轮会话聚合）、`turn_id`（当前对话轮次）、`parent_span_id`（区分主 Agent 还是子 Agent 委派）。

### 3.1 统一审计事件信封设计

所有 MCP 网关与 Sidecar 输出的审计记录，都强制遵循同一套 Schema。下面是一条真实脱敏后的标准事件 JSON 示例：

```json
{
  "schema_ver": "1.2",
  "event_id": "evt_01J9XK8Q",
  "ts_utc": "2026-12-20T09:14:22.418Z",
  "trace_id": "4bf92f3577b34da6", "span_id": "00f067aa",
  "parent_span_id": "a2fb4a1d", "session_id": "sess_98f2a1",
  "actor": {"tenant": "t_core", "user_hash": "hmac:8a4f"},
  "mcp": {"server": "billing", "tool": "refund", "op": "write"},
  "args_masked": {"order_id": "ORD-****89", "phone": "138****4210"},
  "result": {"status": "ok", "ms": 142, "out_sha256": "e3b0c442"},
  "chain": {"seq": 48291, "prev": "7c2f90ab", "h": "1d8e44cf"}
}
```

注意其中的 `chain` 字段。每个网关分区维护一条单调递增的 `seq` 序列，当前事件的 `hash` 由 `prev_hash + canonical_json(event)` 做 HMAC-SHA256 计算得出，密钥由 KMS 每周轮换并注入内存。

这样即使攻击者拿到了数据库写入权限，偷偷删除或篡改中间某一行，下一条记录的 `prev_hash` 校验就会立刻断裂，配合每小时把最新锚点哈希同步到外部不可变对象存储，事后抵赖几乎没有操作空间。

### 3.2 关键回溯字段的取舍细节

有同学问过为何不直接存完整 `system_prompt` 和 `raw_result`？压测后发现两个坑：一是检索工具单次返回动辄 30KB，日均 200 万次调用会产生 60GB 冷数据且聚合慢 8 倍；二是返回值易混入工单密码等非结构化隐私。所以审计库只存 `out_sha256`、`bytes` 与安全摘要，原文凭审批去加密证据库调取。

## 四、敏感参数分级脱敏与正则AST双引擎

纯靠正则做脱敏，是工程里最常见的“假安全”。比如你写了匹配 `11 位手机号` 的正则，却经常把订单号、时间戳或者 Snowflake ID 误杀成星号；反过来，一旦某个研发把字段名写成 `usr_pwd_raw` 或嵌套在 JSON 字符串里，静态字段黑名单又会直接漏掉。

为了平衡漏报率与误报率，我们设计了“**字段分级策略 + AST/JSON 结构化遍历 + 高熵值/正则双引擎**”的脱敏方案。

### 4.1 敏感字段分级与脱敏策略矩阵

不同敏感级别的字段，对后续排查的价值完全不同。如果一刀切全替换成 `***`，合规是过了，但运维连“这两次调用查的是不是同一个用户”都看不出来。

| 级别 | 典型字段样例 | 推荐策略 | 是否可逆 | 聚合查询支持 |
| :--- | :--- | :--- | :--- | :--- |
| L1 绝密凭据 | `password`、`api_key`、`authorization`、`private_key` | `[REDACTED]` 直接丢弃或置空 | 否 | 仅保留命中标记与长度 |
| L2 强隐私PII | 身份证号、银行卡号、生物特征、精确地址 | 保留首尾 + HMAC-SHA256 指纹 | 否 | 支持按指纹等值关联 |
| L3 一般隐私 | 手机号、邮箱、姓名、内部员工工号 | 局部掩码（如 `138****4210`） | 否 | 支持掩码检索与指纹关联 |
| L4 业务标识 | `order_id`、`ticket_id`、`sku_code`、`trace_id` | 默认保留或轻度前缀脱敏 | 是（明文） | 完整支持范围与精准检索 |

这里面最实用的是 **L2/L3 的带盐 HMAC 指纹**。我们不存用户明文身份证或手机号，但在同一个事件里附加一个 `phone_fp: "fp_9a12..."`。排查刷单或越权时，审计员可以安全地按 `phone_fp` 串起这个用户在 180 天内的所有工具调用，却无法反推出真实号码。

### 4.2 声明式脱敏规则配置

我们把敏感字段规则抽成独立的 YAML 策略文件，由安全团队和业务团队共同维护，支持网关热加载并记录每次策略变更的版本号 `policy.ver`：

```yaml
version: "p_20261218"
max_depth: 8
max_scan_len: 4096
key_rules:
  - match: [password, secret, token, authorization, cookie]
    level: L1
    action: drop
  - match: [id_card, bank_card, cvv]
    level: L2
    action: hmac_mask
  - match: [phone, mobile, email]
    level: L3
    action: partial_mask
regex_rules:
  - { name: jwt, pattern: "eyJ[\\w-]+\\.[\\w-]+\\.[\\w-]+", action: drop }
  - { name: mobile, pattern: "(?<!\\d)1[3-9]\\d{9}(?!\\d)", action: partial }
```

注意配置里的 `default_max_depth: 8` 和 `max_string_scan_len: 4096`。这是我们在压测时交学费换来的保护阈值：既防止攻击者构造深层嵌套 JSON 触发递归爆栈，也避免正则遇到超长异常文本时发生灾难性回溯（ReDoS）。

### 4.3 递归AST脱敏引擎核心代码

在实际 MCP 流量中，经常出现“参数本身是字符串，里面又套了一层序列化后的 JSON”，比如 SQL 执行工具里的 `payload_json` 或 webhook 回调参数。如果只做浅层 dict 遍历，内层字段就会直接漏出去。

下面的 Python 核心引擎会先做键名匹配，再对字符串尝试轻量 JSON 解析（带深度上限），最后走正则与长度保护兜底：

```python
import json, re
DROP = {"password", "secret", "token", "api_key"}
MASK = {"phone", "mobile", "email", "id_card"}
RE_M = re.compile(r"(1[3-9]\d)\d{4}(\d{4})")
RE_J = re.compile(r"eyJ[\w-]+\.[\w-]+\.[\w-]+")

def redact(x, d=0):
    if d > 8: return "[DEPTH]"
    if type(x) is dict:
        return {k: ("[DEL]" if k.lower() in DROP else
                    f"{v[:3]}***{v[-2:]}" if k.lower() in MASK and type(v) is str
                    else redact(v, d+1)) for k, v in x.items()}
    if type(x) is list: return [redact(i, d+1) for i in x[:100]]
    if type(x) is str:
        if x[:1] in "{[":
            try: return redact(json.loads(x[:4096]), d+1)
            except ValueError: pass
        return "[JWT]" if RE_J.search(x) else RE_M.sub(r"\1****\2", x[:4096])
    return x
```

这段代码上线前，我们还专门补了一层“高熵字符串检测”：对长度 ≥24、同时包含大小写字母和数字且不在白名单（如 UUID、`trace_id`）里的字符串计算香农熵，超过 4.2 bits/char 就自动打上 `[SUSPECT_SECRET]` 掩码。那次补漏帮我们抓出了两个研发私自起名为 `x_ext_auth_val` 的第三方秘钥。

## 五、网关拦截层与审计落盘的异步管道

脱敏做得再好，如果写日志把主业务卡死，业务团队第二天就会把你的中间件注释掉。审计管道的工程难点在于如何在**不丢关键写操作证据**与**不阻塞高并发主链路**之间找到平衡。

### 5.1 四种落盘架构的工程取舍

我们在设计阶段对比了四种常见方案，结合日均 300 万～1,000 万次 MCP 调用的规模做了取舍：

| 架构方案 | 吞吐上限 | 业务P99增幅 | 进程崩溃丢数据 | 运维复杂度 | 适用阶段 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 请求内同步直写 DB | ~500 QPS | +15~80ms | 极低 | 低 | 仅限低频后台/PoC |
| 本地 JSONL 文件 + Filebeat | ~8,000 QPS | +0.3~1ms | 低（刷盘窗口） | 中 | 中小规模、单机稳态 |
| 内存有界队列 + Kafka 批量 | ~30,000 QPS | +0.4~1.2ms | 中（取决于退出钩子） | 高 | 中大型多租户网关 |
| 写操作本地WAL + 读操作异步队列 | ~20,000 QPS | +0.8~2.5ms | 写操作近零丢失 | 中高 | 强合规/金融政企生产 |

我们最终选用了**分级双轨策略**：`read` 类工具走内存有界队列异步批量上报（队列满时按采样丢弃并触发告警），`write/delete/approve` 类高危工具先追加写入本地轻量 WAL 文件并确认 fsync 周期，再由后台协程推送至收集端。这样既守住了性能红线，又保证高危操作不会因进程 OOM 静默蒸发。

### 5.2 异步哈希链中间件实现

在网关拦截层，我们把脱敏、构造信封、计算哈希链和入队封装成了一个非阻塞中间件，关键代码精简后如下：

```python
import asyncio, hmac, json
from collections import deque

class AuditPipe:
    def __init__(self, k: bytes, cap=10000):
        self.k, self.q, self.lk = k, deque(maxlen=cap), asyncio.Lock()
        self.seq, self.prev, self.drop = 0, "0"*64, 0

    async def emit(self, e: dict, crit=False):
        async with self.lk:
            self.seq += 1
            e["chain"] = {"seq": self.seq, "prev": self.prev}
            raw = json.dumps(e, sort_keys=True).encode()
            e["chain"]["h"] = self.prev = hmac.new(self.k, raw, "sha256").hexdigest()
        if len(self.q) == self.q.maxlen:
            if crit: open("/var/log/wal.jsonl","a").write(json.dumps(e)+"\n")
            else: self.drop += 1
        else: self.q.append(e)
```

这里有两个容易忽略的小细节。第一，**哈希计算必须在锁内按序串行完成**，否则异步并发写入会导致 `prev_hash` 乱序，校验脚本会误报“链条被篡改”。第二，JSON 序列化必须固定 `sort_keys=True` 且保留一致的 `ensure_ascii` 设置，否则跨语言复验哈希时会因为键顺序或 Unicode 转义不同而全线失败。

### 5.3 OTel采集层二次兜底

即使网关已经做完脱敏，我们依然在独立节点部署了 OpenTelemetry Collector 作为审计汇聚层，挂上 `batch` 与 `transform` 处理器，负责兜底拦截漏网特征（如私钥头 `BEGIN PRIVATE KEY`）并同时双写到热库和对象存储：

```yaml
receivers:
  otlp: { protocols: { grpc: { endpoint: 0.0.0.0:4317 } } }
processors:
  batch: { send_batch_size: 2048, timeout: 2s }
  transform/guard:
    log_statements:
      - context: log
        statements:
          - replace_pattern(body, "BEGIN [A-Z ]+KEY", "[PEM]")
          - replace_pattern(body, "sk-[\\w]{20,}", "[KEY]")
exporters:
  clickhouse: { endpoint: tcp://ch-audit:9000, database: mcp_audit }
  awss3/worm: { s3uploader: { s3_bucket: mcp-audit-worm } }
service:
  pipelines:
    logs/audit: { receivers: [otlp], processors: [transform/guard, batch], exporters: [clickhouse, awss3/worm] }
```

这一层看起来像“多余的重复”，但上线第三周它真立了功：某个新接入的 Go 语言 MCP Server 绕过了 Python 网关的灰度路由，直接把一个 `sk-` 开头的模型 Key 打进了审计流，正是在 Collector 的 `audit_guard` 规则里被拦了下来并触发了 P1 告警。

## 六、跨Agent调用回溯与重放查询实践

审计数据落盘不是终点，真正的考验在于**事故发生后 5 分钟内能不能还原现场**。我们把回溯存储放在 ClickHouse（热数据 30 天）和 S3 对象锁存储（冷数据 180 天以上），靠合理的分区和索引把排查延迟压到了亚秒级。

### 6.1 分区表与TTL保留策略

ClickHouse 的 `ORDER BY` 排序键直接决定回溯查询快慢。由于 90% 的排查入口都是“按租户 + 时间范围”或“按 `trace_id` / `session_id` 捞整条链”，我们建表时用了如下结构：

```sql
CREATE TABLE mcp_audit.tool_events (
  ts_utc DateTime64(3,'UTC'), tenant LowCardinality(String),
  trace_id String, span_id String, parent_span_id String,
  user_hash String, mcp_server LowCardinality(String),
  tool_name LowCardinality(String), op Enum8('r'=1,'w'=2,'d'=3),
  decision Enum8('allow'=1,'deny'=2), latency_ms UInt32,
  args_masked String, out_sha256 String,
  chain_seq UInt64, prev_hash String, event_hash String
) ENGINE=MergeTree() PARTITION BY toYYYYMMDD(ts_utc)
ORDER BY (tenant, ts_utc, trace_id, chain_seq)
TTL toDateTime(ts_utc) + INTERVAL 30 DAY;
```

为了加速单个 `trace_id` 跨天搜索，我们另外给 `trace_id` 和 `user_hash` 建了 `bloom_filter(0.01)` 跳数索引。实测在单月 6,500 万行数据规模下，按 `trace_id` 捞取整条调用链的 P95 耗时约为 110ms。

### 6.2 跨Agent因果链查询

当风控告警报出某次疑似越权退款时，值班同学直接跑下面这条 SQL，就能把主 Agent 和子 Agent 之间的父子调用顺序、策略决策及参数掩码一次拉齐：

```sql
SELECT
    ts_utc,
    agent_name,
    mcp_server,
    tool_name,
    op_type,
    decision,
    latency_ms,
    span_id,
    parent_span_id,
    args_masked
FROM mcp_audit.tool_events
WHERE tenant = 't_core'
  AND trace_id = '4bf92f3577b34da6a3ce929d0e0e4736'
ORDER BY ts_utc ASC, chain_seq ASC
LIMIT 200;
```

下面就是我们把查询结果渲染到 CLI 工具后的真实回溯树输出，一眼就能看出问题卡在哪个环节：

```text
TRACE 4bf92f3577b34da6 (tenant=t_core, user=hmac:8a4f91)
├─ [09:14:21.102] crm-copilot -> crm.get_customer (read, allow, 48ms)
│    args: {"phone": "138****4210|fp:3c9a10b2"}
├─ [09:14:21.688] crm-copilot -> order.list_orders (read, allow, 63ms)
├─ [09:14:22.014] refund-sub -> policy.check_limit (read, allow, 29ms)
│    parent=00f067aa  args: {"order_id": "ORD-****89", "amount": 198}
└─ [09:14:22.418] refund-sub -> billing.refund_order (write, allow, 142ms)
     parent=00f067aa  out_sha256=e3b0c442
```

相比过去到处翻日志、对时间戳、猜谁调了谁，这种基于 `trace_id + parent_span_id + chain_seq` 的视图，把单次安全事件平均排查耗时（MTTR）从 47 分钟直接压到了 4 分钟以内。

## 七、性能损耗评估与合规留存分级策略

上线前我们在 4 核 8G 容器压测 15 分钟（单次参数 2.2KB、嵌套 4 层），结果如下：

### 7.1 网关损耗压测对照数据

| 压测配置 | 稳态 QPS | P50 延迟 | P99 延迟 | CPU 占用 | 队列丢弃率 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 基线（仅透传，无审计） | 2,400 | 3.1ms | 7.4ms | 41% | - |
| 仅简单键名脱敏 + 同步写文件 | 1,650 | 5.8ms | 28.6ms | 69% | 0% |
| 双引擎脱敏 + 异步哈希链 + OTel | 2,280 | 3.9ms | 10.8ms | 58% | 0% |
| 突发 2× 峰值（双引擎异步，读采样） | 4,100 | 4.6ms | 14.2ms | 82% | 0.04%（仅读事件） |

结果很明确：拖垮延迟的是**同步磁盘 I/O 与锁竞争**，而非内存脱敏。改成异步管道后，P99 增幅仅 3.4ms，稳稳守住 5ms 红线。

### 7.2 每日哈希链核验与巡检脚本

再好的防篡改设计，如果不定期做校验，也只是“心理安慰”。我们在 CronJob 里挂了每天凌晨跑一次的核验脚本，抽样检查热库与冷库的对象哈希连续性，并检查是否有异常高频的 L1 凭据拦截：

```bash
#!/usr/bin/env bash
set -euo pipefail
D=$(date -u -d "yesterday" +%Y%m%d)
CH="clickhouse-client --host ch-audit -d mcp_audit -q"
$CH "SELECT count(), countIf(prev_hash!=lagInFrame(event_hash)
     OVER(ORDER BY chain_seq)) FROM tool_events WHERE toYYYYMMDD(ts_utc)=$D;"
$CH "SELECT tool_name, count() FROM tool_events
     WHERE toYYYYMMDD(ts_utc)=$D AND args_masked LIKE '%[KEY]%' GROUP BY 1;"
aws s3 ls "s3://mcp-audit-worm/dt=$D/" | wc -l
```

这套巡检上线次月就抓出一次隐蔽问题：某个 MCP Client 升级后改了 `traceparent` 大小写，导致 6% 子 Agent 断链，我们靠告警在业务无感前完成修复。

### 7.3 留存分级与成本估算

按日均 400 万次调用算，热库 ClickHouse（压缩比 1:6）存 30 天仅需 35GB NVMe；冷归档 Parquet 放 S3 Object Lock 存 180 天不到 190GB，存储费用比原 ELK 明文日志直降 78%。

## 八、六个高频坑与上线前检查清单

把 MCP 审计推到全量上线踩了不少坑，下面整理出最易中招的六个高频坑：

| 序号 | 高频坑位 | 线上现象 | 根本原因 | 修复与规避方案 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 嵌套 JSON 字符串漏脱敏 | 外层已掩码，内层 `payload` 仍存明文手机号 | 脱敏函数只遍历 dict，未解析字符串态 JSON | 递归中检测 `{`/`[` 开头字符串，带深度上限二次解析 |
| 2 | 正则回溯导致网关 CPU 飙升 | 某次大文本调用后网关延迟飙至 2s+ | 贪婪正则匹配超长非结构化文本触发 ReDoS | 限制 `max_string_scan_len=4096`，改用非贪婪线性正则 |
| 3 | 并发写入导致哈希链假断裂 | 每日校验脚本频繁报 `broken > 0` | 多协程先算 hash 后抢锁入队，顺序错位 | 将 `seq++`、取 `prev_hash` 与算 HMAC 包在同一临界区 |
| 4 | 写操作在进程重启时丢日志 | 滚动发版期间缺失 10～30 条高危修改记录 | 优雅停机未 flush 有界队列，直接 Kill | `SIGTERM` 强制 drain 队列，写操作先落本地 WAL |
| 5 | 误把脱敏后字段覆盖业务参数 | 工具执行报错“手机号格式不合法” | 直接原地修改了原 `request.params` 引用 | 仅对深拷贝或构造审计信封时的副本执行 `redact` |
| 6 | 跨语言 HMAC 校验不一致 | Go 校验端判定 Python 生成的链全部无效 | JSON 键顺序、浮点精度或中文转义差异 | 统一 canonical JSON（按键排序、`ensure_ascii=False`） |

上线前建议按这份**检查清单**逐项打勾验收：

- [ ] **零明文校验**：用手机号、身份证、JWT、API Key 及嵌套 JSON 测试集压测，热冷库明文命中为 0。
- [ ] **副本隔离**：确认脱敏不篡改下游原参数对象，异常时 fail-closed 或告警。
- [ ] **四元组穿透**：验证请求 → 主/子 Agent → MCP Tool 全程透传 `trace_id`/`session_id`/`turn_id`/`parent_span_id`。
- [ ] **防爆保护**：注入 1MB 超长串和 30 层嵌套 JSON，确认延迟平稳无 OOM。
- [ ] **重启防丢**：压测写工具时发送 `SIGTERM`，核对变更笔数与审计记录一致。
- [ ] **哈希复验**：独立脚本从 S3 WORM 导出昨日归档，验证 `prev_hash` 连续无跳号。
- [ ] **兜底拦截**：模拟绕过网关的测试事件直发 Collector，确认成功掩码并告警。
- [ ] **权限隔离**：普通研发无权读冷归档与 HMAC 密钥，调取证据需审批留痕。

把敏感脱敏下沉到结构化层、把因果链贯穿到子 Agent、再配上异步缓冲与哈希链，合规就不再是发版前的补丁活，而是可靠的工程底座。
