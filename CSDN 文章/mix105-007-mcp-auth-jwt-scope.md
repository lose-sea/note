# MCP 工具级权限隔离实战：JWT Scope 透传与最小权限校验

> 上线第一周，我们的客服 Agent 在一次正常会话里，顺手调了运维 MCP Server 上的删库工具，只因为所有工具共用了同一把高权限 API Key。
> 大模型本身没有权限边界，提示词里的「禁止调用」在注入攻击面前形同虚设。
> 这篇文章记录我把整套 MCP 链路改成 JWT Scope 透传与最小权限校验的完整落地过程，覆盖架构、令牌规范、网关拦截、行级隔离和六个生产踩坑。

## 一、失控的工具调用与越权事故复盘

过去半年，越来越多团队把内部数据库、工单系统和部署脚本封装成 MCP（Model Context Protocol）Server 暴露给 Agent。接入效率确实高，但安全债往往藏在「先跑通再说」的那一行静态密钥里。

### 1.1 共享凭证酿成的事故

我接手过一个内部研发助手项目，早期只有一个 MCP 聚合服务，配置文件里躺着一枚权限拉满的超级 Token。无论是查文档的新人，还是有发布权限的 SRE，请求到达后端时都顶着同一个身份。

某次测试环境演练时，用户粘贴了一段带隐藏指令的报错日志，要求助手「总结异常原因」。模型解析后误判了上下文，直接调用了同进程暴露的 `execute_sql` 工具，试图清空一张缓存表。

所幸那是预发库，没有造成线上资损。但复盘时我们发现三个致命问题：无法区分真实操作人、无法限制单个会话可用的工具集合、审计日志里所有动作都记在同一个机器人账号名下。

### 1.2 为何不能只靠提示词

事故后第一反应往往是加固 System Prompt，比如写上「仅允许查询，严禁写入或删除」。我实测过，这种软约束在正常场景能挡住九成误操作，但在间接触发提示词注入时几乎没有抵抗力。

更现实的问题是，即便模型完全听话，服务端也缺少可审计的确定性边界。安全合规评审不会接受「我们相信大模型不会乱点按钮」作为控制措施。

因此，我的结论非常明确：权限必须下沉到协议与服务端，以确定性的 JWT 声明和策略引擎做硬拦截，模型只负责在「已被允许看见的工具」里做选择。

## 二、零信任下的分层鉴权架构设计

把权限真正关进笼子，核心原则是让 Agent Host 不再持有长期高权限凭证，而是把用户身份收敛成短生命周期、受众受限的访问令牌，沿调用链逐跳校验。

### 2.1 三段式身份透传链路

我最终落地的是三段式链路：前端/客户端向认证中心获取用户态令牌；Agent Host 通过令牌交换拿到仅针对目标 MCP Server 的子令牌；MCP Gateway 与 Tool Server 分别完成网关粗检与工具精检。

下面这张时序图展示了从用户发起对话，到真正访问底层数据库的完整鉴权与透传路径。

```mermaid
sequenceDiagram
    participant U as 用户终端
    participant A as Agent Host
    participant I as 认证中心/STS
    participant G as MCP Gateway
    participant S as MCP Tool Server
    participant D as 业务数据库(RLS)

    U->>A: 发起请求(附带用户JWT)
    A->>I: Token Exchange(目标aud+所需scope)
    I-->>A: 签发短时子JWT(ttl=5m)
    A->>G: tools/list + Bearer 子JWT
    G-->>A: 按scope过滤后的工具列表
    A->>G: tools/call(tool,args) + 子JWT
    G->>S: 校验通过后透传JWT与TraceID
    S->>S: 校验tool所需scope与参数白名单
    S->>D: 注入tenant_id执行查询
    D-->>S: 仅返回当前租户数据行
    S-->>A: 返回脱敏结果并写审计日志
```

这条链路的好处在于职责非常清晰。Agent Host 只管编排对话，永远拿不到数据库密码；MCP Server 不必自己维护用户表，只信任认证中心公钥签发的短期凭证。

### 2.2 令牌交换与受众隔离

很多团队刚做透传时，会图省事把前端登录的原始 JWT 原封不动塞进 MCP 请求头。这其实留了一个隐患：叫做「受众漂移」和「令牌放大」。

如果前端 JWT 的 `scope` 包含了订单读写、邮件发送和文档管理，一旦某个第三方 MCP Server 被攻破，攻击者就能拿着这枚透传令牌去横向调用你的其他内部微服务。

