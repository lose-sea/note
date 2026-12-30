# MCP Resource 与 URI 模板设计解析：只读上下文暴露与订阅通知

> 在 Model Context Protocol（MCP）架构中，如何向大模型与 Agent 安全暴露只读数据，并避免将查询逻辑全部塞进 Tool 调用，是上下文工程的核心设计问题。
>
> 本文从协议规范出发，解析 MCP Resource 的只读语义边界、RFC 6570 URI 模板路由、多租户命名空间隔离、订阅通知链路及大资源分片机制，并给出服务端架构与上线检查清单。

## 一、MCP 协议中的只读上下文定位

在构建 Agent 系统时，工程实践常将外部数据查询全部封装为函数调用（Tool）。当系统存在大量文档、源码、配置快照与监控视图时，纯 Tool 方案会导致工具清单膨胀，并抬高模型误触写接口的风险。

MCP 通过引入独立的 Resource 原语，将“可寻址的只读上下文”与“带执行副作用的动作”解耦。明确这一抽象边界，是设计高内聚、低耦合 MCP Server 的基础前提。

### 1.1 三大核心原语职责边界

MCP 协议定义了 Resource（资源）、Tool（工具）与 Prompt（提示模板）三类核心原语。三者在控制主体、副作用语义与注入时机上职责分明，工程建模时不应混用。

| 对比维度 | Resource（资源） | Tool（工具） | Prompt（提示模板） |
| --- | --- | --- | --- |
| 主导控制方 | 宿主应用或客户端按策略决定 | 大模型在推理链中自主调用 | 终端用户显式触发或界面选择 |
| 副作用语义 | 严格只读，幂等且不改变外部状态 | 允许产生写操作、计算或外部副作用 | 无外部状态变更，仅组装消息模板 |
| 寻址与调用方式 | 基于规范化 URI 或 URI 模板读取 | 基于工具名与 JSON Schema 入参调用 | 基于模板名与键值对参数渲染 |
| 典型数据形态 | 配置文件、源码、日志、数据库视图 | 建单、发邮件、执行变更、重启服务 | 代码评审模板、故障排查工作流 |
| 上下文注入时机 | 会话前挂载、用户引用或按需预取 | 对话多轮推理期间动态发起调用 | 对话起始阶段或任务切换阶段 |

从架构分层来看，Resource 对应 REST 中的只读 `GET` 视图，而 Tool 更接近带业务副作用的 RPC 命令。将静态与可寻址上下文归入 Resource，有利于客户端缓存、目录展示与变更订阅。

### 1.2 资源原语的只读语义约束

协议层面对 Resource 的首要约束是只读性与幂等性。对同一 URI 连续发起读取，除底层数据源自身演进外，不应因读取动作修改数据库记录、消费消息队列或触发外部告警。

若某项查询伴随高昂计算或外部状态改变，例如触发全量离线报表计算或扣减第三方计费配额，则不应建模为 Resource，而应归入 Tool 并在描述中注明耗时与成本边界。

### 1.3 应用驱动与宿主调度机制

与 Tool 由模型自主触发不同，Resource 属于应用控制型（Application-controlled）原语。宿主应用（如 IDE 插件或 Agent 编排网关）负责决定何时枚举、展示与拉取资源，再将内容注入模型窗口。

这种控制权分离可有效防范提示词注入直接驱动敏感文件遍历。即使模型生成了越界路径意图，宿主应用依然能在发起 `resources/read` 前完成白名单过滤与权限校验。

## 二、静态资源声明与内容读取协议

当暴露的上下文集合规模有限且路径相对固定时（如项目架构说明、系统配置快照），可通过静态资源声明注册。MCP 基于 JSON-RPC 2.0 定义了标准的发现与读取契约。

### 2.1 资源发现与游标分页机制

完成初始化握手后，服务端在 `capabilities.resources` 中声明能力开关，客户端随后调用 `resources/list` 获取静态资源清单。

