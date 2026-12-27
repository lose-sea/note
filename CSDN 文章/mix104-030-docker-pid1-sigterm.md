# Docker 容器优雅停机实战：PID 1 僵尸进程、SIGTERM 与 Tini

> 每次滚动发版，我们的支付网关总会固定卡住 10 秒，然后吐出大约 180 个 502 报错。
> 两周后更离谱的事情发生了：某台宿主机连 `ls` 都执行不了，直接报错 `Resource temporarily unavailable`，进程表里躺着 18,400 多个 `<defunct>` 僵尸进程。
> 查到底层才明白，罪魁祸首既不是代码内存泄漏，也不是网关配置写错，而是 Dockerfile 里随手写的那一行启动命令。

## 一、一次滚动发版引发的502风暴

做微服务容器化迁移时，很多人只关注镜像能不能变小、容器能不能拉起来，很少有人专门测过“容器到底怎么停”。直到服务上了生产，每次发版掉一波流量、半夜节点莫名打满 PID 上限，才会回过头翻 Linux 信号手册。

我们那次事故非常典型：一个基于 Python 编写的报表导出与网关聚合服务，每次更新镜像，Kubernetes 和 Docker Swarm 都需要整整 10.2 秒才能杀掉一个旧容器，期间大约 0.6% 的线上请求会撞上 `connection reset by peer` 或 `502 Bad Gateway`。

排查时我们先在测试环境抓了一次停机计时，发现无论当时容器里有没有活跃请求，停机耗时永远精准卡在 10.1 秒左右。这个数字太熟悉了——它就是 `docker stop` 默认等待 `SIGTERM` 无果后，强行发出 `SIGKILL` 的超时阈值。

### 1.1 为什么零流量容器也停不下来

为了验证猜想，我们在一个完全没有流量的空闲容器上执行了 `docker stop -t 15 <cid>`，结果耗时从 10.1 秒变成了 15.1 秒。这铁证如山地说明：**容器内的进程根本没有理会 `SIGTERM` 信号**，一直在硬等宿主机判死刑。

进一步检查退出码，`docker inspect` 返回了 `ExitCode: 137`。在 Linux 退出码规范里，`137 = 128 + 9`，其中 `9` 正是无法被捕获、也无法被忽略的 `SIGKILL`。换句话说，我们之前写的所有清理逻辑、数据库连接池关闭和队列消费确认，在每次发版时从来没有被执行过哪怕一行。

更扎心的是，很多监控告警甚至抓不到这次抖动。因为单次容器销毁只要 10 秒，瞬时错误率按分钟聚合后只剩 0.6%，恰好卡在 1% 告警阈值下面，直到大促发版期间客户工单集中爆发，我们才把这笔技术债翻出来彻底还清。

我们的支付网关原本跑在物理机上，用 `supervisor` 托管进程，发版切流量从没出过问题。迁到 Docker 后，团队照搬了老启动脚本，以为编排平台会自动处理好停机细节，结果连续三次白天发版都被值班群投诉接口抖动。

复盘时我们才意识到，**容器不是轻量虚拟机**，它没有自带的 `systemd` 替你兜底。镜像里最后那一行启动指令，直接决定了容器收到停止信号时，是体面谢幕还是被一枪爆头。

### 1.2 常见信号在PID1下的差异

理解容器停机，绕不开 Linux 内核对 1 号进程（PID 1）的特殊保护机制。普通进程收到 `SIGTERM` 或 `SIGINT` 时，即便代码没注册处理器，内核也会直接终止它；但 PID 1 不会。

| 信号名称 | 编号 | 普通进程默认行为 | PID 1 未注册处理器时 | 可否被捕获/忽略 |
| --- | --- | --- | --- | --- |
| `SIGTERM` | 15 | 立即终止进程 | **完全忽略，毫无反应** | 可以 |
| `SIGINT` | 2 | 立即终止进程 | **完全忽略（按 Ctrl+C 无效）** | 可以 |
| `SIGQUIT` | 3 | 终止并转储 core | **完全忽略** | 可以 |
| `SIGKILL` | 9 | 内核强制销毁 | 内核强制销毁（137） | **不可捕获/忽略** |
| `SIGCHLD` | 17 | 忽略（由 init 回收） | 若不调用 `wait` 则变僵尸 | 可以 |

