# Agent 代码执行沙箱隔离解析：文件系统、网络与 CPU 配额边界

> 在具备工具调用能力的大模型 Agent 架构中，代码解释器兼具高生产力与高风险性。由于生成代码来自概率模型输出，且可能受间接提示词注入影响，沙箱必须以“执行体默认不可信”为前提，围绕文件系统、网络、计算配额与系统调用构建多层硬边界。

## 一、代码执行沙箱的威胁与隔离层级

大语言模型结合代码执行器后，可完成数据分析、图表绘制与脚本验证。然而，一旦上下文混入恶意外部网页或文档指令，生成代码便可能探测宿主机、窃取凭据或发起资源耗尽攻击。

静态审计无法穷举动态生成代码的语义变形，因此安全防线必须从“信任代码内容”下沉至“约束运行时边界”。

### 1.1 模型生成代码的典型风险面

不可信代码在共享运行时中主要触发四类风险，分别对应不同的操作系统隔离维度：

- **文件系统越权与污染**：读取敏感环境变量、通过符号链接逃逸工作目录，或写满宿主磁盘与索引节点（inode）。
- **内网探测与数据外泄**：访问云元数据接口（`169.254.169.254`）、集群内部服务，或借 DNS 隧道编码外传敏感数据。
- **计算与内核资源耗尽**：借死循环、进程分叉炸弹或超大内存分配占满 CPU、PID 表或触发宿主机 OOM。
- **内核攻击面与逃逸**：调用 `ptrace`、`bpf`、`io_uring` 等高危系统调用，利用内核漏洞或冗余能力位突破命名空间。

### 1.2 从进程隔离到微虚拟机的分层

工程实践中，沙箱隔离强度与启动开销呈正相关，通常需要多层防御叠加而非依赖单一机制。

```mermaid
flowchart TD
    A["Agent 编排层 (生成代码)"] --> B["沙箱网关 (鉴权/配额/审计)"]
    B --> C["隔离执行层 (MicroVM 或强隔离容器)"]
    C --> D["文件系统 (只读根分区 + 配额临时卷)"]
    C --> E["网络边界 (默认拒绝 + 代理白名单)"]
    C --> F["计算配额 (cgroup v2 CPU/内存/PID)"]
    C --> G["内核裁剪 (Seccomp + 无特权能力)"]
    D --> H["回收阶段 (输出截断 + 实例销毁)"]
    E --> H
    F --> H
    G --> H
```

上图展示了典型纵深防御链路：请求先经网关校验会话配额，再进入受限执行层运行，结束后强制回收状态。不同隔离运行时在内核共享程度与适用边界上的对比如下表所示。

| 运行时方案 | 内核隔离方式 | 典型冷启动量级 | 核心优势 | 主要局限与适用边界 |
| --- | --- | --- | --- | --- |
| 普通进程 + rlimit | 共享内核，无命名空间 | 毫秒级 | 几乎无额外开销 | 隔离极弱，仅限完全受控脚本 |
| runc 容器 + Seccomp | 共享内核，Namespace 隔离 | 百毫秒级 | 生态成熟、分发快 | 共享内核存在逃逸面，需严格裁剪 |
| gVisor (runsc) | 用户态内核拦截 syscall | 百毫秒至秒级 | 显著缩减宿主内核暴露面 | 重度文件 I/O 存在拦截开销 |
| Kata / Firecracker | 独立 Guest 内核 + KVM | 百毫秒至数秒级 | 硬件级多租户硬隔离 | 需虚拟化支持，单实例内存底噪较高 |

在对外多租户场景中，通常优先以 Firecracker 微虚拟机或 gVisor 作为外层壳，同时在内部继续落实文件系统、网络与配额约束。

## 二、文件系统只读根分区与挂载边界设计

默认容器通常开放可写层（OverlayFS upperdir），容易成为持久化篡改与磁盘打满的突破口。文件系统治理的核心是“根分区全只读、临时区强配额、路径解析防穿越”。

### 2.1 只读根文件系统与临时工作区

启用只读根文件系统（`readOnlyRootFilesystem: true`）后，任何篡改系统库或解释器目录的操作都会直接返回 `EROFS` 错误。

为支持脚本保存图表与中间结果，仅开放单一临时目录（如 `/workspace`），并叠加三项安全约束：

