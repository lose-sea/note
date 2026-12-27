# Docker 容器内 GPU 透传实战：NVIDIA Container Toolkit 配置排障

> 模型在宿主机裸跑吞吐正常，一打包进 Docker 就报 `could not select device driver "" with capabilities: [[gpu]]`；好不容易启动成功，双卡机器上两个容器却抢同一张卡双双 OOM，或者多进程 DataLoader 直接在 `/dev/shm` 崩溃退出。容器化部署 AI 服务的第一次翻车，十有八九卡在 GPU 透传链路。

这篇文章结合我们在推理平台迁移 140 多台 GPU 节点（涵盖 T4、A10、A100 与 L20）时的踩坑经历，从底层调用链路讲起，完整覆盖驱动与工具包对齐、运行时与 CDI 配置、多卡隔离、Dockerfile 精简、常见报错与 Xid 排查，帮助你一次把容器 GPU 环境搭稳。

## 一、容器跑不动模型常卡在显卡透传

### 1.1 一次推理集群扩容事故的现场

今年二季度，我们把一套多模态推理服务从手工 Conda 环境迁移到 Docker 容器编排，准备配合新到的 16 台 A10 节点做弹性扩容。镜像在本地构建顺利，推送到仓库后第一批拉起却全线失败。

一半节点直接卡在启动阶段报 `Error response from daemon: could not select device driver ""`，另一半虽然进了容器并能看到 `nvidia-smi` 输出，但 PyTorch 调用 `torch.cuda.is_available()` 却冷冷返回 `False`。

最后排查出来两个典型失误：首批节点漏装了 `nvidia-container-toolkit`，而且装完没重启 Docker 服务；第二批节点则是宿主机驱动停留在 `515.65`，而基础镜像强依赖 `CUDA 12.2`，驱动版本低于运行库最低要求。

### 1.2 为何不能只靠设备挂载

早期不少人尝试手动把 `/dev/nvidia0`、`/dev/nvidiactl` 和 `/dev/nvidia-uvm` 逐个通过 `--device` 挂载进容器。这样确实能勉强看到设备节点，但很快就会栽在动态链接库缺失上。

NVIDIA 驱动的用户态 `.so` 库（如 `libcuda.so`、`libnvidia-ml.so`）必须与宿主机内核模块版本严格一致。如果把这些库打死在镜像里，换一台驱动版本略有不同的宿主机就会直接报 `version mismatch` 或段错误。

**NVIDIA Container Toolkit** 的真正价值，是在容器启动的 prestart 阶段按需把宿主机匹配的驱动库、设备节点和环境变量动态注入容器根文件系统，做到“一次构建，跨驱动版本安全运行”。

## 二、容器访问显卡的完整运行链路

### 2.1 从启动到驱动的调用栈

排查透传报错最怕像无头苍蝇一样乱搜命令。先花一分钟看懂宿主机与容器之间到底多出了哪些组件，遇到报错时你就能一眼判断断在哪一层。

```mermaid
flowchart LR
    A["docker run --gpus"] --> B["dockerd 守护进程"]
    B --> C["containerd 与 OCI Hook"]
    C --> D["nvidia-container-runtime"]
    D --> E["nvidia-container-cli 注入库与设备"]
    E --> F["容器内 CUDA / PyTorch 应用"]
    F --> G["宿主机 nvidia.ko 内核驱动"]
```

整条链路里最关键的交接点是第 D、E 步：`dockerd` 根据 `--gpus` 或 `default-runtime` 把创建请求转交给 `nvidia-container-runtime`，后者调用 `libnvidia-container` 扫描宿主机显卡，生成设备挂载项与 `.so` 绑定挂载，并完成 cgroup 白名单放行。

一旦启用了新的 **CDI（Container Device Interface）** 模式，注入逻辑会变得更加标准化：不再依赖脆弱的运行时 hook，而是读取一份声明式的 JSON/YAML 设备规范文件，Docker、containerd 和 Podman 都能统一复用。

### 2.2 驱动与镜像版本对齐

很多同学总是混淆“宿主机驱动版本”“宿主机 `nvcc` 版本”和“容器里装的 CUDA 版本”。其实容器化场景下，**宿主机根本不需要装完整的 CUDA Toolkit**，只要装好内核驱动就行，真正的 CUDA 编译/运行库全部随容器镜像携带。

