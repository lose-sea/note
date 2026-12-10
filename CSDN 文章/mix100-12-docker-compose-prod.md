# Docker Compose 生产编排实战：多服务网络隔离、健康检查与零停机更新

> 很多团队把 Docker Compose 当成本地联调玩具，一上生产就盲目切换 Kubernetes，结果运维复杂度暴涨十倍；而把开发用的 `compose.yml` 直接搬上服务器，又会因网络裸奔、假就绪、日志打满磁盘与重启断流引发事故。本文聚焦单机与小集群生产实践，拆解多网络隔离、真健康依赖、资源防护、零停机更新与灾备复盘的完整工程方案。

---

## 一、单机与小集群生产编排边界研判

技术选型必须匹配业务体量与团队结构。Docker Compose（V2 插件 `docker compose`，而非已淘汰的 Python 版 `docker-compose`）在单台高配主机或配合托管数据库、对象存储时，具备极高的投入产出比，但其能力边界同样清晰。

### 1.1 什么时候该选 Compose

当系统满足以下特征时，Compose 是最务实的生产编排方案：

- **单节点可承载算力需求**：日活几万至数十万的 B 端后台、企业 SaaS、AI 推理网关或内部工具，一台 16C32G/32C64G 云主机配合托管 RDS/Redis 即可稳定支撑，无需为虚拟化调度层支付额外开销。
- **研发兼任运维的小团队**：没有专职 SRE 时，一套声明式 YAML 加上几条可审计的 Shell 脚本，故障排查路径远比 Ingress、CNI、CoreDNS、Etcd 链路更短更可控。
- **私有化或离线交付场景**：客户只提供一两台内网虚拟机或物理机时，交付离线镜像包与 Compose 编排文件的稳定性和排障效率，远胜在受限内网拉起 K3s/kubeadm 集群。

### 1.2 什么时候必须迁移 K8s

一旦出现下列硬性诉求，应果断向 Kubernetes 或 Nomad 等多节点编排系统迁移：

- **跨主机弹性扩缩容**：单机 CPU、内存或网卡带宽逼近物理瓶颈，必须依据 QPS 或队列积压把实例动态调度到多台宿主机。
- **宿主机级故障自动漂移**：主机内核崩溃或可用区断电时，业务必须在秒级自动重调度到存活节点，且不能依赖人工修改 DNS 或手动切换 VIP。
- **多租户强隔离与复杂灰度**：需要基于命名空间的精细 RBAC 权限隔离、东西向 Service Mesh mTLS 加密，以及按请求头权重切流 5% 的自动金丝雀发布。

### 1.3 生产单机架构的真实容量

不要低估现代单机的吞吐上限。在 NVMe SSD 与万兆内网环境下，一台 16 核 32G 主机运行 Nginx、4 个业务 Worker、Redis 与异步队列，足以稳定承载每秒数千次常规 API 请求。限制单机可靠性的往往不是 Compose 本身，而是网络平面裸奔、磁盘被日志撑爆和发版断流——补齐这些工程防线，单机生产一样稳如磐石。

---

## 二、三层网络微隔离与内嵌 DNS 解析

默认执行 `docker compose up` 时，引擎会创建一张 `<project>_default` 网桥并把所有容器插在同一广播域。一旦暴露公网的网关或后台容器存在 RCE 漏洞，攻击者可直接扫描内网段里的 PostgreSQL 5432 或 Redis 6379 端口，横向渗透毫无阻拦。

### 2.1 三层网络拓扑与边界设计

生产环境的最小安全基线，是按**公网接入层、业务计算层、数据存储层**划分为三层逻辑网络，使每一层只能与相邻层通信：

```text
[公网] -> (80/443) -> [Nginx]
                          | frontend (bridge)
                     [API / Worker]
                          | data (internal: true)
                  [Postgres / Redis]
```

反向代理仅接入 `frontend`；业务容器同时跨接 `frontend` 与 `data` 两张网络充当受控网关；数据库与缓存只挂载在 `data` 网络，**宿主机绝不配置 `ports:` 端口映射**。

### 2.2 内部网络阻断外网出流

