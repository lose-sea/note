# Docker 容器 DNS 排障实战：ndots 放大、超时与 CoreDNS 调优

> 线上微服务原本平稳运行，某天发版后却开始偶发精确的 `5.002s` 超时毛刺，接口监控像心电图一样规律抖动。
> 诡异的是，直接 SSH 登录宿主机 `curl` 同一个域名每次只要 `12ms`，只有跑在容器里的进程会中招。
> 最后抓包一看差点气笑：容器里每访问一次外部域名，竟被 `ndots:5` 疯狂放大成 10 次 DNS 查询，顺带撞上了 `conntrack` 竞态丢包。
> 这篇文章把 Docker 与容器化环境中最难缠的 DNS 放大、超时与调优实战一次讲透，附可直接复用的抓包命令与配置模板。

## 一、一次偶发五秒超时的排障现场

在云原生环境下，DNS 故障往往是最具欺骗性的一类问题。它不像 OOM 或磁盘满那样立刻挂掉，而是以“极少数请求刚好卡在 5 秒左右”的形态藏在海量正常流量里，让人第一时间怀疑下游数据库或业务代码写出了死锁。

### 1.1 微服务接口的神秘长尾毛刺

那次故障发生在一次常规的支付回调链路扩容后。业务侧反馈：调用第三方网关的成功率从 99.98% 跌到 98.7%，失败请求几乎全部卡死在 HTTP 客户端的 5 秒超时阈值附近，而成功请求的平均耗时却依然只有 35ms。

起初我们查了第三方网关的监控，对方压根没收到这些超时的请求；接着查宿主机网卡丢包率、CPU 负载和 TCP 重传，全部绿灯。直到把超时日志拉出来做精确直方图，才发现成功请求里其实也藏着大量耗时 `5.015s` 的记录——这正是 Linux glibc 默认 `RES_TIMEOUT = 5` 秒的典型签名。

### 1.2 为什么只有容器内才复现

为了快速缩小范围，我分别在宿主机和容器内连续请求 100 次同一个外部域名 `api.partner-pay.example.com`。宿主机 100 次全部在 15ms 内返回；容器内却有 4 次卡了整整 5 秒才拿到响应。

打开容器的 `/etc/resolv.conf` 瞬间真相大白：里面除了公司内网 DNS，还塞了 4 条 `search` 搜索域，外加一句杀伤力极强的 `options ndots:5`。每当程序解析一个点号少于 5 个的域名，解析器并不会直接发外网查询，而是先老老实实拼完所有搜索域后缀。

### 1.3 快速止血与定位路径复盘

当天应急止血非常简单：给业务配置里的高频外部域名末尾手动补了一个点（FQDN 写法 `api.partner-pay.example.com.`），同时把容器的 `dns_opt` 调整为 `ndots:2` 和 `single-request-reopen`。发布五分钟后，5 秒毛刺曲线彻底归零，DNS 节点 CPU 直接下降了 65%。

事后复盘，我们把这次事件沉淀为标准排查三板斧：先看 `/etc/resolv.conf` 判断是否存在搜索域放大，再进网络命名空间抓 53 端口 UDP 包确认是否丢包或触发 AAAA 竞态，最后回头检查 Docker 内嵌 DNS 与 CoreDNS 缓存配置。

## 二、容器内DNS解析链路全景剖析

想要不靠蒙来排查容器 DNS 问题，必须先画清一个域名从应用代码出发，到底穿越了多少层转发与内核机制，才最终变成网络上的 UDP 53 报文。

### 2.1 resolv文件与搜索域机制

在 Linux 体系中，标准 DNS 解析客户端遵循 `/etc/resolv.conf` 的配置。里面最重要的三个指令是 `nameserver`（上游 DNS 地址）、`search`（短域名自动补全的后缀列表）以及 `options`（控制超时、重试、并行策略与 `ndots` 阈值）。

