# FastAPI 集成 SQLAlchemy 2.0 实战：异步 Session 边界与 N+1 治理

> 去年双十一前夕，我们将订单列表接口从 Flask 迁至 FastAPI + SQLAlchemy 2.0，上线 20 分钟就触发告警。P99 延迟从 85ms 飙至 1,420ms，日志刷满 `MissingGreenlet`，连接池长期打满。复盘后发现，根因是把同步 ORM 习惯直接搬进了异步链路。

本文基于真实生产复盘，拆解 FastAPI 集成 SQLAlchemy 2.0 异步栈的关键边界：连接池调优、AsyncSession 生命周期、依赖注入分层、`lazy="raise"` 防御、N+1 拦截、并发隔离与压测对比，结尾附六个高频坑和上线检查清单。

## 一、迁移踩坑复盘与架构全貌

### 1.1 一次周五晚间的雪崩复盘

迁移前该接口日均调用 680 万次、峰值 QPS 约 420，Flask 同步模式稳定运行两年。大促前切到 FastAPI + `uvicorn` + `asyncmy` + SQLAlchemy 2.0，压测库只有 200 条测试数据，单机轻松跑出 1,800 QPS，让我们误判了风险。

切流 30% 后，真实账号普遍挂着 18～35 条明细与优惠券，问题集中爆发。序列化先触发 `MissingGreenlet` 报大量 500；补丁改成预加载后，同一请求内误用 `asyncio.gather` 又引发连接并发冲突。

同时我们照搬同步时代的连接池配置：4 worker 各开 `pool_size=20, max_overflow=30`，4 副本理论连接上限 800，直接撞爆 RDS 的 `max_connections=600`。

### 1.2 异步链路核心架构与流转

要想不再重复踩坑，必须先理清一次异步 HTTP 请求在 FastAPI 与 SQLAlchemy 2.0 之间的完整边界。核心原则只有一句话：事件循环绝不能被阻塞，一个 Session 绝不能跨协程并发使用。

```mermaid
flowchart LR
    A[HTTP 请求进入] --> B[FastAPI 路由层]
    B --> C[Depends 获取 AsyncSession]
    C --> D[Service 编排与事务边界]
    D --> E[Repository 执行 Select]
    E --> F[AsyncEngine 连接池]
    F --> G[(MySQL / PostgreSQL)]
    G --> E
    D --> H{异常或正常}
    H -->|正常| I[commit 并归还连接]
    H -->|异常| J[rollback 并归还连接]
    I --> K[Pydantic 序列化响应]
    J --> K
```

这条链路里，所有 IO 等待点都必须显式出现 `await`。一旦某个属性访问在没有 `await` 的上下文里偷偷触发数据库查询，SQLAlchemy 就会因为缺少 greenlet 桥接而直接报错。

同步 ORM 和异步 ORM 在关键行为上有本质区别，提前对齐认知能省掉 80% 的返工时间。

|对比维度|同步 1.4|异步 2.0|工程影响|
|---|---|---|---|
|执行引擎|`create_engine`+`pymysql`|`create_async_engine`+`asyncmy`|全链路异步驱动|
|会话对象|`Session`|`AsyncSession`|禁止全局共享|
|懒加载|默认允许隐式 SQL|报 `MissingGreenlet`|显式预加载/`raise`|
|提交过期|过期后自动重查|重查直接报错|`expire_on_commit=False`|
|查询写法|`session.query()`|`select()` 风格|统一用 `execute`|
|并发共享|线程内相对安全|严禁跨 `gather` 共享|每任务独立 Session|

## 二、异步引擎与连接池精细配置

### 2.1 连接池参数与超时取舍

异步服务最容易犯的错误，是以为“协程多 = 连接池要开得很大”。事实恰恰相反，单个事件循环里同时真正处于数据库执行态的请求通常并不多，过大的连接池反而会放大数据库端的上下文切换和锁争用。

我们的经验公式是先看数据库总连接配额，留出 20% 给后台任务、监控与运维直连，再把剩余额度按 `(副本数 × worker 数)` 平均分配。例如数据库 `max_connections=600`，预留 120，跑 6 个 Pod、每个 Pod 2 个 uvicorn worker，总 worker 数为 12，单 worker 硬上限就是 40。

