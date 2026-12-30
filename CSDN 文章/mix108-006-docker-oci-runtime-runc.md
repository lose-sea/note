# Docker 与 OCI 运行时链路解析：containerd、shim 与 runc 职责划分

> 在现代容器引擎体系中，执行一条 `docker run` 命令并非由单一守护进程直接拉起业务进程，而是沿着客户端、引擎守护进程、高层运行时、垫片进程与底层容器运行时逐级递交控制权。拆解 `containerd`、`shim` 与 `runc` 的职责边界，是理解容器生命周期托管、守护进程热重启以及内核隔离机制落地的基础。

## 一、容器运行时标准与分层解耦架构

早期容器平台将镜像管理、网络配置、卷挂载与进程拉起全部耦合在单一引擎进程内，导致底层升级或引擎重启会直接波及运行中的业务容器。为消除这种强耦合，云原生社区逐步确立了“高层编排与镜像管理”同“底层内核隔离执行”分离的分层架构。

### 1.1 OCI运行时与镜像规范

开放容器倡议（OCI）定义了容器生态最核心的两项开放标准，即镜像规范（Image Spec）与运行时规范（Runtime Spec），使不同上层平台能够复用同一套底层执行器。

镜像规范约定了镜像清单（Manifest）、配置文件（Config）以及分层文件系统压缩包（Layer Tarball）的哈希组织形式，确保跨引擎拉取与校验的一致性。

运行时规范则定义了容器在宿主机上的文件系统布局（Filesystem Bundle）与 `config.json` 配置格式，并明确了 `create`、`start`、`state`、`kill`、`delete` 五个标准生命周期状态机。

### 1.2 Docker引擎分层与边界

自 Docker 1.11 版本起，原有的单体 `dockerd` 守护进程被逐步拆解为引擎控制面与运行时数据面两部分，底层容器执行职责全面下沉至独立的 `containerd` 与 `runc`。

当前典型架构中，各组件按职责严格分层协作，上游模块仅通过标准化 RPC 或规范文件向下游传递意图，不再直接操作 Linux 内核系统调用。

```mermaid
flowchart TD
    A["docker CLI (用户终端指令)"] -->|"REST API / docker.sock"| B["dockerd (Docker 引擎守护进程)"]
    B -->|"gRPC / containerd.sock"| C["containerd (高层容器运行时)"]
    C -->|"fork + shimv2 TTRPC"| D["containerd-shim-runc-v2 (容器垫片)"]
    D -->|"CLI 调用 + config.json"| E["runc (OCI 底层运行时)"]
    E -->|"clone / pivot_root / cgroups"| F["容器 PID 1 业务进程"]
    E -.->|"创建完成即退出"| D
```

如上图所示，`runc` 仅在容器创建阶段短暂运行，当完成命名空间隔离与业务进程替换后便立即退出，后续容器的长期状态托管与标准流转发均交由 `shim` 进程负责。

| 组件名称 | 常驻形态 | 核心职责 | 通信协议与接口 | 故障影响范围 |
| --- | --- | --- | --- | --- |
| dockerd | 系统常驻守护进程 | 解析 CLI 请求、构建镜像、管理网络与卷 | HTTP REST over Unix Socket | 新请求失败，已运行容器不受影响 |
| containerd | 系统常驻守护进程 | 镜像拉取、Snapshotter 存储管理、任务调度 | gRPC over Unix Socket | 无法新建或停止容器，垫片继续保活 |
| containerd-shim-runc-v2 | 随容器或 Pod 常驻 | 托管容器进程、接管 stdio、上报退出状态 | TTRPC over Unix Socket | 单容器或同组容器失联与退出回收异常 |
| runc | 一次性短生命周期进程 | 解析 OCI Bundle、配置内核隔离、启动首进程 | 命令行参数与标准错误输出 | 仅影响当前容器的创建、exec 或销毁动作 |
| 容器业务进程 | 孤儿化后挂靠在垫片下 | 执行应用业务逻辑，作为命名空间内 PID 1 | 业务监听端口与标准流管道 | 触发垫片捕获退出码并上报给上层 |

