# Docker 容器内 DNS 解析链路解析：内嵌解析器与 ndots 配置影响

> 在容器化部署架构中，服务互访与外部接口调用高度依赖域名解析。Docker 内嵌 DNS 解析器与 `/etc/resolv.conf` 中的 `ndots` 参数共同决定了请求流向、查询次数与延迟上限。厘清从应用系统调用到内核命名空间转发的完整链路，是排查间歇性超时与控制网络开销的基础。

## 一、容器内 DNS 解析的整体链路架构

容器内的域名解析由应用运行库、配置文件、Linux 内核网络协议栈与宿主机守护进程协同完成。

当进程发起域名请求时，调用先经过标准 C 库或语言自带解析器，再依据网络模式决定直连宿主机上游 DNS，还是进入 Docker 内嵌解析器处理。

### 1.1 应用层调用到系统库分发

C、Python、PHP、Java 以及开启 CGO 的 Go 程序解析域名时，通常调用操作系统的 `getaddrinfo()` 接口，由容器内的标准 C 库（`glibc` 或 `musl`）实现。

解析前，标准库会读取 `/etc/nsswitch.conf` 中的 `hosts` 配置（常见为 `files dns`），优先检索 `/etc/hosts` 静态映射，未命中时再进入 DNS 协议查询。

静态编译的纯 Go 程序（`CGO_ENABLED=0`）或 Node.js 的 `dns.resolve*` 接口会绕过部分系统库逻辑，直接解析 `/etc/resolv.conf` 并构造 DNS 报文，在重试与并发细节上可能与 `glibc` 存在差异。

### 1.2 内核协议栈与解析入口

确认需要发起网络查询后，解析器会依据 `/etc/resolv.conf` 中的 `nameserver`、`search` 与 `options` 指令，结合 `ndots` 规则生成候选域名并发送 `A` 或 `AAAA` 请求。

在自定义网络中，容器默认将查询发往 `127.0.0.11:53`。报文会触发容器 Network Namespace 内的 `iptables` 规则，最终交由宿主机 `dockerd` 托管的内嵌 DNS 模块处理。

```mermaid
flowchart TD
    A["容器内应用进程 (getaddrinfo)"] --> B["读取 /etc/nsswitch.conf"]
    B --> C{"命中 /etc/hosts ?"}
    C -- "是" --> D["直接返回静态 IP"]
    C -- "否" --> E["解析 /etc/resolv.conf 与 ndots"]
    E --> F["发送查询至 127.0.0.11:53"]
    F --> G["容器 netns 内 iptables DNAT"]
    G --> H["Docker 内嵌 DNS 解析器"]
    H --> I{"命中同网络容器记录 ?"}
    I -- "是" --> J["返回容器内网 IP"]
    I -- "否" --> K["转发至上游外部 DNS"]
```

如图所示，容器内网域名与外部公网域名在 `127.0.0.11` 处分流。内部服务发现无需离开宿主机，外部域名则由上游递归解析，两类请求对 `ndots` 参数的敏感度截然不同。

## 二、默认桥接与自定义网络解析差异

Docker 的不同网络模式决定了 `/etc/resolv.conf` 的生成机制，也直接决定容器是否启用内嵌 DNS 解析器。

### 2.1 默认bridge网络解析模式

未显式指定 `--network` 的容器默认接入 `bridge`（对应 `docker0` 网桥）。该模式下不会启用 `127.0.0.11` 内嵌解析器。

守护进程会直接复制宿主机的 `/etc/resolv.conf` 并过滤掉本地回环地址（如 `127.0.0.1` 或 `127.0.0.53`）。若宿主机存在 `/run/systemd/resolve/resolv.conf`，现代 Docker 会优先提取其中的真实上游地址。

若过滤回环地址后无可用 `nameserver`，Docker 会回退写入 `8.8.8.8` 与 `8.8.4.4`。默认桥接容器能解析公网域名，但不支持按容器名称自动发现同网段其他容器。

### 2.2 自定义网络服务发现能力

