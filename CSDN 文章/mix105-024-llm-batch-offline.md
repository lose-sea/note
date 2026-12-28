# 大模型离线批推理实战：吞吐压榨、断点续跑与结果校验

> 线上在线接口跑得挺稳，一到全量离线任务却动辄跑十小时，跑到第 8 小时卡死重来更是家常便饭。
> 把 42 万条工单抽取任务压到 1.8 小时内完成，真正靠的不是单点调大并发，而是连续的吞吐预算、断点账本和严格的结果验收。
> 这篇文章复盘我们在一套 8 卡 H100 集群上落地离线批推理的完整工程方案与踩坑记录。

## 一、离线批推理的吞吐瓶颈定位

很多人把在线推理的配置直接搬到离线任务里，开高并发却发现 GPU 利用率上不去，请求全卡在排队。去年我们接手一个日均 42 万条文档的结构化摘要任务，旧脚本用同步逐条调用，8 卡机器跑了 11 小时只完成 71%。

### 1.1 延迟与吞吐的错位

在线业务优化的是首字延迟和单请求响应时间，离线批处理追求的是单位时间吞吐量和显存带宽利用率。逐条发送请求意味着每次解码只处理 1 条序列，KV 缓存远没吃满显存，GPU 大部分时间都在空等 HTTP 往返。

我们做的第一件事是抓取引擎端指标，发现单请求平均输出 680 token，同步模式下引擎在均值 35% 的步长里处于空闲等待状态。只要让请求在时间维度上重叠，同样的硬件就能多塞进数倍并发。

实测中在线调优常用的低延迟参数反而会伤害离线吞吐。比如为了压低单请求首字延迟，在线往往限制较大批次的预填充；但在离线场景里，允许更激进的预填充批大小和更长的在途队列，才能让 GPU 矩阵单元持续满载。

### 1.2 长尾样本放大效应

另一个隐形元凶是输入长度分布极度不均。我们的 42 万条工单里，85% 的文本不到 1,200 token，却有 0.7% 的超长工单超过 12,000 token。同步分片时只要某个 100 条的批次混进一条超长样本，整批尾部延迟就会被拉长 6 倍以上。

因此离线任务不能按顺序硬切分片，必须在入队前完成长度感知排序或分组，并在调度端单独给长序列留独立配额，避免超长样本把大量短请求堵在队列后面。

我们最终采用了三级长度分桶：2K 以内走高速短序列队列，2K 至 8K 走常规队列，超过 8K 的单独控并发跑长序列通道。仅这一项调整，4 万条样本的端到端耗时就从 22 分钟缩到了 11 分钟。

## 二、连续批处理与调度参数调优

压榨吞吐的核心手段是开启引擎的连续批处理，让新请求可以在旧请求刚结束一个解码步时就立刻补位。我们选用 vLLM 作为推理后端，在压测中逐一调整显存预占、批大小和并发水位。

### 2.1 批大小与序列长度

我们实测发现，盲目把 `max-num-seqs` 从 64 拉到 512 并不会线性涨吞吐，反而因为每个解码步的激活显存和调度开销暴增，导致单步延迟翻倍。配合 `gpu-memory-utilization` 和 `max-num-batched-tokens` 联合调参后，最佳工作点落在每卡 128 至 192 并发区间。

另一方面，开启前缀缓存对包含统一系统提示词和固定模板的离线抽取任务收益非常明显。我们的工单抽取提示词前缀长达 680 token，开启 `enable_prefix_caching` 后这部分预填充只需计算一次，整体吞吐直接多出约 18%。

### 2.2 调度器水位与抢占

当新请求的预填充 token 数超过 `max-num-batched-tokens` 时，引擎会触发抢占并把部分正在解码的请求换出显存，回来还得重算前缀。我们在日志里统计 `preemption` 次数，把它压到总步数的 0.2% 以内作为硬验收线。

如果观察到抢占次数持续偏高，通常有两个方向排查：一是客户端并发投递过猛，短时间涌入大批长提示词；二是 `max-model-len` 设得过大，导致单条序列的 KV 预留过宽，挤压了其余请求的缓存块。针对前者收紧流控，针对后者按 P99 长度重新收敛上限。

