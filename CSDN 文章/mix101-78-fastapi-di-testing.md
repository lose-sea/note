# FastAPI 依赖注入测试实战

> 一个接口的单元测试跑了 12 秒，一个模块 96 秒，CI 排队 20 分钟才给结果。
> 打开 `conftest.py`，里面没有任何 `dependency_overrides`——测试是真的在连生产同款数据库、真的在调用支付网关。
> 这不是"测试写得慢"，而是依赖注入的强大被当成了透明：`Depends` 把装配权交给了框架，测试就得把装配权拿回来。
> 这篇文章是我在两个项目里把接口测试从 96 秒压到 9 秒的完整过程，含踩过的六个坑。

## 一、依赖里连着真库的代价

### 1.1 一个真实的慢测试现场

第一次接手那个项目时，我以为是机器慢。后来用 `pytest --durations` 一排序，问题很直白。

排在前面四个测试吃掉了 60% 的时间，而且全部集中在"创建订单"这条链路上。每个测试都要建一次连接池、跑一次迁移、打三次外网。

最要命的是这些开销没有一处是断言的必需品。测试要验证的是"金额算得对不对"，而不是"MySQL 能不能连上"。

还有一个隐藏成本是数据准备。真库测试要造用户、造商品、造库存，每个用例三四十行前置代码，占满整个文件，真正想测的那三行断言埋在中间，半年后没人愿意改。

### 1.2 依赖链的隐式放大

`Depends` 有个容易被忽略的性质：它是递归解析的。路由声明的依赖会再去解析自己的依赖。

于是 `get_current_user` 依赖 `get_db`，`get_db` 依赖 `get_settings`，`get_settings` 又要读一次环境变量与配置中心。

一个测试看着只调了一个路由，实际链路是"配置中心 → 连接池 → 鉴权表 → 限流表 → 支付网关"。任何一环抖动，测试就红。

更麻烦的是这种放大不可控：依赖链里加一层缓存，测试耗时可能翻倍；删掉一层，又可能悄悄绕过你要验证的逻辑。链路看不见，代价就只能猜。

### 1.3 先算清时间账

改代码之前我先跑了一次基线，这一步不能省。没有基线，优化就成了"我觉得快了"。

```bash
# 先量化，再动手；不要凭感觉优化
.\.venv\Scripts\python.exe -m pytest tests/api -q --durations=10

# 典型输出（改造前，真库 + 真外网）
# 12.41s call  tests/api/test_order.py::test_create_order
# 8.93s  call  tests/api/test_order.py::test_pay_order
# 6.02s  setup tests/api/test_sync.py::test_sync_users
# 11 passed in 96.35s
```

96 秒里有 78 秒花在 setup/teardown 的建库建连接上，只有 18 秒是真正的断言执行。结论很清楚：该砍的是装配，不是逻辑。

我把耗时按来源拆成一张表，后面每改一项就回来核对一行。

| 耗时来源 | 改造前 | 改造后 | 处理手段 |
|---|---|---|---|
| 建连接池 + 建表 | 31.2s | 1.1s | 会话级 fixture 复用一次 |
| 真实 HTTP 调用 | 22.8s | 0.4s | `MockTransport` 假实现 |
| 每例事务提交 | 18.5s | 0.9s | 外层事务 + 回滚 |
| 断言与序列化 | 18.0s | 6.2s | 未改动 |
| 合计 | 96.35s | 8.95s | — |

这张表是我整个改造的验收依据，比任何"感觉快了"都可靠。

## 二、依赖覆盖的最小可用写法

### 2.1 覆盖函数本身

`app.dependency_overrides` 是一个字典：键是原依赖函数对象，值是替代函数。就这么简单，不需要任何插件。

关键在于"键必须是同一个函数对象"。很多人写成 `get_db()` 或者再次 import 出来一个同名函数，结果键对不上，覆盖静默失效。

当覆盖没生效时，FastAPI 不会报错，它会老老实实调用原依赖——这就是第一个坑的来源。

验证覆盖是否生效有个笨办法：在假实现里直接 `raise RuntimeError("fake in use")`，跑一次测试，看到这个异常就说明覆盖真的命中了，比读文档快得多。

### 2.2 fixture 的组织方式

我把覆盖逻辑收进一个 fixture，按需声明，而不是全局 `autouse`。

