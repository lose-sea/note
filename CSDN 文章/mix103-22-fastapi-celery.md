> 上线第一周，我的 FastAPI 服务在凌晨三点频繁超时：用户上传报表，接口同步跑十分钟，网关 60 秒就掐断了连接。把耗时逻辑迁到 Celery 后，接口 P50 从 8.7 秒降到 180 毫秒，凌晨的告警几乎绝迹。
>
> 这篇文章记录我从单机同步迁到 Celery 集群的完整过程：任务定义、重试策略、结果回传，还有一次真实的队列故障复盘。文中的数字全部来自我的线上监控。

# FastAPI 后台任务实战：Celery 与任务队列的集成方案

## 一、为什么后台任务最终选了 Celery

### 1.1 同步阻塞的痛点

先说我最开始的方案：接口内直接调用 Pandas 处理报表，算完指标再写库，全程同步等待。

单台 Uvicorn 默认只开一个进程，CPU 密集任务会把事件循环堵死。用户 A 的报表算三分钟，用户 B 的登录请求就在后面干等三分钟。

我用 Locust 压过一轮：8 个并发用户同时导出，接口 P95 冲到 41 秒，网关 502 一大片。

更致命的是进程被杀。同步任务跑到一半，Uvicorn 收到 SIGTERM，任务和用户数据一起消失，连重试的机会都没有。

线上反馈的措辞很直接："报表没出来，我数据还搞没了。" 这句话让我下决心换架构。

我当时的量化目标有三条：接口 P95 低于 1 秒、任务不因重启丢失、Worker 可以横向扩容。

### 1.2 三种后台方案对比

当时我评估了三种方案：线程池、FastAPI 内置的 BackgroundTasks、Celery，结论先看表。

| 方案 | 进程隔离 | 失败重试 | 分布式 | 适合场景 |
| --- | --- | --- | --- | --- |
| 线程池 | 无 | 手动 | 无 | 秒级轻任务 |
| BackgroundTasks | 无 | 无 | 无 | 响应后发邮件 |
| Celery | 有 | 内置 | 有 | 分钟级重任务 |

BackgroundTasks 适合"响应完成后顺手发个邮件"，但它挂在请求进程里，进程一重启任务就没了。

线程池能挡一阵，可 GIL 让 CPU 密集任务几乎不并行。我实测 8 线程跑 Pandas 只快了 1.3 倍，内存却涨了 8 倍。

最终选 Celery，因为它把任务、队列、Worker 拆成独立进程，进程挂了消息还能重新投递，天然支持横向扩容。

还有一个容易被忽略的点：BackgroundTasks 挂在请求协程里执行，任务里一旦出现阻塞 I/O，整条链路都会被拖慢。而 Celery 的 Worker 是独立进程，有独立的事件循环和资源配额，消息确认机制保证任务要么成功要么重试，不会在进程重启时半途蒸发。

整套架构长这样：接口只管入队，Worker 慢慢消化，Redis 既当消息代理又当结果后端。

```mermaid
flowchart LR
    U[用户请求] --> F[FastAPI 接口]
    F -->|delay 入队| B[(Redis Broker)]
    B --> C[Celery Worker]
    C --> T[执行任务]
    T -->|update_state| R[(Redis Backend)]
    W[前端轮询] -->|task_id| R
    T -->|失败重试| B
```

我的判断标准很朴素：任务耗时超过 30 秒，或者需要重试，或者要扩容，直接上 Celery，别在 FastAPI 里硬扛。

有人问为什么不用纯消息队列加监听脚本。答案很简单：任务状态、重试、结果存储都要自己写，节省的两周工作量根本不值得。

## 二、搭建最小可运行的 Celery 开发环境

### 2.1 依赖与目录结构

开发机是 Windows 上的 Python 3.10，先建虚拟环境再装依赖，避免污染系统 Python。

```bash
python -m venv .venv
.venv\Scripts\activate
pip install "fastapi[standard]"
pip install uvicorn celery[redis] flower
```

版本我锁定在 celery 5.3.x 和 redis 5.x，升级大版本前先看 changelog，比如 5.0 就改过结果键的编码规则。

版本锁定也别偷懒：我把 celery、redis、flower 写进 requirements.txt，固定在大版本内滚动升级。同事有一次直接装了 Celery 5.4，结果键编码格式变化，旧任务全部读取失败，回滚后花了半天对账，从那以后锁版本成了团队铁律。

升级前重点看序列化、结果键、队列名这几类不向后兼容的改动，比看新特性列表更实在。

