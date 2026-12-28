# Docker 离线 OCI 镜像包实战：skopeo 增量同步与校验分发

> 去年给一家金融客户的隔离区升级云原生平台，14 个业务镜像用 `docker save` 打成 28GB 的 tar 包，只改一个服务也要全量拷贝、逐台重算校验。
> 更难受的是某次传输中 tar 遇到磁盘坏块截断，离线节点 `docker load` 跑到 92% 才报 `unexpected EOF`，回滚折腾了四小时。
> 后来我换成 `skopeo` 加 OCI 布局与分层增量包，单次发布从 28GB 压到 190MB，下面把踩过的坑和校验方案摊开讲。

## 一、从传统导出到OCI镜像规范

`docker save` 导出的是面向 Docker Daemon 的私有归档，把所有层打成一整包，换版本就得全量重来。Docker 24 虽兼容 OCI 归档，但在离线同步、多架构镜像与跨运行时导入里，直接管理 OCI Image Layout 灵活得多。

我们的流水线完全绕开 `docker daemon` 导出：CI 机用 `skopeo copy` 把镜像拉到统一的 `dir:` 内容缓存，再按哈希清单拼出增量包，经单向摆渡通道进入隔离区。

### 1.1 为什么放弃整包导出

传统 `docker save` 最大的痛点不是慢，而是不可增量。只改最顶上的业务代码层，重新 `save` 的 tar 依然跟全量一样大，因为 tar 没有内容寻址索引，无法只搬缺失 blob。

另一个坑是架构耦合。同一 Tag 常包含 `linux/amd64` 与 `linux/arm64` 两份清单，旧版 `docker save` 只能拿到本机架构，到信创节点一跑就报 `exec format error`；`skopeo` 原生认识 manifest list，可精确选择或保留多架构清单。

### 1.2 OCI 布局的目录结构

OCI Image Layout 标准极简：根目录只有 `oci-layout` 版本声明、`index.json` 入口索引，以及 `blobs/sha256/` 下按摘要命名的二进制块。文件内容由文件名中的 sha256 唯一决定，同内容跨镜像天然只存一份。

```mermaid
flowchart LR
    REG[源镜像仓库 Registry] -->|skopeo copy --all| CACHE[CI机 dir 缓存 /data/oci-cache]
    CACHE --> DIFF[差异比对与增量分类]
    DIFF -->|新增 blobs| DELTA[增量交付包 tar + sha256]
    DIFF -->|存量 blobs| BASE[基线只读缓存]
    DELTA --> USB[单向摆渡介质]
    USB --> VERIFY[隔离区校验器]
    VERIFY --> TAR[合并为 OCI Archive]
    TAR --> CTR[containerd 导入 k8s.io]
    TAR --> HARBOR[内网 Harbor 中转]
```

理解目录结构是做增量同步的前提：`index.json` 指向 manifest descriptor，manifest 再指向 config 与若干 layer descriptor，每个 descriptor 都带 `digest` 和 `size`，形成环环相扣的哈希链。

```text
/oci-bundle
├── oci-layout                      # {"imageLayoutVersion":"1.0.0"}
├── index.json                      # 入口清单，列出各镜像 manifest 摘要
└── blobs/
    └── sha256/
        ├── 8f7a...e12c              # manifest (application/vnd.oci.image.manifest.v1+json)
        ├── 3b91...a044              # config json (环境变量、Entrypoint、LayerDiffID)
        ├── 22c4...9f10              # 基础层 layer.tar.gz (跨镜像复用率最高)
        └── d7e5...010b              # 业务增量层 layer.tar.gz (通常仅几十 MB)
```

OCI Layout 还天然兼容 `skopeo`、`containerd`、`podman`、`cri-o`，校验通过后直接导入或推到内网 Harbor 即可用。迁移后传输时间从 45 分钟缩到 2 分钟以内，元数据也能用纯文本查看，排障不必反复 `docker inspect`。

| 对比维度 | docker save 整包 | skopeo oci-archive | skopeo dir 目录缓存 | oci-archive --all 多架构 |
| --- | --- | --- | --- | --- |
| 存储结构 | 私有 tar 包 | OCI 规范 tar 归档 | 散落的 blobs 目录 | 含 manifest list 的 OCI 归档 |
| 增量传输能力 | 差，每版全量重打 | 一般，每次重打 tar | 极佳，按 sha256 去重 | 一般，适合一次性交付 |
| 多架构支持 | 旧版本受限 | 需显式指定架构 | 天然支持 | 完整保留多架构索引 |
| 跨运行时导入 | 主要限 Docker | containerd/podman/Harbor | 需转换或直接推送 | containerd 可直接导入 |
| 校验与排障体验 | 需解包核对 | 中等，整包校验 | 最方便，可逐文件核对 | 中等 |

