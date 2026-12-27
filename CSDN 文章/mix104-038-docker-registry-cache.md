# Docker 私有镜像加速与缓存代理实战：Pull Through Cache 搭建

> 去年早高峰发版，80 台 K8s 节点同时拉取 `node:20-alpine` 和 `nginx:1.25`。3 分钟内出口带宽被打满，Docker Hub 弹出 `429 Too Many Requests`，整个发版卡死近 40 分钟。

> 更尴尬的是每台节点都配了公共加速源，却防不住限速与掉线。那天后我们在内网搭了 **Pull Through Cache** 多上游私有缓存代理，冷启动拉镜像从 4 分钟压到了 9 秒。

本文完整拆解选型对比、多上游 Registry 与 Nginx 配置、TLS 证书、垃圾回收、上游预热及监控降级方案。

## 一、公网拉镜像引发的发布事故

很多中小团队前期并不重视镜像分发，觉得「不就是拉个镜像吗，配个加速源凑合用」。直到集群节点数迈过 30 台，或者 CI/CD 每天跑上千次构建，公网拉取就会变成最脆弱的一环。

### 1.1 限流与超时的连锁雪崩

公网镜像仓库的匿名拉取配额非常紧。比如 Docker Hub 对未认证 IP 限制每 6 小时 100 次 pull，哪怕认证了免费账号也受带宽与突发并发限制。

一次看似无害的基础镜像升级，或者某个 Pod 发生崩溃重启风暴，就可能在几十秒内消耗掉整个出口 NAT IP 的配额。更糟糕的是，一旦节点拉取超时重试，并发请求反而翻倍，把故障放大成全局发布瘫痪。

对于跨境依赖的镜像（如 `ghcr.io`、`gcr.io`、`quay.io`），问题则表现为拉取几十 MB 的层频繁断流，构建任务动不动卡在 `Extracting` 前的 `Retrying in 5 seconds`，研发等待时间直线上升。

### 1.2 为什么单机加速不够用

Docker 客户端自带的 `registry-mirrors` 只能解决「第一层换源」的问题，却解决不了另外三个核心痛点。

第一，**无法缓存非 Docker Hub 镜像**。`daemon.json` 里的 `registry-mirrors` 默认只拦截 `docker.io`，对 `ghcr.io` 和 `quay.io` 完全无能为力，业务依然直连公网。

第二，**没有共享缓存层**。即使 50 台节点同时拉取同一个 600MB 的基础镜像，每台机器仍要各自穿过公网防火墙下载一遍，内网带宽空转、出口带宽窒息。

第三，**缺乏可控性**。公共加速站随时可能下线、调整限速策略或同步延迟。生产集群把核心发版链路绑在不可控的外部站点上，本身就是高危架构缺陷。

### 1.3 私有缓存代理的核心收益

所谓 **Pull Through Cache（拉取穿透缓存）**，就是在内网架设一层遵循 OCI 标准的透明代理仓库。

节点首次请求某个镜像时，代理回源到上游公网仓库拉取并落盘缓存；之后集群里任何节点、任何 CI Runner 再请求同一个摘要或标签，全部走内网千兆/万兆链路直接返回。

在我们上线后，连续三个月统计数据显示：Docker Hub 与 `ghcr.io` 的综合缓存命中率稳定在 **94.6%**，出口公网镜像流量下降了 **91%**，CI 构建阶段平均缩短 **48 秒**。

## 二、三种镜像缓存架构选型对比

落地私有缓存代理并不止一种工具。在动手写配置之前，先结合团队规模、镜像仓库数量和运维人力做一次冷静选型。

### 2.1 官方镜像代理模式

最轻量的选择是 Docker 官方的 `registry:2` 镜像（即 CNCF Distribution）。它天生支持 `proxy.remoteurl` 配置项，部署一个容器只需要 50MB 内存。

优点是启动极快、零数据库依赖、架构透明，非常适合先用来顶住燃眉之急，或者在边缘机房、研发办公网作为轻量二级缓存。

缺点同样明显：一个 Registry 进程**只能对应一个上游地址**，你要同时缓存 Docker Hub、`ghcr.io`、`quay.io` 就得起多个实例；另外它没有 Web 界面、不支持多租户 RBAC，也没有现成的清理调度器。

### 2.2 Harbor 代理项目与缓存