在顶层 `networks` 中为底层数据网络声明 `internal: true`，是投入最低、收益最高的安全加固手段。启用该标记后，Docker 不会为该网桥配置默认外网网关路由，并通过底层防火墙规则丢弃该网段发往外部网络的数据包。

这同时解决两大隐患：即便数据库或内部组件被植入恶意程序，也无法发起反向 Shell 外连或拉取远程载荷；同时彻底切断第三方组件静默上报遥测数据的出网通道。需注意：同时挂载 `frontend`（非 internal）与 `data`（internal）的业务容器，仍能经由 `frontend` 正常访问外部支付或大模型接口，权限边界恰到好处。

### 2.3 内嵌 DNS 与别名解析

容器重启或扩容后虚拟 IP 会动态变化，配置中严禁硬编码容器 IP，必须使用 Docker 内置于 `127.0.0.11` 的嵌入式 DNS 服务（Embedded DNS）。只要同处自定义 bridge 网络，服务名即可直接解析为对应 IP；若需为多模块暴露不同域名，可在 `networks.<net>.aliases` 下配置网络别名。

当通过 `--scale api=3` 横向扩容后，查询 `api` 会返回多个 IP 形成 DNS 轮询。但长连接客户端（如 gRPC 或开启 Keep-Alive 的连接池）在连接建立后不会重复查 DNS，新扩容容器容易分不到流量，此时需结合前端反代的短周期 DNS 刷新或主动健康探测来均衡负载。若基础设施与业务分属不同项目文件，可提前创建全局共享网络并在编排中通过 `external: true` 引用。

---

## 三、健康检查驱动的真启动顺序控制

线上重启后最常见的崩溃报错，就是应用刚拉起就抛出 `Connection refused` 或 `database system is starting up`。根因在于多数编排直接依赖简写版 `depends_on`，误以为它能等待下游服务彻底就绪。

### 3.1 为什么默认依赖会失效

简写列表 `depends_on: [postgres, redis]` 仅控制**容器进程的创建与启动顺序**。只要 Docker 拉起 Postgres 进程（状态变成 `running`），Compose 就会立刻启动 API 容器。但数据库进程启动后仍需经历 WAL 日志恢复、首次初始化库表、监听端口等过程，耗时数秒至数十秒；Java 或推理服务加载权重耗时甚至更长。在这段端口未就绪的空窗期内，没有退避重连机制的应用会直接启动失败。

### 3.2 健康检查探针精准写法

要让 Compose 感知真实可用性，必须先给底层依赖定义 `healthcheck`（核心字段包括 `test`、`interval`、`timeout`、`retries` 与 `start_period`），再在下游服务的 `depends_on` 中声明就绪条件。

编写健康探针需牢记四点实战经验：第一，**避免盲目套用 `curl`/`wget`**，`alpine` 或 `distroless` 精简镜像通常未安装这些工具，导致探针命令本身报错使容器恒定 `unhealthy`，数据库应使用原生 `pg_isready`（例如 `["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]`）、`redis-cli ping`，业务镜像建议内置轻量探针子命令或标准库脚本；第二，在 `compose.yaml` 中写 `$$` 才能将 `$` 透传给容器 Shell 解析，避免宿主机插值阶段提前替换；第三，探针只做轻量化连通性校验，切忌每次探测执行重查询拖垮数据库；第四，善用 `start_period` 保护慢启动服务，窗口期内失败不计入 `retries`，一旦探测通过立即提前放行。

### 3.3 就绪依赖与超时参数调优

配置好探针后，业务服务的 `depends_on` 需改写为对象形式，为依赖项声明 `condition: service_healthy`。针对一次性的数据库结构迁移任务（例如 `db-migrate` 容器），可设置 `restart: "no"`（加引号防止 YAML 解析为布尔值），并让业务 API 对该迁移容器声明 `condition: service_completed_successfully`。这样就能严格保障“底层库健康 -> Schema 迁移退出码为 0 -> 业务服务启动接流”的原子顺序，彻底消除代码与表结构版本错配引发的启动雪崩。

---

## 四、敏感凭据分层与多环境配置隔离

把密码、JWT 密钥直接明文写进 `compose.yaml` 并提交到 Git，是严重的安全违规；而开发与生产共用同一套编排，又极易把本地源码挂载或调试端口误带到线上。