Celery 实例单独放一个文件，不在 main.py 里创建，这是避免循环导入的关键。

目录结构保持功能分层：main.py 管入口，celery_app.py 管实例，tasks.py 管任务，routers/report.py 管接口。

有个 Windows 专属的坑：Celery 的 prefork 池依赖 fork，Windows 上不支持，开发时要用 --pool=solo 或 --pool=threads。

我们的 Worker 只在 Linux 容器里跑 prefork，Windows 开发机只起 solo 池做联调，两边结论要分开记录。

### 2.2 消息代理与结果后端

Celery 需要消息代理传任务，还需要结果后端存状态，我用一个 Redis 全包。

本地开发用 Docker 起 Redis 7，一条命令的事，数据落盘配置见下。

```yaml
services:
  redis:
    image: redis:7-alpine
    container_name: celery-redis
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
```

生产环境的 Redis 必须开 AOF，否则节点重启会丢消息，这个坑我后面专门复盘过。

代理选型我对比过 Redis 和 RabbitMQ，表里是当时的判断依据。

| 维度 | Redis | RabbitMQ |
| --- | --- | --- |
| 部署成本 | 低，一个容器 | 高，依赖 Erlang |
| 消息可靠性 | 中，需开 AOF | 高，持久化强 |
| 运维熟悉度 | 高 | 低 |
| 适用规模 | 中小集群 | 大型复杂路由 |

我选 Redis 的理由很朴实：团队没人玩过 RabbitMQ，而 Redis 我们线上已经跑了一年。

Redis 做代理时还要坚持分库：消息键放 0 号库，结果键放 1 号库。某次线上排查我顺手用 KEYS 扫了一遍，两类键混在一起，定位半天才找到问题。从那以后库号写进部署模板，成为硬性要求，Dump 排查时一次就能看清归属。

Redis 做代理有个边界要记住：visibility_timeout 默认 3600 秒，超过一小时的任务会被重新投递，长任务必须把它调大。

## 三、在 FastAPI 应用生命周期里挂载 Celery

### 3.1 全局实例与配置

Celery 实例我用工厂函数创建，方便测试时替换配置，而不是模块级写死。

```python
# celery_app.py
from celery import Celery

def make_celery() -> Celery:
    app = Celery(
        "fastapi_demo",
        broker="redis://localhost:6379/0",
        backend="redis://localhost:6379/1",
    )
    app.conf.update(
        task_serializer="json",
        result_serializer="json",
        accept_content=["json"],
        timezone="Asia/Shanghai",
        enable_utc=True,
        task_track_started=True,
    )
    return app

celery_app = make_celery()
```

序列化统一 JSON，别用默认 pickle。跨语言调用、人肉排查线上消息，都靠它省事。

task_track_started=True 必须开，否则前端永远看不到 STARTED 状态，排障时两眼一抹黑。

broker 和 backend 用 0、1 两个库号分开，防止结果键污染消息键，Dump 排查时清晰很多。

生产环境我用 pydantic-settings 读环境变量，Redis 连接串走密钥管理，代码里不留明文。

### 3.2 生命周期挂载与依赖注入

FastAPI 的 lifespan 里只做一件事：触发任务模块导入，让 Celery 注册上所有任务。

```python
# main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI

from celery_app import celery_app
import tasks  # 导入以注册任务

@asynccontextmanager
async def lifespan(app: FastAPI):
    celery_app.loader.import_default_modules()
    yield

app = FastAPI(title="报表平台", lifespan=lifespan)
app.include_router(report.router)
```

注意不要在 lifespan 里调用 celery_app.start()，Worker 进程自己会做，重复启动反而报错。

接口里通过依赖注入拿实例，比到处 import 全局对象更容易测试。团队小，我直接传模块对象，没再包一层。

Worker 启动命令要在项目根目录跑，保证 celery_app 能被 import 到，路径不对会报 ModuleNotFoundError。

我习惯在 Docker 镜像的 CMD 里写死工作目录与启动命令，保证每次部署的路径一致，省掉一半环境类报错。

## 四、任务定义与失败重试的策略

### 4.1 任务拆分与绑定

报表生成我拆成四个环节：拉数据、算指标、导出 Excel、通知回调，一个任务管一件事。

