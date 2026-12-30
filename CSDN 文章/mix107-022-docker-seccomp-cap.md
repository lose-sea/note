# Docker 容器权限最小化解析：Linux Capabilities 与 Seccomp 配置

> 容器与宿主机共享 Linux 内核，仅靠 Namespace 与 Cgroup 隔离视图和资源并不足以阻断提权路径。将 Linux Capabilities 裁剪与 Seccomp 系统调用过滤组合落地，可显著收敛内核攻击面。

## 一、容器共享内核下的权限隔离边界

Linux 容器并非拥有独立内核的虚拟机，而是宿主机调度下的一组受限进程。进程发出的每次系统调用都会进入宿主机内核执行，内核接口的暴露范围直接决定了隔离底线。

容器隔离依赖三大支柱：Namespace 隔离可见资源视图，Cgroup 约束算力与内存配额，权限控制机制则决定进程能执行哪些内核操作。忽略权限裁剪时，容器进程仍持有大量冗余特权。

### 1.1 命名空间与权限控制的职责划分

PID、Mount、Network 与 IPC 等命名空间可为进程提供独立的挂载树、网络栈与进程号视图。但命名空间本身并不削弱特权操作对共享内核子系统的穿透能力。

当处于独立命名空间的进程保留敏感特权时，在配置缺陷或内核漏洞条件下，仍可能跨越边界影响宿主机。权限最小化体系因此在内核入口处设置了多层闸门。

以下流程图展示了容器进程发起系统调用时，命名空间、Seccomp-BPF 与 Capabilities 的协同拦截链路。

```mermaid
flowchart LR
    A["容器进程 (非 Root UID)"] --> B["Namespace 视图隔离"]
    B --> C["Seccomp-BPF 过滤器"]
    C -- "拒绝" --> D["返回错误码或终止"]
    C -- "放行" --> E["Capabilities 校验"]
    E -- "缺少能力位" --> F["内核拒绝特权操作"]
    E -- "校验通过" --> G["执行内核子系统"]
```

Seccomp 在系统调用入口早期即按调用号与参数做过滤；Capabilities 则在内核子系统执行特权检查时生效。两层防线互补，共同收紧容器的内核权限面。

### 1.2 默认容器权限面的潜在风险分析

Docker 为兼顾通用镜像的开箱可用性，默认配置相对宽松：容器以 `root`（UID 0）运行，保留 14 项 Linux Capabilities，并加载一套放行多数常规调用的默认 Seccomp 规则。

无状态 Web 服务或后台计算任务通常只需读写工作目录、建立网络连接并监听非特权端口。默认保留的 `CAP_NET_RAW`、`CAP_DAC_OVERRIDE`、`CAP_SETUID` 对此类服务均属冗余。

冗余权限会带来两类风险：一是放大应用层漏洞的破坏半径，例如借 `CAP_NET_RAW` 伪造报文实施内网欺骗；二是保留冷门系统调用入口，增加触发内核提权漏洞的概率。

## 二、Linux 能力拆分与五类权限集合

早期 Unix 采用二元权限模型，EUID 为 0 即拥有全部特权。仅需绑定低位端口的守护进程也不得不以完整 root 运行，极大扩大了单点失陷的影响范围。

Linux 2.2 引入 Capabilities 机制，将超级用户特权拆分为 40 余项独立能力位。内核执行特权检查时不再只看 UID 是否为 0，而是核对线程是否持有对应能力位。

### 2.1 五类能力集合的位掩码传递

每个 Linux 线程在内核中维护五组 Capabilities 位掩码，控制生效权限、提权上限与跨 `execve` 继承规则。理解这五组集合是排查容器权限问题的核心前提。

下表汇总了五类集合在 `/proc/<pid>/status` 中的字段、核心职责、跨进程传递特征及安全加固意义。

| 能力集合名称 | proc 字段 | 核心职责说明 | 跨 execve 传递特征 | 容器安全加固意义 |
| --- | --- | --- | --- | --- |
| Effective（生效集） | CapEff | 内核权限检查直接核对的集合 | 由 Permitted 与文件位计算 | 决定进程当前能否执行特权调用 |
| Permitted（允许集） | CapPrm | 线程可激活到生效集的上限 | 受 Bounding 集合截断约束 | 限制进程主动提权的天花板 |
| Inheritable（可继承集） | CapInh | 允许传递给子进程的能力集 | 与文件 Inheritable 位求交集 | 控制特权向子进程传播的通道 |
| Bounding（边界集） | CapBnd | 线程及后代能获得的绝对上限 | 只能移除位掩码，不可重加 | `--cap-drop` 裁剪的核心落点 |
| Ambient（环境集） | CapAmb | 为非特权程序保留可继承能力 | 无文件能力位时并入允许集 | 非 Root 无需 SUID 即可继承能力 |

