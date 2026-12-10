# FastAPI WebSocket 双向通信实战：连接治理、心跳与断线重连

> WebSocket 不难写，难的是让它在线上活下来。
> 客户端切后台、代理空闲超时、某个消费者卡住、Worker 滚动重启……
> 每一个都能把"能跑的 demo"变成"半夜报警的服务"。
> 这篇不聊协议科普，只讲四件事：连接怎么管、心跳怎么保、广播怎么稳、断了怎么接。

## 一、先选对通信方式再动手

### 1.1 一张表看懂三种方案

很多团队口中的"实时需求"，其实并不需要长连接。

先算清楚消息方向和延迟要求，再决定要不要引入 WebSocket。

| 维度 | 短轮询 | SSE | WebSocket |
|---|---|---|---|
| 通信方向 | 客户端单向请求 | 服务端到客户端单向 | **双向全双工** |
| 端到端延迟 | 一个轮询周期 | 近实时 | **毫秒级** |
| 连接数量 | 每请求一条 | 每客户端一条 | 每客户端一条 |
| 代理兼容 | 极好 | 需关闭缓冲 | 需支持 Upgrade |
| 断线恢复 | 天然无状态 | 浏览器自动重连 | **需要自己实现** |
| 典型场景 | 低频看板 | 日志流、进度推送 | 聊天、协同、游戏 |

表格里最容易被忽略的一行是"断线恢复"。

拿 IM 场景举例，对方正在输入的状态需要几毫秒内看到，自己发的消息也要立刻确认。

这种双向高频交互是 WebSocket 的舒适区。

但如果只是每分钟刷新一次服务器 CPU 曲线，用轮询反而更省事。

轮询每次都是新请求，天然不怕断；SSE 浏览器帮你重连。

只有 WebSocket 把状态压在了那条连接上，断了之后一切都要自己收拾。

### 1.2 实时双向才是关键

什么时候非 WebSocket 不可？看两个硬指标。

第一，**消息要双向流动**。服务端推、客户端也高频回，SSE 就得分开两条通道。

第二，**延迟要压到百毫秒以内**。协同编辑、IM、实时行情，轮询的周期成本太高。

如果只满足其中一条，比如只有服务端单向推送且能接受两秒延迟，SSE 更省事。

选型的本质不是追新，而是把复杂度花在确实需要的地方。

还要考虑消息顺序。

WebSocket 在单条连接上有序，但重连后跨连接就不一定了。

业务层必须用序号把顺序重新建立起来，这一点后面会详细展开。

还有一个常被忽略的成本：连接状态。

短轮询的请求之间没有记忆，水平扩容时随便加机器。

WebSocket 把用户会话绑在了一条 TCP 连接上，扩容和重启都要考虑连接迁移。

团队如果没有运维长连接的经验，先用 SSE 顶住第一阶段是更务实的选择。

## 二、连接端点与完整生命周期

### 2.1 端点生命周期四步

FastAPI 的 WebSocket 端点就是一个异步函数，生命周期只有四个动作。

接受握手、循环收发、捕获断开、最终关闭。

四个动作看着简单，但顺序错了就会出问题。

比如还没有 `accept()` 就去 `send_text()`，框架会直接抛异常。

握手阶段也是做鉴权的最佳时机。

可以在这里解析 token、查用户状态、判断连接数是否超限。

一旦拒绝就要用明确的关闭码，方便客户端区分"没权限"和"服务不可用"。

再比如断开时忘了 `close()`，对端要一直等到 TCP 超时才知道出事了。

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws/{client_id}")
async def ws_endpoint(ws: WebSocket, client_id: str):
    await ws.accept()
    try:
        while True:
            raw = await ws.receive_text()
            await ws.send_text(f"echo:{client_id}:{raw}")
    except WebSocketDisconnect:
        pass
    finally:
        await ws.close()
```

这段代码能跑，但离生产还差一截。

`accept()` 之前可以校验 token，失败就直接 `close(code=1008)`，别让非法连接占住协程。

| 阶段 | 调用 | 失败后果 |
|---|---|---|
| 握手 | `accept()` | 客户端收到 403，连接未建立 |
| 收消息 | `receive_text()` | 阻塞等待，不消耗 CPU |
| 发消息 | `send_text()` | 对端已断时抛异常 |
| 断开 | `WebSocketDisconnect` | 未捕获会留下半开连接 |

### 2.2 连接管理器管什么

端点函数只负责一条连接，真正要管的是所有连接的集合。

连接管理器一般承担三件事：注册表、单播、广播。

注册表要能用 `client_id` 反查连接，断开时立刻注销，避免内存里堆着失效对象。

管理器的另一个职责是收敛发送逻辑。

业务代码只管调 `send_one` 或 `broadcast`，不用关心底层是 WebSocket 还是别的通道。

这样以后要接 Redis 或换成其他传输，只改管理器一处就够了。

```python
import asyncio
from fastapi import WebSocket

