# LoRA 多适配器动态托管实战：单底座服务百个微调租户

> 去年 Q3 接到一个需求：三个月内要给 110 家行业客户各自上线一套微调模型。
> 第一版按“一租户一实例”拍脑袋估了算力——光 A100 80G 就要租 28 张卡，月账单直奔 42 万，而且大部分客户的卡白天利用率还不到 12%。
> 换成单底座多 LoRA 动态托管后，我们只用了 4 张卡就稳稳扛住 120 个租户，显存省了 84%，月成本直接砍掉 36 万。

## 一、百个独占实例压垮显存的复盘

### 1.1 显存爆炸与成本失衡

最开始团队的想法很直白：每个客户的数据微调出一个独立模型，合并权重后各自起一个推理容器，故障彼此隔离，排查也最省心。

这套思路在只有 5 个试点客户时跑得飞快，但客户数量一过 30，显存账单就开始失控了。

拿一个 14B 参数量的底座模型举例子，FP16 权重本身占 28GB，加上推理引擎预留的 KV Cache 和 CUDA 激活缓冲区，单实例稳妥起步就要 48GB 显存。

哪怕某个客户一天只发 200 条请求，他那份 28GB 的底座权重也要 24 小时死死占在卡里，既不能让给别人，也无法超卖复用。

等到 110 个租户全部规划上去，静态权重总占用直接飙到 3.1TB；如果按冗余双活部署，光买卡或租卡就足以吃掉整个产品线大半年的毛利。

### 1.2 为何放弃全量独立部署

除了贵，独立实例还带来三个让人头疼的运维难题，越往后越难收拾。

第一是**版本升级变成灾难**。底座模型升级一次小版本，或者推理引擎修了一个严重 Bug，就意味着要重新合并、回归并滚动重启上百个容器，窗口期拉长到一整周。

第二是**冷门租户启动慢**。为了省钱我们尝试过把低频实例缩容到 0，结果客户早上第一条请求要等容器拉起加 28GB 权重加载，首字延迟直接拖到 45 秒以上，投诉电话立刻打爆。

第三是**碎片显存严重浪费**。每张 80G 卡塞进 1 个 14B 实例后还剩约 30GB，塞不下第二个底座，放着又纯属白交电费。

其实这 110 个客户微调的只是各自领域的术语和格式偏好，真正差异化的 LoRA 适配器权重，每个才 60MB 到 180MB，加起来总大小还不到 16GB。

| 部署方案 | 110 租户需 GPU 数 | 底座重复加载份数 | 冷租户首字延迟 | 底座升级耗时 | 月度算力成本 |
| --- | --- | --- | --- | --- | --- |
| 一租户一独占实例 | 55 张 A100(冗余前) | 110 份 | 正常(常驻极贵) | 5～7 天 | ≈ 65 万元 |
| 独占实例+缩容到 0 | 22 张 A100 | 按需拉起 | 35～55 秒 | 3～5 天 | ≈ 26 万元 |
| 按行业分组合并 | 12 张 A100 | 12 份 | 2～6 秒 | 1 天 | ≈ 14 万元 |
| 单底座多 LoRA 托管 | 4 张 A100 | 仅 4 份(副本) | 180～420ms | 15 分钟 | ≈ 4.8 万元 |

算完这笔账，方向就没有任何悬念了：只要所有租户共享同一个底座架构和词表，就必须上单底座多 LoRA 动态托管。

## 二、单底座多适配器托管总体架构

### 2.1 三级存储与调度链路

要把 120 个微调租户压进 4 张卡里，核心思想和操作系统做虚拟内存几乎一模一样：底座权重钉死在显存，适配器权重按热度在**显存（HBM）、主机内存（DRAM）、对象存储（S3/OSS）**之间三级流动。

热租户（最近 15 分钟有高频请求）的 LoRA 常驻 GPU 显存槽位，推理时零搬运开销，直接走内核融合批处理。

温租户的 LoRA 缓存在本机锁页内存（pinned memory）里，一旦请求命中，通过 PCIe Gen4 异步拷贝进显存只需要 8～20ms，几乎无感。

