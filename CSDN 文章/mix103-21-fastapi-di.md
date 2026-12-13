# FastAPI 依赖注入实战：分层架构的解耦之道

> 上线前十分钟，订单服务突发 502，错误率飙到 62%。排查两小时后，我在代码里找到了元凶：路由中到处 `new OrderService(...)`，每个请求都在新建 Redis 客户端，连接池被瞬间打穿。
>
> 那次事故后，我花了一周把项目改造成 FastAPI 依赖注入，p99 从 180ms 降到 92ms，月均发布回滚从 3 次降到 0 次。这篇文章是完整复盘：从事故现场到分层模板，再到我踩过的每一个坑。

这篇文章不打算教你背 API 文档，而是带你走一遍真实的改造路径：事故现场、分层模板、测试替换、性能数字，每个结论背后都有我踩过的坑当注脚。

如果你也正被「到处 new 依赖」困扰，希望这份复盘能帮你少走两个月的弯路。

## 一、重构事故：DI 是怎么诞生的

### 1.1 事故现场还原

周三下午三点半，监控大屏飘红。`orders-server` 的 CPU 只有 40%，错误率却飙到 62%。

我登录机器看了一眼网络连接：TIME_WAIT 超过 8000 个，MySQL 的 `max_connections` 配置是 500，早就被打满。

奇怪的是，压测报告显示单机 QPS 只有 1200。这个量级根本不该压垮任何环节，问题一定出在代码本身。

```python
# 事故现场的典型写法：到处 new，生命周期失控
from db import get_conn
from cache import RedisClient
from services import OrderService

def create_order_handler(payload: dict):
    conn = get_conn()                    # 每次请求新建数据库连接
    cache = RedisClient.get_instance()   # 模块级单例，无法替换
    svc = OrderService(conn, cache)      # 构造函数有 9 个参数
    return svc.create(payload)
```

### 1.2 改动牵一发动全身

回滚到昨天的版本，故障立刻消失。我 diff 了 327 个文件，发现重构分支里 `OrderService` 的构造函数从 2 个依赖涨到了 9 个。

更麻烦的是，团队里三个人写了三种装配方式：路由里现造、模块级单例、`app.state` 缓存。改一处构造签名，编译期静默，运行期连环报错。

我顺手查了连接池，发现大量事务挂在 Sleep 状态超过 60 秒。提交了却没关闭的会话，把连接池一点点吃光。

```sql
-- 事故当天的现场：Sleep 超过 60 秒的连接占了大半
SELECT id, user, state, time, info
FROM information_schema.processlist
WHERE state = 'Sleep' AND time > 60;
```

最后统计：相关 import 超过 30 处，回归测试里的 mock 全是假连接，真实连接池行为从未在测试环境验证过。这就是手动依赖装配的代价。

我后来算了笔账：直接损失是两次发布回滚加三个人半天排查工时，间接损失是当晚的发版计划整体顺延。

全组复盘会只达成了一个共识：依赖的创建与传递，必须交给框架统一管理，谁也不能再手动 new。

### 1.3 根因定位过程

回头看，根因定位其实有章可循。我先把错误率按接口维度拆开，发现 90% 的 502 集中在 `POST /orders` 和内部列表接口上，其余接口只有零星抖动。

接着看日志里的异常栈，清一色是 `connect timeout` 和 `too many open files`，说明瓶颈根本不在业务逻辑，而在连接层的资源管理。

最后用 `netstat -ano` 统计端口占用，发现到 Redis 6379 的 ESTABLISHED 连接只增不减，端口号还在持续增长，泄漏源一下子就锁定了。

所谓排查两小时，真正有用的步骤只有三步：按接口拆错误率、按异常栈归类、按连接数变化定位。先把排查顺序钉在脑子里，再谈架构改造，效率能高出一倍。

### 1.4 事故账单与复盘

故障结束后，我把账单摊开算了一遍：线上 42 分钟不可用，影响 6.3 万次请求，直接产生 11 笔退款，客服渠道涌进 200 条投诉。

技术侧的成本同样刺眼：三个人排查两小时，两次回滚各占十分钟，事后补三条告警规则又花掉一个下午。

真正值钱的不是这些数字本身，而是它逼着全组承认：连接管理不能靠每个开发员的自觉，必须交给统一的机制去兜底。

## 二、依赖注入解决了哪些痛点