class ConnectionManager:
    def __init__(self):
        self.active: dict[str, WebSocket] = {}
        self.queues: dict[str, asyncio.Queue] = {}

    async def connect(self, cid: str, ws: WebSocket):
        await ws.accept()
        self.active[cid] = ws
        self.queues[cid] = asyncio.Queue(maxsize=100)

    def disconnect(self, cid: str):
        self.active.pop(cid, None)
        self.queues.pop(cid, None)

    async def send_one(self, cid: str, text: str):
        if ws := self.active.get(cid):
            await asyncio.wait_for(ws.send_text(text), timeout=2)

    async def broadcast(self, text: str):
        for cid in list(self.active):
            await self.send_one(cid, text)

manager = ConnectionManager()
```

注意广播时用 `list(self.active)` 做快照。

直接在字典上迭代，遇到并发断开会抛出"字典大小在迭代中改变"。

快照还有一个好处：断开的客户端恰好在广播途中被移除，不会让整轮广播失败。

单播时也要检查连接是否还在，别对着已注销的对象发送。

### 2.3 时序图看清全貌

把握手、心跳、广播、重连放到一张图里，边界就清楚了。

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant F as FastAPI 端点
    participant M as 连接管理器
    participant R as Redis 总线
    C->>F: HTTP Upgrade 握手
    F->>C: accept() 101 Switching
    F->>M: connect(cid, ws)
    loop 心跳窗口
        F->>C: ping(seq)
        C-->>F: pong(seq)
        Note over F,M: 超时标记僵尸并清理
    end
    C->>F: send_text 业务消息
    F->>M: broadcast(msg)
    M->>R: publish(channel, msg)
    R-->>M: subscribe 回调
    M->>C: send_text(msg)
    C--xF: 网络中断
    F->>M: disconnect + 资源回收
    C->>F: 退避重连 + resume_token
```

图里有一条容易被忽略的线：消息先到 Redis 再回到本机。

这个"绕一圈"是后面跨进程广播的关键，单进程时可以简化掉。

图上还藏着一个设计取舍：心跳和业务消息共用一条连接。

好处是省资源，坏处是心跳包会混进业务日志和监控指标里。

后面会讲怎么用消息类型把两者分开，让可观测性不被噪音淹没。

## 三、心跳超时与僵尸连接清理

### 3.1 双向心跳的实现

TCP 不会告诉你对端"还在但已经不读了"。

中间设备可能静默丢弃连接，内核要等很久才会发现，这段时间里连接就是僵尸。

应用层心跳是最朴素的解法：定期发 ping，收到 pong 才续命。

注意心跳必须是双向的。

只发不收只能证明服务端还能写，证明不了客户端还活着。

移动端切后台是常见场景。

这时候设备进入省电模式，应用协程被冻结，几十秒不回包完全正常。

如果阈值设得太激进，用户每次切回来都得重新连接。

真正可靠的是客户端回 pong，服务端以最后一次收到 pong 的时间作为存活依据。

```python
import asyncio, time
from fastapi import WebSocket

async def heartbeat(ws: WebSocket, cid: str, interval=20, timeout=60):
    state = {"seen": time.monotonic()}

    async def reader():
        while True:
            msg = await ws.receive_text()
            if msg == "pong":
                state["seen"] = time.monotonic()

    task = asyncio.create_task(reader())
    try:
        while True:
            await asyncio.sleep(interval)
            if time.monotonic() - state["seen"] > timeout:
                raise TimeoutError("zombie connection")
            await asyncio.wait_for(ws.send_text("ping"), timeout=2)
    finally:
        task.cancel()
        manager.disconnect(cid)
        await ws.close()
```

`asyncio.wait_for` 在发送侧设了两秒上限。

对端窗口卡住时，协程不会无限期挂在 `send_text` 上。

生产环境还要把心跳消息标上类型，和业务数据区分开。

比如统一用 `{"type":"ping","ts":...}` 这样的结构，前端收到后只回 pong 不进渲染流程。

