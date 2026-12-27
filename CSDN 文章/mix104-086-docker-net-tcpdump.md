# Docker 容器网络抓包排障实战：nsenter 与 Sidecar tcpdump

> 周五晚上九点，支付服务容器突然每隔十秒就报一次 `connection reset by peer`，研发同学 `docker exec` 进去想抓个包，结果敲下 `tcpdump` 直接弹出 `command not found`，连 `apt` 和 `curl` 都被精简镜像裁得干干净净。
> 往生产容器里临时装包既污染环境又容易拉高重启风险，真正专业的排障姿势是不碰目标镜像本身，直接切入它的网络命名空间无损抓包。
> 这篇文章结合我踩过的线上连接重置、DNS 超时和短连接端口耗尽案例，拆透 `nsenter` 与 Sidecar 两种无损抓包方案的底层原理与实操清单。

## 一、容器内无工具时的抓包困局

现在大多数生产服务都在往 Alpine、Distroless 甚至 Scratch 极简镜像迁，平时确实又小又安全。可一旦遇到跨容器超时、偶发 RST 或者 TLS 握手中断，没有抓包工具的痛点就会立刻放大十倍。

### 1.1 精简镜像排障的三大难

第一个难题是命令全空。很多基于 `distroless` 构建的 Java 或 Go 镜像连 `/bin/sh` 都没有，更别提 `tcpdump`、`dig`、`ss` 这些网络诊断三件套，你甚至连容器里到底有没有发起 DNS 查询都看不到。

第二个难题是权限受限。哪怕基础镜像里恰好留着网络工具，出于最小权限原则，线上容器通常以非 root 用户运行，并且丢弃了 `CAP_NET_RAW` 能力。此时强行运行 `tcpdump` 会直接报错 `You don't have permission to capture on that device`。

第三个难题是排查时效。偶发性网络抖动往往只持续几分钟，等你临时改 Dockerfile、重新构建镜像、过 CI/CD 流水线再滚动发布一轮，现场早已恢复，留给你的只有几行模棱两可的异常栈。

### 1.2 在线装包的生产副作用

遇到救急场景，不少同学第一反应是 `docker exec -u 0` 进去临时执行 `apk add tcpdump` 或 `apt-get install`。如果内网没有配私有源或者容器禁止出公网，这招当场就会卡死在超时里。

在线装包埋着三个隐患：改写容器可写层拉高体积、更新包缓存可能撞到 cgroup OOM、破坏不可变镜像审计。所以我在团队里立了硬规矩：生产排障严禁改动业务文件系统，一律走宿主机 `nsenter` 或临时 Sidecar，用完即焚。

## 二、容器网络命名空间底层原理

要抓得准，先得搞清数据包进出容器到底走了哪几段路。Linux 容器的网络隔离本质上依赖 `net` namespace，每个容器都有自己独立的协议栈、路由表、`iptables` 规则和虚拟网卡 `eth0`。

### 2.1 数据包经过的关键节点

当你从宿主机直接对着 `docker0` 或 `br-xxxx` 网桥抓包时，看到的是同一个网桥上所有容器混合后的流量。在单机跑了 30 个微服务的宿主机上，这种混流抓包噪音极大，而且遇到 `host` 网络模式或某些直通插件时甚至根本看不到目标包。

```mermaid
flowchart LR
    A[目标容器 eth0<br/>netns 内部] <-->|veth pair| B[宿主机 vethXXXX]
    B <--> C[docker0 / 自定义网桥]
    C <-->|NAT / iptables| D[宿主机物理网卡 eth0]
    E[nsenter -n<br/>或 Sidecar tcpdump] -.->|精准挂载抓包| A
```

上图中虚线指出的位置才是最干净的观测点：无论你是用 `nsenter` 进入目标进程的 `netns`，还是启动一个共享 `netns` 的 Sidecar，抓到的都是目标容器独享的虚拟网卡流量。它天然过滤掉了同宿主机其他几十个容器的噪音，而且能同时看到容器内部访问 `127.0.0.1` 的回环报文。

