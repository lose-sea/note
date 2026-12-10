# Ollama 本地与私有化部署进阶：GGUF 量化、并发调度与 OpenAI 兼容网关

> 把 Ollama 从个人终端的 `ollama run` 玩具变成生产环境稳定承载研发、RAG 与内部 Agent 的推理底座，关键不在于盲目堆硬件，而在于拿捏 GGUF 量化边界、控制并发下的 KV Cache 显存乘法效应，并补齐鉴权、流控与可观测网关。

在企业内网与私有化交付现场，许多团队的大模型服务从一行 `ollama run qwen2.5:32b` 起步。单人验证时顺畅无比，一旦接入知识库检索、IDE 代码补全或并发压测，故障便集中爆发：生成速度突然从 45 tok/s 跌到 3 tok/s、长文对话莫名忽略系统提示词、切换模型请求卡死数十秒，甚至因裸露无鉴权端口被误删模型。本文结合真实生产经验，系统梳理 Ollama 的能力边界、GGUF 量化与显存计算、Modelfile 工程化、并发调度内核、服务加固与离线迁移，以及 OpenAI 兼容企业网关的落地实践。

## 一、技术边界：Ollama与vLLM

动手调优前必须划清技术边界。Ollama 并非万能推理框架，拿它硬扛高并发在线集群，或者在单张消费级显卡上硬套分布式引擎，都会产生巨大的运维摩擦。

### 1.1 底层引擎与架构差异

Ollama 本质上是 Go 编写的守护进程与模型生命周期管理器，底层推理核心完全依赖 `llama.cpp`。它负责拉取校验分层文件、管理显存驻留队列、把命令行与 REST 请求转为推理任务，并向外暴露兼容 OpenAI 协议的 `/v1/*` 接口。依托 `llama.cpp` 的跨平台内核，Ollama 天生擅长单机异构计算：模型超出单卡显存时，可按层切分权重，将部分 Transformer 层留在 GPU，其余层卸载到内存由 CPU 接力计算，也能顺畅利用 Apple 统一内存。

相对地，vLLM 是面向数据中心多卡集群的高吞吐引擎，核心护城河在于 PagedAttention（分页注意力显存管理）与 Continuous Batching（迭代级连续批处理）。它把不同请求的 KV Cache 切分为固定显存块离散存储，并在每个解码步动态插拔请求；同时原生支持张量并行（TP），将每层矩阵运算跨卡切分并做集合通信，把多卡算力与显存带宽真正合并。

### 1.2 核心能力对比选型表

| 评估维度 | Ollama (llama.cpp) | vLLM (数据中心引擎) |
| :--- | :--- | :--- |
| 硬件定位 | 单卡工作站、消费级卡、CPU/GPU混算 | 多卡 A100/H100/L40S/4090 集群 |
| 量化生态 | GGUF 为主，K-Quants 与 IQ 混合精度 | Safetensors 为主，FP8/AWQ/GPTQ |
| 多卡并行 | 按层顺序切分（无真正张量并行） | 原生张量并行 (TP) 与流水线并行 |
| 并发调度 | 槽位预分配静态 KV，1~8 路低并发 | PagedAttention + 连续批处理，32+路 |
| 显存溢出 | 部分层卸载至内存（降速不崩溃） | 严格受限于显存，超限直接 OOM |
| 运维启动 | 单二进制 + Modelfile，秒级切模型 | 依赖 Python/CUDA 栈，冷启动较重 |

### 1.3 何时必须切向vLLM

在三类场景下应首选 Ollama：第一，现场仅有一张 24GB 显卡（如 RTX 4090 或 L4）且需轮换多个模型；第二，用于小团队内部助手、离线批处理或低频 RAG，峰值并发不超 4~6 路；第三，边缘工控机或纯 CPU 服务器需靠 GGUF 极低比特勉强跑通推理。