### 4.1 环境变量与文件分层覆盖

生产中推荐采用“基线文件 + 覆盖文件”分层管理：

- **基线文件 `compose.yaml`**：只定义通用拓扑、内部网络、健康检查与资源基线，不出现主机映射端口、本地代码挂载或明文密钥。
- **环境覆盖文件**：本地开发依赖默认的 `compose.override.yaml` 开启热重载与调试端口；线上执行时**必须显式指定 `-f compose.yaml -f compose.prod.yaml`**，彻底屏蔽本地 override 文件自动生效。
- **`.env` 与 `env_file` 职责拆分**：项目根目录 `.env` 仅存放供 YAML 自身插值使用的变量（如镜像版本 `IMAGE_TAG`），切忌把业务密钥全塞进全局 `.env` 导致 `docker compose config` 全部打印泄露；业务运行时变量应按服务拆分为权限 `0600` 的独立文件（如 `env/api.prod.env`），通过 `env_file` 注入并加入 `.gitignore`。

### 4.2 凭据与只读配置挂载

放在环境变量里的密码依然存在暴露面：任何能查看容器 `/proc/<pid>/environ`、`docker inspect` 的监控组件或崩溃日志收集器，都可能把明文环境变量采集出去。

对数据库口令、TLS 私钥等高敏数据，应优先采用顶层 `secrets` 声明。在单机 Compose 中，`secrets` 会将宿主机受控文件以只读形式挂载到容器内 `/run/secrets/<name>` 路径，完全绕开进程环境变量表；若应用暂不支持 `_FILE` 后缀自动读文件，只需在入口脚本里读取该文件导出变量再 `exec "$@"` 启动主进程即可。对于 Nginx 配置、Redis 规则等非敏感静态配置，建议使用顶层 `configs` 声明代替零散 bind mount，并显式指定只读权限（如 `mode: 0440`）。

### 4.3 多环境按需启停配置

过去团队常为调试工具、监控栈、定时备份维护多份独立 YAML 文件，极易产生配置漂移。利用 Compose 的 `profiles` 特性即可在一个文件内实现按需启停：为 Adminer 等排障工具标记 `profiles: ["debug"]`，为 Prometheus/Grafana 套件标记 `profiles: ["observability"]`。常规执行 `docker compose up -d` 时，带 `profiles` 的服务默认全部静默跳过；需要排障或开启监控时，仅需附加 `--profile observability` 即可临时拉起，用完随时销毁，保持生产核心面最小化。

---

## 五、资源上限、日志轮转与重启策略

无约束运行的容器等同于把整台宿主机交给一个潜在失控进程做人质。生产环境中 OOM 误杀数据库、日志打爆系统盘导致 SSH 无法登录、僵尸进程死循环拉满 CPU，根源几乎都在于缺失这三项基础护栏。

### 5.1 内存与 CPU 硬限制配置

在现代 Docker Compose V2 中，服务下的 `deploy.resources` 在单机模式下原生生效（无需再传 `--compatibility` 参数）。每个业务容器都应配置 `limits.memory` 硬上限与 `reservations.memory` 预留基线，确保某个 API 服务出现内存泄漏时，内核 cgroup OOM Killer 只精准终止越界容器，而不波及同机 PostgreSQL。同时应在运行时层叠加内存边界参数（例如 Node 的 `--max-old-space-size`、JVM 的 `-XX:MaxRAMPercentage=75.0`），引导进程在触及硬限前提前触发垃圾回收。对图片处理、导出等计算密集型 Worker 需限制 `limits.cpus`，防止其抢光全部核数引发其他服务健康探针超时误判。

### 5.2 日志轮转防磁盘打满

新手上生产最高发的惨痛事故，源于忽略了 **Docker 默认 `json-file` 日志驱动不设容量上限**这一事实。一旦服务凌晨陷入异常重连死循环，短短几小时就能把 `/var/lib/docker/containers/` 写满 100%，随后数据库写入中断、守护进程卡死、连宿主机 SSH 登录都因无法创建临时文件而拒接。

