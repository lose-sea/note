# FastAPI 蓝绿发布与流量摘除实战：就绪探针与在途请求排空

> 去年冬天一次凌晨发布，Kubernetes 显示新 Pod 全部 Ready，可蓝绿切换后 30 秒内网关仍吐出 412 条 502，监控大盘一片飘红。
> 排查了整整两小时才定位：问题不在业务代码，而在“Ready”与“可接收流量”之间被忽略的三个时间窗口。
> 这次事故之后我把 FastAPI 服务的排空链路彻底重做了一遍，下文是完整的复盘、设计与压测数据。

## 一、故障复盘：零停机究竟断在哪

### 1.1 一次凌晨两点的发布事故

那天凌晨两点我们上线订单聚合服务 v2.18。旧版本 12 个 Pod 跑在 `blue` 池，新版本 12 个 Pod 在 `green` 池预热，Pod 内均配置了 `/healthz` 就绪探针。

Kubernetes 报 12/12 Ready，我让运维把 Service 的 selector 从 `slot=blue` 切到 `slot=green`。切完不到 10 秒，网关错误率从 0.02% 陡升到 1.8%，一直持续了约 34 秒才回落。

事后统计，切流瞬间旧版本仍有 1,260 条请求处于处理中，其中 412 条返回 502，631 条被客户端重试，217 条直接超时。根因是旧 Pod 在 selector 切换后立刻进入 Terminating，收到 SIGTERM 后 uvicorn 直接退出。

### 1.2 连接重置与半开请求

我翻看当时的 access log 和内核计数，问题分成三类。第一类是旧 Pod 收到 SIGTERM 时，进程内还有 37 个正在跑的异步任务，uvicorn 默认 `timeout_graceful_shutdown=0`，相当于直接强杀。

第二类是 kube-proxy 的 iptables 规则更新有延迟。Service 的 endpoint 变更传播到每个节点，实测在 8～15 秒之间，这段时间新连接仍会被 DNAT 到已经停止监听的旧 Pod。

第三类是 Nginx 到后端的长连接。Nginx 开启了 `keepalive 64`，切换前建立的空闲连接不会因为 Service 变更而断开，继续打到旧 IP 上，直到连接池里的连接被逐条淘汰。

三类问题叠加，才有了那 34 秒的错误风暴。真正意义上的“零停机”，必须同时解决进程退出、规则传播与长连接复用这三段窗口。

当天排查时我们还用 `ss -tan state established` 抽样了旧 Pod 的连接状态，发现大量处于 `CLOSE_WAIT` 的半开连接，说明对端已经不再发数据，但旧进程没有主动关闭，这也是必须把进程排空与连接清理拆开处理的原因。

| 故障类型 | 触发时机 | 观测现象 | 本次占比 | 根因一句话 |
|---|---|---|---|---|
| 在途请求被强杀 | 旧 Pod 收到 SIGTERM | 502 突增、日志无 Access 记录 | 33% | uvicorn 优雅退出超时为 0 |
| iptables 规则滞后 | Service selector 切换后 | 请求打到已下线 IP | 42% | 节点规则同步存在秒级延迟 |
| Keepalive 残余连接 | 切流后 15 秒内 | 间歇性 connection reset | 25% | Nginx 复用旧空闲连接 |

## 二、蓝绿拓扑与流量切换时序设计

### 2.1 蓝绿资源池与双版本隔离

我最终采用双 Deployment 加双 Service 的蓝绿结构。每个池子固定 12 个副本，`blue` 与 `green` 各自拥有独立 Service、独立 HPA，互不共享连接池。

双池同时在线意味着资源成本翻倍，但换来两个好处：第一，新版本可以先在 `green` 跑满 5 分钟真实探活与预热；第二，出问题时回切只需要改一次权重，耗时不超过 2 秒。

对象存储与数据库不做双写隔离，只在缓存 key 上加版本前缀。这一点必须提前确认，否则蓝绿同时处理流量时缓存互相污染，比短暂停机更难排查。