一旦出现以下信号则必须切向 vLLM 或 SGLang：在线并发持续高于 10 路且对首字延迟（TTFT）有严格 SLA；需部署 70B 以上高精度（FP8/AWQ）模型并跨 4/8 卡做算力叠加；或者长上下文高并发下无法容忍为每个槽位预先锁死连续 KV 显存带来的空间浪费。

## 二、GGUF量化选型与KV缓存压缩

私有化降本最直接的手段是量化，但不少团队只知选默认 `Q4_K_M`，却忽略量化后缀背后的精度权衡，以及长上下文下 KV Cache 才是更凶猛的显存吞噬者。

### 2.1 K-Quants量化原理

GGUF 是 `llama.cpp` 统一的二进制单文件格式，将模型结构元数据、词表、RoPE 缩放参数、对话模板与对齐后的张量权重打包在一起，彻底取代了容易配置错位的 GGML。

早期的均匀量化（如 `Q4_0`）对整块权重用单一缩放因子，离群大值会拉垮同块内小值的精度。为此 `llama.cpp` 引入了 K-Quants（以 `_K` 结尾）：把 256 个权重组成超级块，再拆分为子块并对缩放因子做二次压缩。更精妙的是后缀 `_S`/`_M`/`_L` 代表跨层差异化位宽：以 `Q4_K_M` 为例，它对敏感度极高的注意力输出投影层（`attn_v`、`attn_output`）和前馈降维层（`ffn_down`）保留 `Q6_K` 精度，其余层采用 4-bit，在约 4.85 bit 平均位宽下保住推理质量。

### 2.2 主流量化格式精度对比

基于重要性矩阵（imatrix）的 `IQ` 系列（如 `IQ4_XS`）会先用校准语料统计前向激活敏感度，再结合非均匀查找表进一步压低体积。生产常用档位特性如下：

| 量化档位 | 平均位宽 | 32B 权重体积 | 困惑度（PPL）损失体感 | 生产推荐场景 |
| :--- | :--- | :--- | :--- | :--- |
| `IQ4_XS` | ~4.25 bpw | 约 17.0 GB | 接近旧版 Q4，复杂指令偶有波动 | 24GB 显存硬塞 32B 并留更多上下文 |
| `Q4_K_M` | ~4.85 bpw | 约 19.4 GB | 极微弱（+0.08~0.15），问答代码稳健 | 默认首选甜蜜点，速度与精度均衡 |
| `Q5_K_M` | ~5.69 bpw | 约 22.8 GB | 极低，与原生 FP16 几乎无感差异 | 显存有 15%+ 富余、注重 JSON 输出 |
| `Q6_K` | ~6.56 bpw | 约 26.2 GB | 几乎无损，多跳推理与工具调用极稳 | 48GB 显存跑 32B 或低幻觉场景 |
| `Q8_0` | ~8.50 bpw | 约 34.0 GB | 基本等同原版 FP16 基准线 | 精度评测对照或大内存纯 CPU 节点 |

注意硬件细节：`IQ4_XS` 虽比 `Q4_K_M` 小约 12%，但在反量化查表时计算开销略高，老旧显卡或低端 CPU 上吞吐可能慢 5%~10%。若显存配合 KV 压缩已放得下 `Q4_K_M`，优先用 `Q4_K_M`。

### 2.3 权重与KV显存精确估算

生产部署前必须用公式算清显存账本。总显存包含三部分：权重显存、并发 KV Cache 显存，以及固定运行时开销（CUDA 上下文、cuBLAS 工作区与激活缓冲，通常预留 0.5~1.2 GB）。

权重估算公式为：
$$\text{VRAM}_{\text{weights}} \approx \frac{P \times b_{\text{avg}}}{8}\text{ (GB)}$$
以 32B 模型 `Q4_K_M` 为例，$32 \times 4.85 / 8 \approx 19.4\text{ GB}$。

