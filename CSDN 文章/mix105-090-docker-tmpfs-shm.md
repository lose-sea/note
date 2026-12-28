# Docker 共享内存与 tmpfs 实战：解决 Chrome 与 PyTorch 崩溃

> 容器里用 Puppeteer 抓网页，跑到第 3 分钟必报 `Target closed`；另一边 PyTorch 多进程训练时不时 `Bus error` 或直接被 OOMKilled 杀死。排查半天，锅居然都在 Docker 默认只有 64MB 的 `/dev/shm` 上。

> 共享内存既不是“纯内存不占额度”，也不是“调大就万事大吉”。一旦 `--shm-size` 和容器 `--memory` 配比失衡，tmpfs 照样会把 cgroup 内存吃干，把主进程活活憋死。

## 一、故障现场：浏览器崩溃与训练中断

### 1.1 无头爬虫与多进程死锁

去年我们把一套基于 Playwright/Puppeteer 的页面渲染服务迁进了 Kubernetes，单 Pod 限制 4C 8G 内存。迁完第一周就出事：并发开到 12 个标签页后，大约第 180 秒，浏览器进程批量报 `Target closed` 和 `Page crashed`。

主机上没看到明显 CPU 打满，应用日志里也只有 Chrome 退出码 `139` 或 `135`。我们进容器执行 `df -h /dev/shm`，才发现挂载点容量赫然只有 64M，而 12 个页面按 20MB 估算需要 240MB 共享内存，Chrome 多进程渲染器靠 `mmap` 映射的匿名共享区直接把 `/dev/shm` 撑爆了。

### 1.2 PyTorch DataLoader 信号退出

几乎同一时间，算法团队的训练容器也遇到类似怪事：单卡训练配 `DataLoader(num_workers=8)` 跑两三百步，就会随机抛出 `RuntimeError: DataLoader worker (pid xxx) is killed by signal: Bus error`，有时干脆整容器退出码 `137`。

根因完全一致：PyTorch 多进程读取图像张量时，通过 POSIX 共享内存把批次数据从 Worker 传给主进程。`/dev/shm` 写满时，后续 `shm_open` 或 `mmap` 扩展页直接收到 SIGBUS，Worker 进程当场暴毙。

这两件事表面分属前端渲染和深度学习两个团队，但排障时我们放在一起看，马上发现共同点：容器内的多进程通信都依赖默认 64MB 的共享内存挂载，而且应用日志只给出进程被信号杀死的结论，完全没有提示共享区不够。很多同学第一反应是去查 OOM 或显存，结果白白绕了两三天弯路。

```mermaid
flowchart LR
    A["应用进程 / Chrome Renderer / DataLoader"] --> B["POSIX shm_open + mmap"]
    B --> C["/dev/shm (默认 64MB tmpfs)"]
    C --> D{"写入是否超过 tmpfs 上限?"}
    D -- "超过: 空间不足" --> E["ENOSPC / SIGBUS 崩溃"]
    D -- "未超过: 但计入 cgroup" --> F["Linux Page Cache / shmem 记账"]
    F --> G{"App 匿名内存 + shmem<br/>是否超 --memory?"}
    G -- "超过" --> H["OOMKiller 杀进程 (exit 137)"]
    G -- "未超过" --> I["正常稳定运行"]
```

这张图把两个层面串起来了：第一个层面是 `/dev/shm` 自身的容量上限，爆了就是 SIGBUS 或直接报错；第二个层面是它背后的页缓存记账归属，写得太多会挤压容器总内存触发 OOMKilled。

## 二、容器默认 64MB 的来源拆解

### 2.1 POSIX 共享内存与 tmpfs 映射

Linux 上 `/dev/shm` 是一个由内核 `tmpfs` 驱动的内存文件系统，供 `shm_open`、`sem_open` 以及 System V/POSIX 共享内存使用。Docker 和容器运行时为了安全隔离，默认会给每个容器挂一个独立的 `tmpfs`，但大小被限定为经典的 `64m`。

这个 64MB 最早来自早期 LXC 与 Docker 为了限制单容器滥用主机内存而设的历史默认值，一直沿用到今天的 containerd、CRI-O 和 Kubernetes mTLS 镜像里。只要不显式传 `--shm-size`，它就一直生效。

