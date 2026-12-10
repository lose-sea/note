# FastAPI 后台任务实战：BackgroundTasks、队列与可靠投递

> `BackgroundTasks` 把接口从三秒压到三十毫秒，也让一批通知单悄悄消失。它优化的是响应延迟，不是投递可靠性；把这两件事分开看，后台任务才算真正做对。

## 一、响应返回之后它做了什么

### 1.1 执行时机在响应之后

`BackgroundTasks` 的本质，是挂在响应对象上的一个回调列表。

Starlette 在 `Response.__call__` 里把响应体写完、把流关掉，才回过头逐个执行这些回调。

所以顺序是固定的：路由函数返回、序列化数据、发送字节、跑后台任务。

客户端拿到 200 的那一刻，任务甚至还没开始跑。

这就决定了它的语义：它是「响应后钩子」，不是「任务投递」。

很多人把它当成轻量队列用，后面几乎所有问题都从这一步误判长出来。

### 1.2 同进程同事件循环

任务和请求共用一个事件循环，没有独立进程，也没有独立的重启策略。

服务重启、容器被 OOM 杀掉、节点被驱逐，任务全部消失，不留任何记录。

同步函数会被丢进线程池执行，受 anyio 默认线程数约束。

协程函数则直接在事件循环上跑，一旦里面有阻塞调用，整个 worker 的请求一起卡住。

这两种函数的差异在压测时几乎看不出来，在故障时才暴露。

### 1.3 没有重试也没有回执

框架不记录任务结果，失败了只在日志里留一行 traceback。

响应早已发出，调用方毫不知情，也没有任何地方可以去查这次到底成没成。

下面的最小示例就是这个行为，可以直接跑起来复现。

```python
from fastapi import BackgroundTasks, FastAPI

app = FastAPI()

def send_mail(order_id: int) -> None:
    raise RuntimeError("smtp timeout")  # 无重试、无回执、不影响响应

@app.post("/orders/{order_id}/notify")
async def notify(order_id: int, bg: BackgroundTasks) -> dict:
    bg.add_task(send_mail, order_id)   # 响应发出之后才执行
    return {"accepted": True}
```

接口会返回 200，日志里一行 `RuntimeError`，邮件永远发不出去。

线上也是这个形态，只是失败被埋在几万行日志里，没人盯着看。

### 1.4 一个被忽略的阻塞点

`add_task` 接收普通函数，也接收协程函数。

普通函数进线程池，受线程数上限约束；协程函数直接占事件循环。

所以几十秒的纯计算不该写成后台协程，它会把这个 worker 上的所有请求拖成慢查询。

判断方法很简单：函数里有没有 `await` 之外的长耗时操作，有就换线程池或换进程。

## 二、什么场景只靠它就足够

### 2.1 一条判断标准

任务丢了，会不会有人受损。

不会，就放心用进程内任务；会，就别用它。

我的实操阈值是三个条件同时成立：可重放、无外部副作用、丢了不追责。

三个条件缺一个，都该往队列那边挪一步。

### 2.2 三类可接受场景

运营通知邮件、访问日志落盘、缓存预热，都属于这一类。

它们的共同点是幂等，而且不承诺时效：晚了几分钟没人投诉，丢了一条没人对账。

这类任务用队列反而是过度设计，引入的组件比业务代码还多。

### 2.3 四个必须换队列的信号

第一，涉及钱、库存、对外承诺。

第二，单次执行超过十几秒，会拖垮优雅停机的窗口。

第三，需要失败重试和人工补偿。

第四，需要跨进程、跨服务消费同一件事。

命中任意一条，`BackgroundTasks` 就不该再出现。

| 场景 | 丢失代价 | 建议载体 |
| --- | --- | --- |
| 运营邮件、站内信推送 | 低，可人工重发 | `BackgroundTasks` |
| 访问日志、埋点上报 | 低，抽样可容忍 | 进程内任务或本地缓冲 |
| 报表导出、视频转码 | 中，用户会催 | Redis 队列 + 进度查询 |
| 支付后发货、券核销 | 高，必须对账 | 事务性发件箱 + 队列 |
| 跨系统数据同步 | 高，需要回放 | Kafka 或发件箱事件流 |

### 2.4 边界之外还有一层

即使任务本身可丢，也别把「发通知」写成「发通知并改订单状态」。

一个任务里混了可丢和不可丢的动作，整条链路就被拉成不可丢。

拆开写：状态变更走事务，通知走可丢通道，两条路各自承担自己的语义。

## 三、六种任务载体横向对比

### 3.1 四个对比维度

投递语义、运维成本、执行延迟、失败可追踪性。

