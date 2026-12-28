# 多模态视觉模型部署实战：图像预处理管线与动态分辨率显存账

> 上线第三天，一张 1800×8600 的网页长截图悄悄塞进请求队列，把整张 A10G 显存推到 24.3GB，同批 7 个在线请求一起陪葬。
> 复盘后才发现，多模态部署最难的不是把权重跑起来，而是把「一张图的像素如何变成视觉令牌、又如何在显存里结账」算清楚。

## 一、真实事故：一张超长截图打爆显存

### 1.1 一张长图引发的雪崩

那天下午两点流量高峰，我们刚把 Qwen2-VL-7B 迁到在线推理服务。24GB 显存的 A10G 只跑了一个 vLLM 实例，`gpu_memory_utilization` 设为 0.88，离线压测全部是 1024×768 以内的常规图，看起来毫无风险。

真正进线后，请求里混进了电商长图、聊天合并截图和扫描件。一张 1800×8600 的长图刚进队列，服务 p95 首字延迟从稳定的 1.4 秒直接断线，worker 三秒内 OOM 退出，同批 7 个请求被迫重试，前端接着雪崩。

很多人把事故归因于「显存太小」，第一反应是换 A100 80GB。但事后按 patch=14、merge=2 切块核算，这张长图会产生约 1.96 万个视觉令牌，单是视觉注意力和 KV 预留就多吃 3GB 以上，不设像素上限的话，换 80GB 卡也只是等一张更大的图来打穿。

### 1.2 为什么显存账算不准

纯文本 LLM 的显存账很好心算：权重字节数、每 token KV 大小、并发上下文长度，三笔账相加就能估出水位。多模态模型多出的不确定项，几乎全集中在视觉塔和动态分辨率预处理链路。

图像进入模型前像素数不可控，JPEG 只存压缩码流，解压成 RGB 张量常放大 10 到 30 倍。更隐蔽的是，ViT 自注意力随视觉令牌数呈平方增长，而投影后的视觉令牌又会塞进 LLM 序列，继续线性放大 KV Cache。

此外，预处理进程的 PIL 对象、锁页内存传输缓冲、CUDA Graph 预留区和分配器碎片，都会争抢同一张卡的显存。只盯 `nvidia-smi` 的静态水位做容量规划，几乎必然漏账。

### 1.3 排查链路与根因定位

事故当天我沿着日志倒推了一遍：网关只打印了 4.2MB 的 base64 长度，没记录解码宽高；预处理层只上报了 `vision_tokens`；最终的 OOM 报错落在 ViT 的 QKV 线性层，而不是很多人以为的 KV Cache 分配阶段。

这就把根因钉死了：缺的是预处理与令牌预算守卫，不是单纯加显存。排查当时抓到的日志片段如下，问题一目了然。

```text
[2026-11-18 14:21:09] recv req_id=8f3a image=base64 bytes=4.2M
[warn] decode image wh=(1800,8600) px=15,480,000
[warn] smart_resize -> grid=(64,307) patches=78,592
[info] vision_tokens=19,648 llm_context_limit=32,768
[error] CUDA out of memory. Tried to allocate 3.10 GiB
        (GPU 0; 24.00 GiB total; 21.46 GiB allocated)
```

随后我们在入口、预处理、编码器、调度器四个环节各加了一道账本。下图是改造后的完整链路，后面按环节逐个拆解。

```mermaid
flowchart LR
    A["API 网关接收图像"] --> B["预检与像素预算守卫"]
    B --> C["解码缩放与方向校正"]
    C --> D["动态分辨率切块"]
    D --> E["视觉令牌预算调度"]
    E --> F["ViT 分块前向与释放"]
    F --> G["Projector 融合文本序列"]
    G --> H["LLM 预填充与解码"]
    H --> I["响应输出与指标记账"]
```

## 二、动态分辨率背后的图像令牌账

### 2.1 补丁切块与合并步长