冷租户（几天没动静的新租户或测试版适配器）只放在对象存储和本地 NVMe 盘上，首次触发时先经由预热队列异步拉取，绝不阻塞热租户的正常解码。

```mermaid
flowchart LR
    C[租户请求带 model 字段] --> G[Nginx 网关鉴权+粘性路由]
    G --> S[公平调度与并发限流]
    S --> V[vLLM 多 LoRA 推理实例]
    V --> H{HBM 显存槽位命中?}
    H -- 是 --> K[融合内核批量前向推理]
    H -- 否 --> M{DRAM/NVMe 缓存命中?}
    M -- 是 --> P[异步 H2D 拷贝 8-20ms]
    M -- 否 --> O[拉取对象存储至本地 NVMe]
    O --> P
    P --> K
```

这里有一个很实用的工程设计：**网关层按 `tenant_id` 做一致性哈希粘性路由**。如果 4 个副本不粘性，同一个租户的 10 个请求会被打散到 4 张卡上，相当于把热缓存利用率直接砍成四分之一。

加了粘性路由之后，我们线上的显存槽位命中率从 61% 一路涨到了 94.3%，冷切换毛刺肉眼可见地消失了。

### 2.2 核心方案横向对比表

在正式选型之前，我把社区里主流的三种多 LoRA 托管方案都拉出来跑了压测，重点看混跑吞吐、动态热更新能力和运维复杂度。

| 托管框架 | 批处理融合能力 | 动态加载/卸载 | 内存分级缓存 | 运维复杂度 | 适用场景判断 |
| --- | --- | --- | --- | --- | --- |
| vLLM Multi-LoRA | Punica/SGMV 强融合 | 原生支持接口 | 显存+CPU 槽位 | 低 | 在线高并发多租户首选 |
| SGLang Multi-LoRA | 前缀缓存+LoRA 融合 | 支持热加载 | 显存 LRU | 中 | 长系统提示词+多轮对话 |
| LoRAX 专用网关 | 异构秩混跑优化好 | 内置 S3 拉取 | 显存+磁盘 | 中高 | 独立 SaaS 平台化托管 |

因为我们团队线上本来就在用 vLLM，监控、探针和发布脚本全都是现成的，综合迁移成本后最终选了 vLLM 作为主推理底座，只在外面包了一层轻量的适配器和调度管控服务。

## 三、显存预算核算与分层缓存策略

### 3.1 单卡显存占用精确公式

做多 LoRA 托管，最忌讳拍脑袋把 `max_loras` 拉到最大，结果高并发一来 KV Cache 被挤爆，直接触发大面积抢占甚至 OOM。

我每次规划新机型，都会先拿这套经验公式在纸上把显存切成四块：底座权重 + 激活与运行时 + LoRA 槽位池 + KV Cache。

- **底座权重**：以 Qwen2.5-14B FP16 为例，约 28.0 GB；若开 AWQ 4bit 量化则降到约 8.2 GB。
- **CUDA 图与激活缓冲**：固定预留 5.5～7.0 GB，防止长上下文 prefill 峰值打穿。
- **单个 LoRA 槽位开销**：粗略按 `rank × 层数 × 适配矩阵数 × 2 × 2 字节` 计算。以 48 层、全线性层（7 个矩阵）、`rank=32` 为例，单份权重约 110 MB，加上临时缓冲按 160 MB 估最稳。
- **KV Cache 剩余空间**：`总显存 × gpu_memory_utilization - 前三项`，这部分必须保证能撑住目标并发 × 平均序列长度。

算一笔实账：一张 80GB A100，设置 `gpu_memory_utilization=0.90` 即 72 GB 可用。扣掉底座 28 GB 和激活缓冲 6.5 GB，还剩 37.5 GB。

如果配 `max_loras=32`、`max_lora_rank=32`，槽位池大约占 `32 × 0.16 ≈ 5.1 GB`，剩下足足 **32.4 GB** 留给 KV Cache，足以同时稳跑 60～80 条中等长度并发请求。

