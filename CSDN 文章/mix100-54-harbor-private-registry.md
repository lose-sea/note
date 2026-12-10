# Harbor 私有镜像仓库实战：多架构镜像、签名验证与离线分发

> 公有仓库只解决"把镜像放上去"，解决不了"谁能放、放的什么、怎么证明没被改过、断网怎么拿到"。本文用一套可落地的 Harbor 方案，把权限、多架构、签名、复制、回收、备份串成完整链路。

## 为什么公有仓库不够用

### 公有仓库的三大硬伤

公开镜像仓库用起来很爽，但把它当成企业生产环境的唯一镜像来源，迟早要还债。

限流不是偶发事件，而是公有仓库的默认规则。你的集群规模越大，撞上天花板的概率越高。

最直接的痛点是限流。Docker Hub 对匿名拉取限制为每 6 小时 100 次，认证用户 200 次。

一个稍微上点规模的 Kubernetes 集群，节点冷启动或批量扩缩容时，几分钟就能把额度打光。

结果就是 `ImagePullBackOff` 刷屏，而你在深夜里只能干等额度恢复。

更麻烦的是限流常常带有随机性。同一批节点里，有的拉到了镜像，有的被拒绝，集群进入半健康状态。

这种状态比整体故障更难排查，因为监控看板上只看得到零星报错，很容易被当成偶发抖动。

去年见过一个团队，把生产集群的镜像源直接指向 Docker Hub。

一次上游限流导致 30 多个节点同时卡住，扩容变成了缩容。

故障持续了 4 个小时，根因不是代码，而是那行没人 review 的 `imagePullPolicy: Always`。

事后复盘发现，团队连一份本地镜像副本都没有。所有回滚方案都依赖公网，而公网当时是他们最缺的资源。

合理的做法是：公有仓库当"水源"，Harbor 当"水库"。

水从外面来，但经过过滤、检测、签名之后，再供内部使用。

这套"水库"模型还能把外部变更和内部交付解耦。上游删标签、改镜像、限流，都不会直接打穿到生产集群。

### 供应链攻击的真实路径

第二个痛点是供应链。你以为拉的是 `nginx:latest`，实际上每次拉取拿到的可能是完全不同的镜像。

标签是可变的，今天指向 A 镜像，明天就可能指向 B 镜像。

更危险的是依赖链：基础镜像里任何一个层被投毒，你的生产环境就成了攻击者的跳板。

攻击者不需要攻破你的集群，只要拿到上游镜像的发布权限，在基础镜像里塞一个反向 shell。

你的 CI 每次构建都会把这段代码带进生产镜像。

更隐蔽的做法是抢注相似名称的仓库，等开发者手滑输错名字时，被拉下来的就是恶意镜像。

这类攻击不依赖零日漏洞，只依赖人的疏忽和自动化的惯性。一旦进入 CI 缓存，它会随着每次构建被反复放大。

如果你没有自己的签名体系，连"镜像被换过"都发现不了。

真正可怕的攻击不会让服务立刻崩溃，而是安静地待在生产环境里，等一个更有价值的时机。

### 合规与审计的硬要求

第三个痛点是合规。等保、GDPR、行业监管都要求你能回答三个问题：

镜像从哪来、谁推的、推完之后有没有被改过。

公有仓库的公共命名空间给不了你这些答案，私有仓库的审计日志才是合规检查时的硬证据。

审计时最常被问到的是"这个镜像是谁在什么时候推的"。

如果你的回答是"大家都用了 admin 账号"，那整改项就等着你吧。

真正合规的仓库要能给出一条完整证据链：谁触发构建、谁推送、签名的公钥是谁、何时被谁拉取。

Harbor 的操作日志能精确到项目、机器人账号、摘要和时间戳，这是公有仓库给不了的。

| 维度 | 公有仓库 | 自建 Harbor |
| --- | --- | --- |
| 拉取限流 | 匿名 100 次/6h | 内网带宽自定 |
| 网络依赖 | 必须公网 | 可完全离线 |
| 权限粒度 | 账号级 | 项目 + 角色 + 机器人 |
| 镜像溯源 | 无审计 | 操作日志全留存 |
| 供应链验证 | 基本没有 | Cosign + 策略阻断 |
| 合规审计 | 难 | 原生支持 |

