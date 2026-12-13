# FastAPI 安全认证实战：JWT 与 OAuth2 的权限体系搭建

> 上线第二天凌晨 2:14，告警把我吵醒：一个只读账号带着伪造的 token 顺利调通了 `/admin/orders`，一次性拉走全量订单。
> 签名校验全程绿，密码也没泄露，追查到凌晨六点才找到根因——HS256 密钥硬编码在代码里，被 GitHub 历史捞走了。
> 攻击者自己签了个 role=admin 的 token，用起来比我还顺手。那晚之后，我把认证链路整个重写，本文就是这次重构的完整记录。

两年前我接手这个服务的运维时，认证代码散落在五个文件里，`verify_token` 被复制粘贴了三份，其中两份早就和主逻辑脱节。当时接口量小，问题被掩盖了；等流量涨到日均两百万请求，安全债就集中爆发了。

这篇文章不讲理论框架，只讲我踩过的坑和最终落地的方案：FastAPI 的 OAuth2 密码模式、RS256 签名的双 token 体系、版本号撤销机制，以及一套基于角色的权限校验。每个选择背后都有线上数字和真实事故支撑。

## 一、为什么 JWT 不是银弹

刚进公司时，业务登录态直接存 Redis，每个请求都查一次 key。日活冲到两万时，会话接口的 p99 稳定在 120ms 以上，Redis 单机 CPU 直接飘红。

后来我们把用户身份塞进签名 token，网关层验签后直接透传，查询压力几乎归零，p99 掉到 35ms。但代价很快显现：JWT 一旦签发，服务端没法主动让它失效。

改密码、封账号、强制下线，这些操作在新 token 签发前统统无效。旧 token 只要没过期，就能继续通过所有校验。这不是 bug，是 JWT 的固有性质。

所以选型第一问不是「要不要用 JWT」，而是「能不能接受最长一个有效期的撤回延迟」。我们的答案：接受 15 分钟，但必须配版本号撤销兜底。

选型那天我们做了个快速压测：一万个并发请求，Session 方案 Redis 命中率 96%，但网卡先打满；JWT 方案网关零外部依赖，同样负载只用了五分之一机器。数字摆到桌上，团队当晚就定了 JWT。决策要用数据说话，别凭感觉投票。

| 维度 | Session + Redis | 纯 JWT |
|---|---|---|
| 状态存储 | 服务端内存/Redis | 客户端自带 |
| 主动失效 | 删 key 立即生效 | 需版本号/黑名单 |
| 水平扩展 | 依赖共享存储 | 无状态，天然友好 |
| 单请求开销 | 一次 Redis 读取 | 验签约 0.3ms |
| 泄露影响面 | 换掉 key 即可 | 有效期内任意使用 |

小结一句：无状态网关、多端客户端、读多写少的接口，适合 JWT；需要严格服务端管控的系统，别省掉可撤销层。

还有一点容易被忽略：token 体积。我们曾把用户资料整个塞进 claims，单个 token 涨到 1.2KB，网关日志按请求记录，带宽和存储成本都翻了一倍。把 claims 压到五个字段后降至 380B，日志轮转周期从三天拉回七天，这是零风险的白捡优化。

## 二、搭建 OAuth2 密码模式授权

OAuth2 不是只能给第三方应用用的协议。FastAPI 把它标准化成了内置依赖，密码模式（Password Flow）对第一方客户端最合适：一个登录接口，返回 token，完事。

### 2.1 密码模式的完整流程

先看整条链路。图中我最想强调的是「验证 token 版本」这一步——每个用户一个版本号存 Redis，改密码、踢人、封号都把它加一，旧 token 的 ver 对不上直接拒绝，这就是我们秒级撤销的地基。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as FastAPI 网关
    participant R as 业务服务
    participant D as Redis
    C->>A: POST /auth/login 账号和密码
    A->>A: bcrypt 校验密码
    A->>A: 读取用户版本号 ver
    A-->>C: 返回 access + refresh
    C->>A: GET /admin/orders Bearer
    A->>A: RS256 验签 + exp 校验
    A->>D: 比对 ver 版本号
    D-->>A: 版本匹配
    A->>R: 透传角色与空间
    R-->>C: 200 订单数据
    Note over C,R: access 过期后 15 分钟
    C->>A: POST /auth/refresh 换新令牌