这样监控里看到的消息量才是真实业务量。

另外心跳包不要带用户隐私，它会被中间设备记录和转发。

| 参数 | 建议值 | 调整依据 |
|---|---|---|
| 心跳间隔 | 15～30 秒 | 必须小于代理空闲超时 |
| 超时阈值 | 60～90 秒 | 至少覆盖三次心跳丢失 |
| 发送超时 | 2 秒 | 慢消费者立即暴露 |
| 清理动作 | 注销并关闭 | 释放字典项与协程 |

### 3.2 僵尸连接的判定与清理

判定条件不要只看"没收到 pong"。

移动端切后台时，整个协程会被冻结，几十秒不回包完全正常。

更稳的做法是连续三次心跳都没回应，才判定为僵尸。

单次超时可能是网络抖动，连续三次基本可以确认对端已经失联。

这个数字要和心跳间隔一起看。

间隔 20 秒、连续三次就是一分钟，对大多数业务来说足够。

清理必须放在 `finally` 里执行，包括注销注册表、取消子任务、关闭连接。

少做任何一步，都会留下一个永远不会被引用的对象。

在 Kubernetes 里，Pod 被终止时会先收到 SIGTERM，然后才关连接。

如果不主动处理这个信号，客户端只能等 30 秒默认宽限期结束才感知到断开。

更好的做法是在关闭前广播一条"服务即将重启"的消息，让客户端提前走重连流程。

用户看到的是一次短暂卡顿，而不是一片空白。

## 四、断开处理与资源的完整回收

### 4.1 正常断开与异常中止

断开分两种，处理方式完全不同。

客户端主动 `close()` 会抛 `WebSocketDisconnect`，这是正常路径。

网络被掐断时可能只会在下一次 `send_text` 抛 `RuntimeError` 或 `ConnectionClosedOK`。

| 断开类型 | 触发点 | 建议处理 |
|---|---|---|
| 客户端主动关闭 | `receive_text()` | 捕获后正常退出 |
| 网络闪断 | `send_text()` | 记录日志并清理 |
| 服务端主动踢出 | `close(code=1008)` | 先注销再关闭 |
| 进程重启 | 连接整体丢失 | 依赖客户端重连 |

不要只捕获 `WebSocketDisconnect`。

把 `finally` 当成唯一的清理入口，无论从哪个分支退出都能兜住。

日志也要分级别。

客户端主动关闭是正常事件，记一条 debug 就够了。

真正需要告警的是异常断开，尤其是短时间内大量连接同时消失的情况。

那通常意味着代理、网关或者服务端本身出了问题。

可以把断开原因做成计数指标，按关闭码分组。

1006 突然飙升，十有八九是中间设备主动断连。

### 4.2 清理逻辑放在末尾

清理顺序也有讲究：先从注册表摘掉，再取消任务，最后关连接。

否则关闭动作可能触发另一处 `disconnect`，造成重复清理。

注册表操作本身是幂等的，`pop(key, None)` 重复调用不会报错。

真正需要小心的是外部资源，比如数据库订阅、临时文件和计数器。

把它们统一收进一个 `cleanup()` 函数，在 `finally` 里只调一次。

清理完成后最好打一条结构化日志，带上 `client_id`、断开原因和连接时长。

线上排查连接泄漏时，这些字段比堆栈信息有用得多。

如果接了链路追踪，还要把断开事件关联到最初的握手 trace。

## 五、广播模式与慢消费者隔离

### 5.1 直接发送的隐性成本

最简单的广播是遍历连接逐个 `send_text`。

问题在于，一个卡住的用户能把整个循环拖慢。

假设有 500 个连接，其中一个写入阻塞两秒，剩下的 499 个都要等。

更糟的是这个阻塞会层层传导。

生产者来不及处理业务消息，队列开始堆积，整个服务的延迟一起上去。

最后明明只是一个用户网络不好，却变成全员故障。

```python
async def writer(cid: str, ws: WebSocket):
    q = manager.queues[cid]
    while True:
        text = await q.get()
        try:
            await asyncio.wait_for(ws.send_text(text), timeout=2)
        except Exception:
            manager.disconnect(cid)
            break

async def enqueue(text: str):
    for cid, q in list(manager.queues.items()):
        try:
            q.put_nowait(text)
        except asyncio.QueueFull:
            await manager.send_one(cid, '{"type":"lag","hint":"reconnect"}')
```

### 5.2 每客户端一个队列

改成"每连接一个写协程 + 一个有界队列"，慢消费者就被隔离了。

