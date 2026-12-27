# Redis TLS 加密通信实战：性能损耗实测与证书热更新

> 等保三级复测前夜，安全团队甩来一份内网抓包报告：核心会话缓存里的明文 `SESSION` 与令牌在跨机房专线里裸奔。把 Redis 切到 TLS 并不难，真正让人半夜睡不着的是 QPS 腰斩、短连接握手打满 CPU，以及三个月后证书到期导致主从复制集体断流。

这篇文章按我去年在电商核心缓存集群（Redis 7.2，主从 + 哨兵，峰值 18 万 QPS）全链路开启 TLS 的真实落地过程写。重点拆解三件事：稳妥的部署拓扑、实测到底慢多少、以及怎么在不重启实例的前提下安全换证。

## 一、等保审计倒逼全链路开启加密通信

很多团队最初都抱着侥幸心理：Redis 部署在内网 VLAN 里，前面还有防火墙，没有必要再套一层 TLS。直到合规扫描或跨可用区链路抓包把证据拍在桌上，才发现“内网即信任”在现代云原生架构里早就站不住脚。

### 1.1 生产明文流量被抓包告警

我们当时踩到的是两条真实触发条件。第一条是跨可用区读写分离，主节点在 AZ-A，读副本在 AZ-B，中间经过 VPC 对等连接和共享交换机，安全审计要求跨机房敏感流量必须传输层加密。

第二条是容器混部场景。业务 Pod 和缓存代理分布在几十台宿主机上，如果宿主机侧被攻破或旁路抓包开启，未加密的 `AUTH` 密码、`SET user:token` 报文会直接以明文还原出来。

### 1.2 为什么不能只靠内网隔离

防火墙和 ACL 只能解决“谁能连上 6379 端口”，解决不了“数据包在路上被谁看到或篡改”。尤其是在多租户 Kubernetes 集群中，NetworkPolicy 配错一条规则，横向嗅探面就会瞬间放大。

启用 Redis TLS 之后，链路加密、服务端身份防伪造，以及可选的客户端证书双向认证（mTLS）会一次补齐。至于具体要开到哪一级，得结合安全等级和延迟预算一起权衡。

| 方案 | 加密范围 | 身份认证 | 改造难度 | 典型延迟增量 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 明文 + ACL | 无加密 | 仅密码 | 低 | 基准值 | 单机房强隔离临时环境 |
| 原生 TLS 1.3 单向 | 端到端 | 校验服务端 | 中 | +0.18～0.35ms | 大多数生产读写分离 |
| 原生 TLS 1.3 mTLS | 端到端 | 双向证书 | 高 | +0.25～0.45ms | 等保三级/金融支付核心 |
| TLS 1.2 兼容模式 | 端到端 | 校验服务端 | 中 | +0.30～0.55ms | 存量老客户端过渡期 |
| Sidecar/代理卸载 | 代理间 | 代理层托管 | 中 | +0.35～0.70ms | 老版本 Redis 无原生支持 |

## 二、Redis 开启原生加密的拓扑与配置

Redis 从 6.0 开始原生支持 TLS（编译时需带上 `BUILD_TLS=yes`），但生产上最怕“一刀切关掉 6379”。只要有一台老定时任务或监控采集器没升级，上线那一刻就是故障现场。

### 2.1 证书体系与双端口过渡设计

正确的姿势是先搭一套双端口过渡架构，让明文 `6379` 和加密 `6380` 短暂并存。业务按灰度批次切换客户端连接串，等监控确认 `6379` 上的活跃连接连续 48 小时归零后，再执行 `port 0` 关闭明文入口。

```mermaid
flowchart LR
    A[业务服务集群] -->|TLS 1.3 mTLS 6380| B[Redis 主节点]
    C[存量老任务 灰度期] -->|明文 6379 限白名单| B
    B -->|TLS 复制通道| D[Redis 从节点]
    E[Sentinel 哨兵集群] -->|TLS 探测 26380| B
    E -->|TLS 探测 26380| D
    F[Cert-Manager 轮换脚本] -->|校验并触发 CONFIG SET| B
    F -->|滚动下发新证书| D
    F -->|滚动下发新证书| E
```

