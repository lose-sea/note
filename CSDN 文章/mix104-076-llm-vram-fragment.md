# 大模型推理显存碎片排查实战：OOM 根因与 PyTorch 分配器调参

> 早上九点半，我们的 70B 量化推理节点在流量早高峰突然连续 OOM 崩溃，最让人抓狂的是报错原文写着：`Tried to allocate 384.00 MiB. GPU 0 has a total capacity of 79.15 GiB of which 12.40 GiB is free. Of the allocated memory 62.10 GiB is allocated by PyTorch, and 11.82 GiB is reserved by PyTorch but unallocated.`
> 卡上明明还躺着十二个 G 的空闲显存，却连 384 MB 都拿不出来！
> 这篇文章复盘我们排查显存碎片的完整链路，从取证工具、分配器底层原理到参数实测调优，每一项结论都附带真实压测数字。

## 一、看似还有空余却依然报显存溢出

做大模型部署的同学，多半都在凌晨或早高峰见过这种「幽灵 OOM」。

直觉里显存像一桶水，只要剩余量大于需求就能装下；但在 GPU 和 PyTorch 缓存分配器眼里，显存是一整排连起来的停车位。

哪怕空位加起来有十二辆车那么大，只要没有连续挨着的两格，一辆加长大巴依然停不进去。

### 1.1 一次诡异的凌晨溢出故障

我们线上这套双卡 A100-80G 服务跑的是混合流量：短对话（200～600 token）占八成，长文档摘要（6k～16k token）占两成。

刚上线时表现很稳，监控显示 `nvidia-smi` 显存使用率常年停在 82% 左右。但每隔 4～6 小时，只要连着进来三四条长文档请求，容器就会直接触发 OOM 退出。

重启后又能扛五个小时，非常像内存泄漏。可我们盯了 `allocated` 曲线一整天，发现请求结束后数值稳稳回落，根本没有单调上涨的趋势。

真正出问题的是另一条被大家忽略的指标：`reserved - allocated`，它在三次长请求间隙悄悄涨到了 12 GB。

### 1.2 已分配与已预留的关键差值

排查显存问题前，必须先分清四个最常混淆的口径，不然看着 `nvidia-smi` 越查越迷糊。

| 指标名称 | 采集来源 | 物理含义 | 偏高时的典型信号 |
| :--- | :--- | :--- | :--- |
| `nvidia-smi used` | NVML 驱动 | 整张卡被所有进程占用的显存总和 | 含 CUDA 上下文与未归还缓存，无法区分碎片 |
| `memory_allocated` | PyTorch | 当前活跃张量真实占用的字节数 | 持续单调上涨才是真张量泄漏 |
| `memory_reserved` | PyTorch | 分配器已向 CUDA 申请的池子总量 | 与 `allocated` 差值巨大，高度疑似碎片 |
| `inactive_split_bytes` | PyTorch 统计 | 被切碎且暂时无法合并归还的空闲块 | 大于数 GB 时，大张量随时可能 OOM |

很多人看到 `OOM` 的第一反应是缩减 `batch_size` 或加卡，其实如果 `reserved - allocated` 已经冲过 8 GB，光靠盲目加显存只是把崩溃周期从 5 小时延长到 11 小时。

## 二、推理显存构成与碎片产生的根因

要精准切中病灶，得先摸清大模型推理时显存到底被哪几块吃掉，以及 PyTorch 的 `CachingAllocator` 是怎么在变长请求里把好好的大块显存切碎的。

```mermaid
flowchart TD
    A["CUDA 驱动层 (cudaMalloc 2MB/20MB 大段)"] --> B["PyTorch CachingAllocator 内存池"]
    B --> C["活跃张量 Active Blocks"]
    B --> D["可复用整块 Free Blocks"]
    B --> E["被切碎隔离 Inactive Split Blocks"]
    F["短请求 (512 tok)"] --> C
    G["长请求 (16k tok)"] --> C
    C -- "短请求先释放" --> E
    E -- "无法跨过中间长请求合并" --> H["连续空洞 < 384 MiB"]
    H --> I["新大张量申请触发 OOM!"]
```

### 2.1 四块显存账本与动态波动

在 80 GB 卡上部署一个 4-bit 或 FP8 的推理实例，显存账本大致分成四块：