### 2.2 切流窗口的状态机约束

切流不是“一刀切”，而是一个有严格先后顺序的状态机。我把它抽象为六个阶段：预热、就绪确认、新池挂钩、旧池摘流、旧池排空、旧池销毁。

```mermaid
sequenceDiagram
    participant G as 网关 Nginx
    participant S as Service/Endpoints
    participant B as 旧版本 Blue
    participant N as 新版本 Green
    N->>N: 预热并打开 readiness
    G->>N: 小流量灰度 5%
    S->>S: 更新 selector 指向 green
    loop 每 2 秒探测一次
        S->>B: 标记 ready=false
        S->>N: 标记 ready=true
    end
    G->>B: 停止新建连接
    B->>B: 等待在途请求排空 45s
    B->>B: 关闭监听并退出进程
```

状态机里最关键的约束是“先摘就绪、后切流量”。只有当旧池已经不再接收新连接，并且剩余连接数降到阈值以下，才允许销毁实例。

如果顺序反过来，旧池已经进入销毁流程但 DNS 或 iptables 还没更新，就会直接重现那 34 秒的错误风暴。

为了保证每一步都可回退，我们给状态机加了显式阶段字段，只有上一阶段的观测指标达标，闸门脚本才允许进入下一阶段，避免值班同学凭经验手动跳过检查。

## 三、就绪探针的生命周期与陷阱

### 3.1 存活探针与就绪探针差异

很多团队把 liveness 和 readiness 混为一谈。liveness 失败会杀掉并重启容器，readiness 失败只会把 Pod 从 Endpoints 里摘掉，不会重启。

FastAPI 启动时要预加载模型、预热连接池、编译模板，耗时往往在 8～20 秒。我最初三者共用一个 `/healthz`，结果新 Pod 在预热阶段就反复被 liveness 判死，进入 CrashLoopBackOff。

正确的做法是拆成三个端点：`/livez` 只返回进程存活；`/readyz` 检查依赖与预热状态；`/startupz` 只在启动阶段返回 200，启动完成后一直放行不再阻塞。

| 探针类型 | 失败后果 | 建议周期 | 失败阈值 | 必须检查项 |
|---|---|---|---|---|
| startupProbe | 暂缓判定 | 3s | 15 次 | 模型与依赖预加载 |
| readinessProbe | 从流量中摘除 | 2s | 2 次 | 预热完成、未 draining |
| livenessProbe | 重启容器 | 10s | 3 次 | 事件循环可响应 |

```yaml
readinessProbe:
  httpGet: { path: /readyz, port: 8000 }
  periodSeconds: 2
  timeoutSeconds: 1
  failureThreshold: 2
  successThreshold: 1
livenessProbe:
  httpGet: { path: /livez, port: 8000 }
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
startupProbe:
  httpGet: { path: /startupz, port: 8000 }
  periodSeconds: 3
  failureThreshold: 15
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 12"]
terminationGracePeriodSeconds: 60
```

这里有两个参数取舍。`readinessProbe.periodSeconds` 设 2 秒、`failureThreshold` 设 2，意味着最坏情况下 4 秒内摘掉就绪；如果继续用默认的 10 秒一次、3 次失败，摘流要拖到 30 秒，切流瞬间会多打很多请求给旧 Pod。

### 3.2 预停止钩子的真实作用

`preStop` 里的 `sleep 12` 看起来像“土办法”，实际上是给 kube-proxy 更新 iptables 规则留出的缓冲窗口。

Pod 进入 Terminating 时，Kubernetes 会先摘掉 Endpoints 中的该 IP，再执行 preStop，等 preStop 结束后才向进程发送 SIGTERM。12 秒覆盖了我们在 3 个可用区测到的规则传播 P99（实测 10.8 秒）。

