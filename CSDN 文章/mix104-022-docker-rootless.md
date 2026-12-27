# Docker Rootless 无根模式实战：内核命名空间与安全隔离落地

> 在一次季度红队容器逃逸演练里，安全同事只花了 12 分钟，就靠业务容器里一个误挂载的 `docker.sock` 和默认以 root 运行的守护进程，直接拿到了宿主机 root shell。如果公司所有测试机、构建机和边缘节点还在用传统 root 权限的 `dockerd`，任何一个容器内漏洞都可能演变成整台宿主机沦陷。

## 一、从一次容器逃逸演练谈起

### 1.1 演练现场与提权风险复盘

那次演练的目标是一台对外提供 CI/CD 构建服务的 Ubuntu 22.04 节点。研发为了在容器里打包镜像，图省事把宿主机的 `/var/run/docker.sock` 直接挂进了 Runner 容器，同时还没给用户加任何权限收敛。

红队拿到一个普通构建任务的执行权限后，连提权漏洞都没找，直接调用挂载进来的 Socket 拉起了一个特权容器并把宿主机 `/` 目录挂进 `/host`。两行命令之后，宿主机 `/etc/shadow` 和 SSH 私钥就全成了囊中之物。

复盘会上大家达成了一个共识：只要 `dockerd` 本身跑在宿主机 `uid 0` 下，加上默认 `docker` 用户组本质等价于无密码 root，宿主机和容器之间的安全边界就薄得像一张窗户纸。

### 1.2 传统守护进程的安全短板

在传统的 Rootful 架构下，哪怕业务镜像里写好了 `USER app`，负责拉起容器、挂载卷、配置网卡和执行 `docker exec` 的核心守护进程依然是宿主机 root。任何影响守护进程自身、runc 或 BuildKit 的高危漏洞，都可能直接绕过应用层用户限制。

更麻烦的是多租户研发环境。十几个项目组共用一台跳板或测试机时，只要把谁加进了 `docker` 组，他就能随意挂载别人目录甚至改写宿主机内核配置，权限审计几乎形同虚设。

### 1.3 无根模式带来的隔离边界

Docker 从 20.10 开始将 Rootless（无根模式）正式带入生产可用阶段。它的核心突破是把**整个守护进程 `dockerd` 和 `containerd` 都放到普通用户的命名空间里运行**，不需要宿主机 root 权限，也不依赖任何 setuid 守护进程。

就算攻击者成功逃逸出了业务容器，甚至打穿了 `dockerd` 本身，他落到宿主机上时手里攥着的也只是一个没有任何特权的普通账号（比如 `runner`）。不仅改不了 `/etc`，连监听 80 端口或卸载宿主机服务都做不到。

## 二、核心内核命名空间与映射原理

### 2.1 用户命名空间与身份重映射

Rootless 能够骗过容器进程“让它以为自己是 root”，靠的是 Linux 内核的 **User Namespace（用户命名空间）**。宿主机启动无根守护进程时，会由 `rootlesskit` 调用 `newuidmap` 和 `newgidmap`，把一段预先分配的从属 UID 区间（SubUID）映射进新的命名空间。

举个直观例子：假设宿主机用户 `devops` 的 UID 是 `1001`，`/etc/subuid` 给它划了 `100000:65536` 这段区间。进入容器后，容器里的 `uid 0`（root）在宿主机视角其实只是 `1001`；容器里的 `uid 1000`（app）在宿主机上则是 `100999`。

```mermaid
flowchart LR
    A["宿主机普通用户 devops (uid 1001)"] --> B["rootlesskit 启动用户命名空间"]
    B --> C["newuidmap 映射 100000..165535"]
    C --> D["命名空间内伪装 uid 0"]
    D --> E["无根 dockerd + containerd"]
    E --> F["用户态网络 slirp4netns / pasta"]
    E --> G["存储驱动 fuse-overlayfs / overlay2"]
    F --> H["业务容器 (宿主机无 root 特权)"]
    G --> H
```

这套映射最妙的地方在于“双向隔离”。容器内应用依然可以照常装依赖、绑定本地目录甚至切换 `USER`，但所有系统调用一旦越过命名空间边界，内核立刻按映射后的普通 UID 进行严格的 DAC 权限校验。

### 2.2 挂载网络与进程树隔离

