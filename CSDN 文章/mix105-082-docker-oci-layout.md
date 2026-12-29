# Docker 离线 OCI 镜像包实战：skopeo 增量同步与校验分发

同一份镜像有两种不同的交付需求：空白节点需要完整镜像，已有基础层的隔离区只需要补齐缺失对象。两者的区别取决于接收端能提供哪些字节，而不是镜像标签相隔几个版本。

以订单服务从 `r1` 更新到 `r2` 为例。假设两个版本共用一个运行环境，只有应用二进制发生变化。离线介质可以省去相同的基础层，但仍须携带新入口、变化的配置和清单，才能确定新版本如何启动。

## 一、离线镜像包的结构与边界

### 完整归档与增量包

`docker save` 将本地镜像及相关层导出为归档。一次导出多个标签时，共用层不一定重复存储。但命令没有接收端库存参数，不能根据另一台机器上已有的内容决定省略哪些层。

同样，`skopeo copy` 写出完整 OCI 归档时，也不会自动生成跨版本补丁。把归档换成目录的价值在于可以按文件访问独立对象，不必先拆开上一版的整个 tar 文件。

| 交付形式 | 入口与组织方式 | 消费方式 | 对基线的依赖 |
| --- | --- | --- | --- |
| `docker-archive:` | Docker 保存格式的归档 | `docker load` | 完整归档可独立导入 |
| `oci:` | OCI 布局目录，入口为 `index.json` | 按名称读取镜像或遍历描述符 | 本文要求所有引用都在本地 |
| `oci-archive:` | 用 tar 封装 OCI 布局 | 由支持该格式的工具读取 | 完整归档可独立交付 |
| `dir:` | containers/image 定义的目录格式 | 通过对应传输接口读取 | 不能套用 OCI 目录路径规则 |
| 自定义增量 tar | 新版入口文件和新增对象 | 先与指定基线合并，再验证 | 依赖被省略的对象 |

这里的基线指隔离区保留的、经过校验的只读 OCI 目录。容器正在运行不代表基线存在。运行时可能只保留了解包后的文件系统快照，无法从中直接取回原始压缩层。

```mermaid
flowchart TD
    A[源仓库固定摘要] --> B[新版完整 OCI 目录]
    B --> C[按摘要计算差集]
    D[已确认的基线库存] --> C
    C --> E[新版入口与差集对象]
    E --> F[签名核验与归档检查]
    F --> G[独立暂存目录]
    H[隔离区只读基线] --> G
    G --> I{引用完整且平台符合要求}
    I -->|通过| J[推送内网仓库或转换归档]
    I -->|失败| K[保留旧版并列出缺失对象]
```

### 从入口定位镜像层

`oci-layout` 声明布局版本，`index.json` 列出入口描述符。描述符里的 `mediaType` 说明对象类型，`digest` 标识内容，`size` 给出原始对象的字节数。三者承担不同的校验职责。

以 SHA-256 为例，摘要冒号后面的十六进制字符串就是 `blobs/sha256/` 下的文件名。文件名只是期望值；只有重新读取文件并计算摘要，才能知道文件内容是否与名称相符。

入口可以指向单个平台的镜像清单，也可以指向另一份镜像索引。后者通过 `manifests` 数组列出子项。到达镜像清单后才出现 `config` 和有序的 `layers` 数组。

假设两个平台共用一层静态资源。沿两个子清单分别向下查找，会遇到两次相同的摘要。传输清单只需记录一次该对象，但恢复时仍应保留两个清单中的引用以及各自的层顺序。

层的顺序决定文件系统的叠加结果。上层可以覆盖下层文件，也可以用白化标记表示删除。把所有层按文件名排序后依次解压，既可能恢复错误的文件版本，也可能留下本应删除的路径。

### 区分三种镜像摘要

镜像清单中的层摘要针对存储字节。对于 gzip 压缩层，摘要覆盖压缩流；镜像配置里的 `rootfs.diff_ids` 则对应解压后的层 tar 字节流，不是对最终根文件系统计算的摘要。

假设对同一个 tar 流采用两组压缩参数，得到不同的 gzip 字节流。两份对象的 DiffID 相同，层摘要却不同。按 DiffID 复用旧压缩文件会导致新清单中的摘要校验失败。

另一个容易混淆的值是根目录 `index.json` 的摘要。该文件可能包含本地引用名称，并不等同于仓库中多架构索引的摘要。核对仓库身份时，应读取选定入口描述符的摘要。