通过 `docker network create` 创建的自定义 `bridge`、`overlay` 或 `ipvlan` 网络均会激活内嵌 DNS，并将容器内 `/etc/resolv.conf` 指向 `nameserver 127.0.0.11`。

同一自定义网络中的容器可通过容器名、`--network-alias` 别名或 Compose 服务名互访。多容器共享同一别名时，内嵌 DNS 会轮询返回 IP 列表，提供基础服务发现能力。

```text
# 1. 默认 bridge 网络容器内的 /etc/resolv.conf（继承宿主机配置）
search corp.internal prod.local
nameserver 10.96.0.10
options ndots:2 timeout:2 attempts:2

# 2. 自定义 bridge 网络容器内的 /etc/resolv.conf（启用内嵌解析器）
search corp.internal prod.local
nameserver 127.0.0.11
options ndots:0

# 3. 常见 /etc/nsswitch.conf 关键行
hosts: files dns
```

自定义网络默认写入 `options ndots:0`，但宿主机或编排层传入的 `search` 域列表仍可能被保留。一旦外部参数将 `ndots` 调高，搜索域便会立即参与域名拼接。

### 2.3 网络模式对比与边界

以下表格对比了四种常见 Docker 网络模式的 DNS 解析机制与适用边界。

| 网络模式 | 解析器入口 | 同网段容器名解析 | `/etc/resolv.conf` 来源 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| 默认 `bridge` | 宿主机上游 DNS 或 `8.8.8.8` | 不支持（仅旧版 `--link`） | 复制并过滤宿主机文件 | 单容器工具测试 |
| 自定义 `bridge` | 内嵌 DNS (`127.0.0.11`) | 支持容器名与别名轮询 | `libnetwork` 动态生成 | 单机微服务、Compose |
| `overlay` 网络 | 内嵌 DNS (`127.0.0.11`) | 支持跨主机服务名与 VIP | `libnetwork` 动态生成 | Swarm 多节点集群 |
| `host` 网络 | 与宿主机一致 | 不适用（共享主机网络） | 共享宿主机文件 | 低延迟代理、主机监控 |

需要按服务名互访的多容器应用均应使用自定义网络。使用 `host` 模式时，容器绕过 `127.0.0.11`，其解析行为与宿主机普通进程完全一致。

## 三、Docker内嵌解析器的转发机制

容器内执行 `ps aux` 看不到监听 53 端口的进程。`127.0.0.11` 的响应能力由宿主机 `dockerd` 跨命名空间绑定套接字与 `iptables` NAT 转发共同实现。

### 3.1 监听套接字与DNAT拦截

容器加入自定义网络时，`dockerd`（`libnetwork` 模块）会切入容器 Network Namespace，在 `127.0.0.11` 上分别绑定一个随机高端口 UDP 套接字与 TCP 套接字。

随后 `libnetwork` 在容器命名空间的 `nat` 表写入 `DOCKER_OUTPUT` 与 `DOCKER_POSTROUTING` 链。发往 `127.0.0.11:53` 的流量会被 `DNAT` 重定向至随机监听端口，回包时再经 `SNAT` 将源端口还原为 `53`。

```bash
# 获取容器 PID 并检查其网络命名空间内的 nat 表规则
PID=$(docker inspect -f '{{.State.Pid}}' app-container)
nsenter -t "$PID" -n iptables -t nat -S

# 典型规则片段：127.0.0.11:53 映射至 dockerd 随机端口
# -A OUTPUT -d 127.0.0.11/32 -j DOCKER_OUTPUT
# -A DOCKER_OUTPUT -d 127.0.0.11/32 -p tcp --dport 53 -j DNAT --to-destination 127.0.0.11:41289
# -A DOCKER_OUTPUT -d 127.0.0.11/32 -p udp --dport 53 -j DNAT --to-destination 127.0.0.11:52194
# -A DOCKER_POSTROUTING -s 127.0.0.11/32 -p udp --sport 52194 -j SNAT --to-source :53
```