如果团队已经有中大型 Kubernetes 集群，且本来就需要存放自研私有镜像、做漏洞扫描（Trivy）和权限审计，那么直接上 **Harbor Proxy Cache** 项目是更省心的选择。

Harbor 允许你在界面上直接添加多个上游 Registry Endpoint，并创建对应的代理项目（如 `dockerhub-proxy`、`ghcr-proxy`）。它在内部集成了垃圾回收、配额管理、审计日志和复制规则，运维体验完整得多。

代价是资源占用较重：Harbor 依赖 PostgreSQL、Redis、Core、Jobservice 等近十个组件，单套基础内存就要 4GB～8GB，部署升级的复杂度也比单容器高一个档次。

| 对比维度 | 公共 Mirror | Registry Proxy | Harbor 代理项目 | 云托管加速 |
| :--- | :--- | :--- | :--- | :--- |
| **多上游** | 仅 Docker Hub | 一实例一上游 | 原生多上游 | 视平台限制 |
| **带宽复用** | 无 | 极高（共享盘） | 极高（对象存储） | 视 VPC 接入 |
| **复杂度** | 极低 | 低（单二进制） | 中高（多组件） | 极低 |
| **权限审计** | 无 | 需外挂网关 | 原生 RBAC | 较完善 |
| **GC 淘汰** | 无 | 定时 CLI | 界面化在线 GC | 自动托管 |
| **适用规模** | 个人/测试 | 10～150 节点 | 50～1000+ 节点 | 全托管团队 |

### 2.3 多层代理与回源拓扑

无论选 Registry 还是 Harbor，在生产上都不要让工作节点直接散连公网。我们在内网部署了「统一 Nginx 网关 + 三个独立上游 Proxy 容器 + 共享高速存储」的组合拓扑。

```mermaid
flowchart LR
    N1["K8s 节点 1..80"] -->|"HTTPS / 内网 DNS"| GW["Nginx 统一网关"]
    CI["CI/CD Runner"] -->|"HTTPS / 长连接复用"| GW
    GW -->|"/v2/ 与 docker.io"| P1["Registry Proxy: docker.io"]
    GW -->|"/ghcr/ 或独立域名"| P2["Registry Proxy: ghcr.io"]
    GW -->|"/quay/ 或独立域名"| P3["Registry Proxy: quay.io"]
    P1 & P2 & P3 --> ST[("缓存盘 SSD / 对象存储")]
    P1 -->|"SOCKS5/HTTP 出口代理"| UP1["Docker Hub"]
    P2 -->|"出口代理"| UP2["GHCR"]
    P3 -->|"出口代理"| UP3["Quay"]
```

这套拓扑最妙的地方在于**职责解耦**：Nginx 负责 TLS 终结、访问日志、限流与按域名路由；每个 Registry Proxy 彼此隔离，某一个上游超时或挂掉，完全不会拖垮其他仓库的拉取。

## 三、搭建多上游缓存代理实例

下面以最容易上手、也最适合快速验证的官方 `registry:2` 为例，给出可以直接贴上去跑通的多上游缓存配置。

### 3.1 代理模式的核心配置

Registry 的核心配置非常精简，关键在于 `proxy` 段与 `storage.delete.enabled`。特别要注意 `ttl` 参数——它决定缓存的 manifest 在多久之后需要回源校验一次 ETag。

```yaml
# /etc/registry/dockerhub-config.yml
version: 0.1
log:
  level: warn
  formatter: json
storage:
  filesystem:
    rootdirectory: /var/lib/registry
    maxthreads: 64
  delete:
    enabled: true
  cache:
    blobdescriptor: inmemory
http:
  addr: :5000
  headers:
    X-Content-Type-Options: [nosniff]
health:
  storagedriver:
    enabled: true
    interval: 10s
proxy:
  remoteurl: https://registry-1.docker.io
  username: "${DOCKERHUB_USER}"
  password: "${DOCKERHUB_TOKEN}"
  ttl: 168h
```

这里有三个经验值值得记下来：一是 `ttl` 设为 `168h`（7 天），避免高频拉取的 `latest` 或滚动标签每小时都去打扰上游；二是开启 `delete.enabled: true`，否则后续垃圾回收无法清除失效引用；三是尽量填入免费的 Docker Hub 认证 Token，把上游回源配额拉高。

### 3.2 Compose 编排多上游

