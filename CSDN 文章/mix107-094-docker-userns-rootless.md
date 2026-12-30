# Docker 用户命名空间映射与 Rootless 模式解析：UID 映射与卷权限约束

> 在默认配置下，容器内的 `root` 进程与宿主机内核中的 `root`（UID 0）共享同一套数字身份标识。一旦发生容器逃逸或不当挂载宿主机敏感目录，容器内进程即可直接以宿主机最高权限操作底层资源。Linux 用户命名空间（User Namespace）与 Docker Rootless 模式通过重构用户标识映射关系收敛了这一攻击面，但同时也引入了持久化卷权限失配、cgroups 委托与网络能力受限等工程约束。

## 一、容器特权边界与标识隔离需求

容器技术在设计上依赖 Linux 内核的命名空间（Namespace）实现视图隔离，并结合控制组（Cgroups）完成资源配额限制。然而，传统容器运行模式在用户身份维度长期存在权限边界模糊的问题。

### 1.1 容器与宿主的内核身份共享

标准 Docker 引擎由以系统 `root` 身份运行的守护进程 `dockerd` 管理，容器内进程默认继承初始用户命名空间（Initial User Namespace）。当镜像未指定 `USER` 指令时，容器主进程以 `UID 0` 启动。

对于宿主机内核而言，进程权限判定仅识别全局的 `UID` 与 `GID` 数值，而不区分该进程是否位于 `PID` 或 `Mount` 命名空间之内。即使容器被剥夺了部分能力集（Capabilities），只要进程有效 `UID` 为 `0`，其在内核层面的归属身份依然等价于宿主机管理员。

这种机制在容器仅访问自身根文件系统（Rootfs）时通常不会立即暴露问题，因为隔离的挂载视图阻止了其直接触达宿主机目录。但当部署模型涉及宿主机路径绑定挂载或系统调用防御出现漏洞时，身份等价带来的风险便会直接显现。

### 1.2 相同标识引发的越权访问面

当容器进程与宿主机共享 `UID 0` 时，两类典型场景会形成显著的越权隐患。第一类是宿主机路径挂载不当，例如将 `/etc`、`/var/run/docker.sock` 或宿主敏感日志目录挂载进容器，容器内 `UID 0` 进程可直接读写甚至篡改宿主关键配置。

第二类是内核或容器运行时（如 `runc`）发生权限逃逸漏洞。在未启用用户命名空间映射的环境中，逃逸后的容器进程无需额外提权步骤，即可直接继承宿主机 `UID 0` 上下文，进而接管同节点上的其他容器或宿主服务。

因此，现代容器安全基线要求打破“容器内 `UID 0` 即宿主机 `UID 0`”的默认绑定关系。将容器内部特权标识降级映射为宿主机上的普通非特权标识，成为纵深防御体系中的关键环节。

## 二、Linux 用户命名空间映射机理

Linux 内核自 3.8 版本起趋于完善的用户命名空间（`CLONE_NEWUSER`）允许进程拥有独立的 `UID` 和 `GID` 视图。进程可以在新命名空间内部拥有 `UID 0` 及完整的虚拟能力集，而在宿主机外部仅对应一个毫无特权的普通用户编号。

```mermaid
flowchart LR
    subgraph Rootful["默认 Rootful 模式"]
        R_C["容器内进程 (UID 0)"] -->|"直接透传"| R_H["宿主机内核 (UID 0 / root)"]
    end
    subgraph Remap["userns-remap 模式"]
        M_D["宿主机 dockerd (UID 0)"] --> M_C["容器内进程 (UID 0)"]
        M_C -->|"单段偏移映射"| M_H["宿主机内核 (UID 100000)"]
    end
    subgraph Rootless["Rootless 无根模式"]
        L_U["非特权用户 (UID 1000)"] --> L_D["RootlessKit + dockerd"]
        L_D --> L_C1["容器进程 (UID 0)"]
        L_D --> L_C2["容器进程 (UID 1000)"]
        L_C1 -->|"首段映射"| L_H1["宿主机内核 (UID 1000)"]
        L_C2 -->|"subuid 偏移映射"| L_H2["宿主机内核 (UID 232071)"]
    end
```

