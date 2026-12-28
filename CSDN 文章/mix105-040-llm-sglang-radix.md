# SGLang RadixAttention 实战：多轮对话与树状采样加速实测

> 把客服多轮对话 Agent 迁到传统推理引擎后，每轮全量重算 6,000 token 系统提示与历史对话，首字延迟冲到 2.4 秒，A100 算力利用率却只有 18%。
> 迁到 SGLang 启用 RadixAttention 后，同一批流量 TTFT 降到 310 ms，吞吐翻了 3.7 倍；本文复盘压测配置、树状采样共享写法和六个线上大坑。

## 一、多轮对话推理的显存与算力瓶颈

### 1.1 重复前缀吃掉三成算力

我们线上客服 Agent 的对话通常持续 6 到 12 轮，每一轮都会带上 3,500 token 的业务知识库摘要、1,500 token 的回复规范以及历史问答。真正新生成的回复往往只有 80 到 150 个 token。

如果推理引擎每轮都把完整上下文重新做一次 Prefill，那么 95% 以上计算出来的 KV 向量在下一轮立刻被丢掉重算。我在线上采样过 LLM 网关日志，Prefill 阶段占总 GPU 时间的 42%，而这部分几乎全是重复劳动。

更难受的是延迟波动。上下文越长，Prefill 耗时线性增长，当并发请求一起涌入时，新请求的 TTFT 被排队拖到 2 秒以上，前端体验直接崩盘。

自研前缀缓存也不省心。我们试过在应用层拼接哈希后硬塞给推理服务，结果因为 tokenizer 边界差异和动态滑动窗口截断，命中率忽高忽低，维护成本远高于收益。

另外，多轮对话里真正决定用户感知的不仅是总吐字速度，更是每轮首字延迟。只要 Prefill 不能复用历史 KV，哪怕 Decode 阶段再快，用户在输入框发送后仍要干等两秒才能看到第一个字。

### 1.2 三类 KV 缓存方案对比

在决定全面切换 SGLang 之前，我把传统静态缓存、vLLM 分页缓存和 SGLang RadixAttention 放在同一张表里做了评估。多轮对话和树状分支场景对前缀共享粒度要求完全不同。

| 对比维度 | 传统全量重算 | vLLM PagedAttention | SGLang RadixAttention |
| --- | --- | --- | --- |
| 前缀复用单位 | 无（整段重算） | 分页块级（16 token） | 自动前缀树（任意 token 边界） |
| 多分支树状共享 | 不支持 | 需手动构造前缀请求 | 原生共享公共祖先节点 |
| 淘汰策略 | 无缓存 | 块级 LRU 回收 | 树节点引用计数 + LRU 淘汰 |
| 典型多轮 TTFT 降幅 | 基准 | 35%～50% | 72%～86% |

看完表我心里就有数了：PagedAttention 解决的是显存碎片和批处理效率，重点在分页管理；RadixAttention 真正把多个请求的公共前缀组织成基数树，特别适合多轮对话和树状推理这类天然共享祖先的场景。

对比实测里，面对共享 4,000 token 前缀的 32 路并发请求，vLLM 通过前缀块缓存也能拿到一定收益，但当同一句系统提示下派生几十条不同分支时，SGLang 的树形共享优势明显更大。

## 二、前缀树复用与 LRU 淘汰机制

### 2.1 基数树匹配与路径分裂

RadixAttention 的核心思想是把所有已计算完成的 KV Cache 组织成一棵按 token 序列索引的基数树。每个节点存放一段连续 token 对应的 KV 块和子节点指针，根节点代表空前缀。

```mermaid
flowchart TD
    R[Root 空前缀] --> S1[系统提示 3.5K tokens]
    S1 --> U1[用户首轮问题 120 tokens]
    U1 --> A1[助手首轮回复 90 tokens]
    U1 --> U2[用户追问分支 A 85 tokens]
    U1 --> U3[候选项分支 B 85 tokens]
    A1 --> M1[多轮续写 140 tokens]
    U2 --> M2[结束释放引用]
    U3 --> M3[结束释放引用]
```

