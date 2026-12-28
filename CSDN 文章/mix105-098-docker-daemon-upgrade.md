# Docker Engine 平滑升级实战：live-restore 零中断与回退方案

> 凌晨一点给计费集群做了一次常规 Docker 升级，daemon 重启后 42 个容器瞬间退出，核心链路断了 11 分钟。
> 复盘时我们发现，问题不在缺少升级脚本，而是把 live-restore 当成了万能开关，还在升级包里意外重启了 containerd。
> 下面按我重构 36 节点生产集群后的实战经验，拆解零中断热升级链路、参数取舍与 30 秒离线回退预案。

---

## 一、故障复盘与升级边界评估

### 1.1 一次午夜升级事故复盘

那是去年双十一前的一次安全补丁窗口，集群主力版本是 Docker 24.0.7，需要升到 26.1.4。团队写了两页操作手册，却漏了最关键的两行检查：没有启用 `live-restore`，也没有确认包管理器是否会顺带重启 `containerd`。

我在 `billing-07` 执行升级包安装时，`docker.service` 重启未启用热恢复，42 个容器全部收到 SIGTERM 退出。3 个对账 Worker 触发分布式锁等待，恢复耗时 11 分钟，吞吐从 12 万跌到 3.2 万。

这次事故让我定下一条铁律：任何生产节点的 Docker 升级，都必须先证明「容器进程 PID 全程不变」，再谈发版速度。仅仅看页面绿灯或者滚动日志恢复，永远无法判断业务是否在底层断链。

### 1.2 哪些场景无法零中断

`live-restore` 不是魔法，它只保活「既有容器进程」，并不覆盖所有集群形态。如果集群跑在 Kubernetes 上，dockershim 早已移除，升级节点必须通过 cordon 和 drain 排水；如果是 Swarm 模式，启用了 `live-restore` 本身就会与 daemon 校验冲突。

除此之外，还有几类容器场景不能依赖它：正在执行长事务或数据导入的 `docker exec` 会话会在 daemon 重启瞬间断连；开启宿主机 `userns-remap` 或切换存储驱动时必须全量重建容器；需要同步更新内核防火墙链的旧容器，也不会自动继承重启后的新 NAT 规则。

因此做方案设计前，必须先给节点打标签：纯无状态 API 容器、可迁移批处理任务、强状态单机容器，各自对应不同的升级路径。

### 1.3 版本跨度与兼容红线

跨大版本升级最容易踩中三类变更：Docker 25 移除 Compose v1 与部分废弃 API 参数；Docker 26 默认强化 containerd 镜像存储与 iptables 后端演进，并保留大量旧插件兼容提醒；跨多个次版本时，`containerd.io` 往往同步跨越 1.6 到 1.7。

如果只是同一主版本内的小版本补丁，例如 26.1.0 到 26.1.4，`containerd` 二进制无需变动，`live-restore` 可以真正做到容器零退出。若要跨大版本，就必须提前拆分 containerd 升级窗口，或改用蓝绿节点替换。

| 升级方案 | 业务中断 | 回滚耗时 | 适用节点 | 核心风险 |
| --- | --- | --- | --- | --- |
| 停服直接重启 | 5～15 分钟 | 30 秒 | 测试机、批处理 | 容器全退，状态恢复失败 |
| live-restore 热升 | 0 秒 | 25 秒 | 同 containerd 版本 | 新容器有 10 秒黑洞 |
| 蓝绿节点替换 | 0 秒 | 0 秒 | 含状态、跨大版本 | 需双机与数据同步 |
| 离线包回退 | 0 秒 | 20～40 秒 | 灰度与紧急止血 | 旧版 daemon 接管状态 |

---

## 二、热恢复机制与内核限制

### 2.1 进程托管链路拆解

要理解 `live-restore` 为什么能保住容器，必须看清 Docker 的进程树。`dockerd` 只是控制面 API 入口，真正托管容器的是 `containerd`，而实际持有容器进程生命周期的，是每个容器独立的 `containerd-shim-runc-v2` 进程。

当只重启 `docker.service` 时，`containerd` 和所有 `shim` 进程保持在线，容器主进程继续运行，只是控制面 API 短暂不可用。等新版本 `dockerd` 启动后，它会通过 `/run/containerd/containerd.sock` 重新接管这些正在运行的容器。

这也是热升级的唯一前提：控制面可以换，但 `containerd` 与 `shim` 的父子链不能断。