## 二、按目标平台准备完整镜像

### 固定源端镜像版本

示例使用 Linux、Bash、GNU coreutils、GNU tar、jq 和支持多架构复制的 Skopeo。源端与接收端分别使用独立工作目录。示例域名代表已配置访问凭据和受信任证书的私有仓库。

假设源仓库的 `r2` 指向 OCI 镜像索引，仅包含 `linux/amd64`、`linux/arm64` 两个可运行的镜像。先从已核准的发布记录取得完整索引摘要，赋给环境变量 `ROOT_DIGEST`，避免复制期间标签发生漂移。

```bash
set -euo pipefail
repo=registry.example.org/prod/order
: "${ROOT_DIGEST:?missing approved index digest}"
[[ $ROOT_DIGEST =~ ^sha256:[0-9a-f]{64}$ ]]
src="docker://$repo@$ROOT_DIGEST"
mkdir r2
skopeo copy --all --preserve-digests "$src" oci:r2:order
jq -e --arg d "$ROOT_DIGEST" '
  (.manifests | length) == 1 and
  .manifests[0].digest == $d and
  .manifests[0].annotations["org.opencontainers.image.ref.name"] == "order"
' r2/index.json
```

`order` 是本地布局中的引用名称，`r2` 是本次使用的新目录。目录创建失败时停止复制，可以防止历史版本留下的无关对象混入本次库存。首次准备 `r1` 时使用相同流程和对应的旧版摘要。

`--preserve-digests` 要求复制过程保留摘要。若源清单需要转换格式或层需要重新压缩，命令可能失败。允许转换时应将输出视为新的交付物，重新确定目标摘要并核准其与源版本的对应关系。

源站使用私有证书颁发机构时，信任目录应与实际访问的主机名和端口匹配。读取源仓库和写入内网仓库可能使用不同的证书链，配置源端证书不会自动解决目标端信任问题。

### 确定平台覆盖范围

`--all` 复制源列表及其关联镜像，不会为缺失的架构生成新镜像。只需要单平台时，可在 `copy` 子命令之前指定全局平台参数。

例如，仅导出 ARM64 镜像时，可在独立目录执行 `skopeo --override-os linux --override-arch arm64 copy "$src" oci:arm-only:order`。该目录不参与后续双平台差集计算。

单平台复制选中的是子清单，因此输出摘要通常不同于源索引摘要。若发布单只记录了父索引，仍须从该索引查出选中子项的摘要，才能判断复制结果是否对应指定平台。

平台选择还可能涉及 `variant`、操作系统版本或特定功能。同一架构存在多个变体时，只比较架构名称可能匹配多个候选项。验收条件应明确目标变体以及缺省值的处理方式。

多架构索引还可能包含证明材料。标为 `unknown/unknown` 的条目不能直接计入可运行平台数量。本文示例限定为普通镜像；包含附加制品时，需要另行定义允许的类型及其验证规则。

附加签名也可能通过仓库的反向引用机制关联到镜像，而不是从索引向下可达。复制全部平台不表示这些签名已经随镜像迁移。离线验证所需的证明材料应单独列入交付清单。

## 三、计算可复现的增量对象集合

### 基线以接收端为准

设新版入口能访问的全部对象摘要组成集合 `T`，接收端确认可用的对象组成集合 `B`。需要传输的对象集合为 `T − B`。两个根文件不在这个差集里，每次交付均附带新版原件。

若源端已经生成了 `r1`，但隔离区尚未接收成功，则不能直接用源端目录代替 `B`。单向通道无法返回实时库存时，可以预先约定固定基线，并在接收端保留该基线直至依赖它的版本全部退出使用。

| 基线方案 | 构建差集的依据 | 从空目录恢复新版所需材料 | 适用限制 |
| --- | --- | --- | --- |
| 无基线 | 空集合 | 新版完整布局 | 初次部署或库存不可确认 |
| 固定基线 | 同一份已核验快照 | 固定基线和目标版本差集 | 后续差集可能反复携带相同对象 |
| 逐版基线 | 上一版完整对象集 | 初始快照和必要的中间增量 | 任一中间版本缺失都需检查依赖 |
| 按站点盘点 | 指定站点的有效库存 | 该站点库存和专用差集 | 不能假定其他站点具有相同内容 |

