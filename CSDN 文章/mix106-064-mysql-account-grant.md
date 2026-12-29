# MySQL 账号与权限治理实战：最小权限与来源限制

> 凌晨两点，核心订单库突然出现大量误删，事后追查发现十几个微服务共用一个 `root@%` 账号。
> 我们用一个周末盘点了 47 个数据库账号，回收 23 个多余权限，把来源限制从 `%` 收紧到具体网段。
> 这篇文章完整复盘治理过程：盘点测绘、权限拆分、来源收敛、密码轮换、审计告警与上线检查，全部是可直接执行的 SQL 和脚本。

## 一、一次越权事故的完整复盘

先交代背景。我们有一套运行了三年的订单主库，MySQL 8.0.32，日写入约 1800 万行，连接它的后端服务有 9 个，定时任务 4 个，报表和对账查询各 1 套。三年里数据库账号只增不减，最终形成了 47 个账号、21 个角色混用的局面。

其实账号治理这件事，团队内部提过不止一次。每次都被“业务先上线、权限回头再收”挡了回来，原因是没人愿意承担改账号带来的连接中断风险。直到这次误删，才让所有人意识到，拖延的成本会以事故的方式一次性结算。

### 1.1 凌晨的误删告警

那晚 02:14，监控系统连续发出 6 条告警：订单表 `t_order` 行数在 3 分钟内从 4200 万跌到 3970 万。值班同事第一反应是代码 bug，但很快在 binlog 里找到了对应的 `DELETE FROM t_order WHERE status = 3` 语句，共执行了 17 次。

执行账号不是业务账号，而是运维早期留下的 `root@%`。某个临时报表任务把线上库当成了测试库，手动执行了一段清理旧数据的 SQL，忘记加时间条件，一次删掉 230 万行。好消息是 binlog 格式为 `ROW`，我们从凌晨 4 点开始按时间点恢复，早上 8 点半补齐数据。

恢复过程并不轻松。因为主库只保留了 72 小时的 binlog，我们需要先找到误删前最近一次全量备份，再逐段回放事件，中间还跳过了两条半提交的大事务。事后算了一笔账：两个人熬夜六个小时，业务订单查询降级接近四小时，损失远大于当初做治理的投入。

### 1.2 根因究竟在哪里

复盘会上我们把根因拆成三层，而不是简单归罪于“人点错了”。

第一层是连接入口过度集中：9 个服务共用 3 个账号，其中 2 个带 `ALL PRIVILEGES`。第二层是来源限制形同虚设，37 个账号的 host 是 `%`，意味着只要知道密码，从办公网、测试网甚至公网穿透都能连。第三层是权限变更没有留痕，谁在什么时候加的权限，只能翻三年来的聊天记录。

下面这张表是我们当时的粗略摸底，问题集中度一目了然。

| 账号类型 | 账号数 | 带 ALL 权限 | host 为 % | 近一年未使用 |
| --- | --- | --- | --- | --- |
| 业务服务账号 | 18 | 14 | 15 | 3 |
| 运维与 DBA 账号 | 7 | 7 | 5 | 1 |
| 报表与对账账号 | 9 | 2 | 9 | 4 |
| 测试遗留账号 | 13 | 5 | 8 | 13 |

看到“近一年未使用”这一列有 21 个账号时，大家都沉默了。这些幽灵账号平时没人记得，但密码可能散落在各种配置文件里，是最大的隐患。

为了避免只靠人工翻配置，我们写了一段脚本从 `information_schema` 和 `mysql.user` 里把使用时间、权限、来源全部拉出来，作为后续治理的底账。

```sql
SELECT u.user, u.host, u.account_locked,
       GROUP_CONCAT(u.priv, ',') AS privs
FROM (
  SELECT User AS user, Host AS host, account_locked, 'SELECT' AS priv
  FROM mysql.user WHERE Select_priv = 'Y'
  UNION ALL
  SELECT User, Host, account_locked, 'INSERT' FROM mysql.user WHERE Insert_priv = 'Y'
  UNION ALL
  SELECT User, Host, account_locked, 'DELETE' FROM mysql.user WHERE Delete_priv = 'Y'
  UNION ALL
  SELECT User, Host, account_locked, 'ALL' FROM mysql.user WHERE Super_priv = 'Y'
) u
GROUP BY u.user, u.host, u.account_locked
ORDER BY u.user;
```