| 配置档位 | 底座精度 | `max_loras` | `max_lora_rank` | 槽位显存开销 | 可用 KV Cache | 建议单卡并发上限 |
| --- | --- | --- | --- | --- | --- | --- |
| 均衡型(线上推荐) | FP16 14B | 32 | 32 | ≈ 5.1 GB | ≈ 32.4 GB | 64 路 |
| 高密度型 | FP16 14B | 48 | 16 | ≈ 4.3 GB | ≈ 33.2 GB | 68 路 |
| 大秩实验型 | FP16 14B | 12 | 64 | ≈ 3.8 GB | ≈ 33.7 GB | 52 路 |
| 极致省钱型 | INT4 14B | 64 | 32 | ≈ 10.2 GB | ≈ 47.0 GB | 110 路 |

### 3.2 热温冷三层缓存配比

别把所有 120 个租户的适配器都往显存槽位里硬塞，遵循二八定律就够了：线上实际统计下来，最活跃的 20% 租户贡献了 86% 的请求量。

所以我给单卡的配比是：**显存热槽位 32 个、本机内存温缓存 128 个、本地 NVMe 冷缓存 500 个**，对象存储作为唯一权威源。

这样一来，单机内存只花掉不到 18 GB，就能把全部 120 个租户的活跃和次活跃权重都兜在 PCIe 总线这一侧，真正需要回源 S3 的情况只有新版本发布或机器刚重启那一下。

## 四、vLLM 多适配器部署与参数调优

### 4.1 启动参数与秩上限设定

vLLM 从较新版本起对动态多 LoRA 支持已经很成熟，但生产环境有两个容易踩的开关：一是必须显式开启运行时更新环境变量 `VLLM_ALLOW_RUNTIME_LORA_UPDATING=True`；二是要提前统一全平台允许的 `max_lora_rank`。

千万不要让某个客户随手交一个 `rank=128` 的适配器过来，否则你要么拒绝加载，要么被迫把整张卡的槽位宽度全抬到 128，白白浪费 3 倍显存。

```bash
export VLLM_ALLOW_RUNTIME_LORA_UPDATING=true
python3 -m vllm.entrypoints.openai.api_server \
  --model /models/qwen2.5-14b-instruct \
  --served-model-name base-14b \
  --enable-lora \
  --max-loras 32 \
  --max-cpu-loras 128 \
  --max-lora-rank 32 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 8192 \
  --max-num-seqs 64 \
  --enable-prefix-caching \
  --port 8000
```

这里有两项参数我特意调过：`--max-cpu-loras 128` 直接把全部活跃租户的温缓存吃进内存，避免反复读盘；`--enable-prefix-caching` 在多租户都共用一套行业模板时，能额外再省掉 25%～40% 的 prefill 耗时。

### 4.2 容器编排与探针配置

用镜像打包权重绝对是反模式——120 个客户每天微调几次，你不可能每小时重打一个几十 GB 的镜像。正确姿势是镜像只装底座推理引擎，适配器权重挂载 NVMe 缓存盘并从对象存储按需拉取。

```dockerfile
FROM vllm/vllm-openai:v0.6.6
ENV VLLM_ALLOW_RUNTIME_LORA_UPDATING=true \
    HF_HUB_OFFLINE=1
RUN mkdir -p /data/lora-cache /models
COPY scripts/sync_lora.py /opt/sync_lora.py
ENTRYPOINT ["python3", "-m", "vllm.entrypoints.openai.api_server"]
```

Kubernetes 部署文件里最容易翻车的是存活探针（`livenessProbe`）。加载底座加 CUDA 图捕获动辄 90～140 秒，如果不配 `startupProbe`，K8s 会在启动半途把容器无限重启成 `CrashLoopBackOff`。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-multi-lora
spec:
  replicas: 4
  template:
    spec:
      containers:
        - name: inference
          image: registry.internal/vllm-lora:2026.12
          resources:
            limits:
              nvidia.com/gpu: 1
              memory: 64Gi
          startupProbe:
            httpGet: { path: /health, port: 8000 }
            periodSeconds: 10
            failureThreshold: 30
          readinessProbe:
            httpGet: { path: /health, port: 8000 }
            periodSeconds: 10