- **`noexec`、`nosuid`、`nodev`**：禁止在临时目录直接执行 ELF 二进制、屏蔽提权位并禁止解析设备节点。
- **固定非特权用户**：镜像构建阶段创建低权限 UID/GID，清理 SetUID/SetGID 位与冗余系统工具。
- **禁写字节码缓存**：设置 `PYTHONDONTWRITEBYTECODE=1`，防止只读目录下生成 `__pycache__` 报错。

以下 Dockerfile 展示了一个最小化非特权 Python 沙箱基础镜像的构建方式。

```dockerfile
FROM python:3.11-slim

RUN groupadd -g 65532 sandbox \
    && useradd -u 65532 -g sandbox -M -s /usr/sbin/nologin sandbox \
    && mkdir -p /workspace && chown sandbox:sandbox /workspace \
    && find / -perm /6000 -type f -exec chmod a-s {} + 2>/dev/null || true \
    && rm -rf /var/lib/apt/lists/* /tmp/*

WORKDIR /workspace
USER 65532:65532
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 HOME=/workspace
```

### 2.2 挂载传播与路径穿越防护机制

挂载外部输入数据（如用户上传的 CSV 文件）时，必须阻断双向挂载传播，显式声明 `rprivate`，并将只读输入卷 `/input` 与可写工作区 `/workspace` 物理分离。

针对符号链接穿越攻击（例如沙箱内创建指向 `/etc/passwd` 的软链接诱导宿主回收服务打包回传），产物收集端需遵守三项规则：

1. 打包或读取产物时禁止跟随符号链接，严格校验 `os.path.islink`。
2. 在 Linux 5.6+ 宿主机上优先采用 `openat2` 配合 `RESOLVE_BENEATH` 与 `RESOLVE_NO_SYMLINKS` 锚定目录句柄。
3. 严禁挂载 Docker Socket、Kubernetes ServiceAccount Token（`automountServiceAccountToken: false`）及宿主机敏感 `/proc` 子树。

### 2.3 磁盘配额与索引节点耗尽控制

仅限制内存而忽略磁盘配额，恶意代码可通过写大文件或创建数百万个空文件耗尽宿主磁盘空间与索引节点（inode）。

若工作区使用 `tmpfs`，其空间直接计入 cgroup 内存统计，挂载参数须同时声明 `size` 与 `nr_inodes`（如 `size=256m,nr_inodes=10000`）；若使用本地盘，则需启用目录级 Project Quota 双硬限。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: agent-code-sandbox
spec:
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 65532
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: runner
      image: registry.example.com/agent-py:3.11-min
      securityContext:
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: workdir
          mountPath: /workspace
  volumes:
    - name: workdir
      emptyDir:
        medium: Memory
        sizeLimit: 256Mi
```

将 `emptyDir.medium` 设为 `Memory` 并限定 `sizeLimit: 256Mi`，既保证临时读写吞吐，又在实例销毁时自动释放且不冲击宿主磁盘 I/O。

## 三、网络命名空间与出站默认拒绝机制

绝大多数数据分析与脚本验证任务无需访问公网。开放默认出站网络不仅会让沙箱沦为扫描跳板，还会把会话中的业务数据暴露在外传风险下。

### 3.1 无网络模式与代理白名单架构

网络边界应坚持“默认无网，按需代理放行”的分级设计：

- **完全断网模式**：配置独立网络命名空间且不注入外部网卡（等价于 `--network=none`），仅保留回环接口 `lo`，所需依赖提前固化在镜像内。
- **受控代理白名单**：若任务确需访问指定公开 API，沙箱仍无直连外网路由，出站流量必须经由沙箱外的独立 HTTP/HTTPS 代理校验域名、SNI 与请求方法并落盘审计。

以下 Kubernetes `NetworkPolicy` 实现了默认拒绝所有入出站、仅放行访问专用出站代理端口的基线约束。

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sandbox-default-deny-egress
  namespace: agent-sandbox
spec:
  podSelector:
    matchLabels:
      role: code-sandbox
  policyTypes: [Ingress, Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              name: sandbox-infra
          podSelector:
            matchLabels:
              app: egress-proxy
      ports:
        - protocol: TCP
          port: 8443
```

