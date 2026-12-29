# Redis 配置基线治理实战：maxmemory 与持久化参数审查

> 凌晨两点收到内存告警，一台 Redis 主节点 OOM 被杀，重启后因为 `appendonly` 没开又丢了两小时订单缓存；排查配置才发现，三套环境里有五种 `maxmemory-policy`，老运维离职前随手改过的 `save` 规则至今没人说得清。这类事故根因往往不是 Redis 不行，而是配置基线缺治理。

我在负责核心交易链路的一年里，把 Redis 集群从「谁登录谁改」收敛到「仓库托管、只读模板、巡检拦截」的配置基线体系。下面把 `maxmemory`、持久化、主从复制和漂移巡检的审查方法整理成一套可落地的工程方案。

| 治理阶段 | 典型问题 | 核心抓手 | 量化目标 |
| --- | --- | --- | --- |
| 现状盘点 | 三环境参数漂移 | 全量导出比对 | 100% 实例入账 |
| 基线定义 | 阈值拍脑袋 | 场景分级模板 | 最多 3 档基线 |
| 巡检拦截 | 改后无感知 | 定时只读扫描 | 15 分钟内告警 |
| 灰度回滚 | 变更炸全站 | 单实例试点 | 3 分钟可回退 |

## 一、为什么配置基线失控频发

Redis 的优势是开箱即用，短板也恰恰在这里：不配也能跑，配错了却不会立刻报错。绝大多数故障不是发生在修改配置的那一分钟，而是发生在两周后流量高峰、内存打满、主从切换或大 Key 阻塞的时候。

更麻烦的是配置入口分散。有人在 `redis.conf` 里改了参数，有人用 `CONFIG SET` 在线生效，有人通过容器启动命令传值，结果磁盘文件、运行时内存和环境变量三份配置互相打架，重启后行为立刻变样。

| 配置来源 | 生效时机 | 持久化风险 | 常见误用 |
| --- | --- | --- | --- |
| `redis.conf` | 启动加载 | 可版本化 | 多份模板混用 |
| `CONFIG SET` | 立即生效 | 重启丢失 | 临时排查忘回滚 |
| 启动命令行 | 启动生效 | 排障困难 | 覆盖文件值 |
| 容器环境变量 | 启动生效 | 变更需重建 | 敏感参数硬编码 |

我的治理原则只有一句：线上参数一律由版本库里的单一基线文件驱动，临时 `CONFIG SET` 只能用于应急，且必须在巡检系统里留下带过期时间的变更工单。

### 1.1 一次配置漂移复盘

去年三季度，我们做过一次全量盘点，把 46 个 Redis 实例的 `CONFIG GET` 结果导出成 JSON 并逐项 diff，结果比预想狼狈得多：同一套订单缓存，生产、预发、测试三套环境里 `maxmemory-policy` 出现了 `volatile-ttl`、`allkeys-lru`、`noeviction` 三种值。

最离谱的是一台跑了两年多的从节点，`save` 规则被人改成空字符串关闭了快照，`no-appendfsync-on-rewrite` 也被打开，问遍交接记录都说不出是谁改的。

我们把所有漂移项贴上责任人和变更单号，只有 31% 能追溯到位，剩下 69% 都是「临时排查后忘记回滚」。这个数字后来成了必须上版本库基线的直接依据。

还有一个反直觉的结论：漂移最多的参数不是 `maxmemory`，而是 `timeout`、`tcp-keepalive`、`slowlog-log-slower-than` 这类看似无关紧要的辅助项。它们平时不惹事，一旦连接假死或慢日志被关掉，排障就要多绕两小时。

## 二、maxmemory 与淘汰阈值审查

`maxmemory` 是最容易拍脑袋的配置。常见做法是宿主物理内存 32GB 就直接写 `28gb`，却忘了监控代理、OS 页缓存和 AOF 重写缓冲区都要占内存，更忽略了 `maxmemory` 必须按单实例而非整机计算。