### 2.1 子用户区间配置与内核映射表

要让一个非特权用户或映射代理为容器分配连续的多个子用户区间（例如支持镜像内同时存在 `root`、`www-data` 与 `nobody` 等多种账户），宿主机必须通过 `/etc/subuid` 与 `/etc/subgid` 文件完成区间授权。

该授权文件由三个冒号分隔的字段组成，分别表示宿主用户名或 UID、分配的起始子 UID 以及连续分配的标识数量。系统中的 `newuidmap` 与 `newgidmap` 工具会读取该配置，校验权限后向内核写入映射表。

内核为每个进程维护的映射规则暴露在 `/proc/<pid>/uid_map` 与 `/proc/<pid>/gid_map` 伪文件中。每行记录包含三列数字，分别为命名空间内部起始 ID、父命名空间（通常为宿主机）起始 ID 以及映射区间长度。

```text
# /etc/subuid 配置示例：为 dockremap 与普通用户 opsuser 分配 65536 个子 UID
dockremap:100000:65536
opsuser:231072:65536

# userns-remap 模式下容器进程的 /proc/<pid>/uid_map 结构
         0     100000      65536

# Rootless 模式下容器进程的 /proc/<pid>/uid_map 双段映射结构
         0       1000          1
         1     231072      65536
```

上述配置中，`uid_map` 的一旦写入即具有不可逆性（每个命名空间仅允许写入一次映射规则）。当容器进程尝试通过 `chown` 或系统调用访问文件时，内核虚拟文件系统（VFS）层会根据映射表实时完成容器内 ID 与宿主机物理 inode ID 的双向转换。

### 2.2 容器标识到宿主标识的换算公式

在实际排查卷权限或审计进程归属时，必须区分 `userns-remap` 与 `Rootless` 两种模式在映射起点上的差异。前者的映射表通常只有一条连续规则，而后者因将执行守护进程的宿主普通用户映射为容器 `UID 0`，其映射表存在两段规则。

以下采用假设输入参数进行推导演示：设 `userns-remap` 模式起始 ID 为 `100000`、长度为 `65536`；设 `Rootless` 模式宿主用户 UID 为 `1000`，起始 ID 为 `231072`、长度为 `65536`。

当容器目标用户为 `UID 1000` 时，两者的宿主机真实 UID 换算结果并不相同，具体计算逻辑如下。

```python
def map_uid(mode: str, container_uid: int, host_user_uid: int, subuid_start: int, length: int) -> int:
    """基于假设输入参数推导容器 UID 对应的宿主机 UID。"""
    if container_uid < 0 or container_uid >= length:
        raise ValueError("容器 UID 超出子用户区间上限")
    if mode == "userns-remap":
        return subuid_start + container_uid
    if mode == "rootless":
        if container_uid == 0:
            return host_user_uid
        # RootlessKit 首段将容器 0 映射为宿主用户，容器 >=1 从 subuid_start 起算
        return subuid_start + (container_uid - 1)
    raise ValueError(f"未知模式: {mode}")

# 假设输入演示：容器内进程 UID 为 1000
print("userns-remap 宿主 UID:", map_uid("userns-remap", 1000, 0, 100000, 65536))
print("rootless 宿主 UID:", map_uid("rootless", 1000, 1000, 231072, 65536))
```

在假设输入下，容器 `UID 1000` 在 `userns-remap` 下映射为 `101000`，而在 `Rootless` 模式下则映射为 `232071`（减 1 偏移），并非直接相加得到的 `232072`。

若忽略这一偏移量，在宿主机执行 `chown` 预授权时便会产生 `1` 个编号的错位，导致容器进程依然无法读写挂载目录。

## 三、守护进程重映射模式与配置约束

Docker 原生提供的 `userns-remap` 机制是在保持传统 Rootful 守护进程架构的前提下，仅针对容器进程启用用户命名空间隔离的折中方案。

### 3.1 守护进程全局重映射开启步骤