由于查询经过 `nat` 表转换，每一次发往 `127.0.0.11` 的 UDP 解析都会在内核 `nf_conntrack` 中创建或复用连接跟踪条目。

### 3.2 内网记录查找与上游转发

`dockerd` 收到转发报文后，首先查询当前网络在内存中维护的本地服务注册表。命中同网段容器名或别名时，内嵌 DNS 直接返回权威应答，不产生外网流量。

若同网络内存在该容器名但缺少请求的记录类型（例如纯 IPv4 网络查询 `AAAA`），内嵌 DNS 会返回空应答（`NOERROR` 且 `ANSWER: 0`），防止内部容器名泄露至外部 DNS。

未命中本地注册表的域名会被转发至上游外部服务器列表（`extServers`）。该列表来源于宿主机 `/etc/resolv.conf`、`daemon.json` 中的 `dns` 或容器启动参数 `--dns`。

### 3.3 并发转发与超时回退机制

`libnetwork` 为每个容器沙箱默认保留最多 3 个上游外部 DNS 地址，并按序发起转发尝试。

当首个上游在默认超时窗口（约 4 秒）内无响应，或返回 `SERVFAIL`、`REFUSED` 等异常状态码时，内嵌 DNS 会切换至下一个上游服务器；若收到明确 `NXDOMAIN`，通常直接回传给客户端。

Docker 内嵌解析器默认**不提供长期外部域名缓存**。高频访问外部域名的短连接应用若无本地缓存或连接复用，每次解析都会穿透 `127.0.0.11` 直达上游，显著放大上游 DNS 负载。

## 四、ndots参数与搜索域展开规则

许多容器环境中的 DNS 延迟抖动或上游 QPS 激增并非网络中断所致，而是 `search` 列表与 `options ndots:N` 叠加触发了大量隐式查询。

### 4.1 解析配置文件核心指令

`/etc/resolv.conf` 中决定域名拼装与重传行为的核心指令包括以下四项：

- **`nameserver`**：指定上游 DNS 地址，标准库最多读取 3 条，超出部分不生效。
- **`search`**：定义搜索域后缀列表，以空格分隔，用于补全内部短域名。
- **`options ndots:N`**：设定点号阈值 `N`（默认 `1`，范围 `0`～`15`），决定优先查绝对域名还是先拼搜索域。
- **`options timeout:T attempts:A`**：设定单次等待秒数（默认 `5` 秒）与最大重试轮次（默认 `2` 次）。

纯 Docker 自定义网络默认写入 `options ndots:0`，以避免短容器名误拼宿主机搜索域。但在编排场景下，通过 `--dns-opt`、Compose `dns_opt` 或 Kubernetes `ClusterFirst`（默认 `ndots:5`）调高该值后，解析顺序会发生明显变化。

### 4.2 ndots阈值的判定流程

标准解析库收到域名 `Q` 时，会统计其包含的句点 `.` 数量 `dots(Q)`，并按以下分支顺序判定：

1. **末尾带点号（如 `api.example.com.`）**：无论 `ndots` 为何值，均视为绝对完全限定域名（FQDN），直接原样查询，不拼接 `search` 后缀。
2. **`dots(Q) >= N`**：优先按绝对域名查询；仅在失败或无记录时，才依次拼接 `search` 后缀重试。
3. **`dots(Q) < N`**：必须先按顺序拼接 `search` 列表中的每个后缀发起查询；全部失败后，最后才以原始 `Q` 作为绝对域名查询。

`ndots:0` 时任意域名都满足 `dots(Q) >= 0`，因此始终先发绝对查询，这正是 Docker 自定义网络兼顾容器短名直查与外网效率的默认取舍。

### 4.3 尾部点号对FQDN的锁定

假设容器配置了 `options ndots:5`，且 `search` 包含 `app.svc.cluster.local`、`svc.cluster.local` 与 `cluster.local` 三个搜索域。访问含 3 个点号的 `api.payment.example.com` 时，因 `3 < 5` 会先触发搜索域展开。