需要彻底断网时，保留空的 `egress: []` 即可在策略层面封堵全部外连报文。

### 3.2 内网元数据和侧信道回连阻断

即使允许经代理访问外部站点，也必须在网络层与代理层双重封禁内网地址，防范 SSRF 与凭据窃取。高危封禁段涵盖云元数据 `169.254.169.254/32`、IPv4 私有网段（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）、IPv6 唯一本地地址（`fc00::/7`）以及集群 API Server VIP。

在微虚拟机或网桥组网场景下，可在宿主机侧结合 `nftables` 过滤转发链，并用 `tc` 限制单接口出口带宽，防止打满物理网卡或 `nf_conntrack` 连接跟踪表。

```bash
# 宿主机转发链默认丢弃，封禁元数据与私网，仅放行受控代理
nft add table inet sb_filter
nft add chain inet sb_filter forward '{ type filter hook forward priority 0; policy drop; }'
nft add rule inet sb_filter forward ct state established,related accept
nft add rule inet sb_filter forward ip daddr { 169.254.169.254, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 } drop
nft add rule inet sb_filter forward ip daddr 100.64.10.20 tcp dport 8443 accept

# 对单沙箱虚拟网卡施加 10Mbps 出站限速
tc qdisc replace dev tap-sb01 root tbf rate 10mbit burst 32kbit latency 50ms
```

### 3.3 域名解析隔离与带宽速率控制

网络防护的常见盲区是 UDP/53 通道。若允许沙箱直连递归 DNS，恶意脚本可将敏感数据编码为十六进制子域名（`<hex>.attacker.example`）借 DNS 隧道外泄。

彻底阻断路径分两步：断网沙箱不配置上游 `nameserver`；代理模式下禁止直连 53 端口，由沙箱向代理发送带域名的 `HTTP CONNECT` 请求，由外层代理统一解析并二次校验解析结果非内网 IP，同步防御 DNS 重绑定攻击。

## 四、计算配额调度与防资源耗尽治理机制

计算配额边界决定沙箱集群在恶意或缺陷代码冲击下的稳定性。Linux cgroup v2 提供统一控制树，可将 CPU、内存、进程数与块设备 I/O 纳入同一层级精准约束。

### 4.1 周期配额模型与节流延迟原理

在 cgroup v2 中，`cpu.max` 以 `$MAX $PERIOD`（微秒）定义硬上限。例如 `100000 100000` 表示每 100ms 周期内所有线程累计最多消耗 100ms CPU 时间，等效 1 个逻辑核。

若沙箱内科学计算库（如 OpenBLAS）默认开启 4 线程并行，25ms 墙上时间就会耗尽 100ms 配额，随后在剩余 75ms 内被内核强制节流挂起。因此，启动环境变量须同步设置 `OMP_NUM_THREADS=1`、`OPENBLAS_NUM_THREADS=1`，使线程数与核数配额对齐。

### 4.2 内存硬上限与进程数炸弹防护

内存限制需将 `memory.max` 与 `memory.swap.max=0` 成对配置。若放任使用 Swap，内存泄漏脚本不会迅速 OOM 退出，而是引发高频磁盘换页抖动，拖累同机所有实例。

由于 cgroup v2 内存统计同时涵盖匿名页、页缓存与内核元数据对象，单靠内存上限即可封堵大文件缓存撑爆物理内存的风险。针对进程分叉炸弹，`pids.max` 可在达到上限时令 `fork`/`clone` 直接返回 `EAGAIN`，保护宿主机全局 PID 表。

```bash
SB_CG="/sys/fs/cgroup/agent_sandboxes/sb_027"
mkdir -p "$SB_CG"

# CPU 硬限 1 核与相对权重
echo "100000 100000" > "$SB_CG/cpu.max"
echo "100" > "$SB_CG/cpu.weight"

# 内存硬限 512MiB，高水位 448MiB，彻底禁用 Swap
echo $((512 * 1024 * 1024)) > "$SB_CG/memory.max"
echo $((448 * 1024 * 1024)) > "$SB_CG/memory.high"
echo "0" > "$SB_CG/memory.swap.max"

# 进程线程数硬限 64 与块设备限速 (示例设备号 259:0)
echo "64" > "$SB_CG/pids.max"
echo "259:0 rbps=20971520 wbps=10485760 riops=500 wiops=200" > "$SB_CG/io.max"
```

