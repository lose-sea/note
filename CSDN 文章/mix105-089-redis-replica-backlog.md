# Redis 复制积压缓冲区实战：防全量重同步的容量测算

> 周五晚高峰主库网卡抖动 42 秒，20 台从库集体断连重连。重连后主库带宽飙满 10Gbps，内存瞬时上涨 2.3 倍，订单查询跟着毛刺 5 分钟——根因就是默认只有 1MB 的复制积压缓冲区。

> 很多团队把 Redis 主从复制当成“配完就忘”的基础设施，直到某次网络抖动或主从切换触发全量同步雪崩，才发现 `repl-backlog-size` 还停在默认值。今天我把这套容量测算、动态扩容与监控落地经验完整拆出来。

## 一、故障复盘：一次重连引发的同步雪崩

### 1.1 业务抖动如何触发雪崩

我们那套核心缓存集群由 1 主 2 从加 3 节点 Sentinel 组成，每台实例规格为 32C 64G，但 `repl-backlog-size` 沿用了 Redis 默认的 `1mb`。平时 QPS 稳定在 6 万左右，积压缓冲区每秒只写几百 KB，看起来风平浪静。

那天 20:14，机房核心交换机的聚合链路发生倒换，主从间出现 42 秒网络闪断。网络恢复瞬间，三组从库同时携带旧偏移量发起部分重同步请求，却全部返回 `CONTINUE 0`，直接退化成 RDB 全量同步。

主库为了同时服务 2 台从库的 `BGSAVE` 与全量发送，子进程 `fork` 占用大量页表，主线程被写时复制与网卡队列拖垮。我们从监控里看到主库出方向带宽打满 9.6Gbps，内存从 28GB 涨到 64GB 边缘并触发 swap 抖动，上层接口 P99 从 8ms 飙升到 1.9 秒。

### 1.2 从日志锁定同步失败线索

排查切主和断连问题，最直接的证据永远在 `redis.log` 和 `INFO replication` 里。我让值班同学立刻抓取主从两侧最近 500 行日志，很快看到从库打印了关键一行：`Partial resynchronization not possible (no cached master)`。

主库同期打印的则是：`Starting BGSAVE for SYNC with target: disk`，随后是连续的 `Background saving started`。这两条日志直接把问题钉死在复制积压区容量不足：断连 42 秒内产生的增量写流早已超过 1MB，环形缓冲区最老的那段偏移量被覆盖了。

```mermaid
flowchart TD
    A["从库断连重连发起 PSYNC"] --> B{"master_repl_offset<br/>是否落在积压区区间内?"}
    B -- "是: 命中缓存增量" --> C["返回 +CONTINUE<br/>增量追平 无全量"])
    B -- "否: 偏移量被覆盖" --> D["返回 +FULLRESYNC<br/>触发 BGSAVE 全量同步"]
    D --> E["主库 fork 发送 RDB<br/>高带宽 + 内存写时复制"]
    E --> F["从库清空旧数据并重载<br/>业务延迟毛刺"]
```

从上面的判定链路可以看出，是否触发全量同步只取决于一个核心边界：从库记录的 `slave_repl_offset` 是否还落在主库积压缓冲区的有效历史窗口内。只要窗口小于断连期间的写入总量，就会无条件退化成全量同步。

## 二、复制积压区的工作机制拆解

### 2.1 环形缓冲区的写入与覆盖

复制积压缓冲区是主库在内存里维护的一块固定大小连续空间，本质上是一个环形队列（Ring Buffer）。主库每次把写命令同步给在线从库的同时，也会把同一条字节流追加写入积压区。

只要 `repl_backlog_active` 为 `1`，主库就会持续往缓冲区里写数据。它的维护逻辑很朴素：维护一个起始偏移量 `repl_backlog_first_byte_offset` 和长度 `repl_backlog_histlen`，当新写入的数据超过分配容量时，最旧的字节会被静默覆盖。

在 Redis 6 及以上版本，写入流按标准 `RESP` 协议字节记录，而不是按命令条数计算。这意味着结构体、管道批处理和大 Key 操作会产生远超直觉的瞬时字节量，也是很多容量测算踩坑的地方。

