# FastAPI 契约测试与 Mock 实战：TestClient、AsyncClient 与依赖覆写

> 单元测试全绿、覆盖率 88%，发版三分钟后前端却报出一片 `422`——只因支付回调把 `amount` 从整数改成了字符串，而我们的测试一直在用假数据自嗨。
> 真正守住微服务边界的，是围绕 OpenAPI 契约、ASGI 传输层与依赖覆写搭起来的自动化防线。
> 这篇文章复盘我把 FastAPI 核心服务迁移到契约测试体系的过程，讲清客户端选型、依赖隔离、流量打桩与 CI 门禁取舍。

## 一、契约测试与联调故障现场复盘

去年双十一前两周，我们的订单结算网关发生过一次“测试全绿但线上崩溃”事故。风控服务把响应枚举新增了 `RISK_REVIEW`，并把超时错误码从 `429` 改为 `503` 附带 `Retry-After`。

当时 Pytest 有 412 条用例全部通过，耗时 18 秒。没拦住故障的原因很简单：开发直接 `patch` 了风控客户端函数，返回的仍是半年前手写的字典，序列化和状态码分支根本没执行过。

复盘后我们按“发现问题的距离”重构测试分层，不再盲追 100% 覆盖率，而是用最短时间拦住边界上的结构漂移、状态码失配与依赖泄漏。

### 1.1 接口绿灯却线上报错

FastAPI 的 Pydantic 能校验请求体，但出口容易漏防。路由漏写 `response_model` 或直接返回 `JSONResponse` 时，框架会跳过输出校验。

更隐蔽的是异常分支。`200` 响应字段齐全，但触发 `400`、`409` 时实际 JSON 可能与 OpenAPI 文档不一致，前端解构直接白屏。

还有一类问题来自类型变化。数据库驱动升级后金额从 `float` 变 `Decimal`，JSON 序列化成了 `"19.90"`。只断言函数返回值不走 HTTP 层，永远暴露不出来。

### 1.2 三层测试金字塔定位

契约测试填补了“单函数正确”和“多服务联调通过”之间的空白。下面明确三层测试的职责与耗时预算。

| 测试层级 | 核心验证对象 | 依赖策略 | 目标耗时 | 拦截故障 |
| --- | --- | --- | --- | --- |
| 单元测试 | 纯函数、定价、状态机 | 内存桩函数 | ≤15s | 边界计算、空值 |
| 契约测试 | 入参、Schema、状态码 | 依赖覆写+HTTP拦截 | 45～90s | 字段漂移、漏鉴权 |
| 集成测试 | SQL、索引、事务、Redis | 容器中间件 | 2～4m | 锁冲突、兼容问题 |
| 端到端 | 下单、支付主链路 | 测试环境联调 | 5～10m | 网关错配、配置缺失 |

契约测试性价比最高：无需起整套 K8s 集群，就能走完中间件、路由匹配、依赖解析、Pydantic 校验、异常处理器和响应序列化全链路。

```mermaid
flowchart LR
    A["Pytest 用例 / Schemathesis"] --> B["TestClient 或 AsyncClient"]
    B --> C["FastAPI 中间件与路由"]
    C --> D["Depends 依赖注入图"]
    D -->|测试期覆写| E["dependency_overrides"]
    E --> F["内存数据库 / 事务回滚 Session"]
    E --> G["httpx + respx 拦截外部接口"]
    C --> H["response_model / OpenAPI 校验"]
    H --> I["断言状态码、响应头与 JSON Schema"]
```

这张图也是我们给新同学做 onboarding 时的核心心智模型。所有打桩都应该尽量贴近边界外侧：路由和 Pydantic 必须走真实代码，依赖注入通过官方入口替换，外部网络请求在传输层拦截。

## 二、同步与异步客户端选型与陷阱

FastAPI 文档同时介绍了 `TestClient` 和 `httpx.AsyncClient`，很多项目会混着用，甚至在异步测试里误用同步客户端。刚开始我也图省事全用 `TestClient`，直到某天引入异步 SQLAlchemy 连接池后，套件开始随机报 `RuntimeError: Event loop is closed`。

要彻底避开这类玄学报错，必须先理解两类客户端背后跑的到底是不是同一个事件循环。

