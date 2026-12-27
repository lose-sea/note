# LLM 推理成本精细核算实战：每百万 Token 电费、卡时与利用率

> 上半年我们业务线对外汇报大模型推理毛利有 42%，结果年底财务一拉机房电费、GPU 折旧和夜间空转账单，真实毛利直接跌成负数。
> 一查才发现，研发只按“峰值 QPS 算的理想卡时”分摊成本，漏掉了 38% 的 PUE 制冷电耗、凌晨两点闲置的 6 张 H20，以及被长上下文拖垮的解码显存。
> 如果连每百万 Token 到底花掉多少钱都算不清，任何“模型降本”口号都只是在账本上自嗨。

这半年我作为推理平台负责人，跟着财务和 SRE 一起把整套成本账本从头重构了一遍。从机柜电表功率采集、三年折旧摊销，到 vLLM 网关的租户级 Prefill/Decode 双账本归因，全部打通了自动化日结。

下面我会把这套可落地的核算模型、采集脚本、SQL 归因口径和踩过的六个坑完整摊开，帮你算明白自己集群里每百万 Token 的真实硬成本。

## 一、粗放算账为何遮盖真实亏损

大多数团队刚开始自建推理服务时，算账逻辑非常简单：买或租 8 张卡每月花多少钱，除以当月总产出 Token 数，得出一个“单价”。这个数字在汇报 PPT 里往往非常漂亮，却和真实经营结果相差甚远。

### 1.1 卡时均摊的三大盲区

第一个盲区是只算裸算力，不算基础设施附加值。机房电费、空调制冷 PUE、高速光模块、CPU 宿主机、对象存储以及专职运维人力，加起来往往占到硬件裸价的 35%～55%。

第二个盲区是混算输入与输出 Token。在自回归推理里，Prefill（预填充）是典型的计算密集型，而 Decode（逐字解码）是显存带宽密集型。同样是 100 万 Token，全为输入的成本和全为输出的成本，在 H20 上可以差出 3～5 倍。

第三个盲区是忽视时间分布。白高峰打满 85% 算力时很省钱，但到了凌晨两三点请求跌到白天的 8%，整组显卡依然插在电网上吃着待机功耗和折旧，这部分空转损耗最终必须由白天的高峰流量买单。

### 1.2 从机器账到业务毛利账

财务真正关心的不是“单卡满载极限成本”，而是“某条业务线每消费一百万有效 Token，公司实际掏出去多少真金白银”。

只有把机器视角的折旧与电表读数，严丝合缝地映射到业务视角的租户、模型版本和请求类型上，你才能准确判断：到底是该继续扩容自建集群，还是把某类低频长尾流量切回商业 API。

## 二、全链路单位成本核算模型

为了让研发、SRE 和财务说同一种语言，我们先统一了四层成本口径，并在数据仓库里固定了每一层的数据源和结算周期。

### 2.1 四层成本拆解公式

我们把推理总成本拆成固定硬件折旧、可变电力成本、机房与网络分摊、工程运维附加四个独立科目。每一小时的总开销公式非常直白：

`每小时集群总成本 = 硬件小时折旧 + (实测IT功率kW × PUE × 分时电价) + 机柜与带宽小时摊销 + 平台运维摊销`。

除以该小时内所有业务实际完成的**等效 Token 总量**，就得到这个小时的动态单百万 Token 成本。这样做的好处是显而易见的：凌晨利用率跌到 10% 时，看板上的单位成本会瞬间飙红，倒逼团队去查调度和潮汐问题。

```mermaid
flowchart LR
  H[GPU 硬件折旧] --> C[每小时集群总成本]
  E[DCGM 功率 × PUE × 电价] --> C
  N[机柜与 RoCE 网络分摊] --> C
  O[运维与存储摊销] --> C
  C --> U[有效利用卡时折算]
  U --> P[Prefill 等效 Token]
  U --> D[Decode 等效 Token]
  P --> R[每百万 Token 真实成本]
  D --> R
```

