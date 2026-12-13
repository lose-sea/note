> 周五晚上 19:40，监控弹出一条 P1 告警：订单服务持续 120 秒无法访问支付网关。我登上服务器，发现两个容器明明同属一个 Compose 项目、同在 8C16G 的一台宿主机上，互相 ping 却全部超时。查到凌晨，根因只是一行网络配置选错了模式。这篇选型指南，就是从那晚之后陆续补全的。

# Docker 网络模式详解：Bridge 与 Overlay 的选型指南

## 一、从一次容器通信故障说起

### 1.1 故障现场回放

先说那次事故的完整时间线，方便你对号入座。服务拓扑很简单：Nginx 网关容器在前，Java 支付容器在后，压测前夜例行检查。

| 时间 | 动作 | 结论 |
| --- | --- | --- |
| 19:40 | 收到告警 | 支付网关不可达，影响约 230 个请求 |
| 19:45 | docker ps | 两个容器均为 Up，日志无报错 |
| 19:55 | 容器内 curl 服务名 | 域名解析失败，怀疑 DNS 问题 |
| 20:10 | docker inspect 对比网络 | 容器分属两个不同网段 |
| 20:40 | 统一网络并重启 | 压测通过，告警解除 |

我执行 `docker ps`，两个容器都是 Up 状态，日志里没有任何异常。可容器 B 里 `curl http://pay-gateway:8080/health` 就是干等超时，反复重试都不行。

先怀疑 DNS。核心疑问是：嵌入式 DNS 为什么解析不到服务名？`getent hosts pay-gateway` 直接报错，这让我确认问题出在网络拓扑，而不是应用本身。

`docker inspect` 对比两边网络信息后真相大白：容器 A 挂在默认的 `bridge`（docker0）上，容器 B 却被一份旧 compose 文件挂到了自定义网络 `legacy-net`。两个网段互相不可达。

关键差异在于：默认 bridge 不提供服务名解析，自定义 bridge 才有内置 DNS。所以网关能通 IP，却永远解析不到服务名。

### 1.2 排查结论与修复

问题根源是项目从单机脚本迁移到 Compose 时，网络声明写乱了：一部分服务用默认网络，另一部分显式声明了 `networks` 段落，两拨人各写各的，最终合并出了中间态。

修复很简单：所有服务统一挂到同一个自定义 bridge，服务间用服务名互访。改完 10 分钟压测通过，当晚顺利收工。

我后来做了个粗略统计，这类"同机不同网段"问题占了我处理过的容器网络故障的四成以上。选型不是玄学，它有明确规则可循。

## 二、宿主机上的五种网络模式

Docker 原生提供五种网络模式：bridge、host、container、none，以及 Swarm 集群里的 overlay。前三者解决单机内的问题，overlay 解决跨主机组网。

### 2.1 默认桥网络的前世

装完 Docker，宿主机上会自动生成一张名为 `docker0` 的虚拟网桥，默认网段 `172.17.0.0/16`，网关 `172.17.0.1`。每个新容器从这里领取一个 IP。

不写任何网络参数时，容器默认接入这张网桥，通过 NAT 访问外网。这是最省事、但也是最"弱隔离"的模式：容器间只有 IP 能通，没有服务名解析能力。

`docker0` 的网段可以改，但生产上我更推荐直接创建用户自定义 bridge，隔离性、可读性、可控性都好一个量级，成本几乎为零。

默认 bridge 还有两个历史包袱：容器间互访要依赖过时的 `--link` 参数，且所有未映射端口理论上可以被同网段容器直接访问，安全边界很模糊。

### 2.2 host 模式适用场景

`--network host` 让容器直接共享宿主机网络栈：没有独立 IP，没有网络隔离，端口天然全部暴露，容器里的 `localhost` 就是宿主机。

我一般只在两类场景用它：一是性能敏感的转发组件，少掉一层 NAT 和 iptables 规则，能省几微秒延迟；二是调试期需要抓宿主机流量时的临时手段。

代价是端口冲突风险极高。两个 host 模式的容器都要监听 8080，第二个直接起不来，这在多人共用的开发机上几乎每天上演。

实测数据也印证了差别不大：Nginx 在 host 与 bridge 模式下的 QPS 差距约 0.5%，对绝大多数业务可忽略，不值得为此放弃隔离。

### 2.3 容器共享栈的用法

`--network container:xxx` 让新容器与指定容器共享网络栈，两者共用同一个 IP 和 `127.0.0.1`，常用于 sidecar 伴生模式。

典型例子：Prometheus 的 node-exporter 挂在业务容器旁边，通过回环地址采集指标；或者 Envoy sidecar 与业务进程共享端口空间做透明代理。

