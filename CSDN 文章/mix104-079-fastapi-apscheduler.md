# FastAPI 定时任务调度实战：APScheduler 多进程防重复执行

> 凌晨两点零五分，告警群突然炸出几十条重复扣款工单。翻开订单流水我整个人清醒了：同一个账单周期，扣款接口不多不少被触发了四次。
> 排查一圈才发现，白天把 Uvicorn 从单进程切成了 `--workers 4`，随 FastAPI 启动的 APScheduler 也悄悄克隆了四份。
> 本文带你从根因拆解到分布式锁、幂等表与独立 Worker，彻底堵死多进程重复执行。

## 一、事故复盘：凌晨对账被重复执行四次

### 1.1 扩容后出现的诡异账单

那次发版原本只是常规扩容。支付网关日间峰值涨到 1,800 QPS，单进程响应抖动明显，TP99 从 65ms 飙到 420ms。

运维把 `workers` 从 1 改成 4 后，CPU 降回 34%，白天风平浪静。真正的雷却在凌晨两点引爆：批处理跑完 12 分钟后，告警群连续弹出 37 条重复冲正通知。

### 1.2 定位四份重复进程日志

按任务 ID 过滤日志，同一任务在 `02:00:00.014` 到 `02:00:00.029` 打印了四条开始记录，只有 `pid` 不同（`1021`～`1024`）。

四个 Worker 各自持有独立调度器，默认 `max_instances=1` 只防进程内重入，跨进程形同虚设。人工冲正追回了 42 笔异常流水，但也敲响了警钟：**多进程环境下必须默认任务会被同时触发 N 次**。

```text
02:00:00 触发 daily_settlement (workers=4)
PID 1021 | 02:00:00.014 | START (内存锁 PASS)
PID 1022 | 02:00:00.019 | START (内存锁 PASS)
PID 1023 | 02:00:00.023 | START (内存锁 PASS)
PID 1024 | 02:00:00.029 | START (内存锁 PASS)
结果：上游收到 4 笔同批次请求，触发 37 条重复冲正告警。
```

## 二、调度器核心架构与多进程重复根因

### 2.1 四大组件职责与协作链路

APScheduler 的设计其实很克制，它由四个正交组件拼成：调度器（Scheduler）、触发器（Trigger）、任务存储（JobStore）和执行器（Executor）。

Trigger 只负责算“下一次什么时候跑”，例如 `CronTrigger`、`IntervalTrigger` 和 `DateTrigger`。它本身无状态，不关心谁去执行。

JobStore 负责把任务定义持久化，默认是 `MemoryJobStore`。很多团队踩坑的第一步，就是以为换成了 `SQLAlchemyJobStore` 或 `RedisJobStore` 就能自动实现分布式防重。

**这是最危险的误解。** JobStore 解决的是“重启后任务还在不在”，而不是“多个进程同时轮询时谁有资格拿走任务”。APScheduler 官方文档明确指出，它本身不是为多节点集群竞态协调设计的调度引擎。

下面这张表整理了四个组件在多进程环境下的真实表现与常见误区，方便团队对齐认知。

| 核心组件 | 职责 | 默认实现 | 跨进程互斥 | 常见误区 |
| :--- | :--- | :--- | :--- | :--- |
| Scheduler | 驱动主循环 | AsyncIOScheduler | 否 | 误把容器单例当全局单例 |
| Trigger | 计算触发时间 | Cron / Interval | 否 | 时区未统一导致偏移 8 小时 |
| JobStore | 持久化元数据 | MemoryJobStore | 否 | 误以为接 Redis 就不会重跑 |
| Executor | 承载任务执行 | AsyncIO / 线程池 | 否 | 误把 max_instances 当分布锁 |

### 2.2 分叉进程导致的复制

在 FastAPI 的生产部署里，最常见的是 `gunicorn -k uvicorn.workers.UvicornWorker -w 4`。如果你在模块顶层导入时就调用 `scheduler.start()`，或者在每个 Worker 的 `lifespan` 启动回调里启动调度器，结果必然是复制四份。

模块顶层启动更危险：主进程先 `fork` 出四个子进程，子进程会继承父进程的线程锁或已打开的 Socket 句柄，轻则调度线程假死，重则 Redis/数据库连接串流报 `BrokenPipeError`。

哪怕改用 `--preload` 也无济于事。`fork` 之后子进程内存写时复制，但后台定时器线程并不会被完整复制到子进程里，常导致主进程在空转、子进程根本没触发。