- **静态权重与偏置**：大约 42～50 GB，加载完几乎不动，是最省心的一块。
- **CUDA 上下文与算子工作区**：通常占 1.5～3.5 GB（含 cuBLAS / FlashAttention / NCCL 通信缓冲区）。
- **KV Cache 缓存池**：预分配或动态增长，通常是 18～26 GB，决定最大并发数。
- **前向激活值与临时张量**：看似最小，但最容易在变长 prefill 阶段剧烈膨胀和收缩。

前两块稳如磐石，真正把显存池搅成一锅粥的，是第 4 块激活值加上未分页管理时的动态 KV 缓存。

### 2.2 变长请求如何撕裂连续块

PyTorch 默认不直接调 `cudaFree`，因为系统级分配和释放太慢，它会把向驱动拿来的大段显存（Segment，默认 20 MB 或更大）切成小块（Block）反复复用。

当请求 A（短请求 512 token）先申请一块 120 MB 的临时缓冲，紧接着请求 B（长请求 12k token）在旁边申请 600 MB，最后请求 A 先结束释放，那 120 MB 确实变空闲了。

但如果此时另一个请求 C 需要 384 MB，它既塞不进 120 MB 的洞，分配器又因为中间隔着长寿命的请求 B，没法把两边的小洞合并起来。

这种「左一块 120 MB、右一块 240 MB、加起来很多但连不到一起」的空洞，就是典型的**外部显存碎片**。

### 2.3 多流复用与延迟释放放大

还有两个常被忽略的放大器，经常在生产环境悄悄推波助澜：

- **多 CUDA Stream 并发**：如果预处理流或异步拷贝流和计算流混用张量，却没严格记录 `tensor.record_stream(stream)`，分配器不得不延迟回收这些块，导致空闲段长期无法合并。
- **无上限的预填充峰值**：一次突发的 32k prompt 临时撑大 `memory_reserved` 到接近 78 GB，事后哪怕只剩小流量，这些已经被切成碎片的 Segment 也很难完整退还给 CUDA 驱动。

## 三、建立可复现的显存取证工具链

排查碎片最忌讳「猜参数」。在动任何一个环境变量之前，我们先花半小时搭了套轻量取证脚本，把事故现场的每一个 Block 拍成 X 光片。

### 3.1 采集四项指标与碎片率公式

我们在推理服务里加了一个低开销的健康探测接口，每 10 秒读取一次 `torch.cuda.memory_stats()`，重点算出**碎片空洞比**和**分配失败重试次数**。

```python
import torch

def snapshot_vram(device: int = 0) -> dict:
    s = torch.cuda.memory_stats(device)
    alloc = s.get("allocated_bytes.all.current", 0)
    resv = s.get("reserved_bytes.all.current", 0)
    inactive = s.get("inactive_split_bytes.all.current", 0)
    retries = s.get("num_alloc_retries", 0)
    ooms = s.get("num_ooms", 0)
    free_gap = max(resv - alloc, 0)
    frag_ratio = inactive / resv if resv > 0 else 0.0
    return {
        "alloc_gib": round(alloc / 2**30, 2),
        "reserved_gib": round(resv / 2**30, 2),
        "gap_gib": round(free_gap / 2**30, 2),
        "inactive_split_gib": round(inactive / 2**30, 2),
        "frag_ratio": round(frag_ratio, 3),
        "num_alloc_retries": retries,
        "num_ooms": ooms,
    }
```

这里有两个比总显存更有预警价值的黄金指标：`inactive_split_gib` 超过 4 GB 时就要重点关注；`num_alloc_retries` 一旦开始从 0 往上跳，说明分配器已经开始被迫触发同步 `cudaFree` 整理内存了，尾部延迟会立刻变丑。

### 3.2 开启快照记录与时间线还原

光有聚合数字还不够，我们需要知道是**哪一行代码、哪个形状的张量**把大段显存切碎的。

PyTorch 2.x 内置了非常强大的显存历史录制工具，在灰度节点短时间打开（开销约 3%～5% 延迟），抓到一次 OOM 或高碎片峰值后立刻导出 `.pickle`。

```python
import torch

# 仅在排查窗口或单台灰度节点开启，避免长期占用主机内存
torch.cuda.memory._record_memory_history(
    enabled="all",
    context="all",
    stacks="all",
    max_entries=100_000,
)

def dump_on_high_frag(path: str = "/tmp/vram_snap.pickle", thresh_gib: float = 6.0):
    s = torch.cuda.memory_stats()
    inactive_gib = s.get("inactive_split_bytes.all.current", 0) / 2**30
    if inactive_gib >= thresh_gib:
        torch.cuda.memory._dump_snapshot(path)
        torch.cuda.memory._record_memory_history(enabled=None)
        return True
    return False
```

