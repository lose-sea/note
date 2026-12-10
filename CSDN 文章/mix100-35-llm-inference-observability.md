# 大模型推理服务可观测性实战：TTFT、TPOT 与 GPU 利用率监控看板

> 用户只说“模型卡顿”，你却先查 QPS 和平均延迟？在流式大模型服务里，首字迟迟不出、逐字吐得忽快忽慢、GPU 空闲却队列爆满，都是传统监控看不见的角落。本文用 TTFT、TPOT、ITL P99 与 goodput 串起 vLLM、DCGM、Prometheus、Grafana 与 Tracing，给出一套能直接照抄的落地方案。

## 一、为什么 QPS 与平均延迟会骗人

### 1.1 流式请求为何特殊

传统 Web 服务的一个请求通常经历“接收请求—处理—返回完整响应”三个阶段，响应时间是一个相对完整的闭环。大模型流式推理不是这样：客户端发起请求后，服务端先做排队与 prefill，然后逐步 decode 并通过 SSE 或 WebSocket 一段段吐 token。用户感知被拆成了至少两段——等多久才看到第一个字，以及后续文字是否稳定流出。

这意味着同一个 QPS 数字可能对应完全不同的体验。假设两个服务每分钟都完成 600 次请求，A 服务平均 2 秒返回全部内容，但首字要等 1.8 秒；B 服务首字 0.2 秒出现，随后用 1.8 秒稳定输出。平均延迟接近，用户的体感却天差地别：A 像卡死，B 像在思考。只盯平均延迟，会把“首字慢”这个最致命的问题平均掉。

推理存在 prefill 与 decode 两种形态：prefill 处理 prompt，计算密集，决定首字；decode 逐个生成 token，访存密集，决定每字速度。把两者揉成“请求耗时”，无法指导优化。

### 1.2 好吞吐比 QPS 更真实

QPS 只回答“服务端收到了多少请求”，不回答“多少请求真正满足了体验目标”。在大模型场景里，一个返回 200 但首字等了 8 秒的请求，对产品而言就是失败；一个中途断流、只输出半句的响应，也不该算成功。因此我们更需要 goodput：单位时间内满足 SLO 的有效请求数或占比。

一个可落地的口径是：请求同时满足 TTFT P95 低于阈值、TPOT P99 低于阈值、ITL P99 低于阈值、无 5xx 与超时、输出 token 数达到预期下限，才计入 goodput。比如某服务峰值 QPS 为 120，但其中 18 个请求首字超过 2 秒、6 个请求中途超时，那么它的业务 goodput 只有 96/120=80%。如果只看 QPS，团队会误以为系统满血运行。

goodput 把容量、体验与正确性绑在一起：扩容后 TTFT 下降，goodput 上升；激进批处理让 GPU 利用率变高但 TPOT 恶化，goodput 反而下降。这比单纯追 QPS 更接近产品价值。

## 二、核心指标定义与业务解读

### 2.1 TTFT 与排队时间

TTFT（Time To First Token）是从请求被服务端接受到第一个 token 返回给客户端的时间。它是流式体验的第一道门槛。TTFT 不是一个单一耗时，而是至少由四段组成：请求在队列中的等待时间、调度与批次组装时间、prompt 的 prefill 计算时间、第一个 token 的网络与序列化开销。

排障时最忌讳把 TTFT 直接等同于“模型慢”。如果 `vllm:num_requests_waiting` 持续上涨而 GPU 利用率并不高，通常是并发配置、最大 batch、KV cache 或调度策略导致请求排队；如果队列很短但 TTFT 仍然高，就应转向 prefill 长上下文、chunked prefill 开关、attn 后端或 tokenization 瓶颈。把 TTFT 拆成 queue time 与 prefill time，是定位问题的第一步。

对业务方解释 TTFT 时，建议使用“等待首字”的时代入门槛语言，而不是直接抛缩写。例如：“90% 的用户在 1.5 秒内看到第一个字”。这样产品、运维和算法团队能在同一个目标上对齐。

