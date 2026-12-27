# vLLM 前缀缓存实战：Prefix Caching 命中率与显存收益

> 去年双十一前，我们把智能客服迁移到 Qwen2.5-32B + vLLM，压测刚过 12 并发，首字延迟（TTFT）就从 0.4 秒飙到 3.1 秒。
> 抓了一批真实请求体才发现，每条请求前面都带着 2,600 个 token 的固定系统提示词和工具定义，算力全浪费在重复预填充上了。
> 开启 Automatic Prefix Caching 并修掉两个路由和提示词暗坑后，命中率拉到 84%，TTFT P95 直接砍掉三分之二。

这篇文章把那次优化的完整思路、参数取舍、命中率治理与显存收益测算摊开讲清楚。所有数据都来自我线上 A100-80GB 集群的实测，不吹理论极限，只给能直接抄作业的工程结论。

## 一、长提示重复预填充的隐性账单

### 1.1 客服峰值的延迟事故

当时我们的客服 Agent 每轮对话都要拼装四段内容：角色约束、14 个业务工具的 JSON Schema、退换货 SOP 摘要，最后才是用户这句话。前三段加起来约 2,600 token，真正变化的用户问题往往只有 40～120 token。

也就是说，GPU 每接一次请求，有超过 95% 的 Prefill 计算量都在反复重算同一段文本，算出几乎一模一样的 KV Cache，用完再立刻丢掉。并发一上来，Scheduler 的 prefill 队列立刻堵车，连带着正在流式吐字的 decode 请求也被拖卡顿。

那晚我们原本以为是显卡不够，差点申请再扩 4 张 A100。好在先跑了一轮 Nsight 和请求采样，看清了大头耗时全在重复计算相同前缀上。

### 1.2 重复预填充的成本账

在多轮对话、RAG 固定背景、批量文档提取和 Agent 工具调用这四类场景里，重复前缀是绝对常态。算一笔简单账就能看出它的浪费程度。

假设单次请求固定前缀 2,500 token，QPS 为 20，每小时就是 7.2 万次请求，相当于 GPU 无意义地重算了 1.8 亿个输入 token。这些本可以用于并发吞吐的显存带宽和 Tensor Core 算力，全被白白烧掉了。

打开 Prefix Caching 后，系统会按固定大小的 KV block 记录已完成计算的前缀哈希。后续请求只要头部文本逐 token 匹配且对应 block 还在显存池里，就能直接复用 KV 张量，跳过整段 Prefill，直接算后面新出现的尾巴。

更关键的是，这项收益在长输入、短输出场景里会被放大得最明显。如果用户每次只生成两百来个字，却要塞进三千字背景材料，省下预填充时间几乎等于把整体响应速度拉快了一个档位。

## 二、分页哈希与缓存复用底层原理

### 2.1 分块哈希与前缀链

vLLM 的 Automatic Prefix Caching（APC）建立在 PagedAttention 的逻辑块之上。默认每个块大小 `block_size` 为 16 个 token，只有**填满的完整块**才会被计算哈希并登记到共享缓存表中。

哈希值不是孤立算当前块的，而是把“上一块的哈希值 + 当前块的 token ID 列表”连在一起做摘要。这样天然保证了前缀链条的唯一性：哪怕第 2 个块内容一样，只要第 1 个块差了一个标点，后面所有块的哈希都会全变。

```mermaid
flowchart TD
    A["新请求 Token 序列"] --> B["按 block_size=16 切分"]
    B --> C{"计算 Block 链哈希"}
    C -->|"命中显存 BlockPool"| D["复用已有 KV 张量"]
    D --> E["引用计数 +1 跳过 Prefill"]
    C -->|"某块首次未命中"| F["仅计算剩余 Suffix Prefill"]
    F --> G["写入新 KV Block 并登记哈希"]
    E --> H["进入 Decode 阶段流式输出"]
    G --> H
    G -->|"显存水位紧张"| I["按 LRU 驱逐 ref_cnt=0 的旧块"]
```

这种设计带来一个很优雅的副作用：缓存池和正常请求共用同一块 KV 显存池，不会额外划死一块静态空间浪费掉。当某块不再被任何活跃请求引用（`ref_cnt == 0`）时，它只是被挂到空闲 LRU 队列末尾，需要显存时再优先淘汰最久未命中的前缀块。