例如，初始版本只包含对象 A，第二版需要 A、B，第三版需要 B、C。以第二版为基线时，第三版差集只有 C。直接应用到初始版本会缺少 B，即使第三版差集自身的校验完全通过。

若第三版改为相对初始版本计算，则差集是 B、C，不需要经过第二版。选择哪一种方案，取决于各站点能否保证安装顺序，以及中间版本是否还可取得。

### 按对象字节数估算体积

假设新版包含一个已存在的 480 MiB 基础层、两个分别为 12 MiB 和 8 MiB 的新应用层，另有合计 16 KiB 的新索引、清单和配置对象。各项均按存储字节计量，基础层只计一次。

全量对象共 `500 × 1024 + 16 = 512016 KiB`，差集共 `20 × 1024 + 16 = 20496 KiB`，占比约为 4.00%。这只是给定假设下的对象体积，不包含根文件、tar 填充、签名及传输协议开销。

若基础层也重新压缩并产生新摘要，而基线没有相同字节的对象，则差集会增加 480 MiB。即使应用源代码只调整一行，传输量仍可能接近全量。判断原因应先按大小排列新增层，再追溯构建步骤。

多服务发布也应先对摘要取并集，再汇总字节数。按服务逐项相加会重复计算共享层；只看命中的对象数量则会高估大量小配置文件带来的节省。

### 生成差集归档

以下命令假设 `r1` 和 `r2` 都是已验证的独立布局，只有 SHA-256 普通文件，且无不可达对象。`r1` 与接收端约定的基线一致。两个目录从生成库存起保持只读，直至归档完成。

```bash
set -euo pipefail
export LC_ALL=C
for v in r1 r2; do
  (cd "$v" && find blobs/sha256 -type f -printf '%p\n' | sort -u) > "$v.list"
done
comm -13 r1.list r2.list > added.list
printf '%s\n' oci-layout index.json > members.list
cat added.list >> members.list
tar -C r2 --no-recursion --verbatim-files-from -cf delta.tar -T members.list
wc -l added.list
wc -c < delta.tar
```

`comm` 要求输入采用相同排序规则。第一列是旧版独有路径，第二列是新版独有路径，第三列是共同路径。`-13` 隐藏第一、三列，输出可直接交给 tar 的相对路径。

清单按行存储的前提是路径经过约束，只含固定目录前缀和十六进制摘要。对于可写的任意目录，单纯扫描普通文件无法证明名称合法，也不能证明同名文件的内容相同。

若使用长期累积的缓存，目录可能包含已删除标签的旧清单。此时应从选定入口遍历引用并输出可达路径，替换示例中的目录扫描。否则归档虽然可能可用，却会把无关对象一并送入隔离区。

即使 `added.list` 为空，也不能据此判断版本完全相同。例如，本地引用名称发生变化而目标描述符未变，差异只存在于入口文件。接收端仍须按新版入口解析名称。

## 四、建立离线校验与恢复流程

### 绑定版本与包内容

同一介质上的 tar 和校验值可以同时被替换。摘要用于判断内容是否与给定值一致，发布者身份则由预先受信任的签名密钥确认。签名对象还应包含基线和目标版本，以免合法旧包被误用于新任务。

示例采用 GnuPG 分离签名。发送端的 `SIGNER` 指向获准签名的密钥，`BASE_DIGEST` 为已核准的旧版入口摘要。发布记录使用固定字段，归档名称固定为 `delta.tar`，避免从外部记录读取任意文件路径。

```bash
: "${SIGNER:?}" "${BASE_DIGEST:?}"
jq -n --arg base "$BASE_DIGEST" --arg target "$ROOT_DIGEST" \
  --arg hash "$(sha256sum delta.tar | cut -d' ' -f1)" \
  '{release:"r2", image:"prod/order", base:$base, target:$target,
    platforms:["linux/amd64","linux/arm64"], tar_sha256:$hash}' > release.json
gpg --local-user "$SIGNER" --detach-sign --output release.sig release.json
```

介质只需携带归档、发布记录和分离签名。接收端的专用公钥环通过独立渠道配置，仅含允许签发该类镜像的公钥。密钥轮换或撤销后，离线节点需要同步更新信任材料。

接收端从独立审批记录设置 `ROOT_DIGEST` 和 `BASE_DIGEST`，而不是从待检文件中提取预期值。下例还要求只读基线 `r1` 的唯一入口与发布记录相符。