需要说明的是，64MB 并不是写死在应用里的常量，而是运行时创建容器挂载命名空间时传入的 `tmpfs` 大小参数。用 `mount | grep shm` 在容器内部查看，会看到 `shm on /dev/shm type tmpfs (rw,nosuid,nodev,noexec,relatime,size=65536k)` 这样的记录，容量单位是 KB，也就是 64MB。即便宿主机内存还有上百 GB，容器里的这个挂载点也依然只有 64MB。

### 2.2 匿名页占内存的计费机制

很多人误以为 `/dev/shm` 是独立挂载点，就相当于“额外赠送的一块内存，不和容器 limit 算在一起”。这是第二大误区。在 Linux cgroup 内存记账体系里，tmpfs 的页面被计入 `Page Cache`（cgroup v1 的 `cache` / `shmem`，cgroup v2 的 `file` 与 `shmem`）。

也就是说，容器写进 `/dev/shm` 的每 1MB 数据都会真实消耗宿主机物理内存，并且算在容器的 `--memory` 配额里。当容器进程实际堆内存加上 shmem 占用逼近上限时，内核照样触发 cgroup OOM Killer，给出退出码 `137`。

这里还有一个容易误判的细节：`df -h /dev/shm` 只显示挂载点自身容量，并不等于容器真实可用的内存额度。假设容器限制 4GB，Python 主进程已经占用 3.6GB，就算 `/dev/shm` 配了 2GB 且只用了 500MB，总账单依然会超过限制被内核杀掉。排障时必须把挂载点容量和 cgroup 内存账单放在一起看，不能只盯着其中一边。

下面这张表把常见的四种容器共享/临时存储方案做了横向对比，选型时按场景对号入座：

| 存储方式 | 默认大小 | 是否占磁盘 | 是否计入 cgroup 内存 | 持久性 | 适用场景 |
|---|---|---|---|---|---|
| Docker `/dev/shm` | 64MB | 否 | 是（shmem/PageCache） | 容器重启清空 | Chrome 渲染、PyTorch DataLoader |
| `--tmpfs /tmp` | 主内存 50% | 否 | 是 | 容器重启清空 | 高频临时文件、解压中转 |
| 挂载卷 `-v` / PVC | 宿主机不限 | 是 | 占用本地页缓存 | 持久 | 模型权重、日志与缓存落盘 |
| `emptyDir(Memory)` | 节点内存不限 | 否 | 是 | Pod 销毁清空 | K8s Pod 内多容器共享临时区 |

看懂这张表后，后续的排障思路就非常清晰了：该进内存的用 tmpfs 并控好上限，该落盘的走挂载卷，不要拿大体积文件去塞 `/tmp` 的 tmpfs。

## 三、无头 Chrome 崩溃根因与修复

### 3.1 共享内存耗尽与 SIGBUS

Chromium 是多进程架构，主进程通过 IPC 与 Renderer、GPU、Utility 等子进程通信，其中大量位图合成、V8 堆缓冲与 Blink 渲染内存依赖 `/dev/shm` 中的匿名共享段。每个打开的标签页或 WebWorker 都可能映射几十 MB。

当容器 `/dev/shm` 仅为 64MB 时，跑 3～5 个并发页就能撞墙。此时 Chrome 的 Renderer 写共享页失败，内核向进程发送 SIGBUS，上层 Playwright/Puppeteer 只看到 `Target closed` 或 `Page crashed`，非常误导新手去查代理超时或 JS 内存泄漏。

后来我们做了个小实验：把并发标签页保持在 4 个，循环打开同一张带大量高清图片的报表页，十几秒后 `df -h /dev/shm` 的使用率就冲到 90% 以上，紧接着必现 Renderer 崩溃。把并发降到 2 个则能稳定跑完整个测试，这说明问题和页面复杂度、并发数的乘积直接相关，而不是偶发网络异常。

### 3.2 参数取舍与容器配置

解决 Chrome 崩溃常见两条路：一是给 Docker 加 `--shm-size=1g`（或 K8s 的 `emptyDir: { medium: Memory, sizeLimit: 1Gi }` 挂到 `/dev/shm`）；二是给 Chrome 启动参数加上 `--disable-dev-shm-usage`。

这两者并不是简单二选一。`--disable-dev-shm-usage` 会让 Chrome 把共享文件写到 `/tmp` 普通目录，能绕过 64MB 限制，但会带来额外磁盘 IO，且在只读根文件系统或 `/tmp` 也是小 tmpfs 的镜像里照样会挂。所以我的生产建议是：主方案给足 `/dev/shm`，同时把 `--disable-dev-shm-usage` 作为兜底参数一起带上。