Bounding 集合具有单向不可逆特征。一旦运行时在启动前从 `CapBnd` 清除了某项能力，该进程及其所有子进程都无法再通过 SUID 程序重新获取该能力。

### 2.2 查看容器进程当前生效能力集

审计镜像或排查权限不足时，可读取容器主进程的 `/proc/<pid>/status` 文件，再借助 `capsh` 将十六进制位掩码解码为可读的能力列表。

以下命令演示如何对比默认容器与 `--cap-drop=ALL` 容器的能力掩码，并在宿主机解码验证。

```bash
# 查看默认容器的五类 Capabilities 掩码
docker run --rm alpine:3.20 grep '^Cap' /proc/1/status

# 丢弃全部能力后验证，CapEff/CapPrm/CapBnd 均为全零
docker run --rm --cap-drop=ALL alpine:3.20 \
  grep '^Cap' /proc/1/status

# 在宿主机解码默认 14 项能力对应的十六进制掩码
capsh --decode=00000000a80425fb
```

对于不含 `grep` 的极简镜像（如 `distroless`），可先通过 `docker inspect -f '{{.State.Pid}}' <容器名>` 获取宿主机真实 PID，再于宿主机查看 `/proc/<PID>/status`。

若容器仅指定非 Root 用户（如 `--user 10001:10001`）而未执行 `--cap-drop`，`CapEff` 会归零但 `CapBnd` 仍非空。仍须显式清空 Bounding 集合，防止借 SUID 二进制提权。

## 三、Docker 默认能力裁剪与按需授权

Docker 启动容器时已剥离部分极高危能力，仅预置了一份精简默认清单。但面向生产级无状态服务，这份通用清单仍存在显著收敛空间。

### 3.1 默认保留能力项与风险特征

主流 Docker 版本默认保留 14 项能力，同时默认禁用 `CAP_SYS_ADMIN`、`CAP_SYS_MODULE`、`CAP_SYS_TIME` 与 `CAP_NET_ADMIN` 等高危项。

下表梳理了容器场景高频涉及的 6 项能力，对比其用途、风险特征与最小化处置建议。

| 能力名称 | 正常功能用途 | 潜在安全风险 | 默认开启 | 最小化处置建议 |
| --- | --- | --- | --- | --- |
| CAP_NET_BIND_SERVICE | 绑定 1024 以下端口 | 风险较低，仅限端口监听 | 是 | 改监听高位端口后彻底禁用 |
| CAP_NET_RAW | 创建 RAW/PACKET 套接字 | 伪造报文、ARP 欺骗、嗅探 | 是 | 除网络探针外全部禁用 |
| CAP_DAC_OVERRIDE | 忽略文件读写执行权限 | 越权读写受保护文件 | 是 | 规范镜像文件属主后禁用 |
| CAP_CHOWN | 修改任意文件 UID/GID | 篡改关键配置所有权 | 是 | 构建阶段固化权限，运行时禁用 |
| CAP_SYS_PTRACE | 追踪与调试其他进程 | 注入同命名空间进程内存 | 否 | 严禁生产开启，仅限隔离调试 |
| CAP_SYS_ADMIN | 挂载与内核级管理操作 | 权限极广，近似完整 Root | 否 | 严禁授予普通业务容器 |

`CAP_NET_RAW` 是常见的冗余项：传统 `ping` 命令依赖它创建 ICMP 套接字，而云原生探针多基于 HTTP/TCP 检测，完全无需原始套接字权限。

同理，只要镜像在构建阶段规范了目录属主并以固定非 Root UID 运行，`CAP_CHOWN`、`CAP_DAC_OVERRIDE`、`CAP_SETUID` 等能力均可全部剥离。

### 3.2 先全删后补齐的最小授权模式

裁剪能力集应坚持白名单模式：先执行 `--cap-drop=ALL`，再按需通过 `--cap-add` 精准补回极少数必要能力，避免采用零散的黑名单写法。

黑名单模式强依赖特定引擎版本；一旦新版本运行时增加默认能力，旧黑名单无法自动将其剔除。白名单模式则能保证权限边界始终确定且可审计。

