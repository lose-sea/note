# FastAPI 接口签名与防重放实战：HMAC、Nonce 与时间窗校验

> 去年双十一前夜，我们给合作方开放的返佣结算接口被人重放了 37 次，单笔 800 元的券差点重复发出近 3 万元。
> 对方明明走了 HTTPS，也带了静态 API Key，问题在于抓包留存后请求没有任何时效与一次性约束。
> 本文结合我在 FastAPI 网关的落地经验，拆解 HMAC-SHA256 签名、时间窗与 Redis Nonce 防重放的完整实现。

## 一、开放接口被重放后的真实事故复盘

做对外 OpenAPI 时，很多团队觉得“上了 HTTPS 就安全了”，直到一次对账异常把大家惊醒。

那次事故源于合作方开发在联调环境抓包导出 curl，又误把线上域名填进重试脚本。网络超时后，脚本连发了 37 次相同的发券请求。

因为接口只校验了 `X-API-Key`，没有校验发起时间和唯一号，服务端把 37 次请求当成了 37 笔正常业务。

### 1.1 抓包重放带来的资损现场

排查那 37 条日志时，请求字段几乎一模一样，唯一不同的只有来源端口和到达网关的毫秒级时间戳。

如果早期要求每个请求带上签名、`Timestamp` 和 `Nonce`，后 36 次请求在进业务路由前就会被拦下，根本不会碰数据库。

更麻烦的是，静态密钥一旦在日志或抓包文件里泄露，攻击者随时能伪造参数。签名校验则把“身份认证”与“防篡改”绑定在了一起。

### 1.2 为何只靠HTTPS还不够

HTTPS 只保护传输链路到 TLS 终结节点之间的数据，真实架构里请求往往经过 CDN、WAF、SLB 与网关才落到 FastAPI。

只要内部代理开了调试抓包或全量报文日志，明文头与 JSON 体就可能被留存。重放攻击无需破解 TLS，原封不动重发即可。

下面表格对比了四种常见接口鉴权方案，工程上要按风险等级选型。

| 鉴权方案 | 防篡改能力 | 防重放能力 | 接入成本 | 适用场景 |
| --- | --- | --- | --- | --- |
| 静态 API Key | 无 | 无 | 极低 | 内网只读查询、低风险拉取 |
| Bearer JWT | 仅限令牌本身 | 弱（过期前可复用） | 低 | 浏览器与 App 用户登录态 |
| HMAC-SHA256 + Nonce | 强（全报文覆盖） | 强（时间窗+去重） | 中 | 开放接口、Webhook、资金回调 |
| mTLS 双向证书 | 强（传输层绑定） | 中（需应用层配合） | 高 | 银行专线、强监管机房互联 |

对于绝大多数对外开放的 B2B 接口，HMAC 签名配合时间窗与 Nonce 是性价比最高的方案，合作方用任何语言十余行代码就能接入。

### 1.3 签名校验的整体链路设计

我在 FastAPI 中把校验拆成五步：解析必需头、查密钥状态、核对时间窗、恒定时间验签、最后原子写入 Redis Nonce。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant G as Nginx网关
    participant F as FastAPI依赖
    participant R as Redis集群
    participant B as 业务路由
    C->>G: 发送带Sign/Ts/Nonce请求
    G->>F: 透传原始Header与Body
    F->>F: 校验必需头与时间窗(<=300s)
    F->>F: 恒定时间比对HMAC签名
    F->>R: SET nonce:{ak}:{nonce} 1 NX EX 360
    alt 已存在
        R-->>F: nil
        F-->>C: 401 NONCE_REPLAYED
    else 首次
        R-->>F: OK
        F->>B: 放行进入业务
        B-->>C: 200 响应
    end
