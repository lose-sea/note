# FastAPI 后台任务与队列实战

> 上线第三天，报表导出的投诉来了三次：接口全部返回 202，日志里一条异常都没有，用户就是收不到邮件。
>
> 四个小时后我才想明白，罪魁祸首是 BackgroundTasks：它跟着请求进程一起结束，那次滚动重启把 4 个任务连同已经跑掉的 21 秒数据一起抹掉了。下面是重新设计后的方案，以及我们踩过的每一个坑。

## 一、一次丢任务的深夜复盘

### 1.1 现象与第一轮排查

那天 21:40 到 22:10，导出接口总共收到 37 次调用，成功产出文件的只有 26 次，剩下 11 次用户只拿到一个 202 状态码和一句“任务已提交”。

监控面板上 QPS、P99、错误率全部正常，5xx 是零。这种“指标全绿但用户受伤”的故障，最难的地方在于你连排查入口都找不到。

我从 Nginx 访问日志里把那 11 个请求的 trace_id 抓出来，逐个 grep 应用日志，发现它们都有 create_report 的入参日志，却没有对应的 build_report 开始日志。

更怪的是，这 11 个请求分散在三个不同的用户上，参数各不相同，看不出任何共性。唯一能对齐的线索是提交时间：全部落在 21:52 到 22:04 之间，而那个区间正好有一次发布。

```bash
# 1) 拿出问题请求的 trace_id
grep "POST /v1/reports" /var/log/nginx/access.log | grep " 202 " | tail -11

# 2) 逐个对齐应用日志，看任务函数有没有真正开始
grep -c "build_report.start" /var/log/api/app.log

# 3) 确认进程在故障窗口里重启过几次
systemctl show api.service -p NRestarts -p ExecMainStartTimestamp
```

### 1.2 定位到请求结束

真正让我警觉的是一行 uvicorn 日志：21:52:14 Application startup complete。也就是说 21:52 前后容器被重启过一次。

而 BackgroundTasks 的实现非常朴素：它只是把函数塞进“响应发送之后”的 await 队列，请求结束、进程退出，这个队列就地蒸发。

没有持久化、没有确认、没有重试，连“任务有没有跑完”这个问题都无法回答。它本质上不是队列，而是响应之后的一个回调。

事后想，这个设计本身没有错，错的是我们把它当成了队列。名字里的 Background 说的是执行位置，不是可靠性等级，这两个词在中文里被翻译成同一个“后台”，很容易读混。

### 1.3 我们定下的三条线

复盘会上我们定了三条线，后面所有设计都围绕它们：任务必须可持久化，进程死了任务还在；任务必须可观测，任何一个 job_id 能查到状态；任务必须可重放，失败能重试、能人工补。

这三条线听起来很重，实际落地并不需要 Kafka。我们用 Redis Stream 加一张 Postgres 状态表，一个下午就跑通了。

在选型之前我们算过一笔账：真上 Celery 要多一个 broker、一套 worker 部署、一个 beat 进程和 flower 监控，四个组件的运维成本不会低于自己写两百行代码。需求只有“别丢任务”四个字，没必要为通用性付那份钱。

## 二、进程内任务的三个硬约束

### 2.1 生命周期只到响应

官方文档写得很清楚：BackgroundTasks 在返回响应之后执行。这句话的反面是——响应之后进程的任何变动，它都不负责。

容器滚动更新、OOM Kill、worker 数量调整，甚至 uvicorn 的 --reload 保存一次文件，都会让在途任务消失。我们那次就是滚动更新。

这类故障最迷惑人的地方是：接口层面完全正确，状态码、响应体、耗时都挑不出毛病。错的只是那个没人检查的副作用。

我后来把这套用法总结成一句话：BackgroundTasks 只适合做“失败了也无所谓”的事情，比如写一条审计日志、发一个埋点。凡是失败会让用户损失数据或者白等的，都不该交给它。

```python
from fastapi import APIRouter, BackgroundTasks

router = APIRouter()

@router.post("/v1/reports")
async def create_report(payload: dict, bg: BackgroundTasks):
    # 错误示范：任务活在请求进程里，没有持久化、没有确认、没有重试
    bg.add_task(build_report, payload["range"], payload["user_id"])
    return {"status": "queued"}   # 不管最后成不成，都回 202
```

### 2.2 无法跨进程重试

另一类更隐蔽的问题是多 worker。uvicorn --workers 4 会 fork 4 个进程，BackgroundTasks 只在处理该请求的那一个进程里跑，别的进程完全不知道它的存在。

所以它既不能被别的 worker 接手，也不能在失败后重新排队。你只能接受“这次失败就永远失败”这个结论。