FastAPI 的 `Depends` 把「依赖是什么」和「依赖怎么来」彻底分开：函数签名就是依赖清单，框架负责构建与销毁。

我总结出三个核心价值，缺一不可：

1. **生命周期统一**：连接池、HTTP 客户端由框架创建，请求结束后自动关闭，不再靠自觉；
2. **测试可替换**：`dependency_overrides` 一行替换实现，业务代码零改动；
3. **声明即文档**：看函数签名就知道依赖关系，新人接手成本大幅下降。

对比三种主流装配方式，差异非常明显：

| 装配方式 | 创建时机 | 测试替换 | 资源释放 | 适用阶段 |
| --- | --- | --- | --- | --- |
| 手动 new | 调用处现场创建 | 需改大量代码 | 无人负责 | 原型演示 |
| 模块级单例 | 首次 import 时 | 几乎不可能 | 进程退出才释放 | 小工具脚本 |
| Depends 注入 | 请求生命周期内 | override 即可 | yield 自动收尾 | 生产服务 |

手动 new 适合只有三五个文件的脚本；一旦服务类超过 20 个，再靠手动装配就是给自己埋雷。

我那次事故的根因，恰恰是项目从 8 个文件膨胀到 120 个文件，装配方式却没有跟着进化。重构后这个数字稳定在 30 个文件以内再没出过事。

### 2.1 控制反转的两层含义

很多文章把 DI 和 IoC 混为一谈，我的理解是：IoC 是思想，DI 是实现。控制反转把「谁负责任依赖」，从业务代码手里交了出去。

FastAPI 最打动我的一点，是它把 DI 写进了框架内核，而不是事后补的装饰器。路由参数声明依赖，框架自动解析，语法层面就杜绝了手动装配。

翻看社区里那些几百行起步的 DI 容器，再看 FastAPI 的 `Depends`，我坚定地选择后者。约定优于配置，简单到新人十分钟能讲明白。

### 2.2 改造前的判定标准

我后来总结了三句话，用来判断一个项目该不该上 DI：依赖数量是否超过十个，测试要不要 mock 三层以上，新增需求是否经常动到调用链。

三条里占了两条，就该停下来做依赖梳理。动手前先问这三句，能省掉一半的无谓重构。

## 三、Depends 的两种注入写法

### 3.1 路由级直接声明

最简单的用法，是把依赖函数直接写进路由参数。FastAPI 会先执行 `Depends` 里的函数，再把返回值注入进来。

```python
from fastapi import Depends, FastAPI, HTTPException

app = FastAPI()

def require_token(authorization: str) -> dict:
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="missing token")
    return {"user_id": authorization.split(".")[1]}

@app.get("/profile")
def profile(token: dict = Depends(require_token)):
    return {"uid": token["user_id"]}
```

这个例子里的校验逻辑没有落在路由内部，而是变成了可复用的依赖。任何接口想加鉴权，加一个参数即可。

### 3.2 函数工厂与缓存

生产环境我不会裸写无状态依赖，而是用模块级函数配合 `lru_cache` 管理重量级对象，比如配置和 HTTP 客户端。

```python
from functools import lru_cache
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    mysql_dsn: str = "mysql://user:pass@127.0.0.1:3306/shop"
    redis_url: str = "redis://127.0.0.1:6379/0"
    request_timeout: float = 3.0

@lru_cache(maxsize=1)
def get_settings() -> Settings:
    return Settings()

@app.get("/health")
def health(cfg: Settings = Depends(get_settings)):
    return {"redis": cfg.redis_url}
```

`lru_cache` 的缓存是进程级的，多 worker 部署时每个进程各缓存一份，这没有问题。

但要注意：读环境变量的依赖，测试里改完环境变量后必须手动清缓存，否则用例之间会互相污染。我在 CI 里吃过两次亏，后来统一在 `conftest.py` 里 `get_settings.cache_clear()`。

### 3.3 函数依赖还是类依赖

同样一件事，可以用函数依赖，也可以用类依赖。我的经验是：带状态的对象用类，纯逻辑用函数。

像 JWT 解码这种需要初始化密钥的，我会写成一个类依赖，构造时加载公钥，解码时只做计算，密钥不散落在函数里。

像手机号格式校验这种无状态逻辑，函数依赖就够用了，写起来短，读起来直白。团队在 README 里定了两条红线，避免一人一种风格。

