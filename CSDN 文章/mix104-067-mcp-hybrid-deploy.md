# MCP 本地与远程混合部署实战：内网穿透、证书校验与鉴权

> 上线第一周，我们把研发本机的 Git 与数据库只读 MCP Server 直接反代接到云端 Agent。第三天凌晨，内网测试库被扫描 430 次，开发机合盖后云端 12 个工作流集体超时。
> 问题根源在于把「本地 stdio」与「远程 HTTP」硬拼却缺少统一边界。本文复盘零信任混合架构改造，覆盖内网穿透、双向证书校验、短期令牌鉴权与超时治理。

## 一、混合部署为何容易在边界处失控

在 Agent 落地中期，几乎所有团队都会从「纯本地调试」走向「本地与远程混编」。一方面，研发桌面、办公网数据库、硬件串口只能在本地读取；另一方面，向量检索、工单系统和云端沙箱必须部署在中心集群。

这种拆分在演示环境里跑得顺滑，一旦接入真实用户和并发任务，边界层的脆弱性就会立刻暴露。我们统计了近两个月内发生的 19 起 MCP 相关故障，其中有 14 起都发生在「本地到云端」这一段跨网链路上。

### 1.1 本地工具与远程调用的割裂

纯本地 MCP 走标准输入输出（stdio），父进程即信任根。很多开发者沿用这套习惯，远程部署直接开公网端口加固定 API Key，导致隐式高权限暴露且缺少审计。

同时，生命周期也截然不同。stdio 模式下客户端退出会触发管道 EOF；而远程网络遇休眠、切 Wi-Fi 或 NAT 超时往往不发 RST，服务端会长期占着会话资源。

### 1.2 一次生产断链暴露的三重风险

发布夜曾有同学用临时 ngrok 把本地 Redis MCP 透传给预发 Agent，未限来源也未加双向校验，复盘日志暴露三重失控：

- **暴露面失控**：域名 6 小时内遭 1,800 次畸形探测，打满本地单线程代理。
- **身份链断裂**：代理不校验请求是否源自受信任网关，拿到域名即可绕过平台调工具。
- **状态泄漏**：18 秒慢调用遇链路抖动，本地已重启但云端会话表仍标活跃，拖垮 3 次重试。

下表对比三种部署形态的核心维度，供架构定型时对照：

| 评估维度 | 纯本地 stdio | 纯远程 HTTP/SSE | 零信任混合网关 |
| :--- | :--- | :--- | :--- |
| 数据驻留 | 极高，不出本机 | 较低，需上云 | 高，留内网执行 |
| 信任边界 | 进程权限 | TLS + 网关鉴权 | 出站隧道+mTLS+短令牌 |
| 弹性扩展 | 受限单机 | 水平扩缩容 | 远程扩、本地限流 |
| 断连感知 | 毫秒级 EOF | 秒级 Keepalive | 秒级 Ping+租约 |
| 典型场景 | 个人 IDE 辅助 | SaaS 公共工具 | 企业研发 Agent |

纯本地适合单兵，纯远程适合无状态公共能力，企业生产大多落在第三列，核心是让每次跨网调用显式过认证、授权与限流。

## 二、零信任混合拓扑与流量分层设计

决定走混合架构后，我们首先画了一条硬红线：**内网办公区和本地开发机禁止开放任何入站端口**。所有跨网连接必须由内网侧的轻量代理主动向云端网关发起出站建链。

这样做有两个直接收益。第一，防火墙和云安全组只需要放行单一出站端口，公网扫描器根本看不到内网入口；第二，哪怕内网某台机器被临时下线，云端网关也能在数秒内感知隧道失活并摘除路由。

### 2.1 控制面与数据面的物理隔离

很多团队习惯把「工具发现/注册」「证书签发」和「实际工具调用」塞进同一个入口服务，结果某个慢查询 SQL 工具堵死连接池时，连带把心跳续期和鉴权刷新也一起拖垮。

我们把整个混合拓扑拆成了控制面与数据面两条通道，分别配置独立的连接池、超时阈值和证书用途（EKU）：