```

流程图里最容易被新手漏掉的是版本比对那一步。纯 JWT 方案做到验签和过期检查就收工了，但封号、改密码、设备踢出几乎是必问需求。版本号方案只要一行 Redis 比较，收益却是整个账号体系的实时管控能力。

### 2.2 安装与基础模型

依赖总共六个包。注意 `python-jose` 必须带 `[cryptography]` 扩展，否则只有 HS256 可用，RS256 一调就报错，这个坑我们踩了整整一个下午。

```bash
pip install "fastapi>=0.110" "uvicorn[standard]" \
    "pydantic>=2.6" "python-jose[cryptography]" \
    "passlib[bcrypt]" "python-multipart" "redis>=5.0"
```

先定义安全层。`OAuth2PasswordBearer` 声明 tokenUrl 后，Swagger 文档会自动渲染「Authorize」按钮，联调时点一下就能填账号密码拿 token，省掉手工拼请求头。

```python
# app/security.py
from pydantic import BaseModel
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(
    tokenUrl="/auth/login", auto_error=False)

class TokenPayload(BaseModel):
    sub: str      # 用户 ID
    role: str     # 角色名
    ver: int      # 令牌版本号
    space: int    # 租户空间 ID
    exp: int      # 过期时间戳
```

`auto_error=False` 是刻意为之：把 401 的文案统一收敛到业务异常里，而不是让框架抛裸错误。模板先放着，后面 get_current_user 里会逐字段校验。

### 2.3 登录接口与防爆破

登录是唯一的密码暴露点，限流必须做在网关上。我们用 Nginx 层每 IP 每 5 秒最多 5 次尝试，超过直接 429；账号维度每 15 分钟 30 次，触发后锁定 15 分钟。双维度配合，堵住单 IP 换账号和单账号挂代理两条路。

bcrypt rounds 我们取 12：单核约 80ms，登录高峰单机 200 QPS 时 CPU 还能承受。轮数太低撞库太快，太高又拖垮登录链路，12 是压测出来的平衡点。

返回错误要统一口径：用户不存在、密码错误、账号锁定，一律返回「账号或密码错误」，别给攻击者做用户枚举的免费字典。

## 三、JWT 签发与密钥管理策略

签名算法我们最终选了 RS256 而不是 HS256。HS256 用同一个密钥加密和验签，密钥一旦泄露，攻击者可以签发任意身份的 token；RS256 私钥签名、公钥验签，就算公钥被全网公开，也签不出一个合法 token。

### 3.1 常用 Claims 设计

Claims 只放身份线索，不放任何敏感数据。我们固定五个字段，多一个都不加，因为 token 尺寸直接影响每个请求的头开销。

| 字段 | 含义 | 示例 | 说明 |
|---|---|---|---|
| sub | 用户 ID | 10086 | 保持纯 ID，别带前缀 |
| role | 角色 | editor | 后端是唯一真源 |
| ver | 版本号 | 7 | 撤销检查的关键 |
| space | 空间 ID | 3 | 多租户隔离依据 |
| exp | 过期时间 | 1736419300 | 必须存在并校验 |

当初我图省事，把 `user:10086` 整个塞进 sub，结果每个接口都要多做一次解析。出了事故后统一改回纯 ID，几十个调用点全部回归，算是血的教训。

### 3.2 密钥生成与轮换

密钥用 openssl 生成，本地、测试、预发、生产各一套，线上私钥进 KMS，应用启动时从密钥机读一次，绝不下落到代码仓库。

```bash
mkdir -p keys && chmod 700 keys
openssl genrsa -out keys/private.pem 2048
openssl rsa -in keys/private.pem -pubout \
    -out keys/public.pem
openssl rsa -in keys/private.pem -check
```

轮换策略：header 里带 kid 标识密钥版本，新密钥上线后保留旧密钥 24 小时。老 token 用旧公钥验，新 token 用新公钥验，全部过期后删旧文件，整个过程用户无感。

### 3.3 签发双 token

签发逻辑封装在 tokens.py。access token 有效期 15 分钟，refresh token 7 天。refresh 里只放 sub 和 jti，不放角色——角色以数据库为准，每次刷新顺带更新，成本最低。

```python
# app/tokens.py
import jwt
from datetime import datetime

ALGO = "RS256"
PRIVATE_KEY = open("keys/private.pem").read()
PUBLIC_KEY = open("keys/public.pem").read()

def create_token(payload: dict, ttl_sec: int) -> str:
    exp = int(datetime.now().timestamp()) + ttl_sec
    return jwt.encode({**payload, "exp": exp},
                      PRIVATE_KEY, algorithm=ALGO)