```dockerfile
FROM python:3.11-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
    chromium fonts-wqy-zenhei && rm -rf /var/lib/apt/lists/*
ENV CHROME_PATH=/usr/bin/chromium
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "-m", "scraper.main"]
```

配合容器启动参数，单 Pod 8GB 内存的浏览器抓取服务，我会把 shm 设到 1GB，并显式给 `/tmp` 挂 512MB tmpfs，其余留给 Python 与页面缓存。

```yaml
services:
  render-worker:
    build: .
    mem_limit: 8g
    memswap_limit: 8g
    shm_size: 1g
    tmpfs:
      - /tmp:rw,size=512m,mode=1777
    environment:
      - PLAYWRIGHT_BROWSERS_PATH=/cache/pw
      - NODE_OPTIONS=--max-old-space-size=2048
    deploy:
      replicas: 2
```

这里 `memswap_limit` 和 `mem_limit` 刻意设成相等，目的是禁用 swap，逼出真实内存问题而不是靠 swap 苟延残喘导致延迟飙升。另外 `/tmp` 挂 `mode=1777` 是为了满足 Chromium 在临时目录创建带粘滞位的沙箱目录需求，漏掉会导致以非 root 启动时权限报错。

如果服务部署在 Kubernetes 集群里，对应的写法是给 Pod 挂一个 `medium: Memory` 的 `emptyDir` 到 `/dev/shm`，并显式写上 `sizeLimit`。不要漏掉这个限制值，否则在节点内存充足时，多个副本的共享区可能同时膨胀，把节点剩余内存一起拖入回收压力。下面是我们线上渲染 Worker 实际使用的 Pod 片段：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: render-worker
spec:
  containers:
    - name: worker
      image: registry.internal/render-worker:1.4.0
      resources:
        limits:
          memory: "8Gi"
          cpu: "4"
      volumeMounts:
        - name: dshm
          mountPath: /dev/shm
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: dshm
      emptyDir:
        medium: Memory
        sizeLimit: 1Gi
    - name: tmp
      emptyDir:
        medium: Memory
        sizeLimit: 512Mi
```

这个 Pod 的总内存账单等于容器匿名内存加上两个 `emptyDir` 的页占用。比如 8GB 限额里只给 `/dev/shm` 配了 1Gi、`/tmp` 配了 512Mi，剩下的 6.5GB 左右才留给浏览器进程和 Python 运行时，比例刚好接近我们后面要讲的 30% 上限经验。若把 `sizeLimit` 直接写成 8Gi，就等于没有给主进程留任何缓冲空间。

## 四、PyTorch 多进程训练与共享内存

### 4.1 DataLoader 张量跨进程传递

PyTorch 的 `DataLoader` 在 `num_workers > 0` 时会 fork 或 spawn 出工作子进程做图片解码、增强 和预处理。为了减少序列化拷贝，默认的 `file_descriptor` 共享策略会把 Tensor 放到 `/dev/shm` 文件里，主进程通过文件描述符直接 `mmap` 读入，避免在进程间反复复制大图像。

问题在于预取队列 `prefetch_factor`（默认 2）乘以 `num_workers`，如果每个样本解码后是 `3×512×512` 的 float32 张量（约 3MB），8 个 worker 预取 2 批、batch_size 64，瞬间就能占住 `8 × 2 × 64 × 3MB ≈ 3GB` 的峰值共享区（包含多批在途缓冲）。

这个公式里最容易被忽略的是预取系数。单看 8 个 worker 好像不大，但每个 worker 会提前准备 2 个批次，而且从 Worker 写入共享区到主进程完成训练步之间有读取延迟，同一时间在途的批次往往比理论值还多。只要图像分辨率从 256 提到 512，峰值就会按面积的四倍生长，64MB 的默认值连一个 worker 的第一批都放不下。

### 4.2 信号量与文件描述符限制

除了数据张量本身，PyTorch 多进程同步还会在 `/dev/shm` 下创建 POSIX 命名信号量文件（形如 `sem.mp-xxxx`）。如果进程异常退出没有清理，或者 worker 过多，还可能撞上文件描述符上限，报 `OSError: [Errno 28] No space left on device`。

下面是我在 256x256 图像分类任务上实测的 `/dev/shm` 峰值占用对照表，供调参参考：

| `num_workers` | `batch_size` | 单样本预取估算 | `/dev/shm` 实测峰值 | 推荐最小 `shm_size` |
|---|---|---|---|---|
| 2 | 32 | 0.75 MB | 240 MB | 512 MB |
| 4 | 64 | 0.75 MB | 820 MB | 1 GB |
| 8 | 64 | 0.75 MB | 1.65 GB | 2 GB |
| 8 | 128 | 3.0 MB | 6.20 GB | 8 GB |
| 16 | 64 | 3.0 MB | 6.40 GB | 8 GB |

如果训练容器节点内存有限，与其无限调大 `shm_size`，更稳妥的办法是降低 `prefetch_factor` 到 1，或者在 `DataLoader` 里使用 `persistent_workers=True` 配合 `multiprocessing_context="spawn"`，并在每轮 epoch 结束时确保迭代器回收干净。

下面是我们调整后的 DataLoader 参数示例。我们把预取降到 1，关闭不必要的锁页内存，并统一用 spawn 方式拉起 worker，避免 fork 继承父进程大量页表导致内存记账虚高：

```python
from torch.utils.data import DataLoader

