# FastAPI Uvicorn 与 uvloop 调优实战：并发上限、积压队列与超时

> 大促压测当天，网关把 QPS 从 1,800 推到 4,200 后，服务 CPU 只用了 35%，但上游 499 和 504 却同时冲到 12%，客户端日志满屏 `ConnectionResetError`。
> 排查后才发现，瓶颈根本不在业务逻辑，而是监听队列被写满、uvloop 事件循环被同步调用卡死、全链路超时预算完全倒挂。
> 下面完整复盘我在 16C32G 容器集群上，从内核参数、进程模型到客户端连接池的一套 FastAPI 调优方案。

## 一、故障现场与并发瓶颈定位

那晚服务跑的是 FastAPI 加 Uvicorn 单进程模式，`workers=1`，容器分到 4 核 CPU 和 8GB 内存。平时 QPS 稳定在 1,500 左右，接口 P99 只有 45 毫秒，大家一直觉得异步框架扛压很轻松。

压测开始两分钟后，监控盘突然炸了：服务侧平均响应时间从 50 毫秒飙升到 3.8 秒，应用 CPU 却掉到 20% 以下，像是彻底躺平。网关侧大量请求在 3 秒就主动断开，Python 进程日志里却几乎看不到业务报错。

我第一时间连上容器抓现场，先用 `ss -lnt` 看了监听套接字，发现 8000 端口 `Send-Q=2048`、`Recv-Q` 持续顶满 2,048。这说明连接已经进到了内核 accept 队列，但进程根本来不及把连接取出来处理。

### 1.1 故障现场与指标异动

进一步拆解发现，有两个业务接口偷偷在协程里直接调用了同步 ORM 和同步 Redis 客户端。平时并发低，每次查询 10 到 20 毫秒，抖动被掩盖；一旦并发升到 400，事件循环线程被同步 IO 反复卡住。

每个卡顿周期里，uvloop 无法继续监听套接字读事件，新连接堆积在内核队列，老连接超时关闭。客户端看到的现象就是连接超时与重置，而业务日志里只有零星几条慢查询提示。

### 1.2 三类瓶颈区分方法

排查异步服务并发问题，我习惯按“内核监听层、事件循环层、下游依赖层”三层逐个排除，而不是一上来就盲目加 worker 进程数。

先看 `Recv-Q` 是否长期接近 `backlog`，再抓事件循环延迟指标或 `py-spy` 火焰图看是否有同步阻塞，最后核对数据库与第三方接口的连接池等待时间。只有定位清楚卡在哪一层，调参才不会白忙。

```mermaid
flowchart TD
    A["客户端发起请求"] --> B["Nginx / Ingress 网关"]
    B --> C["内核 SYN 队列"]
    C --> D["Accept 监听队列 backlog"]
    D --> E["Uvicorn 多 Worker uvloop"]
    E --> F{"是否同步阻塞调用"}
    F -- "是" --> G["事件循环停滞 请求排队超时"]
    F -- "否" --> H["异步连接池 httpx / asyncpg"]
    E --> I["线程池 run_in_threadpool"]
    I --> H
    H --> J["下游 MySQL / Redis / 第三方 API"]
```

## 二、进程模型选择与监听队列积压

定位出事件循环阻塞后，我仍然同步调整了进程模型。很多团队迷信“异步框架单进程就能打满多核”，但在 Python 里全局解释器锁依然存在，单进程无法利用多核 CPU。

在 4 核容器里，我最终采用 `workers=4`，每个进程绑定一个独立的 uvloop 事件循环。实测单进程极限 QPS 约 1,900，四进程均匀分摊后压测 QPS 达到 7,600，P99 回落到 68 毫秒，CPU 利用率稳定在 62%。

### 2.1 单进程与多进程取舍

选择 worker 数量不能拍脑袋填 CPU 核数乘二。内存占用、数据库连接池总连接数和容器内存限制必须一起算：每个 worker 若各自建立 20 条数据库连接，4 个 worker 就是 80 条。