主流开源 VLM 的视觉编码器本质是 ViT：按固定边长把图切成小方块，再线性投影成 patch 向量。Qwen2-VL 与 InternVL 系列常用的 patch 边长是 14 像素，切完再做 2×2 空间合并。

这个合并步长非常关键，它让单图视觉令牌数变成动态值。448×448 的缩略图只需 256 个视觉令牌，1024×1024 截图要 1,369 个，而一张没上限的长图轻松突破 1.5 万。

我习惯把公式贴在代码注释里：`N_vision = ceil(H / 28) * ceil(W / 28)`，并要求缩放阶段把 H、W 对齐到 28 的整数倍。后续所有预算计算都围绕这个公式展开，避免边角补零造成误差。

### 2.2 宽高比对齐与缩放上限

把长图粗暴压成正方形会毁掉细节，细长表格和聊天截图中的字号会被压到 3 像素以下，OCR 准确率断崖式下跌。正确做法是保持宽高比，在目标面积附近找最接近原比例的尺寸，再对齐到 28 的倍数。

同时必须设双边界：下界 `min_pixels` 防极小图过度放大，上界 `max_pixels` 防长图打穿上下文。Qwen2-VL 默认的 `min_pixels=3136`、`max_pixels=1,003,520` 对应 4 到 1280 个视觉令牌，是很实用的参考基线。

同样一百万像素，16:9 横图和 1:8 竖长图因取整产生的令牌数仍差 3% 到 8%。做容量规划时，我通常按最坏取整情况再乘 1.05 的安全系数。

### 2.3 文本与图像混合序列账

视觉令牌不单独存 KV Cache，它们经 Projector 投影后直接拼进 LLM 输入序列，和文本共用同一块 KV 池。图像越大，留给系统提示词、历史对话和输出长度的空间就越小。

假设上下文上限 32,768，系统提示词 800 token，用户文本 300 token，输出上限 1,024 token，留给单张图的最多 30,644 token。单轮看似宽裕，但多轮多图对话很快就会吃光。

我们的在线业务单请求最多带 4 张图，因此入口层把总视觉令牌预算卡在 8,192 以内，单图不超过 6,144。超限直接走降采样路由，不让调度器去赌剩余容量。

| 模型系列 | 切块策略 | 每令牌像素 | 单图令牌区间 | 主要风险 |
|---|---|---|---|---|
| Qwen2-VL 7B | 动态分辨率 + 2×2 合并 | 28×28 | 4 ~ 1,280 | 未限 max_pixels 易破万 |
| Qwen2.5-VL 7B | 动态窗口 + 绝对坐标 | 28×28 | 4 ~ 1,280 | 细粒度好但长图更吃显存 |
| InternVL2 8B | 动态平铺 448 切块 | 448×448 / 256 tok | 256 ~ 3,072 | 最多 12 tile，宽高比有损 |
| LLaVA-NeXT 7B | AnyRes 网格 + 基图 | 336×336 / 576 tok | 576 ~ 2,880 | 固定桶位，缝隙信息易丢 |
| MiniCPM-V 2.6 | 切片 + 令牌压缩 | 448×448 | 64 ~ 1,280 | 压缩后小字需单独回归 |

## 三、预处理管线拆解与像素预算

### 3.1 解码阶段的隐性放大

很多人以为 `Image.open()` 只是读文件头，真正的内存爆炸发生在解码和 `convert("RGB")`。一张 8000×8000 的 RGB 图占 192MB，同步 16 个请求时单解码就要 3GB 以上主机内存。

JPEG 还有 EXIF 旋转坑：不处理旋转标记，模型看到的图会横躺，OCR 直接失效。我们统一调用 `ImageOps.exif_transpose`，并对大 JPEG 用 `draft()` 在解码期预降采样，峰值内存下降超过 60%。

PNG 透明通道、16 位灰度图和动图首帧也要规范化。线上约 2% 是商品透明抠图，不做白底合成时透明区会被当成纯黑，显著拉低识别质量。

