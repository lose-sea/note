# Docker Bridge 网络数据包路径解析：veth pair、网桥转发与 NAT 规则

> Docker 容器在默认 Bridge 模式下依靠 Linux 内核网络命名空间、`veth pair` 虚拟网卡对、Linux Bridge 二层网桥以及 Netfilter/iptables 规则共同完成报文收发。理解数据包从容器 `eth0` 出发直至离开宿主机物理网卡的完整内核路径，是排查跨容器丢包、端口映射失效及高并发连接跟踪表溢出的基础。

## 一、默认网桥与自定义网桥机制对比

Docker 宿主机上的容器网络隔离并非独立虚拟化硬件，而是通过内核协议栈的多实例能力在单一物理机上划分逻辑网络平面。

### 1.1 网络命名空间隔离与端点模型

每个使用 Bridge 模式的容器都会在创建时获得独立的 `Network Namespace`，其中包含私有的回环接口 `lo`、虚拟以太网接口 `eth0`、独立路由表及独立的 Netfilter 规则集。

容器内部的进程仅能观测到所在命名空间内的网络设备与套接字，无法直接访问宿主机或其他容器的监听端口，从而实现基础的网络平面隔离。

宿主机上的 `docker0` 或自定义网桥本质上是一个虚拟二层交换机设备，负责在同一子网内的多个容器端点之间进行数据帧转发，并承担该子网的默认三层网关职责。

### 1.2 默认网桥与自定义网桥差异

虽然默认 `bridge` 与用户通过 `docker network create` 创建的自定义网桥在内核底层均基于 Linux Bridge 驱动，但 Docker 守护进程对其注入的控制平面策略存在显著差异。

默认网桥 `docker0` 在历史兼容性设计下不提供内嵌 DNS 域名解析能力，同网桥容器之间若需通过名称互访，必须依赖已逐步弃用的 `--link` 参数向 `/etc/hosts` 注入静态条目。

自定义网桥则自动接入 Docker 内嵌 DNS 解析器（`127.0.0.11`），允许同网桥内的容器直接以容器名或服务别名进行域名解析与动态服务发现。

| 对比维度 | 默认 Bridge 网桥（docker0） | 自定义 Bridge 网桥 | 生产环境适用建议 |
| --- | --- | --- | --- |
| 容器间默认通信 | 受全局 icc 参数控制，默认允许 | 同网桥容器默认互通，跨网桥隔离 | 推荐按业务域划分独立网桥 |
| 自动 DNS 解析 | 不支持，仅支持 IP 直接通信 | 内置 127.0.0.11 解析容器名 | 微服务协同必须使用自定义网桥 |
| 网段与网关规划 | 受 daemon.json 全局 bip 限制 | 每个网桥可独立指定 subnet 与 gateway | 便于多租户网段切分防冲突 |
| 规则动态热插拔 | 依赖静态重启或手动调整 | 支持容器运行期间动态挂载或摘除网卡 | 适合动态扩缩容与灰度节点接入 |

在实际编排配置中，通过声明独立的桥接网络并显式规划子网掩码，可以避免默认网段 `172.17.0.0/16` 与企业内网办公网段产生路由重叠。

```yaml
services:
  api_gateway:
    image: nginx:1.27-alpine
    networks:
      app_bridge:
        ipv4_address: 10.240.12.10
  order_worker:
    image: python:3.12-slim
    networks:
      - app_bridge

networks:
  app_bridge:
    driver: bridge
    driver_opts:
      com.docker.network.bridge.name: br-app01
      com.docker.network.driver.mtu: "1450"
    ipam:
      config:
        - subnet: 10.240.12.0/24
          gateway: 10.240.12.1
```

上述配置将底层网桥接口固定命名为 `br-app01` 并设定 MTU 为 `1450`，当宿主机运行在 VXLAN 等叠加网络环境时，适当下调容器 MTU 可防止外层封装导致的分片丢包。

## 二、虚拟网卡对与网桥二层交换原理

连接隔离命名空间与宿主机网桥的物理纽带是一对成对出现的虚拟网卡，即 `veth pair`。

### 2.1 成对虚拟网卡的数据镜像机制

`veth` 设备在 Linux 内核中总是成对创建，一端留在宿主机的根网络命名空间并挂载至网桥端口，另一端通过系统调用移入容器命名空间并重命名为 `eth0`。

该设备对不具备独立的硬件队列或物理缓冲区，任何写入其中一端发送函数的数据包，都会在内核驱动层直接触发对端的接收中断处理流程（`netif_rx`）。