| 成本层级 | 涵盖科目 | 计量方式 | 典型占比 | 数据来源 |
| --- | --- | --- | --- | --- |
| L1 硬件折旧 | GPU 卡、宿主机、内存盘 | 36 个月直线折旧 | 48%～58% | 财务固定资产台账 |
| L2 电力制冷 | IT 实测功耗 + PUE 附加 | 按小时采集 kWh × 分时电价 | 12%～20% | DCGM + 机柜 PDU |
| L3 机房网络 | 机柜租赁、RoCE/IB 交换 | 按卡位均摊月租 | 10%～15% | IDC 账单 |
| L4 存储运维 | 模型权重存储、监控、值班 | 按集群规模月度分摊 | 8%～14% | 云账单 + 工时 |
| 汇总口径 | 全链路综合成本 | 含空转与失败重试损耗 | 100% | FinOps 数仓日结 |

这张表一拉出来，很多以前争论不休的问题立刻安静了。比如有同学建议为了省电关掉部分散热策略，但一看 L2 占比不到 20%，真正决定生死的还是 L1 硬件折旧的**有效利用率**。

### 2.2 预填充与解码差异计价

如果把输入 Token 和输出 Token 按 1:1 记账，长文档 RAG 业务一定会补贴短输入长输出的写作业务。我们根据实际压测标定，对不同模型分别测定了 `decode_weight`（解码权重系数）。

例如在 72B 模型 + FP8 量化下，实测单输出 Token 的卡时消耗约等于 **3.8 个输入 Token**。所以计算等效 Token 时统一使用：`等效Token = 输入Token + 3.8 × 输出Token`，再按实际单价分别拆出输入每百万成本和输出每百万成本。

这个权重系数不是拍脑袋的，而是每个模型上线前做基准压测（固定输入输出比跑梯度）直接拟合出来的，每升级一次推理引擎或更换量化精度就重新标定一次。

## 三、机房电费与卡时功率采集实战

过去算电费，大家习惯直接拿显卡铭牌上的 TDP（比如 400W 或 700W）乘以 24 小时。但实际运行中，白天满载和半夜空转的真实功率能差出将近一倍，用铭牌算出来的电费和机房真实电表能差出 25%。

### 3.1 实时功耗与 PUE 折算

我们在每台推理节点都部署了 `dcgm-exporter` 和定时采集脚本，每隔 30 秒采样一次单卡瞬时功耗、显存占用和 SM 利用率。下面是用来现场核对整机功率口径的 Bash 脚本，把卡功耗折算到机房总用电。

```bash
#!/usr/bin/env bash
set -euo pipefail
PUE="${1:-1.38}"
PRICE_PER_KWH="${2:-0.78}"

# 采集所有 GPU 当前实时功率（瓦）
GPU_WATTS=$(nvidia-smi --query-gpu=power.draw --format=csv,noheader,nounits \
  | awk '{s+=$1} END {printf "%.2f", s}')
# 叠加 CPU/主板/风扇估算功率（每卡约 110W 辅机开销）
CARD_CNT=$(nvidia-smi --query-gpu=name --format=csv,noheader | wc -l)
HOST_KW=$(awk -v g="$GPU_WATTS" -v c="$CARD_CNT" -v p="$PUE" \
  'BEGIN {printf "%.3f", ((g + c*110) / 1000) * p}')
COST_HR=$(awk -v kw="$HOST_KW" -v pr="$PRICE_PER_KWH" \
  'BEGIN {printf "%.3f", kw * pr}')
echo "cards=${CARD_CNT} gpu_w=${GPU_WATTS}W total_kw=${HOST_KW} cost=${COST_HR} RMB/h"
```

注意这里特意加了 `c * 110W` 的宿主机辅机开销（双路 CPU、内存条、高速网卡和机箱暴力风扇），否则机房总电费总会比账面少算一截。实测 8 卡节点总功率与智能 PDU 读数误差控制在 ±4% 以内。

### 3.2 峰谷电价与硬件折旧口径

不同地区机房的峰谷电价差距非常大，像我们华东机房白天尖峰电价高达 1.18 元/度，夜间低谷只有 0.36 元/度，差了三倍多。因此把非紧急的离线评测、批量摘要任务调度到凌晨低谷，不仅白捡了闲置折旧，连电费都能直接打三折。

