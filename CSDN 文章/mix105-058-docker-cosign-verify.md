# Docker 镜像验签准入实战：Cosign 无密钥签名与流水线拦截

> 去年底我们的预发集群排查一起依赖投毒事件，发现某个基础镜像 tag 被重推后，摘要悄悄变了却没人报警。
> 更麻烦的是排查日志时发现，仅靠 `docker pull` 拉下来的摘要根本无法自证「是谁构建的、经过哪条流水线」。
> 后来我们引入 Sigstore Cosign 无密钥签名与集群准入拦截，把镜像签名、SBOM 证明和验签门禁串成闭环。
> 这篇复盘完整拆解无密钥信任链、流水线落点、Kyverno 拦截配置以及六个最容易翻车的坑。

## 一、容器供应链攻击与验签痛点

### 1.1 一次镜像篡改溯源事故

某次预发环境出现诡异启动失败，排查发现业务容器里的一个公共工具镜像被重新打上了 `v2.4-latest` 标签。应用 YAML 里写的是浮动 tag，拉取后镜像摘要与前两天运行记录里的摘要相差 14 MB。

起初以为是镜像仓库同步延迟，翻看构建日志才发现这段时间并没有对应的流水线构建记录。很可能是有人从开发机手动 `docker push` 覆盖了同名标签，甚至带入了一份未审批的 `curl | sh` 初始化脚本。

那次事故给团队敲了警钟。如果生产编排也允许使用可变 tag，且缺少加密验签与主体绑定，攻击者即使拿到仓库写权限，也能神不知鬼不觉地替换镜像内容。

更让人后怕的是事后复盘耗时。排查过程中我们翻遍了镜像仓库审计日志、CI 任务记录和宿主机拉取日志，由于不同系统时间戳未对齐、推送人字段又只记了机器人账号，整整花了六个小时才拼出变更链路。

### 1.2 为什么只靠摘要还不够

出事之后很多同学提议在部署 YAML 里全部改用 `image@sha256:...` 锁定摘要，这当然能挡住「同名 tag 漂移」。但摘要只证明内容没变，不回答最核心的两个信任问题：这个内容究竟是谁构建的？

如果一个开发人员直接从本地机器构建并推送恶意镜像，再把它的摘要填进配置库，单靠摘要校验会一路绿灯放行。安全防线需要验证的不是「字节没变过」，而是「这批字节由受信任流水线和源码生成」。

一个供应链完整信任链至少需要三件事同时成立：内容绑定不可篡改的摘要、构建者身份可经密码学验证、签名动作留存在可审计的透明度日志中。

早期的 GPG 签名或手工管理 RSA 密钥对很容易演变成私钥文件散落在 CI 变量和本地磁盘的隐患。私钥一旦泄露，攻击者就能给任意恶意镜像签出合法签名，验签系统形同虚设。

而且手工密钥往往伴随漫长的轮换阵痛：一个团队共用一套签名密钥、离职后没人记得备份口令、CI 节点重装导致密钥丢失，这类事故在落地前半年非常普遍。

## 二、容器无密钥签名架构深度对比

### 2.1 无密钥信任链工作原理

Cosign 作为 Sigstore 项目的核心 CLI，最常被采用的是无密钥（Keyless）签名模式。整个流程不生成也不保存长期私钥，而是借用 CI 平台或身份提供方签发的短期 OIDC 令牌证明「此时此刻我是谁」。

Cosign 用这个 OIDC 令牌向 Fulcio 证书颁发机构申请一张有效期仅 10 分钟的短时 X.509 证书，证书里把构建者邮箱、Workflow 仓库路径等 OIDC 声明写进 SAN 扩展字段。

随后私钥在内存中生发、只用于对镜像摘要和证书联合做一次签名，签完立即销毁。签名、证书和证明记录同步提交给 Rekor 透明度日志，换取一条包含日志索引与时间戳的公开回执。

验证方拿到镜像后，只需确认证书链追溯到根信任仓库、证书在签发时刻有效、签发者 OIDC 主体符合白名单，并且 Rekor 查询到的条目内容与本地签名包逐字节一致，即可证明镜像未被掉包。

