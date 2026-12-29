# FastAPI 多策略认证依赖实战：Token 与 Session 并存

> 同一个 FastAPI 服务，既要给小程序和开放平台校验 JWT，又要给运营后台保留 Cookie Session。
> 我曾把两套逻辑塞进一个中间件，结果 Swagger 调试、权限校验和注销全部互相打架。
> 后来改成依赖注入分层：统一身份模型、两种解析器、一套权限校验。
> 下面记录结构设计、关键代码和上线踩过的坑。

## 一、为什么认证策略一开始就乱了

去年我维护一个订单中台，App 和小程序走 Bearer Token，运营后台走 Cookie Session。最开始图省事，在中间件里判断请求头有没有 Authorization，没有就查 Cookie，两段逻辑挤在同一个函数里。

单看功能没问题，问题出在路由级权限和文档调试上。中间件把所有接口都拦了一遍，公开的 /healthz 也要绕开白名单，Swagger UI 点一次接口就要手工补 Token。

更麻烦的是测试。中间件里直接查库、调 Redis，单元测试只能起完整环境；有的路由需要登录，有的允许匿名，返回 401 还是 403 全靠手写判断。

还有一个隐蔽现象：有的老接口返回字符串 detail，有的返回对象，前端只能按状态码猜错误类型。401 触发重新登录，403 又和业务无权限混在一起，排障时经常要抓包才能确认到底卡在哪一步。

这套系统的接口大概 160 个，其中 30 多个要同时支持两种凭据，20 多个允许匿名但登录后返回额外字段。用依赖注入可以按接口声明策略，不需要在中间件里猜。

| 方案 | 改动范围 | 可测试性 | 权限粒度 | 我的结论 |
|---|---|---|---|---|
| 全局中间件拦截 | 大 | 差 | 路由级 | 适合统一限流，不适合鉴权 |
| 每个路由手写校验 | 小 | 中 | 路由级 | 重复代码多，容易漏校验 |
| 路由级 Depends 组合 | 中 | 好 | 路由与作用域 | 当前项目首选 |
| 全局依赖加白名单 | 中 | 中 | 路由级 | 公开接口一多就难维护 |

我的原则是：中间件只做请求 ID、限流和耗时统计；认证、权限和租户隔离全部进入 FastAPI 依赖。这样每个接口需要什么身份，代码里一眼能看到。

把认证放进依赖还有一个附带好处：类型提示和接口文档直接受益。路由函数签名里声明 Principal 后，Swagger 能展示依赖关系，新人接手时看函数签名就知道这个接口要什么身份，不用翻中间件源码。

## 二、统一凭据抽象与身份模型

两种凭据的解析过程完全不同，但校验通过后，下游只关心三件事：当前请求是谁、带有哪些作用域、属于哪个租户。只要把这层协议定住，后面的路由代码就不用写两套判断。

所以我定义了一个不可变身份对象 Principal，字段包括 user_id、tenant_id、auth_method、scopes、session_id。业务代码不接触 JWT 或 Cookie 原文，也不直接调用认证中心的校验接口。

为什么不用 Pydantic 模型承接身份？因为认证依赖每次请求都会执行，dataclass(frozen=True) 的构造开销更低，也不引入额外校验分支。凭据本身的合法性由解析器保证，身份对象只负责值传递，不再二次校验。

下面这张图是我最终落地的解析顺序：先看有没有 Authorization 头，再决定走 Token 还是 Session，最后统一做作用域与租户检查。

```mermaid
flowchart TD
    A["请求进入路由"] --> B{"存在 Authorization 头?"}
    B -- 是 --> C["TokenBackend 校验 JWT"]
    B -- 否 --> D["SessionBackend 读取 sid"]
    C -- 通过 --> F["得到 Principal"]
    C -- 失败 --> E["返回 401 invalid_token"]
    D -- 通过 --> F
    D -- 无会话 --> G{"路由允许匿名?"}
    G -- 是 --> H["进入业务处理"]
    G -- 否 --> E
    F --> I{"检查 scope 与租户"}
    I -- 通过 --> H
    I -- 不足 --> J["返回 403 或 404"]
```