### 2.3 错失触发与合并策略解析

除了重复执行，另一个极易被忽视的线上现象是“积压风暴”。当某个任务因为下游慢查询或 GC 卡顿，错过了原本的触发窗口，APScheduler 会按两个参数决定补跑行为。

第一个是 `misfire_grace_time`（默认 1 秒）。如果当前时间比计划执行时间晚了超过这个阈值，这次触发会被直接丢弃并打印 `Run time of job was missed` 日志。

第二个是 `coalesce`（合并策略，默认 `True`）。假设你有个每 10 秒跑一次的任务，因为机器暂停卡了 1 分钟，累积了 6 次触发。开启 `coalesce=True` 时，恢复后只会补跑 1 次；如果误设为 `False`，6 次补跑会瞬间砸向下游。

在生产实践里，我的经验值是：账单/报表类任务设 `misfire_grace_time=300` 且 `coalesce=True`；高频心跳/缓存刷新类任务设 `misfire_grace_time=15` 且 `coalesce=True`，宁可跳过一轮，也不要积压雪崩。

## 三、防重复方案横评：从单机锁到独立节点

### 3.1 四类防重架构横向对比

线上防重复执行没有银弹，核心看你的部署规模、任务容错等级以及愿意承担多少运维成本。我过去三年在四个不同体量的 FastAPI 项目里分别落地过四种方案，下表是真实踩坑后的横向对比。

| 防重方案 | 适用规模 | 可靠度 | 额外成本 | 核心局限 |
| :--- | :--- | :--- | :--- | :--- |
| fcntl 文件锁 | 单机多 Worker | 中 | 无 | K8s 多 Pod 彻底失效 |
| Redis 租约锁 | 多 Pod 中小集群 | 较高 | 复用 Redis | 超时易引发脑裂重叠 |
| 数据库唯一键 | 强一致账务批处理 | 高 | 复用业务库 | 需定期清理过期记录 |
| 独立 Worker | 中大型微服务 | 极高 | 1 个部署单元 | 编排发布略复杂 |

仔细看第二行和第三行，很多工程团队容易陷入“非此即彼”的争论。实际上，最稳妥的生产组合拳是“架构隔离 + 抢占锁 + 业务幂等”三层防线。

```mermaid
flowchart TD
    A["触发点到来 (Cron / Interval)"] --> B["独立调度节点 / API 多副本"]
    B --> C{"Redis 租约锁 SET NX EX"}
    C -- "抢锁失败" --> D["记录 skip 日志并直接返回"]
    C -- "抢锁成功" --> E{"DB 任务表唯一键 INSERT"}
    E -- "Duplicate Key" --> F["说明本周期已被执行, 释放锁"]
    E -- "插入成功" --> G["执行业务逻辑 + 看门狗续期"]
    G --> H{"执行结果"}
    H -- "成功" --> I["更新状态为 SUCCESS"]
    H -- "异常" --> J["更新 FAILED 并触发重试/告警"]
    I --> K["Lua 脚本原子校验 token 后解锁"]
    J --> K
```

这条链路里，Redis 租约锁挡掉了 99% 的无意义并发流量，避免把数据库打满；DB 唯一键兜住极端情况（例如 Redis 主从切换丢锁或任务超时锁提前过期）时的最后一道底线；而独立调度节点则让 CPU 密集或长耗时的定时任务彻底远离在线 API 请求链路。

### 3.2 什么时候拆分独立调度进程

如果你现在的服务还是 2 台机器、只有 3 个轻量级缓存预热任务，直接上 Celery Beat + RabbitMQ 往往过度设计。APScheduler 配合 Redis 租约锁，半天就能改造完上线。

但只要出现以下任意一个信号，就不要犹豫，立刻把定时任务从 FastAPI API 服务里拆出去：

- 在线接口副本数经常随 HPA 自动扩缩容（例如 2～20 个 Pod 波动）。
- 存在单次耗时超过 30 秒的批处理、报表导出或大批量文件解析任务。
- 任务涉及资金结算、积分发放、短信/邮件群发等不可逆外部副作用。
- 调度任务超过 20 个，需要独立查看执行历史、手动重跑与动态开关。

拆分后的好处立竿见影：API 副本可以毫无顾忌地随时滚动发布和弹性扩缩，而调度 Worker 只需要跑 `replicas: 1`（或双副本靠选主/分布式锁热备），内存与连接池也完全解耦。

## 四、FastAPI生命周期与优雅启停实战

### 4.1 在lifespan中安全挂接

