# Docker Distroless 极简镜像实战：零 Shell 镜像的排障与调试

> 新版本上线前的镜像安全扫描直接弹出 137 个中高危漏洞，一大半竟然都来自我们业务代码根本没调用过的 `curl`、`bash`、`apt` 和 `tar`。一口气切到 Google Distroless 镜像后，漏洞直接掉到个位数，可紧接着凌晨线上告警——容器里既没有 `/bin/sh` 也没有 `ps`，连怎么看一眼 DNS 和句柄数都成了难题。

这篇是我把 12 个 Go/Python 微服务从 Debian Slim 迁到 Distroless 的完整实战记录。核心聊透三件事：极简镜像怎么选怎么打、零 Shell 容器在本地和 K8s 里怎么排障，以及怎么守住健康检查与安全边界。

## 一、安全扫描把基础镜像全标红了

以前写 Dockerfile 图省事，动不动就是 `FROM ubuntu:22.04` 或者 `FROM python:3.11`，装完依赖直接推镜像仓库。功能跑得挺欢，直到安全左移门禁卡住发版流水线。

### 1.1 一次百级高危漏洞告警复盘

那次拦截我们的镜像其实业务代码只有 18MB，但最终体积足足 412MB。Trivy 扫出来 137 个 CVE（其中 Critical 6 个、High 29 个），逐条一查，118 个都出在底层系统工具和动态库上：比如 `openssl` 命令行、`perl`、`gzip` 和 `coreutils`。

更尴尬的是安全攻防演练里的反馈：一旦应用存在远程代码执行漏洞，攻击者进容器第一件事就是用自带的 `sh`、`curl`、`nc` 下载木马、反弹 Shell、横向扫描内网。基础镜像里多塞一个工具，攻击面就凭空宽一圈。

### 1.2 为什么删工具不等于真极简

第一反应是写一行 `RUN apt-get purge -y curl wget bash && rm -rf /var/lib/apt/lists/*`。但这种修补式瘦身有两个硬伤：第一，只要前面层下载过，镜像历史层里依旧留着二进制残余，安全扫描和体积优化都很有限。

第二，你很难手动删干净所有潜在工具，比如 `python3` 本身、`busybox`、`dpkg` 或者各种脚本解释器。真正的解决思路是反过来做“白名单”：只把程序运行必需的二进制、CA 证书、时区文件和极少运行时库拷进空镜像，这正是 Distroless 的设计理念。

在我们的一次复盘中，某业务组尝试用 `apt-get purge` 删掉 `curl` 和 `bash`，镜像体积只缩水了 4MB，Trivy 报告里的漏洞数却一条没少。因为底层镜像层仍然保留了原始文件系统快照，只有换用白名单式的多阶段构建才能从根源切断风险。

## 二、主流极简镜像选型与体积对比

不是所有服务都适合闭着眼上 `scratch` 或 Distroless。选型时要把编译方式、C 库兼容性、安全要求和排障成本放一张表里算清楚。

### 2.1 三类运行时底座的能力差异

先看一张我们团队内部实测的对比表，以同一个 HTTP 网关服务为例，体积和安全指标差距非常直观。

| 基础镜像 | 镜像体积 | C 标准库 | 自带 Shell | 包管理器 | 典型 CVE 数 | 适用语言/场景 |
| --- | --- | --- | --- | --- | --- | --- |
| `debian:bookworm-slim` | ~110 MB | glibc | 有 | apt | 35～80 | 强依赖系统工具的遗留应用 |
| `alpine:3.19` | ~18 MB | musl | 有（ash） | apk | 3～12 | 中小型服务，注意 musl 兼容 |
| `gcr.io/distroless/static` | ~2.5 MB | 无（纯静态） | 无 | 无 | 0～2 | Go/Rust 静态编译二进制 |
| `gcr.io/distroless/base` | ~22 MB | glibc | 无 | 无 | 2～6 | CGO 开启的 Go、C/C++ 程序 |
| `scratch` | ~0 MB | 无 | 无 | 无 | 0 | 极致定制静态二进制，需自备 CA |

Distroless 并不是只有一种镜像，它按运行时拆了多个变体。最实用的是同时记住 `:nonroot`（内置 UID 65532 非特权用户）和 `:debug`（额外塞入 busybox 供测试排查）两个后缀。