解析库会依次请求 `api.payment.example.com.app.svc.cluster.local`、`api.payment.example.com.svc.cluster.local` 与 `api.payment.example.com.cluster.local`，在前三次均收到 `NXDOMAIN` 后，第四步才查询真实目标。

若将目标写为带尾部点号的 `api.payment.example.com.`，可跳过全部搜索域拼接直接命中。但工程实践需评估兼容性，部分反向代理的 `Host` 匹配或 HTTPS 证书 SAN/SNI 校验可能不接受末尾带点的主机名。

## 五、高ndots值引发的查询放大推导

为量化 `ndots` 与搜索域对查询流量和延迟的影响，下文采用**明确标注的假设输入**，通过公式与可复现脚本进行推导演示。

### 5.1 搜索域叠加下的请求放大

设搜索域数量为 $S$，双栈查询倍率为 $F$（仅查 `A` 记录时 $F = 1$，同时查 `A` 与 `AAAA` 时 $F = 2$）。对于无尾部点号、点号数为 $D$ 的外部有效域名：

- 当 $D \ge \text{ndots}$ 时，首次绝对查询命中，报文数为：
  $$Q_{\text{hit}} = 1 \times F$$
- 当 $D < \text{ndots}$ 时，需先遍历全部 $S$ 个无效后缀再查原域名，报文数为：
  $$Q_{\text{miss}} = (S + 1) \times F$$

以下 Python 脚本用于模拟不同 `ndots` 与搜索域下的候选查询序列及总报文数，可直接运行复现推导过程。

```python
def sim_dns(domain: str, searches: list[str], ndots: int, dual: bool = True):
    # 末尾带点号直接视为 FQDN，跳过搜索域拼接
    if domain.endswith("."):
        names = [domain.rstrip(".")]
    else:
        ext = [f"{domain}.{s}" for s in searches]
        names = ext + [domain] if domain.count(".") < ndots else [domain]
    qtypes = ("A", "AAAA") if dual else ("A",)
    return [f"{h}({t})" for h in names for t in qtypes]

search = ["prod.svc.cluster.local", "svc.cluster.local", "cluster.local"]
for n in (0, 2, 5):
    seq = sim_dns("api.example.com", search, ndots=n)
    print(f"ndots={n}: pkts={len(seq)}, first={seq[0]}, last={seq[-1]}")
```

脚本推导结果表明，对于含 2 个点号的 `api.example.com`，在 3 个搜索域与双栈模式下：`ndots=0` 与 `ndots=2` 仅发送 `2` 个报文；`ndots=5` 则发出 `8` 个报文，查询量放大为 `4` 倍。

### 5.2 延迟与连接跟踪压力推导

请求放大不仅抬升上游 DNS QPS，还会增加首包建连耗时并消耗宿主机与容器的 `nf_conntrack` 表项。

以下表格为**假设输入下的推导演示**（非生产实测数据）：假设搜索域 $S = 3$、双栈查询 $F = 2$、单次无效内网 `NXDOMAIN` 耗时 $2\text{ ms}$、外网命中耗时 $15\text{ ms}$、客户端串行步进，且业务每分钟发起 `1,000` 次无缓存解析。

| 配置方案（针对 `api.example.com`） | 搜索域拼接次数 | 单次报文数 (A+AAAA) | 推导理论耗时（假设输入） | 每分钟 Conntrack 增量（假设输入） |
| --- | --- | --- | --- | --- |
| `ndots:0`（Docker 自定义网络默认） | 0 次 | 2 个 | $15\text{ ms}$ | 2,000 条 |
| `ndots:2`（适配两级外网域名） | 0 次 | 2 个 | $15\text{ ms}$ | 2,000 条 |
| `ndots:5`（典型集群默认） | 3 次无效 + 1 次命中 | 8 个 | $3 \times 2 + 15 = 21\text{ ms}$ | 8,000 条 |
| `ndots:5` + 尾部点号 FQDN | 0 次 | 2 个 | $15\text{ ms}$ | 2,000 条 |