全局覆盖的隐患是：某天你写了一个"真的要连库"的集成测试，它会被安静地改成假实现，然后你花一整天怀疑业务代码。

```python
import pytest
from app.main import app
from app.db import get_session
from tests.fakes import get_fake_session

@pytest.fixture
def override_session():
    app.dependency_overrides[get_session] = get_fake_session
    try:
        yield
    finally:
        # 只弹掉自己加的那一条，别整体 clear()
        app.dependency_overrides.pop(get_session, None)
```

这里 `pop` 而不是 `clear` 是刻意的。如果外层还有别的 fixture 加了覆盖，`clear` 会把它们一起清掉，后续测试就裸奔了。

另一个常见写法是覆盖类依赖。`Depends(get_repo)` 里 `get_repo` 返回实例，覆盖时只需要返回一个实现了相同方法的假对象，不必继承。鸭子类型在这里省掉了很多样板代码。

### 2.3 覆盖的清理与作用域

`dependency_overrides` 挂在 `app` 对象上，是进程级共享状态。测试并行或者有嵌套 fixture 时，清理时机就是 correctness 问题。

我的规矩是：谁覆盖谁清理，用 `try/finally`，绝不在 `conftest.py` 顶层写一个 `clear`。

还有一点容易忽略：`app` 上有覆盖时，`TestClient` 发起的每个请求都会走覆盖，但直接 `await` 调用路由函数不会。两种调用方式混用，就会出现"接口测试绿、函数测试红"的怪象。

另外，`app` 实例本身不要用模块级单例跑测试。每个测试模块造一个 `app`，隔离性立刻变好，代价只有几十毫秒。

覆盖层次我按这张表来分工，避免同一个依赖被两处同时改。

| 覆盖对象 | 典型用途 | 建议作用域 |
|---|---|---|
| `get_db` / `get_session` | 换测试库或假会话 | 模块级 fixture |
| `get_current_user` | 造不同角色的身份 | 函数级 fixture |
| 外部客户端 | 断网、超时、5xx | 函数级 fixture |
| `get_settings` | 改阈值与开关 | 会话级 fixture |

## 三、yield 依赖的清理顺序

### 3.1 退出栈是后进先出

`yield` 依赖的清理走的是 `AsyncExitStack`，规则只有一个：按进入顺序的**逆序**退出。

也就是"后进入的先退出"，和上下文管理器嵌套的行为完全一致。听起来理所当然，但依赖之间的进入顺序由参数解析顺序决定，很容易记反。

我在代码里放了一段日志，用来看清真实顺序：

```python
# 依赖的清理是 LIFO：后解析出来的先退出
import logging
log = logging.getLogger("di")

def dep_session():
    log.info("enter session")
    yield "session"
    log.info("exit session")

def dep_tx(dep_session):
    log.info("enter tx")
    yield "tx"
    log.info("exit tx")

def route(dep_tx, dep_session):
    return {}
```

跑一次这个路由，日志顺序是 `enter session → enter tx → exit tx → exit session`。事务在外面、会话在里面，正好是我们想要的。

如果顺序颠倒，`exit tx` 会在会话已经关闭之后执行，抛 `ResourceClosedError`。

### 3.2 谁先关：会话与事务

最常见的错误是把 `commit` 和 `close` 写进了 `finally`，而且顺序写反。

正确的关系是：事务必须在会话关闭前结束。会话一关，它持有的事务和连接一起被回收，此后再提交就是空操作。

```mermaid
flowchart TD
    A[测试开始] --> B[解析 dep_session]
    B --> C[解析 dep_tx]
    C --> D[执行业务断言]
    D --> E[exit dep_tx: 提交或回滚]
    E --> F[exit dep_session: 关闭会话]
    F --> G[连接归还池]
    G --> H{残留数据?}
    H -->|是| I[隔离失败 排查]
    H -->|否| J[断言通过]
```

这张图我贴在团队文档里，新人第一次写 yield 依赖基本不会再错。

图里那个"残留数据"分支是我特意加的。清理顺序对了不代表隔离就对了，两个问题必须分开验证，否则排查时会在错误的方向上花掉一整天。

### 3.3 用日志验证顺序

不要靠读源码确认顺序，靠日志。生产代码里的 `logger.debug` 在测试里打开，成本几乎为零。

我的做法是在 `conftest.py` 里把 `di` 这个 logger 的级别调到 `INFO`，只在本地跑 `-s` 时输出。