下面这份 YAML 配置是我们 FinOps 计费任务的唯一参数源，财务口径调整时只需提 MR 改配置，不用动任何 SQL 或代码。

```yaml
cluster_pricing:
  region: east_china_idc_02
  pue: 1.38
  depreciation_months: 36
  gpu_sku:
    H20_96G:
      node_price_rmb: 1080000
      cards_per_node: 8
      host_aux_watt_per_card: 110
      residual_rate: 0.10
  tou_electricity_rmb_per_kwh:
    valley_00_08: 0.36
    flat_08_10_12_18_22_24: 0.72
    peak_10_12_18_22: 1.18
  rack_and_network_rmb_per_card_month: 620
  ops_overhead_rmb_per_card_month: 480
```

这里按 36 个月折旧并预留 `10%` 残值率。对于大模型这种迭代飞快的算力硬件，千万别为了账面好看去拉成 5 年折旧，两年后新卡性价比翻倍时，旧卡账面还没摊完反而会拖累整个业务线的定价竞争力。

## 四、有效利用率指标与空转审计

把单卡小时成本算准之后，下一步决定每百万 Token 贵不贵的核心变量就是**有效利用率**。但要小心一个经典陷阱：`nvidia-smi` 里显示的 `GPU-Util 95%`，往往只是个障眼法。

### 4.1 算力利用率与显存带宽

在 vLLM 或 SGLang 跑解码阶段时，GPU 核心经常因为等 HBM 显存搬运权重而空转，但驱动层只要有任意一个 CUDA Kernel 在排期，就会把 `GPU-Util` 报到 90% 以上。

真正能衡量干活效率的是两个硬指标：Prefill 看 **MFU（模型算力利用率）**，Decode 看 **MBU（显存带宽利用率）**。我们在实际压测里整理了一组不同负载形态的真实对比数据。

| 负载形态 | 驱动 GPU-Util | 实测 MFU | 实测 MBU | 日均空转占比 | 等效百万 Token 成本 |
| --- | --- | --- | --- | --- | --- |
| 离线大 Batch 跑批 | 98% | 46% | 72% | 4% | ¥1.15 |
| 在线高峰（混部良好） | 94% | 34% | 64% | 9% | ¥1.68 |
| 在线平峰（短文本） | 82% | 19% | 41% | 22% | ¥2.84 |
| 长上下文低并发 | 76% | 12% | 33% | 35% | ¥4.90 |
| 凌晨在线保活实例 | 14% | 2% | 5% | 89% | ¥19.40 |

看到最后一行“凌晨在线保活实例”的 ¥19.40 时，团队里所有人倒吸了一口凉气。它比离线跑批贵了将近 17 倍，而白天业务线居然默默把这笔账全部扛了下来。

### 4.2 昼夜潮汐与低谷空转损耗

为了每天自动量化到底有多少钱烧在了空转上，我写了一个轻量核算函数，把单卡每小时的固定折旧、实测电费和利用率缺口直接翻译成人民币金额。

```python
def calc_hourly_unit_cost(
    cards: int, card_dep_hr: float, kw_avg: float,
    tou_price: float, pue: float, eff_tokens_m: float,
    idle_ratio: float
) -> dict:
    elec_cost = kw_avg * pue * tou_price
    infra_cost = cards * card_dep_hr + elec_cost
    idle_waste = infra_cost * idle_ratio
    unit_cost = infra_cost / eff_tokens_m if eff_tokens_m > 0 else float("inf")
    return {
        "total_rmb": round(infra_cost, 2),
        "elec_rmb": round(elec_cost, 2),
        "idle_waste_rmb": round(idle_waste, 2),
        "rmb_per_1m_eq_tok": round(unit_cost, 3),
    }
```

把这个函数接入日报后，我们立刻发现了 3 个长年低载的冷门微调模型独占了整整 12 张卡。把它们改造成 LoRA 多租户动态加载并缩容到 4 张卡后，单这一项每个月就省下了 6.4 万元硬成本。

## 五、推理引擎指标埋点与归因账本

机器侧的总成本算清了，还需要从流量侧把每一笔 Token 消耗精确归属到具体的业务方、租户和接口上，否则月底分账还是会扯皮。