`sleep` 期间 `readinessProbe` 会因 Pod 进入 Terminating 返回失败，因此新流量不会再进来，而已经落到旧 Pod 的早期请求可以在这里被正常处理完。

注意，preStop 是串行阻塞在探针与 SIGTERM 之间的时间，它计入 `terminationGracePeriodSeconds`。如果 preStop 设 30 秒且 grace 只有 30 秒，进程就永远收不到 SIGTERM，这是另一个常见致命配置。

另外，`preStop` 的 `sleep` 之后可以再接一小段健康检查脚本，把新连接拒掉但保留已有连接的处理能力。我们曾把 `sleep` 改成忙等，结果反而占满了事件循环，后来统一改用子进程休眠，避免影响 Worker 处理在途请求。

## 四、分层优雅排空机制的设计实现

### 4.1 进程内在途请求计数

要让应用层主动排空，必须能精确知道“还有多少请求没处理完”。我在 FastAPI 里用 ASGI 中间件维护一个引用计数，同时在 `/readyz` 里暴露这个数字。

计数器进入 `acquire` 时加 1，请求结束（包括异常）时在 `finally` 减 1。为了避免请求挂死导致永远排不空，我给单个请求加了 30 秒硬超时。

当收到 SIGTERM 时，应用先把 `draining=True`，`/readyz` 立刻返回 503，随后等待计数器归零或达到最大等待时间，再优雅关闭服务器。

为此我们还专门约定 `/readyz` 的返回体结构，把在途计数、排空标志和就绪原因一起暴露出来，这样不仅 Kubernetes 探针能判断状态，值班同学也能直接用 `curl` 看清到底是哪个依赖没就绪，而不必翻容器日志。

```json
{
  "status": "draining",
  "ready": false,
  "inflight": 17,
  "draining": true,
  "checks": {
    "db_pool": "ok",
    "redis": "ok",
    "warmup": "done"
  }
}
```

```python
import asyncio

class DrainMiddleware:
    def __init__(self, app, deadline=45.0):
        self.app, self.deadline, self.inflight = app, deadline, 0
        self.draining = False

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        if self.draining:
            await send({"type": "http.response.start", "status": 503})
            await send({"type": "http.response.body", "body": b"draining"})
            return
        self.inflight += 1
        try:
            await asyncio.wait_for(self.app(scope, receive, send), self.deadline)
        finally:
            self.inflight -= 1
```

### 4.2 ASGI 中间件与信号接管

uvicorn 本身支持 `--timeout-graceful-shutdown`，但它只负责停止接收新连接，不会把应用层的 `draining` 状态同步给 readiness 探针。

我通过 lifespan 获取中间件实例，并注册 `SIGTERM` 处理器。收到信号后依次执行：标记 draining、等待 in-flight 归零、关闭数据库连接池、关闭 Redis 连接、退出进程。

等待归零的逻辑单独封装成短方法，每 0.2 秒检查一次计数，既不会空转占满 CPU，也能在最长等待时间到达时及时返回失败，交给上层记录告警。

```python
async def wait_drained(self):
    self.draining = True
    end = time.monotonic() + self.deadline
    while self.inflight > 0 and time.monotonic() < end:
        await asyncio.sleep(0.2)
    return self.inflight == 0
```

每次排空都会把耗时与残余连接数打到日志里，方便每次发布后对比。我们线上 95 分位排空耗时稳定在 1.8 秒，剩下 4% 左右的长尾请求（导出报表、大分页查询）会接近 20 秒。

日志里还会同时打印当前槽位、Pod 名称和最后一次请求的 Trace-Id，这样即使某次切换出现零星 503，也能把请求和具体实例对应起来，快速判断问题出在网关权重还是应用排空。

如果排空超过 35 秒仍未归零，进程会记录一条 WARN 并主动断开剩余连接，避免拖过 `terminationGracePeriodSeconds` 导致被 SIGKILL 强杀。