### 2.1 同步客户端事件循环

`starlette.testclient.TestClient` 底层其实是对 `httpx.Client` 的封装，它通过 `anyio` 在后台线程里单独拉起了一个事件循环（portal）。每次你在同步测试函数里发请求，数据会被跨线程投递给这个子循环执行。

这种设计对同步代码很友好，学习成本低，但有两个致命副作用。第一，如果你的测试夹具在主线程里创建了异步连接池（如 `asyncpg` 或 `aioredis`），而 `TestClient` 在另一个事件循环里调用它，就会立刻触发跨循环异常。

第二，不带 `with` 上下文管理器使用 `TestClient(app)` 时，FastAPI 的 `lifespan` 启动与关闭钩子根本不会执行。如果你的服务在 `lifespan` 里初始化了 HTTP 客户端或加载了本地模型配置，请求会直接报 `AttributeError`。

```python
from httpx import ASGITransport, AsyncClient
from fastapi.testclient import TestClient
from app.main import app

def test_sync_health():
    with TestClient(app, raise_server_exceptions=False) as c:
        assert c.get("/api/v1/health").status_code == 200

async def test_async_health():
    tp = ASGITransport(app=app, raise_app_exceptions=False)
    async with AsyncClient(transport=tp, base_url="http://test") as ac:
        r = await ac.get("/api/v1/health")
        assert r.status_code == 200 and "X-Trace-Id" in r.headers
```

注意 `raise_server_exceptions=False` 和 `raise_app_exceptions=False`。默认情况下未捕获的 `500` 会直接抛进 Pytest，导致无法验证全局异常处理器返回的 JSON 契约。

### 2.2 异步传输层真实行为

在 `httpx` 0.28+ 中，`AsyncClient(app=app)` 已被移除，必须显式传入 `ASGITransport(app=app)`。而且 `ASGITransport` 默认不触发 `lifespan` 事件，若依赖启动钩子初始化资源，需搭配 `LifespanManager(app)` 或在夹具里注入 `app.state`。

| 对比维度 | TestClient | AsyncClient + ASGITransport | Uvicorn 子进程 |
| --- | --- | --- | --- |
| 事件循环 | 后台线程 portal | 与 Pytest 共享主循环 | 独立进程 |
| 异步 DB 驱动 | 易报跨循环冲突 | 原生兼容 | 完全真实 |
| `lifespan` 触发 | 必须用 `with` | 需配合 `LifespanManager` | 自动触发 |
| SSE / WS | 支持 WS | 流式可读，无 WS | 完整协议栈 |
| 单条 GET 耗时 | 2～4 ms | 0.8～2 ms | 10～30 ms |
| 适用场景 | 同步老服务 | 异步主力契约测试 | 并发竞态回归 |

团队规范很明确：只要服务用到了任意 `async` 数据库或 HTTP 驱动，契约测试一律使用 `AsyncClient + ASGITransport`。

## 三、依赖覆写机制与作用域隔离策略

FastAPI 最优雅的设计之一是它的依赖注入系统，而测试期对应的杀手锏就是 `app.dependency_overrides`。但我在代码评审里经常看到两类坏味道：一是覆写完忘记清理，导致后面几十个测试文件全部跑在假鉴权下；二是覆写了不该覆写的对象，把参数校验逻辑也顺手绕过了。

### 3.1 依赖注入图替换原理

当你写 `user: User = Depends(get_current_user)` 时，FastAPI 会把函数对象 `get_current_user` 本身作为键，存进路由的依赖解析树里。请求进来时，框架先查 `app.dependency_overrides` 字典里有没有对应的函数键；如果有，就执行替换后的可调用对象，并把返回值继续注入下游。

这个机制意味着**引用必须完全一致**。如果路由里用的是 `Depends(get_db)`，而测试里用 `from app.deps import get_db` 覆写却因为循环导入触发了重载，或者在路由定义时用了 `lambda` 包装，键就对不上，覆写会静默失效。