我一般优先按容器 CPU 核数配置 `workers`，并给每个 worker 预留 250MB 到 400MB 的常驻内存余量。如果业务有较重 CPU 计算，再拆到独立任务队列，绝不在主请求协程里硬算。

### 2.2 监听队列排障实操

排查队列积压时，光看容器内的 `ss` 还不够，要同时看宿主机内核参数与 Uvicorn 启动参数。Uvicorn 默认 `backlog=2048`，但如果宿主机 `net.core.somaxconn` 只有 128，实际生效值会被内核截断成 128。

我们在第一轮压测里就踩过这个坑：代码里把 `backlog` 改成 2048，可宿主机没调 `somaxconn`，压测一冲就丢包。把内核参数提到 4096 并重启服务后，突发 5,000 并发建连丢包率从 3.8% 降到了 0.02%。

| 部署模式 | 并发吞吐表现 | 内存开销 | 适用场景 | 我的落地结论 |
| --- | --- | --- | --- | --- |
| 单 Worker + uvloop | 约 1,900 QPS | 低，约 320MB | 开发联调、低流量定时任务 | 禁止直接上大促生产 |
| 多 Worker + uvloop | 约 7,600 QPS，P99 68ms | 中，约 1.4GB | 标准 API 网关与业务接口 | 生产首选，按核数配置 |
| Gunicorn 管理 Uvicorn | 约 7,200 QPS | 较高，管理进程吃内存 | 老旧运维体系需平滑兼容 | 新项目直接用 Uvicorn 多进程 |
| K8s HPA 水平扩容 | 随副本线性扩展 | 取决于副本数 | 流量波峰明显且无状态 | 与多 Worker 结合使用 |

```bash
# 1. 检查内核连接队列上限与监听积压
sysctl net.core.somaxconn net.ipv4.tcp_max_syn_backlog
ss -lntp 'sport = :8000'

# 2. 调整宿主机内核参数（写入 /etc/sysctl.d/99-fastapi.conf）
echo "net.core.somaxconn = 4096" >> /etc/sysctl.d/99-fastapi.conf
echo "net.ipv4.tcp_max_syn_backlog = 4096" >> /etc/sysctl.d/99-fastapi.conf
echo "net.ipv4.tcp_tw_reuse = 1" >> /etc/sysctl.d/99-fastapi.conf
sysctl -p /etc/sysctl.d/99-fastapi.conf

# 3. 压测期间持续采样 Recv-Q 是否逼近 Send-Q
watch -n 1 "ss -lnt 'sport = :8000' | awk 'NR==1 || NR==2 {print}'"
```

## 三、uvloop 事件循环与并发配比

Uvicorn 标准模式默认使用 asyncio 自带的 selector 事件循环，而安装 `uvloop` 后，Uvicorn 会自动切换到底层基于 libuv 的实现，不需要额外写 `uvicorn.run(..., loop="uvloop")` 也能生效。

不过很多教程把 uvloop 神化成“性能翻倍神器”，其实它的收益取决于 IO 密度。在高并发短连接场景下，uvloop 的吞吐提升大约 15% 到 25%，但绝对不会替你把同步阻塞代码变异步。

### 3.1 事件循环加速边界

我们对比压测过 2,000 并发短请求接口：纯 asyncio 循环下 P99 为 96 毫秒，开启 uvloop 后降到 74 毫秒，CPU 系统调用开销下降约 18%。但如果代码里混入 `time.sleep(0.05)` 或同步 `requests.get`，uvloop 反而会因为单循环更重而把延迟抖动放大。

所以启用 uvloop 的前提是先把阻塞点清干净。我们在 CI 里加入了 `PYTHONASYNCIODEBUG=1` 开关和慢回调检测，只要事件循环单次调用超过 80 毫秒，就在测试阶段直接报警。

实际落地时，除了把同步库换成异步驱动，还要关注 `httptools` 与系统层面的配合。Uvicorn 默认的 h11 解析器在纯 Python 层做状态机解析，高并发短报文下解析开销占比不低；切换到 C 扩展实现的 `httptools` 后，HTTP 头部解析的 CPU 占用能再降一成左右。