```

关键顺序原则是：**先验签，再写 Redis**。若反过来先写 Redis，攻击者只需伪造随机 `Nonce` 和垃圾签名，几分钟就能打满内存。

## 二、规范化请求串与HMAC签名设计

联调签名最耗时的往往不是算法本身，而是双方对“拿哪串字符去算哈希”理解不同。一个多余的空格或斜杠就能排查半天。

我习惯在开放平台文档第一页就钉死规范化待签串（Canonical Request），并附带可运行的测试向量。

### 2.1 规范化待签串的字段顺序

待签串应包含方法、规范路径、排序查询串、时间戳、Nonce 和请求体摘要。缺少任意一项，都可能被平移或替换参数。

```text
POST
/api/v1/rebates/grant
channel=partner&region=cn
1766651400
9f8c2a7e4b1d4e6fa0c3b8e1
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

每行用单个 `\n` 分隔，末尾不加换行。查询参数按 RFC 3986 编码后升序排列；请求体只取 SHA-256 小写十六进制摘要，长度恒定且便于日志排查。

### 2.2 原始字节体与哈希计算

最常见的联调坑是客户端 `json.dumps` 算签名，服务端却反序列化后再 `dumps`。铁律只有一条：**两端都对网络传输的原始字节流（`raw_body`）做 SHA-256**，空体同样对 `b""` 取摘要。

| 漂移因素 | 常见现象 | 规避方案 | 责任方 |
| --- | --- | --- | --- |
| JSON 序列化差异 | 中文转义或空格不同 | 仅对 `raw_body` 计算摘要 | 客户端/服务端 |
| URL 尾斜杠改写 | `/orders` 跳 `/orders/` | 禁用跳转，按模板精确匹配 | 网关/客户端 |
| 查询参数乱序 | `b=2&a=1` 哈希不同 | 编码后按 `key, value` 升序 | 双方 SDK |
| 代理改写请求头 | `Content-Type` 被补齐 | 只签名稳定的自定义头 | 运维/网关 |

### 2.3 多版本密钥与算法选型

算法统一选用 `HMAC-SHA256`（小写十六进制），禁止引入 MD5 或 SHA-1。请求头带上 `X-Sign-Version: v1`，日后升级规范时新增 `v2` 分支即可兼容老客户。

```python
import hashlib, hmac
from urllib.parse import quote, parse_qsl

def build_canonical(method, path, query, ts, nonce, body: bytes) -> str:
    pairs = parse_qsl(query, keep_blank_values=True)
    enc = sorted((quote(k, "-_.~"), quote(v, "-_.~")) for k, v in pairs)
    qs = "&".join(f"{k}={v}" for k, v in enc)
    bh = hashlib.sha256(body).hexdigest()
    return "\n".join([method.upper(), path, qs, ts, nonce, bh])

def sign_hmac(secret: str, canonical: str) -> str:
    return hmac.new(secret.encode(), canonical.encode(), hashlib.sha256).hexdigest()
```

注意 `keep_blank_values=True` 不能省，否则 `?flag=` 这类空值参数会被静默丢掉。

## 三、FastAPI中间件与依赖注入实现

在 FastAPI 里实现签名校验，通常有两条路：写全局 ASGI 中间件，或者写路由级 `Depends` 依赖。我早期偷懒写了全局中间件，结果上线第一天就撞上了文件上传流被截断和 `/health` 探针被误拦的问题。

后来我改成“独立签名校验函数 + 路由级 `Depends`”，只在需要保护的 `APIRouter` 上统一挂载，整个代码结构清晰了很多。

### 3.1 读取请求体且不破坏下游

无论是中间件还是依赖，最容易引发 Bug 的操作都是 `await request.body()`。在 FastAPI 的依赖函数里调用 `request.body()` 是安全的，因为 Starlette 会把读到的字节缓存到 `request._body`，下游解析 Pydantic 模型时可以直接复用。

但如果你自己写了纯 ASGI 中间件去消费 `receive()` 消息，就必须把字节重新包装成可重放的 `receive` 回调传给下一层。如果同时有大文件上传接口（比如 50MB 图片），盲目全量缓存请求体还会直接把单机内存打爆。