```bash
set -euo pipefail
gpgv --keyring /etc/offline/release.gpg release.sig release.json
jq -e --arg b "${BASE_DIGEST:?}" --arg t "${ROOT_DIGEST:?}" '
  .release == "r2" and .image == "prod/order" and
  .base == $b and .target == $t and
  .platforms == ["linux/amd64","linux/arm64"] and
  (.tar_sha256 | test("^[0-9a-f]{64}$"))' release.json
jq -e --arg b "$BASE_DIGEST" '
  (.manifests | length) == 1 and .manifests[0].digest == $b' r1/index.json
printf '%s  delta.tar\n' "$(jq -r .tar_sha256 release.json)" | sha256sum -c -
```

基线入口正确并不代表所有旧层仍然存在。若介质空间不足导致旧对象被清理，入口文件可能完好无损，只有沿新清单查找实际文件时才会发现缺失。

### 限制归档成员范围

增量 tar 只允许两个根文件和规范的摘要路径。解包应使用非特权账户、独占空目录和有容量限制的文件系统。以下示例使用已更新安全补丁的 Python 3.12 或更高版本，并限定输入为未压缩 tar。

```python
import re, tarfile, tempfile
from pathlib import Path

out = Path(tempfile.mkdtemp(dir="."))
seen = set()
with tarfile.open("delta.tar", "r:") as tf:
    for item in tf:
        n = item.name
        valid = re.fullmatch(r"oci-layout|index\.json|blobs/sha256/[0-9a-f]{64}", n)
        if not valid or not item.isfile() or n in seen:
            raise ValueError(n)
        seen.add(n)
        tf.extract(item, out, filter="data")
if not {"oci-layout", "index.json"} <= seen:
    raise ValueError("missing layout metadata")
print(out)
```

路径白名单拒绝绝对路径、父目录跳转和多余目录，普通文件检查拒绝软链接、硬链接和设备文件。若提取中途失败，暂存目录可能已含部分文件，应整体隔离，不能从该目录继续发布。

示例只展示成员筛选，不限制对象数量和处理时间。接收端还应按介质容量设定成员总数、逻辑字节数和元数据大小上限。稀疏文件的逻辑长度可能远大于实际占用的归档空间。

### 恢复缺失的对象

将上一步输出的目录记为暂存根目录。恢复时从新版 `index.json` 出发，先查暂存目录，缺失时再从 `r1` 的相同相对路径复制。旧基线中的 `index.json` 和 `oci-layout` 不参与覆盖。

与直接复制整个旧目录相比，按需恢复不会带入旧版独有的对象。对于很大的共享层，可以使用文件系统的写时复制功能。硬链接则意味着两个路径共享同一份文件内容，原地写入会破坏只读基线的假设。

以下两个 Python 片段按顺序组成一个校验程序。参数依次为暂存目录、基线目录和已核准的目标摘要。程序假设根目录及基线不含链接，校验期间没有其他写入者，只处理示例约定的 OCI 类型。

```python
import hashlib, json, re, shutil, sys
from pathlib import Path

root, base = map(Path, sys.argv[1:3])
def read(p):
    return json.loads(p.read_bytes())

def fetch(d):
    key = d["digest"]
    if not re.fullmatch(r"sha256:[0-9a-f]{64}", key):
        raise ValueError(key)
    rel = Path("blobs/sha256") / key[7:]
    p = root / rel
    if not p.exists():
        p.parent.mkdir(parents=True, exist_ok=True)
        shutil.copyfile(base / rel, p)
    if p.stat().st_size != d["size"]:
        raise ValueError((key, "size"))
    with p.open("rb") as f:
        if hashlib.file_digest(f, "sha256").hexdigest() != key[7:]:
            raise ValueError((key, "digest"))
    return p
```

文件长度检查能快速识别截断，无法区分相同长度的不同内容。摘要计算使用二进制流，避免整层读入内存。对于清单和配置也应先验证原始字节，再解析 JSON，不能先格式化再计算摘要。

```python
prefix = "application/vnd.oci.image."
def walk(d):
    p = fetch(d)
    kind = d["mediaType"]
    if kind == prefix + "index.v1+json":
        children = read(p)["manifests"]
        if not children:
            raise ValueError("empty index")
        for child in children:
            walk(child)
    elif kind == prefix + "manifest.v1+json":
        m = read(p)
        fetch(m["config"])
        for layer in m["layers"]:
            fetch(layer)
    else:
        raise ValueError(kind)

if read(root / "oci-layout")["imageLayoutVersion"] != "1.0.0":
    raise ValueError("layout version")
entry, = read(root / "index.json")["manifests"]
if entry["digest"] != sys.argv[3]:
    raise ValueError("unexpected root")
walk(entry)
```