当资源条目较多时，服务端应启用协议内置的游标分页机制，通过 `nextCursor` 返回不透明游标字符串。游标建议封装排序键与签名令牌，避免数据源并发增删导致页间重复或漏读。

### 2.2 文本与二进制内容编码

确定目标 URI 后，客户端通过 `resources/read` 拉取正文。响应中的 `contents` 为数组结构，单个逻辑 URI 既可返回单份文本，也可返回多个带独立 `uri` 与 `mimeType` 的片段。

协议严格区分文本与二进制负载：UTF-8 编码的代码、Markdown、YAML 与 JSON 写入 `text` 字段；图片、PDF 或归档文件需经 Base64 编码后写入 `blob` 字段，并标注标准 MIME 类型。

```json
{
  "jsonrpc": "2.0",
  "id": 12,
  "result": {
    "contents": [
      {
        "uri": "config://prod/gateway/routing.yaml",
        "mimeType": "application/yaml",
        "text": "timeout_ms: 1500\nretry_limit: 2\n",
        "annotations": {
          "audience": ["assistant"],
          "priority": 0.85
        }
      }
    ]
  }
}
```

对于不支持多模态解析的宿主模型，服务端应避免直接返回大体积 `blob`，而是同步暴露对应的结构化文本摘要视图 URI，防止无意义的 Base64 字符占满上下文窗口。

### 2.3 元数据注解与优先级提示

在多资源并发挂载场景下，MCP 允许在条目与内容块中携带 `annotations` 对象，向宿主传递裁剪与展示提示。

其中 `audience` 可取 `user` 或 `assistant`，用于区分界面展示说明与模型推理约束；`priority` 为 `0.0` 至 `1.0` 的浮点数，供宿主在上下文窗口紧张时按权重保留核心资源、淘汰次要背景信息。

## 三、URI 模板语法与动态路由设计

静态资源清单无法穷举代码仓库文件、数据库任意表结构或动态监控视图。MCP 引入 RFC 6570 URI 模板机制，使服务端能以紧凑契约声明参数化资源空间。

### 3.1 模板注册与参数展开规则

服务端通过 `resources/templates/list` 暴露可用模板列表，每项包含 `uriTemplate`、`name`、`description` 与可选 `mimeType`。合理选用 RFC 6570 运算符可显著提升路径语义清晰度。

| 运算符形式 | 展开语义说明 | 典型 MCP 模板示例 | 适用场景与边界约束 |
| --- | --- | --- | --- |
| `{var}` | 简单字符串展开，转义保留字符 | `db://{env}/schema/{table}` | 单段标识符，如租户、表名、服务名 |
| `{+path}` | 保留 `/` 等路径分隔符不转义 | `repo://{owner}/{name}/{+path}` | 嵌套目录路径，必须校验路径穿越 |
| `{/seg*}` | 以 `/` 为前缀展开列表多段路径 | `docs://manual{/sections*}` | 动态层级目录树或分类标签路径 |
| `{?k1,k2}` | 表单风格查询参数，自动拼接 `?` 与 `&` | `logs://{svc}{?level,limit,cursor}` | 分页游标、时间窗口与过滤维度 |
| `{#frag}` | 生成锚点片段，保留部分合法字符 | `spec://{doc}{#section}` | 文档局部章节或 OpenAPI 内部定义 |

如下 JSON 响应展示了研发上下文服务端声明的两类常见模板，分别覆盖仓库嵌套源码读取与按时间窗口聚合的服务指标查询。

```json
{
  "jsonrpc": "2.0",
  "id": 15,
  "result": {
    "resourceTemplates": [
      {
        "uriTemplate": "repo://{owner}/{repo}/blob/{ref}/{+path}",
        "name": "Git 仓库只读文件",
        "mimeType": "text/plain"
      },
      {
        "uriTemplate": "metrics://{svc}/summary{?from,to,step}",
        "name": "服务指标聚合视图",
        "mimeType": "application/json"
      }
    ]
  }
}
```

### 3.2 多段路径与查询参数映射