因此，数据包跨越网络命名空间边界的过程本质上是内存结构体 `sk_buff` 指针的上下文切换与重投递，无需经过物理总线拷贝。

### 2.2 网桥转发表与二层帧转发过程

当宿主机侧的 `vethXXXX` 接口以从属设备身份绑定至 `docker0` 或自定义网桥后，该 `veth` 接口的 IP 协议栈处理会被旁路，进入的帧将直接交由网桥模块 `br_handle_frame` 接管。

Linux 网桥内部维护一张动态学习的转发表（FDB，Forwarding Database），用于记录源 MAC 地址与网桥从属端口索引及老化时间的映射关系。

当网桥从某一 `veth` 端口收到以太网帧时，首先学习帧头的源 MAC 地址并更新 FDB 表项，随后查询目的 MAC 地址以决定转发路径。

若目的 MAC 地址存在于 FDB 中且对应另一个 `veth` 端口，网桥直接单播转发；若为广播帧、组播帧或未知单播帧，则向除入口外的所有活跃端口泛洪；若目的 MAC 恰为网桥自身 MAC，则递交给宿主机三层协议栈处理。

通过宿主机命令行工具可以清晰观测容器内部接口索引与宿主机 `veth` 接口的严格一一对应关系。

```bash
# 查看容器内 eth0 对应的对端接口索引号（iflink）
docker exec app_box cat /sys/class/net/eth0/iflink

# 在宿主机上根据接口索引检索对应的 veth 名称
ip -o link show | grep -E '^[0-9]+: veth'

# 查看网桥挂载的所有从属端口及 STP 状态
bridge link show dev br-app01

# 查看网桥当前学习的 MAC 地址转发表（FDB）
bridge fdb show br br-app01
```

在排查容器无法接收 ARP 响应或单播异常的问题时，核对 `bridge fdb show` 输出中的 `master` 标记与老化时间，能够快速判断二层交换表是否已正确收敛。

## 三、跨容器与出入主机完整路径剖析

根据通信双方的拓扑位置差异，Docker Bridge 网络中的数据包会沿着不同的内核路径流转，核心区分在于是否触发宿主机三层路由与 NAT 转换。

### 3.1 同宿主机跨容器流量路径

当处于同一网桥子网下的容器 A 向容器 B 发送数据时，容器 A 内部路由表判定目标 IP 属于直连网段，首先通过 `eth0` 发送 ARP 请求解析容器 B 的 MAC 地址。

ARP 广播帧经 `vethA` 进入网桥后被泛洪至同网桥其余端口，容器 B 收到后回复 ARP 单播应答，随后容器 A 封装目的 MAC 为容器 B 的以太网帧发出。

网桥查询 FDB 后直接将该帧交换至 `vethB` 端口，从而投递至容器 B 的 `eth0`，全程仅涉及二层转发，但默认情况下仍会受 `br_netfilter` 模块牵引经过宿主机 `FORWARD` 链校验。

若两个容器分别连接在不同的自定义网桥上，容器发出的数据包目的 MAC 为所在网桥网关的 MAC，网桥将其送入宿主机三层路由子系统，经过 `FORWARD` 链并被 `DOCKER-ISOLATION` 规则默认拦截丢弃。

### 3.2 容器访问外网与入站转发路径

容器访问外部互联网或宿主机外部服务时，数据包离开容器 `eth0` 后目的 MAC 指向网桥网关接口，从而触发宿主机开启的内核路由转发能力（`net.ipv4.ip_forward = 1`）。

数据包经宿主机三层路由表决策后确定出口为宿主机物理网卡（例如 `eth0` 或 `ens33`），随后进入 `POSTROUTING` 链完成源地址伪装（MASQUERADE/SNAT），再经物理网卡驱动发出。

外部客户端访问容器映射端口时，数据包抵达宿主机物理网卡后首先在 `PREROUTING` 链匹配 `DOCKER` 规则，目的 IP 与端口被改写为目标容器内部 IP 与服务端口，再路由转发至对应网桥和 `veth` 接口。

