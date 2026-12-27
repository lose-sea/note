# Agent 浏览器自动化避坑实战：DOM 定位脆弱性与视觉兜底

> 上线第一周跑通 92% 的后台工单流程，第三周前端发了一次 Tailwind 升级，夜间定时任务成功率直接掉到 31%。
> 报错清一色是 `TimeoutError: waiting for locator('div.css-1x4f9k > button:nth-child(3)')`。
> 真正拖垮 Agent 浏览器自动化的从来不是大模型不会规划，而是定位层把脆弱的 DOM 路径当成了稳定契约。

做过几套内部运营后台、电商 ERP 和采购审批的 Browser Agent 之后，我越来越确定一件事：纯 DOM 定位在真实生产环境里活不过两个前端迭代周期，而纯视觉点击又会把单步成本和延迟顶上天。

最稳的工程路线不是二选一，而是**语义 DOM 主路 + 结构化快照 + 视觉 SoM 兜底 + 动作前安全护栏**。下面按我踩过的真实坑，把整套架构、参数、代码和监控指标拆开讲透。

## 一、DOM 为何总在深夜失效：故障复盘

去年 Q4，我们接了一套面向财务对账后台的 Agent，每天凌晨 2 点自动拉取 180 份结算单并触发核对。试运行 14 天成功率稳定在 94% 左右，团队一度以为已经可以交差。

第 15 天早上，告警群刷了 60 多条失败通知。排查发现前端只干了两件小事：把 Styled-Components 的随机哈希类名全换了一遍，又在表格操作栏前面加了一个「导出 PDF」图标按钮。

### 1.1 五类高发失效根因

在过去 12 个月处理的 430 多条线上工单里，DOM 定位失败的分布出奇集中。写死 CSS 层级和索引序号，几乎等于把定时炸弹埋进任务脚本。

| 失效类型 | 占比 | 典型现场表现 | 典型报错特征 | 修复难度 |
| --- | --- | --- | --- | --- |
| 哈希类名与构建漂移 | 31% | 前端重新发版后样式类名改变 | `TimeoutError` 等待 30s | 低 |
| 兄弟节点增删与顺序变化 | 22% | 新增图标按钮导致 `nth-child` 偏移 | 点错相邻按钮无报错 | 中 |
| 异步骨架屏与 hydration 未完 | 19% | 元素在 DOM 中但事件未绑定 | 点击无响应状态不推进 | 中 |
| iframe 与 Shadow DOM 隔离 | 15% | 第三方弹窗/富文本组件找不到 | 节点数量返回 0 | 高 |
| Canvas 与伪元素自绘控件 | 13% | 滑块验证码、日期轮盘、报表图 | 无可交互 DOM 节点 | 高 |

尤其要警惕第二类「点错相邻按钮无报错」。它比直接超时更危险，因为 Agent 会以为自己执行成功，把「作废」当成「审批通过」点下去。

### 1.2 纯 DOM 与纯视觉的困局

很多团队被 DOM 折磨过一次后，会猛地甩向另一个极端：直接截图丢给多模态大模型，让它吐出 `(x, y)` 像素坐标。我拿同一套 50 步采购流程做过基准压测，结果很残酷。

纯视觉方案在无干扰页上的点击准确率只有 78%～84%，遇到密集表格行高 28px 的场景，垂直方向偏移 12px 就会点到下一行。更要命的是单步推理平均耗时 2.8s，加上高分辨率截图 Token 费，单次任务成本暴涨到 DOM 方案的 14 倍。

所以工程上真正要解决的，不是消灭 DOM 定位，而是**让 85% 以上的常规交互走轻量语义主路，把昂贵的视觉模型留给那 10%～15% 的长尾硬骨头**。

## 二、整体架构：DOM 主路与视觉兜底分层

我把浏览器执行引擎拆成四层降级管道，每一层都有明确的置信度门槛和超时预算。只有上一层失败且原因可恢复时，才向下游升档，避免无意义的重复推理。

```mermaid
flowchart TD
    A[Agent 输出意图指令] --> B{命中稳定缓存?}
    B -- 是 --> C[L1 无障碍语义定位]
    B -- 否 --> C
    C --> D{置信度>=0.85 且唯一?}
    D -- 是 --> E[动作前安全校验]
    D -- 否 --> F[L2 精简 DOM 快照重排]
    F --> G{找到候选且唯一?}
    G -- 是 --> E
    G -- 否 --> H[L3 视觉 SoM 标注定位]
    H --> I{目标匹配>=0.80?}
    I -- 是 --> E
    I -- 否 --> J[L4 人工接管或安全中止]
    E --> K[执行点击/输入并校验后态]
    K --> L[回写成功指纹到自愈缓存]
```