按这个上限反推，我们通常设 `pool_size=15`、`max_overflow=25`，平时常驻 15 条连接减少握手开销，突发流量最多弹性扩到 40 条。下面是一份经过线上验证的引擎初始化代码。

```python
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine

engine = create_async_engine(
    DATABASE_URL,
    echo=False,
    pool_size=15,
    max_overflow=25,
    pool_timeout=3.0,
    pool_recycle=1800,
    pool_pre_ping=True,
    connect_args={"connect_timeout": 5},
)

AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    expire_on_commit=False,
    autoflush=False,
    class_=AsyncSession,
)
```

这里有三个极易被忽略的细节。第一，`pool_timeout` 不要沿用默认的 30 秒。如果请求等连接等了 30 秒，上游网关早就超时断开了，数据库恢复后还会被堆积的无效请求二次冲垮。设成 3 秒快速失败配合上游重试或降级，系统韧性高得多。

第二，`pool_recycle=1800` 必须小于 MySQL 的 `wait_timeout` 以及云厂商 LB 的空闲断开时间。我们遇到过云上 SLB 在 900 秒静默断连的情况，于是把 `pool_recycle` 下调到了 600 秒，同时保留 `pool_pre_ping=True` 做兜底探测。

第三，`pool_pre_ping=True` 每次归还借出时会多一次极轻量的 `SELECT 1`，在局域网 RDS 场景下耗时仅 0.2ms～0.4ms。用这点开销换掉早高峰“Server has gone away”报错，这笔买卖非常划算。

### 2.2 驱动选型与生产环境调优

MySQL 生态里异步驱动主要有 `aiomysql` 和 `asyncmy`。我们压测下来，基于 Cython 编写的 `asyncmy` 在高并发小查询场景下比纯 Python 的 `aiomysql` CPU 占用低 22% 左右，序列化开销也更小。

PostgreSQL 生态则几乎没有悬念，首选 `asyncpg`。不过要注意 `asyncpg` 默认开启了 prepared statement 缓存，若前端经过了 PgBouncer 的 transaction pooling 模式，必须把 `statement_cache_size` 设为 0，否则会出现 `prepared statement already exists` 报错。

|参数|默认|推荐值|调节依据|
|---|---|---|---|
|`pool_size`|5|10～20|按单 worker 常驻并发设定|
|`max_overflow`|10|15～25|总和受 DB 连接上限约束|
|`pool_timeout`|30s|2s～5s|小于网关超时防雪崩排队|
|`pool_recycle`|-1|600s～1800s|小于 DB/LB 空闲断开时间|
|`pool_pre_ping`|False|True|极低开销规避断连报错|
|`echo`|False|False|生产禁开，改用事件监听|

为了避免不同环境硬编码，建议把池参数全部抽到 Kubernetes ConfigMap 与环境变量里，并在发布前用公式自动校验总连接上限。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-api-db-config
data:
  DB_DRIVER: "mysql+asyncmy"
  UVICORN_WORKERS: "2"
  DB_POOL_SIZE: "15"
  DB_MAX_OVERFLOW: "25"
  DB_POOL_TIMEOUT_SEC: "3"
  DB_POOL_RECYCLE_SEC: "600"
  DB_PRE_PING: "true"
  DB_SLOW_QUERY_MS: "200"