容器启动时，Docker Daemon 会根据宿主机的配置或用户显式传入的 `--dns` / `--dns-search` / `--dns-opt` 参数，动态生成并挂载容器内的 `/etc/resolv.conf`。如果你使用的是 Alpine 基础镜像，还要特别留意 `musl libc` 和 `glibc` 在读取这些选项时的巨大行为差异。

```text
# 故障现场常见的默认 resolv.conf（查询放大重灾区）
search prod.svc.cluster.local svc.cluster.local cluster.local corp.internal
nameserver 127.0.0.11
options ndots:5 timeout:5 attempts:2

# 优化收敛后的推荐配置（降低无效后缀拼接并开启竞态规避）
search prod.svc.cluster.local corp.internal
nameserver 127.0.0.11
options ndots:2 timeout:2 attempts:2 single-request-reopen
```

### 2.2 内嵌127转发原理

细心的同学会注意到，只要容器接入了**用户自定义 bridge 网络**，它的 `nameserver` 就不再是宿主机或公网 DNS，而是一个固定的回环地址 `127.0.0.11`。这是 Docker 引擎内置的嵌入式 DNS 服务器（Embedded DNS Server）。

Docker 通过 `iptables` 的 `DOCKER_OUTPUT` 和 `DOCKER_POSTROUTING` 链，将发往 `127.0.0.11:53` 的请求重定向到宿主机的随机高端口转发器。

它先在内存中查同网络容器别名，未命中再转发给外部 `ExtServers`（通常继承自宿主机 `resolv.conf`）。

```mermaid
flowchart LR
    A["业务进程 getaddrinfo"] --> B["libc 解析器 glibc/musl"]
    B --> C{"域名点数 >= ndots 或末尾带点"}
    C -- "否" --> D["依次拼接 search 域发送 A+AAAA"]
    C -- "是" --> E["直接按绝对域名发送 A+AAAA"]
    D --> F["容器内 127.0.0.11:53"]
    E --> F
    F --> G{"是否命中自定义网络别名"}
    G -- "是" --> H["直接返回同网络容器 IP"]
    G -- "否" --> I["经 NAT/conntrack 转发上游或 CoreDNS"]
    I --> J["upstream DNS 递归查询并返回"]
```

这张链路图里隐藏着两个高危故障点：一个是 `B -> D` 阶段由 `ndots` 引发的查询风暴；另一个是 `F -> I` 阶段在内核 UDP NAT 表中发生的 `conntrack` 竞态丢包。后面我们会逐一拆解。

### 2.3 glibc与musl解析差异

很多团队为了镜像瘦身，把服务基础镜像从 `debian`/`ubuntu` 换成了 `alpine`，结果一上线 DNS 行为完全变了样。这是因为 Alpine 使用的 `musl libc` 实现非常极简，在多个关键特性上和 `glibc` 截然不同。

| 解析行为维度 | `glibc`（Debian / CentOS / Ubuntu） | `musl libc`（Alpine Linux） |
| --- | --- | --- |
| `search` 域查询顺序 | 逐个串行尝试（可受超时影响） | 并发向所有搜索域同时发包 |
| `single-request-reopen` | 支持，避免同端口并发 A/AAAA 竞态 | 忽略，不识别该选项 |
| TCP 回退支持 | 收到 `TC=1` 截断标志自动切 TCP | 早期版本不支持或行为受限，易解析失败 |
| `nameserver` 故障切换 | 按顺序等待超时后切下一个 | 同时向多个 nameserver 发包取最快 |
| `use-vc` 强制 TCP | 支持 | 不支持 |
| 排障建议 | 关注 `ndots` + `single-request-reopen` | 严控 `search` 域数量，必要时切 slim 镜像 |

看到并发向所有 `search` 域同时发包这一条，你就能明白为什么 Alpine 容器在某些高并发微服务场景下，明明本地压测好好的，一上生产就把上游 CoreDNS 打满到限流。

## 三、ndots参数如何引爆查询放大

