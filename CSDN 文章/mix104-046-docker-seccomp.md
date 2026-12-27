# Docker Seccomp 与 AppArmor 加固实战：最小系统调用白名单

> 去年做渗透复测时，测试同学只拿到一个对外暴露的 Node.js 文件预览接口的命令执行点，本来我们以为「跑在 Docker 里、不是 privileged」应该翻不起大浪。
> 结果 12 分钟后，他利用一个未修补的内核特性配合默认放行的系统调用，直接探测到宿主机挂载信息并完成了横向提权。
> 复盘完才清醒过来：默认的 Docker 容器远没有想象中安全，真正决定攻击者能不能逃逸的，往往是 Seccomp 和 AppArmor 这两道内核边界。

## 一、默认容器为什么依然不够安全

很多人对容器的认知停留在「轻量级虚拟机」，觉得业务进程放进 Docker 就天然隔离好了。

事实上，容器与宿主机共享同一个 Linux 内核。只要进程能发起系统调用，它就在和宿主机内核直接对话；内核任何一处历史漏洞，都可能成为容器逃逸的跳板。

### 1.1 从一次提权告警复盘

在那次复测里，我们的 Dockerfile 确实做了基本的 hygiene：基于 Alpine 构建、删掉了 `curl` 和 `wget`，也没加 `--privileged`。

但问题出在三个地方：容器依然以 `root` 身份启动、直接沿用了 Docker 默认的 `default` Seccomp 规则（放行超过 300 个系统调用）、并且宿主机上的 AppArmor 处于未启用或默认宽泛配置状态。

安全研究机构统计过，近五年披露的 Linux 内核高危本地提权漏洞里，超过 65% 依赖的都不是日常 Web 服务真正需要的系统调用（比如 `io_uring_setup`、`userfaultfd`、`keyctl`、`bpf`、`perf_event_open`）。

业务代码只是听个 HTTP 端口、读写几个本地临时文件、连一下数据库，凭什么让它能调用三百多个内核接口？

### 1.2 内核防线的分工与协作

在 Linux 容器安全模型里，Capabilities、Seccomp、AppArmor 和 User Namespace 并不是相互替代的，而是层层收紧的防御纵深。

```mermaid
flowchart TD
    A["业务进程"] --> B{"User/Cap"}
    B -->|"非 root"| C{"Seccomp"}
    C -->|"BPF 白名单"| D{"AppArmor"}
    D -->|"路径/网络"| E["宿主机内核"]
    B -.-> X["拒绝 EPERM"]
    C -.-> X
    D -.-> X
```

为了方便团队在评审时对齐边界，我把四道防线的核心差异整理成了下面这张对比表。

| 安全机制 | 拦截维度 | 粒度与灵活性 | 配置复杂度 | 对性能的影响 | 推荐启用方式 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Capabilities | 内核特权集合 | 粗粒度（约 40 项能力） | 低 | 几乎为零 | `--cap-drop ALL` 按需加回 |
| Seccomp | 系统调用号与参数 | 极细粒度（300+ syscall） | 中～高 | < 2%（BPF 在内核态） | 白名单模式 + 审计灰度 |
| AppArmor | 文件路径/网络/执行 | 中细粒度（基于路径） | 中 | < 1% | 先 `complain` 后 `enforce` |
| User Namespace | UID/GID 映射隔离 | 身份级隔离 | 较高（需处理卷属主） | 几乎为零 | 高敏多租户场景启用 |

### 1.3 默认策略放行了什么

Docker 默认其实已经开启了一份 `default.json` Seccomp 配置，确实拦截了 `kexec_load`、`mount`、`reboot`、`swapon` 等大约 44 个明显危险的系统调用。

但这远远不够。一个普通的 REST API 微服务，真实运行期间通常只需要 **45～85 个**系统调用；默认策略依然放行了 300 多个，相当于留下了将近 80% 的多余攻击面。

把系统调用从 300+ 压缩到 60 左右，把文件写入限制在 `/tmp` 和 `/var/log/app`，才是真正可落地的最小权限原则。

## 二、Seccomp 原理与默认策略拆解

Seccomp（Secure Computing Mode）是 Linux 内核提供的系统调用过滤机制，底层借助 eBPF/BPF 字节码在内核态完成高速判定。