实际环境很少只拉一个仓库，我们用 `docker-compose.yml` 把 Docker Hub、`ghcr.io`、`quay.io` 拆成三个独立服务，各自挂载独立子目录，防止镜像名冲突和存储互锁。

```yaml
services:
  proxy-dockerhub:
    image: registry:2.8.3
    restart: always
    env_file: .env
    volumes:
      - ./conf/dockerhub.yml:/etc/docker/registry/config.yml:ro
      - /data/reg-cache/dockerhub:/var/lib/registry
    ports:
      - "127.0.0.1:5001:5000"
  proxy-ghcr:
    image: registry:2.8.3
    restart: always
    volumes:
      - ./conf/ghcr.yml:/etc/docker/registry/config.yml:ro
      - /data/reg-cache/ghcr:/var/lib/registry
    ports:
      - "127.0.0.1:5002:5000"
  proxy-quay:
    image: registry:2.8.3
    restart: always
    volumes:
      - ./conf/quay.yml:/etc/docker/registry/config.yml:ro
      - /data/reg-cache/quay:/var/lib/registry
    ports:
      - "127.0.0.1:5003:5000"
```

注意端口全部绑定在 `127.0.0.1`，不直接裸露到内网网段，统一交给前置 Nginx 代理。如果你的服务器访问公网必须走代理，记得在 `environment` 里补上 `HTTPS_PROXY` 和 `NO_PROXY=127.0.0.1,localhost`。

### 3.3 定制带健康探针运维镜像

官方 `registry:2.8.3` 镜像非常精简（基于 Alpine），默认没有 `curl` 和 `jq`，写健康检查和排查 manifest 略微别扭。我们通常会多打一层极简工具镜像，既保留原二进制，又补齐排障必备工具。

```dockerfile
FROM registry:2.8.3
LABEL maintainer="platform-team"

RUN apk add --no-cache curl ca-certificates tzdata \
    && cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && echo "Asia/Shanghai" > /etc/timezone

HEALTHCHECK --interval=15s --timeout=5s --retries=3 \
  CMD curl -fsS http://127.0.0.1:5000/debug/health || exit 1

EXPOSE 5000
ENTRYPOINT ["/entrypoint.sh"]
CMD ["/etc/docker/registry/config.yml"]
```

如果公司处于严格隔离的内网，把 `apk add` 这步放在外网构建机打包好，再导入内网仓库即可。

## 四、证书信任与统一路由分发

不少同学搭完 Registry 后，因为懒得签证书，直接在每台节点上配 `insecure-registries`。这在测试机上凑合，但在生产集群里隐患极多。

### 4.1 为什么不建议配不安全源

配置 `insecure-registries` 后，镜像层和元数据全部明文在内网传输，既容易被中间节点篡改，也不符合等保与基础安全审计要求。

更麻烦的是，Docker 和 containerd 对 HTTP 回退的处理行为并不完全一致。一旦某次系统升级默认禁用 HTTP fallback，或者某台新扩容节点漏配了这个字段，Pod 就会直接卡死在 `ImagePullBackOff`。

正确姿势是用公司内部 CA（或者 `mkcert` / `cfssl`）签发一张覆盖 `*.reg.internal` 的泛域名证书，通过 Ansible 或 DaemonSet 一次性把根 CA 分发到所有节点的信任目录，一劳永逸。

### 4.2 用 Nginx 统一分发上游

前置 Nginx 必须关掉请求体大小限制并调大超时时间，否则大镜像层传输到一半会被 Nginx 默认的 `1m` 限制或 `60s` 超时强行掐断。

```nginx
upstream dh_cache { server 127.0.0.1:5001; keepalive 32; }
server {
    listen 443 ssl http2;
    server_name dh.reg.internal;
    ssl_certificate     /etc/nginx/certs/reg.crt;
    ssl_certificate_key /etc/nginx/certs/reg.key;
    client_max_body_size 0;
    proxy_buffering off;
    proxy_request_buffering off;
    proxy_read_timeout 600s;
    proxy_send_timeout 600s;
    location /v2/ {
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_pass http://dh_cache;
    }
}
```

这里有两个性能关键开关：`proxy_buffering off` 和 `proxy_request_buffering off`。关闭后，几百 MB 的镜像 blob 会直接流式透传给客户端，既不把 Nginx 临时磁盘打爆，也能把首字节延迟降到最低。另一个 `ghcr.reg.internal` 按相同模式指向 `ghcr_cache` 即可。