这段程序校验入口身份和向下引用的字节完整性，不是完整的 OCI 规范验证器。它不解压文件系统层，也不检查未被引用的额外文件。发布前还需核对引用名称、配置类型、允许的压缩格式及实际平台。

大规模镜像集合可能反复引用同一层。只读条件下可按摘要缓存已验证的长度，后续引用仍须比较声明长度。对于嵌套索引，还应限制最大深度和访问次数，避免重复遍历占用过多资源。

## 五、从完整布局分发到目标运行时

### 核对实际平台集合

假设恢复目录的路径已写入变量 `WORK`。示例要求唯一入口名为 `order`，其下恰有两个直接指向镜像清单的平台描述符。排序后比较完整数组，可以发现缺项、重复项和多余平台。

```bash
set -euo pipefail
: "${WORK:?}"
jq -e '.manifests[0].annotations["org.opencontainers.image.ref.name"]
  == "order"' "$WORK/index.json"
skopeo inspect --raw "oci:$WORK:order" | jq -e '
  .mediaType == "application/vnd.oci.image.index.v1+json" and
  all(.manifests[]; .mediaType == "application/vnd.oci.image.manifest.v1+json") and
  ([.manifests[].platform | .os + "/" + .architecture] | sort)
    == ["linux/amd64","linux/arm64"]'
```

这项检查只读取平台声明。进一步核对时，按各子清单的 `config.digest` 打开配置对象，将其中的 `os`、`architecture` 与父索引逐项比较。声明冲突时应停止导入，检查镜像构建和索引组装过程。

配置也不能证明应用二进制的指令集正确。例如，构建阶段固定输出 amd64 程序，却把同一程序复制到两个平台的运行镜像中，索引和配置仍可能通过检查。因此还需在对应架构上执行启动测试。

### 选择镜像导入路径

| 接收目标 | 交付操作 | 验证重点 |
| --- | --- | --- |
| 内网 Harbor | 通过 `docker://` 推送恢复后的完整引用 | 目标索引摘要、子清单和拉取权限 |
| Docker Engine | 按平台生成 `docker-archive:` 后执行 `docker load` | 本地标签、架构、入口命令 |
| containerd | 导入完整 OCI 归档，选择实际使用的命名空间 | 镜像引用是否与工作负载一致 |
| Podman | 加载受支持的归档或复制到本地镜像存储 | 导入账户与运行账户的存储是否一致 |

内网仓库可以保留多平台入口，而为 Docker 节点生成的单平台归档需要显式指定架构。下面两条路径相互独立，后者假设目标节点使用 Linux amd64，且支持归档内的层格式。

```bash
dst=harbor.example.org/prod/order:r2
skopeo copy --all --preserve-digests "oci:$WORK:order" "docker://$dst"
skopeo inspect --raw "docker://$dst" > remote-index.json
test "sha256:$(sha256sum remote-index.json | cut -d' ' -f1)" = "$ROOT_DIGEST"

skopeo --override-os linux --override-arch amd64 copy \
  "oci:$WORK:order" "docker-archive:order-amd64.tar:$dst"
docker load -i order-amd64.tar
docker image inspect "$dst" --format '{{.Os}}/{{.Architecture}}'
```

仓库回读比较的是原始索引字节，而不是经 jq 重新序列化后的文本。若目标仓库对清单进行转换，回读摘要可能变化。此时应明确转换发生在哪一步，不能直接用新的摘要替换审批记录。

`docker image inspect` 返回的镜像 ID 与仓库索引摘要含义不同。单平台归档可能改变清单表示，验收应记录目标标签、配置摘要和选中的平台，而非要求本地镜像 ID 等于多架构索引摘要。

使用 containerd 时，可先用 `oci-archive:` 输出完整归档，再按目标版本支持的参数运行 `ctr -n k8s.io images import`。需要保留全部平台时，导出和导入两端都需明确多平台选项。

Kubernetes 节点还需要通过 `crictl images` 核实实际 CRI 端点看到的镜像名。即使本地已有镜像，`imagePullPolicy: Always` 仍会触发拉取流程；完全断网的预装方案应单独验证拉取策略。