## 二、同步传输路径与多架构取舍

确定 OCI 布局后，关键是选对 `skopeo` 传输路径。`skopeo copy` 在源格式与目标格式间流式搬运，不依赖本地 Docker 守护进程，在无特权 CI 容器、跳板机上都跑得很稳。

常用三类路径：直拉到本地 `dir:` 缓存、从缓存组装 `oci-archive:` 或 `docker-archive:` 交付包、向隔离区 Harbor 批量回推。前缀与校验参数混用容易丢凭据或清单。

### 2.1 常用传输路径对比

起初图省事直接 `skopeo copy docker://... docker-archive:app.tar`，虽避开了 `docker save` 的臃肿，每次仍要重拷基础层压缩包。

后来改为两步：先用 `skopeo copy --all` 同步到 `/data/oci-cache` 这个 `dir:` 仓库，再由脚本扫描缺失层组装交付包。私有仓库使用自签证书时必须配置 `--src-cert-dir` 与 `--src-tls-verify=true`，禁止关闭 TLS 校验。

### 2.2 多架构镜像的取舍

多架构镜像是典型两难：客户既有 x86 集群，又有 30% ARM 边缘节点，`--all` 能统一用包，但体积从 1.2GB 涨到 2.6GB；只拉单架构包小，漏同步的节点却拉不起镜像。

实战建议：MySQL、Redis、Nginx 等基础中间件统一走 `--all` 保留完整索引；明确分集群部署的业务微服务按平台用 `--override-arch` 拉单架构，避免每次白搬几百兆无用层。

```bash
# 1. 配置私有 CA，禁止明文关闭校验
mkdir -p /etc/containers/certs.d/registry.corp.local
cp corp-ca.crt /etc/containers/certs.d/registry.corp.local/ca.crt

# 2. 全架构同步到 dir 缓存
skopeo copy --all --preserve-digests \
  --src-cert-dir /etc/containers/certs.d/registry.corp.local \
  docker://registry.corp.local/base/redis:7.2.4 \
  dir:/data/oci-cache/redis-7.2.4

# 3. 单架构同步与导出归档
skopeo copy --override-os linux --override-arch amd64 \
  docker://registry.corp.local/app/order:2026.12 \
  dir:/data/oci-cache/order-202612-amd64
skopeo copy dir:/data/oci-cache/redis-7.2.4 \
  oci-archive:/tmp/dist/redis-7.2.4-oci.tar
```

| 同步模式 | 典型体积增幅 | 离线节点兼容性 | 适用场景 | 注意事项 |
| --- | --- | --- | --- | --- |
| 默认单架构 amd64 | 1.0x 基准 | 仅 x86 节点 | 单一集群、非混合架构 | ARM 节点导入会报架构不匹配 |
| `--override-arch arm64` | 与 amd64 相当 | 仅 ARM 节点 | 信创与边缘 ARM 集群 | 需提前确认基础镜像有 arm64 版本 |
| `--all` 全多架构 | 约 1.8x～2.4x | x86 与 ARM 通用 | 基础中间件、通用基础镜像 | 需同步校验所有子 manifest 完整 |
| 按 Tag 拆模式直拉 | 显著变小但管理分散 | 按目标环境确定 | 大规模业务服务按域拆分 | 需维护平台与版本标签映射表 |

## 三、增量同步与分层去重机制

很多人把 `skopeo` 的断点续传当增量，其实那只是传输重试。真正把交付量从 28GB 压到 190MB 的关键，是只打包相对基线版本新增的 sha256 blob。

原理很简单：manifest 列出了全部 layer digest。若上一版基线已包含 97% 的 blob，两次发布之间只需找出差集，连同新的 `index.json` 和 manifest 打进增量 tar 包。

### 3.1 内容寻址的去重原理

OCI 层能跨镜像去重，是因为每层都按内容算摘要。Redis 和订单服务若都基于同一个 `debian:bookworm-slim`，那层 74MB 的 base layer 在缓存里只存一份。

要注意两种摘要不同：manifest 里的 `diff_ids` 是未压缩层 tar 的哈希，`blobs/sha256/` 文件名则是压缩后（gzip/zstd）的哈希。增量比对必须以实际落盘名为准，不能只看 `docker history`。