### 2.2 PSYNC 偏移量如何判定命中

从库发起 `PSYNC replid offset` 时，主库会做三段校验：首先比对 `replid` 是否一致，其次检查请求的 `offset` 是否处于 `[first_byte_offset, first_byte_offset + histlen]` 区间内，最后还要校验待补发字节数没有超过缓冲区上限。

如果命中区间，主库只需计算环形数组的物理切片，把缺失的增量一次性发回并回复 `+CONTINUE`。如果偏移量小于起始偏移量，说明断连期间写流已经把老数据顶掉，主库只能回复 `+FULLRESYNC` 并启动 `BGSAVE`。

更隐蔽的一点在于，如果从库断连时间极短，但主库正好执行了 `FLUSHALL` 或大 Key `DEL`，单次写事件就能产生数 GB 的删除指令流或过期键清理流，同样会迅速冲垮积压区。

排查部分同步为何失败时，可以直接用 `INFO replication` 里的起始偏移量、历史长度和从库偏移量做一次区间判断，把日志结论和数值校验对应起来，避免只凭经验猜测。

```python
def in_backlog_window(first_byte_offset: int, histlen: int, slave_offset: int) -> bool:
    # 有效历史窗口为 [first_byte_offset, first_byte_offset + histlen]
    if histlen <= 0:
        return False
    return first_byte_offset <= slave_offset <= first_byte_offset + histlen
```

举例来说，若主库起始偏移量是 8.2GB、历史长度仅 1MB，而从库记录的偏移量停在 42 秒前，两者相差数百兆字节，函数会立刻返回 `False`。这时不用再怀疑网络或账号权限，问题就是环形窗口太小、老数据已经被新写流覆盖了。

## 三、容量测算模型与参数公式

### 3.1 写入速率峰值估算方法

我一般不会直接拍脑袋写一个 `512mb`，而是用“峰值复制写速率 × 最大容忍断连时长 × 安全系数”来算。复制写速率可以用主库 `master_repl_offset` 在高峰期的每秒增量来测，注意一定要取 P99 峰值，而不是均值。

举个我们核心订单缓存的例子：平稳期每秒复制流约 1.2MB，但大促或批量刷库时 P99 峰值能到 12MB/s；再加上网络切换、Sentinel 判定客观下线通常需要 5 到 30 秒，全量同步重试还可能拉长到 120 秒。

按公式 `所需容量 = 峰值写速率 × 容忍窗口 × 1.5` 计算，`12MB/s × 120s × 1.5 = 2160MB`，这就解释了为什么 1MB 甚至 128MB 在这种场景下都形同虚设。实操中，我们还会额外预留 30% 应对大 Key 删除时的瞬时尖峰。

### 3.2 断连窗口与安全余量取舍

不同业务场景对断连窗口的要求差异很大。冷读缓存哪怕全量同步一次也只是缓存穿透；但高频写入的状态机或库存扣减队列，一次全量重同步可能触发主库雪崩，所以必须按“最坏故障恢复时间”而不是“平均网络抖动”来兜底。

下面是我给团队整理过的容量测算对照表，覆盖了从小型会话到超高吞吐集群的常见规格：

| 业务类型 | 平稳写流 | P99 峰值写流 | 容忍断连窗口 | 推荐积压区大小 | 典型风险 |
|---|---|---|---|---|---|
| 会话与验证码 | 0.2 MB/s | 1.5 MB/s | 60 s | 16 MB | 全量同步少，但低配从库也需兜底 |
| 商品详情缓存 | 1.0 MB/s | 6.0 MB/s | 120 s | 256 MB | 批量刷新时瞬间冲满默认 1MB |
| 订单状态缓存 | 2.5 MB/s | 12.0 MB/s | 120 s | 512 MB | 需防大 Key 过期集中驱逐 |
| 风控与限流计数 | 5.0 MB/s | 25.0 MB/s | 180 s | 1 GB | 高基数量化写流，内存预算需评估 |
| 实时库存热写 | 8.0 MB/s | 40.0 MB/s | 180 s | 2 GB | 必须配切主演练与副本限流 |