开启 `userns-remap` 需要修改守护进程配置文件 `/etc/docker/daemon.json`。将其值设为 `"default"` 时，Docker 会自动检索或尝试创建名为 `dockremap` 的系统用户，并依据 `/etc/subuid` 与 `/etc/subgid` 中为该用户分配的区间建立映射。

若需要指定特定系统账户以统一管理权限边界，也可将其配置为 `"<username>:<groupname>"` 形式。配置完成后必须重启 `dockerd` 服务使其生效。

```json
{
  "userns-remap": "dockremap",
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "3"
  }
}
```

开启该配置后，守护进程 `dockerd` 本身依然以宿主机 `UID 0` 运行，仅在其拉起 `containerd-shim` 与 `runc` 创建容器时，向 OCI 运行时配置中注入 `user` 命名空间及对应的 `uidMappings`、`gidMappings` 参数。

### 3.2 镜像分层存储中的属主重写

启用 `userns-remap` 最显著的运维变化发生在本地存储目录结构上。Docker 会将原本位于 `/var/lib/docker/overlay2` 的镜像层与容器可写层隔离至带有映射后缀的子目录，例如 `/var/lib/docker/100000.100000/overlay2`。

这一设计意味着先前在非映射模式下已经拉取的本地镜像与创建的容器不会自动出现在新目录视图中，需重新拉取镜像以触发层解压时的文件属主重映射。在解压镜像 tar 包的过程中，守护进程会将文件元数据中的原属主 ID（如 `0` 或 `33`）按偏移规则改写为宿主机上的 `100000` 或 `100033`。

此外，处于隔离用户命名空间中的容器无法直接使用与宿主强绑定的特性，例如不能在保留重映射时启用 `--privileged` 或完整宿主命名空间控制。

若确需为特定监控容器豁免映射，必须在运行命令中显式追加 `--userns=host` 参数。

## 四、Rootless 无根模式架构剖析

与仅隔离容器进程的 `userns-remap` 不同，Docker Rootless 模式将整个守护进程栈（包括 `dockerd`、`containerd` 与 `runc`）全部移入普通用户的非特权用户命名空间中运行，彻底消除守护进程层面存在的单点 `root` 提权风险。

### 4.1 无根守护进程与嵌套命名空间

在 Rootless 架构中，宿主机并不存在以 `UID 0` 监听 Unix 套接字的后台服务。普通用户通过运行 `dockerd-rootless-setuptool.sh` 完成初始化后，系统会配置用户级 `systemd` 服务，底层通过 `RootlessKit` 启动守护进程环境。

`RootlessKit` 首先在普通用户权限下创建父级用户命名空间，并调用 `newuidmap` 与 `newgidmap` 将宿主用户（如 `UID 1000`）映射为内部 `UID 0`，辅助区间映射为 `1..65536`。

随后，`dockerd` 与 `containerd` 在该伪装的 `root` 视图下初始化，再由 `runc` 为业务容器派生子隔离环境。

```bash
# 1. 确认当前普通用户已具备 subuid/subgid 区间且安装 uidmap
grep "^$(whoami):" /etc/subuid /etc/subgid

# 2. 安装并启动用户级 Rootless Docker 服务
dockerd-rootless-setuptool.sh install
systemctl --user enable --now docker

# 3. 开启驻留模式，防止用户退出 SSH 会话后后台容器被回收
sudo loginctl enable-linger "$(whoami)"

# 4. 配置客户端连接套接字环境变量
export DOCKER_HOST="unix:///run/user/$(id -u)/docker.sock"
```

该流程的关键步骤之一是执行 `loginctl enable-linger`。在默认 Linux 会话管理策略下，当用户注销所有登录终端时，`systemd --user` 实例会自动终止，进而导致正在运行的容器进程被全部销毁。启用驻留（Linger）可确保用户级守护进程脱离终端会话生命周期独立存活。

### 4.2 无特权运行时的资源控制依赖

由于 `dockerd` 运行在非特权上下文中，其对内核文件系统与资源控制接口的调用受到严格限制。