```python
# tasks.py
from celery_app import celery_app

@celery_app.task(
    bind=True,
    name="report.generate",
    acks_late=True,
    reject_on_worker_lost=True,
    max_retries=3,
    retry_backoff=True,
    retry_backoff_max=300,
    time_limit=600,
)
def generate_report(self, report_id: int):
    data = fetch_raw(report_id)      # 拉数据
    metrics = compute_metrics(data)  # 算指标
    path = export_excel(metrics)     # 导出文件
    notify_done(report_id, path)     # 通知回调
    return {"report_id": report_id, "path": path}
```

bind=True 让任务体内能访问 self.retry() 和 self.request.id，重试逻辑必须靠它。

acks_late=True 表示执行完才确认消息。Worker 中途崩溃，消息会重新投递，任务不丢。

代价是消息可能被重复投递，所以幂等设计必须配套，这一点我在下一节细说。

任务 name 建议带上动词命名空间，我在 v2 升级时给全部任务加了后缀，队列里一眼能分清版本。

日志对齐也有讲究。Celery 会把 task_id 自动写进日志，我在应用日志里统一按 task_id 归集，前端报障时把字符串贴过来，五分钟能追完整条链路，比盯监控面板更管用。这个习惯帮我救过两次线上问题。

### 4.2 重试策略与幂等设计

重试次数和退避要按任务耗时定，不能一刀切，报表任务的参数如下。

| 参数 | 我的取值 | 设计理由 |
| --- | --- | --- |
| max_retries | 3 | 重试太多拖垮队列 |
| retry_backoff | True | 指数退避 8/16/32 秒 |
| retry_backoff_max | 300 | 退避封顶 5 分钟 |
| time_limit | 600 | 超 10 分钟算故障 |

重试只对可恢复的异常生效：网络超时、外部接口 5xx、资源暂不可用。代码 bug 型异常重试一万次也是白搭。

我的做法是只在 OSError 和特定业务异常上调用 self.retry，其余直接抛出进失败队列。

重试时把原异常带进 meta：self.retry(exc=exc)，配合日志里的 task_id，排障时一眼看到失败原因。

文件生成必须幂等：同一个 report_id 重复执行，结果要一致，否则重试会产出两份文件。

我的做法是任务开头检查目标文件是否已存在，存在就返回旧路径，跳过计算。

数据库写入同样处理：用 report_id 做唯一索引，重复执行走 UPDATE 而不是 INSERT。

对重复提交还有一道闸：入队时用 apply_async(task_id=uuid) 并配合 Redis SETNX，同一报表只允许一个执行中任务。

还有一道易踩的边界：Redis 代理的 visibility_timeout 默认只有 3600 秒，任务执行超过一小时会被视为卡死，消息自动重新投递，Worker 可能同时拿到两个相同任务。

我跑过一次 90 分钟的 ETL，就在这里栽了跟头，后来把参数调到 7200 秒，再配合 SETNX 锁做双保险。长任务的超时参数建议单独建表管理，别混在全局配置里。

## 五、任务结果回传与前端轮询

### 5.1 提交与查询接口

前端需要用 task_id 轮询进度，提交接口只负责入队，不碰计算。

```python
# routers/report.py
from fastapi import APIRouter
from celery.result import AsyncResult

from celery_app import celery_app
from tasks import generate_report

router = APIRouter(prefix="/api", tags=["report"])

@router.post("/reports/{rid}/generate", status_code=202)
async def submit_report(rid: int):
    result = generate_report.delay(rid)
    return {"task_id": result.id, "state": "PENDING"}

@router.get("/tasks/{task_id}")
async def get_task(task_id: str):
    result = AsyncResult(task_id, app=celery_app)
    meta = result.info if result.state == "PROGRESS" else result.state
    return {"task_id": task_id, "state": result.state, "progress": meta}
```

delay() 是异步入队，接口瞬间返回，这就是 P50 从 8.7 秒降到 180 毫秒的直接原因。

提交接口还有一个细节：入队之前先校验参数，非法请求直接返回 400，别让脏数据进队列。我上线第一周就有一次把负数报表编号送进队列，Worker 算到一半才抛错，白白占了一次任务配额，还得手动清理积压。校验前置成本几乎为零，收益立竿见影。

返回 202 Accepted 语义更准确：请求已接受，结果未就绪，前端该去轮询。

任务内部更新进度用 self.update_state(state="PROGRESS", meta={"pct": 66})，前端每 3 秒拉一次。

接口返回的 JSON 长这样，前端直接消费，不需要理解 Celery 内部结构。

```json
{
  "task_id": "58f0c1e2-9a3b-4c5d-8e6f-1a2b3c4d5e6f",
  "state": "PROGRESS",
  "progress": {
    "pct": 66,
    "stage": "computing_metrics"
  }
}
```

