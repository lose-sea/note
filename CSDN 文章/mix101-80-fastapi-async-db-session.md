# FastAPI 异步数据库会话实战

> 一个 FastAPI 服务压到 300 并发时，p99 从 40ms 跳到 2.3 秒；`pg_stat_activity` 里却只有 11 条活跃连接，慢查询日志一条都没有。路由写的是 `async def`，里面调的却是同步 `Session.query`。这种"看起来异步"的代码，是我这两年被问得最多的一类事故。

上面这个组合在中小团队里太常见了：教程示例是同步的，而你又确实需要异步吞吐。于是把 `def` 改成 `async def`，测试环境一切正常，压测一上来就现形。

我用三周把一个日均 4,000 万次查询的服务从同步换成异步，中间踩了连接池耗尽、事务悬挂、流式结果集提前关闭三类问题，也交了不少学费。

这篇文章把改造拆成八段：现象定位、引擎搭建、会话作用域、池容量、事务边界、流式结果、压测数据、坑与清单。所有参数都是生产环境跑出来的值，可以直接对照。

## 一、同步驱动如何卡死事件循环

### 1.1 一次故障的完整复盘

服务上线第三天，订单详情接口的 p99 从 40ms 涨到 2.3 秒。第一反应是查数据库，结果很意外：CPU 只用了 12%，数据库活跃连接 11 条，慢查询一条都没有。

真正的问题在应用侧。事件的循环只有一个线程，当它被同步 `socket.recv` 占住时，其他协程全部排队——不是变慢，是不动。

我用 `py-spy dump` 抓了三次栈，每次都能看到主线程停在同一个位置：同步驱动的接收调用。

最硬的证据是扩容曲线：并发从 30 提到 60 再到 120，QPS 只从 1,180 走到 1,210，几乎不动，而 p99 按 1:2:4 线性翻倍。系统里存在明显的串行点，这个串行点就是事件循环本身。

更麻烦的是它极难在测试环境复现。一个人点几次、甚至 20 并发都能跑出 40ms，因为排队队列还短。只有并发数超过事件循环的单轮处理能力时，排队才会变成数量级问题。

```python
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session

router = APIRouter()

@router.get("/orders/{oid}")
async def get_order(oid: int, db: Session = Depends(get_sync_db)):
    # 同步驱动：整个查询期间占住事件循环，其他协程无法推进
    order = db.query(Order).filter(Order.id == oid).one_or_none()
    return order
```

这十几行代码在同步框架里完全正确，放进 `async def` 就是灾难。`query()` 走的是阻塞 socket，SQLAlchemy 的同步 `Session` 也不会主动把控制权交回事件循环。

### 1.2 线程池不是万能解

有人说包一层 `run_in_threadpool` 就完了。可以，但代价被严重低估。

Starlette 默认线程池上限 40（anyio 的 `default_thread_limiter`）。单次查询 8ms 的话，理论上限约 5,000 QPS，看着很宽裕。

问题在于线程池和数据库连接池是两个独立瓶颈。线程池 40、`pool_size=5` 时，35 个线程在等池，真实吞吐由池决定，线程只额外贡献了上下文切换开销。

我们的实测：同一个接口改成 `run_in_threadpool`，QPS 从 1,190 提到 2,050，但 p99 还在 900ms 附近晃。换成 asyncpg 之后，QPS 到 6,400，p99 78ms。

差距不在"有没有异步"，而在整条链路有没有真正异步。

| 组合 | 并发 200 的 QPS | p99 | 事件循环阻塞 |
|---|---|---|---|
| `async def` + 同步驱动 | 1,190 | 2,300ms | 严重 |
| `async def` + 线程池包装 | 2,050 | 920ms | 轻微 |
| `async def` + asyncpg + `run_sync` 混用 | 3,100 | 240ms | 偶发 |
| `async def` + asyncpg 全链路 | 6,400 | 78ms | 无 |

### 1.3 阻塞的三种信号

判断"假异步"不用读全部代码，看三个信号就够了，十分钟能定性。

信号一：QPS 随并发不涨。并发翻倍而吞吐持平，说明存在单点串行，且串行点在请求路径上。

信号二：CPU 低、延迟高，且 `pg_stat_activity` 的 active 数远小于并发数。数据库没满，应用却在等。

信号三：`py-spy dump` 里同一个同步接收栈反复出现，尤其出现在 `uvicorn` 的主线程上。

