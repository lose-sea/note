# KV Cache 卸载到内存与 NVMe 实战：多轮对话显存扩容权衡

> 单卡 24GB 跑 32B GQA 模型做多轮客服对话，第 9 轮就触发 OOM，只能强行打断用户会话。
> 如果直接丢掉历史 KV 重算，首 Token 延迟从 0.7 秒飙到 6.9 秒，前两分钟跳出率涨了一倍。
> 我们用“显存—主机内存—NVMe”三级卸载把活跃会话并发从 6 路提到 22 路，但这中间每一步都是算出来的账。

## 一、多轮对话显存告急的真实压测现场

### 1.1 线上长对话 OOM 的症状

去年底我们上线一套内部合同审阅助手，模型选的是 32B 参数、GQA 4 组 KV 头的版本，部署在一张 L4 24GB 推理卡上。最初是单轮问答，后来业务要求支持连续追问和多轮修订意见。

上线一周后，客服群里开始反馈“聊到一半提示服务异常”。我拉出日志一看，OOM 几乎都集中发生在对话第 8 到 11 轮，当时单条会话上下文已累积到 26K 到 34K Token，同时后台还有 5 条并发会话。

按权重和激活粗算，模型本身占去约 17.2GB 显存，剩余不到 6GB 给 KV Cache 和运行时碎片。GQA 32B 每 Token 的 FP16 KV 占用约 128KB，单条 32K 会话就要 4GB，第二条刚进来就顶穿显存。

结果就是 vLLM 抢占式驱逐触发频繁重算，TTFT 从 0.7 秒恶化到 5.8 秒，尾延迟甚至超过 9 秒；再叠加内存碎片，直接抛 OOM 异常终止请求。

事后复盘时我们发现，前端的会话超时提醒也有误导。用户看到“服务繁忙”往往立刻点重发，结果同一条长合同在几秒内重复提交两三次，每次都要重新预填充几万 Token，把本已紧张的显存进一步挤爆。后续我们在网关层做了同会话请求合并，并把重发间隔限制在两秒以上，尖峰流量才真正降下来。

### 1.2 压测指标与定位路径

我没有立刻去买新卡，而是先在单卡环境搭了一套回放压测：用 60 条真实脱敏会话，平均轮数 12 轮，平均输入长度 28K，分别记录 6 路、10 路、16 路并发下的显存水位、TTFT、吞吐和重算率。

压测很快暴露出两个隐藏事实。第一，同一会话相邻轮次共享 92% 以上的前缀，真正新增内容每轮只有 300 到 700 Token；第二，显存占满时，即使开启前缀缓存，命中块也会被立刻挤掉，等于白算。

这给了我明确方向：多轮对话需要的不是全量常驻显存，而是按“活跃度加复用距离”分层放。于是我们从 L2 主机内存卸载一路做到 L3 NVMe 二级卸载。

压测脚本还刻意注入了两类真实噪声：一类是用户突然粘贴整份附件导致单轮输入暴涨，另一类是会话停滞几分钟后再继续追问。前者考验预填充阶段的瞬时显存峰值，后者决定冷热块迁移的触发阈值。只有把这两种节奏都纳入回放，算出来的并发上限才不会在线上打脸。

```mermaid
flowchart TD
    G[GPU HBM L1: 活跃块] -->|水位>85% 溢出| R[锁页主机内存 L2]
    R -->|命中回载 PCIe| G
    R -->|水位>80% 冷块落盘| N[NVMe SSD L3: 块存储]
    N -->|Direct IO 按需回载| R
    G -->|会话结束且超时| E[驱逐释放]
    N -->|容量超限 LRU 淘汰| E
    S[调度器: 按前缀哈希亲和路由] --> G
```

上图是我们最终落地的三级结构：L1 放热块保证毫秒级命中，L2 吸收会话间隙的溢出，L3 承接长尾历史与异步恢复，任何跨层迁移都按固定块大小对齐。

## 二、KV Cache 显存占用精算模型

### 2.1 每 Token KV 显存公式

做容量规划前一定要自己算账，别拍脑袋估。对 decoder-only 模型，每 Token 的 KV 字节数公式为：2 乘以层数乘以 KV 头数乘以头维度乘以单元素字节数。

以 32 层、KV 头 4 组、头维度 128、FP16 两字节为例，每层每 Token 是 2×4×128×2=2048 字节，乘以 32 层正好 64KB？这里容易漏算一个乘 2，B 和 T 的分子项已经包含了，还要核对是否把 KV 头维与模型头维混用。