只有 User Namespace 还不够，无根守护进程还要同时创建 Mount、Network、PID、IPC 和 UTS 五个独立命名空间。在私有的 Mount Namespace 中，`dockerd` 才有资格把镜像层和 `/proc`、`/sys` 挂载起来，而不污染宿主机挂载表。

由于普通用户没有权限在宿主机创建 `veth` 虚拟网卡和修改 `iptables` 规则，Network Namespace 需要借助用户态工具接管流量。常见做法是用 `slirp4netns` 或性能更好的 `pasta` 在用户态把容器出站包转换成普通 Socket 请求发往宿主机网络栈。

### 2.3 宿主机与容器的权限对照

很多团队在选型时容易混淆 Rootless 和传统的 `userns-remap`。两者都用了用户命名空间，但安全水位完全不在一个量级。下面的对照表能一眼看清差异：

| 对比维度 | 传统 Rootful 模式 | `userns-remap` 模式 | Docker Rootless 模式 |
| --- | --- | --- | --- |
| `dockerd` 进程身份 | 宿主机 `root (0)` | 宿主机 `root (0)` | 普通用户（如 `1001`） |
| `containerd/runc` 漏洞影响 | 直接获取宿主机 root | 仍可能波及宿主机 root | 仅限于普通用户权限 |
| `/var/run/docker.sock` 位置 | 全局共享（极高危） | 全局共享 | `$XDG_RUNTIME_DIR/docker.sock` |
| 支持 `--privileged` 破墙 | 是（可挂载宿主机 `/`） | 受限但守护进程仍为 root | 仅命名空间内伪特权 |
| 绑定 `< 1024` 端口 | 原生支持 | 原生支持 | 默认禁止，需额外授权 |
| 多租户同机部署隔离 | 极差 | 一般 | 极佳（每用户独立实例） |

一句话总结：`userns-remap` 只防容器内应用，不防守护进程自身被击穿；只有 Rootless 把整个运行时链条都压到了普通用户权限之下，才是真正的纵深防御。

## 三、前置内核检查与无根环境部署

### 3.1 检查内核参数与映射区间

正式安装前，先别急着敲安装脚本，花 30 秒把宿主机内核版本、非特权用户命名空间开关和 SubUID 区间核对清楚。大多数 Rootless 装不上报错，十有八九卡在这三个前置条件上。

在 Ubuntu 22.04+/Debian 12+/RHEL 9+ 上，通常只要确认内核 ≥ 5.13、存在 `uidmap` 工具包，并且当前用户拥有至少 65536 个连续 SubUID/SubGID 就足够跑起完整生产负载。

```bash
# 1. 内核、SubUID 与依赖检查
uname -r && grep "^$(whoami):" /etc/subuid /etc/subgid
sudo apt-get install -y uidmap dbus-user-session fuse-overlayfs slirp4netns pasta

# 2. 普通用户安装无根服务（切勿加 sudo）
dockerd-rootless-setuptool.sh install
export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock
docker context use rootless && systemctl --user enable --now docker
```

特别提醒 Ubuntu 24.04 用户：新系统默认开启了 `kernel.apparmor_restrict_unprivileged_userns=1`。

遇到 `permission denied` 时，切勿全局关闭 AppArmor，应按官方指导仅给 `rootlesskit` 添加放行 profile。

### 3.2 启动验证与身份确认

若机器此前装过 Rootful 版 `docker.service`，记得先停用系统级服务，防止研发误连错 Socket。

装完后执行 `docker info | grep -i rootless`，确认 `Security Options` 中出现 `name=rootless` 即可视为就绪。

### 3.3 固化用户级守护进程配置

