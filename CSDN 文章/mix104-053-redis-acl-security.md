# Redis ACL 权限治理实战：按业务拆账号、禁用高危命令与审计

> 凌晨两点，核心订单缓存命中率跌到 0%，数据库 QPS 飙升 14 倍。
> 排查发现是个测试迁移脚本错连生产 Redis，顺手执行了 `FLUSHDB`。
> 当时整套集群共用一个 `requirepass`，三十多个服务共享最高权限，连谁敲的命令都追不到。

这件事后，我带团队把线上 6 套主从和 2 套 Cluster 全部迁到了 Redis ACL 体系。本文复盘账号拆分、高危命令封禁、灰度迁移、审计脚本与高频踩坑，可直接照着落地。

## 一、为什么单密码模式迟早要出事故

很多团队觉得 Redis 放在内网、挂上 `requirepass`、再改掉 `FLUSHALL` 就够了。业务一多，这种单密码模式的脆弱性会集中爆发。

### 1.1 误删全库的那次事故

那次事故的源头是一个临时导数任务。研发把生产地址粘进了本地环境变量，初始化清理逻辑直接清空了 db0 的 480 万个热点键。不到三十秒，商品详情、购物车、会话态全部穿透回源，数据库连接池瞬间打满。

更痛的是复盘阶段。翻遍日志只知道来源落在某台宿主机网段，根本定位不到具体是哪个服务和负责人，只好把十几个业务组都拉进应急会议逐一排查。

从此我们定了硬规矩：不同信任等级的服务严禁共用同一套 Redis 凭据，哪怕业务出 bug，爆炸半径也要锁在自己的键前缀里。就算有人再次把地址填错，最多也只会影响单一非核心域，绝不会牵连订单和支付。

### 1.2 ACL 规则与旧模式对比

Redis 6.0 引入 ACL 后，可以像数据库一样给每个服务配独立账号、密码、键范围和命令集。下表列出它与旧模式的差异。

| 对比维度 | 旧模式 | Redis ACL | 落地收益 |
| --- | --- | --- | --- |
| 身份识别 | 全局单一密码 | 独立用户名 | 精确追溯到服务 |
| 命令控制 | 全局改名置空 | 按账号白名单 | 管理与业务分离 |
| 键隔离 | 不支持 | `~` 与选择器 | 防跨业务误覆盖 |
| 密码轮换 | 需重启或硬切 | 多密码并存 | 轮换零停机 |
| 审计溯源 | 无专门记录 | 原生 `ACL LOG` | 秒级定位越权 |

只要版本在 6.2 以上（推荐 7.0+），就应果断从 `requirepass` 迁移到 ACL。迁移并不需要改写业务逻辑，核心工作量集中在梳理各服务实际调用的命令清单与键前缀，通常一台集群花半天就能摸排清楚。

## 二、ACL 核心语法与匹配顺序

刚写 ACL 最容易栽在规则顺序和默认行为上。我在预发调试时，就曾把 `-@all` 放错位置，导致只读账号意外拿到写权限。

### 2.1 四类授权项的语义边界

一条规则由空格分隔的令牌组成，涵盖启停、凭据、命令、键和频道。启停用 `on`/`off`，密码用 `>明文` 或 `#SHA256`。

生产配置一律强制使用 `#<hex>` 哈希，防止备份泄露明文。命令用 `+cmd` 和 `-cmd`，键用 `~pattern` 或 `%R~`/`%W~`/`%RW~`，频道用 `&pattern`。其中 `%R~` 表示只读访问对应前缀，`%W~` 表示只写，`%RW~` 表示同时允许读写，语义非常直观。

需要注意的一个细节是，对于多键命令如 `MGET`、`SUNION` 或事务里的多个指令，Redis 会逐个校验涉及的所有键。只要有一个键不在白名单内，整条命令就会被直接拦截并返回权限错误，避免出现“部分成功部分失败”的脏状态。

### 2.2 按顺序求值的隐蔽规则

Redis 按**严格从左到右**解析规则，右侧会覆盖左侧同名操作。新建账号默认无任何权限，隐式处于关闭且禁命令状态。

常见误区是写成 `-keys +@read`。因为 `KEYS` 属于 `@read`，右边的 `+@read` 会重新放开它。