抓包前记住两件事：先用 `ip -br addr` 看准网卡名再挂过滤；需要对比 NAT 或防火墙丢包时，同时在容器 `eth0` 与宿主机物理网卡抓包。

### 2.2 两种抓包模式核心差异

实战中最常用的无损抓包方式有三种：宿主机抓 `veth` 对端、宿主机 `nsenter` 借壳抓包、以及 Sidecar 共享网络栈抓包。不同环境权限和集群形态下，它们各自的取舍很分明。

| 对比维度 | 宿主机抓 `veth` | `nsenter` 进网络栈 | Sidecar 共享网络栈 |
| --- | --- | --- | --- |
| 宿主机依赖工具 | 宿主机需装 `tcpdump` | 宿主机需装 `tcpdump` | 宿主机无需装任何工具 |
| 是否需要 root 权限 | 是 | 是（需 `CAP_SYS_ADMIN`） | 仅需 Docker 启容器权限 |
| 能否抓 `lo` 回环流量 | 不能 | 能 | 能 |
| 是否受容器极简镜像影响 | 否 | 否 | 否 |
| 适用平台 | 物理机/虚机直连排障 | 应急定位首选 | 无宿主机工具、K8s/CI 复用 |
| 清理与审计成本 | 极低 | 极低 | 需销毁临时容器并设限额 |

我自己的选择口诀很简单：能登录宿主机且宿主机上有 `tcpdump`，优先用 `nsenter`，十秒钟就能开抓；如果宿主机是极简系统（例如 Flatcar、Bottlerocket）或者公司限制不许在宿主机装调试包，就立刻拉起一个预先准备好的 `netdebug` Sidecar 容器。

## 三、用 nsenter 精准抓包实战

`nsenter` 是 `util-linux` 自带的系统工具，它可以让宿主机上的任意命令切换进指定 PID 的命名空间执行。最妙的是，你只需要切换 `-n`（网络命名空间），而不用切换 `-m`（挂载命名空间），这意味着命令本身依然调用的是宿主机文件系统上的 `tcpdump`。

### 3.1 定位进程号与网卡关系

使用 `nsenter` 的第一步是拿到目标容器主进程在宿主机视角下的真实 PID，而不是容器里看到的 `PID 1`。直接通过 `docker inspect` 查 `.State.Pid` 最稳妥，同时顺手确认它当前是不是处于 `running` 状态。

有时候我们需要验证宿主机上哪根 `veth` 虚拟网卡连着这个容器，或者想看容器内部的 `ss -ant` 连接状态和路由表，同样可以用 `nsenter -t $PID -n` 无损查看。下面这段脚本就是我日常排查时的标准起手式。

```bash
#!/usr/bin/env bash
set -euo pipefail

CONTAINER="${1:?usage: net_cap.sh <container_name>}"
PID="$(docker inspect -f '{{.State.Pid}}' "${CONTAINER}")"
if [[ -z "${PID}" || "${PID}" == "0" ]]; then
  echo "ERROR: container ${CONTAINER} not running" >&2
  exit 1
fi

echo "Container PID on host: ${PID}"
nsenter -t "${PID}" -n ip -br addr

# 抓 eth0 上 8080 端口与 DNS 流量，按 50MB 轮转最多保留 4 份
nsenter -t "${PID}" -n tcpdump -i eth0 -nn -s 0 \
  'tcp port 8080 or udp port 53' \
  -C 50 -W 4 -w "/tmp/${CONTAINER}_%Y%m%d_%H%M%S.pcap"
```

`-w` 写的是宿主机的 `/tmp/`，大流量场景建议换到独立 `/data/pcap/` 并及时清理。多网卡服务先看清 `ip -br addr`，避免固定抓 `eth0` 漏包。

### 3.2 过滤表达式与落盘参数

在生产环境抓包，最大的忌讳就是不加 BPF 过滤条件直接裸跑 `tcpdump -i any`。一旦遇上每秒几百 MB 的内部 RPC 或大文件传输流量，内核环形缓冲区几秒钟就会溢满丢包，甚至拖高宿主机软中断 CPU。