首先是存储驱动依赖：在 Linux 内核 5.11 及以上版本（或带非特权 OverlayFS 补丁的发行版）中，Rootless 模式可原生使用 `overlay2`；若内核较旧，则需依赖 `fuse-overlayfs`，最差会回退至低效的 `vfs` 驱动。

其次是控制组（Cgroups）版本约束。在旧版 cgroup v1 架构下，普通用户无法安全地拥有独立的层级写入权限，导致 Rootless 容器中指定的 `--memory`、`--cpus` 与 `--pids-limit` 等资源配额参数会被直接忽略。

只有在启用 **cgroup v2** 的系统中，并通过 `systemd` 显式向下级用户切片委托控制器权限，非特权守护进程才能接管容器资源配额的强制执行。

```ini
# /etc/systemd/system/user@.service.d/delegate.conf
# 向用户级 systemd 实例委托 cgroup v2 资源控制器（配置后需 daemon-reload）
[Service]
Delegate=cpu cpuset io memory pids
```

为了更清晰地比较不同运行模式在安全性与运行约束上的差异，下表汇总了三类方案的核心架构指标。

| 评估维度 | 默认 Rootful 模式 | `userns-remap` 模式 | Rootless 无根模式 |
| --- | --- | --- | --- |
| `dockerd` 进程宿主身份 | `UID 0`（特权） | `UID 0`（特权） | 普通用户 UID（非特权） |
| 容器内 `UID 0` 对应宿主身份 | `UID 0`（直接等价） | `subuid` 起始 ID（如 `100000`） | 启动守护进程的宿主普通用户 |
| 存储驱动要求 | 原生 `overlay2` | 原生 `overlay2`（分目录隔离） | 内核 >= 5.11 `overlay2` 或 `fuse-overlayfs` |
| 资源配额强制执行 | 支持 cgroup v1 / v2 | 支持 cgroup v1 / v2 | 必须 cgroup v2 且开启 `Delegate` |
| 宿主机特权模式豁免 | 原生支持 `--privileged` | 需配合 `--userns=host` | 仅在用户命名空间内模拟，无法触及宿主内核 |

## 五、绑定挂载与数据卷的权限冲突

在启用了 UserNS 映射或 Rootless 模式后，持久化存储往往成为阻碍应用迁移的首要难题。容器进程视角的路径权限与宿主机真实磁盘 inode 权限之间存在一道看不见的转换屏障。

### 5.1 宿主机目录挂载的属主失配

以非 root 容器为例：镜像内创建了 `UID 1000` 业务用户并授权 `/app/data`。若将宿主机 `/srv/app/data`（属主 `1000:1000`，权限 `0750`）绑定挂载进容器，运行时便会触发 `Permission Denied`。

根本原因在于内核执行权限校验的依据是**映射后的宿主机 UID**。绑定挂载直接将宿主机文件系统上的原始 inode 暴露给容器，绕过了镜像层的属主初始化逻辑。

沿用前文假设参数（宿主用户 `1000`，`subuid` 起始 `231072`），容器内 `UID 1000` 进程在内核态持有宿主机 `232071` 身份，面对属主为 `1000` 且权限为 `0750` 的宿主目录自然无权读写。

```dockerfile
FROM python:3.12-slim

# 显式固定应用用户与组 ID，便于后续在 UserNS 下精确推算宿主映射范围
ARG APP_UID=1000
ARG APP_GID=1000

RUN groupadd -g "${APP_GID}" appgrp \
    && useradd -u "${APP_UID}" -g "${APP_GID}" -m -s /bin/bash appuser \
    && mkdir -p /app/data \
    && chown -R "${APP_UID}:${APP_GID}" /app

USER appuser
WORKDIR /app
CMD ["python3", "-m", "http.server", "8080"]
```

固定镜像内用户的 UID/GID 是规范化权限管理的前提。若镜像使用动态分配机制（不指定 `-u` 参数），不同版本基础镜像生成的账户编号可能发生漂移，进而导致宿主机预先设定的映射权限规则失效。

### 5.2 多容器共享数据卷的读写冲突