## 二、请求下发至运行时守护进程

当终端提交创建并运行容器的指令时，控制流首先经过 `dockerd` 的参数校验与资源编排，随后转化为面向 `containerd` 的标准容器任务指令。

### 2.1 守护进程gRPC通信

`docker` 命令行工具通过本地 `/var/run/docker.sock` 向 `dockerd` 发送包含镜像名称、端口映射、环境变量与资源配额的 HTTP POST 请求。

`dockerd` 接收请求后，优先处理自身维护的网络命名空间分配与存储卷绑定，随后通过内置的 gRPC 客户端连接 `/run/containerd/containerd.sock`。

在这种分工下，`dockerd` 扮演面向终端与编排脚本的适配层，而真正的容器实例化状态机则完全委托给 `containerd` 内部的任务服务（Task Service）推进。

### 2.2 命名空间与镜像元数据

为了防止不同上层客户端之间的容器与镜像记录相互污染，`containerd` 原生支持多租户逻辑隔离的命名空间（Namespace）机制。

默认情况下，由 `dockerd` 管理的容器与镜像全部落入 `moby` 命名空间，而 Kubernetes CRI 插件管理的资源则落入 `k8s.io` 命名空间。

以下命令可用于在宿主机上查看当前 `containerd` 实例中的逻辑命名空间划分及对应的容器元数据列表。

```bash
# 查看 containerd 内部注册的逻辑命名空间
ctr namespaces ls

# 指定 moby 命名空间查看由 Docker 引擎创建的容器记录
ctr -n moby containers ls

# 查看当前正在运行的任务（Task）与对应的宿主机 PID
ctr -n moby tasks ls
```

通过 `ctr` 工具可以直接绕过 `dockerd` 观测到底层任务状态，这在验证引擎接口卡顿与底层运行时异常的归因边界时非常有效。

### 2.3 任务调度与快照准备

`containerd` 在内部将静态定义与动态运行态拆分为两个独立概念：Container 对象仅保存镜像引用、运行时类型与 OCI 配置元数据，而 Task 对象才代表宿主机上真实运行的进程集合。

在真正拉起进程前，`containerd` 会依次调用 Content Service 校验镜像层摘要，调用 Snapshotter 插件准备可写根文件系统挂载点，并生成符合 OCI 规范的运行时目录结构。

```text
/run/containerd/io.containerd.runtime.v2.task/moby/<container-id>/
├── address          # 记录 shim 监听的 TTRPC Unix Socket 地址
├── config.json      # 传递给 runc 的标准 OCI 运行时配置文件
├── init.pid         # 容器主进程在宿主机视角下的 PID
├── log.json         # shim 异常或标准流诊断日志文件
├── rootfs/          # 经过联合挂载后暴露给容器的根目录视图
└── work/            # 临时状态与锁文件目录
```

上述目录中的 `address` 文件是 `containerd` 与垫片进程重建联系的关键凭证，即便 `containerd` 自身发生重启，也能依据该地址重新连接正在运行的垫片。

## 三、shim进程驻留与生命周期接管

如果 `containerd` 直接作为容器进程的父进程，一旦升级或重启 `containerd`，其名下所有子进程都将失去管理句柄甚至被连带终止。引入 `shim` 垫片层正是为了彻底解耦管理平面与容器进程树。

### 3.1 无守护进程依赖的进程托管

当 `containerd` 决定启动一个 Task 时，会按配置拉起对应版本的垫片二进制文件（如 `containerd-shim-runc-v2`），并立即将其设置为独立会话首领或交由进程收割者接管。

随后，垫片调用 `runc` 完成容器初始化并退出，`runc` 创造出来的容器首进程被重新收养（Reparent）到 `shim` 进程名下。