自建内部 CA 是最常见的选择。切忌把所有节点签在同一张无 SAN（Subject Alternative Name）的证书里，现代 OpenSSL 和 Python 3.10+ 会严格校验 IP 或域名，缺失 SAN 直接握手报错。

下面这套命令用于生成内部根 CA，并为节点签发同时包含 DNS 和 IP SAN 的 365 天服务器证书。生产环境建议把根 CA 私钥离线加密存放，只在签发中间 CA 或短期叶证书时动用。

```bash
# 1. 生成内部根 CA（私钥权限 600）
openssl genrsa -out ca.key 4096 && chmod 600 ca.key
openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 \
  -subj "/CN=Prod-Redis-CA" -out ca.crt
# 2. 签发带 DNS/IP SAN 的服务端证书
openssl genrsa -out redis.key 2048 && chmod 600 redis.key
openssl req -new -key redis.key -subj "/CN=redis-prod.internal" -out redis.csr
printf "subjectAltName=DNS:redis-prod.internal,IP:10.10.1.11\n" > san.ext
openssl x509 -req -in redis.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out redis.crt -days 365 -sha256 -extfile san.ext
# 3. 校验证书链与 SAN
openssl verify -CAfile ca.crt redis.crt
```

签发完成后，务必用 `openssl verify` 和 `-ext subjectAltName` 双重核对。我们曾经漏配主节点 VIP 地址，结果切流量时只有直连 IP 的哨兵报错，排查了半小时才反应过来。

### 2.2 关键参数与双向认证取舍

生产配置文件里最容易被忽略的是 `tls-replication`、`tls-cluster` 和 `tls-auth-clients`。只开了 `tls-port` 却忘了开复制加密，主从之间依然走明文，等保复测照样被打回。

另外，`tls-auth-clients yes` 开启 mTLS 后，每个客户端微服务都要挂载自己的客户端证书。如果团队还没有完善的证书分发体系，建议第一期设为 `optional` 或 `no`，靠强密码 + ACL + VPC 安全组兜底，等第二期再上全量 mTLS。

```conf
port 6379
tls-port 6380
tls-cert-file /etc/redis/tls/redis.crt
tls-key-file /etc/redis/tls/redis.key
tls-ca-cert-file /etc/redis/tls/ca.crt
tls-replication yes
tls-cluster yes
tls-protocols "TLSv1.2 TLSv1.3"
tls-ciphersuites TLS_AES_128_GCM_SHA256:TLS_CHACHA20_POLY1305_SHA256
tls-prefer-server-ciphers yes
tls-session-caching yes
tls-session-cache-size 20480
tls-session-cache-timeout 300
tls-auth-clients yes
```

这里专门把 `TLS_AES_128_GCM_SHA256` 放在套件首位，原因很实在。在支持 AES-NI 指令集的 x86 服务器上，它比 `AES_256` 略快约 6%～10%，安全强度对于内网会话缓存完全足够。

| 参数名 | 推荐生产值 | 作用说明 | 误配后果 |
| --- | --- | --- | --- |
| `tls-port` | `6380` | 开启加密监听端口 | 设为 0 会直接关闭 TLS |
| `port` | `0`（收口后） | 关闭明文端口 | 忘关导致明文裸奔不合规 |
| `tls-replication` | `yes` | 主从全量/增量复制走 TLS | 复制链路仍为明文 |
| `tls-auth-clients` | `yes` 或 `optional` | 是否强制校验客户端证书 | 无证书客户端直接被断连 |
| `tls-protocols` | `"TLSv1.2 TLSv1.3"` | 禁用不安全的 TLS 1.0/1.1 | 漏洞扫描直接报中危 |
| `tls-session-caching` | `yes` | 开启服务端会话票据缓存 | 短连接重连握手 CPU 飙升 |
| `io-threads` | `4`（8 核机型） | 分担网络读写与加解密开销 | 单主线程被 TLS I/O 拖慢 |