| 镜像变体标签 | 内置组件 | 默认用户 | 典型用途 |
| --- | --- | --- | --- |
| `static-debian12:nonroot` | CA 证书、tzdata、nsswitch | `65532` | Go `CGO_ENABLED=0` 生产镜像 |
| `base-debian12:nonroot` | static + glibc + libssl + zlib | `65532` | 依赖 glibc 的二进制程序 |
| `cc-debian12:nonroot` | base + libstdc++ / libgcc | `65532` | Rust / C++ 动态链接程序 |
| `python3-debian12:nonroot` | Python3 运行时与基础标准库 | `65532` | 无编译扩展的 Python 服务 |
| `java21-debian12:nonroot` | OpenJDK 21 JRE 精简环境 | `65532` | Spring Boot / Java 微服务 |
| `static-debian12:debug` | static + busybox sh | `root` | 仅限本地与预发环境排障 |

### 2.2 为什么选无壳镜像而非高山

经常有人问：“Alpine 才 18MB，还能 `sh` 进去看问题，干嘛非要折腾没 Shell 的 Distroless？”我们最初也这么想，结果在压测里踩了两个大坑。

第一是 `musl libc` 和 `glibc` 的行为差异。我们的 Python 数据服务和 CGO 驱动在 Alpine 上编译慢了几倍不说，还遇到过 DNS 并发解析异常和特定正则回溯下的栈溢出（musl 默认线程栈更小）。

第二是镜像供应链与合规评分。Distroless 直接复用 Debian 的签名软件包，既保留了 `glibc` 的稳定兼容，又彻底去掉了包管理器和 Shell，拉取体积、冷启动速度和等保渗透评分都更有优势。

我们在压测中复现过那个著名的 `musl` 域名解析差异：当 Pod 默认 `ndots` 为 5 时，并发发起 `A` 和 `AAAA` 查询会偶尔触发超时回退，导致长尾延迟突增到 5 秒。切回基于 `glibc` 的 Distroless 后，同样的并发模型稳定维持在 30 毫秒以内，排查成本瞬间下降了一个数量级。

## 三、多阶段构建落地生产极简镜像

Distroless 本身没有编译工具也没有包管理器，所以必须搭配 Docker 多阶段构建（Multi-Stage Build）：构建阶段用完整 SDK 编译打包，运行阶段只把产物 `COPY --from=builder` 进极简底座。

```mermaid
flowchart LR
    A[构建阶段 golang:1.22] -->|静态编译 CGO_ENABLED=0| B[二进制 app]
    A -->|拷贝CA与时区| C[运行产物集合]
    B --> D[运行阶段 distroless/static:nonroot]
    C --> D
    D -->|推送仓库 Trivy 零高危| E[生产 Pod 只读运行]
    F[临时调试容器 netshoot] -.->|共享 PID/Net 命名空间| E
    E -.->|不侵入原镜像| F
```

### 3.1 静态编译与动态链接避坑

Go 服务最省心，只要显式关掉 CGO 并加上静态链接参数，就能直接塞进只有 2.5MB 的 `static-debian12:nonroot`。如果忘记设 `CGO_ENABLED=0`，运行阶段就会报经典的 `exec /app: no such file or directory`——其实不是找不到二进制，而是找不到动态链接器 `ld-linux`。

```dockerfile
# 第一阶段：编译构建
FROM golang:1.22-bookworm AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

# 第二阶段：极简运行时（非 root + 零 Shell）
FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /app
COPY --from=builder /out/server /app/server
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app/server"]
```

如果服务必须依赖 C 库（比如 `sqlite3`、图像处理或某些加密 SDK），别硬塞 `static`，把第二阶段换成 `gcr.io/distroless/base-debian12:nonroot` 或 `cc-debian12:nonroot`。

对于 Python 服务，推荐在构建阶段把所有依赖装进独立的虚拟环境 `/opt/venv`，再整个目录拷贝到 `python3-debian12`。注意不要用 `ENTRYPOINT ["/bin/sh", "-c", "..."]` 这种 Shell 形式，必须写成 JSON exec 数组形式，否则启动直接报错。

```dockerfile
FROM python:3.11-slim-bookworm AS builder
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM gcr.io/distroless/python3-debian12:nonroot
COPY --from=builder /opt/venv /opt/venv
COPY app /app
WORKDIR /app
ENV PATH="/opt/venv/bin:$PATH" PYTHONUNBUFFERED=1
USER nonroot:nonroot
ENTRYPOINT ["/opt/venv/bin/uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

构建完成后，顺手在 CI 里加一道体积、动态库与安全扫描门禁，避免哪天有人不小心又把底座改回完整版镜像。

```bash
# 1. 构建镜像并查看体积与历史层
docker build -t registry.internal/order-svc:1.4.0 .
docker images registry.internal/order-svc:1.4.0