## Harbor 架构与部署模式

### 核心组件职责拆分

Harbor 不是一个单体程序，而是一组各司其职的组件协同工作。

理解每个组件的边界，才能在出问题时快速定位，而不是对着 `docker compose logs` 发呆。

| 组件 | 职责 | 故障影响 |
| --- | --- | --- |
| nginx | 反向代理，统一入口 | 全站不可访问 |
| core | API、UI、鉴权、项目模型 | 管理功能瘫痪 |
| registry | 真正存储镜像层与清单 | 推拉全部失败 |
| jobservice | 复制、GC、扫描等异步任务 | 任务堆积不执行 |
| trivy-adapter | 漏洞扫描插件 | 扫描结果为空 |
| postgresql | 元数据持久化 | 项目与用户数据丢失风险 |
| redis | 会话与任务缓存 | 登录态异常 |

一次 `docker push` 的路径是这样的：请求先到 nginx，转发给 registry。

registry 校验 token 时需要回调 core，core 查 PostgreSQL 确认权限。

推送完成后，如果配置了自动扫描，jobservice 会把任务丢给 trivy-adapter。

任何一环掉链子，你看到的错误都可能只是笼统的 `denied`。

排障时建议按"入口→鉴权→存储→异步任务"的顺序逐层验证，不要一上来就重启容器。

nginx 还承担了 token 服务的对外入口。

很多诡异的 401 错误，最后查出来是 nginx 的 header 转发配置漏了 `Authorization`。

排障时先看 nginx access log，比直接翻 core 日志效率高得多。

如果 access log 里返回码是 401，优先查 token 服务与 header 转发；如果是 502，再去看 core 或 registry 是否健康。

trivy-adapter 的漏洞库需要定期更新，内网环境要单独配离线漏洞库源。

否则扫描结果永远停留在安装那天，给你一种"很安全"的错觉。

扫描报告应该和签名一起留档，审计时它可以证明某个版本上线前确实做过漏洞筛查。

```mermaid
flowchart LR
    Dev[开发者] -->|docker push| Nginx
    Nginx --> Core[Core 鉴权]
    Core --> DB[(PostgreSQL)]
    Core -->|签发 token| Nginx
    Nginx --> Reg[(Registry 存储)]
    Reg --> JS[Jobservice]
    JS --> Trivy[Trivy 扫描]
    JS --> Rep[复制任务]
    K8s[Kubernetes] -->|docker pull| Nginx
    Nginx -->|校验签名| Core
    Nginx --> Reg
    Rep --> Edge[边缘 Harbor]
```

### 三种部署模式选型

Harbor 官方提供三种安装方式，选错模式会给后续运维埋雷。

| 模式 | 适用场景 | 优点 | 代价 |
| --- | --- | --- | --- |
| 在线安装包 | 有公网、图省事 | 一条命令起 | 依赖外网下载镜像 |
| 离线安装包 | 内网/气隙环境 | 全量镜像打包 | 包体积大，升级需换包 |
| Helm Chart | Kubernetes 环境 | 声明式、易扩缩 | 需要存储类与 Ingress 配合 |

生产环境务必外置 PostgreSQL 与 Redis，或用具备备份能力的 StorageClass。

镜像数据卷建议单独挂载，不要和系统盘混在一起。系统盘重建频繁，混放会让备份策略变得极其脆弱。

Harbor 自带的数据库容器适合评估环境，一旦数据卷丢失，项目与机器人账号都要重建。

另外 `harborAdminPassword` 不要留在 Git 仓库里，用 Helm 的 `--set-file` 或外部密钥管理注入。

离线安装包并不是把在线包的镜像简单 dump 出来，而是包含了完整的依赖矩阵。

升级时必须使用对应版本的离线包，混用版本会导致 jobservice 与 core 的 API 不兼容。