写 BPF 过滤表达式遵循「先窄后宽」原则：优先按对端 IP、端口或异常标志位精确过滤；需要离线用 Wireshark 细看时务必加上 `-s 0` 保留完整载荷（或者在脱敏场景下设为 `-s 128` 只抓协议头），并且全程加上 `-nn` 禁用反向 DNS 和端口名解析，避免抓包工具自己先发出一堆 DNS 查询制造干扰。

下面是一段我在真实排障中截到的文本输出，一眼就能看出问题出在 TCP 握手后的重传和 RST 断开，而不是应用层慢查询。

```text
21:14:02.103412 IP 172.18.0.14.48210 > 10.20.33.8.443: Flags [S], seq 318204110, win 64240, length 0
21:14:02.105908 IP 10.20.33.8.443 > 172.18.0.14.48210: Flags [S.], seq 901244551, ack 318204111, length 0
21:14:02.105961 IP 172.18.0.14.48210 > 10.20.33.8.443: Flags [.], ack 1, length 0
21:14:02.106811 IP 172.18.0.14.48210 > 10.20.33.8.443: Flags [P.], seq 1:215, ack 1, length 214
21:14:02.312044 IP 172.18.0.14.48210 > 10.20.33.8.443: Flags [P.], seq 1:215, ack 1, length 214
21:14:02.728119 IP 10.20.33.8.443 > 172.18.0.14.48210: Flags [R.], seq 1, ack 215, length 0
```

看这 6 行时间轴非常清晰：三次握手只用了 2.5ms，紧接着客户端发出 214 字节数据（TLS ClientHello），206ms 后没收到 ACK 触发第一次重传，又过了 416ms 对端网关直接回了一个 `R.`（RST+ACK）。后来顺着这个时间戳一查，果然是对端 SLB 的 TLS 版本策略刚升级，把旧版握手包直接拦断了。

## 四、Sidecar 共享网络栈抓包方案

当宿主机没有预装 `tcpdump`，或者你在容器平台里只有 Docker API 操作权限而没有宿主机 SSH 权限时，`nsenter` 就使不上劲了。这时候把一个专门的排障 Sidecar 挂进目标容器的网络命名空间，就是最优雅的解法。

### 4.1 临时挂接排查容器步骤

Docker 原生支持 `--network=container:<目标容器名或ID>` 参数。启动 Sidecar 时带上它，新容器就不会再创建独立的网络命名空间，而是和目标业务容器完全共享同一套网卡、IP、端口、路由表和 `iptables` 规则。

更方便的是，哪怕业务容器是 `distroless` 零工具镜像，Sidecar 里却可以提前装齐 `tcpdump`、`curl`、`dig`、`mtr`、`iperf3`、`ss` 等全套兵器。而且只要不加 `--pid=container:...`，Sidecar 甚至看不到业务容器的进程和环境变量，权限边界非常干净。

```bash
#!/usr/bin/env bash
set -euo pipefail

TARGET="pay-service"
OUT_DIR="/data/pcap/${TARGET}"
mkdir -p "${OUT_DIR}"

docker run --rm --name "dbg-${TARGET}" \
  --network="container:${TARGET}" \
  --cap-drop=ALL \
  --cap-add=NET_RAW \
  --cap-add=NET_ADMIN \
  --memory=256m \
  --cpus=0.5 \
  --read-only \
  -v "${OUT_DIR}:/pcap:rw" \
  registry.internal/ops/netdebug:1.3 \
  tcpdump -i eth0 -nn -s 128 -G 300 -W 1 \
  -w /pcap/capture_%Y%m%d_%H%M%S.pcap \
  'tcp[tcpflags] & (tcp-rst|tcp-syn) != 0 or port 53'
```

上面这段命令里我刻意塞了四个生产保命参数：`--memory=256m` 和 `--cpus=0.5` 防止调试工具反噬宿主资源；`--read-only` 保证除了挂载目录之外无法乱写；`-G 300 -W 1` 强制抓满 5 分钟自动退出，哪怕排障完忘了关，Sidecar 也不会在生产机上无限期挂着。

### 4.2 最小镜像与权限收口法