另外，在双数据并行实例部署时，切勿只盯着单实例吞吐。我们早期用普通轮询路由把长短请求均匀撒到两个端口，结果两个实例水位不同步，一个频繁突发抢占而另一个半空载。改由客户端根据队列延迟和长度分桶做亲和路由后，整体有效吞吐又稳定提升了约 9%。

```mermaid
flowchart TD
    A["输入全量 JSONL 数据"] --> B["长度分桶与去重编号"]
    B --> C["生成分片清单 manifest.json"]
    C --> D{"检查本地 checkpoint 账本"}
    D -- 未完成分片 --> E["批量投递至 vLLM 推理队列"]
    D -- 全部分片完成 --> J["触发全量结果校验"]
    E --> F["按分片写入临时 JSONL 与 SQL 账本"]
    F --> G{"引擎进程异常或限流?"}
    G -- 是 --> H["按断点游标恢复未入库样本"]
    H --> E
    G -- 否 --> I["分片标记为 completed"]
    I --> D
    J --> K["Schema、截断与重复校验"]
    K --> L["合格数据入库，异常转人工复核"]
```

| 调度参数 | 初始值 | 调优值 | 实测吞吐变化 | 副作用与边界 |
| --- | --- | --- | --- | --- |
| `max-model-len` | 32768 | 16384 | 预填充占用减 46% | 超长样本必须前置分流 |
| `gpu-memory-utilization` | 0.85 | 0.92 | KV 缓存块增加 24% | 需留足系统显存防 OOM |
| `max-num-seqs` | 64 | 192 | 吞吐 +2.4 倍 | 超过 256 步长抖动变大 |
| `max-num-batched-tokens` | 8192 | 16384 | 吞吐 +37% | 过高会偶发抢占增加 |
| 客户端并发连接数 | 64 | 2048 | 消除发送端空等 | 需同步调大 HTTP 超时 |
| 重试退避基数 | 不重试 | 1.0s 起 | 断链失败率降至 0.03% | 最多重试 3 次 |

```bash
#!/usr/bin/env bash
set -euo pipefail

# 8 卡离线批推理服务启动参数
CUDA_VISIBLE_DEVICES=0,1,2,3,4,5,6,7 \
nohup python3 -m vllm.entrypoints.openai.api_server \
  --model /models/Qwen2.5-72B-Instruct-AWQ \
  --served-model-name batch-qwen-72b \
  --tensor-parallel-size 4 \
  --data-parallel-size 2 \
  --quantization awq_marlin \
  --max-model-len 16384 \
  --gpu-memory-utilization 0.92 \
  --max-num-seqs 192 \
  --max-num-batched-tokens 16384 \
  --enable-prefix-caching \
  --disable-log-requests \
  --port 8000 \
  > /var/log/vllm-batch-8000.log 2>&1 &
```

## 三、显存预算与量化精度权衡

离线批处理要在吞吐和输出质量之间取平衡。我们服务的是工单分类、字段抽取和多轮摘要任务，对数值精度不像代码生成那样敏感，但仍然需要用抽样基线验证量化后的质量退化幅度。

### 3.1 权重与 KV 缓存核算

以 72B 模型为例，FP16 权重单卡放不下切分后的模型加 KV 缓存，而且单实例几乎无法提高并发。切换到 AWQ 4-bit 后权重占用从 144GB 降到约 40GB，释放出来的显存全部让给 KV 缓存，单卡可驻留的并发序列直接多了 3 倍。

在预算 KV 缓存时不能只看平均长度。我们按 P95 输入长度加最大输出长度计算上界，再结合显存利用率上限预留 8% 的安全余量，否则一旦混入超长样本就会触发不可恢复的 CUDA OOM。

### 3.2 FP8 与 AWQ 取舍

如果集群是 H100 且模型本身有官方 FP8 权重，优先使用 FP8，吞吐通常比 AWQ 再高 15% 到 20%，且格式遵循性更稳。对于存量 A100 集群或者开源模型缺少原生 FP8 版本时，AWQ 搭配 Marlin 内核是更稳妥的离线选择。