更麻烦的是它连异常都不往外抛。任务函数里 raise，日志里只有一行 Task exception was never retrieved，很多人根本不会去看。

我们当时的临时兜底是加了一行统计日志，记录“收到请求但没跑到任务结尾”的比例。跑了一周发现这个比例和 P99 强相关：P99 一高，任务就死一片，因为请求一慢，容器就开始扩缩容。

### 2.3 并发与内存无上限

BackgroundTasks 没有并发控制。100 个请求同时进来，就是 100 个 pandas 任务同时抢 CPU 和内存，8G 的容器会在两分钟内被打爆。

我们后来在外部队列里加了 per-kind 的并发上限，report 类任务全局最多 3 个并行，宁可排队也不要把机器压死。

限流实现不需要第三方组件。一个按 kind 分组的 asyncio.Semaphore，再加 Redis 上的租约做跨进程上限，抢不到信号量就让消息留在 pending 列表里等下一轮，比在应用里堆内存队列安全得多。

| 维度 | BackgroundTasks | 外部队列 |
| --- | --- | --- |
| 进程重启 | 任务直接消失 | 消息仍在，可被接手 |
| 失败重试 | 无 | 退避重试 + 死信 |
| 并发控制 | 无，请求数即并发 | 按 kind 限流 |
| 跨进程协作 | 不支持 | 消费组天然支持 |
| 状态可观测 | 只能靠日志 | 状态表 + 进度查询 |

实测下来，单进程 3 并行的吞吐是每小时 640 个报表，和客户的实际需求差不多，反而比之前不限流时的 800 个更稳，因为失败率从 12% 掉到了 0.4%。

## 三、外部队列的最小可用形态

### 3.1 为什么选 Redis 流

评估过三个方案：Celery 加 Redis、RQ、以及基于 Redis Stream 自己写。Celery 生态最全，但我们只有两类任务，引入 beat、worker、flower 一整套运维成本太高。

RQ 足够简单，可惜重试和死信要自己补，补完以后代码量和自研差不多。Redis Stream 自带消费组、XACK 和 pending 列表，正好覆盖我们需要的三件事。

我们线上本来就有 Redis，加一条 stream 几乎零成本。最终是 12 行生产者代码加一个 60 行的 worker，跑到现在没出过问题。

还有一个隐性好处：Stream 的消息 ID 天然单调递增，排查时按时间窗口一次捞出来，比翻 Celery 的 result backend 舒服太多。出问题的时候你不需要猜，只需要 XRANGE。

成本也要算清楚。自己写意味着你要负责消费组重建、pending 回收、消息裁剪，这三件事每件都有坑，但加起来不超过三百行代码，比维护四个组件轻。

### 3.2 生产者与消费者约定

约定比代码重要。我们定死四件事：消息里必须带 job_id；attempt 用字符串存，因为 Redis 只有 string；payload 一律 JSON 序列化；XADD 必须发生在写库成功之后。

```python
import json, uuid, redis.asyncio as aioredis

STREAM = "jobs:report"

async def enqueue(r: aioredis.Redis, payload: dict) -> str:
    job_id = uuid.uuid4().hex
    await r.xadd(STREAM, {
        "job_id": job_id,
        "kind": "report",
        "payload": json.dumps(payload, ensure_ascii=False),
        "attempt": "0",
    }, maxlen=100_000, approximate=True)
    return job_id      # 先落库成功、再 XADD，202 才有意义
```

顺序反了会怎样？先 XADD 再写库，worker 可能在状态行还不存在时就取到消息，查不到 job_id 然后抛 TaskNotFound，这种竞态非常难复现。

maxlen 必须设。我们的 stream 曾经因为没人裁剪，一天涨到 4.7GB，把 Redis 内存告警直接打红。100 万条的近似裁剪足够覆盖任何故障窗口，真丢也只会丢那些早就该被处理完的。

### 3.3 幂等键的设计

每个任务带一个 idem_key，由 user_id、kind、业务参数哈希生成，数据库唯一索引兜底。用户连点三次导出，只会产生一个任务，后两次直接返回已有的 job_id。

哈希的输入要小心。只放真正影响结果的业务字段，时间戳和随机数绝对不能掺进去，否则每次点出来的 key 都不一样，幂等永远命中不了，等于白做。

```mermaid
flowchart LR
    A["POST /v1/reports"] --> B["写 task_jobs pending"]
    B --> C["XADD jobs:report"]
    C --> D["返回 202 + job_id"]
    D --> E["Worker XREADGROUP"]
    E --> F{"执行成功?"}
    F -- 是 --> G["state=done 并回调"]
    F -- 否 --> H["attempt+1 退避重入"]
    H --> I{"attempt > 5?"}
    I -- 是 --> J["进死信 DLQ"]
```