```yaml
# values.yaml 关键片段
expose:
  type: ingress
  tls:
    enabled: true
  ingress:
    hosts:
      harbor.example.com:
        paths:
          - /harbor
harborAdminPassword: "ChangeMe2026!"
persistence:
  enabled: true
  persistentVolumeClaim:
    registry:
      size: 500Gi
    postgresql:
      size: 20Gi
trivy:
  enabled: true
  skipUpdate: false
```

## 项目级权限与机器人账号

### 项目与角色的映射

Harbor 的权限模型是"用户 → 项目 → 角色"，不是全局授权。

这种设计让不同团队共用一个 Harbor 实例时，彼此看不见对方的镜像。

项目是 Harbor 里最核心的隔离边界。

同一个实例里可以有 `core-platform`、`pay-service`、`data-lab` 三个项目，各自有独立的成员与复制规则。

跨项目拉取需要显式配置代理缓存或复制，默认是互相不可见的。

| 角色 | 拉取 | 推送 | 管理成员 | 典型人群 |
| --- | --- | --- | --- | --- |
| 访客 | ✅ | ❌ | ❌ | 测试、外部协作 |
| 开发者 | ✅ | ✅ | ❌ | 业务研发 |
| 维护者 | ✅ | ✅ | ✅ | 项目 Owner |
| 项目管理员 | ✅ | ✅ | ✅ | 平台运维 |

给开发者的最小权限是"开发者"，不要图省事直接给项目管理员。

权限过大带来的是误删镜像、误改复制规则的风险，而这些操作在审计日志里都留着你的名字。

跨项目共享镜像时，用"镜像复制"而不是把用户加进多个项目，边界会更清晰。

项目管理员还要负责维护标签命名规范，比如 `环境-服务-版本`，让复制规则能靠前缀精确匹配。

### 机器人账号的生命周期

CI/CD 流水线不该使用人的账号推镜像。

人离职、改密码、开启双因素认证，每一次变动都会让流水线莫名其妙地挂掉。

机器人账号（Robot Account）是为自动化而生的身份，属于某个项目，可以单独设置过期时间和权限。

推荐做法：每个流水线一个机器人账号，只授予目标项目的推送权限，有效期设为 90 天。

过期前通过 Harbor API 自动轮换，把新 token 写回 CI 的 Secret。

这样即使 token 泄露，攻击窗口也被压缩到一个季度以内。

机器人账号的 token 只在创建时显示一次，之后无法找回。

把它写进 CI 的 Secret 管理，不要贴在群聊或文档里。

如果发现 token 泄露，第一反应是删除机器人账号并新建，而不是改密码。

在 CI 里给机器人账号加一个 ttl 标签，配合定时脚本批量轮换，能避免某个流水线忘了改的长尾风险。

## 多架构镜像与摘要锁定

### 构建多架构镜像

一台 x86 的构建机，是做不出 arm64 镜像的。

`docker buildx` 借助 QEMU 模拟或远程构建节点，把同一份 Dockerfile 编译成多个平台的镜像。

```bash
# 创建并切换到多架构 builder
docker buildx create --name multiarch --use --driver docker-container
docker buildx inspect --bootstrap

# 一次构建 amd64 与 arm64，并直接推送
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag harbor.example.com/core/api:v1.8.0 \
  --push .

# 查看生成的 manifest list
docker buildx imagetools inspect harbor.example.com/core/api:v1.8.0
```

`--platform` 后面的逗号列表就是目标平台，顺序无关紧要。

构建完成后，`--push` 会生成一个 manifest list，里面按平台指向不同的架构镜像。

kubectl 或 containerd 拉取时，会自动选择与节点 CPU 匹配的那一个。

多架构构建的耗时通常是单架构的 2～3 倍。

用 `--cache-from` 与 `--cache-to` 配合注册表的远程缓存，可以把重复构建压到几分钟。

CI 里建议把缓存挂载到 `type=gha`，命中率会比本地缓存高很多。

QEMU 只适合兜底，生产构建尽量准备原生的 arm64 节点，否则一次构建可能拖到半小时以上。

```dockerfile
# 用 BuildKit 特性保持跨架构一致
FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS builder
ARG TARGETOS TARGETARCH
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -o /out/app ./cmd/app

FROM alpine:3.20
COPY --from=builder /out/app /usr/local/bin/app
ENTRYPOINT ["/usr/local/bin/app"]
```

