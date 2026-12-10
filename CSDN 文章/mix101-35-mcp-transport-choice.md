# MCP Transport 选型实战：stdio vs SSE vs HTTP

> 去年我们把一个内部 MCP Server 从 stdio 迁到 SSE，上线第三天就开始掉会话；再迁到 Streamable HTTP，又踩了代理和鉴权两轮坑。这篇把三次迁移的进程模型、故障现象和最终选型表摊开讲清楚。

MCP 的 transport 看起来只是「怎么连」的问题，实际决定了进程归属、权限边界、回收方式、扩容路径和鉴权位置。选错了不会立刻报错，而是在流量上来、机器重启、网关换版本的时候集中爆发。

我所在团队维护一套 40 多个工具的运维 MCP Server，日均调用 12 万次，客户端包括 IDE 插件、内部 Agent 编排服务和几个 Python 脚本。下面所有数字都来自这套服务在 2026 年 9 月到 11 月的真实运行记录。

## 一、三种传输的进程模型差异

### 1.1 子进程归属与回收

stdio 模式下，MCP Server 不是一个「服务」，而是客户端的子进程。客户端 `fork` 之后，把 stdin/stdout 两根管道交给你，从此你的生命周期完全由父进程决定。

这带来一个副作用：没有监听端口，没有健康检查端点，也没有独立的日志收集路径。进程死了，客户端只会看到管道 EOF。

SSE 反过来，Server 是一个真正常驻的服务，客户端是「订阅者」。Server 先返回一个 `text/event-stream` 的长连接，再通过第二个 HTTP 端点接收客户端消息。

Streamable HTTP 又把两条通道合成一条：POST 上去，响应体里直接流式返回，需要服务端主动推的时候，才在响应头里给出一个会话标识。

### 1.2 连接生命周期差异

三者的生命周期锚点完全不同，这决定了你在什么位置做重连和超时。

| 维度 | stdio | SSE | Streamable HTTP |
| --- | --- | --- | --- |
| 进程归属 | 客户端子进程 | 独立常驻服务 | 独立常驻服务 |
| 连接数 | 每客户端 1 对管道 | 每会话 1 条长连接 | 每请求 1 条短连接 |
| 生命周期锚点 | 父进程退出 | 长连接断开 | 请求结束或会话超时 |
| 扩容方式 | 无法扩容 | 粘性会话或共享状态 | 无状态水平扩容 |
| 中间层友好度 | 不经过网络 | 差，易被缓冲 | 好，标准 HTTP |

### 1.3 谁在管理 IO 边界

序列化边界也要跟着算。stdio 的帧就是行分隔 JSON，一个消息一行，遇到超大 payload 会直接撞缓冲区上限。

SSE 用 `event:` 加 `data:` 分段，一条消息可以被拆成多行，客户端必须按空行聚合。Streamable HTTP 允许把 JSON-RPC 消息塞进 `application/json` 或 `text/event-stream` 响应，解析逻辑要同时兼容两种。

我见过最典型的 bug：客户端按行读 stdio，结果某个工具返回了 1.6 MB 的日志文本，中间带了换行，直接解析崩掉。换成 Streamable HTTP 后这个问题消失，因为长度由 HTTP 头声明。

```mermaid
flowchart TD
    A[客户端发起调用] --> B{传输类型}
    B -->|stdio| C[fork 子进程 + 管道]
    C --> D[行分隔 JSON 解析]
    B -->|SSE| E[GET 长连接订阅]
    E --> F[POST 单独端点发送]
    F --> G[长连接回推结果]
    B -->|HTTP| H[POST 单端点]
    H --> I{需要主动推送?}
    I -->|否| J[直接返回 JSON]
    I -->|是| K[响应内流式事件]
```

## 二、stdio 的权限继承与生命周期

### 2.1 权限等于启动者

stdio 最容易被忽略的一点：MCP Server 直接继承启动它的用户的完整权限。你的 `~/.ssh`、你的云厂商凭据、你的 kubeconfig，它都能读。

这在本地开发时是优点，省掉了配置凭据的麻烦。但在「让 Agent 自己调工具」的场景里，这就是把整台机器的权限交给了一个可能被提示词带偏的模型。

我们内部的规矩很硬：stdio 形态的 Server 不允许挂载任何写操作工具。只读查询可以，`rm`、`kubectl delete`、`deploy` 一律不给。要写，就必须走带鉴权的远端形态。

```json
{
  "mcpServers": {
    "ops-readonly": {
      "command": "python",
      "args": ["-m", "ops_mcp", "--profile", "readonly"],
      "env": { "OPS_TOKEN_FILE": "/run/secrets/ops_ro" },
      "timeout": 30
    }
  }
}
```