```bash
# 抓一次栈，看主线程卡在哪
py-spy dump --pid $(pgrep -f "uvicorn app.main")

# 同时看连接池状态：pool_size=5 时，
# 并发 32 只有 5 条在跑，剩下 27 个在等池
```

两个信号同时成立，基本可以判定事件循环被阻塞，不必再猜是否数据库慢、是否网络抖动。

我的习惯是先在预发环境按 120 并发跑满 60 秒，同时开三个终端分别盯 `py-spy`、`pg_stat_activity` 和网关的 p99 曲线。三份数据并排看，定位时间通常能压进十分钟以内。

## 二、异步引擎与驱动的选择

### 2.1 驱动链路的正确组合

异步链路要四段全异步：驱动（asyncpg）、dialect（`postgresql+asyncpg`）、引擎（`create_async_engine`）、会话（`AsyncSession`）。少一段就退化成同步。

最常见的错是 URL 写成 `postgresql://` 却用 `create_async_engine`，启动即抛 `InvalidRequestError`，报错信息里会明确要求 async 驱动。

第二种更隐蔽：URL 和引擎都对，但代码里 `from sqlalchemy.orm import Session`，拿到的是同步会话，第一个惰性加载就报 `MissingGreenlet`。

`MissingGreenlet` 的含义是"在非 greenlet 上下文里触发了惰性 IO"。它八成来自访问未加载的 relationship，而不是查询本身写错了。

| 场景 | URL 前缀 | 引擎 | 说明 |
|---|---|---|---|
| 生产异步 | `postgresql+asyncpg` | `create_async_engine` | 推荐，全链路异步 |
| 同步遗留 | `postgresql+psycopg2` | `create_engine` | 必须走线程池 |
| 测试用 SQLite | `sqlite+aiosqlite` | `create_async_engine` | 池参数不生效 |
| MySQL 异步 | `mysql+aiomysql` | `create_async_engine` | 注意事务隔离级别 |

### 2.2 引擎参数与池默认值

默认参数对线上服务几乎一定不够：`pool_size=5`、`max_overflow=10`、`pool_timeout=30`。池太小，超时太长。

我把 `pool_timeout` 压到 3 秒。理由很直接：等连接超过 3 秒，这个请求的 SLA 已经废了，早点失败好过把网关一起拖死。

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker

engine = create_async_engine(
    "postgresql+asyncpg://app:pwd@pg:5432/shop",
    pool_size=15,
    max_overflow=3,
    pool_timeout=3,
    pool_recycle=1800,
    pool_pre_ping=True,
    connect_args={"timeout": 5},
)

SessionLocal = async_sessionmaker(engine, expire_on_commit=False)
```

`echo=False` 也不是随手写的。开启后每条 SQL 都要走一次日志格式化，我在压测里量到 QPS 掉 8% 左右，而且日志量足以把磁盘写满。

`expire_on_commit=False` 是异步场景的必需品。默认提交后对象属性过期，后续访问会触发隐式 IO，直接撞上 `MissingGreenlet`。

`pool_pre_ping=True` 每次借出前探活一次，成本约 0.2ms，但能挡掉被负载均衡或云厂商悄悄掐掉的空闲连接——这类故障排查起来非常费时间。

### 2.3 会话工厂的写法

不要再 `SessionLocal()` 直接 new。`async_sessionmaker` 是工厂，`async with` 才是会话的生命周期边界。

一个 `AsyncSession` 不是线程安全的，也不能在协程间共享。它内部持有一个连接和一份身份映射，共享必然导致事务串线，症状是"提交了但没生效"。

池参数必须按 worker 数算，不能孤零零写一个数字。这就是下面配置里 `max_conns` 那一行的意义。

```yaml
db:
  url: postgresql+asyncpg://app:pwd@pg:5432/shop
  pool:
    size: 15
    max_overflow: 3
    timeout: 3
    recycle: 1800
  app:
    workers: 4
    max_conns: 4 * (15 + 3)   # 72 <= PG 可用连接数的 80%
```

## 三、会话生命周期与请求作用域

### 3.1 依赖注入的三种写法

三种写法我都用过：路由内 `async with`、`Depends` 里 `yield`、以及纯中间件。日常推荐第二种，作用域清晰，也方便在测试里覆盖。

关键在于 `yield` 之后的异常分支。如果依赖里不 rollback，异常会带着未结束的事务回到池里，连接是"脏"的。

我见过最隐蔽的版本是 `finally` 里只 `close()` 不 `rollback()`。Postgres 侧显示 `idle in transaction`，半小时后连接池被这种连接吃光。

```python
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db() -> AsyncSession:
    async with SessionLocal() as session:
        try:
            yield session
        except BaseException:
            # 客户端断开走的是 BaseException，必须捕获
            await session.rollback()
            raise