稳妥写法始终遵循三步：**先归零（`reset` 或 `-@all`）、再加白名单、最后挖黑洞**。

```mermaid
flowchart TD
    A["客户端发起命令"] --> B{"已 AUTH 认证?"}
    B -- "否" --> C["查 default 是否 nopass"]
    C -- "否" --> R1["NOAUTH 并记审计"]
    C -- "是" --> D["用 default 规则"]
    B -- "是" --> D2["用当前用户规则"]
    D --> E{"命令允许?"}
    D2 --> E
    E -- "否" --> R2["NOPERM command"]
    E -- "是" --> F{"Key 匹配选择器?"}
    F -- "否" --> R3["NOPERM key"]
    F -- "是" --> G{"频道匹配 &pattern?"}
    G -- "否" --> R4["NOPERM channel"]
    G -- "是" --> H["执行命令并返回"]
```

触发 `NOPERM` 时，Redis 会同步写入内存 `ACL LOG`，记录来源 IP、账号、原因与次数。这套日志不走磁盘，单次记录开销极小，即便在每秒数万次的高并发场景下，也不会拖慢正常业务的响应延迟。

还要留意一个容易踩的细节：如果一个服务使用老版本客户端，握手阶段不会发送用户名，此时连接会自动归属到 `default` 账号。如果 `default` 被提前关闭或没配密码，业务启动时会立刻报认证失败，这一点在灰度阶段必须重点核验。

### 2.3 选择器语法解决多键隔离

Redis 6.x 中命令和键模式是笛卡尔积，无法做到“A 前缀读写、B 前缀只读”。Redis 7.0 的括号选择器彻底解决了这一痛点。

| 修饰符 | 作用 | 写法示例 | 常见误区 |
| --- | --- | --- | --- |
| `reset` | 清空旧规则 | `reset on #hash` | 漏加导致旧权限残留 |
| `+@cat` | 增删命令分类 | `+@read -@dangerous` | 以为能拦住慢命令 |
| `%R~pat` | 键级读写分离 | `%R~cfg:* %RW~ord:*` | 6.x 中混用报错 |
| `allkeys` | 放开全部键 | 仅应急管理用 | 误粘进业务账号 |
| `&pat` | 频道匹配限制 | `resetchannels &ord:*` | 放 `+@pubsub` 忘限频 |
| `(...)` | 独立子规则 | `(+@read %R~cfg:*)` | 与主规则边界混淆 |

## 三、按业务角色拆解最小权限账号矩阵

规则语法再熟，如果账号命名和分层混乱，最后仍会退化成“人人要 `+@all`”。建议按 RBAC 思路先定角色，再按服务分配。

### 3.1 业务账号命名与分级

我们统一使用 `<环境>_<域>_<服务>_<角色>`，如 `prod_order_api_rw`、`prod_report_etl_ro`。看名字就能判断风险等级，值班同学在告警里扫一眼就能立刻找对人，不需要再去查权限对照表。

口令统一由脚本生成 32 位以上随机串存入 KMS，配置只落 SHA256 哈希。同时要求业务键自带前缀，如订单用 `ord:*`，库存用 `inv:*`。如果老业务存在大量无前缀的散落键，可以先在代码里逐步收敛，或者在过渡期按实际前缀列白名单，切忌因为嫌麻烦直接写 `~*`。

### 3.2 五类典型角色权限设计

把线上几十个客户端抽象后，95% 需求都能收敛为五类角色。探针只需 `+ping`，不必为了健康检查放开 `+@admin`。

| 角色 | 命令白名单 | 键范围 | 禁用重点 |
| --- | --- | --- | --- |
| 业务读写 | `-@all +@read +@write +@transaction +ping -@slow -@dangerous` | `%RW~<biz>:*` | `keys`/`flush`/`config` |
| 报表只读 | `-@all +@read +ping +client|setname` | `%R~<biz>:*` | 全部写与大键遍历 |
| 监控采集 | `-@all +ping +info +memory|stats +slowlog|get +config|get` | `resetkeys` | 读写键与 `config|set` |
| 主从复制 | `-@all +psync +replconf +ping` | `resetkeys` | 数据面与管理命令 |
| 应急管理 | `+@all -flushall -flushdb` | `~* &*` | 默认 `off` 审批开启 |

