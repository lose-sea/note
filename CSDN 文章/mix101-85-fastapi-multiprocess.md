# FastAPI 多进程部署与优雅退出实战

> 凌晨两点被报警叫醒：P99 从 180ms 飙到 4.2 秒，超时率 11%，可 CPU 只有 35%。查到最后，是一个同步的图片解码接口把事件循环堵死了。
>
> 单进程的 FastAPI 写得再漂亮也顶不住这种堵点；而直接堆进程数，又会撞上内存翻倍、滚动发布掉请求、SIGTERM 被硬杀这连环三坑。下面是我们把它拆成多进程、再把退出链路真正做对的完整记录。

## 一、单进程被打满的真实瓶颈

### 1.1 从一次抖动说起

服务跑在一台 4 核 8G 的机器上，`uvicorn main:app` 单进程，平时 QPS 260，P99 稳定在 180ms 左右，从监控上看相当健康。

出事那天市场推了一波流量，QPS 只涨到 310，延迟直接崩了：P99 冲到 4.2 秒，超时率 11%，但 CPU 曲线一直压在 35% 不动。

"资源没满、延迟崩了"这个组合基本只有一个解释——有同步阻塞把事件循环卡住了，协程全在排队，而不是机器算力不够。

更麻烦的是报警来得太晚：第一波超时被客户端重试吃掉了，用户看到的是页面一直转圈，而不是明确的报错。这类延迟型故障比直接 5xx 更难被发现，因为所有依赖方都在替你兜底。

### 1.2 阻塞调用拖垮事件循环

定位手段很土但有效：给每个路由加耗时打点，按 P99 排序看前五名。

第一名是 `POST /v1/thumb`，里面用 PIL 同步解码 2MB 的 JPEG，单次 320～600ms。这个调用发生在协程里，等于把整个 worker 焊死半秒。

半秒之内这台 worker 一个请求都接不了，QPS 310 的负载在队列里越堆越长，P99 自然就炸了。

结论当时就明确了：这类 CPU 型阻塞必须扔到进程外或线程外，纯粹调大 worker 数只是把它摊薄，并不解决。

我们后来确实试过折中：把解码丢进 `run_in_threadpool`，P99 立刻回到 210ms。但线程池默认只有 40 个槽位，突发流量下同样会排队，最后还是拆成了独立服务。

### 1.3 何时该切多进程

不是所有慢接口都值得上多进程，我按三条线判断，中两条就动手：

- 单请求里存在 50ms 以上的同步 CPU 计算，且找不到可替换的异步库；
- 单机 CPU 利用率长期低于 50%，但延迟已经顶到 SLA 边缘；
- 有第三方 SDK 强制同步、又持有 GIL（重计算类），线程池救不回来。

反过来说，如果瓶颈是数据库慢查询或者外部 HTTP 超时，加进程只会让连接数一起翻倍，把下游先打挂。

这也是我们当时先改接口、后调进程数的原因：顺序错了，压测数据全是假的。

## 二、多进程部署的组合选型

### 2.1 两类 worker 的差别

FastAPI 官方推荐 Gunicorn 当 master、UvicornWorker 当 worker，这个组合不是随手配的。

Gunicorn 强在进程管理：信号转发、卡死看门狗、worker 崩溃自动重建、平滑重启，这些是它十几年打磨出来的部分。

UvicornWorker 才真正懂 ASGI 协议和 lifespan 事件，纯 sync worker 跑 FastAPI 会直接丢掉启动和收尾逻辑。

还有个细节常被忽略：UvicornWorker 下的 `--threads` 参数几乎没用，因为每个 worker 本来就独占一个进程。想靠它提并发的人，往往会发现压测数字纹丝不动。

如果改用 `uvicorn --workers N`，那是 Uvicorn 自己 fork，进程管理能力和信号语义都弱一档，出问题时日志也更碎更难追。

### 2.2 最小可用启动命令

最小可用不等于能上线。下面这条是我们在生产跑了半年、改过十几版的命令：

```bash
# 4 核 8G 机器，生产实际使用
gunicorn main:app \
  --worker-class uvicorn.workers.UvicornWorker \
  --workers 6 \
  --bind 0.0.0.0:8000 \
  --timeout 90 \
  --graceful-timeout 30 \
  --keep-alive 15 \
  --max-requests 20000 \
  --max-requests-jitter 2000 \
  --access-logfile - \
  --error-logfile - \
  --forwarded-allow-ips='*'
```

几个参数都不是随便填的：`--timeout 90` 必须大于最慢接口的 P99，否则看门狗会误杀正常请求；`--graceful-timeout 30` 决定老进程最多能拖多久才被强杀。