只看吞吐选型，最后都会在故障复盘时补课。

前两个决定「出事时会不会丢」，后两个决定「出事时能不能查」。

### 3.2 六种载体的实际差异

| 载体 | 投递语义 | 运维成本 | 延迟 | 失败可追踪 |
| --- | --- | --- | --- | --- |
| 进程内任务 | 至多一次，重启即丢 | 零 | 毫秒级 | 仅日志 |
| 线程池自建 | 至多一次，无持久化 | 低 | 毫秒级 | 需自己埋点 |
| Celery | 至少一次，需 ack | 中高 | 十毫秒级 | 结果后端可查 |
| RQ | 至少一次，Redis 存储 | 低 | 十毫秒级 | 有 failed 队列 |
| Arq | 至少一次，asyncio 原生 | 低 | 毫秒级 | 有重试与结果记录 |
| Kafka 发件箱 | 至少一次，可回放 | 高 | 毫秒到秒级 | 位移与积压可查 |

线程池自建是最容易被低估的一档：它看起来比进程内任务稳，实际上同样不持久化。

区别只在于慢任务不会阻塞事件循环，可靠性一点没涨。

### 3.3 选型的结论与边界

单机工具脚本，进程内任务够用，别为了两个任务拉起一套 Redis。

已有 Redis、以异步 IO 为主、团队规模小，Arq 的性价比最高。

要复杂编排、定时调度、多队列优先级，Celery 的生态更成熟。

跨系统事件、需要回放和重放历史，走 Kafka 加发件箱。

多引入一个组件就多一个故障域，队列从来不是越重越好。

## 四、双写不一致的真实故障

### 4.1 事故是怎么发生的

常见写法是先提交数据库，再 `delay()` 投递任务。

两个动作之间没有原子性，中间任何一次抖动都会让二者分叉。

连接池耗尽、Redis 主从切换、网络重传，都能卡在中间那一瞬。

结果就是订单已经支付，发货任务却不存在，客服只能手动补。

### 4.2 顺序反过来更糟

先投任务再提交事务，消费者可能在提交前就拿到消息。

它去查订单，查不到，于是抛异常重试，或者在事务回滚后照常执行了一遍。

后一种叫幽灵任务：库里的记录没了，副作用却留下来了。

这种故障比丢任务更难查，因为它留下的痕迹和源数据对不上。

### 4.3 三种应对思路与边界

一是失败重投，实现最简单，但边界模糊，投几次、隔多久都靠猜。

二是改推为拉，消费方扫表或扫时间戳，天然对齐数据，但延迟和扫表压力要自己扛。

三是事务性发件箱，把任务写进业务同一个事务，提交即代表任务已登记。

前两种只能降低概率，只有第三种能给出确定性。

### 4.4 发件箱的基本形状

业务表和 outbox 表在同一个事务里写入。

提交成功等价于任务已登记，投递交给中继进程，谁写谁负责的边界就清楚了。

```sql
CREATE TABLE task_outbox (
  id           BIGSERIAL PRIMARY KEY,
  task_type    TEXT        NOT NULL,
  payload      JSONB       NOT NULL,
  idem_key     TEXT        NOT NULL UNIQUE,
  status       TEXT        NOT NULL DEFAULT 'pending',
  attempts     INT         NOT NULL DEFAULT 0,
  next_try_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_outbox_due ON task_outbox (next_try_at)
  WHERE status = 'pending';
```

`idem_key` 上的唯一索引是第一道防线，重复写入会直接冲突，而不是产生两条任务。

## 五、事务性发件箱落地实现

### 5.1 全链路长什么样

把五个角色串起来看，投递、执行、重试、回传各有一段职责。

任何一段含糊，都会在压测或发布时暴露成丢任务。

```mermaid
flowchart TD
    A["POST /orders"] --> B["开启事务"]
    B --> C["写 orders"]
    C --> D["写 task_outbox"]
    D --> E{"提交成功?"}
    E -- 否 --> F["回滚并返回 500"]
    E -- 是 --> G["返回 task_id"]
    D -.-> H["中继轮询 pending"]
    H --> I{"投递成功?"}
    I -- 否 --> J["attempts+1 退避重排"]
    J --> H
    I -- 是 --> K["标记 sent"]
    K --> L["worker 执行"]
    L --> M{"幂等键已存在?"}
    M -- 是 --> N["跳过并 ack"]
    M -- 否 --> O["执行业务动作"]
    O --> P{"执行成功?"}
    P -- 否 --> Q["重试或进死信"]
    P -- 是 --> R["写进度终态"]
```

图里有一条虚线，那是中继与请求链路唯一的耦合点：读同一张表。

