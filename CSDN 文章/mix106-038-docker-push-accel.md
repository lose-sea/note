# Docker 镜像推送加速实战：分层上传与断点续传

> 周五傍晚发版窗口，CI 流水线卡在 `docker push` 整整 26 分钟，最后因为跨国链路丢包报 `unexpected EOF` 失败。回滚重跑后，前面已经传完的 1.8GB 层又要重新开始。
>
> 我们后来才弄清楚，不是带宽不够，而是构建缓存失效把 14 层全打穿了，加上 Registry 前置网关 30 秒读超时，大层反复重传。把分层复用、内网代理和分块续传一起改完，同一套服务从 26 分钟降到了 2 分 40 秒。
>
> 这篇我把那次故障之后反复验证的分层分析、Registry 加速部署、断点续传配置与六个高频坑全盘托出，所有参数与脚本都可以直接复用。

Docker 镜像推送看起来只是 CI 里的一行命令，真出问题时却能把整个发布节奏拖垮。尤其是微服务集群动辄单次发版二三十个镜像，每个镜像只要多传几百兆无用层，跨境出口带宽就会被瞬间打满。下面从一次真实的超时故障说起，再逐层拆解怎么把推送耗时压进去。

## 一、CI 推送超时的真实故障复盘

### 1.1 超时现场与错误日志

那次故障发生在周五 17:40，发布窗口只有 40 分钟。前端网关服务的 `docker push` 在推送到海外 Registry 时反复卡住，日志里不断出现写入 256MB 大层后连接重置的报错，重试三次依然失败，直接阻塞了后续六个服务的更新。

排查时我先确认了出口带宽只有 80Mbps 且存在 3% 到 5% 的丢包，但这不足以解释为什么耗时从平时的 4 分钟涨到 26 分钟。继续看构建日志，我发现团队当天升级了一个基础镜像版本，把 Python 依赖编译工具链从镜像里换了目录布局，导致后续 11 个指令层的缓存全部失效。

更糟的是，我们故意把 `COPY . .` 放在了 `RUN pip install` 前面，每次只要改一行 README，前面缓存全部作废。等于每次发版都在重新生成接近 1.1GB 的重复层，而 Registry 远端只能按层摘要去重，只要内容变了就全量重传。

```text
Step 8/15 : COPY . /app
 ---> 7f9a12c4d8e1
Step 9/15 : RUN pip install --no-cache-dir -r requirements.txt
 ---> Running in 2b41c8a90e11
Pushing 1.2GB layer to registry.example.com/app/gateway:v2026.12.28
9f8d3c2a1b0e: Retrying in 5 seconds (unexpected EOF)
9f8d3c2a1b0e: Retrying in 4 seconds (http: server closed idle connection)
error parsing HTTP 408 response body: invalid character 'P' looking for beginning of value
CI_JOB_FAILED: step_script timeout after 1500s (exit code 1)
```

### 1.2 四重根因叠加复盘

事后复盘，那次超时是四个因素叠加起来的：第一，`COPY . .` 在依赖安装之前，破坏了层缓存；第二，`.dockerignore` 没排除本地 `.venv` 和测试数据，上下文凭空多出 780MB。

第三，直连海外 Registry 没有内网缓存代理；第四，CI Runner 设置的网络超时过短，碰到 256MB 大层中断后整层重来。

| 故障阶段 | 现象 | 当时误判 | 实证根因 | 治理措施 |
|---|---|---|---|---|
| 首次推送 0 至 9 分钟 | 进度条停在 256MB 层 | 怀疑 Registry 故障 | 每层平均 180MB 且无复用 | 层缓存重建并合并小层 |
| 重试阶段 | `unexpected EOF` 反复出现 | 怀疑 runner 内存不足 | 丢包 4% 叠加 30s 超时 | 启用分块并发与内网代理 |
| 缓存失效阶段 | 每次发版推 1.2GB | 怀疑基础镜像被改 | `COPY . .` 在依赖之前 | 调整 Dockerfile 指令顺序 |
| 恢复阶段 | 耗时降回 2 分 40 秒 | 以为只是偶然波动 | 远端命中率提升至 92% | 固化 CI 推送校验与重试 |