### 3.3 禁用默认账号的过渡法

`default` 账号最终必须 `off`，但切忌第一天直接关死。不少老组件和健康探针握手不传用户名，会隐式命中 `default`。

建议分三步过渡：先降权到只留 `+ping` 观察 7 天；确认 `ACL LOG` 无业务拒绝后保留密码再看 3 天；最后执行 `default off`。实测下来，这个节奏能把绝大多数隐藏在定时任务、老脚本和第三方 Exporter 里的隐式连接全部揪出来。

另外，建议给每个服务在建立连接时显式设置 `client_name`（对应 `CLIENT SETNAME`），例如 `order-api-pod-3`。这样将来一旦在 `CLIENT LIST` 或 `ACL LOG` 里看到异常调用，能直接精确到具体实例，排障效率会翻倍。

## 四、封堵高危命令与危险参数组合

加上 `-@dangerous` 不等于万事大吉。线上事故有一半源于不在该分类里的阻塞扫描和脚本命令。

### 4.1 必须封禁的阻塞与破坏指令

数据毁灭与逃逸类一律封死：`FLUSHALL`、`FLUSHDB`、`SHUTDOWN`、`DEBUG`、`MODULE`、`CONFIG|SET`、`MIGRATE`、`RESTORE`、`ACL`。

历史上多起 Redis 入侵都是借 `CONFIG SET dir` 写入计划任务或公钥得手。Redis 7 支持子命令粒度，监控号配 `+config|get -config|set` 最稳妥。同样地，`ACL|LOAD`、`ACL|SAVE` 和 `SLOWLOG|RESET` 这类会改变运行态或抹除证据的子命令，也应该严格收口给运维应急账号。

对于确实需要 `MODULE` 或 `MIGRATE` 的运维平台工具，建议走临时授权或专用白名单账号，平时保持关闭状态。切不可为了某个低频工具顺手把高危指令留在常驻业务账号里，留下长期隐患。

### 4.2 容易漏掉的间接风险命令

真正容易把主线程打挂的，常是下面几个看似普通的命令：

- **`KEYS`**：属 `@read`，百万键即阻塞数百毫秒，改用 `SCAN` 或直接封禁。
- **`CLIENT KILL/PAUSE`**：误用可能踢断全集群连接。
- **`SMEMBERS/HGETALL`**：碰到大键会打满网卡和输出缓冲。
- **`EVAL/EVALSHA`**：死循环或动态拼键易越界，仅按需授权。

### 4.3 读写命令分类与白名单

下面是脱敏后的 `users.acl` 基准模板，密码全用 `#sha256` 哈希，且 `default` 已彻底关闭。

```text
# 关闭 default，防无用户名连接绕过审计
user default off sanitize-payload resetkeys resetchannels -@all

# 订单读写账号（7.0+ 选择器隔离）
user prod_order_api_rw on #8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92 (+@read +@write -keys -flushdb -flushall -@dangerous %RW~ord:*) (+@read %R~cfg:*) +ping +client|setname

# 监控只读账号
user prod_monitor_ro on #4813494d137e1631bba301d5acab6e7bb7aa74ce1185d456565ef51d737677b2 resetkeys resetchannels -@all +ping +info +slowlog|get +memory|stats +client|list

# 应急账号（默认 off）
user ops_breakglass off #7c6a180b36896a0a8c02787eeafb0e4c8f6e8d29a8f147c4f9b76d1f6982a311 ~* &* +@all -flushall -flushdb
```

写完先在测试实例用 `ACL DRYRUN` 预演，确认放行与拒绝均符合预期再落盘。

```bash
# 生成高熵口令与 SHA256 哈希
PASS=$(openssl rand -hex 24)
HASH=$(printf '%s' "$PASS" | sha256sum | awk '{print $1}')
echo "HASH=#$HASH"

# 预演读写与拒绝逻辑
redis-cli --user ops_tmp ACL DRYRUN prod_order_api_rw GET ord:1001
redis-cli --user ops_tmp ACL DRYRUN prod_order_api_rw SET cfg:sw 1
redis-cli --user ops_tmp ACL DRYRUN prod_order_api_rw FLUSHDB

# 重载并回查规则
redis-cli --user ops_tmp ACL LOAD
redis-cli --user ops_tmp ACL LIST
```

