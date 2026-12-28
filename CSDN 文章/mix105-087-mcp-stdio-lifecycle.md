# MCP Stdio 子进程托管实战：僵尸进程回收、Stderr 采集与重启

> 凌晨两点，Agent 网关的告警群突然刷出 47 条「MCP 工具调用超时」，我登录机器执行 `ps`，屏幕上整整齐齐躺着三百多个 `<defunct>` 子进程。
> 父进程还在跑，内存只用了 38%，但新会话已经无法再拉起任何 MCP Server，整个工具调用链路停摆。
> 那次事故之后，我把 MCP Stdio 客户端托管层重写了四个版本，从进程组隔离、Stderr 异步采集一直做到退出码分类与熔断重启。
> 这篇文章把参数取舍、真实故障数字和可复用代码完整整理出来。

## 一、事故复盘：僵尸进程如何拖垮服务

那是一个 24 核 32GB 的 Agent 网关节点，上面同时挂着 8 个业务会话，每个会话按需拉起 3 到 5 个 Python 编写的 MCP Server。平时内存占用稳定在 14GB 左右，CPU 不超过 35%，谁也没想到最先撞上的会是进程数上限。

### 1.1 凌晨三点的故障现场

故障发生前 40 分钟，上游压测把并发会话从 40 提到了 160，每个会话每次请求都会重新 spawn 一个文件检索 Server。压测脚本结束后，会话没有显式关闭子进程，父进程也没有调用 `wait()`，退出后的子进程就全部变成了 Z 状态。

我在监控里看到的指标很诡异：CPU 正常、内存正常、磁盘 IO 正常，只有进程数和线程数一直在缓慢爬升。直到 `fork()` 开始返回 `EAGAIN`，所有工具的初始化握手都在 10 秒后超时。

### 1.2 表面现象与真实根因

表面上看是 MCP Server 启动超时，真实根因却是三层问题叠加：子进程退出后无人回收产生僵尸，僵尸占满 PID 槽位；Stderr 管道无人读取导致写满 64KB 缓冲；超时后只杀父进程，Server 内部 fork 出来的工具子进程继续在后台飘着。

我后面做复盘统计，发现节点上 `pid_max` 是默认的 32768，看起来很多，但容器内 `pids.max` 被限制在 1024。只要 1024 个槽位里有一半以上是僵尸或孤儿，新的工具进程就再也起不来。

### 1.3 我当时的错误处理方式

第一版兜底逻辑写得非常粗暴：请求超时就 `os.kill(proc.pid, signal.SIGKILL)`，然后把引用从字典里删掉。结果每次超时不仅没解决僵尸，还把子进程里的索引工作进程变成孤儿继续吃 CPU。

更糟的是，被强杀的 Server 留下的 stdout 管道半包数据，让上层 JSON-RPC 解析器报了一串 `Unexpected EOF`。我花了将近两个小时才意识到，问题不是解析库有缺陷，而是关闭顺序和回收机制完全错了。

## 二、Stdio 进程拓扑与托管职责划分

重新设计之前，我先把 MCP Stdio 的通信边界画清楚。协议本身非常轻：客户端通过子进程的 stdin 写 JSON-RPC 帧，从 stdout 读帧，Stderr 只承载诊断日志，任何情况下都不应该污染 stdout。

```mermaid
flowchart LR
    C["Agent 客户端"] -->|"JSON-RPC 请求"| S["Stdio 托管层"]
    S -->|"stdin 管道"| M["MCP Server 子进程"]
    M -->|"stdout 协议帧"| S
    M -->|"stderr 日志流"| R["Stderr 采集线程"]
    R --> L["环形缓冲与限速落盘"]
    M --> W["工具 Worker 进程组"]
    S -->|"killpg 组信号"| W
    S -->|"waitpid 回收"| M
```

### 2.1 标准输入输出的契约

MCP 的 Stdio 传输约定每条消息是单行 JSON，帧之间用换行分隔。客户端必须按行切分 stdout，同时给单帧设置大小上限，我设的是 4MB，超过就判定异常并触发重启，避免某个工具返回巨型结果把常驻内存打爆。