把导出的 `vram_snap.pickle` 拖进官方在线可视化页面 `pytorch.org/memory_viz`（纯浏览器本地解析，不上传内网权重数据），切换成 Active Memory Timeline 视图。

我们当时一眼就抓到了元凶：一条长文档请求的 `logits` 临时张量（形状 `[1, 16384, 128256]`，float32 下足足 8 GB！）卡在池子正中央，周围零零散散留着七八块 200 MB～700 MB 的短请求残片。

### 3.3 离线分析定位罪魁祸首张量

除了看可视化图，也可以在故障机上直接跑一段 Bash 检查当前环境变量、PyTorch/CUDA 版本以及有没有其他隐身进程蹭显存。

```bash
# 1. 检查推理容器内生效的分配器与 CUDA 版本
python3 -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.get_device_capability())"
env | grep -E "PYTORCH_CUDA_ALLOC_CONF|CUDA_VISIBLE_DEVICES|NCCL_"

# 2. 查看整机所有占显存进程及 PID（排查残留僵尸进程）
nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv,noheader

# 3. 检查是否误开了过高的容器共享内存或僵尸子进程
ps -ef | grep -E "python|vllm|tgi" | grep -v grep
```

## 四、PyTorch缓存分配器核心调参实战

抓准根因后，下一步就是用好 `PYTORCH_CUDA_ALLOC_CONF` 这把手术刀。

但提前说一句：**没有放之四海皆准的万能参数**，不同参数解决的是不同形状的碎片，乱抄博客配置有时反而会让吞吐掉一半。

| 参数项 | 典型取值 | 核心作用 | 副作用与代价 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| `expandable_segments` | `True` | 利用虚拟内存按需扩缩物理页，大幅消灭 Segment 间空洞 | 部分老驱动/NCCL/自定义算子不兼容，略增映射开销 | PyTorch ≥2.1 + CUDA ≥11.4 变长推理首选 |
| `max_split_size_mb` | `128` 或 `256` | 禁止把大于该值的空闲大块再切碎给小张量用 | 设太小会浪费大块利用率，导致 `reserved` 偏高 | 存在大量中小张量混杂偶尔大张量 |
| `garbage_collection_threshold` | `0.8` | 显存占用过 80% 时主动回收未引用碎片块 | 触发时可能带来短暂同步卡顿 | 显存水位长期在 75%～90% 边缘震荡 |
| `roundup_power2_divisions` | `16` | 按 2 的幂次分档规整块大小，提高复用命中率 | 单块平均内部浪费略有上升 | 张量长度高度离散的动态 batch |

### 4.1 可扩展显存段的适用场景

如果环境满足 **PyTorch 2.1+ 且驱动支持 CUDA 虚拟内存管理（VMM）**，优先测试 `expandable_segments:True`。

它改变了分配器的底层假设：以前每个 Segment 是固定大小的连续物理块，中间插了个钉子户就没法动；打开 `expandable_segments` 后，分配器先预留一段虚拟地址空间，物理显存页按需映射进去。

```text
[默认固定 Segment 布局 - 碎片割裂]
Seg-A (2GB): [活跃 0.4G][空 0.5G][活跃 0.3G][空 0.8G]
Seg-B (2GB): [活跃 0.6G][空 0.9G][活跃 0.5G]
-> 实际空闲 2.2G, 但最大连续空洞只有 0.9G, 申请 1.2G 直接 OOM!

[expandable_segments:True - 虚拟连续段按需映射]
Virtual Seg: [活跃页][活跃页][活跃页][空页][空页][按需补映射物理页]
-> 碎片块被虚拟地址整合, 新 1.2G 张量直接连续申请成功, gap 骤降至 1.1G!
```

不过线上启用前一定要做完整压测：极少数老版定制算子或特定版本的 NCCL 多卡通信组合在 `expandable_segments:True` 下会报 `CUDA error: invalid argument` 或异常崩溃，遇到就果断回退。

### 4.2 最大分割尺寸的权衡公式

当环境限制开不了 `expandable_segments` 时，`max_split_size_mb` 是最稳妥的替代武器。

它的意思是：**凡是尺寸 ≥ `max_split_size_mb` 的空闲块，哪怕来了个小请求，也绝不把它拆零**。

取值经验不是拍脑袋：