所有生产服务必须通过 YAML 锚点统一强制配置 `logging` 轮转策略（如单文件 `max-size: "50m"`、保留 `max-file: "5"` 并开启 `compress: "true"`），把单容器日志死死锁在 250MB 原始文本以内；若无需对接传统 JSON 日志收集器，也可改用高性能二进制 `local` 驱动。切记：修改 `logging` 配置后必须重建对应容器才会生效。

### 5.3 重启策略与退避陷阱

常驻生产服务建议设为 `restart: unless-stopped`，而非 `always`。两者核心差异在于：当运维人员为紧急止血手动 `stop` 某故障容器后，若宿主机随后意外重启，`always` 会无视人工停机指令强行恢复运行，可能扩大脏数据影响；而 `unless-stopped` 既能保障机器意外断电开机后的自愈，又完全尊重人为停止操作。一次性初始化或迁移容器务必设为 `restart: "no"` 或 `on-failure:3`，避免异常时陷入无限高频重启死循环。

---

## 六、零停机滚动更新与优雅退出机制

直接执行 `docker compose up -d` 更新服务时，默认生命周期是**先停旧容器再建新容器**（Stop-then-Create）。在旧容器停止到新容器就绪的数秒至数十秒窗口期内，所有线上请求都会直接报错 `502 Bad Gateway`。实现零停机发版，必须同时打通“实例平滑替补”与“在途请求优雅排空”两条链路。

### 6.1 默认重建为什么会断流

发版断流源于两个叠加缺陷：第一，单副本场景下销毁旧实例后出现短暂服务真空；第二，即使新实例已经就绪，若旧实例收到停止指令时正处理支付回调或流式响应，未能捕获 `SIGTERM` 信号完成收尾，客户端连接仍会被超时后的 `SIGKILL` 暴力掐断。

### 6.2 扩容摘流再缩容滚动法

对于无状态应用（注意不得在编排中写死 `container_name` 和宿主机 `ports`，否则无法同机多开），可利用 Compose 原生 `--scale` 能力实现单机平滑滚动：

1. **带旧扩容**：执行 `docker compose up -d --no-deps --scale api=2 --no-recreate api`，在不惊动旧实例的前提下基于新镜像拉起第二个容器；
2. **就绪确认**：脚本轮询 `docker inspect` 确认新容器健康状态变为 `healthy`；
3. **动态摘流**：若前端使用开源 Nginx，需配置 `resolver 127.0.0.11 valid=5s;` 并将 `proxy_pass` 设为变量形式以启用动态 DNS 刷新（Traefik/Caddy 则原生监听 Docker 事件自动刷新），随后向旧容器发送 `docker stop`；
4. **缩容对齐**：确认旧容器处理完存量请求退出后执行 `docker rm`，再以 `--scale api=1 --no-recreate` 恢复目标副本数。

### 6.3 反向代理蓝绿切换方案

若应用自带单实例锁（如内置定时调度器不能短暂双活），或者不愿依赖动态 DNS 刷新技巧，**双槽位蓝绿切换**更为稳妥。编排中利用 `profiles` 分别定义对称的 `api-blue` 与 `api-green` 两套服务：发布时脚本检测当前在线槽位，拉起另一槽位的新镜像并等待 `healthy` 通过；随后切换 Nginx upstream 配置文件并执行 `nginx -s reload`（Nginx 会平滑保留老 Worker 处理完存量长连接再退出，新请求立即路由至新槽位）；观察数秒确认指标正常后再停止老槽位，出现问题可秒级切回。

### 6.4 进程信号与优雅退出

优雅退出失效最常见的原因是 PID 1 信号丢失，上线前务必核对三处细节：第一，**`Dockerfile` 的 `CMD`/`ENTRYPOINT` 必须采用 Exec 数组格式**（如 `CMD ["uvicorn", ...]`），若写成字符串格式会被 `/bin/sh -c` 包裹，而 Shell 不会把 `SIGTERM` 转发给子进程；若必须使用前置启动脚本，末尾需用 `exec "$@"` 替换自身；第二，为服务开启 `init: true` 注入轻量 `tini` 进程，自动转发信号并回收僵尸子进程；第三，针对长连接、流式推理或大事务服务，把 `stop_grace_period` 从默认 10 秒调大至 `35s`~`60s`，给足应用关闭监听并排空队列的缓冲时间。