内核这么设计在传统物理机上很有道理：如果 `systemd` 或 `sysvinit` 会因为一个误发的 `SIGTERM` 就崩溃退出，整台操作系统都会跟着 kernel panic。可到了 Docker 容器里，你的 Python、Node.js 或 `/bin/sh` 往往被迫坐上了 PID 1 的位置，瞬间继承了这把“双刃剑”。

还有一个容易被忽略的细节是信号屏蔽继承。父进程如果显式忽略了某个信号，子进程在 `fork` 和 `exec` 后也会延续同样的忽略行为。所以当你的容器经过多层脚本包装时，排查链路必须从 PID 1 一路往下逐层核对，不能只看业务代码本身有没有注册回调函数。

再补充一条实战经验：如果你的服务是多线程应用（比如 Java JVM 或多 Worker 的 Python），别假设信号一定落在主线程手里。尽量在启动早期、创建工作线程之前完成信号注册，这样既能保证回调路径唯一，也能避免出现“某条子线程接了信号但主循环毫无察觉”的尴尬局面。

## 二、PID1为何会吞掉停止信号

把事情串起来看，容器内停机失败通常只有两个直接原因：第一，业务进程压根没坐上 PID 1，挡在前面的 `/bin/sh` 既不响应 `SIGTERM`，也不把它转发给子进程；第二，业务进程虽然是 PID 1，但代码里没有显式注册 `SIGTERM` 处理器。

### 2.1 三行命令看清容器进程与掩码

排查时不需要猜，进到运行中的容器（或在宿主机看对应进程命名空间）敲三条命令，就能立刻确认谁是 PID 1、它到底有没有在监听信号：

```bash
# 1. 查看 1 号进程真实命令（看是不是被 /bin/sh -c 包了一层）
cat /proc/1/cmdline | tr '\0' ' '; echo

# 2. 检查信号掩码（SigCgt 对应 bit 位为 1 才表示已捕获）
grep -E 'Name|State|SigIgn|SigCgt' /proc/1/status

# 3. 统计当前容器命名空间下的僵尸进程数
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/ {print}' | wc -l
```

解读 `SigCgt` 的技巧很实用：`SIGTERM` 是 15 号信号，对应十六进制位是 `0x4000`（`1 << 14`）。如果看到的 `SigCgt` 是 `0000000000000000`，说明这个 1 号进程对停止信号完全无动于衷，发再多次 `docker stop` 也只会等到超时强杀。

另外要分清 `SIGTERM` 和 `SIGKILL` 在业务日志里的蛛丝马迹。如果发版后完全看不到“收到停机信号”或“开始关闭连接池”这两行日志，而且退出码稳定为 `137`，九成就是信号压根没送到业务进程，或者业务进程自己把它忽略掉了；相反，如果日志打印了一半突然戛然而止，则多半是排空耗时超过了容器宽限期，中途被内核强杀。

### 2.2 为什么发版时容易丢弃在途请求

即使你后来补上了信号处理器，如果直接发 `SIGKILL` 还会带来另一类静默数据损坏：正在写入半截的临时文件残缺、还没提交的 HTTP 响应被强行掐断、Redis 或 Kafka 的消费偏移量没来得及确认。

真正的优雅停机不是“停得越快越好”，而是**先拒绝新连接，再给旧请求留出排空窗口，最后干净利落地释放资源并退出码 0**。

```mermaid
sequenceDiagram
    participant K as "Docker / K8s"
    participant T as "PID 1 (Tini)"
    participant A as "业务进程"
    K->>T: 1. 发送 SIGTERM
    T->>A: 2. 转发 SIGTERM 到进程组
    Note over A: 标记 not-ready, 停止接新请求
    A->>A: 3. 排空在途请求与关闭连接池
    A-->>T: 4. 正常退出 (exit 0)
    T-->>K: 5. 回收子进程并退出 0
```