# 2. 若在构建阶段确认是否为纯静态二进制
docker run --rm --entrypoint "" golang:1.22-bookworm sh -c "true"
file ./server && ldd ./server || true

# 3. Trivy 漏洞扫描门禁（发现 HIGH/CRITICAL 直接失败）
trivy image --severity HIGH,CRITICAL --exit-code 1 \
  --ignore-unfixed registry.internal/order-svc:1.4.0
```

我们把这条门禁接进 GitLab CI 后，12 个核心服务的镜像平均体积从 296MB 降到了 24MB，节点扩缩容拉镜像耗时从 19 秒缩到了 2.8 秒。

### 3.2 非根用户与只读文件系统配置

切到 `:nonroot` 后，容器以 UID/GID `65532` 运行，天然不能绑定 1024 以下的特权端口（比如 `80` 或 `443`），也写不了 `/etc` 或 `/var/log`。这一步刚好逼着我们把所有监听端口改成 `8080`，日志全部打到 `stdout/stderr`。

若程序确实要写临时文件（例如上传缓存或 Unix Socket），就在 Kubernetes 里挂载 `emptyDir` 到 `/tmp`，同时大胆打开 `readOnlyRootFilesystem: true`。

### 3.3 证书时区与字体缺失怎么补

虽然 Distroless 的 `static` 和 `base` 镜像已经内置了 CA 证书（`/etc/ssl/certs/ca-certificates.crt`）和基础 `tzdata`，但如果你的业务依赖公司私有根 CA、特定中文字符集或 `libfreetype`，就需要自己在 `builder` 阶段生成并显式 `COPY` 进去。

特别提醒一个容易忽略的细节：用 `COPY` 把文件拷进 `:nonroot` 镜像时，默认属主可能是 `root`，建议加上 `--chown=65532:65532` 或确保文件有 `0644` 可读权限，否则运行时连私有证书都读不到。

时区也是高频翻车点。如果服务日志或定时任务依赖北京时间，最好在构建阶段把 `Asia/Shanghai` 文件拷进镜像，并通过环境变量 `TZ=Asia/Shanghai` 显式指定，避免上线后所有告警时间全部偏移八小时。

## 四、零壳容器在本地的排障手段

第一次切完 Distroless，研发同学最常问的一句话就是：“`docker exec -it my-app sh` 报 `executable file not found`，我怎么看它里面长啥样？”办法其实很多，而且比传统进容器乱改更安全。

### 4.1 调试镜像变体与环境复现

在本地或测试环境，最省心的做法是临时把 `Dockerfile` 的最终阶段改成对应的 `:debug` 标签。它自带精简的 `busybox`，提供 `sh`、`ls`、`cat`、`wget` 等常用命令，文件系统和正式镜像几乎一致。

切记一条铁律：`:debug` 标签绝对不能推上生产环境部署。可以在 CI 流水线里直接加一条校验，禁止生产分支出现 `:debug` 基础镜像。

另外还要警惕一个测试误区：官方 `:debug` 变体默认以 `root` 用户运行，而不是 `65532`。这意味着某些文件读写权限报错在调试镜像里根本复现不出来，验证权限问题时一定要补测 `:nonroot-debug` 或手动指定 `--user 65532`。

### 4.2 共享命名空间外挂诊断容器

如果问题发生在已经跑起来的零 Shell 生产容器里，千万别为了排障重启并替换镜像——现场内存、连接状态和文件句柄会立刻消失。正确姿势是在宿主机上启动一个带全套工具的诊断容器（如 `nicolaka/netshoot`），共享目标容器的 PID 和网络命名空间。

```bash
# 假设故障容器名为 order-svc
# 1. 共享网络栈与进程空间，外挂 netshoot 进行排障
docker run --rm -it \
  --network container:order-svc \
  --pid container:order-svc \
  --cap-add NET_ADMIN --cap-add SYS_PTRACE \
  nicolaka/netshoot:latest

