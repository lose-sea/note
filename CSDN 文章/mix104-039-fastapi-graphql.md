# FastAPI GraphQL 与 REST 共存实战：Strawberry 集成与权限复用

> 去年重构电商工作台时，移动端首页一次首屏渲染需要并发拉取 7 个 REST 接口，弱网下 P99 直接飙到 680ms。
> 我们尝试直接用 GraphQL 替换整套接口，结果两天内就撞上权限逻辑分叉、OpenAPI 契约失真和嵌套查询 N+1 暴雷。
> 最终落地的是 FastAPI 下 REST 与 Strawberry GraphQL 双轨共存方案，P99 降到 195ms，核心鉴权与业务代码零重复。

## 一、何时引入双协议而非推翻重来

很多团队在听到“前端字段多、接口太碎”时，第一反应是把已有 REST 全部重写成 GraphQL。我在两家公司踩过类似的坑，最后都发现**增量共存**比推翻重来稳得多。

REST 在资源缓存、文件上传、Webhook 回调和第三方开放平台接入上依然有不可替代的优势。GraphQL 的强项在于多实体聚合查询和端到端按需取数。

判断标准其实很朴素：如果某个客户端页面同时依赖三个以上微服务实体，且不同端需要的字段集合差异巨大，就值得切入 GraphQL；反之，对单表增删改查和强缓存接口，老老实实保留 REST 反而开发效率更高。

### 1.1 聚合接口的真实瓶颈

我们当时的核心痛点非常具体。移动端订单详情页同时依赖订单主表、物流轨迹、售后状态、优惠明细和客服工单五个领域模块。

后端原本提供 5 个独立 REST 接口，前端首屏发 5 次请求，弱网 RTT 叠加后等待时间超过 500ms。如果为了这一个页面新写一个 `/v1/orders/{id}/aggregate` 接口，下个月运营后台又会要另一个字段组合，BFF 层迅速膨胀成“意大利面接口”。

此外，部分老旧桌面端只用了订单对象 35 个字段里的 8 个，却每次都拉取完整的 24KB JSON 载荷。带宽浪费不算，序列化与反序列化在高峰期吃掉了服务 18% 的 CPU。

### 1.2 三种架构演进方案对比

立项前我们拉上前端、后端和网关同事做了一轮定量对比。核心评估维度包括改造成本、权限复用难度、缓存友好度以及线上排障复杂度。

| 评估维度 | 纯 REST BFF 聚合 | 全量迁移 GraphQL | REST 与 GraphQL 共存 |
| --- | --- | --- | --- |
| 存量接口改造量 | 新增大量聚合路由 | 需重写全部 42 个接口 | 零侵入，仅新增聚合入口 |
| 鉴权与权限复用 | 直接复用 `Depends` | 易出现两套鉴权分叉 | 抽象核心函数，双端共用 |
| HTTP 与 CDN 缓存 | 原生支持 GET/ETag | 默认 POST 难走 CDN | 查询走 GraphQL，静态读走 REST |
| 文件上传与回调 | 原生支持 multipart | 协议笨重，兼容差 | 保留 REST，不强塞 GraphQL |
| 团队学习与排障 | 曲线平缓 | 全员重学 Schema 与排查 | 按场景切流量，灰度风险低 |

结论很明确：保留现有的 42 个 REST 接口继续承担写操作、导出、文件和外部对接，仅在读多写少、跨实体聚合明显的场景引入 Strawberry GraphQL。这样既保住了存量契约稳定，又能把前端聚合请求压成一次往返。

## 二、双协议挂载与请求上下文共享

在 FastAPI 里挂载 Strawberry 并不难，难的是**让两条路由共享同一套生命周期、数据库会话和用户上下文**。如果各写一套连接获取和异常捕获，维护两个月后必然失控。

下面这张图展示了我们线上实际落地的请求流转拓扑，Nginx 网关按前缀分流，FastAPI 内部在 Service 层完成收敛。

```mermaid
flowchart LR
    C[Web/App 客户端] --> N[Nginx 网关]
    N -->|/api/v1/*| R[REST 路由层]
    N -->|/graphql| G[Strawberry GraphQLRouter]
    R --> A[统一鉴权与上下文]
    G --> A
    A --> S[Domain Service 层]
    G --> D[请求级 DataLoader]
    D --> S
    S --> DB[(MySQL / Redis)]
```