`TARGETOS` 与 `TARGETARCH` 由 BuildKit 自动注入，不需要你在 CI 里手写矩阵。

交叉编译 Go 程序比 QEMU 模拟快一个数量级，这是多架构构建最常见的提速手段。

对于无法交叉编译的语言（比如带 C 扩展的 Python 包），才退回到 QEMU 模拟。

### 清单列表与摘要固定

标签是"指针"，摘要是"内容地址"。

`v1.8.0` 今天指向 A，明天可以被覆盖成 B；而 `sha256:...` 永远指向同一份字节。

manifest list 本身也有一个摘要。

当你用 `docker pull` 拉取多架构镜像时，实际先拉的是 manifest list，再根据平台选子清单。

这也是为什么 `imagetools inspect` 能看到每个架构对应的独立 digest。

| 对比项 | 标签 | 摘要 |
| --- | --- | --- |
| 可变性 | 可覆盖 | 不可变 |
| 可读性 | 好 | 差 |
| 回滚确定性 | 弱 | 强 |
| 适用场景 | 开发调试 | 生产部署 |

生产环境的 Deployment 应该写 `image: ...@sha256:9f3c...`，而不是写标签。

这样即使有人误推了同标签的坏镜像，已运行的 Pod 重启后拉取的仍然是验证过的那一版。

在 Harbor 里也可以对标签开启"不可变"策略，从服务端堵住覆盖的路。

不可变策略建议只覆盖 `v*` 与 `prod*` 标签，开发环境保留可覆盖标签，调试起来会方便很多。

## Cosign 签名与内容信任

### 签名密钥的生成与保管

镜像签名回答的是"这个镜像是不是我们构建的"。

Cosign 把签名作为 OCI 制品存放在同一个 Harbor 项目里，不依赖外部数据库。

```bash
# 生成密钥对，私钥交给 KMS 或 Vault 保管
cosign generate-key-pair
# 产物：cosign.key（私钥）、cosign.pub（公钥）

# 推送镜像后签名
cosign sign --key cosign.key \
  harbor.example.com/core/api@sha256:9f3c...

# 部署前验证
cosign verify --key cosign.pub \
  harbor.example.com/core/api@sha256:9f3c...

# 用 OIDC 无密钥签名（CI 场景更省心）
cosign sign --yes \
  harbor.example.com/core/api@sha256:9f3c...
```

私钥绝不能进 Git，也不要放在 runner 的磁盘上。

在 GitHub Actions 里可以用 OIDC 身份签名，签名记录直接绑定工作流与提交 SHA。

Harbor 会把这些签名当成普通 OCI 制品保存，跟着镜像一起复制、一起备份。

无密钥签名依赖 OIDC 身份提供商，签名记录里会包含仓库、工作流和触发者。

这意味着审计时你能追到具体哪一次 commit 产生了这个镜像，比管理私钥更省事。

前提是 CI 平台支持 OIDC，且 Harbor 能访问到对应的透明度日志（Rekor）。

密钥对方案更适合气隙环境：把公钥分发到各个集群，完全不依赖外部 OIDC 服务。

代价是私钥轮换要人工推动，因此更适合发布频率低、但安全等级高的核心系统镜像。

### 策略引擎阻断未签名镜像

签了名不等于被验证。

只有把验证变成拉取时的强制关卡，签名才有意义。

| 关卡 | 执行位置 | 效果 |
| --- | --- | --- |
| Harbor 内容信任 | 服务端拉取时 | 未签名直接 403 |
| Admission Webhook | K8s API Server | Pod 创建被拒绝 |
| CI 校验步骤 | 流水线 | 提前拦截 |
| 手动 verify | 本地 | 最后一道兜底 |

在 Harbor 项目里开启"内容信任"（Content Trust），可以强制只拉取带有效签名的镜像。

更严格的做法是配合策略引擎（如 Kyverno 或 OPA/Gatekeeper），在 Pod 创建时校验签名与摘要。