当一个新请求进入调度器，系统会从根节点开始按 token 序列最长前缀匹配。匹配到共享节点后直接复用已有 KV 页，只把未命中的后缀拼接成新子节点，不需要任何人工声明前缀哈希。

如果新请求在某个节点的中途就分叉，树会在这个 token 位置把原节点一拆为二：父节点保留公共部分，子节点承接剩余后缀，再给新请求挂一个兄弟分支。整个过程在 GPU 页索引层完成，CPU 开销极低。

### 2.2 引用计数与淘汰顺序

缓存不能无限膨胀，否则显存会很快耗尽。SGLang 给每个树节点维护活跃引用计数，正在解码的请求会锁住自己路径上的所有节点，避免被误回收。

请求结束后引用计数归零，节点进入可淘汰候选池。当显存池水位触顶时，调度器按照最近最少使用顺序逐出叶子节点；只要父节点仍被其他分支共享，父节点就不会被提前踢掉。

这个机制在多轮对话里非常贴合业务特征。活跃会话当前路径总是热节点，几分钟前结束的旧对话会从叶子开始剥离，而所有请求共用的系统提示节点由于高频命中往往整晚驻留在显存里。

我在实测中特别注意过 token 边界对齐问题。只要客户端和推理服务端使用同一份 tokenizer，并且换行与空格拼接规则完全一致，基数树就能在几千 token 的共同片段上精准命中。

如果前一千个 token 全部命中，后两百个 token 发生微小差异，增量 Prefill 只需要针对这两百个新 token 分配 KV 页。这种按 token 粒度分裂的能力，正是传统按固定粗块缓存难以做到的地方。

## 三、多轮对话压测环境与基线数据

### 3.1 硬件配置与模型选型

为了避免拍脑袋，我们在内网搭建了双卡 A100 80 GB 和单卡 H800 80 GB 两套压测机，分别覆盖 14B 与 72B 量级模型。测试数据取自脱敏后的真实客服多轮对话日志，共 4,000 条会话。

| 压测项 | 基础配置 | 高并发配置 | 长上下文配置 |
| --- | --- | --- | --- |
| GPU 规格 | 1×A100 80GB | 2×A100 80GB TP=2 | 1×H800 80GB |
| 模型 | Qwen2.5-14B-Instruct | Qwen2.5-72B-Instruct | Qwen2.5-32B-Instruct |
| 共享系统前缀长度 | 4,000 tokens | 4,000 tokens | 12,000 tokens |
| 平均输出长度 | 120 tokens | 120 tokens | 200 tokens |
| 并发请求数 | 32 | 64 | 64 |

模型精度统一使用 FP16，KV Cache 采用 FP8 KV 存储以换取双倍缓存容量。对 32B 以上模型实测，FP8 KV Cache 对业务评测准确率影响在 0.3% 以内，但显存占用直接砍半。

启动服务时我最关心三组参数：显存分配比例、最大并发批大小以及 Radix 缓存开关。下面是经过多轮压测后固化的启动命令。

```bash
python -m sglang.launch_server \
  --model-path /models/Qwen2.5-32B-Instruct \
  --host 0.0.0.0 --port 30000 \
  --tp-size 2 \
  --mem-fraction-static 0.82 \
  --chunked-prefill-size 4096 \
  --max-running-requests 96 \
  --schedule-policy lpm \
  --disable-radix-cache false \
  --kv-cache-dtype fp8_e5m2
```

这里特别强调 `--schedule-policy lpm`，也就是最长前缀匹配优先调度。如果不打开它，并发请求可能交错抢占显存页，导致公共前缀刚被分组又被反复打断。

除了常规参数，冷启动预热同样关键。新实例拉起后前 30 秒如果直接灌满线上流量，缓存树尚未成形，大量冷请求会同时触发全量 Prefill，把显存池和队列一起顶满。