## 三、Shell形态与Exec形态的差异

回头翻看我们那次事故的 Dockerfile，果然抓到了现行：`CMD python3 app.py`（或者 `CMD sh start.sh`）。这种没有方括号的写法叫 **Shell 形态**，Docker 在启动时会自动在前面套一层 `/bin/sh -c`。

结果容器里进程树变成了 `PID 1: /bin/sh -c ...` 下面挂着 `PID 7: python3 app.py`。当你执行 `docker stop` 时，宿主机只给 PID 1 发 `SIGTERM`，而 `/bin/sh` 默认既不杀自己也不转发信号给 PID 7，你的 Python 应用连停机通知的影子都没看见。

### 3.1 五种常见启动方式能力对比

很多人改完 `CMD ["python3", "app.py"]` 觉得万事大吉，其实只解决了一半问题。下面这张表把五种常见启动方式放在一起对比，差异一目了然：

| 启动方式 | 实际 PID 1 | 能否转发 SIGTERM | 能否回收僵尸进程 | 推荐指数 |
| --- | --- | --- | --- | --- |
| `CMD python app.py` | `/bin/sh -c` | 否（直接吞掉） | 仅部分 shell | 严禁生产使用 |
| `CMD ["./start.sh"]`（无 exec） | `/bin/sh` | 否（需手写 trap） | 易漏子进程 | 不推荐 |
| `CMD ["python", "app.py"]` | `python` | 无需转发（需自捕） | 否（默认不 reap） | 仅无子进程场景 |
| `start.sh` 末尾加 `exec "$@"` | 业务主进程 | 无需转发（需自捕） | 否（默认不 reap） | 较推荐（配 init） |
| `ENTRYPOINT ["/sbin/tini","--"]` | `tini` | **是（支持进程组）** | **是（自动 wait）** | **生产强烈推荐** |

### 3.2 正确与错误镜像构建写法

把 Shell 形态改成 Exec 形态加上 Tini，代码改动其实不超过五行，却能避开 90% 的容器停机玄学故障：

```dockerfile
# ❌ 错误：Shell 形态 + /bin/sh 成为 PID 1，吞掉 SIGTERM
# CMD python3 -u server.py

# ✅ 正确：安装 tini 并使用 Exec 形态启动
FROM python:3.12-slim
RUN apt-get update && apt-get install -y --no-install-recommends tini \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY server.py /app/
ENTRYPOINT ["/usr/bin/tini", "-g", "--"]
CMD ["python3", "-u", "server.py"]
```

留意上面那个 `-g` 参数（`kill-process-group`）。当业务通过入口脚本拉起多个子进程时，加上 `-g` 可以确保 Tini 把收到的 `SIGTERM` 广播给**整个进程组**，而不是只发给直接子进程。如果你用了 `docker run --init` 或 Compose 的 `init: true`，Docker 内置注入的其实就是轻量版 Tini。

## 四、僵尸进程如何拖垮整台宿主机

解决了 502 停机风暴两周后，我们又撞上了标题里提到的第二场事故：节点报 `Resource temporarily unavailable`，`ps` 一看 18,400 多个 `<defunct>` 僵尸进程塞满了整张进程表。

为什么会出现僵尸进程？因为这个报表导出服务每生成一份 PDF，都会 `subprocess.Popen` 拉起一个无头浏览器子进程。遇到超大图纸渲染超时，主进程终止了该任务，但没有及时调用 `wait()` 读取退出状态；更糟糕的是，有些孙子进程在父进程退出后变成了**孤儿进程**，按 Linux 规则全部过继给了 PID 1。

### 4.1 为什么僵尸进程根本杀不掉