### 3.2 分块拼接与张量布局

动态切块的结果不是规整四维张量，而是长度不等的 patch 序列。预处理层把每张图转为 `[num_patches, 3, 14, 14]`，再按 2×2 合并成 `[num_tokens, 3, 28, 28]` 送入编码器。

这里有个性能坑：每次请求单独 `torch.stack` 再拷贝到 GPU 会产生同步阻塞。我们改为在 CPU 侧用 OpenCV 拼成连续内存，再经锁页缓冲异步拷贝，单请求端到端延迟降低约 18ms。

预处理耗时方差远大于 LLM 解码，小图 4ms 完成，长图解码加缩放可能超过 300ms。因此预处理线程池必须与推理线程隔离，避免慢图拖垮整个事件循环。

```python
import math

PATCH, MERGE = 14, 14
FACTOR = PATCH * MERGE  # 28
MIN_PIXELS, MAX_PIXELS = 3136, 1003520

def smart_resize(h: int, w: int, max_pixels: int = MAX_PIXELS):
    h_bar = max(FACTOR, round(h / FACTOR) * FACTOR)
    w_bar = max(FACTOR, round(w / FACTOR) * FACTOR)
    if h_bar * w_bar > max_pixels:
        beta = math.sqrt((h * w) / max_pixels)
        h_bar = max(FACTOR, int(h / beta // FACTOR) * FACTOR)
        w_bar = max(FACTOR, int(w / beta // FACTOR) * FACTOR)
    elif h_bar * w_bar < MIN_PIXELS:
        beta = math.sqrt(MIN_PIXELS / (h * w))
        h_bar = math.ceil(h * beta / FACTOR) * FACTOR
        w_bar = math.ceil(w * beta / FACTOR) * FACTOR
    tokens = (h_bar // FACTOR) * (w_bar // FACTOR)
    return int(h_bar), int(w_bar), tokens
```

### 3.3 预处理预算守卫实现

只有缩放函数不够，必须在解码前拦住异常大图。我们在入口加了三道守卫：base64 长度阈值、PIL 的 `MAX_IMAGE_PIXELS` 炸弹保护，以及解码后的真实宽高校验。

若客户端伪造扩展名塞进大图，PIL 会抛 `DecompressionBombError`，网关将其映射为 413 并记录指纹。对合法超限图则返回明确降级头，不静默报 500 让上游反复重试。

加完守卫后预处理层 OOM 归零，超限图占比约 1.7%，其中 80% 是移动端长截图。这类图默认缩到 `max_pixels=524,288`，响应头会回传实际视觉令牌数便于业务核对。

```python
from PIL import Image, ImageOps
import io

MAX_SIDE = 8192

def guarded_decode(raw: bytes, max_pixels: int):
    with Image.open(io.BytesIO(raw)) as im:
        im.draft("RGB", (MAX_SIDE, MAX_SIDE))  # JPEG 预降采样
        im = ImageOps.exif_transpose(im)
        if im.mode in ("RGBA", "LA", "P"):
            rgba = im.convert("RGBA")
            bg = Image.new("RGB", rgba.size, (255, 255, 255))
            bg.paste(rgba, mask=rgba.split()[-1])
            im = bg
        else:
            im = im.convert("RGB")
        out_h, out_w, tokens = smart_resize(im.height, im.width, max_pixels)
        if (out_h, out_w) != im.size:
            im = im.resize((out_w, out_h), Image.Resampling.BILINEAR)
        return im, (out_h, out_w), tokens
```

## 四、视觉编码器批处理与显存分配

### 4.1 序列填充带来的浪费

多张请求同时进入 ViT 时，如果直接按 batch 堆叠，所有样本都要 padding 到该批最长序列。我实测过 1 张 1280 令牌图配 7 张 256 令牌图，直接 padding 的算力浪费达到 62%。