这个查询写法不算优雅，但它有个优点：不需要 `SHOW GRANTS` 逐账号执行，一次就能扫完全库，适合放在巡检脚本里每日跑一次。

跑完的结果印证了猜测：47 个账号里有 14 个带 `Super_priv`，13 个测试遗留账号里只有 2 个最近三个月连过，而且相当一部分账号的密码修改时间集中在两年前同一天，说明批量初始化后就再没人动过。

## 二、账号盘点与权限测绘实操

治理的第一原则是先看清现状再动手。我给自己定了三条盘点规则：所有账号必须有归属人和用途，权限必须能追溯到具体库或表，来源必须是网段或固定 IP。

### 2.1 导出全部账号清单

第一步是把 `mysql.user` 里所有账号连同最后修改时间导出。MySQL 8.0 的密码字段已经是 `authentication_string`，不再有明文，但 `password_last_changed` 字段能帮我们识别三年没换过密码的老账号。

导出之后我按“归属人”建了一张台账，字段包括账号名、服务名、负责人、依赖方、权限范围、来源网段和最后使用时间。台账放在 Git 仓库里走评审，比散落在文档里靠谱得多。

台账建好后，我请每个服务的负责人当众认领自己的账号。这个环节比想象中有效：有 6 个账号没人认领，还有 3 个账号的负责人在两个月前已经离职。认领结果直接决定后续动作，无主账号先锁定观察，有主账号进入拆分流程。

### 2.2 用系统表测绘权限

MySQL 8.0 引入了角色和 `mysql.role_edges`，很多团队用过角色却没清理过关系。如果直接用 `SHOW GRANTS`，只能看到角色名看不到继承出来的具体权限，经常出现“以为只给了只读，实际继承了写权限”的错觉。

我写了一段 Python 脚本，递归展开角色边，把每个账号的有效表级、库级权限合并成一份 JSON 报告。这样谁的权限最大、哪些权限是通过角色“顺带”拿到的，都能一眼看出来。

```python
import json, subprocess

def grants(user, host):
    sql = f"SHOW GRANTS FOR '{user}'@'{host}'"
    out = subprocess.check_output(["mysql", "-NBe", sql], text=True)
    return [ln.strip() for ln in out.splitlines() if ln.strip()]

report = {}
rows = subprocess.check_output(
    ["mysql", "-NBe", "SELECT user, host FROM mysql.user"], text=True
).splitlines()
for line in rows:
    u, h = line.split("\t")
    report[f"{u}@{h}"] = grants(u, h)
json.dump(report, open("grants_report.json", "w"), indent=2)
```

脚本跑完后生成 `grants_report.json`，我们再把它和代码仓库里的数据源配置文件做交叉比对：配置里出现的账号如果在报告中权限过大，就列入整改清单。

交叉比对还暴露了一个细节：有 4 个只读账号通过角色继承了 `DELETE` 和 `UPDATE`，原因是两年前有人为了省事直接给公共角色加了写权限，之后一直没人回头检查。如果没有展开角色，这类问题靠肉眼几乎发现不了。

## 三、最小权限拆分的落地实践

盘点的结论很直接：账号粒度太粗，权限给得太满。我们决定按“服务 + 用途”二维拆分，任何账号都不能既读又写再带 DDL。

为了不打断业务，整个过程分三批灰度：先建新账号并授权，再让一两个低风险服务切到新账号观察三天，最后统一替换其余服务。每批次都留下回滚脚本，只需把连接串改回旧账号即可恢复，实操下来没有出现一起线上事故。

### 3.1 按服务拆分账号

拆分时我用了一张对照表，把原来的粗粒度账号映射成新账号。原则是每个微服务最多两个账号：一个只读用于查询接口，一个读写用于写入接口。

