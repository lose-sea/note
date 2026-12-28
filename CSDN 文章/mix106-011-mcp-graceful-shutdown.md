# MCP 服务端优雅关闭实战：在途请求与连接排空

> 周五晚八点，我们给 MCP 网关做了一次看似常规的滚动发版，重启进行到第三台实例时监控突然报警。
> 短短 18 秒内出现了 37 个工具调用超时、14 条 SSE 长连接被重置，还有 6 笔写操作因客户端重试而重复落库。
> 复盘发现进程收到 SIGTERM 后 1.2 秒就直接退出，本文记录我如何补齐在途请求追踪、连接排空与关停预算。

## 一、MCP 服务端优雅关闭的现场

我们的 MCP 网关部署在 Kubernetes 上，承载 60 多个内部 Agent 的 `tools/call` 与 `resources/read` 请求，平时 QPS 在 180 左右，晚高峰会冲到 320。

协议层走 Streamable HTTP，部分客户端还会保持一条长生命周期的 SSE 连接，用来接收服务端通知与进度事件。这套链路对启动顺序和关闭顺序都很敏感，任何一步抢跑都会直接影响 Agent 的调用结果。

这套服务上线半年一直很稳，接口 P99 只有 42 毫秒，所以我们最初并没有把「关闭」当成一条需要演练的链路。直到那次发版，所有组件都启用了默认的 30 秒终止宽限期，容器里也没有任何排空逻辑，事故才在毫无预警的情况下爆发。

事后统计，故障窗口只有 18 秒，却波及了 23 个正在执行任务的 Agent 会话。值班同学一开始怀疑是数据库慢查询，翻了半小时日志才发现问题出在 Pod 退出本身，这也暴露出监控里缺少关闭阶段的专门观测项。

### 1.1 一次发版丢单复盘

20:03:11，集群开始驱逐第一台 Pod，kubelet 摘掉 Endpoints 后 1 秒内就把 SIGTERM 发给了主进程。uvicorn 收到信号后立刻停止事件循环，正在执行的 12 个工具调用连响应头都没来得及写回，直接被内核断开了 TCP 连接。

客户端 SDK 的默认超时是 10 秒，看到 `EOF` 就自动重试，其中 `create_ticket` 这类非幂等工具被执行了两次，最终形成 6 条重复工单。更糟的是，三条活跃 SSE 流被同时切断，依赖进度通知的 Agent 误以为任务失联，触发了整批重跑。

### 1.2 三类在途状态盘点

复盘时我把服务端的在途状态分成三类：第一类是耗时 20 到 800 毫秒的普通 JSON-RPC 请求；第二类是维持数分钟、甚至整场会话都不断开的 SSE 通知流；第三类是耗时 5 到 120 秒的慢工具任务，例如远程检索、批量导出和外部工单系统写入。

这三类状态的生命周期完全不同，不可能靠一个固定 sleep 解决。短请求需要给响应写回留出毫秒级缓冲，SSE 流需要主动通知客户端并优雅收尾，慢工具则需要可取消的子进程和幂等结果落库。

| 在途对象 | 典型耗时 | 直接中断的后果 | 关闭阶段处置方式 |
|---|---|---|---|
| 普通 JSON-RPC 请求 | 20~800 毫秒 | 响应丢失、客户端误判失败 | 拒绝新请求并等待写回 |
| SSE 通知长连接 | 1~30 分钟 | 重连风暴与上下文丢失 | 发送下线提示后有序收尾 |
| 同步慢工具调用 | 5~60 秒 | 副作用执行一半或重复执行 | 限时等待并配合幂等键 |
| 异步后台任务 | 1~10 分钟 | 孤儿进程占用连接与配额 | 任务持久化后两级取消 |

## 二、优雅关闭的状态与信号流

我的目标很明确：实例进入关闭流程后，绝不再接受新会话，但必须把已经接收的请求做完；同时让上游网关尽快把流量切走，最后才释放端口和进程句柄。整个过程必须可观测、可配置超时，并且在超时后能够安全兜底。

为了避免实现变成一堆零散的 `sleep`，我把关闭过程抽象成四个状态：`RUNNING`、`DRAINING`、`FORCED` 和 `EXITED`。状态迁移只允许由信号或排空定时器驱动，禁止业务协程直接修改状态，这样排查问题时日志口径才不会打架。

