# FastAPI 鉴权与多租户上下文实战

> 去年我们一个 SaaS 后台出过一次事故：某客户把 URL 里的 `tenant_id` 从 1001 改成 1002，直接看到了另一家的订单列表。
> 更尴尬的是，代码里每个 handler 都"以为"租户来自登录态，实际是从 query 参数取的，评审时谁也没看出来。
> 那次之后我把整条链路重写了一遍：租户只从 token 来、只走 contextvars、只在依赖层落地、数据层强制过滤。

## 一、为什么不能信请求里的租户

多租户系统里最危险的一行代码，不是 `SELECT *`，而是 `tenant_id: str = Query(...)`。

它看起来完全合理：接口文档清楚、调试方便、前端传参也直观，代码评审时几乎不会有人停下来多看一眼。

但它把"我是谁"和"我要看谁"混成了同一件事。前者必须由凭证决定，后者可以由客户端说，但必须被身份校验。

两者混在一个参数里，越权只需要改一个字符。我们那次事故，改的就是这一个字符。

```python
# 反例：租户来自参数，验签与租户互不关联
@app.get("/orders")
async def list_orders(
    tenant_id: str = Query(...),          # 客户端完全可控
    user: User = Depends(get_current_user),
    db: Session = Depends(get_db),
):
    # 缺少 user.tenant_id == tenant_id 的比对
    return db.query(Order).filter(Order.tenant_id == tenant_id).all()
```

这段代码有三个问题，任何一个都足以单独造成越权，叠在一起就是必然出事。

- 租户来自 query 参数，浏览器地址栏就能改；
- `get_current_user` 只做验签，不比对 `user.tenant_id`；
- 仓储层没有兜底，`WHERE` 条件完全依赖上层传值。

第三个最致命。哪怕前两层都写对了，只要有一个 handler 忘传，或者传进来一个 `None`，查询就会退化成跨租户全表扫描。

而且它不会报错。日志里只有一条正常的 200，返回 3000 条别人家的数据。

监控也发现不了：QPS 正常、延迟正常、错误率是零。这类故障只能靠对账或者客户投诉暴露。

所以我们后来加了一条对账任务，每天比对各租户的访问量分布。某个租户的读取量突然是日常的 50 倍，就该有人去看一眼。

所以原则只有一句：租户是身份属性，不是请求参数。

### 1.1 身份与资源要分开

我把一次请求拆成两个维度来看：凭证决定 actor 属于哪个租户，路径和请求体决定要操作哪个资源。

资源 ID 可以来自客户端，这个不丢人。但它必须能被 `WHERE tenant_id = ?` 兜住。

有人会说，资源 ID 如果是全局唯一 UUID，就不需要租户过滤了。实际上仍然需要，因为越权查询会返回"存在"这一事实本身。

404 和 403 的差别，就是一种信息泄露。攻击者可以靠状态码差异枚举出对方有哪些订单。

### 1.2 三条硬性约束

我在团队里推的是三条不可协商的约束，直接写进了 code review checklist，违反就退回。

| 约束 | 典型反例 | 落地手段 |
| --- | --- | --- |
| 租户只来自 token | `Query(tenant_id)` | 自定义 lint 规则拦截 |
| 租户只走上下文 | 函数逐层传 `tenant_id` | `ContextVar` + 依赖注入 |
| 数据层强制过滤 | 手写 `WHERE` | 仓储基类 + 行级安全 |

这三条是递进关系：第一条守住入口，第二条保证传递过程不出错，第三条保证出口不裸奔。

只做第一条，等于把安全押在"每个人都记得传参"上。这个假设在三人以下的小团队能成立，二十人以后必然破。

## 二、把租户写进 token 的实践

第一个决定是：租户放在 token 里，还是放在服务端会话表里。这个决定影响后面所有设计。

| 方案 | 优点 | 代价 | 适用场景 |
| --- | --- | --- | --- |
| JWT claim | 无状态、延迟低 | 换租户要换 token | 绝大多数 B 端 |
| 服务端会话 | 可即时吊销 | 每请求一次查询 | 强合规、金融 |
| Header + 校验表 | 灵活、可分环境 | 多一次 DB 往返 | 内部系统 |

我们选 JWT claim。理由是 B 端用户切租户本来就该重新登录，不该在同一个 token 里"漂移"。

如果业务确实需要免登切换，正确做法是换一个 token，而不是加一个请求头去覆盖 claim。