def issue_pair(uid, role, space, ver):
    access = create_token({"sub": uid, "role": role,
        "space": space, "ver": ver}, 900)
    refresh = create_token({"sub": uid, "typ": "refresh",
        "jid": new_jti()}, 604800)
    return TokenPair(access_token=access,
                     refresh_token=refresh)
```

用 jwt.io 解码后长这样，五个字段一个不多：

```json
{
  "header": { "alg": "RS256", "kid": "rsa-2026q4" },
  "payload": {
    "sub": "10086",
    "role": "editor",
    "ver": 7,
    "space": 3,
    "typ": "access",
    "iat": 1736418400,
    "exp": 1736419300
  }
}
```

### 3.4 时钟偏移与轮换窗口

签发时间靠服务器时钟，分布式部署下节点时差超过 30 秒就会偶尔误报过期。我们统一走 NTP，并在验签时允许 30 秒的 leeway，双保险。

轮换别一次性切完：新密钥上线后，header 里 kid 指哪个密钥就用哪个验签，旧公钥保留 24 小时。老 token 陆续过期后旧文件自然退役，全程用户无感，也不会出现「一半请求验签失败」的灰度事故。

## 四、中间件校验与用户上下文

FastAPI 和 Flask、Django 最大的不同：校验不在中间件里做，而在依赖注入里做。中间件只能看到原始请求，依赖才能把解析好的用户对象干干净净传进业务函数。

```python
from fastapi import Depends, HTTPException
from fastapi.security import HTTPBearer

bearer = HTTPBearer(auto_error=False)

async def get_current_user(cred=Depends(bearer)):
    if cred is None:
        raise HTTPException(401, "缺少令牌")
    try:
        payload = jwt.decode(cred.credentials,
            PUBLIC_KEY, algorithms=[ALGO],
            options={"require": ["exp"]})
    except jwt.ExpiredSignatureError:
        raise HTTPException(401, "令牌已过期")
    except jwt.InvalidTokenError:
        raise HTTPException(401, "令牌非法")
    user = await get_user(payload["sub"])
    if not user:
        raise HTTPException(401, "用户不存在")
    ver = await get_ver(user.id)
    if payload["ver"] != ver:
        raise HTTPException(401, "令牌已撤销")
    user.claims = payload
    return user
```

两处细节必须强调：`options={"require": ["exp"]}` 强制要求 exp 字段，防的是攻击者手工构造不带过期时间的 token；版本比对放在验签之后，任何一步不过都统一返回 401，不向外界暴露内部细节。

用户对象用依赖返回值传递，而不是塞进 `request.state`。好处是类型提示完整、单测能直接 mock，业务函数里写一行 `user: User = Depends(get_current_user)` 就能拿到身份，谁也不会漏调校验。

对比中间件方案：中间件里解析 token，业务函数拿不到类型化对象，只能从 request.state 取，拼写错误到运行期才暴露；依赖注入在函数签名里就写好类型，IDE 与静态检查提前兜底。另一个红利是缓存：无参依赖默认带 lru_cache，同一请求多次依赖用户只会解析一次，压测中网关 CPU 节省约 15%。

日志脱敏也要同步做：token 和密码一旦被打进日志，等于把密钥挂在门口。我们在日志过滤器里统一替换 Authorization 头，上线三个月，还没有一条含 token 的日志落盘。

## 五、基于角色的细粒度权限控制

### 5.1 角色权限矩阵

三个角色排成等级：viewer 只读、editor 读写、admin 全量管理。用等级位比较代替 if 嵌套，以后新增角色只改一行数组。

| 能力 | viewer | editor | admin |
|---|---|---|---|
| 查看数据 | 允许 | 允许 | 允许 |
| 修改数据 | 拒绝 | 允许 | 允许 |
| 删除数据 | 拒绝 | 拒绝 | 允许 |
| 管理成员 | 拒绝 | 拒绝 | 允许 |
| 导出报表 | 拒绝 | 允许 | 允许 |

对应实现：工厂函数 require_roles 返回一个依赖。函数签名第一眼有点绕，但每个接口只有一行调用，比到处复制粘贴权限判断干净一个量级。

```python
# app/rbac.py
ROLE_ORDER = ["viewer", "editor", "admin"]

def require_roles(*roles: str):
    need = max(ROLE_ORDER.index(r) for r in roles)

    async def dep(user: User = Depends(get_current_user)):
        if ROLE_ORDER.index(user.role) < need:
            raise HTTPException(403, "权限不足")
        if user.claims["space"] != user.space_id:
            raise HTTPException(403, "空间越权")
        return user

    return dep