状态是单向流转的。只要进入 `DRAINING`，就绝不会再回到 `RUNNING`；即便上游探测请求误触了恢复接口，也会被状态机直接忽略并返回当前状态。这种不可逆设计让我在排障时能百分之百信任日志时间线。

### 2.1 双信号退出时序图

我把实际的关停顺序画成了时序图。关键点是就绪探针先失败、preStop 等待 5 秒让 Endpoints 传播完成，然后主进程才真正停止接收新流量并检查在途计数。

```mermaid
sequenceDiagram
    participant K as K8s 控制器
    participant P as MCP Pod
    participant E as 网关与就绪探针
    participant C as MCP 客户端
    participant W as 工具子进程
    K->>P: 发送 SIGTERM(进入 45s 宽限期)
    P->>E: /readyz 返回 503 标记 draining
    K->>P: 执行 preStop sleep 5
    E-->>C: 从上游摘除实例(延迟 1~3s)
    P->>P: 停止接受新会话与 tools/call
    P->>C: 已建 SSE 发送 draining 日志并保活
    C-->>P: 在途请求陆续返回最终结果
    P->>W: 慢工具发送取消并回收进程组
    P->>C: 关闭空闲流并注销会话
    P->>K: 排空完成 以 0 退出
```

### 2.2 排空状态机约束

我在信号处理器里实现了「双信号语义」：第一次收到 SIGTERM 时把关闭起点写入单调时钟并触发 `drain_event`，开始正常排空；如果排空过程中再收到一次 SIGTERM，说明运维或编排器要求立刻终止，此时跳过剩余等待直接进入强退流程。

状态切换用单个事件循环内的原子变量保护，避免多线程信号回调产生竞争。另外我刻意用 `time.monotonic()` 计算剩余预算，防止容器时钟被 NTP 校正时出现负值或超长等待。

```python
# mcp_shutdown.py
import asyncio, signal, time

class DrainController:
    def __init__(self, tracker):
        self.tracker = tracker
        self.started_at = 0.0
        self.force = False
        self.event = asyncio.Event()

    def on_signal(self):
        if self.started_at == 0.0:
            self.started_at = time.monotonic()
            self.event.set()
        else:
            self.force = True
            self.event.set()

async def wait_drain(ctrl, budget=25.0):
    await ctrl.event.wait()
    remain = budget - (time.monotonic() - ctrl.started_at)
    if not ctrl.force and remain > 0:
        await ctrl.tracker.wait_all(timeout=remain)
    return not ctrl.tracker.has_active()
```

## 三、流量摘除与就绪探针联动

很多团队以为「收到 SIGTERM 就等于流量已经停了」，这是最危险的误解。Kubernetes 删除 Pod 时会同步更新删除时间戳、异步从 Endpoints 摘除，并触发 preStop，而 kube-proxy 与 Ingress 刷新转发表通常需要 1 到 3 秒。

在这段窗口里，甚至还有新建立的 TCP 连接被转发进来。如果服务进程此时已经关掉监听端口，客户端拿到的不是结构化的 JSON-RPC 错误，而是难以重试的底层连接重置，排障成本会成倍增加。

如果 Pod 在端点还没完全摘干净时就拒收新连接，原本正在转发途中的请求会直接吃 503 或连接重置。我的做法是把就绪探针响应、preStop 休眠与主进程信号处理串联起来，给足传播延迟，同时严格核算宽限期总账。

### 3.1 摘流与关停的窗口差

这里有一个极易踩中的账本错误：`terminationGracePeriodSeconds` 的倒计时从删除时间戳开始算，preStop 的执行时间包含在这笔预算里。之前我们设了 30 秒宽限期，加上 5 秒 preStop 后，主进程实际只剩 25 秒可以排空。

我把宽限期调整为 45 秒，并在 preStop 中主动调用内部 `/admin/drain` 接口，让进程与摘流并行推进，而不是等 5 秒后才开始。这样既覆盖了 3 秒的 Endpoints 传播窗口，又给 25 秒排空和 12 秒清理留出了余量。