```mermaid
flowchart TD
    A["1. 升级前体检与离线包缓存"] --> B{"daemon.json 预检通过"}
    B -- 否 --> R1["中止升级并修复配置"]
    B -- 是 --> C{"containerd 包版本变化"}
    C -- 否 --> D["停止 docker.socket 与 docker.service"]
    C -- 是 --> E["业务摘流或蓝绿迁移节点"]
    D --> F["仅升级 docker-ce 并校验配置"]
    E --> G["停服升级 containerd 与 docker-ce"]
    F --> H["启动 docker.service 并比对 PID"]
    G --> H
    H --> I{"全部容器 PID 未变且健康"}
    I -- 是 --> J["灰度观察 30 分钟并逐批放量"]
    I -- 否 --> K["30 秒内切离线包回退"]
```

### 2.2 热恢复核心参数取舍

启用热恢复的核心开关只有 `daemon.json` 里的 `"live-restore": true`。但在生产环境里，我还会同时调整 `shutdown-timeout` 为 `30` 秒，给高负载节点上的日志刷盘与连接断开留足缓冲。

systemd 侧的 `TimeoutStopSec` 默认是 90 秒，看起来已经够用，但如果你的节点挂了大量容器并开启了日志落盘，建议仍显式通过 drop-in 设为 120 秒，避免 systemd 强杀 daemon 时留下脏锁文件。

要特别记住一个取舍：热恢复期间 daemon 不再接管容器标准输出，原来从 `docker logs` / journald daemon 日志看到的实时输出会短暂缺失；另外，`live-restore` 与 Swarm 互斥，二者不能在同节点同时开启。

### 2.3 守护进程隔离原则

真正的致命风险来自 `containerd.service`。很多运维以为升级 Docker 只重启 docker 服务，实际 Debian 的 `containerd.io` 维护脚本会自动重启它，RHEL 的 `needrestart` 也会触发同样动作，直接打断热恢复。

一旦 `containerd` 重启，所有 shim 进程会与它断链，热恢复随即失效。我在预发复现过一次：42 个容器里 18 个直接退出，另外 24 个虽仍存活，但 `docker ps` 全部丢失。

落地原则只有一句：热升级阶段只允许动 `docker-ce` 相关包；若必须升级 `containerd.io`，先切大版本隔离窗口或做节点迁移。

---

## 三、升级前基线采集与快照

### 3.1 节点体检与拓扑快照

每次升级前，我会先跑一遍节点体检并留档。内核建议至少 5.4 以上，如果宿主机已经启用 cgroup v2，要检查 `/sys/fs/cgroup/cgroup.controllers` 是否可读；Docker 26 对 cgroup v2 支持最好，v1 环境需额外核对低内存节点表现。

接着检查 `/var/lib/docker` 所在分区余量，经验阈值是不低于总容量 25% 或绝对剩余 30GB 以上。跨大版本首次启动时，overlay2 可能需要扫描元数据或迁移镜像层索引，空间不足会直接导致 daemon 卡死或崩溃。

最后保存当前运行容器的完整基线，包括容器 ID、主机 PID、健康状态、重启次数、端口映射与网络连接，方便升级后做逐项差分。

```bash
#!/usr/bin/env bash
set -euo pipefail
OUT="/opt/docker-upgrade/$(date +%Y%m%d%H%M)"
mkdir -p "$OUT"

uname -r > "$OUT/kernel.txt"
df -h /var/lib/docker > "$OUT/disk.txt"
cp /etc/docker/daemon.json "$OUT/daemon.json.bak"
iptables-save > "$OUT/iptables.bak" 2>/dev/null || nft list ruleset > "$OUT/nft.bak"
(dpkg -l 'docker*' 'containerd*' 2>/dev/null || rpm -qa 'docker*' 'containerd*') > "$OUT/pkgs.txt"
docker info -f '{{json .}}' > "$OUT/info.json"
docker ps -q | xargs -r docker inspect > "$OUT/containers_before.json"
echo "[OK] baseline saved to $OUT"
```

### 3.2 配置与离线包缓存

光备份还远远不够，回退方案能否在 30 秒内完成，取决于本地有没有旧版本安装包。我要求所有节点提前把目标版本和当前版本的 `.deb` 或 `.rpm` 全部下载到 `/opt/docker-pkg-cache/`，同时记录 SHA256，彻底摆脱回滚时依赖弱网或外网镜像源的风险。