下表汇总了 cgroup v2 核心控制文件的边界语义、触限行为与常见配置误区。

| 控制文件 | 约束维度 | 触限时的内核行为 | 常见配置误区 |
| --- | --- | --- | --- |
| `cpu.max` | CPU 时间绝对上限 | 周期内强制节流挂起，下周期恢复 | 科学计算库未限线程，周期前段即耗尽配额 |
| `cpu.weight` | CPU 争抢相对权重 | 仅在宿主机满载竞争时按权重分配 | 误作硬上限，空闲时无法阻止单实例占满多核 |
| `memory.max` | 内存硬上限 | 触发 cgroup 级 OOM Killer 杀进程 | 未同步关闭 Swap，导致退化为慢速换页抖动 |
| `memory.swap.max` | 交换分区上限 | 禁止匿名页换出至磁盘 Swap | 默认值为 `max`，遗漏配置会放大宿主磁盘压力 |
| `pids.max` | 进程与线程总数 | `fork`/`clone` 返回 `EAGAIN` | 阈值过小会误伤正常运行时线程 |
| `io.max` | 块设备吞吐与 IOPS | 对缓冲写与直接 I/O 施加限速 | 忽略 `tmpfs` 不走块设备，需靠内存配额兜底 |

### 4.3 宿主机超售容量的假设推导

规划单机并发上限时，需为宿主机预留系统预算，并遵守“CPU 适度超售、物理内存零超售”原则。以下使用一组假设输入参数进行推导演示（仅作计算模型示例，非实测数据）：

- **假设宿主机规格**：16 逻辑核、32 GiB 内存；预留 2 核与 4 GiB 给内核、运行时与代理，可用预算为 14 核、28 GiB。
- **假设单沙箱配额**：`cpu.max` 为 1 核，`memory.max` 为 512 MiB，外层隔离壳固定底噪假设为 64 MiB。

按内存零超售计算，单机内存可承载实例上限为：

$$N_{\text{mem}} = \left\lfloor \frac{28 \times 1024}{512 + 64} \right\rfloor = \left\lfloor \frac{28672}{576} \right\rfloor = 49$$

若短脚本呈间歇特征，假设同时处于满载计算态的比例为 35%，则 CPU 维度承载上限约为：

$$N_{\text{cpu}} = \left\lfloor \frac{14}{1 \times 0.35} \right\rfloor = 40$$

取两项最小值 $\min(N_{\text{mem}}, N_{\text{cpu}}) = 40$。该推导表明，在假设输入下并发上限应锚定在 40 实例以内，严禁因内存超售诱发宿主机级连锁 OOM。

## 五、系统调用白名单与能力集最小化裁剪

在共享内核的容器形态下，缩减 Linux 能力集与系统调用暴露面是阻断内核提权漏洞的核心手段。

### 5.1 权限能力位全量丢弃与提权阻断

默认容器常保留十余项 Linux Capabilities（如 `CAP_NET_RAW`、`CAP_CHOWN`），而 Agent 业务脚本并不需要任何内核特权。标准加固依赖三项协同配置：

1. **全量丢弃能力位**：声明 `Drop: ["ALL"]`，杜绝构造原始套接字或绕过文件权限校验的可能。
2. **开启不可提权标志**：设置 `no_new_privs`（`allowPrivilegeEscalation: false`），并强制继承至所有子进程，阻断 SetUID 二进制提权。
3. **用户命名空间映射**：将沙箱 UID 映射至宿主机高位无权区间（如 `100000-165535`），即使逃逸也无宿主 root 权限。

### 5.2 Seccomp过滤高危调用

Seccomp-BPF 在系统调用进入内核主逻辑前执行过滤。高安全场景宜采用“默认拒绝 + 白名单”模式；过渡期至少须显式封禁 `ptrace`、`bpf`、`io_uring_setup`、`unshare`、`mount`、`userfaultfd` 与 `keyctl` 等历史高危逃逸接口。

以下 JSON 展示了高危系统调用拦截策略结构，命中时直接返回 `EPERM`（错误码 1）。