### 5.1 租户 Token 耗时埋点

我们在统一推理网关层拦截每一次 OpenAI 兼容协议响应，把真实 Prompt Token、Cached Prefix Token、Completion Token、TTFT（首字延迟）以及是否发生超时重试，统一发往 Kafka 计量流。

```json
{
  "req_id": "gw_20261225_991a",
  "ts_hour": "2026-12-25T14:00:00+08:00",
  "tenant_id": "crm_copilot",
  "model": "qwen2.5-72b-fp8",
  "gpu_pool": "h20_pool_a",
  "prompt_tokens": 3840,
  "cached_tokens": 2560,
  "completion_tokens": 312,
  "ttft_ms": 420,
  "status": "ok",
  "is_retry": false
}
```

这里有一个特别容易漏掉的字段：`cached_tokens`。开启 Prefix Caching（前缀缓存）后，命中 KV 缓存的输入 Token 几乎不消耗 Prefill 算力，如果不把它单独剔出来，长系统提示词业务的成本会被高估 40% 以上。

### 5.2 KV 缓存复用与长文本惩罚

把计量流和集群小时成本表在 ClickHouse 里 Join 后，下面这条 SQL 就能每天自动生成按租户、模型的精确分账单，连失败重试浪费掉的钱都能单独列出来。

```sql
WITH pool_cost AS (
  SELECT ts_hour, gpu_pool, sum(total_rmb) AS hr_rmb
  FROM finops_gpu_pool_hourly
  WHERE stat_date = today() - 1
  GROUP BY 1, 2
),
u AS (
  SELECT ts_hour, gpu_pool, tenant_id, model,
    sum(prompt_tokens - cached_tokens
        + cached_tokens * 0.15
        + completion_tokens * 3.8) AS eq_tok
  FROM llm_gateway_usage_log
  WHERE stat_date = today() - 1
  GROUP BY 1, 2, 3, 4
)
SELECT tenant_id, model,
  round(sum(u.eq_tok / p.tot_eq * c.hr_rmb), 2) AS rmb,
  round(sum(u.eq_tok / p.tot_eq * c.hr_rmb) / (sum(u.eq_tok)/1e6), 2) AS rmb_1m
FROM u JOIN pool_cost c USING (ts_hour, gpu_pool)
JOIN (SELECT ts_hour, gpu_pool, sum(eq_tok) AS tot_eq FROM u GROUP BY 1, 2) p
  USING (ts_hour, gpu_pool)
GROUP BY 1, 2 ORDER BY rmb DESC;
```

通过 `cached_tok * 0.15` 这样显式的系数，各个业务团队立刻就有了优化提示词前缀顺序的动力——把不变的系统指令和工具定义固定放最前面，缓存命中率提上去，自己部门月底被摊到的成本直接肉眼可见地下降。

## 六、自建集群与商业 API 盈亏平衡

很多老板总觉得“自建一定比调 API 便宜”，其实这句话只在并发足够稳定、利用率足够高时才成立。如果日均利用率低于 30%，自建集群的单位成本常常比直接买商业 API 还要贵出一倍。

### 6.1 盈亏平衡 QPS 测算模型

下面这张表基于我们华东机房 2026 年的实际采购与 API 挂牌折扣价，对比了几种主流方案在不同利用率下的真实等效百万 Token 成本。

| 推理方案 | 单节点月全成本 | 20% 利用率单价 | 50% 利用率单价 | 75% 利用率单价 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 自建 H20×8 (72B FP8) | ¥39,800 | ¥5.62 | ¥2.25 | ¥1.50 | 高并发核心主力模型 |
| 自建 L40S×8 (32B FP8) | ¥25,400 | ¥3.95 | ¥1.58 | ¥1.05 | 常规问答与总结 |
| 自建 A100×8 (14B BF16) | ¥28,200 | ¥4.40 | ¥1.76 | ¥1.17 | 存量老集群平滑过渡 |
| 商用 API（常规档） | 按量计费 | ¥2.80 | ¥2.80 | ¥2.80 | 低频长尾与突发尖峰 |
| 商用 Batch API（半价） | 按量计费 | ¥1.40 | ¥1.40 | ¥1.40 | 离线质检与数据清洗 |