通过设置 Linux 内核的 `PR_SET_CHILD_SUBREAPER` 标志，`shim` 成为容器进程树的局部父节点，即使 `dockerd` 与 `containerd` 双双停止服务，容器进程依然保持健康运行。

在宿主机上执行 `ps -ef | grep containerd-shim` 或 `pstree -ps <shim_pid>` 可以直观确认：宿主机 PID 1（通常为 `systemd`）直接挂载 `containerd` 与各个 `containerd-shim-runc-v2`，而容器业务进程全部收拢在垫片分支之下。

### 3.2 标准流管道与退出码回收

容器运行时需要持续输出标准输出（stdout）与标准错误（stderr），同时接收来自 `docker attach` 或 `docker exec` 的标准输入（stdin）交互流。

`containerd` 在调用垫片创建任务前，会在本地建立具名管道（FIFO）并把管道描述符移交给 `shim`。当容器内进程写入日志时，数据流经垫片转发至管道消费端，避免因上层进程短暂离线造成缓冲区写满阻塞。

此外，在容器主进程意外崩溃或被外部信号终止时，`shim` 作为直接父进程能够第一时间通过 `wait4` 系统调用捕获精确的退出状态码并写入本地状态文件，防止僵尸进程堆积。

```dockerfile
FROM alpine:3.20

# 安装最小化运行时工具，用于演示信号转发与退出码捕获
RUN apk add --no-cache tini python3

# 明确声明终止信号，确保上层停止指令可穿透至业务进程
STOPSIGNAL SIGTERM

# 使用 exec 数组形式启动，避免中间 shell 吞掉 TERM 信号
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["python3", "-c", "import signal,time,sys; signal.signal(signal.SIGTERM, lambda s,f: sys.exit(143)); time.sleep(3600)"]
```

若镜像中使用了 Shell 形式的 `CMD` 且未处理信号透传，`docker stop` 下发的 `SIGTERM` 往往无法抵达子进程，导致垫片在等待宽限期超时后被迫追加 `SIGKILL` 强制回收，最终退出码变为 `137` 而非优雅退出的 `143`。

### 3.3 shimv2协议与多容器复用

在早期的 shim v1 架构中，每个容器对应一个独立的 `containerd-shim` 进程；在 Kubernetes Pod 场景下，一个包含 Pause 容器与两个业务容器的 Pod 需要额外消耗三个常驻垫片进程。

为降低高密度部署下的进程数量与内存开销，`containerd` 从 1.2 版本开始全面推行基于 TTRPC（精简版 gRPC）的 shim v2 规范。

在 shim v2 模型中，多个逻辑关联的容器（例如同一 Pod 沙箱内的多个容器）可以共享同一个 `containerd-shim-runc-v2` 进程实例，由单个垫片通过内部协程与事件循环统一接管多个任务的生命周期与日志流。

## 四、runc创建容器与内核隔离落地

`runc` 是真正负责把声明式文本配置转化为 Linux 内核隔离边界的执行器。理解其内部阶段划分，有助于精准定位容器启动卡死或挂载权限报错的根因。

### 4.1 OCI配置生成逻辑

无论上层使用 `dockerd` 还是 CRI 接口，最终都需要由 `containerd` 将请求参数合并镜像默认配置后，序列化为一份标准的 `config.json` 置于 Bundle 根目录。

`runc` 本身完全不具备镜像拉取或网络插件管理能力，它仅认准当前工作目录下的 `config.json` 以及对应的 `rootfs` 子目录。

```json
{
  "ociVersion": "1.0.2-dev",
  "process": {
    "terminal": false,
    "user": { "uid": 0, "gid": 0 },
    "args": ["/usr/local/bin/app", "--port=8080"],
    "cwd": "/"
  },
  "root": {
    "path": "rootfs",
    "readonly": false
  },
  "linux": {
    "namespaces": [
      { "type": "pid" },
      { "type": "network" },
      { "type": "mount" },
      { "type": "uts" }
    ],
    "resources": {
      "memory": { "limit": 536870912 }
    }
  }
}
```