| 新账号命名 | 用途 | 权限范围 | 典型使用方 |
| --- | --- | --- | --- |
| order_rw | 订单写入与查询 | `t_order` 等 4 张表 CRUD | 订单服务 |
| order_ro | 订单只读 | `t_order` 等 4 张表 SELECT | 对账与报表 |
| pay_rw | 支付流水写入 | 支付库 3 张表 CRUD | 支付服务 |
| migrate_ddl | 结构变更 | 仅 DDL，限变更窗口 | DBA 工单系统 |

“写账号不授 `SELECT`”，这是很多人没注意到的细节。只读和读写分开，数据库本身就能挡住大部分误操作。

这套规则落地后账号数量从 47 个压缩到 19 个，单看数量好像变复杂了，但每个账号的用途、负责人、权限范围都能写在一行台账里。更重要的是，任何一次越权操作都能通过账号名直接追溯到具体服务和用途。

### 3.2 读写账号的边界

新账号的授权全部落到表级，而不是 `db.*`。这样即便未来有人在库里加了敏感表，也不会被旧账号自动继承。

```sql
CREATE ROLE 'role_order_rw', 'role_order_ro';

GRANT SELECT, INSERT, UPDATE, DELETE
  ON orderdb.t_order TO 'role_order_rw';
GRANT SELECT, INSERT, UPDATE, DELETE
  ON orderdb.t_order_item TO 'role_order_rw';

GRANT SELECT ON orderdb.t_order TO 'role_order_ro';
GRANT SELECT ON orderdb.t_order_item TO 'role_order_ro';

CREATE USER 'order_rw'@'10.20.1.%' IDENTIFIED BY '<strong_pwd>';
GRANT 'role_order_rw' TO 'order_rw'@'10.20.1.%'
  DEFAULT ROLE 'role_order_rw';
```

这里用了角色，但把角色和账号绑定的关系收敛到单一入口，后续调整权限只改角色，不用逐账号重发。

从权限流向上看，整个访问链路是这样的：

```mermaid
flowchart LR
    A[订单服务 Pod] -->|TLS 3306| B[order_rw]
    C[报表任务] -->|只读| D[order_ro]
    B --> E[role_order_rw]
    D --> F[role_order_ro]
    E --> G[(orderdb.t_order)]
    F --> G
    H[DBA 工单] -->|临时账号| I[migrate_ddl]
    I --> G
```

图里特意把 DBA 的 `migrate_ddl` 单独画出来，因为它只在变更窗口存在，窗口结束就自动回收，不能常驻。

表级授权的维护成本确实高一些，我们的做法是把建表和授权放进同一个变更流程：新表由迁移脚本建好后，自动生成对应的授权工单，DBA 审核后再合并到发布流水线。刚开始大家嫌麻烦，跑顺之后反而省掉了反复沟通的口头申请。

## 四、来源限制与网段收敛实操

权限再细，如果 host 还是 `%`，等于把门锁了却没装门。我们把来源限制当成和密码同等重要的一等公民。

### 4.1 来源主机怎么填写

MySQL 的 host 字段支持精确 IP、网段通配和主机名。我们的做法是业务账号必须绑定 Pod 所在网段，运维账号必须绑定跳板机 IP 或 VPN 出口，任何账号都不允许出现 `%`。

| 账号角色 | 允许来源 | 示例写法 | 失效场景 |
| --- | --- | --- | --- |
| 业务读写 | 应用网段 | `'order_rw'@'10.20.1.%'` | Pod 扩容跨网段需同步 |
| 报表只读 | 离线网段 | `'order_ro'@'10.20.9.%'` | 离线任务迁移要改授权 |
| DBA 运维 | 跳板机固定 IP | `'dba_admin'@'10.20.0.31'` | 跳板机更换需登记 |
| 外部对账 | 专线固定 IP | `'recon_ro'@'172.16.8.12'` | 对方出口变动需提前通知 |