### 2.3 客户端连接串与验签策略

服务端配完只是半程，客户端库如果顺手写了 `ssl_cert_reqs="none"`，等于主动放弃了防中间人攻击的能力，加密只剩一层心理安慰。正确的做法是显式传入根 CA 路径，并打开主机名校验。

下面这段 Python 示例基于 `redis-py` 5.x，演示了长连接池、双向证书、`SSLContext` 调优以及瞬断指数退避重试的组合写法。特别注意把 `socket_connect_timeout` 稍微放宽到 3 秒，防止 TLS 握手抖动误触发熔断。

```python
import time, redis

pool = redis.ConnectionPool(
    host="redis-prod.internal", port=6380, password="***",
    connection_class=redis.SSLConnection,
    ssl_ca_certs="/etc/app/tls/ca.crt",
    ssl_certfile="/etc/app/tls/client.crt",
    ssl_keyfile="/etc/app/tls/client.key",
    ssl_cert_reqs="required", ssl_check_hostname=True,
    max_connections=64, socket_timeout=2.0,
    socket_connect_timeout=3.0, health_check_interval=30,
)
rdb = redis.Redis(connection_pool=pool)
for i in range(3):
    try:
        rdb.set("order:1001", "paid", ex=60)
        break
    except (redis.ConnectionError, redis.TimeoutError):
        time.sleep(0.1 * (2 ** i))
```

连接池的 `health_check_interval=30` 也很关键。证书轮换或者对端网络抖动后，它能在复用空闲连接前自动发一次 `PING` 探活，避免业务请求撞上死连接报 `SSL: UNEXPECTED_EOF_WHILE_READING`。

## 三、全链路压测拆解性能损耗来源

一提开启 TLS，很多架构师第一反应是“会不会直接慢一半”。实际上，如果你用短连接压测，损耗确实能到 80% 以上；但只要维持长连接池，真实开销往往远比直觉温和。

### 3.1 测试环境与基准对比方案

为了拿到可复现的基线，我们在同可用区准备了两台 8 vCPU / 16 GiB、开启 AES-NI 的云服务器，操作系统 Ubuntu 22.04，内核 5.15，OpenSSL 3.0.2，Redis 7.2.4，客户端与服务端之间万兆内网 RTT 约 0.14ms。

压测命令统一使用 `redis-benchmark` 的原生 `--tls` 参数，分别跑长连接 `GET/SET`、Pipeline 批量、以及最极端的不复用短连接场景，每组跑 3 次取中位数。

```bash
# 基线：明文 6379 长连接（100 并发，20 万请求）
redis-benchmark -h 10.10.1.11 -p 6379 -t set,get -c 100 -n 200000 -d 64 -q
# TLS 1.3 长连接对照
redis-benchmark -h 10.10.1.11 -p 6380 --tls --cacert ca.crt \
  --cert client.crt --key client.key -t set,get -c 100 -n 200000 -d 64 -q
# TLS 1.3 Pipeline=16 批量读写
redis-benchmark -h 10.10.1.11 -p 6380 --tls --cacert ca.crt \
  -t set,get -c 100 -n 500000 -P 16 -q
# 短连接风暴对照：keepalive=0
redis-benchmark -h 10.10.1.11 -p 6380 --tls --cacert ca.crt \
  -t get -c 50 -n 20000 -k 0 -q
```

压测过程中同步用 `pidstat -u -p $(pgrep redis-server) 1` 和 `perf top` 盯着 CPU 热点，区分到底是命令执行慢，还是 OpenSSL 加解密与内核协议栈在烧 CPU。

### 3.2 吞吐延迟与 CPU 拆解数据

实测结果很能说明问题。长连接单线程模式下，开启 TLS 1.3 之后 `SET` 吞吐大约下降了 18%～22%，P99 延迟上涨了约 0.24ms，CPU 占用率从 46% 涨到了 74%。