在这份精简版 `config.json` 中，`linux.namespaces` 明确列出了需要隔离的内核视图，而 `linux.resources.memory.limit` 则指定了 512 MiB 的硬性内存限制，后续将由 `runc` 写入 cgroup 文件系统。

### 4.2 命名空间与cgroup构建

`runc` 将容器拉起拆分为两步执行：`runc create` 负责环境准备，`runc start` 负责放行业务指令，中间通过同步管道（Sync Pipe）与状态文件协调时序。

在 `create` 阶段，`runc` 首先根据 `config.json` 在宿主机创建相应的 cgroup 目录并写入 CPU、内存限额，随后通过 `clone` 系统调用创建带有新 PID、Mount、UTS、IPC 等命名空间的子进程。

为确保在未切换根文件系统前即可应用安全策略，初始化子进程会在内部依次执行 `pivot_root` 替换挂载树、丢弃多余 Capabilities 权限并加载 Seccomp 系统调用过滤规则，最后阻塞在同步管道读端等待发令。

| 生命周期阶段 | 触发命令或RPC | 关键内核动作 | OCI状态值 | 常见阻塞或失败诱因 |
| --- | --- | --- | --- | --- |
| 初始化创建 | runc create | 创建 cgroup、clone 隔离命名空间、执行 pivot_root | creating -> created | 挂载路径不存在、Seccomp 策略语法非法或权限不足 |
| 放行执行 | runc start | 向同步管道写入指令、触发 execve 加载目标二进制 | running | 入口二进制缺少执行权限、动态链接库缺失 |
| 附着与状态查询 | runc state / exec | 读取 state.json、通过 setns 切入目标命名空间 | running | 容器内路径找不到交互 Shell 或 cgroup 内存已触顶 |
| 信号终止 | runc kill | 向容器主进程发送指定信号（如 SIGTERM 或 SIGKILL） | stopped | 业务进程忽略 SIGTERM 导致外部停止等待超时 |
| 资源清理 | runc delete | 清理 cgroup 控制组目录、删除临时状态记录与锁 | 无（状态移除） | 残留不可中断睡眠（D 状态）进程导致目录忙 |

### 4.3 进程替换与子进程回收

当上层收到 `created` 状态确认、确认网络插件已完成网卡插入（如 veth pair 移入容器网络命名空间）后，垫片才正式调用 `runc start`。

收到启动信号后，处于阻塞等待状态的初始化子进程立即调用 `execve` 系统调用，将自身进程映像彻底替换为 `config.json` 中指定的业务入口程序。

至此，业务进程正式接管容器内的 PID 1 席位，而宿主机上的 `runc` 引导进程在确认 `execve` 成功返回后随即退出，并将退出信息留给早先准备好的 `shim` 进程继续看护。

## 五、镜像快照挂载与只读根文件系统

容器能够实现秒级启动的核心前提之一，在于无需每次都完整拷贝数百兆甚至数吉字节的镜像文件，而是依赖存储驱动与联合挂载技术按需拼装根文件系统。

### 5.1 存储快照器抽象机制

在早期的 Docker 架构中，图形驱动（GraphDriver）与镜像格式强绑定在引擎代码中；而在 `containerd` 体系下，这一能力被重构为标准化的 Snapshotter 接口。

Snapshotter 将镜像的每一层抽象为只读快照（Committed Snapshot），并在容器实例化时在其顶端追加一个轻量级的可读写活动快照（Active Snapshot）。

当配置多个底层存储驱动（如 `overlayfs`、`devmapper`、`zfs` 或延迟拉取类的 `stargz`）时，`containerd` 只需调整配置即可无缝切换，上层的调度与垫片交互协议无需任何改动。

### 5.2 联合挂载视图构建