我的经验值是按实例独占内存池折算：预留 15% 给 Fork、AOF 缓冲与碎片，再额外留 2GB 兜底。如果实例内存超过 16GB，还要单独评估 RDB 快照期间 `fork` 带来的写时复制放大，避免 RSS 冲到整机上限被 OOM Killer 选中。

| 业务场景 | 内存池 | 建议 maxmemory | 推荐策略 | 理由 |
| --- | --- | --- | --- | --- |
| 会话/验证码 | 8GB | 6.5gb | volatile-ttl | 只淘汰带过期键 |
| 商品详情缓存 | 24GB | 20gb | allkeys-lru | 无过期键也能回收 |
| 排行榜/热榜 | 16GB | 13gb | allkeys-lfu | 保护长尾高频热点 |
| 锁与幂等标记 | 4GB | 2gb | noeviction | 禁止静默丢锁 |

淘汰策略不能只看名字，还要联合 `maxmemory-samples` 与过期键分布审查。`lru` 模式下默认采样 5 个键，热点抖动大时放到 8 到 10 能明显降低误淘汰率，但单次淘汰耗时也会略微上升。

还有一个常被漏掉的指标是 `mem_fragmentation_ratio`。长期高于 1.5 时，逻辑内存远小于 RSS，此时仅调大 `maxmemory` 不会解决问题，反而会加速碎片膨胀，应结合 `activedefrag yes` 与低峰期主从切换完成缩容。

### 2.1 内存水位联合复核

只盯 `maxmemory` 数值不够，我每次审查都会同时拉取 `INFO memory` 里的 `used_memory`、`used_memory_rss`、`used_memory_peak`、`mem_fragmentation_ratio` 与客户端缓冲区五项，做一次交叉核对。

`used_memory_peak` 与当前值的差值能帮我判断实例是否刚经历过一轮突发写入。如果峰值长期逼近 `maxmemory` 的 95%，即便当前回落到 60%，也说明淘汰策略已经在高压下工作过，需要复核 `maxmemory-samples` 和键的 TTL 分布。

客户端输出缓冲区最容易被忽略。某个消费很慢的订阅方可以把 `client-output-buffer-limit pubsub` 撑到 200MB 以上，实例 RSS 会先于键内存到达上限，随后触发误判甚至阻塞。这类苗头在 `INFO clients` 的 `client_recent_max_output_buffer` 字段就能提前看到。

我现在把内存审查拆成三道阈值：键内存用来设 `maxmemory`，RSS 用来做宿主机告警，客户端缓冲区用来做连接级熔断。三者分开看，才不会出现键内存很空、整机却被 OOM 杀掉的误判。

这套口径我在三套环境都跑了一遍，最后把阈值写成巡检脚本里的常量，而不是留在 SOP 文档里，避免文档和脚本各说各话。

## 三、持久化参数三档基线对比

持久化参数没有银弹，关键在于明确这台实例到底能不能接受丢数据。业务方口头说「可以丢一点」往往意味着不能丢超过一分钟，而技术团队如果直接用默认 `save` 规则，RDB 间距可能是五分钟甚至更久。

我通常把持久化基线分为三档：纯缓存档只开 RDB 且放宽快照条件；准实时档开启 `appendonly yes` 并用 `everysec`；强一致档同时开启 AOF 与 RDB，并在发布前强制核对 `aof-use-rdb-preamble` 与重写阈值。

| 基线档位 | RDB 快照规则 | AOF 配置 | 丢数窗口 | 适用业务 |
| --- | --- | --- | --- | --- |
| 纯缓存档 | 900/1、300/100 | 关闭 | 5～15 分钟 | 页面与详情缓存 |
| 准实时档 | 3600/1 | everysec | 约 1 秒 | 会话与幂等状态 |
| 强一致档 | 1800/10 | always | 进程级接近 0 | 资金与库存预扣 |
| 归档分析档 | 原地写 RDB 副本 | 开启双写日志 | 分钟级 | 审计与离线回放 |