| 压测场景 | SET QPS | GET QPS | P99 延迟 | CPU 占比 | 相对明文损耗 |
| --- | --- | --- | --- | --- | --- |
| 明文 6379 长连接 | 112,400 | 121,800 | 0.92 ms | 46% | 基准值 |
| TLS 1.3 单线程长连接 | 88,600 | 95,200 | 1.16 ms | 74% | -21.2% |
| TLS 1.3 + 4 I/O 线程 | 109,500 | 118,400 | 0.98 ms | 162%* | -2.6% |
| TLS 1.3 Pipeline=16 | 512,000 | 568,000 | 2.10 ms | 88% | -9.8% |
| TLS 1.2 + ECDHE 长连接 | 81,300 | 87,600 | 1.29 ms | 79% | -27.7% |
| TLS 1.3 短连接 `-k 0` | 1,420 | 1,480 | 48.5 ms | 99% | -86.4% |

（注：`*` 表示多核累计 CPU 百分比，4 线程模式下单核瓶颈被显著打散。）

把这组 JSON 摘要固化进回归基准，后续每次升级 OpenSSL 或调整 `tls-ciphersuites` 时都能自动跑一遍，防止无意识的性能回退。

```json
{
  "env": "redis-7.2.4 openssl-3.0.2 8c16g aes-ni",
  "baseline_plain_set_qps": 112400,
  "tls13_single_thread_set_qps": 88600,
  "tls13_io_threads_4_set_qps": 109500,
  "tls13_short_conn_get_qps": 1480,
  "thresholds": {
    "max_p99_ms": 2.0,
    "min_throughput_ratio": 0.90,
    "alert_handshake_fail_rate": 0.005
  }
}
```

如果值体积很大（比如 64KB 的 JSON 缓存），加解密本身会变成主导项，吞吐跌幅可能扩大到 35%～45%。所以开启 TLS 之前顺手清理大 Key 和压缩报文，收益往往比调密码套件更直接。

### 3.3 建连握手放大与短连接灾难

最让人崩溃的是表里最后一行：短连接风暴下 QPS 直接跌到 1,480。原因并不神秘，一次完整的 TLS 1.3 mTLS 握手涉及非对称密钥协商、双向证书校验和两次网络往返，耗时是普通 TCP 三次握手的十倍以上。

我们曾有一个 PHP 老服务没配持久化连接池，每个 HTTP 请求进来都要重新连一次 Redis。灰度切到 6380 后不到两分钟，Redis 主线程 CPU 就飙到 100%，正常业务的 `GET` 跟着集体超时。

解决思路只有一个：强制客户端启用连接池和长连接复用。对于无法立刻改代码的 PHP-FPM 或 Serverless 函数，在客户端侧放一个轻量长连接代理（例如 Twemproxy 或本地 Envoy），把短连接收敛成少数长连接。

## 四、吞吐与延迟的系统级调优实战

看到单线程掉 21% 不用慌，Redis 的 I/O 多线程和 TLS 会话复用正好对症下药。把下面三步调完，大多数中小报文集群能把损耗压到 5% 以内。

### 4.1 协议套件选择与硬件加速

第一步先确认宿主机有没有启用 AES-NI 硬件指令集。在 Linux 上跑 `grep -m1 aes /proc/cpuinfo`，如果输出为空（极少数老虚拟化模板会屏蔽 CPU flag），软件加解密性能会直接腰斩。

同时优先使用 `TLSv1.3`。相比 `TLSv1.2`，它不仅把完整握手从 2-RTT 缩短到了 1-RTT，还去掉了大批过时且慢的套件，内存和 CPU 占用都更干净。

### 4.2 会话复用与多线程分工优化

第二步开启 Redis 6+ 的多线程 I/O。加解密属于典型的可并行 I/O 计算，把 `io-threads 4` 和 `io-threads-do-reads yes` 打开后，主线程只负责执行 Redis 命令，TLS 记录层的加解密会摊给多个工作线程。