如果说 DNS 故障界有一个隐藏 BOSS，`ndots` 绝对排在前三。很多人只是从 Kubernetes 或运维模板里复制了 `ndots:5`，却从来没算过它到底给集群平白增加了多少倍流量。

### 3.1 ndots阈值的具体计算规则

`ndots:N` 的定义非常直白：如果待解析域名中包含的**点号 `.` 数量大于或等于 N**，客户端会先把它当成完全限定域名（FQDN）直接查询；如果**小于 N**，客户端会先把它当成相对短域名，依次拼接 `search` 列表里的每一个后缀去尝试，全部失败后再按绝对域名查一次。

算一下常见域名的点号个数：`api.github.com` 只有 **2 个点**，`rds.cn-hangzhou.aliyuncs.com` 只有 **3 个点**。

连 `my-bucket.oss-cn-shanghai.aliyuncs.com` 也只有 **4 个点**。在 `ndots:5` 下，它们全都会被当成短域名。

### 3.2 一次外网调用变成十次查询

再加上现代 Linux 解析器默认同时发起 `IPv4 (A)` 和 `IPv6 (AAAA)` 两次查询，整个放大倍数会立刻变得触目惊心。假设容器内配置了 4 条 `search` 域和 `ndots:5`，应用发起一次 `api.github.com` 解析，实际发出的 UDP 报文高达 $(4 + 1) \times 2 = 10$ 个！

| `ndots` 配置 | `search` 域数量 | `api.github.com`（2 点）查询数 | `a.rds.aliyuncs.com`（3 点）查询数 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| `ndots:5`（常见默认） | 4 个 | **10 次**（含 A+AAAA） | **10 次**（含 A+AAAA） | 纯内网短名服务、少外网调用 |
| `ndots:2`（推荐折中） | 4 个 | **2 次**（直接查） | **2 次**（直接查） | 绝大多数混合内外网业务 |
| `ndots:2`（极简收敛） | 2 个 | **2 次**（直接查） | **2 次**（直接查） | 高并发对外 API 网关/爬虫 |
| `ndots:1`（激进直查） | 任意 | **2 次**（直接查） | **2 次**（直接查） | 仅按 FQDN 访问的外部服务 |
| 任意值 + 末尾加点 | 任意 | **2 次**（直接查） | **2 次**（直接查） | 对代码可控的核心第三方接口 |

把表里第一行乘以业务 QPS（哪怕你的 HTTP 客户端只漏掉了长连接复用，或者按每秒 500 次短连接计算），单台宿主机瞬间就会产生 5,000 次无效的 NXDOMAIN 垃圾查询。这些垃圾请求不仅吃光 CoreDNS CPU，还把响应时间直接拉长。

### 3.3 尾部加点消除无效后缀拼接

解决 `ndots` 放大最轻量、零副作用的手段，是在代码配置或环境变量里给外部域名加上尾部根点（例如 `api.github.com.`）。只要域名末尾带点，无论 `ndots` 配的是 5 还是 10，任何符合 RFC 标准的解析器都会直接把它视为 FQDN，跳过全部 `search` 域。

不过在实际工程里要小心一个小陷阱：**某些 HTTP 客户端或 TLS 证书校验库，在带尾点域名上会发异常的 `Host` 头或 SNI 校验失败**（比如部分老版本 Java 或自签网关）。因此，对第三方 HTTPS 域名加尾点前务必在预发环境做一次完整 TLS 握手验证；更通用的兜底方案还是把 `ndots` 调低到 `2`。

## 四、五大常见DNS超时根因拆解

把 `ndots` 放大讲清楚后，再来看线上最容易造成“偶发 5 秒超时”的另一半真凶。很多时候，`ndots` 放大只是扣动扳机的放大器，真正把请求卡死 5 秒的往往是内核或协议层的边界问题。

### 4.1 conntrack竞态丢包

这是 Linux 内核里最出名、也最隐蔽的容器 DNS 故障。在 `glibc` 默认行为下，解析器会用**同一个本地 UDP 源端口**，几乎在同一微秒并发发出 `A`（IPv4）和 `AAAA`（IPv6）两个查询包。