实际核算结果是每 Token 128KB，32K 上下文即 4GB。如果换成 MHA 32 头，每 Token 直接涨到 512KB，同样 32K 上下文单会话就要 16GB，24GB 显卡连模型权重都放不下，这就是 GQA 和 MQA 普及的根本原因。

代码里我习惯把公式封装成一个计算函数，顺便把块大小按 16 Token 对齐，方便后续与 paged attention 和外部存储接口对接。

```python
def kv_bytes_per_token(num_layers: int, num_kv_heads: int, head_dim: int, dtype_bytes: int = 2) -> int:
    # K 和 V 各占一份，故乘以 2
    return 2 * num_layers * num_kv_heads * head_dim * dtype_bytes

def session_kv_gb(tokens: int, bpt: int) -> float:
    return tokens * bpt / (1024 ** 3)

for name, layers, heads, dim in [
    ("8B-MHA", 32, 32, 128),
    ("32B-GQA4", 64, 4, 128),
    ("70B-GQA8", 80, 8, 128),
    ("72B-MLA", 60, 1, 576),
]:
    bpt = kv_bytes_per_token(layers, heads, dim)
    print(f"{name:10s} {bpt/1024:6.1f} KB/tok, 32K={session_kv_gb(32768, bpt):5.2f} GB")
```

### 2.2 不同模型配置对比

把不同规模模型的 KV 占用列成表后，取舍就直观了。真正决定能塞多少并发会话的，不是参数量本身，而是 KV 头数、层数和上下文长度三者相乘。

| 模型配置 | 精度 | 每 Token KV | 8K 会话 | 32K 会话 | 24GB 卡估算并发 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 8B MHA 32头 | FP16 | 256KB | 2.0GB | 8.0GB | 4 路（留权重后） |
| 8B GQA 8头 | FP16 | 64KB | 0.5GB | 2.0GB | 16 路 |
| 32B GQA 4头 | FP16 | 128KB | 1.0GB | 4.0GB | 6 路（原始） |
| 32B GQA 4头 | FP8 | 64KB | 0.5GB | 2.0GB | 12 路（量化后） |
| 70B GQA 8头 | FP16 | 320KB | 2.5GB | 10.0GB | 2 路（单卡） |

可以看到，把 32B GQA 模型切换到 FP8 KV 缓存后，单条 32K 会话显存减半，但它会带来 0.1% 到 0.4% 的精度波动，合同条款里涉及金额和期限的长依赖问答要专门回归，不能直接无脑开。

还有一个小模型常被忽略的坑：同样是 32B GQA，不同推理框架对滑窗注意力的实现并不一致。若部分层启用了局部窗口，KV 只保存窗口内历史，每 Token 占用会显著低于上面的理论值。做容量规划前要先核对框架日志里实际分配的 block 数，光靠公式外推容易多买一倍内存，或者反过来误判可承载并发。

## 三、卸载到主机内存的传输路径与取舍

### 3.1 PCIe 传输带宽瓶颈

把 KV 放进主机内存最直接，问题是 GPU 访问 CPU 内存要走 PCIe，而且必须先经过 PCIe 拷贝，不是共享显存。L4 在常见服务器插槽里走 PCIe Gen4 x16，理论双向约 32GB/s，实际单向 copy 稳在 18 到 23GB/s。

一条 32K 会话的 4GB KV 完整搬一次要 170 到 220 毫秒。如果你按“每轮都整体搬回搬出”来设计，单轮光搬运就多花 400 毫秒，比重新算还慢，完全得不偿失。

所以内存卸载只能按需搬运：要么只搬整块会话中的冷块，要么把每轮新增的几百 Token 增量写回，绝不能把整段历史 KV 当成一个不可拆分大对象来回倒腾。

我们还试过在 PCIe 链路上做双缓冲重叠拷入与计算，理论上能把搬运藏在 prefill 后面。但多轮对话里每轮新增的 Token 只有几百个，真正耗时的是从 L2 找回前缀块，这部分无法与首次计算完全掩盖，因此最后的优化重点仍落在提高前缀命中率，而不是一味堆拷贝线程。

### 3.2 CPU 内存布局与锁页

刚开始我们用普通 `malloc` 申请 64GB 缓冲池，实测 D2H 带宽只有 4.6GB/s，CPU 占用却飙到 70% 以上。原因很明确：普通页会被操作系统换出，GPU DMA 拷贝时需要驱动逐页固定内存，导致吞吐暴跌。