服务端收到具体 URI 后需执行逆向路由解析。为避免多条模板产生贪婪匹配冲突，建议遵循“静态精确匹配优先、固定段模板次之、含 `{+path}` 模板兜底”的注册顺序。

所有提取出的模板变量必须经过白名单正则与路径规范化校验，严禁直接拼接到本地文件路径或 SQL 语句中。如下示例演示了带段校验与路径穿越拦截的解析函数。

```python
import re
from urllib.parse import unquote

SEG = re.compile(r"^[a-zA-Z0-9._-]{1,64}$")
PAT = re.compile(
    r"^repo://(?P<o>[^/]+)/(?P<r>[^/]+)/blob/(?P<ref>[^/]+)/(?P<p>.+)$"
)

def parse_repo_uri(uri: str) -> dict:
    m = PAT.match(uri)
    if not m:
        raise ValueError("invalid uri")
    d = {k: unquote(v) for k, v in m.groupdict().items()}
    for k in ("o", "r", "ref"):
        if not SEG.match(d[k]):
            raise ValueError(f"bad {k}")
    p = d["p"].replace("\\", "/")
    if p.startswith("/") or ".." in p.split("/"):
        raise ValueError("traversal blocked")
    d["p"] = p
    return d
```

针对 `{?from,to,step}` 等查询参数，服务端还应对缺省值给出确定性兜底，并对时间跨度设置硬上限（如单次不超过 24 小时），防止大跨度聚合拖垮后端存储。

### 3.3 参数自动补全协议机制

当模板包含环境名、表名或分支名等动态变量时，客户端可通过 `completion/complete` 接口针对特定模板参数请求候选值列表，辅助用户快速构造合法 URI。

补全接口应支持前缀过滤并限制单次返回上限（协议默认 100 条），同时返回 `hasMore` 标识。更重要的是，补全查询必须与读取接口复用同一鉴权边界，防止通过补全候选泄露无权访问的表名或租户标识。

## 四、URI 命名空间规范与多租户隔离

企业级 MCP Server 常需聚合多个后端系统并服务多租户会话。缺乏统一命名空间规范会引发 URI 冲突、缓存串读与权限越界隐患。

### 4.1 自定义协议头与层级结构

面向业务域暴露只读上下文时，推荐使用语义化的自定义 Scheme（如 `db://`、`k8s://`、`git://`、`trace://`），以将逻辑资源标识与底层物理主机或存储拓扑解耦。

URI 路径宜按作用域由大到小组织，即 `<scheme>://<tenant>/<env>/<domain>/<id>`。这种树状层级天然适配前缀访问控制（Prefix ACL）与按域批量失效缓存。

```yaml
namespace_policy:
  scheme: "db"
  pattern: "db://{tenant}/{env}/schema/{table}"
  read_only: true
  max_payload_bytes: 262144
  allowed_envs: ["staging", "prod-ro"]
  tenant_isolation:
    claim_source: "jwt.org_id"
    enforce_uri_prefix: true
  cache:
    ttl_seconds: 60
    tenant_scoped_key: true
```

### 4.2 路径规范化与越权防护

URI 在传输过程中可能出现双重百分号编码（`%252e%252e`）、反斜杠混用或冗余斜杠。若校验逻辑在解码前执行，或解码后未重新规范化，极易被绕过。

稳健的校验管线需依次完成单次解码与二次编码检测、路径分隔符归一化、基于 `realpath` 的根目录边界核验，以及统一脱敏错误返回。对于文件系统类资源，必须拦截指向授权根目录之外的符号链接。

### 4.3 租户边界与只读凭证绑定

多租户部署下，仅靠应用层校验 URI 中的 `{tenant}` 字段并不充分。遵循纵深防御原则，服务端应将会话身份透传至数据访问层，并绑定仅具只读权限的数据库账号。

以 PostgreSQL 为例，除授予 `SELECT` 最小权限外，还可启用行级安全策略（RLS）结合会话变量 `app.current_tenant`，并在连接池层强制 `default_transaction_read_only = on` 与查询超时上限。