```

算一笔账：6 副本 × 2 worker × (15 + 25) = 480，刚好低于 600 的 80% 安全红线。每当运维或业务方要求扩容副本数时，流水线就能立刻拦截并提醒评估数据库承载力。

## 三、异步 Session 边界与事务设计

### 3.1 每次请求一个会话的原则

在异步 Web 服务中，AsyncSession 的黄金法则是 **request-scoped**：每个 HTTP 请求创建独立的 AsyncSession，请求结束时关闭并归还连接池。绝对不能把 Session 放到模块级变量、全局缓存或者 FastAPI `app.state` 里复用。

更隐蔽的一种错误，是在路由里返回一个携带 ORM 实例的生成器，或者启动 `BackgroundTasks` 时把当前请求的 `session` 传进去。响应发出后依赖项的 `finally` 块已经关闭了会话，后台任务一执行立刻炸出 `ResourceClosedError`。

正确做法是后台任务只接收业务主键（例如 `order_id: int`），在任务内部重新打开自己的 `async with AsyncSessionLocal() as session:` 块。

### 3.2 读写分离与事务提交边界

很多同学喜欢在 `get_db` 依赖里写 `async with session.begin(): yield session`，让框架自动管理事务。这在简单 CRUD 项目里很清爽，但一旦遇到复杂业务就会露出破绽。

比如一个下单接口要先后执行“查库存 → 调第三方风控 HTTP → 扣库存写订单 → 发 MQ 通知”。如果整个请求都包在同一个数据库事务里，风控接口抖动 2 秒，数据库连接和行锁就白白被占住 2 秒。并发稍微上来，连接池和 InnoDB 锁等待就会同时爆表。

我们现在的标准规范是：**依赖层只负责创建与清理 Session（必要时兜底 rollback），真正的写事务由 Service 层显式用 `async with session.begin():` 圈定最小范围**。外部 RPC、缓存预热、文件上传全部挪出事务之外。

```python
from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        try:
            yield session
        except Exception:
            if session.in_transaction():
                await session.rollback()
            raise
```

顺便提醒一句：不要把所有 `GET` 查询也强行开启写事务，更不要在事务提交后忘记判断状态就重复调用 `commit()`。在 SQLAlchemy 2.0 中，哪怕只执行了一条 `SELECT`，它也会自动启用 autobegin 事务，因此在只读请求结束时正常退出 `async with` 块，框架会自动发回滚/重置连接状态，不会留下悬挂事务。

### 3.3 关掉提交后属性过期的原因

`expire_on_commit` 默认为 `True`，这是同步 ORM 时代“怕你读到脏数据”的保守设计。一旦执行 `await session.commit()`，内存里那个 `order` 对象的所有字段标记为过期，哪怕你只是接着读一下 `order.id` 或 `order.status` 来构造 HTTP 响应，SQLAlchemy 都会试图偷偷发一条 `SELECT`。

在异步模式下，这个隐式重查没有绿线程上下文，结果百分百触发 `MissingGreenlet`。

把 `expire_on_commit=False` 配进 `async_sessionmaker` 后，提交完对象字段依然稳稳留在内存里，可直接传给 Pydantic `model_validate` 返回。如果确实存在数据库端触发器或 `onupdate` 生成的新值，就在提交后显式调用一次 `await session.refresh(order, attribute_names=["updated_at"])`，精准可控又安全。

## 四、FastAPI 依赖注入与分层设计

### 4.1 依赖项与中间件分工策略

不少团队尝试在 Starlette `BaseHTTPMiddleware` 里开启和关闭 AsyncSession，然后塞进 `request.state.db`。我们实测踩过一个大坑：当请求体流式响应（StreamingResponse）或遇到客户端提前断开时，中间件生命周期与路由异常传播不一致，会导致连接偶尔无法按预期归还，运行几天后连接池缓慢泄漏。

相比之下，FastAPI 原生的 `Depends(get_db)` 绑定在路由执行栈内，生命周期非常确定，并且支持在单个请求内的多个子依赖间自动复用同一个 Session 实例（得益于 `use_cache=True` 默认值）。

因此我们的分工很明确：中间件只做无状态的链路追踪、耗时打点、异常兜底和限流；数据库连接、鉴权上下文、事务句柄一律走 `Depends`。

### 4.2 仓储层与服务层职责划分

清晰的分层不仅为了代码好看，更是为了守住 Session 边界。我们把数据库操作收口在三层结构里，严格规定谁能碰什么。

首先是 **Router 层**，只负责解析 Pydantic 入参、校验权限、调用 Service、返回响应 schema。Router 里绝对不允许出现 `select()` 或 `session.execute()`。

其次是 **Service 层**，负责业务规则编排、外部 RPC 调用、缓存读写和显式事务边界（`async with session.begin():`）。Service 可以拿到 `AsyncSession` 并把它传给多个 Repository，确保它们参与同一个本地事务。

最后是 **Repository 层**，只负责拼接 SQLAlchemy 2.0 `select`/`insert`/`update` 语句并执行查询，**绝对禁止在 Repository 里调用 `commit()` 或 `rollback()`**。否则两个 Repo 组合在一起时，第一个提前提交了，第二个报错就无法整体回滚，直接造成账务不一致。

## 五、ORM 建模与异步懒加载陷阱

### 5.1 2.0 声明式映射新写法

SQLAlchemy 2.0 最值得升级的特性是完整的类型标注支持。过去 `Column(Integer, nullable=False)` 写法让 mypy 和 IDE 经常推导出模糊类型，现在统一改为 `Mapped[T]` 与 `mapped_column()`，编译期就能拦截一大半空值异常。

更关键的是，我们在**所有关系字段** `relationship()` 上强制加上 `lazy="raise"`。为什么要这么“激进”？因为宁愿在开发单测阶段立刻炸出报错，也绝不让任何隐式查询溜进生产环境。

```python
from sqlalchemy import ForeignKey, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship

class Base(DeclarativeBase): pass

class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(index=True)
    items: Mapped[list["OrderItem"]] = relationship(
        back_populates="order", lazy="raise"
    )

class OrderItem(Base):
    __tablename__ = "order_items"
    id: Mapped[int] = mapped_column(primary_key=True)
    order_id: Mapped[int] = mapped_column(ForeignKey("orders.id"), index=True)
    sku: Mapped[str] = mapped_column(String(64))
    order: Mapped[Order] = relationship(back_populates="items", lazy="raise")
```

这套约定落地后，新同学只要写漏了 `.options(selectinload(Order.items))`，本地跑 `pytest` 第一秒就能看到清晰的 `InvalidRequestError: 'Order.items' is not available due to lazy='raise'`，根本没机会带病上线。

### 5.2 缺失绿色线程异常机理

为什么 `MissingGreenlet` 如此高频？从原理上讲，SQLAlchemy 内部复用了一套同步的核心协议栈，它通过 `greenlet` 协程库在异步驱动和同步方法之间做栈切换。

只有在 `await session.execute(...)` 或 `await session.run_sync(...)` 这些明确的入口内，框架才会建立 greenlet 桥接。一旦代码离开这些入口——比如在 FastAPI 的 `response_model` 序列化阶段读取 `order.items`——此时已经回到了纯 asyncio 事件循环，栈上没有可用的 greenlet。

SQLAlchemy 想发 SQL 却无法挂起当前协程，只能抛 `MissingGreenlet` 保命。理解这一点就会明白：网传的“套一层 `run_sync` 强行读关系属性”只是掩盖问题，真正治本的方法永远是显式预加载并配合 Pydantic DTO 输出。

## 六、N+1 查询定位与预加载治理

### 6.1 SQL 日志与计数拦截器

解决 N+1 最难的不是改代码，而是“在开发和测试阶段及时发现它”。人眼看代码很容易漏掉嵌套循环里的关联读取，但机器计数永远不会说谎。

我们在 SQLAlchemy 同步引擎层（即 `engine.sync_engine`）挂载了一个轻量的 `before_cursor_execute` 监听器，用 `contextvars.ContextVar` 统计当前请求到底发了多少条 SQL。测试环境里只要单请求 SQL 超过 8 条，CI 直接断言失败；生产环境则采样打点并上报超阈值告警。

```python
import time
from contextvars import ContextVar
from sqlalchemy import event

sql_cnt: ContextVar[int] = ContextVar("sql_cnt", default=0)
sql_t0: ContextVar[float] = ContextVar("sql_t0", default=0.0)

@event.listens_for(engine.sync_engine, "before_cursor_execute")
def _before(conn, cur, stmt, params, ctx, many):
    sql_cnt.set(sql_cnt.get() + 1)
    sql_t0.set(time.perf_counter())

@event.listens_for(engine.sync_engine, "after_cursor_execute")
def _after(conn, cur, stmt, params, ctx, many):
    ms = (time.perf_counter() - sql_t0.get()) * 1000
    if ms >= 200:
        logger.warning("slow_sql=%.1fms %s", ms, stmt[:160])