我的做法是在 Agent Host 与 MCP Gateway 之间强制走 OAuth 2.0 Token Exchange（RFC 8693）。每次只申请目标 `aud`（受众）对应的窄令牌，把有效期压到 300 秒以内，同时把 `scope` 裁剪到当前任务真正需要的最小集合。

### 2.3 工具元数据与策略分离

工具多了以后，把鉴权逻辑硬编码进每个函数体很快会失控。我在项目里约定：工具声明文件只描述「它是什么、需要什么权限」，策略文件集中维护「哪个角色或客户端允许拿到这些权限」。

下表对比了我们在选型阶段评估过的三种 MCP 鉴权方案，数据来自内部压测环境（单节点 200 QPS 混合工具调用）。

| 对比维度 | 静态共享 API Key | Opaque Token 集中内省 | JWT Scope 透传 + STS |
| :--- | :--- | :--- | :--- |
| 身份可追溯性 | 无（全员同身份） | 强（可查真实用户） | 强（含 sub 与 act 链） |
| 权限粒度 | 全局粗粒度 | 可按工具控制 | 工具 + 参数 + 数据行 |
| 单次鉴权延迟 | < 0.2 ms | 3.5 ~ 8.0 ms | 0.4 ~ 1.2 ms |
| 横向泄露爆炸半径 | 极高（全系统沦陷） | 中（依赖撤销速度） | 低（受 aud 与短 ttl 限制） |
| 认证中心压力 | 无 | 高（每次调用必回源） | 低（仅换票与 JWKS 刷新） |
| 运维与改造成本 | 极低 | 中（需维护内省集群） | 中高（需改造 STS 与网关） |

对于并发不高、且有强即时吊销诉求的内部高危工具，我会在 JWT 校验之外叠加一层 Redis 黑名单查询，兼顾低延迟与秒级封禁能力。

## 三、细粒度权限模型与令牌结构规范

有了链路架构，第二步是把权限词表定清楚。词表设计得太粗，隔离形同虚设；设计得太碎，运维人员天天都在工单里审批权限。

### 3.1 四段式命名空间设计

经过两轮迭代，我定下了 `mcp:<domain>:<resource>:<action>` 的四段式命名规范。前缀 `mcp` 用于和其他业务 API 的 scope 区分，避免和现有微服务权限表发生命名冲突。

例如，读取工单摘要是 `mcp:ticket:summary:read`，创建工单是 `mcp:ticket:order:write`，而导出全量明细则是 `mcp:ticket:export:admin`。看到字符串，研发和安全同学都能立刻判断影响面。

### 3.2 读写分离与高危标记

大模型最容易出错的地方在于「误把写操作当成查操作」，尤其是接口命名含糊时。因此我在规范里硬性要求：所有会改变外部状态的工具，必须独立使用 `write`、`delete` 或 `admin` 结尾的 scope。

哪怕一个工具只是「给某条工单加一条内部备注」，也不能挂在 `read` 权限下。同时，凡是涉及资金、删库、发全员邮件的工具，统一打上 `risk_level: high` 标签，网关强制要求令牌包含二次确认声明 `acr=mfa`。

下表是一份可直接套用的工具级 Scope 风险分级矩阵。

| 工具名称 | 绑定 Scope | 风险等级 | 默认 TTL | 是否要求 MFA | 额外参数约束 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `kb_search_docs` | `mcp:kb:doc:read` | 低 | 300 s | 否 | `top_k <= 20` |
| `ticket_get_detail` | `mcp:ticket:order:read` | 低 | 300 s | 否 | 校验 `tenant_id` |
| `ticket_add_comment` | `mcp:ticket:comment:write` | 中 | 180 s | 否 | 禁止外部 URL |
| `order_apply_refund` | `mcp:order:refund:write` | 高 | 60 s | 是 | 单笔金额 <= 500 |
| `sql_query_readonly` | `mcp:db:analytics:read` | 中 | 120 s | 否 | 仅限 SELECT 与 LIMIT |
| `deploy_rollback_svc` | `mcp:ops:release:admin` | 极高 | 60 s | 是 | 需人工审批票据 |

### 3.3 令牌声明与过期窗口

为了同时满足权限校验与事后溯源，我建议把子令牌的 Payload 控制在精简但自洽的字段集里。下面是一份脱敏后的生产令牌载荷示例，注意 `act` 字段完整记录了「哪个 Agent 代理了哪位用户」。