`--max-requests` 是那种"平时看不见、出事才发现没有就完蛋"的参数，后面单独讲。

表里我特别想强调 `--keep-alive`：默认 2 秒对我们的长连接客户端太短，压测时能看到大量 TIME_WAIT。改成 15 秒后握手次数掉了约七成，单机 QPS 上限跟着抬了一截。

### 2.3 关键参数逐个拆解

参数用一张表说比堆一段话清楚：

| 参数 | 我们的值 | 作用 | 填错的后果 |
|---|---|---|---|
| `--workers` | 6 | 并发进程数 | 过大 OOM，过小排队 |
| `--worker-class` | UvicornWorker | ASGI 与 lifespan 支持 | 换 sync 直接丢收尾逻辑 |
| `--timeout` | 90 | worker 卡死看门狗 | 小于慢接口会误杀 |
| `--graceful-timeout` | 30 | SIGTERM 后等待窗口 | 过长则发布变得很慢 |
| `--max-requests` | 20000 | 定期重建 worker | 不设则内存只涨不降 |
| `--keep-alive` | 15 | 长连接复用 | 太小导致频繁握手 |

请求在进程模型里的走向大致是这样，注意 master 只负责管理，不参与处理：

```mermaid
flowchart TD
    C["客户端"] --> N["Nginx / Ingress"]
    N --> W1["worker-1 uvicorn"]
    N --> W2["worker-2 uvicorn"]
    N --> W3["worker-3 uvicorn"]
    M["gunicorn master"] -->|"fork + 监控"| W1
    M -->|"fork + 监控"| W2
    M -->|"fork + 监控"| W3
    M -->|"SIGTERM 逐级转发"| W2
    W2 -->|"readiness 503 摘流"| N
```

看清这张图就明白一件事：master 挂掉等于整台机器没服务，所以它必须足够"轻"，不要在 master 里做任何业务初始化。

## 三、worker 数量与内存的平衡

### 3.1 用公式先定上限

网上流传的 `2 * CPU + 1` 是给同步阻塞型服务的经验值，FastAPI 这种异步框架照抄会开出太多进程。

我的做法是两条约束同时算、取最小值：CPU 侧按 IO 密集型给 `2 * core + 1`，内存侧按 `(总内存 - 预留) / 单进程 RSS`。

```python
import os

def plan_workers(cpu: int, mem_mb: int, rss_mb: int = 1200,
                 reserve_mb: int = 512) -> dict:
    by_cpu = cpu * 2 + 1
    by_mem = (mem_mb - reserve_mb) // rss_mb
    return {
        "workers": max(1, min(by_cpu, int(by_mem))),
        "by_cpu": by_cpu,
        "by_mem": by_mem,
    }

cpu = os.cpu_count() or 2
print(plan_workers(cpu=cpu, mem_mb=8192))
# {'workers': 6, 'by_cpu': 9, 'by_mem': 6}
```

4 核 8G、单进程 RSS 1.2G 的机器算出来是 6 个，而不是 9 个——内存才是这类服务的真实天花板。

这个函数后来被我们放进 CI，每次改依赖、模型或缓存策略都会重跑一遍，避免有人默默把 RSS 抬高。

### 3.2 实测内存而不是猜

RSS 必须压测后实测。我们的服务冷启动 210MB，跑满 200 QPS 后稳定在 1.1～1.3G，因为每个 worker 都会缓存模型权重和连接池。

下表是同一份代码、同一台 8G 机器，跑满 30 分钟后的实测数据：

| worker 数 | 单进程 RSS | 总 RSS | P99 | 结论 |
|---|---|---|---|---|
| 2 | 1.05G | 2.1G | 620ms | 并发不够，排队 |
| 4 | 1.15G | 4.6G | 210ms | 稳定可用 |
| 6 | 1.28G | 7.7G | 190ms | 已贴近上限 |
| 8 | 1.30G | 10.4G | — | OOMKilled 重启 |

6 个是这台机器的拐点。再往上不是"更快"，只是把 OOM 提前了两天。

顺带一提，8 个的那一列 P99 写"—"不是我们偷懒，是它根本没跑到采样结束就被内核杀了。

再分享一个排查技巧：`ps -o rss= -p <pid>` 只看单个进程不够，要按 worker 分组看最大值与最小值。如果某个 worker 比同伴高出 30%，基本可以判定它接了长任务，或者存在请求级别的内存泄漏。

### 3.3 水位与进程回收