新同学遇到 `<defunct>` 进程的第一反应往往是 `kill -9 <zombie_pid>`，然后发现怎么杀它还在。因为僵尸进程**早就死了**，内存和文件描述符都已经释放，只剩内核进程表里的一条 PID 记录和退出码等着父进程来“收尸”（`wait`/`waitpid`）。

如果 PID 1 是我们自己写的业务代码，里面根本没有监听 `SIGCHLD` 并循环 `waitpid(-1, WNOHANG)` 的逻辑，这些孤儿僵尸就会一直躺着，直到撞穿宿主机的 `kernel.pid_max`（默认 32768 或 65536）或者容器的 `pids.max`。到那时别说导出报表，连 SSH 登录和监控探针都创建不出新进程。

### 4.2 测试环境十秒复现僵尸问题

讲一万遍原理不如亲手复现一次。下面这段脚本会对比“无 Tini 直启”与“带 `--init` 启动”两种模式下，故意制造孤儿进程后的僵尸堆积情况和停机耗时：

```bash
# 1. 不加 --init 启动测试容器，模拟忽略信号的 PID 1
docker run -d --name no-init python:3.12-slim \
  sh -c "python3 -c 'import subprocess,time; subprocess.Popen([\"sleep\",\"1\"]); time.sleep(300)'"

# 2. 观察僵尸进程与停机耗时（预计卡满 10s，退出码 137）
sleep 3
docker exec no-init ps -eo pid,ppid,stat,comm
time docker stop no-init
docker inspect no-init --format '{{.State.ExitCode}}'
docker rm no-init
```

随后你在 `docker run` 里加上 `--init` 再跑一遍，会看到两个极其爽快的变化：第一，`sleep 1` 结束后立刻被 Tini 回收，进程表里零僵尸；第二，`docker stop` 在 1 秒内迅速返回，不再傻等 10 秒超时。

## 五、Tini与init进程接入实操

Tini 是 Docker 官方内置的最小化 init 工具，编译后二进制体积只有二十几 KB，运行时内存占用几乎可以忽略不计（不到 1MB）。它只专注干好三件事：转发信号、回收孤儿僵尸进程、把子进程的真实退出码原样透传给宿主机。

### 5.1 入口脚本别忘加exec关键字

很多 Java、Go 或 Python 项目需要一个 `entrypoint.sh` 在启动前渲染配置、做数据库连通性探针或拼接 JVM 内存参数。如果脚本最后一行写成 `python3 app.py` 而漏掉 `exec`，哪怕镜像里装了 Tini，脚本自身依然会多占一层父子关系。

正确做法是在入口脚本最后一行务必使用 `exec "$@"`，让目标程序**直接替换掉 shell 进程本身的 PID 槽位**。同时记得脚本里加 `set -e`，避免初始化失败却继续拉起残缺服务。

除了 Tini，线上还有另一款常见工具叫 `dumb-init`，两者体积都在几十 KB 级别、功能高度重合。实际选型时我一般按这个简单标准拍板：Docker 环境优先用官方自带的 `tini`（零额外维护成本，且 `docker run --init` 开箱即用）；如果业务特别依赖自定义信号重写映射（比如把外部的 `SIGTERM` 翻译成应用识别的 `SIGQUIT`），再考虑 `dumb-init` 的 `--rewrite` 参数。

顺便提醒一句，Tini 默认也会把子进程退出码原样透传出来，但有些情况下你在排查容器退出码时会看到 `143`（即 `128 + 15`），这往往是因为进程收到 `SIGTERM` 后没有自定义 `exit 0` 而是按默认行为终止了。这在逻辑上是安全的，说明信号确实送达了；不过为了避免告警平台把正常发版误判为异常退出，我通常还是建议在代码里走完清理逻辑后主动返回 `0`。

### 5.2 Compose与不同场景配置

在本地联调、测试环境或中小规模 Docker Compose 部署里，不需要为每个基础镜像都重新 `apt-get install tini`，直接在服务配置里打开 `init: true` 即可：