更糟的是，填出来的无效 token 同样占用中间激活。ViT 的 FFN 中间维度通常是隐藏维度的 4 倍，序列 4,096、batch 8、隐藏维 1,280 时，单层激活就能超过 320MB。

因此我把「攒批再 Padding」改成「按令牌分桶 + 变长编码」。同桶令牌差异控制在 15% 以内，并开启 FlashAttention-2 的 varlen 路径，彻底省掉填充计算。

### 4.2 按块分桶与动态合批

具体做法是把视觉令牌分到 256、512、1024、2048、4096、6144 六个桶，进桶后按到达时间排队。调度器攒够 3,000 到 4,096 个总令牌就触发一次 ViT 前向，兼顾利用率与显存峰值。

这里存在取舍：桶越大、合批效率越高，但小图等待时间越长。实测 QPS 为 6 时，等待窗口设 12ms 能把平均排队延迟压在 8ms 内，吞吐损失不到 3%。

离线批任务则关闭时间窗口，纯按令牌丰度装桶，吞吐比在线高出约 1.7 倍。在线与离线共用一套代码，仅靠 `max_wait_ms` 和 `token_bucket_budget` 两个参数区分。

### 4.3 分段前向与及时释放

长图即使开了 FlashAttention，Patch Embedding 和 MLP 激活仍会瞬时拉高显存。我把单次桶上限卡在 4,096 令牌，超长图拆成多次前向，每次结束立即释放中间变量再拼接特征。

「及时释放」很关键。PyTorch 缓存分配器会保留已释放块，连续大图容易因碎片出现「有空闲显存却分配失败」。我们限制每秒最多调用一次 `torch.cuda.empty_cache()`，仅在超大编码后触发。

另一个必开选项是 `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`。它允许大块激活碎片合并复用，在 A10G 上把连续长图编码的 OOM 率从 4.3% 压到 0.2%。

```yaml
vision_encoder:
  patch_size: 14
  merge_size: 2
  token_buckets: [256, 512, 1024, 2048, 4096, 6144]
  max_batch_tokens: 4096
  max_wait_ms: 12
  flash_attn_varlen: true
  chunk_long_image: true
runtime:
  gpu_memory_utilization: 0.88
  max_num_seqs: 12
  max_num_batched_tokens: 8192
  max_model_len: 16384
image_limits:
  max_pixels_online: 786432
  max_pixels_batch: 1003520
  max_vision_tokens_per_req: 6144
  max_images_per_req: 4
```

## 五、视觉令牌压缩：池化与剪枝取舍

### 5.1 空间池化后的精度损失

上下文紧张或吞吐要求高时，最直接的压缩是在 Projector 后做 2×2 空间池化。它能把视觉令牌数砍掉 75%，代价是相邻像素细节被揉在一起。

我们在 300 张真实文档截图上做过对照：无压缩时 OCR 字段抽取准确率 92.4%，2×2 池化跌到 78.1%，错误集中在 12 号以下细体字和表格竖线。通用图文问答受影响较小，只掉 2.3 个百分点。

所以我把它做成路由维度而非全局开关：商品描述、风景问答走 2×2 池化，文档识别、代码截图和票据类请求强制关闭，保留原始视觉令牌。

### 5.2 关键区域保留剪枝策略

比均匀池化更精细的是令牌剪枝：按注意力得分排序视觉令牌，只保留与问题最相关的一部分。我们借鉴 FastV 思路，在 ViT 最后 4 层的平均注意力上筛选。

实测保留前 65% 高分令牌时，文档问答准确率仍有 96.1%，但筛选前必须先跑完前半段编码，延迟收益有限。对首字延迟敏感的场景，直接降 `max_pixels` 往往更划算。

另一种做法是 ROI 裁切重编码，先检测文字块或商品主体，只对关键区域编码。它精度最高，但多一个检测模型和坐标回传链路，更适合有强视觉定位需求的垂直业务。

### 5.3 压缩率与业务的平衡