这张图的顺序是刻意的：落库在投递之前，回调在状态落定之后。任何一步反过来，都会留下“有消息没状态”或者“有状态没通知”的脏数据。

## 四、任务状态表与回调设计

### 4.1 状态机的四个态

状态只有四个：pending、running、done、failed。failed 之后允许人工或自动重试回到 pending，但 done 绝不允许回到 running。

这条用数据库的 check 约束挡住，比在代码里 if 一遍可靠得多，因为总有人会在某个补偿脚本里绕过你的服务层。

```sql
CREATE TABLE task_jobs (
  job_id      VARCHAR(32) PRIMARY KEY,
  kind        VARCHAR(32) NOT NULL,
  payload     JSONB NOT NULL,
  state       VARCHAR(16) NOT NULL DEFAULT 'pending',
  progress    SMALLINT NOT NULL DEFAULT 0,
  attempt     SMALLINT NOT NULL DEFAULT 0,
  idem_key    VARCHAR(64) UNIQUE,
  owner       VARCHAR(64),
  err_code    VARCHAR(48),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_jobs_state_created ON task_jobs (state, created_at);
```

task_jobs 每月大约 260 万行，我们只保留 30 天的 done 记录，超期的按 created_at 分批删，每批 5000 行，避免一个 DELETE 把表锁上十几秒。

另外 owner 字段带 TTL 语义，worker 每 10 秒续一次锁，锁过期就说明这个 worker 已经死了，别的机器可以放心接管。

### 4.2 回调要带签名

下游系统靠回调知道任务完成。回调体必须带 job_id、state、result 和 HMAC 签名，接收方验签失败直接丢弃，避免有人伪造回调触发业务动作。

```json
{
  "job_id": "9f2c1a7d4e",
  "state": "done",
  "progress": 100,
  "attempt": 0,
  "finished_at": "2026-12-10T09:41:07Z",
  "result": {"rows": 18422, "url": "https://cdn.example.com/r/9f2c1a7d4e.xlsx"},
  "sign": "sha256=5d1b8c0e7a2f"
}
```

回调失败要重试，但不能无限重试。我们给回调单独一条三次退避，失败后落 callback_dlq，由补偿任务每小时扫一次。

回调地址还要做白名单。曾经有租户填了一个内网地址，我们的补偿任务直接把请求打到了内网元数据接口上，那次之后所有 URL 都要过协议和网段校验。

注意回调超时要短。下游接口卡住 30 秒，会把你的 worker 一起拖住，回调 timeout 我们设的是 5 秒。

签名密钥单独放配置中心，不进镜像也不进代码仓库。轮换时新旧密钥同时有效 24 小时，避免发布那一瞬间所有回调一起验签失败，那种故障排查起来非常费时间。

### 4.3 状态写入的时序

所有状态变更走同一个函数 update_state，内部用 UPDATE ... WHERE state = expected 做乐观锁。两个 worker 抢同一个任务时，只有一个能更新成功。

这条约束救过我们一次：某次 Redis 主从切换导致消息重复投递，同一份报表被两个 worker 同时处理，靠乐观锁只写入了一次 ended 状态。

核心就是那条带条件的 UPDATE。影响行数为 0，说明这个任务已经被别人改过状态，本次提交必须整个丢弃，绝不能再覆盖 err_code 和 result。

状态更新和回调入队要在同一个事务里，或者用 outbox 表兜底。我们的做法是先写本地 outbox，再由一个协程异步投递，宁可多投一次也不能漏投。

## 五、重试策略与死信队列

### 5.1 指数退避与抖动

```python
import random

BACKOFF = [5, 15, 45, 120, 300]
RETRYABLE = {"TimeoutError", "ConnectionError", "StoreBusy"}

def next_delay(attempt: int) -> int:
    base = BACKOFF[min(attempt, len(BACKOFF) - 1)]
    return base + random.randint(0, base // 2)   # 抖动，避免集体重试

def should_retry(exc: Exception, attempt: int) -> bool:
    if attempt >= 5:
        return False
    return type(exc).__name__ in RETRYABLE   # 参数错、权限错直接进 DLQ
```

五档分别是 5 秒、15 秒、45 秒、120 秒、300 秒，再叠 0 到 50% 的随机抖动。抖动是必须的，否则一批同时失败的任务会在同一秒集体重试，把下游再打挂一次。

我们把下次执行时间写进 delay 的 sorted set，而不是在 worker 里 sleep。sleep 会占住一个消费者位，任务量一大所有并发就全卡住了。