量化之后必须用固定评测集验证字段抽取的精确率和 JSON 合法率。我们曾遇到某一批领域语料上的 GPTQ 量化模型在长尾枚举分类上漂移了 2.7 个百分点，最后通过补充领域校准样本才把偏差拉回 1% 以内。

| 量化方案 | 72B 单实例权重 | 显存并发上限 | 相对 FP16 吞吐 | 质量抽样表现 | 适用离线场景 |
| --- | --- | --- | --- | --- | --- |
| FP16 | 144 GB | 约 24 | 1.0x | 100% 基线 | 高精度审核与评测集 |
| W8A8 FP8 | 72 GB | 约 96 | 2.2x | 99.1% 一致 | H100 批量抽取首选 |
| AWQ 4-bit | 40 GB | 约 160 | 2.6x | 97.6% 一致 | A100 集群高吞吐主力 |
| GPTQ 4-bit | 40 GB | 约 150 | 2.3x | 97.1% 一致 | 生态兼容备选方案 |
| 投机解码加速 | 视配置 | 略降 | 1.5x 至 1.9x | 与主干一致 | 短输出高并发任务 |

```yaml
server:
  host: "0.0.0.0"
  port: 8000
  model_name: "batch-qwen-72b"
  max_model_len: 16384
  gpu_memory_utilization: 0.92
  max_num_seqs: 192
  enable_prefix_caching: true

dispatcher:
  total_workers: 32
  shard_size: 2000
  max_concurrency: 512
  request_timeout_seconds: 180
  retry:
    max_attempts: 3
    backoff_base_seconds: 1.0
  checkpoint:
    sqlite_path: "/data/offline/checkpoints.sqlite"
    flush_every_records: 50
```

## 四、分片任务队列与断点续跑设计

离线任务动辄跑几十万条，任何一次机器重启、OOM 或者驱动抖动都会打断进度。如果不做细粒度断点续跑，每次重跑都要烧掉数小时算力；但断点落盘设计过重，又会被磁盘 IO 拖慢吞吐。

### 4.1 分片清单与游标落盘

我们先把全量输入按固定大小切成分片，比如每片 2,000 条，并为每条记录生成稳定的 `record_uid` 和内容哈希。分片清单在任务启动时固定下来，后续无论重启多少次，所有工作进程都读取同一份清单，保证顺序和幂等。

进度恢复不靠记忆内存游标，而是直接查询 SQLite 或 PostgreSQL 里的完成账本。每个分片写完结果文件后先在文件尾部写入完整行并 `fsync`，再把 `record_uid` 批量写入账本，避免进程崩溃导致半行坏 JSON 污染后续解析。

### 4.2 幂等写入与去重

如果进程在“结果文件已写、账本还没提交”的瞬间被杀掉，恢复时同一批样本会被再次推理。我们在写最终合并文件前按 `record_uid` 取最新成功记录去重，让重复推理变成无害的浪费，而不是最终结果膨胀或串行。

分片文件命名采用“任务 ID 加分片号加尝试序号”的临时后缀，校验通过后再原子重命名为最终文件。这样下游读取数据时永远看不到写入一半的残缺分片，也方便事后排查某次异常重跑究竟产生了哪些副本。

在断点恢复阶段，我们不会简单把所有未完成任务从零重跑，而是先核对每个分片的实际字节行数与账本成功条数。若行数一致则只补提交账本，避免重复推理；若行数缺失则只补跑缺失区间的 `record_uid`。这套检查逻辑把偶发重启后的额外算力损耗压到了 3% 以内。

### 4.3 客户端并发与流控

客户端发包端很容易因为单线程同步循环成为瓶颈。我们用 `asyncio` 配合 `aiohttp` 建立长连接池，同时用信号量限制在途请求数，并给每个请求设置 180 秒超时。客户端每处理完 50 条就把成功结果刷进分片文件并更新账本。

```sql
CREATE TABLE batch_record_ledger (
    job_id TEXT NOT NULL,
    record_uid TEXT NOT NULL,
    shard_id INT NOT NULL,
    status TEXT NOT NULL,
    prompt_tokens INT,
    completion_tokens INT,
    latency_ms INT,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (job_id, record_uid)
);

SELECT r.record_uid, r.shard_id
FROM batch_input r
LEFT JOIN batch_record_ledger l
  ON l.job_id = r.job_id AND l.record_uid = r.record_uid
WHERE r.job_id = $1
  AND (l.status IS NULL OR l.status = 'retryable_fail')
ORDER BY r.shard_id, r.record_uid;
```