```mermaid
flowchart TD
    A["容器A协议栈 (eth0: 172.17.0.2)"] -->|"写入sk_buff"| B["宿主机侧 vethA"]
    B -->|"二层接入"| C["Linux Bridge (docker0)"]
    C -->|"同网桥单播"| D["宿主机侧 vethB"]
    D -->|"镜像投递"| E["容器B协议栈 (eth0: 172.17.0.3)"]
    C -->|"目的MAC为网桥"| F["三层路由决策 (ip_forward=1)"]
    F -->|"FORWARD链过滤"| G["POSTROUTING链 (MASQUERADE/SNAT)"]
    G -->|"改写源IP为宿主机IP"| H["宿主机物理网卡 (ens33)"]
    H -->|"外部入站流量"| I["PREROUTING链 (DOCKER DNAT)"]
    I -->|"改写目的IP为容器IP"| C
```

该路径图揭示了一个关键事实：容器出站报文与外部入站报文均需完整穿过宿主机 Netfilter 框架的三层过滤与地址转换钩子，因此宿主机内核转发参数与防火墙策略直接决定容器网络通断。

## 四、宿主机规则链与地址转换机制

Docker 守护进程在启动以及创建、销毁容器与网络时，会动态维护宿主机 `iptables` 的 `nat` 表与 `filter` 表规则，以此实现端口发布、出网伪装与跨网桥隔离。

### 4.1 流量出站源地址转换规则

由于容器私有网段（如 `172.17.0.0/16`）在宿主机外部物理网络中通常不可路由，出站访问外部网络前必须将源 IP 替换为宿主机出口网卡的物理 IP。

Docker 在 `nat` 表的 `POSTROUTING` 链中插入规则：所有源地址属于容器网桥网段且出口非该网桥自身的报文，均执行 `MASQUERADE` 动作。

当物理网卡接收外部响应报文时，内核连接跟踪模块会自动依据已建立的映射记录将目的 IP 还原为原容器私有 IP，并投递回对应网桥。

### 4.2 端口映射目的地址转换规则

发布容器端口（例如 `-p 8080:80`）时，Docker 会在 `nat` 表的 `PREROUTING` 链与 `OUTPUT` 链中同时挂载跳转至自定义链 `DOCKER` 的规则。

来自外部网络或宿主机本地进程发往宿主机 `8080` 端口的报文在进入 `DOCKER` 链后，会触发 `DNAT` 动作，将报文目的 IP 修改为容器内网地址，目的端口改为 `80`。

经过目的地址重写的数据包在路由判决阶段不再被视为发往宿主机本机（`INPUT` 链），而是转入跨接口转发分支（`FORWARD` 链）最终进入目标容器。

### 4.3 隔离链与转发策略控制

在 `filter` 表的 `FORWARD` 链中，Docker 构建了 `DOCKER-USER`、`DOCKER-ISOLATION-STAGE-1`、`DOCKER-ISOLATION-STAGE-2` 与 `DOCKER` 四级链路。

| 所属表与链名称 | 执行阶段位置 | 核心职责与匹配逻辑 | 运维自定义干预规则 |
| --- | --- | --- | --- |
| nat / PREROUTING | 路由判决前 | 跳转至 DOCKER 链处理外部入站端口 DNAT | 不建议直接手工修改 DOCKER 链 |
| nat / POSTROUTING | 离开网卡前 | 对出网流量执行 MASQUERADE 与同机发卡转换 | 多网卡环境需核对出口源 IP 绑定 |
| filter / DOCKER-USER | FORWARD 首条 | 优先于 Docker 自动规则执行的用户自定义过滤 | 白名单或源 IP 限流应写在此链 |
| filter / DOCKER-ISOLATION | FORWARD 中段 | 阻断不同自定义网桥之间的三层跨网段路由 | 需要跨网桥互通时需显式加入同网桥 |

`DOCKER-USER` 链是官方预留的唯一推荐运维插槽，在 Docker 重启或新建容器时，该链中的手工防火墙规则不会被重置或覆盖。

通过以下命令可以导出当前宿主机中由 Docker 管理的完整 `nat` 与 `filter` 表规则，用于审计端口暴露范围与隔离状态。

```bash
# 查看 nat 表中与 DOCKER 及地址转换相关的全部链规则
iptables -t nat -L -n -v --line-numbers

# 查看 filter 表 FORWARD 链及隔离链的报文命中计数
iptables -t filter -L FORWARD -n -v
iptables -t filter -L DOCKER-ISOLATION-STAGE-1 -n -v
iptables -t filter -L DOCKER-USER -n -v

# 在 DOCKER-USER 链最前端插入限制外部 IP 访问容器 80 端口的示例
iptables -I DOCKER-USER -i ens33 ! -s 10.10.0.0/16 -p tcp --dport 80 -j DROP
```