审查 `save` 规则时要避开「单次写入量陷阱」。`300 10` 看似只要求 10 次修改，但在高并发写入下几乎每五分钟触发一次 `bgsave`，而 `auto-aof-rewrite-percentage 100` 在持续流量下也会频繁触发重写。

我的建议是把 `auto-aof-rewrite-min-size` 提高到 512mb 到 1gb，并观察 `aof_rewrite_time_sec` 峰值。若重写期间主线程抖动超过 100ms，优先扩容磁盘 IO 或降低 `client-output-buffer-limit`，而不是简单关闭 AOF。

### 3.1 重写耗时实测口径

持久化参数调完一定要在低峰期实测，不能只凭配置文件看着合理。我的实测口径是：在从节点执行 `BGSAVE` 与 `BGREWRITEAOF`，观察 `INFO stats` 里的 `rdb_last_bgsave_time_sec`、`aof_rewrite_time_sec` 以及 `latest_fork_usec` 三项。

如果 20GB 内存实例的 `fork` 耗时超过 300 毫秒，主线程会出现明显请求抖动，这时优先检查是否跑在虚拟化存储或透明大页没关的环境，而不是盲目压低写入流量。

还有两个开关值得一并审查：`rdb-save-incremental-fsync` 与 `aof-rewrite-incremental-fsync` 都建议保持 `yes`，让子进程分批刷盘，避免一次性 `fsync` 把磁盘队列打满；`aof-load-truncated yes` 则能在 AOF 尾部残缺时尽量完成启动恢复，而不是直接拒绝启动。

预算特别紧的实例，我会把 RDB 与 AOF 的重写时间错开至少 30 分钟，防止两次 `fork` 叠加导致内存峰值翻倍。这条约束现在写进了发布平台的冲突检查，不再靠人记。

```yaml
# redis-baseline.yaml：准实时档只读基线片段
profile: realtime-aof
maxmemory: 20gb
maxmemory-policy: allkeys-lru
maxmemory-samples: 8
save: "3600 1"
appendonly: yes
appendfsync: everysec
auto-aof-rewrite-min-size: 768mb
auto-aof-rewrite-percentage: 100
aof-use-rdb-preamble: yes
stop-writes-on-bgsave-error: yes
```

## 四、主从复制与重写校验细节

持久化参数不是孤立存在的，它直接决定主从复制缓冲区的压力。AOF 重写或 RDB 快照期间主节点内存上涨，如果从节点同步慢，`repl-backlog-size` 不够就会触发全量重同步，形成越同步越卡的恶性循环。

审查复制参数时，我坚持三个必查项：`repl-backlog-size` 至少覆盖峰值写入速率乘 60 秒，`repl-timeout` 不宜低于 60 秒，`client-output-buffer-limit replica` 的硬限制要能容纳一轮 `bgsave` 的增量。

| 检查参数 | 默认值 | 建议基线 | 触发后果 | 调整依据 |
| --- | --- | --- | --- | --- |
| repl-backlog-size | 1mb | 256mb～1gb | 频繁全量同步 | 峰值写速率×60s |
| client-output-buffer-limit | 默认偏高 | 512mb 256mb 60 | 慢从被踢断链 | 单轮 RDB 增量 |
| repl-timeout | 60 | 60～120 | 误判断链反复重连 | 跨机房延迟 |
| repl-diskless-sync | no | 小集群设 yes | 子进程创建抖动 | 磁盘与带宽权衡 |

注意 `repl-diskless-sync-delay` 在大集群迁移时是双刃剑：设 5 秒能攒更多副本一次同步，但故障切换后等待时间同步拉长，实时业务建议设为 1 到 2 秒。

这里我踩过一次坑：一台从节点因 `client-output-buffer-limit` 设得过小，每次主节点重写都被踢，切主后备节点 MISS 率飙到 40%。后来把限制调到 256mb，并把告警挂到 `sync_partial_err` 指标上才彻底收口。

### 4.1 切换前的复制预检

