# Docker 容器 PID 1 信号处理解析：僵尸进程回收与 tini 机制

> 在 Linux 容器环境中，PID 1 首进程承担着不同于普通后台进程的内核职责。若业务进程直接作为 PID 1 运行且缺少信号处理与回收逻辑，容器在停止阶段可能无法响应 `SIGTERM` 而被迫超时强杀，同时伴随僵尸进程累积风险。

## 一、容器首进程内核特殊语义解析

容器依托 Linux 内核的 PID 命名空间实现进程视图隔离。在独立命名空间内启动的首个进程，宿主视角与容器视角的进程号并不一致，但内核会赋予其 PID 1 的特殊身份。

### 1.1 进程命名空间与首进程

创建容器时，运行时通过 `CLONE_NEWPID` 标志开启独立 PID 命名空间。该进程在宿主机根命名空间可能对应普通编号（如 24810），而在容器内部其 PID 恒定为 1。

内核初始化新 PID 命名空间首进程时，会为其进程描述符附加 `SIGNAL_UNKILLABLE` 语义标记。该设计面向传统 `systemd` 或 `sysvinit`，旨在避免系统守护进程因未显式捕获信号而意外中断。

当业务应用未加包装直接作为容器入口启动时，便会自动继承这一内核保护机制，进而改变标准的信号响应与子进程回收行为。

与完整虚拟机运行 `systemd` 管理多服务不同，单应用容器范式默认不附带独立初始化进程，因此业务程序往往被动承担了底层系统进程职责。

### 1.2 信号默认行为豁免机制

在普通 Linux 环境下，进程若未对 `SIGTERM`（15）或 `SIGINT`（2）注册自定义处理器，内核将执行默认终止动作（`SIG_DFL`）。然而对于 PID 1 进程，内核信号分发逻辑存在豁免。

只要 PID 1 进程未主动注册 `SIGTERM` 或 `SIGINT` 的捕获处理器，内核在投递终止信号时会直接忽略默认终止动作，导致容器优雅停机指令静默失效。

```mermaid
flowchart TD
    A["外部执行 docker stop"] --> B["Docker Daemon 发送 SIGTERM 至容器 PID 1"]
    B --> C{"PID 1 是否注册 SIGTERM 处理器"}
    C -- "未注册 (普通业务进程常见状态)" --> D["内核按 SIGNAL_UNKILLABLE 忽略信号"]
    D --> E["业务进程继续运行至宽限期结束"]
    E --> F["Daemon 强制发送 SIGKILL (信号 9)"]
    C -- "已注册 (tini 或显式处理程序)" --> G["触发信号处理或向子进程转发"]
    G --> H["业务执行资源清理并正常退出"]
```

读取 `/proc/1/status` 中的十六进制信号掩码字段，可以核验容器首进程的信号捕获与屏蔽状态。

```text
Name:   python3
State:  S (sleeping)
Pid:    1
PPid:   0
SigPnd: 0000000000000000
SigBlk: 0000000000000000
SigIgn: 0000000000001000
SigCgt: 0000000180000002
```

上述位图中，`SigCgt` 低位比特代表已注册捕获的信号。若对应第 15 位（`SIGTERM`，掩码 `0x4000`）为 0，则表明未注册终止处理器，该进程作为 PID 1 时将免疫 `SIGTERM`。

### 1.3 孤儿进程收养与回收责任

除信号豁免外，PID 1 还负责收养命名空间内的全部孤儿进程。当某父进程先于其子进程退出时，失去父进程的子进程会被内核重新挂载至当前命名空间的 PID 1 之下。

孤儿进程后续结束运行时，内核向 PID 1 发送 `SIGCHLD` 并保留其退出状态。若业务主进程未实现针对未知后代的异步收割循环，已退出的孤儿便会滞留为僵尸进程。

这种收养机制严格限定在当前 PID 命名空间边界内部，不会跨命名空间向上传递至宿主机的 `systemd`，从而使容器自身成为局部回收闭环的唯一兜底节点。

## 二、镜像启动指令与进程树形态

容器内究竟由哪一程序占据 PID 1，取决于 `Dockerfile` 中 `ENTRYPOINT` 与 `CMD` 的语法形态。

### 2.1 外壳与直接执行模式