清空能力集后还需叠加 `--security-opt=no-new-privileges:true`。该参数会设置内核 `PR_SET_NO_NEW_PRIVS` 标志，阻止进程借 `execve` 执行 SUID/SGID 程序提权。

以下示例演示了结合能力白名单、禁止提权、只读根文件系统与非 Root 用户的启动命令。

```bash
docker run -d \
  --name web-api-hardened \
  --user 10001:10001 \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --security-opt=no-new-privileges:true \
  -p 8080:80 \
  nginx:1.27-alpine
```

若服务直接监听容器内 8080 等高位端口并由上层代理转发，上例中的 `--cap-add=NET_BIND_SERVICE` 也可移除，实现零 Capabilities 运行。

配合 `--read-only` 与带 `noexec,nosuid` 标志的 `/tmp` 内存挂载，还能同步阻断恶意脚本落盘与临时目录代码执行，形成完整的用户态纵深防护。

## 四、Seccomp 系统调用拦截机制

即便清空全部 Capabilities，非特权进程仍可调用三百余个 Linux 系统调用。诸多内核提权漏洞（如 `io_uring`、`userfaultfd` 或 `keyctl` 相关缺陷）均可由非特权调用触发。

Seccomp（Secure Computing Mode）是 Linux 内核提供的系统调用沙箱，可在请求进入内核处理函数之前直接过滤多余调用，在内核补丁就绪前阻断攻击入口。

### 4.1 严格模式与过滤器模式对比

Linux Seccomp 分为两代。第一代严格模式（`SECCOMP_MODE_STRICT`）仅放行 `read`、`write`、`_exit` 和 `sigreturn` 四个调用，触发其他调用立即发送 `SIGKILL` 终止进程。

严格模式难以支撑依赖网络与多线程的服务端程序。Linux 3.5 引入的过滤器模式（`SECCOMP_MODE_FILTER`，即 Seccomp-BPF）允许通过 cBPF 字节码自定义规则。

运行时加载过滤器后，进程及子进程每次触发系统调用，内核都会构造包含调用号 `nr`、架构 `arch` 及 6 个标量参数 `args[6]` 的 `seccomp_data` 结构体送入 BPF 程序评估。

以下时序图展示了容器应用发起系统调用并经过 Seccomp-BPF 裁决的执行路径。

```mermaid
sequenceDiagram
    participant App as "容器业务进程"
    participant Libc as "glibc/musl"
    participant Entry as "系统调用入口"
    participant BPF as "Seccomp-BPF"
    participant Kernel as "内核子系统"

    App->>Libc: "调用高阶 API (socket/open)"
    Libc->>Entry: "触发 syscall 指令"
    Entry->>BPF: "校验 seccomp_data"
    alt "命中 ALLOW"
        BPF-->>Entry: "返回 SECCOMP_RET_ALLOW"
        Entry->>Kernel: "执行内核处理函数"
        Kernel-->>App: "返回调用结果"
    else "命中拒绝或审计"
        BPF-->>Entry: "返回 ERRNO / LOG / KILL"
        Entry-->>App: "返回错误码或终止信号"
    end
```

为避免 TOCTOU 竞争漏洞，BPF 过滤器不会解引用用户态指针读取路径字符串。因此 Seccomp 擅长按系统调用号与整型标志位拦截，而不替代文件路径访问控制。

### 4.2 规则动作类型与返回值语义

配置 Seccomp 时需明确不同动作对运行态进程的影响：

- `SCMP_ACT_ALLOW`：放行系统调用，继续执行后续内核逻辑与权限检查。
- `SCMP_ACT_ERRNO`：拒绝执行并返回指定错误码（常见为 `EPERM` 或 `ENOSYS`）。
- `SCMP_ACT_LOG`：放行同时将调用记录写入内核审计日志，适用于灰度画像采集。
- `SCMP_ACT_KILL_PROCESS` / `SCMP_ACT_KILL_THREAD`：立即终止进程或线程，防御最严但误配会导致服务崩溃。
- `SCMP_ACT_TRAP`：发送 `SIGSYS` 信号，允许用户态捕获并执行自定义降级逻辑。

Docker 未显式指定配置时会启用内置 `default.json`，屏蔽超过 40 个高危系统调用，包括 `kexec_load`、`reboot`、`mount`、`init_module`、`bpf`、`keyctl`、`userfaultfd` 与 `unshare` 等。