主从切换是配置问题集中爆发的时刻。每次计划内切换前我都会跑一遍预检：先用 `INFO replication` 确认 `master_link_status:up`，再比对两端的 `maxmemory`、`appendonly`、`save` 是否完全一致。

其次看 `master_repl_offset` 与 `slave_repl_offset` 的差值，超过 10MB 时不允许直接切换，否则新主会带着一段缺失写入继续服务，缓存语义就和业务预期对不上了。

还有一点很隐蔽：从节点如果被监控脚本频繁执行 `KEYS` 或 `SCAN` 大键，切换后它立刻变成新的写主，延迟毛刺会被放大到全站。因此预检里我会顺带核对最近一小时的慢日志条数，超过 50 条就要求先定位来源。

预检脚本只读、不自动切主，避免一次误判引发更大范围的抖动。

## 五、只读模板与动态参数分发

治理配置基线不能靠文档约束，必须靠不可变模板和渲染流程。我的做法是把 `redis.conf` 拆成「静态基线模板 + 环境变量引用的动态渲染」，运行时由发布平台生成只读配置文件，挂载进容器或同步到配置中心。

动态参数只保留真正随环境变化的小集合：实例名、绑定地址、密码来源、集群节点拓扑、内存池大小。其余如持久化策略、淘汰策略、慢日志阈值全部写死在模板里，改动必须走代码评审。

| 参数类别 | 托管方式 | 允许热更 | 变更审批 | 示例 |
| --- | --- | --- | --- | --- |
| 安全与口令 | 密钥平台注入 | 否 | 双人复核 | requirepass |
| 内存与策略 | 模板固定 | 否 | 代码评审 | maxmemory-policy |
| 拓扑连接 | 发布平台渲染 | 视场景 | 自动校验 | cluster-announce-ip |
| 限流与超时 | 配置中心下发 | 是 | 单向审批 | timeout、maxclients |

`CONFIG REWRITE` 要明确禁用或审计：否则线上执行的临时 `CONFIG SET` 会被写回 `redis.conf`，下次重建容器时把未评审参数带进生产。我们在发布脚本里加了 `CONFIG GET` 快照比对，发现漂移即中止发版。

### 5.1 模板变更的评审要点

模板进仓库之后，最怕的是「顺手改一行」。我给 `redis.conf.tpl` 配了 CODEOWNERS 和最小评审人，凡是涉及 `appendonly`、`appendfsync`、`maxmemory-policy`、`save` 的改动，都必须由缓存负责人和业务负责人双签。

评审时我只问三个问题：改完之后最坏情况的丢数窗口是多久；内存峰值会不会突破单实例配额；主从切换或 AOF 重写时会不会触发连锁反应。答不上来就不合入。

渲染脚本本身也要做防御。我们在 CI 里加了一步「渲染后试启动」，用一次性容器加载生成的配置文件，日志里出现 `Ready to accept connections` 且没有 `Bad directive` 才算通过，避免单位写错这种低级错误带到预发。

另外，模板里禁止保留被注释掉的备用参数。曾经有同事把 `appendonly no` 注释后留在模板里，后来有人取消注释做实验，直接把实验配置带进了预发环境。

```bash
#!/usr/bin/env bash
# 渲染只读基线并校验关键阈值
set -euo pipefail
ENV_NAME="${1:?usage: render.sh <env>}"
OUT="/etc/redis/redis-${ENV_NAME}.conf"
sed -e "s/__ENV__/${ENV_NAME}/g" \
    -e "s/__MAXMEM__/${REDIS_MAXMEMORY:-18gb}/g" \
    templates/redis.conf.tpl > "${OUT}"
chmod 0440 "${OUT}"
grep -qE '^protected-mode yes$' "${OUT}"
grep -qE '^appendonly yes$' "${OUT}"
echo "rendered ${OUT} sha256=$(sha256sum "${OUT}" | cut -d' ' -f1)"
```

## 六、配置漂移巡检脚本落地

基线落库之后，真正考验治理的是线上漂移。我的巡检脚本每晚定时跑一次，只做只读检查，不自动改配置，把结果写入审计表并推送给值班群，连续两晚同项漂移则升级阻断发布。