很多团队直接从公网拉 `nicolaka/netshoot` 来做排障容器，虽然工具全，但镜像体积接近 400MB，而且万一内网禁公网就会抓瞎。我建议自己维护一份不到 40MB 的轻量版 `netdebug` 私有镜像，平时推到内网仓库备好，排障时秒级拉起。

```dockerfile
FROM alpine:3.20

RUN apk add --no-cache \
      tcpdump \
      bind-tools \
      iproute2 \
      curl \
      jq \
      conntrack-tools \
    && adduser -D -u 10001 netdbg \
    && mkdir -p /pcap && chown netdbg:netdbg /pcap

USER netdbg
WORKDIR /pcap
ENTRYPOINT ["/usr/bin/tcpdump"]
```

上面构建时切成了非 root 用户 `netdbg`，如果镜像里的 `/usr/bin/tcpdump` 没预先赋文件能力，即使容器带了 `--cap-add=NET_RAW` 依然会报无权抓包。

生产构建要么在 Dockerfile 里补上 `setcap cap_net_raw,cap_net_admin=eip /usr/bin/tcpdump`，要么以 root 跑临时 Sidecar 并锁死 `--cap-drop=ALL` 只保留这两个能力。

## 五、真实故障场景报文分析复盘

会抓包只是前半场，能从成千上万行报文里三分钟钉死根因才是真本事。下面结合我亲自处理的两个高频线上案例，把常见异常特征浓缩成速查表。

### 5.1 跨主机连接重置排障记

去年双十一预热前，订单服务在压测时出现每分钟约 30 次跨宿主机 `read timeout`。开发团队排查了线程池、GC 停顿和数据库慢查询，全都在正常范围。

我用 `nsenter` 进订单容器抓了 2 分钟发往支付网关的包，发现每次超时前都伴随着连续 3 次 DNS A 记录查询重传，每次卡满整整 5 秒（glibc 默认超时时间）。紧接着对照 CoreDNS 所在节点抓包，才看到真正的罪魁祸首：Linux 内核 `conntrack` 在并发发起 A 和 AAAA 两个 UDP 查询时触发了竞争丢包。

最终修复只改了两行：在容器 `/etc/resolv.conf`（通过 Docker `--dns-opt` 注入）里加上 `single-request-reopen` 和 `ndots:2`，把并发双栈查询改为串行单连接并减少无效域名搜索拼接，跨主机 P99 延迟当场从 5,020ms 跌回 18ms。

### 5.2 短连接端口耗尽定位法

另一次排障更加隐蔽：一台跑着 Go 网关的容器明明 CPU 只有 20%、内存也宽裕，但高峰期频繁报 `cannot assign requested address`。同事怀疑是被防火墙限流，我抓包后却看到大量连接压根没发出去，只在抓包结束前看到了成排的 `FIN` 和 `TIME_WAIT`。

| 异常报文特征 | 典型表象报错 | 高概率根因 | 首选验证命令或参数 |
| --- | --- | --- | --- |
| 连续 `Flags [S]` 无响应 | `connect timeout` | 安全组拦断、路由黑洞、对端端口未监听 | `ip route get <dst>` 与对端双侧抓包 |
| 收到 `Flags [R]` 或 `[R.]` | `connection reset by peer` | 对端进程崩掉、SLB 策略拦截、半连接满 | 对比 `RST` 发出方的 IP 与前序载荷 |
| 同 seq 间隔 200/400/800ms 出现 | 接口毛刺、P99 陡增 | 链路丢包、宿主机软中断高、MTU 不匹配 | 看 `tcpdump` 统计行与 `ss -ti` 重传数 |
| `UDP 53` 查询 5s 后重发 | 偶尔卡整整 5 秒 | CoreDNS 限流或 `conntrack` UDP 竞争丢包 | 检查 `single-request-reopen` 与 `ndots` |
| `ZeroWindow` / `Window Full` | 吞吐断崖式下跌 | 对端接收线程卡死、磁盘/GC 停顿来不及读 | 看 `win 0` 持续时间并查对端负载 |
| 频繁 `Flags [F.]` + 瞬时高并发端口 | `cannot assign requested address` | 短连接未复用，`TIME_WAIT` 耗尽临时端口 | `nsenter -n ss -s` 看 `TIME-WAIT` 总量 |