之所以保留这 10 秒缓冲，是因为 `terminationGracePeriodSeconds` 到期后内核会直接发送 SIGKILL，连接来不及走正常四次挥手，客户端很可能看到 reset。给进程留出提前退场的余地，比卡着最后期限硬撑更安全。

## 五、网关与负载均衡层的摘流配合

### 5.1 Nginx 上游权重与摘流

Pod 层面排空只解决了容器生命周期，入口网关必须同步摘流。我们在 Nginx 层用 Lua 对上游做动态权重控制，通过共享字典维护节点状态，支持权重从 100 平滑降到 0。

切流时先执行 `dry` 标记，让节点在健康检查维度先失败，等连续 3 次失败（约 6 秒）后 Nginx 不再分配新请求，再把权重归零。

动态权重保存在 `lua_shared_dict` 中，网关管理接口只修改共享字典里的数值，不直接重载 Nginx 配置。这样既能做到秒级生效，又避免频繁 reload 导致工作进程抖动和长连接被意外切断。

```lua
local dict = ngx.shared.upstream_weights
local peer = ngx.var.upstream_addr or "unknown"
local dry = dict:get("dry:" .. peer)
local weight = dict:get("w:" .. peer) or 100
if dry == 1 then
    ngx.status = 503
    ngx.say("draining")
    return ngx.exit(503)
end
ngx.var.proxy_weight = tostring(weight)
```

```nginx
upstream fastapi_green {
    server 10.20.3.11:8000 max_fails=2 fail_timeout=3s;
    server 10.20.3.12:8000 max_fails=2 fail_timeout=3s;
    keepalive 64;
}
server {
    location /api/ {
        proxy_pass http://fastapi_green;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header X-Trace-Id $request_id;
        proxy_connect_timeout 2s;
        proxy_read_timeout 25s;
        proxy_send_timeout 10s;
        proxy_next_upstream error timeout http_502;
        proxy_next_upstream_tries 2;
    }
}
```

这里有两处容易踩坑。`proxy_http_version 1.1` 与 `Connection ""` 必须配合，否则 keepalive 不生效，每次请求都新建 TCP 连接，摘流时反而更容易出现连接重置。

另外 `proxy_next_upstream` 只在未向客户端发送响应头时生效。FastAPI 流式响应一旦开始输出 chunk，重试就无法挽回，所以流式接口要么设短超时，要么单独建一个 upstream。

### 5.2 长连接与连接池排空

长连接是两个方向的：一是客户端到网关，二是网关到后端。网关到后端由 Nginx keepalive 池管理，切换后残余空闲连接不会自行断开。

我的做法是在摘流脚本里分段关闭：先权重降 0，等 20 秒让活跃请求结束，再发 HUP 重载 Nginx 断掉旧 upstream 的所有空闲连接。这个 20 秒来自我们压测里后端最长尾耗时 18.4 秒。

客户端到网关的连接由 TCP keepalive 兜底。Linux 的 `tcp_keepalive_time` 默认 7200 秒，对蓝绿发布毫无意义；我把网关侧调整为 60 秒探测、15 秒重试、3 次失败断开。

```bash
#!/usr/bin/env bash
set -euo pipefail
OLD=$1   # 例如 blue
NEW=$2   # 例如 green
# 1. 新池预热并确认就绪
kubectl -n orders wait --for=condition=Ready pod -l slot=$NEW --timeout=120s
# 2. 网关先切 5% 灰度流量，观察 90 秒
curl -fsS -X POST http://gw-admin:8080/weights \
  -H 'Content-Type: application/json' \
  -d "{\"$NEW\":5,\"$OLD\":95}"
sleep 90
# 3. 灰度无异常，全量切换
curl -fsS -X POST http://gw-admin:8080/weights \
  -H 'Content-Type: application/json' \
  -d "{\"$NEW\":100,\"$OLD\":0}"
# 4. 等待在途请求排空后优雅下线旧池
sleep 20
kubectl -n orders scale deploy app-$OLD --replicas=0
```