### 4.3 节点侧引擎接入与镜像映射

在客户端侧，Docker 引擎与 containerd 的配置语法不同。注意 `registry-mirrors` 依然是给 `docker.io` 用的；对于 `ghcr.io`、`quay.io`，如果是 containerd，可以直接用 `certs.d` 的 `hosts.toml` 实现透明劫持，**无需修改任何业务 YAML 里的镜像名**。

```json
{
  "registry-mirrors": [
    "https://dh.reg.internal"
  ],
  "max-concurrent-downloads": 8,
  "max-download-attempts": 5,
  "log-opts": {
    "max-size": "50m",
    "max-file": "3"
  }
}
```

如果是 K8s containerd 节点，在 `/etc/containerd/certs.d/ghcr.io/hosts.toml` 里写上 `server = "https://ghcr.io"` 与 `[host."https://ghcr.reg.internal"]`（`capabilities = ["pull", "resolve"]`），kubelet 就能完全无感地优先走内网缓存，缓存挂掉时还能自动回退上游。

## 五、存储规划、垃圾回收与淘汰

Pull Through Cache 上线后最常见的问题不是性能不够，而是**悄悄把根分区吃光**。因为镜像层是内容寻址存储的，每次上游发布新标签，旧的 blob 就变成了无人引用的孤儿文件。

### 5.1 缓存盘爆满的真实教训

我们上线第三个月时，有一晚报警突然炸了：`proxy-dockerhub` 所在的数据盘使用率飙到 98%，随后新拉取的镜像全部报错 `no space left on device`。

排查发现两个原因叠加：一是 CI 每天构建测试镜像时，反复拉取各种带日期后缀的 Python/Node 镜像，导致旧层堆积了 420GB；二是我们虽然配置了 `ttl`，但忘了官方 `registry:2` 的代理模式只负责把过期 manifest 标记为失效，**真正回收孤儿 blob 必须跑 `garbage-collect` 命令**（或在较新版本里结合自动调度）。

### 5.2 过期清理与垃圾回收任务

为了防止垃圾回收期间误删正在上传或拉取的层，务必在清理脚本里加上 `--delete-untagged=true` 的谨慎评估，并控制执行窗口放在业务低峰（如每周日凌晨 04:00）。

```bash
#!/usr/bin/env bash
set -euo pipefail

CFG="/etc/docker/registry/config.yml"
CONTAINER="regcache-proxy-dockerhub-1"
LOG="/var/log/registry-gc.log"

echo "[$(date -Is)] start GC check" >> "$LOG"
# 先 dry-run 统计可回收空间，再按实际阈值执行回收
docker exec "$CONTAINER" registry garbage-collect --dry-run "$CFG" | tail -n 5 >> "$LOG"

# 开启只读维护窗口可避免并发写入竞态（小规模低峰通常可控制在 30 秒内）
docker exec "$CONTAINER" registry garbage-collect --delete-untagged=false "$CFG" >> "$LOG" 2>&1
df -h /data/reg-cache >> "$LOG"
```

如果你的并发拉取确实全天候不停歇，建议把 GC 脚本改成先给前置 Nginx 切换 503/直连上游，或者开启 Harbor 的在线 GC 模式，避免极低概率的引用竞态。

### 5.3 存储后端与容量估算公式

容量估算有个很好用的经验公式：

$$\text{建议缓存盘} = (\text{活跃基础镜像总量} \times 1.8) + (\text{每月新增差异层} \times \text{保留月数}) + \text{30\% 安全余量}$$

比如团队活跃使用 60GB 各类基础镜像，每月变动约 35GB、保留 3 个月历史层，算下来至少要准备 `(60×1.8 + 35×3) × 1.3 ≈ 277GB`，实际直接挂一块 500GB SSD 最踏实。

| 规模 | 节点数 | 存储后端 | 建议容量 | 淘汰策略 |
| :--- | :--- | :--- | :--- | :--- |
| **小型测试** | 5～20 | 本地 SSD | 200～300GB | 每周 GC，TTL `168h` |
| **中型生产** | 20～150 | 独立 RAID10/云盘 | 500GB～1TB | 每周 GC + 80% 告警 |
| **大型多区** | 150+ | 对象存储 MinIO/OSS | 1TB+ 弹性 | 生命周期 + 在线 GC |
| **离线专网** | 任意 | 双盘 + 离线导入 | 1～2TB | 关闭淘汰，白名单保留 |