与此同时，我们必须显式检查 `/etc/docker/daemon.json` 和 `/etc/systemd/system/docker.service.d/` 下的所有 drop-in 配置。很多历史遗留参数，比如老旧的 `graph` 字段或已移除的 `registry-mirrors` 变体，会在新版本启动时被严苛校验直接拒绝。

把版本、包路径、containerd 兼容标记和校验和统一下沉到升级清单里，任何步骤都可审计、可复现。

```yaml
job: docker-engine-upgrade-prod
target_version: "26.1.4-1"
rollback_version: "24.0.7-1"
containerd_version_current: "1.6.28-1"
containerd_version_target: "1.7.18-1"
containerd_requires_restart: true
rollback_dir: "/opt/docker-pkg-cache/"
config_backup: "/etc/docker/daemon.json"
live_restore_required: true
max_allowed_pid_change: 0
waves:
  - name: "canary"
    nodes: ["billing-07"]
    observe_minutes: 30
  - name: "wave-1"
    nodes: ["billing-01", "billing-02", "billing-03"]
    observe_minutes: 60
```

### 3.3 业务冻结与静默窗口

在真正执行 `systemctl stop docker` 之前，我会通知发布平台进入 10 分钟冻结窗口，暂停 CI 流水线在目标节点上执行 `docker run`、`docker build` 以及自动扩缩容动作。

同时排查是否存在运维人员挂在容器里的长连接，例如 `docker exec -it ... psql` 或在容器里执行数据导出。因为 `dockerd` 一停，这些会话会立即断开，若强行重启容易引发业务状态不一致。

| 基线检查项 | 采集指标 | 放行阈值 | 不通过处置 |
| --- | --- | --- | --- |
| 容器盘点 | `docker ps` + inspect | 全量写入快照 | 中止重抓 |
| 存储余量 | 镜像分区可用空间 | ≥25% 且 ≥30GB | 清理或扩盘 |
| 离线回滚包 | 旧版包与校验和 | 可离线安装 | 补全缓存 |
| 配置合法性 | `dockerd --validate` | 返回 0 无警告 | 删废弃字段 |
| 跨版本差异 | containerd 版本 | 与当前一致 | 改走摘流 |

---

## 四、daemon 配置与流量漂移

### 4.1 热恢复配置要点

确定走热升级路径后，第一步不是急着装包，而是先把 `live-restore` 写入配置并验证。很多节点原本只有日志轮转和默认网段配置，我建议只在必要时追加增量字段，避免一次性把所有公共配置都照抄过来，减少老版本环境差异。

下面是一份面向生产的高频 `daemon.json` 模板，兼顾热恢复、日志限额与关闭超时。如果节点原来就配置了 `registry-mirrors` 或 `data-root`，合并时务必保留原路径。

```json
{
  "live-restore": true,
  "shutdown-timeout": 30,
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "3",
    "compress": "true"
  },
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 65536,
      "Soft": 65536
    }
  }
}
```

### 4.2 配置预检与无损启动

配置改完不能直接重启，必须先调用二进制自带的校验入口：`dockerd --validate --config-file=/etc/docker/daemon.json`。注意要用「即将安装的新版本二进制」来跑校验，而不是旧版本，否则新版本移除的字段在旧版校验里根本看不出来。

我曾经遇到过一个经典故障：升级后新 `dockerd` 因 `daemon.json` 里残留的废弃字段直接退出。好在当时 `live-restore` 让 42 个容器全部保持运行，我们立刻回滚 `daemon.json` 并重启新 daemon，仅损失 12 秒控制面时间。

更稳妥的做法是在准备阶段先解压新包到临时目录，用 `/tmp/dockerd-new --validate` 预跑一遍，把所有配置语法风险提前归零。

### 4.3 网络与端口规则过渡

热恢复运行期间，老容器保留着升级前生成的 iptables 或 nftables NAT 规则，新启动的容器则由新版 daemon 生成新规则。如果从 Docker 24 跨到 26 且宿主机混用 legacy 与 nft 后端，可能导致宿主端口映射出现短暂双栈错位。

因此，升级窗口内禁止顺手修改 `--iptables`、`--ip-forward` 或 `--bridge` 等网络启动参数；如果确实需要切换防火墙后端，必须把容器全量重建列为独立变更，不能夹带在热升级里完成。