需要注意的是，在 `DOCKER-USER` 链中规则匹配的是经过 `PREROUTING` 链 `DNAT` 改写之后的报文目标端口（即容器内部端口 `80`），而非宿主机暴露的映射端口（`8080`）。

## 五、连接跟踪表状态与数据包转发开销

无论是 `MASQUERADE` 还是 `DNAT` 规则，其高效运行都高度依赖 Linux 内核的 `nf_conntrack` 连接跟踪子系统。

### 5.1 连接跟踪状态机与表项结构

当一个新连接的 SYN 首包触发 NAT 规则时，内核会在内存哈希表中创建一个包含五元组（协议、源 IP、源端口、目的 IP、目的端口）及转换后地址的跟踪条目。

后续属于同一连接的数据包（`ESTABLISHED` 或 `RELATED` 状态）无需再次遍历庞大的 `nat` 规则链表，只需直接查询连接跟踪表即可完成地址重写。

高并发短连接场景下，大量处于 `TIME_WAIT` 或未及时释放的 UDP 会话会迅速占满 `nf_conntrack_max` 上限，导致内核直接丢弃新报文并抛出 `table full` 告警。

### 5.2 转发路径延迟与开销推导

理解 Bridge 模式与 Host 模式的性能差异，需要对单包经过虚拟网络栈的内核路径开销进行拆解，以下数值均为用于推导演示的假设输入参数，不代表特定硬件实测结果。

假设单核 CPU 处理一次协议栈常规收发路径基准耗时为 $T_{base} = 1.2\ \mu\text{s}$，经过一次 `veth pair` 跨命名空间切换与中断调度引入假设增量 $T_{veth} = 3.5\ \mu\text{s}$。

进一步假设一次 Linux Bridge FDB 查询与二层桥接转发耗时为 $T_{br} = 1.8\ \mu\text{s}$，完整执行一次 Netfilter `conntrack` 状态查询与 NAT 地址重写耗时为 $T_{nat} = 2.4\ \mu\text{s}$。

基于上述假设输入，容器经 Bridge 出站的单向额外路径开销可按线性叠加模型近似推导：$T_{extra} = T_{veth} + T_{br} + T_{nat} = 7.7\ \mu\text{s}$。

以下 Python 脚本基于上述假设输入参数，演示不同并发连接数下的内存占用估算与单包路径延迟拆解计算。

```python
def estimate_bridge_overhead(
    conns_per_sec: int,
    avg_hold_sec: float,
    t_veth_us: float = 3.5,
    t_bridge_us: float = 1.8,
    t_nat_us: float = 2.4,
    entry_bytes: int = 320,
) -> dict:
    # 以下计算均采用假设输入参数，仅作模型推导演示
    extra_latency_us = round(t_veth_us + t_bridge_us + t_nat_us, 2)
    active_conntrack = int(conns_per_sec * avg_hold_sec)
    mem_mb = round((active_conntrack * entry_bytes) / (1024 * 1024), 2)
    return {
        "extra_latency_us": extra_latency_us,
        "estimated_conntrack_entries": active_conntrack,
        "estimated_conntrack_mem_mb": mem_mb,
    }

# 假设输入：每秒新建 12,000 条短连接，平均驻留 60 秒
demo_result = estimate_bridge_overhead(12000, 60.0)
print(demo_result)
```

按照该假设模型计算，当每秒新建 `12,000` 条连接且连接跟踪平均驻留 `60` 秒时，活跃跟踪表项将达到 `720,000` 条，仅跟踪表本身约消耗 `219.73 MB` 内核不可换出内存。

若宿主机默认 `nf_conntrack_max` 为 `65,536` 或 `262,144`，在到达该假设并发规模前便会触发连接丢包。

```text
[假设路径耗时拆解模型（单位：微秒 / 单向报文）]
容器 eth0 发送队列        --> 基准协议栈处理: 1.2 us (假设值)
veth pair 跨空间调度      --> 队列重投递开销: 3.5 us (假设值)
Linux Bridge FDB 查表     --> 二层交换开销  : 1.8 us (假设值)
Netfilter + NAT 重写      --> 规则与哈希查找: 2.4 us (假设值)
宿主机物理网卡驱动发出    --> 总计额外增量  : 7.7 us (相对Host模式)
```

在超高吞吐量或极低延迟敏感型组件（如高频网关、内存缓存节点）的架构评估中，应结合该增量路径成本决定是否切换至 `host` 网络或采用旁路方案。

## 六、发卡回环与内嵌域名解析工作流