Rootless 的配置文件不再是 `/etc/docker/daemon.json`，而是位于普通用户目录下的 `~/.config/docker/daemon.json`。我们通常会在上线基线里把日志轮转、默认 `no-new-privileges` 和镜像仓库加速一并固化进去，防止磁盘被无限打满。

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "50m", "max-file": "3" },
  "no-new-privileges": true,
  "live-restore": true,
  "userland-proxy": false
}
```

每次修改 `~/.config/docker/daemon.json` 后，记得运行 `systemctl --user restart docker` 让配置生效。在多用户服务器上，不同用户的配置、镜像缓存和卷目录都严格隔离在各自的 `~/.local/share/docker` 下，互不干扰。

## 四、网络栈选型与低位端口处理

### 4.1 两种用户态网络后端对比

无根容器上线后，大家最先体感到的差异就是网络。默认使用的 `slirp4netns` 兼容性很好，但在大并发短连接和千兆文件传输场景下，用户态包转发的 CPU 开销和延迟损耗会比较明显。

如果你用的是较新的 Docker 27+ 和 Linux 内核，我强烈推荐把网络驱动切到 `pasta`（或为高吞吐微服务引入 `bypass4netns` 加速）。下表整理了三种常见用户态网络方案的实测取舍：

| 网络后端 | 典型吞吐表现 | 保留真实源 IP | 额外依赖与版本要求 | 适用场景建议 |
| --- | --- | --- | --- | --- |
| `slirp4netns` | 约宿主 35%～50% | 默认否（显示网关 IP） | 老版本自带，兼容性最好 | CI 构建机、低流量工具容器 |
| `pasta` | 约宿主 75%～90% | 原生支持（无 NAT 畸变） | 需 `passt` 包与新版 Docker | 常规 Web 服务与 API 节点 |
| `bypass4netns` | 接近宿主 95%+ | 取决于配置 | 需额外安装 seccomp 拦截组件 | 高并发数据库、压测/网关 |
| `host`（配合 rootless） | 仅隔离命名空间 | 是 | 需 `DOCKERD_ROOTLESS_ROOTLESSKIT_NET=host` | 极端性能场景（会削弱网络隔离） |

生产切换时只需在用户级 service 环境变量里加上 `DOCKERD_ROOTLESS_ROOTLESSKIT_NET=pasta` 并重启用户服务即可生效，不需要改动任何业务代码。

### 4.2 绑定低位端口的两种解法

业务迁移到 Rootless 的第二个高频卡点是“为什么 Nginx 绑不了 80 和 443 端口”。因为 Linux 默认把 `< 1024` 划为特权端口，普通用户启动的 `dockerd` 同样没有 `CAP_NET_BIND_SERVICE` 权限。

工程上有两种最稳的解法：**首选方案**是容器和宿主机映射都走高位端口（例如 `8080:8080`、`8443:8443`），前面统一由宿主机网关、Nginx 或云负载均衡转发。这样连一点内核特权口子都不用开。

如果确实属于单机边缘节点、必须在容器里直出 80/443，才建议二选一：要么给 `rootlesskit` 二进制授予 `cap_net_bind_service=ep`，要么把内核参数 `net.ipv4.ip_unprivileged_port_start` 下调到 `80`（前者粒度更细，后者会影响同机所有普通用户）。

### 4.3 保留真实来源地址的配置

用 `slirp4netns` 时，你很快会在业务访问日志里发现所有请求来源 IP 都变成了 `127.0.0.1` 或 `10.0.2.2`。这对限流、风控和审计日志来说是灾难性的。

如果在 `slirp4netns` 下确实无法切到 `pasta`，可以把端口驱动改成 `slirp4netns` 原生模式（`DOCKERD_ROOTLESS_ROOTLESSKIT_PORT_DRIVER=slirp4netns`），代价是性能会再降一截；所以只要环境允许，直接上 `pasta` 几乎是唯一的双赢选择。

下面是一份我们在无根环境下稳定运行的 `compose.yaml` 模板，统一走高位端口、只读根文件系统和能力全回收：

```yaml
services:
  api:
    image: registry.internal/app/api:2.4
    ports: ["8080:8080"]
    read_only: true
    tmpfs: ["/tmp:size=64m,noexec,nosuid"]
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    deploy:
      resources:
        limits: { cpus: "2.0", memory: "1536M" }