Stdout 只允许出现合法协议帧，这是我第三版才彻底守住的纪律。曾经有同事在 Server 初始化时加了一句 `print("server ready")`，客户端解析器直接抛异常，状态显示断开，排查了半小时才发现是一行调试输出。

### 2.2 谁该负责子进程生命周期

我的结论很明确：生命周期必须由托管层负责，MCP Server 本身不能 daemonize，也不能自行 fork 后脱离父子关系。Server 只需要乖乖响应 `initialize`、处理请求、响应关闭信号，剩下的事交给外层看门狗。

我把托管模式做过一轮对比，最终放弃了「每次请求拉起」和「全局共享池」，选择了「会话级常驻加空闲回收」。原因很简单，Python Server 冷启动平均要 1.8 秒，而全局共享池会把一个坏会话的污染扩散到所有业务。

| 托管模式 | 冷启动延迟 | 故障隔离性 | 常驻内存 | 适用场景 |
|---|---|---|---|---|
| 每次请求拉起 | 约 1.8s | 最好 | 几乎为 0 | 低频批处理脚本 |
| 会话级常驻 | 首次 1.8s | 好 | 每会话约 120MB | Agent 在线交互 |
| 全局共享池 | 极低 | 差 | 按并发线性增长 | 无状态只读工具 |
| 会话级常驻加空闲回收 | 首次 1.8s | 好 | 峰值可控 | 生产默认选择 |

会话级常驻的空闲回收阈值我定在 900 秒。超过 15 分钟没有请求的会话，托管层会先关闭 stdin，等待 2 秒后发送 SIGTERM，最后统一回收；实测在 160 并发会话的场景下，这个策略把常驻 Python 进程从 480 个压到了 110 个左右。

## 三、子进程 spawn 参数与环境隔离

托管层的第一行代码就决定了后面一半的坑。我把 `subprocess.Popen` 的参数逐个核对过，真正关键的是进程组、环境变量和管道缓冲三件事。

### 3.1 为什么必须新建进程组

Linux 下子进程默认继承父进程的进程组，直接 `kill(pid, SIGTERM)` 只能覆盖 Server 主进程。设置 `start_new_session=True` 后，子进程会调用 `setsid()` 成为新会话和新进程组的组长，它后面 fork 出来的工具 Worker 天然在同一进程组里。

改完之后我用 `killpg` 给整个组发信号，一次能收掉 Server 加全部孙进程。线上统计显示，改造前每次重启平均要残留 12 个孤儿 Worker，改造后连续 500 次压测残留数为 0。

### 3.2 环境变量白名单收敛

最初我直接把 `os.environ` 全量传给子进程，结果每个 Server 都继承了 143 个环境变量，里面还带着数据库密码和云厂商密钥。改成显式白名单后，只保留 `PATH`、`HOME`、`LANG`、`PYTHONUNBUFFERED` 以及该 Server 配置里声明的变量。

我还踩过一个代理坑：宿主机为了拉依赖设置了 `HTTP_PROXY`，工具 Server 继承后访问内网接口全走代理，日志看起来像网络抖动，其实是环境泄漏。现在白名单默认剔除所有代理变量，需要联网的 Server 再显式打开。

### 3.3 管道缓冲与文件描述符

Stdio 场景下我使用二进制管道，`bufsize=0`，自己维护读写缓冲，避免父进程侧多做一层缓冲导致超时判断滞后。每次会话占用 stdin、stdout、stderr 三个管道，加上临时文件和日志句柄，稳定在 14 个 fd 左右。

节点上还需要同步调高 `ulimit -n` 到 65535。我们一台网关跑了 200 多个会话，加上业务自身的连接，fd 峰值到过 3800，如果还按默认的 1024 限制，连监控采集都会因为 `EMFILE` 打不开文件。

```python
import os, subprocess

BASE_ENV = ("PATH", "HOME", "LANG", "LC_ALL", "TZ", "PYTHONUNBUFFERED")

def spawn_mcp(cmd, extra_env=None, cwd=None):
    env = {k: os.environ[k] for k in BASE_ENV if k in os.environ}
    env["PYTHONUNBUFFERED"] = "1"
    env.update(extra_env or {})
    return subprocess.Popen(
        cmd, stdin=subprocess.PIPE, stdout=subprocess.PIPE,
        stderr=subprocess.PIPE, cwd=cwd, env=env, bufsize=0,
        close_fds=True, start_new_session=True,
    )
```