```yaml
services:
  report-api:
    image: registry.internal/report-api:v2.4.1
    init: true                     # 自动注入内置 tini 作为 PID 1
    stop_signal: SIGTERM           # 默认也是 SIGTERM，显式写出更清晰
    stop_grace_period: 35s         # 大于应用最大排空时间（如 25s）
    pids_limit: 512                # 兜底限制，防止单个容器拖死宿主机
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://127.0.0.1:8080/healthz"]
      interval: 10s
      timeout: 3s
      retries: 3
```

注意到我还顺手加上了 **`pids_limit: 512`**。给容器加上 PID 上限就像加上内存上限一样，即便某天业务代码真的失控疯狂 fork 子进程，影响范围也被锁死在这个容器内部，不至于把整台物理机上的其他服务一起拖下水。

## 六、业务进程信号捕获与连接排空

有了 Tini 转发信号，容器层面就算打通了“神经系统”。但如果业务代码自身没有接住 `SIGTERM` 并做好连接排空，发版时依旧会把正在处理的请求腰斩。

### 6.1 不同运行时与中间件信号表

不同语言和中间件对 `SIGTERM` 的默认脾气完全不一样，写 Dockerfile 之前最好先查清楚，别指望所有人行为一致：

| 运行时/中间件 | 优雅停机推荐信号 | 是否默认响应 SIGTERM | 关键注意事项 |
| --- | --- | --- | --- |
| Nginx | **`SIGQUIT`** | 否（SIGTERM 为快停） | 需在 `STOPSIGNAL SIGQUIT` 覆盖 |
| Gunicorn | `SIGTERM` | 是（等待 worker 结束） | 配 `--graceful-timeout 30` |
| Uvicorn | `SIGTERM` | 是（触发 lifespan 退出） | 配 `--timeout-graceful-shutdown 25` |
| Java / Spring Boot | `SIGTERM` | 是（触发 ShutdownHook） | 开启 `server.shutdown=graceful` |
| Node.js | `SIGTERM` | 视代码而定 | 须主动 `server.close()` 并清定时器 |
| Go HTTP Server | `SIGTERM` | 须用 `signal.Notify` | 配合 `srv.Shutdown(ctx)` 排空 |

以最常见的 Nginx 容器为例，如果你不改 `STOPSIGNAL`，`docker stop` 发的 `SIGTERM` 会让 Nginx 直接走快速关闭路径，正在下载文件的用户连接当场断开。正确做法是在配置里明确声明 `SIGQUIT`，让 Worker 进程把已有请求发完再退出：

```nginx
# Dockerfile 中补充: STOPSIGNAL SIGQUIT
worker_processes auto;
pid /run/nginx.pid;
worker_shutdown_timeout 25s;   # 防止长连接永久拖住优雅退出

events {
    worker_connections 2048;
}
http {
    keepalive_timeout 65;
    server {
        listen 8080;
        location /healthz { return 200 "ok\n"; }
    }
}
```

### 6.2 信号捕获与连接排空代码

在自己写的 Python Worker 或定时任务服务里，不要在信号回调里直接做数据库连接关闭等耗时 I/O（容易引发重入死锁）。更稳妥的写法是**回调只翻转一个全局标志位**，由主循环感知后体面退出并统一执行清理：

```python
import signal, time

class GracefulWorker:
    def __init__(self, drain_sec: int = 25):
        self.stopping = False
        self.drain_sec = drain_sec
        signal.signal(signal.SIGTERM, self._on_stop)
        signal.signal(signal.SIGINT, self._on_stop)

    def _on_stop(self, signum, frame):
        if not self.stopping:
            print(f"received signal {signum}, start draining")
            self.stopping = True

    def run(self, handle_one):
        while not self.stopping:
            handle_one(timeout=0.5)   # 短阻塞，确保 0.5s 内响应
        self.close_resources()
```

请留意 `handle_one(timeout=0.5)` 这个细节。哪怕信号回调第一时间执行了，如果主线程死卡在一个没有超时的 Redis `BLPOP` 或 MQ 阻塞拉取上，进程照样停不下来。把所有阻塞等待都加上 0.5 秒～1 秒超时，是优雅停机代码能够准点退出的关键。