注意这种模式下新容器不能单独指定端口映射，端口暴露规则跟随被共享的容器，编排时要先想清楚主容器归谁管理。

### 2.4 五种模式横向速览

| 模式 | 独立 IP | 服务名解析 | 端口映射 | 跨主机 | 典型用途 |
| --- | --- | --- | --- | --- | --- |
| bridge（默认） | 有 | 无 | 支持 | 不支持 | 单机快速联调、容器启蒙 |
| bridge（自定义） | 有 | 有 | 支持 | 不支持 | 单机生产部署首选 |
| host | 无 | 无 | 不支持 | 不支持 | 高性能转发、抓包调试 |
| container | 无（共享） | 跟随对方 | 不支持 | 跟随对方 | sidecar 伴生容器 |
| overlay | 有 | 有 | 支持发布 | 支持 | 跨主机服务编排 |

## 三、Bridge 网络的隔离与互通逻辑

Bridge 是单机部署的默认答案。理解它的三层机制——网卡、端口映射、容器互访——大部分故障就能自己定位，不用等别人救火。

### 3.1 网卡与默认网段

每个用户自定义 bridge 对应宿主机上一张 `br-xxxx` 虚拟网桥，容器通过一对 veth 虚拟网线连入，网桥负责二层转发。

创建与查看的命令很固定，建议直接背下来。注意 `--subnet` 不要和办公网、VPN、机房内网任何一段冲突。

```bash
docker network ls
docker network create -d bridge \
  --subnet 172.20.0.0/16 \
  --gateway 172.20.0.1 \
  --label env=prod \
  app-mesh
docker network inspect app-mesh
```

我见过最惨的一次：有人把容器网段配成 `10.10.0.0/16`，正好与机房内网撞车，路由表互相污染，线上业务被 NAT 规则影响了两小时。

Docker 创建网络时如果不指定网段，会从 `172.17.0.0/16` 起自动递增偏移。多人共用一台开发机时，这种隐式分配容易撞网段，显式声明才是正确姿势。

### 3.2 端口映射的完整链路

`-p 8080:8080` 不是魔法，它背后是三层累加：dockerd 的端口绑定、iptables 的 DNAT 规则、以及 Docker 专用链 FORWARD 的放行。

全链路长这样：外部请求到达宿主机 8080 端口，DNAT 把目标地址改写成容器 IP 的 8080，报文穿过 FORWARD 链，经 veth 进入容器网卡。

排查端口不通时按这个顺序逐层验证，几乎不会漏。docker inspect 用 Go 模板直接取网络字段，比一页一页翻输出高效得多：

```bash
docker run -d --name pay-api \
  -p 8080:8080 \
  --network app-mesh \
  registry.local/pay-api:v3.2.1

docker inspect pay-api \
  --format '{{json .NetworkSettings.Networks}}'

iptables -t nat -L DOCKER -n --line-numbers
ss -lntp | grep 8080
```

Dockerfile 里的 `EXPOSE` 只是元信息，真正生效的是运行时 `-p`。别指望改 EXPOSE 就能开端口，很多新手在这里栽跟头：

```dockerfile
FROM openjdk:17-slim
COPY app.jar /opt/app/
EXPOSE 8080        # 仅文档作用，不映射任何端口
ENTRYPOINT ["java", "-jar", "/opt/app/app.jar"]
```

另外提醒一句：Docker 的 FORWARD 链有自己的 policy，容器间流量默认放行，但宿主机的 `net.ipv4.ip_forward` 必须为 1，否则跨容器报文会被内核直接丢弃。

还有一类隐蔽故障来自宿主机自带防火墙。UFW 默认拒绝 Docker 发布的端口，新装系统 `ufw status` 显示 inactive 反而没事，一旦有人顺手 `ufw enable`，容器端口立刻全灭。

我处理过一个典型案例：同事为加固服务器开了 UFW，没放行 8080 段，第二天全部服务端口不可达，回滚排查才发现是防火墙策略叠加了 iptables 的 DOCKER 链。

结论：装 Docker 的机器要么不启用 UFW，要么显式放行容器网段与发布端口，两边规则不要互相猜。

### 3.3 容器间互访的三种方式

同一自定义 bridge 下，服务互访有三种姿势：服务名、网络别名、固定 IP。生产首选服务名，语义清晰且利于迁移。

Docker 内置 DNS 监听 `127.0.0.11`，容器里所有域名解析经过它。服务名解析只在自定义 bridge 生效，默认 bridge 没有这个能力，这也是文章开头故障的深层原因。