## 四、Stderr 管道的背压与异步采集

Linux 管道的默认缓冲区是 64KB，这个数字在开发机上几乎无感，到了生产环境就是定时炸弹。MCP Server 一旦把日志级别开到 DEBUG，每秒能往 Stderr 写出 2MB 以上内容。

### 4.1 管道缓冲塞满导致卡死

子进程写管道是同步阻塞系统调用，读端消费慢了，缓冲区填满后写线程就会停在 `write()` 上。如果 Server 恰好把处理请求的线程也用来打日志，整个进程就不响应请求，客户端只看到超时。

我们线上那次事故里，一个 Server 因为索引目录异常疯狂打印堆栈，28 毫秒就把 64KB 填满，随后 10 秒内 47 个工具调用全部超时。从那以后我把「必须有独立 Stderr 消费者」写进了发布检查项。

### 4.2 双线程读与行缓冲截断

采集线程独立于请求处理线程，以 8KB 为单位循环 `read1()`，按换行拆成日志行。单行长度我限制在 4096 字符，超长直接截断并打标记，防止某个工具把一整张 Base64 图片打出来把内存顶起来。

日志行先写入固定长度的环形缓冲，默认保留最近 200 行。这样 Server 崩溃重启时，我可以把最后 200 行一起写进故障上下文，定位准确率比翻整个日志文件高得多。

### 4.3 日志脱敏与限速落盘

采集端会对 `Authorization`、`api_key`、`token` 等字段做正则脱敏，把值替换成星号。同时每个会话限速 200 行每秒，超过部分直接计数丢弃，并在指标里暴露 `stderr_dropped_lines`，避免日志风暴把磁盘 IO 打满。

我对比过四种常见采集方式。最优解不是最复杂的那个，而是在「不阻塞」和「可控内存」之间做平衡：

| 采集方案 | 实现成本 | 背压风险 | 日志完整性 | 适用场景 |
|---|---|---|---|---|
| 不读 Stderr | 低 | 极高，64KB 即卡死 | 无 | 严禁用于生产 |
| 重定向到独立文件 | 低 | 低，但磁盘可能写满 | 高 | 单机脚本、短任务 |
| 独立线程阻塞读 | 中 | 低 | 高，需截断与限速 | 绝大多数托管层 |
| asyncio 子进程流 | 中 | 低 | 高，与异步框架融合 | 全异步 Agent 服务 |

```python
from collections import deque

class StderrReader(threading.Thread):
    def __init__(self, pipe, sink, rate=200):
        super().__init__(daemon=True)
        self.pipe, self.sink, self.rate = pipe, sink, rate
        self.ring, self.win, self.n = deque(maxlen=200), time.monotonic(), 0

    def run(self):
        buf = b""
        while (c := self.pipe.read1(8192)):
            buf += c
            while b"\n" in buf:
                ln, buf = buf.split(b"\n", 1)
                self.emit(ln[:4096].decode("utf-8", "replace"))

    def emit(self, text):
        now = time.monotonic()
        if now - self.win >= 1:
            self.win, self.n = now, 0
        self.ring.append(text)
        if self.n < self.rate:
            self.n += 1
            self.sink(text)
```

## 五、僵尸进程识别与精确回收

写了采集线程之后，日志终于不再堵了，但僵尸进程回收是另一场硬仗。僵尸不是「死掉的进程」，而是已经退出、只剩进程表项等待父进程读取退出状态的特殊状态。

### 5.1 僵尸态到底怎么产生

在 Python 里，`Popen` 对象的 `poll()` 或 `wait()` 被调用后，父进程才会通过 `waitpid` 回收子进程。如果你把 Popen 存在字典里却从不 poll，子进程退出后就会一直停留在 Z 状态；长时间运行的网关每天重启几百次，很快就能积累出上千个僵尸。

