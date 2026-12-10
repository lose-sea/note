# FastAPI JWT 鉴权实战：访问令牌、刷新令牌与吊销

> 凌晨两点的应急电话：风控系统被一个境外 IP 拉走 4.2 万条订单。溯源结果令人窒息——泄露的只是一段躺在 `localStorage` 里的 JWT，它带着 30 天有效期和 `admin:write` 权限；团队唯一的止损手段是让用户改密码，而改完之后那枚令牌依旧畅通无阻。JWT 从来不是"加密过的 session"，它在签发那一刻就脱离了服务端掌控。这篇文章要做的，是把掌控权一节一节拿回来。

## 一、单令牌方案的三处致命裂缝

大多数项目的第一版鉴权都长一个样：登录成功签发一枚 30 天有效的 JWT，前端丢进 `localStorage`，之后每个请求塞进 `Authorization` 头。

它能跑通，也能上线，但它把三个风险永久固化在架构里了。

第一处裂缝是**不可撤销**。JWT 是自包含的（self-contained），服务端只验签名、不查库。这意味着签发之后的 30 天里，这串字符就是一张无记名支票，谁拿到都能用，而且你没有任何办法让它提前作废。

第二处裂缝是**身份变更不生效**。用户改了密码、被降权、被停用、甚至已经离职，令牌里的 `sub` 和 `scope` 依然是签发那一刻的快照。除非你额外查库补齐，否则所有拦截逻辑形同虚设。

第三处裂缝是**暴露面过大**。`localStorage` 对任意同源脚本可读，一个第三方 CDN 被投毒就能批量收割；令牌还会意外出现在访问日志、APM 上报体、甚至跨域 `Referer` 头里。

更麻烦的是，这三处裂缝会互相放大：令牌泄露后无法撤销，只能等它自然过期；而为了让用户体验不那么差，你又会把有效期越调越长。

> 结论很直白：单令牌方案的经济学是「用一个长期凭证换取登录体验」，代价是泄露后的失控窗口等于有效期长度。

## 二、双令牌模型的职责边界

正确的解法不是"把令牌做短"，而是把长期凭证和短期凭证拆开，让它们各自承担完全不同的职责。

**access token（访问令牌）**：TTL 15 分钟，随每个业务请求发送，服务端只验签名不查库，追求零额外延迟。它允许短暂失控——15 分钟内即使泄露，损失也有上限。

**refresh token（刷新令牌）**：TTL 7～30 天，只在 `/auth/refresh` 一个端点使用，必须查 Redis 或数据库校验，追求可控、可撤销、可审计。

最关键的约束是：**refresh token 绝不能当 access token 用**。用 `typ` 声明或独立的签名密钥把两者隔离开，否则攻击者拿着长期令牌直接调业务接口，分层就白做了。

另一个容易被忽略的细节是，两枚令牌要用不同的密钥签名。access 用非对称密钥便于多方验证，refresh 用独立的对称密钥、只保存在鉴权服务内部，泄露面天然更小。

```python
import time, uuid
from jwt import encode

def issue(user, cfg):
    now = int(time.time())
    base = {"sub": str(user.id), "tenant": user.tenant_id,
            "ver": user.token_version, "iat": now, "iss": cfg.issuer}
    access = encode(
        {**base, "typ": "access", "aud": cfg.audience,
         "exp": now + 900, "jti": str(uuid.uuid4()),
         "scope": " ".join(user.scopes)},
        cfg.private_key, algorithm="RS256", headers={"kid": cfg.kid})
    refresh = encode(
        {**base, "typ": "refresh", "exp": now + 30 * 86400,
         "jti": str(uuid.uuid4()), "fam": str(uuid.uuid4())},
        cfg.refresh_key, algorithm="HS256")
    return access, refresh
```

注意 `fam` 这个字段，它标识一条登录链（token family）。后面做重放检测和"全网下线"时，全靠它把同一串轮换出来的令牌一次性掐断。

## 三、一次登录到登出的完整链路