```python
import asyncio, aiohttp

async def call_one(sess, sem, url, model, item):
    body = {"model": model, "messages": item["messages"], "temperature": 0.0,
            "max_tokens": 1024, "response_format": {"type": "json_object"}}
    async with sem, sess.post(url, json=body) as r:
        r.raise_for_status()
        ch = (await r.json())["choices"][0]
    return {"uid": item["uid"], "finish": ch["finish_reason"],
            "output": ch["message"]["content"]}

async def run_shard(rows, endpoint, model):
    sem = asyncio.Semaphore(512)
    async with aiohttp.ClientSession(timeout=aiohttp.ClientTimeout(total=180)) as s:
        url = f"{endpoint}/v1/chat/completions"
        return await asyncio.gather(*(call_one(s, sem, url, model, r) for r in rows))
```

## 五、输出结果校验与幻觉拦截

离线推理最怕的是“服务没报错，但结果悄悄坏了”。推理返回 HTTP 200 不代表业务可用，截断 JSON、字段缺失、编造不存在的工单号，都会把脏数据直接带进下游数仓。

### 5.1 格式契约与模式校验

我们在 Prompt 中指定 JSON Schema，并在客户端开 `response_format=json_object`，同时用 `finish_reason` 做第一道闸门。只要 `finish_reason` 是 `length`，说明输出被截断，哪怕能勉强解析也不能放行，必须转入更长 `max_tokens` 的重试通道或标记人工复核。

对于关键业务字段，如订单号、客户 ID 和工单分类枚举，必须做白名单校对。模型偶尔会凭记忆补全一个格式很像但库里不存在的编号，这类幻觉在纯 JSON 校验下完全隐藏，必须结合业务主数据集合做交叉核验。

### 5.2 截断重跑与人工复核

对于少数超长输出样本，我们设置两档补跑：第一档把 `max_tokens` 提到 2048 重跑一次；如果依然截断，则把长文档切块分段总结后再合并。所有仍无法通过校验的样本写入隔离队列，绝不静默丢弃。

| 校验阶段 | 检查内容 | 拦下典型问题 | 实测拦截率 | 处置动作 |
| --- | --- | --- | --- | --- |
| 传输层检查 | HTTP 状态码与超时 | 连接中断、502 网关错 | 0.18% | 指数退避重试 3 次 |
| 结束符检查 | `finish_reason` 非 `length` | 输出截断导致 JSON 残缺 | 1.34% | 提额重跑或分段汇总 |
| 结构契约检查 | JSON 解析与必填字段 | 少字段、类型写错 | 0.61% | 带报错回灌修正 1 次 |
| 事实枚举检查 | ID 与枚举值白名单 | 编造不存在的工单号 | 0.27% | 置灰标记转人工复核 |
| 去重一致性检查 | 按 `record_uid` 去重 | 重跑造成的重复记录 | 0.09% | 保留最新且成功的版本 |

```python
import json

REQ = ("urgency", "category", "order_id", "summary")
URGENCY = {"P0", "P1", "P2", "P3"}

def validate_record(rec, valid_orders):
    if rec.get("finish_reason") != "stop":
        return False, f"truncated:{rec.get('finish_reason')}"
    try:
        data = json.loads(rec["output"])
    except json.JSONDecodeError as e:
        return False, f"json_error:{e.msg}"
    miss = [k for k in REQ if k not in data]
    if miss:
        return False, f"missing:{','.join(miss)}"
    if data["urgency"] not in URGENCY:
        return False, f"bad_urgency:{data['urgency']}"
    if str(data["order_id"]) not in valid_orders:
        return False, f"unknown_order:{data['order_id']}"
    return True, "ok"
```

### 5.3 抽样双盲回评

自动化规则能拦住格式和硬事实错误，却拦不住润色过度或分类漂移。我们每批固定抽取 500 条，交给另一组高精度在线模型或业务同学做交叉复核，把一致率低于 0.94 的提示词版本直接打回调整。

## 六、离线服务部署与监控告警