查完 `ss -s` 果然实锤：容器内 `TIME-WAIT` 高达 27,900 个，而默认临时端口 `32768～60999` 只有 28,232 个，几乎被榨干。

根因是新上线的 HTTP 函数每次请求都新建 `Transport`，没有复用连接池。改为全局单例并将 `MaxIdleConnsPerHost` 设为 200 后，常驻端口降到了 400 以内。

每次抓完 `.pcap` 如果懒得把几百 MB 文件拉回本地打开 Wireshark，可以先用下面这段 Python 小脚本把 `tcpdump -tt -nn -r` 的输出聚合一遍，五秒钟内就能列出 RST 源头、重传热点和对端 Top 端口。

```python
import re, subprocess
from collections import Counter

PAT = re.compile(r"IP (\S+)\.(\d+) > (\S+)\.(\d+): Flags \[([^\]]+)\]")

def triage(pcap):
    flg_c, rst_c, seen, retr = Counter(), Counter(), set(), 0
    cmd = ["tcpdump", "-nn", "-tt", "-r", pcap]
    p = subprocess.Popen(cmd, stdout=subprocess.PIPE,
                         stderr=subprocess.DEVNULL, text=True)
    for ln in p.stdout:
        m = PAT.search(ln)
        if not m: continue
        sip, sp, dip, dp, flg = m.groups()
        flg_c[flg] += 1
        if "R" in flg: rst_c[f"{sip}:{sp}"] += 1
        sm = re.search(r"seq (\d+:\d+)", ln)
        if sm:
            k = (sip, sp, dip, dp, sm.group(1))
            retr += k in seen; seen.add(k)
    return flg_c.most_common(5), rst_c.most_common(5), retr
```

如果团队平时用 Docker Compose 在预发环境做联调，也可以利用 `profiles` 预先写好一个默认不启动的 Sidecar 调试模板。平时 `docker compose up -d` 完全不会拉起它，需要排障时敲一行带 `--profile debug` 的命令就能秒级接入。

```yaml
services:
  pay-service:
    image: registry.internal/biz/pay-service:2.4.1
    restart: unless-stopped
    networks:
      - app_net

  netdebug:
    image: registry.internal/ops/netdebug:1.3
    profiles: ["debug"]
    network_mode: "service:pay-service"
    cap_drop: ["ALL"]
    cap_add: ["NET_RAW", "NET_ADMIN"]
    read_only: true
    mem_limit: 256m
    cpus: 0.5
    volumes:
      - ./pcap:/pcap
    command: ["-i", "eth0", "-nn", "-s", "128", "-G", "180", "-W", "1", "-w", "/pcap/dbg.pcap"]
```

这种声明式写法比临时手敲十几行 `docker run` 参数安全得多，既杜绝了同事漏加内存上限和定时退出参数，也能直接放进代码仓库做统一评审。

## 六、高性能抓包与资源隔离策略

很多人平时很少注意抓包本身对宿主机的反噬。在千兆甚至万兆高并发节点上，一次参数没配好的抓包操作，完全有能力自己变成第二次故障的导火索。

### 6.1 防止抓包打爆宿主磁盘

最常见的翻车现场是周五晚上开了后台抓包去睡觉，周一早上一看，`/tmp` 被一个 120GB 的 `capture.pcap` 撑到 100%，宿主机上的 kubelet 或 dockerd 直接驱逐业务容器。

防爆盘必须上两道锁：第一道是体积轮转 `-C <MB> -W <份数>`，例如 `-C 50 -W 4` 上限 200MB；第二道是时间轮转 `-G <秒> -W <份数>`，如 `-G 300 -W 1` 抓满自动退出。

同时使用 `-C` 和 `-G` 时，`-W` 限制的是总文件数上限，启动前务必算清最坏磁盘占用。

### 6.2 丢包率监控与内核参数

每次结束 `tcpdump` 时，屏幕上最后三行统计信息比你想象中重要得多。很多人习惯直接 `Ctrl+C` 就走，根本没看 `dropped by kernel` 这一项——如果内核丢了 30% 的包，后面你在 Wireshark 里看到的「疑似丢包重传」可能纯粹是抓包工具没来得及消费。