### 2.1 身份对象与边界

Principal 用 dataclass(frozen=True) 定义，避免依赖处理过程中被路由逻辑改写。auth_method 区分 token 与 session，方便审计和灰度统计。

身份对象只放鉴权必需信息，昵称、头像这类展示字段不查询。需要时用 user_id 再查缓存，避免每次请求多打一次用户表，也避免身份对象越滚越大。

### 2.2 可选与必选依赖

必选依赖用于普通接口，拿不到身份直接抛 401；可选依赖用于允许匿名的接口，拿不到返回 None。两个依赖复用同一套解析逻辑，差别只在是否抛错。

```python
from dataclasses import dataclass
from typing import Protocol
from fastapi import HTTPException, Request

@dataclass(frozen=True)
class Principal:
    user_id: str
    tenant_id: str
    auth_method: str
    scopes: frozenset[str]
    session_id: str | None = None

class AuthBackend(Protocol):
    name: str
    async def authenticate(self, request: Request) -> Principal | None: ...

async def get_current_principal(request: Request) -> Principal:
    for backend in request.app.state.auth_backends:
        identity = await backend.authenticate(request)
        if identity is not None:
            request.state.auth_method = backend.name
            return identity
    raise HTTPException(401, "unauthenticated")
```

这段代码是核心骨架：解析器只负责返回身份或 None，选择哪个解析器由依赖装配决定。异常统一在依赖层抛出，不在每个业务路由里写 try/except。

在应用启动时，我把 TokenBackend 和 SessionBackend 按路由策略装进 `app.state.auth_backends`。需要「任一凭据」的接口共用默认顺序，只认单种凭据的路由单独构造依赖。

这里要留意依赖函数的缓存行为。FastAPI 在同一个请求内对同一个依赖只执行一次，所以 get_current_principal 出现在多个权限依赖里时不会重复解码 JWT；如果有人自己再包一层调用，缓存就会失效，单次请求的解析开销直接翻倍。

还有一个细节是依赖顺序影响错误语义。如果路由同时挂了认证依赖和参数依赖，FastAPI 会先解析参数再解析认证，参数校验失败可能返回 422 而不是 401。我们对需要登录的接口尽量把认证依赖放在最前面声明，减少未登录用户看到内部字段名的机会。

## 三、Token 解析依赖怎么写

Token 走 Authorization: Bearer 头，解析时只取第一个 Bearer，大小写不敏感。请求带多个头或头值格式不对，直接按无效凭据处理，不做容错猜测。

### 3.1 解析 Bearer 头

我见过客户端把 Token 放进 query string，方便复制调试。生产环境我关闭了这条路，因为 URL 会进访问日志和代理日志，等于把凭据落盘。

解析器只认标准头，并且用 hmac.compare_digest 比较固定结构，避免多余分支。解析失败抛 401，响应体统一成 code、message、request_id。

客户端偶尔会一次带多个 Authorization 头，我的处理是直接判为无效凭据，不做挑一个试试的兼容。认证头的解析规则越宽松，后续排查「为什么这个请求通过了」就越困难。

### 3.2 校验签名与声明

JWT 校验包括签名、exp、iss、aud 和 typ。算法固定为 RS256 或 EdDSA，不让 Token 头里的 alg 自行决定，防止经典算法混淆攻击。

我们线上的密钥轮换周期是 90 天，校验时按 kid 去 JWKS 缓存取公钥。缓存 10 分钟、提前 2 分钟刷新，避免每次请求都访问认证中心；时钟偏差容忍 30 秒，防止多实例时间漂移误杀。