### 2.1 四层定位的职责边界

**L1 无障碍语义层**直接走 Playwright 的 `get_by_role`、`get_by_label`、`get_by_placeholder` 和 `data-testid`。只要页面遵循基础语义规范，这层耗时通常在 40～120ms，几乎不消耗 LLM Token。

**L2 精简 DOM 快照层**处理语义缺失或重名歧义。它会剥离 `script`、`style` 和不可见节点，只保留带边界框与父级表头上下文的交互候选，交由轻模型在 400ms 内完成重排。

**L3 视觉 SoM 兜底层**只在 L1、L2 均失败，或者页面检测到 Canvas、跨域 iframe、高密度图标无 `aria-label` 时激活。它通过 Set-of-Mark 给可交互区域打数字角标，把连续坐标预测降维成离散编号选择。

**L4 人工接管层**专门兜住风控弹窗、登录过期、资金划转确认页。宁可挂起任务发告警，也绝不让视觉模型在高危页面上「猜」一个坐标。

### 2.2 为什么必须保留自愈缓存

每次 L2 或 L3 救活一次失效定位，系统不应该在第二天同一时间重新烧一遍视觉 Token。我们会把「页面路由模板 + 意图指纹 + 新定位表达式 + 校验后态哈希」写进自愈缓存。

下次跑同一流程时先试缓存表达式，成功就走 60ms 快车道，连续成功 5 次再异步提 PR 提醒维护者固化到测试库。这样既能抗前端临时变更，又不会把线上系统变成永不收敛的黑盒。

## 三、语义定位优先：迁到无障碍树实战

接手遗留自动化脚本时，我第一件事就是把 `//div[@id='app']/div[2]/div/button[1]` 这种脆弱 XPath 全部清掉。浏览器原生维护的无障碍树（Accessibility Tree），比渲染 DOM 稳定得多。

原因很简单：产品经理可以随时改栅格布局、换组件库样式，但只要按钮功能不变，它的 `role`（`button`、`combobox`）和可见名称（`提交审批`）大概率不会大改。

### 3.1 四种定位策略实战对比

不同定位策略在抗改版能力、可读性和执行速度上差异显著，实际编写候选生成器时应严格按稳定性从高到低排权重。

| 定位策略 | 抗前端改版 | 执行耗时 | 可读性 | 典型适用场景 | 推荐权重 |
| --- | --- | --- | --- | --- | --- |
| `data-testid` / 业务属性 | 极高 | 20～50ms | 高 | 自研后台、有协作条件 | 1.00 |
| `role` + `accessible name` | 高 | 40～100ms | 高 | 标准按钮、表单、菜单项 | 0.92 |
| `label` + 作用域容器 | 中高 | 60～150ms | 高 | 多行表格内的同名操作 | 0.85 |
| CSS 语义类 / 文本模糊 | 中 | 80～180ms | 中 | 第三方 SaaS 无语义标签 | 0.65 |
| 绝对 XPath / `nth-child` | 极低 | 30～80ms | 极低 | 仅作临时兜底不可入库 | 0.20 |

注意表格里的「作用域容器」技巧。后台列表页里往往有 20 个「编辑」按钮，直接写 `get_by_role("button", name="编辑")` 一定触发 strict mode 冲突，必须先用行关键字（如订单号 `PO-20261209`）锁定 `tr` 容器，再在容器内定位按钮。

### 3.2 优先级定位器封装代码

下面是我线上一直在用的候选定位器执行框架，核心思路是按权重串行探测，强校验「唯一匹配 + 可见 + 未禁用」，避免误点隐藏副本。

```python
async def resolve_locator(page, spec, timeout_ms=1800):
    sc = page.locator("tr,[role=row]").filter(has_text=spec["row"]).first if spec.get("row") else page
    cands = [
        ("testid", sc.get_by_test_id(spec["testid"])) if "testid" in spec else None,
        ("role", sc.get_by_role(spec["role"], name=spec["name"], exact=True)) if "role" in spec else None,
        ("label", sc.get_by_label(spec["label"])) if "label" in spec else None,
    ]
    for kind, loc in (c for c in cands if c):
        try:
            await loc.wait_for(state="visible", timeout=timeout_ms)
            if await loc.count() == 1 and await loc.is_enabled():
                return kind, loc
        except Exception:
            pass
    return None, None
```