相较于绑定挂载，Docker 命名卷（Named Volume）在单容器独占场景下表现更加平滑。当空命名卷首次挂载到容器目标路径时，Docker 会将镜像内对应路径的目录结构与文件属主复制到卷中；由于守护进程在重映射或无根上下文中自动完成该写入，卷内文件的宿主属主天然匹配容器映射范围。

然而，当多个采用不同 UID 运行的容器共享同一个命名卷或同一个宿主机挂载目录时（例如容器 A 以 `UID 1000` 写入日志文件，容器 B 以 `UID 1001` 的收集器读取该文件），权限冲突依然会出现。

在 Rootless 模式中，若将容器强制以 `UID 0` 运行，其对应宿主普通用户 `1000` 并可直接读写宿主目录，但这会使容器内部进程间的最小权限隔离失效，放大应用漏洞的破坏半径。

## 六、跨映射存储适配与迁移方案

针对上述卷权限约束，工程实践中存在多条解决路径，分别适用于存量改造、全新部署以及高内核版本环境。

### 6.1 基于映射偏移的宿主机预授权

在无法升级内核或调整容器运行时架构的环境中，最直接的方式是在宿主机层面依据换算公式，预先将绑定目录的属主或扩展访问控制列表（ACL）授予映射后的宿主机 UID。

针对 `Rootless` 模式下的复杂偏移计算，可避免手动口算带来的误差，借助 `RootlessKit` 命名空间进入工具或计算脚本确认目标宿主 ID 后再设置权限。同时，采用 `setfacl` 添加授权条目比直接 `chown` 更改主属主更稳妥，因为宿主机上的运维进程或备份脚本仍可保持原属主访问权限。

```bash
# 假设宿主当前用户 UID=1000，subuid 起始=231072，容器应用进程 UID=1000
HOST_MAPPED_UID=$((231072 + 1000 - 1))

# 1. 创建宿主机持久化目录
mkdir -p /srv/demo/data

# 2. 使用 ACL 额外授予映射后的宿主 UID 读写执行权限（保留原宿主属主可管理性）
setfacl -R -m "u:${HOST_MAPPED_UID}:rwx" /srv/demo/data
setfacl -R -d -m "u:${HOST_MAPPED_UID}:rwx" /srv/demo/data

# 3. 验证实际 ACL 规则与命名空间内进程视图
getfacl /srv/demo/data
```

通过设置默认 ACL（`-d` 参数），后续由宿主机其他工具在 `/srv/demo/data` 下新建的子目录与文件也会自动继承 `HOST_MAPPED_UID` 的读写权限，避免增量文件产生权限断层。

### 6.2 使用标识转换挂载选项消除改写

无论是 `chown` 还是 `setfacl`，本质上都在修改宿主机磁盘上文件的元数据。当同一份只读代码库或大型数据集需要同时供给宿主机本地调试进程与容器内重映射进程，或者需要在多个分配了不同 `subuid` 区间的服务间共享时，直接篡改宿主 inode 权限会引发连锁冲突。

Linux 内核自 5.12 版本起在 VFS 层引入了 **ID 映射挂载（ID-mapped Mounts）** 机制（OverlayFS 自 Linux 5.19 起支持）。

该机制允许针对特定挂载点附着 UID/GID 转换规则，仅在路径查找与权限检查期间动态平移视图，完全不改动底层磁盘上的真实 inode 属主。

在标准 Docker Compose 环境下（主流 CLI 尚未全面暴露 VFS `idmap` 短参数），应优先将频繁写入的数据迁移至命名卷，宿主机只读配置则设为 `0644`/`0755` 并附加 `:ro` 标志挂载。

```yaml
services:
  app:
    image: registry.example.internal/service:1.4.0
    user: "1000:1000"
    read_only: true
    security_opt:
      - no-new-privileges:true
    volumes:
      # 只读配置目录在宿主机保持 0755/0644 权限即可跨映射访问
      - ./config:/app/config:ro
      # 持久化写入数据使用命名卷，由守护进程按当前 UserNS 自动初始化属主
      - app_state:/app/data
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m

volumes:
  app_state:
```

不同持久化方案的适用边界与维护成本对比如下表所示。