```sql
CREATE ROLE mcp_reader NOINHERIT LOGIN;
GRANT USAGE ON SCHEMA analytics TO mcp_reader;
GRANT SELECT ON analytics.order_summary TO mcp_reader;

ALTER TABLE analytics.order_summary ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_rls ON analytics.order_summary
FOR SELECT TO mcp_reader
USING (tenant_id = current_setting('app.current_tenant', true));
```

## 五、资源订阅机制与变更通知链路

配置项、工单状态与运行指标处于持续演进中。若客户端只能依靠高频轮询刷新上下文，既浪费网络带宽，又难以及时感知关键状态变化。

### 5.1 订阅生命周期与状态维护

当服务端在能力声明中开启 `capabilities.resources.subscribe` 后，客户端可对目标 URI 发起 `resources/subscribe` 订阅，并在不再关注时通过 `resources/unsubscribe` 解除绑定。

```mermaid
sequenceDiagram
    participant C as "MCP Client"
    participant S as "MCP Server"
    participant B as "Watch/CDC"
    C->>S: "resources/list & templates"
    S-->>C: "返回资源与模板清单"
    C->>S: "resources/read (uri)"
    S-->>C: "返回当前内容与版本"
    C->>S: "resources/subscribe (uri)"
    S->>B: "注册底层变更监听"
    B-->>S: "触发数据源更新事件"
    S-->>C: "notifications/resources/updated"
    C->>S: "resources/read (uri) 回源拉取"
    C->>S: "resources/unsubscribe (uri)"
```

服务端需维护双向索引：`session_id -> Set<uri>` 用于连接断开时自动清理，防止内存泄漏；`uri -> Set<session_id>` 用于事件到达时精准广播。同时应对单会话最大订阅数设置配额，并对重复订阅保持幂等。

### 5.2 增量通知与列表变更区别

MCP 定义了两种粒度的变更通知。其一是 `notifications/resources/updated`，仅携带发生变化的 `uri` 标识而不附带正文，作为失效信号通知订阅方按需回源读取。

其二是 `notifications/resources/list_changed`（由 `listChanged` 能力开关声明），用于提示可发现资源集合出现新增或删除，触发客户端重新调用 `resources/list` 刷新目录树。

| 同步与读取策略 | 通知负载特征 | 网络与上下文令牌开销 | 典型适用数据特征 |
| --- | --- | --- | --- |
| 静态全量按需拉取 | 无服务端主动推送 | 仅读取时产生，无长连接维护成本 | 历史提交快照、归档文档、只读字典 |
| 单 URI 订阅失效通知 | 仅含变更的 `uri` 标识 | 通知体极小，客户端按需回源拉取 | 活跃配置文件、工单详情、协作草稿 |
| 资源列表变更通知 | 无正文，仅通知目录变动 | 需重新分页拉取元数据列表 | 工作区文件树、动态挂载的数据集目录 |
| 游标分片与摘要预览 | 附带切片游标与哈希校验 | 严格控制单次注入体积，降低冗余 | 大体积运行日志、超长代码或数据表 |

“仅推送失效信号 + 客户端按需回源”的设计避免了底层高频写入时向模型上下文反复注入无效中间版本，把刷新时机控制权保留在宿主侧。

### 5.3 节流合并与弱连接重订阅

文件系统监听或数据库 CDC 在批量写入时可能短时间触发大量事件。在派发 JSON-RPC 通知前，服务端应按 URI 维度引入去抖合并窗口（如 300 毫秒），将窗口内的多次变更合并为单条失效通知。

```python
import asyncio
from collections import defaultdict

class SubscriptionHub:
    def __init__(self, emit_fn, debounce: float = 0.3):
        self._subs = defaultdict(set)
        self._timers = {}
        self._emit = emit_fn
        self._debounce = debounce

    def subscribe(self, sid: str, uri: str) -> None:
        self._subs[uri].add(sid)

    def notify(self, uri: str) -> None:
        if not self._subs.get(uri) or uri in self._timers:
            return
        loop = asyncio.get_running_loop()
        self._timers[uri] = loop.create_task(self._flush(uri))

    async def _flush(self, uri: str) -> None:
        await asyncio.sleep(self._debounce)
        self._timers.pop(uri, None)
        for sid in list(self._subs.get(uri, ())):
            await self._emit(sid, uri)
```