### 2.2 缓存未命中的三类根因

很多人开了 `--enable-prefix-caching`，看监控却发现命中率只有 15% 甚至接近 0%。根据我排查过的十来个业务线，绝大多数失效都离不开三个根因。

- **前缀首部混入动态内容**：比如把 `当前时间: 2026-11-18 14:03:22`、`request_id` 或随机用户昵称放在 system prompt 最前面，一个 token 变化直接令整条哈希链雪崩。
- **分词边界与尾部不足整块**：提示词末尾夹杂了不可见空白或不同换行，导致相邻请求 token 切分错位；或者固定前缀长度凑不满 16 的整数倍，最后残余 token 无法复用。
- **负载分发随机打散**：多副本部署时，网关使用简单轮询把同一租户或同一会话的请求随机扔到不同实例，各自热各自的前缀，整体命中率直接除以副本数。

理解了这三点，后面做优化其实就是围绕“让哈希对得齐、让请求落得准、让块活得久”三件事展开。

## 三、启动参数与多场景配置取舍

### 3.1 核心开关与块大小选择

在 vLLM 0.6 及以上版本里（V1 引擎默认行为也有所差异，建议显式声明以免升级踩坑），打开前缀缓存的核心参数很干净。下面是我线上跑 Qwen2.5-32B-AWQ（双卡 A100 80GB）的生产启动脚本。

```bash
python3 -m vllm.entrypoints.openai.api_server \
  --model /models/Qwen2.5-32B-Instruct-AWQ \
  --served-model-name qwen32b-cs \
  --tensor-parallel-size 2 \
  --enable-prefix-caching \
  --block-size 16 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 16384 \
  --max-num-batched-tokens 8192 \
  --max-num-seqs 128 \
  --enable-chunked-prefill \
  --port 8000
```

这里有三个容易纠结的参数。首先是 `--block-size 16`，它决定了最小复用粒度：设 8 会让元数据管理开销变大、哈希查表略慢；设 32 会让短前缀场景出现更多“尾块浪费”。实测中文对话和 Agent 场景下，**16 是最稳妥的默认值**。

其次是 `--enable-chunked-prefill`，强烈建议与前缀缓存同时打开。即使部分请求发生 cache miss，超长提示也能被拆成小块混排进 decode batch，避免单条长请求卡死全场流式延迟。

### 3.2 显存利用率水位控制

`--gpu-memory-utilization` 直接决定了模型权重之外，还能留多少显存给 KV Cache 缓存池。KV 池越大，能同时常驻的租户系统提示词和文档前缀就越多，LRU 抖动就越少。

| 参数项 | 保守档（低风险） | 推荐档（线上默认） | 激进档（高命中优先） | 取舍说明 |
| --- | --- | --- | --- | --- |
| `gpu_memory_utilization` | 0.80 | 0.90 | 0.94 | 超过 0.95 易在并发突增时触发 CUDA OOM |
| `block_size` | 16 | 16 | 16 / 32 | 32 仅适合超长固定文档（>8K token） |
| `max_model_len` | 8192 | 16384 | 32768 | 调大并不直接扣显存，但须配合并发上限评估 |
| `max_num_seqs` | 64 | 128 | 256 | 过高会导致活跃 `ref_cnt>0` 块挤占可复用缓存 |
| `prefix_caching_hash_algo` | `builtin` | `builtin` | `sha256` | 高安全跨租户场景可用 sha256 降低哈希碰撞风险 |

在 Kubernetes 里部署时，一定别忘了给 Pod 挂足够大的 `/dev/shm`（至少 8 GiB），否则多卡 NCCL 通信会直接报 bus error。下面是我常用的 Deployment 核心片段。

此外，如果集群里同时跑了不同长度档位的业务，建议拆成短上下文池和长上下文池独立部署，而不是混塞在同一个实例里。这样短请求不会被超长前缀挤出缓存，显存规划也更容易按真实分布对齐。