```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_AARCH64"],
  "syscalls": [
    {
      "names": [
        "ptrace", "bpf", "io_uring_setup", "io_uring_enter",
        "unshare", "setns", "mount", "umount2", "pivot_root",
        "userfaultfd", "keyctl", "kexec_load", "init_module"
      ],
      "action": "SCMP_ACT_ERRNO",
      "errnoRet": 1
    }
  ]
}
```

上线前可在测试环境先将动作设为 `SCMP_ACT_LOG` 观察合法依赖库调用轨迹，确认无误拦截后再收敛为严格白名单。

## 六、沙箱执行器生命周期与超时回收设计

执行结束后的状态清理同样属于安全边界。若前序会话残留了环境变量、临时文件或后台进程，跨租户复用将直接酿成数据泄露。

### 6.1 预热池复用与用后即毁权衡

调度架构通常在冷启动耗时与隔离纯净度之间取舍：

- **严格用后即毁**：每次执行新建实例并在结束后彻底销毁，隔离最彻底，但冷启动直接计入请求延迟。
- **预热池单次消费**：后台预先启动空白实例待命，签出执行后**直接销毁而不归还池中**，同时异步补齐新实例，兼顾低延迟与零残留。

同一租户的多轮会话若需保留变量状态，须将实例与“单租户 + 单会话 ID”强绑定，并施加空闲超时（Idle TTL）与最大存活时长双上限，严禁跨用户共享。

### 6.2 墙上时钟超时与输出截断控制

仅靠 `cpu.max` 无法拦截 `time.sleep(9999)` 或空管道阻塞，编排层必须叠加应用级护栏：一是强制墙上时钟超时（如 15～30 秒），到期向整组进程发送 `SIGKILL`；二是按字节上限（如 64 KiB）实时截断标准输出与错误流，防止死循环打印撑爆编排器内存或上下文窗口；三是确保沙箱内 PID 1 具备僵尸进程回收能力。

以下 Python 示例演示了独立进程组、墙上超时、流式字节截断与强制清理的封装逻辑。

```python
from contextlib import suppress
from subprocess import PIPE, STDOUT, Popen
import os, signal, time

def run_bounded(cmd, timeout=15, cap=65536):
    p = Popen(cmd, stdout=PIPE, stderr=STDOUT, start_new_session=True)
    out, cut, end = bytearray(), False, time.monotonic() + timeout
    try:
        while data := p.stdout.read(4096):
            if time.monotonic() > end:
                raise TimeoutError("timeout")
            if len(out) + len(data) > cap:
                out += data[:cap - len(out)]
                cut = True
                break
            out += data
        p.wait(timeout=max(0.1, end - time.monotonic()))
    finally:
        with suppress(ProcessLookupError):
            os.killpg(p.pid, signal.SIGKILL)
    return p.returncode, bytes(out), cut
```

生产架构中，此类超时与截断逻辑应作为编排层护栏与外层微虚拟机或容器运行时协同工作。

## 七、审计日志归集与逃逸异常可观测体系

缺乏观测闭环的沙箱难以区分正常高负载与持续逃逸试探。所有审计与指标采集均应在沙箱外部宿主机侧无侵入完成。

### 7.1 执行审计数据结构与指标采集

每次执行结束后，网关层在宿主存储写入结构化记录，涵盖租户标识、代码哈希、耗时、退出原因与安全拦截计数。核心指标直接取自三类内核数据源：

- **cgroup 统计**：读取 `cpu.stat`（`throttled_usec`）、`memory.peak` 与 `memory.events`（`oom_kill`）。
- **Seccomp 审计**：通过 auditd 或 eBPF 捕获被拒系统调用号与触发进程。
- **网络拒绝日志**：汇总 `nftables` 丢包记录与外层代理 403 日志，关联目标域名与解析 IP。

### 7.2 异常行为检索与告警阈值分级

借助 SQL 定时聚合审计日志，可快速定位持续探测边界的异常会话，如下所示。