```python
import jwt
from datetime import datetime, timedelta, timezone

ALG = "RS256"

def issue_token(user) -> str:
    now = datetime.now(timezone.utc)
    claims = {
        "sub": user.id,
        "tid": user.tenant_id,          # 租户写进签名体
        "roles": user.roles,
        "iat": now,
        "exp": now + timedelta(minutes=30),
        "iss": "sso.internal",
        "aud": "api",
    }
    return jwt.encode(claims, PRIVATE_KEY, algorithm=ALG)

def decode_token(raw: str) -> dict:
    return jwt.decode(
        raw, PUBLIC_KEY, algorithms=[ALG],
        audience="api", issuer="sso.internal",
        options={"require": ["exp", "iat", "sub", "tid"]},
    )
```

四个细节不能省：`aud`、`iss`、`require`、短 `exp`。少一个，攻击面就多一块。

`options={"require": [...]}` 那段是关键。很多 JWT 库在缺字段时静默返回 `None`，而不是抛异常。

`tid` 缺失时如果代码写 `user.tenant_id`，就会拿到 `None`，然后 `WHERE tenant_id IS NULL` 正好匹配到一批脏数据。

### 2.1 密钥与刷新策略

我们用 RS256 而不是 HS256，目的是让验签的公钥可以下发给网关和内部服务，私钥只留在 SSO 一处。

`exp` 定 30 分钟，配合静默刷新。刷新时必须重新读一次用户的租户绑定关系，不能直接复制旧 claim。

因为"用户被移出租户"这件事，只能靠重新签发来生效。旧 token 在过期前仍然有效，这是无状态方案必须接受的代价。

如果业务不能接受，就把 `exp` 压到 5 分钟，用请求量换吊销时效。这是个纯工程取舍，没有标准答案。

我们的实际配置是：普通用户 30 分钟，管理员 10 分钟，超级管理员 5 分钟。角色越敏感，票据越短，这条规则比统一调参数好用得多。

### 2.2 拒绝租户漂移

登录后如果换了组织，必须让旧 token 失效，否则用户会带着 A 租户的 claim 去访问 B 租户的资源。

我们在用户表上放一个 `tenant_epoch` 整数，切租户时 +1，并写进 claim。验签时比对当前值。

不一致就返回 401 并提示重新登录。这比拉黑名单便宜，也比等 `exp` 过期体验好。

## 三、contextvars 传递上下文

FastAPI 的请求处理是异步的，`threading.local` 在这里不可靠，会被多个协程串着用。

`contextvars` 是标准库给的正确答案：每个任务有独立副本，`await` 切换时自动跟随。

整条链路是这样走的：

```mermaid
flowchart LR
    A[HTTP 请求] --> B[JWT 解码依赖]
    B -->|tid claim| C[set 写入 ContextVar]
    C --> D[业务 Depends]
    D --> E[TenantRepo 自动加过滤]
    E --> F[(数据库)]
    B -->|验签失败或缺少 tid| G[401 立即返回]
    D -->|资源不属于本租户| H[404 返回]
```

重点是 `G` 和 `H` 两条短路。上下文没建立起来时，任何下游代码都不该有机会跑。

```python
from contextvars import ContextVar
from fastapi import Depends

_current_tenant: ContextVar[str | None] = ContextVar("current_tenant", default=None)

def get_tenant_id() -> str:
    tid = _current_tenant.get()
    if tid is None:
        # 编程错误，不是业务错误：说明依赖没挂上
        raise RuntimeError("tenant context missing")
    return tid

async def tenant_ctx(user=Depends(get_current_user)) -> str:
    token = _current_tenant.set(user.tenant_id)
    try:
        yield user.tenant_id
    finally:
        _current_tenant.reset(token)
```

`finally` 里的 `reset` 不能省。虽然 FastAPI 每个请求会新建任务上下文，但中间件、后台任务、复用连接池时都可能踩到残留值。

我见过一个更隐蔽的版本：某个接口在 `BackgroundTasks` 里跑导出任务，结果读到的是上一个请求的租户，导出了别人的数据。

### 3.1 为什么不用参数透传

参数透传的问题不是麻烦，而是"麻烦到大家会抄近路"。

一个查询要经过 service、domain、repo 三层，每层都加一个 `tenant_id` 参数，签名会膨胀得很厉害。

于是有人开始写默认值 `tenant_id: str | None = None`。这下更糟：忘了传不会报错，只会悄悄查全表。

`ContextVar` 的好处是它“要么有值，要么抛异常”，中间态被彻底消灭。