| 关键参数 | 推荐生产值 | 作用说明 | 误配后果 |
| --- | --- | --- | --- |
| `-nn` | 必选开启 | 禁用 IP 与端口反向名解析 | 拖慢抓包速度并制造额外 DNS 噪音 |
| `-s` (snaplen) | `128`（仅头）或 `0`（全包） | 限制单包抓取最大字节数 | 大流量下 `-s 0` 易打爆磁盘和缓存 |
| `-B` (buffer) | `16384`～`65536` KB | 扩大 libpcap 环形缓冲区 | 默认仅 2MB，高 PPS 易触发内核丢包 |
| `-C` / `-W` | `-C 50 -W 4` | 按文件大小轮转覆盖写入 | 无人值守时直接写满宿主机磁盘 |
| `-G` / `-W` | `-G 300 -W 1` | 到时间自动切文件并退出 | 排障完遗忘导致抓包常驻后台 |
| `--immediate-mode` | 仅交互看流时开 | 有包立刻输出不攒批 | 大流量落盘开启会飙升系统调用开销 |

如果在万兆大流量下依然出现 `dropped by kernel > 1%`，先检查是不是 BPF 过滤条件写得太宽；确认条件已收窄到单个 IP/端口后，再把 `-B` 缓冲区调大到 32MB 或 64MB（例如 `-B 32768`），同时用 `-w` 落盘到高速 SSD 而非同步刷终端 stdout。

## 七、抓包审计脱敏与团队规范化

网络抓包本质上是能穿透进程边界直接读取明文通信流量的高危操作。即便在内网排障，如果不做载荷截断和权限留痕，很容易把用户的手机号、银行卡摘要甚至明文 Token 留在宿主机临时目录里。

### 7.1 敏感载荷截断与权限控制

排查 TCP 连接重置、丢包重传、端口耗尽和 DNS 超时这四类问题时，我们根本不需要 HTTP Body 或数据库查询明细。直接加上 `-s 96` 或 `-s 128`，就能完整拿到以太网头、IP 头、TCP 头和部分协议标识，同时天然切掉了绝大部分业务敏感载荷。

只有确认必须分析 HTTP 状态码、RPC 错误码或未加密响应体时，才允许临时申请 `-s 0` 全包抓取，并且在故障定性后 24 小时内彻底删除原始 `.pcap`。存放 `.pcap` 的目录权限统一锁为 `0700`，严禁把包含业务载荷的抓包文件随手发到公开聊天群。

### 7.2 排障证据归档标准流程

为了方便复盘和审计，我写了一份抓包结束后的标准摘要 JSON 格式，配合自动化包装脚本自动记录操作人、目标容器、过滤表达式、时间窗口、内核丢包率以及文件 SHA256 摘要，一起归档到事故单里。

```json
{
  "incident_id": "INC-20261224-019",
  "operator": "oncall-sre-li",
  "target_container": "pay-service",
  "capture_mode": "sidecar",
  "bpf_filter": "tcp port 443 or udp port 53",
  "snaplen": 128,
  "duration_sec": 180,
  "packets_captured": 148290,
  "packets_dropped_kernel": 12,
  "drop_rate_pct": 0.008,
  "pcap_sha256": "9c3a7e1f4d08b2a6e115c9b0d43e7f2a8810...",
  "expire_delete_at": "2026-12-26T00:00:00+08:00"
}
```

这套流程在团队推广后，还有一个意外收获：因为每次抓包都有规范脚本兜底，值班新人不再需要临时上网拼凑复杂的 `nsenter` 参数。下面是我放在跳板机上的最小化安全包装脚本，强制写入限时、截断、落盘校验和 SHA256 指纹。

