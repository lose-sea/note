# FastAPI 高并发长轮询实战：通知推送与连接数控制

> 上线一套后台任务通知系统时，我曾因为图省事让前端每 2 秒短轮询一次，高峰期 8,000 个在线标签页直接把网关 QPS 顶到 4,000/s，数据库连接池瞬间打满。
> 切到 WebSocket 又被内网老旧代理和四层负载均衡频繁切断，重连风暴比短轮询更难收拾。
> 最终我们在 FastAPI 上落地了一套可控的长轮询链路：单机稳稳扛住 15,000 个挂起连接，平均延迟从 2 秒降到 60 毫秒，闲置流量砍掉 90% 以上。

## 一、先说长轮询的选型与压测基线

做实时通知之前，团队往往把目光直接锁死在 WebSocket 上，仿佛不用双工协议就不算现代架构。

真正放到企业后台、审核工作台、审批流提醒这类读多写极少的场景里，长轮询反而是工程成本最低、穿透代理最稳的那张牌。

### 1.1 为什么不直接上长连接

我们当时服务的是一个内部风控审核台，在线坐席大约 6,000 到 12,000 人，每人同时开 1 到 2 个标签页。

真正产生新通知的频率并不高：平均每个坐席每分钟只收 2 到 5 条工单状态变更，属于典型的“高挂起、低吞吐、弱上行”。

在老办公网环境下，HTTP 代理对 `Upgrade: websocket` 的超时策略极不统一，每隔 90 秒就会无预警断一次。

相比之下，长轮询本质就是一次普通 HTTP GET 请求，复用成熟的鉴权头、链路追踪、限流组件与 CDN 缓存排除规则，排查问题时一条 `curl` 就能复现。

### 1.2 三种推送方案硬指标对比

选型不能靠拍脑袋，我把同一批 10,000 并发连接（每分钟每连接 3 条 512 字节消息）下的三种方案做了统一评估。

| 维度 | 短轮询（2s） | 长轮询（25s） | SSE（事件流） | WebSocket |
| :--- | :--- | :--- | :--- | :--- |
| 无消息时 QPS | 5,000/s | 400/s | 接近 0/s | 接近 0/s |
| 消息平均延迟 | ~1,000 ms | ~55 ms | ~30 ms | ~20 ms |
| 反向代理兼容性 | 极好 | 极好 | 良好（需关缓冲） | 一般（易被切断） |
| 网关与鉴权改造成本 | 无 | 无 | 低 | 中高（握手与心跳） |
| 断线重连实现难度 | 极低 | 低（天然游标） | 低（原生 Last-Event-ID） | 中（需自管状态机） |
| 典型适用场景 | 极低并发后台 | 通知提醒、状态同步 | 单向流式输出 | IM 聊天、协作白板 |

看表格就非常清楚：如果你只需要“有变化时尽快叫我一声”，长轮询能用 1/12 的请求量和接近 WebSocket 的延迟解决问题，运维心智负担低了一个量级。

一旦你的业务演进到每秒多条高频下发、或者客户端需要持续上传数据，再迁往 SSE 或 WebSocket 也不迟。

## 二、长轮询核心链路与状态流转设计

长轮询最怕写成“死循环 sleep 查数据库”，那样只是把客户端的压力搬到了服务端协程里，数据库连接数照样爆炸。

正确做法是把“等待”交给事件驱动的原语，让服务端协程零 CPU 空转地挂起，有新消息时立刻唤醒，超时则体面返回空集合。

### 2.1 请求挂起与唤醒时序

客户端每次带着本地已消费的最大游标 `cursor` 发起请求，服务端先做一次快查：有新数据立即返回，没有则挂起最多 `wait_seconds` 秒。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant N as Nginx
    participant F as FastAPI
    participant R as Redis
    participant D as MySQL
    C->>N: GET /poll?cursor=1024&wait=25
    N->>F: 转发长轮询
    F->>D: 快查 id > 1024
    alt 有新消息
        D-->>F: 返回记录
        F-->>C: 200 + next_cursor=1026
    else 暂无
        F->>F: 挂起等待 Condition / 超时
        R-->>F: 发布 user:42 唤醒信号
        F->>D: 按 cursor=1024 补拉
        D-->>F: 返回增量
        F-->>C: 200 + next_cursor=1025
    end