### 3.2 同步阻塞排查手段

定位阻塞最直接的办法是在压测容器里挂 `py-spy`，执行 `py-spy top --pid <pid>` 查看主线程热点栈。当时 15 秒抓样就抓到了 `pymysql` 和 `redis-py` 同步 socket 读了整整 38% 的采样。

随后我把这两处改成 `asyncpg` 与 `redis.asyncio`，确实无法异步化的老 SDK 则丢进 FastAPI 自带的 `run_in_threadpool`，并单独限制线程池并发，避免打满默认的 40 个线程。

改完驱动并不代表万事大吉。线程池里的遗留 SDK 仍有并发积压风险，我单独配置了受控执行器和总信号量，把同时进入同步 SDK 的协程上限压在十二个，超时直接抛出降级响应。每次代码合并前还会跑一轮十分钟长稳压测，专门比对事件循环延迟曲线，避免新同事无意引入阻塞调用又把整条链路拖慢。

```python
import os
import uvicorn
from fastapi import FastAPI

app = FastAPI(title="order-api", docs_url=None, redoc_url=None)

if __name__ == "__main__":
    # 生产环境推荐由 CLI 传入 workers，关闭 reload 与 access log 降开销
    uvicorn.run(
        "app.main:app",
        host="0.0.0.0",
        port=8000,
        workers=int(os.getenv("UVICORN_WORKERS", "4")),
        loop="uvloop",
        http="httptools",
        backlog=4096,
        limit_concurrency=1200,
        timeout_keep_alive=15,
        timeout_graceful_shutdown=25,
        proxy_headers=True,
        forwarded_allow_ips="10.0.0.0/8",
        log_level="warning",
    )
```

## 四、内核队列积压与监听参数调优

除了 `somaxconn` 和 Uvicorn 的 `backlog`，中间网关的 keepalive 参数也直接影响连接复用率。我们发现 Nginx 上游 keepalive 超时设成 60 秒，而后端 Uvicorn `timeout_keep_alive` 只有 5 秒，结果后端刚关连接，Nginx 又往同一连接发请求，瞬间爆出一片 502。

排查日志时可以看到大量 `Invalid HTTP request received` 和连接复用竞争错误。把网关 keepalive 超时压到小于后端回收时间，比如后端 `timeout_keep_alive=15`，网关设 `10s`，这类竞态错误立刻归零。

### 4.1 内核半连接队列调优

突发流量下 SYN 包会先进入半连接队列 `tcp_max_syn_backlog`。Linux 对半连接队列溢出默认是静默丢弃并重传，延迟往往直接超过客户端 3 秒超时。

我将 `net.ipv4.tcp_max_syn_backlog` 调至 4096，同时确认 `tcp_syncookies=1` 保持开启，作为队列打满时的最后兜底。SSD 压测机同时调高了本地临时端口范围，防止客户端侧报错。

### 4.2 容器积压与限流配合

容器部署时曾遇到另一个诡异现象：`Send-Q` 明明有 4,096，但 `Recv-Q` 只有几十，业务却依然偶发超时。抓包后确认是四个 worker 之间争抢接收新连接，某段时间单个 worker 卡在 GC，其他三个 worker 空闲却接不到任务。

我们最终给每个容器设置了 `limit_concurrency=1200`，超过上限由 Uvicorn 直接返回 503，而不是无限排队把内存吃光。配合网关层的令牌桶限流，队列长度始终控制在 300 以内。

```text
# 调优前：压测 QPS 4200 时的实时现场
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 2048   2048   0.0.0.0:8000      0.0.0.0:*
INFO: 192.168.12.44:51822 - "POST /orders/submit HTTP/1.1" 200 128B
WARNING: Invalid HTTP request received.
ERROR: connection_reset peer=10.20.3.18:49210 (client disconnected while queuing)

# 调优后：内核 backlog 4096 + workers 4 + uvloop + limit_concurrency 1200
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      4096   0.0.0.0:8000      0.0.0.0:*
INFO: avg loop lag=3.2ms max=18.4ms p99=68ms drop_rate=0.02%
```