同时记得在 `DOCKER-USER` 链里确认自定义策略在新旧版本启动后依旧存在，避免业务白名单在重建链时被清空。

| 参数名 | 升级前 | 升级后建议 | 热恢复是否立即生效 |
| --- | --- | --- | --- |
| live-restore | false | true | 下次启动生效 |
| shutdown-timeout | 15 | 30 | 重启时生效 |
| iptables 后端 | legacy | 保持不变 | 仅新容器生效 |
| log-opts | 未配置 | 50m 轮转 3 份 | 仅新容器继承 |
| data-root | 默认路径 | 保持不变 | 禁止热切换 |

---

## 五、灰度节点零中断升级流程

### 5.1 双阶段包差异判定

在点击升级前，我坚持先做一次模拟干跑：Debian 系执行 `apt-get -s install docker-ce=...`，RHEL 系执行 `dnf upgrade --assumeno docker-ce`。重点看输出里有没有 `containerd.io` 的版本变化，以及是否会顺带重启或冲突。

如果输出显示仅升级 `docker-ce` 与 `docker-ce-cli`，而 `containerd.io` 版本不动，就可以走纯热升级流程；如果 `containerd.io` 必须一起升级，就说明这次本质上是两个守护进程的大版本切换。

此时只有两个安全选择：要么把节点从负载均衡摘掉或完成容器蓝绿迁移后再升；要么接受一次计划内的容器重启窗口，绝不能在线上假装热恢复去赌 shim 不断链。

### 5.2 热升级标准操作步

确认走纯热升级路线后，我会用固定脚本顺序执行，避免人工敲错命令。关键动作有三步：先确认容器数量与预期一致，再同时关闭 `docker.socket` 和 `docker.service`，最后只安装目标包并校验启动。

为什么一定要关 `docker.socket`？因为只要 socket 仍处于激活状态，一旦安装脚本或自动化探针调用 `docker` 命令，systemd 就会自动把 `dockerd` 拉起来，导致半升级状态下出现不可控的半初始化。

```bash
#!/usr/bin/env bash
set -euo pipefail
TARGET_VER="26.1.4-1"
PKG_DIR="/opt/docker-pkg-cache"

docker ps -q | wc -l
systemctl stop docker.socket docker.service
systemctl is-active containerd.service

apt-get install -y --no-install-recommends \
  "$PKG_DIR/docker-ce_${TARGET_VER}_amd64.deb" \
  "$PKG_DIR/docker-ce-cli_${TARGET_VER}_amd64.deb"

dockerd --validate --config-file=/etc/docker/daemon.json
systemctl start docker.service
docker info -f 'Ver={{.ServerVersion}} LiveRestore={{.LiveRestoreEnabled}}'
```

### 5.3 恢复结果校验脚本

升级完命令返回成功并不算过关，真正的验收指标是「容器主机 PID 零变化」。我用一段 Python 脚本读取升级前的 inspect 快照，与当前 daemon 状态做双向比对，顺便检查健康状态和 `RestartCount`。

只要发现任意一个容器 PID 变化、重启计数增加或健康检查转红，脚本立即返回非零退出码并打印差异明细，触发人工决策是否执行回退，不给敷衍过关留空间。

```python
import json, subprocess, sys, time
before = json.load(open("/opt/docker-upgrade/containers_before.json"))
ids = [c["Id"] for c in before]
def snap():
    raw = subprocess.check_output(["docker", "inspect", *ids], text=True)
    return {c["Id"]: c for c in json.loads(raw)}
time.sleep(10); after = snap()
bad = []
for o in before:
    c = after.get(o["Id"], {})
    st = c.get("State", {})
    if st.get("Pid") != o["State"]["Pid"] or c.get("RestartCount", 1) > o["RestartCount"]:
        bad.append(o["Id"][:12])
if bad:
    print("[FAIL]", bad); sys.exit(1)
ver = subprocess.getoutput("docker info -f '{{.ServerVersion}}'")
print(f"[OK] {len(before)} same PID; ver={ver}")
```

---

## 六、多节点编排与灰度放量策略

### 6.1 分批次灰度放量节奏

36 节点的生产集群绝不允许一次性批量升级。我们通常拆成四波：第 0 波只动 1 台低风险灰度节点 `billing-07`，观察 30 分钟；第 1 波 3 台，观察 60 分钟；第 2 波 12 台；最后清理剩余 20 台。