我把这些 `DRYRUN` 断言接进了 CI，每次改 `users.acl` 都自动起容器校验通过才允许合入。这套用例通常不到五秒就能跑完，却帮我们挡掉了至少四次“顺手多放了一个 `+@admin`”或者“把 `-keys` 写反位置”的低级失误。

在评审新增规则的合并请求时，团队还约定了一条原则：申请人必须在描述里写清楚业务场景、需要放行的命令列表以及键前缀范围。如果某次变更申请放开 `~*` 或 `+@all`，必须升级给安全负责人和值班主管双人审批。

## 五、持久化配置、热加载与灰度迁移

我们曾踩过一个大坑：值班同事用 `ACL SETUSER` 加账号忘了 `ACL SAVE`，两周后宿主机重启，新账号直接消失，业务全线报 `WRONGPASS`。

### 5.1 配置优先级与重启丢失

`redis.conf` 中 **`aclfile` 与内联 `user` 不能混写**，否则启动报错。线上建议外置 `users.acl`，以 Git 仓为唯一事实源，改完挂盘执行 `ACL LOAD`。

```yaml
services:
  redis-master:
    image: redis:7.2-alpine
    command:
      - redis-server
      - /usr/local/etc/redis/redis.conf
      - --aclfile
      - /etc/redis/acl/users.acl
    volumes:
      - ./redis.conf:/usr/local/etc/redis/redis.conf:ro
      - ./users.acl:/etc/redis/acl/users.acl:ro
      - redis-data:/data
    restart: unless-stopped
```

挂载时加上 `:ro` 只读标记，可防止运行期误敲 `ACL SAVE` 造成配置与 Git 仓漂移。同时建议把宿主机上的 `users.acl` 文件权限设为 `chmod 600`，属主限定为运行 Redis 的专用系统账号，避免同机其他普通进程偷读配置内容。

在 Kubernetes 环境中，则可以把 `users.acl` 存进 Secret 并通过卷挂载到容器里。需要注意的是，Secret 挂载更新存在几十秒的同步延迟，更新后应由运维脚本确认文件哈希已变更，再批量触发各节点执行 `ACL LOAD` 完成热加载。

### 5.2 零停机切换的四步策略

从 `requirepass` 迁到 ACL 分四步走，全程零停机：

1. **先增账号**：保留 `default` 不动，先导入全部业务账号。
2. **灰度发版**：客户端读 `REDIS_USER` 与 `REDIS_PASSWORD`，从边缘到核心分批切。
3. **审计清零**：查 `CLIENT LIST` 中 `user=default` 连接归零且 48 小时无意外 `NOPERM`。
4. **关默认号**：降权观察一周后设 `default off`，删除旧 `requirepass`。

客户端侧建议显式捕获认证与越权异常，并保留 `+ping` 支撑连接池心跳。

```python
import os, redis
from redis.exceptions import AuthenticationError, NoPermissionError

pool = redis.ConnectionPool(
    host=os.environ["REDIS_HOST"],
    port=int(os.getenv("REDIS_PORT", "6379")),
    username=os.environ["REDIS_USER"],
    password=os.environ["REDIS_PASSWORD"],
    max_connections=64, socket_timeout=1.5,
    health_check_interval=30,
)
rdb = redis.Redis(connection_pool=pool, decode_responses=True)

def get_order(oid: str) -> str | None:
    try:
        return rdb.get(f"ord:{oid}")
    except (AuthenticationError, NoPermissionError) as exc:
        print(f"[ACL_DENIED] err={exc}")
        raise
```

### 5.3 主从复制与哨兵账号联动

漏配复制账号会导致从节点重启后狂刷 `NOPERM`。在 `users.acl` 建 `repl_sync`（`-@all +psync +replconf +ping`），并在 `redis.conf` 配齐 `masteruser` 与 `masterauth`。

Sentinel 架构同理，单独分配 `sentinel_user`，在 `sentinel.conf` 中成对配置 `sentinel auth-user` 与 `sentinel auth-pass`，避免继续依赖 `default`。主从节点同时开启鉴权后，切换演练也务必跑一遍：手动触发一次主从倒换，确认新主和新从之间能正常同步数据、不出现断链报错。