代价是函数签名上看不出依赖关系。所以我在仓储层强制读上下文，把隐式依赖集中到一个地方，而不是散落在每个业务函数里。

### 3.2 上下文的生命周期

上下文必须在依赖里建立、在依赖退出时清理，不要放进中间件。

中间件执行顺序和异常处理链不完全可控，一旦 `call_next` 抛异常，`reset` 就可能被跳过。

而 `yield` 依赖的 `finally` 由 FastAPI 保证执行，连 500 场景都会跑到。这条边界必须划清楚。

## 四、依赖注入统一注入租户

依赖注入是把"必须做的事"变成"框架默认做的事"的唯一手段。人靠不住，框架靠得住。

我按层组织依赖，每层只暴露一个入口，业务代码不允许自己碰 `ContextVar`。

| 层级 | 依赖函数 | 职责 | 出错返回 |
| --- | --- | --- | --- |
| 认证层 | `get_current_user` | 验签、解析 claim | 401 |
| 上下文层 | `tenant_ctx` | 写入并清理上下文 | 401 |
| 资源层 | `get_order_or_404` | 归属校验 | 404 |
| 审计层 | `audit_ctx` | 记录 trace 与决策 | 不拦截 |

业务 handler 的签名因此变得非常干净，只需要声明它真正需要的东西。

`get_order_or_404` 这个写法值得单独说，它把"取资源"和"判归属"合并成一个原子操作。

任何地方都拿不到一个"未经归属校验的订单对象"，越权在类型层面就被堵死了。

### 4.1 全局依赖兜底

除了逐个接口挂依赖，我还会在 `APIRouter` 上挂一个全局依赖，覆盖整组路由，写法就是 `APIRouter(prefix="/api/v1", dependencies=[Depends(tenant_ctx)])` 这一行。

这样新增接口时即使忘了写，也自动带上上下文。忘写只会导致 500，不会导致越权。

前者是显式的失败，后者是静默的灾难。工程上永远选前者。

顺带一提，全局依赖对 `APIRouter` 下所有路径生效，包括嵌套的子路由，所以在子路由上“取消”它是行不通的。要豁免某条路径，比如健康检查，只能把它挂到另一个不带该依赖的 router 上。

### 4.2 依赖的缓存语义

FastAPI 对同一个依赖函数在同一次请求内做缓存，所以 `tenant_ctx` 在多个依赖里出现也只执行一次。

这个特性要利用，不要对抗。不要为了"保险"在每层重新 `set`，那会让 `reset` 的栈变深，且容易错配。

如果确实需要拿原始 claim 做诊断，用另一个不写上下文的依赖，别去改 `tenant_ctx` 的行为。

## 五、数据层如何强制租户过滤

前面所有层都是"防呆"，这一层才是"防漏"。即使上面全错，这里也必须挡住。

我们的做法是一个仓储基类，所有查询只能通过它发出。

```python
class TenantRepo:
    """所有仓储继承它，租户过滤无法绕过"""
    model: type[Base]

    def __init__(self, db: Session):
        self.db = db
        self._tid = get_tenant_id()

    def _base(self):
        stmt = select(self.model)
        if hasattr(self.model, "tenant_id"):
            stmt = stmt.where(self.model.tenant_id == self._tid)
        return stmt

    def get(self, obj_id: str):
        stmt = self._base().where(self.model.id == obj_id)
        return self.db.execute(stmt).scalar_one_or_none()
```

`self._tid` 在构造时就固定，之后无法被改写。这堵住了"中途换租户"的路径。

`hasattr` 那个判断是给全局表（字典表、汇率表）留的口子。但这些表必须显式标记为 `GlobalModel`，不能靠"恰好没有字段"蒙混过去。

### 5.1 行级安全兜底

应用层再严，也架不住有人连上数据库跑 SQL。所以数据库要再兜一层。