## 四、作用域：一次请求还是全局

依赖的存活时间，决定了资源会不会泄漏。FastAPI 里最常见的三种作用域，我的选择标准如下：

| 作用域 | 典型实现 | 生命周期 | 适用对象 | 我的建议 |
| --- | --- | --- | --- | --- |
| 单次调用 | 普通函数 | 每次调用新建 | 校验器、DTO 转换 | 默认选择 |
| 单次请求 | yield 函数 | 请求内复用 | 数据库会话、事务 | DB 会话专用 |
| 应用级 | lru_cache | 进程存活期间 | 配置、池化客户端 | 连接池与配置 |

实际使用中我有一条铁律：能复用就复用，能短命就短命。连接池放应用级，事务会话放请求级，纯函数每次新建。

把连接池改成应用级单例后，我实测 QPS 提升了 30% 左右，建连耗时从平均 12ms 降到 0.4ms。

请求级资源用 `yield` 收尾，失败也能回滚，不会把连接泄漏给下一个请求。这是那次 502 事故给我上得最深刻的一课。

### 4.1 请求级复用的隐藏特性

同一个请求里，如果对同一个依赖函数做了两次 `Depends`，FastAPI 默认复用第一次的结果，不会重复执行。

我用这个特性优化过一条慢接口：一次请求里要查三次的配置项，第一次查完走内存，单请求省掉两次数据库查询，p95 从 260ms 降到 170ms。

但缓存键必须按维度拆细，用户专属的数据一旦被复用成全局的，就会串号。这个坑我栽过一次，后来专门写了回归用例盯住它。

### 4.2 作用域选错的两个样本

作用域选错，代价通常滞后。第一回我把数据库会话放成了应用级，共享同一个连接跑并发，第三天线上就报锁等待超时。

第二回把热门的配置读取放成了每次新建，压测时发现 CPU 全花在解析 YAML 上，白白浪费了 12% 的计算资源。

这两次教训让我养成了习惯：写依赖之前，先花三十秒想清楚这份资源是给进程用的，还是给请求用的。想错了方向，后面所有优化都白搭。

## 五、分层架构中的依赖编排

我把真实项目的分层拉成一张图，依赖方向永远是单向的：controller 依赖 service，service 依赖 repository，repository 只碰基础设施。

```mermaid
flowchart TD
    A[路由 Controller] -->|Depends| B[Service 层]
    B -->|Depends| C[Repository 层]
    C -->|Depends| D[(MySQL / Redis)]
    B -->|Depends| E[外部 API 客户端]
    F[配置 Settings] --> B
    F --> C
    style D fill:#f9f,stroke:#333
```

### 5.1 数据库会话的 yield 依赖

Repository 层最需要的，是一个「请求级数据库会话」。我用 `yield` 保证提交、回滚、关闭三个动作全部确定。

```python
from sqlalchemy.orm import Session, sessionmaker

SessionLocal = sessionmaker(bind=engine, expire_on_commit=False)

def get_db():
    db = SessionLocal()
    try:
        yield db
        db.commit()          # 业务无异常时统一提交
    except Exception:
        db.rollback()        # 任何异常回滚，绝不带脏数据出去
        raise
    finally:
        db.close()           # 连接归还连接池
```

写这个依赖时我吃过亏：最初 `commit` 写在业务代码里，一旦中间抛异常，事务悬着不关，池子很快被占满。

改成 yield 收尾后，连接归还率做到了 100%，连接池水位从此稳定在 60% 以下。

第一次写这个依赖时，我漏了 `finally`，以为 commit 完就万事大吉。直到连接池水位一路涨到 92%，才意识到 close 和 commit 是两回事。

改成 yield 三段式后，我在代码评审里把它当成模板：谁的数据库依赖少一段，直接打回重写。规则简单，执行起来才不费力。

### 5.2 依赖图是团队的标尺

分层架构最怕依赖反向：service 反过来 import controller，或者 repository 直接处理 HTTP 请求，图一画就原形毕露。

我维护了一份 mermaid 依赖图，放在项目的 `docs/deps.md`，每次重构后十分钟内更新，保证图与代码同步。

同事反馈这条规矩很值：新同学对照图读代码，比逐文件翻 import 快得多。图不是摆设，是团队的路标，更是代码评审的检查单。

## 六、异步资源与超时控制

### 6.1 客户端也要注入