每一波放行前都配套明确的门禁指标：容器 PID 变动数必须为 0，网关 5xx 比例相对基线增量不超过 0.05%，P99 响应延迟波动不超过 10%，日志里不能出现 `OCI runtime`、`shim` 或 `overlay2` 报错。

只有全部门禁绿灯后，编排脚本才允许开启下一波次，任何一项亮红灯都会立即冻结队列。

### 6.2 并发控制与流量调度

很多人把灰度节奏配得太激进，同一分钟内并发跑 4 台节点，结果 daemon 重启瞬间引发监控抖动或镜像拉取风暴。我的经验并发上限设为「同一可用区不超过 1 台、全局不超过 2 台」，确保最坏故障面不超过全集群的 5.6%。

对于具备蓝绿能力的业务，即使 `containerd` 版本必须升级，也可以先通过负载均衡摘除旧节点权重，等待存量长连接自然排空到 30 秒以下，再执行全量升级，用切换成本换取绝对零业务中断。

```yaml
strategy: rolling_live_restore
max_parallel_nodes: 2
max_parallel_per_zone: 1
freeze_ci_window_minutes: 10
gates:
  pid_diff_must_equal: 0
  http_5xx_delta_limit_pct: 0.05
  p99_latency_delta_limit_pct: 10
  daemon_start_timeout_sec: 30
auto_rollback_on:
  container_exited: 1
  daemon_not_ready_sec: 30
  config_validate_failed: true
waves:
  - canary: 1
  - cohort_1: 3
  - cohort_2: 12
  - cohort_3: 20
```

### 6.3 瞬时黑洞与异常拦截

即使做到了容器零退出，控制面重启仍有 8～15 秒的 API 黑洞期：此时新容器拉起、健康探针回调或 CI 部署任务调用 `docker` 命令都会收到 socket 连接拒绝。如果不做重试保护，自动化系统可能误判节点死机并触发错误告警甚至强制重启机器。

我们在发布控制器和巡检 Agent 里加了一层 3 次退避重试（间隔 3 秒、6 秒、10 秒），专门应对 `Cannot connect to the Docker daemon at unix:///var/run/docker.sock` 这类瞬时错误。

下面这段真实控制台日志记录了一次 24.0.7 节点热升级的完整时序，整个 `dockerd` 停服窗口只有 22 秒，42 个容器 PID 全部保持原样。

```text
[01:42:01] [INFO] containers before upgrade: 42
[01:42:01] [INFO] stop docker.socket docker.service -> active: containerd.service
[01:42:03] [INFO] docker.service stopped (elapsed 2s)
[01:42:21] [INFO] apt install docker-ce 26.1.4-1 done (elapsed 18s)
[01:42:22] [INFO] dockerd --validate /etc/docker/daemon.json -> exit 0
[01:42:26] [INFO] docker.service active (running), live-restore=true
[01:42:28] [OK] 42 containers kept same PID; server: 26.1.4 true
[01:42:28] [INFO] zero container restarts, daemon blackhole 22s
```

---

## 七、回退方案与版本锁定演练

### 7.1 触发回退的硬指标

上线前必须写清楚什么情况下不用争辩、立即回退。我的硬指标有四条：新 `dockerd` 启动后 30 秒内未进入 active；校验脚本发现任意容器退出或 PID 发生变化；业务 5xx 错误率持续 2 分钟超过 0.5%；新创建容器无法加入原本正常的 bridge 网络或端口映射失效。

团队经常犯的错误是「先重启试试」或「手动改两行配置再看看」，结果把原本可 30 秒止血的窗口拖成十几分钟事故。硬指标一旦命中，值班工程师拥有直接执行回退脚本的授权，事后再补复盘。

### 7.2 离线回滚标准动作

因为升级前已经把旧版包和 `daemon.json` 备份在本地，回滚不需要等外网仓库或镜像同步。核心顺序和升级对称：先停 `docker.socket` 与 `docker.service`，恢复旧版配置文件，用离线包降级安装，校验通过后拉起旧版 `dockerd`。

注意降级时要使用 `--allow-downgrades`（apt）或 `--oldpackage`（rpm），并且同样不要碰 `containerd`，这样回滚阶段既有容器 PID 依然不会改变。