在主流 Linux 发行版上，`overlayfs` 是最为普遍的默认 Snapshotter 实现。它将各镜像层目录串接为只读的 `lowerdir`，把容器运行期写入目录设为 `upperdir`，并借助 `workdir` 保证原子性重命名。

在 `/etc/docker/daemon.json` 中通常需同步声明 `"storage-driver": "overlay2"`、`"default-runtime": "runc"` 与 `"containerd": "/run/containerd/containerd.sock"`，并建议将 `exec-opts` 设为 `native.cgroupdriver=systemd`，确保存储驱动与控制组策略一致。

以下命令可观测容器运行时的根文件系统联合挂载参数及快照层级对应关系。

```bash
# 查看宿主机上挂载类型为 overlay 的容器根文件系统详情
mount -t overlay | grep -E "lowerdir=|upperdir="

# 查询指定容器在 containerd 中的只读与活跃快照对应关系
ctr -n moby snapshots ls

# 验证快照目录在合并挂载后的磁盘占用情况
df -hT /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs
```

通过观测 `mount -t overlay` 输出的挂载选项，可以清晰分辨哪些层来自公共镜像缓存，哪些文件变更落在了容器独占的可写上层目录中，为排查磁盘空间异常膨胀提供直接依据。

## 六、全链路故障排查与进程树观测

在多进程串联的运行时链路中，容器出现“卡在 Creating”、“无法删除”或“重启后状态失步”时，必须按链路层级自上而下定位断点，而非盲目重启整个守护进程。

### 6.1 进程树与套接字定位

面对容器操作无响应的情况，首要步骤是排查 `dockerd`、`containerd` 与目标 `shim` 之间的进程存活状态以及 Unix Socket 通信连通性。

如果 `docker ps` 挂起但业务容器端口仍正常响应请求，通常意味着 `dockerd` 与 `containerd` 之间的 gRPC 会话或锁资源发生阻塞，此时底层垫片与业务进程本身仍处于健康状态。

可以通过检查 `/run/containerd` 下的状态目录与 `/proc` 进程树，直接读取垫片套接字及底层 `init.pid` 文件，绕开阻塞的上层代理验证容器真实活跃度。

### 6.2 shim僵死与标准流阻塞

在某些高并发日志输出场景下，如果日志采集端处理缓慢，且容器的 stdout 管道被垫片同步等待消费，可能导致容器业务进程在写入标准输出时进入阻塞态。

另一种常见异常是容器主进程已终止，但存在挂起在内核不可中断睡眠态（D 状态）的子进程或未卸载的网络存储挂载点，这会造成 `runc delete` 在清理 cgroup 时长时间挂起。

在编写自动化巡检工具时，可通过读取 `/proc` 文件系统核对垫片与容器进程的隶属关系及状态码，如下方 Python 诊断脚本所示。

```python
from pathlib import Path


def inspect_proc_relation(pid: int) -> dict[str, str]:
    """读取 /proc/<pid>/status 中的进程名、状态及父进程编号。"""
    status_path = Path(f"/proc/{pid}/status")
    if not status_path.exists():
        return {"error": f"pid {pid} not found"}

    wanted = {"Name", "State", "PPid", "VmRSS"}
    result: dict[str, str] = {}
    for line in status_path.read_text(encoding="utf-8").splitlines():
        key, _, val = line.partition(":")
        if key in wanted:
            result[key] = val.strip()
    return result


if __name__ == "__main__":
    print(inspect_proc_relation(1))
```

这段脚本无需依赖第三方库即可直接解析指定 PID 的状态与常驻内存（`VmRSS`）。在排查链路上结合 `init.pid` 传入对应进程号，即可快速判别容器主进程是否已进入 `Z (zombie)` 或 `D (disk sleep)` 异常状态。

### 6.3 命令行工具诊断方法

当 `docker` CLI 出现超时或元数据不同步时，建议按照“底层到上层”的逆向顺序使用原生诊断命令缩窄问题边界。