```json
{
  "iss": "https://auth.internal.example",
  "aud": "mcp://ticket-server.prod",
  "sub": "user:u_88421",
  "azp": "agent-host-cs-prod",
  "act": { "sub": "svc:cs-agent-v2" },
  "tenant_id": "t_acme_01",
  "scope": "mcp:ticket:order:read mcp:kb:doc:read",
  "acr": "pwd",
  "jti": "9f2a4c7e-6d1b-4c8e-a3b2-1190df82a10c",
  "iat": 1766649600,
  "exp": 1766649900
}
```

这里有三个容易被忽略的细节：`aud` 必须精确指向当前 MCP Server 的 URI；`scope` 必须用空格分隔的标准字符串（遵循 RFC 6749）；`exp - iat` 建议控制在 60～300 秒，避免令牌在对话上下文里长期存活。

此外，我禁止在 JWT 里塞入角色数组以外的大体积业务对象，例如部门树或菜单清单。这样可以把 HTTP Header 稳定压在 1.5 KB 以内，防止反代或云网关直接返回 431 错误。

## 四、网关层校验与动态工具列表裁剪

很多人把 JWT 校验只做在 `tools/call` 阶段，却忽略了 `tools/list`。其实这会导致两个问题：一是把无权使用的工具说明书暴露给潜在攻击者，二是白白浪费模型上下文 Token，还诱导模型反复调用然后报错。

### 4.1 签名验真与防重放

在 MCP Streamable HTTP 网关入口，我使用独立中间件统一完成四步验真：确认签名算法白名单（仅允许 `RS256` 或 `ES256`，彻底拒绝 `none` 与对称算法混淆）、校验 `iss` 与 `aud`、检查 `exp/nbf` 时钟容差（≤30 秒）、核对 `jti` 是否命中吊销黑名单。

下面是我精简后的 Python 验真中间件核心逻辑，基于 `PyJWT` 与 `contextvars` 实现请求级身份隔离。

```python
import jwt
from contextvars import ContextVar

auth_ctx: ContextVar[dict] = ContextVar("auth_ctx", default={})

def verify_mcp_jwt(token: str, jwks_client, expected_aud: str) -> dict:
    key = jwks_client.get_signing_key_from_jwt(token).key
    claims = jwt.decode(
        token,
        key=key,
        algorithms=["RS256", "ES256"],
        audience=expected_aud,
        issuer="https://auth.internal.example",
        options={"require": ["exp", "iat", "sub", "aud", "iss", "jti"]},
        leeway=30,
    )
    scopes = set(claims.get("scope", "").split())
    claims["scope_set"] = scopes
    return claims
```

之所以用 `ContextVar` 而不是全局变量，是因为异步框架下同一事件循环会并发处理多个租户的请求。使用 `ContextVar` 可以保证在协程切换时身份上下文绝不串台。

### 4.2 列表返回前先做过滤

当 Agent 请求 `tools/list` 时，网关会拿 `claims["scope_set"]` 去匹配每个工具的声明策略。用户没有对应 scope 的工具，直接从响应数组里剔除，模型根本不会知道这个工具存在。

这样做有个意外收获：我们的客服 Agent 在启用动态裁剪后，平均每轮对话少注入了 18 个无关工具的 JSON Schema，输入 Token 成本直接下降了约 24%，工具选错率也跟着降了一半。

### 4.3 多租户上下文强制注入

多租户系统里最危险的参数就是 `tenant_id`。我的铁律是：永远不要让大模型在工具入参里自己填写 `tenant_id`，哪怕在提示词里写明「请填当前用户租户」也不行。

正确的做法是从经过验真的 JWT Claims 里直接读取 `tenant_id` 和 `sub`，在网关或服务端内部强行覆写执行上下文。如果模型传参里硬塞了另一个租户编号，直接拒绝并返回审计告警，而不是静默忽略。

下面是我们在策略仓库维护的一份声明式 YAML 配置，方便安全团队提交 PR 评审权限变更。

```yaml
version: "1.0"
default_action: deny
tools:
  ticket_get_detail:
    required_scopes:
      - mcp:ticket:order:read
    require_tenant_match: true
    risk_level: low
    rate_limit_per_min: 60
  order_apply_refund:
    required_scopes:
      - mcp:order:refund:write
    require_mfa: true
    max_arg_amount: 500
    risk_level: high
    rate_limit_per_min: 5
```