@router.get("/admin/orders")
async def admin_orders(
    user: User = Depends(require_roles("admin"))):
    return await order_repo.by_space(user.space_id)
```

角色之外还有一层数据权限：多租户场景下，space_id 同时写进 token 和数据库，查询永远按 user.space_id 过滤。角色回答「能不能」，空间回答「能看到谁的」，两层都过才放行。

权限矩阵上线后我们做过一次全员权限盘点：扫出四十多个账号挂着最高权限，其中三分之一是离职同事的遗留。权限要最小化，越级操作全部走申请流程，半年后高危账号归零。

建议把权限判断统一收敛到依赖里，业务代码不出现任何 if user.role 的散兵游勇。我们当时的验收标准：全仓库 grep role 只应命中权限定义文件本身。做不到就说明有绕过校验的旁路，逐一清理后再合并。

## 六、令牌刷新与主动失效方案

access token 只有 15 分钟，让用户每 15 分钟重登一次显然不现实，所以需要 refresh token。refresh 用独立 jti 标识，Redis 的 SETNX 做一次性消费，用一次即废。

### 6.1 刷新轮换的原子性

关键在并发：两个请求同时带着同一个 refresh 来刷新，必须只有一个成功。Redis SETNX 带过期时间，天然原子，抢到的人拿新 token，抢不到的直接整族吊销——宁可让正常用户重登一次，也不能给攻击者留「双 token 并发」的空子。

```python
# app/routers/auth.py
@router.post("/refresh", response_model=TokenPair)
async def refresh(body: RefreshIn):
    payload = jwt.decode(body.refresh_token, PUBLIC_KEY,
                         algorithms=[ALGO])
    if payload.get("typ") != "refresh":
        raise HTTPException(401, "令牌类型不符")
    ok = await redis.set(
        f"used:{payload['jid']}", "1",
        nx=True, ex=604800)
    if not ok:                      # 重放 = 盗用
        await ver_repo.incr(payload["sub"])
        raise HTTPException(401, "检测到重放,已吊销")
    user = await user_repo.get(payload["sub"])
    return issue_pair(user.id, user.role, user.space_id,
                      await ver_repo.get(user.id))
```

### 6.2 双 token 的分工

| 维度 | access token | refresh token |
|---|---|---|
| 有效期 | 15 分钟 | 7 天 |
| 存放位置 | 内存变量 | HttpOnly Cookie |
| 携带方式 | Authorization 头 | 仅同源请求 |
| 失效机制 | 过期或版本号 | 过期或 jti 消费 |
| 泄露后果 | 短窗口可用 | 可轮换新 access |

refresh 必须存 HttpOnly Cookie：跨域脚本读不到，XSS 拿不走，再套一层 SameSite=Strict 兜住 CSRF，前端 JavaScript 全程摸不到它。

### 6.3 静默刷新与重放体验

前端收到 401 后不直接踢人，而是先带 refresh token 静默换新，换成功就重放原请求，失败才引导重新登录。这层封装把 15 分钟过期对用户的打扰降到零。

重放检测是全链路最见效的一行：refresh token 用一次就废。攻击者刚用完 refresh，真正的用户再刷新就被整族吊销、立刻重登。虽然多一次登录，换来的是「泄露的 refresh 最多再用一次」的安全边界。

这里还有个细节：access token 存内存、refresh 存 HttpOnly Cookie，两者分离后，即使 XSS 拿到页面控制权也摸不到 refresh，只能偷一次性的 access，15 分钟内必须出手。

## 七、故障复盘与上线安全加固

回到开头的凌晨。完整时间线：02:14 告警触发，02:40 确认不是撞库，密码哈希无异常登录记录，03:50 定位到攻击者 payload 里 role 是 admin 且验签通过，04:30 在 Git 历史里确认密钥泄露。

为什么验签会过？HS256 单密钥，密钥又硬编码在代码里被人从 GitHub 历史捞走。攻击者拿到密钥自己签发 token，role 想写成什么都可以，验签当然全绿。修复分三步：换 RS256 且私钥进 KMS，签发时写入 ver 和 space 并逐项校验，管理接口全部套 require_roles。

修复当天我把所有管理接口的鉴权代码全部拿去跑用例回归，发现还有两个接口漏挂了权限校验，都是早期赶工期拆业务时落下的。这印证了收口到依赖注入的必要性——分散的装饰器记性再好也会漏，统一入口才能保证一处不漏。

| 环节 | 事故前 | 修复后 |
|---|---|---|
| 签名算法 | HS256 单密钥 | RS256 公私分离 |
| 载荷校验 | 只验签名 | 版本号+角色比对 |
| 密钥管理 | 硬编码进仓库 | KMS 存储+轮换 |
| 接口防护 | 管理接口裸奔 | require_roles 全覆盖 |
| 验证手段 | 手工点几个接口 | 越权用例自动化 |

这之后我们立了规矩：任何接口上线前，必须有一条自动化用例模拟「普通用户带 admin 角色 token 访问」，期望返回 403。这条用例后来真的又拦下一次事故，值回票价。

复盘还有个发现：管理接口的鉴权最早是装饰器实现的，挂在路由函数上一旦顺序写错就被绕过。改成 FastAPI 依赖注入后，所有路径强制走同一入口，这类结构性问题从根上消失。建议你也检查一下自己的鉴权是「装饰器」还是「依赖」，前者改起来提心吊胆，后者试错成本低得多。

### 7.1 环境配置模板

安全参数全部走配置文件，代码里不出现魔法数字。access 15 分钟、refresh 7 天、bcrypt 12 轮，调整参数只改 YAML 不动代码。

```yaml
# config/app.yaml
security:
  algorithm: RS256
  access_ttl_sec: 900        # 15 分钟
  refresh_ttl_sec: 604800    # 7 天
  bcrypt_rounds: 12
  kid: "rsa-2026q4"