```

这条链路的关键在于“快查先行、事件唤醒、回库保底”。Redis 只负责传一个轻量的“有新东西了”信号，真正的数据完整性靠 MySQL 自增游标兜底。

即使 Redis 短暂抖动或丢了一次 Pub/Sub 通知，最多就是等当前轮询窗口超时后，下一轮快查自动补齐，绝不会丢消息。

### 2.2 游标设计避免消息丢失

很多同学喜欢用时间戳 `since=1735000000` 做增量拉取，这在高并发下几乎必丢消息。

同一毫秒内可能同时写入 3 条通知，或者数据库事务提交顺序与时间戳生成顺序相反，下一轮带 `>` 条件查询就会把迟提交的那条永久跳过。

我推荐两类可靠游标：单用户强有序用自增 `id` 或每用户单调递增 `seq`，分布式场景用 `雪花 ID` 并在查询侧配合小窗口去重集合。

同时在响应体里由服务端明确下发 `next_cursor`，前端只负责“原样存下、原样带回”，不要自己做加一减一的计算。

### 2.3 空轮询抖动与随机退避

如果 10,000 个连接刚好在服务重启后同一秒发起长轮询，而且服务端超时时间固定写死 25 秒，那么每过 25 秒就会周期性出现一次惊群尖峰。

解决办法非常简单：服务端对每次挂起超时叠加上 `±20%` 的随机抖动（例如 `20s ~ 26s`），前端收到空响应后再加 `150ms ~ 600ms` 的随机间隔才发下一轮。

一旦收到非空消息，前端可以立刻发下一轮拉取后续数据；但遇到 `429` 或 `5xx` 时，必须走指数退避（1s → 2s → 4s → 16s 封顶），防止雪崩放大。

## 三、用内存事件总线跑通单机推拉

在接入 Redis 之前，先在单机进程内把长轮询的等待模型写扎实。模型本身有瑕疵，叠上分布式组件只会更难排查。

### 3.1 事件对象与版本锁封装

我早期踩过一个坑：直接给每个用户建一个 `asyncio.Event()`，发消息时调用 `event.set()` 然后马上 `event.clear()`。结果多标签页同时等待时，只有部分协程被唤醒，而且容易错过 `clear` 之前的信号。

后来改成“版本号 + `asyncio.Condition`”模式，每次有新事件就把版本号加一再 `notify_all()`，并用引用计数在无等待者时清理字典键，防止用户数涨到百万级时内存泄漏。

```python
class LocalNotifyHub:
    def __init__(self): self._s = {}
    async def notify(self, uid: int):
        if item := self._s.get(uid):
            c, v, n = item
            async with c:
                self._s[uid] = (c, v + 1, n); c.notify_all()
    async def wait_next(self, uid: int, ver: int, timeout: float):
        c, v, n = self._s.get(uid, (asyncio.Condition(), 0, 0))
        self._s[uid] = (c, v, n + 1)
        try:
            async with c:
                await asyncio.wait_for(c.wait_for(lambda: self._s[uid][1] != ver), timeout)
        except asyncio.TimeoutError: pass
        finally:
            c, v, n = self._s[uid]
            if n <= 1: self._s.pop(uid, None)
            else: self._s[uid] = (c, v, n - 1)
```

这段代码看着短，却同时解决了三个线上顽疾：多标签页并发唤醒不丢信号、进门先比对 `known_ver` 避免竞态死等、以及最后一位等待者退出后立刻 `pop` 回收内存。

在单进程 10,000 活跃用户的压测下，这套结构常驻额外内存不到 4 MB，几乎没有 GC 压力。

### 3.2 路由实现与断连即刻回收

长轮询路由最容易忽略的是“用户已经关掉浏览器标签页，但服务端协程还在傻等 25 秒”。

当代理层启用长连接复用或网络半开时，单纯靠 TCP RST 并不总能及时触发取消，我们必须显式结合 `request.is_disconnected()` 和 `asyncio.FIRST_COMPLETED` 做协作式退出。

```python
@router.get("/api/v1/notifications/poll")
async def poll(req: Request, cursor: int = 0, wait: int = 25):
    uid = req.state.user_id
    if rows := await fetch_since(uid, cursor, 50):
        return {"items": rows, "next_cursor": rows[-1]["id"]}
    t = min(wait, 30) * random.uniform(0.8, 1.05)
    t_w = asyncio.create_task(hub.wait_next(uid, hub.ver(uid), t))
    t_d = asyncio.create_task(_watch_disc(req))
    done, pend = await asyncio.wait({t_w, t_d}, return_when=asyncio.FIRST_COMPLETED)
    for k in pend: k.cancel()
    await asyncio.gather(*pend, return_exceptions=True)
    rows = [] if t_d in done else await fetch_since(uid, cursor, 50)
    return {"items": rows, "next_cursor": rows[-1]["id"] if rows else cursor}