- **控制面通道**：负责节点注册、能力声明（`tools/list`）、健康心跳、CRL 吊销列表同步和短期证书续签，单包体积极小，要求 P99 延迟低于 80 毫秒。
- **数据面通道**：专门承载 `tools/call`、资源读取与流式响应，允许按工具类型独立配置并发上限与超时时间，大文件结果必须走对象存储预签名 URL 而非直接塞进 JSON-RPC 响应。

```mermaid
flowchart LR
    A["云端 Agent"] --> B["策略网关"]
    B -->|"JWT+指纹"| C["边缘 Nginx"]
    C -->|"远程"| D["云端 MCP"]
    C -->|"隧道"| E["隧道服务端"]
    E <-->|"TLS 1.3"| F["内网代理"]
    F -->|"stdio"| G["本地工具"]
    H["私有 CA"] -.->|"轮换"| C
    H -.->|"轮换"| F
```

图中的虚线代表控制面证书分发，实线代表受约束的数据流。内网代理一旦连上隧道服务端，必须先完成双向证书握手，再上报自己被允许暴露的工具白名单，未在网关登记的工具名一律直接拒绝。

### 2.2 协议路由与会话粘性规划

混合部署里的另一个隐藏雷区是「多副本路由漂移」。如果云端边缘层部署了 3 台隧道服务端副本，而 Agent 的 `initialize` 请求打到副本 A，随后的 `tools/call` 被轮询打到副本 B，就会因为找不到活跃隧道句柄而直接报 `404 Session Not Found`。

我们采用「无状态网关 + 基于 `node_id` 一致性路由」方案，边缘层按客户端证书 CN 或 `X-MCP-Node` 将同一内网节点哈希到固定隧道副本。Redis 中维护 TTL 30 秒、每 10 秒续期的路由租约表，副本重启后代理自动重连并刷新租约。

## 三、内网穿透选型与出站隧道加固实践

内网穿透工具的选择往往被低估，不少人觉得「能通就行」。但在生产环境下，吞吐抖动、NAT 保活、多路复用断流和审计透明度才是决定运维成本的关键。

### 3.1 四种穿透方案的实测对比

我们在华东—华北链路（RTT 32 ms，丢包 0.3%）下压测 72 小时，并发 20、请求 4 KB、响应 64 KB，每 6 小时闪断一次网卡：

| 方案 | 协议与复用 | P99 延迟 | 恢复耗时 | 零信任友好度 | 适用边界 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| frp（TLS+Yamux） | TCP/QUIC 复用 | 18 ms | 3.2 s | 中（外挂 mTLS） | 默认 token 偏弱 |
| WireGuard | UDP 加密隧道 | 9 ms | 1.4 s | 高（内核密钥） | UDP 封禁会不通 |
| Cloudflare Tunnel | 出站 QUIC/H2 | 41 ms | 2.8 s | 极高（带身份） | 国内延迟有波动 |
| Tailscale + DERP | WG + 自建中继 | 22 ms | 2.1 s | 高（ACL 清晰） | 需维护 DERP |

最终采用「主备双轨」：机房与专线走 WireGuard，办公网与开发机走加固 frp over TLS 1.3。90 天内跨网可用性从 96.4% 升至 99.93%。

### 3.2 限制出站端口与重连退避配置

如果只配好了穿透服务却不锁死代理端配置，一旦有人误改 `remotePort` 或绑定了 `0.0.0.0`，内网数据库还是会裸奔到公网。我们在生产中强制要求隧道服务端仅监听内部回环或私有网段，并开启双向 TLS。

下面这份裁剪后的 YAML 是内网代理节点的典型出站配置核心项，重点约束了多路复用心跳、最小 TLS 版本以及只允许通过本地 Unix Socket 挂载目标工具：