即使 worker 数固定，单进程内存也会缓慢爬升：连接池碎片、日志缓冲、第三方库的内部缓存。

`--max-requests 20000 --max-requests-jitter 2000` 让每个 worker 处理完两万请求后自行退出，由 master 重新拉起，等价于一次温和的滚动重启。

jitter 必须加。不加的话所有 worker 会在同一时刻集体退出，流量瞬间打到零个可用进程，比内存泄漏更致命。

我们线上还把 `max-requests` 调过一次：从 50000 降到 20000，是因为发现老 worker 的 P99 比新 worker 高 40ms 左右，属于典型的碎片化衰减。

回收也有副作用：新 worker 的第一个请求会明显偏慢，连接池和缓存全是冷的。所以 jitter 控制在 2000 左右，让同一分钟里最多重建一两个进程，避免出现"整机都是冷 worker"的时段。

## 四、优雅停机的信号处理链路

### 4.1 信号的传递顺序

k8s 或 systemd 发 SIGTERM 给 Gunicorn master，master 再逐个转发给 worker，这一步是很多人排障时的盲区。

worker 收到信号后，UvicornWorker 会停止 accept 新连接，等待在途请求结束，最后执行 lifespan 的收尾代码。

顺序很重要：先拒绝新请求，再等在途请求，最后释放资源。顺序错一步，就会出现 502，或者连接池被提前关掉导致在途请求全失败。

我们最早就是把 `pool.close()` 写在了 `yield` 之后的第一行，结果每次发布都有几十条 `connection closed` 报错。

另一个盲区是容器里的 1 号进程问题：如果 Gunicorn 不是 PID 1，中间还套了一层 shell，SIGTERM 可能只发给了 shell，进程树里的 worker 收不到，k8s 到点就直接 SIGKILL。用 `exec` 启动是最省事的解法。

### 4.2 在生命周期里收尾

lifespan 是唯一能保证"进程还活着、但已经不接新流量"时执行的地方，收尾逻辑都该塞在这里：

```python
import asyncio
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.draining = False
    app.state.pool = await create_pool(min_size=5, max_size=20)
    yield
    app.state.draining = True      # readiness 立刻 503
    await asyncio.sleep(5)         # 等上游摘流
    await app.state.pool.close()   # 关连接池
    await flush_traces(timeout=3)

app = FastAPI(lifespan=lifespan)
```

里面那个 `await asyncio.sleep(5)` 不是凑数，是给上游负载均衡摘流留的窗口，下一章会展开讲。

注意 `create_pool` 放在 `yield` 之前：如果放在模块顶层，import 时就会建连接，测试和多进程 fork 都会被坑。

正常停机的日志应该长这样，四行之内走完；如果卡在第两行超过三十秒，就是收尾代码里有阻塞调用：

### 4.3 超时预算怎么给

超时要一层套一层，并且外层必须大于内层，否则父级先杀，子级根本来不及收尾。

一次完整停机预算大致是：readiness 摘流 5s + 在途请求最长 30s + 收尾 5s ≈ 40s。

所以 `terminationGracePeriodSeconds` 我们给 45，`graceful-timeout` 给 30，总共留 15 秒余量兜住调度抖动。

```text
[INFO] worker-3  Shutting down
[INFO] worker-3  Waiting for connections to close. (1 still open)
[INFO] worker-3  Connection closed after 0.42s
[INFO] worker-3  Finished server process [14211]
[INFO] master    Booting worker with pid: 14390
```

任何一层给成"刚好等于"，线上一定会偶发硬杀；而被硬杀的进程不会给你留下任何日志，只能靠内核的 OOM 记录去倒推。

## 五、就绪探针与摘流的配合

### 5.1 摘流为何早于停机

k8s 删除 Pod 时是并行做的：一边发 SIGTERM，一边从 Endpoints 里摘除。这两件事没有先后保证。

如果进程收到 SIGTERM 就立刻退出，而 kube-proxy 的转发规则还没更新，就会有几百毫秒的请求打到一个已经死掉的 Pod 上。

这就是滚动发布时那 0.3% 的 502 的来源，也是最容易被"重试"掩盖过去的隐患。

正确做法是让进程"赖着不死"一小会儿，把摘流时间等差出来——这就是前面那个 sleep 的全部意义。

我们为此做过对照实验：去掉 5 秒等待的版本，发布期间 502 稳定在 0.25%～0.4%；加上之后降到 0.02%，落在重试能完全吸收的范围内。一个 sleep 换来两个数量级，很划算。

### 5.2 探针参数怎么配

readiness 和 liveness 的职责必须分开，混用是事故高发区：