需特别关注 `defaultErrnoRet` 的兼容性。新版 glibc 会优先尝试 `clone3` 等新调用，仅在收到 `ENOSYS`（38）时自动回退到旧版 `clone`；若返回 `EPERM`（1），可能触发启动报错。

## 五、定制 Seccomp 配置文件解析

Docker 默认配置为兼容各类数据库与编译环境，仍放行了 300 余个系统调用。面向核心暴露面或高敏服务，定制专属精简白名单才能真正收敛内核调用面。

### 5.1 策略文件核心字段说明

Docker 与 OCI 运行时（`runc`、`crun`）均使用标准 JSON 描述 Seccomp 规则，核心包含四个顶层字段：

- `defaultAction`：兜底动作，白名单模式设为 `SCMP_ACT_ERRNO`，观测期设为 `SCMP_ACT_LOG`。
- `defaultErrnoRet`：配合 `SCMP_ACT_ERRNO` 使用的整型错误码（推荐 `38` 即 `ENOSYS`）。
- `architectures`：限定生效的 CPU 架构，防止借 32 位兼容模式调用号偏移绕过拦截。
- `syscalls`：规则数组，包含 `names`、`action`、可选 `errnoRet` 及参数条件 `args`。

以下 JSON 示例展示了最小化白名单 Seccomp 配置的基本结构，包含默认错误码、架构限定、基础放行项、条件参数拦截与日志审计规则。

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "defaultErrnoRet": 38,
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_AARCH64"],
  "syscalls": [
    {
      "names": [
        "read", "write", "close", "fstat", "mmap",
        "mprotect", "munmap", "brk", "rt_sigreturn",
        "exit_group", "futex", "epoll_wait", "clock_gettime"
      ],
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["clone"],
      "action": "SCMP_ACT_ALLOW",
      "args": [
        {"index": 0, "value": 2114060288, "valueTwo": 0, "op": "SCMP_CMP_MASKED_EQ"}
      ]
    },
    {
      "names": ["io_uring_setup"],
      "action": "SCMP_ACT_LOG"
    }
  ]
}
```

启动容器时通过 `--security-opt seccomp=/path/to/profile.json` 加载自定义文件。引擎在创建容器时会调用 `libseccomp` 将 JSON 编译为内核可执行的 BPF 字节码。

### 5.2 基于参数条件实现细粒度拦截

部分高频系统调用不能做简单的一刀切封禁。例如多线程程序创建工作线程必须调用 `clone`，但攻击者也可传入 `CLONE_NEWUSER` 等标志试图创建新命名空间逃逸。

`args` 字段通过四个属性实现标量级参数过滤：`index` 指定第 0～5 个参数，`op` 指定比较运算符（如 `SCMP_CMP_EQ`、`SCMP_CMP_MASKED_EQ`），`value` 与 `valueTwo` 定义目标值。

在 `SCMP_CMP_MASKED_EQ` 模式下，内核核对 `(arg & value) == valueTwo` 是否成立。上例对 `clone` 第 0 参数设置 `2114060288`（`0x7e020000`，各命名空间标志位掩码），要求按位与结果为 `0`。

该规则既允许程序正常派生普通线程，又拦截了所有尝试新建命名空间的 `clone` 请求。同理，也可限制 `socket` 第 0 参数仅允许 `AF_INET`、`AF_INET6` 与 `AF_UNIX`，阻断 `AF_NETLINK` 或 `AF_PACKET`。

## 六、业务系统调用画像提取与策略收敛

手工枚举微服务所需的全部系统调用极易遗漏运行时底层调用（如 Go 协程调度所需的 `tgkill`、`sigaltstack` 或 JVM 的 `madvise`）。工程上应通过动态观测建立画像并逐步收敛。

### 6.1 审计日志与追踪工具采集路径

在测试或预发布环境提取完整系统调用画像，主要有三种采集手段：

- **Seccomp `SCMP_ACT_LOG` 模式**：将 `defaultAction` 临时设为 `SCMP_ACT_LOG`，放行同时由 `auditd` 记录 `type=SECCOMP` 日志，观测口径与真实拦截完全一致。
- **eBPF 钩子采集**：使用 `oci-seccomp-bpf-hook` 或 Inspektor Gadget 在内核态按容器 cgroup 维度捕获调用集合，直接导出标准 JSON 策略文件。
- **测试期 `strace` 汇总**：在本地集成测试容器中通过 `strace -f -c` 追踪主进程及全部子线程，适合轻量服务快速验证。

采集样本必须覆盖完整生命周期：冷启动初始化、全量核心接口流量、超时重试与异常分支，以及 `SIGTERM` 优雅停机阶段，防止遗漏低频调用导致线上误杀。

### 6.2 从日志模式收敛到白名单

采集原始记录后，可用脚本去重、剔除高危调用并生成标准 JSON 配置。以下 Python 脚本演示了从追踪日志提取系统调用并构建白名单配置的基本逻辑。

```python
import json, re