```yaml
spec:
  containers:
    - name: vllm
      image: vllm/vllm-openai:v0.7.3
      args: ["--model=/models/qwen32b", "--tensor-parallel-size=2",
             "--enable-prefix-caching", "--gpu-memory-utilization=0.90"]
      resources:
        limits: { nvidia.com/gpu: "2", memory: "64Gi" }
      volumeMounts:
        - { name: dshm, mountPath: /dev/shm }
  volumes:
    - name: dshm
      emptyDir: { medium: Memory, sizeLimit: 16Gi }
```

## 四、提升缓存命中率的提示词设计

### 4.1 静态段落置顶与对齐

开启参数只完成了 30% 的工作，剩下 70% 的命中率差距全藏在提示词拼装顺序里。正确姿势遵循一个死规则：**变化频率越低的内容越靠前，变化频率越高的内容越靠后**。

推荐按以下五层从前到后拼装：

1. 全局不变的系统规则与角色定义；
2. 固定顺序的工具 JSON Schema（按工具名和字段名排序）；
3. 低频更新的租户知识库或业务 SOP 文档；
4. 历史多轮对话消息（仅追加，不改写前面轮次）；
5. 本轮动态变量（当前时间、trace_id、用户新问题）。

特别提醒多轮对话里一个常见坏习惯：有些框架每轮都会去“摘要压缩”前两轮，或者在旧消息里插入新的时间戳注解。只要动了历史第 1 轮的一个字，整段对话的 KV Cache 就会彻底作废，宁可保留原始历史到窗口上限再整批滑动截断。

### 4.2 剔除隐式动态字段

Python 拼装 JSON Schema 时，字典顺序、缩进空格或者 `datetime.now()` 都是隐形的命中率杀手。我写了一个轻量校验小工具，在发请求前把静态前缀稳定序列化，并顺手检查两个请求的公共前缀能对齐多少个 block。

```python
import json, hashlib

def canonical_prefix(sys_p: str, tools: list[dict], kb: str) -> str:
    ordered = sorted(tools, key=lambda x: x["function"]["name"])
    t_str = json.dumps(ordered, ensure_ascii=False,
                       sort_keys=True, separators=(",", ":"))
    return f"{sys_p.strip()}\n[TOOLS]\n{t_str}\n[KB]\n{kb.strip()}"

def check_align(a: list[int], b: list[int], blk: int = 16) -> dict:
    same = 0
    for x, y in zip(a, b):
        if x != y: break
        same += 1
    n = same // blk
    h = hashlib.md5(str(a[:n * blk]).encode()).hexdigest()[:8]
    return {"same": same, "blocks": n, "hash8": h}
```

上线前我用这个脚本抽样比对了 100 对同一租户的真实请求，立刻揪出了两个 bug：一是某个 SDK 每次序列化 `tools` 时会附带随机的 `id` 字段，二是知识库拼接末尾偶尔多了两个换行符。修掉这两处后，同副本命中率直接从 29% 蹿到了 78%。

下面顺手附上一份规范化请求体样本，把动态时间戳和请求标识统统挪到最后一条 user 消息尾部，并在 response 侧留好观察字段。

```json
{
  "model": "qwen32b-cs",
  "temperature": 0.2,
  "max_tokens": 512,
  "messages": [
    { "role": "system", "content": "<稳定系统提示词+排序后工具Schema+租户SOP>" },
    { "role": "user", "content": "退货邮费谁承担？\n[ctx_time=2026-11-18T14:20]" }
  ],
  "stream": true,
  "stream_options": { "include_usage": true }
}
```

## 五、路由粘性与多副本缓存亲和

### 5.1 轮询分发带来的抖动

单实例跑通之后，一扩成 4 个副本，命中率往往又会断崖式下跌。原因很简单：Nginx 默认 round-robin 会把同一个企业客户连续 4 轮对话平均撒给 4 个 Pod，结果每个 Pod 都在冷启动同一份 3,000 token 的知识库前缀。

最立竿见影的解法是在网关层做**前缀亲和路由**（sticky / prefix-aware routing）。不用上复杂的分布式 KV 同步集群，只要让网关读取 `X-Tenant-ID` 或 `X-Cache-Hint` 请求头，用一致性哈希把同前缀请求固定落到同一副本即可。