切到 `cudaHostAlloc` 锁页内存（pinned memory）后，D2H 带宽稳定到 19.8GB/s，H2D 回载稳定到 21.3GB/s。代价是锁页内存不能被 swap，申请 48GB 以上会明显挤压操作系统页缓存，所以我一般把锁页池控制在物理内存的 50% 到 60%。

另外还要注意 NUMA 亲和性。双路服务器上，如果 GPU 挂在 NUMA 0，而锁页内存分配在 NUMA 1，跨 QPI 传输会再掉 15% 到 25% 带宽，绑定进程到本地 NUMA 节点后才恢复正常。

运维层面还要盯紧内存水位。锁页池一开得过大，操作系统剩余可用内存不足，页缓存回收与后台刷盘会互相拉扯，偶发卡顿比带宽不足更难排查。我们在监控里单独加了可用普通内存与 Direct Reclaim 速率两个指标，低于警戒值就自动收缩新的锁页申请，宁可拒绝新会话也不让整机进入抖动状态。

```bash
#!/usr/bin/env bash
set -euo pipefail
# 1. 绑定到 GPU 所属 NUMA 节点（示例按 nvidia-smi topo 结果调整）
numactl --cpunodebind=0 --membind=0 python probe_bw.py
# 2. 快速核对 PCIe 链路速率与宽度
nvidia-smi --query-gpu=name,pcie.link.gen.current,pcie.link.width.current,memory.used --format=csv
# 3. 检查 NVMe Direct IO 队列与 4K 对齐能力
nvme id-ns /dev/nvme0n1 | grep -E "lbaf|awun|awupf"
# 4. fio 随机 64K 读测试（模拟 KV 块回载）
fio --name=kv_read --filename=/data/kv/test.bin --size=8G --rw=randread \
    --bs=64k --iodepth=32 --direct=1 --ioengine=libaio --runtime=30 --time_based
```

下表把三级存储的实际带宽、单次搬运开销和单位容量成本放在一起，方便做预算决策。

| 存储层级 | 单 Token/块容量 | 实测带宽 | 32K 全量回载延迟 | 扩容方式 |
| :--- | :--- | :--- | :--- | :--- |
| GPU HBM L1 | 24GB～80GB | 2～3TB/s | < 0.2 毫秒 | 加卡，成本最高 |
| 锁页主机 RAM L2 | 64GB～512GB | 19～22GB/s | 180～210 毫秒 | 加内存条，性价比高 |
| NVMe SSD L3 | 2TB～8TB | 2.8～3.6GB/s | 1.1～1.4 秒 | 加盘，适合冷会话 |
| 直接重算 | 不占持久空间 | 视算力而定 | 3～7 秒 | 无额外存储 |

## 四、NVMe 二级卸载的吞吐与延迟实测

### 4.1 NVMe 读写延迟与队列深度

当并发升到 18 路、单路 32K 时，L2 内存池也开始接近上限。如果直接淘汰冷会话，用户隔 10 分钟回来追问就得从头重算，体验断崖式下跌。于是我们把 L3 落到 NVMe，将超过 5 分钟无访问的会话块刷到本地盘。

测试用一块数据中心级 PCIe 4.0 NVMe，4K 队列深度 32 时顺序读约 3.4GB/s，64K 块随机读 QD32 约 2.9GB/s。需要特别提醒的是，如果误把队列深度只开到 QD1，随机读带宽会掉到 180MB/s 左右，回载 4GB 要 22 秒。

我们最初把冷块文件按单一会话一个长文件顺序追加，单会话回载看似顺序写更快，但多路并发时所有请求都挤同一文件偏移，锁竞争反而拖垮了整机。改成按块固定大小切分并分散到多个子目录后，压制写盘可以均匀落到不同队列，长尾延迟 P99 从 1.9 秒降到了 1.1 秒左右。

### 4.2 Direct IO 对齐与块大小

KV 块序列化后如果硬塞进页缓存，大文件顺序写会把内存页缓存挤爆，反过来拖慢 L2 锁页分配。所以我强制 KV 存储文件走 `O_DIRECT`，绕开页缓存，由进程自己维护有界内存缓冲池。

块大小对齐到 64KB 或模型原生单块大小，避免出现非对齐读改写放大。我们实测发现 64KB 对齐加 Direct IO，68K 左右的零碎配置耗时会飙升数倍，统一大块切分后 QD32 读吞吐提升了约 47%。