所以我的实践原则是：JSON 开放接口走依赖注入读取 `raw_body`，并配合网关限制 `client_max_body_size` 在 `2m` 以内；真正的大文件上传改用“预签名临时 URL + 对象存储直传”，不走业务服务器的 HMAC 内存缓存。

### 3.2 恒定时间比对防时序攻击

新手写验签代码时，最喜欢顺手写一句 `if received_sign != expected_sign:`。这种普通字符串比较在遇到第一个不匹配的字符时会立刻返回，攻击者可以通过统计微秒级响应延迟差异，逐字节猜出合法签名。

在 Python 标准库里，修复成本几乎为零：一律使用 `hmac.compare_digest`。它会确保无论前缀匹配多少位，比较耗时都保持恒定。同时别忘了在传入前把大小写统一，或直接校验长度是否为 64 位十六进制字符。

```python
import hmac, time
from fastapi import HTTPException, Request

async def verify_hmac(req: Request) -> str:
    h = req.headers
    ak, ts = h.get("X-Access-Key", ""), h.get("X-Timestamp", "")
    nonce, sig = h.get("X-Nonce", ""), h.get("X-Signature", "")
    if not (ak and nonce and sig and ts.isdigit()):
        raise HTTPException(401, "BAD_HEADER")
    if abs(int(time.time()) - int(ts)) > 300:
        raise HTTPException(401, "TS_EXPIRED")
    secs = await load_secrets(ak)
    raw = await req.body()
    c = build_canonical(req.method, req.url.path, req.url.query, ts, nonce, raw)
    if not (secs and any(hmac.compare_digest(sign_hmac(s, c), sig) for s in secs)):
        raise HTTPException(401, "SIGN_MISMATCH")
    await check_nonce(ak, nonce)
    return ak
```

上面代码里 `load_active_secrets(ak)` 返回的是一个列表（支持轮换期内的新旧双密钥），只有任意一把密钥验签通过才算合法。验证通过后把 `ak` 返回给路由，业务层也能直接拿到经过认证的租户身份。

### 3.3 挂载路由级依赖的取舍

用 `APIRouter(prefix="/open/v1", dependencies=[Depends(verify_hmac)])` 挂载后，OpenAPI 文档、`/healthz` 探针和 `/metrics` 都不会受干扰。

特殊接口需要放宽请求体或切换签名版本时，只需挪到独立路由组即可，不必在全局中间件里堆正则白名单。

Nginx 网关须把原始 URI 和自定义头原样透传，以下是线上常用配置：

```yaml
# gateway/openapi-location.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: partner-openapi
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "2m"
    nginx.ingress.kubernetes.io/use-regex: "false"
    nginx.ingress.kubernetes.io/configuration-snippet: |
      underscores_in_headers off;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_request_buffering on;
```

自定义签名头统一使用连字符（如 `X-Access-Key`），不要用下划线，否则 Nginx 会默认静默丢弃。

## 四、时间窗校验与时钟漂移容错策略

时间窗是防重放的第一道成本极低的闸门。没有时间窗，Redis 就必须永久保存历史上每一个 `Nonce`；有了时间窗，过期请求在内存里就能被挡掉，Redis 只需保存一个窗口长度内的活跃 `Nonce`。

### 4.1 窗口大小与风险量化权衡

时间窗设多大，是安全性和容错率之间的经典权衡。设得太短（比如 10 秒），合作方服务器哪怕只漂移了 15 秒或者遇到一次公网抖动重试，就会大面积报过期；设得太长（比如 1 小时），Redis 的去重键量就会膨胀 12 倍。

下面是我结合多个 B2B 项目的实测经验整理出来的窗口取舍表：