---

## 七、完整生产编排与平滑发布脚本实战

以下给出一份整合网络微隔离、日志锚点复用、健康依赖、Secrets 挂载、资源硬限以及零停机发布逻辑的生产参考模板，可直接按实际镜像与端口需求裁剪上线。

### 7.1 生产级多服务编排清单

```yaml
x-log: &log
  driver: json-file
  options: { max-size: "50m", max-file: "5", compress: "true" }
services:
  nginx:
    image: nginx:1.27-alpine
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes: ["./nginx/conf.d:/etc/nginx/conf.d:ro"]
    networks: [frontend]
    depends_on: { api: { condition: service_healthy } }
    logging: *log
  api:
    image: registry.example.com/app/api:${IMAGE_TAG:-latest}
    restart: unless-stopped
    init: true
    stop_grace_period: 35s
    env_file: ["./env/api.prod.env"]
    secrets: [db_pass]
    networks: [frontend, data]
    depends_on: { postgres: { condition: service_healthy } }
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz')"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 15s
    deploy: { resources: { limits: { cpus: "2.0", memory: 1536M }, reservations: { memory: 512M } } }
    logging: *log
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    stop_grace_period: 60s
    environment: { POSTGRES_DB: app_prod, POSTGRES_USER: app_user, POSTGRES_PASSWORD_FILE: /run/secrets/db_pass }
    secrets: [db_pass]
    volumes: ["pg_data:/var/lib/postgresql/data"]
    networks: [data]
    healthcheck: { test: ["CMD-SHELL", "pg_isready -U app_user -d app_prod"], interval: 5s, timeout: 3s, retries: 10, start_period: 20s }
    deploy: { resources: { limits: { memory: 2048M } } }
    logging: *log
networks: { frontend: { driver: bridge }, data: { driver: bridge, internal: true } }
volumes: { pg_data: { external: true } }
secrets: { db_pass: { file: ./secrets/db_pass.txt } }
```

清单中 `pg_data` 设为 `external: true` 是重要的防误删保险，部署前提前执行一次 `docker volume create pg_data` 即可。`api` 未声明 `container_name` 与 `ports`，从而保证扩容时不会发生名称与端口冲突。

### 7.2 零停机发布脚本实现

```bash
#!/usr/bin/env bash
set -euo pipefail
export IMAGE_TAG="${1:?Usage: $0 <tag>}"
docker compose config -q && docker compose pull api
OLD=$(docker compose ps -q api)
[ -z "${OLD}" ] && exec docker compose up -d api

docker compose up -d --no-deps --scale api=2 --no-recreate api
NEW=$(docker compose ps -q api | grep -vxF -f <(echo "${OLD}") | head -n1)
for i in $(seq 1 30); do
  ST=$(docker inspect -f '{{.State.Health.Status}}' "${NEW}" 2>/dev/null || true)
  [ "${ST}" = "healthy" ] && break
  [ "${i}" -eq 30 ] && { docker rm -f "${NEW}"; exit 1; }
  sleep 2
done
sleep 6 && docker stop ${OLD} && docker rm ${OLD}
docker compose up -d --no-deps --scale api=1 --no-recreate api
```

脚本先用 `config -q` 提前拦截语法与变量错误，再保留老容器完成扩容并轮询健康状态；若 60 秒内探针未通过则自动清理新实例并退出，旧容器全程不受影响。确认新实例健康后，等待 `6s` 跨过 Nginx 的 DNS 缓存 TTL 窗口，再触发老容器优雅停止并缩容对齐。

---

## 八、卷备份策略、故障复盘与上线清单

无论编排多么优雅，持久化数据一旦损坏丢失，业务即面临毁灭性打击。收尾阶段重点梳理卷备份方法、六类真实生产事故教训与上线前自检项。

### 8.1 命名卷热备与跨机迁移

生产数据应优先放在 Docker 命名卷而非宿主机散落目录，且备份严格区分热备与冷备，**严禁在数据库高并发写入时直接物理打包其数据目录**，否则拷贝出的脏页与分裂 WAL 日志会导致恢复时库毁人亡：