## 六、上游认证、限流与离线兜底

当缓存代理成了全公司的唯一镜像入口，我们还要顺手堵住三个容易忽略的边缘场景：凭证过期、上游 429 突发限流、以及关键发布前的冷启动预热。

### 6.1 凭证托管与 Token 续期

Docker Hub 的 Personal Access Token 一旦轮换或失效，Pull Through Cache 对外表现非常诡异：已缓存的镜像依然秒拉，但新镜像全返回 `unauthorized` 或 `429`。

千万不要把密码硬编码在 Git 仓库里的 `config.yml` 里。应该通过 `.env`（权限 `600`）或 Vault/K8s Secret 注入环境变量，并在巡检任务里每月检查一次 Token 过期时间。

另外，如果你在代理模式上开了私有账户认证，**不要把 Pull Through Cache 当成你的自研私有仓库**——`proxy` 模式默认拒绝 `docker push`，自研镜像一定要放在独立的 Hosted Registry 或 Harbor 私有项目中，职责分明。

### 6.2 代理回源与限流保护策略

当 100 个 Pod 同时拉取一个**尚未缓存**的新镜像时，如果不做并发合并，100 个请求可能穿透代理一起打向公网。

可以在前置 Nginx 里配合 `limit_conn` 控制单 IP 回源并发，同时把 `proxy_connect_timeout` 设为 `10s`，避免上游卡顿耗尽 Nginx 工作连接。对于确实要走外网的拉取流量，最好给 Proxy 节点单独分配一条带监控的出口代理或固定弹性 IP，方便定位公网限流问题。

### 6.3 热门镜像预热与校验脚本

重大活动发版前，最稳妥的做法是把新版本依赖的基础镜像提前预热进缓存。下面这段 Python 脚本会读取镜像清单，逐个调用 Registry V2 API 触发拉取检查，同时校验返回状态码和 `Docker-Content-Digest`，确保镜像已经安静地躺在缓存盘里。

```python
import concurrent.futures, urllib.request

GW = "https://dh.reg.internal"
IMGS = [("library/nginx", "1.25-alpine"), ("library/node", "20-alpine"), ("library/python", "3.11-slim")]
ACCEPT = "application/vnd.oci.image.index.v1+json, application/vnd.docker.distribution.manifest.list.v2+json"

def warm(item):
    repo, tag = item
    req = urllib.request.Request(f"{GW}/v2/{repo}/manifests/{tag}", method="HEAD", headers={"Accept": ACCEPT})
    try:
        with urllib.request.urlopen(req, timeout=30) as r:
            return f"OK {repo}:{tag} {r.status} {r.headers.get('Docker-Content-Digest','')[:18]}"
    except Exception as e:
        return f"ERR {repo}:{tag} {e}"

with concurrent.futures.ThreadPoolExecutor(4) as p:
    print("\n".join(p.map(warm, IMGS)))
```

脚本刻意用 `HEAD`（或需要真正拉层时改用 `skopeo copy` 到本地 `/dev/null` 或在预热机执行 `crictl pull`）来做清单校验，发版前跑一遍，可以提前拦截「上游删标签」「Token 失效」和「manifest 不兼容架构」三类炸弹。

## 七、命中率监控与故障应急切换

没有观测指标的代理就是黑盒。上线后我们把 Nginx 访问日志和 Registry 存储状态接进了 Prometheus，每天只需要扫一眼看板就知道缓存健不健康。

### 7.1 核心可观测指标与阈值

相比一堆复杂的内部指标，下面这 6 个信号最直接反映 Pull Through Cache 的生产状态：

| 监控指标 | 警告 | 严重 | 处置建议 |
| :--- | :--- | :--- | :--- |
| **5xx 错误率** | `>1%` | `>5%` | 查上游代理、网络与磁盘 IO |
| **Upstream 429** | `>=5/m` | `>=20/m` | 查 Token 与回源并发 |
| **缓存命中率** | `<80%` | `<60%` | 查 `ttl` 与 GC 误删 |
| **缓存盘使用率** | `>75%` | `>88%` | 执行 GC 或扩容数据盘 |
| **P95 下载吞吐** | `<50MB/s` | `<15MB/s` | 查网卡或磁盘 IO wait |
| **TLS 证书余量** | `<30 天` | `<7 天` | 续签并重载 Nginx |