### 2.2 回收失败的真实故障

子进程最容易出的问题不是启动失败，而是「父进程死了，子进程还活着」。我们监控里最多的时候积压了 170 多个孤儿进程。

原因是客户端被强杀（IDE 崩溃、CI 任务被取消），管道另一端消失，但 Server 没监听 stdin 关闭事件，还在等下一个请求。

修法有两个层次。第一层是业务代码里监听 EOF，读到空就直接退出。第二层是给启动包装加 `timeout` 和进程组回收，避免残留。

```bash
#!/usr/bin/env bash
set -euo pipefail

# 启动时把自己放进独立进程组，父进程退出后可被整组回收
setsid python -m ops_mcp --profile readonly &
CHILD=$!

# 父进程 EOF 时兜底清理，最多等 5 秒再强杀
trap 'kill -TERM -"$CHILD" 2>/dev/null || true; sleep 5; kill -KILL -"$CHILD" 2>/dev/null || true' EXIT

wait "$CHILD"
```

### 2.3 适合 stdio 的边界

我的判断标准只有一条：这个 Server 是不是只服务单一用户、单一机器、且不需要横向扩容。三条都满足，stdio 就是最优解，延迟最低，零网络开销，零鉴权配置。

我们压测过同一套工具：stdio 本地调用 p50 是 4.2 ms，远端 Streamable HTTP 同机房 p50 是 18 ms。差了 4 倍，但绝对值都在 20 ms 内，对 Agent 的整体响应时间影响不到 1%。

所以「stdio 慢不慢」不是关键，关键是你能不能接受它不可远程、不可多租户、不可审计。

## 三、SSE 断线与代理穿透难点

### 3.1 长连接被中间层掐断

SSE 在中国区部署几乎必然遇到中间层问题。我们第一版上线时，某云厂商的 SLB 默认空闲超时 60 秒，客户端 idle 超过 60 秒就收到 502，日志里看不到 Server 任何报错。

更隐蔽的是缓冲。部分网关会把 `text/event-stream` 当普通响应缓冲，直到攒够 4 KB 才吐出，表现为「工具调用成功但结果延迟 8 秒才到」。

这两种问题在 nginx 侧都有明确解法，关键是 `proxy_buffering off` 和足够的心跳频率。

```nginx
location /mcp/sse {
    proxy_pass http://mcp_upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;

    # 关闭缓冲，否则事件会被攒包下发
    proxy_buffering off;
    proxy_cache off;
    chunked_transfer_encoding on;

    # 大于网关空闲超时，建议 15~25 秒
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

### 3.2 断线重连的语义缺失

SSE 规范里有 `Last-Event-ID` 重连机制，但 MCP 的 SSE 实现里，重连之后会话状态往往已经丢了。客户端拿到新连接，却不知道上一个请求的结果去了哪里。

我们的实测数据：在跨公网链路上，SSE 会话平均存活 41 分钟，24 小时内有 23.6% 的会话经历过至少一次重连，其中 7.1% 的重连导致工具调用结果丢失。

这不是实现 bug，是协议层面的取舍。SSE 的设计假设是「事件流可以重放」，而 MCP 的工具调用是「一次性请求-响应」，语义根本不匹配。

### 3.3 事件 ID 与重放成本

要真正解决重放，服务端得为每个事件持久化一个 ID 和载荷，客户端重连时按 ID 补发。听起来简单，实际成本不低：12 万次日调用，按 10 分钟窗口留存，峰值要存 8000 多条事件，还要保证多副本之间一致。

我们做过一版 Redis 事件缓冲，重连丢失率从 7.1% 降到 0.4%，但引入了新的故障面：Redis 抖动时整个 MCP 不可用。最后这套方案连同 SSE 一起被换掉了。

```python
import asyncio, json, uuid
from collections import OrderedDict

class ReplayBuffer:
    def __init__(self, maxlen: int = 5000) -> None:
        self._buf: OrderedDict[str, str] = OrderedDict()
        self._maxlen = maxlen

    def append(self, payload: dict) -> str:
        eid = uuid.uuid4().hex[:16]
        self._buf[eid] = json.dumps(payload, ensure_ascii=False)
        while len(self._buf) > self._maxlen:
            self._buf.popitem(last=False)
        return eid

    def since(self, last_id: str | None) -> list[tuple[str, str]]:
        if not last_id or last_id not in self._buf:
            return []
        keys = list(self._buf.keys())
        return [(k, self._buf[k]) for k in keys[keys.index(last_id) + 1:]]