| 存储适配方案 | 宿主磁盘元数据是否变更 | 多容器跨 UID 共享能力 | 内核/工具链前提 | 适用场景 |
| --- | --- | --- | --- | --- |
| 宿主机直接 `chown` 偏移 UID | 是（修改主属主） | 弱（宿主原用户可能丧失写权限） | 无特殊内核要求 | 单一专用宿主机目录挂载 |
| `setfacl` 附加映射 UID 权限 | 是（写入扩展 ACL） | 强（可同时保留宿主与多个映射 UID） | 文件系统启用 `acl` 挂载选项 | 需要宿主备份或调试进程共存的目录 |
| Docker 命名卷（Named Volume） | 仅卷内部初始化 | 中（依赖容器内同 UID 或同 GID） | Docker 原生支持 | 数据库、状态缓存等无需宿主直接访问路径 |
| Linux VFS ID-mapped 挂载 | 否（仅视图层实时转换） | 极强（不同映射空间互不干扰） | 内核 >= 5.19 及支持 `idmap` 的运行时 | 高版本内核下的多租户共享基座 |

## 七、网络能力限制与底层运行边界

除存储权限外，网络栈与特权能力集也是从 Rootful 迁移至 Rootless 模式时最容易触发隐性故障的领域。

### 7.1 无特权网络栈与源地址透传

在标准 `userns-remap` 模式下，由于 `dockerd` 具备宿主机 `root` 权限，容器依然可以直接借助宿主网络命名空间上的网桥（`docker0`）与 `veth` 虚拟网卡对实现高速二层转发，数据包经过 `iptables`/`nftables` NAT 后能自然保留真实源 IP 视图。

而在 Rootless 模式下，非特权进程无法在宿主机全局命名空间创建 `veth` 对或操作 `iptables`。`RootlessKit` 转而在用户空间构建独立网络栈，通过 `slirp4netns` 或 `pasta` 代理转发流量。

这种用户态转发机制会带来两项直接约束。第一是数据包需经过用户态与内核态的额外拷贝，高吞吐短连接场景下存在一定 CPU 损耗，切换至 `pasta` 后端或调大 `MTU` 可缓解部分开销。

第二是在默认 `slirp4netns` 模式下，外部请求源 IP 会被重写为代理网关地址（如 `10.0.2.2` 或 `127.0.0.1`），导致容器无法识别真实客户端 IP，需改用 `pasta` 驱动或启用代理协议来恢复源地址。

### 7.2 特权端口绑定与能力集边界

Linux 内核规定普通用户默认无权监听 `1024` 以下的特权端口（如 HTTP `80`、HTTPS `443`），且非特权进程在初始命名空间中不具备 `CAP_NET_BIND_SERVICE` 能力。因此，在 Rootless Docker 中直接执行 `-p 80:8080` 会因端口绑定被内核拒绝而启动失败。

解决这一限制通常有两条合规路径：一是调整内核参数降低非特权端口起始阈值（如允许普通用户绑定 `80` 以上端口），二是仅为 `rootlesskit` 二进制授予细粒度文件能力，而非回退为 `root` 运行。

同时，若宿主机采用 Debian 系发行版或启用了严格 AppArmor 策略，还需确认 `kernel.unprivileged_userns_clone` 或非特权用户命名空间限制规则未拦截容器初始化。

```ini
# /etc/sysctl.d/99-docker-rootless.conf
# 允许非特权 Rootless 服务直接绑定 80 及以上端口（生产仅按需放开最低必要阈值）
net.ipv4.ip_unprivileged_port_start=80

# 确保非特权用户命名空间创建开关处于开启状态（部分发行版内核适用）
kernel.unprivileged_userns_clone=1
```

在能力集边界方面，即便容器在 Rootless 内部获得了完整能力，这些能力仅对容器自身所属的命名空间资源有效，无法影响宿主内核全局对象（如无法加载内核模块 `CAP_SYS_MODULE`、无法修改宿主机系统时间 `CAP_SYS_TIME`）。以下列出在部署 Rootless 与 UserNS 环境前需核验的系统关键参数。