```

注意这里抓的是 `BaseException` 而不是 `Exception`。`CancelledError` 属于 `BaseException`，而客户端断开恰恰最需要回滚。

还有一个细节是依赖的解析顺序。FastAPI 按参数声明顺序求解依赖，会话依赖应当排在只读配置之后，避免先占一条连接再去做权限校验。说白了：越贵的资源越晚拿。

### 3.2 请求级会话的边界

一个请求一个会话，是这个模型的基本假设。它带来两个副作用：长事务，以及跨阶段的状态被意外持有。

流式响应里尤其危险。`StreamingResponse` 的生成器在响应过程中持续查询，而请求级会话要等响应结束才关闭，连接会被占很久。

我的规矩写进了团队规范：普通 CRUD 用请求级会话；流式、后台任务、批处理一律另开。这条线比任何个人记忆都可靠。

### 3.3 后台任务的会话

`BackgroundTasks` 在响应发出之后执行，这时依赖注入的会话通常已经关闭，复用会拿到 `Session is closed` 或 `ResourceClosedError`。

正确做法是在任务内部重新 `async with SessionLocal()`，并显式 `commit()`。我还会给后台任务的会话单独设 `statement_timeout`，防止一条慢 SQL 把整个池拖住。

```mermaid
flowchart TD
    A[请求进入] --> B[依赖注入开会话]
    B --> C{业务是否提交}
    C -->|成功| D[commit 并归还连接]
    C -->|异常| E[rollback 并归还连接]
    D --> F[响应返回]
    E --> F
    F --> G{流式或后台任务}
    G -->|是| H[另开会话, 内部关闭]
    G -->|否| I[结束]
```

图里最容易忽略的是 `E` 那条边：异常路径必须归还连接，否则池里的连接数会随着错误率缓慢泄漏，一周后才暴露。

## 四、连接池容量与并发模型

### 4.1 池大小怎么算出来

池大小不该拍脑袋。经验公式：单 worker 池上限 × worker 数 ≤ 数据库可用连接数 × 0.8。

我们的实际情况：4 个 uvicorn worker，PG 的 `max_connections=100`，管理连接和备份占 10，可用 90，留 20% 余量得 72。72 ÷ 4 = 18，于是取 `pool_size=15, max_overflow=3`。

`max_overflow` 我只给池大小的 20% 左右。它本质是应急名额，给多了等于默认放大池，反而把容量规划问题掩盖到下一次故障。

### 4.2 溢出与超时参数

三个超时必须一起调：`pool_timeout`（等连接）、`connect_args.timeout`（建连）、`statement_timeout`（单条 SQL）。

三者之和要小于网关超时。我们网关 15 秒，我取 3 + 5 + 8 = 16，看似超了，实际这三个阶段互斥，不会叠加，但单条 SQL 的 8 秒必须在网关断开之前返回。

| 参数 | 默认值 | 生产取值 | 依据 |
|---|---|---|---|
| `pool_size` | 5 | 15 | 72 ÷ 4 worker 再留余量 |
| `max_overflow` | 10 | 3 | 约为池的 20% |
| `pool_timeout` | 30s | 3s | 超过 3 秒已无 SLA 意义 |
| `pool_recycle` | -1 | 1800s | 小于云厂商空闲回收 3600s |
| `statement_timeout` | 0 | 8s | 小于网关 15s |

还有一条容易被忽略：`pool_recycle` 必须小于中间件和云厂商的空闲回收时间。我们的 RDS 代理在 3600 秒回收空闲连接，池设 1800 秒，才能保证每次借出的连接都是活的。

### 4.3 池耗尽的排查路径

池耗尽通常不直接报错，而是延迟曲线阶梯上升：每 3 秒一批尖峰，正好等于 `pool_timeout`，然后抛 `TimeoutError: QueuePool limit`。

```sql
SELECT state, wait_event_type, count(*)
FROM pg_stat_activity
WHERE datname = 'shop'
GROUP BY state, wait_event_type
ORDER BY count(*) DESC;
```

读这张结果表有两个方向：`idle in transaction` 多，说明事务没关；`active` 多且 `wait_event_type='ClientRead'`，说明数据库在等客户端，通常是 Python 侧在处理大结果集。

第二种情况常被误判成"数据库忙"。其实数据库早查完了，只是应用一直在读 socket。

## 五、事务边界与回滚的正确姿势

### 5.1 谁负责提交事务

`AsyncSession` 默认 `autobegin`，第一次查询就开启事务。这意味着"忘记提交"的后果是事务悬挂，而不是自动提交。

我的约定：依赖层只负责 rollback 和 close，提交交给业务层显式 `await session.commit()`。一次请求可能包含多个独立事务，统一提交会把无关写操作绑在一起。

这条边界如果不明确，代码会慢慢演化成"谁都不敢提交、谁都怕提交错"的状态。

反过来说，如果业务层不提交、依赖层也不提交，事务会一直挂到会话关闭。`close()` 时 SQLAlchemy 确实会回滚，但回滚前那段时间连接仍被占着，高并发下足够把池吃穿。

### 5.2 嵌套事务用保存点

需要"部分失败不影响整体"时，用 `begin_nested()`，它生成 SAVEPOINT。异步下同样用 `async with`，退出时自动释放。

```python
async def place_order(session, payload):
    order = Order(**payload)
    session.add(order)
    await session.flush()          # 拿到 order.id，但不提交

    async with session.begin_nested():   # SAVEPOINT
        try:
            await apply_coupon(session, order)
        except CouponError:
            pass                       # 只回滚优惠券这一段

    await session.commit()             # 外层统一提交