结果后端要设过期时间，result_expires=86400，不然 Redis 里的结果键会堆成内存炸弹。

结果过期后前端再查会得到 PENDING，我在前端加了兜底文案：任务超时未完成，请重新提交。

### 5.2 任务状态机解读

Celery 的状态流转值得单独记一下，前后端对状态的约定必须一致。

| 状态 | 含义 | 前端动作 |
| --- | --- | --- |
| PENDING | 等待执行 | 显示排队中 |
| STARTED | Worker 开始执行 | 显示运行中 |
| PROGRESS | 自定义进度 | 刷新进度条 |
| SUCCESS | 执行成功 | 拉取结果 |
| FAILURE | 执行失败 | 展示错误原因 |

一个陷阱：PENDING 也可能是结果被 Redis 清掉后的假象，别只靠状态判断任务是否还存在。

状态字段我用字符串约定，前后端各有一个枚举类对齐，新增状态必须两端同改，避免悄悄漂移。

我前端的轮询策略是前 60 秒每 3 秒一次，之后降频到 10 秒，SUCCESS 或 FAILURE 立即停止。

还有一点容易被忽略：结果键过期后，result.state 会悄悄回到 PENDING，前端必须区分是任务没执行还是结果已过期。我的做法是记录提交时间，轮询超过 30 分钟直接提示用户重新提交，而不是无限等下去。否则用户看到的永远是排队中，值班同学天天被问同一个问题。

## 六、队列路由与并发限流配置

### 6.1 多队列与路由规则

一开始所有任务挤在默认队列，一条报表任务就能把队列堵死，邮件、通知跟着排队。

后来我拆成三个队列：report 管报表，mail 管通知，etl 管数据同步。

```python
# celery_app.py 追加
celery_app.conf.task_routes = {
    "report.*": {"queue": "report"},
    "mail.*": {"queue": "mail"},
    "etl.*": {"queue": "etl"},
}
```

各队列单独起 Worker，互不干扰。报表队列再挤，也不影响邮件任务的投递和验收。启动命令一条一行，形如 celery -A celery_app worker -Q report -c 2，并发数按任务类型分别给，部署脚本里用变量循环生成，发布时不会漏启动任何一个队列。

部署脚本里我加了 Worker 优雅退出：发 SIGTERM 后等当前任务跑完再停，配合 acks_late，发布期间零任务丢失。

队列还要预留失败出口。重试三次仍失败的任务会留在主队列里反复污染监控数据，我单独开了 failed 队列，失败任务统一丢进去，由值班脚本定时汇总告警，主队列只留健康任务。这个改动让失败率指标变得可信，告警误报率降了一大截。

### 6.2 并发与限流参数

Worker 并发数不是越大越好，我按任务类型实测后才定下参数。

| 参数 | report 队列 | 理由 |
| --- | --- | --- |
| concurrency | 2 | CPU 密集，多开反而排队 |
| prefetch_multiplier | 1 | 防长任务占坑 |
| rate_limit | 60/m | 外部接口限额 |
| pool | prefork | 进程隔离更稳 |

prefetch_multiplier=1 对长任务最重要：默认一次预取 4 个任务，慢任务会占住预取名额，后面的短任务干着急。

外部依赖限流用 rate_limit="60/m"，我实测第三方报表服务每分钟只放行 60 次，超了直接 429。

限流参数不是拍脑袋定的。我先扒了第三方接口文档，确认每分钟 60 次的配额，再按峰值 1.5 倍冗余配到 90，稳定运行 30 天没有一次 429 才固定下来。配小了任务白排队，配大了接口直接报错，宁可先保守后放宽，观察线上再迭代。

内存也要提前算：每个 prefork 子进程都会加载约 300MB 的报表库，-c 4 就意味 1.2GB，云上买多大内存先按这个算。

长任务队列别和实时性要求高的任务混在一个 Worker，我的经验是拆开以后两边都稳了。

## 七、监控、告警与真实故障复盘

### 7.1 监控面板与关键指标

Flower 是必备的运维面板，pip install flower 后一条命令即可启动：celery -A celery_app flower --port=5555 --basic-auth=admin:secret，队列积压和 Worker 心跳一目了然。

我盯三个指标：队列积压数、任务失败率、Worker 心跳数，积压超过 100 条就触发告警。

失败率我按天看，超过 2% 就要查：要么外部接口在抽风，要么代码有隐蔽 bug。