```sql
-- 应用侧统一设置会话变量
SET LOCAL app.tenant_id = 't_1001';

-- 业务查询只需写业务条件
SELECT id, amount, status
FROM   orders
WHERE  created_at >= now() - interval '7 days';

-- 行级安全：即使漏写租户条件也只能看到本租户
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY orders_tenant_isolation ON orders
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

`SET LOCAL` 必须放在事务里，事务结束自动失效。用 `SET` 会污染连接池，那是最难查的一类 bug。

我们曾经因为一个 `SET` 没加 `LOCAL`，导致 A 租户的请求偶发返回 B 租户数据，复现率不到千分之一，查了三天。

### 5.2 慢查询与租户隔离

加了 `tenant_id` 谓词之后，索引顺序必须调整：把 `tenant_id` 放在联合索引最左边。

否则查询计划会走全表再过滤，数据量一上来 P99 直接翻倍。我们实测从 480ms 降到 23ms。

大租户还会拖累小租户。对超过一定体量的租户，单独走分区表，别让他们共享同一份执行计划缓存。

分区键用哈希还是列表，取决于租户数量。几十个租户用列表分区更好运维，上千个租户就得用哈希，否则每次 `ALTER TABLE` 都会越来越慢。

## 六、越权访问的检测与拦截

被动防御不够，还要能主动发现有人正在试探。

我把越权分成三类：横向（同层跨租户）、纵向（越级提权）、上下文漂移（租户与资源错配）。

| 类型 | 表现 | 拦截点 | 返回 |
| --- | --- | --- | --- |
| 横向越权 | A 租户读 B 租户资源 | 资源依赖 + RLS | 404 |
| 纵向越权 | 普通用户调管理接口 | 角色依赖 | 403 |
| 上下文漂移 | claim 与资源租户不符 | 审计钩子 | 404 + 告警 |

横向越权统一返回 404，不返回 403。因为"你没有权限"这句话本身就承认了资源存在。

纵向越权反过来，403 是合适的，接口存在性本来就不是秘密。

### 6.1 探测行为的识别

正常用户不会连续命中 404。所以按 `actor_id` 统计短窗口内的 404 比例，超过阈值就限流并告警。

我们的阈值是：5 分钟窗口内 404 次数 ≥ 20 且占比 ≥ 60%，触发一次安全事件。

这个规则上线三个月抓到了两起真实扫描，都是被撞库拿到的低权限账号在横向试探。

阈值不能照抄。我们一开始设 10 次就告警，结果正常用户清理收藏夹天天触发误报，最后才收敛到 20 次加 60% 占比的双条件。

### 6.2 不要把判定写在业务里

越权判定不要散落在 handler 里写 `if order.tenant_id != user.tenant_id`。

写一次两次还行，写到第五十个接口时必然有人漏。而且这类判断一旦漏写，测试很难覆盖到。

统一收敛到 `get_xxx_or_404` 依赖里，让"取不到"和"不属于你"在代码上表现为同一件事。

## 七、审计日志该记哪些字段

审计日志的价值不在于"记了多少"，而在于"出事时能不能还原一次完整访问"。

我们落的每条记录长这样，字段是硬约束，缺一个就算 bug：

```json
{
  "ts": "2026-12-10T09:31:02.114Z",
  "trace_id": "8f2c1e9a4b",
  "tenant_id": "t_1001",
  "actor_id": "u_8821",
  "action": "order.read",
  "resource": "order/ord_9931",
  "decision": "deny",
  "reason": "tenant_mismatch",
  "ip": "203.0.113.24",
  "cost_ms": 12.4
}
```

`decision` 和 `reason` 是灵魂。只记成功访问的日志，在追责时几乎没用。

`trace_id` 要能从网关一路透传到 SQL，否则没法把一次越权尝试和它的所有下游调用串起来。

### 7.1 采样率与合规要求

全量记录成本很高。我们的策略是分级采样，拒绝事件 100% 记录，允许事件 5%。

| 事件类型 | 采样率 | 保留期 | 存储 |
| --- | --- | --- | --- |
| 拒绝（deny） | 100% | 365 天 | 冷存储 + 索引 |
| 敏感资源读取 | 100% | 180 天 | 热存储 |
| 普通读取 | 5% | 30 天 | 对象存储 |
| 健康检查 | 0% | 不落 | 丢弃 |

合规场景下别自己拍采样率，先问法务。有些行业要求所有授权决策全量留存。

保留期也别拍脑袋。我们最初把所有日志都存 365 天，结果单月存储成本涨了三倍，而真正被查过的日志 99% 都在 30 天内。

### 7.2 写入不能阻塞主流程

审计日志一律异步写，用队列缓冲，绝不 `await` 在请求路径上。

队列满了怎么办？我们的选择是丢日志、打告警、继续服务。可用性优先于可审计性，这是明确写进设计文档的取舍。

反过来，如果业务是金融或医疗，就应该反过来：队列满时拒绝请求。这个选择必须由业务方签字。

无论选哪种，都要给队列积压单独配一条告警线，别等磁盘写满才发现审计链路早就断了。

## 八、多租户测试与上线清单

多租户的 bug 用手点几乎测不出来，必须靠参数化用例把两个租户的数据都建出来。

```python
@pytest.mark.parametrize("actor,target_status", [
    ("user_a", 404),      # 跨租户读取：不可见
    ("user_b", 404),      # 反向越权：同样 404
    ("admin_a", 403),     # 同租户但无权限：403
])
def test_tenant_isolation(client, actor, target_status):
    token = login(client, actor)
    r = client.get("/orders/ord_9931", headers={"Authorization": f"Bearer {token}"})
    assert r.status_code == target_status
    assert "ord_9931" not in r.text        # 不泄露资源存在性