```bash
#!/usr/bin/env bash
set -euo pipefail

CONTAINER="${1:?usage: safe_cap.sh <container> <bpf_filter> [sec]}"
FILTER="${2:?missing bpf filter}"
SEC="${3:-120}"
STAMP="$(date +%Y%m%d_%H%M%S)"
DIR="/data/pcap/${CONTAINER}"
PCAP="${DIR}/${STAMP}.pcap"
mkdir -p "${DIR}" && chmod 700 "${DIR}"

PID="$(docker inspect -f '{{.State.Pid}}' "${CONTAINER}")"
timeout "$((SEC + 15))" nsenter -t "${PID}" -n \
  tcpdump -i eth0 -nn -s 128 -B 32768 \
  -G "${SEC}" -W 1 -w "${PCAP}" "${FILTER}"

chmod 600 "${PCAP}"
sha256sum "${PCAP}" | tee "${PCAP}.sha256"
```

把这段脚本放进团队工具箱之后，任何值班同学遇上网络怪问题，一条命令就能在两分钟内安全拿到不丢包、可校验、自带脱敏的抓包证据，排障效率至少提升了一倍。

## 八、六个高频坑与上线前检查清单

最后把我这些年在物理机、Docker 和 Kubernetes 混部环境下抓包踩过的坑整理出来。下次深夜值班再遇上 `connection reset` 或莫名超时，先花 30 秒对照这两张表能少走很多弯路。

### 8.1 实操踩过的六个高频坑

| 编号 | 高频坑现象 | 底层根因 | 正确规避方案 |
| --- | --- | --- | --- |
| 1 | 抓包工具提示找不到网卡 `eth0` | 多网卡容器或 `host` 网络模式接口名不同 | 先用 `nsenter -t $PID -n ip -br addr` 确认真实接口名 |
| 2 | 抓到的包混杂其他容器噪声 | 直接在宿主机抓了 `docker0` 或共享网桥 | 切入目标容器 `netns`（`nsenter` 或 Sidecar）定向抓取 |
| 3 | Sidecar 非 root 启动报无权抓包 | 镜像内 `tcpdump` 缺少文件 capability 授权 | 构建时执行 `setcap` 赋权，或仅保留 `NET_RAW/NET_ADMIN` |
| 4 | 终端卡住半天没有输出刷新 | 忘记加 `-nn` 且没加 `-l` 行缓冲，或 DNS 反向超时 | 生产排障强制加 `-nn`，大流量优先 `-w` 落盘离线看 |
| 5 | 误以为业务出现严重网络丢包 | 未检查结束统计里的 `dropped by kernel` 丢包数 | 每次复盘核对丢包率，> 1% 时收窄过滤并调大 `-B` |
| 6 | 抓完忘记关导致宿主机磁盘打满 | 后台进程未加 `-C/-G/-W` 轮转与限时参数 | 强制使用 `-G 300 -W 1` 或 `-C 50 -W 4` 自动封顶 |

### 8.2 排障前必须核对的清单

| 序号 | 检查项 | 合格标准 | 责任角色 |
| --- | --- | --- | --- |
| 1 | 严禁污染业务镜像 | 未在生产业务容器内执行 `apt`/`apk` 临时装包 | 值班 SRE |
| 2 | 目标进程与接口核对 | 确认 `.State.Pid > 0` 且已验证目标网卡名称 | 值班 SRE |
| 3 | 过滤表达式收窄 | 已包含 IP、端口或异常 Flag，避免全网卡裸抓 | 值班 SRE |
| 4 | 资源与权限隔离 | Sidecar 已加内存/CPU 限额与 `--cap-drop=ALL` | 运维/平台 |
| 5 | 磁盘与时长双重封顶 | 命令包含 `-G/-W` 或 `-C/-W`，目录剩余空间充足 | 值班 SRE |
| 6 | 脱敏载荷长度控制 | 仅看握手与连接异常时强制 `-s 96` 或 `-s 128` | 安全/SRE |
| 7 | 双侧对比视角确认 | 怀疑 NAT/防火墙丢包时同步对比宿主机物理网卡 | 网络/SRE |
| 8 | 证据留存与到期销毁 | 已记录 SHA256 与事故单号，敏感 `.pcap` 按期清理 | 安全/SRE |

容器网络排查其实没那么玄乎，难的从来不是记住某一条 `tcpdump` 语法，而是在高压故障现场保持冷静、不乱动业务容器、选对观测点，并且用严密的限额和脱敏规则兜住底线。