在 Streamable HTTP 或 SSE 长连接传输下，网络切换或代理超时会导致服务端会话状态重建。客户端重连成功后，应自动重放活跃 URI 列表的 `resources/subscribe` 请求，并核对资源版本以补齐断连期间的变更。

## 六、上下文预算管理与大资源分片机制

大模型上下文窗口受最大令牌数、推理延迟与注意力稀释共同制约。若 Resource 无限制返回数兆字节原始日志或整张数据表，会迅速挤占有效推理空间。

### 6.1 令牌开销估算与阈值模型

以下数值仅作为预算推导演示的假设输入，实际部署需结合目标模型分词器与业务配额校准。

假设某编排链路为外部只读上下文分配 32,000 Tokens 预算，单轮同时挂载 4 个资源，则单个资源均摊预算约 8,000 Tokens。按混合中英文与代码文本每 3.2 字节约折合 1 个 Token 的假设比率推算，单资源推荐文本上限约 25 KB。

若面对假设体积为 2 MB 的错误日志，直接全量返回约消耗 65 万 Tokens，既超出常见窗口上限，也会引发服务端序列化内存峰值。因此必须设置单次读取硬字节上限，超限时引导改用分片模板。

### 6.2 游标切片与哈希校验设计

针对日志流、长文档或大表视图，应通过 URI 模板显式暴露分片接口（如 `logs://{svc}/slice{?offset,limit}`）。响应中同步携带总字节数、下一页偏移游标及内容摘要哈希（ETag），用于检测翻页期间底层内容是否被滚动改写。

```python
import hashlib
import json

def read_slice(uri: str, raw: bytes, offset: int, limit: int) -> dict:
    size = max(1024, min(limit, 32768))
    start = max(0, min(offset, len(raw)))
    chunk = raw[start : start + size]
    nxt = start + len(chunk)
    meta = {
        "total": len(raw),
        "offset": start,
        "has_more": nxt < len(raw),
        "next_offset": nxt if nxt < len(raw) else None,
        "etag": hashlib.sha256(raw).hexdigest()[:16],
    }
    return {
        "uri": uri,
        "meta": json.dumps(meta),
        "text": chunk.decode("utf-8", errors="replace"),
    }
```

对于长篇技术规范或 OpenAPI 文档，相比按固定字节切分，更优做法是先提供目录索引资源（如 `spec://{svc}/index`），再通过章节模板按需拉取目标段落，保持语义完整。

### 6.3 缓存协同与失效一致性

高频读取的 Schema、接口契约与配置快照适合在服务端引入短 TTL 缓存。缓存键必须同时包含租户标识、参数排序规范化后的 URI 与模板版本号，防止跨租户串读或因查询参数乱序导致缓存穿透。

同时启用缓存与订阅通知时，事件处理必须严格遵循“先淘汰或刷新缓存，再广播 `notifications/resources/updated`”的顺序，防止客户端收到失效通知后立即回源却再次命中旧缓存。

## 七、服务端实现架构与可观测性设计

将协议契约、模板路由、多租户隔离与订阅机制落地为生产级 MCP Server，需要清晰的分层职责与完备的可观测性基线。

### 7.1 声明式模板注册与分发

代码架构建议划分为“路由契约层”“权限与预算中间件层”和“只读适配器层”。各业务域以声明式配置注册静态 URI、RFC 6570 模板、参数校验规则与最大负载字节数。

中间件统一执行身份解析、租户前缀校验、限流、响应裁剪与标准错误映射：非法参数返回 `-32602`，资源不存在返回 `-32002`，内部异常则记录完整追踪栈并对外返回脱敏错误信息，避免暴露内网拓扑或凭证。