这两个包穿过网桥与 `iptables` NAT 时，会竞争插入同一条 `conntrack` 五元组条目。旧内核在锁竞争下可能直接丢掉后到达的包，并递增 `insert_failed` 计数。

应用层死等不到被丢的 `AAAA` 回包，只能卡满整整 5 秒直到超时重试。

规避这一竞态最有效的配置是在 `resolv.conf` 中加上 `single-request-reopen`（或 `single-request`）。前者在发出 `A` 包后强制重新开一个新的 socket 发 `AAAA` 包，使用不同的源端口彻底消除哈希碰撞；代价只是多一次系统调用，换来的是 5 秒长尾超时彻底消失。

### 4.2 IPv6双栈AAAA查询拖慢

另一个高频痛点出现在“宿主机关闭或未正确路由 IPv6，但基础镜像默认开启双栈解析”的环境里。每次 `getaddrinfo` 依然执着地发 `AAAA` 请求；如果上游某些老旧 DNS 设备对 `AAAA` 查询直接静默丢包而不是返回 `NODATA`，客户端同样会卡满 5 秒超时。

因此在纯 IPv4 的 Docker 自定义网络中，务必确认网络配置里 `enable_ipv6` 为 `false`，同时在 Nginx、Python/Go HTTP 客户端等层面显式评估是否禁用 IPv6 优先解析，减少无意义的 `AAAA` 往返。

### 4.3 UDP分片截断与TCP回退

当某个微服务集群规模极大、或者上游返回了大量 CNAME 链和数十个后端 IP 时，DNS 响应包体积可能超过经典 UDP 512 字节限制（或触发 MTU 分片）。服务端会在响应头打上 `TC=1`（Truncated）标记，提示客户端改用 TCP 53 端口重新发起查询。

此时如果防火墙、安全组或宿主机 `iptables` 只放行了 `UDP 53` 而忘记放行 `TCP 53`，解析器就会在收到截断响应后卡死在 TCP SYN 重传里。上线前一条简单的 `dig +tcp` 测试就能提前把这个问题消灭在萌芽里。

## 五、Docker内置DNS与宿主机配置

理清原理后，我们来落到最具体的 Docker 引擎层配置。很多人只会在容器里改 `/etc/resolv.conf`，结果下次重启容器全被覆盖。正确做法是持久化到 `daemon.json` 或编排文件里。

### 5.1 daemon配置与dns参数

在单机或 Swarm 节点上，可以通过 `/etc/docker/daemon.json` 为所有新建容器统一注入安全的上游 DNS、搜索域与解析选项。下面是一个经过生产验证的精简模板：

```json
{
  "dns": ["10.0.0.2", "223.5.5.5"],
  "dns-search": ["internal.corp"],
  "dns-opts": ["ndots:2", "timeout:2", "attempts:2", "single-request-reopen"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
```

修改后执行 `systemctl reload docker` 生效，且仅对**新建容器**有效。

另外，若宿主机指向 `127.0.0.53`（Ubuntu `systemd-resolved`），容器内不可达，Docker 会回退为 `8.8.8.8`，导致内网域名失联。

### 5.2 Compose网络自定义别名

在 Docker Compose 工程里，可以针对特定服务精细覆写 `dns_opt`、挂载 `extra_hosts` 固化核心域名，并显式创建自定义 bridge 网络隔离服务别名。下面这份示例展示了如何把 DNS 抖动风险降到最低：

```yaml
services:
  payment-api:
    image: registry.corp/payment-api:2.4.1
    dns_opt:
      - ndots:2
      - timeout:2
      - attempts:2
      - single-request-reopen
    extra_hosts:
      - "meta-cache.internal:10.12.8.20"
    networks:
      backend:
        aliases:
          - pay-svc
networks:
  backend:
    driver: bridge
    enable_ipv6: false
```