当然，亲和路由也有副作用：某个头部大客户突然发起批量任务时，对应的单个实例可能率先排队。因此生产里必须同时配合健康探测和队列深度熔断，宁可让一小部分溢出流量暂时降级到次选节点，也不要把单个副本拖进超时雪崩。

除了按租户分流，还可以把共享同一份大型知识库或工具定义的不同小客户归到同一个逻辑分片里。这样既避免了小客户各自冷启动缓存块，又把多副本的显存热池利用效率进一步拉高。

### 5.2 租户前缀粘性路由

我们在 OpenResty 网关里加了一段十几行的 Lua 逻辑：优先按业务传入的 `X-Prefix-Key`（例如 `tenant_id + sop_version`）计算哈希选择上游，若某个大客户流量突增超过单副本水位，再退化到双节点候选（Power of Two Choices）分散压力。

```lua
-- OpenResty balancer_by_lua_block 简化示例
local ngx = require("ngx")
local key = ngx.req.get_headers()["X-Prefix-Key"]
         or ngx.req.get_headers()["X-Tenant-ID"]
         or ngx.var.remote_addr

local backends = { "10.0.1.11:8000", "10.0.1.12:8000",
                   "10.0.1.13:8000", "10.0.1.14:8000" }
local h = ngx.crc32_long(key)
local idx = (h % #backends) + 1
-- 在实际生产中接入 resty.balancer 并结合健康检查自动剔除故障节点
local ok, err = require("ngx.balancer").set_current_peer(backends[idx])
if not ok then
    ngx.log(ngx.ERR, "set_current_peer failed: ", err)
    return ngx.exit(502)
end
```

配合下游长连接和流式输出不缓冲，Nginx 侧也要记得关掉 `proxy_buffering`，否则首字延迟会被网关缓冲吃掉一大截，白白抵消掉前缀缓存带来的 TTFT 收益。

```nginx
upstream vllm_pool {
    keepalive 64;
    # balancer_by_lua_block 在此挂载前缀亲和选点
    server 127.0.0.1:1 down;
}

server {
    location /v1/chat/completions {
        proxy_pass http://vllm_pool;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_read_timeout 120s;
    }
}
```

三种路由策略在 4 副本集群上的实测表现差异非常悬殊，我整理了一张对比表供选型参考。

| 路由策略 | 前缀命中率 | 单副本负载偏斜 | 热点容灾能力 | 适用场景 |
| --- | --- | --- | --- | --- |
| 默认 Round-Robin | 24% | 极低 | 强 | 短提示、无固定前缀的闲聊业务 |
| 纯一致性哈希（按租户） | 83% | 中（大客户集中） | 中 | 租户量级均匀、中长固定前缀 |
| 一致性哈希 + 过载双选 | 79% | 低 | 强 | 存在头部大客户、追求稳定 P99 |

## 六、显存收益评估与淘汰策略调优

### 6.1 单卡块容量测算方法

很多同学担心“开 Prefix Caching 会不会把显存撑爆”。其实正好相反：共享相同前缀后，并发相同请求时原本要重复存 10 份的 KV Cache 现在只存 1 份，**活跃并发显存占用大幅下降**。

真正需要注意的容量边界是“能同时热存多少套不同前缀”。以 Qwen2.5-32B（GQA，64 层，`kv_heads=8`，`head_dim=128`，FP16 KV）为例，每个 token 的 KV 字节数为 $2 \times 64 \times 8 \times 128 \times 2 = 262{,}144$ 字节，即约 **256 KB/token**。

一段 2,500 token 的租户前缀占显存约 625 MB。双卡 A100-80GB（共 160 GB）扣除 32B AWQ 权重（约 20 GB）与激活/缓冲开销后，若 `gpu_memory_utilization=0.90`，实际可用于 KV 池的显存高达约 110 GB，理论上可同时热驻约 170 套互不相同的 2.5K token 租户前缀。

但如果是 FP16 全精度权重（64 GB）或更大并发长上下文场景，KV 池缩水到 60 GB 左右，若同时有 200 个长尾租户轮流来访问，就会发生经典的 **cache thrashing（缓存抖动）**——刚算完存进去就被 LRU 踢掉，命中率不升反降。