Flower 千万别暴露公网，我加过 basic auth 还不够，后来干脆只允许跳板机访问，安全组锁死在内网。

### 7.2 一次任务静默丢失的复盘

上线第二周凌晨，用户反馈报表迟迟不出，可队列里一个任务都没有，很诡异。

排查发现是 Redis 容器 OOM 被重启，AOF 没开，积压的消息全部清空，任务静默丢失。

这套排查命令我现在一直留着，遇到类似问题先跑一遍。

```bash
celery -A celery_app inspect active
celery -A celery_app inspect reserved
celery inspect ping -A celery_app
celery purge -Q report -f
```

那次 OOM 的根因是结果键没设过期：result_expires 默认一天，任务量上来后堆积远快于清理。

我把过期改到 6 小时，并把 Redis 内存从 128MB 提到 512MB，再没复发过。

监控上我还补了一条内存增长曲线：任务量从每天两千涨到八千时，Redis 内存曲线斜率明显变陡，这就是结果键堆积的早期信号。现在内存使用率超过 70% 就报警，提前扩容或清理，而不是等容器 OOM 把进程打崩。曲线比平均值更能暴露问题，告警阈值别只看瞬时值。

另外记住：Worker 心跳断了 30 秒以上，Flower 会标红，盯住这个小信号就能提前发现故障。

告警我分了两个档位：积压超 100 条是警告级，超 500 条直接呼叫值班；失败率连续三个小时超 2% 也升级为高优先级。宁可多打扰人，也不让故障过夜。

## 八、六个高频坑，一次帮你避开

下面六条都是我和同事真实踩过的，按线上出现频率排序。

| 坑 | 现象 | 解法 |
| --- | --- | --- |
| JSON 未统一 | 任务报 pickle 异常 | 全链路 json serializer |
| ack 提前确认 | Worker 崩溃任务丢失 | acks_late=True |
| 任务不幂等 | 重试产生重复文件 | report_id 去重 |
| 队列未拆分 | 慢任务堵死全站 | task_routes 分队列 |
| 状态一直 PENDING | 前端假死 | 开 task_track_started |
| 误用 celery purge | 队列任务全部消失 | 只在维护窗口用 |

第一条最阴：task_serializer 和 accept_content 只改了一边，跨进程反序列化直接炸。我在 CI 里加了全量任务冒烟测试，每批配置改动都跑一遍。

队列拆分那条也别偷懒，我见过同一个队列塞千条长任务，首页接口跟着挂了 40 分钟。

排查时我第一反应是 Worker 进程挂了，ps 一看好好的，再看队列积压数字才反应过来是路由没拆。那次以后我把队列积压监控接到了企业微信机器人，超过阈值群里直接艾特负责人。

每条坑后面都跟着具体参数，配置前先对照这张表过一遍，能省下大半夜的排查时间。

抛开参数不谈，我最有感触的是心态：不要迷信队列能解决所有问题。任务本身写得低效，队列只会让问题晚点暴露，排查起来反而更难。我压测前先给每个任务做了耗时画像，快的 2 秒，慢的 90 分钟，再按耗时分配队列与超时参数，心里才有底，调参也不再靠猜。

## 九、上线前必须过一遍的检查清单

最后是发布前的必查项，我把这张表贴在团队发布流程里，少一次线上事故。

| 检查项 | 检查内容 | 判定标准 |
| --- | --- | --- |
| 序列化配置 | 双写与发送 | 无 pickle 字样 |
| 重试参数 | 次数与退避 | 符合任务耗时 |
| 幂等逻辑 | 重复执行一致性 | 单元测试通过 |
| 队列路由 | 任务归属 | 压测不串队列 |
| 监控联通 | Flower 心跳 | 告警能触发 |
| Redis AOF | 持久化 | appendonly yes |
| 限流配置 | 外部依赖配额 | 无 429 堆积 |

检查完毕再压测一轮：并发 20 个提交，盯队列积压和接口 P95，都达标再切流量。

压测指标我的及格线是：20 并发下接口 P95 小于 800ms，队列积压 5 分钟内回到 0，Worker 内存稳定不增长。

全部绿灯后按 10% 到 50% 到 100% 切流量，灰度期盯失败率面板，出问题回滚配置即可。

准备好就可以把 Worker 挂到 systemd 或容器编排里，和 Web 服务一起随发布走。

这就是我 FastAPI 接 Celery 的完整实践。从同步 8.7 秒到入队 180 毫秒，变的不是代码量，而是把"算不动"改成了"慢慢算"，系统终于有了该有的样子。