网段太宽不行，太窄也不行。我们选的是 `/24` 网段加固定 IP 组合，既方便 Pod 调度，也能把风险控制在单个可用区。

还有一个容易忽略的配置是 `skip_name_resolve`。如果没开，MySQL 会对每个连接做反向 DNS 解析，既拖慢认证，又可能因为 DNS 抖动导致合法 IP 被拒。我们在开启来源限制的同时把这项也打开了，连接建立时间从平均 4 毫秒降到了 1 毫秒以内。

### 4.2 网段划分与灰度

域名形式的 host 在 DNS 解析失败时会导致连接报错，排查成本很高，所以我们坚持用 IP 网段。灰度时先给 2 个新账号放开新网段，观察一周再替换旧账号。

```bash
# 验证某账号只允许从指定网段访问
mysql -h 10.20.1.15 -u order_rw -p -e "SELECT CURRENT_USER(), @@hostname;"
# 预期输出 order_rw@10.20.1.% 与主库主机名

# 从跳板机(10.20.0.31)尝试连接，应被拒绝
mysql -h 10.20.1.15 -u order_rw -p -e "SELECT 42;"
# ERROR 1045 (28000): Access denied for user 'order_rw'@'10.20.0.31'
```

每次调整 host 前，我们会在变更单里附上两条验证结果：允许的来源能连、禁止的来源被拒。少一条就不上线。

这套正反验证后来被写进了自动化测试。CI 流水线里有一个安全用例，会在应用网段和运维跳板机上分别尝试连接，前者期望成功、后者期望报 1045，任何一次失败都会阻断发布。这样一来，网段扩缩容或者网络策略调整带来的意外放开，都能在变更当天被拦住。

## 五、密码策略与凭据轮换方案

来源限制解决“从哪来”，密码策略解决“拿什么来”。两者叠加，账号才真正安全。

### 5.1 密码复杂度参数

MySQL 8.0 自带 `validate_password` 组件，我把要求定成：长度 16 位以上，大写、小写、数字、特殊字符各占一类，字典中常见词直接拒绝。

```yaml
# /etc/mysql/conf.d/security.cnf
[mysqld]
validate_password.policy       = STRONG
validate_password.length       = 16
validate_password.mixed_case_count = 1
validate_password.number_count = 1
validate_password.special_char_count = 1
default_password_lifetime      = 90
require_secure_transport       = ON
```

`default_password_lifetime` 设为 90 天，配合 `require_secure_transport` 强制 TLS，基本堵住了长期不换密码和明文传输两个口子。CLI 脚本和旧 SDK 要通过 `ssl-mode=REQUIRED` 显式声明，否则连接会直接失败。

需要提醒的是，组件默认并没有安装，要先执行 `INSTALL COMPONENT 'file://component_validate_password'` 才能在配置文件里生效。我们当时改完参数重启后策略没起作用，查了半天才发现是少了这一步。

### 5.2 定期轮换方案

轮换最怕影响业务。我们的做法是“双密码并行 + 灰度发布”：先新增一个密码版本，让一半实例切换过去，确认无报错后再删旧密码。MySQL 8.0.14 之后支持 `ALTER USER ... RETAIN CURRENT PASSWORD`，可以实现无缝过渡。

| 轮换步骤 | 执行方 | 校验指标 | 回滚方式 |
| --- | --- | --- | --- |
| 生成新密码 | 轮换脚本 | 长度与复杂度检查 | 无需回滚 |
| 保留旧密码 | DBA | `SHOW CREATE USER` 含双密码 | 旧密码仍在 |
| 分批替换配置 | 发布平台 | 第一批 20% 报错率低于 0.1% | 恢复旧配置 |
| 发布后 24 小时 | 自动任务 | 旧密码连接数为 0 | 保留旧密码 |
| 删除旧密码 | DBA | 无 1045 报错激增 | 重新下发旧密码 |

这个流程跑了三轮之后，我们把轮换从“年度大工程”变成了每月自动执行的小任务。