### 3.2 增量包构建脚本设计

CI 侧维护 `release-baseline.json`，记录已送进隔离区的全部 blob 摘要。每次发布前脚本遍历本轮镜像目录，找出缺失 blob 生成增量 tar 包，并把新摘要写回基线清单，全程幂等。

```python
# delta_pack.py: 打新增 blob
import json, pathlib, tarfile

def build(cache, pkgs, base, out):
    old = set(json.loads(pathlib.Path(base).read_text())["blobs"])
    root, picked = pathlib.Path(cache), {}
    for pkg in pkgs:
        for b in (root / pkg / "blobs" / "sha256").iterdir():
            if "sha256:" + b.name not in old:
                picked[b.name] = b
    with tarfile.open(out, "w") as tf:
        for n, p in sorted(picked.items()):
            tf.add(p, arcname="blobs/sha256/" + n)
        mp = pathlib.Path(out + ".meta")
        mp.write_text(json.dumps({"blobs": sorted(picked)}))
        tf.add(mp, arcname="meta.json")
        mp.unlink()
if __name__ == "__main__":
    build("/data/oci-cache", ["order-202612"], "/data/base.json", "/tmp/d.tar")
```

落地时还可设体积阈值：单次增量超过 2GB 通常意味着基础层整体升级，应拆成带版本号的大修包，避免撞上摆渡网关 4GB 单文件上限。

| 基线管理策略 | 增量体积 | 回放复杂度 | 典型适用场景 |
| --- | --- | --- | --- |
| 固定季度全量基线 + 月度增量 | 150MB～400MB | 低，按顺序叠加 | 常规月更产线 |
| 滚动双基线（保留最近两版） | 80MB～250MB | 中，需带基线元数据 | 敏捷双周发版 |
| 全历史只增不复置 | 20MB～100MB | 高，依赖链长易缺块 | 不宜用于跨年隔离区 |
| 按靶机实存摘要动态下发 | 最小 | 中，需节点上报盘点 | 上百节点异构集群 |

## 四、离线校验链与完整性验证

离线交付最怕的不是慢，而是坏包进生产。介质经多次拷贝、网闸转存，一个字节翻转就会让导入中断。`md5sum` 只能防传输损坏，防不了漏拷子 manifest 或人为替换恶意层。

我们搭了四层校验链：整包 sha256、OCI 逐文件内容与文件名一致性、manifest 引用闭合、发布签名。任一层不过脚本立即退出，绝不执行 `ctr images import`。

### 4.1 摘要文件与目录校验

最外层随包附带 `bundle.sha256`，落地先 `sha256sum -c` 核对整包；解包后进入 OCI 校验，核心规则是 `blobs/sha256/<hex>` 文件名必须与文件真实 sha256 一致。

曾遇到拷贝工具丢了小层，目录看似完整，一读引用链才露馅。下面的校验器遍历所有 blob 并递归展开 `layers` 与 `config`，可在导入前拦截缺块与篡改。

```python
# verify_oci.py: 校验引用链
import hashlib, json, pathlib, sys

def digest(p):
    with p.open("rb") as f:
        return hashlib.file_digest(f, "sha256").hexdigest()

def check(root, d):
    alg, val = d["digest"].split(":", 1)
    p = root / "blobs" / alg / val
    if not p.is_file() or digest(p) != val:
        raise RuntimeError(d["digest"])
    mt = d.get("mediaType", "")
    if "manifest" in mt or "index" in mt:
        doc = json.loads(p.read_text())
        items = [doc["config"], *doc.get("layers", []), *doc.get("manifests", [])]
        for x in items:
            check(root, x)

def run(root):
    for m in json.loads((root / "index.json").read_text())["manifests"]:
        check(root, m)

if __name__ == "__main__":
    run(pathlib.Path(sys.argv[1]))
```

### 4.2 签名与结构双核验

以上校验器还有两个值得注意的地方：第一，校验前必须确认 `oci-layout` 里的版本声明合法，避免有人把普通压缩包改个目录名滥竽充数；第二，递归检查时要同时覆盖单镜像 manifest 和多架构 index，只要任意一层引用缺失，就立即抛错终止，绝不能带着隐患进入导入环节。此外，脚本最好以只读方式运行，并把校验结果和耗时一并写入发布日志，方便事后审计。每次校验完成后，还应把校验摘要与二进制包一同归档，后续复盘时能快速定位是哪一次摆渡出的问题。