```

第二个断言比第一个更重要。只断言状态码，漏掉响应体泄露的情况非常常见。

### 8.1 用独立 schema 隔离

测试之间串数据是多租户测试最大的噪音源。我们的做法是每个 worker 一个 schema。

```yaml
# config/tenant.test.yaml —— CI 专用严格模式
tenant:
  strict_context: true
  claim_key: "tid"
  reject_when_missing: true
  cache_ttl_seconds: 0        # 禁缓存，避免串租户
  audit:
    sink: "stdout"
    sample_deny: 1.0
    sample_allow: 0.0
```

`cache_ttl_seconds: 0` 是给测试环境的，生产环境会设成 300。缓存租户绑定关系能省一次查询，但会延长吊销延迟。

测试里放大延迟是不可接受的，所以两个环境必须用不同配置，别图省事共用一份。

schema 名带上 `PYTEST_XDIST_WORKER` 还有额外好处：并行跑的时候每个 worker 独立，不会因为我加了 `-n 8` 就让用例互相踩数据。

### 8.2 六个高频坑详解

下面这六条，全是我们踩过的，按发生频率排序，建议直接贴到团队 wiki。

| # | 坑 | 症状 | 修法 |
| --- | --- | --- | --- |
| 1 | 租户从 query 取 | 改参数即越权 | 只认 token claim |
| 2 | 依赖漏挂 | 偶发 500 或全表 | 路由级全局依赖 |
| 3 | `SET` 未加 `LOCAL` | 连接池污染、偶发串数据 | 事务内 `SET LOCAL` |
| 4 | 索引顺序错 | 大租户拖慢全局 | `tenant_id` 前置 |
| 5 | 403 泄露存在性 | 可枚举资源 | 横向一律 404 |
| 6 | 审计只记成功 | 追责无据 | 拒绝事件全量记 |

第 3 条和第 6 条最难发现，因为前者是概率问题，后者要等真出事才知道缺东西。

### 8.3 上线前检查清单

每次改动鉴权或租户相关代码，下面这张表必须逐项过一遍，不能只看 CI 绿灯。

| 检查项 | 通过标准 | 验证方式 |
| --- | --- | --- |
| 入口 | 无 `Query/Header` 取租户 | lint 脚本扫描 |
| 上下文 | 依赖 `finally` 有 `reset` | 代码评审 |
| 数据层 | 全部走 `TenantRepo` | 禁止 `db.query` |
| 数据库 | RLS 已启用并有策略 | `pg_policies` 查询 |
| 越权 | 跨租户用例全 404 | 参数化测试 |
| 审计 | deny 记录 100% 落盘 | 抽样比对 |
| 索引 | 联合索引首列是租户 | `EXPLAIN` 验证 |

最后用一条脚本把它们串成提交前钩子，人不靠谱，脚本靠谱。

```bash
#!/usr/bin/env bash
set -euo pipefail
# 1) 禁止在 handler 里从请求取租户
rg -n 'tenant_id\s*:\s*str\s*=\s*(Query|Header|Path)' app/ && exit 1
# 2) 禁止裸 query，必须走 TenantRepo
rg -n 'db\.query\(' app/ && exit 1
# 3) 跨租户用例 + 覆盖率门槛
pytest -q tests/ -k "tenant or auth" --cov=app --cov-fail-under=85
echo "tenant guard OK"
```

这套东西落地之后，我们线上再没出现过跨租户数据泄露。回头看，真正的转折点不是写了多少代码。

而是把"租户"从一个到处传的参数，变成了一个不可缺省的上下文。入口唯一、传递自动、出口强制，越权就没有落脚的地方。

如果只能改一处，我会先加 `get_tenant_id()` 里那句 `raise RuntimeError`。让它炸，比让它静默跑要安全得多。