- 设得太大（比如 `1024`），等于没拦住，大块照样被 300 MB 的中间张量切成烂布条。
- 设得太小（比如 `32`），稍微大一点的块都被冻结保护起来，新来的中小张量只能不断向 CUDA 要新段，反而更快耗尽 `reserved`。
- **实用公式**：先统计快照里高频中小临时张量的 P90 大小，再与关键大张量（如一次 `logits` 或大 `prefill` 中间态）对比，取在二者之间，推理场景通常落在 **`128`～`256` MB** 最舒服。

### 4.3 垃圾回收阈值与抖动抑制

`garbage_collection_threshold:0.8` 相当于给分配器装了个「主动保洁闹钟」。

默认情况下，分配器只在彻底申请失败（准备 OOM 前一刻）才慌慌张张全盘回收整理；打开 `0.8` 后，只要显存使用接近 80% 它就会提前把不再引用的块收拢释放。

注意不要贪心设成 `0.5` 或 `0.6`，否则高峰期保洁员天天上岗，P99 推理延迟会出现肉眼可见的周期性尖刺。

我们把最终选定的组合直接固化进部署 YAML 里，避免靠人工启动脚本传参遗漏。

```yaml
# k8s-deployment.yaml (推理容器显存分配器生产配置)
env:
  - name: PYTORCH_CUDA_ALLOC_CONF
    value: "expandable_segments:True,garbage_collection_threshold:0.8,max_split_size_mb:128"
  - name: CUDA_MODULE_LOADING
    value: "LAZY"
  - name: NCCL_CUMEM_ENABLE
    value: "0"
resources:
  limits:
    nvidia.com/gpu: "2"
    memory: "96Gi"
```

这里顺手加了个小彩蛋：`CUDA_MODULE_LOADING=LAZY` 能省掉几百 MB 到 1 GB 以上用不到的算子 kernel 初始化显存，同时把冷启动时间缩短 20% 左右。

## 五、推理框架侧的内存池与批处理优化

只调 PyTorch 分配器属于「治标很强」，想让大模型推理彻底告别碎片焦虑，必须把推理框架本身的动态内存管好。

因为权重静态不动，真正反复拆装的大头其实在 KV Cache 和 prefill 激活值上。

### 5.1 分页缓存与连续批处理协同

传统推理把每个请求的 KV Cache 分配成一块连续大张量，只要用户 `max_tokens` 写得保守一点，一半显存都在空转浪费且极易产生大块空洞。

切到 PagedAttention（如 vLLM / SGLang）后，KV Cache 被切分成固定大小的 Block（通常 16 个 token 一块），所有块尺寸完全一致，**彻底从根源上消灭了 KV 层的外部碎片**。

上线时注意把 `gpu_memory_utilization` 留足缓冲：如果你开了长文本且混跑视觉/插件模型，**不要盲目填 `0.95`**。给非 KV 临时激活值留出 10%～15% 的余量（设为 **`0.85`～`0.88`**），反而比塞到 `0.95` 稳定得多。

### 5.2 预填充分块与长度分桶策略

回到我们前面抓到的真凶：那个一次性吃掉 8 GB 临时缓冲的 16k prompt。

开启 **Chunked Prefill**（例如 `max_num_batched_tokens=2048` 或 `4096`）后，超长 prompt 会被切成若干 2k 片段分批喂进去计算，前向激活值的瞬时峰值直接从 8 GB 腰斩再腰斩到 1.8 GB 以内。

不仅不再撕裂显存池，连带同批次短请求的 Decoding 延迟也被保住了，不再被一条长文档卡住一两秒不出字。

### 5.3 张量预分配与工作区固化

如果你维护的是自研 PyTorch 推理脚本（非 vLLM），可以借用两招「老派但极稳」的工程技巧：

- **启动期预热到最大安全档**：服务正式挂流量前，主动跑 3 条覆盖典型短/中/长长度的 dummy 请求，让 cuBLAS 工作区和分配器段提前铺开，消除早高峰第一波冷启动抖动。
- **避免 `torch.cat` 在循环里拼动态长度**：解码循环里不断 `cat` 会制造一系列长度递增的短命张量，是最典型的「显存碎纸机」；改成预先 `torch.empty` 固定缓冲区并按索引切片写入。

## 六、应急止血与稳态防护的工程手段

就算参数调到最优，线上依然可能遇到恶意超长 prompt 或并发突增。工程体系必须保留「止血开关」和「保护水位线」。

### 6.1 谨慎使用手动清空缓存时机

很多排查帖都会教你「每跑完一个 batch 调一次 `torch.cuda.empty_cache()`」。