把时序画出来，比读十段代码都清楚。下图是一次正常登录、一次业务访问、一次刷新轮换，以及刷新令牌被重放时的分叉。

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as Auth API
    participant R as Redis
    C->>A: POST /auth/login (账号 + 密码)
    A->>R: 写入 rt:{jti} -> {sub, fam, ver}
    A-->>C: access(15m, 内存) + refresh(30d, httpOnly Cookie)
    C->>A: GET /orders (Authorization: Bearer access)
    A->>R: 查 bl:jti 黑名单
    A-->>C: 200 业务数据
    C->>A: POST /auth/refresh (Cookie 自动携带)
    A->>R: 原子作废旧 refresh
    alt 旧 refresh 已被使用过
        A->>R: 吊销整个 family
        A-->>C: 401 强制重新登录
    else 正常轮换
        A->>R: 写入新 refresh
        A-->>C: 新 access + 新 refresh
    end
```

链路里有两个不对称设计，值得单独说清楚。

其一，**access 的校验路径没有网络往返**（黑名单查询除外，且可以本地缓存），所以它足够快；而 refresh 的校验路径必然有一次 Redis 往返，因为它必须回答"这枚令牌还活着吗"。

其二，**refresh 是一次性资源**。用过即废弃，换发新的。这个设计把"长期凭证"从一份静态字符串变成了一个需要不断续期的链条，链上任何一环被重复使用都意味着有人拿到了副本。

## 四、JWT 载荷与声明字段设计

载荷设计决定了后面所有吊销、审计、多租户隔离能力的天花板。字段不求多，但每一个都要有明确用途。

| 声明 | 含义 | 必填 | 取值建议 |
| :--- | :--- | :--- | :--- |
| `iss` | 签发方 | 是 | 鉴权服务固定域名，校验时精确匹配 |
| `sub` | 主体标识 | 是 | 用户 ID 字符串，不放用户名或邮箱 |
| `aud` | 受众 | 是 | 具体 API 名，如 `orders-api`，避免令牌跨服务通用 |
| `exp` | 过期时间 | 是 | access 15 分钟，refresh 7～30 天 |
| `iat` | 签发时间 | 是 | 秒级时间戳，用于计算令牌年龄 |
| `jti` | 令牌唯一 ID | 是 | UUIDv4，黑名单与审计日志的主键 |
| `scope` | 授权范围 | 是 | 空格分隔的字符串，与端点声明对齐 |
| `tenant` | 租户标识 | 按需 | 多租户系统必填，用于数据行级隔离 |
| `ver` | 令牌版本 | 推荐 | 与用户表 `token_version` 对齐，实现用户级吊销 |

一个真实可用的 access 载荷大致如下，注意里面没有任何可用于直接展示的个人信息。

```json
{
  "iss": "https://auth.example.com",
  "sub": "10482",
  "aud": "orders-api",
  "exp": 1765411200,
  "iat": 1765410300,
  "jti": "b7c1f0e2-9a44-4d0b-8f2c-1d6a5e3c7b90",
  "typ": "access",
  "scope": "orders:read orders:write",
  "tenant": "t_2381",
  "ver": 7
}
```

`scope` 用空格分隔是 OAuth 的既定约定，不要改成数组或逗号——很多库和网关的默认解析都按空格切。

## 五、别把用户资料塞进载荷

新手最容易犯的错，是把 JWT 当成免查库的缓存，把昵称、头像 URL、手机号、角色列表全塞进去。

这个想法有三个致命后果。

**载荷不是加密的，只是 base64url 编码。** 任何人拿到令牌，`cut -d. -f2 | base64 -d` 就能读出全部内容。把手机号、身份证、邮箱写进去，等于把用户隐私发到了浏览器、日志和代理链路里。

**载荷是陈旧的。** 用户在别处改了昵称，前端却还在从令牌里读旧值，于是出现"设置页显示新名字、右上角显示老名字"的经典 Bug。

**载荷会撑大请求。** Cookie 有 4KB 的硬上限，Header 也会进入每条请求的字节统计。几百字节的角色数组乘以百万级 QPS，就是白送的带宽账单。

正确做法是：令牌里只放**标识 + 授权决策所需的最小集合**，其余信息在鉴权依赖里按 `sub` 查一次带 TTL 的本地缓存。

> 判断标准很简单：如果这个字段会因为业务变更而改变，它就不该进令牌；如果它属于个人身份信息（PII），它更不该进令牌。

## 六、令牌落盘位置与 CSRF 权衡

存哪里，本质是在 XSS 和 CSRF 之间做取舍，没有免费午餐。

| 方案 | access 位置 | refresh 位置 | XSS 风险 | CSRF 风险 | 多标签页 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 全 Header | 内存变量 | 内存 + 重登 | 低 | 无 | 差，刷新即掉线 |
| 混合（推荐） | 内存变量 | httpOnly Cookie | 低 | 需防护 | 好，Cookie 自动续期 |
| 全 Cookie | httpOnly Cookie | httpOnly Cookie | 最低 | 需防护 | 好 |

推荐组合是：access 放内存（或 `sessionStorage`），refresh 放 `httpOnly + Secure + SameSite` 的 Cookie，且 `path` 收窄到 `/auth`。

```python
resp.set_cookie(
    key="rt",
    value=refresh_token,
    max_age=30 * 86400,
    httponly=True,     # JS 读不到，XSS 偷不走
    secure=True,       # 仅 HTTPS 传输
    samesite="strict", # 跨站请求不携带
    path="/auth",      # 只在鉴权端点回传
)
```

`SameSite=Strict` 能挡掉绝大多数 CSRF，但它会让"从邮件点链接跳回来"的首次请求丢失 Cookie。折中方案是 `Lax` 配 `Path=/auth`：业务接口完全不读 Cookie，跨站请求也就无从伪造。

如果 refresh 端点必须接受跨站提交，就再加一层防护：校验 `Origin` 头白名单，或要求自定义请求头（`X-Requested-With`），因为简单表单提交无法携带自定义头。

`path=/auth` 这个细节很多人漏掉。收窄之后，浏览器不会把 refresh 令牌发给业务接口，即使某个接口意外打印了 Cookie，泄露的也只是无关内容。

## 七、刷新令牌的轮换与重放检测

轮换（rotation）是整套方案里最容易被做半截的部分。只"换发新令牌"而不"作废旧令牌"，等于让攻击者和你各持一份，永久共存。

完整做法是三步：消费、判定、重发。

```python
async def rotate(old_rt, redis, cfg):
    data = decode(old_rt, cfg.refresh_key, algorithms=["HS256"])
    jti, fam = data["jti"], data["fam"]
    if not await redis.get(f"rt:{jti}"):
        raise TokenRevoked(jti)
    # SETNX 原子消费：只有第一次能成功
    if not await redis.set(f"rt:{jti}:used", "1", nx=True, ex=cfg.refresh_ttl):
        await redis.sadd("fam:revoked", fam)
        raise TokenReused(fam)
    await redis.delete(f"rt:{jti}")
    return issue_from(data, cfg)   # 新 access + 新 refresh，沿用同一个 fam