实现上是一个 ZSET，score 存下次执行的时间戳。另起一个轻量协程每 500 毫秒 ZRANGEBYSCORE 捞到期的成员搬回主流，这个协程挂了也不会丢任务，消息始终躺在 Redis 里。

### 5.2 什么错误不该重试

判断标准只有一条：同样的输入再跑一次，结果会不会变。参数校验失败、权限不足、文件不存在，这些重试一万次也一样。

数据库连接超时、对象存储 5xx、下游限流，这些属于环境问题，值得退避重试。分类做错，重试会把一个五分钟的小故障放大成三小时。

映射表写在配置里，不要让业务代码自己判断该不该重试。重试是运维策略，一旦散落在业务分支里，半年后没人说得清某个错误到底会重试几次。

| 错误类型 | 是否重试 | 处置方式 |
| --- | --- | --- |
| 参数校验失败 | 否 | 直接 failed，返回错误码 |
| 权限或 token 失效 | 否 | 进死信，等人工换凭据 |
| 数据库连接超时 | 是 | 退避重试，最多 5 次 |
| 对象存储 5xx | 是 | 退避重试，超过进死信 |
| 下游限流 429 | 是 | 按 Retry-After 拉长间隔 |

### 5.3 死信队列的处置

attempt 超过 5 次，消息进 jobs:report:dlq，同时把任务状态置为 dead，err_code 记录最后一次的异常类型。

死信不是垃圾桶。我们每天早上九点有一个巡检脚本统计 DLQ 长度，超过 20 条发告警；每条死信都能在后台一键重放，重放时 attempt 归零并换新的 job_id。

巡检脚本只做三件事：XLEN 看长度、XREVRANGE 取最近五条看错误分布、按 err_code 聚合出前三位。三行 redis-cli 就够了，不需要额外起一个服务。

重放必须谨慎。我们的规则是同一个 job_id 一周内最多重放两次，第三次必须走人工工单，否则一个坏任务能被反复重放成一场真正的生产事故。

## 六、进度查询接口的实现细节

### 6.1 进度写在哪里

进度不能每条消息写一次数据库。18422 行数据分 40 批，写 40 次 Postgres 在那个量级无所谓，但如果任务本身是 4000 批呢？

我们的做法是 Redis hash 存进度，每 5% 或者每 2 秒写一次，任务 done 时再把最终值落库。查询接口优先读 Redis，miss 了再回查状态表。

这样做的代价是进度可能滞后两秒。对用户来说 63% 和 65% 没有区别，对数据库来说差别是几万次写入。

还有一处细节：进度只增不减。重试时如果进度回退，前端进度条会往回跳，用户会以为任务出错了，我们干脆在写入时抹平回退，取两边的最大值。

### 6.2 接口契约与限流

```json
{
  "job_id": "9f2c1a7d4e",
  "state": "running",
  "progress": 63,
  "stage": "aggregate",
  "elapsed_ms": 41208,
  "eta_ms": 24000,
  "poll_after_ms": 2000
}
```

关键字段是 poll_after_ms。前端不用自己拍一秒轮询，按服务端给的间隔来，任务越久间隔越长，从 1 秒涨到 5 秒，能砍掉七成无效请求。

接口本身要限流。我们给每个 user_id 每分钟 60 次，超出返回 429 并带 Retry-After。没有这一层，前端一个死循环就能把状态表扫穿。

错误语义也要分清。不是自己的任务返回 403，不存在的返回 404，混用会让前端在“权限不足”时一直重试，把一次明确的拒绝变成长期存在的无效流量。

### 6.3 长轮询与 SSE

任务普遍超过 30 秒时，短轮询体验很差。我们额外提供了一条 SSE 通道，最多挂 60 秒，有状态变化立刻推，前端进度条终于能平滑走了。

SSE 的坑在网关。Nginx 默认 buffering on 会把事件攒着不发，必须把 proxy_buffering 关掉，并且把 read timeout 调到 65 秒以上，否则每 60 秒断一次。

慢客户端也要防。连接断开后服务端未必立刻知道，我们加了一条心跳注释行，每 15 秒写一次，写失败就主动关闭，避免连接在网关后面挂了一整天没人管。

## 七、优雅停机与信号处理

### 7.1 信号到达后的三十秒

k8s 发 SIGTERM 之后默认只等 30 秒。这 30 秒要完成三件事：停止接新消息、把手上的任务跑完或还回去、最后关闭连接池。

顺序错了就会丢数据。如果先关连接池再还任务，worker 在 XACK 那一步会直接抛异常，消息留在 pending 列表里，要等别人 reclaim 才能回来。