另一种情况更容易被忽略：容器里 PID 1 是业务进程本身，它 fork 出来的孤儿进程会重新挂到 PID 1 名下，但业务进程通常不写 `waitpid(-1, os.WNOHANG)`，于是孤儿退出后同样变成僵尸。

### 5.2 主动回收与信号兜底

我的做法是分两层：租约层在每 500ms 的事件循环里对所有活跃进程调用 `poll()`，及时收尸；同时在网关启动时注册 `SIGCHLD` 处理器，用专门的回收线程循环调用 `os.waitpid(-1, os.WNOHANG)`，把意外退出的子进程也一起收掉。

需要注意的是，`waitpid(-1, ...)` 会和 `subprocess.Popen` 抢回收权，所以两者不要混用。我最终让所有子进程统一走一个轻量 Reaper，由它返回 `(pid, returncode)`，Popen 只作管道持有者，不在主流程里等待。

### 5.3 孤儿进程的二次清理

即使发了 `killpg`，也偶尔会遇到孙进程自己调用 `setsid()` 脱离进程组。针对这种刺头，我在重启流程末尾加了一步核对：扫描 `/proc` 下仍属于该会话的进程组与启动时间，若发现残留就记录告警并输出命令行。

排查僵尸时我常用下面这条只读命令，不会对业务造成影响，能直接看到僵尸数量和对应父进程：

```bash
# 统计僵尸总数并列出父进程
ps -eo stat,pid,ppid,cmd | awk '$1 ~ /^Z/ {print $3}' \
  | sort | uniq -c | sort -rn | head -10

# 查看某个进程的所有子进程与状态
ps --ppid 18421 -o pid,stat,etime,cmd

# 核对进程组是否还有残留
ps -eo pid,pgid,stat,cmd | awk '$2 == 30917 {print}'
```

## 六、退出码分类与分级重启策略

不是所有退出都值得重启。我的原则是先给退出原因分类，再决定是立刻拉起、退避重启，还是直接熔断等人工介入。

### 6.1 常见退出码语义表

我把线上 90 天收集到的 2,300 多次退出做过归因，发现 74% 是普通异常和资源不足，可以自动恢复；剩下 26% 是配置错误或依赖缺失，重启一万次也好不了，必须熔断。

| 退出码或信号 | 常见含义 | 典型来源 | 处理策略 |
|---|---|---|---|
| 0 | 正常退出 | 收到关闭指令或空闲回收 | 记录，不告警 |
| 1 | 未捕获异常 | 业务代码报错 | 指数退避重启 |
| 2 | 参数或配置错误 | 配置缺失、校验失败 | 立即熔断并告警 |
| 126、127 | 权限不足或命令不存在 | 镜像或路径错误 | 立即熔断并告警 |
| 137 | SIGKILL，常为 OOM | 内核 OOM Killer | 降级重启并扩容告警 |
| 143 | SIGTERM 正常终止 | 发布或优雅关闭 | 记为计划内退出 |

### 6.2 指数退避与熔断阈值

重启间隔我从 500ms 起跳，每次失败翻倍，上限 30 秒，并叠加正负 20% 的随机抖动，防止几十个会话在同一时刻齐刷刷重启。连续稳定运行超过 60 秒后计数清零，避免偶发抖动被历史错误拖累。

熔断用滑动窗口实现：120 秒内失败达到 5 次就进入打开状态，保持 5 分钟拒绝新建连接；之后允许一次半开探测，成功则关闭熔断。压测时这套策略把重启风暴期间的 CPU 峰值从 96% 压到了 28%。

### 6.3 重启防抖与状态持久化

除了单个会话的退避，我还在 `server_key` 维度加了全局令牌桶，同一类 Server 每秒最多重启 20 次。重启前必须清空未完成请求，重启后重新发送 `initialize` 握手，握手超时 10 秒视为失败继续走退避。

```yaml
servers:
  file-search:
    command: ["python", "-m", "mcp_file_search"]
    idle_ttl_sec: 900
    stderr_rate_per_sec: 200
    max_line_bytes: 4096
    restart:
      base_delay_ms: 500
      max_delay_ms: 30000
      max_fails: 5
      window_sec: 120
      open_sec: 300
```