### 7.2 实测拉取耗时前后对比

为了给架构评审交出量化依据，我们在测试集群里用 50 台节点并发拉取同一个 `310MB` 的应用基础镜像，分别记录了直连公网、冷缓存首次穿透、热缓存内网命中三种场景的实测数据。

```text
场景 A（50 节点直连 Docker Hub，无缓存）：
  平均耗时: 142.8s | P99 耗时: 268.4s | 失败/429 节点数: 9 / 50
  出口公网流量峰值: 1.9 Gbps（触发 NAT 网关告警）

场景 B（启用 Pull Through Cache，冷启动首次穿透）：
  平均耗时: 28.6s  | P99 耗时: 41.2s  | 失败节点数: 0 / 50
  上游仅回源 1 次有效层，内网万兆带宽峰值: 4.3 Gbps

场景 C（启用 Pull Through Cache，热缓存二次扩容）：
  平均耗时: 6.4s   | P99 耗时: 9.1s   | 失败节点数: 0 / 50
  出口公网流量: 0.0 MB（100% 命中内网缓存盘）
```

这个对比非常说明问题：哪怕是冷启动，Pull Through Cache 也因为复用了下载层消除了 429 失败；而在热缓存的日常扩容场景下，拉取速度直接提升了 **22 倍**。

### 7.3 缓存宕机后的秒级降级

代理服务本身也存在单点风险。我们在生产上采取了三道降级防线：

1. **双实例高可用**：前端 Keepalived VIP 或内网 LB 背后挂两台独立的 Registry Proxy，共享同一份对象存储或主备 SSD，单机重启完全无感。
2. **containerd 原生多 host 回退**：在 `hosts.toml` 里保留公网官方地址作为末尾 fallback（先试内网加速，连接失败自动走公网），避免内网代理维护期间全公司卡死。
3. **关键基础镜像固化**：对核心中间件镜像（Ingress、CoreDNS、监控 Agent），另外通过同步任务镜像一份到公司自研私有 Harbor，彻底做到哪怕公网断网也能重启自愈。

## 八、六个高频坑与上线前检查清单

最后汇总我们从零搭到稳跑一年多踩过的 6 个典型坑，并附上一份可直接照着核对的上线前检查清单。

### 8.1 上线必避的六个高频坑

| 编号 | 高频坑 | 故障现象 | 规避动作 |
| :--- | :--- | :--- | :--- |
| 1 | 多上游共用一进程 | 冲突报错或只缓存单源 | 拆独立容器与目录，Nginx 路由 |
| 2 | 忘关 `proxy_buffering` | 临时盘写满、首包慢 | 关缓冲 + `client_max_body_size 0` |
| 3 | 配 `insecure-registries` | 明文隐患、新节点失败 | 内部 CA 泛域名证书批量分发 |
| 4 | 误认 `ttl` 自动释放 | 数据盘 100% 写满 | 开 `delete.enabled` + 定时 GC |
| 5 | 向代理仓库 `push` | 返回 `405` 推送失败 | 严格拆分代理缓存与私有仓库 |
| 6 | 漏配 Token 或过期 | 冷镜像报 `429` | Secret 注入并定期巡检有效期 |

### 8.2 生产上线前检查清单

| 序号 | 检查项 | 验收标准 | 状态 |
| :--- | :--- | :--- | :--- |
| 1 | 多上游隔离 | 独立进程与存储目录 | ☐ |
| 2 | HTTPS 证书分发 | 节点无 `insecure-registries` | ☐ |
| 3 | Nginx 流式透传 | 关缓冲且超时 `>=600s` | ☐ |
| 4 | 上游 Token 认证 | 拉冷镜像无 `429` | ☐ |
| 5 | 容量与定时 GC | 盘余量 ≥30%，Weekly GC | ☐ |
| 6 | 监控告警完整 | 命中率/429/5xx/盘/证书 | ☐ |
| 7 | 客户端优雅回退 | 停代理可自动切备/回退 | ☐ |
| 8 | 压测基线留档 | ≥10 节点冷热对比记录 | ☐ |

搭一套稳定的 Pull Through Cache，前期往往只需要一个下午，但它换来的是此后每一次发版、每一次扩容、每一次紧急回滚的确定性。把公网不确定性挡在内网边界之外，你的 Kubernetes 集群和 CI 流水线会立刻清静很多。