## 二、镜像分层与内容寻址上传机制

### 2.1 内容寻址的传输逻辑

要加速推送，先得明白 Registry 到底在传什么。Docker 推送并不是把整个镜像 tar 打包传上去，而是把镜像清单、配置文件和每一层 tar 压缩包拆开，每一层用 SHA256 摘要做内容寻址，先问 Registry 有没有这个摘要，没有才真正上传。

这意味着决定推送速度的不只是总大小，还有“未命中层的数量”和“单层体积”。如果一层只有 2MB，花在建立连接、协商和校验上的固定开销可能比传输本身还大；反过来，如果一层高达 600MB，一旦中途断开 4%，前面 576MB 的时间和带宽就全浪费了。

### 2.2 层摘要与清单提交

此外，镜像清单本身很小，只有几 KB，但它是最后提交的。所有层都上传成功并通过 `HEAD /v2/<repo>/blobs/<digest>` 确认存在后，CI 才发起 `PUT /v2/<repo>/manifests/<tag>` 写入标签。因此常见的“前面全成功了，最后一步失败”，往往是权限或网络抖动导致清单提交失败。

另一个影响命中率的机制是 gzip 压缩。传统 Docker daemon 在推送前压缩未压缩层，不同机器的 zlib 版本或压缩参数差异会导致摘要变化，明明内容一样却无法命中远端缓存。使用 `buildx` 配合 `oci` 格式和固定压缩级别后，多台 Runner 构建同一提交的层摘要可以保持一致。

把上述检查与上传步骤串起来，就能直观看到瓶颈通常落在哪一段：

```mermaid
flowchart LR
    A[CI 构建镜像] --> B[计算各层摘要]
    B --> C{远端是否已存在}
    C -- 是 --> D[跳过上传并 HEAD 校验]
    C -- 否 --> E[分块 PATCH 上传]
    E --> F{连接是否中断}
    F -- 否 --> G[PUT 提交层摘要]
    F -- 是 --> H{分块偏移可续传}
    H -- 是 --> E
    H -- 否 --> I[退避后整层重传]
    G --> J[PUT 提交 Manifest]
    D --> J
```

图中最容易出问题的是分块上传后的中断分支，它决定了丢包时是只补最后一小段，还是把几百兆整层重来；而摘要命中环节，则完全取决于下一节的 Dockerfile 分层设计。

| 上传阶段 | 协议动作 | 数据量级 | 失败常见原因 | 加速关键点 |
|---|---|---|---|---|
| 检查本地层 | 计算并与远端比对摘要 | 每层 32B 摘要 | 摘要不一致导致假未命中 | 固定压缩器与 buildx 参数 |
| 上传层数据 | `PATCH` 分块流式上传 | 层大小 5MB 至 500MB | 网关超时、丢包中断 | 拆分大层、调分块与并发 |
| 校验层存在 | `HEAD /v2/.../blobs/sha256` | 几乎为零 | 代理缓存未回源生效 | 确认代理支持 HEAD 直通 |
| 提交清单 | `PUT /v2/.../manifests` | 通常小于 10KB | 权限不足、标签被占用 | 独立重试与令牌刷新 |

了解了这个流程，你就能理解为什么“总镜像 1.5GB”不等于“每次推 1.5GB”。只要基础层和依赖层稳定不变，日常代码发布实际上只需推最后 20MB 至 50MB 的应用层，耗时自然能从二十多分钟压缩到两三分钟。

## 三、构建端缓存与分层复用优化

### 3.1 指令顺序与缓存复用

加速推送的第一杠杆永远在构建端：尽量让频繁变化的层小，让稳定不变的层大。我在多个项目落地后的统一规律是，把 `Dockerfile` 按“变化频率从低到高”倒排，并把依赖清单单独 `COPY` 后再安装依赖。