### 7.2 变更事件桥接与监听解耦

不同后端系统的变更源形态各异（文件系统 Watch、配置中心长轮询、数据库 CDC、对象存储事件队列）。服务端应抽象统一的 `ResourceWatcher` 桥接接口，解耦传输协议与具体存储驱动。

监听器建议采用引用计数懒加载模式：仅当某 URI 出现首个订阅者时启动底层监听，最后一个订阅者退订或断连时立即释放句柄。多实例水平扩展时，可通过 Redis Pub/Sub 将变更事件扇出至持有对应长连接的网关节点。

### 7.3 结构化日志与延迟指标

生产环境需围绕 Resource 协议建立结构化日志与监控指标，重点关注四个维度：

- **模板级吞吐与错误率**：按 URI 模板名而非高基数原始 URI 聚合请求量与错误码，避免监控标签基数爆炸。
- **读取延迟与体积分位**：采集 P50/P95/P99 响应耗时及负载字节直方图，识别逼近上下文预算阈值的大资源。
- **订阅与去抖效率**：监控活跃订阅数、原始事件与实际下发通知的合并比以及推送失败计数。
- **安全与拦截审计**：对路径穿越、跨租户访问及超限截断输出包含 `trace_id`、`tenant_id` 与模板名的结构化审计日志。

发布前可通过轻量级 JSON-RPC 探针脚本校验模板声明与只读读取契约是否正常响应。

```bash
#!/usr/bin/env bash
set -euo pipefail

EP="${MCP_ENDPOINT:-http://127.0.0.1:8080/mcp}"

# 校验 URI 模板枚举接口
curl -sS -X POST "$EP" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"resources/templates/list"}' \
  | jq '.result.resourceTemplates | map(.uriTemplate)'

# 校验静态资源只读返回结构与字节长度
curl -sS -X POST "$EP" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"resources/read","params":{"uri":"config://prod/gateway/routing.yaml"}}' \
  | jq '{uri: .result.contents[0].uri, bytes: (.result.contents[0].text | length)}'
```

## 八、核心设计要点总结与上线检查清单

规划 MCP Resource 与 URI 模板的本质，是在大模型推理能力与企业只读数据资产之间建立标准化、可审计且对上下文友好的只读协议层。

### 8.1 架构设计关键结论汇总

从协议规范到生产落地，核心设计取舍可归纳为四项原则：

- **只读与写操作分离**：凡无副作用、可寻址、可缓存的外部数据均建模为 Resource，避免只读查询污染 Tool 清单。
- **模板契约与隔离并重**：采用自定义 Scheme 与 RFC 6570 层级命名空间，叠加参数白名单、路径规范化与底层只读权限约束。
- **失效信号驱动更新**：通过 `resources/subscribe` 与去抖合并仅推送变更 URI，把拉取时机与预算分配权交还宿主应用。
- **大资源显式分片**：设定单次读取字节硬上限，采用“目录索引 + 游标切片 + 摘要哈希”模式暴露大体积数据源。

### 8.2 生产部署与上线检查清单

在包含 Resource 能力的 MCP Server 上线前，建议逐项完成以下核验：

- **权限与隔离基线**：数据源连接池已开启只读事务模式，多租户隔离同时覆盖 URI 前缀鉴权与存储层策略（如 RLS），且拦截越界符号链接与二次编码路径穿越。
- **契约与分页完备**：动态资源均已通过 `resources/templates/list` 注册，长列表支持不透明游标分页，`completion/complete` 与读取接口共用鉴权逻辑。
- **负载与编码合规**：文本统一 UTF-8 编码，二进制明确标注 `mimeType` 并写入 `blob`；单次响应具备硬字节上限及超限分片提示。
- **订阅与缓存一致**：单会话订阅配额、断连自动清理与去抖合并均已生效，变更链路严格遵循“先清缓存、再发更新通知”顺序。
- **可观测与重连恢复**：监控指标按模板维度聚合，错误码已脱敏规范化，客户端断线重连具备自动重订阅与版本校验能力。