```yaml
kv_offload:
  enabled: true
  block_size_tokens: 16
  tiers:
    l1_gpu:
      high_watermark: 0.85
      low_watermark: 0.72
    l2_host_pinned:
      budget_gb: 48
      high_watermark: 0.80
      low_watermark: 0.65
      copy_engine: async_dma
    l3_nvme:
      mount_path: /data/kv
      budget_gb: 512
      direct_io: true
      align_bytes: 65536
      max_io_depth: 32
      cold_ttl_sec: 300
  scheduler:
    max_prefetch_blocks: 8
    timeout_ms: 2500
    fallback_on_timeout: recompute
```

## 五、多轮对话调度与分层前缀命中的配合

### 5.1 会话亲和与调度策略

卸载之后最大的坑是路由飘移。多副本部署时，如果第 3 轮请求被负载均衡甩到另一张卡，原卡上的 L1/L2 KV 全部作废，退回 L3 甚至重算。我们改成按会话前缀哈希加 `session_id` 做一致性路由。

同时要考虑热点倾斜：一个超大长会话如果长期霸占某张卡，其他会话排队时间会拉长。调度器对单卡 CPU 卸载队列深度设上限，超过 10 个待回载请求就路由到空闲副本，再通过 L2 共享只读前缀缓存兜底。

会话亲和带来的状态驻留也要求副本具备优雅下线能力。遇到版本升级或机器维护时，如果直接杀掉推理进程，所有亲和到该副本的活跃会话都会立即触发全量重算。我们的做法是先停止新请求路由，把已有会话的 KV 块分批刷回 L2 或 L3，再由新副本按哈希接续读取，滚动发布期间首 Token 延迟波动控制在了两成以内。

### 5.2 前缀缓存命中率优化

前缀命中率决定了卸载到底省不省钱。我们把系统提示词、工具定义和合同模板这类固定前缀放在所有会话最前面，利用 radix tree 按块共享，实测这部分能吃掉 34% 左右的重复 KV。

动态追加的对话内容则按 16 Token 块对齐切分并做滚动哈希，只有完整命中块才直接复用，尾部未满块保留重算。下表对比了三种调度策略在 16 路并发下的表现。

| 调度策略 | 前缀命中率 | 平均 TTFT | 显存水位 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| 轮询无亲和 | 41% | 2.8 秒 | 82% | 不推荐多轮 |
| 会话 ID 哈希亲和 | 79% | 1.1 秒 | 74% | 常规多轮对话 |
| 前缀哈希加块对齐 | 88% | 0.86 秒 | 71% | 高复用模板场景 |

```python
import hashlib

def block_hashes(parent: list[str], toks: list[int], bs: int = 16) -> list[str]:
    """按块生成链式前缀哈希。"""
    prev = parent[-1] if parent else "ROOT"
    out = list(parent)
    for i in range(len(toks) // bs):
        chunk = toks[i * bs:(i + 1) * bs]
        raw = prev.encode() + b":" + b",".join(str(t).encode() for t in chunk)
        prev = hashlib.blake2b(raw, digest_size=8).hexdigest()
        out.append(prev)
    return out

def route_key(req) -> tuple[str, int]:
    ph = req.prefix_hashes[-1] if req.prefix_hashes else "EMPTY"
    bucket = int(hashlib.md5(ph.encode()).hexdigest()[:8], 16) % req.num_replicas
    return f"replica-{bucket}", bucket
```

## 六、分层存储编排与回收淘汰策略

### 6.1 冷热分层与水位迁移

很多系统写了一个“满了就淘汰最老的”策略就上线，结果 L1 和 L2 频繁抖动，大块 KV 像波浪一样来回搬运。我的做法是双水位滞回：L1 超过 85% 开始向 L2 异步驱逐，降到 72% 停止；L2 超过 80% 刷到 L3，降到 65% 停止。

异步拷贝使用独立 CUDA stream，和当前推理计算重叠执行。只要回载延迟不卡住 decode 步，吞吐就保得住。实测在 14 路并发下，异步卸载只增加 6% 到 9% 的端到端耗时，却多撑住了近 3 倍会话量。

滞回水位的上下沿不能靠感觉拍脑袋，差得太小导致频繁搬进搬出，差得太大又会让单次批量驱逐拉高瞬时延迟。我们按块大小反推滞回区间：每次迁移只释放约一成容量、同时保留足够吸收当前批次 decode 的余量，实际运行中卸载任务很少同时出现十条以上的突刺。