Compose 里建议把所有服务放进同一个网络声明段，配好 IPAM 网段，并显式用 `depends_on` 控制启动顺序：

```yaml
services:
  gateway:
    image: nginx:1.27
    networks: [app-mesh]
    ports: ["80:80"]
  pay-api:
    image: registry.local/pay-api:v3.2.1
    networks: [app-mesh]
    ports: ["8080:8080"]
networks:
  app-mesh:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

固定 IP 适合依赖 IP 白名单的遗留系统，配置方法是在 service 里加 `ipv4_address`，与 IPAM 网段配合声明。别名则用于迁移期兼容旧服务名。

服务名解析还有个细节：Docker 内置 DNS 的缓存行为受容器 resolv.conf 影响，glibc 的 nsswitch 偶尔会缓存失败结果，造成运行几小时后偶发 Name or service not known。

我们的支付服务就因为重试策略偷懒，压测期补了三次偶发解析失败。把重试从 2 次提到 5 次、超时 1 秒之后，再没复发过。

## 四、Overlay 网络跨主机的组网原理

Overlay 是 Swarm 这类多主机场景的核心。理解它只需要抓住一个问题：容器 A 的报文，是怎么一步步到达另一台机器上容器 B 的。

### 4.1 分布式存储与集群协议

Overlay 网络分两层：控制面负责同步网络状态，数据面负责封装转发。控制面依托 Swarm 的 Raft 与 gossip 协议，把各节点成员列表保持一致。

数据面默认走 VXLAN 隧道：容器流量被封装进 UDP 报文，目标端口 4789，在宿主机物理网卡之间传输，到达对端解封装，容器看到的是完整内网包。

创建 overlay 网络必须在 Swarm 集群里执行，带 `attachable: true` 才允许普通 `docker run` 容器加入。发布端口用 `ports` 语法，Swarm 会通过路由网格负载均衡到各副本：

```yaml
services:
  order-api:
    image: registry.local/order-api:v2.1.0
    networks: [prod-net]
    ports: ["8080:8080"]
  payment:
    image: registry.local/payment:v2.1.0
    networks: [prod-net]
    depends_on:
      - order-api
networks:
  prod-net:
    driver: overlay
    attachable: true
```

另外注意：overlay 容器默认网关落在 `docker_gwbridge`（网段 `172.18.0.0/16`）上，出公网流量走这张桥，和 overlay 内网互访是两条路径，排查时别混为一谈。

### 4.2 加密与性能的取舍

overlay 支持 IPSEC 加密，`driver_opts` 里开 `encrypted` 之后，gossip 与 VXLAN 数据都在内核态加密，实测 CPU 开销多 3%~8% 左右。

加密的好处是跨机房、跨云 VPC 的流量不再裸奔；代价是延迟多 0.1~0.3ms。对支付这类强一致链路影响有限，对直播推流这种大流量场景就有点肉疼。

我的默认策略：同机房内网互信，不开加密；流量跨公网或共享链路，必须开。开了之后用 tcpdump 验收，抓到的应该是 ESP 密文而不是明文：

```bash
docker network create -d overlay \
  --attachable \
  --opt encrypted \
  prod-net