一旦顺序不对，日志立刻能指出来，比断点调试快十倍。

顺带说一句，异步依赖的清理同样走退出栈，但 `async def` 的 `yield` 之后不能夹阻塞调用，否则事件循环被卡住，测试表现为莫名超时而不是报错。

## 四、事务回滚式数据库测试

### 4.1 外层事务加保存点

要做到"每个测试都干净、但不重建库"，标准做法是：整个测试套件共用一个连接，开一个永不提交的外层事务，每个测试再打一个 savepoint。

业务代码里的 `commit` 会结束 savepoint，但不会结束外层事务；测试结束回滚外层事务，所有副作用一起消失。

```python
import pytest
from sqlalchemy import event
from sqlalchemy.orm import Session

@pytest.fixture
def db_tx(engine):
    conn = engine.connect()
    trans = conn.begin()                 # 外层事务，永不提交
    session = Session(bind=conn)
    session.begin_nested()               # 打一个 SAVEPOINT

    @event.listens_for(session, "after_transaction_end")
    def _restart(sess, tr):
        if tr.nested and not tr.parent.nested:
            sess.begin_nested()

    try:
        yield session
    finally:
        session.close()
        trans.rollback()                 # 一把回滚掉所有副作用
        conn.close()
```

那个 `after_transaction_end` 监听是必须的。没有它，业务代码第一次 `commit` 之后 savepoint 就被消耗掉了，后面所有写入直接落到外层事务，`rollback` 反而把它们一起丢了——看起来"测试通过了"，其实隔离已经破了。

我见过一个更隐蔽的变体：监听函数里的判断漏了父事务那一半，于是每层嵌套都重启一次 savepoint，测试越跑越慢，最后内存直接打满。

### 4.2 应用代码的提交语义

有人为了避免麻烦，把应用代码里的 `commit` 注释掉，或者加一个 `if testing` 分支。我不推荐。

测试要验证的是真实行为，包括提交语义。`savepoint` 方案的价值就在于它允许你原样保留 `commit`。

代价是：`session.commit()` 之后对象会过期，再访问属性会触发一次 SELECT。如果测试断言依赖刚写入的值，记得 `session.refresh(obj)` 或者直接查一次。

如果你的仓储层自己开事务，还要额外确认它复用外部会话而不是新建一个。`Session(bind=conn)` 传连接而不是引擎，就是为了保证这一点。

### 4.3 参数与隔离级别

数据库默认隔离级别会让某些测试变成假绿。MySQL 的 `REPEATABLE READ` 下，同一事务内两次读结果一致，"并发读到新值"这类测试永远不通过。

PostgreSQL 的 `READ COMMITTED` 又太宽松，脏读测试容易偶发失败。这类测试不要放在默认套件里，单独打标记跑。

```sql
-- 收尾检查：行数应回到基线，否则隔离破了
SELECT count(*) AS orders FROM orders;

-- 确认隔离级别，脏读类断言依赖它
SELECT @@transaction_isolation;

-- PostgreSQL：确认事务与超时设置
SELECT txid_current(), current_setting('transaction_isolation');
```

对 MySQL，我把测试库的 `innodb_flush_log_at_trx_commit` 设成 `2`，单例耗时从 9ms 降到 1ms 左右。测试库不需要持久性保证。

## 五、外部服务的假实现策略

### 5.1 三层假实现怎么选

"假实现"不是只有一种。我按侵入程度分三层，按测试目的选择。

最外层是替换整个客户端类，最内层只替换 HTTP 传输层。后者更接近真实协议行为，能抓到序列化与状态码问题。

| 层次 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| 替换依赖 | `overrides` 塞假类 | 最快，零网络 | 绕过序列化 |
| 替换方法 | `monkeypatch` 打补丁 | 改动小 | 易漏桩 |
| 替换传输 | `MockTransport` | 保留真实协议 | 需构造响应 |

我默认走第三层。只有当客户端本身有重试队列、熔断器这类复杂状态机时，才降到第一层。

选层的判断标准只有一条：这个测试想抓住的错误发生在哪一层。协议层的错误必须留在协议层验证，否则假实现会替你把 bug 吃掉。

### 5.2 替换传输层做假实现

`httpx.MockTransport` 把请求交给一个纯函数，你能看到真实 URL、真实 header、真实 body，然后返回构造好的响应。