### 6.2 LRU 与最久未用淘汰

淘汰顺序不能只看最后访问时间，还要加权原始成本。一个 64K 长会话即使 4 分钟没碰，重算代价也远高于短会话。我给优先级设了公式：保留分等于最近访问衰减因子乘以会话 Token 长度再乘以共享前缀倍数。

这个细节直接影响长尾体验。曾经只做纯 LRU，共享大模板前缀的短会话把长合同会话挤出显存，导致重算率周环比上升 18%。加入长度与共享度权重后，L3 回载占比从 11% 降到 4.6%。

```python
from collections import OrderedDict

class TieredKVPolicy:
    def __init__(self, gpu_cap: int, host_cap: int, high=0.8, low=0.65):
        self.caps, self.high, self.low = {"gpu": gpu_cap, "host": host_cap}, high, low
        self.used, self.blocks = {"gpu": 0, "host": 0}, OrderedDict()

    def touch(self, key: str, size: int, tokens: int, shared: bool):
        self.blocks[key] = (size, tokens * (1.6 if shared else 1.0))
        self.blocks.move_to_end(key)

    def victims(self, tier: str, target: float):
        freed, picked = self.used[tier] - int(self.caps[tier] * target), []
        for k, (size, _) in self.blocks.items():
            if freed <= 0:
                break
            picked.append(k)
            freed -= size
        return picked
```

## 七、前缀复用与端到端延迟优化

### 7.1 KV 量化与显存压缩

卸载能扩容，量化能直接从源头减半体积。FP8 KV 在 32B GQA 模型上把每 Token 从 128KB 压到 64KB，L1 能多放一倍活跃会话，PCIe 和 NVMe 搬运量也随之减半。

需要警惕的是量化粒度。per-tensor 量化实现简单但压缩后长文档摘要质量掉得明显；per-head 或 per-channel 量化在延迟增加不到 4% 的情况下把精度损失压到可接受区间，业务回归通过率反而更高。

### 7.2 端到端 TTFT 收益核算

我们最终没有追求极致的卸载深度，而是用一张预算表把延迟拆开：L1 命中占 0.12 秒，L2 回载 16 块 128KB 数据占 0.21 秒，L3 回载 4MB 占 0.62 秒，加上 prefill 和调度约 0.8 秒，总计落在 1.2 秒到 1.9 秒之间。

在 60 条真实会话的压测里，不开卸载 6 路并发已经 OOM；只开 L2 内存卸载稳定 14 路，TTFT 中位数 1.08 秒；L2 加 L3 NVMe 稳定 22 路，TTFT 中位数升到 1.34 秒，但会话完成率从 71% 提到 98.4%。

这套数字并非所有业务都值得照抄。如果应用本身以单轮长文摘要为主，会话复用率很低，把历史 KV 卸载到 NVMe 反而带来不必要的写放大，直接做请求级批处理或分段重算更划算。只有在单会话多轮追问占比高、且前缀重叠明显的客服与审阅场景里，卸载架构才能收回它增加的搬运成本。

| 卸载组合 | 稳定并发 | TTFT P50 | TTFT P95 | 重算率 | 成本增幅 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 不卸载（仅显存） | 6 路 | 0.71 秒 | 1.42 秒 | 19.5% | 基准 |
| 仅 L2 内存卸载 | 14 路 | 1.08 秒 | 2.15 秒 | 6.8% | +8% |
| L2 + L3 NVMe | 22 路 | 1.34 秒 | 2.96 秒 | 4.6% | +14% |
| L2 + L3 + FP8 KV | 30 路 | 1.21 秒 | 2.48 秒 | 3.9% | +19% |

```json
{
  "benchmark_id": "kv-offload-2026-q1",
  "gpu": "NVIDIA L4 24GB",
  "model": "32B-GQA4-FP16",
  "workload": {"sessions": 60, "avg_rounds": 12, "avg_prompt_tokens": 28600},
  "results": {
    "no_offload": {"concurrency": 6, "ttft_p50_ms": 710, "ttft_p95_ms": 1420, "recompute_rate": 0.195},
    "l2_host": {"concurrency": 14, "ttft_p50_ms": 1080, "ttft_p95_ms": 2150, "recompute_rate": 0.068},
    "l2_l3_nvme": {"concurrency": 22, "ttft_p50_ms": 1340, "ttft_p95_ms": 2960, "recompute_rate": 0.046}
  },
  "acceptance": {"max_ttft_p95_ms": 3200, "min_concurrency": 20}
}
```