### 5.2 同一事务写入

```python
async def create_order(session, order: Order, task_type: str, payload: dict):
    async with session.begin():                        # 单一事务边界
        session.add(order)
        session.add(TaskOutbox(
            task_type=task_type,
            payload=payload,
            idem_key=f"order:{order.id}:{task_type}",  # 业务唯一键
        ))
    # 提交成功即任务已登记，不依赖任何外部投递
```

这段代码没有调用 `delay()`，投递责任整体转移给中继进程。

调用路径变短，失败面也变小：要么都成，要么都不成。

### 5.3 中继进程怎么扫表

核心是 `FOR UPDATE SKIP LOCKED`，多实例并发不会抢到同一行。

扫表按 `next_try_at` 走索引，避免全表扫描和锁等待。

```python
async def relay_once(session, batch: int = 50) -> int:
    rows = (await session.execute(text("""
        SELECT id, task_type, payload FROM task_outbox
        WHERE status = 'pending' AND next_try_at <= now()
        LIMIT :n FOR UPDATE SKIP LOCKED
    """), {"n": batch})).all()
    for r in rows:
        try:
            await broker.enqueue(r.task_type, r.payload, key=r.id)
            sql = "UPDATE task_outbox SET status='sent' WHERE id=:i"
        except Exception:
            sql = """UPDATE task_outbox SET attempts = attempts + 1,
                     next_try_at = now() + interval '1 second' * 2 ^ attempts
                     WHERE id = :i"""
        await session.execute(text(sql), {"i": r.id})
    await session.commit()
    return len(rows)
```

中继无状态，所以能水平扩容，多跑几个实例只是提高了扫表频率。

真正难的是「投递成功但标记失败」那个窗口，它会制造重复，消费端幂等才是最终答案。

### 5.4 中继的两种部署

第一种是轮询中继，按固定间隔扫表，通常 200 到 500 毫秒一次。

它足够简单，延迟可控，出问题能一眼看出是扫表慢还是投递慢。

代价是空扫：没有任务时也在打数据库，表大了以后这点开销不可忽略。

第二种是 CDC，订阅数据库变更日志，提交即触发。

延迟能压到毫秒级，也不用空扫，但要引入复制槽或类似组件。

我的选择标准很直接：任务延迟容忍在一秒以上，就用轮询；不能容忍，才上 CDC。

绝大多数业务其实属于前者，只是被「实时」这个词带跑偏了。

### 5.5 归档与表膨胀

已完成的记录要定期搬走，别留在主表里。

按天删除或按月分区都行，保留七天足够排查。

否则这张表会变成库里最大的单表，扫表计划直接劣化，中继跟着变慢。

## 六、幂等键与重复投递防护

### 6.1 至少一次必然重复

任何「至少一次」的投递都会重复，这是设计前提，不是 bug。

中继重试、worker 超时、ack 丢失，都会制造第二次执行。

消费端如果只能跑一次，那它迟早会跑两次。

### 6.2 幂等键怎么选

优先用业务唯一键：订单号加动作名，例如 `order:1024:ship`。

随机 UUID 只能防住同一入口的重放，换个入口就失效。

把幂等键写进唯一索引，让数据库做最后裁决，比应用层加锁可靠得多。

分布式锁会过期，唯一索引不会。

### 6.3 幂等窗口与副作用顺序

```python
async def handle(session, idem_key: str, fn) -> str:
    try:
        await session.execute(text(
            "INSERT INTO task_idem (key, created_at) VALUES (:k, now())"), {"k": idem_key})
    except UniqueViolation:
        await session.rollback()
        return "duplicate"           # 已执行过，直接短路
    await fn()                       # 副作用必须在占位之后
    await session.commit()
    return "done"
```

幂等表要有过期清理，否则会无限增长成另一张热点表。

副作用必须放在占位之后，顺序反了等于没做。

还有一个细节：占位和副作用最好同事务，否则中途崩溃会留下「占了位但没干活」的死锁状态。

## 七、指数退避重试与死信队列

### 7.1 退避参数怎么定

从 1 秒起步，倍数 2，抖动正负 20%，上限 5 分钟。

次数按业务容忍度定，一般 5 到 8 次。

超过上限不是加次数，而是进死信，因为再试也不会好。

| 次数 | 间隔 | 累计耗时 | 典型对应故障 |
| --- | --- | --- | --- |
| 1 | 1s | 1s | 瞬时网络抖动 |
| 2 | 2s | 3s | 连接被重置 |
| 3 | 4s | 7s | 下游实例重启 |
| 5 | 16s | 31s | 主从切换 |
| 8 | 128s | 255s | 接近上限，观察后进死信 |