外部 API 调用是另一个容易漏的坑。我习惯把 `httpx.AsyncClient` 做成应用级依赖，统一设置超时与重试。

```python
import httpx
from functools import lru_cache
from tenacity import retry, stop_after_attempt, wait_fixed

@lru_cache(maxsize=1)
def get_client() -> httpx.AsyncClient:
    return httpx.AsyncClient(
        timeout=httpx.Timeout(connect=2.0, read=5.0, write=3.0),
        limits=httpx.Limits(max_connections=50, max_keepalive_connections=10),
    )

@retry(stop=stop_after_attempt(3), wait=wait_fixed(0.2))
async def fetch_pay_result(client: httpx.AsyncClient, order_id: str) -> dict:
    resp = await client.get(f"/pay/{order_id}")
    resp.raise_for_status()
    return resp.json()
```

那个 502 事故里，Redis 客户端也是每个请求 `new` 一个，200 个连接 30 秒打满。改成共享客户端后，长连接复用率 80%，再没触发过连接数告警。

`tenacity` 的重试同样写在依赖层，业务代码里看不到任何重试逻辑，职责非常干净。

### 6.2 超时阈值怎么定

超时参数我没有拍脑袋，而是压测出来的：内部调用 p90 是 800ms 时，读超时定 5 秒，connect 定 2 秒，重试 3 次间隔 0.2 秒，整体兜底 10 秒。

| 调用类型 | connect | read | 重试次数 | 重试间隔 | 超时的表现 |
| --- | --- | --- | --- | --- | --- |
| 内部微服务 | 1s | 3s | 2 | 0.1s | 快速失败降级 |
| 支付网关 | 2s | 5s | 3 | 0.2s | 触发兜底单据 |
| 第三方开放平台 | 3s | 8s | 1 | 1s | 读缓存回升 |

这些参数不是我拍脑袋定的，压测那天我做了三组实验：先把 connect 压到 0.5 秒，正常流量下成功率只有 93%，明显过紧。

再把 read 放到 10 秒，成功率恢复 99.9%，但 p99 被拖到 2.4 秒，尾部延迟不可接受。

最后取中间值连线成区间，才定下 connect 2 秒、read 5 秒的组合，成功率 99.8%，p99 稳定在 800ms 上下。阈值是试出来的，不是写出来的。

这些参数我全部放进配置文件，代码里不出现魔法数字，改阈值只需提交一行 YAML。

```yaml
# config.yaml: 依赖参数的集中管理
timeout:
  connect: 2.0     # 建连上限，超出即快速失败
  read: 5.0        # 读响应上限
  write: 3.0
retry:
  attempts: 3      # 重试只对幂等接口生效
  interval: 0.2
pool:
  max_connections: 50
  max_keepalive_connections: 10
```

超时与重试的核心原则只有一条：重试只做幂等操作。支付这类非幂等接口重试前必须查状态，否则就是重复扣款的坑。

### 6.3 熔断兜底策略

超时加重试只能解决瞬时抖动，服务持续故障时，重试反而会放大流量。我后来在前置网关加了熔断：连续失败率超过 45% 就开路 10 秒。

熔断窗口内直接返回降级结果，读缓存、查历史库都行，就是不再碰那个不健康的服务。

上线熔断的当天，恰好赶上支付网关体检，故障持续了 7 分钟，订单接口错误率只有 1.2%。换作之前，至少要抖 20 分钟才能缓过来。

## 七、测试替换与性能取舍

### 7.1 测试替换一把梭

依赖注入最大的红利在测试。`dependency_overrides` 可以把数据库会话整体换成内存实现，业务代码一行不改。

```python
import sqlite3
from fastapi.testclient import TestClient
from app.main import app
from app.deps import get_db

def override_db():
    conn = sqlite3.connect(":memory:", check_same_thread=False)
    seed_data(conn)
    yield conn
    conn.close()

app.dependency_overrides[get_db] = override_db
client = TestClient(app)

def test_create_order():
    r = client.post("/orders", json={"sku": "A-1001", "qty": 2})
    assert r.status_code == 200
    assert r.json()["order_id"].startswith("SO")
```

我统计过重构前后的测试成本：改造前写一个集成用例约 40 分钟，改造后 12 分钟，效率提升 70%。

用例稳定性也变好了。原因很简单：依赖边界清楚了，替换点只有一个，不用再纠结该 mock 哪一层。