除常规出站与入站流量外，宿主机本机进程访问容器暴露端口、或容器通过宿主机外部 IP 反向访问同网桥容器，会触发发卡回环（Hairpin NAT）与代理转发的特殊机制。

### 6.1 发卡回环与用户态代理差异

当容器 A 尝试通过宿主机物理 IP 加映射端口访问同宿主机上的容器 B 时，报文经过网桥进入宿主机 `PREROUTING` 链完成 `DNAT` 后，路由系统发现出口接口仍然是源网桥本身。

默认情况下 Linux 网桥禁止从同一端口收到的帧再从原端口发出（防止环路），因此必须为 `veth` 端口开启 `hairpin_mode=1` 才能允许数据包原路折返。

若未开启发卡模式或旧版本内核存在限制，Docker 会启动 `docker-proxy` 用户态守护进程监听宿主机对应端口，接收请求后再通过 socket 转发至容器。

| 对比维度 | 内核 Hairpin NAT 模式 | docker-proxy 用户态代理模式 |
| --- | --- | --- |
| 数据拷贝次数 | 全程内核态转发，零用户态拷贝 | 需经过用户态缓冲区两次上下文拷贝 |
| 源 IP 保留能力 | 默认配合 MASQUERADE 改写为网桥 IP | 源 IP 会丢失并替换为网桥网关地址 |
| 资源与端口占用 | 无额外进程，不占用大量文件描述符 | 每个映射端口派生独立进程或协程 |
| 异常排查复杂度 | 依赖 iptables 计数与 tcpdump 追踪 | 易与宿主机进程端口冲突产生假成功 |

在现代 Linux 发行版上，内核早已完善支持 Hairpin NAT 与 `route_localnet`，因此生产环境通常建议关闭冗余的用户态代理以降低内存与 CPU 消耗。

```json
{
  "userland-proxy": false,
  "bip": "172.26.0.1/16",
  "mtu": 1450,
  "live-restore": true,
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
```

修改 `/etc/docker/daemon.json` 将 `"userland-proxy"` 设为 `false` 并重载配置后，新建的端口映射将完全依赖内核 `nat` 表完成转发，消除多端口场景下大量 `docker-proxy` 进程带来的管理负担。

### 6.2 内嵌域名解析器拦截流程

在自定义网桥中，容器内部 `/etc/resolv.conf` 的域名服务器会被固定配置为 `nameserver 127.0.0.11`。

当容器发起 DNS 查询请求时，UDP 或 TCP `53` 端口报文甚至不会离开容器的 `Network Namespace`，而是直接在容器命名空间内部的 `DOCKER_OUTPUT` 链被 `DNAT` 重定向至 Docker 守护进程绑定的随机高端口。

Docker 内嵌解析器首先检查请求域名是否为同一自定义网桥中的容器名称或服务别名；若命中则直接返回对应容器的局域网 IP；若未命中，则由守护进程代为转发至宿主机配置的外部上游 DNS 服务器。

## 七、容器网络连通性抓包与故障诊断

当容器出现连接超时、间歇性复位（RST）或偶发首包阻塞时，单靠容器内部日志难以定位丢包发生的具体阶段，必须采用沿路径分段抓包的方式锁定故障节点。

### 7.1 分段抓包定位丢包位置

遵循数据包流向，抓包验证应当沿着“容器 `eth0` → 宿主机对应 `veth` → 网桥 `docker0`/`br-*` → 宿主机物理网卡”四个观测点逐段比对。

为了在不侵入业务主镜像的前提下完成全链路抓包与网络核查，可以构建专用的轻量网络诊断工具镜像，通过 `--net=container:<目标容器>` 共享网络命名空间进入内部观测。

```dockerfile
FROM alpine:3.20

RUN apk add --no-cache \
    tcpdump \
    iproute2 \
    iptables \
    bind-tools \
    curl \
    conntrack-tools

ENTRYPOINT ["sh"]
```

利用该诊断镜像挂载至目标容器命名空间后，分别在容器侧 `eth0` 与宿主机对应 `veth`、物理网卡同时抓取同一端口的 SYN 报文，即可快速识别报文究竟是在二层网桥丢弃还是在 `FORWARD` 链被规则拦截。

在多节点与自动化巡检场景中，可将抓包统计与连接跟踪状态定期落库，以下 SQL 语句演示了如何建立表结构并查询丢包异常率较高的宿主机网桥记录。