轮换期间我会盯三个指标：连接拒绝的 1045 报错数、各实例活跃连接数、业务接口 P99 延迟。第一轮轮换时我们一次性替换了全部实例的密码，虽然保留了旧密码，但部分连接池没有重新建连，导致 6 个旧连接一直挂着，直到 24 小时后清理才断开。之后再不敢跳过分批执行这一步。

## 六、审计日志与异常检测建设

治理不是一次性动作，必须靠审计兜底。没有日志的权限管控，和没做差不多。

### 6.1 开启审计插件

社区版没有企业审计插件，我们用 `general_log` 做短时采样，用 binlog 和性能视图做长期审计。测试环境保留 14 天全量 `general_log`，生产只在周一凌晨 2 点的低谷采样窗口开启 30 分钟，避免磁盘被打爆。

```sql
SET GLOBAL general_log = 'ON';
SET GLOBAL log_output = 'TABLE';
-- 采样 30 分钟后关闭
SELECT LEFT(argument, 120) AS sql_tail, user_host, COUNT(*) AS cnt
FROM mysql.general_log
WHERE command_type IN ('Query', 'Execute')
  AND (argument LIKE 'delete%' OR argument LIKE 'drop%')
GROUP BY user_host, sql_tail
ORDER BY cnt DESC
LIMIT 20;
```

这里有个小坑：`general_log` 表是 MyISAM 引擎，写入时会锁表，生产上不要长期开启。我们只在排查窗口开启，窗口结束立刻关闭并清理表。

清理动作也要谨慎。有一次同事忘了关采样，连夜写入的日志把临时表撑到 40GB，磁盘告警打断了主库备份。后来在脚本里加了自动关闭逻辑：采样任务用定时器触发，30 分钟后无论成败都执行关闭并截断。

### 6.2 高危语句监控方案

比起全量日志，更有效的是对高危语句做实时检测。我把 `DELETE`、`UPDATE`、`DROP`、`TRUNCATE`、`GRANT` 列为高危，用 Python 定时扫描 binlog 或审计表，命中就发告警。

```python
import re, subprocess

HIGH = re.compile(r"^\s*(DELETE|DROP|TRUNCATE|GRANT|ALTER)\b", re.I)

def check_binlog(binlog, pos):
    sql = f"SHOW BINLOG EVENTS IN '{binlog}' FROM {pos}"
    out = subprocess.check_output(["mysql", "-NBe", sql], text=True)
    for ln in out.splitlines():
        parts = ln.split("\t")
        if len(parts) < 6:
            continue
        event, info = parts[1], parts[5]
        if HIGH.match(info):
            print(f"[HIGH] {event} -> {info[:100]}")

check_binlog("mysql-bin.000315", 12894)
```

逻辑不复杂，但配合每天定时运行，确实在两周内抓到了一个测试脚本误连主库的问题。对于真正的大表删除，我们要求必须落在工单里并带 `WHERE` 条件与影响行数预估。

告警发出后我们约定 10 分钟内必须有人响应，确认是否为已知变更。误报也很常见，比如定时归档任务会规律性地删除历史数据，这些白名单用账号名加时间窗口匹配，避免真正的高危语句被大量噪音淹没。

## 七、账号回收与变更流程建设

新账号建得快，旧账号收得慢，是所有团队的通病。必须把回收做成流程的一部分，而不是靠人记得。

### 7.1 离职与下线账号

每个账号在台账里必须带两个日期：创建日期和最近使用日期。脚本每周对比一次，超过 30 天未使用的账号发提醒给负责人，超过 90 天自动锁定。

```bash
#!/usr/bin/env bash
set -euo pipefail
MYSQL="mysql -NBe"

# 找出 90 天未使用且未锁定的账号，导出锁定语句
$MYSQL "SELECT CONCAT('ALTER USER ''', user, '''@''', host, ''' ACCOUNT LOCK;')
       FROM mysql.user
       WHERE account_locked='N' AND is_role='N'
         AND (password_last_changed IS NULL
              OR password_last_changed < NOW() - INTERVAL 90 DAY);" \
  > lock_candidates.sql

# 人工确认后执行
mysql < lock_candidates.sql
```