```

给足 300 秒的启动宽限期后，节点弹性扩容和滚动发布的成功率直接拉到 100%。另外记得把共享内存 `/dev/shm` 扩到至少 16Gi，否则多进程张量传输偶尔会出现莫名其妙的 bus error。

## 五、热加载卸载与冷启动削峰设计

### 5.1 动态加载接口与锁控制

适配器上线发布时，绝对不能只把文件丢到磁盘就完事，必须先走注册中心写一条带版本哈希和 `rank` 的元数据记录，防止加载到半截残缺文件或者拉错底座版本。

```json
{
  "lora_name": "tenant_fin_042_v7",
  "tenant_id": "t_fin_042",
  "base_model": "qwen2.5-14b-instruct",
  "rank": 32,
  "sha256": "9c4e2b1d7f08a31c",
  "storage_uri": "s3://lora-prod/fin_042/v7",
  "size_mb": 114,
  "status": "canary"
}
```

每次调 vLLM 的 `/v1/load_lora_adapter` 前，我在管控侧加了一把**按 `lora_name` 分段的异步锁**（singleflight 模式）。这样哪怕某个冷租户早上九点同时砸进来 20 个并发请求，也只会触发一次磁盘读取和一次加载请求，另外 19 个协程原地等待几十毫秒即可复用。

```python
import asyncio, httpx
from collections import OrderedDict

class LoraManager:
    def __init__(self, url, cap=128):
        self.url, self.cap = url, cap
        self.lru, self.lk = OrderedDict(), {}

    async def ensure(self, n, p):
        if n in self.lru: return self.lru.move_to_end(n)
        async with self.lk.setdefault(n, asyncio.Lock()):
            if n in self.lru: return
            async with httpx.AsyncClient(timeout=30) as c:
                if len(self.lru) >= self.cap:
                    old, _ = self.lru.popitem(last=False)
                    await c.post(f"{self.url}/unload_lora_adapter", json={"lora_name": old})
                await c.post(f"{self.url}/load_lora_adapter", json={"lora_name": n, "lora_path": p})
            self.lru[n] = p
```

看淘汰逻辑这里有个坑我提前标出来：上面为了演示省去了空转检查，但线上一定要在 pop 之前核对目标适配器的**引用计数**（in-flight 请求数）。直接把正在做流式解码的适配器卸载掉，轻则单条请求报错断流，重则导致同一批处理里的其他租户请求跟着抖动。

再补充一条小经验：对象存储拉取适配器时，先下载到临时目录并校验 `sha256` 完整后再做原子 `mv` 重命名，绝对不要边写边通知 vLLM 加载，否则半截文件会直接把推理进程打报错。

### 5.2 冷启动预热与驱逐策略

纯 LRU 策略在每天早高峰很容易遇到“抖动驱逐”——几个大客户晚上离线批处理把白天的热租户全挤了出去，早上九点所有人同时回冷启动。

我给它补了一条**双权重保护规则**：一是给付费 VIP 租户加 `pinned=true` 标记，免除自动淘汰；二是按“过去 24 小时调用频次 + 最近一次访问时间”算热度分，同时在早上 8:45 跑一个定时脚本提前预热 TOP 30 租户。

这一招只花了不到 20 秒的预热时间，就把早高峰 9 点整的 P99 首字延迟从 1.4 秒压到了 380ms，客服群安静了一整周。

## 六、多租户隔离路由与公平调度法

### 6.1 租户鉴权与网关路由

在单底座多租户架构里，**最致命的安全事故就是租户越权调用**——如果客户端只要把请求体里的 `model` 字段改成别人家的 `lora_name` 就能调用竞争对手微调过的行业知识，那合规问题比显存爆炸严重十倍。

所以网关层必须做两道硬校验：第一，从 API Key 解析出可信的 `tenant_id`，不信任前端传来的任何租户标识；第二，查绑定关系确认该 `model` 确实归属这个租户，且状态为 `active` 或被授权的 `canary`。

```nginx
upstream vllm_lora_pool {
    hash $http_x_tenant_id consistent;
    server 10.0.12.11:8000 max_fails=2 fail_timeout=15s;
    server 10.0.12.12:8000 max_fails=2 fail_timeout=15s;
    server 10.0.12.13:8000 max_fails=2 fail_timeout=15s;
    server 10.0.12.14:8000 max_fails=2 fail_timeout=15s;
}