我们的做法是在容器就绪探针通过后，先用 4 组典型业务模板各发 3 次短探测请求，把系统提示和公共工具描述预热进前缀树，等缓存命中率超过 60% 再切正式流量，这一步能把发布瞬间的 P99 毛刺压低一半以上。

### 3.2 冷启动与热前缀吞吐对比

为了量化收益，我用异步 Python 客户端模拟 64 路并发持续跑 10 分钟，分别统计关闭 Radix Cache 和开启缓存后的 TTFT、TPOT 和每秒生成 token 数。

```python
import asyncio, aiohttp, time

SYSTEM = open("system_sop.txt", encoding="utf-8").read()
URL = "http://127.0.0.1:30000/generate"

async def ask(session, msgs):
    text = "\n".join(f"{m['role']}: {m['content']}" for m in msgs)
    body = {"text": text, "sampling_params": {"temperature": 0.2, "max_new_tokens": 128}}
    t0 = time.perf_counter()
    async with session.post(URL, json=body) as r:
        data = await r.json()
    return time.perf_counter() - t0, data.get("meta_info", {})

async def main():
    async with aiohttp.ClientSession() as s:
        msgs = [{"role": "system", "content": SYSTEM},
                {"role": "user", "content": "帮我核对上月发票金额"}]
        lat, meta = await ask(s, msgs)
        print(f"first={lat:.3f}s hit={meta.get('cached_tokens')}")
```

实测结果很直观：关闭 Radix Cache 时 14B 模型平均 TTFT 为 1.38 秒，吞吐 1,120 tokens/s；开启后 TTFT 跌到 210 ms，吞吐升到 4,350 tokens/s。

切换 32B 双卡配置后，开启 Radix 缓存让 P95 TTFT 从 2.42 秒压到 310 ms，整体吞吐提升 3.7 倍。期间观察监控面板，显存里的前缀树常在命中 93% 以上，系统提示段始终不淘汰。

## 四、树状采样与分支前缀共享实测

### 4.1 树状采样调度落地方案

除了多轮对话，我们在复杂工单诊断里引入了树状推理：同一个系统提示和问题背景，同时展开 4 到 8 条候选思路，每条分支独立生成若干步再打分汇总。

如果用普通批处理把这 8 条分支拆成独立请求，前 4,000 token 的公共部分会被计算 8 遍。SGLang 支持把请求组织成树形结构，或通过共享前缀队列在同一个调度周期内对齐执行。

```json
{
  "model": "Qwen2.5-32B-Instruct",
  "text": "系统规范与工单背景...",
  "tree_branches": [
    {"branch_id": "plan_a", "suffix": "方案一：先核查退款流水并冻结订单", "temperature": 0.7},
    {"branch_id": "plan_b", "suffix": "方案二：核对物流签收与赔付条款", "temperature": 0.7},
    {"branch_id": "plan_c", "suffix": "方案三：排查优惠券叠加与重复扣款", "temperature": 0.7},
    {"branch_id": "plan_d", "suffix": "方案四：直接升级人工核账并补录凭证", "temperature": 0.7}
  ],
  "sampling_params": {
    "max_new_tokens": 256,
    "stop": ["</analysis>"]
  }
}
```

客户端组装请求时，把公共上文固定在最左侧，只让分支后缀在尾部变长。调度器利用 `lpm` 策略优先合并同一轮到达的树状分支，一次 Prefill 就能把公共祖父节点算完。

如果业务里分支是串行逐层展开的，比如第一轮选完最优分支后再衍生第二步子分支，则直接把上一轮完整输出带回下一轮请求即可，无需额外协议改造。

在采样策略上，树状分支建议开启较高一点的温度但收紧 `top_p`，让不同分支在语义方向拉开差异，同时避免低概率乱码污染汇总打分。我们对每条分支单独设随机种子并记录在评审日志中，方便事后复现异常结论。