```

注意 `pending` 任务一定要 `cancel()`，生产环境里我建议再加一层 `await asyncio.gather(*pending, return_exceptions=True)`，避免 Python 输出 `Task was destroyed but it is pending` 的警告日志刷屏。

响应体也应该保持稳定、小巧、语义清晰，约定好三种场景的字段，前端就能把状态机写得非常干净。

```json
{
  "code": 0,
  "items": [{"id": 1025, "type": "audit.assigned", "title": "工单 #88219 已派发"}],
  "next_cursor": 1025,
  "has_more": false,
  "retry_ms": 0
}
```

这里有两个小细节非常实用：`has_more` 告诉前端是否需要立刻再拉一页，`retry_ms` 让服务端能动态调慢刷新频率做柔性降级。

### 3.3 广播风暴下的内存开销

如果是给全站 10,000 人同时发一条“系统即将维护”的广播通知，千万不要用循环逐个调用 `hub.notify(user_id)` 再让 10,000 个协程同一毫秒涌向 MySQL。

我们当时做过一次压测，10,000 个挂起请求同时被唤醒去查 MySQL，即便单条 SQL 只需 2 毫秒，连接池（上限 50）瞬间被排队请求拖垮，P99 飙到 4.8 秒。

解决方式是：给广播消息单独设一个进程级全局版本号 + 2 秒本地 LRU 缓存，且唤醒时为广播路径加 `0 ~ 3 秒` 的随机打散延迟，把瞬间尖峰削平成平缓的斜坡。

## 四、跨实例通知同步与订阅扇出方案

单机跑稳之后，线上只要扩到 2 个以上的 FastAPI 容器，就会立刻遇到“消息写到了 A 节点，用户却挂在 B 节点上等待”的经典问题。

### 4.1 为什么单机内存会失真

假设后端部署了 4 个副本，前端的轮询请求通过轮询或一致性哈希打到了副本 3，而异步任务或业务写入接口打到了副本 1。

如果副本 1 只调用了自己进程内的 `hub.notify()`，那么挂在副本 3 上的用户必须苦等 25 秒超时才会看到这条通知，实时性彻底退化回慢轮询。

这时候不要去搞复杂的 Sticky Session（会话粘滞），它会在发版和缩容时让负载严重倾斜。正确方案是让所有 FastAPI 副本都订阅同一条轻量级广播总线，只传唤醒信号。

### 4.2 用监听通道做异步唤醒

每个 FastAPI 副本在 `lifespan` 启动时拉起一个后台订阅协程，监听 Redis 的 `notify:wakeup` 频道；业务写入方提交 MySQL 事务成功后，向该频道 `PUBLISH` 目标 `user_id`。

```python
async def run_wakeup_listener(redis, hub):
    while True:
        ps = redis.pubsub()
        try:
            await ps.subscribe("notify:wakeup")
            async for msg in ps.listen():
                if msg.get("type") != "message": continue
                uid = json.loads(msg["data"]).get("user_id")
                await (hub.notify_broadcast() if uid == 0 else hub.notify(uid))
        except asyncio.CancelledError: raise
        except Exception: await asyncio.sleep(1.0)
        finally: await ps.aclose()