```sql
SELECT
    tenant_id,
    COUNT(*) AS exec_cnt,
    SUM(CASE WHEN exit_reason = 'OOM_KILLED' THEN 1 ELSE 0 END) AS oom_cnt,
    SUM(seccomp_denied_cnt) AS seccomp_hits,
    SUM(egress_blocked_cnt) AS egress_hits,
    ROUND(AVG(cpu_throttled_ms), 2) AS avg_throttled_ms
FROM sandbox_exec_audit
WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '1 hour'
GROUP BY tenant_id
HAVING
    SUM(seccomp_denied_cnt) > 0
    OR SUM(egress_blocked_cnt) >= 3
    OR SUM(CASE WHEN exit_reason = 'OOM_KILLED' THEN 1 ELSE 0 END) >= 5
ORDER BY seccomp_hits DESC, egress_hits DESC;
```

按风险严重度可将可观测事件划分为四级响应矩阵，兼顾安全阻断与 Agent 自动纠错体验。

| 监控指标与事件 | 潜在风险含义 | 建议分级 | 自动化处置动作 |
| --- | --- | --- | --- |
| `seccomp_denied_cnt > 0` | 代码尝试调用受禁高危 syscall | 严重（P1） | 立即终止实例、封禁会话并触发人工复核 |
| 命中 `169.254.169.254` 或私网段 | 疑似 SSRF 或云凭据窃取探测 | 严重（P1） | 拦截报文、保留代码快照并降级租户信誉 |
| `pids.events` 触及 `max` 上限 | 疑似 fork 炸弹或子进程泄漏 | 高危（P2） | 强制销毁整个 cgroup，收紧会话并发配额 |
| `memory.events` 出现 `oom_kill` | 超大对象分配或恶意内存消耗 | 中危（P3） | 向 Agent 返回超限提示，引导脚本分块处理 |
| `cpu.stat` 节流占比持续偏高 | 计算密集或并行线程配置失配 | 低危（P4） | 校验线程环境变量或评估调整配额档位 |

将 P3/P4 级触限信息结构化回传给编排层，既能守住资源红线，也能帮助模型在下一轮生成中自动优化分批处理逻辑。

## 八、多边界协同要点与上线前检查清单

沙箱安全性取决于最薄弱边界的短板效应。只有将文件系统、网络、配额、内核裁剪与生命周期治理形成整体，才能在释放 Agent 代码能力的同时锁死爆炸半径。

### 8.1 核心技术要点与边界取舍总结

综合前述分析，工程落地应围绕五项核心原则展开：

- **强隔离优先于静态过滤**：正则或 AST 检查仅作辅助降噪，不能替代命名空间与微虚拟机边界。
- **文件系统只读与双限额**：根分区只读、工作区附带 `noexec,nosuid,nodev` 与容量/inode 双限，产物回传严防软链接穿越。
- **网络零信任与代理收敛**：默认彻底断网；需出站时禁直连 DNS，由外层代理统一解析并封堵元数据与私网段。
- **cgroup v2 四维硬限**：同步收紧 CPU、内存（禁 Swap）、PID 与块 I/O，宿主机容量坚守内存零超售红线。
- **最小权限与单次消费**：全量丢弃 Capabilities、启用 `no_new_privs` 与 Seccomp，配合预热池单次消费、墙上超时强杀与输出截断。

### 8.2 沙箱环境上线前安全检查清单

沙箱开放给真实业务流量前，可按以下清单逐项开展可复现验证：

- [ ] **只读根分区检查**：尝试向 `/etc`、`/usr` 及解释器目录写入文件，确认均返回 `Read-only file system`。
- [ ] **临时卷与软链检查**：验证 `/workspace` 具备 `noexec`、容量与 inode 上限；创建指向 `/etc/passwd` 的软链确认回收端拒绝读取。
- [ ] **特权与令牌检查**：确认进程为非 root（UID > 0），`CapEff` 为全零，`NoNewPrivs` 为 `1`，未挂载 ServiceAccount Token。
- [ ] **内网与 DNS 阻断检查**：探测 `169.254.169.254`、私网段与外部 UDP/53 端口，确认全部拦截且审计日志可查。
- [ ] **配额与炸弹压测检查**：运行死循环、大内存分配、进程分叉与长睡眠脚本，确认 `cpu.max`、`memory.max`（零 Swap）、`pids.max` 与墙上超时均按预期生效。
- [ ] **输出截断与清理检查**：运行海量输出脚本确认按字节上限截断；执行结束后核对宿主机进程表与 cgroup 目录，确认无孤儿进程与临时卷残留。