以 Python 和 Node.js 服务为例，先拷贝 `requirements.txt` 或 `package.json` 与锁文件，再执行依赖安装，最后才拷贝业务源码。这样日常改业务代码只影响最后一两层，前面动辄几百兆的依赖层全部命中缓存。多阶段构建还能把编译期工具链彻底剥离出最终镜像。

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --prefix=/install --no-compile -r requirements.txt

FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY --from=builder /install /usr/local
COPY app/ ./app/
EXPOSE 8000
USER 10001:10001
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 3.2 上下文清理与瘦身层

光改顺序还不够，`.dockerignore` 必须严格治理。那次故障里，本地虚拟环境和日志目录被一起打包进上下文，不仅让构建变慢，还会让构建缓存哈希跟着无关文件波动。我的习惯是把所有非运行必需目录统统写进忽略清单。

另外，`apt` 或 `yum` 安装时一定要加 `--no-install-recommends` 并清理 `/var/lib/apt/lists`，且把安装与清理写在同一个 `RUN` 层里。否则即使删除文件，中间层里的缓存依然会被打进镜像，平白多出 100MB 到 200MB 无法复用的垃圾层。

对 Java 和 Go 这类产物体积大的项目，建议把编译产物单独放到最后两层。例如 Spring Boot 的 `BOOT-INF/lib` 与业务 `classes` 分开拷贝，利用 Spring Boot Layertools 分层，业务代码变更时远端只重传几兆字节，效果立竿见影。

## 四、Registry 代理与内网加速部署

构建端优化后，下一道瓶颈就在网络链路。如果 CI Runner 在华东机房、目标 Registry 在海外或跨云，即使每一项优化到位，公网抖动仍会频繁打断大层上传。最稳妥的做法是在内网部署一层 Registry Pull-through 或 Harbor Proxy Cache，让上传走内网、缓存命中走本地。

### 4.1 代理网关流式转发

我们最初用单个 Nginx 七层代理转发到远程 Registry，结果发现了问题：Nginx 默认按短连接和默认缓冲读取响应体，大层 `PATCH` 分块在 30 秒无数据时直接被切断，CI 收到的就是莫名其妙的 408 或 502。后来把关键超时、缓冲和分块转发显式放开，并把代理节点放在 CI 同可用区。

```nginx
upstream registry_upstream {
    server 10.20.8.15:5000 max_fails=3 fail_timeout=10s;
    keepalive 64;
}
server {
    listen 443 ssl;
    server_name registry.internal.example.com;
    client_max_body_size 0;
    proxy_request_buffering off;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    location /v2/ {
        proxy_pass http://registry_upstream;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
        proxy_buffering off;
    }
}
```

### 4.2 缓存仓库选型对比

网关之外，真正承载镜像存储的 Registry 或 Harbor 实例也要调参。默认的 `distribution` 配置适合小规模试跑，面对几十个并发 CI 推大层时，文件系统写入与 GC 很容易卡顿。我们最终把存储后端换为对象存储加本地缓存，并显式调大分块临时目录所在磁盘的 `max_upload_parts` 与超时窗口。

```ini
# /etc/distribution/config.yml 关键调优片段
version: 0.1
storage:
  filesystem:
    rootdirectory: /var/lib/registry
    maxthreads: 100
  delete:
    enabled: true
http:
  addr: :5000
  relativeurls: false
  draintimeout: 60s
validation:
  disabled: false
notifications:
  endpoints:
    - name: internal-audit
      url: http://10.20.9.21:9000/events
      timeout: 2s
      threshold: 5
```

如果预算允许，直接用 Harbor 做 Proxy Cache 更省心。它自带层去重、配额、垃圾回收和远程仓库预拉取能力：首次拉取公共服务镜像后缓存在本地，后续相同摘要直接命中。我们实测把一套 1.2GB 的基础镜像预热后，跨区出口流量下降 78%。