```

这里的 `SETNX` 是防并发重放的关键。两个请求同时拿着同一枚 refresh 打进来，只有一个能抢到 key，另一个立刻被判定为重放。

重放一旦命中，处理方式是**吊销整个 family**，而不是只废弃这一枚。原因在于竞速：攻击者拿到副本后先用一次，合法用户再用就失败了；如果只废当前令牌，合法用户被踢下线，攻击者却握着刚换到的新链继续跑。

整族吊销则把双方一起打回登录页，安全侧永远优先于体验侧。

## 八、Redis 黑名单实现即时吊销

有了 15 分钟的短 TTL，撤销的紧迫性已经大幅下降，但"改密码后 15 分钟内旧令牌仍可用"在很多合规场景里依然不可接受。黑名单就是补上这最后一段。

| 方案 | 生效延迟 | 每次请求成本 | 吊销粒度 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| `jti` 黑名单 | 立即 | 1 次 Redis 查（可本地缓存） | 单枚令牌 | 登出、单设备踢出 |
| 用户版本号 | 立即 | 1 次缓存读 | 该用户全部令牌 | 改密码、封号 |
| 短 TTL + 轮换 | 最长一个 TTL | 零 | 链条级 | 所有方案的底座 |
| 会话表 | 立即 | 1 次 DB 查 | 单个会话 | 需要审计与设备列表 |

黑名单的实现要点只有一条：**key 的 TTL 必须等于令牌剩余寿命**。

```python
async def revoke_access(jti, exp, redis):
    ttl = max(1, exp - int(time.time()))
    await redis.setex(f"bl:jti:{jti}", ttl, "1")

async def is_revoked(jti, redis):
    return await redis.exists(f"bl:jti:{jti}") == 1