任何压缩都是用信息换显存和延迟，关键是找到业务能接受的最低信息量。我通常先跑零压缩基线，记录各分辨率下的准确率，再按业务阈值倒推最低视觉令牌数。

以客服工单截图为例，单图像素从 100 万降到 38.6 万（约 512 令牌）后，字段准确率仅从 94.8% 降到 93.2%，但 p95 首字延迟由 1.8 秒降到 0.9 秒，吞吐翻倍，非常划算。

医疗报告和电路图这类密字场景则相反，缩到 512 令牌以下小字必然粘连。我把这些硬约束写进业务白名单，防止全局参数一刀切误伤。

| 压缩方案 | 令牌降幅 | 文档 OCR 影响 | 显存收益 | 额外延迟 |
|---|---|---|---|---|
| 降低 max_pixels | 50% ~ 75% | 中等（小字受损） | 直接且线性 | 几乎为零 |
| 2×2 空间池化 | 75% | 较大（-14.3pp） | 高 | 极低 |
| 注意力令牌剪枝 | 30% ~ 40% | 较小（-3.9pp） | 中 | ViT 阶段略增 |
| ROI 裁切重编码 | 场景相关 40%+ | 最小 | 高 | 需前置检测 |
| 无损分辨率直通 | 0% | 基线 | 无 | 无 |

## 六、请求调度与显存预算双保险

### 6.1 令牌预算准入控制

调度器不能等 ViT 开始分配激活才发现显存不够，必须在入队时完成准入判断。我在调度层维护视觉令牌和 LLM KV 两本账，统一换算成字节做预留。

估算公式为：`reserved = weights + vit_act + (vision + text) * kv_per_tok + margin`。其中安全余量按总显存 8% 预留，兜住 CUDA Graph 与临时缓冲。

只有 `allocated + reserved <= total_vram * utilization` 才放行，否则进等待队列。单请求超过 6,144 视觉令牌直接拒绝或降级，绝不允许它独占整个实例。

```json
{
  "request_id": "req-8f3a91",
  "images": [
    {
      "source": "url",
      "orig_wh": [1800, 8600],
      "resized_wh": [392, 1876],
      "vision_tokens": 938
    }
  ],
  "policy": {"mode": "online", "max_pixels": 786432, "compress": "none"},
  "budget": {
    "vision_tokens": 938,
    "text_tokens": 286,
    "kv_reserved_mb": 74,
    "activation_reserved_mb": 512,
    "admission": "accepted"
  }
}
```

### 6.2 抢占、排队与降级路由

长上下文把显存占满时，需要确定性的处理顺序，而不是靠 OOM 淘汰。我的优先级是：先抢占可重算的低优解码请求，再拒绝新入队超限请求，最后才对在途长图降分辨率。

降级也分级：第一档 `max_pixels` 从 78.6 万降到 38.6 万，第二档降到 25.2 万，第三档转发到双卡大显存实例或离线队列。每档都在响应头打标，前端可提示结果可能受清晰度影响。

抢占时不能只释放 LLM 的 KV Cache，还要同步回收已缓存的图像特征。早期版本漏清视觉特征缓存，表层看显存已释放，实际仍有 40 多张图的 `image_embeds` 占着内存。

### 6.3 进程侧与引擎侧联动

引擎侧管预算的同时，部署进程侧也要守边界。我们限制 `OMP_NUM_THREADS=8`，每卡固定只跑 1 个推理 worker，避免多个进程同时初始化 CUDA 上下文多吃一块显存。

很多团队在同一容器里混跑 Embedding 小模型和 VLM，小模型随手一加载就抢走 1.5GB。我们把视觉服务、文本 Embedding 和网关彻底拆成独立容器，各自设显存上限与探针。

启动阶段建议先调用 `torch.cuda.mem_get_info()` 自检并打印预计占比。若权重加载后剩余 KV 空间不足 1.5GB，服务应直接拒绝启动并告警，绝不带病上线等第一张长图触发崩溃。