### 6.3 建议落盘的结构化停机审计日志

每次发版后想确认“到底有没有真的优雅停机”，光靠猜不行，在日志里打一条结构化的停机摘要，查 ELK 或 Loki 一目了然：

```json
{
  "event": "graceful_shutdown_summary",
  "pod": "report-api-7f9d8c-k2m4x",
  "signal": "SIGTERM",
  "inflight_at_signal": 14,
  "drain_elapsed_ms": 1820,
  "db_pool_closed": true,
  "exit_code": 0,
  "forced_kill": false
}
```

## 七、编排层宽限期与停机顺序配合

很多团队把 Dockerfile、Tini 和代码信号处理全都改对了，在 `docker stop` 下测得丝滑顺畅，可一上 Kubernetes 滚动发版，还是偶尔冒出几个 502。这是因为编排层存在一个经典的时间差竞态：**摘除流量和发送 `SIGTERM` 是并发发生的**。

```text
t=0s   K8s 将 Pod 标为 Terminating
       ├──> kube-proxy / Ingress 异步更新转发规则（通常需 1s～4s）
       └──> kubelet 立即执行 preStop 钩子（若未配，直接发 SIGTERM!）
t=5s   preStop sleep 5 结束，此刻外部新流量已基本摘净
t=5s   kubelet 向 PID 1 发送 SIGTERM -> 应用开始 25s 排空
t=7s   在途请求排空完成，退出码 0（距 terminationGrace 45s 余量充足）
t=45s  若仍未退出，kubelet 发送 SIGKILL 强杀
```

如果没配 `preStop: sleep 5`，应用在第 0.1 秒就收到了 `SIGTERM` 并关闭了监听端口，而上游 Ingress 直到第 2.5 秒才把这个 Pod 从负载均衡列表摘掉，这中间 2.4 秒涌进来的新请求必然全部报错 `502` 或 `Connection refused`。

### 7.1 K8s滚动发版黄金配置