| 探针 | 检查内容 | 失败后果 | 我们的参数 |
|---|---|---|---|
| readiness | 能否接新流量 | 从 Endpoints 摘除 | 5s 间隔，2 次失败 |
| liveness | 进程本身是否活着 | 重启容器 | 10s 间隔，3 次失败 |
| startup | 首次启动是否完成 | 暂缓其他探针 | 5s 间隔，12 次失败 |

readiness 的检查里一定要带上 `app.state.draining` 标志，进入排空状态立即返回 503，不要等请求超时。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 6
  strategy:
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: api
          readinessProbe:
            httpGet: { path: /readyz, port: 8000 }
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet: { path: /healthz, port: 8000 }
            periodSeconds: 10
            failureThreshold: 3
```

### 5.3 假就绪与预热期

最常见的假就绪：进程已经能返回 200，但连接池还没建好，第一个真实请求进来就是 800ms。

我在 `/readyz` 里加了一条硬条件：连接池 `size >= 5` 且模型加载完成，才返回 200，否则一律 503。

预热宽限靠 `startupProbe` 和 `initialDelaySeconds` 一起兜，别只指望后者——它是固定时长，而启动时间会随镜像变大而变长。

nginx 侧也要配合，否则 upstream 会把请求持续打到正在退出的实例：

```nginx
upstream fastapi_backend {
    server 10.0.3.11:8000 max_fails=2 fail_timeout=10s;
    server 10.0.3.12:8000 max_fails=2 fail_timeout=10s;
    keepalive 64;
}

server {
    listen 80;
    location / {
        proxy_pass http://fastapi_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_read_timeout 75s;
        proxy_next_upstream error timeout http_502;
    }
}
```

`proxy_read_timeout` 给 75s 是有讲究的：它必须大于 Gunicorn 的 `--timeout 90` 减去余量，否则 nginx 先断，后端还在算，白烧 CPU。

## 六、滚动发布的时序与观测

### 6.1 一次发布的时间线

一次健康的多进程滚动发布，应该是这个节奏：

1. 新 Pod 启动，readiness 通过（约 8～12s，取决于模型加载）；
2. 摘掉一个老 Pod 的 Endpoints，同时给它发 SIGTERM；
3. 老 Pod 等满 5s 摘流窗口，处理完在途请求后退出；
4. 重复直到全部替换完成。

6 副本、`maxSurge=1` 的情况下总时长约 2 分钟，这段时间内可用副本数不能低于 5。

如果某次发布超过了 4 分钟，通常不是集群慢，而是 readiness 一直不通过，或者老进程没退干净。

时间线里第 3 步最容易被误解：老 Pod 不是"等满 5 秒就走"，而是"至少等 5 秒，同时等在途请求结束"。这两者区别很大，长任务场景下前者会直接掐断请求。

### 6.2 两个副本参数取舍

`maxSurge` 和 `maxUnavailable` 是一对必须一起看的参数，单独调一个经常出反效果：

| 组合 | 资源峰值 | 发布耗时 | 适用场景 |
|---|---|---|---|
| surge=1, unavail=0 | +1 副本 | 最长 | 数据库敏感型 |
| surge=2, unavail=0 | +2 副本 | 中等 | 一般在线服务 |
| surge=1, unavail=1 | 不增加 | 最短 | 内存紧张的批处理 |

我们的 API 服务用 `surge=1, unavail=0`，代价是发布慢一点，换来全程 6 个可用副本，对 SLA 更友好。

只有在集群资源真的吃紧、且下游能扛住瞬时容量下降时，才考虑 `unavail=1`。

### 6.3 错误率与延迟观测

发布期间只看 Pod 状态是不够的，必须盯三个指标，并且提前设好阈值：

- 5xx 比例：超过 0.1% 立即回滚，不要犹豫；
- P99 延迟：新旧版本混合期正常上浮 15%～30%，超过 50% 说明新版本有问题；
- 连接池 active 数：老进程退出后应回落到基线，不回落就是泄漏。

```sql
-- 连接池是否泄漏：连续采样 active 数
SELECT date_trunc('minute', ts) AS minute,
       max(active)  AS peak_active,
       avg(active)::numeric(10,1) AS avg_active
