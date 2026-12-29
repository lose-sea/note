# FastAPI 依赖缓存复用实战：use_cache 边界与坑

> 上线新接口时，一个看似普通的订单详情查询在日志里竟然触发了 6 次鉴权查询和 4 次数据库会话创建，P99 从 48ms 飙到 190ms。把依赖缓存统一打开后，接口快了，灰度环境却出现了不同分支共享同一份可变上下文的串号事故。这篇复盘把 FastAPI `Depends(use_cache=...)` 的生效边界、失效场景与替代方案一次讲透。

## 一、一次慢查询背后的依赖风暴

去年大促前，订单详情接口突然大面积超时。链路追踪里单次请求只访问了一个业务数据接口，但数据库 QPS 却翻了四倍，连接池等待队列一度冲到 180 个。

我顺着调用栈排查，发现问题出在依赖树：路由、权限校验、审计装饰和业务服务各自声明了鉴权依赖，写法稍有不同，结果每棵子树都独立执行了一遍。大促流量一上来，重复查询把压测余量全部吃光了。

表面上看，这些依赖都指向同一套逻辑，理应被框架复用。真正运行时却没有发生缓存命中，原因在于依赖包装函数每次注册都会生成新的闭包对象，再加上个别模块显式关闭了缓存。

### 1.1 现场调用链还原

下面是我当时画出的请求依赖链。一个请求进来后，多个子依赖同时解析用户身份，而数据库会话又被不同的服务层重复创建，缓存状态完全没有打通。

```mermaid
flowchart TD
    A[HTTP 请求 /orders/:id] --> B[路由 Depends get_db]
    A --> C[权限 Depends get_current_user]
    A --> D[服务层 Depends load_actor]
    C --> E[解析 Bearer Token]
    E --> F[查询 users 表]
    D --> E
    D --> G[查询角色权限表]
    B --> H[创建 ORM Session]
    F --> I{use_cache 是否命中}
    G --> I
    I -->|命中| J[复用同一结果]
    I -->|未命中| K[重复执行依赖]
```

### 1.2 典型的错误依赖写法

很多项目为了省事，会在依赖内部再创建一层闭包，或者在不同模块里用 `functools.partial` 包装同一个函数。看似都是 `Depends`，但传给框架的可调用对象已经不是同一个。

```python
from fastapi import Depends, FastAPI, Header
from sqlalchemy.ext.asyncio import AsyncSession

app = FastAPI()

async def get_db() -> AsyncSession:
    print("open db session")
    return session_factory()

def make_user_dep(module_name: str):
    async def _get_user(token: str = Header(...), db=Depends(get_db)):
        print("query user from", module_name)
        return await fetch_user(db, token)
    return _get_user

user_dep_auth = make_user_dep("auth")
user_dep_order = make_user_dep("order")
```

上面两个依赖函数名相同、逻辑相同，但每次调用工厂都会产生新的函数对象。框架把它们当成两个不同的依赖节点，于是 `get_db` 和用户查询都会各跑一遍。

修复其实很直接：把公共依赖定义在模块顶层，所有路由只引用同一个函数对象；需要传配置差异时，用显式参数或请求上下文字段区分，而不是靠层层闭包。

## 二、use_cache 的请求级缓存机制

`Depends()` 的 `use_cache` 参数默认值为 `True`。这里的缓存不是 Redis，也不是进程级内存字典，而是挂在单次请求里的 `dependency_cache`。

框架按依赖拓扑顺序求解每个节点，拿到结果后写入本次请求的缓存字典。后面的节点如果用同样的缓存键命中，就直接取回结果，不再进入函数体。

缓存键最核心的部分，是可调用对象本身以及安全作用域等声明信息，并不包含你在路由里随手传入的普通业务参数。理解这一点，后面许多串号、越权和状态污染问题就都有解了。

生命周期也很清晰：请求开始创建缓存，请求结束立即丢弃，不会跨请求、跨线程或跨异步任务共享。但这并不意味着生成器的清理时机就一定安全，稍不注意仍会泄露数据库连接。

### 2.1 同一请求内的复用边界

我整理了一张表，用来区分哪些调用能吃到缓存、哪些一定会重新执行。很多线上“偶发重复查询”对号入座就能找到原因。