你需要守住的唯一铁律是：**宿主机驱动支持的最高 CUDA 版本（`nvidia-smi` 右上角显示）必须 ≥ 容器镜像内的 CUDA 版本**（或满足 NVIDIA 次版本兼容条件）。下面这张表是我们内部统一的版本对齐基线。

| 宿主机驱动最低版本 | `nvidia-smi` 最高支持 CUDA | 推荐基础镜像 CUDA 版本 | PyTorch / 推理框架建议 |
| --- | --- | --- | --- |
| `525.60.13+` | `12.0` | `11.8` / `12.0` | PyTorch 2.0～2.1（稳妥老集群） |
| `535.104.05+` | `12.2` | `12.1` / `12.2` | PyTorch 2.2～2.4（主力推荐） |
| `550.54.14+` | `12.4` | `12.4` | PyTorch 2.4+ / vLLM 0.5+ |
| `560.28.03+` | `12.6` | `12.4` / `12.6` | 新卡 H20/L20/4090D 新建集群 |

特别提醒一个隐蔽陷阱：如果你用到了 **Forward Compatibility**（`cuda-compat` 包）想在老驱动上跑新 CUDA，它并不支持所有老架构驱动组合，且遇到内核更新极易失配。生产集群宁可排期统一升级宿主机驱动，也不要长期靠 `compat` 硬撑。

## 三、驱动与工具包安装及版本对齐

### 3.1 宿主机基线核验三步走

在动手装 Toolkit 之前，我习惯先用一组只读命令把宿主机状态查个底朝天，避免带着“内核升级后未重启导致驱动版本不一致”的隐患往下走。

```bash
# 核对驱动、CUDA 与拓扑
nvidia-smi
nvidia-smi topo -m
# 对比内核与磁盘驱动版本
cat /proc/driver/nvidia/version
dpkg -l | grep -E "nvidia-driver|cuda-drivers"
# 检查 Docker 与 cgroup
docker version --format '{{.Server.Version}}'
stat -fc %T /sys/fs/cgroup/
```

如果第 2 步出现 `Failed to initialize NVML: Driver/library version mismatch`，千万别急着重装。多半是系统自动更新（如 Ubuntu 的 `unattended-upgrades`）偷偷升了内核驱动包但没重启，或者残留了旧用户态库。线上建议直接把 NVIDIA 和内核相关包 `apt-mark hold` 锁住版本。

### 3.2 安装工具包与配置运行

确认宿主机 `nvidia-smi` 正常后，通过官方软件源安装工具包并自动注册 Docker 运行时。安装完成后**必须重启 Docker 守护进程**，否则旧进程不会重新加载 `daemon.json`。