同时，`dependency_overrides` 支持级联覆写，但要注意子依赖会被整体跳过。如果 `get_current_user` 内部依赖了 `get_token_payload`，你直接覆写 `get_current_user` 后，框架不会再执行 `get_token_payload`，所以如果你想专门测 JWT 过期分支，应该覆写更底层的时钟或公钥获取函数，而不是直接跳过鉴权函数。

```python
import pytest
from app.main import app
from app.deps import get_current_user
from app.schemas import UserInfo

@pytest.fixture
def override_user():
    fake = UserInfo(id=9001, tenant_id="t_demo", roles=["ops"])
    prev = app.dependency_overrides.get(get_current_user)
    app.dependency_overrides[get_current_user] = lambda: fake
    try:
        yield fake
    finally:
        if prev is None:
            app.dependency_overrides.pop(get_current_user, None)
        else:
            app.dependency_overrides[get_current_user] = prev
```

关键细节是只恢复自己改动的 `prev`，而不是无脑调用 `clear()`。多条夹具嵌套组合时，内层退出不会误删外层设置。

### 3.2 夹具清理与状态防泄漏

状态泄漏在本地单跑很难发现，放进全量 CI 就会变成偶发红灯。曾有一个测试文件覆写 `require_admin` 却忘了 teardown，导致同 worker 后面的 37 条越权测试全部假绿。

我们在 `conftest.py` 加了 `autouse=True` 守卫夹具：每个测试结束时断言 `app.dependency_overrides` 为空，若有残留立即 `clear()` 并报错定位到具体用例。并行时用 `pytest-xdist` 多进程隔离，避免多线程改写同一字典产生竞争。

## 四、外部服务隔离与分层打桩实战

真实业务接口很少是纯内存计算，它总会连数据库、查 Redis、调第三方支付或发消息队列。契约测试的成败，一半取决于“在哪一层切断外部依赖”。

切得太高（比如直接 `patch` Service 层方法），路由内部拼装参数、错误处理和重试策略全都测不到；切得太低（真的去连外网测试环境），网络抖动、限流和脏数据会让你每天忙着重跑 CI。

| 隔离方案 | 拦截层次 | 保真度 | 执行速度 | 维护成本 | 推荐适用场景 |
| --- | --- | --- | --- | --- | --- |
| `unittest.mock.patch` | Python 函数/对象引用 | 低 | 极快 | 高（易与重构脱钩） | 临时隔离难重构的老旧 SDK |
| `dependency_overrides` | FastAPI 依赖注入边界 | 高 | 极快 | 低 | 鉴权用户、仓储接口、配置注入 |
| `respx` / `pytest-httpx` | HTTP 客户端传输层 | 很高 | 快 | 中 | 下游微服务、第三方 Webhook |
| 事务回滚 + `SAVEPOINT` | 数据库驱动与连接层 | 极高 | 较快 | 中 | ORM 查询、唯一索引与级联约束 |
| SQLite 内存替代 Postgres | 数据库引擎层 | 中低 | 快 | 高（方言差异坑多） | 仅适合无 JSONB/锁语义的轻量 Demo |

从这张表可以看出，我个人非常不推荐在生产级 FastAPI 项目里用 `SQLite` 替代 `PostgreSQL` 或 `MySQL`。像 `JSONB` 路径查询、大小写排序规则、`FOR UPDATE SKIP LOCKED`、时间戳精度这些高频线上问题，SQLite 根本复现不了，反而会制造虚假的安全感。

### 4.1 HTTP 层流量拦截方案

调用下游微服务时，统一封装 `httpx.AsyncClient` 是契约测试的最佳拍档，因为 `respx` 可以直接在传输层拦截请求，同时完整验证你的 URL 拼接、Query 编码、请求头、超时配置和响应反序列化逻辑。

更重要的是，我们可以在测试里轻松构造正常响应、畸形 JSON、HTTP `502` 以及网络超时，验证你的接口会不会把下游的内部报错原封不动泄露给客户端。

```python
import httpx, respx
from app.clients.payment import PAY_BASE_URL

@respx.mock
async def test_payment_timeout(async_client):
    route = respx.post(f"{PAY_BASE_URL}/v2/charge").mock(
        side_effect=httpx.ReadTimeout("timeout")
    )
    r = await async_client.post(
        "/api/v1/orders/1001/pay", json={"amount_cent": 1990}
    )
    assert route.call_count == 1 and r.status_code == 504
    assert r.json()["code"] == "PAYMENT_TIMEOUT"
```