探针必须和停机配合。readiness 在收到 SIGTERM 的瞬间就返回 503，让流量先摘出去，否则 ingress 还会继续往里送新请求，整个停机窗口里全是失败请求。

### 7.2 从队列摘除自己

```python
from contextlib import asynccontextmanager
import asyncio, signal

@asynccontextmanager
async def lifespan(app):
    stop = asyncio.Event()
    loop = asyncio.get_running_loop()
    for sig in (signal.SIGTERM, signal.SIGINT):
        loop.add_signal_handler(sig, stop.set)
    worker = asyncio.create_task(consume(stop))
    yield
    stop.set()                                   # 不再接新活
    await asyncio.wait_for(worker, timeout=25)    # 给在途任务 25 秒
```

重点是 stop.set() 之后 consumer 不再 XREADGROUP，但在途的 task 要 await 到完成。我们用 wait_for 卡一个 25 秒上限，超时就放弃。

放弃不等于丢。消息没有被 XACK，仍然在 pending 列表，45 秒后由另一台机器的 XAUTOCLAIM 接手。所以 LOCK_TTL 必须小于宽限期加故障发现时间。

顺序上还有一点：先停 XREADGROUP，再 await 在途任务，最后才关连接池。任何一步提前，都会把已经跑成功的任务变成失败，然后重试一遍，白白多跑一次。

### 7.3 未完成任务怎么办

```yaml
services:
  api:
    command: uvicorn app.main:app --workers 4
    stop_grace_period: 30s
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/healthz"]
      interval: 10s
  worker:
    command: python -m app.worker
    stop_grace_period: 30s
    environment:
      LOCK_TTL: "45"
      DLQ_STREAM: "jobs:report:dlq"
```

compose 里的 stop_grace_period 要大于应用内部等待时间，否则 docker 会先发 SIGKILL。我们内部等 25 秒，compose 给 30 秒，k8s 给 40 秒，留 10 秒余量。

LOCK_TTL 的算法是：应用内等待 25 秒，加 5 秒网络抖动，再留 15 秒给故障发现，最后取 45 秒。这个值一旦大于宽限期，任务就会永远卡在 pending 里没人管。

这个余量不是洁癖。有一次节点驱逐，30 秒刚好卡在边界，SIGKILL 打断最后一次 commit，那条任务在库里停在 running，直到有人手动捞出来。

## 八、六个坑与上线检查清单

### 8.1 六个高频坑位

| 坑位 | 现象 | 修法 |
| --- | --- | --- |
| 任务当消息用 | 重启后任务消失 | 先落库再投递 |
| 同步函数塞 async | 事件循环被阻塞，P99 飙高 | run_in_threadpool |
| 重复投递 | 同一任务跑两遍 | 幂等键 + 乐观锁 |
| 无脑重试 | 参数错误重试 5 次 | 按异常类型分流 |
| 进度频繁写库 | 状态表被打满 | 写 Redis，定稿再落库 |
| 停机不摘流量 | 报错刷屏且丢任务 | 先摘消费位再退出 |

这六条全是真实发生过的，不是推演。其中第二条最容易被忽略，因为它在测试环境完全正常，只有并发上来才暴露。

第四条也值得单独说。无脑重试是最常见的“看起来很努力”的错误，一个参数错误的请求重试五次，除了把日志撑大、把告警淹没，什么问题也没解决。

### 8.2 上线前检查清单

| 检查项 | 通过标准 | 验证方式 |
| --- | --- | --- |
| 投递顺序 | 落库成功后才 XADD | 代码 review 顺序 |
| 幂等 | idem_key 有唯一索引 | 连点三次看 job 数 |
| 重试 | 5 档退避且有抖动 | 制造下游 5xx |
| 死信 | DLQ 有巡检与告警 | 人为灌 20 条 |
| 停机 | 内部等待小于宽限期 | 手动 kill -TERM |
| 进度 | 仅 Redis 写，不写库 | 观察 DB QPS |

我建议把这张表直接贴进 MR 模板。上面每一条都能用一条命令或者一个日志字段验证，不需要靠记忆。

这套方案跑到现在八个月，报表任务的失败率从 3.1% 降到 0.2%，剩下的大多是下游对象存储真的挂了，重试一轮就能恢复。

队列不是银弹。它解决的是“任务不能丢”，代价是你多维护一张状态表、一套重试和一份巡检。这个账要提前算，而不是等丢了任务再算。

最后一句提醒：如果你现在的任务量每天不到 100 个、单次执行不超过 5 秒，BackgroundTasks 完全够用，别为了架构感上队列。它的边界很清楚，只要你清楚它在哪。