如果客户合规要求更严，可用 `cosign` 对 tar 做分离签名，或 GPG 签清单，公钥提前放到校验节点。

还建议用 `skopeo inspect --raw` 确认 mediaType 为 `application/vnd.oci.image.index.v1+json` 且包含预期架构，避免运行时解析失败。

```bash
# 离线校验标准流水线（写进部署脚本，任一步失败立即终止）
set -euo pipefail
PKG="/srv/offline/delta-202612.tar"

# 1. 整包 sha256 校验
( cd "$(dirname "$PKG")" && sha256sum -c delta-202612.tar.sha256 )

# 2. 验证 OCI 根签名（可选，需提前导入公钥）
cosign verify-blob \
  --key /etc/offline/cosign.pub \
  --signature "${PKG}.sig" \
  "$PKG"

# 3. 解包到临时目录并做全链哈希闭合核验
WORK=$(mktemp -d)
tar -xf "$PKG" -C "$WORK"
python3 /opt/oci-tools/verify_oci.py "$WORK"

# 4. 原始 manifest 结构核验
skopeo inspect --raw "oci:$WORK" | jq '.manifests[].platform'
```

| 校验层级 | 检出问题类型 | 校验耗时（2GB 包） | 失败处理方式 |
| --- | --- | --- | --- |
| 整包 sha256 | 传输截断、磁盘坏块 | 约 4～6 秒 | 阻断解包，重新摆渡 |
| blob 文件名一致性 | 单文件篡改、落盘损坏 | 约 5～8 秒 | 丢弃损坏层并定位来源 |
| manifest 引用闭合 | 漏拷子层、缺 config | 约 1～2 秒 | 拒绝导入并告警 |
| cosign/GPG 签名 | 非法包伪造、内部替换 | 约 1 秒 | 阻断发布并人工审计 |

## 五、目标运行时导入与兼容适配

校验通过只是拿到通行证。隔离区引擎并不一致：老机房用 Docker 20.10/24，新集群用 containerd 1.6/1.7，边缘盒子只装 Podman，同一个 `oci-archive` 直接丢过去大概率翻车。

我曾用 `skopeo copy` 生成标准 `oci-archive`，老机器执行 `docker load -i` 报 `invalid tar header`，因为 Docker 20.10 只认私有 `docker-archive` 结构。

### 5.1 运行时导入兼容矩阵

分环境处理：Docker 节点额外产出 `docker-archive` 或用 `skopeo copy oci-archive:... docker-daemon:...` 导入；containerd 节点直接 `ctr -n k8s.io images import` 最省事。

注意命名空间：kubelet 查的是 `k8s.io`，若 `ctr images import` 漏了 `-n`，镜像会进 `default`，Pod 会一直卡在 `ImagePullBackOff`。

| 运行时版本 | 支持 OCI Archive | 支持 Docker Archive | zstd 压缩层支持 | 推荐导入方式 |
| --- | --- | --- | --- | --- |
| Docker Engine 20.10 | 不支持 | 支持 | 不支持 | 用 `docker-archive` 或 `docker load` |
| Docker Engine 24+ | 支持 | 支持 | 支持（24+） | OCI 或 docker-archive 均可 |
| containerd 1.6+ | 原生支持 | 支持 | 支持 1.5+ | `ctr -n k8s.io images import` |
| Podman 4.x+ | 原生支持 | 支持 | 原生支持 | `podman load` 或 `skopeo copy` |
| Harbor 2.x 仓库 | 支持 OCI 推送 | 支持 | 支持 | `skopeo copy oci:... docker://` |

### 5.2 压缩算法与权限坑

另一个隐蔽问题是 zstd 压缩层（`application/vnd.oci.image.layer.v1.tar+zstd`），Docker 24 以前不认这个 mediaType，一启动就解压失败。离线产线统一在 CI 构建 gzip 层。

权限也常见：非 root 构建会留下 UID 1000 或 65534 属主，开启 `rootless` 或 `--userns-remap` 时可能报 `permission denied`，统一 `chmod 0644` 并保持目录可读。对于多租户隔离区，建议在导入后用只读挂载校验一遍文件权限，确认运行用户对二进制层与配置目录都有最小可读权限，避免上线后才暴露权限问题。

```dockerfile
# 离线交付友好的多阶段构建：固定基础摘要、仅保留运行薄层
FROM registry.corp.local/base/debian:12@sha256:4b2f0c9d7e11 as builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-s -w" -o /out/order-svc ./cmd/order

FROM registry.corp.local/base/debian:12@sha256:4b2f0c9d7e11
COPY --from=builder /out/order-svc /usr/local/bin/order-svc
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/order-svc"]
```