首先使用 `runc --root /run/containerd/runc/moby list` 检查底层 OCI 状态机中是否仍残留孤立记录；若状态已退出但上层未清理，则说明 `shim` 退出事件未能成功送达 `containerd`。

其次结合 `journalctl -u containerd --since "10 minutes ago"` 检索 TTRPC 断开或快照锁超时日志，确认是否是底层磁盘 I/O 抖动或 `overlayfs` 元数据锁竞争引发了连环超时。

## 七、参数调优模型与资源开销推导

在规划单台宿主机的容器部署密度时，除了计算业务应用自身的 CPU 与内存预算，还需将运行时守护进程、垫片常驻内存以及并发启动时的瞬时开销纳入容量规划模型。

### 7.1 单容器垫片内存推导

为了量化不同垫片复用策略对宿主机资源的实际占用，以下通过**假设输入**进行理论推导演示，不代表特定硬件环境的实测数值。

假设单台宿主机计划运行 $N = 200$ 个容器，每个容器独立配置内存限额。同时假设单个 `containerd-shim-runc-v2` 进程在轻载下的常驻内存（RSS）约为 12 MiB，而 `runc` 仅在启动瞬时存在、稳态常驻内存为 0 MiB。

若采用单容器单垫片模式（`1:1`），200 个容器对应的垫片内存总开销为：

$$M_{\text{shim,1:1}} = 200 \times 12\text{ MiB} = 2400\text{ MiB} \approx 2.34\text{ GiB}$$

若在 Pod 编排场景下平均每个 Pod 包含 4 个容器并开启垫片复用，全机共需 50 个垫片实例，假设单复用垫片增加少量协程缓冲区后 RSS 升至 15 MiB，则总垫片内存开销降至：

$$M_{\text{shim,pod}} = 50 \times 15\text{ MiB} = 750\text{ MiB} \approx 0.73\text{ GiB}$$

由此可见，在高密度微服务或大量 Sidecar 共存的节点上，shim v2 的组内进程复用机制能够显著收敛非业务控制面的内存占用。

### 7.2 并发启动耗时分解模型

当节点同时拉起大批量容器时，启动耗时不仅取决于镜像体积，还受制于全链路串行阶段中的锁竞争与系统调用密度。

为了便于运维体系对启动延迟进行结构化归因，可以将单次容器冷启动耗时抽象为由快照、垫片、OCI 创建及业务就绪四部分构成的指标模型，并以 SQL 结构化记录各阶段耗时数据。

```sql
CREATE TABLE runtime_launch_audit (
    container_id   VARCHAR(64) PRIMARY KEY,
    runtime_name   VARCHAR(32) NOT NULL,
    snapshot_ms    INTEGER NOT NULL,
    shim_spawn_ms  INTEGER NOT NULL,
    runc_create_ms INTEGER NOT NULL,
    runc_start_ms  INTEGER NOT NULL
);

SELECT
    runtime_name,
    COUNT(*) AS sample_count,
    ROUND(AVG(snapshot_ms + shim_spawn_ms + runc_create_ms + runc_start_ms), 2) AS avg_total_ms
FROM runtime_launch_audit
GROUP BY runtime_name;
```

上述示例结构可用于收集与聚合假设测试中的阶段耗时统计：当 `snapshot_ms` 偏高时应重点排查磁盘 I/O 与镜像层数；当 `runc_create_ms` 突出时则需检查宿主机 `cgroup` 树深度及安全策略复杂度。

### 7.3 高密度场景运行时选型

在多租户混合部署或强隔离需求场景下，`containerd` 借助统一的 shim v2 协议，允许在同一个集群内按工作负载安全级别灵活挂载多种底层运行时。