若前置了 Nginx 反向代理，要注意它默认只在启动时解析一次 `proxy_pass` 域名并永久缓存。容器重建漂移 IP 后会持续报 `502`。

解决方法是显式指定 `resolver 127.0.0.11`，并配合变量触发动态解析：

```nginx
http {
    # 强制使用 Docker 内嵌 DNS，并把缓存 TTL 收敛至 30 秒
    resolver 127.0.0.11 valid=30s ipv6=off;
    resolver_timeout 2s;

    server {
        listen 80;
        location /api/ {
            set $upstream_pay http://pay-svc:8080;
            proxy_pass $upstream_pay;
        }
    }
}
```

### 5.3 不同网络模式对比

不同的 Docker 网络模式，容器拿到 `resolv.conf` 的逻辑和转发路径大相径庭。选型时对照下表可以避免不少“为什么本地 Compose 好好的，换了 `--net=host` 反而找不到服务名”的疑惑。

| 网络模式 | 容器内 `nameserver` | 是否支持容器名互访 | `conntrack` 竞态风险 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| 默认 `bridge` | 继承宿主机或 `daemon.json` | 否（仅支持旧 `--link`） | 中（依赖宿主机 DNS 路径） | 临时测试容器、单机工具 |
| 自定义 `bridge` | `127.0.0.11`（内嵌 DNS） | 是（支持别名与多播） | 高（多一层 DNAT/SNAT 转发） | 绝大多数微服务 Compose 编排 |
| `host` 模式 | 直接复用宿主机 `resolv.conf` | 否（无法走内嵌 DNS） | 低（省去网桥 NAT 层） | 高吞吐网关、抓包/监控组件 |

顺带提一句容器构建镜像阶段。我们在排查容器 DNS 时常需要在轻量镜像里跑 `dig` 或 `tcpdump`，建议单独准备一个运维调试工具镜像，而不要把调试工具常驻进线上业务镜像：

```dockerfile
FROM alpine:3.20
RUN apk add --no-cache bind-tools curl tcpdump iproute2 conntrack-tools
ENTRYPOINT ["/bin/sh"]
```

记住刚才提到的坑：用这个 Alpine 镜像做 `dig` 抓包没问题，但如果用里面的 `curl` 复现 `glibc` 特有的 `single-request-reopen` 行为就会得出错误结论。要精准复现业务行为，一定要在同款基础镜像（如 `debian-slim`）里测。

## 六、抓包定位与压测复现的标准流程

遇到疑难 DNS 毛刺时，凭感觉改参数往往越改越乱。我把现场排障固化成三步：精准抓包看放大、分段计时拆耗时、并发压测找拐点。

### 6.1 容器内tcpdump精准抓包

最硬核、零误判的证据永远是网络包。直接针对 53 端口抓取 UDP 和 TCP 流量，加上 `-nn` 避免 `tcpdump` 自己反向 DNS 解析制造干扰。如果你能通过 `nsenter` 挂载宿主机工具进入容器网络命名空间，甚至不需要重启容器或安装任何包：

```bash
# 抓取目标容器网络命名空间内的全部 DNS 查询与响应
PID=$(docker inspect -f '{{.State.Pid}}' payment-api)
nsenter -t "$PID" -n tcpdump -nn -i any port 53 -w /tmp/dns_trace.pcap

# 查看 conntrack 是否出现 insert_failed 或 drop（丢包铁证）
conntrack -S | awk '{print $1, $6, $7, $12}'

# 使用 curl 拆解 DNS 解析耗时与建连耗时
curl -o /dev/null -s -w "dns=%{time_namelookup}s tcp=%{time_connect}s total=%{time_total}s\n" \
  https://api.partner-pay.example.com/health
```

只要你在 `/tmp/dns_trace.pcap` 里看到成对的 `A?` 和 `AAAA?` 发出后，其中一个迟迟没有回包，隔了整整 5.000 秒才重发第二次，同时 `conntrack -S` 里的 `insert_failed` 在不断递增，基本就能 100% 拍板是竞态丢包。