还有一个容易忽略的细节是 Redis Cluster 场景。集群里所有节点必须维护完全一致的 `users.acl` 副本，因为 `ACL SETUSER` 默认不会自动在节点间广播同步。如果某个新账号只在主节点创建而漏了从节点，主备切换的那一秒，所有连到新主的客户端都会瞬间报错。

## 六、构建 ACL 拒绝日志与自动化审计

没有审计的门禁等于摆设。接入 `ACL LOG` 告警的第一周，我们就揪出了 3 个遗留越权脚本，其中一个每小时都在扫全库 `KEYS *`。

### 6.1 ACL LOG 字段解读

`acllog-max-len` 默认 128，生产建议调至 **1024**，防重试风暴冲掉首次现场。关键字段包括 `reason`（`auth/command/key/channel`）、`object`、`username`、`count` 和 `client-info`。

注意 `ACL LOG` 仅存内存且只记拒绝事件。管理账号的正常操作，需配合堡垒机或代理审计补齐。

### 6.2 采集告警与定期对账脚本

我们每分钟拉取一次 `ACL LOG`，按时间戳增量推送，避免重复刷屏告警。

```python
import os, redis

def collect_acl(host: str, port: int, state: str) -> list[dict]:
    r = redis.Redis(host=host, port=port, username=os.environ["MON_USER"],
                    password=os.environ["MON_PASS"], socket_timeout=2,
                    decode_responses=True)
    last = float(open(state).read()) if os.path.exists(state) else 0.0
    out, mx = [], last
    for e in r.execute_command("ACL", "LOG", 200):
        ts = float(e["timestamp-last-updated"]) / 1000.0
        if ts <= last:
            continue
        mx = max(mx, ts)
        out.append({"user": e["username"], "reason": e["reason"],
                    "obj": e["object"], "cnt": e["count"], "ts": ts})
    open(state, "w").write(str(mx))
    return out
```

事件序列化为 JSON 后推送至日志平台或群机器人，便于按账号与原因聚合分级。

```json
{
  "alert_type": "redis_acl_denied",
  "severity": "warning",
  "instance": "prod-order-redis-01:6379",
  "username": "prod_report_etl_ro",
  "reason": "command",
  "object": "keys",
  "count_delta": 14,
  "client_addr": "10.24.18.73:51422",
  "hint": "请改用 SCAN 替代 KEYS"
}
```

告警阈值上，`auth` 失败每分钟超 20 次或触碰 `flushdb/config` 直接打 Critical；普通键越权打 Warning 抄送服务负责人。上线第一个月建议每周花十分钟扫一遍聚合报表，把重复出现的误报调优掉，避免值班群沦为“狼来了”噪音源。

定期对账同样重要。我们每个月会把线上所有节点的 `ACL LIST` 导出，与 Git 仓库里的基准文件逐行做差异比对。一旦发现有节点存在仓库里没有的临时账号或多余权限，立刻触发安全工单复核，彻底杜绝手工改完忘了收回的漂移问题。

### 6.3 权限变更的评审与回滚

遇到报错要求“先开 `+@all`”时一定要守住底线，看日志缺哪条补哪条。每次变更前自动留带时间戳快照，出抖动 3 秒即可覆盖并 `ACL LOAD` 回滚。

每季度盘点僵尸账号：连续 90 天未在监控出现的账号先置 `off`，观察两周无异常后再删除。

## 七、落地 ACL 治理的六个高频踩坑

真正在生产推起来，边角问题往往最费时间。下面总结六个实测最疼的坑及快速诊断方式。

### 7.1 账号失效与连接池雪崩

最凶险的是轮换密码没有重叠窗口。一旦老连接断开重连，全员 `WRONGPASS` 会直接引发雪崩。

正确做法是先 `ACL SETUSER app >new_pass` 让新旧并存，全量发版后再用 `<old_pass` 摘除旧口令。整个轮换过程中建议把新旧并存窗口拉长到至少 24 小时，确保所有异步批处理任务、定时脚本和长驻消费者都至少重启或重连过一次，确认旧口令零命中后再彻底下线。