锁定而不是直接删除，是为了留出观察期。锁定 60 天后仍无人认领，再由 DBA 在变更窗口执行 `DROP USER`。

这套机制上线三个月，我们锁定了 9 个账号，其中 3 个被负责人重新激活并说明用途，剩下 6 个顺利清理。比起一次性大扫除，这种细水长流的方式阻力小得多，也不会给业务带来突兀的变更。

### 7.2 权限变更走工单

所有新授权都必须走工单，工单里带 JSON 凭证，记录申请人、目标账号、SQL 语句和过期时间。

```json
{
  "ticket": "DBA-2026-1218-07",
  "applicant": "order-service",
  "account": "order_rw@10.20.1.%",
  "statement": "GRANT SELECT ON orderdb.t_order_stat TO role_order_rw",
  "effective": "2026-12-18T20:00:00+08:00",
  "expires": "2027-03-18T20:00:00+08:00",
  "reviewer": "dba-lead"
}
```

临时权限一律带 `expires` 字段，到期自动回收。我们把工单审批和执行脚本串起来，减少了 80% 的“帮我加个权限”的私聊。

每个季度末我们还会做一次完整复核：把台账、`mysql.user`、角色关系三方对账，输出差异清单交给各服务负责人确认。最近一次复核发现了 3 处漂移，都是手工在控制台临时授权却没有回填台账造成的，这类操作后来在数据库审计里被彻底禁止。

## 八、六个高频坑与上线检查清单

治理做完不等于结束，这两年里踩过的坑我整理成清单，新项目直接对照。

### 8.1 高频踩坑复盘

| 坑点 | 具体表现 | 后果 | 规避方式 |
| --- | --- | --- | --- |
| 用 `%` 图省事 | 账号 host 为 `%` | 任意来源可连 | 强制网段或固定 IP |
| 角色权限继承失控 | 只读账号继承写角色 | 越权写入 | 定期展开角色边审计 |
| 密码写在代码里 | 仓库中出现明文 | 泄露即沦陷 | 密钥管理加定期轮换 |
| 忘记回收临时账号 | 变更后账号常驻 | 幽灵入口 | 带过期时间自动回收 |
| DNS 作为 host | 解析抖动 | 连接偶发失败 | 坚持使用 IP 网段 |
| 只测正常连接 | 未验证拒绝场景 | 限制形同虚设 | 正反双向验证 |

其中“只测正常连接”是最隐蔽的一条。我们曾经配好了网段限制，但因为跳板机也在同网段，测试时从跳板机连接成功了，误以为没问题，后来才发现限制只做了一半。

另外还有一条坑我们没写进表里：改了权限之后忘了执行 `FLUSH PRIVILEGES` 的旧习惯。角色机制下多数变更即时生效，但手工修改 `mysql.user` 仍然需要刷新，因此我们统一禁止直接改系统表，一律通过 `CREATE USER`、`GRANT`、`ALTER USER` 走标准语句。

### 8.2 上线前检查清单

| 检查项 | 标准 | 验证方式 |
| --- | --- | --- |
| 账号唯一性 | 每服务独立账号 | 查询 `mysql.user` 无重名 |
| 权限最小化 | 无 `ALL PRIVILEGES` | 展开角色后审查 |
| 来源限制 | 无 `host='%'` | 巡检脚本每日扫描 |
| 密码强度 | 16 位四类字符 | `validate_password` 校验 |
| 传输加密 | `require_secure_transport=ON` | 非 TLS 连接被拒 |
| 审计开启 | 高危语句有告警 | 模拟 DELETE 触发 |
| 回收机制 | 90 天未用自动锁定 | 定时任务日志核对 |
| 处置预案 | binlog 可按时间点恢复 | 每季度一次演练 |

照着这份清单过一遍，基本能避免绝大多数低级错误。权限治理没有一劳永逸的方案，它更像日常卫生：每周扫一遍、每月轮换一次、每季度演练一回，远比出事后熬夜恢复轻松得多。