### 7.2 抖动为什么必须加

固定间隔会让所有失败任务在同一秒重试，形成二次雪崩。

抖动把重试摊平到时间轴上，实现成本几乎为零。

一行 `random.uniform(0.8, 1.2)` 就能避掉大部分踩踏。

更完整的做法是按任务类型分桶，让不同类型错开重试窗口。

### 7.3 死信不是垃圾桶

超过上限的任务进死信，附上最后异常和重试次数。

死信要告警、要有人看、要能一键重放。

只进死信不处理，等于把 bug 静默了，比直接报错更危险。

```python
@app.task(bind=True, max_retries=8, acks_late=True)
def ship_order(self, order_id: int):
    try:
        do_ship(order_id)
    except RetryableError as exc:
        delay = min(300, 2 ** self.request.retries + jitter())
        raise self.retry(exc=exc, countdown=delay)
    except Exception as exc:
        dead_letter.delay("ship_order", order_id, repr(exc))
        raise
```

`acks_late=True` 保证进程崩溃后任务重新入队，代价是更依赖幂等。

没有幂等就打开它，等于把重复执行的概率从偶发变成常态。

### 7.4 Arq 的等价写法

Arq 把重试放在异常里：任务内抛 `Retry(defer=...)`，worker 会自动重新入队。

在纯 asyncio 的栈里它比 Celery 顺手，少一层结果后端，也少一层序列化。

代价是缺少复杂编排能力，扇出、链式回调、定时日历都要自己搭。

## 八、工作进程部署与优雅退出

### 8.1 进程模型要分开

API 进程只负责写库和投递，工作进程只负责执行。

两者独立扩缩容，互不抢 CPU 和连接数。

让 API 顺手跑任务，一次流量高峰就会把所有 worker 挤死，接口和任务一起挂。

### 8.2 优雅退出的四个动作

停止领取新任务、等待在途任务完成、关闭连接池、上报退出状态。

少做任何一步，发布时都会留下尾巴。

Uvicorn 的 `--timeout-graceful-shutdown` 只管 HTTP 请求，不管队列任务。

队列侧的 drain 必须自己实现，它是两套生命周期，不能混着算。

### 8.3 drain 与超时兜底

```bash
kubectl rollout status deploy/worker --timeout=150s   # 1) 先摘流量
kill -TERM "$WORKER_PID"                              # 2) 置 draining 标志
uvicorn app:app --timeout-graceful-shutdown 25        # 3) 小于宽限期
sleep 5 && kill -KILL "$WORKER_PID"                   # 4) 超时兜底
```

超时兜底不能省：卡住的 worker 会拖死整条发布流水线。

兜底触发时应该记一条 error 日志，它代表有一次 drain 没走完。

### 8.4 编排参数怎么配合

`terminationGracePeriodSeconds` 要大于 drain 超时。

两者相等时，最后几秒会被 SIGKILL 截断，前面所有等待都白做。

```yaml
services:
  api:
    build: .
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000
    stop_grace_period: 30s
  worker:
    build: .
    command: celery -A app.tasks worker -Q default -c 4 --max-tasks-per-child 200
    stop_grace_period: 45s        # 大于任务最长执行时间
    environment:
      WORKER_DRAIN_TIMEOUT: "30"
  redis:
    image: redis:7-alpine
  db:
    image: postgres:16-alpine     # 发件箱依赖 SKIP LOCKED 与 JSONB
    environment:
      POSTGRES_PASSWORD: dev
```

`--max-tasks-per-child` 让 worker 定期重启，能把内存泄漏压在一个子进程里。

它同时也是最便宜的「定期自愈」手段，比任何监控都直接。

## 九、任务进度如何回传前端

### 9.1 先返回任务号

长任务不要 hold 住连接等结果。

落一条任务记录，立刻返回 `task_id`，前端拿号去查。

这个约定让超时、重试、页面刷新都变得无害，客户端不需要维持状态。

### 9.2 轮询与 SSE 的取舍

短任务轮询足够，实现成本最低，也不用改网关配置。

状态变化频繁、需要实时进度条，用 SSE 单向推送更顺。

两者都只读同一份进度数据，换协议不影响后端结构。

如果进度来自多个 worker，把状态写进 Redis 哈希，读写双方都无状态。

### 9.3 状态机要闭合

pending、running、succeeded、failed，终态不可回退。

进度百分比只是展示，状态机才是对外契约。