```

## 四、HTTP 流式传输的适用场景

### 4.1 单端点替代双通道

Streamable HTTP 的核心改动是把「订阅」和「发送」合成一个端点。客户端 POST JSON-RPC 请求，服务端根据 `Accept` 头决定返回普通 JSON 还是事件流。

好处很直接：只需要一个 URL，只需要一套鉴权中间件，只需要一条网关规则。我们迁移后，网关配置从 3 条降到 1 条，鉴权代码从两处收敛到一处。

客户端侧也很简单，带上会话标识就行。

```text
POST /mcp HTTP/1.1
Host: mcp.internal.example.com
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json, text/event-stream
Mcp-Session-Id: 7f3c1a9e4b2d

{"jsonrpc":"2.0","id":41,"method":"tools/call","params":{"name":"logs.tail","arguments":{"svc":"api","lines":200}}}
```

### 4.2 无状态与水平扩容

因为每个请求自带会话标识，服务端可以把会话状态放在共享存储里，任意副本都能处理。这让水平扩容变成常规操作，而不是 SSE 时代那种「必须粘性会话」的麻烦。

我们的部署从 2 个固定副本变成 3 到 12 个弹性副本，早高峰自动扩到 9 个，夜间回落到 3 个。单副本内存占用 180 MB，扩容一次约 25 秒。

代价是每次请求多一次状态读取。我们在同机房压到 p95 增加 6 ms，可以接受。

```dockerfile
FROM python:3.12-slim AS base
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

ENV MCP_TRANSPORT=http \
    MCP_SESSION_BACKEND=redis \
    MCP_PORT=8080

EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=2s --retries=3 \
  CMD python -c "import urllib.request;urllib.request.urlopen('http://127.0.0.1:8080/healthz')"

CMD ["python", "-m", "ops_mcp", "--transport", "http"]
```

## 五、鉴权设计与多租户隔离

### 5.1 Token 放在哪一层

stdio 没有鉴权这一层，权限就是 OS 用户。远端形态必须自己补上。

我们的做法是网关统一校验 JWT，服务端只信任网关注入的头。这样密钥轮换只在一个地方做，业务代码不用关心签名算法。

缺点是必须保证服务端不能被绕过网关直连，所以监听地址只绑内网网段，安全组显式拒绝其他来源。

```yaml
auth:
  mode: jwt
  issuer: https://auth.internal.example.com
  audience: mcp-ops
  jwks_uri: https://auth.internal.example.com/.well-known/jwks.json
  cache_ttl_seconds: 300

  # 网关校验通过后注入，服务端只读这两个头
  upstream_headers:
    tenant: X-Auth-Tenant
    subject: X-Auth-Subject

  reject_if_missing:
    - X-Auth-Tenant
    - X-Auth-Subject
```

### 5.2 租户隔离的三个维度

多租户不只是「数据别串」，要同时管住身份、配额和可见工具集。

身份维度按租户 ID 划分凭据作用域，A 租户的 token 调不到 B 租户的资源。配额维度按租户限流，防止一个团队把连接池打满。可见工具维度决定这个租户能看到哪些工具，内部运维工具不给外部团队。

第三点最容易被漏掉，后果也最严重：工具列表本身会泄露内部系统拓扑。

```sql
-- 租户可见工具视图：只暴露该租户被授权的工具
CREATE VIEW mcp_tenant_tools AS
SELECT t.tenant_id,
       tl.tool_name,
       tl.risk_level
FROM tenants t
JOIN tool_grants g
  ON g.tenant_id = t.tenant_id
JOIN tools tl
  ON tl.tool_id = g.tool_id
WHERE t.status = 'active'
  AND g.revoked_at IS NULL;