### 6.2 使用dig与curl拆解耗时

对比 `dig` 与业务应用耗时也能迅速定位“锅在 DNS 服务端还是客户端解析库”。用 `dig +stats` 检查 `Query time`，如果 `dig` 次次 3ms 而业务请求偶尔卡 5 秒，说明问题几乎一定出在 `glibc`/`musl` 参数或 `ndots` 放大叠加并发上。

另外别忘了同时跑一次 `dig @10.0.0.2 +tcp example.com` 测试 TCP 53 端口是否畅通，以及 `dig +norecurse` 区分到底是上游递归服务器慢还是本地缓存未命中。

### 6.3 并发压测复现脚本

线上很难抓到那 1% 的偶发超时，这时候需要一个轻量脚本在目标容器内做高并发 DNS 探测，把 `P50 / P95 / P99 / Max` 打出来。改动参数前后各跑一轮，收益一目了然：

```python
import socket, time, concurrent.futures

HOST = "api.partner-pay.example.com"
def probe(_):
    t0 = time.monotonic()
    socket.getaddrinfo(HOST, 443, proto=socket.IPPROTO_TCP)
    return (time.monotonic() - t0) * 1000

with concurrent.futures.ThreadPoolExecutor(max_workers=32) as ex:
    lat = sorted(ex.map(probe, range(1000)))

print(f"p50={lat[500]:.1f}ms p95={lat[950]:.1f}ms p99={lat[990]:.1f}ms max={lat[-1]:.1f}ms")
```

我在一次真实调优中跑这个脚本，优化前 `p50=12ms`、`p99=180ms`、`max=5014ms`；把 `ndots` 改到 `2` 并加上 `single-request-reopen` 后，同样 1,000 次并发压测 `p99` 直接掉回 `19ms`，`max` 停在 `42ms`。

## 七、CoreDNS性能调优与缓存策略

当单机 Docker 演进到多节点集群或统一接入内部 CoreDNS 时，光调容器客户端还不够，服务端本身的配置同样决定了整个平台的抗抖动上限。

### 7.1 Corefile缓存调优

CoreDNS 默认配置偏向保守，缓存条目上限不大，也没有针对失败响应做合理控制。在高频微服务环境里，我通常会重点调整 `cache` 容量、`prefetch` 预取、`forward` 长连接复用（TCP 或 `prefer_udp` 配合上限），以及关闭高 QPS 下不必要的全量 `log` 打印。

```text
.:53 {
    errors
    health :8080
    prometheus :9153
    ready :8181
    cache 30 {
        success 9984 300 30
        denial 9984 60 5
        prefetch 10 60s 10%
    }
    forward . 10.0.0.2 223.5.5.5 {
        max_concurrent 1000
        policy sequential
    }
    loop
    reload
}
```

这里有三个关键细节：`success` 与 `denial` 分开缓存，挡住无效后缀击穿上游；`prefetch 10 60s 10%` 异步刷新热点域名。

另外，高 QPS 下务必关闭全量 `log` 插件，否则同步刷日志会把 CoreDNS 自己打挂。

### 7.2 NodeLocal缓存取舍

如果集群节点数超过 50 台、DNS 峰值 QPS 突破 2 万，单靠集中式 CoreDNS Deployment 依然可能面临跨节点 UDP `conntrack` 瓶颈。此时可以把 `NodeLocal DNSCache` 推上议程。

它在每台宿主机上跑 DaemonSet 监听 `169.254.20.10`，容器优先命中本机缓存；回源 CoreDNS 时改用 **TCP 长连接**，彻底绕开 UDP `conntrack` 丢包。

代价是每节点多占 30MB～80MB 内存，但对长尾延迟敏感的核心集群非常划算。

### 7.3 容器侧超时与轮询参数收敛

默认 `timeout:5 attempts:2` 意味着丢一个包就要等 5 秒。把 `timeout` 收敛到 `2` 秒并开启 `single-request-reopen`，可将偶发尾延迟直接腰斩。