需要注意，树状分支共享的是输入前缀而不是输出分支。当某条分支已经在生成阶段走出不同长度，父节点仍然是共享的，子分支则各自持有不同的生成 KV，不会互相干扰上下文。

### 4.2 分支深度与命中率实测

我们在同一批 12,000 token 复杂工单上测试了不同分支宽度与深度的加速表现，保持每批总输出预算一致，统计整体完成时延与显存缓存命中率。

| 分支宽度 × 深度 | 总请求数 | 缓存命中率 | 平均 TTFT | 总耗时降幅 |
| --- | --- | --- | --- | --- |
| 2 宽 × 2 层 | 4 | 78.4% | 390 ms | 41% |
| 4 宽 × 2 层 | 8 | 85.1% | 365 ms | 58% |
| 4 宽 × 3 层 | 16 | 88.6% | 350 ms | 66% |
| 8 宽 × 2 层 | 16 | 87.2% | 410 ms | 63% |

从数据可以看出，分支越宽，主干前缀复用的摊销收益越明显；但继续扩到 8 宽时，单次并发突然放大，排队延迟开始冒头，平均 TTFT 反而回弹。

因此我们把线上默认树宽度锁在 4、深度不超过 3，并发礼让给主线多轮对话请求。这套配比下，复杂工单平均诊断耗时从 8.6 秒压到了 3.1 秒，且没有牺牲主线体验。

## 五、缓存命中率调优与关键参数

### 5.1 显存水位与淘汰阈值

Radix Cache 调优最忌讳把 `--mem-fraction-static` 拉得太满。早期我试过 0.93，结果前缀树几乎占光空闲显存，新请求的增量 KV 页需要频繁触发淘汰和重算，吞吐反而掉了 18%。

把比例回落到 0.82 之后，前缀缓存占大头，增量解码留出约 18% 的弹性页池，系统在 96 并发下既没有 OOM，也很少出现突发淘汰抖动。

如果集群在跑长上下文推理，还要把 `--chunked-prefill-size` 与显存页大小绑定测算。比如 32,768 上下文的请求如果一次性全量 Prefill，很容易把单步批处理撑爆。

多租户场景下还要警惕缓存污染。如果 A 租户的高频提示词很长，而 B 租户只偶发请求，全局显存池被 A 占满后会频繁把 B 的请求路径挤出去，导致 B 侧体验剧烈抖动。

我的折中方案是按租户等级拆实例，把超大静态系统提示专属的头部租户单独划一台副本，长尾租户混跑在公共池，同时把租户维度的命中率纳入监控大盘，避免只盯集群平均值掩盖局部退化。

### 5.2 多实例路由与前缀亲和

单机 Radix Cache 再猛，流量一旦分到 4 个副本，每条请求随机打到不同实例，公共前缀命中率就会直接被稀释成四分之一。这是上线分布式集群后最隐蔽的性能杀手。

我的解法是在网关层做基于前缀指纹的亲和路由。用系统提示加核心业务模板的哈希值作为一致性哈希键，让相同租户和同套提示词的流量尽量落到固定分组，再配合小半径重试容错。

```lua
local sha = require "resty.sha256"
local str = require "resty.string"
local bal = require "ngx.balancer"

local sys = ngx.req.get_headers()["x-system-template"] or "default-sop"
local tenant = ngx.var.http_x_tenant_id or "public"
local h = sha:new()
h:update(tenant .. "|" .. sys)
local hex = str.to_hex(h:final())
local slot = tonumber(string.sub(hex, 1, 4), 16) % 4
ngx.var.cache_affinity_slot = tostring(slot)
bal.set_current_peer("127.0.0.1", 30001 + slot)
```

配合这套路由后，4 副本集群的全局缓存命中率从无亲和时的 29% 拉回到了 81%，跨实例的调度不均控制在 6% 以内。

### 5.3 关键参数调优基线

下面是压测中验证过、直接落入 Helm 模板的调优参数基线。不同显存规格主要微调显存占比与最大并发数，其余项保持一致。