另外，连接池配置里一定要打开合理的心跳检测间隔和退避重连策略。否则某个子账号临时失效时，几十个 Pod 每毫秒疯狂重连，不仅自己 CPU 打满，还会把 Redis 的连接握手线程和 `ACL LOG` 缓冲区一起打爆，掩盖掉真正的故障原因。

### 7.2 规则覆盖与选择器陷阱

补加规则误写 `reset` 会抹掉旧密码；把 `-keys` 放左边会被 `+@read` 覆盖。排查时先跑四条只读命令十秒见底。

```bash
# 查看最终生效规则
redis-cli --user ops_admin ACL GETUSER prod_order_api_rw

# 查找仍使用 default 的连接
redis-cli --user ops_admin CLIENT LIST | grep "user=default" | head -n 10

# 查看近期拒绝事件
redis-cli --user ops_admin ACL LOG 30 | grep -E "reason|username|object"

# 验证具体命令放行结果
redis-cli --user ops_admin ACL DRYRUN prod_order_api_rw HGET ord:100 st
```

六个高频坑的根因与根治方案汇总如下。

| 序号 | 高频坑 | 根因 | 修复与预防 |
| --- | --- | --- | --- |
| 1 | 顺序覆盖 | `-keys` 在 `+@read` 左侧 | 先归零再放行最后封禁 |
| 2 | 忘 `ACL SAVE` | 命令仅改内存未落盘 | 以 GitOps + `ACL LOAD` 为准 |
| 3 | 漏放 `PING` | 忽略客户端心跳探测 | 默认保留 `+ping +client|setname` |
| 4 | 急关 `default` | 存在未传用户名的老连接 | 降权观察 7 天再 `off` |
| 5 | 漏配复制号 | 缺 `masteruser` 或 `+psync` | 建独立 `repl_sync` 配齐 |
| 6 | 轮换无重叠 | 直接覆盖旧密码 | 用 `>new` 并存后再 `<old` 摘除 |

## 八、生产变更前的 ACL 上线检查清单

改完配置不验证等于盲飞。每次上线前我都先跑探针，再逐项勾选清单。

### 8.1 变更前与灰度期核对项

对开通 Lua 的业务账号，用最小探针在测试前缀实测“允许写、越权拒、高危拒”。

```lua
local ok_key = "ord:__acl_smoke__"
local deny_key = "inv:__acl_smoke__"
local r1 = redis.pcall("SET", ok_key, "1", "EX", 10)
local r2 = redis.pcall("SET", deny_key, "1", "EX", 10)
local r3 = redis.pcall("FLUSHDB")
return {
  tostring(r1),
  type(r2) == "table" and r2.err or "ALLOW_ERR",
  type(r3) == "table" and r3.err or "ALLOW_ERR"
}
```

### 8.2 切换后与常态化巡检

下面八项建议直接贴进变更单，运维研发双确认后再推进生产。

| 阶段 | 检查项 | 验证方式 | 通过标准 |
| --- | --- | --- | --- |
| 变更前 | `users.acl` 语法 | 临时容器 `ACL LIST` | 零报错无混写 |
| 变更前 | 口令哈希化 | 检索无 `>` 明文 | 100% 为 SHA256 |
| 变更前 | 高危命令封禁 | 批跑 `ACL DRYRUN` | 毁灭管理类全拒 |
| 变更前 | 回滚快照 | 查备份权限与时间 | 近 5 份 3 秒回滚 |
| 灰度期 | 主从复制状态 | `INFO replication` | 链路持续 `up` |
| 灰度期 | `default` 清零 | `CLIENT LIST` 过滤 | 48 小时零业务连接 |
| 上线后 | 日志容量告警 | `acllog-max-len` | ≥1024 且告警通 |
| 上线后 | 僵尸账号复核 | 对比部署清单 | 无 90 天未用账号 |

**写在最后：** ACL 治理的难点不在语法，而在忍住“先给 `+@all` 跑通”的冲动。把账号拆细、把高危命令关进笼子、把审计告警接通，这三件事扎实做完一次，凌晨被误操作叫醒的概率就会直线下降。今天就可以从调大 `acllog-max-len 1024`、盘点连接来源和拆出监控只读号开始，第一步越小越稳。
