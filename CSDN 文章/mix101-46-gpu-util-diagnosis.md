# GPU 利用率诊断实战：从 nvidia-smi 到瓶颈定位

> 值班群里有人贴了一张图：8 张 A100，利用率全在 35% 上下浮动。
> 结论来得很快——"GPU 没吃满，加并发就行"。
> 三天后并发翻了一倍，利用率还是 35%，P99 却从 1.8 秒涨到了 6.4 秒。
> 那次我才真正明白：利用率低不等于有瓶颈，利用率高也不等于没瓶颈。

这篇是我在三个推理集群、两次训练任务上磨出来的诊断流程。

它不保证你立刻提速，但能保证你不再对着一个百分比瞎猜。

顺序很固定：先拆口径，再拆层级，然后用命令行和 DCGM 拿数据，最后用对照实验去证伪自己的猜测。

## 一、利用率数字本身没有意义

### 1.1 百分之九十五的假象

先说踩得最深的一个坑：把 `nvidia-smi` 最后一列的百分比当性能分数。

那一列叫 GPU-Util，定义是"过去采样周期内，至少有一个 kernel 在 SM 上执行的时钟占比"。

注意措辞里的"至少一个"。一张 132 个 SM 的卡，只要同一时刻有 1 个 SM 在跑，它就敢报 100%。

我们有一版 7B 推理服务，这张表长期 97%，看板上绿油油一片，评审会上还被当成标杆。

真实吞吐只有同规格机器的三分之一。后来接上 DCGM 的 `SM_ACTIVE`，平均值 31%，中间还有大段接近 0 的空隙。

从那次起我立了条规矩：任何 GPU 看板必须同时出现设备利用率和 SM 活动率两个数，只有一个的一律打回重做。

### 1.2 空闲与满载的错觉

反方向的坑同样常见：利用率 100%，服务很慢，第一反应是"卡不够了"。

如果那 100% 里大半时间在等显存、等 H2D 拷贝、等 kernel 发射，加机器只会让账单翻倍。

我遇到过一个训练任务，8 卡利用率 99%，扩到 16 卡后 step time 只降了 4%。

原因很朴素：数据加载在单个进程里做，GPU 一直在等 DataLoader，卡再多也只是让 16 张卡一起等。

所以看到"满载"先别庆祝，要问一句：这 100% 是在算，还是在等。

判断这一点有个土办法：看功耗。满载计算的卡功耗贴着 TDP 走，空等的卡常年在两百瓦上下徘徊。

这条经验在 A100 和 H100 上都成立，比盯利用率曲线快得多，尤其适合半夜被叫起来看故障的时候。

### 1.3 利用率三种口径

现在的看板我固定放三个口径，它们不是替代关系，而是三层递进的判据。

设备层回答"有没有活干"，SM 层回答"干得均不均"，张量层回答"算得实不实"。

| 口径 | 数据来源 | 回答的问题 | 典型误读 |
| --- | --- | --- | --- |
| GPU-Util | nvidia-smi | 有没有 kernel 在跑 | 高就等于算得满 |
| SM Activity | DCGM `SM_ACTIVE` | 多少 SM 真正在忙 | 低就一定要扩容 |
| Tensor Active | DCGM `TENSOR_ACTIVE` | 张量核被用起来的比例 | 高就代表算子高效 |
| 有效吞吐 | 业务 QPS × 平均 token 数 | 这些卡到底值不值 | 与硬件指标割裂看 |

设备 95%、SM 40%、张量 25% 这种组合，一眼就能看出是 kernel 太碎或者 batch 太小。

设备 40%、SM 38%、张量 35% 则说明根本没吃饱，问题在请求侧或者调度侧，不在算子。

把三条线画在同一张图上、横轴是时间，这个习惯帮我省掉的排查时间，比任何工具都多。

## 二、先按四层拆分瓶颈来源

只看指标容易迷路。我的做法是先假设瓶颈在某一层，再用数据去证伪。

四层从上到下：计算、显存带宽、IO 与数据管道、调度与切分开销。

### 2.1 计算受限的指纹