遇到这种苗头，最划算的止血动作往往不是直接加卡，而是先评估模型量化档位。从 FP16 切到 AWQ 或 FP8 之后，权重显存直接减半，释放出来的几十 GB 全变成了 KV 缓存池，命中率和并发上限会同步上涨一大截。

另一个容易忽视的杠杆是把极低频的长尾文档和热门共用系统规则拆开治理。高频热点前缀值得稳稳留在显存里吃满复用收益，而每天只查一两次的冷门超长文档，与其挤占热池引发频繁淘汰，不如通过路由标签隔离到独立队列处理。

### 6.2 命中率与收益对比表

下面是我们客服集群（Qwen2.5-32B-AWQ，2×A100-80GB，固定前缀约 2,600 token，输出约 240 token，压测并发 32）在优化前后的真实对照数据。

| 测试阶段 | 前缀命中率 | TTFT P50 | TTFT P95 | 吞吐（req/s） | 活跃 KV 显存峰值 |
| --- | --- | --- | --- | --- | --- |
| 基线（关闭 APC） | 0% | 1,420 ms | 3,180 ms | 11.4 | 74.2 GB |
| 仅开 APC（未改提示词与路由） | 26% | 1,090 ms | 2,540 ms | 14.8 | 62.6 GB |
| 修复动态前缀 + 稳定序列化 | 61% | 640 ms | 1,460 ms | 22.1 | 44.5 GB |
| 叠加网关租户前缀亲和路由 | 84% | 340 ms | 960 ms | 29.7 | 31.8 GB |

数据摆在眼前：仅仅把开关打开，其实只拿到了不到三成的红利；真正把 TTFT P95 从 3.18 秒压到 0.96 秒、活跃 KV 峰值显存省掉 57% 的，是后面的“提示词治理 + 路由亲和”组合拳。

顺带提一个取舍：如果业务是 100% 一次性短文本（比如无背景的单句翻译，输入不到 100 token），开 APC 反而可能带来 2%～4% 的哈希查表微弱开销，这种模型池直接关掉即可。

## 七、指标观测与故障定位排查法

### 7.1 核心指标与告警阈值

线上排查 Prefix Caching，别靠猜，直接抓 vLLM `/metrics` 端点暴露出来的 Prometheus 指标。不同版本的指标名略有演进（例如旧版 `gpu_prefix_cache_hit_rate` 与新版计数器 `prefix_cache_hits_total` / `prefix_cache_queries_total`），升级后记得核对一眼。

```text
# vLLM /metrics 关键快照样例（按实例采集）
vllm:prefix_cache_queries_total{model_name="qwen32b-cs"} 1.248e+06
vllm:prefix_cache_hits_total{model_name="qwen32b-cs"}    1.048e+06
vllm:gpu_cache_usage_perc{model_name="qwen32b-cs"}       0.71
vllm:num_requests_running{model_name="qwen32b-cs"}       28
vllm:num_requests_waiting{model_name="qwen32b-cs"}       2
vllm:num_preemptions_total{model_name="qwen32b-cs"}      0
```

上面这组数字看着非常健康：实时累计命中率 `1.048 / 1.248 = 84.0%`，KV 显存占用率 71%（留有足量空间容纳突发长尾），`num_preemptions_total` 为 0 说明没有触发请求抢占重算。

平时我重点盯四条告警线：命中率 15 分钟均值低于 50%（大概率上游改了提示词模板）、`gpu_cache_usage_perc` 持续高于 0.92（警惕 LRU 抖动与抢占）、`num_preemptions_total` 出现连续增长、以及各副本间命中率极差超过 25 个百分点（说明网关粘性路由偏斜或失效）。

### 7.2 离线日志回放排查法

遇到“昨天命中率 82%，今天突然掉到 35%”的故障时，光看 Prometheus 只能确认现象，真正定因还是要查业务调用日志表。下面这条 SQL 是我排查版本发布回归时的常用模板。