`ENTRYPOINT` 和 `CMD` 均支持 Shell 格式（字符串命令）与 Exec 格式（JSON 字符串数组）。Shell 格式下构建引擎会自动包装为 `/bin/sh -c`，使外壳解释器成为 PID 1。

采用 Exec 格式时，运行时直接通过 `execve` 拉起目标可执行文件，省去中间外壳层，由数组指定的二进制程序直接担任 PID 1。

在镜像元数据层面，Shell 格式最终会被构建引擎固化为 `["/bin/sh", "-c", "<原命令字符串>"]`，通过 `docker image inspect` 即可清晰观测这一改写结果。

```dockerfile
FROM python:3.12-slim AS base
WORKDIR /app
COPY server.py /app/server.py

# 反例：Shell 格式导致 /bin/sh -c 成为 PID 1，信号无法透传
# CMD python3 /app/server.py

# 正例：安装 tini 并采用 Exec 格式，由 tini 担任 PID 1
RUN apt-get update && apt-get install -y --no-install-recommends tini \
    && rm -rf /var/lib/apt/lists/*

STOPSIGNAL SIGTERM
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["python3", "/app/server.py"]
```

以上示例展示了在精简镜像中引入 `tini` 的标准方式：`ENTRYPOINT` 固定前置初始化程序，`CMD` 传入业务入口参数，彻底避开外壳阻断问题。

### 2.2 外壳进程阻断信号传递

当 `/bin/sh -c` 占据 PID 1 时，常见轻量外壳（如 Debian 的 `dash` 或 Alpine 的 BusyBox `ash`）在非交互模式下不会将收到的 `SIGTERM` 转发给前台子进程。

外壳自身既不转发信号，又因 PID 1 身份豁免默认终止，最终表现为 `docker stop` 发出后服务毫无反应，直至超时触发强制强杀。

即使在命令前附加 `exec` 关键字（如 `sh -c "exec python3 app.py"`），也仅是将 PID 1 让渡给业务进程自身，仍无法解决通用孤儿进程回收问题。

### 2.3 入口点与默认命令组合

当镜像同时定义 Exec 格式的 `ENTRYPOINT` 与 `CMD` 时，`CMD` 数组元素会追加至 `ENTRYPOINT` 末尾，合并为最终的启动参数向量。

| 启动配置组合形式 | 实际 PID 1 进程 | 业务主进程位置 | 信号转发与僵尸回收能力 | 适用场景边界 |
| --- | --- | --- | --- | --- |
| Shell 格式 `CMD app` | `/bin/sh -c` | 子进程 (PID > 1) | 既不转发信号也不回收孤儿 | 仅限临时调试镜像 |
| Exec 格式直接启动业务 | 业务进程自身 | 占据 PID 1 | 依赖业务代码手动注册处理 | 单进程且无派生的 Go/Rust 服务 |
| Shell 内嵌 `exec app` | 业务进程自身 | 占据 PID 1 | 可由业务接管信号，无通用收割 | 需环境变量展开的轻量脚本 |
| `tini` 配合 Exec 格式 | `/usr/bin/tini` | 子进程 (PID > 1) | 完整转发信号并循环收割僵尸进程 | 绝大多数生产级容器推荐方案 |

上表对比了四种启动组合的进程树差异。在涉及多进程工作模型或外部命令调用的生产镜像中，使用 `tini` 前置引导具备更高的运维确定性。

## 三、常见信号机制与停止超时链路

容器生命周期管理依托 POSIX 信号完成状态流转。理清停止指令发出至实例销毁的完整链路，有助于合理设置停机窗口。

### 3.1 优雅终止与强制杀死信号

容器停止分为两个阶段。第一阶段由守护进程向 PID 1 发送配置指定的终止信号（默认 `SIGTERM`，编号 15），通知应用停止接收新流量并释放连接与句柄。

第二阶段在等待宽限期届满后触发。若届时主进程仍未退出，运行时将发送不可捕获且不可忽略的 `SIGKILL`（编号 9），由内核直接销毁进程内存空间。

```bash
# 查看镜像声明的停止信号（未显式声明时默认按 SIGTERM 处理）
docker image inspect --format '{{.Config.StopSignal}}' my-app:v1

# 停止容器并指定 15 秒宽限期
docker stop --time 15 app-container

# 检查退出码：143(128+15) 表示响应 SIGTERM，137(128+9) 表示超时强杀
docker inspect --format '{{.State.ExitCode}}' app-container
```