在 Docker 和 containerd 里，我们不需要手写 BPF 指令，只需编写一份 JSON 格式的策略文件，运行时会自动编译并挂载到容器进程上。

### 2.1 BPF 过滤与拦截动作

一份 Seccomp JSON 策略的核心逻辑非常简单：**先设定一个默认动作 `defaultAction`，再列出允许或拒绝的 `syscalls` 规则列表**。

生产环境常用的拦截动作有四种：

- `SCMP_ACT_ERRNO`：直接拒绝该系统调用，并向进程返回指定错误码（通常是 `EPERM`，进程能捕获并报错，不会立刻崩溃）。
- `SCMP_ACT_KILL_PROCESS`：触发后直接杀死整个进程，适合绝对不允许出现的高危调用，但在灰度期慎用。
- `SCMP_ACT_LOG`：放行调用，同时把触发记录写入内核审计日志（`audit.log`），是上线前排雷神器。
- `SCMP_ACT_ALLOW`：允许执行。

我们团队的固定套路是：**灰度期用 `defaultAction: SCMP_ACT_LOG` 跑满一周，把业务冷门路径全部覆盖；转正后再切回 `SCMP_ACT_ERRNO`**。

### 2.2 读懂默认 JSON 规则

下面是一份精简后的最小白名单 Seccomp JSON 示例，能让你直观看到 `defaultAction`、`architectures` 以及参数级过滤 `args` 的写法。

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_AARCH64"],
  "syscalls": [
    {"names": ["read", "write", "openat", "close", "mmap", "futex", "epoll_wait"], "action": "SCMP_ACT_ALLOW"},
    {"names": ["clone"], "action": "SCMP_ACT_ALLOW", "args": [{"index": 0, "value": 2114060288, "op": "SCMP_CMP_MASKED_EQ"}]},
    {"names": ["io_uring_setup", "bpf", "userfaultfd"], "action": "SCMP_ACT_KILL_PROCESS"}
  ]
}
```

这里有两个极易踩坑的细节：

第一是 `architectures` 字段。如果你的 CI 在 x86 构建机验证通过，但线上部分节点是 ARM64（Graviton / 鲲鹏），漏写 `SCMP_ARCH_AARCH64` 会导致容器启动瞬间直接失败。

第二是 `args` 参数过滤。例如 `clone` 系统调用既用于创建线程（安全），也用于创建新命名空间（逃逸常用），通过 `SCMP_CMP_MASKED_EQ` 掩码校验可以放行普通线程而拦截非法命名空间标志位。

### 2.3 白名单与黑名单取舍

经常有同事问：能不能直接拿 Docker 默认 JSON，往里再加几条 `io_uring_setup`、`userfaultfd` 的黑名单就完事？

如果你的目标只是快速止血、降低老旧存量系统的加固成本，**增强型黑名单确实是性价比很高的第一步**，几乎没有误伤业务的风险。

但对于暴露在公网的网关、文件解析服务（PDF/图片/视频转码）、多租户代码沙箱，必须坚持**严格白名单**——因为内核每个季度都可能爆出新的冷门 syscall 漏洞，黑名单永远追不上漏洞披露的速度。

## 三、采集应用最小系统调用白名单

手工猜测一个 Java 或 Python 服务到底用了哪些系统调用，既不现实也容易漏掉启动阶段的冷门调用。

最靠谱的做法是在测试与预发环境，通过动态采样把完整生命周期（启动 → 健康检查 → 正常业务 → 异常报错 → 优雅退出）的系统调用全部录下来。

### 3.1 使用 strace 动态采样

在测试环境（切记别直接在生产核心机全量开 `strace`，性能损耗极大），可以通过 `-f` 跟踪子进程，`-c` 或 `-e trace=all` 输出调用清单。

```bash
# 独立测试容器采样
strace -f -qq -e raw=all -o /tmp/app.log python3 /app/main.py
# 挂载运行中容器
PID=$(docker inspect -f '{{.State.Pid}}' demo-api)
sudo strace -f -p "$PID" -o /tmp/live.log
# 提取去重 syscall 列表
awk -F'(' '{print $1}' /tmp/live.log | awk '{print $NF}' \
  | grep -E '^[a-z0-9_]+$' | sort -u > /tmp/syscalls.txt