### 2.2 TPOT 与解码速度

TPOT（Time Per Output Token）衡量第一个 token 之后，平均每个输出 token 的耗时。常见计算方式是 `(last_token_time - first_token_time) / (output_tokens - 1)`。它的倒数近似等于每请求输出速度，例如 TPOT 为 50ms，约等于 20 token/s。

TPOT 反映的是 decode 阶段的稳定性。长回答的输出 token 多，哪怕每 token 只慢 20ms，总时长也会被放大一截。更关键的是，TPOT 容易被输出长度分布欺骗：如果某批请求大多是短回答，整体 TPOT 看起来很漂亮，一旦用户要求长文写作，尾延迟立刻暴露。因此看板必须同时展示输出 token 数分布与 TPOT 分位数。

优化 TPOT 时，常见动作包括调整并发与 batch 上限、启用更高效的 KV cache 管理、检查显存带宽与温度墙、减少不必要的 logprobs 返回。不要把 TPOT 与 TTFT 混为一谈：前者优化 decode 吞吐，后者优化 prefill 与排队，两者使用的旋钮并不完全相同。

### 2.3 ITL 抖动与 P99

ITL（Inter-Token Latency）是相邻两个 token 返回时间的间隔。TTFT 和 TPOT 都偏向汇总指标，ITL 才能看见流式过程中的卡顿。比如某请求平均 TPOT 是 60ms，看似不错，但中间出现一次 900ms 的停顿，用户会明显感到“卡了一下”。这种停顿在平均值里只占很小权重，却极大破坏体验。

因此 ITL 至少要同时看 P50、P99 和最大值。P99 描述绝大多数请求的尾部体验，最大值帮助发现极端阻塞。更进一步，可以统计长停顿次数，例如单次 ITL 超过 500ms 的事件数。这个指标对 SSE 网关、反向代理缓冲、GC 停顿和调度抢占尤其敏感。

实践中我更愿意把 ITL P99 当成“流畅度报警”而不是“容量报警”。ITL 恶化但 GPU 指标正常时，优先怀疑网关缓冲、日志同步写盘、客户端渲染或服务端事件循环被阻塞，而不是急着加卡。

### 2.4 Goodput 的口径

Goodput 的定义必须写进团队规范，否则每个人都会用自己的口径。推荐以请求为粒度，而不是以 token 为粒度；以固定时间窗口聚合，比如 5 分钟滚动窗口；同时保留“计数”和“比例”两种视图。计数用于看容量，比例用于看质量。

一个请求只有同时通过四类门禁才计入 goodput：延迟门禁（TTFT、TPOT、ITL 达标）、正确性门禁（无 5xx、无超时、输出完整）、内容门禁（输出 token 不低于下限）、策略门禁（未触发限流降级）。重试请求按最终对外呈现的那一次计数，避免把失败重试算成成功流量。

按模型、租户、端点拆分 goodput 很重要。共享 GPU 池里，一个高优先级租户可能吃掉大部分 decode 带宽，导致另一个租户 goodput 掉到 70%。如果全局 goodput 还在 95%，问题会被掩盖。好的看板应该能让值班同学在 30 秒内定位到“哪个模型、哪个租户、哪个端点”的 goodput 在掉。

## 三、三层可观测性体系如何落地

### 3.1 基础设施层 GPU 信号

基础设施层回答“机器和卡是否正常”。必备信号包括单卡 GPU 利用率、显存占用、功耗、温度、SM 频率、PCIe 吞吐、NVLink 错误与进程级显存。对推理服务来说，显存占用尤其关键：它既包含模型权重，也包含 KV cache 与运行缓冲区。显存接近上限时，调度器可能拒绝新请求或频繁换出，TTFT 会立刻恶化。

GPU 利用率需要谨慎解读。它表示采样窗口内有计算 kernel 在跑的时间比例，不等于计算效率。decode 阶段是访存密集，GPU 利用率可能不高但已经接近显存带宽上限；多个小请求频繁切换也可能让利用率上去而 goodput 没提升。把 GPU 利用率与队列长度、token 吞吐、KV cache 使用率放在一起看，才有判断价值。