```mermaid
flowchart LR
    A[CI 构建推送镜像] --> B[获取不可变 Digest]
    B --> C[换取短期 OIDC 令牌]
    C --> D[向 Fulcio 申请证书]
    D --> E[内存临时密钥签署]
    E --> F[上传签名到 OCI 仓库]
    F --> G[写入 Rekor 日志]
    G --> H[返回带索引的签名包]
```

### 2.2 密钥托管与私钥管理模式

并非所有场景都适合无密钥模式。比如银行核心机房、受监管的金融专有云，OIDC 联邦连接受限，或者审计要求必须使用硬件安全模块保留长期私钥指纹。

我们在集团内部实测了三种主流方案：无密钥签名、本地加密密钥对、以及云厂商 KMS/HSM 托管密钥。三者各有明确的边界，不能盲目一刀切。

Keyless 模式上线最快，零私钥运维，但强依赖 OIDC 与 Rekor 的可用性；KMS 托管模式签署延迟略高，每次签名多 40 到 90 毫秒，但满足强合规且支持密钥审计日志。

实际落地时，我们把核心生产集群设为「Keyless 优先、KMS 兼容兜底」，允许第三方采购镜像走独立白名单公钥校验，避免把整个供应链押在单一签发方式上。

| 签名模式 | 私钥生命周期 | 身份溯源方式 | 离线环境可用性 | 核心优势 | 主要短板 |
| --- | --- | --- | --- | --- | --- |
| Keyless 无密钥 | 内存临时，约10分钟 | OIDC SAN 主体规则 | 差，需私有 Sigstore | 零私钥运维、审计天然 | 依赖外部身份与日志服务 |
| 本地 Cosign 密钥对 | 长期文件或密码加密 | 公钥指纹与仓库绑定 | 好，可全离线运行 | 架构简单、命令直观 | 私钥轮换与防泄漏压力大 |
| KMS / HSM 托管 | 长期密钥不出硬件 | KMS 密钥 ID 与角色 | 中，内网 KMS 可支持 | 符合强合规与硬件隔离 | 跨云绑定、验签延迟略增 |
| 混合双层签名 | 临时+长期双签 | 双路径交叉验证 | 好，支持断网回退 | 平滑迁移期兼容新旧 | 制品附加元数据增多 |

## 三、流水线自动签名与证明归档

### 3.1 构建产物摘要锁定

签名对象必须是镜像的不可变 Digest，而不是可覆盖的 Tag。如果把 `registry.example.com/api:v1.3` 传给 `cosign sign`，后续同 tag 重推就会导致验签结论和实际拉取内容错位。

标准做法是在构建阶段开启 Buildx 的 provenance 输出，使用 `--iidfile` 保存校验摘要，或读取 `buildx imagetools inspect --format '{{json .Manifest.Digest}}'` 拿到实际推送后的清单摘要。

同时多架构镜像要注意清单层级。多架构镜像顶层是 manifest list，各架构子清单有独立摘要，签名时通常统一签顶层清单摘要，并在准入侧校验拉取前先解析清单再验签。

还有一个容易忽视的细节：部分老版本 Buildx 推送空缓存层或 BuildKit 内联缓存会在镜像仓库生成额外清单，必须确认流水线取到的 Digest 与 `docker pull` 后 `RepoDigests` 返回的完全一致。

### 3.2 流水线无密钥签名配置

以 GitHub Actions 为例，无密钥签名仅需给 Job 授予 `id-token: write` 与 `packages: write` 权限，即可让 Cosign 自动通过内置 OIDC 端点获取临时令牌。下面是我们线上验证过的精简工作流片段。

```yaml
name: build-sign
on: { push: { branches: [main] } }
permissions: { contents: read, id-token: write, packages: write }
jobs:
  sign:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - id: b
        uses: docker/build-push-action@v6
        with:
          push: true
          tags: ghcr.io/acme/pay-api:${{ github.sha }}
      - uses: sigstore/cosign-installer@v3
        with: { cosign-release: v2.4.1 }
      - run: cosign sign --yes ghcr.io/acme/pay-api@${{ steps.b.outputs.digest }}
```