location /v1/chat/completions {
    auth_request /internal/verify_tenant_lora;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_pass http://vllm_lora_pool;
}
```

配置里 `hash $http_x_tenant_id consistent` 是粘性路由的关键，配合 `proxy_buffering off` 保证 SSE 流式输出不被网关攒成一大坨。

同时一定要记得，万一某个超级大客户单日并发远超单卡能力，一致性哈希会把压力全压在一张卡上；对这类头部大租户，我们给它配两个虚拟分片键（`t_big#0` 和 `t_big#1`），打散到两张卡上分流。

### 6.2 批处理混跑与防饥饿

单底座共享算力的另一个副作用是“嘈杂邻居”：某个租户突然发了一批 6,000 Token 输入的长文档摘要，瞬间占满 20 个并发槽位，把其他几十个小租户的短问答延迟拉高 5 倍。

我的解法是在网关前面的 Python 调度层放一个轻量级的**分层并发信号量**：既卡全局单卡上限，也卡单租户最大在途请求数，同时对超长输入单独分一条慢队列。

```python
import asyncio
from contextlib import asynccontextmanager

class FairTenantGate:
    def __init__(self, g_max: int = 64, t_max: int = 8):
        self.g = asyncio.Semaphore(g_max)
        self.t_max, self.t_sems = t_max, {}

    @asynccontextmanager
    async def acquire(self, tid: str, timeout: float = 10.0):
        t = self.t_sems.setdefault(tid, asyncio.Semaphore(self.t_max))
        await asyncio.wait_for(t.acquire(), timeout)
        try:
            await asyncio.wait_for(self.g.acquire(), timeout)
            try: yield
            finally: self.g.release()
        finally: t.release()
```

先抢租户自己的槽位、再抢全局槽位，这个顺序千万别写反。如果写反了，慢租户会先占着全局并发名额干等自己的配额，直接把整张卡的吞吐拖死。

## 七、精度验收压测与灰度回滚机制

### 7.1 适配器版本与精度校验

多 LoRA 托管上线后，客户最容易怀疑的问题是：“我和别人共用一张卡，我的微调效果会不会被串味或者变差？”

为了用数据说话，我建了一套自动化比对流水线：每次新适配器发布前，在单租户合并权重模式和动态托管模式下各跑一遍 200 条黄金测试集，比对输出格式合规率、业务指标得分和 logprobs 偏差。

正常情况下，动态托管与合并权重的业务准确率差异应当小于 0.3%；如果偏差超过 1%，多半是 `target_modules` 里漏掉了某个线性层、或者导出权重时 `lora_alpha / r` 缩放系数写错了。

线上运行期间，我们还会用 SQL 定期追踪每个租户版本的显存命中、错误率和平均延迟，一旦某个新版本灰度指标变差，3 秒内就能把路由切回上一版 `lora_name`。

```sql
-- 统计近 6 小时各适配器调用表现与异常率
SELECT
    tenant_id,
    lora_name,
    COUNT(*) AS req_cnt,
    ROUND(AVG(ttft_ms), 1) AS avg_ttft,
    ROUND(AVG(CASE WHEN cache_tier = 'HBM' THEN 100.0 ELSE 0 END), 1) AS hbm_hit_pct,
    ROUND(AVG(CASE WHEN status_code >= 500 THEN 100.0 ELSE 0 END), 2) AS err_pct
FROM lora_serving_logs
WHERE created_at >= NOW() - INTERVAL 6 HOUR
GROUP BY tenant_id, lora_name
HAVING req_cnt >= 50
ORDER BY avg_ttft DESC
LIMIT 25;
```

### 7.2 百租户压测核心指标

上线切全量之前，我按真实业务流量比例回放了 120 个租户的并发压力：24 个高频热租户占 80% 流量，96 个中低频租户随机穿插冷启动切换，输入长度中位数 1,400 Token。