容器环境中还要把 DCGM 指标里的 GPU UUID 与 Kubernetes 的 device plugin 分配结果关联起来。否则看到某张卡异常，却不知道是哪个 Pod 在使用，排障链路就断了。

### 3.2 推理引擎层 vLLM 指标

推理引擎层回答“调度器和批次是否在健康工作”。vLLM 暴露了请求队列长度、运行请求数、等待时间、TTFT、每输出 token 时间、prefill/decode token 数、KV cache 使用率等指标。这些指标比 GPU 利用率更贴近服务语义。

其中 `vllm:num_requests_waiting` 是容量压力的前置信号：它往往在 TTFT P95 上升前就先涨起来。`vllm:gpu_cache_usage_perc` 决定还能容纳多少并发上下文，接近 1.0 时意味着新请求可能被抢占或排队。`vllm:time_in_queue_seconds` 帮助把 TTFT 拆成排队与计算两部分。把这三个指标放在同一行，基本能判断“慢在等、慢在算，还是慢在显存”。

引擎指标必须带模型维度，但不能带 request_id 或 prompt 内容。标签设计要克制：model_name、endpoint、pod、gpu 这类有限枚举可以用，用户 ID、会话 ID、完整 prompt 绝不能进 Prometheus 标签，否则高基数会拖垮 TSDB。

### 3.3 应用层请求轨迹

应用层回答“这次请求到底经历了什么”。一个大模型请求常常穿过 API 网关、鉴权、路由、检索、重排、prompt 组装、工具调用、模型推理、后处理与流式网关。任何一段慢，都会反映到首字或整链耗时上。没有 trace，就只能靠日志关键词人肉拼接。

建议把一次用户请求作为根 span，下面拆成 retrieval、rerank、prompt_build、agent_step、model_call、post_process 等子 span。model_call 再记录 queue_time、prefill_time、decode_time、input_tokens、output_tokens、finish_reason 等属性。这样当 TTFT 告警时，可以直接看到是检索 800ms，还是模型排队 1.2 秒。

三层不是割裂的：基础设施层提供资源上下文，引擎层提供推理语义，应用层提供业务路径。排障顺序通常是先看应用层 goodput 与 trace，定位到模型调用；再看引擎层队列与 KV cache；最后下钻基础设施层 GPU 与主机网络。

下面这张图给出一个最小可运行的观察面划分：

```text
Client --> Gateway[trace_id/tenant/model] --> App[retrieval/rerank/prompt]
   |                                             |
   |  app traces                                 v
vLLM[queue -> prefill -> decode]  <-- engine metrics
   |
GPU[DCGM: util/mem/power/temp]   <-- infra metrics
   |
Prometheus[/metrics] --> Grafana --> Alertmanager --> Runbook
```

## 四、Prometheus 指标采集实战

### 4.1 暴露 vLLM 指标

vLLM 启动时需要开启指标端点，常见方式是在启动参数中加入 `--enable-metrics`，然后由 Prometheus 抓取服务所在 Pod 的 `/metrics`。容器化部署建议给指标端口单独命名，例如 `metrics`，并在 ServiceMonitor 中指定路径，避免和业务端口混淆。

vLLM 的直方图指标已经包含 `le` 桶，适合直接用 `histogram_quantile` 算 P95/P99。注意直方图是累积桶，抓取间隔不要设得过长，通常 5~15 秒比较合适；过长会平滑掉短时抖动，过短会增加存储压力。以下是一段精简后的指标暴露样例，展示了推理指标与 DCGM 指标如何进入同一套 Prometheus：