# 2. 进入后即可直接看目标进程、端口和抓包
ps aux
ss -tulnp
tcpdump -i any port 53 or port 8080 -nn -c 30
# 3. 也能透过 /proc/1/root 只读查看原容器文件
ls -la /proc/1/root/app
```

透过 `/proc/<pid>/root` 这个 Linux 内核提供的视图，就算原容器里连 `ls` 和 `cat` 都没有，你依然能完整读取它的配置、证书和打开的文件描述符，而不用在业务镜像里多塞哪怕 1KB 的工具。

## 五、生产集群临时容器调试实战

在 Kubernetes 里，我们没有（也不应该有）节点 SSH 权限，这时候就要祭出 K8s 1.25+ 正式 GA 的杀手级能力：`ephemeral containers`（临时调试容器）。

### 5.1 临时调试容器的注入原理

`kubectl debug` 不会重启业务 Pod，也不会修改 Pod 的 Deployment 定义，而是动态向正在运行的 Pod API 对象里塞入一个临时容器。这个临时容器可以共享指定业务容器的 PID 命名空间和整个 Pod 的网络命名空间，排完障退出后进程就回收，原业务镜像保持绝对纯净。

与直接在 Deployment 里打开 `shareProcessNamespace` 相比，临时容器只在故障发生时按需挂载，平时不会额外暴露进程视图，也避免为了预留诊断能力而在每个生产 Pod 里常驻一个吃内存的 Sidecar 工具箱。

### 5.2 抓包看内存与定位挂死进程

去年我们遇到过一次极诡异的偶发 502：一个 Distroless Go 网关每天下午会间歇卡顿 2 秒，应用日志没有任何报错。靠 `kubectl debug` 挂上 `netshoot`，抓了 30 秒包，10 分钟内就定位到了根因是 CoreDNS 的 `ndots:5` 引发了大量 AAAA/IPv6 查询超时。

```bash
# 1. 给正在运行的零壳 Pod 注入临时调试容器（共享目标 PID）
kubectl debug -it pod/order-svc-7d9f8c-abcde -n prod \
  --image=nicolaka/netshoot:latest \
  --target=order-svc \
  --profile=netadmin

# 2. 在临时容器里查看目标进程打开的句柄与连接
ls -l /proc/1/fd | wc -l
cat /proc/1/net/tcp | head -n 10
tcpdump -i eth0 port 53 -nn -w /tmp/dns.pcap -c 100

# 3. 若需要保留故障现场排查（不碰线上流量），拷贝副本调试
kubectl debug pod/order-svc-7d9f8c-abcde -n prod -it \
  --copy-to=order-svc-debug --container=order-svc \
  --image=gcr.io/distroless/static-debian12:debug -- sh