把策略抽离成 YAML 还有个好处：CI 流水线可以自动校验每个新注册的 MCP 工具是否都有对应条目。没有策略的工具默认 `deny`，彻底杜绝「新上线工具忘配权限直接裸奔」。

## 五、服务端执行拦截与数据行级隔离

网关挡住了第一道门，但按纵深防御原则，Tool Server 必须假设网关可能被内网旁路或配置漂移。所以服务端自己还要再锁两道闸：函数级装饰器和数据库行级策略（RLS）。

### 5.1 装饰器绑定最小权限

我在所有 MCP Tool Server 里强制复用同一套 `@require_scope` 装饰器。它不仅在调用前做二次校验，还会在服务启动时把元数据注册给 `tools/list` 过滤器，做到「定义即策略、单点真相」。

```python
from functools import wraps

TOOL_SCOPES: dict[str, set[str]] = {}

def require_scope(*needed: str, require_mfa: bool = False):
    need_set = set(needed)
    def deco(fn):
        TOOL_SCOPES[fn.__name__] = need_set
        @wraps(fn)
        async def wrapper(*args, **kwargs):
            ctx = auth_ctx.get()
            if not ctx or not need_set.issubset(ctx.get("scope_set", set())):
                raise PermissionError(f"missing scope: {sorted(need_set)}")
            if require_mfa and ctx.get("acr") != "mfa":
                raise PermissionError("mfa step-up required")
            return await fn(*args, **kwargs)
        return wrapper
    return deco
```

这里故意没有使用「满足任一 scope 即可」的 `any` 逻辑，而是用 `issubset` 强制要求全部满足。这样当一个复合操作同时涉及「读订单」和「写备注」时，缺任何一项都会立即 fail-closed 拦截。

### 5.2 参数级白名单二次校验

仅有 scope 还不够。拿到 `mcp:db:analytics:read` 的会话，如果工具接收裸 SQL 字符串，依然可能通过分号拼接或 `UNION SELECT` 越权读表。

我踩过这个坑后，把所有高敏感工具从「自由字符串参数」改成了强类型结构体：日期区间不超过 31 天、返回行数上限写死 200 行、文件路径先做 `resolve()` 确认严格落在允许的根目录前缀内。

对于实在无法结构化的分析查询，则在执行层使用只读数据库账号，并配合 AST 解析器确认只含单一 `SELECT` 语句且仅访问白名单视图。

### 5.3 数据库层开启行级策略

最后一道兜底落在 PostgreSQL。即使业务代码哪天漏写了一个 `WHERE tenant_id = ?`，数据库引擎也会按当前事务注入的会话变量自动过滤数据行。

下面这段 SQL 同时创建了行级安全策略和不可篡改的工具审计表。注意使用 `FORCE ROW LEVEL SECURITY`，防止表拥有者身份绕过限制。

```sql
ALTER TABLE tickets ENABLE ROW LEVEL SECURITY;
ALTER TABLE tickets FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON tickets
  USING (tenant_id = current_setting('app.tenant_id', true));

CREATE TABLE audit_tool_calls (
  id BIGSERIAL PRIMARY KEY,
  ts TIMESTAMPTZ NOT NULL DEFAULT now(),
  trace_id TEXT NOT NULL,
  sub TEXT NOT NULL,
  tenant_id TEXT NOT NULL,
  tool_name TEXT NOT NULL,
  decision TEXT NOT NULL,
  reason TEXT
);
```

每次工具调用开启数据库事务后，先执行 `SELECT set_config('app.tenant_id', $1, true)`，第三个参数 `true` 表示仅在当前事务内生效。连接归还连接池后变量自动清零，不会污染下一个用户的查询。

## 六、密钥轮转、容器加固与网关限流

权限模型再严谨，如果运行底座和网关反代存在低级漏洞，一样会被绕过。上线前我重点收紧了三件事：JWKS 密钥轮转、容器最小权限和工具维度限流。

### 6.1 无感密钥轮转与缓存

认证中心一般每 30～90 天轮转一次非对称签名密钥。如果 MCP Server 启动时把公钥写死在配置文件里，密钥一换，全站工具调用会瞬间集体报 401。

我的标准做法是通过 `jwks_uri` 动态拉取公钥并按 `kid` 缓存 10 分钟。当遇到未知 `kid` 时，先限流（例如每分钟最多触发 1 次）主动刷新 JWKS，既支持平滑双钥过渡，又防止攻击者伪造随机 `kid` 把认证中心打挂。

### 6.2 容器隔离与只读运行