当本地 DNS 响应正常时，单次耗时增幅仅数毫秒，但每分钟 UDP 连接跟踪项却增至 4 倍。一旦上游抖动或搜索域响应缓慢，高 `ndots` 会导致串行超时叠加，加剧 `nf_conntrack` 压力并引发建连超时。

### 5.3 双栈查询与无效记录损耗

现代 Linux 容器调用 `getaddrinfo()` 且未限定 `AF_INET` 时，默认同时发送 `A` 与 `AAAA` 查询。

`glibc` 默认通过同一个客户端 UDP 源端口并发发送这两个报文。经过 Docker `iptables` NAT 或集群 `kube-proxy` DNAT 时，同源端口的双报文可能在多核 CPU 上竞争插入同一个 `nf_conntrack` 条目。

当内核发生连接跟踪冲突丢包（`insert_failed` 递增）时，丢失的报文不会立即报错，而是等待 `options timeout`（默认 `5` 秒）后重传。配合 `ndots:5` 的 4 倍报文放大，触发 5 秒级长尾延迟的概率会随之显著上升。

## 六、glibc与musl解析器行为对比

基础镜像发行版决定了容器内标准 C 库类型：Debian、Ubuntu 与 Rocky Linux 基于 `glibc`，Alpine Linux 基于 `musl`。两者在 DNS 解析器上的实现差异，会使相同的 `/etc/resolv.conf` 产生不同表现。

### 6.1 glibc串行与超时重试特征

`glibc`（`libresolv`）对 `/etc/resolv.conf` 选项支持最全。多 `nameserver` 场景下默认按顺序尝试，仅在超时后切换下一台（启用 `options rotate` 可轮询起点）。

针对同源端口并发 `A`/`AAAA` 导致的 `conntrack` 竞争丢包，`glibc` 提供三类缓解参数：

- **`single-request-reopen`**：同一套接字并发发送 `A`/`AAAA` 仅收到一个应答时，关闭原套接字并换新源端口重试，降低长尾超时概率。
- **`single-request`**：强制先发 `A` 记录收到响应后再发 `AAAA`，彻底避免同端口并发竞争，但正常耗时增加一次 RTT。
- **`use-vc`**：强制使用 TCP 发起 DNS 查询，避开 UDP 丢包与 5 秒重传，但会提高 TCP 握手与连接开销。

### 6.2 musl并行转发与截断处理

`musl` 追求轻量实现，其解析器在多 `nameserver` 配置下会向所有上游同时并发广播查询，并采纳最先返回的确定应答。

若同时配置内网 DNS 与公网 DNS，一旦公网 DNS 比内网更快返回 `NXDOMAIN`，`musl` 可能直接判定内部域名不存在，而不像 `glibc` 那样优先信任第一台服务器。

同时，`musl` 会静默忽略 `single-request-reopen`、`rotate` 与 `use-vc` 等选项。早期版本（`musl < 1.2.4`）还缺少对截断响应（`TC=1`）自动回退 TCP 的支持，直到 `musl 1.2.4`（Alpine 3.18+）才正式补齐。

### 6.3 常见基础镜像适配要点

下表汇总了 `glibc` 与 `musl` 在容器 DNS 解析中的关键差异与适配边界。

| 对比维度 | `glibc`（Debian / Ubuntu / CentOS） | `musl`（Alpine Linux） | 容器化适配要点 |
| --- | --- | --- | --- |
| 多 `nameserver` 策略模式 | 默认串行尝试，超时切换 | 并发广播所有上游，取先回结果 | Alpine 勿混配内网与公网 DNS |
| `ndots` 与 `search` 支持 | 完整支持标准阈值展开 | 支持 `ndots` 与 `search` 拼接 | 均需避免过高 `ndots` 放大流量 |
| `single-request-reopen` | 支持，缓解 UDP 端口冲突 | 不支持，配置项被静默忽略 | Alpine 宜靠 `ndots` 与缓存缓解 |
| `use-vc`（强制 TCP） | 支持，适合高丢包网络 | 不支持 | 启用前确认上游 TCP 并发容量 |
| 大包 TCP 回退 (`TC=1`) | 长期完整支持 | `1.2.4`（Alpine 3.18+）起支持 | 避免老旧 Alpine 解析超长记录 |
| 诊断工具包 | `dnsutils` / `bind-tools` | `bind-tools` / `tcpdump` | 区分 `dig` 与 `getent` 路径 |