```

配合一个超轻量的请求中间件，在响应结束时把 `request_id`、路由模板、总耗时和 `sql_count` 打成结构化 JSON 日志，几分钟就能把线上所有 SQL 爆炸的接口按严重程度排好序。

```json
{
  "event": "http_sql_summary",
  "trace_id": "9f8c21ab7e34",
  "route": "/api/v1/orders",
  "method": "GET",
  "status": 200,
  "duration_ms": 184.6,
  "sql_count": 23,
  "threshold_exceeded": true
}
```

### 6.2 三种预加载策略横向对比

抓出 N+1 之后，SQLAlchemy 2.0 提供了多种预加载（eager loading）武器。很多同学不管三七二十一全用 `joinedload`，结果一对多查出大量笛卡尔积重复行，内存和网络带宽反而爆了。

正确的选型取决于关系基数（一对一 vs 一对多）和分页需求，下面是我们团队的实战对照表。

|策略|SQL 特点|适用场景|分页安全|注意|
|---|---|---|---|---|
|`joinedload`|单条 `LEFT JOIN`|多对一/一对一|一对多会错乱|需 `.unique()` 防膨胀|
|`selectinload`|`主查 + IN(...)`|一对多/多对多|完全安全|页大小建议 <=200|
|`subqueryload`|嵌套子查询|旧版一对多|安全但偏重|优先 `selectinload`|
|`contains_eager`|复用显式 JOIN|过滤+加载同表|留意重复行|避免重复 JOIN|
|列投影 `select`|按需取列|列表/聚合页|最优|不构建 ORM 实例|

改写前后的 SQL 差距有多夸张？假设一页拉取 20 个订单及每个订单下的明细，N+1 会发出 21 次网络往返，而 `selectinload` 只需 2 次，且都能精准命中索引。

```sql
-- 治理前：N+1（1 次主查 + 20 次子查，21 次 RTT）
SELECT id, order_no, user_id FROM orders WHERE user_id = 10086 LIMIT 20;
SELECT id, order_id, sku FROM order_items WHERE order_id = 9001;
SELECT id, order_id, sku FROM order_items WHERE order_id = 9002;
-- ... 重复 20 次

-- 治理后：selectinload（固定 2 次 RTT，命中联合索引）
SELECT id, order_no, user_id FROM orders WHERE user_id = 10086 LIMIT 20;
SELECT id, order_id, sku FROM order_items WHERE order_id IN (9001, 9002, ...);
```

如果订单表和明细表都在 `order_id` 上建有联合索引，这 2 次查询的总执行时间通常不到 4ms，彻底告别延迟尖刺。

### 6.3 列表分页与聚合优化技巧

除了关联预加载，列表接口还有两个隐藏杀手。一个是深分页 `OFFSET 50000 LIMIT 20`，二是每页都顺手跑一次 `SELECT COUNT(*) FROM orders` 把几百万行扫一遍。

我们的做法很务实：移动端瀑布流全面改用游标分页（`WHERE id < :last_id ORDER BY id DESC LIMIT 20`）；后台管理页保留页码但把超过 1 万行的总数提示改成“10000+”，或者走 Redis 缓存异步更新的近似总数。

另外，只读列表接口强烈建议直接 `select(Order.id, Order.order_no, Order.status)` 返回轻量 tuple/dict，而不是把 30 多个字段、含大 JSON 的完整 ORM 对象全部反序列化进内存。实测单这一项就能让列表接口 CPU 消耗再降 28%。

## 七、并发任务隔离与性能压测实录

### 7.1 并发任务的会话隔离策略

切换到 FastAPI 后，大家最喜欢用 `asyncio.gather()` 并行拉取用户基础信息、订单列表、优惠券数量，觉得“一次并发，耗时取最大值”。但如果你把同一个 `session` 同时传给了三个协程，生产环境一定会随机报错。

原因很简单：SQLAlchemy 明确规定 `AsyncSession` 不是协程安全的。同一时刻一个底层数据库连接只能跑一条指令，两个协程抢着在同一个 Session 上 `execute`，轻量级表现是状态机错乱，严重时会触发连接污染甚至读到错位结果集。

正确姿势只有两种。第一种是各自独立借用连接：每个并发子任务内部自己 `async with AsyncSessionLocal() as sub_session:`，适合真正耗时且彼此无事务依赖的只读查询；第二种是如果并发数很高但单查很快，干脆顺序 `await` 或者改写成单条 SQL 批量查，省得一次 HTTP 请求同时抢占 3 个连接反而加速连接池枯竭。

我们曾经把详情页里的 `gather(get_order, get_items, get_logs, get_coupon)` 4 个并发查库改成了“1 次 `selectinload` + 1 次独立异步查券”，单请求同时占用连接数从 4 降到 1，总 QPS 反而从 520 提升到了 1,380。

### 7.2 压测结果与指标前后对比

所有优化落地后，我们在同规格预发环境（4 台 2C4G 容器 + RDS MySQL 8.0 4C8G，库内灌入 120 万订单、480 万明细）进行了 15 分钟持续压测。

```bash
# 1. 运行 N+1 单测门禁，确认核心接口 SQL 数 <= 5
pytest tests/test_sql_budget.py -q --maxfail=1