```sql
-- 按提示词模板版本与路由副本对比命中率与 TTFT
SELECT
    prompt_ver,
    upstream_pod,
    COUNT(*) AS req_cnt,
    ROUND(AVG(cached_tokens * 1.0 / NULLIF(prompt_tokens, 0)) * 100, 1) AS hit_pct,
    ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY ttft_ms)) AS ttft_p95_ms
FROM llm_request_log
WHERE ts >= NOW() - INTERVAL '6 hours'
  AND model = 'qwen32b-cs'
GROUP BY prompt_ver, upstream_pod
HAVING COUNT(*) >= 100
ORDER BY prompt_ver DESC, hit_pct ASC;
```

有一次发版后命中率腰斩，用这条 SQL 三分钟就锁定了真相：新发布的 `prompt_ver=v2.4` 里，某位同事顺手把灰度实验 ID 放进了 `system` 提示词的第一行。回滚这一行位置后，曲线十分钟内就拉回 83%。

从那以后，我给 CI 流水线补了一条自动化守门检查：每次合并提示词模板改动，都会拿同一租户的五组回放请求跑一遍前缀对齐脚本，只要前两百个 token 意外出现动态差异，直接拦下合并请求并提示负责人修正。

## 八、六个高频坑与上线前检查清单

### 8.1 上线前高频踩坑复盘

前后折腾了三个月，我把团队在 Prefix Caching 上最容易栽跟头的六个坑整理成对照表，遇到异常优先对号入座。

| 编号 | 高频坑现象 | 根因分析 | 解决做法 |
| --- | --- | --- | --- |
| 1 | 开了开关命中率仍低于 10% | `system` 首部混入时间戳、`request_id` 或随机字段导致哈希链全断 | 动态变量统一后移到最后一条 user 消息尾部 |
| 2 | 单机压测 80%，上线 4 副本跌至 20% | 网关轮询把同租户请求打散到不同副本，各实例各自预热 | 引入按 `tenant_id + sop_ver` 的一致性哈希亲和路由 |
| 3 | 工具定义相同却反复 cache miss | Python JSON 序列化未排序键名或附带随机调用 ID | 使用 `sort_keys=True` 固定排序工具列表与字段顺序 |
| 4 | 高峰期显存占用 96% 且吞吐抖动 | 多租户长尾前缀远超 KV 池容量，引发频繁 LRU 抖动与抢占 | 降低权重精度（如 AWQ/FP8）或增大 KV 显存配比、限制低频长尾 |
| 5 | `vllm` 升级后告警面板全部断流 | 不同大版本间指标名从 gauge 变成 hits/queries counter | 升级前对比 `/metrics` 样例，同步更新 PromQL 比例公式 |
| 6 | LoRA 多适配器混跑命中率异常 | 开启 APC 时若未验证当前版本对 LoRA 前缀隔离策略，易错配或降效 | 固定核对 vLLM 发行说明，对高安全多租户启用独立哈希隔离 |

### 8.2 生产环境检查清单

在把 Prefix Caching 正式推上核心流量之前，建议逐条勾选验证以下检查项，每项最好都留一份压测对比截图归档。

- [ ] **显式参数声明**：启动命令显式带上 `--enable-prefix-caching`、`--block-size 16`、`--enable-chunked-prefill`，并结合实际显存设定 `--gpu-memory-utilization`。
- [ ] **提示词分层规范**：已审查所有调用方，确认系统规则、工具 Schema、知识库文档置于头部，时间、trace_id、用户变量全部沉到末尾。
- [ ] **序列化稳定校验**：使用脚本对同租户多条真实样本做公共前缀 token 对齐检查，保证公共部分占满完整 block 且无随机键序。
- [ ] **网关亲和与不缓冲**：多副本集群已开启前缀粘性路由，同时关闭 Nginx `proxy_buffering`，避免吞吐与 TTFT 收益被网关抵消。
- [ ] **KV 容量与共享内存**：已估算单前缀 KV 显存开销与热点租户数，确认不会频繁 thrashing，K8s 已挂载 ≥8 GiB `/dev/shm`。
- [ ] **观测与版本回归**：Prometheus 已接入命中率、`gpu_cache_usage_perc` 和 `num_preemptions_total`，业务日志落盘 `prompt_ver` 与 `cached_tokens`。
- [ ] **收益基准复核**：已完成“关 vs 开 vs 治理后”三组同并发压测，确认 TTFT P95、吞吐与 KV 显存峰值达到预期收益。