```python
import random, time

class RestartPolicy:
    def __init__(self, base=0.5, cap=30, max_fail=5, window=120.0):
        self.base, self.cap, self.win = base, cap, window
        self.max_fail, self.fails, self.until = max_fail, [], 0.0

    def next_delay(self, now=None):
        now = time.monotonic() if now is None else now
        if now < self.until:
            return None
        self.fails = [t for t in self.fails if now - t < self.win]
        if len(self.fails) >= self.max_fail:
            self.until = now + 300
            return None
        delay = min(self.cap, self.base * 2 ** len(self.fails))
        self.fails.append(now)
        return delay * random.uniform(.8, 1.2)

    def mark_healthy(self, up):
        if up >= 60:
            self.fails.clear()
```

## 七、优雅关闭与进程组清理方案

退出回收做得再好，如果每次发布都要强杀，Server 里的缓存和临时文件迟早会坏。我要求所有 MCP Server 在收到关闭信号后 2 秒内完成清理并退出。

### 7.1 先发关闭通道再发信号

关闭流程固定为三步：先关闭 stdin，让 Server 读到 EOF 后主动收尾；等待 2 秒；若进程仍在，向整个进程组发送 SIGTERM；再等 3 秒仍未退出才用 SIGKILL 兜底。

这样做的收益很直观。改流程之前每月大约有 7 次 SQLite 索引损坏需要人工修复，改成先关 stdin 之后，连续三个月没有再出现半写文件。

### 7.2 进程组信号的正确姿势

发送信号要用 `os.killpg(pgid, signal.SIGTERM)`，并通过启动时记录的进程组编号确认目标。千万不要用 `killpg(0, ...)`，那是对当前调用者所在进程组发信号，会把托管层自己也一起送走。

还要处理 `ProcessLookupError` 和 `PermissionError`：前者表示进程刚好先退出了，属于正常竞态；后者通常是容器内 pid namespace 映射异常，需要立刻告警而不是静默重试。

### 7.3 超时强杀与残留核对

强杀之后我会再核对一次进程组里是否还有成员，延迟 200ms 检查一次，最多检查三轮。若依旧存在，大概率是有进程脱离进程组或被 D 状态卡在磁盘 IO，前者记为孤儿告警，后者交给节点巡检处理。

```bash
shutdown_group() {
  local pid="$1" grace="${2:-3}"
  local pgid
  pgid="$(ps -o pgid= -p "$pid" 2>/dev/null | tr -d ' ')"
  [ -z "$pgid" ] && return 0
  kill -TERM -- "-$pgid" 2>/dev/null || return 0
  for _ in $(seq 1 "$grace"); do
    kill -0 -- "-$pgid" 2>/dev/null || return 0
    sleep 1
  done
  kill -KILL -- "-$pgid" 2>/dev/null
  echo "force-killed pgid=$pgid" >&2
}
```

容器化部署时我统一在入口加 `tini`，让 PID 1 具备最小化信号转发和孤儿回收能力：

```dockerfile
FROM python:3.11-slim
RUN apt-get update \
    && apt-get install -y --no-install-recommends tini \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY server /app/server
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["python", "-m", "server.main"]
```

## 八、可观测指标与告警阈值设计

修完这些坑之后，我最大的感受是：没有指标就没有安全感。僵尸、日志丢弃、重启次数这些信号如果只在出事后才查，等于没有监控。

### 8.1 必采的五类运行指标

第一类是子进程存活与僵尸数，按节点和 `server_key` 两个维度采集；第二类是重启次数与退出码分布；第三类是 Stderr 字节量和丢弃行数；第四类是 fd、内存与握手耗时；第五类是请求超时率与队列等待时间。

采集粒度我选 15 秒，保留 15 天。这个精度足够抓到持续几十秒的管道背压，又不会把时序库压垮；目前 40 个节点、每节点 200 个会话的情况下，时序基数控制在 80 万条以内。

### 8.2 让阈值经得起流量波动