redis:
  dsn: redis://10.0.0.8:6379/3
  ver_prefix: "tv:"
  used_prefix: "used:"
```

bcrypt rounds=12 是我们压测后的折中：单核约 80ms，登录接口前置限流每 IP 每秒 5 次，破解成本足够高；加到 14 轮，登录高峰期明显变慢，收益不成比例。安全是取舍，不是堆料。

验签性能也不必担心：RS256 每次约 0.3ms，HS256 约 0.1ms，对日均两百万请求的网关差异可以忽略。反倒 token 尺寸要盯，我们把 claims 压到五个字段后，token 从 700B 缩到 380B，省下的带宽更实在。

## 八、六个高频坑与避坑清单

| 坑 | 现象 | 避坑做法 |
|---|---|---|
| 密钥硬编码 | 仓库泄露后任意提权 | KMS+环境变量 |
| 不校验 exp | 永不过期 token 频传 | require exp 选项 |
| sub 带业务前缀 | 解析逻辑遍地复制 | 保持纯 ID |
| 角色信前端 | 改包就能提权 | 后端每次校验 |
| 测试密钥上生产 | 测试 token 也能用 | 环境密钥隔离 |
| refresh 不轮换 | 泄露后 7 天持续有效 | jti+SETNX 消费 |

最后一个坑最容易漏：你以为「刷新就是重新签一个」，其实不做一次性消费的刷新，等于把门禁钥匙复制了七天份。轮换这行代码，是我们事故后加的第一行。

还有一条通用建议：把这六个坑整理成评审检查单，贴进仓库 README，每次代码评审逐条对照。我们两个月内新人的越权类问题下降六成，靠的就是评审前置拦截。

另外提醒一句：别把密钥写进测试代码再复制到生产。我们曾因测试环境用了同一把 1024 位 RSA 密钥，攻击者用现成工具几分钟就分解了公钥倒推私钥。测试、预发、生产三套密钥，任何环境都别共享。

## 九、上线前的安全检查清单

发布前对着这张表过一遍，十分钟，能挡掉九成线上认证事故。

| 检查项 | 验收标准 | 验证方式 |
|---|---|---|
| 密钥隔离 | 生产私钥零仓库泄漏 | 仓库全文扫描 |
| 过期校验 | 无 exp token 返回 401 | 自动化用例 |
| 越权防护 | 普通 token 访问管理接口 403 | 用例回归 |
| 刷新轮换 | 旧 refresh 二次使用即吊销 | 集成测试 |
| 日志脱敏 | 日志无明文 token、密码 | 关键字扫描 |
| 登录限流 | 每 IP 每秒不超过 5 次 | 网关压测 |
| 版本撤销 | 改密码后旧 token 立即失效 | 手工验证 |

清单里有两条可以在 CI 里自动跑：仓库密钥扫描走 gitleaks，越权用例走接口测试流水线。剩下的人工项十分钟内能过完，别再等到凌晨两点让告警帮你检查。

从那次凌晨的告警到现在，这套体系没再出过一次认证类事故。JWT 不神秘，OAuth2 也不复杂，难的是把签名、校验、撤销、权限每一环都做扎实。愿你不用像我一样，非要摔一跤才学得会。