需要提醒的是，积压区不是越大越好。它整块常驻主库内存，分配 2GB 就意味着主库可用内存和 RDB 快照空间直接减少 2GB；如果从库很多且经常掉线，盲目设 8GB 反而会让主库 OOM。

### 3.3 用工具自动采集峰值

为了避免人工估算遗漏峰值，我写了一个简单的 Python 采集脚本。它在业务晚高峰运行 5 分钟，每 2 秒读取一次 `master_repl_offset` 并记录每秒增量，最后自动算出 P99 速率和建议的积压区大小。

```python
import time, subprocess

def get_offset():
    out = subprocess.check_output(["redis-cli", "-p", "6379", "INFO", "replication"], text=True)
    for line in out.splitlines():
        if line.startswith("master_repl_offset:"):
            return int(line.split(":")[1])
    raise RuntimeError("offset not found")

samples, prev, t0 = [], get_offset(), time.time()
while time.time() - t0 < 300:
    time.sleep(2)
    cur = get_offset()
    samples.append((cur - prev) / 2.0)  # bytes/sec
    prev = cur

samples.sort()
p99 = samples[int(len(samples) * 0.99) - 1]
peak = samples[-1]
recommend_mb = max(64, int(p99 * 120 * 1.5 / 1024 / 1024))
print(f"P99={p99/1048576:.2f}MB/s, Peak={peak/1048576:.2f}MB/s, 建议={recommend_mb}MB")
```

把这段脚本放到预发环境压测或者生产低峰回放流量上跑一遍，比拍脑袋定参数靠谱得多。如果输出值超过 1GB，就说明主库写放大已经偏高，应当同步排查是否存在大 Key 或高频脚本写入。

## 四、线上动态扩容与配置落地

### 4.1 用 CONFIG SET 动态扩容

线上主库不可能随便重启，好在 Redis 支持通过 `CONFIG SET` 在线修改积压区大小。命令本身很简单，但有一个极易被忽略的副作用：调整大小会重建环形缓冲区并暂时清空已有历史窗口。

如果刚好在扩容瞬间有从库触发重连，仍旧可能落空。因此我一般挑在业务低峰、且主从 `master_link_status` 全部为 `up` 时执行，扩容后立刻观察 `INFO replication` 的同步统计。

```bash
# 先查看当前容量与命中状态
redis-cli -h 10.0.4.12 -p 6379 CONFIG GET repl-backlog-size
redis-cli -h 10.0.4.12 -p 6379 INFO replication | grep -E "offset|backlog|sync"

# 低峰期动态扩容到 512MB（注意会重建缓冲区）
redis-cli -h 10.0.4.12 -p 6379 CONFIG SET repl-backlog-size 512mb
redis-cli -h 10.0.4.12 -p 6379 CONFIG SET repl-backlog-ttl 3600

# 扩容后复核生效大小与活跃标志
redis-cli -h 10.0.4.12 -p 6379 CONFIG GET repl-backlog-size repl-backlog-ttl
```

此外，`repl-backlog-ttl` 默认为 `3600` 秒，含义是当所有从库都断连超过一小时后，主库会自动释放积压区内存。在具备自动扩容的云上或内存紧张实例上，这个值建议保持 3600；但如果你所在网络偶发超过一小时的维护窗口，可以适当调到 `7200` 以避免长期断连被清空。

### 4.2 持久化配置与容器启动项

动态修改只存在内存里，主库下次重启或故障切转移交时就失效了，所以必须同步写入配置文件、配置中心与容器编排模板。我们用的是 Redis 7.2 官方镜像配合 ConfigMap 管理 `redis.conf`。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-master-conf
data:
  redis.conf: |
    port 6379
    maxmemory 48gb
    maxmemory-policy allkeys-lru
    repl-backlog-size 512mb
    repl-backlog-ttl 3600
    repl-diskless-sync yes
    repl-diskless-sync-delay 5
    repl-ping-replica-period 10
    client-output-buffer-limit replica 512mb 128mb 60