巡检维度控制在五类：内存与淘汰策略、持久化开关与同步策略、复制与超时参数、危险命令禁用情况、慢日志与延迟阈值。每一项都带「期望值、实际值、责任人、发现时间」，避免告警变成无人认领的噪音。

```python
# redis_audit.py：只读巡检并计算配置漂移项
import redis

BASELINE = {
    "appendonly": "yes",
    "appendfsync": "everysec",
    "maxmemory-policy": "allkeys-lru",
    "protected-mode": "yes",
    "save": "3600 1",
    "lazyfree-lazy-eviction": "yes",
}

def audit(host: str, port: int = 6379) -> list[str]:
    cli = redis.Redis(host=host, port=port, decode_responses=True)
    drifts = []
    for key, expected in BASELINE.items():
        actual = cli.config_get(key).get(key, "<missing>")
        if actual != expected:
            drifts.append(f"{host}:{port} {key}={actual} 期望={expected}")
    info = cli.info("memory")
    ratio = info["mem_fragmentation_ratio"]
    if ratio > 1.5:
        drifts.append(f"{host}:{port} 碎片率过高 ratio={ratio:.2f}")
    return drifts
```

扫描频率在高峰期可能带来额外开销，建议单次 `CONFIG GET` 合并执行，单批不超过 20 个键；集群节点超过 200 个时按分片串行加 200ms 节流，避免巡检自身成为延迟毛刺的来源。

巡检输出我要求结构化成固定字段，同时落成文本日志和审计表两份。下面是从值班记录里摘出的一轮真实结果，可以看到「无主漂移」和「连续两晚漂移」是被区别对待的。

```text
[2026-12-27 02:10:03] audit cluster=order-cache-prod nodes=12 drift=3
- 10.20.3.11:6379 maxmemory=24gb expected=20gb owner=ops-a ticket=CHG-8821
- 10.20.3.14:6379 save="" expected="3600 1" owner=unknown ticket=missing
- 10.20.3.18:6379 mem_fragmentation_ratio=1.82 expected<=1.50 owner=cache-b
[2026-12-27 02:10:09] round1 pass=9 drift=3 blocked=1 escalated=false
[2026-12-28 02:10:02] round2 pass=9 drift=3 blocked=1 escalated=true
[2026-12-28 02:10:02] action: freeze-release=order-cache-prod reason=drift-repeated
```

### 6.1 漂移分级与升级条件

不是所有漂移都值得半夜叫人。我把漂移分成三级：只影响可观测性的，比如慢日志阈值，记为提示、次日处理；影响淘汰与内存行为的，比如 `maxmemory` 和策略，记为警告、当班修复；涉及数据安全的，比如 `appendonly` 被关、危险命令解禁，记为阻断、立刻冻结当晚发布。

连续两晚出现同一项漂移会触发升级：第一晚只通知责任人，第二晚自动生成变更冻结单并把实例标记为不可发布，直到责任人补齐变更单或者把参数回滚干净。

这套分级跑了三个月，夜间告警量下降约七成，但阻断类问题一条都没漏。原因很简单，值班同学不再被低价值告警淹没，才会认真看每一条阻断告警。

审计库还支持按责任人聚合。我们意外发现漂移最多的不是某位新人，而是一位习惯用 `CONFIG SET` 排障的老同事；后来给这类操作单独开了带过期时间的临时变更入口，他的漂移量才真正降下来。

每一条被校验拦下的变更，我都会把拦截原因同步到周报。连续两周同一参数被拦下，说明模板注释或培训有缺口，而不是某个人粗心。

巡检数据落入审计库后，可以做趋势分析。例如 `maxmemory-policy` 变更次数突然上升，说明最近有紧急扩缩容未走基线流程；`save` 被改成 `""` 则往往是人为关闭快照后忘记恢复。