| 调用场景 | 是否命中缓存 | 生效范围 | 实际影响 |
| --- | --- | --- | --- |
| 同一路由重复声明同一函数 Depends | 是 | 单请求内 | 函数体只执行一次 |
| 不同路由复用同一 Depends | 否 | 请求结束即清空 | 每个请求各执行一次 |
| 中间件里手动调用与 Depends 各一次 | 否 | 中间件无依赖缓存 | 鉴权与查库重复 |
| 闭包工厂每次生成新函数对象 | 否 | 对象身份不同 | 缓存键不碰撞但重复执行 |
| 某处显式声明 use_cache=False | 否 | 本次声明跳过命中检查 | 强制重新执行并覆盖写入 |

需要说明的是，当同一函数第一次以 `use_cache=True` 求解后，第二次以 `use_cache=False` 声明时，框架会跳过缓存命中检查并重新执行；如果新结果被写回，后续读缓存的分支又会看到新值。这种“半边缓存”最容易让事务状态变得扑朔迷离。

另一个常见误区，是以为在中间件里解析了 Token 并塞进 `request.state`，路由里的 `Depends(get_current_user)` 就能自动省掉查询。实际上中间件不走依赖解析流程，它只是提前把结果挂到了请求对象上。

正确做法要么让中间件只做粗粒度路由白名单和请求 ID 注入，把身份解析统一交给 `Depends`；要么在依赖函数里先检查 `request.state` 是否已有值，命中就跳过查库。二者选其一，不要两头各算一遍。

## 三、三个容易被忽略的失效边界

搞清楚缓存键以后，还要看真实业务里哪三处最容易翻车。它们分别对应生成器清理、安全作用域组合，以及异常短路导致的缓存缺失。

### 3.1 生成器依赖清理边界

数据库会话通常用 `yield` 依赖提供，`use_cache=True` 时同请求里的多个子依赖会拿到同一个 Session 对象。一旦某个子依赖提前执行了 `rollback()`，其他依赖尚未提交的写入会被一并回滚。

```python
from collections.abc import AsyncIterator
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db() -> AsyncIterator[AsyncSession]:
    session = session_factory()
    try:
        yield session
    except Exception:
        await session.rollback()
        raise
    finally:
        await session.close()

async def get_db_readonly() -> AsyncIterator[AsyncSession]:
    async with session_factory() as session:
        yield session
```

我的做法是拆成两套会话：鉴权、配置这类纯读依赖走只读会话 `get_db_readonly`；业务写操作只在路由层或最外层服务声明一次写会话，明确唯一的事务归属。

生成器依赖的 `finally` 里必须包住 `close` 或上下文退出。我遇到过异常路径只写了 `except` 没写 `finally` 的代码，连接回归池子失败，压测十分钟就把连接池耗干。

### 3.2 安全作用域与子类隔离

使用 `Security()` 时，不同 `scopes` 会让同一校验函数形成不同的缓存键。例如 `scopes=["user"]` 和 `scopes=["admin"]` 不会共享结果，这在权限紧耦合场景下是合理的隔离。

但反过来也有坑：如果业务想复用鉴权结果，却在两处传入不一致的 scope 列表，框架会重复校验；如果 scope 里漏掉租户维度，又可能把高权限结果误用到低权限分支。

我的经验是，把“身份是谁”和“具备什么权限”拆开。身份解析依赖只依赖 Token，默认强缓存；权限判定依赖再结合路径资源与用户角色，需要更细粒度时显式加参数或关闭缓存。

### 3.3 异常与短路跳过缓存

依赖抛出 `HTTPException` 时不会被写入缓存。若上层捕获异常后继续尝试下一个分支，原依赖会被重新执行，这在多来源 Token 兼容（内网 Header 与标准 JWT 双通道）里很常见。

如果某个分支还带有副作用，比如写登录审计或刷新 Token，重复执行会造成多写或重复扣减。我的建议是让校验依赖保持纯函数语义，只返回结果或抛异常，所有写操作移到明确的事务边界。

异步后台任务同样没有依赖缓存。很多人在 `BackgroundTasks` 里重新 `await get_current_user(...)`，以为能复用路由里的上下文，结果又打了一次用户表。应当把已经解析好的不可变上下文当作参数传入任务。

## 四、共享状态与租户串号隐秘陷阱

前面讲的是重复查询，下面这个事故更危险：同一请求内多个依赖拿到的是同一个可变对象的引用，后续代码一修改，前面依赖的结论就变了。

灰度时，鉴权依赖返回了一个租户配置字典，既包含 `tenant_id` 又包含配额和开关字段。审计子依赖顺手把字典里的 `quota` 减了 1，结果业务层看到的配额已经变少，账务记录还对不上。