```prometheus
# vLLM metrics
vllm:time_to_first_token_seconds_bucket{le="1",model_name="qwen2-7b"} 108
vllm:time_to_first_token_seconds_bucket{le="+Inf",model_name="qwen2-7b"} 120
vllm:time_to_first_token_seconds_sum{model_name="qwen2-7b"} 96.4
vllm:time_to_first_token_seconds_count{model_name="qwen2-7b"} 120
vllm:time_per_output_token_seconds_bucket{le="0.1",model_name="qwen2-7b"} 5000
vllm:time_per_output_token_seconds_sum{model_name="qwen2-7b"} 310.8
vllm:num_requests_waiting{model_name="qwen2-7b"} 7
vllm:gpu_cache_usage_perc{model_name="qwen2-7b"} 0.86
# DCGM metrics
dcgm_gpu_utilization{gpu="0",pod="vllm-qwen-7b"} 63
dcgm_gpu_memory_used_bytes{gpu="0",pod="vllm-qwen-7b"} 3.9e+10
```

### 4.2 采集 DCGM GPU 数据

DCGM Exporter 以 DaemonSet 方式部署在每个 GPU 节点上，默认暴露 GPU 利用率、显存、功耗、温度、时钟与 PCIe/NVLink 错误等字段。抓取时建议给 Job 加上 `node` 与 `gpu` 标签，并通过 relabel 规则把 Kubernetes 节点名映射进来。这样在 Grafana 中可以按节点、按卡下钻。

需要注意容器隔离场景：有些指标是整卡维度，有些指标是进程维度。若一张卡被多个 Pod 共享，单卡利用率是所有进程叠加的结果，不能简单归责给某一个 Pod。此时应结合 MPS 或时间片配置，以及 vLLM 的 `gpu_cache_usage_perc` 来判断是否发生资源争抢。

GPU 指标变化很快，1 秒抓取噪声与存储成本高；30 秒以上会错过毛刺。抓取间隔建议 5~15 秒。对温度、功耗等慢变量可放宽，对利用率、显存与错误计数保持高频。

### 4.3 标签设计与高基数

Prometheus 的威力在标签，灾难也在标签。大模型服务天然带有 model、tenant、endpoint、region、node、gpu、pod 等维度，看起来都想加，但实际必须分层：高价值、低基数的维度进指标标签；高基数、细粒度的维度进 trace 与日志。

经验规则是：model 数量在几十以内可以进标签；tenant 数量如果超过几百，建议只保留租户等级或按 top N 聚合；endpoint 只保留路由模板，如 `/v1/chat/completions`，不要保留完整 query string；request_id、session_id、用户 ID、prompt hash 一律不进标签。否则一次压测就能制造几十万时间序列，让 Prometheus 自身成为故障源。

另外要统一标签命名。应用侧叫 `tenant_id`，引擎侧叫 `tenant`，Grafana 变量叫 `tenant_id`，会在写查询时造成大量心智负担。建议在采集层就通过 relabel 统一为一套规范，并在文档里固定下来。

## 五、Grafana 看板设计与排障路径

### 5.1 黄金信号总览面板

看板第一屏应该只回答四个问题：流量是否达标、延迟是否异常、错误是否增加、资源是否饱和。对应到推理服务，就是 goodput、TTFT/TPOT/ITL 分位数、5xx/超时率、队列长度与 GPU/KV cache 使用率。值班同学打开看板，10 秒内应该能判断服务是否出问题。

建议把 TTFT P95 与 TPOT P99 放在最上方两行，因为分别对应 prefill 与 decode 体验；第三行放 goodput 与错误率；第四行放队列、运行请求、KV cache 与 GPU 利用率。每行统一时间范围与刷新间隔，默认 5 分钟粒度、30 秒刷新，排障时再切到 1 分钟。

下面是一段精简的 Grafana 面板配置片段，展示了黄金信号查询如何组织。实际导入时可把 `datasource` 与变量替换成环境中的 UID：