两层一起上，即使有人绕过 Harbor 直连 registry，Kubernetes 这层仍能拦住。

策略规则里最好同时校验签名者与镜像仓库地址，否则攻击者用自己私钥签的镜像也可能被放行。

内容信任打开后，未签名的镜像拉取会直接返回 403。

但要注意，它只校验"有没有签名"，不校验"签名者是不是你期望的人"。

要校验签名者身份，还得靠策略引擎里的 `cosign verify` 规则。

注意签名验证要指定摘要而不是标签，否则验证的是旧版本、部署的是新版本。

这是最容易踩的坑：verify 通过但跑的镜像根本不是被验证的那份。

## 跨站点复制与离线分发

### 跨地域复制的规则设计

多地部署时，不要让用户跨专线拉镜像。

在每个站点放一套 Harbor，用复制规则把镜像推过去，体验差别是分钟级和秒级的区别。

| 模式 | 方向 | 适用 |
| --- | --- | --- |
| Push-based | 源端主动推 | 中心统一分发 |
| Pull-based | 目标端主动拉 | 边缘站点自治 |
| 双向复制 | 互推 | 多活容灾 |

复制规则可以按项目、仓库名前缀、标签过滤器来匹配。

比如只复制 `core/*` 且标签为 `v*` 的镜像，避免把开发者的临时镜像同步到生产站点。

触发方式推荐"事件驱动 + 定时兜底"：推送时立即同步，每天再全量比对一次。

除了复制规则，Harbor 的"代理缓存"项目也很实用。

把 Docker Hub 配置成上游，内部用户拉 `proxy/dockerhub/library/nginx` 时，第一次从公网拉，后续直接命中本地缓存。

限流问题由此被彻底隔绝在内网之外。

代理缓存要设置合理的过期时间，太长会拉到陈旧版本，太短又会让公网流量反弹。

### 离线环境的导入导出

气隙环境没有公网，也没有专线，只能靠"人肉搬运"。

Harbor 的离线安装包、Helm Chart 与镜像 bundle 是这条链路的关键载体。

```yaml
# 复制规则示例（Harbor API payload 节选）
name: "sync-core-to-edge"
src_registry:
  id: 1
dest_registry:
  id: 2
src_project: "core"
dest_project: "core"
filters:
  - type: name
    value: "core/**"
  - type: tag
    value: "v*"
trigger:
  type: event_based
  trigger_settings:
    propagate_deletion: false
```

导出时把三样东西一起打包：Harbor 离线安装包、业务 Helm Chart、以及镜像归档。

镜像归档可以用 `docker save` 或 `skopeo copy` 生成 tar 包，导入到内网 Harbor 后重新打标签。

导入后不要急着发版，先在内网验证摘要、签名和漏洞扫描结果，确认这三样都和源端一致。

别忘了同时导出 Cosign 签名制品，否则到了内网就验证不了。

气隙环境的镜像搬运最好用 `skopeo` 而不是 `docker save`。

`skopeo copy docker://... dir:/path` 可以直接把远程镜像连同签名转成目录，再拷进内网。

到了内网用 `skopeo copy dir:/path docker://harbor...` 导入，摘要保持不变。

搬运介质本身也要做校验，用 sha256 清单核对每个 tar 包，避免拷贝过程中的静默损坏。

## 垃圾回收与镜像保留策略

### 保留规则的设计原则

镜像仓库不会自己变干净，磁盘一定会被吃满。

先定保留规则，再执行垃圾回收，顺序反了就是事故。

| 场景 | 保留规则 | 风险 |
| --- | --- | --- |
| 生产仓库 | 最近 20 个版本 + 全部生产标签 | 低 |
| 开发仓库 | 最近 7 天推送 | 中 |
| CI 临时镜像 | 保留 24 小时 | 高 |
| 合规归档 | 永久保留 | 存储成本 |

保留规则按仓库粒度配置，支持按标签正则、推送时间、镜像数量组合过滤。

生产项目建议永久保留带 `prod` 或 `release` 标签的镜像，其余按数量裁剪。

规则保存后先点"预览"，看看会命中哪些镜像，再决定要不要应用。