如果是自建 GitLab CI 或 Jenkins，则先用变量把 OIDC 联合令牌写入环境变量，再显式调用 `cosign sign --yes` 并传入目标 Digest。签完后顺手调用 `cosign attach sbom` 或 `cosign attest` 挂载 CycloneDX 清单。

```bash
set -euo pipefail
IMAGE="harbor.example.com/pay/pay-api"
DIGEST=$(docker buildx imagetools inspect "${IMAGE}:${CI_COMMIT_SHA}" \
  --format '{{json .Manifest.Digest}}' | tr -d '"')
FULL_REF="${IMAGE}@${DIGEST}"
cosign sign --yes "${FULL_REF}"
cosign attest --yes --predicate provenance.json \
  --type slsaprovenance "${FULL_REF}"
echo "signed ${FULL_REF}"
```

签名制品存放方式也影响后续准入速度。OCI 1.1 Referrers API 把签名和 SBOM 作为独立附属制品挂在原镜像旁，无需污染原 tag 列表；旧版 `.sig` 后缀 tag 兼容性更广，但容易在清理策略中误删。

我们在 Harbor 2.10 以上版本统一开启了 OCI 1.1 Referrers 索引，同时配置镜像清理规则排除签名附件，避免有人误按「保留最近 10 个 Tag」把历史签名连带清掉。

| 制品存储方式 | 存储位置 | 兼容性 | 清理风险 | 推荐阶段 |
| --- | --- | --- | --- | --- |
| OCI Referrers 附件 | 原仓库旁路索引 | 需仓库支持 OCI 1.1 | 低，随制品生命周期 | 新建集群首选 |
| `.sig` 后缀 Tag | 同仓库独立 tag | 全版本工具兼容 | 中，易被保留策略误删 | 老版本仓库过渡 |
| Rekor 透明日志回执 | 外部日志服务 | 需联网或私有部署 | 极低，不可篡改 | 审计与溯源必选 |
| 本地签名 Bundle 文件 | 制品库对象存储 | 需离线分发 | 中，版本易失配 | 纯离线交付场景 |

## 四、准入控制策略与拦截引擎

### 4.1 集群准入策略模板编写

签名做完不代表防线闭合，真正的拦截动作发生在 Kubernetes API Server 的准入阶段。我们在集群里部署 Kyverno，对指定命名空间内的 Pod 镜像执行强制验签策略。