| 加速方案 | 部署成本 | 适用场景 | 首推命中时延 | 主要限制 |
|---|---|---|---|---|
| 公网直连原 Registry | 零 | 偶尔发版的小团队 | 受出口带宽与丢包影响 | 大层频繁断连重传 |
| 内网 Nginx 反代缓存 | 低 | 固定远端、上传为主 | 中等 | 需手调超时与流式转发 |
| Harbor Proxy Cache | 中 | 混合拉取与镜像预热 | 首次稍慢、后续秒级 | 需额外磁盘与 GC 维护 |
| 多地域双主同步 Registry | 高 | 全球多机房高频发布 | 本地最快 | 同步冲突与运维复杂度高 |

选择方案时不要盲目追求架构花哨。我们的判断标准很朴素：如果 CI 与 Registry 的网络 RTT 超过 80ms 或丢包超过 1%，优先上同地域缓存代理；如果只是偶尔发版、镜像层早已稳定，先把 Dockerfile 和上下文清理做好，性价比更高。

## 五、断点续传与分块并发上传调优

### 5.1 分块续传与并发调参

很多人以为 `docker push` 天然支持断点续传，其实准确说它支持的是“层内分块续传”与“层间已完成跳过”。Registry 的 Blob Upload API 允许客户端先 `POST` 创建上传会话，再用 `PATCH` 携带 `Content-Range` 持续追加分块，最后 `PUT` 携带总摘要提交完成。

理想情况下，中断后客户端只需从已确认偏移量继续传剩余分块。但现实中为什么经常看到重头再来？原因通常有两个：一是代理或网关把 `PATCH` 请求缓冲到内存再转发，断线时服务端没落盘，客户端拿到的 `Range` 进度回退到零；二是不同客户端实现（老版本 docker 与 buildkit）对默认分块大小和重试策略不一致。

### 5.2 增量补传命令实践

针对这个问题，我在 CI 里做了两层改造。第一层是在 daemon 和 buildx 侧开启现代构建器、收敛并发上传数，避免一个小 Runner 同时推四个大层把出口打满反而集体超时；第二层是在流水线外层加指数退避重试，并利用 `crane` 或 `skopeo` 做推送前检查与增量补传。

```json
{
  "registry-mirrors": ["https://registry.internal.example.com"],
  "max-concurrent-uploads": 3,
  "max-concurrent-downloads": 5,
  "features": { "containerd-snapshotter": true },
  "storage-driver": "overlay2",
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 65535, "Soft": 65535 }
  },
  "log-driver": "json-file",
  "log-opts": { "max-size": "20m", "max-file": "3" }
}
```

注意 `max-concurrent-uploads` 不是越大越快。在 80Mbps 的出口上，我们实测并发 1 到 2 时单个大层能吃到全部带宽，耗时最短；并发调到 6 时每个分块都变慢，TCP 超时重传叠加，总耗时反而多出 35%。因此这个值要结合 Runner 出口带宽定，通常 2 至 3 是稳妥区间。

```bash
# 开启 buildx 容器驱动并固定压缩级别，提升跨 Runner 缓存命中
docker buildx create --name ci-builder --driver docker-container --use
docker buildx inspect --bootstrap
# 使用 registry cache 持久化中间层，减少重复构建与推送
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --cache-from type=registry,ref=registry.internal.example.com/app/gateway:buildcache \
  --cache-to type=registry,ref=registry.internal.example.com/app/gateway:buildcache,mode=max \
  -t registry.internal.example.com/app/gateway:${CI_COMMIT_SHORT_SHA} \
  --push .
# 若推送中断，先查看本地镜像某层的远端存在情况
crane manifest registry.internal.example.com/app/gateway:${CI_COMMIT_SHORT_SHA} >/dev/null 2>&1 \
  && echo "push already complete" || echo "need retry"
```

对于特别大的模型或数据层，单层超过 1GB 时，我会推荐拆分成多个小 tar 层或在业务侧按需挂载对象存储，而不是塞进 Docker 层。如果确实无法拆分，则优先保证 Registry 前置代理支持流式追加分块，并把分块上传会话保留时间调到至少 24 小时，防止夜间任务中断后第二天重传。