```python
async def parse_bearer(request, keys, issuer, audience):
    scheme, _, token = request.headers.get("authorization", "").partition(" ")
    if scheme.lower() != "bearer" or not token:
        return None
    try:
        kid = jwt.get_unverified_header(token).get("kid", "")
        claims = jwt.decode(
            token, await keys.get(kid), algorithms=["RS256"],
            audience=audience, issuer=issuer,
            options={"require": ["sub", "exp", "iat", "jti"]},
        )
    except jwt.PyJWTError as exc:
        raise HTTPException(401, "invalid_token") from exc
    scopes = frozenset(claims.get("scope", "").split())
    return Principal(claims["sub"], claims["tid"], "token", scopes)
```

这里有个取舍：缺 Authorization 头时返回 None，表示该凭据不适用，继续尝试下一种；带了头但校验失败则直接 401，不再回落到 Session。否则错误 Token 会被悄悄降级，排查非常困难。

还有一点，`jwt.decode` 的 `leeway` 要显式设置，默认 0 秒太严格。我设成 30 秒，和配置里的 clock_skew_seconds 保持一致，避免容器时钟轻微漂移导致大面积 401。

密钥缓存也做了降级处理。JWKS 拉取失败时保留旧公钥并记录告警，最多继续使用 10 分钟；如果缓存本身为空且拉取失败，直接返回 503 而不是 401，监控才能区分认证中心故障和用户凭据错误。Token 长度也设了上限，超过 4096 字符直接拒绝，防止超长字符串消耗解析资源。

## 四、Session 依赖与解析顺序控制

Session 解析读取 Cookie，值可以是服务端 Session ID，也可以是签名后的轻量令牌。我们选择服务端 Session，因为后台需要随时踢人，而 JWT 做不到立即失效。

### 4.1 Session 读取与续期

Cookie 名固定为 sid，设置 HttpOnly、Secure、SameSite=Lax，路径根目录。服务端用 Redis 存会话，键为 session:{id}，TTL 30 分钟，每次访问续到 30 分钟。

续期不等每个请求都写 Redis。我在依赖里判断剩余 TTL 小于 20 分钟才续，并用异步任务写入，避免每个请求多一次阻塞往返；同时把会话内容压缩成 JSON，单条控制在 2KB 以内。

Session 的 sid 使用 32 字节随机值并做 Base64URL 编码，不使用自增 ID。每次登录都重新生成，避免会话固定攻击；登出时顺手把旧 sid 写入 60 秒黑名单，覆盖浏览器并发请求尚未结束的时间窗口。

```python
SESSION_TTL = 1800

async def parse_session(request, redis):
    sid = request.cookies.get("sid")
    if not sid:
        return None
    raw = await redis.get(f"session:{sid}")
    if raw is None:
        return None
    data = json.loads(raw)
    ttl = await redis.ttl(f"session:{sid}")
    if 0 < ttl < 1200:
        await redis.expire(f"session:{sid}", SESSION_TTL)
    return Principal(
        user_id=data["uid"], tenant_id=data["tid"],
        auth_method="session", scopes=frozenset(data["scopes"]),
        session_id=sid,
    )
```

### 4.2 两策略优先级