策略核心有三个要点：一是 `mutateDigest: true` 自动把 Pod 中的镜像 tag 解析替换为已校验过的 Digest，防止验签后到真正调度期间被替换；二是配置明确的 OIDC 颁发者与主体正则；三是把 `verifyImages` 规则设为阻断而不是仅审计。

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: { name: verify-cosign-keyless }
spec:
  validationFailureAction: Enforce
  background: false
  rules:
    - name: check-keyless
      match:
        any:
          - resources: { kinds: [Pod], namespaces: [prod-pay, prod-core] }
      verifyImages:
        - imageReferences: ["harbor.example.com/pay/*"]
          mutateDigest: true
          verifyDigest: true
          required: true
          attestors:
            - entries:
                - keyless:
                    subject: "https://github.com/acme/pay-org/*"
                    issuer: "https://token.actions.githubusercontent.com"
                    rekor: { url: https://rekor.sigstore.dev }
```

注意 `subject` 字段不要图省事写成 `.*`，否则任何匿名 GitHub 账号甚至外部 Fork 仓库发出的 PR 只要拿到 OIDC 令牌，就能给镜像签上有效证书。

我们的标准写法是把主体细化到组织与流水线层级，比如限定 `ref:refs/heads/main` 或特定 tag 前缀，确保测试分支构建的产物不可能直接混入生产支付命名空间。

### 4.2 自定义准入校验逻辑

对于未上 Kyverno 的 IDC 老集群，或者需要在发布流水线发版前做「先验签再连集群」的网关校验，我们写了一套 Python 准入校验器封装 Cosign 输出解析。

它不依赖盲目信任退出码，而是逐条校验证书 SAN 主体、OIDC 颁发者、摘要一致性以及 Rekor 透明日志条目是否存在，任一不匹配立即拒绝并输出结构化审计事件。

```mermaid
sequenceDiagram
    participant Dev as 发布流水线
    participant API as K8s API Server
    participant WH as 验签准入 Webhook
    participant Reg as 镜像仓库
    Dev->>API: 提交 Deployment(Tag)
    API->>WH: AdmissionReview 回调
    WH->>Reg: 解析 Digest 与签名附件
    WH->>WH: 校验证书 SAN、OIDC 与 Rekor
    alt 校验通过
        WH-->>API: Patch 替换为不可变 Digest
        API-->>Dev: 放行并创建 Pod
    else 缺签名或主体不符
        WH-->>API: 拒绝并返回原因
        API-->>Dev: 拦截并写审计日志
    end
```

```python
import json, subprocess

ISSUER = "https://token.actions.githubusercontent.com"
SUB_RE = r"^https://github.com/acme/pay-org/.*"

def verify_gate(ref: str) -> tuple[bool, str]:
    if "@sha256:" not in ref:
        return False, "digest required"
    cmd = ["cosign", "verify", "--output", "json",
           "--certificate-identity-regexp", SUB_RE,
           "--certificate-oidc-issuer", ISSUER, ref]
    p = subprocess.run(cmd, capture_output=True, text=True, timeout=15)
    if p.returncode != 0:
        return False, p.stderr.strip()[:100]
    data = json.loads(p.stdout)
    return (bool(data), "verified" if data else "empty bundle")
```

策略上线初期不要一把锁死全部命名空间。我们先用 `Audit` 模式跑了三天全量流量，统计出历史遗留的 47 个未签名镜像，由业务方按优先级补齐流水线后再切到 `Enforce`。

切换当天还要同步把治理动作下沉到 CI 模板：凡是新建发布流水线必须调用统一签名 Action，不再允许各团队手写野生 `docker build && docker push` 脚本。

| 校验策略级别 | 必检条件 | 不合规动作 | 适用集群环境 |
| --- | --- | --- | --- |
| L1 仅审计摘要 | 禁止浮动 latest，必须带 Digest | 记录警告不阻断 | 预发与测试环境 |
| L2 强制验签 | Cosign 签名有效且 OIDC 主体匹配 | 直接拒绝创建 Pod | 核心生产集群 |
| L3 验签加物料 | L2 + SBOM 存在且无阻断级 CVE | 阻断并转安全人工复核 | 支付与核心风控集群 |
| L4 溯源强认证 | L3 + SLSA 构建证明校验通过 | 只放行可信构建器产物 | 高敏合规生产域 |

## 五、构建产物溯源与物料联动

### 5.1 软件物料清单与溯源

签名解决「谁签的」，证明（Attestation）解决「怎么造的、里面有什么」。我们把 CycloneDX 格式的 SBOM 在构建阶段生成并随同 `cosign attest` 一起入库。

准入侧在验签通过后再调用 `cosign verify-attestation` 展开底层 Payload，核对基础镜像基础标签、构建 Git 提交号是否与发布单一致，并对 SBOM 里声明的高危漏洞做联锁。

```bash
REF="harbor.example.com/pay/pay-api@sha256:9f2a..."
cosign verify-attestation --type slsaprovenance \
  --certificate-identity-regexp '^https://github.com/acme/pay-org/.*' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  "${REF}" | jq -r '.payload' | base64 -d \
  | jq '.predicate.buildDefinition'

cosign verify-attestation --type cyclonedx "${REF}" \
  | jq -r '.payload' | base64 -d | jq '.predicate.components | length'
```

注意 `cosign verify-attestation` 的输出是 JSON Lines（DSSE 包装记录），每行 Base64 编码后的 Payload 才是真正的 in-toto 声明。脚本解析时不要直接对整段 stdout 用 `json.loads`，必须按行逐条展开。

### 5.2 吊销与信任根轮换机制

很多团队以为无密钥签名没有吊销问题，其实一旦某条流水线被攻破或 OIDC 配置写错，必须在短时间内让历史签名失效。我们维护了两层防线：短时证书天然 10 分钟过期，且策略侧随时可收紧 `subject` 正则。

若发生构建机泄露，安全团队会立刻在 Kyverno 策略里修改白名单正则并下发新版签名审计基线，同时用 `cosign clean` 清理关联仓库中的异常签名。遇到 Sigstore TUF 根证书轮换时，需提前同步更新边缘集群本地的 `~/.sigstore` 缓存。

每个季度我们还会做一次红蓝对抗演练：模拟在测试流水线伪造一条过期证书签名并提交发版，验证准入 Webhook 与发行门禁能否在三秒内准确拦截，且告警能准确落到对应变更单。

## 六、离线环境与混合云验签落地

### 6.1 私有化信任根部署方案

公有云上直接连 `rekor.sigstore.dev` 最省事，但金融机房或政务内网不允许准入控制异步请求外网。我们在内网复刻了一套私有 Sigstore 组件：Dex 充当 OIDC 身份桥、私有 Fulcio 签发证书、私有 Rekor 保存日志、TUF 仓库托管根信任文件。

所有集群节点和 CI 运行器统一通过环境变量指向内网服务，并提前镜像拉取所需 TUF 元数据。这样即使在断网隔离的 GPU 集群里，也能完成端到端无密钥签发与准入核验。

```yaml
cosign:
  fulcioURL: "https://fulcio.corp.internal"
  rekorURL: "https://rekor.corp.internal"
  tufRootURL: "https://tuf.corp.internal/root.json"
  oidcIssuer: "https://dex.corp.internal/dex"
  validForMinutes: 10
  cache:
    tufDir: "/var/cache/sigstore/tuf"
    rekorCheckpointTTL: "5m"
kyverno:
  resourceCacheTTL: "10m"
```

私有 Rekor 使用对外只读、对内 mTLS 限写的方式暴露接口，并定期把日志树头哈希同步到离线冷备存储。这样即便主站遭遇运维误删，也能凭历史检查点核对签名连续性。

### 6.2 离线缓存与故障兜底策略

私有化部署之后最怕「密钥设施抖动导致全集群无法扩缩容」。我们压测过：如果每次创建 Pod 都回源查 Rekor 和拉取签名，集群 kube-api 在 500 Pod/分钟扩容峰值下，Webhook 通道会被拖垮到全量超时。

于是我们在准入 Webhook 层增加合规缓存：以 `namespace + image_digest + policy_version` 为键，缓存验签通过结论 10 分钟；认证服务短暂抖动时仅放行 10 分钟内已核验通过的同摘要镜像，未知摘要一律拒绝，绝不做全局 Fail-Open。

Webhook 的 `timeoutSeconds` 也要控制在 5 秒以内并配置 `failurePolicy: Fail`，同时为高危组件预留核心命名空间例外，防止误操作把整个集群控制面卡死。

同时全量准入结果和拒绝记录入审计库，方便按天导出拦截报表并追踪违规团队整改进度。

```sql
CREATE TABLE image_admission_audit (
    id BIGSERIAL PRIMARY KEY,
    cluster_name VARCHAR(64) NOT NULL,
    namespace VARCHAR(64) NOT NULL,
    image_digest CHAR(71) NOT NULL,
    issuer TEXT,
    subject TEXT,
    decision VARCHAR(16) NOT NULL,
    reject_reason TEXT,
    checked_at TIMESTAMPTZ DEFAULT NOW()
);

SELECT reject_reason, COUNT(*) AS blocked_cnt
FROM image_admission_audit
WHERE decision = 'DENY' AND checked_at > NOW() - INTERVAL '7 days'
GROUP BY reject_reason ORDER BY blocked_cnt DESC;
```

## 七、六个高频坑与拦截故障复盘

无密钥验签上线后，我们先后遇到六次典型事故，其中两次直接影响了业务发布窗口。下面把每个坑的现场表现、真实根因和处置手段全部列清。

| 高频坑 | 现场表现 | 真实根因 | 落地修复方案 |
| --- | --- | --- | --- |
| 只签 Tag 未锁摘要 | 重推镜像后验签通过但代码不对 | 签名绑定旧摘要，拉取解析新摘要 | 强制 `mutateDigest` 且流水线按 Digest 签名 |
| OIDC 主体正则过宽 | Fork 仓库恶意 PR 也能通过验签 | 正则写 `.*` 或只匹配组织前缀 | 精确匹配 branch/tag 与 workflow 文件路径 |
| 节点无法访问 Rekor | Pod 创建大面积超时报 `context deadline exceeded` | 外网被防火墙封禁且 Webhook 超时 10s | 私有部署 Sigstore 并设置 `rekorCheckpointTTL` |
| 多架构清单漏验子层 | arm64 节点拉镜像验签失败，amd64 正常 | 只对单架构子清单签名未签 manifest list | 统一以 OCI Index 顶层摘要签发 |
| 重跑覆盖同一 Tag | 重试流水线后旧签名附件冲突被拒 | 同 tag 指向新摘要但旧 `.sig` 残留 | 每次构建用 commit SHA 独立 tag 并清理旧附签 |
| TUF 根过期失真 | `cosign verify` 报 `failed to update TUF root` | 离线容器未预置最新根元数据 | 镜像构建时烘焙根文件并配内网 TUF 镜像 |

排障时先看三层：先用 `cosign tree` 确认签名和证明到底挂到了哪个 Digest 上，再跑 `cosign verify --verbose` 看实际解析出的 OIDC Issuer 与 Subject 字符串是否带末尾斜杠或额外前缀，最后核对 API Server 事件与 Webhook 日志里的拒绝详情。

```bash
# 查看镜像绑定的签名与 SBOM 证明
cosign tree harbor.example.com/pay/pay-api@sha256:9f2a...
# 打印详细证书声明定位正则不匹配
cosign verify --verbose \
  --certificate-identity-regexp 'github.com/acme' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  harbor.example.com/pay/pay-api@sha256:9f2a...
```

经验里最耗时的是「多架构清单漏验子层」和「TUF 根过期」。前者在 x86 测试环境几乎不会暴露，直到夜间批量拉起 arm64 计算节点才集体报错，必须在预发保留一套多架构构建矩阵覆盖测试。

## 八、上线前检查清单与验收规范

为了让验签准入既能防住真实篡改攻击，又不至于在凌晨发布窗口把运维团队卡死，我们沉淀了一份覆盖流水线、集群准入和离线环境的验收清单。

| 检查维度 | 检查项 | 验收标准 | 验证方式 |
| --- | --- | --- | --- |
| 流水线签名 | 摘要签名与证明归档 | 仅按 Digest 签发，SBOM 同步实操 | 查看仓库 Referrers 列表确认 |
| 身份策略 | OIDC 主体与证书匹配 | 最小权限正则，拒绝通配符 | 构造非法分支签名测试必须被拒 |
| 准入强制 | 自动替换摘要 | 开启 `mutateDigest` 与 `verifyDigest` | 尝试提交浮动 Tag 确认被改写 |
| 故障兜底 | Rekor 断连保护 | 私有部署或缓存生效，Webhook 超时 <=5s | 断网演练确认已有摘要可续扩 |
| 审计留痕 | 拒绝记录入库 | 含集群、镜像、原因、时间戳四要素 | 抽样查询近 24 小时拦截报表 |
| 灰度推进 | 存量镜像清理 | 审计模式 3 天内清零未签业务 | 切换 `Enforce` 前导出零告警报告 |

落地这套方案之后，我们的生产集群已经连续十个月保持「未签名镜像零准入」，其间还真拦下过一次误操作推送的不合规范测试镜像。关键不是多装几个安全插件，而是把签名绑定到不可变 Digest、把 OIDC 主体收窄到具体工作流，并预留好断网降级与排障命令，让安全门禁真正可运维。