```yaml
server:
  addr: tunnel.internal.example.com
  port: 7443
  tls_min_version: "1.3"
  mtls_cert: /etc/mcp/node.crt
  mtls_key: /etc/mcp/node.key
  ca_file: /etc/mcp/root-ca.crt
transport:
  pool_count: 2
  heartbeat_interval: 10s
  heartbeat_timeout: 25s
  backoff_initial: 1s
  backoff_max: 30s
proxies:
  - name: readonly-pg-mcp
    local_addr: 127.0.0.1:18081
    remote_bind: 127.0.0.1:28081
```

配置里有两个关键细节：`heartbeat_interval` 与 `heartbeat_timeout` 比例须保持 1:2.5 以上，避免偶发丢包引发误判重连。

另外，`backoff_max: 30s` 必须叠加随机抖动（jitter），防止云端发版后几百台代理在同一秒打满网关。

宿主机侧还须用专用用户 `mcp-proxy` 配合 `iptables` / `ip6tables` 锁死出站白名单，仅放行 `127.0.0.1` 与隧道服务端 `7443` 端口，其余流量全部 `REJECT`。上线前务必核查 IPv6 出口，避免留下半条绕过通道。

## 四、双向证书校验与自动化轮换机制

有了加密隧道，只能保证数据在传输途中不被偷看，不能保证连上来的一定是合法节点。在早期灰度阶段，我们曾依赖单一的共享密钥校验隧道客户端，结果一次交接离职后，不得不连夜把 40 多台内网节点的密钥全部手动替换一遍。

引入双向 TLS（mTLS）后，每个内网代理节点都拥有唯一身份证书，服务端验证客户端、客户端也反向校验服务端证书链。单个节点失陷时，只需吊销那一张叶子证书即可，影响面收敛到单一设备。

### 4.1 私有签发中心与证书字段约束

我们用 `step-ca` 搭建离线根 CA 加在线中间 CA，根私钥冷备封存，节点证书强制写 `SAN`、区分 `serverAuth`/`clientAuth` 并压至 7 天。

```bash
#!/usr/bin/env bash
set -euo pipefail
openssl req -x509 -newkey rsa:4096 -days 3650 -nodes \
  -keyout ca.key -out ca.crt -subj "/CN=MCP-Root-CA"
openssl ecparam -name prime256v1 -genkey -noout -out n1.key
openssl req -new -key n1.key -out n1.csr -subj "/CN=node-01.mcp"
openssl x509 -req -in n1.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -days 7 -out n1.crt -extfile client.ext
openssl verify -CAfile ca.crt n1.crt
```

切到 ECDSA P-256 后，单核每秒 TLS 握手吞吐从 980 次升至 3,150 次，耗时降 62%，显著改善笔记本频繁重连体验。

### 4.2 网关端强制校验与吊销列表配置

边缘层切勿只写 `ssl_verify_client optional;` 却漏判 `$ssl_client_verify`。我们统一强制 `on`，并在转发前剥离伪造头再注入真实证书 DN 与指纹：

```nginx
server {
    listen 443 ssl http2;
    server_name mcp-edge.internal;
    ssl_protocols TLSv1.3 TLSv1.2;
    ssl_certificate /etc/mcp/srv.crt;
    ssl_certificate_key /etc/mcp/srv.key;
    ssl_client_certificate /etc/mcp/ca.crt;
    ssl_verify_client on;
    ssl_verify_depth 2;
    ssl_crl /etc/mcp/revoked.crl;
    location /mcp/ {
        proxy_set_header X-Client-Cert-DN $ssl_client_s_dn;
        proxy_set_header X-Client-Cert-FP $ssl_client_fingerprint;
        proxy_pass http://mcp_auth_backend;
    }
}
```

`ssl_crl` 仅在启动或 `reload` 时加载，需每 5 分钟同步并在哈希变动后 `nginx -t && reload`。且 mTLS 必须终结在可控边缘层，防止上游七层 ALB 提前卸载 TLS。

### 4.3 短期证书轮换与平滑热重载

7 天短证配合守护进程自动续签反而更稳：剩余 1/3 寿命触发续签，失败每 15 分钟重试，剩 24 小时推 P1 告警。