| 核查项目 | 推荐检查值或配置方式 | 缺失时表现出的故障现象 | 风险与权限影响 |
| --- | --- | --- | --- |
| `/etc/subuid` 与 `/etc/subgid` | 区间长度 >= `65536` 且无重叠 | 容器内切换多用户失败，报 `chown` 错误 | 区间重叠会导致不同租户共享相同宿主 UID |
| `cgroup` 挂载类型 | `cgroup2`（`/sys/fs/cgroup/cgroup.controllers`） | `--memory` 与 `--cpus` 限制静默失效 | 容器内存泄漏可能耗尽宿主物理内存 |
| `systemd` 控制器委托 | `Delegate=cpu cpuset io memory pids` | Rootless 守护进程无法创建子 cgroup | 与 cgroup v1 一样丧失细粒度配额控制 |
| `ip_unprivileged_port_start` | 按需下调至 `80` 或 `443` | 绑定宿主 `80`/`443` 端口报 `permission denied` | 允许同节点其他普通用户绑定对应低端口 |
| 网络转发驱动选型 | `pasta` 或高 MTU `slirp4netns` | 日志记录客户端源 IP 全为网关或回环地址 | `slirp4netns` 默认参数可能影响审计溯源 |

## 八、选型评估总结与上线检查清单

在容器安全性与运维便利性之间做出合理取舍，需要根据宿主节点隔离等级与业务运行特征明确架构选型。

### 8.1 隔离方案核心技术要点归纳

- **风险定位差异**：默认 Rootful 模式下，容器 `UID 0` 直接等价于宿主机 `root`；`userns-remap` 仅隔离容器进程，`dockerd` 仍持宿主特权；`Rootless` 模式则将守护进程栈与容器进程一同下沉至非特权命名空间，从架构上消除了守护进程提权风险。
- **偏移计算公式**：配置 `userns-remap` 时，容器 `UID` 映射为 `subuid_start + container_uid`；而在 `Rootless` 模式下，容器 `UID 0` 对应宿主启动用户，容器 `UID >= 1` 则映射为 `subuid_start + container_uid - 1`，两者存在 `1` 的偏移差。
- **卷权限核心约束**：绑定挂载暴露宿主机真实 inode，内核仅校验映射后的宿主机 UID；优先使用命名卷（Named Volume）或只读配置挂载，若必须读写绑定宿主机目录，应结合 `setfacl` 预授权或利用高版本内核的 ID-mapped 挂载机制。
- **运行时底层前提**：Rootless 模式高度依赖 cgroup v2 与 `systemd` 控制器委托以保证资源限制生效，网络层则需结合 `pasta` 或 `slirp4netns` 权衡转发性能与源地址透传需求。

### 8.2 生产部署前环境与权限核查清单

1. **子用户区间校验**：检查 `/etc/subuid` 与 `/etc/subgid` 中目标账户的起始 ID 与长度（建议不低于 `65536`），确认各账户区间互不重叠且已安装 `uidmap` 软件包。
2. **驻留与存储驱动确认**：针对 Rootless 部署节点，验证已执行 `loginctl enable-linger` 防止会话注销导致容器退出，并通过 `docker info` 确认存储驱动为 `overlay2`（或可接受的 `fuse-overlayfs`）而非 `vfs`。
3. **资源配额有效性验证**：确认宿主机已启用 cgroup v2 且 `user@.service` 存在 `Delegate` 委托配置；启动测试容器验证 `--memory` 与 `--pids-limit` 策略是否被内核实际挂载生效。
4. **镜像与持久化目录审计**：确保业务镜像显式指定非 `root` 的固定 `UID/GID`；对所有持久化绑定挂载路径提前计算宿主映射 UID，完成 `setfacl` 或 `chown` 授权校验，并尽量为容器附加 `read_only: true` 与 `no-new-privileges:true` 约束。
5. **低端口与网络代理评估**：对于需要监听 `80`/`443` 端口或依赖客户端真实源 IP 审计的服务，提前核验 `net.ipv4.ip_unprivileged_port_start` 阈值、负载均衡器代理头透传以及 `pasta` 驱动兼容性。