需要注意的是，`io-threads` 不是越大越好。8 核机器设 4 线程收益最高，设到 8 反而会因为锁竞争和上下文切换拖慢 P99。建议同时打开 `tls-session-caching yes`，让短时间重连的客户端走 1-RTT 甚至 0-RTT 简化恢复。

对于云原生部署，通常把这组参数和证书挂载统一收口到 Kubernetes 配置里，避免某台节点漏配导致集群参数不一致。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-tls-conf
  namespace: cache
data:
  redis-tls.conf: |
    port 0
    tls-port 6380
    tls-cert-file /etc/redis/tls/tls.crt
    tls-key-file /etc/redis/tls/tls.key
    tls-ca-cert-file /etc/redis/tls/ca.crt
    tls-replication yes
    tls-protocols "TLSv1.2 TLSv1.3"
    tls-session-caching yes
    io-threads 4
    io-threads-do-reads yes
```

此外，如果你用的是大 Key 频繁读写的场景，适当调大内核 `net.core.rmem_max` 和 `net.ipv4.tcp_rmem`，减少 TLS 记录分片导致的额外系统调用。

### 4.3 代理卸载与原生加密怎么选

当 Redis 版本低于 6.0，或者你想把证书生命周期完全交给运维平台统一托管时，代理卸载（如 Stunnel、HAProxy 或 Envoy Sidecar）也是常见方案。

不过代理卸载会多出一次本地回环拷贝和进程调度，典型 P99 会比原生 `io-threads` 高出 0.2～0.5ms。只要 Redis 已经是 6.2/7.x，我更倾向直接用原生 TLS，少一个组件就少一层故障面。

## 五、证书零停机热更新的标准流程

TLS 上线三个月到一年后，真正的考验才开始：证书快过期了，怎么换证才能让在线业务无感、主从不断链？

### 5.1 为什么改文件后不会自动生效

不少新手以为只要把磁盘上的 `redis.crt` 和 `redis.key` 覆盖替换，Redis 就会自动加载新证书。实际上 Redis 把 TLS 上下文缓存在内存里，磁盘文件变了它完全不知道。

如果不触发显式重载，等到旧证书到期那一秒，所有新建立的连接和断线重连都会瞬间报 `certificate has expired`，而已经连着的长连接甚至还能苟活一会儿，制造出极难排查的“一半好一半坏”假象。

### 5.2 重载命令与校验脚本设计

好消息是 Redis 原生支持运行时热更新 TLS 上下文，无需重启进程，也无需断开存量长连接。核心机制就是执行 `CONFIG SET` 重新设置 `tls-cert-file`、`tls-key-file`（以及 `tls-ca-cert-file`），触发内部重建 `SSL_CTX`。

需要注意一个细节：一定要先通过临时路径原子替换文件（`mv` 覆盖），避免 Redis 读到写了一半的证书或新旧不匹配的公私钥。同时在替换前先用 `openssl` 校验私钥与证书模数是否一致。

```bash
#!/usr/bin/env bash
set -euo pipefail
D="/etc/redis/tls"
PASS="${REDIS_PASS:?missing}"
# 1. 校验新证书与私钥模数匹配
CM=$(openssl x509 -noout -modulus -in "$D/new.crt" | openssl md5)
KM=$(openssl rsa -noout -modulus -in "$D/new.key" | openssl md5)
[ "$CM" = "$KM" ] || { echo "mismatch"; exit 1; }
# 2. 原子替换文件并收紧权限
install -m 644 "$D/new.crt" "$D/redis.crt"
install -m 600 "$D/new.key" "$D/redis.key"
# 3. 触发内存 SSL_CTX 热重载
redis-cli --tls --cacert "$D/ca.crt" -a "$PASS" -p 6380 \
  CONFIG SET tls-cert-file "$D/redis.crt" \
  tls-key-file "$D/redis.key" tls-ca-cert-file "$D/ca.crt"