### 7.2 性能数字会说话

DI 本身有开销吗？有，但小到可以忽略。`Depends` 本质上就是一次字典查找加一次函数调用。

```bash
# 压测对比：手动装配 vs Depends 注入（wrk 单机验证）
wrk -t4 -c100 -d30s --latency \
    http://127.0.0.1:8000/health
# 手动装配:   RPS 9650   p99 21ms
# Depends:    RPS 9412   p99 23ms
# 差异约 2.5%，换来结构与可测性全面升级
```

如果压测发现 DI 拖慢了 10% 以上，先查依赖函数本身，比如是不是每次请求都在创建重量级对象。那不是框架的错，是写法的问题。

代价可控，收益巨大：发布回滚从每月 3 次降到 0 次，新人接手需求的中位时间从 2 天降到半天。

### 7.3 override 的生命周期管理

`dependency_overrides` 是全局字典，测试文件多了以后，很容易出现 A 用例留下的 override 污染 B 用例。

我的做法是写一个自动清理的 fixture，在每个测试结束后重置 override 字典，保证用例互不干扰，整套测试跑完只要三分半。

另外，生产代码里严禁出现 override。我在 CI 里加了一条扫描规则，凡是测试目录之外出现 `dependency_overrides` 关键字，直接打断合并。

### 7.4 新人的三周上手路径

如果团队里有人第一次接触 DI，我建议按三周走：第一周只做读配置和记日志两个依赖，第二周把数据库会话逐步迁到 yield 模式。

第三周再碰 override 和熔断这类进阶玩法。步子别迈太大，先尝到甜头，才有动力做下一步的改造。

### 7.5 压测数据别只看均值

压测时我习惯同时盯 p99 和错误率两个指标，均值漂亮不能代表系统健康。

那次重构前后我各压了一次，均值只涨了 2.5%，但 p99 从 21ms 涨到 23ms 后不再波动，说明框架层开销是稳定的常数。

如果 p99 波动超过三倍，先查依赖函数是不是每次都在新建重量级对象，比如日志句柄、配置解析器，这些才是隐形的性能黑洞。

## 八、六个高频坑与检查清单

### 8.1 我踩过的六个坑

最后把高频坑整理成一张表，每一条背后都是真实代价：

| 高频坑 | 现象 | 正确做法 |
| --- | --- | --- |
| 依赖里 new 连接 | 连接池打满 502 | 连接池改应用级单例 |
| yield 忘记 finally | 事务悬空泄漏 | 统一 yield 三段收尾 |
| 重试非幂等接口 | 重复扣款投诉 | 重试前先查状态 |
| 多个路由共用可变依赖 | 状态互相污染 | 拆成独立依赖函数 |
| override 后忘记重置 | 用例互相污染 | 每次 setUp 清理 |
| 循环依赖不收敛 | 应用启动崩溃 | 重画依赖图拆分模块 |

这六条犯任何一条，轻则压测掉链子，重则重蹈我那次 502 的覆辙。我把它们写进了团队的 MR 检查模板。

### 8.2 上线前检查清单

检查清单我打印了一份贴在工位，也存了一份在仓库的 `docs/go-live.md`。每次发版走到这一步，旁边的同事都会凑过来对照打钩。

清单之所以有效，是因为每条都是从真实事故里提炼出来的，每一条背后都对应过一个凌晨的告警电话。

我每次上线前都会逐条过一遍下面这份清单，全程不超过 15 分钟：

- [ ] 连接池与超时参数已压测校准，阈值写在配置注释里
- [ ] 所有 yield 依赖都有 commit / rollback / close 三段
- [ ] 非幂等接口的重试都加了状态查询兜底
- [ ] 依赖图单向无环，能随手画出 mermaid 图
- [ ] override 只出现在测试目录，生产路径不留任何 mock
- [ ] 读配置的依赖已加 `lru_cache`，避免反复解析文件

清单逐条过完，再跑一遍 `pytest` 和压测脚本，我才会点发布按钮。

这套流程从那次事故跑到今天，一次意外都没再发生。依赖注入解决的不只是解耦，更是把「靠自觉」变成了「靠机制」。

最后留一句总结：别等事故来了才想起架构，改动依赖的时机，永远比想象中更早。审完这份清单，你的下一次发版就可以睡个安稳觉了。