def build_profile(lines, blocked):
    """从审计日志提取系统调用并输出白名单 JSON。"""
    pat = re.compile(r"\bsyscall=([a-z0-9_]+)\b")
    seen = {m.group(1) for ln in lines if (m := pat.search(ln))}
    allowed = sorted(seen - set(blocked))
    return {
        "defaultAction": "SCMP_ACT_ERRNO",
        "defaultErrnoRet": 38,
        "architectures": ["SCMP_ARCH_X86_64"],
        "syscalls": [{"names": allowed, "action": "SCMP_ACT_ALLOW"}],
    }

logs = [
    "type=SECCOMP syscall=read comm=api",
    "type=SECCOMP syscall=write comm=api",
    "type=SECCOMP syscall=epoll_wait comm=api",
    "type=SECCOMP syscall=ptrace comm=api",
]
print(json.dumps(build_profile(logs, {"ptrace", "mount"}), indent=2))
```

以下通过一组**假设输入**演示白名单收敛对调用面的压缩幅度。假设宿主机内核提供 350 个系统调用，Docker 默认策略屏蔽 45 个（放行 305 个）。

若某无状态 Go 服务在全路径覆盖下假设共触发 68 个调用，则定制白名单可额外阻断 `305 - 68 = 237` 个入口，数量维度的缩减比例约为 `237 / 305 ≈ 77.7%`（仅作基于假设输入的推导演示，实际值随语言运行时与依赖变化）。

切换至强制拦截态应遵循三步走：灰度环境启用 `SCMP_ACT_LOG` 采样，预发环境切换 `SCMP_ACT_ERRNO` 跑通全量回归测试并排查 `ENOSYS` 报错，确认零误杀后再分批发布生产。

## 七、多环境编排配置与镜像加固实践

权限最小化不能仅靠部署阶段临时加参，而应从 Dockerfile 构建阶段前移落地，并在 Compose 与 Kubernetes 编排模板中以声明式配置固化。

### 7.1 非特权基础镜像构建规范

若镜像默认以 `root` 启动且运行期需写入 `/etc` 或 `/var` 等特权目录，部署时强行开启 `--cap-drop=ALL` 和 `--read-only` 将导致进程启动失败。

面向最小权限的 Dockerfile 应采用多阶段构建：在极简运行镜像中预建固定数值 UID/GID 的非特权账号，规范目录属主，监听 8080 等高位端口，并通过 `USER` 指令锁定运行身份。

```dockerfile
FROM golang:1.23-alpine AS builder
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /out/app ./cmd/server

FROM alpine:3.20
RUN addgroup -S -g 10001 appgrp \
 && adduser -S -u 10001 -G appgrp appusr \
 && mkdir -p /app && chown appusr:appusr /app
WORKDIR /app
COPY --from=builder --chown=appusr:appusr /out/app /app/app
EXPOSE 8080
USER 10001:10001
ENTRYPOINT ["/app/app"]
```

使用固定数值 `USER 10001:10001` 而非用户名，可使 Kubernetes 的 `runAsNonRoot: true` 校验无需解析镜像内 `/etc/passwd` 即可直接放行，提升多平台兼容性。

### 7.2 编排模板安全上下文配置

在 Docker Compose 环境中，应将用户身份、只读文件系统、能力裁剪与 Seccomp 配置写入 `docker-compose.yml` 纳入版本管理，避免人工启动遗漏参数。

```yaml
services:
  order-api:
    image: registry.example.com/order-api:1.4.0
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
      - seccomp:./seccomp/order-api.json
    ports:
      - "8080:8080"
```

迁移至 Kubernetes 平台时，上述约束可直接映射到 Pod 与容器级的 `securityContext`，并与 Pod Security Admission 的 `restricted` 基线保持一致。

以下 YAML 片段展示了在 Kubernetes Pod 中配置非 Root、清空 Capabilities、禁止提权及绑定本地 Seccomp 策略的标准声明。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-api
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile:
      type: Localhost
      localhostProfile: profiles/order-api.json
  containers:
    - name: api
      image: registry.example.com/order-api:1.4.0
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
```