# 2. 使用 wrk 压测订单列表接口（12 线程，200 并发连接，持续 5 分钟）
wrk -t12 -c200 -d300s --latency -H "Authorization: Bearer $TOKEN" \
  "https://staging-api.example.com/api/v1/orders?page=1&size=20"
```

把治理前（初版迁移）、中级治理（加 `selectinload` + 调池参数）、完整治理（`lazy="raise"` + 列投影 + 移除无意义 `gather` + 游标分页）三组数据拉到一张表里，提升一目了然。

|指标|初版迁移|预加载+调池|完整治理版|改善|
|---|---|---|---|---|
|QPS|186|742|1,295|+596%|
|P50|112 ms|34 ms|19 ms|-83%|
|P99|1,420 ms|148 ms|58 ms|-96%|
|平均 SQL 数|22.4 条|3.0 条|2.0 条|-91%|
|错误率|4.82%|0.03%|0.00%|清零|
|MySQL CPU|94%|51%|32%|-66%|

最直观的体感不是 QPS 翻了多少倍，而是业务大促当天数据库 CPU 曲线稳得像一条直线，再也没有半夜被连接池打满的电话叫醒。

## 八、六个高频坑与上线前检查清单

### 8.1 生产环境六个高频踩坑

把这次迁移和后续十几个微服务的复盘浓缩成六个高频坑，新项目启动前照着避雷能少走半年弯路。

|编号|高频坑现象|根本原因|修复动作|
|---|---|---|---|
|坑1|`MissingGreenlet`|提交过期或隐式懒加载|`expire_on_commit=False`+`lazy="raise"`|
|坑2|`gather` 连接冲突|跨协程共享 `AsyncSession`|每协程独立开会话或批量查询|
|坑3|后台任务报会话关闭|传入路由注入的 `session`|仅传 ID，任务内自建新会话|
|坑4|连接池打爆数据库|未乘 `副本 × worker`|按配额 80% 反推池上限|
|坑5|一对多分页条数错乱|JOIN 笛卡尔积截断|改 `selectinload` 或加 `.unique()`|
|坑6|长事务拖垮连接池|事务内包 HTTP/MQ 调用|外部 IO 全部移出事务块|

### 8.2 灰度发布上线前检查清单

每次 FastAPI + SQLAlchemy 2.0 新服务上线或大版本重构前，我们会逐条核对下面十项，全部打勾才允许切流。

|序号|检查项|验收标准|
|---|---|---|
|1|总连接数|`副本×workers×(pool+overflow)<=DB×0.8`|
|2|池超时保活|`timeout<=5s`、`recycle<wait_timeout`、`pre_ping=True`|
|3|会话配置|`async_sessionmaker` 设 `expire_on_commit=False`|
|4|防御懒加载|所有 `relationship()` 声明 `lazy="raise"`|
|5|事务边界|Repo 零 `commit()`，事务内无外部 RPC/MQ|
|6|并发隔离|`asyncio.gather` 无共享同一 Session|
|7|后台任务|`BackgroundTasks` 不传 ORM 对象或会话|
|8|SQL 门禁|核心列表/详情单测 SQL <= 5 条|
|9|慢 SQL 观测|已挂执行监听并输出结构化日志|
|10|真实压测|造足 1:N 关联真实量级数据后再压测|

异步 ORM 的本质并不是“把 `def` 改成 `async def` 就能变快”，而是逼迫我们把每一个 IO 边界、每一个连接借还、每一个事务起止都摊在明面上。把边界守稳了，FastAPI + SQLAlchemy 2.0 确实是当下 Python 后端生态里兼顾开发效率与高并发性能的黄金组合。