虽然主流模型采用了 GQA（分组查询注意力）减少 KV 头数，但乘上长上下文后依然惊人。单槽位全上下文 KV 显存公式为：
$$\text{VRAM}_{\text{KV}} = 2 \times n_{\text{layers}} \times n_{\text{kv\_heads}} \times d_{\text{head}} \times L_{\text{ctx}} \times B_{\text{elem}}$$
代入典型 32B 参数（64 层、8 个 KV 头、单头维度 128、FP16 下 $B_{\text{elem}}=2$）：每 Token 占用 $2 \times 64 \times 8 \times 128 \times 2 = 262,144$ 字节，即 **256 KB/Token**。当 `num_ctx=32768` 时，单槽位 KV 就需 $32768 \times 256\text{ KB} = 8\text{ GB}$，叠加 19.4 GB 权重与 0.8 GB 开销已达 **28.2 GB**，直接击穿 24GB 显卡。

### 2.4 KV缓存量化与闪电注意

要在有限显存跑起长上下文与高并发，必须启用 `OLLAMA_FLASH_ATTENTION=1` 与 `OLLAMA_KV_CACHE_TYPE`。开启 Flash Attention 后，注意力分块在高速片上 SRAM 完成，不仅削减峰值显存、加速 Prefill，更是开启 KV 量化的前置依赖。启用后可将 `OLLAMA_KV_CACHE_TYPE` 从默认的 `f16` 调为：

- `q8_0`：KV 显存减半（上述 32K 单槽位降至 4 GB），RAG、摘要和代码场景精度损失极微，属于生产必开项。
- `q4_0`：KV 显存砍至四分之一（2 GB），适合极受限显存硬撑 64K~128K 长窗，但极细粒度召回略降，需评测后采用。

## 三、Modelfile参数与模板工程化

直接用社区默认 tag 上线极易出现提示词被截断、生成失控或工具调用失效，核心解法是把模型运行契约固化进内部 `Modelfile`。

### 3.1 核心运行参数精细调优

默认情况下，Ollama 为兼容普通消费卡，常把默认 `num_ctx` 限制在 `2048` 或 `4096`（视版本与模型而定）。业务端一旦传入超长的 System Prompt 加 RAG 召回文档，Ollama 不会报错，而是**静默滑窗丢弃顶部早期 Token**，导致模型“无视指令”或突然失忆。在 `Modelfile` 中写入 `PARAMETER num_ctx 16384`，就能避免依赖调用方每次在 `options.num_ctx` 里手填。

另外三项参数同样建议显式锁定：`num_gpu` 控制上卡层数，纯 CPU 节点明确设 `0`，GPU 节点经压测确认全层进卡；抽取、SQL 与代码场景应将 `temperature` 压至 `0.1~0.2`（配合 `top_p 0.85`），防止漏传参数时按 `0.8` 高度发散；`repeat_penalty` 保持 `1.05~1.1` 即可，设到 `1.3` 会让代码生成把正常重复的变量名和缩进关键字强行替换成怪词。

### 3.2 对话模板与停止词陷阱

不同模型家族控制符迥异：Qwen 用 `<|im_start|>`/`<|im_end|>`，Llama 3 用 `<|eot_id|>`，DeepSeek 另有专用标记。若直接下载纯 `.gguf` 权重通过 `FROM ./model.gguf` 导入却写漏了 `TEMPLATE` 或 `PARAMETER stop`，常见两类故障：一是模型答完后不停止，继续自己伪造 `User:` 提问并自问自答直到耗尽 `num_predict`；二是 Go 模板遗漏 `.Tools` 与 `.ToolCalls` 分支，导致 LangChain 或 Dify 下发的工具定义被静默吞掉。

稳妥做法是先用 `ollama show --modelfile <官方同系模型>` 导出验证过的模板与停止词，再在此基础上叠加自己的 `PARAMETER`，切忌凭记忆手写模板。

### 3.3 内部标准模型别名体系

业务代码切勿直接写死外部名称或 `:latest`。`:latest` 是可变指针，一次随手 `ollama pull` 就可能替换底层权重引发线上行为漂移。建议用 `ollama create` 建立语义化内部别名，例如 `corp/qwen25-rag-16k:v1`、`corp/coder-fast-32k:v1`。后续升级量化精度（如 `Q4_K_M` 升至 `Q5_K_M`）或微调 `num_ctx` 时，只需发布新别名或平滑切换指向，业务代码无需改动。