### 区分压缩与权限问题

归档文件可以正常读取，不表示运行时能解压其中的每一种层。外层 tar 的压缩方式与清单声明的层压缩方式彼此独立。重新压缩外层归档不会把内部 zstd 层转换成 gzip 层。

当目标只接受 gzip 时，应在构建或受控转换阶段生成兼容层。层摘要变化会传递到清单和父索引，依赖旧摘要的签名及差集也要重新生成。仅修改媒体类型字段不能改变压缩字节。

宿主机读取归档的权限与容器进程执行程序的权限也应分开检查。前者取决于归档路径和导入账户，后者取决于镜像内的执行位、目录搜索权限、运行用户以及挂载策略。

例如，程序以用户 `10001` 启动，文件模式为 `0644`，即使程序归该用户所有，也没有执行位。修复位置是构建产物或镜像内的复制步骤，而不是宿主机上保存镜像层的摘要文件。

## 六、验证分发成本与回滚条件

### 分开计算两段流量

跨隔离边界的流量取决于基线差集，内网仓库的出口流量取决于各节点缺失的对象。两段链路使用不同的库存，不能把差集大小直接当成每个节点的下载量。

假设十台同架构节点都要获取一个 12 MiB 新层，其中三台还缺少 480 MiB 的基础层。忽略元数据、协议和重试，且节点间没有共享缓存，则仓库需要发送 `10 × 12 + 3 × 480 = 1560 MiB`。

若仓库可用于本次分发的总吞吐量恒定为 60 MiB/s，传完这些层的理论时间下限为 26 秒。增加并发不会降低这个由总字节数决定的下限，实际完成时间还受解压、写盘和节点调度影响。

评估分批策略时，可将缺少基础层的节点分散到不同批次。仅按机器数量平均分组，可能使某一批次集中下载大层，而其他批次只需拉取小应用层。

### 用故障注入验证边界

以下测试以独立的临时副本为对象，每次只改变一个条件。测试内层校验时从已经通过签名和整包检查的暂存副本开始，避免外层检查提前终止，导致内层逻辑没有被执行。

| 假设操作 | 应出现的结果 | 可验证的边界 |
| --- | --- | --- |
| 将归档截短一个字节，保留原签名记录 | 归档摘要不符 | 即使截掉的是填充字节也能检出 |
| 从暂存目录和测试基线同时移除某个配置对象 | 恢复时报告缺失路径 | 仅检查现有文件不足以发现漏项 |
| 等长替换应用层中的一个字节 | 长度检查通过，摘要检查失败 | 文件大小不能证明内容正确 |
| 使用合法的单平台布局执行双平台验收 | 平台集合不匹配 | 引用完整不代表满足部署要求 |
| 将镜像导入独立测试命名空间 | 目标命名空间无对应引用 | 内容已落盘与镜像可见性不同 |

缺失对象测试需要同时控制两个目录。只删除暂存目录中的共享层，而基线仍保留正确副本，预期结果应是恢复成功。这个对照可以区分正常复用和校验程序遗漏引用。

若校验失败，记录首次失败的父清单摘要、对象路径、期望长度和实际长度。相同对象可能被多个平台引用，沿父清单反向查找可以确定受影响的镜像，避免重复传输无关层。

### 确定版本切换时点

归档到达、目录恢复、仓库推送和节点可运行是四个不同状态。只有接收端已保存可再次读取的完整对象集合，才具备成为下一次增量基线的条件。单纯收到归档不能证明该条件成立。

批量分发时，每个镜像分别记录目标仓库引用和回读摘要。部分推送成功后保持旧部署不变，重试前核对已成功条目的远端内容。全部必需镜像通过检查后，再统一变更工作负载引用。

回滚应使用保留的旧索引摘要，而不是期待浮动标签仍指向旧版。若内网仓库启用了垃圾回收，还需通过保留策略保护旧清单及其引用的层。只保存摘要字符串无法恢复已删除的内容。

验证回滚时，使用没有镜像缓存的测试节点按旧摘要重新拉取，再检查启动命令、挂载和健康探针。已有节点上的缓存可能掩盖仓库缺层，冷启动测试能直接验证旧版本是否仍可独立取得。

镜像回滚只恢复程序及其打包的文件系统，不会自动撤销数据库迁移或持久卷变更。若新版写入了旧程序无法识别的数据格式，版本切换前还需验证数据兼容性或准备独立的数据恢复方案。