这段测试同时守住了两条底线：下游超时被映射为固定 `504` 与错误码，且扣款接口没有错误地盲目重试。注意只给目标域名加 mock 或设置 `assert_all_mocked=False`，避免拦下发往 `http://test` 的 ASGI 请求。

### 4.2 数据库事务回滚夹具

需要验证 SQL 与约束时，我们采用“外层事务 + `SAVEPOINT` 嵌套事务”夹具。业务代码内部调用 `commit()` 实际只提交保存点，测试结束整体 `rollback()` 毫秒级复原。

```python
import pytest
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from app.deps import get_db
from app.main import app

@pytest.fixture
async def db_session(test_db_url: str):
    eng = create_async_engine(test_db_url)
    async with eng.connect() as conn:
        tx = await conn.begin()
        s = AsyncSession(conn, join_transaction_mode="create_savepoint")
        app.dependency_overrides[get_db] = lambda: s
        try:
            yield s
        finally:
            app.dependency_overrides.pop(get_db, None)
            await s.close()
            await tx.rollback()
    await eng.dispose()
```

SQLAlchemy 2.0 的 `join_transaction_mode="create_savepoint"` 一行就能自动重建保存点。在本地容器 Postgres 里单条读写回滚仅 8～12 ms，200 条用例不到 3 秒。涉及多连接抢锁的极少数用例单独打标改用清表模式。

## 五、基于 OpenAPI 的契约自动校验

手写 `assert resp.json()["id"] > 0` 很直观，但随着接口数量突破 80 个，人工维护每个响应字段的类型、枚举范围和可选性几乎不可能。FastAPI 天生会根据类型注解生成标准的 OpenAPI 3.1 文档，不好好利用它去做自动化契约校验，实在太浪费了。

### 5.1 响应结构漂移拦截

我们把接口契约校验拆成两步：第一步是静态快照对比，每次 CI 生成当前的 `openapi.json`，与主干分支的基线文件做 diff；如果检测到**破坏性变更**（例如删除响应字段、收紧枚举、把可选参数改成必填、修改字段类型），直接卡死 PR，要求升级版本号或走兼容期。

第二步是动态响应校验，让真实请求返回的 JSON 去接受 OpenAPI Schema 的严格审判。下面是一份我们线上的 CI 契约差异告警摘要，它曾提前两天拦住了一次把时间戳格式改错的提交。

```json
{
  "baseline": "v2.14.0",
  "candidate": "v2.15.0-rc1",
  "breaking": [{
    "path": "/api/v1/orders/{order_id}",
    "rule": "response-property-type-changed",
    "field": "200.properties.paid_at",
    "before": "string(date-time)",
    "after": "integer(int64)"
  }],
  "action": "block_merge"
}
```

这类变更对 Python 内部逻辑完全“合法”，单元测试毫无察觉，但移动端老版本 App 收到后会直接闪退。

### 5.2 属性测试与边界探索

我们还引入 `Schemathesis` 读取 `/openapi.json` 做模糊测试，自动构造超长串、负数金额、非法 Unicode 轰炸接口，死守两条底线：无未捕获 `500`，且响应体符合 Schema。

```bash
schemathesis run http://127.0.0.1:8080/openapi.json \
  --checks all --max-examples 30 --stateful=links \
  --header "Authorization: Bearer ${TEST_TOKEN}"
```

首次运行 40 秒内就抓出 11 个隐患，包括分页传 `999999` 触发内存飙升、日期倒序直接 `500`。日常 PR 建议 `--max-examples 15` 控时，夜间任务再升到 `100` 深度扫描。

## 六、并发竞态与流式响应测试技巧

基础 CRUD 的契约校验跑顺后，真正容易出线上事故的往往集中在边缘区域：多租户权限矩阵、异常统一信封以及并发或超时下的行为一致性。

### 6.1 鉴权头与权限矩阵

很多越权漏洞不是因为没写鉴权，而是某个接口忘了挂 `Depends(require_role)`，或者租户 A 传了租户 B 的 `order_id` 也能查到详情。把每个接口的“角色 × 预期状态码”写成矩阵并参数化执行，比手写零散用例清晰得多。