### 2.1 挂载路径与路由隔离

我们把所有 REST 接口继续留在 `/api/v1` 前缀下，将 GraphQL 独立挂载在 `/graphql`，并把 Playground（GraphiQL）开关绑定到环境变量，确保生产环境默认关闭。

这样做还有一个好处：网关层可以针对 `/graphql` 和 `/api/v1` 独立配置请求体上限、超时时间和限流阈值。比如 GraphQL 允许单次 POST JSON 载荷上限 128KB，而 REST 上传接口依然保持 20MB。

```python
from fastapi import Depends, FastAPI, Request
from strawberry.fastapi import GraphQLRouter
from app.core.auth import CurrentUser, get_optional_user
from app.core.db import get_async_session
from app.graphql.loaders import build_loaders
from app.graphql.schema import schema

async def get_graphql_context(
    request: Request,
    session=Depends(get_async_session),
    user: CurrentUser | None = Depends(get_optional_user),
) -> dict:
    return {
        "request": request,
        "session": session,
        "user": user,
        "loaders": build_loaders(session),
    }

app = FastAPI()
gql_router = GraphQLRouter(
    schema, context_getter=get_graphql_context, graphiql=False
)
app.include_router(gql_router, prefix="/graphql")
```

### 2.2 统一上下文注入模式

注意看 `get_graphql_context` 里依然使用了 FastAPI 原生的 `Depends`。Strawberry 的 `GraphQLRouter` 天生兼容 FastAPI 依赖注入机制，这意味着数据库连接池生命周期、事务提交与回滚、以及请求结束后的连接释放都和 REST 完全一致。

我特别建议把 `user` 设为 `get_optional_user`（可空），而不是在路由入口直接强制 401。因为 GraphQL 允许一个查询同时包含公开的商品基础信息和需要登录的会员折扣信息，把鉴权粒度下沉到字段级权限类，灵活度会高得多。

同时，上下文里还挂了一个 `loaders` 字典，在每次 HTTP 请求进入时重新实例化。**千万不要把 DataLoader 做成模块级全局变量**，否则跨用户缓存串号会酿成严重的数据泄露事故。

另一个容易忽略的细节是异步数据库会话的并发安全。同一个请求内如果触发了两个并行的子字段加载器，它们共用一个 SQLAlchemy `AsyncSession` 时在极高并发下可能会报状态冲突，工程上建议要么依赖单请求内 DataLoader 自动串行批处理，要么在写操作密集的解析器里单独从连接池借用短会话。

## 三、鉴权与权限校验逻辑的无损复用

双协议共存最怕的是“同一个接口，REST 拦住了越权，GraphQL 却把数据吐出来了”。为了从根源杜绝这种漏洞，我把鉴权和授权彻底拆成与协议无关的纯函数。

### 3.1 拆解 FastAPI 依赖链

过去我们的写法习惯把 JWT 解析、黑名单检查、租户校验和 FastAPI 的 `HTTPException` 揉在一个 `Depends` 函数里。一旦移到 GraphQL，直接抛 `HTTPException` 会破坏 GraphQL 的部分成功语义，也会导致 HTTP 状态码和前端解析器打架。

正确的重构方式是下沉一层：核心层只负责返回 `CurrentUser` 或抛出自定义领域异常（如 `AuthError`、`PermissionDeniedError`）。REST 的 `Depends` 负责把领域异常映射成 HTTP 401/403，Strawberry 的 `BasePermission` 则负责把同一个领域异常转换成带标准错误码的 GraphQL 错误。

### 3.2 自定义权限类与字段守卫

下面这段代码是我们生产环境正在使用的权限守卫，支持角色与细粒度 Scope 校验，并直接复用 `app.core.auth` 里的核心策略函数。