这段代码有个关键细节：`timeout_ms` 故意压到 `1800ms` 而不是 Playwright 默认的 `30000ms`。4 个候选如果每个都等 30 秒，失败一次就要空转两分钟，直接拖垮整条调度流水线。

### 3.3 剥离无障碍噪音节点

实测很多国内 B 端后台（尤其早期 Vue2 + Element UI 改过来的项目）的原始 AXTree 动辄 4,000～8,000 个节点，直接喂给模型不仅超上下文，还会干扰注意力。

我的裁剪规则只有三条：丢弃宽高小于 `6x6` 的像素占位元素；折叠纯文本装饰性 `StaticText`；保留 `boundingBox` 处于当前视口上下 `200px` 缓冲带内的交互节点。裁剪完通常只剩 80～220 个有效节点，Token 占用下降 88%。

## 四、动态 DOM 治理：等待与影子穿透

不少工程师以为加一句 `await asyncio.sleep(3)` 就能解决异步渲染问题，其实这是最差的写法：网络快时白白浪费时间，接口抖动时又刚好错过渲染窗口。

真正拖死 Agent 的动态 DOM 故障有三类：骨架屏提前占坑、SPA 路由切换后旧节点短暂残留、以及嵌套在 Shadow Root 或同源 iframe 里的独立上下文。

### 4.1 放弃固定等待改用状态门控

我把「页面可交互」拆成三个可量化条件：主请求队列归零（连续 `400ms` 无新增 `fetch/xhr` 且排除心跳埋点）；目标节点包围盒在连续两帧（间隔 `150ms`）内坐标位移不超过 `2px`；目标中心点 `document.elementFromPoint(x, y)` 命中的确实是它自己或子节点。

第三个条件尤其好用。它能直接抓出「弹窗蒙层还盖在按钮上，但 Playwright 依然觉得按钮 visible」的经典假就绪陷阱。

### 4.2 影子元素与内嵌框边界

Playwright 的普通 CSS 选择器默认能穿透开放式（`open`）Shadow Root，但一旦遇到 `closed` Shadow Root 或者跨域 iframe（比如嵌入的支付宝控件、客服弹窗），`page.locator` 会直接失明。

我的工程约定是：先递归扫描 `page.frames` 并按 `frame.url` 过滤出目标子域；遇到 `closed` Shadow Root 或 `frame.url` 跨域受限时，不浪费时间写 hack 注入，直接打上 `dom_opaque=true` 标记，一步短路切进 L3 视觉 SoM 分支。

### 4.3 应对前端虚拟滚动列表

百万级数据表现在普遍上了虚拟滚动（Virtual List），DOM 里永远只挂载视口内的 15～25 行。Agent 如果在全页搜索一个未渲染出来的行号，一定会报找不到。

处理方式不是把超时调大，而是在 L2 探测失败且识别到容器具有 `scrollHeight > clientHeight * 1.5` 时，触发步进滚动扫描：每次向下滚 `0.7 * clientHeight`，最多滚 12 次，边滚边匹配，同时用首尾行哈希判断到底即停。

## 五、视觉兜底链路：SoM 标注与坐标校准

当 DOM 层彻底哑火时，视觉兜底必须接得稳、花得值。我早期直接让多模态模型吐 `{"x": 642, "y": 418}`，在 1920×1080 标准屏上勉强够用，一上 Retina 高分屏（`devicePixelRatio=2`）或者小窗容器就全军覆没。

后来改成 **SoM（Set-of-Mark）角标法**：先在浏览器内扫描可交互元素和独立视觉区块，画出高对比度编号框，截图发给模型后，模型只需要回复 `{"mark_id": 14, "action": "click"}`。

### 5.1 页面内 SoM 标注注入脚本

下面这段 JS 专门用于在兜底前临时注入角标，打标前必须清理上一轮残留层，否则截图上会叠成花脸猫。