| 时间窗（±秒） | 覆盖总跨度 | 1000 QPS 下 Redis 键数 | 时钟容错能力 | 推荐场景 |
| --- | --- | --- | --- | --- |
| ±30s | 60s | 约 6 万键 | 弱，需强 NTP 监控 | 内部机房核心交易接口 |
| ±60s | 120s | 约 12 万键 | 较强 | 高敏感资金扣款、发券 |
| ±300s | 600s | 约 60 万键 | 强，兼容普通云主机 | 通用 B2B 开放平台（推荐） |
| ±600s | 1200s | 约 120 万键 | 极强 | 弱网边缘设备、低频回调 |

我的默认工程取值是 **±300 秒（5 分钟）**，同时把 Redis 的 Nonce TTL 设为 **360 秒（6 分钟）**，刻意多留 60 秒缓冲。

为什么要多留这 60 秒？因为节点间总会有毫秒到秒级的时钟差，再加上请求本身在队列里排队的时间，多留 10%～20% 的冗余可以彻底杜绝“边界那一秒恰好过期又被重放”的缝隙。

### 4.2 网关与客户端时钟校准

时间窗校验上线后，我遇到最多的客诉不是重放被拦，而是某个合作方小机房服务器时间快了 8 分钟。为了帮双方快速定位，我约定所有 `401 TIMESTAMP_EXPIRED` 响应都在头里带回 `X-Server-Time`。

服务器本身也要强制接入 NTP 同步（如 `chrony`），并在 Kubernetes 宿主节点层面加一条偏移告警：只要任意节点相对上游 NTP 偏移超过 2 秒就触发预警，超过 10 秒升级通知。

此外，时间窗判断必须使用 `abs(now - ts) > MAX_SKEW`，既要拦掉过去的过期请求，也要拦掉“来自未来”的请求。否则攻击者只要伪造一个明年今日的时间戳，就能提前把请求存下来慢慢重放。

### 4.3 明确可读的错误码响应

安全教科书有时会建议“所有鉴权失败都返回模糊的 401”，但真正做过开放平台运维的人都知道，模糊报错只会让工单群炸锅。合理做法是：对外区分可安全暴露的大类错误码，但绝不回显期待的正确签名或待签串全文。

比如 `TIMESTAMP_EXPIRED` 可以同时返回服务端当前 Unix 时间戳，方便客户一眼发现自己机器时钟跑偏；`SIGNATURE_MISMATCH` 只返回 `request_id`，内部排查时再通过日志核对待签串哈希。

```json
{
  "code": "TIMESTAMP_EXPIRED",
  "message": "request timestamp exceeds allowed window",
  "request_id": "req_01j9k8x7m2p4q6",
  "server_time": 1766651400,
  "max_skew_seconds": 300
}
```

联调阶段我还会给合作方一段纯 Bash 校验脚本，直接用 `openssl` 算签名并故意重发两次，一眼确认第一次 `200`、第二次被拦截返回 `401 NONCE_REPLAYED`。

```bash
#!/usr/bin/env bash
set -euo pipefail
AK="demo_ak"; SK="demo_secret"; URL="https://api.example.com"
PATH_URI="/open/v1/orders"; BODY='{"order_id":"ORD1001"}'
TS=$(date +%s); NONCE=$(openssl rand -hex 12)
BHASH=$(printf '%s' "$BODY" | openssl dgst -sha256 | awk '{print $NF}')
CANON=$(printf "POST\n%s\n\n%s\n%s\n%s" "$PATH_URI" "$TS" "$NONCE" "$BHASH")
SIGN=$(printf '%s' "$CANON" | openssl dgst -sha256 -hmac "$SK" | awk '{print $NF}')
curl -sS -o /dev/null -w "first=%{http_code}\n" -X POST "$URL$PATH_URI" \
  -H "Content-Type: application/json" -H "X-Access-Key: $AK" \
  -H "X-Timestamp: $TS" -H "X-Nonce: $NONCE" -H "X-Signature: $SIGN" -d "$BODY"
```