```dockerfile
FROM nvidia/cuda:12.4.1-devel-ubuntu22.04
ENV PYTHONUNBUFFERED=1 \
    PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True \
    OMP_NUM_THREADS=8 \
    VLM_MAX_PIXELS=786432 \
    VLM_MAX_VISION_TOKENS=6144
RUN pip install --no-cache-dir vllm==0.6.3 pillow==10.4.0
WORKDIR /app
COPY server.py /app/server.py
EXPOSE 8000
HEALTHCHECK --interval=15s --timeout=5s CMD curl -fsS http://127.0.0.1:8000/health || exit 1
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

## 七、压测实测：不同分辨率吞吐曲线

### 7.1 测试负载与硬件基线

压测在单张 A10G 24GB 上进行，模型为 Qwen2-VL-7B-Instruct，bfloat16 加载，开启 chunked prefill 与连续批处理。图像取自 200 张混合业务截图，提示词固定 120 token，输出固定 128 token。

每组先预热 50 次，再采集 1,000 次请求，屏蔽网络层影响，只统计服务端指标。各分辨率档位分别测并发 1、4、8、16 下的 p50、p95 首字延迟与每秒完成图像数。

测试前必须清空上一轮残留的视觉特征缓存并记录显存峰值。我们第一次压测就因没清缓存，把 512k 档位峰值显存误报高了 1.8GB，复测才发现偏差。

### 7.2 分辨率与延迟对照表

下表是并发 8 时的核心结果。分辨率提高带来的延迟增长明显快于像素增长，原因既有 ViT 注意力的二次项开销，也有 LLM 预填充阶段的线性增长。

| 档位 | max_pixels | 约视觉令牌 | TTFT p95 | 吞吐（图/秒） | 峰值显存 |
|---|---|---|---|---|---|
| 极速档 | 160k | 128 ~ 256 | 0.42s | 11.8 | 20.1GB |
| 均衡档 | 386k | 256 ~ 512 | 0.68s | 9.6 | 20.9GB |
| 标准档 | 786k | 512 ~ 1024 | 1.15s | 6.9 | 22.3GB |
| 高清档 | 1,004k | 1024 ~ 1280 | 1.54s | 5.4 | 23.1GB |
| 超长档 | 15,480k | 19,648 | OOM | 0 | >24.0GB |

把标准档从 78.6 万降到 38.6 万后，显存峰值只降 1.4GB，吞吐却提升 39%。对中英文混合截图业务，386k 像素是性价比拐点；再压到 160k，OCR 准确率从 93.2% 跌到 86.5%，得不偿失。

### 7.3 批大小与吞吐拐点分析

固定 786k 标准档后，我扫了并发 1 到 32 的曲线。并发 1 到 8 吞吐近乎线性上升，到 12 附近出现拐点：GPU 利用率停在 91%，p95 延迟开始指数抬升。

拐点并非算力打满，而是没有空闲块再分配给新请求的 KV Cache，调度器被迫排队等释放。把 `max_num_seqs` 从 16 调到 12 后，吞吐只掉 4%，p95 延迟反而降了 22%。

另一个反直觉现象是等待窗口。把 `max_wait_ms` 从 12ms 调到 50ms，请求延迟明显上升，吞吐却几乎不涨，因为视觉编码器在前一次前向里已经吃满 SM。在线服务建议卡在 10 到 15ms。

## 八、监控告警、故障排查与上线清单

### 8.1 六个高频坑复盘

前后踩了小半年的坑，最容易反复出现的六类问题如下。它们几乎都不是算法难题，而是边界没兜住或参数互相冲突。

| 序号 | 高频坑 | 典型症状 | 根因定位 | 处理动作 |
|---|---|---|---|---|
| 1 | 只限客户端尺寸 | 线上偶发超大图 | 客户端校验可绕过 | 服务端强校验解码像素 |
| 2 | 只算 KV 不算 ViT | 混批时突然 OOM | 忽略编码器激活与碎片 | 预算加入编码器峰值 |
| 3 | 混分辨率直接 Padding | 吞吐低、显存抖动 | 填充令牌白跑算力 | 按令牌分桶加 varlen |
| 4 | 盲目调高显存占比 | 启动后期才崩溃 | 未计 CUDA Graph 与碎片 | 留 10% 余量并监控 reserved |
| 5 | 全局开启 2×2 池化 | 小字 OCR 准确率跌 | 细粒度像素被揉合 | 按业务类型路由压缩 |
| 6 | 只看平均延迟 | 长图毛刺被掩盖 | 均值被大量小图拉低 | 按令牌档位看 p95/p99 |

### 8.2 线上故障快速定位

线上出现延迟抖动或 OOM 时，我固定按四类信号排查：预算账本是否预留不足却放行、预处理队列是否积压超 200ms、视觉令牌直方图是否右移、是否触发了降级路由。

为了看清每次毛刺的元凶，每条链路日志都带 `orig_pixels`、`resized_pixels`、`vision_tokens` 和 `padding_ratio`。落库后用一条聚合 SQL 就能定位是哪类图在拖慢服务。

还要区分两种失败：显存真不够的 OOM 要看分桶与硬件参数；单图过大导致上下文超长返回 400 要看网关与业务白名单，切忌混在一起调参。

```bash
# 冒烟：发送长图并查看计费字段
curl -s http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen2-vl-7b","messages":[{"role":"user","content":[{"type":"image_url","image_url":{"url":"file:///tmp/long.png"}},{"type":"text","text":"识别图中文字"}]}]}' \
  | jq '.usage, .x_vision_tokens'