FROM pool_metrics
WHERE ts > now() - interval '30 minutes'
GROUP BY 1
ORDER BY 1 DESC
LIMIT 10;
```

这条 SQL 我们挂在 Grafana 上做成面板，发布时值班的人只要看这一张图，比翻日志快得多。

三个指标里最容易漏的是第三个。老进程退出后连接池 active 数应该在 30 秒内回落到基线；如果它一直悬在高位，说明有连接在 lifespan 之外被创建，收尾代码根本没管到。

## 七、六个高频坑的完整复盘

### 7.1 前三个坑与代价

下面这几个都是真实踩过的，按踩坑频率从高到低排：

| 坑 | 现象 | 根因 | 处置 |
|---|---|---|---|
| worker 数照抄 2N+1 | 上线即 OOM | 忽略单进程 RSS | 用内存公式取最小值 |
| 没设 max-requests | 三天后内存翻倍 | 缓存与碎片累积 | 20000 + 2000 jitter |
| SIGTERM 立刻退出 | 发布时 0.3% 502 | 摘流与停机并行 | 停机前 sleep 5s |

第一个坑最贵：我们第一次扩容把 4 核机器的 worker 设成 9，压测还没跑完就被 OOMKilled 了三次。

那时候还怀疑是代码有内存泄漏，查了两天才发现是进程数除以了错误的分母。

### 7.2 后三个坑的细节

后三个偏细节，但每一个都能让发布直接翻车：

| 坑 | 现象 | 根因 | 处置 |
|---|---|---|---|
| liveness 查业务逻辑 | 上游抖动导致全量重启 | 探针职责混淆 | 只查进程存活 |
| graceful 等于 timeout | 偶发硬杀无日志 | 预算没有层叠 | 外层留 15s 余量 |
| 循环里用同步客户端 | 单进程延迟突刺 | 阻塞事件循环 | 改异步或丢线程池 |

最后一条正是这次故障的源头，也是最容易被"多进程"掩盖的一条——加进程只是把它摊薄，从来没消除。

探针那一条还有个变体：把 liveness 的 `failureThreshold` 设成 1。上游抖动两秒，整批 Pod 同时被重启，杀伤力比故障本身还大。

所以我们后来定了一条规矩：任何 PR 里出现同步 HTTP 或同步 IO 调用，必须附线程池或异步改造说明。

## 八、上线前的完整检查清单

### 8.1 配置项的逐条核验

发布窗口前，我会对着下面这张表逐项打勾，缺一项就不发：

| 项 | 标准值 | 检查方式 |
|---|---|---|
| worker 数 | 内存与 CPU 公式取小 | 压测后实测 RSS |
| timeout | 大于最慢接口 P99 的两倍 | 慢接口排行 |
| graceful-timeout | 30s | 配置文件 |
| terminationGracePeriod | 45s | Deployment 定义 |
| readiness 摘流窗口 | 不小于 5s | lifespan 里的 sleep |
| max-requests | 20000 带 jitter | 启动命令 |

### 8.2 观测项与压测方法

- 压测必须覆盖"发布中"这个状态，只压稳态等于没压；
- 每次发布先用 `--only` 灰度一个实例，观察 10 分钟再全量；
- 保留前一版本的镜像 tag，回滚时间控制在 90 秒以内。

灰度那一步要给明确的观察项，我一般看三样：新实例的 P99 是否与老实例持平、错误日志里有没有出现新的异常类型、连接池增长曲线是否与老版本一致。三项都对得上，才放全量。

再给一个 worker 自检脚本，挂到 cron 里每 5 分钟跑一次，比事后看监控强得多：

```python
import os, psutil, logging

def watch_rss(tag: str) -> float:
    rss = psutil.Process(os.getpid()).memory_info().rss / 1048576
    logging.info("worker_rss", extra={"tag": tag, "rss": round(rss, 1)})
    return rss

# 到达 max-requests 之前，若 RSS 已超阈值则主动退出
if watch_rss("pre_exit") > 1400:
    logging.warning("rss_over_limit, exit for master rebuild")
    os._exit(0)
```

配套的发布脚本长这样，肉眼看得到每一步在做什么是很重要的：

```bash
#!/usr/bin/env bash
set -euo pipefail
OLD_PID=$(cat /run/api.pid)
kill -TERM "$OLD_PID"                 # 老进程开始摘流
for i in $(seq 1 30); do              # 最多等 30s
  curl -fsS http://127.0.0.1:8001/readyz && break
  sleep 1
done
gunicorn -c gunicorn.conf.py main:app &
echo $! > /run/api.pid
```

最后提醒一句：多进程和优雅退出都不是"配一次就完事"的东西，模型变了、依赖换了、机器规格改了，worker 数和超时预算都得重算一遍。

把它写进检查清单，比记在某个人的脑子里可靠得多。

我们现在的做法是：每次发布后留十分钟复盘，把当次踩到的坑追加进第七节那张表。半年下来它救过我们三次。