```

这样黑名单会自然收缩，永远只保留"还没过期但已被撤销"的令牌，内存占用与真实风险成正比，不需要定时清理任务。

### 缓存挂掉的取舍

还有一个必须明确的策略：**Redis 挂了怎么办**。鉴权依赖的可用性直接决定整个 API 的可用性，通常的选择是 `fail-open`——黑名单不可用时放行，接受 15 分钟的风险窗口。

如果业务属于金融、医疗这类零容忍场景，就选 `fail-closed`，但必须配好 Redis 高可用与降级开关，否则一次缓存抖动就是全站 401。

## 九、用户级令牌版本号方案

黑名单解决"单枚令牌"，版本号解决"整个用户"。两者互补，缺一不可。

做法是在用户表加一列 `token_version` 整数，签发时写入 `ver` 声明。校验时比对令牌里的 `ver` 与当前用户版本，不一致即拒绝。

改密码、封号、强制下线时，只需要 `token_version = token_version + 1`，该用户此前签发的所有 access 与 refresh 同时失效，不需要遍历任何 key。

代价是每次请求要多读一次版本号缓存。实践上把它放在进程内的 LRU（TTL 5～10 秒）里，Redis 只作为二级缓存，绝大多数请求连网络往返都省了。

这个方案的边界也要认清：它的粒度是"用户"，无法只踢掉某一台设备。要支持"查看登录设备并单独下线"，就必须引入会话表。

## 十、登出流程与全网设备下线

"登出"在 JWT 体系里不是一个动作，而是三件事的组合，少做一件就会留下残余凭证。

**单设备登出**：删除 Redis 中的 `rt:{jti}`，把当前 access 的 `jti` 写入黑名单，同时让浏览器清除 Cookie（`Max-Age=0`，且 `path`、`domain` 必须与设置时完全一致，否则删不掉）。

**全网设备下线**：`token_version + 1`，再删掉该用户全部的 refresh 记录（按 `user_id` 索引或 `fam` 集合批量删）。前端无论换哪台设备，下一次刷新都会收到 401。

**账号注销**：先做版本号自增与全量清除，再把用户置为软删除状态，最后异步清理审计数据。

这里有个高频 Bug：前端登出只清了内存里的 access，refresh Cookie 还在。用户点"退出登录"后又点浏览器后退，页面竟然还能自动刷新出新令牌。

所以登出接口必须由服务端下发 `Set-Cookie` 覆盖，不能只依赖前端删。

## 十一、签名算法选型与密钥轮换

算法选择不是口味问题，它决定了"谁能签发令牌"这个根本边界。

| 算法 | 密钥形态 | 验证方持有 | 性能 | 适用 |
| :--- | :--- | :--- | :--- | :--- |
| HS256 | 共享密钥 | 密钥（可签发） | 最快 | 单体服务、内部 refresh |
| RS256 | RSA 公私钥 | 公钥 | 中等 | 多服务、对外开放 API |
| ES256 | ECDSA P-256 | 公钥 | 快、签名短 | 移动端、高并发网关 |

HS256 的问题在于对称性：任何持有密钥的服务都能伪造令牌。微服务一多，密钥就会被复制到十几个仓库和 CI 变量里，泄露只是时间问题。

RS256 与 ES256 把签名权和验证权分离，验证方只需要公钥，公钥还能通过 JWKS 端点公开分发。ES256 的签名长度约为 RS256 的三分之一，对移动网络更友好。

轮换的正确姿势是**新旧并存、渐进切换**，而不是"某天凌晨换掉"。

### 轮换的推进节奏

第一步，确认 JWKS 上新旧 `kid` 同时在线：`curl -s https://auth.example.com/.well-known/jwks.json | jq '.keys[] | {kid, alg}'`。

第二步，抽查线上令牌实际用的是哪个 `kid`：把令牌第一段 base64url 解码后读 `kid` 字段，确认新签发的已经切过去。

落地顺序是：先把新密钥发布到 JWKS，把 `active_kid` 切到新键开始签发，但旧公钥继续保留；等过了"最长 access TTL + 时钟偏移缓冲"之后，再把旧公钥摘除。

校验侧必须按 `kid` 选键，并且对未知 `kid` 直接拒绝——否则攻击者伪造一个不存在的 `kid`，某些实现会回退到默认密钥，这就是经典绕过。