```sql
-- 按周统计各实例配置漂移 Top 项
SELECT cluster_name,
       param_key,
       COUNT(*) AS drift_times,
       MAX(detected_at) AS last_seen
FROM redis_config_audit
WHERE detected_at >= NOW() - INTERVAL '7 days'
  AND matched = FALSE
GROUP BY cluster_name, param_key
HAVING COUNT(*) >= 2
ORDER BY drift_times DESC, last_seen DESC
LIMIT 20;
```

还有一种隐蔽漂移来自中间件代理层：客户端连的是 Proxy，真正的 Redis 后端却有两套参数。我们把审计基线绑定到「逻辑集群 + 物理实例」双维度，防止代理健康检查通过却掩盖了底层副本策略不一致。

## 七、灰度发布与回滚熔断策略

改配置最大的风险不是改错单参数，而是参数之间存在耦合。例如把 `maxmemory` 调小会让淘汰突然变猛，把 `appendfsync` 从 `everysec` 改成 `always` 会把写延迟抬高数倍，把 `noeviction` 改成 `allkeys-lru` 则可能让锁键被静默回收。

因此我坚持「单变量变更 + 同角色灰度」：先改一个从节点或一台非核心分片，保持 30 分钟观察窗，通过延迟、剔除数、复制延迟、重写耗时四项指标决定是否放量。

```mermaid
flowchart TD
    A[提交基线变更单] --> B[离线 diff 与互斥参数校验]
    B --> C[单实例只读演练 CONFIG SET]
    C --> D{延迟与淘汰指标达标?}
    D -- 否 --> E[立即还原旧配置并告警]
    D -- 是 --> F[灰度 10% 节点观察 30 分钟]
    F --> G{错误率与复制延迟正常?}
    G -- 否 --> E
    G -- 是 --> H[全量发布并归档审计快照]
```

回滚必须做到一键且可验证，不能只改回文件等下次重启。发布平台会预先生成 `lua` 回滚脚本，记录本次变更前的原始值，触发熔断条件时自动在各节点执行恢复，并在 60 秒后重新比对 SHA256 确认落盘。

```lua
-- rollback.lua：按变更快照恢复关键参数并刷新配置
local snap = redis.call('GET', 'baseline:snapshot')
if not snap or snap == '' then
  return redis.error_reply('missing baseline snapshot')
end
local pairs_list = cjson.decode(snap)
for i = 1, #pairs_list, 2 do
  redis.call('CONFIG', 'SET', pairs_list[i], pairs_list[i + 1])
end
return redis.call('CONFIG', 'REWRITE')
```

注意 `CONFIG REWRITE` 只适合托管物理节点的场景；容器化部署时应关闭回写，把最终生效配置导出到审计对象存储，保证 Pod 重建后仍严格按基线渲染，防止「回滚一次反而把旧配置写死」。

```json
{
  "change_id": "RDB-20261228-0091",
  "cluster": "order-cache-prod",
  "window_minutes": 30,
  "steps": [
    {"param": "maxmemory", "from": "20gb", "to": "18gb", "nodes": ["shard-02-slave"]},
    {"param": "maxmemory-samples", "from": "5", "to": "8", "nodes": ["shard-02-slave"]}
  ],
  "rollback_triggers": {"p99_ms": 35, "evicted_per_min": 50000, "repl_lag_mb": 128}
}
```

### 7.1 回滚演练与熔断阈值

回滚脚本最忌讳只写不测。我们规定每次基线变更上线后 7 天内，必须在预发跑一次注入演练：手动把 `maxmemory` 调到触发淘汰阈值，验证熔断条件能否在 3 分钟内自动恢复原值。

熔断阈值不是拍脑袋来的。延迟阈值取变更前 7 天 P99 的 1.2 倍，淘汰速率取日常均值的 5 倍，复制延迟取 `repl-backlog-size` 的 25%。任一项在 30 分钟观察窗内连续 5 分钟越线，就自动回滚并通知值班人。

演练中还发现，回滚脚本并发执行会在多个节点上同时触发重同步，反而造成二次抖动。现在平台强制串行回滚，单节点间隔 3 秒，等 `master_link_status` 恢复后再处理下一个。