这个 Dockerfile 有两个优化点：用 `@sha256:` 钉死基础镜像摘要，防止上游重打 Tag 导致基础层变化；两阶段复用同一基础镜像，产物只增加十几兆二进制层，离线增量长期维持在 20MB 左右。

## 六、仓库中转与批量分发编排

隔离区扩大到 36 台节点、12 个机柜后，逐台拷 U 盘不现实。我们改为中心辐射：摆渡机校验并合并增量包，推入隔离区唯一 Harbor，节点统一从内网域名拉取。

并发也要控：所有节点同时拉取会打满 Harbor 出口带宽，导致容器启动超时。我们限流 200MB/s 并按机柜滚动执行。

### 6.1 批量目录推送到仓库

批量推送到 Harbor 比直接用 `skopeo sync` 更可控，因为递归扫目录容易带上临时残留文件，失败回滚粒度也粗。我们写了批量脚本，先校验摘要再逐个推送并记录回执。

```bash
#!/usr/bin/env bash
# 批量推送 OCI 目录到内网 Harbor
set -euo pipefail
CACHE="/srv/oci-cache"
HARBOR="harbor.intra.corp.local"
MANIFEST="$CACHE/push-list.txt"

while IFS="|" read -r src name tag; do
  [[ -z "$src" ]] && continue
  echo "[PUSH] ${src} -> ${HARBOR}/prod/${name}:${tag}"
  skopeo copy --retry-times 3 \
    --dest-cert-dir /etc/containers/certs.d/${HARBOR} \
    "dir:${CACHE}/${src}" "docker://${HARBOR}/prod/${name}:${tag}"
  skopeo inspect "docker://${HARBOR}/prod/${name}:${tag}" \
    --format '{{.Digest}}' >> "$CACHE/digests.log"
done < "$MANIFEST"
```

### 6.2 分发清单与回滚点

回滚要简单，必须保留上一版 Tag 与 manifest 摘要，不能直接覆盖同一 Tag。我们每次打双标签：不可变标签 `20261228-a91f3c` 加浮动标签 `prod-latest`，K8s Deployment 推荐直接用不可变标签或摘要。

推送失败靠 `--retry-times 3` 重试，仍失败就记清单跳过，下一轮只补缺失部分。过去半年 48 次发版仅触发 3 次局部补推，未发生旧层误覆盖。

对于跨机房的备件分发，我们还给每个机柜准备了一份只读校验镜像，定期抽样比对摘要，避免介质静默损坏长期潜伏。

| 分发拓扑方案 | 适用节点规模 | 带宽放大倍数 | 运维复杂度 | 离线环境推荐度 |
| --- | --- | --- | --- | --- |
| U 盘逐台拷贝导入 | 1～5 台 | 1x | 最低 | 仅限极小型或应急场景 |
| 单向摆渡 + 本地 tar 分发 | 6～20 台 | N 倍（等于节点数） | 低 | 小规模临时过渡可用 |
| 内网 Harbor 中心仓库 | 20～500 台 | 1x 入库 + 集群拉取 | 中，需配证书与权限 | 推荐，最主流稳定方案 |
| Harbor + 机柜级缓存节点 | 500 台以上 | 接近 1x，省跨机柜带宽 | 高，需多级容量规划 | 超大规模多机房必备 |

## 七、六个高频坑与排障实录

前后踩了这么多坑，最值得总结出来的六条基本覆盖了 90% 的离线容器交付故障。前两条都是「看着像成功、实则埋雷」的假阳性问题，真到生产扩容时才爆出来。

第一条，把 `oci-archive` 当增量包反复重打全量，tar 依然包含所有历史层。第二条，只比较顶层镜像 Digest，忽略多架构子 manifest 缺块，漏了 arm64 config 时 x86 正常、ARM 节点才报 `no match for platform`。