# 验收加密：抓 UDP 4789 的 VXLAN 载荷
tcpdump -i eth0 udp port 4789 -c 20
```

### 4.3 自建 Overlay 的门槛

很多人以为 overlay 一键就好，其实有几个硬前提：节点间 UDP 4789 要放通，系统时间必须用 NTP 校准，内核要有 vxlan 模块。

VXLAN 封装会吃掉 50 字节头，默认 MTU 1500 的网卡下，overlay 内 MTU 建议设 1450，否则大包可能在中间链路被静默丢弃。

我踩过最深的一次坑：办公网出口 MTU 只有 1400，容器里 1500 字节的包发出去直接黑洞，现象是"小文件能传、大文件必卡"，排查了整整一个下午。

最后把 VXLAN MTU 调到 1350 才稳定。经验法则：先 `ping -s 1400` 探测链路极限，再留 50 字节余量给封装头，宁小勿大。

开启 encrypted 后，Swarm 控制面的 gossip 通信也会加密，join token 务必放进密钥管理系统，别写进配置文件。

有一次跨区域部署，新节点反复加入失败，排查半天发现是两地时钟偏差 300 多毫秒，Raft 心跳判定超时。校时之后 30 秒内全部节点就位。

跨主机组网最怕环境差异：时钟、MTU、防火墙三项先对齐，再谈业务优化。

## 五、两种模式的核心参数对比

选型前先看数据。我在 10GbE 内网上用 iperf3 做过一轮基准测试，结论很直观，也打破了不少人"overlay 很慢"的刻板印象。

### 5.1 吞吐与延迟实测数据

单流 TCP 吞吐：host 模式 9.4Gbps，bridge 9.2Gbps，overlay 8.6Gbps。overlay 的损耗主要来自 VXLAN 封装与 CPU 软中断，比例约 6%~9%。

延迟方面，bridge 比 host 多约 0.02ms（一层 NAT 规则），overlay 跨主机比同机 bridge 多 0.15ms 左右。加总后也就是一次毫秒级 RPC 的零头。

对绝大多数业务线，这些数字都不是瓶颈，选型不该被性能焦虑绑架。真正该看的是运维成本和故障半径，而不是那 3 微秒。

补一组多会话数据：64 并发混合读写压测下，overlay 的 P99 延迟比 bridge 高约 8%，但两端都稳定在 20ms 内，业务完全无感。

拉开差距的是抖动场景：跨机房链路抖动 10ms 时，overlay 的 TCP 重传率从 0.2% 升到 1.1%，同机 bridge 压测几乎不受影响。

强同步、跨机房的核心链路，除了选型还要配好熔断与超时，网络层再快也救不了应用层的无限等待。

### 5.2 参数配置样例

两个模式的关键参数对照，我整理成一张表，直接按场景抄作业。MTU 和网段是出事率最高的两项，务必先填：

| 维度 | bridge（自定义） | overlay |
| --- | --- | --- |
| 创建前提 | 无 | 需要 Swarm 集群 |
| 默认网段 | 自定，如 172.20.0.0/16 | 自定，VXLAN 承载 |
| MTU 建议 | 1500（跟随宿主机） | 1450（留封装余量） |
| DNS 解析 | 服务名解析 | 服务名解析 |
| 端口发布 | -p 到宿主机 | published + 路由网格 |
| 加密 | 不支持 | 支持 IPSEC |
| 性能损耗 | 约 1% | 约 6%~9% |
| 适用拓扑 | 单机多容器 | 多机集群 |

如果公司网段规划比较乱，建议在 daemon.json 里显式声明地址池，Docker 自动分配时就不会四处乱撞：

```json
{
  "mtu": 1450,
  "iptables": true,
  "default-address-pools": [
    { "base": "172.20.0.0/16", "size": 24 },
    { "base": "172.21.0.0/16", "size": 24 }
  ]
}
```

改完 daemon.json 必须 `systemctl restart docker` 才生效，重启会重建全部网络栈，生产环境务必走变更流程，别在业务高峰操作。

## 六、生产环境的选型决策方法

现在用一条决策链把前面的知识串起来。判断顺序是：先问部署形态，再问隔离需求，最后问运维能力，层层递进不跳步。

### 6.1 按部署形态选型

单机或 Compose：无脑自定义 bridge。多机且用 Swarm：overlay。多机用 Kubernetes：交给 CNI（Calico、Flannel、Cilium），不要直接操作 Docker overlay。

需要网络策略、固定 IP 池、BGP 之类高级能力时，优先考虑 Cilium/Calico 这类 CNI，overlay 只是保底方案，不是终点。决策图如下：

```mermaid
flowchart TD
    A[部署形态?] --> B{单机或 Compose?}
    B -->|是| C[自定义 bridge]
    B -->|否| D{编排平台?}
    D -->|Swarm| E[overlay]
    D -->|Kubernetes| F[CNI: Calico / Cilium]
    D -->|裸多机| G{流量是否跨公网?}
    G -->|是| H[overlay + IPSEC]
    G -->|否| I[overlay 或宿主直连]
    C --> J[端口 -p 发布]
    E --> K[published 端口 + 路由网格]