```javascript
(() => {
  document.querySelectorAll('.som-l').forEach(e => e.remove());
  const lay = document.body.appendChild(document.createElement('div'));
  lay.className = 'som-l';
  lay.style.cssText = 'position:fixed;inset:0;pointer-events:none;z-index:99999';
  const out = []; let id = 1;
  document.querySelectorAll('a,button,input,[role=button]').forEach(el => {
    const r = el.getBoundingClientRect();
    if (r.width < 12 || r.height < 12 || r.top < 0 || r.top > innerHeight) return;
    const t = lay.appendChild(document.createElement('span'));
    t.textContent = id;
    t.style.cssText = `position:fixed;left:${r.left}px;top:${r.top}px;background:#d92d20;color:#fff`;
    out.push({id:id++,x:~~(r.left+r.width/2),y:~~(r.top+r.height/2)});
  });
  return out;
})();
```

这里有两个实战细节很关键：一是 `pointer-events: none`，保证角标绝不会挡住后续点击；二是脚本执行完截图后要立刻 `remove()` 图层，防止把调试红框污染到后续 OCR 或导出凭证截图里。

### 5.2 DPR 与缩放比例坐标校准

如果遇到纯 Canvas 图表连 DOM 框都取不到，就只能退回纯视觉坐标模式。这时候必须做缩放换算，把模型看到压缩图上的 `(mx, my)` 精确映回 Playwright 的 CSS 逻辑像素坐标系。

```python
def map_model_point_to_viewport(
    mx: float, my: float,
    img_w: int, img_h: int,
    vp_w: int, vp_h: int,
    coord_mode: str = "pixel",
) -> tuple[float, float]:
    if coord_mode == "normalized_1000":
        rx, ry = mx / 1000.0, my / 1000.0
    elif coord_mode == "normalized_1":
        rx, ry = mx, my
    else:
        rx, ry = mx / float(img_w), my / float(img_h)
    if not (0.0 <= rx <= 1.0 and 0.0 <= ry <= 1.0):
        raise ValueError(f"coordinate out of bounds: rx={rx:.3f}, ry={ry:.3f}")
    return round(rx * vp_w, 1), round(ry * vp_h, 1)
```

别小看 `vp_w` 与截图物理宽度的区分。在 `device_scale_factor=2` 的无头容器里，截图分辨率是 `2560x1440`，但 Playwright 的 `page.mouse.click(x, y)` 吃的是 CSS 视口 `1280x720`，不做这层归一化点击会直接飞出屏幕右下角。

### 5.3 三种视觉兜底方案对比

团队在选型时经常纠结要不要上专用 GUI Grounding 模型，下面是我用同一批 200 张复杂后台截图跑出来的对比数据。

| 兜底方案 | 密集表格准确率 | 单步平均延迟 | 单千步预估成本 | 维护门槛 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 通用多模态 + 纯坐标 | 79% | 2.6s | 18～30 元 | 低 | 粗粒度大按钮临时救急 |
| 通用多模态 + SoM 标注 | 93% | 1.9s | 10～16 元 | 中 | 绝大多数 B 端后台兜底 |
| 专用 Grounding 模型 | 91% | 1.1s | 4～8 元（自建） | 高 | Canvas/跨端高并发任务 |
| OCR + 文本锚点偏移 | 86% | 0.6s | 1～2 元 | 中 | 固定格式报表与扫描件 |

从性价比看，**通用多模态 + SoM 标注**是中小团队最稳的甜点区；只有当你的日调用量超过 10 万步且 Canvas 占比高于 30% 时，才值得自建专用 Grounding 模型集群。

## 六、动作执行安全：防误点与状态回滚机制

视觉兜底带来的最大心理阴影不是「点不中」，而是「自信满满地点错了」。尤其涉及退款、审批驳回、批量删除和修改配置时，一次误点就是一场线上事故。

我在执行器里强制埋了三道安全闸门：风险等级标签、点击前截图二次确认、以及动作后态哈希校验。

### 6.1 高危动作双因子校验与熔断

所有业务动作在注册时都要标记 `risk_level`：`read`（只读）、`write_reversible`（可逆写入如保存草稿）、`irreversible`（不可逆如提交付款、清空日志）。

凡是 `irreversible` 动作，不管是不是走 L1 稳定主路，执行前都必须满足两个硬条件：目标文本命中白名单正则；且当前步骤若触发过视觉兜底，置信度低于 `0.92` 直接转人工复核。

### 6.2 路由与护栏配置文件

把降级阈值、超时预算和成本上限外置到 YAML 配置里，改版或促销高峰期可以热调整，不用重新发镜像。

```yaml
browser_agent:
  viewport: { width: 1280, height: 720, device_scale_factor: 1 }
  budgets:
    max_steps_per_task: 40
    max_vision_calls_per_task: 6
    max_task_seconds: 180
  timeouts_ms:
    l1_locator: 1800
    l2_dom_rerank: 4500
    l3_vision_som: 12000
    network_idle_window: 400
  safety:
    block_irreversible_on_vision: true
    vision_confidence_floor: 0.80
    capture_trace_on_failure: true
  cache:
    heal_ttl_hours: 168
    promote_after_hits: 5