若退出码为 137，说明应用未能在宽限期内响应 `SIGTERM` 退出，进而触发了强制终止，存在事务中断或锁文件残留隐患。

一旦进程被 `SIGKILL` 强行打断，应用层的连接池释放、内存消息队列刷盘以及分布式锁主动摘除回调均无法执行，可能对下游一致性造成扰动。

### 3.2 停止宽限期参数与配置

Docker 默认宽限期为 10 秒，可在镜像与编排多层覆写。镜像内可通过 `STOPSIGNAL` 修改首阶段信号，例如 Nginx 常设为 `SIGQUIT` 以平稳排空连接。

单机运行可通过 `docker stop -t` 临时指定超时；Compose 使用 `stop_grace_period` 字段；Kubernetes 则由 `terminationGracePeriodSeconds`（默认 30 秒）控制总宽限期。

若 PID 1 未能传导信号，无论外层宽限期设为多少秒，整个等待阶段都只会变成无效空耗，反而拖慢滚动发布速度。

### 3.3 宽限期边界假设推导演示

为对齐服务排空耗时与编排超时配置，可基于假设输入参数推导最短安全宽限期。设某无状态服务停机阶段的假设输入如下：

- **假设输入参数**：负载均衡摘除耗时 $T_{lb} = 3\text{ s}$，存量请求排空耗时 $T_{drain} = 12\text{ s}$，缓冲落盘耗时 $T_{flush} = 4\text{ s}$，调度安全余量 $T_{buf} = 5\text{ s}$。

基于上述假设输入，优雅停机所需理论宽限期 $T_{grace}$ 须满足以下边界关系：

$$T_{grace} \ge T_{lb} + T_{drain} + T_{flush} + T_{buf} = 3 + 12 + 4 + 5 = 24\text{ s}$$

若保持 Docker 默认的 10 秒超时，则 $10\text{ s} < 24\text{ s}$，必然触发 `SIGKILL` 强杀。将宽限期调整为 30 秒，方可在该假设边界内保障服务安全退出。

| 信号名称与编号 | 内核默认动作 | PID 1 豁免情况 | 常见触发场景 | 容器退出码映射 |
| --- | --- | --- | --- | --- |
| `SIGTERM` (15) | 终止进程 | 未注册处理器时免疫 | `docker stop` 默认首阶段信号 | 捕获退出 0 或 143 |
| `SIGINT` (2) | 终止进程 | 未注册处理器时免疫 | 前台交互终端 `Ctrl+C` 中断 | 捕获退出 0 或 130 |
| `SIGQUIT` (3) | 终止并转储核心 | 未注册处理器时免疫 | Nginx 优雅关闭或线程转储 | 捕获退出 0 或 131 |
| `SIGCHLD` (17) | 忽略 | 正常投递通知父进程 | 任意子进程或托管孤儿进程退出 | 不导致主进程退出 |
| `SIGKILL` (9) | 强制立即销毁 | 不可豁免且不可捕获 | 宽限期超限或内存溢出强杀 | 固定映射为 137 |

## 四、僵尸进程成因与表项耗尽分析

理解僵尸进程在内核状态机中的残留机制，是评估容器长期运行稳定性与进程配额风险的基础。

### 4.1 进程退出状态与残留结构

子进程调用 `exit()` 终止时，内核会立即回收其用户态内存与打开的文件描述符，但会保留其进程表项（`task_struct`）以记录退出状态码与 CPU 统计信息。

该过渡阶段在 `ps` 命令中显示为 `Z`（或 `defunct`）状态。仅当父进程调用 `wait()` 或 `waitpid()` 读取退出信息后，内核才会注销该 PID 并释放槽位。

因此，僵尸进程积累期间容器的 RSS 物理内存指标通常无明显涨幅，监控面板极易遗漏这一隐蔽隐患，直到进程号配额彻底耗尽才暴露故障。

### 4.2 孤儿进程托管与收割路径

父进程早于子进程退出后，子进程变为孤儿并由容器 PID 1 接管。待孤儿进程终止时，内核向容器 PID 1 发送 `SIGCHLD` 信号等待清理。

普通业务进程即使作为 PID 1，也通常缺少针对非自身直接创建子进程的 `waitpid` 循环，从而使被托管的孤儿退出后长期堆积为僵尸进程。