计算受限最容易认：SM 活动率高、张量核活跃、显存带宽没打满、显存占用稳定。

这时候唯一的出路是把算子写快：换 FlashAttention、融合 LayerNorm、上 FP8、砍掉多余的 cast。

判断是否真算满，看一眼 TFLOPS 达成率，实测值除以卡的理论峰值，能到 60% 以上就算不错。

注意别拿 BF16 的实测去比 FP16 的理论值，也别拿稀疏算子的数去比稠密峰值，这种对比我在汇报里见过太多次。

### 2.2 显存带宽吃紧

显存带宽瓶颈的指纹是：SM 活动率中等、`DRAM_ACTIVE` 超过 85%、L2 命中率偏低。

大模型 decode 阶段天然长成这个形状：每生成一个 token，都要把权重从显存完整读一遍。

7B 模型 BF16 权重约 14GB，A100 带宽约 2TB/s，理论上限就是 140 token/s 量级，实测 90 已经算调得不错。

这种情况加算力没有意义，能做的只有量化、减小权重体积，或者用更大 batch 摊薄读取成本。

### 2.3 数据管道卡住

数据瓶颈最隐蔽，因为 GPU 侧指标看起来"不高不低"，像极了参数没调好。

判据是 SM 活动率低而进程 CPU 高，或者 Python 主进程常年卡在 `read()`、`decode()` 上。

我们有个图文任务，图像解码放在主进程，8 张卡等 2 个 CPU 核解码，利用率稳定在 28%。

把解码丢进 16 个 worker、加两级预取队列之后，利用率涨到 71%，代码改动不到 40 行。

### 2.4 调度与切分开销

第四层很多人不承认：kernel 太多太碎，发射开销把时间吃掉了。

一个 128 token 的请求，可能触发四百多次 kernel launch，每次固定开销 5～10 微秒。

四百次就是 2～4 毫秒，而真正的计算可能只有 3 毫秒，利用率数字好看，吞吐却上不去。

解法是 CUDA Graph、算子融合、continuous batching 把请求攒厚，让每个 kernel 都有足够工作量。

这一层还有个隐藏来源：Python 侧的序列化。一个字典从 worker 搬到 GPU，耗时可能比一次矩阵乘还长。

```mermaid
flowchart TD
    A[利用率异常] --> B{SM 活动率}
    B -->|低于 40%| C{CPU 或队列指标}
    C -->|CPU 高| D[数据管道瓶颈]
    C -->|CPU 低| E[请求不足或调度空转]
    B -->|高于 70%| F{DRAM 活动率}
    F -->|高于 85%| G[显存带宽瓶颈]
    F -->|低于 70%| H{TENSOR 活动率}
    H -->|低于 40%| I[kernel 太碎或算力闲置]
    H -->|高于 60%| J[接近计算受限]
```

这张图不是判据，只是排除顺序。真正下结论前，每一层都要有一次实验支撑。

## 三、从命令行采样拿到第一手数据

### 3.1 采样间隔怎么定

`nvidia-smi` 默认不带任何历史，你看到的是"此刻"，而故障往往发生在"刚才"。

采样间隔我固定两档：稳态观察用 5 秒，抓抖动用 200 毫秒。

5 秒窗口能覆盖一次完整 batch 周期，200 毫秒能看见 kernel 之间的空隙。

但 `nvidia-smi` 单次调用本身有 100～300 毫秒开销，用 200 毫秒间隔跑生产任务会污染数据，别开太久。

`nvidia-smi dmon` 的输出是诊断时最常看的一屏，列含义背下来能省很多时间。

```text
# gpu   pwr gtemp   sm  mem  enc  dec  mclk   pclk
    0  245W    61   31   78    0    0  1593   1410
    1  238W    58   29   81    0    0  1593   1410
```

sm 长期 30 而 mem 长期 80，基本可以直接怀疑带宽或数据供给，不用再去看算子。

### 3.2 看进程而不是看设备

设备级数字会把多个进程混在一起。一个训练任务占 90%，旁边一个 notebook 占 5%，你看到的是"挺忙的一张卡"。

`nvidia-smi --query-compute-apps` 能按 pid 拆开显存与占用。