## 十二、校验环节的四个经典坑

签名验证通过，不代表令牌可信。下面四个坑，任何一个都能让整套设计归零。

**坑一：`alg: none`。** 攻击者把头部改成 `{"alg":"none"}` 并删掉签名段，早期一些库会"按头部指定算法验证"，于是直接放行。防御方式是**在代码里写死允许的算法列表**，绝不读取令牌头部的 `alg` 作为验证依据。

**坑二：不校验 `aud`。** 系统里同时存在 `orders-api` 和 `admin-api`，两者的令牌都由同一个鉴权服务签发。若不校验受众，普通用户的令牌可以直接拿去调管理接口。

**坑三：不处理时钟偏移。** 多节点部署下时钟差几十毫秒到几秒很常见，`nbf` 或 `iat` 的严格比较会误杀正常请求。统一给 30～60 秒 `leeway`。

**坑四：`exp` 单位混用。** JWT 标准用秒级时间戳，但不少语言默认生成毫秒。把毫秒值写进 `exp`，令牌会"永久有效"，而日志里看不出任何异常。

```python
from jwt import decode, InvalidTokenError, get_unverified_header

def verify(token, cfg, keyring):
    header = get_unverified_header(token)
    if header.get("alg") not in {"RS256"}:      # 白名单，杜绝 alg:none
        raise InvalidTokenError("alg not allowed")
    key = keyring.get(header.get("kid"))
    if key is None:
        raise InvalidTokenError("unknown kid")
    return decode(
        token, key, algorithms=["RS256"],
        audience=cfg.audience, issuer=cfg.issuer, leeway=cfg.leeway,
        options={"require": ["exp", "iat", "sub", "jti", "aud"]},
    )
```

`options={"require": [...]}` 这一行值得养成习惯：它把"缺字段就报错"变成默认行为，而不是靠 `claims.get("exp")` 到处判空。

## 十三、FastAPI 依赖注入与作用域

FastAPI 的 `Depends` 让鉴权可以写成可组合的小块。`OAuth2PasswordBearer` 适合标准 OAuth 流程并自带 Swagger 的授权按钮，但它把令牌来源固定在 `Authorization` 头。

如果你的 access 存在 Cookie 里，或者需要同时支持多种来源，直接用 `HTTPBearer(auto_error=False)` 或自定义依赖更灵活。

下面这段只保留核心逻辑，`Security`、`Depends`、`HTTPException` 与 `HTTPAuthorizationCredentials` 按常规方式从 `fastapi` 导入。

```python
bearer = HTTPBearer(auto_error=False)

async def current_user(cred: HTTPAuthorizationCredentials = Security(bearer),
                       redis=Depends(get_redis), cfg=Depends(get_cfg)):
    if cred is None:
        raise HTTPException(401, "missing token")
    claims = verify(cred.credentials, cfg, get_keyring())
    if await is_revoked(claims["jti"], redis):
        raise HTTPException(401, "token revoked")
    return Principal(id=claims["sub"], scopes=claims["scope"].split(),
                     tenant=claims["tenant"])

def require(*needed):
    async def guard(p: Principal = Depends(current_user)):
        if not set(needed) <= set(p.scopes):
            raise HTTPException(403, "insufficient scope")
        return p
    return guard
```

用起来是 `@router.get("/orders", dependencies=[Depends(require("orders:read"))])`，或者把返回值注入到处理函数里直接拿 `Principal`。

作用域要做**两层收敛**：签发时只给用户实际拥有的权限（最小权限），端点上再声明所需权限。只做前者会漏掉新加的接口，只做后者会让泄漏的令牌拥有全部权限。

还要注意一个细节：`verify` 是同步 CPU 计算，放在 `async def` 依赖里会阻塞事件循环。令牌很小、验签很快，通常可以接受；但在高并发网关上，用 `run_in_threadpool` 包一层更稳妥。

## 十四、SQL 会话表与清理任务

Redis 负责速度，数据库负责审计与"登录设备列表"。两者用同一个 `family_id` 关联，出问题时能对上账。