| 证书层级 | 有效期 | 自动轮换阈值 | 预警阈值 | 失效处置 |
| :--- | :--- | :--- | :--- | :--- |
| 离线根 CA | 10 年 | 双证并行过渡 | 剩 180 天 | 预置双根信任包 |
| 在线中间 CA | 1 年 | 剩 90 天 | 剩 30 天 | 交叉签发灰度切 |
| 网关服务端证 | 90 天 | 剩 30 天 | 剩 7 天 | 自动热重载 |
| 代理客户端证 | 7 天 | 剩 56 小时 | 剩 24 小时 | 失败则隔离 |
| CRL 吊销列表 | 24 小时 | 每 5 分钟同步 | 滞后 30m | 阻断新握手 |

切换时先写临时文件校验配对，再原子 `rename` 更新握手上下文，存量连接自然排空。

## 五、细粒度鉴权与短期令牌传递链路

mTLS 解决的是「哪台机器在跟我说话」，即设备身份（Authentication）；但一台开发机背后可能有 5 位不同团队的研发、10 种不同权限的 Agent 工作流。设备合法并不代表它能调用所有工具，这一层必须交给细粒度鉴权（Authorization）来管。

### 5.1 为什么静态密钥撑不住多租户

我们早期曾经偷懒，在云端网关给所有远程 MCP 工具只发一个高权限 `API_KEY`。后来业务线扩展到客服、财务和研发三个部门时，很快就暴露了两个致命缺陷：

- **无法最小授权**：客服 Agent 明明只需要查订单摘要，却拥有了调用工单关闭甚至退款试算工具的潜能，一旦遇到提示词注入（Prompt Injection），后果不堪设想。
- **无法归因责任**：后端工具日志里看到的永远是同一个服务账号，出问题时根本分不清是哪个用户、哪个工作流在凌晨两点触发了全表查询。

为此，我们改成「mTLS 证书绑定 + OAuth2 短期 JWT」的双重校验模型：JWT 有效期压到 **10 分钟**，载荷中同时携带租户 `tid`、主体 `sub`、允许调用的工具 `scope`、一次性 nonce `jti`，以及客户端证书 SHA-256 指纹 `cnf.x5t#S256`。

这样哪怕有人在内存中窃取到了一个还未过期的 JWT，只要他没有对应的内网设备私钥来完成 mTLS 握手，网关就会在指纹比对环节直接返回 `401 Sender-Constrained Token Mismatch`。

### 5.2 工具级权限矩阵与作用域设计

设计权限点时，我们没有按模糊的「读写」一刀切，而是采用 `mcp:<domain>:<tool>:<action>` 四段式命名。对于带有副作用的写操作或导出操作，额外打上 `risk: high` 标签，强制要求在策略中显式放行并触发二次确认或参数白名单校验。

下面这份 JSON 是我们网关加载的工具级 RBAC 策略示例，可以直接通过配置中心热下发并留存 Git 审计记录：

```json
{
  "version": "2026-12",
  "defaults": { "effect": "deny", "max_token_ttl_sec": 600 },
  "roles": {
    "agent-reader": {
      "allow": [
        "mcp:git:read_diff",
        "mcp:pg:query_readonly"
      ],
      "constraints": {
        "max_rows": 200,
        "require_mtls": true,
        "deny_cidr_bypass": true
      }
    },
    "agent-release": {
      "allow": ["mcp:ci:trigger_canary"],
      "require_approval": true
    }
  }
}
```

实际落地中还有一个非常实用的技巧：让网关在拦截 `tools/list` 响应时，根据当前调用方的角色权限动态过滤工具清单。模型「看不到」自己无权调用的高危工具，不仅减少了一半的无效报错，还能顺带省下约 18% 的上下文 Token 开销。

### 5.3 服务端校验上下文与防重放逻辑

在鉴权中间件里，校验顺序至关重要。我们先检查 TLS 指纹与 JWT 绑定关系，再验证签名与有效期，最后用 Redis 的 `SET NX EX` 做 `jti` 防重放拦截，同时按 `tid + tool` 做轻量限流。