| 参数名 | 14B 推荐值 | 32B 推荐值 | 影响范围 |
| --- | --- | --- | --- |
| `mem-fraction-static` | 0.85 | 0.82 | KV 缓存池与增量页余量 |
| `max-running-requests` | 128 | 96 | 批处理吞吐与排队时延 |
| `chunked-prefill-size` | 8192 | 4096 | 长上下文首字延迟与抖动 |
| `schedule-policy` | `lpm` | `lpm` | 前缀聚拢命中率 |
| `kv-cache-dtype` | `auto` | `fp8_e5m2` | 显存容量与精度取舍 |

需要提醒的是，调大 `max-running-requests` 并不总是更快。实测超过 128 后，长输出分支会抢占过多解码槽位，短对话的 TTFT P95 从 340 ms 恶化到 620 ms。

显存水位还需要结合 `kv-cache-dtype` 一起看。当把 FP16 切成 FP8 后，相同显存下可容纳的前缀树节点几乎翻倍，但个别敏感数学任务可能出现 0.5% 左右的格式波动，因此我们只在摘要与客服场景默认开启。

## 六、结构化输出与并发限流实践

### 6.1 约束解码与前缀共享

客服 Agent 大量依赖 JSON Schema 约束输出，早期我们把 Schema 文本拼在用户提问末尾，导致每次请求前缀长度不一致，破坏了共享树的后缀对齐。

调整策略后，我们把所有 JSON 约束模板提到系统前缀之前统一排序，或者开启 SGLang 的服务端 `json_schema` 约束，让机器状态机接管格式约束，不在 prompt 里反复写样例。

```yaml
structured_output:
  enabled: true
  mode: json_schema
  schema_ref: schemas/ticket_action_v2.json
  max_retries: 2
  strict_utf8: true
  strip_whitespace_prefix: false

serving_guard:
  max_context_tokens: 16384
  queue_timeout_sec: 20
  prefill_token_quota_per_sec: 45000
```

流水线实测表明，开启服务端约束解码后，非法 JSON 回退率从 4.2% 降到 0.1% 以下；同时由于去掉了 prompt 尾部动态拼接的样例文本，公共前缀树匹配长度增加了 400 多个 token。

在并发入口侧，我们还加了队列超时与 Prefill token 速率双闸门。当排队请求超过 20 秒直接返回降级提示，而不是无限堆积；当集群 Prefill 速率逼近单卡上限时暂停非核心批处理任务，优先把额度留给在线多轮对话。

### 6.2 容器部署与观测指标

SGLang 推理容器对共享内存和 pinned memory 有明确要求。我们曾因忘了挂载大容量 `/dev/shm`，跑半小时就因为 IPC 通信失败退出，因此镜像部署脚本里必须显式检查共享内存容量。

```dockerfile
FROM lmsysorg/sglang:v0.4.6-cu124
WORKDIR /app
COPY system_sop.txt /app/
COPY schemas/ /app/schemas/
ENV PYTHONUNBUFFERED=1
# 启动需挂载: --shm-size=16g --gpus all --ipc=host
# --ulimit memlock=-1 --ulimit stack=67108864
EXPOSE 30000
CMD ["python", "-m", "sglang.launch_server", "--model-path", "/models/qwen", "--port", "30000"]
```

可观测性上，我将推理服务的缓存命中率、树节点数与显存页回收速率按分钟写入 TSDB，定时查询近 15 分钟的分位值，一旦命中率跌破阈值就触发告警。

```sql
SELECT
  time_bucket('1 minute', ts) AS bucket,
  instance,
  avg(cache_hit_ratio) AS avg_hit,
  max(radix_tree_nodes) AS max_nodes,
  percentile_cont(0.95) WITHIN GROUP (ORDER BY ttft_ms) AS p95_ttft
FROM sglang_metrics
WHERE ts > NOW() - INTERVAL '15 minutes'
GROUP BY bucket, instance
HAVING avg(cache_hit_ratio) < 0.65 OR percentile_cont(0.95) WITHIN GROUP (ORDER BY ttft_ms) > 900
ORDER BY bucket DESC;
```