需要对比两类镜像的底层解析行为时，可通过以下多阶段 Dockerfile 构建最小化诊断镜像分别验证。

```dockerfile
# 构建 musl 与 glibc 最小化 DNS 诊断镜像
FROM alpine:3.20 AS diag-musl
RUN apk add --no-cache bind-tools curl tcpdump
ENTRYPOINT ["sh"]

FROM debian:bookworm-slim AS diag-glibc
RUN apt-get update && apt-get install -y --no-install-recommends \
    dnsutils curl tcpdump && rm -rf /var/lib/apt/lists/*
ENTRYPOINT ["bash"]
```

排查时需注意，`dig` 自带独立解析逻辑，默认不读取 `/etc/nsswitch.conf` 且不自动应用 `search` 域。验证 `ndots` 展开效果应使用 `dig +search` 或 `getent ahosts <域名>`。

## 七、容器DNS配置优化与调优方案

针对内嵌 DNS 无外部缓存、高 `ndots` 放大以及 UDP NAT 竞争三类问题，可从守护进程、编排配置、代理层缓存与应用层四个维度进行治理。

### 7.1 守护进程与容器参数配置

在单机或自建宿主机集群中，可通过 `/etc/docker/daemon.json` 统一配置内网 DNS、精简搜索域与合理的超时参数，重启 `dockerd` 后对新建容器生效。

```json
{
  "dns": ["10.96.0.10", "10.96.0.11"],
  "dns-search": ["internal.corp"],
  "dns-opts": [
    "ndots:2",
    "timeout:2",
    "attempts:2",
    "single-request-reopen"
  ]
}
```

将 `timeout` 由 `5` 秒缩减为 `2` 秒可在偶发丢包时更快重试；将 `ndots` 设为 `2` 既能照顾内部短名，又可让 `api.example.com` 等两级以上外网域名一步直达。在自定义网络中，`daemon.json` 的 `dns` 会作为 `127.0.0.11` 的外部上游 `extServers` 生效。

### 7.2 编排文件与代理层缓存

当同宿主机内不同服务的解析诉求不一致时，应在 `docker-compose.yml` 中按服务粒度精细覆写 `dns_search` 与 `dns_opt`。

```yaml
services:
  order-api:
    image: registry.internal/order-api:1.4.2
    networks:
      - app-net
    dns:
      - 10.96.0.10
    dns_search:
      - app.internal
    dns_opt:
      - ndots:1
      - timeout:2
      - attempts:2
      - single-request-reopen

networks:
  app-net:
    driver: bridge
```

在反向代理层引入受控缓存可大幅降低 `127.0.0.11` 的穿透频次。容器化 Nginx 访问动态容器服务名时，应显式指定 `resolver 127.0.0.11` 并结合变量化 `proxy_pass` 触发按 TTL 重解析。

```nginx
http {
    # 指向内嵌 DNS，缓存 30 秒并在纯 IPv4 网络关闭 AAAA 查询
    resolver 127.0.0.11 valid=30s ipv6=off;
    resolver_timeout 2s;

    server {
        listen 80;
        location /api/ {
            set $upstream_host "order-api";
            proxy_pass http://$upstream_host:8080;
        }
    }
}
```

在纯 IPv4 容器网络中添加 `ipv6=off` 可直接削减一半无效 `AAAA` 请求；`valid=30s` 则兼顾了缓存命中率与后端重建后的 IP 刷新速度。

对于更高解析并发的宿主机，还可在主机侧部署轻量级本地缓存 DNS（如 `dnsmasq` 或 `CoreDNS` 缓存插件）作为 `127.0.0.11` 的一级上游，承接全机容器的外网解析请求。