光有压测 JSON 不够，线上还要持续记录每次回载来源、耗时和是否超时降级，否则过两周流量变了根本不知道瓶颈在哪一层。

```sql
CREATE TABLE kv_offload_metrics (
    ts BIGINT NOT NULL,
    replica_id VARCHAR(32) NOT NULL,
    session_id VARCHAR(48) NOT NULL,
    source_tier VARCHAR(8) NOT NULL,
    loaded_mb NUMERIC(8,2) NOT NULL,
    load_ms INT NOT NULL,
    fell_back_recompute BOOLEAN DEFAULT FALSE,
    l1_hit_ratio NUMERIC(5,4)
);

SELECT source_tier,
       COUNT(*) AS loads,
       ROUND(AVG(load_ms), 1) AS avg_ms,
       ROUND(SUM(CASE WHEN fell_back_recompute THEN 1.0 ELSE 0.0 END) / COUNT(*), 4) AS fallback_rate
FROM kv_offload_metrics
WHERE ts >= EXTRACT(EPOCH FROM NOW() - INTERVAL '24 hours')
GROUP BY source_tier
ORDER BY avg_ms DESC;
```

```text
端到端延迟预算（预算上限 2,000ms）
------------------------------------------
调度与哈希查找         80 ms   [实际 65]
L3 NVMe -> L2 回载    480 ms   [实际 420]
L2 -> L1 PCIe 搬运    210 ms   [实际 185]
Prefill 增量计算      720 ms   [实际 690]
Decode 首步与采样     160 ms   [实际 145]
安全余量              350 ms
```

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频排坑清单

这套架构跑了两个季度，踩坑记录里出现频率最高的永远是下面六个问题，尤其在第 3 条和第 4 条上返工最多。

| 序号 | 高频坑 | 典型现象 | 根因与处置 |
| :--- | :--- | :--- | :--- |
| 1 | 普通 malloc 当卸载池 | D2H 带宽掉到 4～5GB/s | 改用锁页内存并限制不超过物理内存 60% |
| 2 | 整段会话整体搬回显存 | 每轮多花 400 毫秒搬运 | 按 16 Token 块对齐增量搬运，禁止大对象整包拉回 |
| 3 | 多副本无会话亲和 | L1 命中率不足 45% | 前缀哈希一致性路由加热点副本溢出限流 |
| 4 | NVMe 未开 Direct IO 或 QD 太小 | 32K 回载耗时超 20 秒 | O_DIRECT 绕页缓存，队列深度拉到 32 配合 64K 对齐 |
| 5 | 卸载与回载同步阻塞计算流 | Decode 期间毛刺抖动明显 | 独立 CUDA stream 重叠拷贝，超时 2.5 秒降级重算 |
| 6 | 只监控显存不看降级率 | 表面不 OOM，实际全是重算 | 建指标表跟踪分层回载耗时与重算占比 |

### 8.2 上线前检查项与验收

每次扩卡、改模型或切换 KV 精度，我都会按这份清单跑一轮验证，全部达标才把流量切过去。

| 检查类别 | 检查项 | 验收阈值 | 验证方式 |
| :--- | :--- | :--- | :--- |
| 容量核算 | 单会话 KV 体积与并发预算 | 24GB 卡支持≥20 路 28K 会话 | 公式脚本预算核对 |
| 主机内存 | 锁页内存带宽与 NUMA 绑定 | D2H≥18GB/s 且本地访问 | numa 绑定加带宽探针 |
| NVMe 存储 | Direct IO 与队列深度 | 64K 随机读 QD32≥2.5GB/s | fio 基准测试 |
| 路由命中 | 前缀缓存命中率 | 生产会话≥75% | 调度指标按小时聚合 |
| 故障降级 | 回载超时降级为重算 | 超时阈值 2.5 秒必触发 | 注入慢盘与断盘演练 |
| 精度回归 | FP8 KV 业务评测通过率 | 较 FP16 下降≤0.5% | 合同抽取与长依赖集评测 |
| 尾延迟 | 32 路压力下 TTFT P95 | ≤3.2 秒无 OOM | 真实脱敏会话全量回放 |

回头看，KV 卸载不是把显存换成内存或硬盘就完事，而是一笔带宽、延迟、精度和并发之间的账。只要把块对齐、异步拷贝、会话亲和和超时降级这四个底座打牢，单张 24GB 卡也能把多轮对话的承载能力稳稳翻上三倍。