## 六、监控指标与自动化回滚阈值

### 6.1 排空阶段核心观测指标

没有可观测性，蓝绿发布就只是“胆子大”。我在排空链路埋了 6 个必看指标：旧池在途请求数、readiness 置 false 到 TTL 摘除的时间差、502/504 率、上游连接错配数、排空耗时 P99、新旧版本接口耗时差。

其中“上游连接错配数”是我们自定义的指标：Nginx 侧统计请求仍指向旧 upstream 时后端返回连接关闭的次数，这个数只要大于 0，就说明平滑摘流还有缺口。

我用的判断标准是：切流窗口内 502 增量小于 0.05%，且排空耗时 P99 小于 15 秒，才算这次发布通过。

为了让指标能跨版本对比，每次发布都记录新池的版本号、变更提交和流量权重，再把这些标签打到大盘曲线上。一旦某次切换出现异常，可以立刻对齐当时的请求峰值与探针周期，避免事后猜参数。

### 6.2 自动回滚阈值与熔断

自动化回滚的关键是阈值要测出来，而不是拍出来。根据压测基线，新池 5 分钟内的 5xx 率超过 0.3%，或 P99 从 210ms 恶化到 420ms，或 healthcheck 失败节点数超过 2 个，满足任意一条即触发回切。

回切本身也走同一套流程，只不过方向相反。回切时把新池权重降到 0，把旧池权重恢复到 100，旧池若已缩容为 0 则先恢复副本并等待就绪。

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: bluegreen-drain-alerts
spec:
  groups:
    - name: fastapi-drain
      rules:
        - alert: HighDrainLatency
          expr: histogram_quantile(0.99,
            sum(rate(http_drain_seconds_bucket[5m])) by (le)) > 15
          for: 2m
          labels: { severity: warning }
        - alert: CutoverServerErrors
          expr: sum(rate(http_requests_total{status=~"5..",slot="green"}[2m]))
            / sum(rate(http_requests_total{slot="green"}[2m])) > 0.003
          for: 1m
          labels: { severity: critical }
```

回滚按钮不能只放在流水线里，还要有值班侧的一键回切入口。我们把回切封装成一个需要审批的脚本，执行前自动抓取当前新旧池流量、错误率、在途连接快照写入审计日志。

## 七、压测演练数据与参数调优结论

### 7.1 压测环境与流量模型

为了验证这套排空链路，我们在预发环境用 k6 打了 3 轮压测，持续 20 分钟，峰值 2,400 QPS，请求构成是 70% 查询（平均 35ms）、20% 写入（平均 85ms）、10% 大分页导出（平均 1.6s，P99 到 7s）。

每次压测期间执行 4 次蓝绿切换，分别在低峰、常态、峰值的 1.2 倍和 1.5 倍时触发，重点观察错误率和 P99 抖动。

压测脚本不只发请求，还会在切流时刻记录当前在途请求数，并在探针周期与 preStop 窗口内持续采集错误明细。下面这段 k6 脚本负责在压测过程中触发一次切换并标注阶段，方便把请求错误和发布动作在时间轴上对齐。

```javascript
import http from "k6/http";
import { sleep } from "k6";

export const options = {
  stages: [
    { duration: "2m", target: 800 },
    { duration: "10m", target: 2400 },
    { duration: "3m", target: 0 },
  ],
};