另外，多阶段构建生成的中间层默认不会推送到远端，只会推最终镜像包含的层。如果发现最终镜像里还有巨大的缓存层，先检查是否有 `COPY --from` 误拷了整个编译目录；这种事在我们项目里出现过两次，直接把镜像从 420MB 吹到了 1.9GB。

## 六、大镜像瘦身与多阶段重构实践

再好的传输优化也架不住镜像本身虚胖。我接手过一个历史镜像，单镜像 2.4GB，其中编译工具链占了 900MB、测试夹具和样本数据占了 600MB、重复依赖占了 400MB。把它瘦身到 310MB 后，即使不做任何网络加速，推送时间也缩短了将近八成。

### 6.1 层体检与大镜像瘦身

瘦身的第一步是做体检，不要凭感觉删文件。我会分别查看当前镜像各层大小和基础镜像版本，找出“占比最大且最不常变”的层，再判断它能否移到独立基础镜像或改为运行时挂载。常用命令如下，一条查层明细，一条查实际变化内容。

```python
import json, sys
import subprocess as sp

def verify_image(img: str) -> None:
    fmt = "{{json .RootFS.Layers}}"
    out = sp.check_output(["docker", "image", "inspect", img, "-f", fmt], text=True)
    ls = json.loads(out)
    print(img, "layers=", len(ls))
    for i, d in enumerate(ls, 1):
        print(f"  {i:02d} {d[:20]}")
    r = sp.run(["crane", "manifest", "--platform", "linux/amd64", img],
               capture_output=True, text=True)
    if r.returncode:
        raise SystemExit("remote manifest missing")
    rls = json.loads(r.stdout).get("layers", [])
    print("remote layers=", len(rls), "MB=", round(sum(x["size"] for x in rls) / 1048576, 1))

if __name__ == "__main__":
    verify_image(sys.argv[1])
```

瘦身的核心手段有四条，我按收益从高到低排列：第一，用多阶段构建剔除编译工具和头文件包，通常可省 40% 至 60% 体积；第二，换用更小的基础镜像，比如 Debian slim 或 distroless；第三，合并清理 `RUN` 层，避免删除文件仍残留在上层；第四，剥离测试数据、源码映射和文档。

需要提醒的是，不要为了极致体积把 CA 证书、时区数据或 `tini` 这类基础依赖也删掉，否则运行时排查网络和僵尸进程会让你多花十倍时间。我们的原则是：保留时间区数据库、根证书和最小信号转发器，其余一律按需安装。

### 6.2 层数量与基础镜像取舍

此外，镜像体积和层数量要平衡。虽然层多方便复用，但清单和元数据会增长，一些老旧 Registry 在超过 128 层时拉取性能明显变慢。我们一般把最终运行镜像控制在 8 到 15 层之间，既不臃肿也能维持较高的缓存命中率。

## 七、六个高频坑与流水线兜底策略

### 7.1 流水线重试与兜底模板

即使优化全部做完，CI 流水线在高峰期仍会遇到偶发失败。与其让研发手动重跑，不如把重试和兜底写进流水线。下面这条 GitLab CI 片段展示了如何把 buildx 缓存、内网 Registry、失败重试和超时保护组合在一起。

```yaml
variables:
  DOCKER_BUILDKIT: "1"
  REGISTRY: "registry.internal.example.com"
  IMAGE: "$REGISTRY/app/order-api:$CI_COMMIT_SHORT_SHA"

build_and_push:
  stage: package
  timeout: 20m
  retry:
    max: 2
    when:
      - runner_system_failure
      - stuck_or_timeout_failure
      - script_failure
  script:
    - docker buildx build
        --cache-from type=registry,ref=$REGISTRY/app/order-api:buildcache
        --cache-to type=registry,ref=$REGISTRY/app/order-api:buildcache,mode=max
        -t $IMAGE --push .
    - docker buildx imagetools inspect $IMAGE
  rules:
    - if: '$CI_COMMIT_BRANCH == "main" || $CI_COMMIT_TAG'
```