## 五、全链路超时分层与优雅退出控制

高并发系统里最怕的不是慢，而是超时配置倒挂。当时客户端设置了 3 秒超时，Nginx 代理超时 5 秒，FastAPI 查下游数据库超时 10 秒，结果客户端早断开了，后端还在继续跑重查询，把数据库连接池全占死。

调优后我坚持“越靠外超时越短，越靠内超时略长但留出收尾空间”的预算原则。一旦上游已放弃，内部请求应在几百毫秒内感知取消并释放连接池资源。

### 5.1 全链路超时预算表

在订单提交链路上，我按总预算 2.8 秒倒推各跳耗时上限。核心原则是让内层超时总和不超过外层总预算，同时给网关留出 200 毫秒头部缓冲。

此外，发布滚动重启时，`timeout_graceful_shutdown` 必须小于 K8s `terminationGracePeriodSeconds`。当初没改默认值导致 Pod 写入 `SIGTERM` 后 10 秒硬杀，正在提交的 600 条订单请求直接断连。

| 链路层级 | 原配置 | 调优后配置 | 关键作用 | 失败兜底策略 |
| --- | --- | --- | --- | --- |
| 客户端 SDK | 3,000ms 总超时 | 2,800ms 总超时 | 避免用户死等 | 提示稍后重试并带幂等键 |
| Ingress / Nginx | proxy_read 5s | proxy_read 3.2s | 回收卡死后端 | 返回 504 并记录 trace_id |
| FastAPI 业务层 | 无硬超时 | 2.5s 包裹协程 | 及时释放资源 | 捕获 TimeoutError 返回 504 |
| 下游连接池 | 读超时 10s | 连接 0.5s / 读 1.2s | 防慢查询拖垮池 | 熔断降级走缓存或队列 |
| 优雅退出窗口 | 默认 10s | 25s（Pod 35s） | 等在途请求结束 | 预摘流后再发 SIGTERM |

### 5.2 优雅退出与存活性探针

Kubernetes 滚动发布时，容器同时收到停流量与 `SIGTERM`，很容易出现那几十毫秒窗口里新请求打进正准备关闭的进程。正确做法是加上 `preStop` 休眠 3 秒并调用 `sleep`，等 Endpoint 同步完成后再触发退出。

同时，存活探针不要打到依赖数据库的业务接口，否则数据库短抖动会把整个 Pod 重启雪崩。我们用独立的 `/healthz` 返回静态 200，就绪探针 `/readyz` 检查连接池与事件循环延迟。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-api
spec:
  replicas: 6
  template:
    spec:
      terminationGracePeriodSeconds: 35
      containers:
        - name: api
          image: registry.local/order-api:1.8.2
          command: ["uvicorn", "app.main:app"]
          args: ["--host=0.0.0.0", "--port=8000", "--workers=4",
                 "--loop=uvloop", "--http=httptools", "--backlog=4096",
                 "--limit-concurrency=1200", "--timeout-keep-alive=15",
                 "--timeout-graceful-shutdown=25"]
          lifecycle:
            preStop:
              exec: { command: ["sh", "-c", "sleep 3"] }
          readinessProbe:
            httpGet: { path: /readyz, port: 8000 }
            periodSeconds: 5
            timeoutSeconds: 2