## 四、并发调度机制与显存防爆

单机试跑飞快、一上并发就雪崩，往往是没吃透 Ollama 的槽位显存预分配与模型驱逐策略。

### 4.1 并发与排队核心变量

服务端有四个核心环境变量决定调度行为：`OLLAMA_NUM_PARALLEL` 限制单个已加载模型允许同时处理的并行请求数（自动模式有时设为 4，生产上必须按显存公式显式锁死为 `1`~`4`）；`OLLAMA_MAX_LOADED_MODELS` 控制同一时刻驻留显存的模型上限，超限按 LRU 驱逐旧模型；`OLLAMA_MAX_QUEUE`（默认 `512`）限制排队深度，满队后直接返回 HTTP `503 Server Busy` 防止雪崩；`OLLAMA_KEEP_ALIVE`（默认 `5m`）控制闲置保活时间，独占生产节点应设为 `-1` 永久驻留。

### 4.2 上下文并发显存乘法

整个调优中最致命的陷阱在于：**并发槽位并不共享 KV Cache，而是按 `num_ctx × OLLAMA_NUM_PARALLEL` 做乘法预分配！** 只要设置 `OLLAMA_NUM_PARALLEL=4` 和 `num_ctx=32768`，无论当前请求实际长度是否只有 500 Token，模型加载瞬间就会一次性申请 $4 \times 32768$ Token 规模的完整缓冲。

沿用 32B 模型估算：即使开启 `q8_0` KV 量化（128 KB/Token），4 路 32K 缓冲仍高达 $4 \times 32768 \times 128\text{ KB} = 16\text{ GB}$，叠加 19.4 GB 权重和 0.8 GB 开销就是 **36.2 GB**。若装在 24GB 显卡上，Ollama 不会报错退出，而是悄悄把近一半网络层卸载到内存由 CPU 计算，导致吐字速度从 **45 tok/s 暴跌到 3 tok/s**。因此在 24GB 卡上跑 32B `Q4_K_M`，想保住纯 GPU 速度就必须把并发锁死在 `1` 或 `2` 且控制 `num_ctx` 在 `8192`~`16384`；需要更高并发则应改选 14B 模型。

### 4.3 模型驻留与驱逐策略

另一个 P99 延迟飙升元凶是模型换入换出抖动（Thrashing）。例如在 24GB 卡上混部 19GB 对话模型和 1.2GB 向量模型 `bge-m3`，一旦并发或第三个小模型触发显存挤压，LRU 就会把 19GB 大模型踢出；下秒对话请求到达又得从磁盘重新读入 19GB 权重，造成 8~15 秒卡顿甚至网关超时。最佳实践是**专卡专用与数量封顶**：对话主力卡设 `OLLAMA_MAX_LOADED_MODELS=1` 与 `OLLAMA_KEEP_ALIVE=-1`，将轻量 Embedding/Rerank 模型拆到独立 CPU 节点或小显存实例。

## 五、生产环境服务加固与离线迁移

默认安装面向本地开发，直接进生产机房必须在系统服务、多卡隔离和断网交付上做工程加固。

### 5.1 systemd服务安全加固

Linux 下调优切勿直接修改 `/etc/systemd/system/ollama.service`（升级会被覆盖），而应通过 `systemctl edit ollama.service` 写入 `/etc/systemd/system/ollama.service.d/override.conf`。

安全铁律是**严禁配置 `OLLAMA_HOST=0.0.0.0:11434` 裸露端口**。Ollama 原生没有任何鉴权机制，任何可直连端口的客户端都能白嫖算力，甚至调用 `DELETE /api/delete` 删光模型或用 `/api/create` 注入恶意配置。必须将服务死绑在 `127.0.0.1:11434`，同时设置 `LimitNOFILE=65536` 与 `Restart=always`、`RestartSec=5` 保障高并发句柄与自愈能力。