```python
from typing import Any
from strawberry.permission import BasePermission
from strawberry.types import Info
from app.core.auth import has_required_scope

class IsAuthenticated(BasePermission):
    message = "认证失效，请重新登录"
    error_extensions = {"code": "UNAUTHORIZED"}

    def has_permission(self, source: Any, info: Info, **kw) -> bool:
        return info.context.get("user") is not None

class RequireScope(BasePermission):
    message = "缺少访问该字段的权限"
    error_extensions = {"code": "FORBIDDEN"}

    def __init__(self, scope: str) -> None:
        self.scope = scope

    def has_permission(self, source: Any, info: Info, **kw) -> bool:
        user = info.context.get("user")
        return user is not None and has_required_scope(user, self.scope)
```

在实际 Schema 中，字段既可以挂 `[IsAuthenticated]`，也可以传参挂 `[RequireScope("order:read")]`。不同层级权限校验的适用边界如下表所示。

| 校验层级 | 承载位置 | 典型职责 | 拒绝后的响应行为 |
| --- | --- | --- | --- |
| 网关与令牌层 | Nginx / `get_optional_user` | 解析 JWT、校验签名与吊销列表 | 置空 `user` 或直接返回 401 |
| 字段守卫层 | `BasePermission` | 登录态检查、角色与 RBAC Scope | 目标字段置 null 并写入 `errors` |
| 数据归属层 | Domain Service 层 | 行级租户隔离、订单归属人校验 | 抛 `PermissionDeniedError` |
| 写操作审计层 | Mutation Resolver | 幂等键校验、敏感操作二次确认 | 拒绝执行并记录审计日志 |

这种分层最大的好处是：**即使以后新同事忘给某个 GraphQL 字段挂 `BasePermission`，Service 层的数据归属校验依然是最后一道铁闸**。安全防线不能只靠前端传参或单一装饰器。

## 四、解决嵌套查询的 N+1 性能灾难

GraphQL 上线第一周，几乎每个团队都会被 N+1 教育一次。我们第一次灰度开放 10% 流量时，一条看似平平无奇的订单列表查询（20 条订单，带买家昵称、物流状态和标签）在数据库监控里炸出了 61 条 SQL。

### 4.1 复现嵌套查询放大现象

问题出在 Resolver 的天然执行模型上。订单列表 Resolver 先查 1 次订单表拿到 20 条记录，随后 Strawberry 对每条记录独立调用 `buyer`、`shipment` 和 `tags` 三个子字段的 Resolver，各自执行 20 次单行查询。

如果前端再把分页大小从 20 调成 100，一次 HTTP 请求就会变成 301 次 SQL 往返。连接池很快被占满，REST 正常接口也会被无辜拖垮。

### 4.2 请求级批量加载器设计

Strawberry 内置了 `DataLoader` 实现，核心原理是把同一事件循环 tick 内发起的多个 `load(key)` 请求收集起来，合并成一次 `batch_fn(keys)` 批量查询，再按输入 `keys` 的原始顺序把结果分发回去。

```python
from strawberry.dataloader import DataLoader
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from app.models import User

async def load_users_by_ids(
    session: AsyncSession, user_ids: list[int]
) -> list[User | None]:
    stmt = select(User).where(User.id.in_(set(user_ids)))
    rows = (await session.execute(stmt)).scalars().all()
    user_map = {row.id: row for row in rows}
    return [user_map.get(uid) for uid in user_ids]

def build_loaders(session: AsyncSession) -> dict[str, DataLoader]:
    return {
        "user": DataLoader(load_fn=lambda ids: load_users_by_ids(session, ids)),
    }
```

写 `load_fn` 时必须牢记一条铁律：**返回列表的长度和顺序必须与入参 `user_ids` 严格一一对应**。如果数据库里某条记录被物理删除了，也要在原位置补 `None`，否则 Strawberry 会直接报错或把 A 用户的昵称错配给 B 订单。

引入 DataLoader 之后，同样的 20 条订单嵌套查询在 SQL 层面发生了质变，对比非常直观。

```sql
-- 改造前：循环执行 20 次单行查询（放大成 N+1）
SELECT id, nickname, avatar FROM users WHERE id = 1001;
SELECT id, nickname, avatar FROM users WHERE id = 1002;
-- ... 省略 18 条同类 SQL

-- 改造后：DataLoader 自动合并为 1 次 IN 批量查询
SELECT id, nickname, avatar
FROM users
WHERE id IN (1001, 1002, 1003, 1004, 1005, 1008);
```