```sql
CREATE TABLE auth_session (
  id           BIGSERIAL PRIMARY KEY,
  user_id      BIGINT NOT NULL,
  family_id    UUID   NOT NULL,
  refresh_hash CHAR(64) NOT NULL,          -- 存哈希，不存明文
  user_agent   TEXT,
  ip           INET,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  revoked_at   TIMESTAMPTZ
);
CREATE UNIQUE INDEX ux_session_hash ON auth_session (refresh_hash);
CREATE INDEX ix_session_user ON auth_session (user_id) WHERE revoked_at IS NULL;

-- 清理：refresh_ttl(30 天) + 7 天缓冲后分批物理删除
DELETE FROM auth_session
 WHERE id IN (SELECT id FROM auth_session
               WHERE created_at < now() - interval '37 days' LIMIT 5000);
```

表里存 `refresh_hash`（SHA-256）而不是明文，这样即使数据库被拖走，攻击者也无法直接拿去调用刷新接口。

"登录设备列表"页面的数据就来自这张表：按 `user_id` 查未撤销的会话，展示 `user_agent`、`ip`、`created_at`，每行给一个"下线"按钮，本质是把对应 `family_id` 加入吊销集合并软删该行。

清理任务别写成同步全表 `DELETE`，那会长时间持锁。分批删（每批 5000 行、按 `id` 排序）是更安全的做法。

## 十五、配置集中管理与环境隔离

把 TTL、密钥、算法散落在代码和常量里，是密钥轮换做不下去的根本原因。统一收到配置层，让"换密钥"变成改一行 YAML。

```yaml
jwt:
  issuer: https://auth.example.com
  audience: orders-api
  access_ttl: 900
  refresh_ttl: 2592000
  leeway: 30
  active_kid: rsa-2026-12
  keys:
    - kid: rsa-2026-12
      alg: RS256
      private_key: ${JWT_RSA_PRIVATE}   # 只从密钥管理服务注入
      public_key: ${JWT_RSA_PUBLIC}
    - kid: rsa-2026-06
      alg: RS256
      public_key: ${JWT_RSA_PUBLIC_OLD}
revocation:
  redis_url: redis://cache:6379/2
  blacklist_prefix: "bl:jti:"
  fail_mode: closed
```

两个约定：私钥永远走环境变量或密钥管理服务注入，绝不进仓库；`fail_mode` 显式声明，避免"线上到底是放行还是拦截"靠猜。

不同环境用不同密钥，测试环境的私钥泄露不会影响生产。这一点在多人协作的项目里经常被忽略，直到某天有人拿测试令牌打生产。

## 十六、六个高频翻车点与验收清单

把前面所有内容压缩成一张表，这几条是复盘时出现频率最高的。

| 问题 | 典型现象 | 正确做法 |
| :--- | :--- | :--- |
| refresh 不轮换 | 令牌泄露后长期可用 | 每次刷新作废旧令牌，`SETNX` 原子消费 |
| 重放不整族吊销 | 合法用户被踢，攻击者存活 | 命中重放即吊销 `family_id` |
| 黑名单 TTL 过长 | Redis 内存持续膨胀 | TTL = `exp - now`，随令牌自然过期 |
| 未校验 `aud` | 低权限令牌打通高权限服务 | 校验受众 + 每服务独立 `aud` |
| 算法可被头部指定 | `alg: none` 直接放行 | 代码内写死算法白名单 |
| Cookie 未收窄 `path` | 令牌发往全部业务接口 | `path=/auth` + `SameSite` |

上线前的验收清单，建议逐条对照打勾：

- access 与 refresh 用不同密钥签名，`typ` 声明互相拒绝；
- 所有校验路径都显式传入 `algorithms=[...]`，并 `require` 关键声明；
- 时钟偏移 `leeway` 已设置，且所有节点走 NTP 同步；
- 版本号字段已进用户表，改密码与封号时自动自增；
- 登出接口同时清理 Redis、黑名单与 Cookie，`path/domain` 与签发时一致；
- 黑名单的 `fail_mode` 已在配置里显式声明并有监控告警。

## 十七、把撤销能力握在自己手里

JWT 本身没有错，错的是把它当成"签完就不用管"的凭证。

双令牌负责隔离风险窗口，轮换负责让副本失效，黑名单与版本号负责把撤销能力补回来，`kid` 与 JWKS 负责让密钥可以安全演进。

四层机制叠起来，你才真正拥有"随时可以让一枚令牌失效"的能力——而这，恰恰是鉴权系统最核心的东西。