## 七、六个高频坑与排障记录

### 7.1 六个高频避坑实录

RadixAttention 虽然优雅，但如果没有摸清调度和资源边界，线上同样会踩出一堆稀奇古怪的问题。下面六个坑是我们排障一周总结出来的干货。

| 高频坑 | 典型现象 | 根因定位 | 修复方案 |
| --- | --- | --- | --- |
| 动态时间戳打头 | 缓存命中率不足 5% | 系统提示首行拼了当前时间 | 静态固定在系统前部，时间移末尾 |
| 显存分配过高 | 吞吐反降且频繁卡顿 | `mem-fraction-static` 超 0.9 | 回落到 0.82 预留增量页池 |
| jemalloc 泄漏告警 | 运行 48 小时显存缓涨 | 未设 MALLOC_ARENA_MAX | 限制 arena 并开启周期回收 |
| 多副本无亲和路由 | 集群命中率掉到三成 | 轮询把同前缀打散到不同卡 | 网关按模板哈希做一致性路由 |
| 超长单请求饿死短对话 | 短问题 TTFT 飙到 3 秒 | 未限制单批 Prefill 长度 | 开启 chunked-prefill 并调小粒度 |
| 共享内存不足崩溃 | 高并发报 IPC 错误 | 容器默认 /dev/shm 仅 64 MB | 启动参数挂载 `--shm-size=16g` |

其中动态时间戳打头是最常见也最容易中招的失误。哪怕只在 system prompt 第一行插了一句「当前系统时间：2026-12-28 14:00:01」，整棵前缀树从根节点就发生错位，后面的 4,000 token 一个字都复不上。

另一个隐蔽细节是 JSON 字段顺序。有些业务代码用普通字典序列化工具上下文，每次输出的键顺序随手打乱，表面看内容相同，分词后却差之毫厘谬以千里，必须用固定顺序的模板渲染再拼入对话历史。

## 八、上线前检查清单与容量估算

### 8.1 上线前检查清单

每次发布新模型或扩容新机型时，我会按下面六条逐项验收，全部通过才放流量进生产网关。

- 确认系统提示与知识库前缀完全静态，所有时间、用户 ID 等动态变量挪到末尾或独立消息段。
- 确认多轮请求按标准角色顺序拼接，避免中间插入随机排序字段破坏最长前缀匹配。
- 确认 `--schedule-policy lpm` 与 `--disable-radix-cache false` 已生效，压测缓存命中率高于 70%。
- 确认 `--mem-fraction-static` 留有 15% 到 20% 增量余量，且压力峰值下无频繁页回收。
- 确认部署容器正确配置 `--shm-size=16g`、`--ipc=host` 与 `memlock` 上限。
- 确认网关具备基于系统模板哈希的前缀亲和路由、重试熔断和 P95 TTFT 告警。

### 8.2 容量估算与扩容参考

做容量规划时，我会用本机实测的「有效前缀命中率 82%、平均输出 120 token」作为基准估值。以单卡 A100 跑 Qwen2.5-14B 为例，单实例可稳定支撑约 42 QPS 的多轮对话，P95 TTFT 保持在 340 ms 内。

如果换成 TP=2 跑 32B 模型，单副本吞吐约为 21 QPS。需要注意缓存命中率会随流量碎片化小幅下降，实际配置时建议按 75% 命中率做保守折算，并至少预留 1 个冗余副本应对突发流量。

切流上线时我建议保留双引擎影子比对至少三天，把新旧引擎的响应一致性、缓存命中曲线和 P95 延迟并排观察，确认没有异常后再逐步回收旧资源。

从传统推理引擎切到 SGLang 并吃透 RadixAttention 之后，我们既省下了近四成 GPU 卡数，又让客服多轮对话和树状工单诊断变得丝滑稳定。记住一句核心原则：能共享的前缀必须往前放、必须绝对静态。