```bash
#!/usr/bin/env bash
set -euo pipefail
POD="$1"
NS="${2:-prod}"
kubectl -n "$NS" exec "$POD" -- curl -s -X POST localhost:8080/admin/drain
for i in $(seq 1 30); do
  remain=$(kubectl -n "$NS" exec "$POD" -- \
    curl -s localhost:8080/drainz | python3 -c \
    'import sys,json; print(json.load(sys.stdin)["inflight"])')
  echo "t=${i}s inflight=${remain}"
  [[ "$remain" == "0" ]] && break
  sleep 1
done
kubectl -n "$NS" delete pod "$POD" --wait=false
```

### 3.2 就绪探针参数如何配

就绪探针必须和生产负载分离，不能和存活探针共用同一个 `/healthz`。我新增的 `/readyz` 只要检测到 `draining` 标记立即返回 503，而存活探针继续返回 200，防止 kubelet 在排空期间误以为进程卡死而提前重启。

探针参数我压到了 `periodSeconds: 2`、`failureThreshold: 2`、`timeoutSeconds: 1`，最坏 4 秒内流量入口就会感知异常。preStop 保留 5 秒休眠，确保老连接自然结束，同时把 `terminationGracePeriodSeconds` 抬到 45 秒。

需要提醒的是，探针周期不是越短越好。我们最早试过 1 秒一次探测，在 60 台实例同时发版时，探针请求把控制面打出了明显毛刺，最终定在 2 秒并配合 2 次失败阈值，在及时性与集群压力之间取得了平衡。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mcp-gateway
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 0
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: mcp
          image: registry.local/mcp-gateway:1.8.2
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
            periodSeconds: 2
            failureThreshold: 2
            timeoutSeconds: 1
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]
```

## 四、在途请求追踪与截止时间

关闭流程之所以简化，靠的是把所有异步入口统一登记到 `InflightTracker`。无论请求来自普通 JSON-RPC、流式进度，还是内部异步工具，进入业务逻辑前先拿到一个令牌，退出时通过 `async with` 自动归还，排空阶段只需要等待计数器归零。

我特别关注「已进入 TCP 缓冲区但尚未进入 ASGI 应用」的请求。因此摘流后我保留 500 毫秒的接收窗口，把这一批已建立连接的请求正常收下并返回明确错误，而不是直接关监听套接字制造连接重置。

对于新会话握手 `initialize`，网关会直接返回 HTTP 503 并附带 `Retry-After: 5`，引导客户端下一秒换一台健康实例重连。相比让连接挂起等待，这种快速失败反而让客户端恢复时间缩短了将近一半。

### 4.1 请求上下文登记表

每个请求进入网关时会生成唯一 `req_id`，记录接收时间、工具名和预算截止时间。计划中的状态接口 `/drainz` 会实时暴露当前在途数量、最老请求耗时以及被中止总数，方便发布脚本与监控面板做自动判断。

下面是一个真实的排空状态快照示例，发布脚本在滚动重启时会每秒轮询这个接口，并把它写入审计表。

```json
{
  "state": "draining",
  "started_at": "2026-12-18T20:03:11.482Z",
  "inflight_requests": 14,
  "inflight_sse_streams": 3,
  "inflight_tool_jobs": 2,
  "oldest_request_ms": 18420,
  "accepted_since_drain": 0,
  "force_after_ms": 25000,
  "aborted_total": 0
}
```

### 4.2 截止时间传递细节

MCP 客户端在 `params._meta` 里偶尔会带上自定义超时，我们会把它和剩余排空预算取最小值，防止某个工具请求为了等满 90 秒把 Pod 拖进 SIGKILL。如果请求进入时距离硬截止只剩 4 秒，而工具本身至少要跑 12 秒，系统会在入口处直接拒绝并返回 `-32002` 与明确的剩余时间。

这个提前拦截机制上线后效果非常直接：以前排空最后几秒总会残留一两条注定完不成的长请求，把整个实例拖到强杀；现在入口直接把预算不足的调用引导到其他实例，实际排空时间中位数只有 3.4 秒。

追踪器本身非常轻量，只维护一个字典和一个可等待事件，并且保证每次 `finally` 都释放令牌。对于仍需运行完的长请求，排空等待使用 `asyncio.wait_for` 控制上限，避免永久挂起。

```python
import asyncio
from contextlib import asynccontextmanager