实际压测中，20 条订单详情页的 SQL 数量从 61 条骤降到 4 条（1 次查订单 + 3 次批量查关联），单次查询数据库耗时从 92ms 下降到 11ms。同时我们对 `IN` 列表做了分页硬顶上限（`limit <= 50`），防止超长 `IN` 列表击穿数据库执行计划。

另外还要留意写完修改后的缓存一致性。同一个请求内如果包含一个先更新用户资料再读取用户信息的复合 Mutation，请求级 DataLoader 的内存缓存可能会返回更新前的旧对象，此时必须在更新逻辑完成后显式调用 `loader.clear(user_id)` 清理单键缓存，避免同一响应里前后字段自相矛盾。

## 五、查询深度限制与复杂度熔断防线

开放 GraphQL 等于把一部分查询编排权交给了调用方。如果只做了鉴权和 DataLoader，没有限制查询形状，一个恶意构造的 12 层循环嵌套查询就能在 1 秒内把 Python 进程内存吃光。

### 5.1 恶意深层嵌套攻击面

在我们的 Schema 里，`Order` 可以关联 `Buyer`，`Buyer` 又可以关联 `recentOrders`，如果不设防，攻击者只要不断重复 `orders { buyer { recentOrders { buyer { ... } } } }` 就能制造指数级节点展开。

此外还有**别名放大攻击**。对方用 `a1: order(id: 1) { ... } a2: order(id: 1) { ... }` 在单次请求里塞入 200 个别名，绕开网关基于 HTTP 请求数的 QPS 限流，把后端算力和数据库彻底打满。

### 5.2 生产级防护阈值与扩展

Strawberry 的 `extensions` 模块已经内置了深度和别名限制器，再叠加一个自定义耗时/字段校验扩展就能覆盖绝大多数风险场景。

```python
import strawberry
from strawberry.extensions import (
    MaxAliasesLimiter,
    MaxTokensLimiter,
    QueryDepthLimiter,
)
from app.graphql.queries import Query
from app.graphql.mutations import Mutation

schema = strawberry.Schema(
    query=Query,
    mutation=Mutation,
    extensions=[
        QueryDepthLimiter(max_depth=6),
        MaxAliasesLimiter(max_alias_count=12),
        MaxTokensLimiter(max_token_count=450),
    ],
)
```

除了应用层扩展，我们在配置文件里把超时、分页上限和内省开关也一并固化，并随环境差异化管理，防止研发图省事在生产开启内省暴露全部内部表结构。

```yaml
graphql:
  path: /graphql
  graphiql: false
  introspection_enabled: false
  limits:
    max_depth: 6
    max_aliases: 12
    max_tokens: 450
    max_page_size: 50
    request_timeout_sec: 5
  persisted_queries:
    enabled: true
    allow_arbitrary_in_prod: false
```

各维度防护阈值不能拍脑袋定太死（会误伤正常页面），也不能放太宽（失去熔断意义）。我们根据线上所有移动端和后台查询的真实分布，收口了下面这张生产阈值表。

| 防护项 | 正常业务 P99 | 生产硬阈值 | 触发后的处理动作 |
| --- | --- | --- | --- |
| 查询嵌套深度 | 4 层 | 6 层 | 执行前拒绝，返回 `QUERY_TOO_DEEP` |
| 单请求别名数 | 5 个 | 12 个 | 执行前拒绝，返回 `TOO_MANY_ALIASES` |
| GraphQL Token 数 | 210 个 | 450 个 | 解析前拒绝，防止超长载荷 CPU 飙高 |
| 单次分页 `limit` | 20 条 | 50 条 | 自动拒绝并提示改用游标分页 |
| 请求体大小 | 1.8 KB | 128 KB | Nginx 网关直接拦在 413 |
| Schema 内省 | 仅开发环境 | 生产关闭 | 禁用 `__schema` 与 `__type` 探测 |

这套防线还配合了**持久化查询白名单**（Persisted Queries）。前端构建时计算查询哈希上传白名单，生产网关对非白名单的任意查询直接拦截或降权，既省去了上行传输冗长文本，又大幅收敛了未知攻击面。