```

## 五、存储驱动与文件卷权限落地

### 5.1 存储驱动选择与性能权衡

在 Linux 5.11 之前的老内核上，普通用户无法直接挂载原生 `overlay2`，Rootless 会自动退回 `fuse-overlayfs`。虽然功能完整，但遇到 Node.js `node_modules` 或大量小文件编译任务时，FUSE 用户态上下文切换会拖慢镜像构建速度。

到了 Linux 5.13+（Ubuntu 22.04/RHEL 9 均满足），内核正式开放了非特权 userns 下的原生 `overlay2` 支持。安装完后务必检查 `docker info` 的 `Storage Driver`，确认它走的是 `overlay2` 而不是慢吞吞的 `vfs`。

| 存储驱动 | 内核要求 | 小文件 I/O 性能 | 磁盘占用效率 | 生产推荐度 |
| --- | --- | --- | --- | --- |
| `overlay2`（原生） | Linux ≥ 5.13（推荐） | 接近原生 Rootful | 高（硬链接分层） | 首选 |
| `fuse-overlayfs` | 较老内核通用 | 中等（约慢 15%～25%） | 高 | 兼容备选 |
| `btrfs` | 宿主分区需为 Btrfs | 较高 | 高（快照原生） | 特定存储栈 |
| `vfs` | 无特殊要求 | 极差（全量拷贝） | 极低（易爆盘） | 严禁生产使用 |

### 5.2 宿主机挂载卷的属主陷阱

迁移现有业务时，**挂卷权限报错（Permission Denied）**最常见，根源就在 UID 重映射。

宿主机上的 `devops (1001)` 进了容器是 `root (0)`；而镜像里的 `USER 1000`，在宿主机上实际对应 SubUID `100999`。

修复这个坑绝对不要粗暴地敲 `chmod 777`，更不要用 `sudo chown` 瞎猜 UID。Docker 专门提供了 `docker unshare` 命令，可以让你临时进入无根守护进程所在的 User Namespace，直接按容器视角改属主。

```bash
# 查看当前无根容器内 uid 1000 对应宿主机的真实 SubUID
docker unshare id 1000

# 在命名空间内正确调整挂载目录属主（容器内 uid/gid 为 1000）
mkdir -p ~/data/app-logs
docker unshare chown -R 1000:1000 ~/data/app-logs

# 验证映射结果：宿主机上看属主通常显示为 100999:100999
ls -ldn ~/data/app-logs

# 查看容器层异常大文件占用
docker system df -v
```

### 5.3 构建无根友好的业务镜像

为了从源头减少挂卷摩擦，我们在 CI 规范里统一要求业务镜像尽量在构建阶段就用非特权用户（例如 `UID 1000`），并提前把数据目录权限备好。如果某应用在容器内必须监听低位端口或写入 `/var/log`，改成高位端口和输出到标准输出 `stdout/stderr` 往往是最省心的改造。

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim
COPY --from=builder /install /usr/local
RUN groupadd -g 1000 app && useradd -u 1000 -g app -m app \
    && mkdir -p /app/data && chown -R app:app /app
WORKDIR /app
COPY --chown=app:app src/ ./src/
USER 1000:1000
EXPOSE 8080
CMD ["python", "-m", "src.main"]
```

这种多阶段镜像不仅体积小、漏洞面少，而且无论是部署在 Rootless Docker、Podman 还是启用了 `restricted` PodSecurity 的 Kubernetes 集群里，都能做到零改动直接启动。

## 六、资源限额与系统服务协同调优

### 6.1 开启二级控制组委托机制

很多团队跑起 Rootless 之后才发现一个隐藏坑：`docker run --memory 512m` 或 `--cpus 1.0` 根本没生效，日志里还冒出一行警告 `Your kernel does not support cgroup memory limit`。

原因是 Linux 默认只把 `pids` 控制器委托给了普通用户的 systemd slice，而 `cpu`、`memory`、`io` 控制器需要管理员在宿主机显式启用 **cgroup v2 委托（Delegation）**。下面这份 drop-in 配置只需落盘一次即可对所有无根用户生效：

```ini
# 保存为 /etc/systemd/system/user@.service.d/delegate.conf
# 执行 sudo systemctl daemon-reload 后重新登录用户生效
[Service]
Delegate=cpu cpuset io memory pids
```

验证方法很简单：切回普通用户执行 `cat /sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers`，输出里同时看到 `cpu memory io pids`，就说明资源限额已经正式接管了。

### 6.2 限制单实例资源防雪崩

在多租户共享机器上，开启 cgroup v2 委托之后还应当顺手把单个用户的 slice 总上限锁住。这样就算某个测试容器写出了死循环或内存泄漏，也只会触发该用户自己的 OOM，绝不会把同一台机器上其他项目组的构建服务一起拖死。