```python
import os
import signal
import time

def reap_children(signum, frame):
    # -1 表示回收任意已退出子进程，WNOHANG 防止阻塞
    while True:
        try:
            pid, _ = os.waitpid(-1, os.WNOHANG)
            if pid == 0:
                break
        except ChildProcessError:
            break

signal.signal(signal.SIGCHLD, reap_children)

if os.fork() == 0:
    os._exit(0)

time.sleep(2)
```

由于 POSIX 常规信号不支持排队，多子进程同时退出时内核可能合并 `SIGCHLD` 投递，因此处理器内必须采用 `while True` 配合 `WNOHANG` 循环收割至返回 0。

### 4.3 进程号表项耗尽推导演示

僵尸进程几乎不占用户态内存，但会持续占用 PID 号码与 cgroup 进程配额。下面基于假设输入演示进程槽位耗尽的时间窗口推导：

- **假设输入参数**：容器 cgroup 进程限额 $N_{limit} = 4096$，常驻线程及主进程基线占用 $N_{base} = 46$，未回收孤儿僵尸增长速率 $R_{zombie} = 2\text{ 个/分钟}$。

根据上述假设输入参数，可以逐步推导出容器内可用的剩余进程槽位数量与理论耗尽时间窗口，具体计算过程如下：

$$N_{avail} = N_{limit} - N_{base} = 4096 - 46 = 4050\text{ 个}$$

$$T_{exhaust} = \frac{N_{avail}}{R_{zombie}} = \frac{4050}{2} = 2025\text{ 分钟} \approx 33.75\text{ 小时}$$

在以上假设输入下，持续运行约 33.75 小时后容器即达到 `pids.max` 上限，后续所有 `fork` 与健康检查调用均会因 `EAGAIN` 错误而失败。

## 五、tini 核心机制与信号转发

`tini`（Tiny Init）是专为容器构建的轻量级初始化程序，源码精简且无外部动态库依赖，自 Docker 1.13 起已内置集成至引擎的 `docker-init` 组件中。

### 5.1 信号透传与进程组管理

`tini` 启动后占据 PID 1，通过 `exec` 拉起目标业务进程作为其唯一直接子进程，并在主循环中使用 `sigprocmask` 与 `sigtimedwait` 统一拦截常规信号并转发。

这种同步等待与周期轮询相结合的设计，避开了在异步信号处理器中直接操作复杂状态的并发重入风险，使得整个转发循环具备极高的稳定性与可预测性。

针对多进程派生场景，`tini` 提供 `-g` 选项将子进程置于独立进程组并执行 `kill(-child_pid, sig)`，确保所有衍生子进程同步收到终止通知。

```bash
# 查看 tini 支持的运行参数
tini --help

# 启用进程组转发 (-g) 并执行业务服务
/usr/bin/tini -g -- python3 -m uvicorn main:app --host 0.0.0.0 --port 8000

# 作为非 PID 1 子收割器 (-s) 运行并重映射指定退出码 (-e)
/usr/bin/tini -s -e 143 -- /opt/worker/run.sh
```

上述 `-e` 参数可将特定信号导致的退出码重映射为 0，在以信号中止但期望返回正常状态的批处理容器任务中尤为常见。

### 5.2 子进程回收与退出码映射

`tini` 主循环每次迭代均调用 `waitpid(-1, &status, WNOHANG)` 清理命名空间内所有已退出的僵死进程，并严格区分主子进程与其他孤儿进程。

当孤儿进程退出时，`tini` 仅完成资源回收而继续运行。仅当直接主子进程结束时，`tini` 才提取其状态：正常退出原样透传 `WEXITSTATUS`，受信号终止则返回 `128 + WTERMSIG`。

### 5.3 内置初始化与孤儿收割器

在单机启动容器时附加 `--init` 标志，Docker 引擎会自动以只读方式将宿主内置的 `docker-init` 挂载入容器充当 PID 1，无需逐一改造旧镜像。

当 Pod 共享 PID 命名空间使业务处于 PID 2 及更高层级时，可为 `tini` 附加 `-s` 参数调用 `prctl(PR_SET_CHILD_SUBREAPER, 1)`，使其成为局部子收割器就近回收孤儿后代。

## 六、多语言运行时信号处理差异

不同语言运行时及中间件在信号注册、异步回调与进程管理模型上各有侧重，选型时需结合具体运行机制判断。

### 6.1 解释型与编译型语言差异