```yaml
# K8s / 云原生 Pod 推荐 dnsConfig 模板（与 Docker dns_opt 对齐）
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    options:
      - name: ndots
        value: "2"
      - name: timeout
        value: "2"
      - name: attempts
        value: "2"
      - name: single-request-reopen
```

同时别忘了应用层缓存：旧版 JVM 需设 `networkaddress.cache.ttl`；短连接 HTTP 客户端则应优先开启 Keep-Alive 连接池。

## 八、六个高频坑与上线前的检查清单

排查 DNS 问题讲究“先防放大、再断竞态、最后稳缓存”。下面把文章里反复出现的高频深坑和上线前核对清单整理好，每次做基础镜像升级或网络重构时照着自查一遍。

### 8.1 生产环境最易踩的六个高频坑

| 编号 | 高频踩坑现象 | 底层根因 | 影响范围 | 推荐修复方案 |
| --- | --- | --- | --- | --- |
| 1 | 外部域名查询暴增 5～10 倍 | 默认 `ndots:5` + 多个 `search` 域 | 上游 DNS CPU 飙升、延迟拉长 | 调低 `ndots:2` 或关键域名末尾加点 |
| 2 | 偶发精准 `5.002s` 超时毛刺 | 同端口并发 A/AAAA 触发 `conntrack` 竞态 | 少量请求超时重试、P99 崩坏 | 开启 `single-request-reopen` 或上 NodeLocal |
| 3 | 换 Alpine 镜像后 DNS 打满 | `musl` 并发查所有 `search` 域且忽略部分选项 | 高并发服务放大更剧烈 | 精简 `search` 域或回退至 `debian-slim` |
| 4 | Nginx 代理在容器重建后 502 | 启动时缓存域名 IP 不再刷新 | 滚动发布后流量大面积报错 | 配 `resolver 127.0.0.11 valid=30s` + 变量 |
| 5 | `systemd-resolved` 致内网失联 | 宿主机 `127.0.0.53` 容器内不可达 | Docker 回退 `8.8.8.8` 无法解内网 | 在 `daemon.json` 显式写明内网 DNS |
| 6 | 大响应包解析直接超时失败 | `TCP 53` 被防火墙拦截无法回退 | 多 IP/长 CNAME 域名解析中断 | 放通 `TCP 53` 并用 `dig +tcp` 验证 |

### 8.2 DNS配置上线前的检查清单

| 序号 | 检查项 | 通过标准 | 验证方式 |
| --- | --- | --- | --- |
| 1 | 容器 `resolv.conf` 审视 | `ndots <= 2`，`search` 域精简无冗余 | `docker exec <c> cat /etc/resolv.conf` |
| 2 | 竞态保护选项开启 | `glibc` 镜像含 `single-request-reopen` | 检查 `daemon.json` / `dns_opt` / `dnsConfig` |
| 3 | `musl` 兼容性评估 | Alpine 镜像已确认无 `search` 并发放大 | `tcpdump port 53` 观察实际发包次数 |
| 4 | 协议与端口连通性 | `UDP 53` 与 `TCP 53` 均双向放通 | `dig` 与 `dig +tcp` 分别验证耗时 |
| 5 | IPv6 双栈策略一致 | 纯 v4 网络已关闭 `enable_ipv6` | 抓包确认无长时间挂起的 `AAAA` 查询 |
| 6 | 应用层缓存与连接池 | Nginx 配置动态 `resolver`，HTTP 复用长连接 | 模拟后端重建观察是否平滑切换 |
| 7 | 并发压测与监控护栏 | `conntrack` 无新增 drop，P99 稳定 `< 50ms` | 压测脚本 + `conntrack -S` + CoreDNS 面板 |

把 `ndots` 放大算清、把 `conntrack` 竞态堵死、把 CoreDNS 缓存和连接池配扎实，那条烦人的 5 秒心电图就再也没有机会跳出来了。