**千万别在高频热路径里这么干！** `empty_cache()` 会触发全设备同步并把空闲段归还给驱动，下一个 batch 又得重新慢吞吞地调 `cudaMalloc`，实测吞吐直接掉 18%～35%，P99 翻倍。

真正适合调用它的时机只有两个：一是服务低谷期且 `inactive_split_gib` 持续高于阈值时做一次保洁；二是捕获到异常或准备降级重启前做兜底回收。

### 6.2 准入控制与硬上限保护线

既然知道单卡剩余连续空间跌破某个红线就会 OOM，最体面的方式不是让容器炸掉拖死所有在途请求，而是在网关/调度层提前做柔性准入控制。

```python
import torch

def admit_request(est_tokens: int, soft_gap_gib: float = 4.0) -> tuple[bool, str]:
    s = torch.cuda.memory_stats()
    free_dev, total_dev = torch.cuda.mem_get_info()
    resv = s.get("reserved_bytes.all.current", 0)
    alloc = s.get("allocated_bytes.all.current", 0)
    avail_gib = (free_dev + max(resv - alloc, 0)) / 2**30

    if est_tokens > 12000 and avail_gib < soft_gap_gib + 2.5:
        return False, "busy_long_ctx"
    if avail_gib < 2.0:
        return False, "vram_pressure"
    return True, "ok"
```

配合 HTTP `429` 和优雅重试队列，宁可让一条突发的 16k 超长请求多排 800 毫秒队，也绝不让整台节点崩溃带走正在流式输出的 30 个正常用户。

### 6.3 模型多实例与驱动版本对齐

多卡和多租户环境下还有两个隐蔽细节容易被漏掉：

- 如果一台物理机上跑两个独立小模型进程，最好各自 `CUDA_VISIBLE_DEVICES` 隔离，不要共用同一张卡。共用时两个进程的 `CachingAllocator` 互不沟通，互相把对方的空闲池看成「已占用」，极易误判 OOM。
- 宿主机驱动版本最好和容器镜像里的 CUDA Runtime 保持小版本配套。早期我们在老驱动上硬上 `expandable_segments:True`，直接吃了一次无征兆的 `illegal memory access`。

## 七、调参前后的压测数据与指标验收

所有优化最终都要拉出来遛一遛。我们在测试集群搭了一套 12 小时混合长度长稳压测：80% 短请求（200～600 tok）、15% 中请求（1k～4k tok）、5% 长请求（8k～16k tok），保持持续并发压力不间断。

### 7.1 十二小时长稳压测对比

对比四组配置在完全相同的流量回放脚本下的表现：

| 配置方案 | OOM 次数 (12h) | 碎片峰值 (`inactive`) | `num_alloc_retries` | 平均吞吐 (tok/s) | TTFT P99 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 默认配置（无调参） | **3 次** | 12.6 GiB | 47 | 1,820 | 1,420 ms |
| 仅 `max_split_size_mb:128` | 1 次 | 6.8 GiB | 19 | 1,790 | 1,380 ms |
| 仅 `expandable_segments:True` | 0 次 | 2.1 GiB | 3 | 1,845 | 1,290 ms |
| 组合参数 + Chunked Prefill | **0 次** | **1.3 GiB** | **0** | **1,910** | **940 ms** |

压测结果相当提气：光是把 `expandable_segments:True` 加上，12 小时内的 3 次 OOM 就直接归零，碎片峰值从 12.6 GiB 狠狠压到了 2.1 GiB；再叠加上 Chunked Prefill 削平长文档瞬时波峰后，`num_alloc_retries` 直接变成 **0**，TTFT P99 反倒快了 34%。

### 7.2 吞吐与尾部延迟的代价评估

很多人担心加了分配器限制会不会明显拖慢推理速度。从实测来看：

- 纯 `max_split_size_mb:128` 会损失约 1.6% 的极端吞吐，但在防崩面前完全可以接受。
- 相反，由于消除了分配重试（`num_alloc_retries` 归零）和长 prefill 的瞬时堵塞，全套组合方案的平均吞吐**反而提升了 4.9%**。
- 真正的性能杀手是错误地把 `empty_cache()` 塞进推理循环——我们在对照实验里试过一次，吞吐直接从 1,820 掉到 1,310 tok/s，当场否决。

### 7.3 监控大盘与分级告警配置

调优上线不是一劳永逸，我们在 Prometheus + 告警中心里接了结构化事件日志，重点抓预警苗头而不是等进程死了再发 SMS。