```python
import pytest

AUTH_MATRIX = [
    ("anon", "GET", "/api/v1/admin/audit", 401),
    ("member", "GET", "/api/v1/admin/audit", 403),
    ("ops", "GET", "/api/v1/admin/audit", 200),
    ("tenant_b", "GET", "/api/v1/orders/ta-101", 404),
]

@pytest.mark.parametrize("role,method,path,code", AUTH_MATRIX)
async def test_auth_matrix(async_client, make_token, role, method, path, code):
    hdr = {} if role == "anon" else {"Authorization": f"Bearer {make_token(role)}"}
    r = await async_client.request(method, path, headers=hdr)
    assert r.status_code == code
    if code >= 400:
        assert {"code", "message", "trace_id"} <= r.json().keys()
```

跨租户访问刻意返回 `404` 而不是 `403`，防止枚举其他租户订单 ID。所有 `>= 400` 响应统一校验 `code`、`message`、`trace_id` 三个字段，确保告警与前端弹窗结构稳定。

### 6.2 异常响应与超时模拟

除了鉴权，FastAPI 的 `RequestValidationError`（默认 `422`）也值得单独做契约锁定。很多团队会覆盖默认的 `422` 处理器，把它改成业务统一的错误信封，但忘记同步修改 OpenAPI 文档的 `responses` 定义，结果自动生成的 TypeScript SDK 里还是老结构。

对于 SSE（Server-Sent Events）流式接口，测试时不要等全部流结束再一次性读 `resp.text`，而应该使用 `async_client.stream("GET", ...)` 逐块消费 `aiter_lines()`，校验首包延时、心跳注释行以及客户端中途断开时服务端是否正确释放了数据库游标或 LLM 连接。

至于偶发的并发重复提交（幂等键冲突），可以用 `asyncio.gather` 同时发出 5 个带相同 `Idempotency-Key` 的请求，断言最终只有 1 个返回 `201`，其余 4 个返回 `409` 或幂等重放的同一笔订单 ID。

## 七、持续集成流水线门禁与提速方案

再好的测试套件，如果跑一次要 12 分钟，开发者一定会想办法跳过或者加 `--no-verify`。我们把 FastAPI 契约测试接进 CI 时，花了两周时间做拆分、缓存与基线管理，最终把 PR 必过门禁压进了 90 秒以内。

### 7.1 契约基线版本管理

OpenAPI 契约文件不应只存在于运行时内存中，建议在仓库里维护一份受 Git 管控的 `docs/openapi.json`。本地提交或 CI 执行导出脚本后，校验文件是否和当前代码完全一致——只要改了路由签名却忘了更新契约快照，CI 直接提醒补提交。

这样做有两个额外好处：第一，Code Review 时评审人能直观看到接口入参、出参和状态码的 diff，不用再肉眼人肉追溯 Pydantic 继承链；第二，前端和测试同学可以直接基于该提交分支的 `openapi.json` 并行开发和跑消费端契约校验。

```yaml
name: fastapi-contract-ci
on:
  pull_request:
    branches: [main]
jobs:
  contract:
    runs-on: ubuntu-latest
    timeout-minutes: 6
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements-dev.txt
      - run: python scripts/export_openapi.py --check docs/openapi.json
      - run: pytest tests/contract -n auto --durations=10 --maxfail=5
      - run: oasdiff breaking origin/main:docs/openapi.json docs/openapi.json
```

`--maxfail=5` 与 `timeout-minutes: 6` 防止配置错误拖满整个流水线，`oasdiff breaking` 专门在合并前拦截破坏性变更。

### 7.2 并行分片与执行预算

开启 `pytest-xdist` 的 `-n auto` 后，412 条用例从 78 秒降到 24 秒。并发时需给每个 worker 分配独立 Schema（如 `test_gw0`）。每次排查慢用例先看 `--durations=10`：