更要紧的是查归属：容器环境里 pid 是宿主机的，得拿 GPU UUID 去对 pod。

我写过一个对照脚本，把 UUID、pod name、业务线三者对齐，故障时能少问十个人。

### 3.3 一次完整采样脚本

现场诊断我只跑一个脚本，一次把设备、进程、拓扑全抓下来。

```bash
#!/usr/bin/env bash
# 采集 120 秒，5 秒一档，一次性留证据
OUT=/tmp/gpu-$(date +%H%M%S)
nvidia-smi dmon -s puc -d 5 -c 24 -o DT > "$OUT.dmon"
nvidia-smi --query-gpu=index,uuid,utilization.gpu,memory.used,memory.total \
  --format=csv,noheader > "$OUT.dev.csv"
nvidia-smi --query-compute-apps=pid,process_name,used_memory \
  --format=csv,noheader > "$OUT.procs.csv"
nvidia-smi -q -x > "$OUT.full.xml"
ls -lh "$OUT".*
```

抓下来的 dmon 用 Python 做一轮分位数统计，比肉眼看曲线可靠。

```python
import subprocess, time, statistics as st

cmd = ["nvidia-smi",
       "--query-gpu=utilization.gpu,utilization.memory",
       "--format=csv,noheader,nounits"]
samples = []
for _ in range(60):                      # 60 次 x 200ms = 12 秒
    line = subprocess.run(cmd, capture_output=True, text=True).stdout
    samples.append([float(x) for x in line.split(", ")])   # 单卡示例
    time.sleep(0.2)

util = sorted(s[0] for s in samples)
memb = [s[1] for s in samples]
print("util_mean=%.1f membw_mean=%.1f" % (st.mean(util), st.mean(memb)))
print("util_p50=%d util_p95=%d below20=%d/%d" % (
    util[30], util[57], sum(v < 20 for v in util), len(util)))
```

看 p50 和 p95 的差值比看均值有用：p50 很低、p95 很高，说明是脉冲式负载，要调的是排队策略而不是算子。

## 四、DCGM 指标怎么读才不自欺

### 4.1 必看的八类指标

DCGM 有两百多个字段，全采会把 Prometheus 打爆。我只留八个，正好覆盖四层瓶颈。

设备与 SM 层是 `GPU_UTIL`、`SM_ACTIVE`、`SM_OCCUPANCY`。

显存层是 `DRAM_ACTIVE`、`L2_HITRATE`；张量层是 `PIPE_TENSOR_ACTIVE`。

再拿 `XID_ERRORS` 和 `ECC_SBE_VOL_TOTAL` 兜硬件异常，凑够八个，其余全关。

| 指标 | 我在看的阈值 | 越界说明什么 |
| --- | --- | --- |
| `SM_ACTIVE` | < 0.40 持续 10 分钟 | 并行度不足或请求稀疏 |
| `SM_OCCUPANCY` | < 0.25 | 寄存器/共享内存压得太狠 |
| `DRAM_ACTIVE` | > 0.85 且 SM < 0.6 | 带宽瓶颈，常见于 decode |
| `PIPE_TENSOR_ACTIVE` | > 0.60 | 已接近计算上限，该扩容了 |
| `L2_HITRATE` | < 0.45 | 访存模式散，考虑重排合并 |

阈值不是标准答案，是起点。每换一代卡、换一版算子库，我都会重测一次。

原因很实际：张量核的峰值频率和显存代数一变，同样的 0.6 可能从"很强"直接变成"很差"，照抄旧表只会误导人。

### 4.2 活动率的两个陷阱

第一个陷阱：`SM_ACTIVE` 的分母是采样周期内所有 SM 的所有时钟，分子是至少有一个 warp 被调度。

它衡量的是"这块 SM 有没有活"，不是"这块 SM 算得快不快"。

第二个陷阱：这批 profile 字段只在 Ampere 及以上、并且开启了 profiling 权限的采集模式下才有值。

在 MIG 共享实例或者老卡上，你会拿到 0。而 0 不代表空闲，只代表采不到，把这个当结论会闹笑话。