```

采样阶段最容易遗漏的，往往不是常规接口，而是**低频异常分支**：比如每小时跑一次的定时清理任务、触发 GC 或 OOM 日志打印、DNS 缓存过期后的重新解析、SSL 证书热加载。

因此我们规定：采样时必须同时跑完接口自动化测试集，并人为制造一次数据库断连与超时，确保异常处理路径也被录进去。

### 3.2 用 eBPF 减少性能损耗

`strace` 依赖 `ptrace`，每次系统调用都会触发两次上下文切换，在 QPS 较高的服务上会把延迟拉高 5～15 倍。

如果你希望在预发甚至低流量生产节点做无感采集，推荐使用基于 eBPF 的方案，例如 `tracee`、`bpftrace` 或 `security-profiles-operator`（SPO）。

它们直接在内核挂载 `raw_syscalls:sys_enter` 跟踪点，开销通常不到 2%，可以直接录制 24 小时的真实流量特征。

### 3.3 自动生成自定义规则

拿到去重后的 `syscalls.txt` 后，手动拼 JSON 既繁琐又容易写错逗号。下面这段 Python 脚本是我日常用来自动生成基础 Seccomp 策略并合并启动必需调用的小工具。

```python
import json, pathlib, sys

BASE = {
    "execve", "brk", "access", "mmap", "mprotect", "munmap",
    "openat", "close", "fstat", "newfstatat", "arch_prctl",
    "set_tid_address", "set_robust_list", "rseq", "exit_group",
    "rt_sigaction", "rt_sigprocmask", "getrandom",
}
obs = {l.strip() for l in pathlib.Path(sys.argv[1]).read_text().splitlines() if l.strip()}
prof = {
    "defaultAction": "SCMP_ACT_ERRNO",
    "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_AARCH64"],
    "syscalls": [{"names": sorted(BASE | obs), "action": "SCMP_ACT_ALLOW"}],
}
print(json.dumps(prof, indent=2))
```

把生成的 `seccomp.json` 纳入 Git 版本控制后，建议在 PR Review 里要求安全或 SRE 核对新增的敏感调用。只要有人把 `mount`、`ptrace` 或 `bpf` 加进了白名单，流水线就能立刻高亮提醒。

## 四、AppArmor 文件与网络访问控制

Seccomp 非常擅长回答「能不能调用 `openat`」，但它几乎无法简洁地回答「能不能用 `openat` 去读 `/etc/shadow` 或者写 `/app/config`」。

这正是 AppArmor（在 CentOS/RHEL 系对应 SELinux）的主场——它是基于**文件路径、权限和网络协议**的强制访问控制（MAC）机制。

### 4.1 抱怨模式与强制模式

AppArmor 的设计比 SELinux 直观得多，对运维非常友好，常用状态只有两个：

- **`complain`（抱怨模式）**：遇到违禁访问不阻断业务，只把告警详细写入系统日志，适合刚上线的新服务做基线观测。
- **`enforce`（强制模式）**：严格执行规则，非法读写、提权执行或越权建链都会直接返回 `Permission denied`。

用 `aa-status` 就能立刻看到宿主机上哪些策略处于强制状态、哪些只是在打日志。

### 4.2 编写微服务专属策略

下面是一份针对只读 API 微服务的 AppArmor 策略模板，核心思想是：**只允许写入日志与临时目录，禁止读取敏感系统文件，禁止拉起 `/bin/sh` 等交互式 Shell**。

```text
#include <tunables/global>
profile docker-demo-api flags=(attach_disconnected,mediate_deleted) {
  #include <abstractions/base>
  network inet tcp,
  network inet udp,
  deny @{PROC}/sys/kernel/** w,
  deny /etc/shadow r,
  deny /bin/sh x,
  deny /bin/bash x,
  /app/** r,
  /usr/local/bin/python3* ix,
  /tmp/** rw,
  /var/log/app/** rw,
  /etc/ssl/certs/** r,
  deny capability sys_admin,
  deny capability sys_ptrace,
}
```

配置好后，在宿主机执行 `apparmor_parser -r -W /etc/apparmor.d/docker-demo-api` 即可加载生效。

特别提醒：`deny /bin/sh x` 和 `deny /bin/bash x` 对防 RCE 极其有效——即使攻击者找到了 Web 命令注入点，想弹一个反弹 Shell 也会在内核层直接撞墙。

但前提是你的应用自身不要依赖 `os.system()` 或 `subprocess.Popen(shell=True)` 去拼命令行。

### 4.3 挂载路径与能力收紧

编写 AppArmor 策略时，`flags=(attach_disconnected,mediate_deleted)` 这个标记非常重要，缺少它的话，容器里对某些挂载点或已删除文件句柄的合法访问可能会莫名报错。

另外，如果你的服务只用 Python 或 Go 做纯 API 转发，记得配合 Docker 的 `--read-only` 只读根文件系统一起使用，把 `/tmp` 单独挂为 `tmpfs`（加 `noexec,nosuid`），双管齐下能把落盘木马的路彻底堵死。

## 五、组合加固与运行时参数验证

单个机制总有盲区，把镜像构建、运行参数、Seccomp 和 AppArmor 串起来，才能构成闭环。

### 5.1 最小镜像构建配合

一切安全加固的起点都是镜像本身。下面这份多阶段 Dockerfile 把运行环境切换到非 root 用户、删掉了多余构建工具，从源头减少所需系统调用。

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim
RUN groupadd -r app && useradd -r -g app -s /usr/sbin/nologin app \
    && mkdir -p /var/log/app && chown app:app /var/log/app
COPY --from=builder /install /usr/local
COPY --chown=app:app src/ /app/
WORKDIR /app
USER app
EXPOSE 8080
CMD ["python3", "-m", "uvicorn", "main:app", "--port", "8080"]
```

用了 `nologin` 非 root 用户后，容器内进程既没有写 `/usr` 的权限，也天然少了一大堆只有 root 才能发起的系统调用。

### 5.2 Compose 一键启用策略

在测试机和单机 Docker 环境里，把所有加固项集中写进 `docker-compose.yml`，方便评审和复现，避免手敲一长串 `docker run` 漏掉参数。

```yaml
services:
  demo-api:
    image: registry.local/demo-api:1.4.2
    read_only: true
    tmpfs: ["/tmp:rw,noexec,nosuid,size=128m"]
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
      - seccomp:./profiles/demo-api-seccomp.json
      - apparmor:docker-demo-api
    pids_limit: 256
    volumes: ["./logs:/var/log/app:rw"]
```

其中 `no-new-privileges:true` 是很多人忽略的必选项，它能阻止容器内进程通过 `setuid` 二进制文件或文件 Capabilities 提权。

`pids_limit: 256` 则是防止应用被利用发起 Fork 炸弹打瘫整台宿主机。

### 5.3 性能损耗与压测对比

业务研发最常担心的一句话就是：「加了这么多内核拦截，QPS 会不会腰斩？」我们在 4C8G 测试机上对同一个 FastAPI + Uvicorn 服务做了 100 并发压测，结果让人很安心。

| 加固级别 | 放行 syscall 数量 | 平均 QPS | P99 延迟 | 容器冷启动耗时 | 安全阻断能力 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 不加限制（privileged） | 全部（350+） | 12,480 | 14.2ms | 0.92s | 无 |
| Docker 默认策略 | ~306 | 12,410 | 14.5ms | 0.95s | 拦截基础高危操作 |
| 定制 Seccomp 白名单 | 68 | 12,320 | 14.8ms | 0.98s | 封锁 80% 多余内核接口 |
| Seccomp + AppArmor + 只读根 | 68 | 12,240 | 15.1ms | 1.03s | 同时限制文件与 Shell 执行 |

可以看到，哪怕叠加了定制 Seccomp 白名单、AppArmor 强制模式和只读根文件系统，**吞吐损耗也只有约 1.9%，P99 延迟只多了 0.6ms**。

因为 eBPF 过滤器直接在内核热路径执行，耗时是纳秒级的，和一次 HTTP 网络往返比起来几乎可以忽略不计。

## 六、K8s 环境落地与灰度切换策略

单机 Docker 验证通过后，真正上生产往往在 Kubernetes 集群。K8s 下最大的挑战不是策略怎么写，而是怎么安全地分发到几百台 Node 上，以及被误拦后怎么秒级排查。

### 6.1 审计模式灰度观察期

千万不要把一个新生成的 `SCMP_ACT_ERRNO` 白名单直接推给全量生产 Pod。我们固化了一套四阶段灰度流程，任何新策略都必须走完这个闭环。

```mermaid
flowchart LR
    S1["1. 测试环境采样\nstrace/eBPF 录制"] --> S2["2. 审计模式灰度\nSCMP_ACT_LOG + complain"]
    S2 -->|"连续 7 天检查日志"| S3{"是否有遗漏合法调用?"}
    S3 -->|"是: 评审并补齐"| S1
    S3 -->|"否: 通过验收"| S4["3. 强制模式切流\nSCMP_ACT_ERRNO + enforce"]
    S4 --> S5["4. 持续监控告警\n采集 auditd/dmesg 拦截事件"]
```

实战里，正是这套 7 天观察期帮我们提前抓到过 3 次隐蔽漏采：分别是每月 1 号执行的日志归档压缩、`pymysql` 重连时的某个冷门 socket 选项，以及 JVM 触发 Full GC 时的特定内存提示调用。

### 6.2 安全策略的跨节点分发

在 K8s 1.25+ 里，Seccomp 已经正式成为 GA 特性，策略文件只需放在各节点的 `/var/lib/kubelet/seccomp/profiles/` 目录下（推荐用 `DaemonSet` 或 `Security Profiles Operator` 自动同步）。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo-api-hardened
  annotations:
    container.apparmor.security.beta.kubernetes.io/api: localhost/docker-demo-api
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    seccompProfile: {type: Localhost, localhostProfile: profiles/demo-api-seccomp.json}
  containers:
    - name: api
      image: registry.local/demo-api:1.4.2
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: {drop: ["ALL"]}
```

注意 K8s 1.30+ 已经把 AppArmor 配置推进为 `securityContext.appArmorProfile` 原生字段，如果你集群版本较新，优先用正式字段替代旧版 Annotation，避免未来升级时失效。

### 6.3 拦截日志采集与排查

当容器突然报错 `Operation not permitted` 时，最快定位到底是被 Seccomp 拦了还是被 AppArmor 拦了，取决于你看哪个日志源。

| 拦截来源 | 典型应用报错 | 宿主机排查命令 | 关键特征字段 |
| :--- | :--- | :--- | :--- |
| Seccomp | `Operation not permitted` / `Bad system call` | `ausearch -m SECCOMP -ts recent` | `syscall=XXX`（对照 `ausyscall` 查名） |
| AppArmor | `Permission denied` | `dmesg -T \| grep -i apparmor` | `operation="open"`、`requested_mask="w"` |
| Capabilities | `Operation not permitted` | `capsh --print` 或查看审计 `cap=` | 缺少 `NET_BIND_SERVICE` 等能力 |
| 只读根文件系统 | `Read-only file system` | `docker inspect` 检查 `ReadonlyRootfs` | 试图往 `/app` 或 `/etc` 写缓存 |

记住一个小技巧：审计日志里 Seccomp 只记录数字型的 `syscall=332`，在宿主机敲 `ausyscall 332` 就能一秒翻译出人类可读的系统调用名（比如 `statx`）。

## 七、容器加固中的六个高频踩坑点

我们给二十多个微服务推进最小白名单的过程中，踩坑几乎集中在固定几个地方。下面这张表浓缩了六个最高频的故障点，对照着查能少掉不少头发。

| 编号 | 高频坑 | 典型故障现象 | 根本原因 | 修复与规避方案 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 漏采启动与异常 syscall | 容器 `CrashLoopBackOff` 或偶发崩 | 采样只覆盖正常接口，漏掉退出/重连路径 | 强制加入基础启动集合并跑 7 天审计灰度 |
| 2 | 跨架构忘记补 `arch` | AMD64 正常，ARM64 节点起不来 | JSON 里只写了 `SCMP_ARCH_X86_64` | 统一写入双架构并双平台做 CI 冒烟 |
| 3 | AppArmor 误禁运行库 | 启动报 `Permission denied` 无法载入 `.so` | 镜像内路径变更导致规则未覆盖 | 引用 `#include <abstractions/base>` 并先 `complain` |
| 4 | 升级基础镜像未重采 | 发版后突然报 `Operation not permitted` | 新版 glibc 改用 `clone3`/`faccessat2`/`rseq` | 镜像大版本升级触发策略重采样流水线 |
| 5 | K8s 节点策略未同步 | 部分 Pod 处于 `CreateContainerError` | 新扩容 Node 上缺少对应 `profiles/*.json` | 用 DaemonSet 或 SPO 统一分发并加校验 |
| 6 | 混用 `KILL` 模式排障 | 业务直接被杀且无应用层堆栈日志 | 测试期就设了 `SCMP_ACT_KILL_PROCESS` | 常规服务统一用 `ERRNO`，仅高危调用考虑 `KILL` |

### 7.1 系统调用漏采导致崩溃

坑 1 和坑 4 是最让人措手不及的。尤其是坑 4——前几年很多团队从 Debian 10 升级到 Debian 12 或 Alpine 新版时，新版 `glibc` 悄悄把 `faccessat` 换成了 `faccessat2`，把 `clone` 换成了 `clone3`，结果之前跑得好好的白名单一瞬间全军覆没。

**最佳实践是把 Seccomp 策略与基础镜像版本号强绑定**，一旦基础镜像升级，CI 就自动在预发跑一轮 `SCMP_ACT_LOG` 差异对比。

### 7.2 策略重载与版本兼容性

另一个容易被忽略的细节是宿主机的 AppArmor 内核状态。某些精简云镜像默认未开启 AppArmor 或以 `SELinux` 模式运行（如 CentOS/Rocky/AlmaLinux）。

如果直接套用 `apparmor:docker-demo-api` 参数，Docker 只会打印警告或直接拒绝启动。上线前一定要先在目标节点批量确认当前生效的是哪套 MAC 引擎。

## 八、上线前检查清单与持续审计

安全加固不是一锤子买卖。哪怕今天把白名单收到了 60 个调用，三个月后业务加了个定时导出报表功能、或者有人偷懒加了 `--cap-add SYS_ADMIN`，防线就会悄悄退化。

### 8.1 安全上线前检查清单

- [ ] **身份最小化**：容器已使用非 root 用户运行（UID ≥ 1000），禁止默认 root 身份暴露公网端口。
- [ ] **能力清零**：已配置 `cap_drop: [ALL]` 并开启 `no-new-privileges:true`，加回的能力均有书面理由。
- [ ] **只读文件系统**：已开启 `read_only: true`，仅对必须写入的日志与临时目录挂载可写卷或 `noexec` 的 `tmpfs`。
- [ ] **Seccomp 双架构**：白名单 JSON 包含 `x86_64` 与 `aarch64`，且已完成至少 7 天 `SCMP_ACT_LOG` 观察期。
- [ ] **AppArmor 强制态**：确认目标宿主机已加载最新策略，无非法 `deny` 误伤正常业务路径，已切至 `enforce`。
- [ ] **高危调用禁绝**：明确校验 `io_uring_setup`、`bpf`、`kexec_load`、`perf_event_open`、`userfaultfd` 未在业务白名单中。
- [ ] **节点分发一致**：K8s 所有工作节点（含弹性扩容节点模板）已同步相同哈希版本的策略文件。
- [ ] **日志与回滚**：已验证 `ausearch` 与 `dmesg` 拦截日志能正常进入集中日志平台，并备有快速切回默认策略的回滚开关。

### 8.2 日常漂移巡检脚本

我们每周会在跳板机跑一次轻量巡检脚本，把线上所有未挂定制 Seccomp、仍以 root 运行或开了 `privileged` 的容器直接扫出来推给对应负责人。

```bash
#!/usr/bin/env bash
set -euo pipefail
for cid in $(docker ps -q); do
  docker inspect --format \
    '{{.Name}} user={{or .Config.User "root"}} priv={{.HostConfig.Privileged}} aa={{or .AppArmorProfile "none"}} ro={{.HostConfig.ReadonlyRootfs}} opt={{.HostConfig.SecurityOpt}}' \
    "$cid" | sed 's|^/||'
done
```

安全加固从来不是追求一步到位的 100 分。如果你团队还没动过容器内核边界，今天就可以挑一个暴露在公网的非核心服务，按「先 `cap-drop ALL` + 非 root，再增强型 Seccomp + AppArmor `complain`，最后收敛为白名单」的节奏落地。

等第一套服务稳稳跑完一个月，你会发现维护最小系统调用白名单并没有想象中可怕，它只是团队工程成熟度自然跨过去的一道门槛。