- **有状态数据库走逻辑热备**：在宿主机 Cron 中定期调用 `docker compose exec -T postgres pg_dump -U app_user app_prod | gzip > backup_$(date +%F).sql.gz` 并同步至异地对象存储。脚本中务必携带 `-T` 禁用伪终端分配，否则非交互式调度会直接失败。
- **静态附件或停机迁移走临时容器打包**：需要打包上传文件卷或跨主机迁移时，启动一次性 Alpine 容器只读挂载源卷进行归档：`docker run --rm -v pg_data:/data:ro -v $(pwd):/bak alpine tar czf /bak/data.tar.gz -C /data .`，在新机创建同名卷后反向解压还原，完美规避宿主机 UID 权限错位。

### 8.2 六类真实生产事故复盘

以下六起真实故障在中小团队上线初期反复重演，值得对照自查：

1. **误敲 `docker compose down -v` 清空生产库**：日常停服或清理孤儿容器应使用 `down` 或 `up -d --remove-orphans`。带上 `-v` 会删除所有非外部声明的命名卷。给核心库卷加上 `external: true` 是最可靠的防呆护栏。
2. **宿主机 UFW 防火墙被 `DOCKER` 链穿透**：不少运维配置了 UFW 仅放行 80/443，却在编排里把数据库写成 `5432:5432`，结果公网仍可直连数据库。原因是 Docker 直接插入 `iptables` 的 `DOCKER` 链绕过了常规宿主规则。内部服务绝不能映射宿主机端口，确需本地调试也必须绑定为 `127.0.0.1:5432:5432`。
3. **YAML `<<` 锚点浅合并覆盖列表字段**：用 `x-common` 复用 `volumes` 或 `environment` 时，若子服务再次声明同名列表键，`<<: *common` 会把父级列表整段覆盖而非追加，导致挂载神秘消失。每次修改锚点后务必检查 `docker compose config` 最终输出。
4. **缺少重启退避引发雪崩**：Redis 瞬断时 5 个 Worker 同时崩溃并受 `always` 驱动高频重启，瞬间吃满宿主机 CPU 导致连 SSH 都无法接入排障。务必配合资源上限与进程内指数退避重连。
5. **容器内外时区漂移 8 小时**：宿主机为 `Asia/Shanghai`，但 Alpine 镜像默认无 `tzdata` 走 UTC，导致定时任务与审计日志错位 8 小时。应在基础镜像补全 `tzdata` 并统一注入 `TZ` 或全链路使用 UTC 存储。
6. **悬空镜像与构建缓存静默打爆磁盘**：高频发版几周后，大量 `<none>` 悬空镜像与 Buildx 缓存悄悄吃光 `/var/lib/docker`。应在每周低峰期定时运行带时间过滤的清理命令 `docker image prune -af --filter "until=168h"`（保留近 7 天镜像用于快速回滚），切忌在业务期盲目执行全量 `system prune -a`。

### 8.3 上线前强制核查清单

每次生产变更发布前，请逐项核对以下八条底线：

- [ ] **渲染校验通过**：已运行 `docker compose config` 核对合并结果，无未定义变量或预期外端口映射。
- [ ] **网络微隔离生效**：除反代外纯数据层服务均接入 `internal: true` 网络且无任何公网 `ports` 暴露。
- [ ] **健康依赖闭环**：中间件配置了不依赖缺失工具的 `healthcheck`，应用服务均使用 `condition: service_healthy`。
- [ ] **凭据零硬编码**：高敏口令走 `secrets` 或权限 `0600` 的独立 `env_file`，且已排除在 Git 版本库之外。
- [ ] **资源日志双封顶**：所有服务均明确设置 `limits.memory` 与 `logging` 轮转上限。
- [ ] **优雅退出就绪**：镜像使用 Exec 格式启动（或开启 `init: true`），并在 `stop_grace_period` 内排空在途请求。
- [ ] **持久化卷受保护**：核心库卷已设 `external: true`，且热备脚本与还原流程已真实演练通过。
- [ ] **快速回滚预案**：宿主机保留上一稳定版本镜像 Tag，异常发生时可在半分钟内完成切换止损。