注意在 macOS 与 Linux 上 `openssl dgst -sha256` 的输出格式略有差异，用 `awk '{print $NF}'` 取最后一列是最稳妥的兼容写法。脚本末尾加上同样的 `curl` 命令再执行一次，就能完成端到端防重放验收。

## 五、Nonce去重与Redis原子防重放

很多团队防重放的漏洞不是没用 Redis，而是用了“先 `GET` 判断是否存在，不存在再 `SET`”的两步写法。在高并发重放或客户端并发重试下，两个相同的请求会在 1 毫秒内同时看到键不存在，双双穿透进业务层。

### 5.1 原子写入防并发穿透

正确的写法必须依靠 Redis 单线程原子命令 `SET key value NX EX ttl`。只有返回值真正确认为 `OK`（在 `redis-py` 里为 `True`）时，才证明当前请求是该时间窗内第一个到达的合法请求。

另一个容易忽略的点是 Nonce 的维度。一定要把 `ak`（访问密钥 ID）和 `nonce` 拼在一起作为键名，避免 A 客户生成的短 Nonce 误伤 B 客户，也顺带防止跨租户猜测对方请求频率。

```python
from fastapi import HTTPException
from redis.asyncio import Redis

NONCE_TTL = 360

async def check_and_store_nonce(rds: Redis, ak: str, nonce: str) -> None:
    if not (16 <= len(nonce) <= 64):
        raise HTTPException(401, "NONCE_FORMAT_INVALID")
    key = f"auth:nonce:{ak}:{nonce}"
    try:
        acquired = await rds.set(key, "1", ex=NONCE_TTL, nx=True)
    except Exception as exc:
        # 核心资金接口 fail-closed，宁可短暂报错也不放过重放风险
        raise HTTPException(503, "REPLAY_GUARD_UNAVAILABLE") from exc
    if not acquired:
        raise HTTPException(401, "NONCE_REPLAYED")
```

我同时限制了 Nonce 长度在 16～64 字符之间，既避免客户端传 `1`、`2` 这种容易撞车的短值，也防止恶意客户端塞进 10KB 的超长 Nonce 字符串消耗 Redis 内存。如果能再加一条正则 `^[A-Za-z0-9_-]{16,64}$`，还能规避特殊分隔符带来的键污染。

### 5.2 键名设计与内存容量估算

上线前做一次容量估算是非常划算的。假设开放平台峰值 1000 QPS，TTL 设为 360 秒，那么同一时刻 Redis 里最多同时存活约 36 万个 Nonce 键。

在 Redis 7 中，每个 `auth:nonce:<ak>:<nonce>`（约 45 字节）加上值 `"1"` 和过期元信息，实测平均占用约 110～130 字节内存。36 万个键总计只需要 **45MB 左右内存**，远比大多数人想象的要轻量。

如果未来业务涨到 1 万 QPS，也只需要给防重放单独拆一个 Redis 实例或使用 HashTag 分片集群，总内存仍不到 500MB，完全不需要为了省内存去上复杂的分布式锁。

### 5.3 Redis故障时的降级抉择

Redis 挂了怎么办，这是评审会上必被问到的问题。不同接口的风险属性完全不同，千万不能拍脑袋给一个全站统一的开关。

| 降级策略 | 安全性 | 可用性 | 适用接口 |
| --- | --- | --- | --- |
| Fail-Closed（直接拒绝 503） | 极高（杜绝重放） | 依赖 Redis 高可用 | 扣款、发券、退款、创建结算单 |
| 本地内存短期兜底 + 告警 | 中（仅保单实例） | 较高 | 中低风险写入、多实例前需粘性路由 |
| Fail-Open（仅保验签与时间窗） | 低（5 分钟内可重放） | 极高 | 幂等查询接口、只读对账拉取 |