```

除了抓包，排查句柄泄漏、读取 `/proc/1/environ` 核对注入的环境变量、检查挂载卷权限，全都可以在临时容器里一步完成。下面是一段实际排障时留下的终端片段，可以看到跨容器看 `/proc/1/fd` 有多顺畅。

```text
$ kubectl debug -it order-svc-7d9f -n prod --image=nicolaka/netshoot --target=order-svc
Targeting container "order-svc".
~# ls -la /proc/1/fd | head -n 5
lrwx------ 1 65532 65532 64 Dec 12 14:20 0 -> /dev/null
l-wx------ 1 65532 65532 64 Dec 12 14:20 1 -> pipe:[918273]
lrwx------ 1 65532 65532 64 Dec 12 14:20 7 -> socket:[919402]
~# tcpdump -i eth0 port 53 -nn -c 4
14:20:31.12 IP 10.244.3.18.41202 > 10.96.0.10.53: AAAA? redis.prod.svc.cluster.local.
14:20:36.13 IP 10.244.3.18.41202 > 10.96.0.10.53: AAAA? redis.prod.svc.cluster.local.
```

看到 `14:20:31` 到 `14:20:36` 整整 5 秒的 DNS 超时重传，问题瞬间水落石出，直接在 Pod `dnsConfig` 里把 `ndots` 调成 `2` 就彻底根治。

| 排障手段 | 适用环境 | 是否重启容器 | 是否改原镜像 | 风险等级 | 典型场景 |
| --- | --- | --- | --- | --- | --- |
| `:debug` 变体镜像 | 本地/预发 | 是 | 是 | 低 | 构建期路径、证书排查 |
| Docker 外挂诊断容器 | 单机 Docker | 否 | 否 | 中 | 宿主机级应急抓包/看句柄 |
| `kubectl debug` 临时容器 | K8s 生产 | 否 | 否 | 中 | 在线抓包、DNS/fd 定位 |
| `--copy-to` 副本调试 | K8s 生产 | 否（新 Pod） | 仅副本 | 低 | 启动秒退、需离线复现 |
| 节点 `nsenter` | K8s 运维应急 | 否 | 否 | 高 | API Server 故障兜底 |

### 5.3 权限边界与审计留痕策略

临时调试容器虽然方便，但如果把 `ephemeralcontainers` 的创建权限放给所有人，就等于绕过了只读根文件系统和最小权限原则。

生产 RBAC 里一定要把 `pods/ephemeralcontainers` 单独收口给 SRE 或值班角色，禁止使用 `privileged` profile，并开启 Kubernetes Audit 审计日志，完整记录谁在什么时候向哪个 Pod 注入了什么调试镜像。

```json
{
  "apiVersion": "audit.k8s.io/v1",
  "kind": "Event",
  "level": "RequestResponse",
  "verb": "patch",
  "objectRef": {
    "resource": "pods",
    "subresource": "ephemeralcontainers",
    "namespace": "prod"
  },
  "user": { "username": "sre-oncall" },
  "responseStatus": { "code": 200 }
}
```

## 六、健康检查与可观测性替代方案

去掉了 `curl`、`wget` 和 `sh` 之后，另一个马上报错的地方是容器健康检查。以前写惯了 `exec: ["sh", "-c", "curl -sf http://localhost:8080/healthz"]`，到了 Distroless 里会直接报探针执行失败。

### 6.1 无命令工具如何做存活探针

最推荐的做法是把探针改成平台原生的 `httpGet`、`grpc` 或 `tcpSocket`。这些探针由 Kubelet 直接从宿主侧发起网络探测，完全不需要在容器里 fork 任何子进程，不仅适配零 Shell 镜像，还比 `exec` 省不少 CPU 开销。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: order-svc }
spec:
  template:
    spec:
      securityContext: { runAsNonRoot: true, runAsUser: 65532, fsGroup: 65532 }
      containers:
        - name: order-svc
          image: registry.internal/order-svc:1.4.0
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          livenessProbe:
            httpGet: { path: /healthz, port: 8080 }
            initialDelaySeconds: 5
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
          volumeMounts: [{ name: tmp, mountPath: /tmp }]
      volumes: [{ name: tmp, emptyDir: { sizeLimit: 128Mi } }]
```

如果你用的是 `docker-compose`（不支持 `httpGet` 原生探针），可以在主程序里内置一个轻量子命令，例如 `ENTRYPOINT ["/app/server"]`，`healthcheck` 调用 `["CMD", "/app/server", "healthcheck"]`。Python 服务也可以用自带解释器直接发请求，零外部依赖。

```python
import sys, urllib.request

try:
    with urllib.request.urlopen("http://127.0.0.1:8000/healthz", timeout=2) as r:
        sys.exit(0 if r.status == 200 else 1)
except Exception:
    sys.exit(1)
```

这样既保留了 `HEALTHCHECK` 的兼容性，又不需要为了探针强行往镜像里塞 `curl`。

### 6.2 指标日志与崩溃转储怎么接

生产环境其实应该“尽量不靠进容器排障”，而是让可观测性替你说话。切换到 Distroless 前，建议补齐三件事：

1. 所有日志输出结构化 JSON 到 `stdout/stderr`，由节点级 Fluent Bit/Vector 统一采集，避免依赖容器内本地日志文件。
2. 暴露 Prometheus `/metrics` 端点（Go 顺便把 `pprof` 挂在仅内网可达的管理端口上），遇到 CPU 飙高或内存泄漏直接远程采 profile，不用进容器。
3. 开启链路追踪（OpenTelemetry）和优雅退出信号处理（正确响应 `SIGTERM`），因为极简镜像里没有 `tini` 或 `bash` 帮你转发信号。

我们的实践是把 Pod 的 `terminationGracePeriodSeconds` 设为 30 秒，应用收到 `SIGTERM` 后立刻摘除就绪探针状态并等待在途请求完成。由于 Distroless 直接以二进制作为 PID 1 运行，只要代码里正确注册了信号监听，停机发版反而比套了 Shell 脚本的传统镜像更干净、不会误吞信号。