```text
0.42s call   test_orders_idempotency.py::test_concurrent_submit
0.28s call   test_sse_stream.py::test_chat_stream_chunks
0.19s call   test_openapi_fuzz.py::test_schemathesis_smoke
0.11s setup  test_orders_db.py::db_session
0.07s call   test_payment_mock.py::test_payment_timeout
0.04s call   test_auth_matrix.py::test_auth_matrix[ops]
24.18s total (412 passed, 0 failed, 4 workers via xdist)
```

把单条用例预算卡在 `500ms`、总时长卡在 `90s` 内，开发才愿意在本地顺手跑。遇到 `asyncio.sleep` 退避重试逻辑时，测试期通过配置注入 `0.01s`，既走完重试分支又省时间。

## 八、六个高频坑与上线前检查清单

这一套体系我们在三个核心 FastAPI 微服务里落地跑了大半年，期间累计踩过十几个坑。下面挑出出现频率最高、最容易让人浪费半天排查时间的六个坑，以及一套可直接贴进 PR 模板的上线前检查清单。

### 8.1 线上高频踩坑复盘表

| 编号 | 高频坑现象 | 根本原因 | 可执行修复结论 |
| --- | --- | --- | --- |
| 1 | `RuntimeError: Event loop is closed` | `TestClient` 后台线程循环与异步 DB 连接池跨循环混用 | 异步服务统一改用 `AsyncClient + ASGITransport` |
| 2 | `lifespan` 启动逻辑从未执行，报 `state` 缺失 | `TestClient(app)` 未用 `with`，或 `ASGITransport` 默认不启停生命周期 | 同步用 `with TestClient()`；异步配 `LifespanManager` |
| 3 | 前面用例覆写鉴权后，后续越权测试全部假绿 | 直接改 `app.dependency_overrides` 却没恢复原值或漏写 `finally` | 用 `prev` 精准回滚，并在 `conftest.py` 加 `autouse` 泄漏断言 |
| 4 | `500` 异常直接炸穿 Pytest，测不到统一错误体 | 客户端默认 `raise_server_exceptions=True` | 异常契约测试显式设为 `False` 并断言 JSON 信封 |
| 5 | 改了函数签名但 `dependency_overrides` 静默失效 | 导入路径不一致、函数被重新包装，或覆写了上层依赖跳过了子校验 | 统一从同一模块导入原函数引用，按需覆写最底层依赖 |
| 6 | 本地用 SQLite 全绿，发到 Postgres 报方言或锁错 | SQLite 不支持 `JSONB`、`FOR UPDATE` 与真实排序规则 | 涉及 SQL 的契约测试一律用容器化同版本真实数据库 + 保存点回滚 |

除了这六个坑，还有一个容易忽略的小细节：千万不要在测试里直接 `mock` 掉 `Pydantic` 模型校验或给路由加上 `response_model=None` 来“加速测试”。测试存在的意义是尽早暴露真实痛点，而不是把警报器电源拔掉。

### 8.2 发布前逐项检查清单

| 序号 | 检查项 | 达标标准 | 环节 |
| --- | --- | --- | --- |
| 1 | 响应模型完整 | 核心路由显式定义 `response_model` 与错误体 | 评审 |
| 2 | 客户端不混用 | 异步驱动统一 `AsyncClient + ASGITransport` | CI |
| 3 | 覆写防泄漏 | `autouse` 断言用例后 `overrides` 为空 | CI |
| 4 | 外部已隔离 | `respx` 覆盖正常、`5xx`、畸形体、超时 | 套件 |
| 5 | 权限矩阵 | 敏感接口覆盖 `401`、`403`/`404` 与合法角色 | 套件 |
| 6 | OpenAPI diff | 快照已同步，无未审批 `breaking` 变更 | 门禁 |
| 7 | 模糊扫描 | `Schemathesis` 无 `500` 及 Schema 失配 | 定时 |
| 8 | 耗时预算 | 并行 ≤ 90s，单条非并发 ≤ 500ms | 巡检 |

如果你的团队正打算给现有的 FastAPI 老项目补测试，不需要一口气推倒重写。建议先从事故最多、变更最频繁的 10 个核心接口下手，搭好 `AsyncClient` + `dependency_overrides` 守卫夹具，再加上 `openapi.json` 破坏性 diff 门禁——通常一周内就能把线上因字段漂移和越权引发的回滚率打下来大半。