这样"签名算错了""分页参数漏传"这类问题能被断言出来，而替换整个客户端是抓不到的。

```python
import httpx, pytest
from app.clients import PaymentClient

def handler(request: httpx.Request) -> httpx.Response:
    if request.url.path == "/v1/charge":
        return httpx.Response(200, json={"id": "ch_1", "status": "ok"})
    return httpx.Response(404, json={"error": "not_found"})

@pytest.fixture
def payment_client():
    transport = httpx.MockTransport(handler)
    client = httpx.Client(transport=transport, base_url="https://pay.test")
    yield PaymentClient(client=client)
    client.close()
```

要测超时，让 handler 抛 `httpx.ReadTimeout`；要测重试，返回两次 503 再一次 200。异常注入比想象中便宜。

还有一个细节：`base_url` 必须显式给，否则客户端拼出的绝对 URL 和 transport 看到的路径对不上，断言会莫名失败。我在这上面白白浪费过半小时。

### 5.3 假实现的契约测试

最大的风险是假实现和真服务行为漂移。三个月后线上接口多了一个必填字段，测试全绿，上线即挂。

我的对策是给每个假实现写一组"契约测试"：只跑在 nightly，用真实沙箱服务对同一组请求，比对状态码与字段集合。

契约测试不必覆盖全部，只要覆盖主路径与两个错误码，漂移就能被发现。

实现方式很土：两份请求数据，一份打给假实现，一份打给沙箱环境，比对状态码、必填字段和错误码文案。土办法往往最有效。

## 六、覆盖率与隔离性怎么度量

### 6.1 覆盖率为什么会骗人

覆盖率统计的是"被执行到的行"，不是"被验证的行为"。一行 `if` 被走过，不代表两个分支都被断言过。

过度覆盖的测试还会掩盖问题：为了把覆盖率刷到 95%，有人给每个分支加一句 `assert resp.status_code == 200`，分支语义完全没验证。

我只看两个口径：分支覆盖率和"关键路径清单"。前者给数字，后者给信心。

所以我从不把覆盖率当目标，只当哨兵。它报警时去看是哪个文件没人管，而不是想办法把数字抬上去。

| 指标 | 我的阈值 | 说明 |
|---|---|---|
| 行覆盖 | ≥ 85% | 低于此值说明有整块未测 |
| 分支覆盖 | ≥ 75% | 比行覆盖更接近真实 |
| 关键路径 | 100% | 下单、支付、退款三条 |
| 单例耗时 | ≤ 300ms | 超了就拆依赖 |

关键路径那一行是人工维护的列表，不是工具算出来的。工具算不出业务重要性。

### 6.2 隔离性的三个检查

测试之间互相污染，症状是"单跑绿、全跑红"。我固定做三个检查。

第一个：随机顺序跑。`pytest-randomly` 打乱执行顺序，能暴露大部分状态泄漏。

第二个：单例独立跑。把失败的测试单独跑，如果它绿了，就是污染而非逻辑错误。

第三个：残留检查。每个会话结束时查一次基线表行数，多出来就报警。

三个检查跑一遍不到两分钟，但能把九成的偶发失败挡在上线之前。剩下的那一成通常是并发竞态，得靠压测而不是单元测试。

### 6.3 CI 里的阈值

阈值要写进 CI，但不要卡在"覆盖率必须 90%"这种绝对数字上，那只会催生假测试。

我的做法是：`--cov-fail-under` 设一个略低于当前值的数（85%），然后要求 PR 的覆盖率不低于主干。

这样防止倒退，又不逼人刷分。

阈值一旦放进 CI 就不要频繁调。每次因为某个 PR 不过就下调 1%，三个月后这个数字就失去了约束力。要改就改测试，别改门槛。

## 七、把测试塞进 CI 流水线

### 7.1 并行与数据库模板

串行跑 400 个测试要 6 分钟，`pytest-xdist` 加 4 个 worker 后 100 秒左右。但并行会带来两个新问题。

一是每个 worker 要有独立的库，否则 `savepoint` 和建表互相冲突。我用 `gw0`~`gw3` 后缀生成 `app_test_0..3`。

二是建库成本。先建一个"模板库"，跑完迁移就不再变，worker 用 `CREATE DATABASE ... TEMPLATE` 克隆，几十毫秒一个。