### 4.3 用 YAML 管采集字段

采集配置必须进版本库，否则半年后没人知道线上到底采了什么。

```yaml
# dcgm-exporter 只保留八个字段，避免高基数
dcgm_exporter:
  collect_interval_ms: 15000
  fields:
    - DCGM_FI_DEV_GPU_UTIL
    - DCGM_FI_PROF_SM_ACTIVE
    - DCGM_FI_PROF_SM_OCCUPANCY
    - DCGM_FI_PROF_DRAM_ACTIVE
    - DCGM_FI_PROF_L2_HITRATE
    - DCGM_FI_PROF_PIPE_TENSOR_ACTIVE
    - DCGM_FI_DEV_XID_ERRORS
    - DCGM_FI_DEV_ECC_SBE_VOL_TOTAL
```

最关键的一条告警不是"利用率低"，而是"设备忙但 SM 闲"，它几乎等价于 kernel 碎片化。

```json
{
  "alert": "GpuBusyButSmIdle",
  "expr": "avg by (instance) (DCGM_FI_PROF_SM_ACTIVE) < 0.40 and avg by (instance) (DCGM_FI_DEV_GPU_UTIL) > 0.85",
  "for": "10m",
  "labels": { "severity": "warning" },
  "annotations": {
    "summary": "设备忙但 SM 闲，疑似 kernel 太碎或 batch 过小"
  }
}
```

指标落到数仓之后，用 SQL 按 pod 聚合比在 Grafana 上翻面板快得多。

```sql
-- 找出过去 15 分钟"假忙"的 pod
SELECT pod,
       avg(sm_active)              AS sm_avg,
       quantile(0.95)(dram_active) AS dram_p95,
       countIf(gpu_util > 0.9 AND sm_active < 0.4) AS fake_busy
FROM dcgm.gpu_metrics
WHERE ts >= now() - INTERVAL 15 MINUTE
GROUP BY pod
HAVING sm_avg < 0.45
ORDER BY fake_busy DESC
LIMIT 20;
```

反斜杠之外，这个查询还有一个好处：它把"感觉"变成了可排序的列表，早会十分钟就能过一遍。

## 五、SM 占用率与等待原因分析

### 5.1 占用率不等于吞吐

`SM_OCCUPANCY` 是驻留 warp 数除以 SM 支持的最大 warp 数。

很多人把它当性能分数，其实它只描述"并行度够不够掩盖延迟"。

占用率 25%，但每个 warp 都在做长依赖的大矩阵乘，延迟被指令级并行掩盖住了，性能照样能满。

反过来占用率 100%，warp 全卡在同一把锁上，占用率好看，吞吐难看。

所以占用率和吞吐之间没有单调关系。两个数一起看，再叠上停顿原因，才能判断该加并行还是该减少依赖。

### 5.2 等待原因四分类

NVIDIA 把 warp 停顿原因分成十几类，我合并成四类，因为只有四类能对应到动作。

等内存占大头，就查 DRAM 带宽与 L2 命中，考虑合并访问、提高 batch、做量化。

等计算依赖占大头，说明算子链太深或者精度转换太多，考虑融合与降精度。

等同步与分支占大头，多半是分支发散或同步点过多，考虑重排数据布局。

等发射占大头，就是 kernel 太碎，直接上 CUDA Graph 和算子合并。

| 主导停顿 | 观测手段 | 首批动作 | 预期收益 |
| --- | --- | --- | --- |
| 等内存 | `DRAM_ACTIVE` 高、L2 低 | 合并访存、加 batch | 15%～40% |
| 等依赖 | 算子链长、cast 多 | 融合 + BF16/FP8 | 10%～30% |
| 等同步 | 分支发散、barrier 密集 | 数据重排、拆 kernel | 5%～20% |
| 等发射 | kernel 数/请求 > 300 | CUDA Graph、攒批 | 20%～60% |

### 5.3 把停顿翻译成结论

Profiler 的原始输出是一堆百分比，直接看会被带偏。我固定走三步。

先看 top3 停顿占比，再看它们是否随时间稳定，最后和吞吐曲线对齐。