| 运行时模式 | 单容器或单组垫片常驻内存(假设输入) | 进程复用粒度 | 启动链路额外开销 | 适用场景边界 |
| --- | --- | --- | --- | --- |
| runc v1 历史模式 | 约 10～14 MiB / 容器 | 单容器单垫片，无复用 | 每容器均需独立拉起常驻垫片 | 旧版本维护环境，新部署不建议继续沿用 |
| containerd-shim-runc-v2 单容器 | 约 12 MiB / 容器 | 单容器独立垫片 | 极低，仅 TTRPC 握手与管道初始化 | 常规 Docker 单机部署与独立服务节点 |
| containerd-shim-runc-v2 组内复用 | 约 15 MiB / 组（以每组 4 容器计） | 同沙箱多容器共享垫片 | 组内新增容器免去重复进程创建 | Kubernetes 高密度微服务与 Sidecar 架构 |
| 安全沙箱运行时（如 Kata 垫片） | 约 30～128 MiB / 沙箱（含微虚拟机） | 按沙箱实例复用 | 需初始化独立客户机内核与虚拟化设备 | 不可信第三方代码执行与多租户强隔离场景 |

在 Kubernetes 环境中，只需声明对应的 `RuntimeClass` 并确保节点 `containerd` 已注册相应处理程序，即可在无需修改应用镜像的前提下完成运行时切换。

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: runc-standard
handler: runc
overhead:
  podFixed:
    memory: "24Mi"
    cpu: "25m"
```

在资源调度清单中配置 `overhead.podFixed` 后，调度器会在计算节点剩余容量时自动扣减垫片与沙箱基线开销，防止极端高密度调度下出现控制面内存挤占导致的节点 OOM。

## 八、核心要点总结与上线检查清单

梳理完从上层请求到内核隔离的完整调用链后，可以将其沉淀为清晰的技术认知框架与标准化的生产上线核对条目，以便日常运维与架构评审参考。

### 8.1 分层链路核心技术要点

1. **职责边界清晰解耦**：`dockerd` 负责上层交互与网络卷编排，`containerd` 掌控镜像与任务状态机，`shim` 驻留保活并接管标准流，`runc` 仅执行一次性内核隔离构建即退出。

2. **业务连续性保障机制**：得益于 `shim` 进程对子进程树的收养机制与 `address` 套接字持久化，重启 `dockerd` 或升级 `containerd` 时运行中的容器不会发生中断。

3. **存储与运行态分离**：镜像静态分层由 Snapshotter 管理，容器动态挂载借助 `overlayfs` 组合 `lowerdir` 与 `upperdir`，`runc` 仅消费生成好的 OCI `config.json` 目录。

4. **故障定位逐层下探**：出现超时或卡死时应先通过 `ctr` 与 `runc list` 验证底层状态，再结合 `/proc` 进程树与 `journalctl` 判断断点究竟在引擎、垫片还是内核 cgroup。

### 8.2 生产环境上线检查清单

- **Cgroup 驱动一致性校验**：确认 `/etc/docker/daemon.json`、`/etc/containerd/config.toml` 与宿主机 `kubelet` 均统一使用 `systemd` 驱动，避免混合驱动引发资源统计分裂或节点不稳定。
- **垫片版本与复用确认**：核查运行环境中是否已全面启用 `io.containerd.runc.v2` 运行时插件，避免旧版 v1 垫片在高并发下消耗过量进程数与内存句柄。
- **日志轮转与管道防堵**：为 `json-file` 日志驱动配置明确的 `max-size` 与 `max-file` 限额，防止容器高频打印日志耗尽磁盘并阻塞标准流管道。
- **优雅退出信号验证**：确保镜像入口采用 `exec` 数组格式或轻量级 `init` 进程（如 `tini`），保证 `SIGTERM` 信号可经由 `shim` 准确抵达业务主进程。
- **存储驱动与内核兼容**：确认宿主机运行在稳定支持 `overlay2` 的内核版本之上，并为 `/var/lib/containerd` 与 `/var/lib/docker` 规划独立分区与磁盘水位告警。
- **容灾恢复演练准备**：在变更窗口提前验证 `systemctl reload/restart docker` 与 `containerd` 期间业务容器的在线保持能力，确保无配置回退风险。