依赖缓存本身不跨请求，但它会让同请求内共享引用的范围扩大。以前两个独立函数各返回一份新字典，大家相安无事；开了缓存后变成了共享引用，隐式耦合瞬间暴露。

### 4.1 不可变上下文原则

我后来定了三条规矩：缓存返回的对象一律不可变；涉及租户、用户、权限的字段必须同时核对绑定关系；任何需要在请求内累计的计数，放到显式请求上下文里由业务层管理。

```sql
-- 按请求核对租户与用户绑定，发现串号立即告警
SELECT r.request_id, r.tenant_id, u.tenant_id AS user_tenant,
       COUNT(*) AS query_cnt
FROM audit_request r
JOIN app_user u ON u.id = r.user_id
WHERE r.created_at >= DATE_SUB(NOW(), INTERVAL 2 HOUR)
  AND r.tenant_id <> u.tenant_id
GROUP BY r.request_id, r.tenant_id, u.tenant_id
HAVING COUNT(*) > 0
LIMIT 20;
```

除了代码层，网关侧也要做字段收敛。外部请求经常能伪造 `X-Tenant-Id`，如果后端只信这个头而不校验 Token 归属，开启缓存反而会让错配结果在整条请求里畅通无阻。

```nginx
server {
    listen 8443 ssl;
    location /api/ {
        proxy_pass http://fastapi_backend:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Request-Id $request_id;
        proxy_set_header X-Tenant-Id $http_x_verified_tenant;
        proxy_set_header X-Internal-User "";
    }
}
```

网关会先验证签名和租户映射，再把可信租户头写入下游；后端 FastAPI 仍然要拿 `x_tenant` 与 Token 内声明的租户做一次强比对，不一致直接返回 403。

## 五、依赖对象与缓存键的正确设计

想要既吃到缓存红利，又不埋状态污染的雷，核心是把请求级共享数据收敛成一个不可变上下文对象。其余依赖只从中读取必要字段，不再各自回查数据库。

### 5.1 用请求上下文对象收口

我通常定义一个冻结的 `RequestContext` 数据类，由唯一的顶层依赖负责解析和校验。网关头、Token、租户映射的交叉校验都在这个依赖里一次完成。

```python
from dataclasses import dataclass
from typing import Annotated
from fastapi import Depends, Header, Request

@dataclass(frozen=True)
class RequestContext:
    request_id: str
    tenant_id: str
    user_id: int
    roles: tuple[str, ...]

async def get_context(
    request: Request,
    x_tenant: str = Header(...),
    x_request_id: str = Header(default="-"),
) -> RequestContext:
    auth = await decode_gateway_token(request)
    if auth.tenant_id != x_tenant:
        raise PermissionError("tenant mismatch")
    return RequestContext(
        request_id=x_request_id,
        tenant_id=x_tenant,
        user_id=auth.user_id,
        roles=tuple(auth.roles),
    )

Ctx = Annotated[RequestContext, Depends(get_context)]
```

业务依赖只接收 `ctx: Ctx`，需要用户详情时读取 `ctx.user_id`，需要角色判断时访问不可变元组。任何修改需求都不会影响同一请求里其他分支看到的上下文。

如果某个场景确实需要按参数区分缓存结果，就不要在同一个函数里隐式读取全局变量。可以把参数直接放进依赖签名，让 FastAPI 把路径参数、查询参数自然纳入求解过程；若需要动态配置，则用依赖工厂并缓存工厂实例本身。

### 5.2 何时显式关闭缓存

`use_cache=False` 不是万能开关，我把它限定在两类依赖：需要每次创建全新实例的短事务会话，以及必须执行一次的副作用记录。其余鉴权、配置、解析类依赖一律保持默认缓存。

也有开发者喜欢用 `@lru_cache` 加速配置加载，但绝不能缓存 `Request`、数据库连接或带用户信息的对象。进程级缓存不会随请求结束释放，轻则内存增长，重则把 A 用户的身份留给 B 用户。

静态只读配置可以用启动钩子预加载，放进应用状态，再通过普通依赖返回引用。配置本身不可变，签名校验失败就拒绝启动，这样比在请求热路径里反复读环境变量更稳定。

## 六、替代缓存的五种方案对比

除了 `Depends` 自带的 `use_cache`，项目里还常常混用 `request.state`、`ContextVar`、`lru_cache` 和 Redis。它们的作用域和隔离性差别很大，混用前最好先对照着看。