```

如果集群不使用 Kubernetes，而是通过 Ansible 直接分发本地配置文件，我也会把同样一套参数写入 `/etc/redis/redis.conf` 模板，并在发布流水线里做逐项 diff 校验，防止线上模板与编排配置悄悄漂移。

```ini
# /etc/redis/redis.conf 主从统一模板
repl-backlog-size 512mb
repl-backlog-ttl 3600
repl-diskless-sync yes
repl-diskless-sync-delay 5
repl-timeout 60
repl-ping-replica-period 10
client-output-buffer-limit replica 1gb 256mb 90
```

本地模板与 ConfigMap 保持字段值完全一致非常关键。曾经有同事只改了 ConfigMap，却忘了同步 Ansible 模板，结果新扩容的主库切主后积压区又退回默认值，演练时直接暴露了配置双轨的问题。

其中 `repl-diskless-sync-delay 5` 是我强烈建议加上的一项。它让主库在触发全量同步前等待 5 秒，把同时重连的多台从库合并到同一次无盘发送里，避免 20 台从库各自引发一次 `BGSAVE`。

至于 `client-output-buffer-limit replica`，很多团队默认设成 `256mb 64mb 60`，当从库网络变慢时，主库为了不阻塞自己会把复制输出缓冲越积越大，最终在 60 秒内硬踢掉从库，反倒制造了下一轮重连雪崩。如果大流量集群已把积压区拉到 512MB 以上，建议把硬限制同步放宽到 `1gb 256mb 90`。

## 五、多从库扇出与切主场景校验

### 5.1 主从切换时的积压区衔接

单靠一主两从扩好积压区还不够，Sentinel 切主时存在一个经典窗口：旧主库宕机，新主库被选出来，其他从库转向连新主的同时，旧主恢复后也会作为从库回连。

在新主上任初期，它的 `repl-backlog-size` 必须已经提前按集群最高规格配置好。否则新主虽然接得住主写入，却无法缓冲其他从库的追赶尾延迟，瞬间触发连环全量同步。我们的做法是在统一镜像和模板里把每台节点都配成相同容量的积压区，不区分主从。

另外，如果业务重连风暴发生，旧主恢复回连前要先确认它上面没有残留脏写。Redis 协议里从库会发 `PSYNC` 并附带旧 `replid` 与偏移量，若新主已经产生新的复制历史，只要积压区够大，就能无缝把旧主变为新增从库。

### 5.2 监控指标与告警阈值设计

积压区配置完不是结束，而是监控的开始。最核心的思路是盯三个维度：窗口剩余时间、部分同步失败率、全量同步频次。一旦积压区被顶穿，监控必须在业务雪崩前 3 分钟内报警。

| 监控指标 | 数据来源 | 健康参考区间 | 危险阈值 | 处置动作 |
|---|---|---|---|---|
| `repl_backlog_histlen` | `INFO replication` | < 60% 分配容量 | > 85% 持续 60s | 评估扩至 2 倍并排查大 Key |
| `sync_full` 增量 | `INFO stats` | 每日 0～2 次 | 单小时 >= 2 次 | 告警升级，核查网络与积压区 |
| `sync_partial_ok` 占比 | `INFO stats` | >= 95% | < 80% | 检查从库网络与偏移量断档 |
| `master_link_status` | 从库 `INFO` | 100% up | 任一下线 > 30s | 检查复制流与输出缓冲 |
| `repl_backlog_active` | 主库 `INFO` | 1（常驻开启） | 0 且存在从库 | 检查是否误配 `0` 关闭积压区 |

我们把这组指标通过 Redis Exporter 暴露给 Prometheus，并用下面的告警规则兜底。特别注意不要只看 `connected_slaves`，它只说明当前连着，看不出积压区是不是已经在危险边缘。

```json
{
  "alert": "RedisReplicaBacklogNearFull",
  "expr": "redis_replication_backlog_histlen_bytes / redis_replication_backlog_size_bytes > 0.85",
  "for": "2m",
  "labels": { "severity": "warning", "team": "infra-cache" },
  "annotations": {
    "summary": "Redis 复制积压区已用超 85%",
    "action": "执行偏移速率测算，低峰扩容并核查大Key删除任务"
  }
}
```

如果 `sync_partial_ok` 长期偏低但 `sync_full` 又没大幅飙升，通常意味着部分从库在反复重试失败后被应用层静默降级，或者监控指标抓取自 Prometheus 聚合时没有按实例标签细分。

## 六、真实故障案例复盘与调优

### 6.1 大 Key 清理引发的队列积压

去年双十一预热前，运营后台跑了一次商品缓存清理任务，用 Lua 脚本对一个存了 120 万字段的 Hash 连续执行 `HDEL`，随后又补了一轮 `EXPIRE`。表面看主线程 QPS 没爆，但 `master_repl_offset` 在 28 秒内暴涨了 1.6GB。

当时主库积压区刚调到 `256mb`，结果 12 秒后就覆盖了旧字节，清理任务期间网络短暂重传恰好让一台从库掉了偏移量，直接触发全量同步。复盘结论有两条：一是大 Key 清理必须分批异步删除（Redis 4.0+ 的 `UNLINK` 或分批 `HSCAN+HDEL`），二是积压区容量不能只看日常写流，要加“异常写流倍数”。

为了解决单次大 Key 清理产生巨量复制流的问题，我们把后台脚本改成了“小批量删除 + 外部限速”的模式。每次只取固定数量的字段删除，随后主动休眠几十毫秒，让复制流在时间轴上平滑摊开，主库积压区就不会在几秒内被连续覆盖。

```lua
-- 单次只删除少量字段，由外部脚本按间隔循环调用
local key = KEYS[1]
local limit = tonumber(ARGV[1]) or 500
local reply = redis.call("HSCAN", key, 0, "COUNT", limit)
local fields = reply[2]
if #fields == 0 then return 0 end
local args = {"HDEL", key}
for i = 1, #fields, 2 do
    args[#args + 1] = fields[i]
end
return redis.call(unpack(args))
```

注意 `HSCAN` 返回的是字段名与字段值交替排列的数组，所以循环步长必须取 2，只把字段名丢进 `HDEL`。把这段脚本挂到限速任务里以后，同样的 120 万字段清理耗时从 28 秒拉长到约 15 分钟，但复制流峰值被压到原来的二十分之一，期间从库断连再也没触发过全量同步。

另外，清理完成后最好主动记录一条变更审计日志，把 key 名称、字段规模、执行窗口和操作人写进去。这样下次再看到 `master_repl_offset` 异常抬升时，值班同学能第一时间对上任务记录，而不是靠猜是哪条业务在批量写数据。

### 6.2 参数调整前后的效果对比

我们把积压区从 `256mb` 调到 `1gb`，并把 `repl-diskless-sync-delay` 从 `0` 改为 `5`，同时把大 Key 清理脚本拆成每批 5000 字段、间隔 50ms 执行。

调整后连续观测了两周：高峰期自然断连 7 次，全部命中 `sync_partial_ok`；大 Key 清理期间 `histlen` 峰值到 620MB，安全落在 1GB 窗口内；全量同步触发次数从调整前的每周 4～6 次降到了 0 次。

### 6.3 复核脚本与压测验证

每次扩容完，我都会用下面这段 Python 脚本跑一次健康检查。它会读取 `INFO replication`、`INFO stats` 和 `CONFIG GET`，把容量、已用比例与增量同步命中率打印出来，方便值班验收留档。

```python
import subprocess

def info(section):
    out = subprocess.check_output(["redis-cli", "-p", "6379", "INFO", section], text=True)
    return dict(line.split(":", 1) for line in out.splitlines() if ":" in line)

rep, st = info("replication"), info("stats")
histlen = int(rep.get("repl_backlog_histlen", 0))
full, partial = int(st.get("sync_full", 0)), int(st.get("sync_partial_ok", 0))
used_ratio = histlen / max(1, histlen) if histlen else 0
print({
    "role": rep.get("role"),
    "first_offset": rep.get("repl_backlog_first_byte_offset"),
    "master_offset": rep.get("master_repl_offset"),
    "sync_full": full,
    "sync_partial_ok": partial,
    "partial_hit_rate": f"{partial / max(1, full + partial) * 100:.1f}%",
})
```

运行脚本时要注意一个细节：Redis 主库长期无人连接时 `repl_backlog_active` 可能是 `0`，即使配置了 `repl-backlog-size` 也不会预分配内存；只要有任意一个从库建立复制连接，缓冲区就会立即按配置大小分配。

## 七、六个高频坑与避坑对照

在多次扩容、切主与容灾演练里，下面六个坑踩中率最高。我按“现象—根因—正确做法”整理成对照表，发版前建议逐条对照。

| 高频坑 | 典型现象 | 真实根因 | 正确做法 |
|---|---|---|---|
| 沿用默认 1MB | 网络闪断 15 秒即全量同步 | 未按复制写流峰值估算 | 按 P99 速率 × 120s × 1.5 设 256MB 起 |
| 忽略动态扩容副作用 | `CONFIG SET` 后短暂全量 | 扩容会重建并清空环形缓冲 | 低峰执行，避开从库重连窗口 |
| 从库与主库配置不一致 | 切主后新主积压区过小 | 只改了主库配置文件 | 所有节点模板统一配置 |
| 复制缓冲与输出缓冲失衡 | 从库频繁被踢断 | 输出缓冲硬限小于积压区需求 | 放宽到 1gb/256mb/90 并配无盘延迟 |
| 大 Key 批量删除 | 瞬时写流暴涨冲穿积压区 | `DEL` 与过期风暴产生巨量写流 | 改用 `UNLINK` 或分批清理加限速 |
| 忽略 `repl-backlog-ttl` | 长维护后重连全量 | 断连超 1 小时缓冲被释放 | 长窗口场景调到 7200s 并配监控 |

这六个坑里，最常被低估的是动态扩容和输出缓冲失衡。很多同学把积压区改大后，反而因为在高峰执行 `CONFIG SET` 亲手制造了一次全量同步。

另外，如果你在用 Redis Cluster，每个分片的主从关系是独立的，必须逐分片核对 `repl-backlog-size`，不能只在集群总览里看平均内存余量。积压区是按节点常驻内存扣减的，64 个分片每片多 512MB，总内存就会多出 32GB。

## 八、上线前检查清单与最终结论

### 8.1 上线前逐项核对

为了防止配置漂移，我们把积压区改造的验收项固化成了上线前检查清单。每次新建实例池或调整规格时，运维与研发都按表核对并截图留档。

| 检查项 | 达标标准 | 验证方式 | 责任人 |
|---|---|---|---|
| 容量测算留档 | 有 P99 写流与测算公式记录 | 采集脚本输出截图 | DBA |
| 模板持久化 | 主从节点 `repl-backlog-size` 一致 | `CONFIG GET` 巡检脚本 | 运维 |
| 切主演练 | 模拟 60s 断连仍命中部分同步 | 演练 `INFO stats` 增量 | 研发 |
| 告警覆盖 | 使用率 >85% 与全量频次有告警 | Prometheus 规则加载检查 | SRE |
| 大 Key 清理限速 | 批量清理单批 < 5000 字段 | 代码评审与压测记录 | 研发 |
| 内存预算复核 | 积压区不超实例内存 10% | `redis-cli memory stats` | DBA |

### 8.2 可执行结论

把整套经验浓缩成三条可以直接落地的规则：第一，核心写缓存实例的 `repl-backlog-size` 一律不低于 `256mb`，写流超过 10MB/s 的按 `512mb` 到 `1gb` 起步；第二，改配置务必在低峰期操作，并同步沉淀到配置模板保证切主后不退化；第三，监控上死盯 `histlen` 使用率、`sync_full` 与 `sync_partial_ok` 三件套。

如果只能记住一句话：复制积压区不是省内存的地方，它买的是故障期间“不触发全量雪崩”的安全险。把 512MB 内存花在主库里，远比事后花两小时扛全量同步风暴划算得多。

最后补充一个容易忽略的运维习惯：每次主从扩容、规格变更或网络割接前，都提前跑一次断连窗口演练，人为在从库侧阻断复制连接 60 秒再恢复，确认 `sync_partial_ok` 确实加一。只有实测通过，容量测算才不是纸面数字，下一次真正的交换机倒换来临时，团队心里才会有底。