对于关键的在线计算服务，我们还会在启动参数里预留只读开关，遇到内存异常上涨时直接通过内网端口抓取 `pprof` 或核心指标快照，真正做到“平时零工具常驻，排障有据可查”。

## 七、落地踩过的六个高频实战坑

迁移 12 个微服务的两周里，我们几乎把该踩的坑都踩了一遍。提前对照这张表扫雷，能帮你少走不少弯路。

### 7.1 动态库与权限导致的启动秒退

Distroless 启动失败最常见的表现就是 `CrashLoopBackOff` 加一行简短的 `no such file or directory` 或 `permission denied`。因为没有 Shell 进不去，第一时间要么在构建阶段 `ldd` 检查依赖，要么用 `kubectl debug --copy-to` 换 `:debug` 镜像起副本复现。

### 7.2 调试结束遗留权限与资源泄露

临时容器在 Pod 整个生命周期里不会自动销毁，如果有人在生产抓完包忘了删文件，或者往 `/tmp` 写了几百 MB 的 `pcap`，可能会触发节点磁盘压力驱逐。因此 `tcpdump` 务必加上 `-c` 限制包数量，抓完分析完毕及时清理临时文件。

| 编号 | 高频实战坑 | 典型报错/现象 | 根因 | 解决方案 |
| --- | --- | --- | --- | --- |
| 1 | CGO 未关却用 `static` | `exec /app: no such file or directory` | 缺少动态链接器 `ld-linux` | 设 `CGO_ENABLED=0` 或换用 `base` 镜像 |
| 2 | `ENTRYPOINT` 用 Shell 写法 | `exec: "sh": executable file not found` | 镜像无 `/bin/sh` | 改用 JSON exec 数组形式传参 |
| 3 | 非 root 绑 80 端口失败 | `bind: permission denied` | UID 65532 无特权端口权限 | 改监听 `8080` 由 Service/Ingress 映射 |
| 4 | 写日志或临时文件报错 | `read-only file system` | `readOnlyRootFilesystem` 或无写权限 | 日志走 `stdout`，临时目录挂载 `emptyDir` |
| 5 | 探针继续调 `curl` 失败 | `Unhealthy: exec curl not found` | 镜像里移除了外部命令工具 | 改用 `httpGet`/`grpc` 或程序内置子命令 |
| 6 | `:debug` 镜像误推上生产 | 安全扫描再次爆出工具 CVE | CI 未拦截调试标签 | 流水线禁止生产构建引用 `:debug` 变体 |

## 八、上线前逐项核对的检查清单

准备把第一个核心服务切到 Distroless 之前，建议拉上研发、SRE 和安全同学把下面这张表过一遍。

| 维度 | 检查项 | 验收标准 | 责任方 |
| --- | --- | --- | --- |
| 构建规范 | 采用多阶段构建且 `ENTRYPOINT` 为 exec 数组 | 无 `/bin/sh -c`，无构建期工具残留 | 研发 |
| 运行底座 | 按静态/动态依赖正确选 `static`/`base`/`cc` | 本地及预发 `ldd` 检查无缺失库 | 研发/运维 |
| 最小权限 | 使用 `:nonroot`（65532），开启只读根文件系统 | 业务监听非特权端口，`drop: ["ALL"]` | 运维/安全 |
| 安全门禁 | CI 接入 Trivy/Grype 漏洞扫描与禁 `:debug` 检查 | HIGH/CRITICAL 归零，无调试镜像混入 | 安全/DevOps |
| 证书与时区 | 私有 CA 与 `tzdata` 权限正确（可读） | 外部 HTTPS 调用与日志时间均正常 | 研发/运维 |
| 探针改造 | 存活/就绪探针已迁移为 `httpGet` 或内置命令 | 无依赖 `curl`/`wget`/`sh` 的探针 | 运维/研发 |
| 可观测性 | 结构化日志走标准输出，指标/pprof 可远程采 | 不进容器即可定位慢请求与内存波动 | 研发/SRE |
| 排障演练 | 预发验证 `kubectl debug` 与 RBAC 审计告警 | 值班同学可 5 分钟内注入并看到抓包结果 | SRE/安全 |

极简镜像不是把开发者关进小黑屋，而是把“运行”和“调试”彻底解耦。平时生产环境跑着零 Shell、零多余依赖的干净容器，真正出故障时再按权限审计动态挂上诊断工具，这才是云原生时代兼顾安全与可维护性的正确姿势。