早期 FastAPI 教程常用 `@app.on_event("startup")` 注册调度器，但从 FastAPI 0.95 起官方已推荐使用 `lifespan` 上下文管理器。它最大的好处是把启动、依赖注入和关闭回收收拢在同一个作用域里，避免全局状态散落。

同时一定要记住一个铁律：绝对不要在模块导入阶段执行 `scheduler.start()`。下面这段代码展示了一个可直接落地的 `lifespan` 写法，包含时区显式声明、默认合并策略以及 `AsyncIOScheduler` 的生命周期管理。

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from apscheduler.triggers.cron import CronTrigger

scheduler = AsyncIOScheduler(
    timezone="Asia/Shanghai",
    job_defaults={"coalesce": True, "max_instances": 1, "misfire_grace_time": 60},
)

@asynccontextmanager
async def lifespan(app: FastAPI):
    scheduler.add_job(sync_billing, CronTrigger(hour=2, minute=0),
                      id="daily_settlement", replace_existing=True)
    scheduler.start()
    yield
    scheduler.shutdown(wait=True)

app = FastAPI(lifespan=lifespan)
```

有三个细节特别关键。第一，`timezone` 必须显式写 `"Asia/Shanghai"`，很多 Docker 基础镜像默认是 `UTC`，不显式指定会导致凌晨 2 点的任务跑到上午 10 点。

第二，`replace_existing=True` 必须带上，否则接入持久化 JobStore 后，第二次重启会直接抛 `ConflictingIdError` 导致进程启动失败。

第三，在 `lifespan` 里如果还需通过开关控制“只让某个角色启调度器”，可以加环境变量判断，例如 `if settings.ENABLE_SCHEDULER:`。这样同一份代码镜像既能跑 API Pod，也能跑独立的 Scheduler Worker Pod。

### 4.2 捕获信号实现优雅排空

发版滚动更新时，Kubernetes 会先向旧 Pod 发送 `SIGTERM`，默认等待 `terminationGracePeriodSeconds`（通常是 30 秒），超时后直接 `SIGKILL` 强杀。

上面代码里的 `scheduler.shutdown(wait=True)` 会停止派发新任务，并等待正在执行中的任务结束。如果你的批处理任务平均耗时 45 秒，记得把 K8s 的 `terminationGracePeriodSeconds` 调大到 90 秒或 120 秒，给任务留足收尾时间。

另外，当 `shutdown(wait=True)` 配合多进程阻塞任务时，若正在跑的协程卡在无超时的外部 HTTP 调用上，容器就会一直吊死直到被强杀。因此每个定时任务入口都应该套上 `asyncio.wait_for(..., timeout=...)`，把单次执行上限锁死在优雅退出窗口之内。

## 五、Redis租约锁与Lua原子释放实现

### 5.1 锁键设计与租约时长估算

用 Redis 做分布式锁时，老手和新手的差距往往体现在三个细节：唯一随机 token、合理的租约 TTL，以及防止“误删别人的锁”。

绝对不要直接写 `SET lock:daily_settlement 1 EX 60 NX`。如果任务 A 某天因为网络抖动跑了 75 秒，第 60 秒锁自动过期，任务 B 抢到了锁；第 75 秒任务 A 结束执行 `DEL`，就把任务 B 刚持有的锁给误删了，接下来任务 C 又能冲进来，引发连锁雪崩。

正确的键名设计应该带上“业务周期维度”，例如 `sched:lock:{job_id}:{slot}`。这里的 `slot` 可以是 `202612250200` 这样的触发时间片，这样不仅锁粒度清晰，还能避免任务刚结束就被延迟了 200ms 的另一个节点立刻再抢一次。

租约 TTL 怎么估？我的经验公式是：先统计近 30 天该任务的 P99 耗时 `T_p99`，然后取 `max(30s, T_p99 * 3)` 作为初始租约；对于波动较大的长任务，则设置基础 TTL 为 30 秒，并启动后台异步看门狗每 10 秒续期一次。

### 5.2 Lua脚本原子续期与解锁

判断 `GET` 值是否等于自己再 `DEL`，如果用两次 Redis 命令拆开执行，中间仍存在竞态窗口。必须把“校验 token + 删除/续期”塞进同一段 Lua 脚本里，利用 Redis 单线程执行脚本的原子性来收口。

```lua
-- KEYS[1]: 锁键, ARGV[1]: 当前实例唯一 token, ARGV[2]: action(del|renew), ARGV[3]: ttl_ms
if redis.call("GET", KEYS[1]) ~= ARGV[1] then
    return 0