```json
{
  "ts": "2026-12-22T09:14:05.881Z",
  "pod": "llm-70b-prod-02",
  "gpu": 0,
  "event": "vram_pressure_warn",
  "alloc_gib": 63.4,
  "reserved_gib": 68.1,
  "inactive_split_gib": 3.8,
  "num_alloc_retries": 2,
  "active_long_reqs": 3,
  "action": "throttle_long_ctx"
}
```

配合下面两条启动压测前的快速验证命令，可以一键确认容器内参数真正生效且长稳压测全程无重试尖刺：

```bash
# 1. 启动服务前先跑 2 条短/长预热请求，记录基准显存水位
curl -sf http://127.0.0.1:8000/metrics/vram | jq '{alloc_gib, reserved_gib, inactive_split_gib, num_alloc_retries}'

# 2. 持续每 30 秒采样一次日志，压测结束后检查 num_alloc_retries 增量
watch -n 30 "curl -s http://127.0.0.1:8000/metrics/vram | jq -c '{t:now|todate,alloc:.alloc_gib,resv:.reserved_gib,frag:.inactive_split_gib,ret:.num_alloc_retries}'"
```

## 八、六个高频坑与上线前检查清单

最后把我们这一轮显存治理里踩过的六个经典深坑和上线前核对清单整理出来，下次遇到「明明有空显存还报 OOM」直接照着查。

### 8.1 生产踩出来的六个高频坑

| 序号 | 坑点表现 | 真实根因 | 根治方案 |
| :--- | :--- | :--- | :--- |
| 1 | `nvidia-smi` 有余量却报 OOM | 空闲显存被碎片切割，无足够大连续块 | 看 `inactive_split_bytes` 与快照，启 `expandable_segments` |
| 2 | 误判成泄漏狂重启容器 | `allocated` 稳定，真正涨高的是 `reserved` 空洞 | 分离监控四项指标，只有 `allocated` 单调涨才是泄漏 |
| 3 | 热路径调 `empty_cache` 变卡 | 频繁触发全卡同步与 `cudaMalloc` 重申请 | 移出热路径，仅在低谷保洁或异常恢复时触发 |
| 4 | 开 `expandable_segments` 崩溃 | 老版驱动/NCCL/自定义算子不支持 VMM 段 | 先灰度验证兼容性；不兼容则回退 `max_split_size_mb` |
| 5 | `gpu_memory_utilization` 填太满 | 设为 `0.95` 后给激活值与工作区留的余量不足 | 变长场景下调至 `0.85～0.88`，配合 Chunked Prefill |
| 6 | 解码循环里 `torch.cat` 碎显存 | 长度递增的短命张量反复切分缓存池 | 改用预分配缓冲区 + 索引写入，减少临时分配 |

### 8.2 显存调优上线前检查清单

| 维度 | 检查项 | 验收标准 | 状态 |
| :--- | :--- | :--- | :--- |
| 指标采集 | 已上报 `allocated / reserved / inactive_split / retries` | 大盘可独立区分真泄漏与显存碎片 | [ ] |
| 快照能力 | 灰度节点具备按需导出 `.pickle` 快照的能力 | 可在 `memory_viz` 复现定位大张量 | [ ] |
| 分配器参数 | `PYTORCH_CUDA_ALLOC_CONF` 固化进部署 YAML | 容器重启后环境变量确认生效 | [ ] |
| 兼容性 | 已验证 `expandable_segments` 与多卡 NCCL 无异常 | 至少跑通 2h 混合长短流量压测 | [ ] |
| 框架参数 | KV Cache 占比与 `max_num_batched_tokens` 已保守设置 | 单条 16k 请求不触发 `num_alloc_retries` | [ ] |
| 热路径 | 已清理推理主循环内的无意义 `empty_cache()` | 压测 P99 与吞吐无周期性尖刺 | [ ] |
| 准入保护 | 超长请求与高显存水位已接入 `429` 限流保护 | 突发 10 条长请求不引发 Pod 重启 | [ ] |
| 告警分级 | `retries > 0` 和 `inactive_split > 4GB` 已接告警 | 能在 OOM 真正发生前提前 10 分钟预警 | [ ] |

排查显存碎片最关键的 mindset 转变只有一句话：**别把 OOM 当成「总容量不够」，而要当成「空间布局失控」**。先拍快照找真凶，再用分配器参数和 Chunked Prefill 把波峰削平，大多数时候根本不用花钱加卡。