跑 MCP Tool Server 的容器本身也要贯彻最小权限。特别是包含代码执行、文档解析或命令行包装的服务，一旦出现解析漏洞，黑客拿到容器 root 就能直接读取内存或环境变量里的密钥。

下面是我生产环境使用的加固版 Dockerfile 模板：非 root UID 运行、禁止安装编译期多余工具、默认关闭 Python 字节码写入，便于配合 K8s 的 `readOnlyRootFilesystem: true`。

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
RUN groupadd -r mcp && useradd -r -g mcp -u 10001 mcp
WORKDIR /app
COPY --chown=mcp:mcp requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY --chown=mcp:mcp src/ ./src/
USER 10001:10001
EXPOSE 8080
CMD ["uvicorn", "src.server:app", "--host", "0.0.0.0", "--port", "8080"]
```

配合 K8s 安全上下文时，顺手把 `allowPrivilegeEscalation: false`、`capabilities.drop: ["ALL"]` 和 `automountServiceAccountToken: false` 一并打开，能直接砍掉大部分容器逃逸路径。

### 6.3 面向工具的速率限制

即使权限完全合法，大模型在陷入重试死循环时也可能一秒内连调几十次外部 API。除了按 IP 限流，我强烈建议在网关按 `sub`（用户）或 `jti` 维度单独限流，并禁止访问日志打印完整 `Authorization` 头。

```nginx
limit_req_zone $http_x_mcp_sub zone=mcp_user:10m rate=10r/s;
log_format mcp_safe '$remote_addr "$request" $status '
                    'sub=$http_x_mcp_sub tool=$http_x_mcp_tool '
                    'rt=$request_time';
server {
    listen 443 ssl;
    access_log /var/log/nginx/mcp.log mcp_safe;
    location /mcp/ {
        limit_req zone=mcp_user burst=20 nodelay;
        proxy_set_header Authorization $http_authorization;
        proxy_pass http://mcp_gateway:8080;
    }
}
```

这里要特别提醒：反代日志默认不记录 `Authorization` 头，但很多同学排查问题时会手动加上 `$http_authorization`，上线后忘记删掉。这相当于把所有活跃用户的短期令牌明文落盘给了日志平台。

## 七、全链路审计与自动化越权演练

权限系统上线不是终点，真正能让人睡踏实的是「能看见谁在调什么」以及「每次发版都自动试着越权一次」。

### 7.1 必须落盘的审计字段

我要求所有 MCP 工具无论放行还是拒绝，都必须写入结构化审计日志，核心身份字段包括：`trace_id`、`sub`、`azp`、`act`、`tenant_id` 与 `jti`。

同时记录调用详情与裁决结果：`tool_name`、`required_scope`、`decision`（allow/deny）、`deny_reason`、`latency_ms` 以及入参的 SHA-256 摘要（敏感明文必须脱敏）。

记录 `decision=deny` 尤其重要。平时它能帮我们快速定位哪些业务角色少申请了权限；真遇到探测攻击时，短时间内同一 `sub` 连续触发多个工具的 `deny`，就是最直观的告警信号。

### 7.2 回归测试与越权探针

每次合并代码，CI 都会起一套临时 MCP Server，用四类测试令牌跑一遍冒烟脚本：缺 scope、错 `aud`、过期令牌、跨租户参数。只有四类异常请求全部按预期被拒，正常令牌放行，流水线才会变绿。

```bash
#!/usr/bin/env bash
set -euo pipefail
URL="https://mcp-staging.internal/mcp/tools/call"