```bash
#!/usr/bin/env bash
set -euo pipefail
PKG_DIR="/opt/docker-pkg-cache"
OLD_VER="24.0.7-1"
BAK_DIR="/opt/docker-upgrade/$(ls -1t /opt/docker-upgrade | head -n 1)"

systemctl stop docker.socket docker.service
cp "$BAK_DIR/daemon.json.bak" /etc/docker/daemon.json
apt-get install -y --allow-downgrades --no-install-recommends \
  "$PKG_DIR/docker-ce_${OLD_VER}_amd64.deb" \
  "$PKG_DIR/docker-ce-cli_${OLD_VER}_amd64.deb"

dockerd --validate --config-file=/etc/docker/daemon.json
systemctl start docker.service
docker info -f 'Ver={{.ServerVersion}} LiveRestore={{.LiveRestoreEnabled}}'
python3 /opt/docker-upgrade/verify_containers.py "$BAK_DIR/containers_before.json"
```

### 7.3 版本锁定与周期演练

事故常源于服务器上的自动更新半夜升了 Docker 和 containerd。部署后必须立即锁版本：Debian 用 `apt-mark hold`，RHEL 用 `dnf versionlock add`，把核心包一起锁死。

锁定后不是永远不升级，而是升级动作只能通过变更平台显式解锁、灰度验证、再次锁定完成闭环。同时我要求每季度在 1 台预发节点做一次「先升级再回退」双程演练，实测旧版包降级与容器 PID 连续性，确保预案不会只停留在文档里。

| 阶段 | 触发条件 | 动作 | 目标耗时 | PID 变化 |
| --- | --- | --- | --- | --- |
| 正常升级 | 门禁全绿 | 停服务并装新包 | ≤30 秒 | 0 |
| 启动失败 | 30 秒未就绪 | 恢复旧配置旧包 | ≤45 秒 | 0 |
| PID 异常 | 任一容器退出 | 切离线包降级 | ≤45 秒 | 可能重建 |
| 跨版本 | 错误率 >0.5% | 切旧节点承接 | ≤60 秒 | 摘流切换 |
| 季度演练 | 维护窗口 | 升级后执行回退 | ≤5 分钟 | 0 |

---

## 八、六个高频坑与上线检查清单

### 8.1 六个高频踩坑复盘

汇总三年踩过的生产事故，真正引发中断的多是细节疏忽，建议直接纳入变更守则：

| 序号 | 高频坑 | 典型现象 | 根因 | 解法 |
| --- | --- | --- | --- | --- |
| 1 | 顺带升 containerd | 容器成批退出 | 重启切断 shim 链路 | 干跑查差异，跨版本摘流 |
| 2 | 未关 docker.socket | 中途被提前拉起 | socket 激活半升级 daemon | 同时关 socket 与服务 |
| 3 | 配置含废弃字段 | 新进程拒绝启动 | 校验规则更严格 | 新二进制预跑校验 |
| 4 | 误信热恢复全生效 | 新容器端口失效 | 旧规则不自动重载 | 禁热改后端、冻结会话 |
| 5 | 磁盘余量不足 | 启动超时无响应 | 元数据扫描写满盘 | 预留 30GB 并设门禁 |
| 6 | 未锁版本半夜自升 | 凌晨突发重启 | 系统自动更新触发 | hold 或 versionlock |

### 8.2 上线前检查清单

正式执行前逐项核对，全部打勾才进入下一波灰度：

| 检查项 | 确认方式 | 通过标准 | 责任人 |
| --- | --- | --- | --- |
| 热恢复落盘 | 检查 daemon.json | 为 true 且预检通过 | 运维 |
| 离线回滚包 | 核对版本与校验和 | 新旧包均在本地 | 发布负责人 |
| containerd 判定 | 干跑依赖分析 | 不重启或已摘流 | 架构师 |
| 基线快照 | 跑采集脚本 | inspect 已留档 | 值班 SRE |
| CI 冻结 | 核对发布策略 | 禁建容器且重试 3 次 | 研发 |
| 门禁与回滚授权 | 核对阈值脚本 | 可一键触发降级 | 主管 |
| 版本锁定 | 确认锁包命令 | 演练后立即锁定 | 系统管理员 |

总结来说，Docker 平滑升级的核心不是背命令，而是把 `systemctl restart docker` 拆成可控的版本边界、进程隔离、PID 零变化验证与离线回退闭环。隔离住 `containerd`、前置配置校验、把回退包提前落地，就能做到真正可测可回退的零中断升级。