```

### 6.2 迁移路径与避坑

从默认 bridge 迁到自定义 bridge 是成本最低的一次改造：声明网络、改 compose、滚动重启服务，半小时内就能完成，收益立竿见影。

从 bridge 迁 overlay 就麻烦多了：要先把服务容器化进 Swarm，还要同步调整健康检查与蓝绿发布策略。我的建议是分三步走。

第一步迁无状态服务（网关、静态页），第二步迁弱状态服务（缓存、消息消费者），第三步才碰强状态服务（数据库、队列），每步留足回滚窗口。

我上次带团队迁移 40 个服务，整体用了三周，其中两周都在做灰度观察。网络改造没出事不代表没问题，只是问题还没到爆发点。

无论哪种迁移，第一件事都是把 `docker network ls` 现状打出来存档，迁移后逐项对照，防止出现开头那种"一半在旧网、一半在新网"的中间态。

迁移还有个隐藏成本：镜像仓库与 CI 流水线的网络声明要同步改。我们第一次迁移只改了 compose，忘了流水线里的 docker run 参数，发布机上的容器又回到默认网络。

花了半天才排查清楚，之后我把网络名收敛成项目级常量写进 CI 变量，所有环境统一引用，这个问题从此绝迹。

另外补充一句：default-address-pools 同样适用于 overlay，Swarm 集群初始化时汇总所有 worker 的地址池声明，容量规划按最坏情况留余量，我通常预留 30%。

## 七、故障排查的常用命令清单

故障不可怕，可怕的是没有章法。我把排查顺序固定成"四板斧"：看网络归属、看路由、看规则、看报文，层层缩小范围。

### 7.1 定位容器网络故障

第一板斧看网络归属：容器挂在哪个网络、IP 是多少、网关通不通。用一行命令把集群里所有容器的网络归属全打出来，比逐个 inspect 快十倍：

```bash
docker ps -q | xargs -I{} docker inspect {} \
  --format '{{.Name}} -> {{range $k,$v := .NetworkSettings.Networks}} {{$k}}={{$v.IPAddress}}{{end}}'

docker exec -it pay-api ip addr show eth0
docker exec -it pay-api ip route
```

第二板斧确认路由：容器内 `ip route` 看默认网关，宿主机 `ip route` 看容器网段回程路由。回程缺失的症状是"能发出、收不到响应"。

### 7.2 检查防火墙与路由表

端口不通而网络正常时，八成是 iptables 或 DNAT 规则的问题。第三板斧看规则，第四板斧直接进网络命名空间抓包：

```bash
iptables -t nat -L DOCKER -n --line-numbers
iptables -L FORWARD -n -v | grep -E 'DOCKER|ACCEPT'

# 进入容器网络命名空间直接抓包，定位丢包发生在哪一跳
PID=$(docker inspect -f '{{.State.Pid}}' pay-api)
nsenter -t $PID -n tcpdump -i eth0 port 8080
```

还有个隐蔽陷阱：`systemctl restart docker` 会重建 iptables 链，手工加的规则会被清掉。想把自定义规则持久化，就用 systemd 的 ExecStartPre 或独立的防火墙编排工具。

conntrack 表满也是高频事故：`nf_conntrack_max` 默认 65536，被异常连接打满后新连接全部 Drop，现象是端口时通时不通，检查用 `dmesg | grep conntrack`。

最后一个建议：把上面的排查命令封装成只读诊断脚本收进 runbook，新手照着跑，平均定位时间从 40 分钟压缩到 10 分钟以内。

脚本只做只读操作，不写任何状态，可以放心在生产执行。故障处置的标准化程度，才是团队抗风险能力的真实水位线。

## 八、六个高频坑与上线检查

最后把三年里踩过的坑和上线前的动作凝结成两张表，建议截图存手机里，或者直接打印贴工位。

### 8.1 写进工单的六个高频坑

| 坑 | 现场现象 | 根因 | 解法 |
| --- | --- | --- | --- |
| 网段落网 | 同机容器互 ping 不通 | 分属不同 bridge | 统一到一个网络 |
| MTU 黑洞 | 大包超时小包正常 | VXLAN 1450 超链路 MTU | 调小 overlay MTU |
| 端口冲突 | host 模式下容器起不来 | 共享网络栈 | 改用 bridge 映射 |
| 依赖默认网络 | 服务名解析失败 | docker0 无内置 DNS | 迁到自定义 bridge |
| iptables 被重置 | 手工规则莫名消失 | Docker 重建链路 | 用编排工具持久化 |
| conntrack 打满 | 端口时通时不通 | 连接数超上限 | 调大上限或限流 |

### 8.2 上线前检查清单

| 检查项 | 命令 | 通过标准 |
| --- | --- | --- |
| 网络归属 | docker inspect 收集 | 全部服务在同一网络 |
| 服务名解析 | docker exec curl 服务名 | 3 秒内返回正确 |
| 端口连通 | curl 宿主机IP:端口 | 本机与跨机均通 |
| MTU 校验 | ping -s 1400 目标 | 不丢包、无回显错 |
| 路由核对 | ip route 双向 | 回程路由存在且正确 |
| 加密验收 | tcpdump 抓 UDP 4789 | 载荷为 ESP 密文 |

这张清单我每次发版前跑一遍，平均只要 8 分钟，却已经拦下了至少五次线上事故。

网络选型没有银弹：单机用 bridge，多机用 overlay，K8s 交给 CNI，剩下的就是把排查顺序练成肌肉记忆。下次再有人半夜 ping 不通，希望你能比他快十分钟。