train_loader = DataLoader(
    dataset,
    batch_size=64,
    num_workers=8,
    prefetch_factor=1,
    persistent_workers=True,
    multiprocessing_context="spawn",
    pin_memory=False,
)
```

改完之后，同样 8 个 worker 的共享内存峰值从 1.65GB 降到了约 950MB，单步吞吐只下降了不到 4%，但再也不会在跑两三百步后突然抛出 `Bus error`。如果任务本身对吞吐极其敏感，也可以保留更大的预取，同时把容器内存和 `shm_size` 一起向上扩，只是要记住主进程的模型权重与优化器状态同样占用匿名内存，不能把它们全部算成可用预算。

## 五、cgroup 内存预算与 OOM 边界

### 5.1 tmpfs 写满会不会触发 OOM

我在社区和线上都见过同一个争论：我明明设了 `--memory=4g --shm-size=2g`，为什么还没写到 2GB 的 shm，容器直接被 `OOMKilled`（137）了？答案就在 cgroup 的双重扣费机制。

当应用代码同时持有 2.8GB Python 堆内存，再往 `/dev/shm` 或 `/tmp` tmpfs 写 1.3GB 中间缓存时，总记账达到 `4.1GB`，超过 `--memory=4g`。内核在内存回收找不到可回收的干净页后，直接杀掉占用最高的进程。

更麻烦的是，tmpfs 页面属于共享页缓存，内核在回收时并不会像普通文件页那样能直接丢弃，必须写回或交换，而容器又禁用了 swap。于是一旦越过限额，内核几乎找不到可回收对象，只能触发 OOM。日志里不会出现 Python 的 MemoryError，只有退出码 137，这也是很多算法同学误以为代码有内存泄漏的原因。

### 5.2 内存上限与 shm 配比公式

所以预算规划必须把主进程常驻内存峰值、tmpfs 峰值与内核页缓存余量一起算进去。我在团队里统一采用这个经验公式：`容器 memory_limit >= 进程峰值 RSS + shm_size + tmpfs_size + 15% 缓冲余量`。

同时 `shm_size` 不要超过容器总内存的 30%～35%。如果某个任务确实需要 8GB 共享内存，那就把容器内存配到 24GB 或 32GB，而不是在 8GB 容器里写 `shm_size: 8g`——那等于给应用留了 0 字节，随时引爆 OOM。

排查时用下面这段 Python 脚本进容器看指标，比盲猜准确得多。它会对比 `/dev/shm` 使用量、容器 cgroup 内存账单与当前进程组占用的 `shmem` 分量。

```python
import os
from pathlib import Path

def read_kv(path):
    data = {}
    for line in Path(path).read_text().splitlines():
        if " " in line:
            k, v = line.split(None, 1)
            data[k] = int(v) if v.isdigit() else v
    return data

meminfo = read_kv("/proc/meminfo")
stat = read_kv("/sys/fs/cgroup/memory.stat")
print("Shmem(MB):", round(meminfo.get("Shmem", 0) / 1024, 1))
print("Cgroup shmem(MB):", round(stat.get("shmem", 0) / 1024, 1))
print("Cgroup file(MB):", round(stat.get("file", 0) / 1024, 1))
print("Cgroup anon(MB):", round(stat.get("anon", 0) / 1024, 1))
```

注意在 cgroup v1 与 v2 下字段名略有差异：v1 看 `cache` 和 `rss`，v2 看 `file`、`shmem` 和 `anon`。如果 `shmem` 接近设定上限，同时 `anon` 也在高位，就要立刻考虑拆分任务，而不是继续调高 `--memory`。

下面是值班时最常用的几条现场命令，基本能在半分钟内定位问题出在挂载点容量还是 cgroup 总额：

```bash
# 查看容器内 /dev/shm 与 /tmp 挂载上限及当前占用
df -h /dev/shm /tmp
ls -lah /dev/shm | head -n 20