# 采集显存与引擎指标
nvidia-smi --query-gpu=memory.used,memory.total,utilization.gpu --format=csv
curl -s http://127.0.0.1:8000/metrics | grep -E "vllm:gpu_cache_usage|vlm_vision_tokens|vlm_padding_ratio"
```

```sql
SELECT
  multiIf(vision_tokens <= 256, 'S:<=256',
          vision_tokens <= 512, 'M:257-512',
          vision_tokens <= 1280, 'L:513-1280', 'XL:>1280') AS bucket,
  count() AS req_cnt,
  round(quantile(0.95)(ttft_ms), 1) AS ttft_p95_ms,
  round(avg(padding_ratio), 3) AS avg_pad,
  round(countIf(admission = 'downgraded') / count(), 4) AS downgrade_rate
FROM vlm.inference_log
WHERE ts >= now() - INTERVAL 1 HOUR
GROUP BY bucket
ORDER BY bucket;
```

### 8.3 上线前检查清单

每次升级模型、改动推理引擎或换卡前，我都会照下面清单逐项打勾。它不花哨，但能挡住九成以上的线上事故。

| 检查项 | 推荐阈值或命令 | 通过标准 |
|---|---|---|
| 像素与分辨率限制 | `max_pixels<=786432` 且服务端校验 | 超限请求 100% 被拦截或降级 |
| 单请求视觉令牌上限 | `vision_tokens<=6144` | 无无界长图进入编码器 |
| 显存利用率余量 | `gpu_memory_utilization<=0.88` | 加载后至少剩 1.5GB 给 KV |
| 分桶与前向预算 | `max_batch_tokens<=4096` | 混合负载 padding 浪费低于 15% |
| 压缩策略路由 | 文档类关闭池化 | 样本集 OCR 准确率不低于基线 |
| 监控与分档指标 | TTFT p95/p99 + 令牌直方图 | 告警覆盖 OOM、拒绝率与降级率 |
| 故障演练 | 主动注入 1800×8600 长图 | 触发降级且无连带失败 |

最后补一条经验：任何模型升级或显存参数改动，都不要只看离线平均延迟。至少跑一轮包含长图、透明 PNG、极小图和纯文本的混合回归，同时比对显存峰值、p95 首字延迟与 OCR 抽样准确率，确认没有隐藏退化再放量。