Python、Node.js 等解释型运行时默认仅注册有限信号处理器。例如 Python 默认捕获 `SIGINT` 触发异常，而 `SIGTERM` 保持默认状态，作为 PID 1 时直接免疫。

Node.js 与异步事件循环框架虽然支持通过 `process.on("SIGTERM")` 注册回调，但若业务代码未显式编写对应监听器，在 PID 1 下同样会静默忽略停机指令。

Go 语言编译生成的二进制内建完整调度器，在启动阶段即为常见信号注册处理表。Go 程序直接担任 PID 1 时可响应 `SIGTERM` 退出，但仍缺少针对第三方孤儿孙进程的通用回收循环。

### 6.2 网关与虚拟机进程模型

Nginx 采用 Master-Worker 架构且内部实现了 `SIGCHLD` 回收逻辑。容器化运行需保持前台模式，并留意 Nginx 默认将优雅停机信号定为 `SIGQUIT`，而 `SIGTERM` 会触发快速关闭连接。

HotSpot JVM 运行时会注册 `SIGTERM` 与 `SIGINT` 以驱动 `ShutdownHook` 回调，因此直接作为 PID 1 可执行优雅关闭；但若通过 `ProcessBuilder` 派生外部脚本产生孤儿，仍缺乏通用收割保障。

### 6.3 进程内显式注册信号处理器

对于无外部子进程派生的 Python 服务，可在入口显式注册 `SIGTERM` 处理器，以事件标志位安全退出。

```python
import signal
import sys
import threading

stop_event = threading.Event()

def handle_shutdown(signum, frame):
    # 信号处理器内仅置位事件，避免执行非异步安全 I/O
    stop_event.set()

signal.signal(signal.SIGTERM, handle_shutdown)
signal.signal(signal.SIGINT, handle_shutdown)

while not stop_event.is_set():
    stop_event.wait(timeout=1.0)

sys.exit(0)
```

即使代码层已注册停机钩子，在可能运行定时脚本或调用外部工具的容器镜像中，前置 `tini` 与代码级钩子协同依然是更稳妥的工程实践。

```json
{
  "State": {
    "Status": "exited",
    "Running": false,
    "ExitCode": 0
  },
  "Config": {
    "Entrypoint": ["/usr/bin/tini", "--"],
    "Cmd": ["python3", "/app/server.py"],
    "StopSignal": "SIGTERM"
  },
  "HostConfig": {
    "Init": true
  }
}
```

通过 `docker inspect` 读取上述元数据结构，可验证 `HostConfig.Init` 是否生效及停止后的 `State.ExitCode` 是否符合预期。

## 七、编排环境配置与僵尸态观测

在容器编排平台中，需将初始化机制、信号类型与优雅宽限期协同写入声明式配置，并配合状态指标开展观测。

### 7.1 编排工具初始化与宽限期

Docker Compose 可在服务节点声明 `init: true` 自动注入初始化进程，并搭配 `stop_signal` 与 `stop_grace_period` 统一控制停机窗口。

在 Kubernetes 中，既可在镜像内封装 `tini`，也可在 Pod 规范开启 `shareProcessNamespace: true`，由基础设施 `pause` 容器担任 PID 1 统一收割僵尸进程。

```yaml
# Docker Compose 服务配置示例
services:
  worker:
    image: registry.example.com/worker:v2.4
    init: true
    stop_signal: SIGTERM
    stop_grace_period: 30s

# Kubernetes Pod 关键规范示例
apiVersion: v1
kind: Pod
metadata:
  name: api-service
spec:
  shareProcessNamespace: true
  terminationGracePeriodSeconds: 30
  containers:
    - name: app
      image: registry.example.com/api:v2.4
      lifecycle:
        preStop:
          exec:
            command: ["/bin/sh", "-c", "sleep 5"]
```

编写 Kubernetes `preStop` 钩子时需注意预算分配：`terminationGracePeriodSeconds` 包含 `preStop` 执行时长，上例中休眠 5 秒后留给应用处理 `SIGTERM` 的窗口为 25 秒。