离线推理虽然对毫秒级延迟不敏感，但对服务稳定性和显存水位非常敏感。一个隐含的显存泄漏或缓存膨胀，往往在两小时后才会以 OOM 的形式集中爆发。

### 6.1 离线服务容器编排

我们把推理引擎和批处理客户端拆成两个独立容器：引擎容器独占 GPU 并固定参数，客户端容器只负责切分、调用、校验和写库。这样即使客户端需要升级校验规则，也无需重启昂贵的大模型实例。

同时客户端侧配置独立进程守护，一旦引擎健康检查连续 3 次超时，就暂停新任务派发并记录当前在途请求编号。等容器拉起并完成健康检查后，按账本恢复那些未落库的 `record_uid`，避免反复把报错请求砸向尚未就绪的端口。

### 6.2 关键监控指标采集

我们采集的指标既包括引擎侧的 KV 缓存使用率、运行中请求数、队列等待数、抢占次数，也包括任务侧的每分钟完成条数、截断率、重试率和落盘进度。只要两份指标同时上报，任何吞吐骤降都能在 2 分钟内定位。

此外，GPU 温度、ECC 错误计数和显存碎片水位也纳入巡检。曾经有一次单卡显存碎片逐步累积，明明空闲显存还剩 6GB，却无法容纳连续 KV 块，最终通过定时健康探测提前重启解决了问题。

告警阈值方面，我们设了三档红线：单分片失败率超过 3% 暂停派发，单次请求重试率超过 8% 提醒排查上游稳定性，引擎排队请求数连续 5 分钟高于 600 则自动触发客户端限流降档，确保问题在拖垮显存前被兜住。

```json
{
  "job_id": "ticket_extract_20261228",
  "total_records": 420000,
  "shard_size": 2000,
  "completed_shards": 173,
  "total_shards": 210,
  "done_records": 346000,
  "ok_records": 343812,
  "quarantined": 618,
  "avg_prompt_tokens": 962,
  "avg_completion_tokens": 248,
  "elapsed_seconds": 5880,
  "throughput_rps": 58.84
}
```

## 七、真实压测数据与调优前后对比

为了验证方案是否真正把机器用到极致，我们在同一天对一台 8 卡 H100 机器做了四轮阶梯压测，每轮固定跑 4 万条真实样例，全部使用相同的离线提示词和校验脚本。

### 7.1 吞吐与显存实测表

第一轮采用旧版同步逐条调用，吞吐只有 11.2 条每秒；第二轮切换 vLLM 连续批处理但未分桶，长尾拉低了整体效率；第三轮加入长度分桶和 AWQ 量化后，吞吐跃升到 68.4 条每秒；第四轮微调批大小和并发上限，最终稳定在 96.5 条每秒。

| 压测轮次 | 推理与调度方案 | 吞吐（条/秒） | 4 万条耗时 | 截断率 | 最终通过率 |
| --- | --- | --- | --- | --- | --- |
| 基线 | 同步逐条请求 FP16 | 11.2 | 59.5 分钟 | 0.42% | 98.9% |
| 阶段一 | vLLM FP16 连续批处理 | 29.6 | 22.5 分钟 | 0.55% | 99.1% |
| 阶段二 | vLLM AWQ 4-bit 加长度分桶 | 68.4 | 9.7 分钟 | 1.21% | 99.3% |
| 阶段三 | 调高并发并启用前缀缓存 | 96.5 | 6.9 分钟 | 1.18% | 99.4% |
| 回归验证 | 阶段三配置加截断重跑 | 93.1 | 7.2 分钟 | 0.04% | 99.7% |

### 7.2 单卡成本收敛结论

按阶段三实际产出折算，42 万条工单全量跑完只需 75 分钟左右，相比最初的 11 小时把总耗时压掉了 88%。虽然启用了量化加截断重跑让单条推理略微多出约 3.5% 的 token 消耗，但总算力账单反而降了六成以上。

回归验证那一轮吞吐略降到 93.1 条每秒，是因为约 1.2% 的截断样本触发了二次长输出重跑，但这部分额外开销换来了 99.7% 的最终通过率，资损和返工成本远低于省下的几分钟推理时间。