```

配置里的 `max_vision_calls_per_task: 6` 是非常实用的止血阀。曾经有个死循环 bug 让 Agent 对着一个已关闭的弹窗连续调了 58 次视觉接口，单任务烧了 12 块钱，加了上限后 15 秒内就能干净熔断。

### 6.3 关键参数取值参考表

下面这些阈值是我按 1,200 多个真实任务压出来的基线，新项目可以直接照抄起跑，跑满两周再按日志分布微调。

| 参数项 | 推荐默认值 | 过小风险 | 过大风险 | 调优观察指标 |
| --- | --- | --- | --- | --- |
| `l1_locator` 超时 | `1800ms` | 误判正常慢页面为失效 | 单步失败拖慢整体链路 | L1 误降级率 `<5%` |
| 坐标稳定帧间隔 | `150ms` | 动画途中提前点击偏移 | 每步凭空多花半秒 | 点击无响应重试率 |
| `max_vision_calls` | `6` 次/任务 | 复杂长流程提前中止 | 死循环烧穿模型预算 | 单任务视觉调用 P95 |
| `vision_confidence` | `0.80` | 频发低置信误点事故 | 大量可救步骤转人工 | 误操作零容忍红线 |
| `heal_ttl_hours` | `168h`（7天） | 反复重新触发 L2/L3 | 过期缓存长期干扰 | 自愈缓存二次命中率 |
| 截图 JPEG 质量 | `80` | 小字号编号模糊读错 | 上传体积翻倍延迟飙升 | 视觉识别准确率变化 |

## 七、成本延迟权衡：混合路由与缓存策略

线上稳定跑起来以后，老板第二个必问的问题一定是：为什么你们这组 Agent 每月多模态账单比 SFT 小模型贵那么多？答案几乎都藏在「没有做好观测归因」里。

必须把每一次定位降级当成一等公民事件记录下来，而不是只在失败时打一行堆栈日志。

### 7.1 定位降级日志与自愈缓存样本

每一步动作结束后落一条结构化 JSON 事件，字段覆盖层级、耗时、是否命中缓存以及失败原因分类，方便下游离线分析。

```json
{
  "task_id": "fin-20261224-0819",
  "route": "/settlement/batch-detail",
  "intent": "click_confirm_reconcile",
  "tier_used": "L3_vision_som",
  "fallback_chain": ["L1:timeout", "L2:ambiguous_3"],
  "cache_hit": false,
  "healed_locator": "role=button[name='确认核对']",
  "latency_ms": 2140,
  "tokens_in": 1180,
  "post_state_verified": true,
  "confidence": 0.94
}
```

### 7.2 监控 SQL 与降级热点巡检

每周一早会我都跑一次下面这条 SQL，把视觉回退率超过 `15%` 的页面挑出来，优先推动前端补 `data-testid` 或更新 L1 规则。

```sql
SELECT
  route,
  intent,
  COUNT(*) AS total_steps,
  ROUND(AVG(CASE WHEN tier_used = 'L3_vision_som' THEN 1.0 ELSE 0.0 END) * 100, 1) AS vision_pct,
  ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY latency_ms), 0) AS p95_ms,
  ROUND(AVG(CASE WHEN post_state_verified THEN 1.0 ELSE 0.0 END) * 100, 1) AS verify_ok_pct
FROM agent_locator_events
WHERE created_at >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY route, intent
HAVING COUNT(*) >= 30
ORDER BY vision_pct DESC, p95_ms DESC
LIMIT 20;
```

这套飞轮转起来后，我们核心财务流程的视觉回退率在 6 周内从 `22.4%` 压到了 `4.8%`，P95 单任务耗时从 `64s` 降到 `19s`，月均视觉账单砍掉 76%。

### 7.3 CI 回归与现场留痕

前端发版前，用无头 Playwright 跑一遍核心金丝雀流程，失败时强制导出 Trace 压缩包，避免第二天对着一段纯文字报错猜页面当时长什么样。

```bash
#!/usr/bin/env bash
set -euo pipefail
mkdir -p artifacts/traces
npx playwright test tests/agent-canary.spec.ts \
  --workers=2 \
  --retries=1 \
  --trace=retain-on-failure \
  --output=artifacts/traces