end
if ARGV[2] == "renew" then
    return redis.call("PEXPIRE", KEYS[1], tonumber(ARGV[3]))
elseif ARGV[2] == "del" then
    return redis.call("DEL", KEYS[1])
end
return -1
```

这段脚本同时支持了安全续期和安全释放。只要锁的持有者 token 不匹配，立刻返回 `0`，绝不会误伤新接手的节点。

接下来我们用 Python 封装一个异步看门狗上下文管理器，让每个定时任务只需加一行装饰器就能同时获得“抢锁防重 + 自动续期 + 原子释放”三种能力。

```python
import asyncio, uuid
from contextlib import asynccontextmanager, suppress

@asynccontextmanager
async def lease_lock(cli, key: str, ttl_ms: int = 30000):
    tok = uuid.uuid4().hex
    if not await cli.set(key, tok, px=ttl_ms, nx=True):
        yield False; return
    stop = asyncio.Event()
    async def keep():
        while not stop.is_set():
            await asyncio.sleep(ttl_ms / 3000)
            if await cli.eval(LOCK_LUA, 1, key, tok, "renew", str(ttl_ms)) != 1:
                break
    t = asyncio.create_task(keep())
    try: yield True
    finally:
        stop.set(); t.cancel()
        with suppress(asyncio.CancelledError): await t
        await cli.eval(LOCK_LUA, 1, key, tok, "del", "0")