top3 加起来超过 60%，说明主因明确，改它就够了。

如果分散在十来个原因、每个 5% 左右，那问题不在 kernel 内部，而在调度层或者数据层。

这一步能砍掉一半无效优化。我见过团队花两周改 kernel，最后发现瓶颈在 DataLoader。

## 六、对照实验法定位真正瓶颈

指标告诉你"像什么"，实验告诉你"是不是"。我的原则是：任何结论都要有一次可控的证伪实验。

### 6.1 控制变量三件套

第一件是固定输入：同一批 512 条请求、同一长度分布，录制回放，别用线上实时流量。

第二件是固定窗口：每组至少跑 3 分钟，丢弃前 30 秒预热，否则 CUDA 初始化会把均值拉低一截。

第三件是只改一个变量：改 batch 就别同时换精度，这种混合改动会让结论全废。

还有一件容易忽略：别在同一张物理卡上并行跑两组实验。两个任务互抢显存带宽，测出来的数谁都不认。

### 6.2 构造压力基线

基线的作用是证明"硬件本身没问题"。我一般跑一个纯矩阵乘的 microbench 作为天花板。

7B BF16、batch 32、seq 2048 的 prefill，A100 上能到 180 TFLOPS 以上。

业务实测只有 90 TFLOPS，说明中间丢了 50%，锅在软件栈，不在卡。

如果 microbench 也只有 60，那要么卡被降频，要么驱动固件有问题，先去查 `nvidia-smi -q -d PERFORMANCE`。

### 6.3 逐段替换定位法

方法是固定输入，逐项开关配置，每改一次记一次吞吐和 SM 活动率。

```bash
#!/usr/bin/env bash
# 同一批输入，逐项开关，逐组记录
BENCH="python bench.py --input fixed_512.jsonl --warmup 30 --dur 180"
for cfg in "w4,b8" "w4,b32" "w16,b32" "w16,b32,graph"; do
  export DL_WORKERS="${cfg%%,*}"
  rest="${cfg#*,}"; export BATCH="${rest%%,*}"
  case "$cfg" in *graph*) export CUDA_GRAPH=1 ;; *) export CUDA_GRAPH=0 ;; esac
  echo "=== cfg=$cfg ==="
  $BENCH 2>&1 | tee -a /tmp/bench.log | grep -E "tokens/s|sm_active"
done
```

四组跑完基本能定位：只提 worker 就涨，是数据瓶颈；只提 batch 就涨且 SM 变高，是并行度不足；只有 graph 那组涨，就是发射开销。

## 七、调优清单按代价从低到高

### 7.1 先查配置再查代码

我按"改一行配置"到"改架构"排序，八成问题在前两层就解决了。

第一层是环境：MPS 有没有开、`CUDA_VISIBLE_DEVICES` 有没有串、模型有没有真的用上 BF16。

有个案例至今记忆犹新：服务号称 FP16，实际因为漏了 `torch_dtype`，权重被 auto 成 FP32，显存翻倍、带宽翻倍、吞吐砍半。

第二层是调度参数：`max_batch_size`、`max_num_seqs`、`gpu_memory_utilization`，这三个决定吞吐上限。

```python
import torch
from transformers import AutoModelForCausalLM

m = AutoModelForCausalLM.from_pretrained(
    "/models/qwen-7b", torch_dtype=torch.bfloat16, device_map="cuda")
dtypes = {p.dtype for p in m.parameters()}
print("dtypes:", dtypes, "params_b:", sum(p.numel() for p in m.parameters()) / 1e9)
# 期望只出现 torch.bfloat16；出现 float32 说明精度配置没生效
```

上线前把这段当冒烟测试跑一次，能挡住那类"以为自己是半精度"的事故。

### 7.2 参数表与阈值

| 参数 | 常见默认 | 我的起点 | 现象 |
| --- | --- | --- | --- |
| `max_batch_size` | 8 | 32～64 | 太小则 SM 闲，太大则 P99 抖 |
| `max_num_seqs` | 32 | 64～256 | 每翻倍看一次 P99 拐点 |
| `gpu_memory_utilization` | 0.9 | 0.85～0.90 | 高于 0.95 会频繁 preemption |
| `dataloader_workers` | 2 | CPU 核数 / 2 | 小于 8 基本都会饿卡 |
| 采集间隔 | 无 | 15 秒 | 太密会打爆 Prometheus |