```

容易出错的是 `rollback()` 和保存点回滚混用。`rollback()` 会把整个事务（含外层）一起废掉，而 `begin_nested` 上下文退出只回滚内层。

### 5.3 异常路径的清理

异步事务最怕的不是报错，是报错之后连接没回收。`CancelledError` 走的是 `BaseException` 分支，`except Exception` 抓不到。

所以依赖里必须覆盖 `BaseException`，或者干脆用 `try/finally` + `await session.close()`，让 close 负责兜底。

我吃过这个亏：一次压测中途中断，池里 15 条连接全卡在 `idle in transaction`。服务表面正常，实际每个新请求都在等池超时，报错却指向"数据库连接超时"。

## 六、流式结果集的正确用法

### 6.1 游标与流式语义

`session.stream()` 返回服务端游标，不会一次把结果全取到内存，但它也不会自动分批——必须配 `yield_per`。

`yield_per=2000` 是我实测的平衡点：每批约 2,000 行，内存可控，往返次数也不至于太碎。

```python
async def iter_orders(session, since):
    stream = await session.stream(
        select(Order.id, Order.amount)
        .where(Order.created_at >= since)
        .execution_options(yield_per=2000)
    )
    async for row in stream:
        yield row
```

别用 `execute()` 之后再 `fetchall()` 处理百万级结果。峰值内存会直接顶到 OOM，而且 OOM 发生在最不方便的时刻。

### 6.2 大批量导出的分片

导出百万行时，我改成"键集分页 + 流式"：每片 5 万行，按 id 递增，避免 offset 越翻越慢。

`OFFSET` 在百万行表上单页要 4 秒以上，因为数据库仍要扫过前面所有行。键集分页稳定在 60ms 量级，差距接近两个数量级。

规则很简单：只要分页深度不可控，就别用 `OFFSET`。

分片还有个副作用：片与片之间不再是同一个事务，导出中途失败会留下部分数据。我的处理是先写临时表，全部成功后再一次性改名切换，对外只暴露一个完整的成品。

### 6.3 提前释放的陷阱

流式结果集在 `async with session` 退出时会被关闭。如果你把生成器 yield 到外层，而外层延长了生命周期，就会拿到 `ResourceClosedError`。

我踩过一次：把流式生成器传给 `StreamingResponse`，但会话由依赖注入创建，响应结束时依赖早已关闭，前 200 行正常，之后就断流。

规则：流式查询的会话必须在生成器内部创建和关闭，不要交给 FastAPI 的依赖管理。

## 七、压测数据与参数对照

### 7.1 压测环境与方法

环境：8C16G 应用机、PG 15 独立实例（4C8G）、单表 800 万行，以命中索引的单行查询为主，混 10% 的 200 行列表查询。

方法：wrk 固定 8 线程，并发 50 / 100 / 200 三档，每档 60 秒，各跑 3 轮取中位数。每轮前重启应用，避免连接池预热和对象缓存造成假象。

取中位数而不是均值，是因为尾部偶发尖峰会把均值拉高，从而看不出真实的容量拐点。中位数配 p99 一起看，才能分清到底"是变慢了"还是"排队了"。

```bash
wrk -t8 -c200 -d60s --latency "http://127.0.0.1:8000/api/orders/1"
# 对照组：同一接口分别指向同步版与异步版，各跑 3 轮
```

### 7.2 同步异步对比数据

| 并发 | 同步 QPS | 同步 p99 | 异步 QPS | 异步 p99 | 池峰值占用 |
|---|---|---|---|---|---|
| 50 | 1,180 | 62ms | 1,900 | 41ms | 6 / 18 |
| 100 | 1,205 | 310ms | 3,950 | 55ms | 11 / 18 |
| 200 | 1,190 | 2,300ms | 6,400 | 78ms | 16 / 18 |
| 300 | 1,170 | 3,900ms | 6,550 | 96ms | 18 / 18 |

数据里有两个值得注意的点：同步版在 100 并发之后基本不再增长，典型串行瓶颈特征；异步版在 300 并发时池已打满，QPS 只微涨，说明瓶颈从事件循环转移到了连接池。

后者是好消息——池瓶颈可以靠加池、加只读副本解决，事件循环瓶颈只能改代码。

### 7.3 结论与取舍判断

三档并发下，异步版 QPS 是同步的 1.6～5.4 倍，p99 降低 60%～97%。并发 50 时差距最小，说明低压力下收益有限。

取舍判断：峰值 QPS < 300 且延迟已达标，不要为"异步"重构。改造成本主要不在代码量，而在事务语义、异常路径和错误处理的重学。

反过来，只要出现"CPU 低、延迟高、QPS 不涨"这个三连，异步化就是性价比最高的动作，通常比加机器便宜得多，也更快见效。

## 八、六个高频坑与上线清单

### 8.1 高频坑逐条排查

| 坑 | 现象 | 根因 | 修法 |
|---|---|---|---|
| `MissingGreenlet` | 访问属性时报错 | 惰性加载或 `expire_on_commit` | 预加载 + `expire_on_commit=False` |
| 事务悬挂 | `idle in transaction` 堆积 | 依赖里只 close 未 rollback | `except BaseException` 回滚 |
| 池耗尽 | 延迟阶梯上升 | worker × 池 > 数据库上限 | 按 0.8 系数重算 |
| 会话跨协程共享 | 提交了但数据不对 | 共享 AsyncSession | 每请求新建 + 禁止传引用 |
| 流式断流 | 前 N 行后报错 | 会话先于生成器关闭 | 生成器内部开会话 |
| 后台任务失效 | `Session is closed` | 复用请求依赖 | 任务内另开会话 |

表格里每一条我都在生产或压测中真实遇到过。第一名是 `MissingGreenlet`，占我处理过的异步报错的六成以上，基本都源于隐式惰性加载。

### 8.2 上线前检查清单

| 检查项 | 方法 | 通过标准 |
|---|---|---|
| 全链路异步 | 搜 `from sqlalchemy.orm import Session` | 只出现在同步脚本里 |
| 池容量 | worker × (size + overflow) | ≤ 数据库可用连接 × 0.8 |
| 超时链条 | 池 + 建连 + SQL | 均小于网关超时 |
| 异常回滚 | 注入 `CancelledError` 测试 | 连接数回到基线 |
| 流式生命周期 | 走一次 100 万行导出 | 无 `ResourceClosedError` |
| 预热与回收 | 跑 30 分钟空转 | 无 `idle in transaction` |

清单不需要每次都全跑。但只要动了数据层，前三条必须复核——这三条覆盖了我见过的大半事故。

### 8.3 监控与回归建议

上线后四个指标必看：池占用率、`pool_timeout` 计数、`idle in transaction` 数量、单请求 SQL 条数。

我设的告警线是：池占用率持续 5 分钟 > 70%；`pool_timeout` 每分钟超过 1 次；`idle in transaction` 存在超过 3 分钟。

这四个指标里，前两个是容量信号，后两个是正确性信号。容量问题来得急，一小时就能炸；正确性问题慢慢累积，往往一周后才显形。两类都得有人盯。

第四个指标最容易被忽略。"单请求 SQL 条数"一旦超过 40，通常意味着 N+1 查询回来了，而它往往是改造过程中顺手删掉预加载造成的。

最后一句经验：异步化不是把 `def` 改成 `async def`，而是把"等什么、等多久、谁负责清理"这三件事重新想一遍。想清楚了，参数才有意义。