| 方案 | 作用域 | 隔离性 | 失效方式 | 适用场景 |
| --- | --- | --- | --- | --- |
| Depends(use_cache=True) | 单请求 | 强，按依赖键复用 | 请求结束自动清 | 鉴权、配置、上下文 |
| request.state | 单请求 | 中，依赖手动写入 | 请求结束自动清 | 中间件到路由传请求 ID |
| ContextVar | 单请求/协程 | 中，需严格 reset | reset 后恢复 | 异步日志链路埋点 |
| lru_cache | 进程常驻 | 弱，实例内全局共享 | 无自动失效 | 静态只读配置、正则编译 |
| Redis 缓存 | 跨请求跨实例 | 中，需按租户拼 Key | TTL 加主动删除 | 热点用户、跨实例共享数据 |

我的判断标准很朴素：只要数据生命周期和请求一致，优先用 `Depends` 缓存；只在中间件与路由之间传一个简单请求 ID 时，用 `request.state` 最顺手；需要跨 worker 共享才上 Redis，并且 Key 必须带上租户和权限指纹。

不要把 `ContextVar` 当依赖缓存替代品。协程并发下稍有不慎就会串值，尤其后台任务继承上下文时，旧请求的租户信息可能被带进新任务。日志链路追踪用它没问题，业务鉴权数据还是老老实实放依赖上下文。

### 6.1 跨实例场景的分层策略

如果接口需要缓存几十毫秒的用户配置，先用 `use_cache` 消除单请求内的重复解析；确认 DB QPS 仍高，再在鉴权依赖外层加 Redis，TTL 设为 30 到 60 秒，并在角色变更时按用户版本号失效。

我压测过一组对比：未缓存时单请求查用户表 5 次，QPS 到 800 就顶满连接池；启用请求级缓存后降到 1 次，QPS 提升到 2100；再叠加 45 秒 Redis 缓存，QPS 达到 3700，P95 从 78ms 降到 19ms。收益不是靠拍脑袋猜出来的。

缓存命中率同样要可观测。我们在依赖包装器里记录了命中与未命中计数，并打点输出耗时；一旦某条路由的未命中数异常上涨，就能第一时间发现是闭包对象变了，还是有人误关了 `use_cache`。

## 七、六个高频坑与避坑实战复盘

经历这次故障后，我把团队近半年踩过的依赖缓存问题汇总成下面六个高频坑。每一个都对应真实线上或压测现场，修复成本从几行代码到一次架构拆分不等。

### 7.1 六个高频坑复盘对比

先看对照表。遇到重复查询、事务诡异回滚或租户串数据时，先按表现找到对应根因，再决定是改依赖声明还是重构事务边界。

| 高频坑 | 典型表现 | 根本原因 | 修复动作 |
| --- | --- | --- | --- |
| 闭包工厂生成新函数 | 同请求重复查用户表 | 每次注册产生不同函数对象 | 公共依赖提到模块顶层，工厂只实例化一次 |
| 多依赖共享写 Session | 一处回滚导致其它写入丢失 | 同请求共享可变事务对象 | 鉴权走只读会话，写事务归路由层独占 |
| 滥用 use_cache=False | 压测时 DB 连接飙升 | 每个分支都重新建连接或鉴权 | 只对副作用与全新实例如实关闭缓存 |
| 安全作用域或租户缺失 | 越权访问或缓存结果串号 | 缓存键未区分租户与权限维度 | 上下文不可变，Token 与租户头强校验 |
| 依赖返回可变 dict | 后续分支拿到被改脏的配置 | 同请求共享同一对象引用 | 返回 frozen dataclass 或只读视图 |
| 生成器异常清理遗漏 | 连接池缓慢耗尽 | 只处理请求异常，未包 finally | try/finally 加 async with 确保归还 |

再补充一点观测经验：不要等用户投诉才发现重复调用。给关键依赖统一加一个轻量装饰器，输出单请求内各依赖的调用次数与耗时，日志里一眼就能看出是否命中缓存。

```json
{
  "event": "dependency_resolve",
  "request_id": "req-7f3a91",
  "route": "GET /orders/{order_id}",
  "depends": [
    {"name": "get_context", "cache_hit": true, "cost_ms": 0.2},
    {"name": "get_db_readonly", "cache_hit": true, "cost_ms": 0.1},
    {"name": "get_order_service", "cache_hit": false, "cost_ms": 4.8}
  ],
  "db_queries": 2,
  "tenant_id": "t-2048",
  "total_ms": 11.4
}
```