```text
[百租户混跑压测汇总 | 4x A100-80G | Qwen2.5-14B FP16 + max_loras=32]
总压测时长: 30 min | 活跃租户: 120 | 成功请求: 48,920 | 错误率: 0.04%
HBM 槽位命中率: 94.3% | DRAM 温缓存命中: 5.2% | S3 冷回源: 0.5%
热租户 TTFT: P50=148ms, P95=285ms, P99=412ms
冷切换 TTFT: P50=210ms, P99=690ms
单卡平均显存: 66.8 / 80.0 GB | 峰值吞吐: 1,940 tok/s (4 卡合计)
对比独占方案: 显卡节省 84%, 月度算力成本 4.8 万 vs 30~65 万
```

这个数据给产品和老板看的时候，基本一次就过审了。尤其值得留意的是：**哪怕 120 个租户同时混跑，热租户的 P99 首字延迟依然压在 412ms 以内**，完全满足实时对话的体感要求。

## 八、六个高频坑与上线前检查清单

### 8.1 踩过的六个高频深坑

多 LoRA 动态托管看着简单，真搬到生产上细节特别多。下面这六个坑都是我用真金白银和半夜告警换回来的经验。

| 序号 | 高频坑点 | 典型故障表现 | 根因分析 | 正确避坑做法 |
| --- | --- | --- | --- | --- |
| 1 | 忘开热更新开关 | 调加载接口直接报 404/400 | 漏配 `VLLM_ALLOW_RUNTIME_LORA_UPDATING` | 容器环境变量显式设为 true 并加启动自检 |
| 2 | 秩上限不统一 | 个别租户加载失败或显存暴涨 | 客户随意传 `rank=64/128` 适配器 | 平台规范锁定 max_rank=32，超大秩单独分组 |
| 3 | 缺少粘性路由 | 显存命中率掉到 60%，抖动加剧 | 轮询把同租户请求打散到所有副本 | 网关按 `tenant_id` 做一致性哈希路由 |
| 4 | 卸载无引用保护 | 流式回答中途报 500 断流 | LRU 淘汰正在推理中的活跃适配器 | 卸载前检查 in-flight 计数并加 VIP pinned |
| 5 | 缺并发 singleflight | 冷租户突增触发 20 次重复读盘 | 并发请求同时判断未加载并各自拉取 | 按 `lora_name` 加异步分段锁串行加载 |
| 6 | 忘配 startupProbe | 新扩容副本陷入 CrashLoopBackOff | 加载底座超 90 秒被 livenessProbe 强杀 | 配足 300s startupProbe 并扩容 `/dev/shm` |

### 8.2 生产上线前检查清单

每次扩容集群或接入一批新的微调租户之前，我都会顺着这张检查表逐项确认一遍，避免带病上线。

| 检查项 | 验收标准 | 负责人 | 是否阻塞上线 |
| --- | --- | --- | --- |
| 底座与分词器一致性 | 全部适配器校验同 base_model 与 sha256 | 模型工程 | 是 |
| 显存预算核算留余量 | 峰值压测下 GPU 显存占用 ≤ 88% | 推理平台 | 是 |
| 网关越权校验生效 | 篡改 `model` 跨租户调用返回 403 | 安全+网关 | 是 |
| 粘性路由与大租户分片 | 命中率 ≥ 90%，单卡无倾斜过载 | 网关 | 是 |
| 公平调度防饥饿生效 | 单租户突发打满 8 并发不影响邻租户 | 后端 | 是 |
| 精度一致性比对通过 | 动态托管 vs 合并权重偏差 ≤ 0.3% | 算法测试 | 是 |
| 灰度与秒级回滚演练 | 可在 5 秒内切回上一版 `lora_name` | SRE | 是 |
| 早高峰预热任务就绪 | TOP 30 热租户 8:45 自动完成温/热加载 | SRE | 否（优化项） |

回过头看，单底座多 LoRA 动态托管之所以划算，本质上是把“静态垄断硬件”改成了“按热度共享算力”。只要把显存公式算准、把粘性路由和隔离防线焊牢，4 张卡真的能稳稳托起百个行业的专属微调模型。