### 6.3 无人登录时的常驻保活

另一个新手必踩的坑是“SSH 一退出，容器全没了”。因为在 systemd 设计里，用户级服务（`systemctl --user`）默认只在用户有活跃登录会话时运行；最后一个终端断开后，进程会被整组回收。

解决办法只有一行管理员命令：`sudo loginctl enable-linger devops`。开启 `linger` 后，哪怕服务器重启且没有任何人登录 SSH，该用户的无根 `dockerd` 和标记了 `restart: unless-stopped` 的业务容器也会自动拉起常驻运行。

为了批量巡检几十台节点的 Rootless 就绪度，我写了一段轻量 Python 检查脚本，上线前直接跑一遍即可把漏项全部抓出来：

```python
import os, pathlib, subprocess as sp

def sh(c): return sp.run(c, shell=True, text=True, capture_output=True).stdout.strip()
u = os.getuid()
cg = pathlib.Path(f"/sys/fs/cgroup/user.slice/user-{u}.slice/user@{u}.service/cgroup.controllers")
print("linger:", sh(f"loginctl show-user {os.getenv('USER')} -p Linger --value"))
print("driver:", sh("docker info --format '{{.Driver}}'"))
print("ctrl:", cg.read_text().strip() if cg.exists() else "MISSING")
print("unpriv_port:", sh("sysctl -n net.ipv4.ip_unprivileged_port_start"))
```

## 七、生产迁移压测与安全审计对比

### 7.1 网络与磁盘吞吐实测数据

把 CI 构建节点和一组内部 API 服务切到 Rootless 前，我们在同一台 8C16G Ubuntu 22.04（Linux 5.15）机器上做了同负载基准测试。磁盘采用原生 `overlay2`，网络分别对比了默认的 `slirp4netns` 和升级后的 `pasta`。

| 测试项目 | 传统 Rootful | Rootless (`slirp4netns`) | Rootless (`pasta`) | 结论评估 |
| --- | --- | --- | --- | --- |
| HTTP 1KB 并发 QPS（wrk） | 18,400 | 10,900（-40.8%） | 15,850（-13.9%） | `pasta` 可满足绝大多数 Web 服务 |
| 1 GB 内网下载吞吐 | 940 MB/s | 412 MB/s（-56.2%） | 825 MB/s（-12.2%） | 大流量服务务必放弃默认 `slirp4netns` |
| 端到端 p99 延迟 | 4.2 ms | 8.9 ms | 5.1 ms | 常规 API 感知极弱 |
| 镜像冷构建耗时（Node 工程） | 48 s | 51 s（`overlay2`） | 50 s（`overlay2`） | 与原生几乎持平 |
| 容器冷启动时间 | 0.42 s | 0.49 s | 0.46 s | 无明显劣化 |
| 守护进程静态内存 | 64 MB | 82 MB | 76 MB | 可接受的轻度增量 |

### 7.2 权限边界与攻击面验证

光看性能还不够，我们同时复刻了开篇那次红队演练。新节点上哪怕把无根的 `docker.sock` 挂进构建容器并拉起 `--privileged` 容器，在宿主机进程表和权限文件里核验的结果也截然不同：

```bash
# 查看容器主进程在宿主机上的映射关系与能力掩码
PID=$(docker inspect --format '{{.State.Pid}}' api-gateway)
cat /proc/"$PID"/uid_map
grep -E "Uid|Gid|NoNewPrivs|CapEff" /proc/"$PID"/status

# 核验当前 Docker 上下文确实处于 rootless 模式
docker info --format 'Driver={{.Driver}} Security={{.SecurityOptions}}'
```

从实际抓出来的校验结果可以看到，宿主机视角下容器主进程完全落在了普通用户和 SubUID 区间内，且 `NoNewPrivs` 为 `1`、`CapEff` 全部归零。

```text
uid_map: 0 -> 1001 (1), 1 -> 100000 (65536)
status:  Uid=100999 Gid=100999 NoNewPrivs=1 CapEff=0000000000000000
info:    Driver=overlay2 Security=[seccomp rootless cgroupns]
```

再尝试从容器里修改宿主机挂载目录 `/etc` 或执行系统挂载操作，内核直接返回 `Operation not permitted`。那条曾经 12 分钟就被打穿的逃逸链路，被彻底截断在了用户命名空间内部。