```

## 六、异步连接池并发上限与压测验证

服务端调顺了，下游连接池如果不设上限，多 worker 瞬间放大十倍连接会把数据库直接打死。我们按“单实例 4 worker × 每 worker 最大 40 并发 × 6 副本理论峰值，再在连接池层设硬上限”来做容量闭环。

实测发现，如果连接池耗尽后默认无限等待，请求就会排在锁后面把协程堆到几万个，最终触发内存紧张。给连接池加上获取超时和 `asyncio.Semaphore` 信号量，排队就立刻可见可控。

### 6.1 异步连接池并发上限

以调用第三方支付网关为例，每个 worker 限制 `httpx.AsyncClient` 最大连接 60、最大保持连接 20，外加业务级信号量 80。超过并发直接快速失败并进入降级队列，P99 不会再被无限拖长。

另外要记住 `limits` 必须放到 `httpx.AsyncClient` 构造函数里，而不是每次请求新建客户端。早期代码每次调用都 `async with httpx.AsyncClient()`，导致压测时门本地端口耗尽、TLS 握手 CPU 涨到 90%。

### 6.2 压测脚本与验收门槛

我把压测指标固化为四项硬门槛：P99 小于 150 毫秒、5xx 与超时率低于 0.1%、事件循环延迟 P99 低于 15 毫秒、监听队列 `Recv-Q` 不超过 200。达不到就回退参数继续查阻塞点。

压测时采用阶梯升压而非一步拉满，每档稳定运行 3 分钟，同时采集应用侧与网关侧日志。只有入口 QPS 与出口 200 成功数接近，且数据库连接数平稳，才算真正通过。

很多团队只看入口 QPS 和平均响应时间，其实平均值最容易骗人。只要九成请求跑在十毫秒、一成请求卡在三秒，平均耗时依然好看，但用户体验已经崩盘。因此压测仪表盘必须把 P95、P99 和超时率拆开看，同时关联下游连接池等待队列长度与网关重试次数，才能看清真实瓶颈到底藏在入口、事件循环还是第三方接口。

```json
{
  "service": "order-api",
  "runtime": {
    "workers": 4,
    "loop": "uvloop",
    "http": "httptools",
    "backlog": 4096,
    "limit_concurrency": 1200
  },
  "baseline_metrics": {
    "qps": 7600,
    "p99_ms": 68,
    "loop_lag_p99_ms": 6.4,
    "timeout_rate_pct": 0.04,
    "listen_recv_q_max": 86
  }
}
```

```python
import asyncio
import httpx

_pool_sem = asyncio.Semaphore(80)

def build_client() -> httpx.AsyncClient:
    timeout = httpx.Timeout(connect=0.5, read=1.2, write=0.5, pool=0.3)
    limits = httpx.Limits(max_connections=60, max_keepalive_connections=20)
    return httpx.AsyncClient(timeout=timeout, limits=limits)

async def fetch_order(client: httpx.AsyncClient, order_id: str) -> dict:
    async with _pool_sem:
        resp = await client.get(f"https://pay.internal/v1/orders/{order_id}")
        resp.raise_for_status()
        return resp.json()
```

```sql
-- 基于链路追踪日志表定位超时热点与连接池排队情况
SELECT
    route,
    DATE_FORMAT(created_at, '%H:%i') AS minute_bucket,
    COUNT(*) AS total_req,
    SUM(CASE WHEN status = 504 THEN 1 ELSE 0 END) AS timeout_504,
    ROUND(AVG(duration_ms), 1) AS avg_ms,
    MAX(duration_ms) AS max_ms