## 六、错误处理与可观测性字段对齐

REST 和 GraphQL 最大的认知差异之一，是 HTTP 200 在 GraphQL 里并不代表业务成功。如果沿用老的 Prometheus 监控口径只看 HTTP 5xx 告警，线上 GraphQL 就算全量报错，值班群也不会响一声。

### 6.1 统一错误码与脱敏格式

我们自定义了 Strawberry 的 `process_errors` 钩子：屏蔽掉 Python 堆栈和 SQL 报错细节，统一对外输出结构化 `extensions`，并带上和 REST 完全一致的 `trace_id` 与业务错误码。

```json
{
  "data": {
    "orderDetail": null
  },
  "errors": [
    {
      "message": "缺少访问该字段的权限",
      "path": ["orderDetail"],
      "extensions": {
        "code": "FORBIDDEN",
        "trace_id": "9f3c1a2e8b4d7012",
        "retryable": false
      }
    }
  ]
}
```

客户端拦截器拿到响应后，既能按 `extensions.code` 做统一的登录跳转或提示弹窗，也能在用户截图反馈时直接复制 `trace_id`，后端日志平台一秒就能同时串起 REST 和 GraphQL 的全链路记录。

### 6.2 链路追踪与慢查询日志

可观测性上我们补齐了三个关键标签：`graphql.operation_name`、`graphql.operation_type`（query/mutation）和 `graphql.error_code`。同时在网关 Nginx 层把 `/graphql` 和 `/api/v1/` 做路由隔离，确保超时与限流指标分开大盘展示。

```nginx
location /graphql {
    client_max_body_size 128k;
    limit_req zone=gql_limit burst=40 nodelay;
    proxy_read_timeout 6s;
    proxy_set_header X-Request-Id $request_id;
    proxy_pass http://fastapi_upstream;
}

location /api/v1/ {
    client_max_body_size 20m;
    limit_req zone=rest_limit burst=120 nodelay;
    proxy_read_timeout 15s;
    proxy_set_header X-Request-Id $request_id;
    proxy_pass http://fastapi_upstream;
}
```

监控告警也改成了双口径：REST 继续盯 HTTP 5xx 和接口延迟，GraphQL 额外盯**带 `errors` 数组的响应占比**（区分 `BAD_USER_INPUT` / `FORBIDDEN` 与 `INTERNAL_ERROR`）。当 `INTERNAL_ERROR` 比例在 2 分钟内超过 1% 时立刻触发电话告警。

契约演化方面也要提前约定好团队规范。GraphQL 主打“不升大版本号”，但字段一旦对外上线就不能随意删除或改类型，只能通过 `@deprecated` 指令标记废弃原因，并结合调用监控确认某个老字段连续三十天没有客户端请求后再真正下线，这样才能在高频迭代里保证旧版移动端不闪退。

对于需要多团队协作的微服务场景，我们目前只在聚合网关层维护一份清晰的域模型，避免过早引入复杂的联邦网关框架。中小团队先把单体 FastAPI 内的双协议共存、统一权限、批量加载和监控闭环跑顺，往往能用两成架构复杂度拿到八成业务收益。

## 七、压测复盘与六个高频避坑总结

灰度全量前，我们用和生产等比例的 200 万订单测试库跑了一轮对比压测，模拟 300 并发移动端首屏打开场景，并用脚本做了接口契约与耗时回归验证。

```bash
# 验证生产环境是否关闭 GraphiQL 和内省探测
curl -sS -o /dev/null -w "graphiql_http=%{http_code}\n" \
  https://api.example.com/graphql

# 模拟恶意 8 层嵌套查询确认返回拦截错误码
curl -sS -X POST https://api.example.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ orders(limit:5){ buyer { recentOrders { buyer { id } } } } }"}' \
  | python3 -m json.tool
```

### 7.1 改造前后压测指标对比

压测数据来自 4 核 8G 双实例 FastAPI + MySQL 8.0 主从集群，移动端订单详情页取数口径保持完全一致。