| 序号 | 高频坑场景 | 典型报错或现象 | 根因 | 规避措施 |
| --- | --- | --- | --- | --- |
| 1 | 增量包体积和全量几乎一样 | tar 毫无缩减 | 每版重打 `oci-archive` 未做 blob 差集 | 按 sha256 集合构建增量，不重复打包存量层 |
| 2 | 多架构镜像在 ARM 节点失败 | `no match for platform` | 仅同步了 x86 manifest 漏了索引子项 | 全量 `--all` 并校验全部子 manifest |
| 3 | 导入报 digest mismatch | `blob missing or corrupted` | 拷贝中断或并发写入留下半截 blob | 落盘先写临时文件再原子 rename |
| 4 | 老 Docker 导入 OCI 包报错 | `invalid tar header` | Docker 20.10 不识别 OCI Layout | 老环境转 `docker-archive` 交付 |
| 5 | K8s Pod 一直 ImagePullBackOff | 镜像明明导入了却找不到 | `ctr import` 未加 `-n k8s.io` | 显式指定命名空间并核对镜像名 |
| 6 | Harbor 报证书或权限拒绝 | `x509: certificate signed by unknown authority` | 私有 CA 未放入 `certs.d` 目录 | 正确部署 CA 目录，杜绝关闭 TLS 校验 |

第三条在并发同步时高发：两个 Job 同时写同一基础层，其中一个被 OOM kill 就会留下半成品。后来统一先写 `.tmp`，算完哈希再原子改名。

第四条是老 Docker 兼容；第五条是 containerd 命名空间，可用 `crictl images` 核对；第六条是 TLS 证书，绝不能关校验。此外 Harbor GC 后短时间内可能报层 404，批量推送要避开 GC 窗口。

## 八、上线前检查清单与验收

这套方案在老客户稳定跑了两个季度：14 个服务升级包从 28GB 降到 190MB，摆渡耗时从 45 分钟压到 2 分 40 秒，导入失败率降为 0。每次发布前按检查清单逐条勾选，避免临时加塞镜像打乱索引。

除了技术验收，我们还会把每批交付包的关键指标归档到只读台账，记录包体大小、摆渡耗时、节点导入结果与回滚演练情况。只要某个版本的回滚步骤没在演练环境跑通，哪怕校验通过也不允许放行。

验收指标定得很硬：全量校验 100% 通过；增量包不超过全量包 15%；单节点导入 6 个镜像小于 45 秒；回滚不产生重复层；归档保留版本与签名元数据，一分钟内可追溯提交号。

下面 `release-manifest.json` 记录版本、架构、blob 数与签名摘要，摆渡校验脚本先读它再决定合并哪几份增量包。

```json
{
  "release": "2026.12.28-hotfix2",
  "commit": "a91f3c7e",
  "created_at": "2026-12-28T14:20:00+08:00",
  "architectures": ["linux/amd64", "linux/arm64"],
  "baseline_id": "2026.12.10-base",
  "delta_blobs": 14,
  "delta_bytes": 199229440,
  "images": [
    {
      "name": "prod/order-svc",
      "tag": "20261228-a91f3c7e",
      "digest": "sha256:8f7a1c9b0e12d3a4567890abcdef1234567890abcdef1234567890abcdef1234"
    }
  ],
  "bundle_sha256": "3c9f60b2b2a44d3e119d7a0b21c4e8f9a10b20c30d40e50f60718293a4b5c6d7",
  "signature_alg": "cosign-ed25519"
}
```

| 上线前检查项 | 通过标准 | 校验方式 | 异常处置 |
| --- | --- | --- | --- |
| 镜像清单核对 | 服务名、Tag 与发布单一致 | 比对 `release-manifest.json` | 冻结发布并重拉清单 |
| 多架构完整性 | x86/ARM 子清单及层齐全 | `skopeo inspect --raw` | 补拉 `--all` 重新打包 |
| 增量层去重 | 新包仅含未入库 blobs | 运行 `build_delta_pack.py` 报告 | 重建增量包 |
| 全链哈希校验 | 整包与 OCI 内部摘要一致 | `sha256sum -c` 与 `verify_oci.py` | 丢弃坏包重新摆渡 |
| 签名验证 | cosign/GPG 校验通过 | 隔离区公钥核验 | 阻断导入并审计来源 |
| 目标运行时适配 | 对应 OCI 或 docker-archive | 在预发靶机实际导入 | 转换归档格式再发 |
| 回滚基线保留 | 上一版包与摘要仍在库中 | 检查基线归档目录 | 补留基线后放行 |
| K8s 命名空间核对 | 导入后 `crictl images` 可见 | 节点执行快速检查 | 指定 `-n k8s.io` 重导 |

除此之外，验收阶段还要关注异常路径本身是否可观测：每次拦截坏包或校验失败，都要记录具体缺失的摘要、目标节点和操作人。只有把失败原因沉淀成可检索的清单，下一次遇到同类故障时，团队才能在几分钟内确认是重传还是回滚，而不是靠记忆反复试错。