FROM api_access_log
WHERE created_at >= NOW() - INTERVAL 20 MINUTE
GROUP BY route, minute_bucket
HAVING timeout_504 > 10 OR max_ms > 2500
ORDER BY timeout_504 DESC
LIMIT 20;
```

## 七、六个高频坑与真实排障复盘

那两周我在联调和压测环境反复翻车，发现绝大多数故障并非框架本身有 bug，而是把同步思维直接套在异步框架上，或者对不同层级参数的优先级理解错了。

下面六条都是我们真实踩过并留下修改单的坑，每条都附有直接可执行的改法，建议上线前逐条对照检查，别等大促当天才补课。

### 7.1 六个高频坑清单

很多同事在排查 499 时只盯着业务代码，其实一小半问题出在网关 keepalive 与后端不一致，或者容器内 `ulimit -n` 只有 1024，压测刚过半就直接 `Too many open files`。

再比如用 `uvicorn --reload` 压测、在协程里调同步 `time.sleep`、把 `workers` 设成 `0` 以为能自动识别容器核数，都是实战里最容易吞时间的低频隐雷。

| 序号 | 高频坑表现 | 根因定位 | 立即修复方式 |
| --- | --- | --- | --- |
| 1 | 并发一高就 499 / 连不上 | 内核 `somaxconn` 截断 backlog | 宿主机调至 4096 并重启进程 |
| 2 | CPU 很低但接口全卡死 | 协程内混入同步 IO 阻塞 uvloop | 改异步驱动或丢进线程池 |
| 3 | 网关频繁报 Invalid HTTP | keepalive 超时大于后端回收值 | 网关设 10s，后端设 15s |
| 4 | 压测突然报文件句柄耗尽 | 容器默认 `ulimit -n=1024` 且未关访问日志 | 调整 nofile 至 65535，减少日志刷盘 |
| 5 | 发版重启大量订单中断 | 优雅退出窗口短于在途耗时 | preStop 休眠 3s，grace 设 25s |
| 6 | 下游连接池雪崩拖死 DB | 每次请求新建客户端或无限等待 | 全局复用客户端，设 pool 超时与信号量 |

## 八、上线前检查清单与容量收尾策略

整套调优落地后，同规格 16C32G 四副本集群在 6,000 持续 QPS 下稳定运行，P99 从故障时的 3,800 毫秒压到 72 毫秒，内存占用仅增长 18%。更重要的是，后续流量再涨两倍时，团队知道该在哪一层扩，而不是盲目重启扩容。

发布前我要求值班同学按清单逐项打勾并留存压测报告截图。任何一项未达标，宁可下调限流阈值也不允许带着未验证的参数进生产。

### 8.1 上线前检查清单

- [ ] 确认容器 `UVICORN_WORKERS` 与 CPU 核数匹配，禁止开启 `--reload`。
- [ ] 核对宿主机 `net.core.somaxconn` 与 `tcp_max_syn_backlog` 均不低于 4096。
- [ ] 确认生产已安装 `uvloop` 与 `httptools`，启动日志显示 `Started server process` 多个 worker。
- [ ] 网关上与 Uvicorn 的 keepalive 超时满足“网关小于后端至少 5 秒”。
- [ ] 全链路超时预算满足内层小于外层，异步连接池设置明确连接超时与读超时。
- [ ] 验证 `/healthz` 无外部依赖，`/readyz` 能反映连接池健康，且已配置 `preStop` 休眠。
- [ ] 用 `py-spy top` 与事件循环延迟指标抽检 10 分钟，确认单次阻塞小于 80 毫秒。
- [ ] 确认容器 `ulimit -n` 已放大到 65,535，关闭非必要出口日志。

### 8.2 容量收尾与监控告警

调优不是一次性交作业。我后来把四个信号接入告警：监听队列 `Recv-Q` 连续 1 分钟超过 500、事件循环延迟 P99 超过 30 毫秒、5xx/超时率超过 0.5%、Pod 内存使用率超过 80%。

另外，每次大促前还要压测上游网关与下游存储的联动水位。四副本服务同时承载六千 QPS 时，如果数据库单实例连接上限只有一千五百条，即便应用层信号量放得再宽，最终也会在数据库侧排队卡死。把整条链路每跳的并发容量对齐，再预留三成余量应对流量突刺，才算真正稳得住。

最后留一段压测收尾脚本，用于每次发版前自动打一轮 3,000 并发回归，确保新加进来的同步依赖不会在不知不觉间再次拖垮事件循环。

```bash
#!/usr/bin/env bash
set -euo pipefail
TARGET="http://10.20.1.15:8000/orders/submit"
for CONC in 500 1500 3000; do
  echo "=== ramp concurrency=${CONC} ==="
  wrk -t4 -c${CONC} -d60s --latency -s post_order.lua "${TARGET}" \
    | tee "reports/wrk_${CONC}.log"
  ss -lnt 'sport = :8000' | awk 'NR==2 {print "after conc=" ENVIRON["CONC"] " recv_q=" $2 " send_q=" $3}'
done
```

回看这次调优，真正救命的并不是某一条神奇参数，而是把队列、事件循环、连接池与超时四层拆开观测、逐层收敛。只要坚持用数据说话、压测闭环，FastAPI 在单机上跑出稳定高并发其实一点都不神秘。