```json
{
  "title": "LLM Golden Signals",
  "type": "timeseries",
  "targets": [
    {"expr":"histogram_quantile(0.95, sum(rate(vllm:time_to_first_token_seconds_bucket{model_name=\"$model\"}[5m])) by (le))","legendFormat":"TTFT P95"},
    {"expr":"histogram_quantile(0.99, sum(rate(vllm:time_per_output_token_seconds_bucket{model_name=\"$model\"}[5m])) by (le))","legendFormat":"TPOT P99"},
    {"expr":"sum(vllm:num_requests_waiting{model_name=\"$model\"})","legendFormat":"Waiting"},
    {"expr":"avg(dcgm_gpu_utilization{pod=~\"$pod\"})","legendFormat":"GPU util"}
  ],
  "fieldConfig": {"defaults": {"unit": "s", "min": 0}}
}
```

### 5.2 按模型与租户下钻

总览面板之下必须有下钻面板。推荐添加 `model`、`tenant`、`endpoint`、`node` 四个模板变量，且变量值从 Prometheus label_values 动态获取。这样当整体 TTFT 升高时，可以一键切到某个模型，再切到某个租户，快速判断是全局问题还是局部热点。

按租户下钻时，不建议每个租户画一条线。更实用的是展示 Top 10：按 goodput 倒序、按 TTFT P95 倒序、按队列长度倒序各一张表。能迅速发现“某个租户请求量不大但拖慢全局”的情况。对于共享池，还可以加对比面板，把各租户的 TPOT P99 与输出 token 总量放在同一时间轴上，识别长文本租户是否占用 decode 带宽。

按模型下钻要关注上下文长度分布。同一个 7B 模型，平均输入 500 token 与平均输入 32k token 的 TTFT 完全不同。看板里最好有 input_tokens 的 P50/P95 曲线，否则容易把长上下文请求误判为性能退化。

### 5.3 从告警到根因路径

看板的价值不在于图多，而在于能支撑一条稳定的排障路径。TTFT P95 升高时，先看 waiting 队列是否同步上涨：如果队列涨了，继续看 running 是否已达上限、KV cache 是否接近 1.0、GPU 利用率是否偏低；如果队列没涨而 TTFT 高，重点看 input_tokens 是否变长、prefill 是否被限流、网关是否引入缓冲。

TPOT P99 升高时，先看 output_tokens 总量与并发请求数是否增加，再看 GPU 利用率、功耗和温度。如果 GPU 利用率高且功耗撞墙，说明算力或带宽已饱和；如果利用率不高但 TPOT 高，可能是 batch 太小、调度碎片、通信开销或客户端消费慢导致背压。ITL 毛刺则优先检查 SSE 网关、日志写入、GC 与宿主机抖动。

goodput 下降但所有延迟指标正常时，要检查错误门禁与内容门禁：是否出现 finish_reason 为 length 的截断、空响应、重复输出、工具调用失败。很多“看起来没报错”的质量问题，只有 goodput 口径会暴露出来。

## 六、SLO 告警规则与噪声治理

### 6.1 SLO 阈值怎么定

阈值不应该拍脑袋。建议先跑一周基线，按业务场景分层：交互式对话对 TTFT 敏感，批量摘要对 TPOT 与总成本敏感，代码生成对长输出完整性敏感。一个常见起点是：对话场景 TTFT P95 ≤ 2s，TPOT P99 ≤ 100ms，ITL P99 ≤ 500ms，goodput ≥ 99%；批量场景可以放宽 TTFT，但要求输出完整率更高。

告警表达式要基于分位数与持续时间，而不是单点。单点毛刺会制造大量噪声，建议使用 5 分钟窗口并配合 `for: 5m`。同时不要只对全站聚合告警，要按 model 或 tenant 分组，否则小租户的严重退化会被大盘平均掉。

以下是一份 Alertmanager 可直接使用的规则样例，覆盖 TTFT、TPOT、goodput、队列与 GPU 低利用率：