```python
@app.get("/tasks/{task_id}")
async def task_status(task_id: str):
    raw = await redis.hgetall(f"task:{task_id}")
    if not raw:
        raise HTTPException(404, "task not found")
    return {"id": task_id, "state": raw["state"],
            "progress": int(raw.get("progress", 0)),
            "error": raw.get("error")}
```

写入方只更新一个哈希，读取方无状态，前端随便轮询。

越简单越不容易在任务重试时写出矛盾的进度。

## 十、可观测性指标与告警线

### 10.1 三类核心指标

任务时长、失败率、队列深度，缺一个都会瞎。

只盯失败率，会在队列堆积时毫无感知；只盯深度，会在单任务变慢时误判。

| 指标 | 采集位置 | 参考阈值 | 说明 |
| --- | --- | --- | --- |
| 排队时长 | 投递到开始执行 | p95 < 5s | 涨说明 worker 不够 |
| 执行时长 | 开始到结束 | p95 < 30s | 涨说明任务变重 |
| 失败率 | 结束状态统计 | 5 分钟 < 5% | 突涨先查下游 |
| 队列深度 | 队列长度 | 持续 5 分钟 > 1000 | 扩容或降级 |
| 死信数量 | 死信队列 | 大于 0 即告警 | 必须人工介入 |

### 10.2 埋点位置决定解释力

投递时打点、开始执行打点、结束时打点，三个时间戳能拆出排队和执行两段。

只看总耗时，永远分不清该扩 worker 还是该优化任务本身。

埋点还要带上任务类型，否则平均值的抖动会掩盖单类任务的劣化。

### 10.3 告警阈值怎么定

阈值要挂在业务后果上，不挂在数字好看上。

队列深度连续五分钟超线才报，避免瞬时高峰刷屏。

失败率和死信相反，宁可早报：晚一小时，可能就是一批订单要人工补。

### 10.4 扩容还是优化

排队时长涨、执行时长稳，说明 worker 不够，直接扩容。

排队稳、执行时长涨，说明任务本身变重了，扩 worker 只是把钱烧得更快。

两者同时涨，先看是不是下游变慢，盲目扩容会把压力全推给下游。

我见过一次典型案例：报表任务从 8 秒涨到 90 秒，团队连加两倍 worker，队列反而更长。

最后定位到一条新加的 SQL 缺索引，加完索引后 worker 数退回原点还更闲。

指标拆开看，这类判断五分钟就能做完；只看总耗时，可能查三天。

## 十一、六个高频坑与上线清单

### 11.1 六个高频坑的成因

| 坑 | 表现 | 修法 |
| --- | --- | --- |
| 把请求对象塞进任务 | 任务里 session 已关闭，报 DetachedInstance | 只传 ID 和纯数据 |
| 任务里复用全局连接池 | 退出时连接泄漏，池被占满 | 任务内自建短生命周期会话 |
| 任务里再投任务 | 链路隐式变长，失败无法定位 | 显式声明依赖或抽成编排 |
| 队列与库不同事务 | 提交成功但任务丢失 | 发件箱加中继 |
| 用随机 UUID 当幂等键 | 重试仍然重复执行 | 业务唯一键加唯一索引 |
| 忽略 drain | 每次发布丢几百个在途任务 | 监听 SIGTERM 加宽限期兜底 |

前两个坑最常见，因为本地单请求测试永远发现不了。

后四个属于设计层，等到出故障时才发现，改动成本已经是上线时的十倍。

### 11.2 上线前逐项打勾

- 任务是否可重放，重放会不会双写
- 幂等键是否是业务唯一键，唯一索引是否已建
- 投递是否在业务事务内完成
- 重试次数、退避上限、死信出口是否已确定
- drain 超时是否小于编排层宽限期
- 队列深度、失败率、死信是否都有告警
- 进度接口是否只读、是否无状态
- 是否压测过 worker 崩溃时的补偿路径

清单里任何一项答不上来，先别上线。

### 11.3 一个反直觉的经验

最稳的系统往往不是队列最重的，而是边界划得最清的。

把「必须成功」和「尽力而为」分成两条通道，故障范围就小了一半。

反过来，把所有事都塞进一个「至少一次」的大队列，谁也不敢动。

## 十二、先把边界划清楚再选工具

`BackgroundTasks` 是个好工具，前提是别让它承担它做不到的事。

它解决的是「响应之后顺手做点小事」，不是「保证某件事一定发生」。

一旦任务涉及钱、涉及对外承诺、涉及跨系统，就该换载体。

换载体的成本，远低于事后对账和补数据的成本，这一点在每次复盘里都成立。

真正决定可靠性的，不是选了哪个队列，而是双写边界、幂等键、drain 顺序这三件事有没有想清楚。

工具会换，这三件事不会。