```bash
# 添加官方源并安装工具包
KEY=/usr/share/keyrings/nvidia-ctk.gpg
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o $KEY
curl -sL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed "s#deb https://#deb [signed-by=$KEY] https://#g" | sudo tee /etc/apt/sources.list.d/nvidia-ctk.list
sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker && sudo systemctl restart docker
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

这里有一个生产细节：千万不要漏掉步骤 3 的冒烟测试，并且镜像尽量选 `base` 而不是动辄 6 GB 的 `devel`。如果这一步就报错，问题一定在宿主机 Toolkit 或 Docker 运行时层，和你的业务镜像毫无关系。

### 3.3 守护进程核心配置核对

运行 `nvidia-ctk runtime configure` 会自动修改 `/etc/docker/daemon.json`。在合入 Ansible 或节点初始化脚本之前，我建议手动核对下面几个关键字段，顺便把日志轮转和 `cgroupdriver` 一起配齐，避免容器日志把系统盘写爆。

```json
{
  "runtimes": {
    "nvidia": {
      "path": "nvidia-container-runtime",
      "args": []
    }
  },
  "default-runtime": "nvidia",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
```

关于要不要设置 `"default-runtime": "nvidia"`，我的工程取舍是：**纯 GPU 算力节点可以设**（方便 `docker build` 阶段需要调用 CUDA 算子的场景，如编译 FlashAttention 或 TensorRT）；**混跑大量 CPU 服务的通用宿主机不要设**，保留默认的 `runc`，只让需要 GPU 的容器显式通过 `--gpus` 或 Compose 声明，减少无谓的 hook 耗时和故障面。

## 四、运行时配置与双卡隔离分配

### 4.1 细粒度调整运行时配置

`/etc/nvidia-container-runtime/config.toml` 控制着运行时本身的行为，排查疑难杂症时常要改它。下面列出了生产环境最常动到的几个配置项。

```toml
disable-require = false

[nvidia-container-cli]
# 开启 debug 日志排查 hook 失败原因，排完记得关掉防写爆磁盘
debug = "/var/log/nvidia-container-toolkit.log"
environment = []
ldconfig = "@/sbin/ldconfig.real"
no-cgroups = false
user = "root:video"

[nvidia-container-runtime]
mode = "auto"
# mode = "cdi"  # Docker 25+ 推荐使用 CDI 统一设备规范
```

重点关注两个开关：`no-cgroups` 在常规宿主机上必须保持 `false`，只有 Rootless Docker 或某些嵌套容器（DinD）场景才临时设为 `true`；`ldconfig` 路径在 Debian/Ubuntu 上常需带上 `@/sbin/ldconfig.real`，避免因包装脚本导致符号链接刷新失败。

### 4.2 三种挂载方式适用对比

随着 Docker 版本演进，给容器分卡现在有 `--gpus`、Compose `deploy.resources` 和 CDI 三种主流写法。不要在同一套集群里混着乱用，先按团队编排方式统一标准。

| 挂载方式 | 示例写法 | 支持单卡/按 UUID 隔离 | 兼容性与生态 | 推荐场景 |
| --- | --- | --- | --- | --- |
| CLI `--gpus` | `--gpus '"device=0,1"'` | 支持索引与 UUID | Docker 19.03+ 通用 | 临时调试、脚本拉起、单机跑实验 |
| Compose `deploy` | `driver: nvidia` + `device_ids` | 支持索引、UUID、`count` | Compose v2 原生支持 | 单机多服务推理编排、测试环境 |
| CDI 规范挂载 | `--device nvidia.com/gpu=0` | 原生支持细粒度与 MIG | Docker 25+/Podman/K8s | 跨引擎标准集群、新一代 GPU 节点 |

这里提醒一个极易踩错的语法坑：在 Bash 里使用 `--gpus` 指定多张卡时，**必须带内层双引号**写成 `--gpus '"device=0,1"'`。如果少写了外层单引号变成 `--gpus device=0,1`，Docker 会把逗号当成参数分隔符报错 `unexpected flag`。

### 4.3 可见设备与驱动能力集

除了卡号分配，还有两个环境变量决定容器到底“能看见什么”。一是 `NVIDIA_DRIVER_CAPABILITIES`，默认值通常是 `compute,utility`，只够跑 CUDA 计算和 `nvidia-smi`；如果你的容器跑的是视频硬编解码（FFmpeg NVENC/NVDEC）或图形渲染（OpenGL/Vulkan），必须显式补上 `video` 或 `graphics`，否则会报 `libnvidia-encode.so not found`。

二是 `NVIDIA_VISIBLE_DEVICES` 在多卡隔离时非常有用，设成 `none` 可以让哪怕装了 `nvidia` 默认运行时的 CPU 辅助容器彻底看不见显卡，防止框架初始化时误占几百 MB 显存上下文。

## 五、镜像构建与推理服务编排落地

### 5.1 精简基础镜像选型策略

我见过太多团队线上推理镜像动辄 14 GB，每次节点扩容光是拉镜像就要 8 分钟，白白拖垮弹性伸缩。很大一部分体积浪费，源自盲目用 `nvidia/cuda:xx-devel` 当最终运行阶段。

| 镜像变体 | 典型体积（未装 PyTorch） | 包含核心组件 | 适用阶段与场景 |
| --- | --- | --- | --- |
| `base` | 约 100～250 MB | 仅 `cudart` 运行库与基础系统 | 极简预编译二进制、Conda/自带 CUDA wheel 的 PyTorch |
| `runtime` | 约 1.5～2.5 GB | `cuBLAS`、`cuDNN`、NCCL 等运行库 | 生产推理服务最终运行阶段（主流推荐） |
| `devel` | 约 4.5～7.0 GB | 完整 `nvcc` 编译器、头文件、静态库 | 多阶段构建的 `builder` 阶段、需编译自定义算子 |

下面是一份我们线上的标准多阶段 `Dockerfile` 模板：在 `builder` 阶段用 `devel` 编译扩展或安装依赖，最终运行镜像切回精简版并锁死非 root 用户与健康检查。

```dockerfile
FROM nvidia/cuda:12.4.1-devel-ubuntu22.04 AS b
WORKDIR /w
RUN apt-get update && apt-get install -y --no-install-recommends python3-pip && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip3 wheel --no-cache-dir -w /wheels -r requirements.txt

FROM nvidia/cuda:12.4.1-runtime-ubuntu22.04
ENV PYTHONUNBUFFERED=1 NVIDIA_DRIVER_CAPABILITIES=compute,utility
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends python3-pip && rm -rf /var/lib/apt/lists/*
COPY --from=b /wheels /wheels
RUN pip3 install --no-cache-dir /wheels/* && rm -rf /wheels
COPY src/ ./src/
CMD ["python3", "src/server.py"]
```

一个小经验：如果你用的是 PyTorch 官方带 CUDA 的 pip wheel，它本身已经打包了一套 `nvidia-cuda-runtime-cu12` 和 `nvidia-cudnn-cu12` 库，最终阶段甚至可以直接用 `nvidia/cuda:12.4.1-base-ubuntu22.04`，又能再省出接近 2 GB 镜像体积。

### 5.2 生产编排双卡隔离示例

在单台双卡或四卡宿主机上跑多模型服务时，一定要显式做三件事：按 `device_ids` 固定分配显卡、调大 `shm_size`（或 `ipc: host`）、设置 `restart: unless-stopped` 和显式资源边界。

```yaml
services:
  llm-0:
    image: registry.internal/ai/infer:2026.12
    shm_size: "16g"
    environment:
      - CUDA_VISIBLE_DEVICES=0
      - NVIDIA_DRIVER_CAPABILITIES=compute,utility
      - PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
    deploy:
      resources:
        reservations:
          devices:
            - { driver: nvidia, device_ids: ["0"], capabilities: [gpu] }
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "python3", "-c", "import torch; assert torch.cuda.is_available()"]
      interval: 30s
      retries: 3
```

这里强烈建议把 `shm_size` 调到 `8g` 或 `16g`（或者在信任隔离度高的单租户宿主机用 `ipc: host`）。Docker 默认 `/dev/shm` 只有 **64 MB**，只要模型服务开了多进程 `DataLoader` 或多卡 NCCL 通信，几秒钟就会直接抛 `RuntimeError: DataLoader worker is killed by signal: Bus error`。

### 5.3 容器内冒烟验证脚本

每次新节点交付或升级驱动后，不要只看 `nvidia-smi` 能跑通就签字上线。我们固定会跑一段 20 行左右的 PyTorch 冒烟脚本，验证 CUDA 上下文初始化、实际显存分配、矩阵乘计算和 `cuBLAS`/`cuDNN` 路径全都正常。

```python
import time, torch

assert torch.cuda.is_available(), "CUDA不可用"
n = torch.cuda.device_count()
print(f"GPU={n}, torch={torch.__version__}, cuda={torch.version.cuda}")

for i in range(n):
    name = torch.cuda.get_device_name(i)
    a = torch.randn(4096, 4096, device=f"cuda:{i}", dtype=torch.float16)
    torch.cuda.synchronize(i)
    t0 = time.perf_counter()
    c = a @ a
    torch.cuda.synchronize(i)
    ms = (time.perf_counter() - t0) * 1000
    gb = torch.cuda.max_memory_allocated(i) / (1024 ** 3)
    print(f"GPU{i} {name}: {ms:.1f}ms mem={gb:.2f}GB ok={torch.isfinite(c).all().item()}")
```

记住要检查 `torch.isfinite(c).all()`。我们曾经遇到过一张显存硬件出现不可纠正 ECC 错误的故障卡，驱动和 `nvidia-smi` 表面一切正常，一做大矩阵运算就直接吐出满屏 `NaN`，只有实算冒烟才能提前把它揪出来。

## 六、高频报错定位与内核日志排查

### 6.1 报错先分层再查内核

线上报错五花八门，我习惯用三板斧快速定位。第一步看 `dockerd` 日志确认是不是运行时 hook 挂了；第二步看 `dmesg` 确认是不是内核驱动报错或 GPU **Xid** 硬件故障；第三步在 CDI 模式下重新生成并校验设备 spec 文件。

```bash
# 查看守护进程中运行时相关报错
sudo journalctl -u docker --since "30m ago" --no-pager | grep -iE "nvidia|oci|cuda"
# 排查内核驱动与硬件异常码
sudo dmesg -T | grep -iE "NVRM|Xid|nvidia" | tail -n 30
# 生成并核对设备规范文件
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
nvidia-ctk cdi list
nvidia-container-cli --load-kmods info
```

排查硬件故障时重点记住几个高频 **Xid 错误码**：`Xid 31` 通常是应用越界访问显存导致的 MMU 异常；`Xid 48` 代表双比特不可纠正 ECC 显存错误，该卡基本需要报修；`Xid 79`（GPU has fallen off the bus）说明显卡已经掉线，检查供电、PCIe 插槽或散热，重启节点往往也只是暂缓。

### 6.2 六类经典报错根因与修复速查

下面把我们工单系统里出现频率最高的六条报错整理出来，下次看到直接对表动手。

| 典型报错关键字 | 所在层级 | 核心根因 | 直接修复动作 |
| --- | --- | --- | --- |
| `could not select device driver ""` | Docker 运行时 | 未装 toolkit 或装完未重启 `dockerd` | 安装工具包，执行 `nvidia-ctk runtime configure` 并重启 |
| `Driver/library version mismatch` | 内核/驱动 | 自动更新升级了驱动包但未重启节点 | 核对 `/proc/driver/nvidia/version`，重启并 `apt-mark hold` |
| `CUDA driver version is insufficient` | 版本对齐 | 容器 CUDA 版本高于宿主机驱动上限 | 降级基础镜像 CUDA 标签或升级宿主机驱动 |
| `libnvidia-encode.so not found` | 权限能力 | 缺少 `video` 驱动能力挂载 | 设置 `NVIDIA_DRIVER_CAPABILITIES=compute,utility,video` |
| `Bus error` in DataLoader/NCCL | 容器 IPC | 默认 `/dev/shm` 仅 64MB 被多进程写爆 | 增加 `shm_size: "16g"` 或设 `ipc: host` |
| `Failed to allocate shared memory` / Hook 报错 | cgroup/系统 | `systemd` 重载或 `no-cgroups` 配置错配 | 检查 `config.toml`、`daemon.json` 与 `systemctl daemon-reload` |

排查 hook 失败还有一个屡试不爽的技巧：遇到 `unknown error` 时，直接把 `/etc/nvidia-container-runtime/config.toml` 里的 `debug` 路径放开，复现一次后打开日志就能看到到底是哪一条 `ldconfig` 或 `mount` 调用返回了非零退出码。排完故障记得把 `debug` 注释掉并清空日志。

## 七、六个高频坑与生产治理建议

回顾 140 多台节点的容器化迁移历程，有六个坑几乎每个团队都会踩一遍，提前规避能省下大量熬夜救火的时间。

| 编号 | 高频坑点 | 线上真实代价 | 生产治理建议 |
| --- | --- | --- | --- |
| 1 | 系统自动更新偷偷升级驱动 | 某次夜间重启后一半节点驱动失配，扩容失败 | 节点交付时立即锁定 `nvidia-*` 与内核包版本 |
| 2 | 忽略默认 64MB `/dev/shm` | 多进程训练/推理跑几分钟随机 `Bus error` 崩退出 | 写进编排模板默认值，`shm_size` 至少给 `8g`～`16g` |
| 3 | 生产镜像直接用 `devel` | 镜像 12GB+，弹性扩容拉取耗时超 8 分钟 | 多阶段构建，运行时切回 `runtime` 或 `base` |
| 4 | `--gpus device=0,1` 漏引号或混用卡号 | 两个容器同时挤占 `0` 号卡引发双双 OOM | 严格使用 Compose `device_ids` 或 CDI 按 UUID 分配 |
| 5 | 误给容器传 `privileged: true` | 容器权限过大，甚至误触发宿主机重置或越权访问 | 禁止特权模式，按最小能力集传 `compute,utility` |
| 6 | 只测 `nvidia-smi` 不测真实算子 | 故障卡/错配库瞒过探活，上线后直接吐 `NaN` | 启动前强制执行 PyTorch 矩阵乘与 `isfinite` 冒烟 |

特别想强调第 5 个坑：很多教程为了图省事让你直接加 `--privileged`，在生产多租户环境里这是极其危险的坏习惯。正常通过 `nvidia-container-toolkit` 或 CDI 挂载后，普通非特权容器也能跑满 GPU 算力，完全没有必要开放宿主机特权。

## 八、上线前检查清单与巡检基线

### 8.1 显存与温度监控告警

GPU 容器不像普通 CPU 服务那样“挂了再拉”就能完全覆盖风险，显存泄漏、温度降频和 ECC 错误往往在容器彻底崩溃前几小时就有征兆。我们每台宿主机都部署了 `nvidia/dcgm-exporter` 容器，把关键硬件指标送进 Prometheus。

```yaml
groups:
  - name: gpu-node-alerts
    rules:
      - alert: GpuMemFull
        expr: DCGM_FI_DEV_FB_USED/(DCGM_FI_DEV_FB_USED+DCGM_FI_DEV_FB_FREE) > 0.95
        for: 5m
        labels: { severity: warning }
        annotations: { summary: "显存超 95%" }
      - alert: GpuTempHigh
        expr: DCGM_FI_DEV_GPU_TEMP > 83
        for: 3m
        labels: { severity: critical }
        annotations: { summary: "温度超 83℃" }
      - alert: GpuXidErr
        expr: increase(DCGM_FI_DEV_XID_ERRORS[5m]) > 0
        for: 10s
        labels: { severity: critical }
        annotations: { summary: "检测 Xid 错误" }
```

监控之外，建议每天凌晨对空闲或低负载节点跑一次 `nvidia-smi --query-gpu=index,ecc.errors.uncorrected.volatile.total --format=csv,noheader`，发现未纠正错误计数递增的卡提前摘除送修。

从长期运维看，显卡集群最怕同批次节点的环境漂移。把驱动版本、工具包配置、共享内存默认值和镜像标签纳入基线巡检，每次发版前做一次只读比对，就能把带病节点挡在线上流量之外。

同时建议把模型权重目录统一挂到只读高速卷而非容器可写层，避免重启重复下载大模型文件；并为值班同学沉淀“先摘流、再存日志、后对比基线”的应急顺序，减少盲目重装驱动带来的次生事故。

内核补丁维护窗口结束后，务必做一次受控重启回归，确认开机自动加载的内核模块版本与用户态库完全一致，并随机抽检一张显卡跑完矩阵乘冒烟脚本。把这一步固化成变更闭环，能有效避免“补丁打完几个月没事，一次断电重启后集群半数节点失效”的隐蔽炸弹。

另外在多租户或混跑集群里，建议每两周自动清理一次长期未使用的构建缓存与历史大镜像标签，同时限制日志总占用，防止磁盘写满间接拖垮容器启动和监控采集，让算力节点长期处于干净、可预测、可回滚的运行状态。

从这轮迁移复盘看，只要提前锁稳版本、留足共享内存、瘦身运行镜像、跑通算子冒烟并接好监控告警，绝大多数透传故障都能在上线前被拦住。

### 8.2 上线前检查清单

每批新 GPU 节点上线或变更 Docker/驱动版本前，按下面清单逐项验收。把这 10 项做成自动化 Ansible 检查脚本，能挡住 95% 以上的低级环境事故。

| 检查维度 | 检查项说明 | 通过标准 | 状态 |
| --- | --- | --- | --- |
| 驱动锁定 | 内核与 `nvidia-driver` 是否禁用自动升级 | `apt-mark showhold` 已包含相关包 | [ ] |
| 版本对齐 | 宿主机 `nvidia-smi` CUDA 上限 ≥ 镜像 CUDA | 无 Forward Compat 强撑依赖 | [ ] |
| 运行时注册 | `daemon.json` 已注册 `nvidia` 且重启生效 | `docker info` 可见 `nvidia` runtime | [ ] |
| 日志轮转 | `json-file` 日志是否配置 `max-size` / `max-file` | 单容器 ≤ 300MB | [ ] |
| 设备隔离 | 多卡容器是否按 `device_ids` 或 UUID 隔离 | 禁止误抢 `0` 号卡，禁 `privileged` | [ ] |
| 能力最小集 | `NVIDIA_DRIVER_CAPABILITIES` 是否按需声明 | 计算服务仅开 `compute,utility` | [ ] |
| 共享内存 | `shm_size` 或 `ipc` 是否满足多进程通信 | 多进程服务 ≥ `8g`～`16g` | [ ] |
| 镜像体积 | 生产最终阶段是否避开 `devel` | 无冗余编译器与缓存 | [ ] |
| 算子冒烟 | 容器内是否通过 `torch` 矩阵乘与 `isfinite` 校验 | 全卡返回正常且无 `NaN` | [ ] |
| 监控告警 | DCGM Exporter 与 Xid/温度/显存告警是否就绪 | Prometheus 可正常采集指标 | [ ] |

把 GPU 透传拆解成“驱动与内核对齐—运行时与 CDI 注入—镜像与编排边界—日志与硬件监控”四层之后，排障就不再靠玄学重启。先用只读命令定层，再把踩过的坑固化成节点基线模板，你的容器化 AI 集群才能越扩越省心。