```

为什么每个容器只需要 1 条订阅连接，而不是每个在线用户建 1 条 Redis 连接？

因为单频道扇出模式下，就算你有 10 万个长轮询挂起连接、横跨 10 台容器，Redis 服务端看到的 Pub/Sub 订阅者也永远只有 10 个，资源开销极小。

而且监听器外层包裹了断线自愈循环，Redis 主从切换后 1 秒内就能自动重连，不会出现“服务活着但推送悄悄哑火”的隐形故障。

### 4.3 持久化兜底与重连回放

Pub/Sub 是典型的 fire-and-forget（发完即忘），如果业务先发了信号但数据库事务还没 commit，被唤醒的节点就会查不到这条数据，白白空跑一次查询。

所以顺序必须是：**先写 MySQL 并确认 COMMIT，再发 Redis 唤醒信号**。表结构上要给 `(user_id, id)` 建好联合覆盖索引，确保高频增量拉取走纯索引范围扫描。

```sql
CREATE TABLE sys_notification (
  id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT UNSIGNED NOT NULL,
  event_type VARCHAR(48) NOT NULL,
  title VARCHAR(160) NOT NULL,
  is_read TINYINT(1) NOT NULL DEFAULT 0,
  created_at DATETIME(3) DEFAULT CURRENT_TIMESTAMP(3),
  KEY idx_user_cursor (user_id, id),
  KEY idx_created_clean (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

SELECT id, event_type, title, created_at
FROM sys_notification
WHERE user_id = 42 AND id > 1024
ORDER BY id ASC LIMIT 50;
```

`idx_created_clean` 用于夜间定时任务清理 30 天前的历史已读通知，保持热表体积可控。如果用户离线 3 天回来，直接传上次本地保留的 `cursor`（或由业务约定超过 50 条时下发 `reset_cursor=true` 并提示去消息中心看全量）。

## 五、连接数控制与背压限流实战配置

长轮询最大的运维风险不是 CPU，而是**连接槽位被长期占用**。一旦下游变慢或恶意脚本批量开连接，整个站点的普通 API 也会被一起拖死。

### 5.1 并发挂起上限与信号量

我们在应用层加了两道闸门：一道是**单进程最大挂起连接数**（避免单容器 OOM 或 FD 耗尽），另一道是**单用户最大同时挂起标签页数**（防止有人开 50 个页面或死循环脚本）。

超限后不要排队死等，立刻返回 HTTP 200 带 `retry_ms=5000` 或 HTTP `429`，让客户端平滑退避，同时保证正常的业务增删改查接口完全不受影响。

```python
class PollAdmission:
    def __init__(self, g=4000, u=5):
        self._g, self._u, self._n, self._users = g, u, 0, defaultdict(int)
    def try_enter(self, uid: int):
        if self._n >= self._g or self._users[uid] >= self._u:
            raise HTTPException(429, "poll limit")
        self._n += 1; self._users[uid] += 1
    def leave(self, uid: int):
        self._n = max(0, self._n - 1); left = self._users[uid] - 1
        self._users.pop(uid, None) if left <= 0 else self._users.__setitem__(uid, left)
```

注意在正式工程中尽量不要直接读写 `_value` 私有属性，可以用 `self._active_total` 整型计数器替代 `Semaphore` 做非阻塞准入判断，再结合 `try ... finally: admission.leave(user_id)` 确保异常路径 100% 归还计数。

另外，建议把长轮询接口单独拆到独立的 FastAPI Worker 池或独立的 Kubernetes Deployment（例如 `/api/v1/notifications/poll` 走专属路由），与核心下单/审批服务物理隔离。

### 5.2 反向代理与超时参数对齐

全链路最容易出现莫名其妙 504 的原因，是三层超时倒挂：FastAPI 挂起 25 秒，结果 Nginx `proxy_read_timeout` 或云 SLB 空闲超时只有 15 秒，代理提前把连接掐了，日志里却满是客户端异常取消。

正确顺序必须是从内到外逐层放大：`FastAPI wait ≤ 25s < Nginx proxy_read_timeout 45s < LB idle timeout 60s`。同时要关闭代理缓冲，并把后端 `keepalive` 池开够。

```nginx
upstream poll_pool {
    server 10.20.1.11:8000 max_fails=2 fail_timeout=10s;
    server 10.20.1.12:8000 max_fails=2 fail_timeout=10s;
    keepalive 512;
}
location = /api/v1/notifications/poll {
    proxy_pass http://poll_pool;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_connect_timeout 3s;
    proxy_read_timeout 45s;
    limit_conn poll_per_ip 20;
}
```

这里的 `proxy_http_version 1.1` 和 `proxy_set_header Connection ""` 缺一不可，否则 Nginx 每次转发都会向 Uvicorn 新建并关闭一条短连接，高并发下很快把本地端口（ephemeral ports）打到 `TIME_WAIT` 耗尽。

### 5.3 核心参数取舍与阈值表

结合我们多轮压测，我把最关键的一组调优参数整理成对照表，新项目可以直接按这个基线起步再做微调。

| 参数位置 | 参数名 | 推荐起步值 | 调大/调小的影响 |
| :--- | :--- | :--- | :--- |
| FastAPI 接口 | `wait` 最大挂起 | 25 秒（含 ±20% 抖动） | 过小增 QPS，过大易触代理超时 |
| Uvicorn 启动 | `--limit-concurrency` | 4,500（单 worker） | 应略高于业务准入上限留余量 |
| Uvicorn 启动 | `--timeout-keep-alive` | 30 秒 | 低于 Nginx keepalive 防竞态 502 |
| Nginx 网关 | `proxy_read_timeout` | 45 秒 | 必须大于后端最大挂起 + 10 秒 |
| OS 内核 | `ulimit -n` / `nofile` | 65,535 | 每个长轮询稳定占 1 个以上 FD |
| Redis 连接池 | `max_connections` | 50（单进程） | 长轮询挂起期间不占用 DB/Redis 连接 |

表里最后一行尤其值得强调：挂起等待期间，**绝不能持有数据库连接或事务**，快查完立刻释放连接归池，否则并发连接数上限会直接退化成数据库池大小（通常只有几十）。

## 六、优雅停机、排空与多容器部署

代码写得再漂亮，如果每次发版都粗暴 `kill -9`，10,000 个在线客户端会在 1 秒内全部涌向新 Pod，轻则触发短暂 502，重则直接把新容器刚启动的 CPU 压爆。

### 6.1 滚动发布防止全员重连

优雅停机的正确姿势是：Pod 收到 `SIGTERM` 信号后，先置一个全局 `draining = True` 标志位，立刻把所有正在 `Condition.wait()` 的挂起协程一次性唤醒，并下发带 `retry_ms = random(1500, 6000)` 的空响应。

这样客户端会在未来 1.5 到 6 秒内有序平滑地切到已经 Ready 的新 Pod 上，整个滚动发版过程用户零感知，接口错误率为 0%。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: notify-poll-svc }
spec:
  replicas: 4
  strategy: { rollingUpdate: { maxUnavailable: 0, maxSurge: 1 } }
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: api
          image: registry.local/notify-poll:v1.8.2
          args: ["app.main:app", "--workers", "1", "--limit-concurrency", "4500"]
          lifecycle:
            preStop: { exec: { command: ["sh", "-c", "sleep 5"] } }
          readinessProbe:
            httpGet: { path: /healthz/ready, port: 8000 }
```

配合 `preStop: sleep 5` 非常关键：它留出 5 秒让 kube-proxy 和 Ingress Controller 把该 Pod 从上游列表里摘除，确保旧连接安全排空期间不会再有新流量打进来。

同时用 `workers=1` 搭配多副本 Pod，比单 Pod 开 4 个多进程 worker 更容易做精确的内存监控、单实例 FD 上限控制与水平扩缩容。

### 6.2 压测指标与真实故障复盘

去年双十一大促前我们做 15,000 并发长轮询压测时，曾经在 6,200 连接左右突然出现大片 `OSError: [Errno 24] Too many open files`。

排查发现容器启动脚本里虽然写了 `ulimit -n 65535`，但宿主机 Docker Daemon 的 `default-ulimits` 仍是 1024，且 `k6` 压测机自己的端口范围也不够。

下面是我上线前固定执行的一组巡检与压测验证命令，可以一次性看清 FD、连接状态分布和服务端挂起数。

```bash
# 1. 检查真实 FD 上限与已用句柄数
PID=$(pgrep -f "uvicorn app.main:app" | head -n 1)
grep "Max open files" /proc/"$PID"/limits; ls /proc/"$PID"/fd | wc -l
# 2. 查看 TCP 状态分布
ss -ant | awk 'NR>1 {print $1}' | sort | uniq -c
# 3. 测单次超时与内存占用
time curl -sS "http://127.0.0.1:8000/api/v1/notifications/poll?cursor=100&wait=25"
ps -o pid,rss,comm -p "$PID"
```

把宿主机的 `fs.file-max`、容器的 `nofile`、`net.core.somaxconn` 和 `net.ipv4.ip_local_port_range` 一起拉齐后，单核 2 GB 内存的容器轻松扛住了 5,000 挂起连接，RSS 稳定在 210 MB 左右，CPU 占用不到 18%。

### 6.3 单节点容量与监控阈值表

在实际排期容量时，我习惯按“每 Pod 承担 3,000～4,000 挂起连接”做弹性规划，而不是把单机榨到极限，这样即使单可用区宕机也能靠剩余副本无感承接。

| 集群总挂起数 | 推荐副本数（2C4G/Pod） | 常态单 Pod CPU | 单 Pod RSS 内存 | MySQL 峰值 QPS | 告警阈值（触发扩容） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 10,000 连接 | 4 副本 | ~14% | ~190 MB | ~450/s | 活跃挂起 > 3,200/Pod |
| 20,000 连接 | 6 副本 | ~22% | ~240 MB | ~880/s | P99 响应 > 120 ms（非超时） |
| 50,000 连接 | 16 副本 | ~24% | ~260 MB | ~2,100/s | 429 比例 > 0.5% 持续 1m |

当总挂起连接突破 50,000 时，瓶颈往往先出现在前端的 MySQL 快查 QPS 上，此时只要在 Redis 里为每个 `user_id` 缓存一个 `latest_msg_id`（TTL 10 分钟），95% 的超时回查和空快查都可以直接挡在 Redis 之前，数据库压力立刻再降一个数量级。

## 七、生产踩过的六个高频坑与解法

以下六个坑全是在真实环境里流过血才总结出来的，上线前对照排查能少踩很多雷。

| 编号 | 典型现象 | 根因定位 | 推荐解法 |
| :--- | :--- | :--- | :--- |
| 1 | 偶发消息永久漏推 | 用毫秒时间戳做游标，并发事务乱序提交 | 改用严格递增 `id` 作游标，由服务端返回 `next_cursor` |
| 2 | 挂起满 15 秒就报 504 | Nginx 或云 SLB 超时小于后端 `wait` 时间 | 统一按 `后端 ≤ 25s < Nginx 45s < LB 60s` 逐层放大 |
| 3 | 数据库连接池瞬间打满 | 协程挂起期间未归还 Session，或广播同时惊群 | 快查完立即关闭 Session，广播加 0～3s 随机打散与本地缓存 |
| 4 | 服务内存随运行时间慢涨 | `dict[user_id, Slot]` 只增不删，历史用户常驻 | 维护 `waiters` 引用计数，在 `finally` 里归零即 `pop` |
| 5 | 滚动发布后 502 尖峰 | 旧 Pod 直接终止，万级客户端同秒重连新 Pod | 捕获 `SIGTERM` 置排空标志，唤醒并带随机 `retry_ms` 返回 |
| 6 | 并发 6,000 后报错中断 | 容器与宿主机 `nofile` 默认仅 1024 或 4096 | 对齐宿主机/容器/Nginx FD 上限到 `65535` 并核验 `/proc/pid/limits` |

这六条里最隐蔽的是第 3 条和第 4 条，开发环境 20 个人根本测不出来，只有把真实挂起连接数压到几千、同时持续运行数小时才能现形。

## 八、上线前检查清单与回归验证项

在把长轮询服务正式切流到生产前，我会让值班同学逐项打勾验收，确认下面 8 项全部通过再放量。

| 序号 | 检查项 | 验收动作与命令 | 合格标准 |
| :--- | :--- | :--- | :--- |
| 1 | 超时层级对齐 | 核对 FastAPI、Nginx、云 SLB 配置 | 严格满足 `25s < 45s < 60s` 且关缓冲 |
| 2 | 文件句柄上限 | 读取运行容器 `/proc/<pid>/limits` | `Max open files ≥ 65535` |
| 3 | 断连即时回收 | 用 `curl` 请求 2 秒后 `Ctrl+C`，观察活跃计数 | 1 秒内活跃挂起计数归零 |
| 4 | 多副本唤醒延迟 | 向 Pod A 写入消息，在 Pod B 挂起等待 | 端到端唤醒延迟 P95 < 150 ms |
| 5 | 数据库连接隔离 | 挂起 2,000 连接期间查 `Threads_running` | DB 活跃连接数不随挂起数增长 |
| 6 | 限流与退避降级 | 模拟单用户开 8 个并发请求或打满上限 | 精准返回 429 与 `retry_ms`，主业务无感 |
| 7 | 广播惊群防护 | 触发一次全站广播，观察 MySQL CPU 曲线 | 请求被随机打散，无尖峰毛刺 |
| 8 | 滚动发版演练 | 压测流量中执行 `kubectl rollout restart` | 错误率 = 0%，无全员同秒重连尖峰 |

如果你当前正在为后台通知、任务进度、审核提醒寻找一套既稳定又不折腾代理层的方案，不妨先照着这套 FastAPI 长轮询基线跑一轮单机压测。

控制好挂起上限、超时层级与优雅排空这三个支点，长轮询远比大多数人以为的更能扛。