### 7.3 常见受限场景与降级策略

当然，无根模式也不是适合所有场景的银弹。像需要加载自定义 eBPF 探针的宿主机级监控组件、直接操作块设备 `/dev/nvme*` 的存储引擎，以及强依赖复杂多宿主 `macvlan/ipvlan` 二层网络的场景，目前在 Rootless 下依然受限。

我们的落地准则很务实：**构建机、CI Runner、测试跳板机和常规无状态 Web/API 节点全面切换 Rootless**；极少数必须接触内核特权的节点单独物理隔离，禁止混跑普通业务，并配合严格审计策略兜底。

## 八、六个高频坑与上线前检查清单

### 8.1 落地过程踩过的六个高频坑

综合半年来几十台节点的切换记录，下面这六个坑几乎每个团队都会撞上一遍，提前对照可以省下大量排错时间。

| 编号 | 常见踩坑现象 | 真正根因 | 止损方案 | 长期预防措施 |
| --- | --- | --- | --- | --- |
| 1 | 退出 SSH 后业务容器全部停止 | 未开启 systemd `linger` 保活 | 执行 `sudo loginctl enable-linger <user>` | 纳入新节点初始化脚本必选项 |
| 2 | 宿主机挂载卷报 `Permission denied` | UID 重映射导致目录属主不匹配 | 使用 `docker unshare chown` 修正 | 禁止 `chmod 777`，统一镜像 `UID 1000` |
| 3 | `--memory` 与 `--cpus` 限额失效 | 未开启 cgroup v2 二级控制器委托 | 写入 `delegate.conf` 并重载 systemd | 巡检脚本强制校验 `cgroup.controllers` |
| 4 | 启动 Nginx 报低位端口绑定失败 | 非特权用户默认无法监听 `< 1024` | 优先改用 `8080/8443` 高位端口映射 | 仅在边缘单机场景下放开 `unpriv_port` |
| 5 | 日志里客户端来源 IP 全是 `127.0.0.1` | 默认 `slirp4netns` 做了用户态 NAT | 切换网络后端为 `pasta` | 生产环境统一禁用旧版默认端口驱动 |
| 6 | 构建变慢且磁盘空间迅速暴涨 | 误退回 `vfs` 驱动或漏配日志轮转 | 升级内核切 `overlay2` 并配 `max-size` | 部署基线自动校验 `Driver=overlay2` |

### 8.2 生产切换上线前检查清单

在把任意一台构建机或业务节点从 Rootful 迁移到 Rootless 之前，按下面这份清单逐项验收，基本可以做到一次切换零回滚：

| 检查项 | 验收标准 | 核查命令或方式 |
| --- | --- | --- |
| 停用旧系统守护进程 | Rootful `docker.service` 已停止并防误连 | `sudo systemctl is-active docker` |
| 验证内核与 AppArmor | Linux ≥ 5.13，且 `rootlesskit` 可正常建 userns | `uname -r` / `dmesg` |
| 确认 SubUID 区间 | 当前用户拥有连续 65536 个 SubUID/SubGID | `grep <user> /etc/subuid /etc/subgid` |
| 检查存储驱动 | `docker info` 返回 `overlay2`（绝不能是 `vfs`） | `docker info --format '{{.Driver}}'` |
| 核对网络后端 | 生产 Web/API 节点已切换 `pasta` 或完成吞吐评估 | 检查用户级 unit 环境变量 |
| 验证 cgroup v2 委托 | `cgroup.controllers` 同时包含 `cpu memory io pids` | 读取用户 slice 控制器文件 |
| 开启无人值守保活 | `Linger=yes` 已生效，重启机器可自动拉起容器 | `loginctl show-user <user> -p Linger` |
| 固化安全与日志基线 | `daemon.json` 已配 `max-size` 与 `no-new-privileges` | 检查 `~/.config/docker/daemon.json` |

从“靠纪律管住 `docker` 组”转向“靠内核命名空间锁死守护进程权限”，这一步改动成本其实远比想象中低。先挑一台 CI 构建机跑通 Rootless + `overlay2` + `pasta` 的组合，亲眼看到 `uid_map` 和 `CapEff` 归零的那一刻，你就能真切体会到纵深防御带来的踏实感。