一眼就能看出分水岭在哪里：当你的平均有效利用率低于 **40%** 时，盲目买卡自建 H20 就是在给机房打工；只有把稳定流量打到 50% 以上，自建的边际优势才会真正跑赢商业 API。

### 6.2 弹性混部与夜间批处理

为了快速算出某条业务线值不值得从 API 迁回自建，我常在评审会上现场跑下面这个小脚本，输入预期日均 Token 量和昼夜波峰系数，两秒给出盈亏平衡点。

```python
def breakeven_check(
    node_month_rmb: float,
    node_max_1m_tok_per_day: float,
    api_rmb_per_1m: float,
    avg_util: float,
) -> dict:
    cap_day = node_max_1m_tok_per_day * avg_util
    self_unit = (node_month_rmb / 30) / cap_day
    save_ratio = (api_rmb_per_1m - self_unit) / api_rmb_per_1m
    breakeven_util = (node_month_rmb / 30) / (node_max_1m_tok_per_day * api_rmb_per_1m)
    return {
        "self_rmb_per_1m": round(self_unit, 2),
        "api_rmb_per_1m": api_rmb_per_1m,
        "saving_pct": round(save_ratio * 100, 1),
        "breakeven_util_pct": round(breakeven_util * 100, 1),
    }
```

现在我们的默认架构策略是“稳态自建 + 尖峰溢流 API + 夜间离线填谷”。日常保留能吃下 80% 稳态流量的 H20 节点，早晚高峰突发部分自动溢出到商业 API，凌晨 00:00～08:00 的空余卡时全部交给数据标注、日志总结和离线影子评测填满。

## 七、成本治理与量化降本闭环

算账不是目的，拿着账本把钱真正省下来才是本事。当我们把每百万 Token 的真实成本摆在所有团队面前后，后续的优化动作自然按 ROI 从高到低排好了队。

### 7.1 FP8 量化与前缀缓存收益

我们在过去六个月先后落地了五项降本措施，每一项都同时记录了真实账本降幅和线上评测精度变化，拒绝只看速度不看质量。

| 优化手段 | 成本降幅 | 质量/延迟影响 | 实施周期 | 主要风险 |
| --- | --- | --- | --- | --- |
| 固定系统前缀 + 开启 APC | 22%～35% | 首字延迟降 40%，无损 | 3 天 | 缓存污染需严格隔离租户 |
| BF16 切至 FP8 W8A8 量化 | 28%～38% | 评测跌 < 0.4%，吞吐翻倍 | 2 周 | 个别小模型精度敏感需校准 |
| 冷门小模型改为 LoRA 混部 | 18%～40% | 切换多 15ms | 2 周 | 需控单卡最大 Adapter 数 |
| 夜间离线任务填谷调度 | 15%～25% | 零影响在线 SLA | 1 周 | 早高峰前必须抢占释放显存 |
| 超长上下文摘要压缩 | 12%～20% | 极长文档细节偶有损失 | 3 周 | 需保留原文回溯通道 |

实测组合拳打完，我们主力 72B 推理集群的综合每百万等效 Token 成本从最初的 ¥3.92 一路压到了 ¥1.48，单业务线年化省下了超过 140 万元。

### 7.2 异常长上下文与限流止损

成本治理还有一个很容易被忽视的漏洞：单个异常客户端或死循环 Agent，一夜之间能刷爆几千万 Token。我们把下面这组 Prometheus 告警规则直接接入值班体系，一旦单位成本或单租户消费速度失控，立刻触发限流保护。

```yaml
groups:
  - name: llm_finops_alerts
    rules:
      - alert: HighUnitTokenCost
        expr: finops_rmb_per_1m_eq_tokens{pool="h20_pool_a"} > 3.2
        for: 30m
        labels: { severity: warning }
        annotations:
          summary: "核心池单百万 Token 成本超 ¥3.2，请检查利用率或潮汐空转"
      - alert: TenantTokenSpike
        expr: increase(llm_gateway_eq_tokens_total[15m]) > 2e7
        for: 5m
        labels: { severity: critical }
        annotations:
          summary: "单租户 15 分钟消耗超 20M 等效 Token，疑似死循环调用"
```