check() {
  local name="$1" tok="$2" expect="$3"
  code=$(curl -sS -o /dev/null -w "%{http_code}" -X POST "$URL" \
    -H "Authorization: Bearer $tok" -H "Content-Type: application/json" \
    -d '{"name":"order_apply_refund","arguments":{"order_id":"o_1","amount":50}}')
  echo "$name => HTTP $code (expect $expect)"
  [[ "$code" == "$expect" ]]
}
check "no-scope" "$TOK_READ_ONLY" "403"
check "wrong-aud" "$TOK_WRONG_AUD" "401"
check "expired" "$TOK_EXPIRED" "401"
check "valid-mfa" "$TOK_REFUND_MFA" "200"
```

下表汇总了我们内部红队演练中测出的六类典型越权攻击向量，以及对应的确定性拦截位置。

| 攻击向量 | 模拟手法 | 期望状态码 | 关键防御点 |
| :--- | :--- | :--- | :--- |
| 间接提示词注入 | 在文档里埋指令诱导删库 | 403 / 不可见 | `tools/list` 裁剪 + 最小 scope |
| 令牌受众漂移 | 用 A 服务 JWT 调 B MCP | 401 | 强制校验 `aud` 精确匹配 |
| 算法混淆攻击 | 篡改 Header 为 `none` / `HS256` | 401 | 签名算法白名单仅限 RS/ES256 |
| 跨租户越权读取 | 入参强传其他 `tenant_id` | 403 | JWT 注入上下文 + PG RLS |
| 重放已注销令牌 | 登出后复用旧 Bearer JWT | 401 | 短 TTL(≤300s) + `jti` 黑名单 |
| 路径穿越/SQL 注入 | 参数传入 `../../etc/passwd` | 400 | 强类型白名单 + 路径规范化 |

## 八、六个高频坑与上线前检查清单

整套方案从试点到全量推广用了六个星期，期间几乎把该踩的坑都踩了一遍。下面我把最容易复发的六个高频坑整理成表，方便你避雷。

### 8.1 生产踩过的六个高频坑

| 坑位 | 线上现象 | 根本原因 | 修复做法 |
| :--- | :--- | :--- | :--- |
| 1. 算法未锁死 | 安全扫描直接标高危 | `jwt.decode` 未传 `algorithms` 白名单 | 固定 `["RS256", "ES256"]` 禁用 `none` |
| 2. 透传原始大 JWT | 网关偶发返回 HTTP 431 | 前端令牌塞满权限数组超 8 KB | 走 STS 换票生成瘦身子令牌 |
| 3. 仅拦 `call` 未裁 `list` | 模型反复幻觉重试报错 | 无权工具仍暴露在工具列表中 | `tools/list` 前按 scope 实时过滤 |
| 4. 误信入参 `tenant_id` | 灰测阶段查到邻租户工单 | 把租户标识交给模型自由填写 | 从验真 Claims 注入并开启 RLS |
| 5. 日志打印 Authorization | 审计检查发现明文令牌 | 排障时反代日志忘了移除请求头 | 只记 `sub/jti/tool` 绝不落盘 Token |
| 6. 密钥轮转未刷 JWKS | 凌晨换钥后全站报 401 | 公钥启动时静态写死未动态刷新 | 未知 `kid` 限流主动刷新 JWKS |

### 8.2 发布前十二项检查清单

把下面这张清单放进你的发版评审单里，逐项确认通过后再切生产流量。

| 分类 | 检查项 | 验收标准 | 验证方式 |
| :--- | :--- | :--- | :--- |
| 令牌规范 | 取消共享超级 API Key | 生产零静态高权限密钥 | 扫描配置仓库与环境变量 |
| 令牌规范 | 启用 Token Exchange | 子令牌独立 `aud` 且 TTL≤300s | 解码抓包核对 Claims |
| 令牌规范 | 四段式 Scope 命名 | 全量读写分离无含糊权限 | 评审策略 YAML 词表 |
| 网关校验 | 算法与签名严格验真 | 拒绝 `none`/错签/错 `iss`/`aud` | 跑自动化冒烟脚本 |
| 网关校验 | `tools/list` 动态裁剪 | 只读令牌看不到写入工具 | 对比不同身份 list 响应 |
| 网关校验 | 吊销黑名单与限流 | 高危工具支持秒级封禁 | 写入测试 `jti` 验证 401 |
| 服务端 | `@require_scope` 全覆盖 | 未登记策略工具默认拒绝 | 启动自检单测 |
| 服务端 | 强类型参数与白名单 | 拒绝路径穿越与多语句 SQL | 红队模糊测试 |
| 数据层 | 租户注入与 PG RLS | 漏写 WHERE 也不串租户 | 事务内模拟跨租户查询 |
| 运维底座 | JWKS 平滑轮转 | 双钥并存期间零 401 报错 | 预发演练密钥切换 |
| 运维底座 | 容器非 root 与日志脱敏 | UID≠0，日志无明文 Token | 检查 Pod 配置与日志样本 |
| 审计演练 | 完整落盘 allow/deny | 可按 `trace_id` 串起用户与模型 | 抽查一条全链路审计记录 |

安全隔离从来不是一次性的大重构，而是把「默认拒绝、最小权限、可追溯、可演练」这四条底线固化到代码、策略和流水线里。哪怕你的项目今天只有三个 MCP 工具，也建议先把 `aud`、`scope` 和审计日志搭起来，越早做代价越低。