| 方案选型维度 | 镜像内集成 `tini` | Docker `--init` / Compose `init` | K8s `shareProcessNamespace` | 业务代码原生信号与收割 |
| --- | --- | --- | --- | --- |
| 镜像体积增量 | 增加约 20~30 KB 二进制 | 零镜像增量（运行时注入） | 零镜像增量（依赖 `pause` 容器） | 零外部依赖 |
| 跨平台可移植性 | 最高（不依赖运行时参数） | 依赖宿主机引擎参数配置 | 仅限 Kubernetes 环境 | 受限于各语言运行时差异 |
| 进程隔离安全性 | 独立命名空间完全隔离 | 独立命名空间完全隔离 | 同 Pod 容器间可相互观测进程 | 独立命名空间完全隔离 |
| 孤儿僵尸回收 | `tini` 主循环完整收割 | `docker-init` 主循环完整收割 | `pause` 进程自动接管收割 | 需显式编写 `SIGCHLD` 循环 |

### 7.2 僵尸进程状态观测与排查

排查容器内部僵尸泄漏时，应重点监测两项指标：处于 `Z`（`<defunct>`）状态的进程数趋势，以及容器当前进程数占 cgroup `pids.max` 配额的使用率。

在宿主机执行全局进程查看时，容器内僵尸进程同样可见，其 `PPID` 指向该容器在宿主视角下的首进程，结合 cgroup 路径即可快速定界所属实例。

针对无 `ps` 工具的精简基础镜像（如 `distroless`），可直接读取容器内 `/proc/<pid>/stat` 文件的第三个状态字段，若字符为 `Z` 即可精准识别僵尸进程。

### 7.3 停止阶段状态码审计路径

滚动更新后审计 `State.ExitCode` 或 Pod 的 `lastState.terminated.exitCode`，是检验停机链路是否畅通的直接方式。

若退出码频繁出现 `137` 且停止耗时精确逼近宽限期上限，则表明存在外壳阻断信号、应用未注册处理器或清理超时等问题，需及时修正。

## 八、技术要点总结与上线检查清单

保障容器信号响应与僵尸回收的可靠性，核心在于遵循 Linux 内核 PID 1 语义规范并合理切分进程职责。

### 8.1 核心机制与选型结论

1. **内核豁免效应**：容器 PID 1 受 `SIGNAL_UNKILLABLE` 保护，未显式捕获 `SIGTERM` 的应用将忽略默认终止动作直至强杀。
2. **杜绝外壳遮蔽**：`Dockerfile` 应统一采用 Exec JSON 数组形式声明入口指令，避免 `/bin/sh -c` 阻断信号转发。
3. **委托轻量初始化**：存在子进程派生或使用解释型运行时的生产镜像，推荐前置 `tini` 或开启运行时 `--init` 统一收割孤儿。
4. **宽限期对齐计算**：停机超时应大于负载均衡摘流、存量排空与数据落盘之和，并预留调度安全余量。

### 8.2 构建与发布检查清单

上线前可执行以下命令核验镜像入口、僵尸进程存量及进程配额水位，并逐项确认检查条目：

```bash
# 1. 验证镜像入口是否采用 Exec 数组及 tini 前置
docker image inspect --format '{{json .Config.Entrypoint}} | {{json .Config.Cmd}}' app:latest

# 2. 统计运行中容器内的僵尸进程 (STAT 为 Z) 数量
docker exec app-container ps -eo pid,ppid,stat,comm | awk '$3 ~ /^Z/ {count++} END {print "zombie_count=" count+0}'

# 3. 检查容器 cgroup 当前进程数与上限配额
docker exec app-container sh -c 'cat /sys/fs/cgroup/pids.current /sys/fs/cgroup/pids.max 2>/dev/null || cat /sys/fs/cgroup/pids/pids.current /sys/fs/cgroup/pids/pids.max'
```

- [ ] **入口格式规范**：`Dockerfile` 中 `ENTRYPOINT` 与 `CMD` 均采用 Exec 数组，无未加 `exec` 的外壳脚本包装。
- [ ] **初始化已就绪**：镜像内配置 `tini` 作为 PID 1，或在编排层启用 `init: true`（多级进程树场景附加 `-g`）。
- [ ] **信号掩码核验**：容器内 PID 1 具备对 `SIGTERM` 等目标信号的捕获与转发能力，停止后无异常 137 强杀码。
- [ ] **宽限期自洽**：`STOPSIGNAL`、`preStop` 等待时间与 `terminationGracePeriodSeconds` 比例合理且留有余量。
- [ ] **僵尸态零累积**：长期运行下的 `Z` 状态进程数保持为 0，且 `pids.current` 稳定远低于 `pids.max` 配额。