class InflightTracker:
    def __init__(self):
        self._active = {}
        self._idle = asyncio.Event()
        self._idle.set()

    @asynccontextmanager
    async def track(self, req_id: str, deadline_ms: int):
        self._active[req_id] = deadline_ms
        self._idle.clear()
        try:
            yield deadline_ms
        finally:
            self._active.pop(req_id, None)
            if not self._active:
                self._idle.set()

    async def wait_all(self, timeout: float) -> bool:
        try:
            await asyncio.wait_for(self._idle.wait(), timeout)
            return True
        except asyncio.TimeoutError:
            return False
```

## 五、长连接排空与工具调用处理

普通短 RPC 只需要等响应写回即可，真正棘手的是 SSE 长连接和外部工具调用。我们的 Agent 客户端会在一条 SSE 上维持多轮进度通知，如果服务端直接关闭连接，SDK 往往会把它归类为网络抖动并重连到另一台实例，上下文却已经丢失。

因此我的原则是「先告知、后收尾、再关闭」：进入排空后，服务端先通过已有的 SSE 流发送一条 `notifications/message` 说明实例即将下线，不再接受新请求，但允许当前正在处理的批次把最终事件推完。

为了让客户端能区分「计划内下线」和「意外断网」，我们在通知正文里带上了标准字段 `reason=draining` 与重连建议延迟。客户端收到后不再把当前任务标记为失败，而是平滑挂到新实例继续拉取结果，Agent 侧几乎无感。

### 5.1 流式长连接关闭策略

我把流式连接分成活跃流和空闲流。空闲超过 60 秒且没有在途请求的流，在排空开始 2 秒内主动关闭；仍有关联请求的流继续保活，心跳间隔从 15 秒临时缩短到 5 秒，减少中间代理因空闲超时切断连接的概率。

网关层的 `proxy_read_timeout` 也同步检查过，之前只有 30 秒，而我们的排空软窗口是 25 秒，缓冲余量不够。调整到 60 秒后，即使最后一条响应在排空第 24 秒才写出，也不会被 Ingress 提前断开。

另外，Server-Sent Events 的响应头里必须带上 `X-Accel-Buffering: no`，否则部分 Nginx 版本会先缓存响应体再批量下发。我们在一次预发演练中看到进度事件延迟了 9 秒才到达，最后定位就是这个缓冲开关没关，客户端的保活机制差点提前超时。

### 5.2 慢工具调用的兜底

慢工具通常以子进程或外部 HTTP 调用运行。父进程退出前必须先把取消信号透传下去：能协作取消的先置取消标志，再向整个进程组发送 SIGTERM，3 秒后仍未退出就升级为 SIGKILL，防止子进程变成孤儿继续占用数据库连接或外部配额。

下面是一次真实排空的日志片段。第 12 秒最后一条普通请求完成，第 25 秒触发软截止，唯一未完成的慢检索被中止，但它的任务状态已经提前写入任务表，客户端重试时可以直接取回原结果。

```text
20:03:11.482 WARN  drain signal received pod=mcp-gw-7c9d inflight=19
20:03:11.491 INFO  reject new session count=4 code=503 retry_after=5
20:03:16.502 INFO  endpoint removed, sse_open=3 rpc_active=11
20:03:24.118 INFO  tools/call slow-search req=9f2a elapsed=21.4s finished
20:03:36.490 WARN  drain deadline 25s reached, aborting=1 req=3d7b
20:03:36.512 INFO  cancel child pgid=4821 sig=TERM exit=143
20:03:39.511 INFO  child exited after 3.0s, close sse=3
20:03:40.027 INFO  drain complete finished=18 aborted=1 force=false
```

## 六、排空超时与强制终止决策

排空不是无限等待。线上最怕两件事：一是排空窗口设得太短，慢工具刚刚跑到一半就被杀掉；二是设得太长，整个发布卡住甚至超过服务等级目标。我的经验是把超时拆成明确的预算表，每一项都能单独观测。

在 60 多个工具里，85% 在 1 秒内结束，13% 在 10 秒内结束，剩下不到 2% 的慢任务需要 20 秒以上。根据这个分布，我把软排空时间定为 25 秒，同时把超过 30 秒的工具全部改造成异步任务模式，不让它们阻塞 HTTP 连接。

这项改造带来的收益不只是关闭变稳了，正常运行时的资源利用率也更高。慢工具从占着连接干等，变成提交任务后立即返回任务号，再通过 SSE 或轮询取结果，单实例能承载的长任务数量从 30 个提升到了 200 个。

### 6.1 分级超时预算拆解

预算设计必须满足一个硬等式：`terminationGracePeriodSeconds` 大于 preStop 与排空阶段的累加和。我的具体拆分是 5 秒 preStop 摘流、25 秒在途软排空、3 秒子进程强杀、2 秒连接关闭与日志落盘，总计 35 秒，最终宽限期给到 45 秒留 10 秒安全垫。

| 阶段 | 配置参数 | 耗时预算 | 超时动作 | 观测指标 |
|---|---|---|---|---|
| 流量摘除等待 | preStop sleep | 5 秒 | 允许已建连接走完 | 503 拒绝数 |
| 就绪探针探测 | readiness 2×2s | 4 秒 | 从上游移除实例 | /readyz 状态 |
| 在途请求排空 | drain budget | 25 秒 | 停止等待并标记中止 | inflight 计数 |
| 慢工具子进程回收 | 两级取消 | 3 秒 | 升级 SIGKILL 进程组 | 孤儿进程数 |
| 连接关闭与清理 | 内核与日志 | 2 秒 | 强制关闭套接字 | drain 总耗时 |
| 编排器硬宽限 | TGPS 45 秒 | 45 秒 | SIGKILL 强杀容器 | force_kill 标记 |

### 6.2 强制终止日志留痕

每次关闭我要求记录一条审计记录，包括 Pod 名、开始时间、完成数、中止数、最大排空耗时以及是否触发强杀。只靠日志检索很难做趋势分析，所以我落了一张 PostgreSQL 审计表，按周排查哪些实例仍在触发强退。

审计表里我还额外记录了工具维度的 Top 耗时排行，这样每次发版后就能迅速发现哪个工具在拖慢排空。第一个月跑下来，正是这个排行帮我们找出了一个偶尔卡住 40 秒的外部检索工具，随后给它补了独立超时和降级分支。

```sql
-- 近 7 天关闭排空审计
SELECT
  pod_name,
  date_trunc('hour', started_at) AS hour,
  count(*) AS shutdown_cnt,
  sum(finished_cnt) AS finished_req,
  sum(aborted_cnt) AS aborted_req,
  max(drain_ms) AS max_drain_ms,
  bool_or(force_killed) AS had_force_kill