```python
import hashlib, time, jwt, redis
from fastapi import HTTPException, Request

r = redis.Redis(decode_responses=True)

def verify_mcp(req: Request, tool: str, key: str):
    fp = req.headers.get("X-Client-Cert-FP", "")
    tok = req.headers.get("Authorization", "")[7:]
    c = jwt.decode(tok, key, ["ES256"], audience="mcp-gw")
    h = hashlib.sha256(fp.lower().encode()).hexdigest()[:16]
    if not fp or h != c["cnf"]["x5t#S256"][:16].lower():
        raise HTTPException(401, "cert mismatch")
    if c["exp"] - time.time() > 600 or f"mcp:{tool}" not in c["scope"]:
        raise HTTPException(403, "denied")
    if not r.set(f"jti:{c['jti']}", 1, nx=True, ex=660):
        raise HTTPException(409, "replayed")
    return c
```

生产需按 RFC 8705 对原始 DER 证书字节算 SHA-256 Base64url 摘要，并开启 NTP 允许最多 15 秒 `leeway`。

边缘层若用 OpenResty，可把高频限流下沉到 Lua，挡在 Python 鉴权服务之前：

```lua
local red = require "resty.redis"
local c = red:new()
c:set_timeout(50)
local ok = c:connect("127.0.0.1", 6379)
if not ok then return ngx.exit(503) end
local key = "rl:" .. (ngx.var.http_x_tenant_id or "anon") .. ":" .. ngx.var.uri
local cnt = c:incr(key)
if cnt == 1 then c:expire(key, 10) end
if cnt and cnt > 60 then
    ngx.header["Retry-After"] = "3"
    return ngx.exit(429)
end
c:set_keepalive(10000, 100)
```

在压测中，把限流逻辑下沉到 Lua 层后，面对恶意高频探测请求时，后端 Python 鉴权服务的 CPU 占用率从 84% 骤降到了 9% 以下，正常租户的工具调用 P95 延迟几乎不受波及。

## 六、协议转换与跨网超时的稳定性治理

安全边界补齐之后，混合部署还需要面对一个工程硬骨头：协议适配与超时传播。本地工具大多只懂 stdio 换行分隔 JSON-RPC，云端平台走的是 Streamable HTTP / SSE，两者之间必须有一个轻量且健壮的桥接容器。

### 6.1 本地输入输出到远程的桥接

早期我们用简单的管道转发写桥接器，结果遇上两个尴尬问题。一是某个本地 MCP Server 往 `stdout` 误打印了一行 `print("connected")`，直接把 JSON-RPC 解析器冲崩溃；二是工具抛出大堆栈异常时写满 64 KB 操作系统管道缓冲区，导致整个桥接进程死锁。

改造后的桥接容器遵循三条原则：第一，严格按行解析 JSON，非合法 JSON 帧重定向到 `stderr` 结构化日志而非中断主循环；第二，给本地子进程设置只读根文件系统与非 root 用户隔离；第三，限制单帧最大体积为 2 MB，超过阈值自动提示改走文件句柄。

```dockerfile
FROM python:3.12-slim
RUN useradd -m -u 10001 -s /usr/sbin/nologin mcpbridge
WORKDIR /app
COPY bridge.py requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt \
    && chown -R mcpbridge:mcpbridge /app
USER mcpbridge
ENV PYTHONUNBUFFERED=1 MCP_MAX_FRAME_BYTES=2097152
HEALTHCHECK --interval=15s --timeout=3s CMD ["python", "-c", "import os; os.kill(1,0)"]
ENTRYPOINT ["python", "/app/bridge.py", "--mode", "hybrid"]
```

配合容器运行参数 `--read-only --tmpfs /tmp:size=64m --cap-drop=ALL --pids-limit=128`，哪怕某个本地开源 MCP 工具存在依赖投毒风险，也难以修改镜像内容或拉起异常进程树。