分库名要写进 fixture，别靠环境变量传。`xdist` 的 worker 环境在收集阶段就固定了，晚一步读到的还是主进程的那个值。

### 7.2 失败重跑的边界

CI 里加重跑是务实的选择，但要有边界：只重跑"已知不稳定"的标记，最多一次。

如果同一个测试连续两次失败，它就不是抖动，是真 bug。把重跑当成常态，等于把信号静音。

重跑还有个副作用：它拖长流水线。一次重跑多花两分钟，十个不稳定测试就是二十分钟。所以标记要定期清理，修好的立刻摘掉。

我给不稳定的测试打 `@pytest.mark.flaky(reruns=1)`，并在周报里跟踪它的重跑率，超过 5% 就排查根因。

### 7.3 报告与失败工件

流水线必须留存三类工件：JUnit XML（给 CI 界面）、覆盖率 XML（给 diff 报告）、失败截图或响应体（给人看）。

没有第三类，排查就只能靠猜。我让 fixture 在失败时把最后一个响应体写到 `artifacts/` 下，文件名带测试 ID。

工件保留 14 天足够。超过这个窗口，失败信息基本靠 issue 记录追溯，再多堆存储也只是占地方。

```yaml
name: test
on: [push, pull_request]
jobs:
  pytest:
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: root
        ports: ["3306:3306"]
        options: >-
          --health-cmd="mysqladmin ping -proot"
          --health-interval=5s --health-retries=20
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements-test.txt
      - run: pytest -q -n 4 --cov=app --cov-fail-under=85
        env:
          DATABASE_URL: mysql+pymysql://root:root@127.0.0.1:3306/app_test
```

`services` 的健康检查不能省。容器起来了不代表 MySQL 能接受连接，缺了 `--health-*` 参数，第一步测试就会 `Connection refused`。

## 八、六个高频坑与上线清单

### 8.1 六个高频坑清单

下面六个是我和同事真实踩过的，按出现频率排序。前三个几乎每个项目都会中一次。

| 坑 | 症状 | 处理 |
|---|---|---|
| 覆盖键不是同一对象 | 覆盖静默失效，仍在连真库 | 传函数对象，别重新 import |
| `clear()` 清掉别人的覆盖 | 后续测试莫名连真库 | 只 `pop` 自己的键 |
| 缺 savepoint 重启监听 | 第二次 commit 后隔离失效 | 加 `after_transaction_end` |
| 假实现漂移 | 本地全绿，上线 500 | nightly 契约测试 |
| 全局 autouse 覆盖 | 集成测试被偷偷改假 | 按需声明，别默认全局 |
| 并行共用同一个库 | 随机失败，单跑正常 | 按 worker 分库名 |

第四和第六个最隐蔽，因为它们不报错，只让结果变得不可信。

假实现漂移之所以难发现，是因为它只在字段变更时爆发；共用库之所以随机，是因为失败依赖执行顺序。两者都指向同一个结论：测试必须能自己说明它为什么绿。

### 8.2 上线前检查清单

这份清单我打印出来贴在工位上，改造完成后逐项打钩。

1. `pytest --durations` 基线已记录，最慢单例 ≤ 300ms。
2. 所有外部调用走 `MockTransport` 或显式假实现，测试期无出网。
3. `dependency_overrides` 全部用 `try/finally` + `pop`，无 `clear`。
4. 每个数据库测试在 `savepoint` 内，结束时基线行数一致。
5. `-p no:randomly` 与随机顺序两种模式都跑通。
6. `-n 4` 并行跑三遍无失败。
7. 覆盖率：行 ≥85%、分支 ≥75%、关键路径 100%。
8. CI 留存 JUnit、覆盖率、失败响应体三类工件。
9. 不稳定测试已标记，重跑率 <5%。
10. 集成测试有独立标记，不被默认套件覆盖。

### 8.3 一页速查清单

把整个改造压成一句话：**依赖注入给了你替换权，测试要做的就是把每个不可控资源替换掉，并且在正确的时机清理**。

顺序记得住就够用了：进入按解析顺序，退出按逆序，会话包事务。

真库除外，其余全部假掉；假不掉的就用事务回滚兜住。这两条覆盖了九成场景。

最后提醒一句：这轮优化把 96 秒压到 9 秒，但真正的收益不是速度，而是"单跑绿、全跑红"这类噪声消失了。测试变快只是副产品，变可信才是目的。