FROM mcp_shutdown_audit
WHERE started_at >= now() - interval '7 days'
GROUP BY 1, 2
HAVING sum(aborted_cnt) > 0 OR bool_or(force_killed)
ORDER BY hour DESC;
```

## 七、六个高频坑与避坑实操要点

改造过程中我和团队踩过不少坑，其中六个最容易反复出现。它们表面上各不相同，本质都是把信号、探针、网络传播和业务生命周期拆开看导致的。我整理成对照表，每次代码评审时逐条核对。

### 7.1 六类故障根因对照

| 高频坑 | 典型现象 | 根因定位 | 修复动作 | 验证方式 |
|---|---|---|---|---|
| 未配置 preStop 摘流 | 重启瞬间出现零星 503 | 端点摘除存在 1~3 秒传播延迟 | 增加 preStop 休眠或主动摘流 | 压测中统计 5xx |
| 宽限期未扣除 preStop | 排空被 SIGKILL 腰斩 | TGPS 倒计时包含 preStop | 宽限期 = 摘流 + 排空 + 缓冲 | 核对节点重启日志 |
| 直接切断 SSE 长连接 | 客户端重连风暴 | SDK 将断开视为网络故障 | 先发 draining 通知再收尾 | 观察重连次数曲线 |
| 子进程未进进程组 | 工具仍在写库或占端口 | 只杀父进程留下孤儿 | 独立进程组两级取消 | 关闭后排查残留 PID |
| 探针共用同一路径 | 排空期间被误重启 | draining 导致存活探针失败 | 就绪与存活接口彻底分离 | 模拟排空看探针返回 |
| 缺少幂等键与结果缓存 | 重试造成重复工单 | 客户端超时重试非幂等调用 | 写操作带幂等键并落任务表 | 注入断连测重复率 |

这六类问题里，前两类属于编排与网络层，后四类属于应用协议层。上线初期我先只改编排层，结果 5xx 确实归零，但 SSE 重连和重复写依然存在，直到补上应用层的通知、进程组回收与幂等键才真正闭环。

还有一个隐蔽的坑没有放进表里：日志异步刷新。我们曾遇到排空已经完成，但缓冲区里的最后一批审计日志还没来得及落盘，进程就退出了。后来在退出前统一调用一次带 800 毫秒上限的 `flush`，并用信号量保护，才算把这处尾巴收拾干净。

### 7.2 进程收尾与容器封装

容器入口同样不能省事。Python 直接作为 PID 1 运行时，对子进程回收和信号转发的处理容易遗漏，所以我在镜像里引入了 `tini`，显式声明 `STOPSIGNAL SIGTERM`，并把排空秒数做成环境变量，便于灰度环境先设短一点验证链路。

同时我把工作目录和日志全部走标准输出，避免容器被强杀时留下半截文件。如果确实需要写本地临时文件，也统一放在独立临时目录并在退出阶段清理，防止频繁重建的 Pod 在宿主机上堆积垃圾文件。

```dockerfile
FROM python:3.12-slim
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends tini \
    && rm -rf /var/lib/apt/lists/*
COPY . /app
RUN pip install --no-cache-dir -r requirements.txt
ENV PYTHONUNBUFFERED=1 MCP_DRAIN_SECONDS=25
EXPOSE 8080
STOPSIGNAL SIGTERM
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["python", "-m", "mcp_server.main", "--port", "8080"]
```

## 八、上线前检查清单与落地建议

优雅关闭不是写完信号处理就结束，而是一套需要演练的发布能力。我们在预发环境专门准备了一个压测脚本，用 20 并发持续发送混合短请求、SSE 订阅和慢工具，同时循环重启实例，直到指标稳定再进入生产灰度。

### 8.1 上线前核验项目清单

| 检查项 | 合格标准 | 验证方法 |
|---|---|---|
| 信号处理 | 首次 TERM 排空、二次 TERM 强退 | 手动 kill -TERM 观察状态 |
| 就绪探针 | draining 后 4 秒内返回 503 | 模拟排空并轮询 /readyz |
| 摘流窗口 | preStop 覆盖端点传播延迟 | 发布时抓包与查 Ingress 日志 |
| 宽限期核算 | TGPS 大于各阶段预算之和 | 对照预算表逐项加总 |
| 在途追踪 | 所有入口统一登记与释放 | 压测后确认计数归零 |
| 长流关闭 | 有通知、无异常重置 | 客户端记录断开原因码 |
| 慢工具回收 | 关闭后无孤儿进程残留 | 检查进程树与外部连接 |
| 审计落库 | 每次关闭均有完整字段 | 抽查 20 条审计记录 |

### 8.2 灰度演练验收指标

正式放量前我给自己定的验收线是：在 20 并发、持续 5 分钟的滚动重启演练中，应用侧 5xx 为 0，异常 SSE 断开率低于 0.1%，最大排空耗时不超过 25 秒，强杀次数为 0，且排空期间 P99 延迟上浮不超过 8%。

达到这个标准后，一次发布 4 台 Pod 的耗时从原来的 45 秒变成约 2 分 10 秒，看似慢了，却换来了零丢单和零重复工单。对 Agent 场景来说，少一次上下文丢失和重复副作用，远比发版快几十秒更值钱。

落地之后我把这套演练做成了每周一次的例行巡检，每次随机挑一台预发实例注入 SIGTERM，并在发布平台展示排空耗时与中止数两条曲线。只要曲线出现抬升，就说明某个新工具可能缺少超时控制，提前在预发暴露，远比线上凌晨被报警叫醒划算得多。