```

这里有两个值得注意的细节。第一，看门狗续期间隔取 `ttl_ms / 3000`（也就是 TTL 的三分之一），这样即便偶发一次 Redis 网络抖动超时，还有两次机会把租约续上，不至于突然失锁。

第二，在 `finally` 分支里先 `stop.set()` 再 `task.cancel()`，并在外部调用时做好异常吞吐或打日志，防止解锁失败本身掩盖真正的业务异常。注意生产环境里最好在 `task.cancel()` 后用 `contextlib.suppress(asyncio.CancelledError)` `await task`，避免控制台出现未检索的任务异常警告。

### 5.3 任务执行器与异步阻塞隔离

用 `AsyncIOScheduler` 时还有一个极隐蔽的雷：在 `async def` 定时任务里不小心写了同步阻塞操作，比如 `requests.get()`、`pandas.read_excel()` 或者大型 JSON 的 CPU 密集运算。

一旦主事件循环被卡住超过 5 秒，两件事会同时发生：第一，同一个进程里所有 FastAPI 接口的响应延迟集体飙升；第二，刚才写的异步看门狗协程也抢不到事件循环 CPU 时间片，没法按时续期，锁就会在任务还没跑完时提前过期！

排查和规避思路很简单：纯 IO 操作全部换用 `httpx.AsyncClient`、`asyncpg`、`redis.asyncio` 等真异步驱动；无法异步化的重库调用，一律丢进 `await asyncio.to_thread(fn, ...)` 或独立线程池执行器中运行，确保事件循环始终畅通。

## 六、数据库唯一键与业务幂等双保险

### 6.1 任务执行流水表结构设计

很多团队上了 Redis 锁就以为万事大吉，直到某次 Redis 主从发生异步复制故障切换，锁状态瞬间丢失，凌晨任务还是双跑了一遍。

对于涉及账务、权益、外部通知的任务，我的原则从来都是：**Redis 锁只负责降冲突，数据库唯一索引才负责守底线。**

设计一张轻量级的 `job_execution_log` 流水表，核心字段就包含任务名、时间片 `biz_slot`、抢占节点 `owner_id`、状态机 `status` 以及心跳时间 `heartbeat_at`。

```sql
CREATE TABLE job_execution_log (
    id         BIGINT PRIMARY KEY AUTO_INCREMENT,
    job_id     VARCHAR(64)  NOT NULL,
    biz_slot   VARCHAR(32)  NOT NULL,
    owner_id   VARCHAR(64)  NOT NULL,
    status     TINYINT      NOT NULL DEFAULT 1 COMMENT '1运行 2成功 3失败',
    cost_ms    INT          NOT NULL DEFAULT 0,
    error_msg  VARCHAR(255) NOT NULL DEFAULT '',
    created_at DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
    UNIQUE KEY uk_job_slot (job_id, biz_slot),
    KEY idx_status_updated (status, updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 6.2 唯一索引实现抢占式领取

这张表的灵魂在于 `UNIQUE KEY uk_job_slot (job_id, biz_slot)`。任务真正动手干活之前，先执行一条原子 `INSERT`（在 MySQL 中也可以配合捕获 `IntegrityError` / 错误码 `1062`）。

如果插入成功，说明你是全球唯一合法认领了这个时间片的执行者，放心往下走业务；如果触发唯一键冲突，说明要么别的节点正在跑，要么本周期已经跑完，直接打印一条 `INFO` 日志优雅跳过即可。

千万注意 `biz_slot` 怎么算。绝对不要用 `datetime.now().strftime("%Y%m%d%H%M%S")` 这种带秒级精度的实时时间，因为四个 Pod 的时钟哪怕只漂移 1 秒，算出来的 `biz_slot` 就不同，唯一索引立刻失效。

正确做法是用“对齐后的计划触发时间”计算时间片。例如每小时第 5 分钟跑的任务，统一对齐到整点 `YYYYMMDDHH05`；每日对账任务统一取 `YYYYMMDD`；甚至直接用 APScheduler 回调上下文里的 `scheduled_run_time` 截断到分钟级或天级。

### 6.3 异常补偿与死信回收机制

光靠唯一键防止了重复，那如果某个 Pod 在执行到一半时被 OOMKilled 了，记录永远停在 `status = 1`（运行中）怎么办？

答案是靠 `idx_status_updated` 索引加一条巡检 SQL。每隔 5 分钟扫描一次 `status = 1 AND updated_at < NOW() - INTERVAL 15 MINUTE` 的“僵尸任务”：如果是可安全重试的幂等任务，将其状态置为 `3`（失败）并推送告警或投递至死信补偿队列；如果涉及外部扣款，则立刻转人工核查单，绝不盲目自动重跑。

## 七、超时抖动与集群扩容的参数调优

### 7.1 调度参数与线程池阈值设定

参数调优不是玄学，关键是把“运行期耗时分布”和“故障容错上限”对齐。下表总结了我们在日均调度 12 万次任务的企业后台里沉淀下来的推荐配置区间。

| 配置项 | 轻任务（心跳/清缓存） | 中任务（推送/同步） | 重任务（对账/报表） | 调优核心依据 |
| :--- | :--- | :--- | :--- | :--- |
| `misfire_grace_time` | 10～15s | 60～120s | 300～600s | 超过时效窗口直接跳过 |
| `coalesce` | `True` | `True` | `True` | 防止抖动恢复后并发雪崩 |
| `max_instances` | 1 | 1 | 1 | 禁止单机内自身重叠 |
| Redis 租约 TTL | 30s | 60s | 60s（含看门狗） | 至少覆盖 P99 耗时 3 倍 |
| 执行硬超时 `timeout` | 10s | 45s | 600s | 小于 K8s 优雅退出窗口 |
| 重试退避策略 | 不重试（等下轮） | 2 次（5s / 15s） | 3 次（指数退避 + 告警） | 避免瞬时抖动放大故障 |

看最后一列能省下很多无谓争论。比如心跳类任务本来每 30 秒就跑一次，偶发失败完全没必要原地重试，直接等下一轮触发更干净；而每日凌晨跑一次的对账任务，就必须配齐指数退避重试和企业微信/飞书告警。

### 7.2 拆分API与Worker角色

在实际容器编排里，我不建议为调度器单独建一个 Git 仓库，那样模型定义、ORM 与配置代码要维护两份，改个表字段容易漏一边。

更轻量的做法是“同仓库、同镜像、双启动参数”。用环境变量 `RUN_MODE=api` 或 `RUN_MODE=scheduler` 决定启动 FastAPI 接口还是纯调度进程，然后在 Kubernetes 里拆成两个 Deployment。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: billing-scheduler
spec:
  replicas: 2
  strategy: { type: Recreate }
  template:
    spec:
      terminationGracePeriodSeconds: 120
      containers:
        - name: scheduler
          image: registry.example.com/billing:2.4.1
          env:
            - { name: RUN_MODE, value: "scheduler" }
            - { name: ENABLE_SCHEDULER, value: "true" }
          command: ["python", "-m", "app.worker_main"]
          resources:
            requests: { cpu: "250m", memory: "512Mi" }
            limits:   { cpu: "1",    memory: "1Gi" }
```

留意这里的 `replicas: 2` 和分布式锁配合：两个副本同时存活提供高可用，就算某个宿主机宕机，另一个副本也会在下一秒无缝接管调度。同时 `API Deployment` 里把 `ENABLE_SCHEDULER` 设为 `false`，即便大促期间 HPA 把 API 扩容到 30 个副本，也不会多出一个调度线程。

本地和灰度验收时，我们可以用一条简洁的命令同时起多份进程，专门观察 `lock acquired` 与 `lock skipped` 日志比例，确认防重逻辑真正生效。

```bash
# 模拟 4 个 Worker 并发拉起，并验证同一时间片仅 1 个进程拿到执行权
gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w 4 -b 0.0.0.0:8000 \
  --access-logfile - --error-logfile - 2>&1 \
  | grep -E "daily_settlement|lock_acquired|lock_skipped|uk_job_slot"
```

### 7.3 监控指标与告警阈值配置

定时任务最怕的不是“报错”，而是“静默不跑了”或者“悄悄多跑了一遍”。我们给每个调度任务都埋了统一的结构化审计日志和 Prometheus 指标，把异常在 5 分钟内暴露出来。

```json
{
  "event": "job_finished",
  "job_id": "daily_settlement",
  "biz_slot": "20261225",
  "owner_id": "billing-scheduler-6d8f9c-k2x9p",
  "status": "success",
  "lock_wait_ms": 4,
  "cost_ms": 18420,
  "retry_count": 0,
  "duplicate_blocked": 1
}
```

把上面这些字段吐到日志采集平台后，配置四条硬告警规则就足够保平安：

- **重复拦截异常**：同一 `biz_slot` 的 `duplicate_blocked` 在双副本之外突然飙升（例如 ≥5），说明有人误改配置在 API 副本里开了调度器。
- **漏跑告警（死寂检测）**：用 `time() - job_last_success_timestamp > expected_interval * 2.5`，哪怕进程假死或 cron 写错都能抓到。
- **耗时漂移告警**：`cost_ms` 连续 3 次超过基线 P95 的 2 倍，提前发现下游慢 SQL，不等它撞爆超时窗口。
- **僵尸任务告警**：`job_execution_log` 中停留在 `status=1` 超过 15 分钟的记录数 > 0，立刻推送给值班人介入。

## 八、六个高频坑与上线前检查清单

### 8.1 生产环境六个高频踩坑点

这六个坑是团队交过最多学费的地方，发版前对照看一眼，能省下不少深夜救火。

| 序号 | 高频踩坑点 | 线上后果 | 根治手段 |
| :--- | :--- | :--- | :--- |
| 1 | 误以为 RedisJobStore 能防重 | 多副本同时触发重复执行 | 叠加租约锁与唯一索引 |
| 2 | 镜像默认 UTC 未设时区 | 凌晨任务跑成白天高峰 | 强制指定东八区时区 |
| 3 | 解锁直接 `DEL` 不验 token | 超时误删他人锁连环重跑 | 用 Lua 原子校验后解锁 |
| 4 | 协程内调同步阻塞 SDK | 卡死事件循环与看门狗 | 换异步驱动或丢进线程池 |
| 5 | 时间片用实时秒级时间 | 时钟漂移绕过唯一索引 | 按对齐后的计划时间生成 |
| 6 | 忘配覆盖更新与硬超时 | 重启冲突或被发版强杀 | 开启覆盖并设合理超时 |

### 8.2 灰度与上线前检查清单

把下面这份检查清单放进你的 PR 模板或发布验收单里，每上线一个新定时任务逐项打勾，基本可以告别重复调度事故。

- [ ] **角色隔离**：API 服务关闭 `ENABLE_SCHEDULER`，调度器仅在独立 Worker 运行。
- [ ] **时区周期**：显式指定 `Asia/Shanghai`，测试环境核对未来 5 次触发时间。
- [ ] **防重双保险**：核心任务叠加 Redis 租约锁 + DB `(job_id, biz_slot)` 唯一索引。
- [ ] **幂等验证**：并发 4 进程压测同一时间片，验证业务结果仅生效 1 次。
- [ ] **超时排空**：显式设置任务 `timeout`，且小于 K8s 优雅退出期（留 20s 缓冲）。
- [ ] **参数合理**：`coalesce=True`、`max_instances=1`、`misfire_grace_time` 匹配周期。
- [ ] **无阻塞调用**：`async def` 内部无同步 HTTP/DB/文件阻塞调用。
- [ ] **告警闭环**：接入漏跑、失败与 `status=1` 僵尸任务告警并验证可达。

把多进程隔离和双层防重搭起来，再把监控闭环补齐，你就能安心睡个没有凌晨告警的整觉了。