生产者只做 `put_nowait`，从不等待网络。

队列满说明这个客户端跟不上，直接发一条降级提示让它重连。

| 对比项 | 直接广播 | 队列广播 |
|---|---|---|
| 生产者阻塞 | 会 | **不会** |
| 慢连接影响 | 拖垮全员 | **仅影响自己** |
| 内存占用 | 低 | 每队列有上界 |
| 实现复杂度 | 低 | 中等 |
| 适用规模 | 几十连接 | **数百以上** |

有界队列是关键，`maxsize` 建议设在 64 到 256 之间。

无界队列在流量突增时会把内存吃光，比直接广播更危险。

队列长度最好做成监控指标。

持续接近上限说明客户端群体跟不上，要考虑降频或者压缩消息。

偶尔触顶则属于正常抖动，不用立刻介入。

### 5.3 慢消费者的隔离策略

队列满了不要静默丢弃，否则客户端会永远停在旧状态。

推荐返回一条结构化提示，带上当前序号，让前端主动重连补齐。

对重要消息可以做"保留最新一条"策略，把旧消息覆盖掉。

这样客户端重连后拿到的是最新快照，而不是一长串过期事件。

广播消息本身也要控制体积。

一次推几兆的数据，再好的队列设计也扛不住。

正确做法是只推事件通知，详情让客户端按需通过 HTTP 拉取。

另外广播消息要考虑压缩。

JSON 里重复的字段名在高频推送下很浪费带宽。

可以先用短字段名，或者对大于 1KB 的消息做 gzip。

## 六、跨进程广播的Redis桥接

### 6.1 单进程广播的天花板

注册表存在内存里，天然只能覆盖当前 Worker。

一旦用 `--workers 4` 启动，四个进程各自维护一套连接。

客户端 A 在进程 1，客户端 B 在进程 3，广播就到不了 B。

这个问题在本地开发时完全暴露不出来。

单进程跑得很好，一到生产环境开多 Worker，用户就开始反馈"消息时有时无"。

所以跨进程广播要在架构设计阶段就考虑进去，别等到上线前才补。

### 6.2 发布订阅桥接实现

Redis Pub/Sub 是最轻量的跨进程消息总线。

每个 Worker 订阅同一个频道，收到消息后再广播给本地连接。

```python
import asyncio, json
import redis.asyncio as redis

r = redis.from_url("redis://localhost:6379/0")
CH = "ws:broadcast"

async def publisher(text: str):
    await r.publish(CH, json.dumps({"text": text}))

async def subscriber():
    pub = r.pubsub()
    await pub.subscribe(CH)
    async for m in pub.listen():
        if m["type"] != "message":
            continue
        payload = json.loads(m["data"])
        await manager.broadcast(payload["text"])

@app.on_event("startup")
async def start_bus():
    asyncio.create_task(subscriber())
```

本地消息也先 `publish`，再由订阅回调统一分发。

这样单进程和多进程走的是同一条路径，不会出现两套逻辑。

频道命名要有规范，最好带上环境前缀。

比如 `prod:ws:broadcast` 和 `staging:ws:broadcast`，避免测试消息串到生产环境。

消息体也要有版本号，方便以后改结构时做灰度兼容。

### 6.3 本地与跨进程消息合并

订阅回调跑在后台任务里，别忘了在关闭事件里取消它。

进程退出时 Redis 客户端也要 `close()`，否则会打印一堆连接未释放的警告。

Pub/Sub 是"发后即忘"，离线期间的消息不会保留。

需要可靠投递的场景，换成 Redis Stream 并持久化序号。

Redis 也只解决了单机多进程的问题。

跨机房部署时要用专门的消息队列，比如 Kafka 或者 NATS。

不要为了省事让两个机房共用同一个 Redis，网络抖动会让人怀疑人生。

## 七、断线重连与消息回放策略

### 7.1 指数退避加上抖动

客户端重连不能写死 `setTimeout(1000)`。

服务端刚恢复时，所有客户端同时涌上来会造成二次雪崩。

指数退避拉长间隔，抖动把请求打散到时间轴上。

| 重试次数 | 基础间隔 | 加抖动后 |
|---|---|---|
| 1 | 1 秒 | 0.5～0.8 秒 |
| 3 | 4 秒 | 2～3.2 秒 |
| 5 | 16 秒 | 8～12.8 秒 |
| 8+ | 30 秒封顶 | 15～24 秒 |

上限一定要设，否则退避到几小时用户还以为应用挂了。