### 7.2 六个高频坑对照清单

在落地过程中，下面六个高频坑反复出现在不同团队里，几乎每一条都会让“看起来已经加速”的方案一夜回到解放前，提前规避能省下大量排查时间。

| 序号 | 高频坑 | 典型现象 | 根因分析 | 可执行修复办法 |
|---|---|---|---|---|
| 1 | `COPY . .` 位于依赖安装前 | 改一行代码推 1GB | 后续所有层缓存失效 | 先拷贝锁文件装依赖再拷源码 |
| 2 | `.dockerignore` 缺失 | 构建上下文暴涨 | 把 `.git`、虚拟环境打进包 | 流水线校验上下文大小上限 |
| 3 | 代理缓冲上传请求 | 大层频繁 408 或重传 | Nginx 默认缓冲与短超时 | 关闭 `proxy_request_buffering` |
| 4 | 并发上传数开太大 | 出口拥塞、总耗时反增 | 多路 TCP 互相抢占带宽 | 设为 2 至 3 并测出口基线 |
| 5 | 未固定压缩器版本 | 多 Runner 层摘要不一致 | 压缩实现或参数有差异 | 统一 buildx 版本与压缩级别 |
| 6 | 忽略清单最后提交失败 | 层全传完仍报 push 失败 | 标签权限或临时令牌过期 | 清单阶段单独重试并刷新登录态 |

流水线兜底不仅是重试，还要能做“增量补传”。如果一次推送在 90% 进度失败，第二次执行时应确保已上传的相同摘要层能够被远端 `HEAD` 命中，而不是因为使用了临时构建缓存导致重新生成摘要。固定 Runner 镜像版本与构建参数，是保证这一点的前提。

还有一个运维层面的细节：定期清理 Registry 垃圾回收后的悬空层，但要避开 CI 发布高峰，并且清理前确认没有构建缓存引用。我们有一次在工作日中午跑了全量 GC，结果正在推送的镜像因为临时 blob 被扫描删除而失败，最后把 GC 固定到凌晨 3 点执行才稳定下来。

## 八、上线前检查清单与效果验收

### 8.1 发布前检查清单核对

每次调整 Dockerfile、CI 推送参数或 Registry 代理配置，我都会按下述清单逐项核对，避免改好了 A 项却把 B 项弄坏。这份清单已经嵌到我们的发布模板里，评审时逐行打勾即可。

| 检查项 | 验收标准 | 验证方式 | 负责角色 |
|---|---|---|---|
| 分层顺序与缓存命中 | 代码改动只触发最后 1 至 2 层重传 | 对比 `docker history` 与远端推送日志 | 开发 |
| 构建上下文体积 | 排除工具链后压缩前 ≤ 20MB | 检查发送累加上下文大小 | 开发 |
| 最终镜像瘦身效果 | 业务镜像 ≤ 350MB 且层数 8 至 15 | `docker image inspect` 统计 | 架构 |
| 内网代理流式转发 | 500MB 层断网重连不丢已传分块 | 预发注入丢包与超时演练 | 运维 |
| 并发与重试配置 | `max-concurrent-uploads` 为 2 至 3 | 压测出口带宽与总耗时 | SRE |
| Registry 回滚与 GC | 凌晨执行且保留近 7 天构建缓存 | 查看 GC 日志与磁盘水位 | 运维 |

### 8.2 连续观测与耗时验收

效果验收不能只看一次成功耗时，我一般连续追踪十个工作日的数据，对比 P50 与 P95 推送耗时。改造前我们的 P95 是 18 分钟，改造后稳定在 3 分钟以内，大版本升级窗口的推送峰值也不再触发出口带宽告警。

最后留一条务实建议：如果你们现在正被 `docker push` 拖慢，先别急着换工具或买专线。用半天时间查清三件事——上下文有多大、日常发布到底在重传哪几层、代理有没有按流式透传——通常就能拿回八成以上的提速收益，剩下两成再靠缓存代理和分块续传兜底。