```sql
CREATE TABLE IF NOT EXISTS bridge_diag_snapshots (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    host_ip VARCHAR(45) NOT NULL,
    bridge_name VARCHAR(32) NOT NULL,
    conntrack_used INT NOT NULL,
    conntrack_max INT NOT NULL,
    drop_packets BIGINT NOT NULL,
    captured_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

SELECT
    host_ip,
    bridge_name,
    ROUND(conntrack_used * 100.0 / NULLIF(conntrack_max, 0), 2) AS usage_pct,
    drop_packets
FROM bridge_diag_snapshots
WHERE conntrack_used * 1.0 / NULLIF(conntrack_max, 0) > 0.80
   OR drop_packets > 0
ORDER BY usage_pct DESC, captured_at DESC
LIMIT 20;
```

通过定期采集 `conntrack` 水位与 `ip -s link` 丢包计数并执行阈值过滤，能够在连接跟踪表彻底耗尽之前提前触发扩容或超时参数调优。

### 7.2 常见网桥故障原因与处理

在长期运行与复杂网络插件共存的宿主机环境中，防火墙服务重载或内核参数偏移是导致 Docker Bridge 网络突然中断的高频诱因。

| 故障现象 | 典型底层根因 | 诊断验证命令 | 推荐修复与预防措施 |
| --- | --- | --- | --- |
| 容器完全无法出网但宿主机正常 | net.ipv4.ip_forward 被重置为 0 | sysctl net.ipv4.ip_forward | 写入 /etc/sysctl.d 持久化开启转发 |
| 重启 firewalld 后端口映射全部失效 | 防火墙重载清空了 Docker 动态写入的链 | iptables -t nat -L DOCKER -n | 变更防火墙规则后平滑 reload Docker 服务 |
| 大包传输卡死但 ping 小包正常 | 宿主机底层链路 MTU 小于容器默认 1500 | ip link show dev docker0 | 在 daemon.json 或网桥配置统一下调 MTU |
| 高并发下随机出现 SYN 超时无响应 | nf_conntrack 连接跟踪表溢出丢包 | conntrack -C; sysctl net.netfilter.nf_conntrack_max | 调大表容量上限并缩短 TIME_WAIT 超时时间 |

尤其需要注意的是，当运维脚本执行 `systemctl restart firewalld` 或 `iptables-restore` 全量刷写防火墙配置时，Docker 此前注入的 `DOCKER` 与 `POSTROUTING` 规则会被清空，必须随即执行 `systemctl reload docker` 重建规则链。

## 八、技术要点总结与上线检查清单

Docker Bridge 网络看似对应用透明，实则由命名空间隔离、`veth pair` 镜像投递、Linux Bridge 二层交换以及 Netfilter 多表规则链严密串联而成。

### 8.1 核心机制与架构选型要点

- **隔离与互通边界**：同自定义网桥内通过二层 FDB 实现直连转发并享受 `127.0.0.11` 自动域名解析，跨自定义网桥流量则默认在 `DOCKER-ISOLATION` 链阻断。
- **规则与性能权衡**：出站 `MASQUERADE` 与入站 `DNAT` 均依赖内核连接跟踪状态表；对于极致低延迟或超高并发连接节点，需充分评估 `veth` 与 Netfilter 引入的路径增量开销。
- **规则安全持久化**：任何自定义放行或限流规则均应注入 `filter` 表的 `DOCKER-USER` 链，严禁直接修改自动生成的 `DOCKER` 链。

### 8.2 生产环境上线检查清单

1. 确认宿主机内核参数 `net.ipv4.ip_forward = 1` 已写入 `/etc/sysctl.d/` 持久化配置，避免系统重启后容器出网中断。
2. 核对 `/etc/docker/daemon.json` 中的 `bip` 与自定义网桥 `subnet` 规划，确保不与宿主机物理网卡网段、办公内网或云上 VPC 网段发生路由重叠。
3. 检查宿主机底层物理链路及叠加网络（如 VXLAN/WireGuard）的可用 MTU 值，统一调低 Docker 网桥 MTU 防止大报文分片丢包。
4. 评估业务峰值并发连接数，结合 `nf_conntrack_max` 与 `nf_conntrack_buckets` 比例（推荐 4:1）提前扩充内核连接跟踪表容量并监控使用率。
5. 若内核版本支持完整发卡回环，建议在 `daemon.json` 中显式设置 `"userland-proxy": false`，减少无谓的进程开销与源地址伪装干扰。
6. 确认宿主机不存在未经协调的防火墙全量刷新定时任务，并在 `firewalld` 或 `nftables` 重载钩子中联动检查 `DOCKER` 链完整性。