灰度窗口内也禁止叠加其他变更。我们吃过一次亏：灰度期间另一位同事顺手调了 `timeout`，指标一抖就分不清是谁的责任，最后只能整体回退，白折腾两小时。

### 7.2 变更窗口与值班协同

变更窗口选择比脚本本身更重要。我们把核心缓存的基线变更固定在周二、周四凌晨 1 点到 3 点，避开报表任务和大促预热；每次变更提前一天在群里公示变更单号和支持人，当天值班同学有权对准备不足的变更直接叫停。

变更期间至少两人在线：一人执行、一人盯盘，盯盘只看四项核心指标，即 P99、淘汰速率、复制延迟和重写耗时。指标异常时先执行一键回滚，再讨论根因，不允许在故障现场反复调参试探。

这套协同规则落地后，变更成功率从最初的 78% 提到了 96%，剩下 4% 全部走有预案的回滚，没有一次演变成长时间故障。

## 八、六个高频坑与上线前检查清单

做了十几轮 Redis 基线治理后，我发现真正反复引发线上问题的不是冷门参数，而是几个看似不起眼的默认值与人手误操作。下面两张表是我每次巡检和变更前都会逐条核对的硬清单。

| 序号 | 高频坑 | 真实后果 | 规避动作 |
| --- | --- | --- | --- |
| 1 | maxmemory 按整机填写 | 快照 Fork 时瞬时 OOM | 单实例按 85% 内存池折算 |
| 2 | appendfsync 误设 always | 尾延迟翻倍甚至雪崩 | 准实时档统一 everysec |
| 3 | 关闭 bgsave 省 IO | 重启全量丢缓存 | 仅允许归档档关闭并口头签字 |
| 4 | 混用 CONFIG SET 不回滚 | 重启后参数神秘恢复 | 所有临时变更登记过期工单 |
| 5 | 淘汰策略用 noeviction 跑缓存 | 写满后全站写入失败 | 缓存与锁实例物理隔离 |
| 6 | 忽略 repl-backlog-size | 网络抖动引发全量同步雪崩 | 按峰值写速率×60 秒配置 |

| 检查项 | 合格标准 | 核验方式 |
| --- | --- | --- |
| maxmemory 水位 | 低于内存池 85% 且留 Fork 余量 | 基线脚本比对 |
| 淘汰策略匹配 | 与业务键类型及过期分布一致 | 配置审查表签字 |
| 持久化档位 | 与 RPO 承诺一致且重写耗时可接受 | 低峰实测 bgsave |
| 复制缓冲与超时 | 账单覆盖峰值 60 秒写入量 | REPLCONF 压测核验 |
| 危险命令收敛 | rename-command 禁用 flushall 等 | 只读巡检脚本扫描 |
| 配置漂移 | 三环境差异为 0，例外有审批 | 审计库趋势看板 |

### 8.1 治理节奏与落地顺序

如果团队还没做过基线治理，我不建议一上来就建平台。我的落地顺序是：第一周全量导出并 diff，摸清核心实例真实状态；第二周定出不超三档的基线模板；第三周上线只读巡检与告警；第四周才接入发布流程和灰度回滚。

前三周全是只读动作，不影响线上业务，但已经能让团队看到漂移全貌。等大家对着清单达成共识，再动发布链路，阻力会小很多。

落地后要设固定的复盘节奏，每月拉一次漂移趋势和故障工单做对照。实践里让规则活下来的不是制度文档，而是每次复盘后补进巡检脚本的那一条新规则。

新人接手 Redis 运维，我会让他先照着清单跑一遍只读巡检，再独立完成一次预发回滚演练。亲手把配置改坏一次、再靠一键回滚恢复过来，才算真正理解每个阈值的边界。

最后提醒一句，配置基线不是一次性文档，它应该像代码一样进仓库、跑 CI、有版本号。每次故障复盘都应该反哺到模板和巡检规则中，让同一个参数坑在团队里只踩一次。