-- 调用审计，按租户和会话双索引
CREATE TABLE mcp_audit (
  id          BIGSERIAL PRIMARY KEY,
  tenant_id   TEXT        NOT NULL,
  subject     TEXT        NOT NULL,
  session_id  TEXT,
  tool_name   TEXT        NOT NULL,
  latency_ms  INTEGER     NOT NULL,
  status      SMALLINT    NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_tenant_time ON mcp_audit (tenant_id, created_at DESC);
```

### 5.3 审计字段与限流阈值

审计表要按租户和时间做联合索引，否则查询单租户最近一小时的记录会走全表扫描。我们那张表在 400 万行时，走对索引是 40 毫秒，走错索引是 3.2 秒，差异就来自索引顺序。

审计要记的是「谁、用哪个会话、调了哪个工具、花了多久、结果码」，不是完整参数。参数里经常带敏感串，落库前必须做字段级脱敏。

限流建议按租户和工具双维度。工具粒度很重要：`logs.tail` 可以放宽到 60 次/分，`kubectl.exec` 必须收紧到 2 次/分，且要求二次确认。

我们的限流阈值最后定在三档：普通查询 120 次/分，敏感查询 20 次/分，写操作 2 次/分。

## 六、选型决策表与压测数据

### 6.1 场景对照决策表

打分不要追求精确，重点是让分歧显性化。我们评审时经常出现两个人对「需不需要主动推送」的判断不一致，摊到表上就变成了两行不同的推荐结果，讨论立刻收敛。

把所有因素压成一张表，选型时按行打分，别凭直觉。这张表我们内部已经用了三个项目，结论基本一致。

| 场景特征 | 推荐传输 | 理由 | 需要额外投入 |
| --- | --- | --- | --- |
| 本地 IDE 插件、单人使用 | stdio | 零网络、零鉴权、延迟最低 | 进程回收与权限收敛 |
| 内部小团队、会话数 < 50 | SSE | 实现简单、可主动推送 | 心跳、代理缓冲、重连补发 |
| 多租户 SaaS、需要弹性扩容 | Streamable HTTP | 单端点、无状态、网关友好 | 会话存储、JWT 鉴权、审计 |
| 需要长任务进度推送 | Streamable HTTP 流式响应 | 响应内嵌事件，不怕中间层 | 客户端流式解析 |
| 已有 SSE 且丢弃率 < 1% | 保持 SSE | 迁移成本高于收益 | 事件缓冲留存 |
| 跨公网、移动端接入 | Streamable HTTP | 短连接抗弱网 | 重试与幂等设计 |

### 6.2 压测数字与解读

我们在同机房三副本、4 核 8G 的规格下做了对比压测，工具是一个返回 200 行日志的只读查询，payload 约 12 KB。

| 指标 | stdio | SSE | Streamable HTTP |
| --- | --- | --- | --- |
| p50 延迟 | 4.2 ms | 21 ms | 18 ms |
| p95 延迟 | 9.8 ms | 210 ms | 46 ms |
| p99 延迟 | 15 ms | 1400 ms | 96 ms |
| 单副本 QPS 上限 | 不适用 | 320 | 780 |
| 24h 会话丢失率 | 0 | 23.6% | 0.9% |
| 扩容方式 | 不可 | 粘性会话 | 无状态 |

压测要按真实调用链跑，不要只测单次调用。单次调用的数字好看，一放进 8 次调用的编排链路，尾延迟就会叠加成超时。

SSE 的 p99 之所以到 1.4 秒，主要来自断线重连后的排队补发。这个尾延迟对 Agent 编排是致命的，因为一个编排链路上有 6 到 8 次工具调用，任何一次卡 1.4 秒都会放大成整体超时。

Streamable HTTP 的 p95 46 ms 里，6 ms 是会话状态读取，12 ms 是日志查询本身，剩下是排队。这个结构是可优化的，前两项都有明确手段。

### 6.3 混合部署方案

现实里很少有「全用一种」的答案。我们的最终形态是混合的：本地开发用 stdio，内部运维台用 Streamable HTTP，遗留的告警推送链路保留 SSE。

三种形态共享同一套工具实现，只在入口层做适配。这样工具逻辑改一次，三个入口同时生效，不会出现行为不一致。

代价是要维护三套集成测试。我们用一个统一的契约测试用例集解决，每个用例在三种 transport 下各跑一遍，跑一次约 4 分钟。

## 七、六个高频坑与复现条件

### 7.1 坑一到坑三的复现条件

这三个坑在我们团队各复现过至少两次，都跟进程和连接有关。它们共同的特点是：不报错、不打日志、只在特定时序下出现，靠读代码基本找不到，只能靠构造条件复现。

所以我给每个坑都记了「复现条件」这一列。它不是备忘，是测试用例的输入。能稳定复现，才有资格说修好了。

| 编号 | 现象 | 复现条件 | 处理方式 |
| --- | --- | --- | --- |
| 坑一 | 孤儿进程越积越多 | 客户端被强杀，Server 未监听 stdin EOF | 监听 EOF 退出 + `setsid` 整组回收 |
| 坑二 | 工具结果延迟数秒才到 | 网关缓冲事件流，攒够 4 KB 才下发 | `proxy_buffering off`，心跳 15s |
| 坑三 | 重连后调用结果丢失 | SSE 会话状态未持久化，`Last-Event-ID` 无法补发 | 事件缓冲 10 分钟窗口，或换 HTTP |

坑一的排查关键是看进程树：`ps -o pid,ppid,stat,cmd --ppid 1` 一眼就能看出谁没了父进程还在跑。

坑二最迷惑人，因为服务端日志显示「响应已写出」，客户端却晚好几秒。抓包看 TCP 分段就能确认是被缓冲了。

坑三要在客户端侧埋点，记录每次重连前后未完成的请求 ID，不然只会表现为「偶尔工具没返回」。

### 7.2 坑四到坑六的触发细节

后三个跟鉴权和部署相关，往往在流量起来之后才暴露。它们的共同点是「配置正确但环境变了」，所以要盯的不是代码，而是网关版本、密钥轮换周期和租户配置变更这三类外部事件。，往往在流量起来之后才暴露。

- **坑四：会话标识被负载均衡丢掉。** 某次网关升级后默认剥离自定义头，`Mcp-Session-Id` 消失，所有请求被当成新会话，会话数瞬间翻 40 倍。处理方式是把它加进网关的透传白名单，并在部署模板里固化。
- **坑五：JWT 公钥缓存导致轮换后全量 401。** 我们把 `cache_ttl` 设成 3600 秒，密钥轮换后一小时内有 3 万多请求失败。改成 300 秒，并在 401 时强制刷新一次 JWKS。
- **坑六：工具列表泄露内部拓扑。** 早期实现里 `tools/list` 不做租户过滤，外部团队能看到内部 `kubectl.exec` 工具的存在。修法是按租户视图返回，并把这个视图纳入发布前检查。

## 八、上线前检查清单与回滚预案

### 8.1 逐项过检的上线清单

清单的价值不在条目多，而在每条都能被独立验证。凡是写「检查是否正常」这类模糊描述的条目，最后一定没人查。我们第一版清单有 23 条，删到 8 条之后反而没人漏过。

每次变更 transport 或鉴权配置，这张表都要逐项过一遍。我们把它做成了发布流水线里的必填项，缺一项就阻断发布。

| 检查项 | 通过标准 | 验证方式 |
| --- | --- | --- |
| 进程回收 | 强杀客户端后 10 秒内子进程消失 | 手工 kill 后看进程树 |
| 空闲超时 | 网关超时 > 心跳间隔 × 2 | 比对配置与心跳日志 |
| 代理缓冲 | 首事件到达 < 200 ms | 抓包或客户端打点 |
| 会话恢复 | 重连后可查到未完成请求 | 断网 30 秒再恢复 |
| 鉴权失败路径 | 缺失租户头返回 403 而非 500 | 构造无头请求 |
| 审计完整性 | 每次调用都有租户与会话字段 | 抽查 100 条记录 |
| 限流生效 | 超阈值返回 429 带重试提示 | 压测打到阈值 |
| 回滚开关 | 一条命令切回上一形态 | 预发演练一次 |

### 8.2 两分钟内的回滚预案

transport 变更必须可回滚，而且要能在 2 分钟内完成。验收标准写成具体秒数，团队才会真的去演练，写成「尽快」就等于没有。

我们的做法是入口层做开关，工具实现不动，切流量即可。，而且要能在 2 分钟内完成。我们的做法是入口层做开关，工具实现不动，切流量即可。

回滚脚本会先摘掉流量，再切配置，最后核对健康检查，三步都成功才算回滚完成。任何一步失败就停在那里，不要继续往下走，否则会出现「配置切了但流量没摘」的半吊子状态。

演练的时候要故意把第三步弄失败一次，看看脚本会不会停在原地。这一步能暴露掉大部分自以为是的回滚方案。

```bash
#!/usr/bin/env bash
set -euo pipefail

TARGET="${1:-sse}"   # 回滚目标形态

echo "[1/3] 摘除 HTTP 入口流量"
kubectl -n mcp patch svc mcp-ops -p '{"spec":{"selector":{"slot":"draining"}}}'

echo "[2/3] 切换 transport 配置为 ${TARGET}"
kubectl -n mcp set env deploy/mcp-ops MCP_TRANSPORT="${TARGET}"

echo "[3/3] 等待就绪并核对健康检查"
kubectl -n mcp rollout status deploy/mcp-ops --timeout=90s
curl -fsS https://mcp.internal.example.com/healthz | grep -q '"ok":true'

echo "回滚完成：${TARGET}"
```

写完这套之后，我们线上最后一次 transport 相关的故障持续了 11 分钟，回滚耗时 96 秒。相比第一次迁移时的手忙脚乱，差距全在预案是否提前写好。

选型没有银弹。stdio 适合单机单用户，SSE 适合已有长连接基础设施的小规模场景，Streamable HTTP 适合要多租户、要弹性、要审计的生产环境。先算清楚自己的会话数、扩容需求和鉴权边界，再去选，比追新协议靠谱得多。