多数接口只接受其中一种，比如 /api/open/* 只认 Token，/admin/* 只认 Session。只有少数聚合接口用「任一凭据」模式，这时优先级固定为 Token 在前、Session 在后。

| 路由分组 | 允许凭据 | 解析顺序 | 失败语义 | 典型用途 |
|---|---|---|---|---|
| /api/open | Token | 仅 Token | 401 invalid_token | 小程序和开放平台 |
| /admin | Session | 仅 Session | 401 session_required | 运营后台 |
| /api/v1 | Token 或 Session | Token → Session | 401 unauthenticated | 聚合数据接口 |
| /public | 匿名或任一 | 任一 | 不抛错 | 首页与分享页 |

顺序写死在配置后，测试可以直接覆盖。不要让请求参数决定解析顺序，那会变成绕过入口；同样，也不要在路由内部根据 Header 再切换策略。

下面这份 YAML 把两套策略、续期阈值和路由白名单固化下来，部署时由配置中心下发，避免测试、预发、生产三套环境各写一份逻辑。

```yaml
auth:
  token:
    enabled: true
    issuer: https://auth.example.com
    audience: order-api
    algorithms: [RS256]
    jwks_ttl_seconds: 600
    clock_skew_seconds: 30
  session:
    enabled: true
    cookie_name: sid
    ttl_seconds: 1800
    renew_threshold_seconds: 1200
    cookie:
      httponly: true
      secure: true
      samesite: lax
  route_policies:
    /api/open: [token]
    /admin: [session]
    /api/v1: [token, session]
```

## 五、权限校验与作用域拆分

认证解决「你是谁」，授权解决「你能做什么」。我见过不少项目把两件事写在一个依赖里，结果每加一个接口就复制一遍判断，最后漏掉某个分支。

### 5.1 作用域与租户

Token 里带 scope 字符串，比如 order:read、order:write；Session 用户权限从后台 RBAC 查询后映射为同一组 scope。业务依赖只检查 scope，不关心凭据类型。

租户隔离放在权限依赖里一并处理。如果路由声明 required_tenant，写操作必须校验 principal.tenant_id 与订单归属一致，查不到就返回 404 而不是 403，减少探测。

租户字段来自可信凭据，不允许从请求体或 query 参数覆盖。如果有人为了调试传了 tenant_id 参数，路由层直接忽略；我们写了一个小测试专门断言参数里的 tenant_id 不影响权限判断。

### 5.2 依赖组合方式

我用 require_scopes("order:read") 返回一个依赖函数，内部调用 get_current_principal，再逐个检查 scope。多个依赖可以叠加，FastAPI 会缓存同一个请求内的依赖结果，不会重复解析。

```python
from fastapi import Depends, HTTPException

def require_scopes(*required: str):
    async def dependency(p: Principal = Depends(get_current_principal)):
        missing = set(required) - p.scopes
        if missing:
            raise HTTPException(403, detail={"missing": sorted(missing)})
        return p
    return dependency

async def require_tenant(
    tenant_id: str, p: Principal = Depends(require_scopes("order:read"))
):
    if p.tenant_id != tenant_id:
        raise HTTPException(404, "resource_not_found")
    return p
```

403 的响应里只返回缺少的 scope 名称，不返回完整权限表；404 用于隐藏跨租户资源。这样权限报错既能帮助前端调试，又不会暴露过多内部结构。

这里有个细节：403 的 detail 如果直接返回完整权限集合，等于把后台菜单结构送给攻击者。我要求所有权限错误只给 missing 列表，且最多保留 5 项。

上线前我还统计过 scope 的真实分布。160 个接口里需要 order:write 的只有 23 个，说明权限粒度还能再收一层。依赖里额外支持 any_of 组合，比如 require_any("report:read", "export:read")，避免给运营账号挂上一堆用不到的写权限。

## 六、登录与注销如何衔接双策略

后台登录成功后，同一个响应既要下发 Refresh Token，也要写 Session Cookie。最省事的做法是在登录路由里分别调用 Token 服务和 Session 服务，再由统一上下文决定。

### 6.1 登录写双凭据

运营后台登录成功后生成两样东西：短效 Access Token 给前端脚本调用内部接口，HttpOnly Session Cookie 负责浏览器会话。两者共用同一个 user_id 和 tenant_id，但不共用过期时间。

Access Token 有效期 15 分钟，Refresh Token 7 天，Session 滑动过期 30 分钟。登出时三样都要失效，否则用户以为已退出，旧 Token 还能继续调接口。

### 6.2 注销与失效链路

Token 注销靠 jti 黑名单，只把未过期的 Access Token 写入 Redis，TTL 等于剩余有效期；Refresh Token 在服务端表里标记 revoked。Session 则直接删 Redis 键并清理 Cookie。

```sql
CREATE TABLE refresh_token (
  jti         VARCHAR(64) PRIMARY KEY,
  user_id     VARCHAR(64) NOT NULL,
  tenant_id   VARCHAR(64) NOT NULL,
  device_id   VARCHAR(128) NOT NULL,
  expires_at  TIMESTAMPTZ NOT NULL,
  revoked_at  TIMESTAMPTZ,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_refresh_user ON refresh_token (user_id, revoked_at);

UPDATE refresh_token SET revoked_at = now()
WHERE jti = :jti AND user_id = :user_id AND revoked_at IS NULL;
```

登录态表只记录定位和吊销需要的字段，不存 Token 明文，也不存完整 IP。设备指纹只保留哈希前缀，方便用户查看登录设备又不收集过多隐私。

Redis 黑名单的键我写成 `jti:{jti}`，值为用户 ID，过期时间取 Token 剩余寿命加 60 秒。校验时只查一次 EXISTS，避免把过期 Token 永久塞在内存里。

刷新 Token 时要校验 device_id 与当前设备一致，旧的 Refresh Token 立即失效。我们遇到过客户端并发刷新导致两次都成功，后来在表上加唯一约束并配合行锁，后到的请求返回 409，前端重试一次即可。

运营后台还需要强制下线功能。实现上直接删 Redis 会话键并把该用户的 Token 版本号加一，校验时比较版本号，旧 Token 全部失效。这个版本号放在用户表里比逐个清 jti 更省内存，也更容易在审计日志里追溯。

## 七、测试与可观测性落地

多策略认证最容易出现的问题是：单测全绿，上线后 Swagger 或某个老接口没带凭据直接 500。我的做法是把依赖覆盖、错误码和日志字段都纳入测试。

### 7.1 测试依赖覆盖

pytest 里用 app.dependency_overrides 把 get_current_principal 替换成固定身份，业务测试不碰真实 Token。认证解析器则单独写契约测试，覆盖过期、签名错误、算法不符、缺 scope、跨租户五种情况。

但只有单测还不够，我加了一组针对真实进程的 smoke 脚本。它启动一个本地实例，依次验证坏 Token、无凭据、后台 Session 和开放接口四种访问，确保中间件、依赖和错误响应串起来没有断层。

契约测试用固定密钥签发的 Token 做样本，不依赖线上认证中心，也不访问真实 Redis。解析器通过接口注入时钟和密钥源，过期和时钟偏移的用例才能稳定复现，不会写成偶尔挂一次的测试。

测试覆盖率不是越高越好。我只要求认证相关的四个模块行覆盖率超过 85%，其余业务路由允许低一些。指标定得过高，团队就会为了凑数字写断言很少的无效测试，反而掩盖真正的边界问题。

```bash
#!/usr/bin/env bash
set -euo pipefail
BASE="http://127.0.0.1:8000"

code=$(curl -s -o /tmp/a.json -w '%{http_code}' \
  -H "Authorization: Bearer bad-token" "$BASE/api/v1/orders")
[ "$code" = "401" ]
jq -e '.detail == "invalid_token"' /tmp/a.json

code=$(curl -s -o /dev/null -w '%{http_code}' "$BASE/api/v1/orders")
[ "$code" = "401" ]

curl -fsS -b "sid=$SID" "$BASE/admin/users" | jq -e '.total >= 0' >/dev/null
curl -fsS -H "Authorization: Bearer $TOKEN" "$BASE/api/open/ping" | jq -e '.ok'
echo "auth smoke passed"
```

### 7.2 监控指标与日志

每个请求记录 auth_method、user_id 哈希、tenant_id、结果状态和耗时。指标里只打解析来源和失败原因，比如 token_expired、session_not_found，方便区分是客户端问题还是密钥问题。

错误响应也做了统一结构，既不暴露堆栈，又能让调用方拿到可定位的 request_id。下面是一个无效 Token 的响应样例，前端根据 auth_hint 决定是否尝试刷新。

```json
{
  "error": {
    "code": "invalid_token",
    "message": "access token 已过期或签名无效",
    "request_id": "req_01J9Z3K7Q2",
    "auth_hint": "retry_with_refresh_token"
  },
  "meta": {
    "auth_method": "token",
    "tenant_id": "t_2048",
    "server_time": "2026-12-28T09:14:32Z"
  }
}
```

| 观测项 | 字段示例 | 用途 | 告警阈值 |
|---|---|---|---|
| 认证失败原因 | invalid_signature | 判断密钥轮换是否出错 | 5 分钟 > 50 次 |
| 凭据来源占比 | auth_method=token | 灰度迁移进度 | 单路由异常波动 > 30% |
| 依赖耗时 | auth_ms | 发现 Redis 或 JWKS 卡顿 | P99 > 150ms |
| 跨租户拒绝 | tenant_mismatch | 探测行为与越权尝试 | 5 分钟 > 20 次 |

这些指标用 Prometheus 计数器实现成本很低，但排查时价值很高。有次 JWKS 缓存未命中导致 P99 从 35 毫秒涨到 800 毫秒，就是依赖耗时指标先报出来的。

我们还在日志里给每个请求打上 request_id，认证失败时把 request_id 返回给前端。用户报障时拿这个 ID 就能串起网关、应用和认证中心三处日志，比翻 IP 和时间点可靠得多。

日志脱敏用统一的 filter 处理，Authorization、Cookie、Set-Cookie 三个键的值只保留前 8 位再加掩码。最初只在异常日志里做脱敏，正常访问日志漏了，评审时才被指出来，后来直接挂在根 logger 上。

日志字段我按统一 schema 输出，至少包含 request_id、user_id_hash、tenant_id、auth_method、status 和 auth_ms。排查某个用户突然被踢下线时，按 user_id_hash 检索就能看到是 Token 过期、Refresh 被吊销还是 Session 键消失。

## 八、六个高频坑与上线检查清单

这套方案在三个服务上跑了半年，最常见的故障不是 JWT 算法写错，而是配置和边界问题。下面六个坑几乎每个新接手的同事都会踩一次。

这些坑里有一半来自「两个策略谁先谁后」没有写清楚，另一半来自注销链路不完整。表里的修复方式都已在代码里固化，后面新加凭据类型时也要按同样思路补测试。

### 8.1 六个高频踩坑复盘

| 坑 | 典型现象 | 根因 | 处理方式 |
|---|---|---|---|
| 错误 Token 回落到 Session | 用户被当成匿名或走了别的身份 | 解析失败返回 None | 有头但无效直接 401 |
| 依赖里重复解析 | 单接口多查 3 次 Redis | 每个权限依赖各自解码 | 用统一 get_current_principal |
| Session 未设置 HttpOnly | 前端脚本能读到 sid | Cookie 参数遗漏 | 强制 HttpOnly、Secure、SameSite |
| 注销只删本地 Cookie | 旧 Token 仍可调用 | 没有黑名单或版本号 | jti 黑名单加 Refresh 吊销 |
| Swagger 无法调试 | 文档页请求全部 401 | 文档路由未区分依赖 | 为 docs 单独配开发凭据 |
| 租户校验返回 403 | 可枚举其他租户资源 | 把不存在与无权混用 | 跨租户统一返回 404 |

关于 Swagger 这个坑要单独说明。我一开始把文档也挂上 Session 依赖，结果本地调试全被拦。后来在开发环境给 /docs 配独立的短期凭据，生产直接关闭文档，比改全局依赖安全。

### 8.2 上线前检查清单

- 公开接口列表核对一遍，确认没有漏配认证依赖。
- Token 算法白名单固定，禁止读取 Token 头里的 alg 字段决定校验方式。
- 缺凭据与凭据无效返回不同错误码，无效凭据不回落到其他策略。
- Session Cookie 开启 HttpOnly、Secure、SameSite，服务端可主动失效。
- 注销同时处理 Access Token、Refresh Token 和 Session，TTL 设置正确。
- 权限依赖返回 403，跨租户访问统一返回 404。
- 依赖覆盖测试通过，覆盖过期、签名错误、缺 scope、跨租户四类用例。
- 生产关闭 Swagger 或加独立网关保护，日志不记录完整 Token 和 Cookie。
- 认证失败原因与依赖耗时接入监控，设置 5 分钟窗口告警。
- 密钥轮换演练至少每季度一次，确认 JWKS 预热和旧密钥下线顺序。