### 6.2 三层超时预算与断路降级策略

混合链路跨越了「云端 Agent -> 边缘网关 -> 穿透隧道 -> 本地桥接 -> 实际工具」五跳。最常见的配置失误是把每一跳都配成相同的 30 秒超时——当底层工具卡住 31 秒时，上游早就重发了请求，底层却还在执行第一次慢查询，瞬间形成重试雪崩。

正确的做法是**超时逐层递减**，并且显式透传 `X-Deadline-Ms` 请求头，让每一跳都根据剩余预算决定是否继续执行还是立即放弃：

| 链路层级 | 连接超时 | 单次读/写超时 | 允许重试策略 | 熔断阈值与降级动作 |
| :--- | :--- | :--- | :--- | :--- |
| 云端 Agent 客户端 | 3 s | 28 s | 仅幂等工具重试 1 次 | 连续 5 次失败切备用工具 |
| 边缘 Nginx 网关 | 2 s | 25 s | 禁止对非幂等 POST 重试 | 摘除无响应隧道副本 |
| 反向穿透隧道层 | 2 s | 22 s | 仅重连不重放业务帧 | 心跳超时 25 s 注销租约 |
| 本地桥接进程 | 1 s | 18 s | 无重试，直接返回错误码 | 队列积压超 64 触发 503 |
| 实际本地 MCP 工具 | 1 s | 15 s | 内部自行控制事务 | 超过 15 s 强杀子进程组 |

对于只读工具，我们允许 Agent 在遇到 `502/504` 时带抖动重试 1 次；但对于带副作用的写工具（如发消息、提 MR、改配置），网关强制要求调用方携带 `Idempotency-Key` 幂等键，未带键的写请求直接拒绝重放。

## 七、全链路审计日志与安全演练复盘

混合架构上线前，安全团队提了一个很尖锐的问题：「如果明天某张只读报表的数据出现在外部，你们能不能在 10 分钟内查出是哪个 Agent、经由哪台笔记本、调了哪个工具、拉了多少行？」

没有统一审计表，这个问题根本答不上来。因此我们在网关、隧道和本地桥接三层统一注入了 `trace_id`，并在云端集中落盘到时序审计库。

### 7.1 必须落盘的十个关键审计字段

审计日志最怕两件事：一是只记「调用成功」漏了拒绝事件，二是把原始 SQL 结果或敏感入参全文打进去导致二次泄露。我们规定入参只保留摘要哈希与脱敏后的键名清单，核心字段用以下 SQL 表结构固定下来：

```sql
CREATE TABLE mcp_audit_log (
    ts            TIMESTAMPTZ NOT NULL,
    trace_id      TEXT        NOT NULL,
    tenant_id     TEXT        NOT NULL,
    actor_sub     TEXT        NOT NULL,
    node_id       TEXT        NOT NULL,
    cert_fp       CHAR(64)    NOT NULL,
    tool_name     TEXT        NOT NULL,
    decision      TEXT        NOT NULL,
    latency_ms    INT         NOT NULL,
    resp_bytes    INT         NOT NULL,
    params_sha256 CHAR(64)    NOT NULL
);
CREATE INDEX idx_mcp_audit_ts ON mcp_audit_log (tenant_id, ts DESC);
```

借助这张表，我们每周会自动跑两条巡检 SQL：一条统计 `decision = 'deny'` 突发飙升的 `node_id` 或 `actor_sub`，用于提前发现越权探测或提示词注入；另一条统计 `resp_bytes` 超过 P99 三倍的调用，排查异常批量拉取行为。

为了避免审计库故障阻塞业务主链路，日志写入走异步缓冲队列加本地滚动文件兜底。只有当本地磁盘可用空间低于 10% 且远端持续不可用时，才会对高危写工具采取「fail-closed 暂停放行」保护，普通只读工具仍记录告警并降级放行。

### 7.2 伪造证书与令牌重放演练结果

新架构灰度两周后，我们联合安全团队做了一次为期半天的红蓝对抗演练，重点验证 4 类攻击场景是否都能被拦截并产生清晰告警：