### 5.2 多卡隔离与设备绑定

当单机插有 4 张 24GB 显卡且模型单卡放得下时，让单个 Ollama 实例跨 4 卡切分反而得不偿失——`llama.cpp` 按层顺序流转激活值没有真张量并行的加速收益，还会徒增 PCIe 通信耗时。更优解是借助 systemd 模板单元（如 `ollama@.service`）或容器编排拉起 4 个独立实例，分别绑定 `CUDA_VISIBLE_DEVICES=0`（`:11434`）到 `CUDA_VISIBLE_DEVICES=3`（`:11437`），由网关做负载均衡，总吞吐呈线性倍增。若确需双卡合装 70B 大模型，再把对应两卡绑进同一实例 `CUDA_VISIBLE_DEVICES=0,1` 并开启 `OLLAMA_SCHED_SPREAD=1` 均衡分摊层数。

### 5.3 内网离线包迁移实操

面对物理断网的空气隔离（Air-gapped）环境，有两条标准离线迁移路径：

其一为**同构环境整包搬运**。先在联网构建机拉取测试完模型，进入 `OLLAMA_MODELS` 目录（默认 `/usr/share/ollama/.ollama/models`），其内部由记录层清单的 `manifests/`（含各权重与模板对应的 `sha256` 摘要 JSON）和存放真实块数据的 `blobs/`（`sha256-xxxx` 文件）组成。用 `tar -cf` 整包打包（权重不可压缩，不加 gzip 更省时间）并校验摘要拷贝至内网目标路径后，执行 `chown -R ollama:ollama /data/ollama/models` 修正属主，在覆写配置中指定 `Environment="OLLAMA_MODELS=/data/ollama/models"` 并重启服务即可瞬间识别。

其二为**纯 GGUF 导入**。将制品库下载的 `.gguf` 文件放入离线目录，编写指向该本地路径的 `Modelfile` 并运行 `ollama create corp/qwen25-32b:v1 -f Modelfile`，Ollama 会自动完成校验并归档进内部 `blobs` 与 `manifests` 体系。

## 六、构建OpenAI兼容企业网关层

原生 `/v1/chat/completions` 仅解决了协议字段兼容，真正投入团队使用还必须在前端架设统一网关层补齐治理能力。

### 6.1 网关分层架构设计

轻量团队可直接用 **Nginx（OpenResty）前置反代多实例 Ollama**；若有跨团队 Token 配额扣减、Prompt 审计与多云路由诉求，则在 Nginx 后串联 **LiteLLM Proxy** 或自研网关。典型拓扑如下：

```text
[应用 / Dify / SDK] --(HTTPS + Key)--> [Nginx 网关: TLS/鉴权/限流/禁/api/关缓冲]
                                                | least_conn (可选 LiteLLM 计量)
                             +------------------+------------------+
                             v                                     v
             [Ollama #0] 127.0.0.1:11434           [Ollama #1] 127.0.0.1:11435
             CUDA_VISIBLE_DEVICES=0                CUDA_VISIBLE_DEVICES=1
```

### 6.2 鉴权流控与模型白名单

网关入口必须完成三层收口：第一，强制校验 `Authorization: Bearer <API_KEY>`，利用 Nginx `map` 为不同业务线分配独立 Key 便于追溯（复杂计费由 LiteLLM 接管）；第二，实施路径与模型白名单，仅放行 `/v1/chat/completions`、`/v1/completions`、`/v1/embeddings` 与 `/v1/models`，对 `/api/pull`、`/api/create`、`/api/delete` 等管理端点一律返回 `403`，并在网关层校验请求体 `model` 字段是否在已审批清单内；第三，按 Key 做令牌桶限流（`limit_req_zone`），防止失控批处理脚本占满全部并发槽位。

### 6.3 流式超时与监控指标