采用 `Localhost` 类型时，需提前将策略 JSON 分发至节点 `/var/lib/kubelet/seccomp/` 对应相对路径。若尚未沉淀业务专属白名单，至少应显式设为 `RuntimeDefault`，避免落入无保护的 `Unconfined` 状态。

## 八、协同防御误区与上线检查清单

将 Capabilities 与 Seccomp 接入持续交付流水线时，配置细节的疏漏容易导致防线被整体绕过。识别高频误区并建立标准化核查清单，可保障安全基线长期有效。

### 8.1 常见配置误区与排查思路

配置审计中常见的五类误区及排查方向如下：

- **误用 `--privileged` 后未回撤**：特权模式会授予全部 Capabilities，将 Seccomp 置为 `unconfined` 并暴露宿主机 `/dev`。故障排查严禁在生产模板保留 `privileged: true`。
- **仅丢弃能力但保留 Root 身份**：即使 `CapEff` 全零，UID 0 仍对容器内及挂载卷中属主为 root 的文件具备完整读写权。必须与非 Root 用户及只读文件系统配合使用。
- **滥用 `CAP_SYS_ADMIN` 替代细粒度授权**：该能力涵盖挂载与多项内核管理操作，权限近似完整 root。应评估改用初始化容器或更窄权限替代。
- **遗漏 `no-new-privileges` 标志**：当镜像残留 SUID 二进制且未关闭提权开关时，普通用户仍可能在边界集允许范围内借 `execve` 提升权限。
- **Seccomp 误杀排查路径不清**：出现静默退出或 `Operation not permitted` 时，应检索 `dmesg` 或 `/var/log/audit/audit.log` 中的 `syscall=<编号>`，用 `ausyscall <编号>` 反查名称后核对放行或回退语义。

### 8.2 生产上线前权限核查清单

上线前建议将下表核查项集成到 CI 静态策略扫描（如 OPA/Conftest）与预发运行时验收流程中，逐项达标后再放行。

| 核查维度 | 目标基线配置 | 验证命令或检查手段 | 对应防范风险 |
| --- | --- | --- | --- |
| 容器运行用户 | 非零固定 UID/GID | `docker inspect -f '{{.Config.User}}' <容器>` | 降低文件越权与共享卷篡改风险 |
| Capabilities 基线 | `cap_drop: [ALL]` 按需补齐 | 读取 `/proc/<pid>/status` 核对 `CapBnd` | 消除冗余特权与原始套接字滥用 |
| 提权阻断开关 | `no-new-privileges:true` | `grep '^NoNewPrivs:' /proc/<pid>/status` 为 `1` | 阻断 SUID/SGID 与文件能力提权 |
| Seccomp 状态 | `RuntimeDefault` 或白名单 | `grep '^Seccomp:' /proc/<pid>/status` 为 `2` | 阻断高危冷门系统调用触发漏洞 |
| 只读根文件系统 | `read_only: true` + `tmpfs` | 容器内测试 `touch /test` 预期返回只读错误 | 防止恶意载荷写入与二进制篡改 |
| 特权模式禁用 | `privileged: false` | `docker inspect -f '{{.HostConfig.Privileged}}'` | 避免隔离失效与宿主机设备暴露 |
| 兼容错误码语义 | 白名单默认 `ENOSYS(38)` | 核对策略 JSON 中 `defaultErrnoRet` 取值 | 避免新版标准库调用回退失败 |

读取 `/proc/<pid>/status` 时，`Seccomp:` 字段 `0` 代表未启用、`1` 代表严格模式、`2` 代表过滤器模式。确认 `NoNewPrivs: 1`、`Seccomp: 2` 且能力掩码符合最小预期，即达到生产级权限基线。

### 8.3 核心技术要点总结

容器安全依赖纵深防御体系：Namespace 划定资源视图边界，非 Root 与只读根文件系统收紧用户态破坏半径，Capabilities 白名单剥离冗余特权，Seccomp-BPF 在内核入口拦截多余系统调用。

工程推进宜分阶段实施：先全量统一“非特权镜像 + `cap-drop=ALL` + `no-new-privileges` + 默认 Seccomp”通用基线，再针对核心暴露面通过 `SCMP_ACT_LOG` 或 eBPF 画像收敛专属白名单，构建可持续演进的权限最小化体系。