`gpu_memory_utilization` 这条要特别说：设到 0.98，KV cache 预留不足，长请求一来就被抢占，反而更慢。

我一般的做法是从 0.85 起步，看 preemption 计数，为 0 再往上加 0.02。

### 7.3 扩容不是第一选项

扩容排在最后，因为它最贵，而且常常掩盖问题。

真正该扩容的场景只有一个：SM 活动率、DRAM 活动率、张量活跃三项都接近上限，并且单卡吞吐已经接近理论值。

其余情况先做量化、攒批、算子替换，通常能把同样的卡用出 1.5～2 倍吞吐。

诊断工具本身也建议固化成镜像，免得每次现场临时装驱动和 profiler。

```dockerfile
FROM nvcr.io/nvidia/pytorch:24.03-py3
RUN apt-get update && apt-get install -y --no-install-recommends \
      datacenter-gpu-manager=1:3.3.5 && rm -rf /var/lib/apt/lists/*
COPY bench.py /opt/bench/bench.py
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility
ENV DCGM_EXPORTER_INTERVAL=15000
ENTRYPOINT ["python", "/opt/bench/bench.py"]
```

镜像统一之后，"这台机器跑出来 90 TFLOPS"才有可比性，否则每次都在比环境。

## 八、六个高频坑与上线检查清单

### 8.1 六个高频坑逐条讲

| 坑 | 症状 | 根因 | 处置 |
| --- | --- | --- | --- |
| 只看 GPU-Util | 97% 但吞吐只有三分之一 | 至少一个 kernel 在跑就报高 | 并列看 `SM_ACTIVE` |
| 把 memory 当容量 | 误判显存耗尽 | `utilization.memory` 是带宽 | 容量看 `memory.used` |
| 采样太密 | 指标自己造成抖动 | `nvidia-smi` 单次有百毫秒开销 | 稳态 5 秒，抓抖动再降 |
| MIG 上采 false 0 | 以为卡空着 | profile 字段在 MIG 下不可用 | 换采集方式或标注不可采 |
| 混合变量做实验 | 结论来回反复 | 同时改了 batch 和精度 | 一次只改一个变量 |
| 用扩容掩盖问题 | 卡翻倍、吞吐不动 | 瓶颈在数据或调度 | 先跑对照实验 |

第六条最贵。我一年能见四五次"加了两倍卡还是不提速"的工单，最后都落在数据管道上。

### 8.2 上线前检查清单

这份清单我贴在值班表旁边，新服务上线必须逐项打勾。

| 检查项 | 命令或动作 | 通过标准 |
| --- | --- | --- |
| 精度符合预期 | 打印参数 dtype | 只出现目标精度 |
| 设备与 SM 双指标 | 看板配置 | 两条曲线同屏 |
| 基线吞吐已测 | microbench | ≥ 理论峰值 60% |
| 数据供给不饿卡 | `DL_WORKERS` ≥ 8 | SM 活动率 > 55% |
| 采集不污染业务 | 采样间隔 | 稳态 5 秒以上 |
| 告警覆盖假忙 | `GpuBusyButSmIdle` | 10 分钟持续触发 |
| XID 与 ECC 有监控 | DCGM 两字段 | 无新增告警 |
| 调优记录进版本库 | YAML / 脚本 | 有 diff 可追溯 |

最后说一句经验：诊断的终点不是"知道哪里慢"，而是"能用一条命令证明它慢在哪里"。

我现在的习惯是每个新服务上线前先留一份基线快照，出问题时对比两份数据，比翻十页监控面板快得多。

利用率只是个入口，真正值钱的是那套"假设—取样—证伪"的流程，它换个硬件、换套框架都还能用。

另外建议把每次诊断写成一页纸：卡型、时间、指标快照、最终动作。半年后翻出来，就是自己的案例库。