值得注意的是，压测里不要把吞吐跑满当作唯一目标。我们特意留出约 12% 的吞吐余量用于应对突发长尾和重跑回放，避免任务在重试高峰时把引擎排队打满，进而引发级联超时。

## 八、六个高频坑与上线前检查清单

离线批推理看起来只是“写个循环调接口”，真正跑大规模数据时，数据落盘、引擎生命周期和校验盲区处处是暗礁。下面这六个坑都是我们在线上实打实交过学费的。

### 8.1 六个高频踩坑实录

最惨烈的一次事故发生在压测平稳后的第三天：分片输出用普通文本追加写，机器突然断电导致最后一行 JSON 只剩半截，下游解析直接报错退出，整批 30 万条任务白跑。后来改成先写临时文件行并 `fsync`，再提交 SQL 账本，问题彻底消失。

还有一个容易被忽略的细节是日志打印太频繁。早期为了排查问题打开了完整请求日志，单日写了 120GB 日志，把宿主机磁盘打满导致落盘失败。现在生产默认关闭逐条请求日志，仅按分片记录汇总指标和采样错误样例。

| 高频坑 | 现场表现 | 根因分析 | 修复动作 |
| --- | --- | --- | --- |
| 同步循环调接口 | GPU 利用率不足 40% | 请求无法在时间上重叠 | 异步连接池加高并发投递 |
| 长文本混在短批次 | 批次 P99 耗时飙升 | 解码步被最长样本牵制 | 入队前按 token 长度分桶 |
| 忽略 `finish_reason` | 下游频繁 JSON 解析失败 | 输出截断仍当成功入库 | 校验 `stop` 并触发加长重跑 |
| 断电写出半行 JSON | 恢复后整批解析报错 | 直接追加写未原子刷盘 | 批量写入加 `fsync` 与账本提交 |
| 未做重跑去重合并 | 最终文件重复条数暴涨 | 崩溃窗口导致记录双写 | 按 `record_uid` 取最新成功记录 |
| 开满并发无流控 | 引擎频繁抢占响应超时 | 预填充 token 超过步长上限 | 信号量限流并留出 12% 余量 |

### 8.2 上线前检查清单

每次新模型或新提示词准备跑十万级离线任务前，我们都会先用 1,000 条真实分布样本做灰度演练，确认下面每一项全部达标后再放开全量队列。

- 输入数据已按 token 长度分桶，超长样本单独走低并发通道。
- 推理服务已开启连续批处理、前缀缓存，并记录抢占步数占比。
- `finish_reason`、JSON 结构、必填字段和业务白名单四层校验全部启用。
- 分片输出采用临时文件加 `fsync` 方式落盘，进度账本可支撑精确断点续跑。
- 合并阶段按 `record_uid` 幂等去重，异常脏数据单独进隔离队列而非丢弃。
- 并发池设有信号量上限和超时退避，单任务失效率超过 1% 自动告警暂停。
- 每批保留 500 条人工或强模型抽检样本，一致率低于 0.94 阻断交付。

```sql
SELECT
    job_id,
    COUNT(*) AS total_records,
    SUM(CASE WHEN status = 'ok' THEN 1 ELSE 0 END) AS ok_records,
    ROUND(AVG(latency_ms)::numeric, 1) AS avg_latency_ms,
    ROUND(SUM(prompt_tokens + completion_tokens) / 1000000.0, 3) AS total_m_tokens
FROM batch_record_ledger
WHERE job_id = 'ticket_extract_20261228'
GROUP BY job_id;
```

```dockerfile
FROM vllm/vllm-openai:v0.6.4
ENV VLLM_WORKER_MULTIPROC_METHOD=spawn \
    PYTHONUNBUFFERED=1

WORKDIR /workspace
COPY batch_runner.py validate_output.py /workspace/
COPY prompts /workspace/prompts

EXPOSE 8000
CMD ["python3", "-m", "vllm.entrypoints.openai.api_server", \
     "--model", "/models/Qwen2.5-72B-Instruct-AWQ", \
     "--tensor-parallel-size", "4", \
     "--data-parallel-size", "2", \
     "--max-model-len", "16384", \
     "--max-num-seqs", "192", \
     "--enable-prefix-caching"]
```