| 核心指标 | 改造前（7 次 REST） | 改造后（1 次 GraphQL） | 改善幅度 |
| --- | --- | --- | --- |
| 首屏 HTTP 往返次数 | 7 次 | 1 次 | -85.7% |
| 单页 SQL 执行数 | 19 条 | 4 条 | -78.9% |
| 首屏下行载荷体积 | 24.6 KB | 5.2 KB | -78.9% |
| 弱网场景 P50 耗时 | 340 ms | 112 ms | -67.1% |
| 弱网场景 P99 耗时 | 680 ms | 195 ms | -71.3% |
| 服务端 CPU 平均占用 | 62% | 39% | -23 pct |

### 7.2 线上踩过的六个高频坑

真实上线过程中我们依然踩了不少隐蔽的坑，这里按故障频率整理出来，避免大家重复交学费。

1. **DataLoader 写成全局单例**：有同事把加载器挂在模块顶层，压测时发生 A 用户看到了 B 用户的订单状态。根治方案是只能在 `context_getter` 中按请求创建，并加单测校验对象 ID 不复用。
2. **返回顺序与输入 `keys` 不一致**：SQL `WHERE id IN (...)` 不保证返回顺序，且缺失记录不会自动补位。必须用字典映射按入参顺序重建列表，缺失项填 `None`。
3. **只看 HTTP 5xx 漏报线上故障**：GraphQL 业务异常默认返回 HTTP 200。必须在应用扩展层统计 `extensions.code == "INTERNAL_ERROR"` 上报 Prometheus，不能依赖网关状态码。
4. **生产环境忘了关内省**：上线前漏改环境变量，外部扫描器直接通过 `__schema` 导出了内部未公开的字段名。需在 CI 烟测中加入内省禁用断言。
5. **在 Resolver 里直接抛 `HTTPException`**：导致返回格式变回 FastAPI 的 `{"detail": ...}`，前端 GraphQL 客户端直接解析崩溃。统一改成领域异常 + `process_errors` 钩子。
6. **把同步 ORM 塞进异步 Resolver**：在 `async def` 解析器里调用同步 SQLAlchemy 查询，直接阻塞整个事件循环，连带旁边的 REST 接口一起延迟飙高。异步栈全程坚持使用 `AsyncSession`。

## 八、上线前检查清单与灰度建议

如果你正准备在现有的 FastAPI 服务里引入 Strawberry，建议严格对照下面的检查清单逐项验收，不要急着一把切流量。

### 8.1 上线前检查清单

| 序号 | 检查项 | 验收标准 | 验证方式 |
| --- | --- | --- | --- |
| 1 | `graphiql` 开关 | 生产配置为 `false` | `GET /graphql` 非 HTML 界面 |
| 2 | 内省查询禁用 | `__schema` 返回拒绝错误 | CI 自动化 `curl` 断言 |
| 3 | 权限逻辑单源 | REST 与 GraphQL 共用核心函数 | 越权回归测试覆盖 100% |
| 4 | DataLoader 生命周期 | 每次 HTTP 请求新建实例 | 检查 `context_getter` 与单测 |
| 5 | 深度/别名/Token 限制 | 均已挂载且低于压测安全线 | 构造超限请求验证拦截 |
| 6 | SQL 放大压测 | 列表嵌套场景 SQL ≤ 5 条 | 开启慢日志或计数断言 |
| 7 | 错误码脱敏 | 不泄露堆栈、表名与 SQL 片段 | 模拟异常检查 JSON 输出 |
| 8 | 监控双口径告警 | 单独配置 `INTERNAL_ERROR` 告警 | 演练注入异常确认群告警 |

### 8.2 分阶段灰度与回滚路径

上线节奏我推荐“三步走”：先开放内部运营账号白名单跑 3 天，核对日志字段与慢查询；再通过客户端配置灰度 10% 移动端首屏流量观察 P99 与错误率 48 小时；指标稳健后再逐步扩到 100%。

由于我们保留了全部 42 个 REST 接口，回滚路径极其干净：客户端只需把远程开关切回 `use_graphql = false`，所有请求 10 秒内无缝退回 REST 链路，无需重启后端服务，也不会丢失任何数据。这正是架构上坚持“共存而非替代”带来的最大底气。