export default function () {
  const res = http.get("http://api.intra.local/api/orders?page=1");
  if (res.status >= 500) {
    console.warn(`cutover 5xx: ${res.status}`);
  }
  sleep(0.2);
}
```

第一轮我们用的是最初的配置，切流期间错误率 1.6%，P99 拉高到 2.8 秒；第三轮在全部改造完成后，错误率降到 0.02% 以下，P99 峰值 312ms。

### 7.2 参数对比与调优结论

调优前后最大变化来自三组参数：探针周期、preStop 时长与 Nginx keepalive 池关闭时机。下面这张表是我们线上和预发合并后的实测口径。

| 调优项 | 改造前 | 改造后 | 压测错误率 | 排空 P99 | 说明 |
|---|---|---|---|---|---|
| readiness 探测 | 10s×3 次 | 2s×2 次 | 1.6% → 0.02% | — | 摘流窗口缩短 22 秒 |
| preStop 时长 | 0s | 12s | — | — | 覆盖 iptables 传播 P99 |
| 进程排空超时 | 0s | 45s | 0.02% → 0.01% | 14.8s | 仅长尾导出受保护 |
| Nginx keepalive 关闭 | 不关闭 | 摘流后 20s 重载 | 0.01% → 0.00% | — | 清空残余空闲连接 |
| terminationGrace | 30s | 60s | — | — | 大于 preStop 加排空上限 |

调优后有一个反直觉的结论：单靠把 `terminationGracePeriodSeconds` 调大并不能减少错误，因为如果进程没有主动排空逻辑，SIGTERM 到达的那一刻该断的请求还是会断。

真正起作用的顺序是“探针摘就绪、网关摘流、进程 graceful shutdown、连接池清理”这四步，任何一步缺失都会在监控上留下痕迹。

压测还暴露了一个容易被忽略的细节：单次排空本身很快，但只要请求链路里串联了慢 SQL，单个长尾请求就会把整个 Pod 的退场时间拖到十几秒。因此我们在发布前会先检查慢查询与导出任务队列，并把大分页接口单独限流，避免蓝绿切换恰好撞上长任务高峰。

## 八、高频坑与上线检查清单

### 8.1 六个高频踩坑清单

| 编号 | 坑描述 | 典型表现 | 正确做法 |
|---|---|---|---|
| 1 | 用 liveness 兼做 readiness | 新 Pod 预热期反复重启 | 三探针分离，启动期用 startupProbe |
| 2 | preStop 超过 gracePeriod | 进程收不到 SIGTERM | preStop 加排空上限小于 gracePeriod |
| 3 | 只改 K8s Service 不摘网关 | 切流时仍命中旧 Pod | 先网关权重归零再删端点 |
| 4 | 忽略 Nginx keepalive 残余连接 | 切流后间歇连接重置 | 摘流后延迟重载清空连接池 |
| 5 | 进程内无在途计数 | SIGTERM 直接中断异步任务 | ASGI 中间件计数加超时兜底 |
| 6 | 无基线就设回滚阈值 | 误回滚或回滚太慢 | 压测先测出 P99 与 5xx 基线 |

### 8.2 上线前检查清单

- [ ] `/readyz` 在 draining 时返回 503，且探针 period ≤ 3s、failureThreshold ≤ 2。
- [ ] `preStop sleep` 覆盖本集群 iptables 或 ipvs 规则同步 P99。
- [ ] `terminationGracePeriodSeconds` 大于 preStop 加进程最大排空耗时。
- [ ] Nginx 侧配置 `proxy_http_version 1.1`、`Connection ""` 与 `proxy_next_upstream`。
- [ ] 排空脚本按“灰度 5% → 观察 90s → 全量 → 排空旧池”执行，任一步失败可回退。
- [ ] 监控面板包含在途请求数、排空耗时 P99、5xx 增量、连接错配数四项。
- [ ] 压测至少覆盖 1.2 倍峰值期间做蓝绿切换，并记录错误率与 P99 基线。

这套链路跑通以后，同样的蓝绿切换从原来每次提心吊胆，变成了流水线里的一次常规动作。真正让人安心的不是“切换快”，而是每一个时间窗口都有明确的上限和观测手段。

复盘这套方案时，我最想提醒团队的一点是：蓝绿发布不是改一次 Service 选择器就结束，它同时涉及容器生命周期、探针周期、网关连接池和客户端重试策略。只有把这些环节的默认值逐个对齐到同一张时间表上，零停机才不会停留在演示环境里。