# 查看 cgroup v2 内存账单（单位：字节）
cat /sys/fs/cgroup/memory.current
grep -E "^(anon|file|shmem|slab) " /sys/fs/cgroup/memory.stat

# 从宿主机确认容器退出原因是否为 OOMKilled
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' render-worker
```

执行时建议把 `memory.current` 与限制值对比，再对照 `memory.stat` 中 `anon`、`file`、`shmem` 的曲线。若 `df -h /dev/shm` 已经 100% 而 `memory.current` 远未到限额，这是单纯的挂载点打满；若挂载点还有余量但 `memory.current` 贴近限额且 `OOMKilled=true`，则要回到 cgroup 总预算上找原因。两种场景的修复方向完全不同，先分清再动手能省下大量无效调参。

## 六、tmpfs 临时目录与清理策略

### 6.1 Docker Compose 挂载方式对比

除了 `/dev/shm`，实际项目常把视频切片、PDF 渲染中转、临时解压放在 `/tmp` 以提高吞吐。Docker 提供了 `--tmpfs` 和 `--mount type=tmpfs` 两种写法，它们在参数控制上并不完全等价。

`--tmpfs` 简洁但不支持 `tmpfs-size` 在旧版 Docker 引擎里的严格校验；`--mount` 语义更明确，支持 `destination`、`tmpfs-size`、`tmpfs-mode` 和 `readonly` 等细粒度参数，推荐生产环境统一采用 `--mount`。

还有一个小经验：临时目录里的文件虽然容器退出就释放，但长生命周期容器运行几天后，未清理的缩略图和分片文件会一直占着 tmpfs 页面。我们给业务代码加了“任务结束立即删除临时文件”的清理钩子，并保留每小时一次的兜底扫描，避免共享区被历史垃圾慢慢填满。

```bash
# 推荐：显式限制大小与权限，避免 tmpfs 无限吃光宿主机内存
docker run -d --name report-worker \
  --memory=4g --memory-swap=4g \
  --shm-size=768m \
  --mount type=tmpfs,destination=/tmp,rw,tmpfs-size=512m,tmpfs-mode=1777 \
  --mount type=tmpfs,destination=/cache/thumb,rw,tmpfs-size=256m,tmpfs-mode=0755 \
  my-report-worker:1.4.0