```yaml
groups:
- name: llm-inference-slo
  rules:
  - alert: LLMHighTTFT
    expr: histogram_quantile(0.95, sum(rate(vllm:time_to_first_token_seconds_bucket[5m])) by (le,model_name)) > 2
    for: 5m
    labels: {severity: warning}
    annotations: {summary: "TTFT P95 超过 2s ({{ $labels.model_name }})", runbook: "https://wiki/ttft"}
  - alert: LLMHighTPOT
    expr: histogram_quantile(0.99, sum(rate(vllm:time_per_output_token_seconds_bucket[5m])) by (le,model_name)) > 0.1
    for: 5m
    labels: {severity: warning}
    annotations: {summary: "TPOT P99 超过 100ms"}
  - alert: LLMGoodputDrop
    expr: sum(rate(llm_requests_good_total[5m])) / clamp_min(sum(rate(llm_requests_total[5m])),1) < 0.99
    for: 10m
    labels: {severity: critical}
    annotations: {summary: "goodput 低于 99%"}
  - alert: GPUUnderutilized
    expr: avg by (node) (dcgm_gpu_utilization) < 20
    for: 15m
    labels: {severity: info}
    annotations: {summary: "GPU 低利用率，检查并发与 batch"}
```

### 6.2 分组聚合抑制误报

告警最怕“狼来了”。除了 `for` 持续时间，还可以加最小样本量条件：请求量很低的模型，一个慢请求就能把 P99 拉爆，但业务影响有限。可以用 `sum(rate(..._count[5m])) > 10` 与告警表达式做 `and`，只在样本足够时才触发。

滚动发布期间的短暂抖动可用 Alertmanager 的 `inhibition` 抑制：当 Pod 重启告警存在时，屏蔽同组延迟告警。计划内压测使用 silence 并写明负责人与到期时间，避免规则永久残留。

还要区分“资源告警”与“用户体验告警”。GPU 利用率低本身只是信息，不一定需要呼叫值班；只有当它伴随队列积压、goodput 下降或 TTFT 上升时，才升级为 warning 或 critical。把条件写在表达式里，比让人肉判断更可靠。

### 6.3 静默与告警分级

建议把告警分成三档：info 用于容量优化线索，例如长期低利用率；warning 用于体验退化但尚未影响多数用户；critical 用于 goodput 明显下降、错误率飙升或大面积超时。不同级别走不同通知渠道，critical 才打电话，避免团队对夜间通知麻木。

每条告警都要带 runbook 链接，链接内容至少包含：含义、常见原因、第一步排查命令、缓解动作、升级路径。没有 runbook 的告警，本质上是把问题从系统转嫁给值班人员的大脑。

最后要定期回顾告警命中率。一个月从未触发的规则可能阈值太松，每天触发的规则大概率需要重写。把“误报率”和“平均恢复时间”作为告警治理的指标，持续优化。

## 七、分布式追踪贯穿智能体链路

### 7.1 trace_id 贯穿调用

在 Agent 或多轮 RAG 系统中，一次用户请求可能触发多次模型调用。只靠 vLLM 的请求级指标，很难回答“这次 TTFT 高到底是检索慢还是模型排队”。因此要在网关层生成 trace_id，并通过 HTTP header、消息队字段或 Agent 上下文一路透传到每个工具调用与模型调用。

对 vLLM 来说，可以在请求 metadata 中携带 trace_id，并在应用日志中记录 engine request_id 与 trace_id 的映射。这样 Prometheus 看到某次 TTFT 直方图异常时，可以通过 exemplar 跳到对应 trace；在 trace 里看到 model_call span 慢时，又能回到引擎指标确认当时队列与 KV cache 状态。

trace_id 不要在客户端生成，避免伪造与重复；也别用会话 ID 代替，否则同会话多次请求会混淆。根 span 按请求生成，子 span 按步骤生成。

### 7.2 智能体步骤埋点

埋点粒度要足够定位问题，又不能多到拖慢系统。建议每个 Agent 步骤一个 span：retrieval、rerank、prompt_build、tool_call、model_call、post_process。每个 span 记录少量高价值属性：tenant_tier、model_name、input_tokens、output_tokens、top_k、tool_name、finish_reason、error_type。