我们的做法是把“防重放策略”做成路由级配置项：涉及资金和发券的接口默认 `fail_closed=True`，哪怕短暂返回 503，上游网关也会按指数退避重试；只读查询接口则允许临时降级到“纯验签 + 缩短时间窗至 60 秒”。

另外别忘了，防重放只能拦住“重复的 HTTP 报文”，并不能替代业务层幂等键。客户自己生成的新 `Nonce` + 新时间戳但相同的 `order_id`，仍需靠数据库唯一索引兜底。

## 六、密钥轮换与多租户凭据管理

如果十几个合作方共用一把永不更换的密钥，安全性会迅速退化。下面给出可零停机落地的双密钥轮换与库表设计。

### 6.1 双密钥平滑轮换流程

同一租户支持同时保留一把 `active` 和一把 `grace` 过渡密钥，分四步完成无感切换：

- 生成新密钥 `v2`（`active`），旧密钥 `v1` 设为 `grace` 并设 7 天过期。
- 加密通道交付 `v2`，过渡期内新旧两把密钥均可通过验签。
- 观察 `metric_hmac_key_usage{key_version="v1"}`，连续 24 小时归零后确认切换完成。
- 将 `v1` 置为 `revoked` 并留存审计日志。

### 6.2 密钥表结构与权限隔离

数据库严禁明文存 `secret_key`，应使用 KMS 或 AES-256-GCM 信封加密后落库。