echo "Canary finished; inspect traces via: npx playwright show-trace <zip>"
```

配合下面这棵故障排查树，值班同学不用翻源码也能在 3 分钟内定位问题落在哪一层：

```text
定位失败快速分诊树
├─ DOM 节点 count == 0
│  ├─ 是否在 iframe 内？ -> 检查 frame.url 与跨域权限 -> 跨域直切 L3 SoM
│  └─ 是否为虚拟滚动？ -> 触发步进滚动扫描 -> 到底未中再切 L3
├─ DOM 节点 count > 1
│  └─ 缺乏行级作用域 -> 用主键值锚定 tr/[role='row'] 再做二次筛选
├─ 节点存在但点击无反应
│  ├─ 被透明蒙层遮挡？ -> 校验 elementFromPoint -> 等待遮罩消失
│  └─ 事件未完成 hydration？ -> 等网络静默 400ms + 双帧坐标稳定
└─ L3 视觉点击位置偏移
   └─ 核查 deviceScaleFactor 与截图物理分辨率换算比例是否一致
```

## 八、六个高频坑与上线前检查清单汇总

前面拆了架构和代码，最后把最容易让团队半夜爬起来的六个坑收成两张实操表。新项目上线前对照过一遍，至少能省掉一半返工。

### 8.1 六个高频坑汇总

| 序号 | 高频坑 | 真实后果 | 根治做法 |
| --- | --- | --- | --- |
| 1 | 用 `nth-child` 或随机哈希类当主定位器 | 前端发版即大面积崩溃或误点邻位 | 强制走 `testid`/`role`/`label` 语义优先链 |
| 2 | 没区分 CSS 视口与截图物理分辨率 | 高分屏或缩窗后视觉点击全偏右下角 | 统一归一化后再乘视口宽高 `vp_w, vp_h` |
| 3 | L1 超时沿用默认 `30000ms` | 4 个候选串行空转 2 分钟拖死调度 | L1 压到 `1800ms`，按总任务预算熔断 |
| 4 | 只判 `visible` 不判遮挡与后态变化 | 对着 loading 蒙层盲点且误报成功 | 加 `elementFromPoint` 与后态校验 |
| 5 | SoM 角标未设 `pointer-events:none` 或未清理 | 拦截点击并污染后续截图与 OCR | 注入固定顶层禁用事件，截图完立刻移除 |
| 6 | 视觉兜底无调用上限与高危动作锁 | 死循环烧光预算甚至误点删除/付款 | 限 `<=6` 次/任务，不可逆操作禁纯视觉 |

### 8.2 上线前检查清单

| 编号 | 检查项 | 验收标准 | 负责人 |
| --- | --- | --- | --- |
| C1 | 主链路语义化覆盖 | 核心 20 个操作 `testid`/`role` 覆盖率 `>=85%` | 测试/前端 |
| C2 | 动态等待与遮挡校验 | 清零固定 `sleep`，统一接双帧稳定与遮挡检测 | Agent 开发 |
| C3 | 视觉兜底分辨率校准 | `DPR=1` 与 `DPR=2` 各跑 10 次中心点误差 `<=3px` | Agent 开发 |
| C4 | 高危动作熔断护栏 | 删除/审批/打款类动作均开启低置信人工接管 | 产品/安全 |
| C5 | 成本上限与死循环防护 | 单任务视觉上限 `6` 次、总时长上限 `180s` 实测生效 | SRE |
| C6 | 自愈缓存与降级埋点 | `agent_locator_events` 完整落库且含失败链条 | 数据/开发 |
| C7 | Trace 现场留存 | 失败自动保留 Playwright Trace，可一键本地回放 | 测试 |
| C8 | 灰度与回滚预案 | 支持热开关强制降级为人工队列，5 分钟内生效 | SRE |

回过头看，Browser Agent 工程化做得好不好，不取决于 demo 里它多像一个能自己乱点的实习生，而取决于页面改版、接口慢抖、弹窗突袭时，它能不能稳住不乱点、优雅降级、留下证据并自己记账。把这四层地基打牢，你的自动化流水线才算真正能进生产。