model_call span 要进一步记录 queue_time、prefill_time、decode_time 三个属性。如果应用层能从流式首字时间与引擎返回元数据中拿到这些值，就能把 TTFT 拆到 trace 级别。对于工具调用，记录工具耗时与返回状态，避免把外部 API 慢误判为模型慢。

采样策略要分层：错误请求与超过 SLO 的请求 100% 采样，正常请求按比例采样。这样既能控制成本，又不会在排查尾部问题时找不到样本。

### 7.3 与指标日志关联

可观测性三支柱真正发挥作用，靠的是关联而不是堆叠。Prometheus 提供“有多少、多频繁、多严重”，Grafana 提供“趋势与范围”，Tracing 提供“单个请求为什么慢”，日志提供“当时发生了什么”。四者之间必须用统一标识串起来。

推荐在每行结构化日志中固定输出 trace_id、span_id、model_name、request_id 与 tenant_tier。Grafana 中开启 exemplar 后，TTFT P99 的点可以直达 trace 系统；反过来，从 trace 详情中的 model_call span 可以带上时间范围跳转到引擎指标面板。这条链路能显著缩短 MTTR。

需要提醒的是，trace 数据不要把完整 prompt 和完整输出写进属性，既涉及隐私，也会让存储膨胀。可以记录 token 数、hash 摘要与截断后的前若干字符，敏感信息应脱敏。

## 八、六个坑与上线检查清单

### 8.1 六个常见误区

第一，平均值掩盖 P99。TTFT 平均 800ms 很漂亮，但 P99 可能已 5 秒；投诉往往来自尾部。延迟指标都要看直方图与分位数。

第二，混淆排队与解码。TTFT 高就加 GPU，TPOT 高就改 batch，这种口诀并不可靠。先用队列与 KV cache 区分慢在等还是慢在算，再决定动作。

第三，把 GPU 利用率当效率。decode 本身访存密集，利用率低不代表浪费；利用率高也可能是在做无效重试。必须结合 goodput、token 吞吐与队列长度判断。

第四，用 QPS 代替 goodput。流式截断、空响应、超时都可能返回 200。没有内容完整性与 SLO 门禁，QPS 会系统性高估服务能力。

第五，标签基数失控。把 request_id、session_id 或完整 prompt 塞进 Prometheus 标签，短期方便，长期会把 TSDB 拖垮。高基数信息应放 trace 与日志。

第六，告警没有根因路径。只配“TTFT 高”而不配队列、KV cache、GPU 三条关联视图，值班同学仍然要临时翻仪表盘。告警、面板与 runbook 必须成套设计。

### 8.2 上线检查清单

上线前请逐项确认：vLLM 已开启指标端点，`/metrics` 可访问；Prometheus 抓取间隔设置在 5~15 秒，且 vLLM 与 DCGM 指标都已入库；model、endpoint、node 等标签命名统一，高基数字段已排除。

看板方面，确认第一屏包含 goodput、TTFT P95、TPOT P99、ITL P99、错误率、队列、KV cache 与 GPU 利用率；模板变量可以按 model、tenant、node 下钻；每个面板都有明确单位与阈值线。告警方面，确认表达式带分组、持续时间与最小样本量，critical 告警有 runbook 与升级路径，静默规则有负责人和到期时间。

追踪方面，确认 trace_id 贯穿网关、Agent 步骤与 model_call span；日志含 trace_id 与 request_id；错误与慢请求 100% 采样；敏感 prompt 不出网、不入标签。最后演练：人为制造队列积压，验证告警触发、面板定位、trace 串联与 runbook 缓解动作。

可观测性不是上线后补的一套图，而是推理服务的一部分。只有当 TTFT、TPOT、ITL P99、goodput 与 GPU 信号在同一张图里被解释清楚，团队才能从“模型好像慢了”走向“某个模型在某个租户的长上下文 prefill 阶段排队，KV cache 已到 0.93，需要扩并发或限制输入长度”。这才是监控真正创造价值的地方。