### 7.3 应用层域名规范与连接复用

除网络层配置外，应用运行时的连接与缓存治理同样关键：

- **启用 HTTP Keep-Alive 与连接池**：长连接复用可将绝大多数请求的解析成本摊薄至零，仅在建连或重建阶段触发查询。
- **校验运行时 DNS 缓存 TTL**：例如 JVM 需合理配置 `networkaddress.cache.ttl`，既防止永久缓存过期 IP，也避免设为 `0` 引发高频解析风暴。
- **谨慎使用尾部点号 FQDN**：仅在确认目标代理与 TLS 证书校验兼容的前提下使用尾点；常规 HTTPS 外调优先通过调低 `ndots` 解决。
- **收敛未使用的 IPv6 查询**：纯 IPv4 环境下在应用客户端显式优先 IPv4，可从源头规避双栈并发触发的 `conntrack` 竞争。

## 八、DNS故障排查流程与上线检查清单

容器内出现解析缓慢、间歇性 `Temporary failure in name resolution` 或解析异常时，应按配置核对、系统库复现、直连对比与抓包验证四步定位根因。

### 8.1 分层诊断与抓包验证方法

以下命令覆盖了从配置文件检查到 `tcpdump` 抓包的完整排查路径，可直接用于容器或宿主命名空间现场取证。

```bash
# 1. 核对容器内实际生效的解析配置与 nsswitch 顺序
cat /etc/resolv.conf
grep ^hosts /etc/nsswitch.conf

# 2. 通过 getent 复现系统库完整链路（含 /etc/hosts 与 ndots）
getent ahosts api.example.com

# 3. 对比启用搜索域与直连外部上游的耗时及状态码
dig +search api.example.com
dig @10.96.0.10 api.example.com +stats

# 4. 抓包观察 53 端口实际查询序列、NXDOMAIN 数量与重传间隔
tcpdump -i any -nn port 53
```

分析抓包结果时重点观察三项指标：第一，单个外部域名是否伴随多次拼接内部后缀的 `NXDOMAIN`，用以确认 `ndots` 放大；第二，相同事务 ID 是否间隔 `5` 秒或 `2` 秒重传，用以确认丢包或超时；第三，是否存在大量无实际地址的 `AAAA` 查询。

宿主机侧可配合 `conntrack -S` 观察 `insert_failed` 与 `drop` 计数是否随解析高峰同步上升，以确认是否存在连接跟踪表溢出或源端口冲突。

### 8.2 核心要点与上线检查清单

综上，Docker 容器内 DNS 性能由网络模式、`127.0.0.11` 内嵌解析转发机制、`ndots` 与搜索域组合及底层 C 库实现共同决定。高 `ndots` 叠加冗长搜索域与双栈并发，容易放大报文量并诱发 NAT 连接跟踪丢包。

容器化服务上线或调整网络参数前，建议逐项完成以下核查：

- **网络模式确认**：需要容器名互访的多服务应用均已接入自定义 `bridge` 或 `overlay` 网络，未混用默认 `bridge`。
- **配置生效核验**：检查运行态容器 `/etc/resolv.conf`，确认 `nameserver`、`search` 长度与 `options ndots` 符合预期，无冗余失效域。
- **阈值与超时合理性**：确保 `ndots` 匹配内部域名层级（常规建议控制在 `0`～`2`），且 `timeout` 与 `attempts` 未保留过长阻塞窗口。
- **基础镜像 C 库兼容**：明确镜像属于 `glibc` 或 `musl`；Alpine 版本不低于 `3.18`（`musl >= 1.2.4`），且不依赖被 `musl` 忽略的 `glibc` 专属选项。
- **缓存与双栈收敛**：高频外调链路已启用连接池复用或代理层/主机层 DNS 缓存；纯 IPv4 场景已关闭无用的 `AAAA` 解析。
- **连接跟踪水位监控**：宿主机已监控 `nf_conntrack_count`、`nf_conntrack_max` 与 `insert_failed`，防止高峰期静默丢包。