告警阈值不能只看单次毛刺。我统一要求持续时长和聚合维度：僵尸数按节点聚合，重启率按 10 分钟窗口，丢弃日志按每分钟比例，避免业务高峰时告警轰炸。

| 指标名称 | 告警条件 | 持续时间 | 级别 | 处理动作 |
|---|---|---|---|---|
| mcp_zombie_total | 节点僵尸数大于 0 | 1 分钟 | 警告 | 自动清理并排查父进程 |
| mcp_zombie_total | 节点僵尸数大于 20 | 1 分钟 | 严重 | 通知值班并摘流 |
| mcp_restart_rate | 10 分钟重启超过 20 次 | 2 分钟 | 警告 | 检查熔断与退出码分布 |
| mcp_stderr_dropped | 丢弃行数占比超过 5% | 5 分钟 | 警告 | 降低 Server 日志级别 |
| mcp_fd_usage | fd 使用率超过 75% | 10 分钟 | 警告 | 排查句柄泄漏并扩容 |
| mcp_handshake_p95 | 握手耗时超过 8 秒 | 5 分钟 | 严重 | 回滚镜像并保留现场 |

```sql
SELECT server_key,
       count(*) FILTER (WHERE state = 'zombie') AS zombie_now,
       sum(restarts) AS restarts_10m,
       sum(stderr_dropped) AS dropped_10m,
       round(max(fd_ratio)::numeric, 3) AS max_fd_ratio
FROM mcp_runtime_samples
WHERE ts >= now() - interval '10 minutes'
GROUP BY server_key
HAVING count(*) FILTER (WHERE state = 'zombie') > 0
    OR sum(restarts) > 5
ORDER BY zombie_now DESC, restarts_10m DESC;
```

## 九、六个高频坑与上线前检查清单

### 9.1 六个高频坑复盘

| 高频坑 | 触发方式 | 典型后果 | 规避方法 |
|---|---|---|---|
| 只杀父进程 | 重启时只 kill 主 pid | 孙进程变孤儿继续占资源 | 新建会话并用 killpg 整组清理 |
| 完全不读 Stderr | 日志量超过 64KB 缓冲 | Server 阻塞、请求超时 | 独立采集线程加限速落盘 |
| 调试输出写进 stdout | print 混入协议通道 | JSON-RPC 解析失败断连 | 日志统一走 stderr 并加帧校验 |
| 默认使用 SIGKILL | 关闭直接强杀 | 缓存与临时文件损坏 | stdin EOF、SIGTERM、超时再强杀 |
| 容器没有 init 进程 | 容器内 PID 1 不回收孤儿 | 僵尸持续累积 | 入口配置 tini 或 dumb-init |
| 失败立即无限重启 | 配置错误时反复拉起 | CPU 打满形成重启风暴 | 指数退避加滑动窗口熔断 |

### 9.2 上线前检查清单

| 检查项 | 通过标准 | 验证方式 |
|---|---|---|
| 独立进程组 | spawn 时开启 start_new_session | ps 查看 pgid 与父进程不同 |
| Stderr 消费者 | 每会话有独立读取线程或流任务 | 灌入 10MB 日志后请求 p95 不升 |
| stdout 纯净性 | 任何日志级别下不输出非协议帧 | DEBUG 模式回放握手与调用 |
| 回收及时性 | 进程退出 1 秒内被 waitpid 回收 | 连续重启 100 次后僵尸数保持 0 |
| 关闭总时长 | 从关闭通道到进程组消失不超过 5 秒 | 计时脚本覆盖优雅与强杀路径 |
| 退避与熔断 | 失败 5 次触发打开状态并可半开探测 | 注入错误配置模拟连续退出 |
| 容器 init | 容器入口使用 tini 或 dumb-init | docker inspect 核对 Entrypoint |
| 指标标签齐全 | 指标带 node、server_key、pid 维度 | 抽样核对时序库与日志字段 |

把这套托管层上线之后，过去三个月里网关再没有出现过僵尸进程超过 10 个的情况，工具调用超时率也从事故前的 3.7% 降到了 0.12%。回头看，真正贵重的不是某个库或某个参数，而是把进程边界、日志通道和退出语义当成协议的一部分认真设计。