### 7.2 回归测试与压测脚本

改动依赖结构后，光靠手测很容易漏掉隐藏分支。我要求每次发布前跑三类验证：依赖调用次数单测、并发压测、以及指标埋点核对。

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. 集成测试：断言单请求内鉴权依赖仅执行一次
pytest tests/test_depends_cache.py -q

# 2. 压测核对 P95 与连接池等待
wrk -t4 -c100 -d30s --latency \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Tenant-Id: t-2048" \
  http://127.0.0.1:8001/orders/1001

# 3. 检查重复调用埋点是否为 0
curl -s http://127.0.0.1:8001/internal/metrics | grep depends_dup_call
```

单测里可以直接构造两个测试路由，用计数器依赖验证同一请求内只加 1；再加一个 `use_cache=False` 的对照路由，验证它确实执行两次。这样升级 FastAPI 版本时也能第一时间发现语义变化。

## 八、上线前检查清单与发布门禁

最后整理成一份发布前核对清单。我把它贴进了合并请求模板，任何涉及依赖、鉴权或事务边界的改动都必须逐项打勾，否则不允许进发布队列。

### 8.1 发布前核对与回滚预案

以下是线上放行前必须确认的八项内容，缺一项就退回修改，尤其是共享对象与事务边界这两条，宁慢勿错。

1. **缓存声明核对**：关键鉴权、配置依赖保持默认 `use_cache=True`，仅副作用依赖显式关闭。
2. **不可变对象核对**：跨依赖传递的上下文使用冻结数据类或不可变元组，禁止返回共享可变字典。
3. **事务边界核对**：ORM Session 只在一个明确层级创建和提交，生成器依赖必须包含 `finally` 关闭逻辑。
4. **租户校验核对**：网关清理外部伪造头，后端对 Token 租户与业务租户执行强一致校验。
5. **中间件分工核对**：中间件只注入请求 ID 与白名单，不重复做身份查询，避免绕过请求级缓存。
6. **压测指标核对**：覆盖 100 并发持续 30 秒，观察 P95、DB QPS、连接池等待数与重复调用计数。
7. **灰度对比核对**：新版本先放 5% 流量，对比旧版本错误率、慢查询和内存增长，10 分钟无异常再扩量。
8. **回滚预案核对**：保留旧镜像与开关，确认 3 分钟内可灰度回滚，并准备好连接池应急扩缩参数。

真正的生产环境跑法同样要顺手核对。多 worker 部署时，请求级依赖缓存只在单个请求内生效，不会跨 worker 共享，因此数据库连接池大小要按 worker 数分别计算。

```dockerfile
FROM python:3.12-slim AS runtime
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FASTAPI_ENV=production
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
EXPOSE 8000
# 每个 worker 独立持有连接池，worker 数与 DB 最大连接数需联动核算
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", \
     "--workers", "4", "--proxy-headers", "--forwarded-allow-ips", "10.0.0.10"]
```

复盘到最后，我最大的体会是：`use_cache` 是 FastAPI 很实用的请求级复用机制，但它解决的是重复计算，不会替你解决状态隔离。把依赖设计成纯函数，把上下文做成不可变值，再配合清晰的连接与监控，缓存才会真正变成稳定收益。

### 8.2 灰度回滚后的复盘要点

那次串号事故回滚后，我们花了两个下午做复盘，发现真正的问题不是开启了缓存，而是上线前只验证了 P95，没有验证单请求内的依赖调用次数和共享对象引用。

复盘第一条结论是把依赖缓存相关改动纳入常规代码评审项：新增或修改 `Depends` 时，评审人必须确认对象身份是否稳定、返回结构是否可变、生成器依赖是否完整清理。

第二条是补了一条离线核对脚本，在单测里直接解析路由依赖树，统计同一路径上重复出现的依赖函数。发现同一函数被重复注册且未命中缓存时，直接让测试失败。

第三条是把租户绑定校验做成不可绕过的底层依赖。无论业务路由如何声明上下文，只要请求携带了租户头，业务层访问数据表前都会经过一次绑定比对，避免再依赖某一条路由自觉检查。

最后我们把回滚时间从 8 分钟压到了 2 分 40 秒：镜像保留上一版本标签，环境变量中预留 `DEPENDS_CACHE_MODE` 开关，发现异常只需切回旧镜像并把缓存模式降为兼容模式即可止血。