规则上线两周就抓到过一次事故：某外包测试脚本忘了设终止条件，拿着 64k 上下文每秒重试一次，12 分钟烧掉了原本一整天的预算。告警响起后网关自动降级限流，把损失死死按在了几百元以内。

## 八、六个高频坑与上线前检查清单

把技术指标真正接进财务总账的过程中，我们踩了不少看起来低级、但几乎每个团队都会遇到的坑，整理如下方便避雷。

### 8.1 成本核算六个高频坑

| 编号 | 高频坑 | 失真现象 | 根因分析 | 校准方法 |
| --- | --- | --- | --- | --- |
| 1 | 用 TDP 铭牌算电费 | 电费预测与账单差 25% | 忽略了实际负载波动与辅机功耗 | 改用 DCGM 实测功率叠加 CPU 辅机 |
| 2 | 漏算制冷 PUE 系数 | 机房总成本少算 10%+ | 只看了服务器本身用电 | 按机房实测 PUE（1.3～1.5）强制折算 |
| 3 | 混淆输入输出计价 | 长文档业务被严重错怪 | Prefill 与 Decode 硬件瓶颈不同 | 压测拟合解码权重（如 3.8 倍）分算 |
| 4 | 轻信 GPU-Util 指标 | 利用率 95% 但单价奇高 | 驱动把等显存带宽算进 busy | 同时采集 MFU 与显存带宽利用率 MBU |
| 5 | 忽略 Prefix 缓存命中 | 系统提示词成本虚高 40% | 未把 `cached_tokens` 单独计量 | 网关埋点拆出命中量按低系数折算 |
| 6 | 忘计失败与重试 Token | 账本总数与上游对不上 | 超时断连请求已消耗算力但无回执 | 网关拦截断连流记录估算消耗并归因 |

每天上午 09:00，FinOps 脚本会向大群推送一份极简成本日报，研发负责人扫一眼就能知道昨天哪里烧了冤枉钱。

```text
=== LLM FinOps Daily Brief (2026-12-25) ===
cluster_total_rmb  : ¥14,820.50 (dep 54% / elec 16% / net 13% / ops 17%)
total_eq_tokens    : 9.84B (in 5.12B / cached 3.20B / out 1.04B)
blended_unit_cost  : ¥1.51 / 1M eq tokens (target <= ¥1.65)
avg_eff_util       : 68.4% (peak 89.2% / valley 21.5%)
idle_waste_rmb     : ¥1,940.00 (13.1% of total)
top_burn_tenant    : crm_copilot (¥5,120.40, +14.2% WoW)
action_needed      : valley pool #b util<25%, suggest night batch fill
```

### 8.2 上线前核对检查清单

| 序号 | 检查项 | 验收标准 | 负责人 |
| --- | --- | --- | --- |
| 1 | 财务口径联合签字 | 折旧年限、残值率、PUE 与分时电价书面确认 | 财务 / FinOps |
| 2 | 功率采集精度核对 | 节点采样总功率与智能 PDU 误差 < 5% | IDC 运维 |
| 3 | 解码权重压测标定 | 每模型上线前完成输入/输出耗时比实测 | 推理引擎团队 |
| 4 | 网关计量字段完整 | 包含 `tenant_id`、`cached_tokens`、`is_retry` | 网关研发 |
| 5 | 失败重试成本归因 | 超时断连请求能落盘估算 Token 并告警 | 网关研发 |
| 6 | 昼夜空转看板上线 | 能按小时展示单位成本曲线与空转金额 | 数据平台 |
| 7 | 盈亏平衡阈值明确 | 定义 API 溢流与自建扩缩容的具体利用率线 | 平台架构 |
| 8 | 异常爆刷熔断演练 | 模拟单租户激增触发告警并成功限流 | SRE 值班 |

归根结底，大模型推理早已进入精打细算的工业时代。先别急着追最新的推理框架或者参数量更大的模型，花一周时间把这本“电费、卡时与有效利用率”的硬账算清，你会发现省下来的钱，往往比辛苦调模型带来的增益直接得多。