大模型遇到长 RAG 上下文时，GPU 需先花数秒至数十秒做 Prefill 才会吐出首字，随后以 SSE 持续输出。网关若沿用默认配置会触发两大故障：`proxy_buffering on` 会把流式块攒在缓冲区导致前端“白屏后瞬间全出”，而默认 `60s` 的 `proxy_read_timeout` 会提前掐断长推理抛 `504`。因此必须显式关闭缓冲并把读超时放宽到 `300s` 以上。

可观测层面，由于 Ollama 原生暂缺 Prometheus `/metrics` 端点，生产应结合两套数据源：硬件层部署 `dcgm-exporter` 采集显存占用、GPU 利用率、带宽与温度告警；应用层由网关（LiteLLM 指标或 Nginx 日志 Exporter）采集 **QPS 与 429/503 拒流率**、**首字延迟 TTFT**、**单 Token 耗时 TPOT**，并结合 `stream_options: {"include_usage": true}` 统计各团队真实 Token 消耗量。

## 七、核心配置模板与可观测验证

下面提供三份精简去噪的生产级配置模板，可直接用于私有化交付基线与联调验证。

### 7.1 标准Modelfile配置

固化 16K 上下文窗口、低温采样与完整停止词，确保下游漏传参数时输出依然可控：

```dockerfile
FROM /opt/models/qwen2.5-32b-instruct-q4_k_m.gguf

PARAMETER num_ctx 16384
PARAMETER temperature 0.2
PARAMETER top_p 0.85
PARAMETER repeat_penalty 1.08
PARAMETER stop "<|im_start|>"
PARAMETER stop "<|im_end|>"

TEMPLATE """{{- range .Messages }}<|im_start|>{{ .Role }}
{{ .Content }}<|im_end|>
{{ end }}<|im_start|>assistant
"""
```

执行 `ollama create corp/qwen25-32b-16k:v1 -f Modelfile` 生成内部别名；若需工具调用，请先用 `ollama show --modelfile` 从官方基础镜像拷贝含 `.Tools` 的模板块替换。

### 7.2 systemd覆写配置

针对单卡独立生产实例（以 GPU 0 为例），通过 `systemctl edit ollama.service` 写入以下覆写配置：

```ini
[Service]
Environment="OLLAMA_HOST=127.0.0.1:11434"
Environment="CUDA_VISIBLE_DEVICES=0"
Environment="OLLAMA_MODELS=/data/ollama/models"
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
Environment="OLLAMA_NUM_PARALLEL=2"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
Environment="OLLAMA_MAX_QUEUE=128"
Environment="OLLAMA_KEEP_ALIVE=-1"
LimitNOFILE=65536
Restart=always
RestartSec=5
```

重载重启后执行 `ollama ps`，必须确认 `PROCESSOR` 列稳定显示 `100% GPU`；一旦出现任何 CPU 百分比，立即下调并发或上下文长度。

### 7.3 反向代理网关配置

零外部依赖的 Nginx 兼容网关片段，集成多团队 Key 鉴权、限流、管理接口封禁与多实例负载均衡：

```nginx
map $http_authorization $api_client {
  default "";
  "Bearer sk-corp-rag-9f8a" "rag";
  "Bearer sk-corp-ide-3c1d" "ide";
}
limit_req_zone $api_client zone=llm:10m rate=10r/s;
upstream ollama_pool {
  least_conn;
  server 127.0.0.1:11434 max_fails=2;
  server 127.0.0.1:11435 max_fails=2;
  keepalive 32;
}
server {
  listen 8443 ssl;
  location /api/ { return 403; }
  location /v1/ {
    if ($api_client = "") { return 401; }
    limit_req zone=llm burst=20 nodelay;
    limit_req_status 429;
    proxy_pass http://ollama_pool;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 300s;
  }
}
```

上线后做三步验证：无 Key 调 `/v1/models` 应返回 `401`，调 `/api/tags` 应返回 `403`；带 Key 发起 `stream: true` 请求应逐字平滑吐出；打满并发边缘时能准确触发 `429` 限流而不拖垮后端。

## 八、六大高频生产故障与上线清单

结合真实交付故障复盘，以下六类问题在首次上线时出现频率最高，发布前务必逐条排雷。