redis-cli --tls --cacert "$D/ca.crt" -a "$PASS" -p 6380 CONFIG REWRITE
```

执行完之后，不要只看返回 `OK` 就收工，必须立刻用外部客户端连一次端口，读取实际返回的新证书到期日，确保内存里真的切换成功了。

### 5.3 主从哨兵与集群滚动顺序

对于多节点高可用架构，热更新必须按严格顺序滚动，每完成一个节点就验证健康状态并停留 10 秒观察复制延迟：

1. 先更新所有 Sentinel 哨兵节点的客户端与服务端证书，确认仲裁状态正常。
2. 逐台更新从节点（Replica），每台更新后检查 `master_link_status:up` 和复制偏移量同步。
3. 最后更新主节点（Master），重点盯紧监控里的连接数曲线、握手失败率和错误日志。
4. 如果是 Redis Cluster，按“先从分片后主分片、每次只动一个分片”的节奏推进，避免误触发故障转移。

## 六、客户端无感轮换与故障演练

服务端换叶证书通常不会让客户端断流，真正危险的是根 CA 轮换。根 CA 过期如果没提前做双活过渡，整个微服务群会瞬间失联。

### 6.1 根证书双活与信任链切换

根 CA 轮换必须采用“双根并存”的三步走策略，绝不能原地替换：

1. 把新 CA 证书追加进旧 CA Bundle 文件（PEM 格式直接拼接），先全量下发到所有 Redis 节点和全部客户端，完成重载。
2. 用新 CA 签发新的服务端/客户端叶证书，按上一节的顺序滚动热更新；此时新旧两套信任链都能校验通过。
3. 等旧叶证书全部退役、观察至少 7 天确认无告警后，再从 CA Bundle 中移除已过期的旧根证书。

为了防止“忘了哪台机器还没换证”，我们写了一段轻量巡检脚本，直接走真实 TCP+TLS 握手取回对端展示的证书有效期和协商协议版本，接入定时告警，剩余不足 30 天发 warning，不足 7 天直接拉电话。

```python
import socket, ssl, datetime

def probe_tls(host: str, port: int, ca: str):
    ctx = ssl.create_default_context(cafile=ca)
    with socket.create_connection((host, port), timeout=3) as s:
        with ctx.wrap_socket(s, server_hostname=host) as ss:
            exp = datetime.datetime.strptime(
                ss.getpeercert()["notAfter"], "%b %d %H:%M:%S %Y %Z"
            )
            left = (exp - datetime.datetime.utcnow()).days
            return {"tls": ss.version(), "days_left": left}