把摘流缓冲、应用排空与宽限期对齐后，整个 YAML 结构非常清爽：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: report-api
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 45   # 必须 > preStop + 排空耗时
      containers:
        - name: api
          image: registry.internal/report-api:v2.4.1
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]
          readinessProbe:
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 5
```

### 7.2 各场景停机超时参数推荐表

千万别拍脑袋填一个全局统一的 `30s`，不同业务的最长请求耗时差异很大，遵循 **`terminationGrace >= preStop + 应用排空上限 + 10s 缓冲`** 这条公式最稳妥：

| 业务场景 | `preStop` 缓冲 | 应用排空上限 | Compose 宽限 | K8s 宽限 |
| --- | --- | --- | --- | --- |
| 普通无状态 HTTP API | 5s | 15s | 25s | 30s |
| 网关 / 文件下载服务 | 5s | 25s | 35s | 45s |
| 报表导出 / 异步 Worker | 3s | 60s | 75s | 90s |
| 长连接 WebSocket 推送 | 5s | 30s | 45s | 60s |

我们把上述 Tini + Exec + `preStop` + `terminationGracePeriodSeconds: 45` 改造完上线后，滚动发布单个容器耗时从 **10.2 秒降到了 1.8 秒**，发版期间 502 错误率从 **0.6% 直接归零**，节点僵尸进程数量连续三个月稳稳停在 **0**。

回看整套改造，其实并没有引入任何复杂的外部组件，也没有动业务核心逻辑。真正产生质变的，是我们把“如何退出”当成了和“如何启动”同等重要的架构设计，并在测试环境里真的用 `docker stop`、故障注入和发版演练跑通了闭环。

如果你正在维护几十上百个存量微服务，不必一晚上全部重做基础镜像。最省力的推进节奏是分三步走：第一周先给所有网关、支付、导出等核心有状态服务补上 `init: true` 和 `preStop` 缓冲；第二周在 CI 流水线加一条静态检查，禁止新增 Shell 形态的 `CMD`；第三周再顺手抽查一遍所有节点的 `<defunct>` 历史监控曲线，把长期默默积压僵尸进程的定时任务容器一并治理掉。

至于监控侧，我强烈建议在节点巡检面板里增加两条低噪声告警：一条盯住单容器 `ExitCode == 137` 的高频出现，区分到底是 OOMKilled 还是发版强杀；另一条盯住宿主机 `Z` 状态僵尸进程总数，阈值设为连续五分钟超过 50 个就推送警告。这样哪怕未来某个新项目不小心漏配了 Tini，也能在打满进程表之前提前几天被发现，而不是等深夜 SSH 登录失败才后知后觉。

## 八、六个高频坑与上线检查清单

容器优雅停机属于“平时看不出来、出事极难排查”的底层基本功。趁着下一次发版前，对照下面的坑位和清单自查一遍，能省下不少半夜救火的时间。

### 8.1 生产六个高频坑速查

| 序号 | 高频坑现象 | 根本原因 | 一句话根治方案 |
| --- | --- | --- | --- |
| 1 | `docker stop` 总是卡满 10s 报 137 | Shell 形态启动，`/bin/sh` 吞信号 | 改 Exec 形态或加 `tini -g --` |
| 2 | 入口脚本装了 Tini 仍收不到信号 | 脚本末尾漏写 `exec`，多一层壳 | 脚本结尾统一写成 `exec "$@"` |
| 3 | 节点 PID 耗尽，满屏 `<defunct>` | 业务进程做 PID 1 且不回收孤儿 | 开启 `init: true` 或接入 Tini |
| 4 | Nginx 发版断连、返回 502 | 默认 `SIGTERM` 是快停而非平滑退出 | Dockerfile 增加 `STOPSIGNAL SIGQUIT` |
| 5 | 本地正常但 K8s 滚动更新掉包 | 摘流与 `SIGTERM` 并发竞态 | 配 `preStop: sleep 5` 留出同步时间 |
| 6 | 业务排空到一半被强杀 | `terminationGrace` 小于排空耗时 | 确保宽限期 `>= preStop + drain + 10s` |

### 8.2 容器上线前检查清单

发版前把这八项当成 CI/CD 或评审卡点，基本就能告别停机事故：

- [ ] **PID 1 检查**：容器内执行 `cat /proc/1/cmdline`，确认 PID 1 为 `tini`、`dumb-init` 或已显式注册信号处理的业务主进程，绝非 `/bin/sh -c`。
- [ ] **僵尸回收验证**：含子进程或无头浏览器的服务，务必开启 Compose `init: true` 或镜像内集成 `tini -g --`。
- [ ] **入口脚本规范**：检查所有 `entrypoint.sh`，确认末尾使用 `exec "$@"` 且含 `set -e`。
- [ ] **信号掩码自测**：执行 `grep SigCgt /proc/1/status`，确认目标进程确实捕获了 `SIGTERM`（或 Nginx 捕获了 `SIGQUIT`）。
- [ ] **阻塞超时控制**：代码内所有队列拉取、长轮询与 HTTP 监听均有短超时，能在收到信号后 1 秒内开始退出。
- [ ] **停机耗时实测**：在测试环境执行 `time docker stop <cid>` 并核对 `ExitCode` 为 `0`（而非 `137`）。
- [ ] **编排层宽限对齐**：核对 `preStop`、应用排空时间与 `terminationGracePeriodSeconds` 满足缓冲公式。
- [ ] **PID 上限兜底**：生产容器配置了合理的 `pids_limit` 或节点级 `PodPidsLimit`，防止单容器拖死宿主机。

说到底，容器化并不是把进程塞进镜像就万事大吉。**让 Tini 守好 1 号门岗，让业务接住停止信号，让编排层留出摘流窗口**——把这三环扣紧，你的下一次滚动发版就能做到真正的用户无感。