### 8.1 截断回退与模型抖动

**1. 默认上下文静默截断。** 业务传入长 RAG 文档却发现模型丢掉开头系统指令，原因通常是沿用了未设 `num_ctx` 的默认镜像（仅 2048/4096）。必须在内部 `Modelfile` 固化目标窗口，并在应用端做超限拦截。

**2. 隐式 CPU 卸载致速度暴跌。** 盲目把 `OLLAMA_NUM_PARALLEL=4` 配给 `num_ctx=32768`，KV 缓存撑爆显存导致半数层回退到 CPU，吞吐从 45 tok/s 跌至 3 tok/s 且无报错。必须开启 `OLLAMA_FLASH_ATTENTION=1` 与 `OLLAMA_KV_CACHE_TYPE=q8_0`，并用 `ollama ps` 验明 `100% GPU`。

**3. 多模型混部引发驱逐抖动。** 对话大模型与向量模型挤在同一张显存边缘的显卡上，触发 LRU 反复卸载与磁盘重载，引发十几秒长尾尖刺。专用推理卡务必锁定 `OLLAMA_MAX_LOADED_MODELS=1` 与 `OLLAMA_KEEP_ALIVE=-1`。

### 8.2 端口裸奔与流式断连

**4. 裸露 `0.0.0.0:11434` 导致模型被删。** 原生端口无任何身份校验，一旦暴露给内网或公网，极易遭算力盗刷或被 `DELETE /api/delete` 清空模型库。必须死绑 `127.0.0.1` 并由网关统一鉴权且封禁 `/api/*`。

**5. 网关默认缓冲与超时掐断流式。** 未关 `proxy_buffering` 导致流式输出卡成整段爆发，默认 `60s` 超时则在长思考或排队时直接报 `504`。务必显式配置 `proxy_buffering off` 与 `proxy_read_timeout 300s` 以上。

### 8.3 模板错位与监控盲区

**6. 停止词或模板残缺引发失控与工具失效。** 手动导入 `.gguf` 遗漏 `<|eot_id|>`/`<|im_end|>` 导致模型自问自答，或模板缺少 `.Tools` 段落导致 Function Calling 失灵。务必基于官方同系模型导出的完整 `Modelfile` 修改，并在上线前完成工具调用回归测试。

### 8.4 私有化上线核对清单

| 检查项 | 验收标准与目标状态 | 核查命令 / 验证方式 |
| :--- | :--- | :--- |
| 算力分布 | `ollama ps` 显示 `100% GPU`，无 CPU 比例 | `ollama ps` |
| KV 量化 | 已启用 `FLASH_ATTENTION=1` 与 `KV_CACHE_TYPE=q8_0` | `systemctl show ollama -p Environment` |
| 显存防爆 | 权重 + `num_ctx×NUM_PARALLEL` + 1GB < 显存 90% | 满并发压测观察 `nvidia-smi` |
| 永久驻留 | 专用卡设 `MAX_LOADED_MODELS=1` 与 `KEEP_ALIVE=-1` | 核查 `override.conf` 与闲置后首字延迟 |
| 模型契约 | 已创建内部语义别名并固化 `num_ctx` 与 `stop` | `ollama show --modelfile <内部别名>` |
| 端口封禁 | 仅监听 `127.0.0.1`，网关 `/api/*` 返回 `403` | `ss -tlnp \| grep 11434` 与 `curl` 测试 |
| 流式鉴权 | 无 Key 返回 `401`，流式首字到达后逐块平滑吐出 | `curl -N` 携带流式参数实测 |
| 监控就位 | `dcgm-exporter` 显存/温度与网关 Token 指标入库 | 检查 Prometheus Targets 与告警规则 |

把这八道门禁卡在上线前，Ollama 就能在中小并发、私有化交付与内网 AI 基础设施中稳如磐石；日后当业务真正跨过单机并发阈值时，这套标准化别名与 OpenAI 兼容网关也能护送后端无痛切向 vLLM 集群。