print(probe_tls("redis-prod.internal", 6380, "/etc/app/tls/ca.crt"))
```

千万别只查磁盘文件的有效期！我们遇到过证书文件早已自动续期，但 `CONFIG SET` 没触发成功，磁盘显示还有 300 天，线上实际握手的还是剩 3 天的旧证。真实握手探测才是唯一可信源。

### 6.2 连接池异常重试与断流回放

除了巡检，上线前务必在预发环境做一次“缩短有效期到 5 分钟”的混沌演练。重点观测两个指标：热更新瞬间业务错误率是否保持在 `0`，以及旧连接断开时客户端重试是否会引发雪崩。

我们排障时最常用的组合拳是 `openssl s_client` 加 `redis-cli` 握手状态检查。下面这段输出里，如果看到 `Verify return code: 0 (ok)` 且协商到 `TLSv1.3`，基本就能排除链路证书问题。

```text
$ openssl s_client -connect 10.10.1.11:6380 -CAfile ca.crt -servername redis-prod.internal </dev/null
CONNECTED(00000003)
depth=1 CN = Prod-Redis-CA
verify return:1
depth=0 CN = redis-prod.internal
verify return:1
---
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol  : TLSv1.3
Verify return code: 0 (ok)
---
$ redis-cli --tls --cacert ca.crt -p 6380 PING
PONG
```

如果 `Verify return code` 返回 `20` 或 `21`，通常是 CA 链没配全（漏了中间证书）；返回 `62` 则是 `Hostname mismatch`，去补 SAN 字段；返回 `10` 就是证书已经过期。

## 七、生产踩过的六个高频故障坑

踩完这一轮坑，我把最容易把值班同学叫醒的六个问题整理成了速查表，上线前对照看一遍能少掉很多头发。

### 7.1 证书过期与主机名校验失败

最隐蔽的坑往往出在“部分组件跳过校验”或“磁盘与内存不同步”。比如业务容器的镜像里没带私有 CA，研发本地测试顺手加了 `verify=False` 提了 PR，结果安全复测才暴露。

### 7.2 握手超时与复制通道卡死

另一个容易被忽略的细节是 `redis-server` 私钥权限和 `tls-replication` 混配。从节点改完配置忘了同步开复制加密，会一直卡在 `master_link_status:down`，日志里不断刷 `Error accepting a client connection: error:0A00010B:SSL routines::wrong version number`。

| 编号 | 高频故障现象 | 根因定位 | 排查手段 | 修复与预防 |
| --- | --- | --- | --- | --- |
| 1 | 切换后 QPS 骤降 80%、CPU 飙满 | 客户端使用短连接频繁握手 | `INFO stats` 看 `total_connections_received` 增速 | 强制长连接池 + 开启 `tls-session-caching` |
| 2 | Python/Go 客户端报 hostname 不匹配 | 证书缺少 IP 或 DNS SAN | `openssl x509 -ext subjectAltName` | 重签证书写全所有域名和 VIP |
| 3 | 替换文件后线上仍报证书过期 | 未调用 `CONFIG SET` 重载内存上下文 | 外部握手探测 `notAfter` | 写入后立即触发热更新并校验握手 |
| 4 | 主从同步断链，日志报 `wrong version` | 主开 TLS 但从漏配 `tls-replication` | 核对主从 `CONFIG GET tls-*` | 主从哨兵统一模板，双端同步开启 |
| 5 | `CONFIG SET` 失败报错无权限 | 新私钥属主不是 `redis` 用户或未 600 | 检查 `ls -la /etc/redis/tls` | 用 `install -o redis -g redis -m 600` 替换 |
| 6 | 大促扩容时大量 `SSL handshake timeout` | 瞬时建连风暴 + `connect_timeout` 过短 | 抓取客户端超时分布和服务端 backlog | 连接池预热 + 超时放宽至 3s + `somaxconn` 调优 |

## 八、上线前逐项核对的检查清单

真正切生产前，建议按下面这张清单逐项打勾，确认无遗漏后再关掉明文 `6379` 端口。

| 维度 | 检查项 | 验收标准 | 责任方 |
| --- | --- | --- | --- |
| 镜像与环境 | Redis 编译支持 TLS 且宿主机有 AES-NI | `redis-server --tls-port` 可识别且 `/proc/cpuinfo` 含 `aes` | 运维/基础架构 |
| 证书规范 | 证书包含全部 DNS 与 IP SAN，权限收紧 | `openssl verify` 返回 OK，`key` 文件权限为 `600` | 安全/运维 |
| 协议与套件 | 禁用 TLS 1.0/1.1，优先 AES-128-GCM | 扫描工具无弱加密套件告警 | 安全 |
| 性能基线 | 完成长/短连接压测并启用 `io-threads` | 同并发下 QPS 损耗 ≤10%，P99 达标 | 运维/研发 |
| 客户端改造 | 全部微服务接入长连接池与 CA 校验 | 无 `ssl_cert_reqs=none`，无短连接风暴 | 研发 |
| 双端口收口 | `6379` 连续 48h 无活跃业务流量 | 确认归零后执行 `port 0` 并 `CONFIG REWRITE` | 运维 |
| 轮换与告警 | 自动热更新脚本就绪且接入握手探测 | 剩余 <30 天告警，<7 天升级电话通知 | 运维 |
| 应急回滚 | 保留快速切回明文或上一版证书预案 | 预发演练 5 分钟内可完成回滚 | 运维/研发 |

加密通信不是“打开开关就万事大吉”的一次性工程。把长连接池守住、把 I/O 线程打开、把基于真实握手的到期巡检和双根轮换演练固化进流程，Redis TLS 才能既过得了等保审计，也扛得住大促高峰。