- **无证书与自签伪造证书直连**：全部 120 次探测均在边缘 Nginx TLS 握手阶段被直接断开，业务后端零流量渗透，平均告警延迟 14 秒。
- **跨设备偷换有效 JWT 发起调用**：虽然令牌签名合法且未过期，但 `cnf.x5t#S256` 与实际 mTLS 证书指纹不一致，100% 触发 `401` 拦截并锁入高危告警。
- **同设备 5 秒内重放已抓包请求**：Redis `jti` 去重键在 3 毫秒内拦截并返回 `409`，同时触发该租户的临时频次收紧。
- **模拟单节点吊销与断网隔离**：在 `step-ca` 标记吊销后，新 CRL 在 3 分 40 秒内全网生效，该节点新建握手全部拒绝，已存在长连接也在主动踢出任务执行后 2 秒内归零。

这次演练帮我们揪出了一个原本没注意到的细节：CRL 定时同步脚本原本只在边缘主节点执行，备节点因为权限配置少了读挂载，导致切换演练时备节点还在用三天前的旧吊销列表。修复后，我们把 CRL 版本哈希也纳入了 Prometheus 常态监控指标。

## 八、六个高频坑与上线前检查清单

整套方案从踩坑到稳定运行花了将近六周时间。为了方便大家少走弯路，我把最容易复发的六个问题以及我们每次新节点入网前必过的检查清单整理在下面。

### 8.1 混合部署六个高频踩坑实录

| # | 高频坑现象 | 根本原因 | 修复阈值与做法 |
| :--- | :--- | :--- | :--- |
| 1 | 配 mTLS 仍能裸连 | 设为 `optional` 未判校验结果 | 改 `on` 或拦非 `SUCCESS` |
| 2 | 吊销后仍可连数小时 | 仅换 CRL 未平滑 `reload` | 自动校验重载，SLA ≤5 分钟 |
| 3 | 超时产生多倍写操作 | 同为 30s 且重试 POST | 超时递减并带幂等键 |
| 4 | JSON 解析偶尔崩溃 | 工具往 `stdout` 打日志 | 重定向 `stderr`，限帧 2 MB |
| 5 | 发版后代理集体撞网关 | 固定重连缺随机抖动 | 退避 1~30s 加 20%~50% 抖动 |
| 6 | 经七层 LB 丢客户端证 | ALB 提前卸载 TLS | mTLS 终结可控边缘层 |

### 8.2 生产上线前十二项检查清单

| 类别 | 检查项 | 验收标准 |
| :--- | :--- | :--- |
| 网络 | 内网无公网入站 | 仅出站 7443，双栈核验 |
| 穿透 | 隧道仅绑内网/回环 | `ss -lntp` 无 `0.0.0.0` |
| 证书 | ECDSA 短期客户端证 | ≤7 天，含 `SAN` 与 `clientAuth` |
| 轮换 | 自动续签与热重载 | 剩 1/3 寿命无感切换 |
| 吊销 | CRL 同步与监控 | 全副本哈希一致，滞后 ≤30m |
| 绑定 | JWT 绑证书指纹 | 换私钥复用稳返 `401` |
| 重放 | `jti` 去重与 NTP | 重复稳返 `409`，偏移 ≤2s |
| 权限 | `tools/list` 裁剪 | 越权稳返 `403`，写带审批 |
| 桥接 | 只读非 root 容器 | `--read-only` + 帧上限 |
| 超时 | 逐层递减已生效 | 28→25→22→18→15s |
| 审计 | 十字段脱敏落盘 | 拒绝必记，原参不入库 |
| 演练 | 断网/伪造/重放 | 10 分钟内凭 `trace_id` 复盘 |

回顾改造过程，混合部署的安全感并非靠堆贵组件，而是逐层拆解信任假设：网络不信默认可达、隧道不信裸连、网关不信无绑定令牌、工具不信无限超时。守住四条底线，本地敏感数据与云端 Agent 才能安心协同。