```sql
CREATE TABLE api_client_credentials (
    id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    access_key VARCHAR(48) NOT NULL,
    tenant_id BIGINT UNSIGNED NOT NULL,
    key_version SMALLINT UNSIGNED NOT NULL DEFAULT 1,
    secret_encrypted VARBINARY(256) NOT NULL,
    kms_key_id VARCHAR(64) NOT NULL,
    status ENUM('active', 'grace', 'revoked') NOT NULL DEFAULT 'active',
    allowed_cidrs JSON NULL,
    expires_at DATETIME NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uk_ak_ver (access_key, key_version),
    KEY idx_tenant_status (tenant_id, status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

为了避免每次请求都查 MySQL，我会在应用进程内做一层 30 秒 TTL 的本地 LRU 缓存（缓存解密后的短期明文与状态）。同时在 Redis 发布一条 Pub/Sub 失效消息，一旦后台点击“吊销密钥”，所有 FastAPI Worker 在 1 秒内就能刷新缓存。

表里的 `allowed_cidrs` 字段是给高安全客户准备的第二道防线：对于机房出口固定的企业，即使签名密钥意外泄露，来自未知 IP 段的请求依然会被直接拒绝。

### 6.3 泄露后的分钟级应急止血

当某个合作方紧急通知“密钥可能被提交到公开 Git 仓库”时，不要等对方改完代码再行动。我的 SOP 是三分钟内完成三件事：先在后台把该 `key_version` 设为 `revoked` 并触发缓存广播；再按 `access_key` 拉取近 72 小时的异常 IP 与调用峰值；最后签发全新密钥并通过双人审批走加密工单重新交付。

## 七、压测开销评估与可观测性告警

加了一整套签名校验和 Redis 原子写之后，接口到底慢了多少？我在 4 核 8G 容器的 FastAPI 实例（4 个 Uvicorn worker）上用 1000 QPS 做过对比压测，数据非常令人安心。

### 7.1 签名链路的耗时拆解

对 1KB 左右的 JSON 请求体，整套链路新增的平均延迟不到 1.5 毫秒，其中纯计算开销几乎可以忽略不计：

- 读取与 SHA-256 计算 1KB 请求体耗时约 `0.02 ms`。
- 拼接待签串与 HMAC-SHA256 计算耗时约 `0.03 ms`。
- 本地 LRU 缓存读取租户密钥耗时 `< 0.01 ms`。
- 同机房 Redis `SET NX EX` 网络往返耗时约 `0.6 ~ 1.1 ms`。

真正容易拖慢接口的，只有两个反模式：一是每次请求都同步查数据库拿密钥，二是把 Redis 放在跨可用区公网链路上。把缓存和同 AZ 内网连好，签名校验几乎不会成为业务瓶颈。

### 7.2 关键指标与日志脱敏规范

可观测性我暴露了三个 Prometheus 指标：`hmac_auth_total{result, ak}`、`hmac_auth_duration_seconds` 与 `hmac_nonce_redis_errors_total`。

失败日志严禁输出完整 `secret_key`、`X-Signature` 原文和敏感请求体，只记录 `request_id`、`access_key`、`path`、`client_ip`、错误码和前 8 位待签串哈希。

### 7.3 异常重放的告警阈值配置

上线后我配置了三条最实用的告警规则：

- 单 `ak` 5 分钟内 `NONCE_REPLAYED` 超 20 次：重试没换 Nonce，或正在遭受重放探测。
- 单 `ak` 5 分钟内 `TIMESTAMP_EXPIRED` 占比超 5%：多半是对方 NTP 同步异常。
- 全局 `SIGNATURE_MISMATCH` 1 分钟突增超 100 次：排查网关升级或发版兼容性。

这三条规则覆盖了我们一年内遇到的全部签名故障，平均定位耗时压缩到两分钟以内。

## 八、六个高频坑与上线前检查清单

下面汇总团队真实踩过的六个高频坑，并附一份可直接用于评审的上线核对清单。

### 8.1 生产踩过的六个高频坑

| 坑号 | 典型现象 | 真实根因 | 正确修复方案 |
| --- | --- | --- | --- |
| 1 | 中文参数偶发验签失败 | 两端各自 `json.dumps` 格式漂移 | 统一对 `raw_body` 原始字节流做 SHA-256 |
| 2 | 签名头到后端全部为空 | 头名含下划线，被 Nginx 默认吞掉 | 统一改为连字符如 `X-Access-Key` |
| 3 | 高并发重复请求穿透去重 | 先 `GET` 再 `SET` 存在竞态窗口 | 改用 Redis 原子命令 `SET NX EX 360` |
| 4 | 垃圾签名打满 Redis 内存 | 先写 Nonce 后才比对签名 | 调整顺序为：时间窗→验签→写 Redis |
| 5 | 轮换密钥瞬间出现 401 抖动 | 密钥表仅支持单列 `secret` | 增加 `key_version` 与 `grace` 双密钥期 |
| 6 | 某客户机凌晨大片报过期 | 时钟漂移或漏写 `abs()` 校验未来时间 | 强制 NTP 同步，错误头带 `X-Server-Time` |

### 8.2 上线前逐项核对清单

| 检查项 | 验收标准 | 验证方式 |
| --- | --- | --- |
| 原始字节摘要 | 含中文、空格、空体与向量一致 | 跑通跨语言测试向量 |
| 恒定时间比对 | 代码无 `==`/`!=` 比较签名 | 审查搜索 `compare_digest` |
| 校验执行顺序 | 头→时间窗→密钥→验签→Nonce | 伪造签名压测确认 Redis 零新增 |
| 时间窗与 TTL | `MAX_SKEW=300s`，TTL `360s` | 测 `-301s`/`+301s` 均返回 401 |
| 原子防重放 | 同报文并发 50 次仅 1 次成功 | 脚本并发回放验收 |
| Redis 故障策略 | 核心写接口 `503` fail-closed | 预发阻断 Redis 演练 |
| 密钥安全存储 | 信封加密落库，日志零明文 | 抽检表字段与错误日志 |
| 业务幂等兜底 | 换 Nonce 同单号也不重复入账 | 验证数据库唯一索引 |
| 双密钥轮换 | 过渡期零 401，吊销 1s 生效 | 预发演练四步轮换 SOP |

把这套规范跑顺后，哪怕抓包文件流到外部，在时间窗、一次性 Nonce 与业务幂等的三重防护下，攻击者也很难占到便宜。