给规则起一个能看懂的名字，比如 `prod-release-keep-20`，半年后回头维护时你会感谢自己。

### 垃圾回收的执行窗口

Harbor 的 GC 只删除"没有被清单引用"的镜像层。

被 manifest 引用、被复制任务引用、或正在被推送的层，都会被跳过。

GC 分两阶段：标记与清理。

标记阶段找出孤儿层，清理阶段真正删除文件，中间要留足时间窗口。

做大版本升级或全量同步时，务必暂停 GC，避免清理掉正在传输的层。

GC 不会删除被标签引用的层，这是很多人的误解。

如果磁盘没降下来，八成是某个历史标签还挂着旧层。

先把标签清理掉，再跑一次 GC，效果立竿见影。

执行 GC 时 registry 会进入只读状态，推送会失败。

把它放在业务低峰期，并通过 `jobservice` 的定时任务自动执行。

GC 日志要单独留档，里面记录了被删层的数量与耗时，是评估存储策略是否有效的重要依据。

## 备份恢复与避坑完整清单

### 数据库与数据卷的双备份

Harbor 的数据分两类：结构化元数据在 PostgreSQL，镜像二进制在 registry 数据卷。

只备份数据库，恢复出来的是空仓库；只备份数据卷，项目与权限全丢。

```bash
# 1. 导出数据库
docker exec -i harbor-db pg_dump -U postgres registry \
  > harbor-db-$(date +%F).sql

# 2. 打包配置与证书
tar czf harbor-conf-$(date +%F).tar.gz \
  /data/harbor/common/config /data/harbor/cert

# 3. 同步 registry 数据卷（示例用 rsync）
rsync -a --delete /data/harbor/registry/ \
  backup@nas:/backup/harbor/registry/
```

备份频率建议：数据库每天全量，registry 数据卷每周全量 + 每日增量。

备份文件本身也要校验，定期用 `pg_restore` 做一次试恢复，确认 SQL 文件没有截断。

异地保存至少一份，勒索病毒不会只加密你的主存储。

备份要保留多个时间点，只留最近一份的话，遇到"上周才注入的恶意镜像"就无从回退。

### 恢复演练与高频坑点

恢复顺序是：先起空 Harbor → 恢复 PostgreSQL → 恢复 registry 数据卷 → 重启各组件。

顺序错了会出现"项目在但镜像找不到"，排查起来非常费时间。

恢复演练建议每季度做一次，用最近的备份在临时实例上完整跑一遍。

演练时记录每一步耗时，真正出事时才能估算 RTO。

如果恢复超过 2 小时，就该考虑把 registry 数据卷换成性能更好的存储。

| 坑点 | 现象 | 规避方法 |
| --- | --- | --- |
| 改密码后推送 401 | CI 全部失败 | 用机器人账号 |
| 只备份数据库 | 恢复后无镜像 | 数据与库同时备 |
| 标签当摘要用 | 回滚跑错版本 | 生产用 digest |
| 私钥进 Git | 签名可被伪造 | KMS 托管 |
| GC 与推送并发 | 层被误删或推送失败 | 低峰期执行 |
| 机器人永不过期 | token 泄露风险 | 90 天轮换 |

最后给一份上线前的检查清单，逐条打勾再切流量：

- [ ] 管理员密码已改，且未硬编码在 Helm values 文件里
- [ ] 每个项目都有明确的角色边界与定期复核人
- [ ] CI 使用带过期时间的机器人账号 secrets
- [ ] 生产镜像用摘要部署，关键标签设为不可变
- [ ] Cosign 签名在 CI 中自动生成并验证
- [ ] 内容信任与 Admission 校验至少开启一层
- [ ] 复制规则配置了定时兜底与失败告警
- [ ] 保留规则预览通过，GC 安排在低峰期执行
- [ ] 数据库与 registry 数据卷均有异地备份
- [ ] 恢复演练在最近 30 天内完成过

私有镜像仓库的价值，不在于"存镜像"，而在于"可控地交付镜像"。

权限、签名、复制、回收、备份，每一环都是这条链路上的闸门。

任何一个闸门没关严，供应链安全就只是 PPT 上的一句话。