还要给整个重连流程加一个可见状态。

界面上显示"正在重连"比转一个无意义的圈更让人安心。

超过一定次数后提示用户检查网络，是产品体验的一部分。

网络从 WiFi 切到 4G 时也会断连。

这时候不需要复杂的恢复逻辑，直接重连就能恢复。

但从休眠中唤醒的设备不一样，可能带了过期的令牌，需要先校验再恢复。

### 7.2 会话令牌与序号回放

连接断了，服务端怎么知道这是"同一个用户回来了"？

答案是在握手时带上 `resume_token`，服务端用它恢复订阅关系。

每条消息再带一个递增的 `seq`，客户端记录最后处理的序号。

重连时把 `seq` 一起发过去，服务端从该序号之后开始补发。

回放逻辑要做幂等。

同一条消息可能因为时序问题被推送两次，前端按 `seq` 去重就不会重复渲染。

这也是为什么序号必须在服务端生成，不能让客户端自己编号。

```javascript
let seq = 0, token = null, attempt = 0;

function connect() {
  const s = new WebSocket(
    `wss://api.example.com/ws?token=${token}&seq=${seq}`
  );
  s.onopen = () => { attempt = 0; };
  s.onmessage = (e) => {
    const m = JSON.parse(e.data);
    if (m.seq > seq) seq = m.seq;
    if (m.resume_token) token = m.resume_token;
    render(m);
  };
  s.onclose = () => {
    const base = Math.min(1000 * 2 ** attempt++, 30000);
    const jitter = Math.random() * base * 0.3;
    setTimeout(connect, base / 2 + jitter);
  };
}
connect();
```

### 7.3 客户端重连完整代码

令牌要在服务端生成并绑定用户身份，不能让前端自己编。

过期时间建议 24 小时，过期后强制走一次完整登录。

回放窗口也要有限制，服务端只保留最近几千条消息即可。

超过窗口的序号直接返回"需要全量拉取"，让前端走 HTTP 接口补数据。

最后还要考虑权限变化。

用户被踢出群组后，旧的 `resume_token` 必须立即失效。

否则他重连后还能收到本不该看的消息，这是一个很典型的安全漏洞。

## 八、六个坑与上线检查清单

### 8.1 六个高频坑逐条拆解

下面六个问题，几乎每个首次上线 WebSocket 的项目都会踩到。

| 坑 | 现象 | 规避方式 |
|---|---|---|
| 反向代理超时 | 空闲几分钟后集体掉线 | 配置 `proxy_read_timeout` |
| 心跳被当噪音 | 日志刷屏、监控误报 | ping 不写业务日志 |
| 字典并发迭代 | 偶发 `RuntimeError` | 用 `list()` 做快照 |
| 队列无界 | 流量高峰内存暴涨 | 设置 `maxsize` 上界 |
| Redis 订阅泄漏 | 重启后协程数只增不减 | 关闭事件里取消任务 |
| 重连风暴 | 恢复瞬间打满连接 | 指数退避加抖动 |

最隐蔽的是第一个。

代码完全正确，但 Nginx 默认 60 秒空闲超时会悄悄掐断连接。

心跳间隔必须小于这个值，或者显式把代理超时调到 300 秒以上。

第二个坑看似小事，实际会污染整个监控体系。

心跳量通常远大于业务消息量，如果不加区分，QPS 曲线会变成一条没有意义的直线。

第三个坑在压测时很难复现，往往在真实流量下偶发。

代码评审时看到直接迭代共享字典，就应该要求改成快照。

这几个坑单独看都不难，组合起来才最要命。

### 8.2 上线前检查清单

最后用一组命令做最小验证，再考虑压测。

```bash
uvicorn app.main:app --workers 4 --loop uvloop
redis-cli pubsub channels | grep ws:broadcast
ss -ant | grep ':8000' | wc -l
websocat -n wss://api.example.com/ws
```

上线前逐条确认：

- 握手阶段已校验 token，非法连接返回 1008。
- 心跳间隔小于代理空闲超时，僵尸连接会自动清理。
- 所有 `finally` 分支都注销了注册表项。
- 广播使用有界队列，慢消费者不影响其他连接。
- Redis 订阅任务在 shutdown 时被取消。
- 客户端实现了退避重连、令牌恢复与序号回放。

把这份清单贴到发布单里，比事后翻聊天记录排查快得多。

长连接的稳定性来自细节的累积，任何一环偷懒都会埋雷。