# 核对容器实际挂载配额与内存记账
docker exec report-worker sh -c "df -h /dev/shm /tmp /cache/thumb"
docker inspect -f '{{json .HostConfig.ShmSize}} {{json .HostConfig.Memory}}' report-worker
```

这里我刻意把 `/cache/thumb` 的权限设为 `0755`，因为它是业务自用的缩略图中转目录，没必要开放所有用户写权限；而 `/tmp` 必须 `1777` 才能兼容会降权到 nobody 运行的第三方库。

### 6.2 与主目录分盘的隔离方案

如果某个服务同时需要“大文件盘”和“小快内存盘”，最忌讳把整个 `/app/tmp` 挂成 tmpfs 然后不设上限。宿主机在 `--mount` 未指定 `tmpfs-size` 时，默认允许 tmpfs 占用高达主机物理内存 50%，一台 256GB 机器上很容易被某个失控容器吃光所有页缓存。

我的做法是分层落盘：小于 50MB 的高频临时分片放 `/tmp`（512MB 上限），超过 50MB 的导出文件一律走本地 SSD volume，同时在 `docker events` 与宿主机 `Prometheus node_exporter` 上监控 `node_memory_Shmem_bytes`，发现异常攀升立即告警。

如果整个宿主机上的服务都默认需要更大的共享内存，也可以调整 Docker 守护进程的全局默认值。不过要清楚它只影响新建容器，且每个容器仍会各自按该默认值计入自己的内存预算，不能在宿主机层面无限制放大：

```json
{
  "default-shm-size": "512M",
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
```

修改 `/etc/docker/daemon.json` 后需要重载 Docker 服务，并且只有重新创建的容器才会生效。我们的策略是宿主机默认值保持 512M 作为兜底，浏览器和训练这类特殊负载仍由编排文件显式声明 `shm_size`，这样既不会因为漏配导致 64MB 崩溃，也不会让每个普通容器白白承载过大的上限。

## 七、六个高频坑与排障速查

以下六个坑在我们迁容器化和排障群里的出现频率最高，尤其是第三个和第四个，很容易让工程师在错误方向排查半天：

| 高频坑 | 典型报错 / 现象 | 根因定位 | 正确处理方案 |
|---|---|---|---|
| 默认 64MB `/dev/shm` | Chrome `Page crashed` / 135、139 | 多进程渲染映射超 64MB | 设 `--shm-size=1g` 并加 `--disable-dev-shm-usage` |
| PyTorch Worker 崩溃 | `Bus error` / SIGBUS (signal 7) | 预取队列张量撑爆 `/dev/shm` | 按表调大 shm 或降 `prefetch_factor` |
| shm 挤爆 cgroup OOM | 退出码 137 但日志无 Python 异常 | tmpfs/shmem 计入 `--memory` 限额 | 保证 `shm <= 30%` 且 `memory >= RSS + shm + 15%` |
| 误删容器内 `/dev/shm` | `Permission denied` 或挂载失败 | 设备目录不可直接删 | 通过运行时 `shm_size` 或 K8s `emptyDir` 重新配置 |
| `/tmp` 未设大小上限 | 节点整体内存突降、其它 Pod 抖动 | 未传 `tmpfs-size` 默认占宿主机 50% | 统一用 `--mount type=tmpfs,tmpfs-size=...` |
| 信号量残留导致 FD 耗尽 | `No space left on device` 但 `df` 有空 | 异常退出留下 `/dev/shm/sem.*` | 启动前清理僵尸信号量并提高 `nofile` |

排障时记住一个口诀：“先看 `df -h /dev/shm`，再看 `cat /sys/fs/cgroup/memory.stat` 里的 `shmem`，最后核对容器退出码”。Chrome 的 `135/139` 和 PyTorch 的 `signal 7` 九成以上都是浅层空间耗尽的直接表现。

## 八、上线前检查清单与落地建议

### 8.1 上线前逐项核对

我把上述所有配置项沉淀成团队的新容器评审清单，每次部署以 Chrome、FFmpeg 或 PyTorch 为核心负载的服务前，必须逐项打勾：

| 检查项 | 达标标准 | 验证命令 / 方式 | 责任人 |
|---|---|---|---|
| 共享内存配额 | Chrome/PyTorch 容器 `shm_size >= 1g` | `docker inspect` 或 K8s spec 评审 | 研发 |
| 内存预算公式 | `memory_limit >= RSS + shm + tmpfs + 15%` | 压测监控曲线核对 | SRE |
| tmpfs 大小封顶 | `/tmp` 等挂载显式写 `tmpfs-size` | `df -h` 进容器复核 | 运维 |
| 无盘兜底参数 | 浏览器带 `--disable-dev-shm-usage` | 启动命令行断言 | 研发 |
| 只读与权限 | `/tmp` 为 `1777`，自用目录收紧 | `ls -ld /tmp /dev/shm` | 运维 |
| 宿主机监控 | `node_memory_Shmem` 与 OOM 计数有告警 | Prometheus 规则检查 | SRE |

### 8.2 落地总结

回顾这两次排障，真正解决 Chrome 与 PyTorch 崩溃的不是某个玄学启动参数，而是把容器存储边界彻底搞清楚：`/dev/shm` 和 tmpfs 既受自身容量上限约束，又共同吃容器 cgroup 内存额度。

可执行的最小改动就三步：浏览器与训练容器先统一把 `shm_size` 提到 `1g`，再按 `RSS + shm + tmpfs + 15%` 反推 `memory_limit`，最后对 `/tmp` 显式用 `--mount type=tmpfs,tmpfs-size=...` 封顶。做完这三步，线上这类莫名其妙的 `Target closed` 与 `Bus error` 基本能清零。

最后提醒一句：改完配置不要只看容器能正常启动就结束，一定要跑一轮贴近真实并发的压测，同时观察 `df -h /dev/shm`、`memory.current` 与业务错误率三条曲线。只有共享区利用率稳定在 70% 以下、cgroup 内存还有两成余量，这次修复才算真正可上线。
