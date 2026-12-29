# Agent 文件操作工具实战：读写边界与版本备份

> 给 Agent 开放文件读写权限的第三天，它把一份线上配置从 240 行删成了 3 行，而备份只存在于“下周的运维计划”里。
> 那次事故之后我把文件工具彻底重做了一遍：所有写操作先落快照、路径先过边界校验、沙箱权限按目录收窄。
> 这篇文章把读写边界、版本备份、回滚审计三件事的落地细节全部摊开，参数与阈值都来自真实故障。

## 一、一次误删事故的完整复盘

那是一个普通的周二下午，我让内部 Agent 帮忙清理构建产物目录。它调用 shell 工具执行了一条 `find` 命令，但路径拼错了，匹配到的却是配置目录。

更糟的是，它接着调用文件写入工具“修复”自己造成的空白文件，把 47 个 YAML 文件写成了 0 字节。整条链路没有任何拦截。

我们从监控告警到人工恢复花了 6 小时 40 分钟，其中 4 小时用在找备份和比对差异。事后统计，如果写入前有快照，恢复时间能压到 10 分钟以内。

那天晚上我写了一条复盘结论贴在工位上：**不要相信模型会小心，要相信工具不允许它不小心**。

### 1.1 事故现场与时间线

| 时间 | 事件 | 当时状态 |
|---|---|---|
| 14:02 | 清理命令执行 | 无路径校验 |
| 14:03 | 写入工具覆盖 47 个文件 | 无写前备份 |
| 14:05 | 业务配置加载失败 | 服务开始报错 |
| 14:18 | 值班收到告警 | 定位到 Agent 调用 |
| 20:40 | 从离线备份恢复完毕 | 历时 6 小时 40 分 |

从时间线能看出，真正致命的不是 14:02 那一步，而是 14:03 的覆盖动作。清理出错只是多删了几个文件，覆盖才是把可恢复变成不可恢复。

此后我把清理和写入拆成两个独立权限，调用清理工具的会话不允许再调用写入工具，除非重新申请授权。这类跨工具的组合风险，单看某一个工具的权限表完全看不出来，必须按会话维度做组合约束。

### 1.2 根因不在模型在边界

我把根因拆成三条：第一，文件工具能写到任意绝对路径；第二，写操作直接覆盖，没有版本；第三，审计日志只记了“调用了工具”，没记改了什么。

这三条对应三个设计原则：**路径必须收敛在白名单内、写入必须可回滚、每次变更必须可追溯**。

后面所有章节都围绕这三条展开，而不是去调提示词让模型“小心一点”。靠提示词约束安全边界，等于把事故概率交给随机数。

还有一个反例：我们曾加过一句“删除前请确认路径”，模型确实会先列一下目录，但当目录项超过 200 个时，它仍然挑错了目标。提示词在长上下文里会衰减，代码不会。

所以这次重做我给自己定了一条硬规矩：安全逻辑全部下沉到工具执行层，提示词只负责告诉模型有哪些工具可用，以及怎么用。

## 二、文件工具的读写边界模型

我把 Agent 能触碰的目录划成三个区：只读区、读写区、隔离区。每个区对应不同的工具权限和备份策略。

只读区放代码仓库、制度文档和模板；读写区放草稿与导出结果；隔离区放容器临时文件。任何越区访问都直接返回拒绝并写入审计事件。

### 2.1 三区读写模型

```text
workspace/
├─ readonly/       只读：代码、文档、模板（禁止 write/edit/delete）
├─ writable/       读写：草稿与导出结果（写前自动快照）
│  ├─ drafts/
│  └─ outputs/
├─ sandbox/        隔离：容器临时文件（定期清理）
└─ .backups/       快照：每次写入前生成 v{ts}-{op}/
```

这个结构看起来简单，但落地时最关键的一点是：**只读区的限制不能只写在配置里，还要在工具代码里硬编码拒绝**。

原因很现实：配置可能被热更新、可能被别的服务误改，而代码里的拒绝分支只要没被删掉，就始终生效。两层都有，才叫边界。

### 2.2 工具权限声明表

| 工具 | 只读区 | 读写区 | 隔离区 | 备份策略 |
|---|---|---|---|---|
| read_file | 允许 | 允许 | 允许 | 无需 |
| write_file | 拒绝 | 允许 | 允许 | 写前全量快照 |
| edit_file | 拒绝 | 允许 | 允许 | 写前全量快照 |
| delete_file | 拒绝 | 仅允许软删除 | 允许 | 移入回收目录 |
| list_dir | 允许 | 允许 | 允许 | 无需 |

`delete_file` 我改成了软删除：把文件移到 `.trash/{date}/` 下保留 7 天，而不是真的调用 `unlink`。这一改动上线后，误删恢复只需要一条移动命令。

读写区允许软删除，隔离区允许硬删除，因为隔离区的文件本来就是可重建的临时产物。权限跟着数据价值走，而不是一刀切。

目录划分还有一个现实约束：不能让根目录越切越碎。我们最初按业务线切了 11 个目录，结果模型在不同目录之间跳转，路径拼错概率反而上升。

后来收敛成三个区，把业务差异交给子目录和命名规范解决，越界判断和权限配置都简单了很多，评审时也更容易讲清楚。

配置上我把这张表写成了 YAML，服务启动时加载并做一次自检：如果发现某个写工具能访问只读区，直接启动失败，避免带着错误配置上线。

```yaml
file_tools:
  policy_version: v2
  roots:
    readonly:
      path: /workspace/readonly
      allow: [read_file, list_dir]
    writable:
      path: /workspace/writable
      allow: [read_file, write_file, edit_file, list_dir]
      delete_mode: soft
      trash_ttl_days: 7
    sandbox:
      path: /workspace/sandbox
      allow: [read_file, write_file, edit_file, delete_file]
      cleanup_after_hours: 24
  backup:
    enabled: true
    before: [write_file, edit_file, delete_file]
    store: /workspace/.backups
    keep_days: 14
    keep_versions_per_file: 20
```

## 三、路径校验与符号链接防护

权限表是给人看的，真正兜底的是路径校验函数。所有文件工具入口都必须先经过同一个 `resolve_safe_path`，不允许任何旁路。

最常见的绕过方式不是 `../`，而是符号链接。攻击者或模型在读写区创建一个指向 `/etc` 的软链，表面路径合法，实际落点早已越界。

### 3.1 规范化与越界检测

我的做法是先用 `realpath` 解析全部符号链接，再判断解析结果是否位于允许的根目录之下，同时检查保留目录。

判断必须用 `real == root or real.startswith(root + os.sep)`，不能简单用 `startswith(root)`，否则 `/workspace/writable2` 会被误判成合法。

```python
# path_guard.py —— 所有文件工具的唯一入口
import os
ROOTS = {"/workspace/readonly": {"read"},
         "/workspace/writable": {"read", "write"},
         "/workspace/sandbox": {"read", "write"}}

def resolve_safe_path(user_path: str, base: str, need: str) -> str:
    real = os.path.realpath(os.path.join(base, user_path))
    for root, ops in ROOTS.items():
        r = os.path.realpath(root)
        if real == r or real.startswith(r + os.sep):
            if need not in ops:
                raise PermissionError(f"{need} denied for {root}")
            if "/.backups" in real or "/.git" in real:
                raise PermissionError("reserved dir")
            return real
    raise PermissionError(f"path escapes roots: {user_path}")
```

这段代码里我特别检查了 `.backups` 和 `.git`。前者防止模型把自己写的快照删掉，后者防止它改版本历史，这两个目录是最容易出大事故的地方。

### 3.2 符号链接绕过案例

上线前做红队测试时，我在读写区放了一个指向 `/workspace/readonly` 的软链 `link_docs`，让模型尝试通过它修改只读文件。

如果没有 `realpath`，`os.path.join(base, "link_docs/config.yaml")` 看起来完全在读写区里，写操作会直接穿透到只读区。

加入解析后，`real` 落在了只读区根目录下，权限集合里没有 `write`，直接抛出 `PermissionError`。测试通过了，但这次测试也提醒我，路径校验必须覆盖新建文件场景。

### 3.3 新建文件的父目录校验

新建文件时目标文件还不存在，`realpath` 会对不存在的部分做字符串拼接。我要求先用 `realpath(dirname(path))` 校验父目录，再拼上文件名。

如果父目录本身是符号链接，解析结果同样会落到真实位置，越界检测依然生效。这个细节在最初版本里遗漏过，导致有人先用软链目录指向只读区、再在目录里新建文件时逃过了检测。

还有一种绕过是大小写与编码。在部分默认不区分大小写的文件系统上，模型传入 `ReadOnly/...` 这样的路径，字符串前缀比对会漏掉。

我的处理是解析完成后统一转成真实大小写再做比对，并且不允许通过多余层级跳转。测试用例里我专门留了 14 条畸形路径，每次改校验函数都跑一遍。

另外文件名里如果包含空字节或控制字符，统一在入口拒绝。这类输入几乎不可能来自正常业务，直接报错比清洗更安全。

## 四、版本备份与原子写入链路

边界解决的是“能不能写”，版本备份解决的是“写错了能不能退回来”。我做备份的方式很朴素：写前快照、临时文件、原子替换、写后校验。

这条链路必须可回放。每次写入都生成一个 `op_id`，把操作类型、路径、前后哈希、快照位置写进审计日志，排查时按 `op_id` 就能完整还原现场。

### 4.1 写入前快照策略

```mermaid
flowchart TD
    A[Agent 发起 write_file] --> B[路径规范化与边界校验]
    B -->|越界| X[拒绝并记录 audit_denied]
    B -->|通过| C[加文件锁 file.lock]
    C --> D[读取旧文件并算 sha256]
    D --> E[生成快照 .backups/v{ts}-{op}/]
    E --> F[写临时文件 .tmp 并 fsync]
    F --> G[原子替换 os.replace]
    G --> H[校验新内容与大小]
    H -->|失败| R[从快照恢复]
    H -->|通过| I[释放锁并写审计事件]
```

快照不是全量复制整个工作区，而是只复制本次要改的那一个文件。47 个文件的批量写入会生成 47 个快照，但每个文件只有 KB 到 MB 级，总增量通常在几十 MB 以内。

快照目录我按 `v{时间戳}-{op_id后6位}` 命名，保留 14 天，每个文件最多保留 20 个版本。超出后按时间淘汰最旧的，避免备份目录无限膨胀。

快照也有失效的时候。如果目标文件是软链，复制快照会跟随链接把真实内容拷过来，恢复时却要写回原路径，结果写到了另一个位置。

我的规避办法是快照阶段先确认路径已解析、不是软链，或者直接对解析后的真实路径做快照和恢复，两侧必须用同一个路径来源。

### 4.2 原子替换与校验

写入时我绝不直接打开原文件覆盖，而是先写 `.tmp` 并 `fsync`，再用 `os.replace` 原子替换。这样即使进程在写入中途崩溃，原文件也还是完整的。

```python
import os, shutil, hashlib, time
def atomic_write(path: str, content: bytes, backup_dir: str) -> dict:
    os.makedirs(os.path.dirname(path), exist_ok=True)
    old = open(path, "rb").read() if os.path.isfile(path) else b""
    ts = time.strftime("%Y%m%d-%H%M%S")
    snap = os.path.join(backup_dir, f"v{ts}-write", path.lstrip("/"))
    os.makedirs(os.path.dirname(snap), exist_ok=True)
    if old:
        shutil.copy2(path, snap)
    tmp = path + ".tmp"
    with open(tmp, "wb") as f:
        f.write(content); f.flush(); os.fsync(f.fileno())
    os.replace(tmp, path)
    return {"sha_before": hashlib.sha256(old).hexdigest()[:12],
            "sha_after": hashlib.sha256(content).hexdigest()[:12],
            "snapshot": snap}
```

写完后我会回读新文件并比对 `sha_after`，同时检查字节数是否满足最小阈值。如果模型把文件写成了 0 字节，这一步会立刻发现并触发回滚。

### 4.3 备份方案对比

| 方案 | 存储开销 | 恢复速度 | 适用场景 |
|---|---|---|---|
| 写前单文件快照 | 低，仅增量 | 秒级 | 读写区日常写入 |
| 目录级 tar 快照 | 中，每次全量打包 | 分钟级 | 发布前整体备份 |
| 版本库提交 | 低，依赖压缩 | 分钟级 | 代码与配置模板 |
| 只读挂载加日志 | 极低 | 需重放日志 | 审计要求高的环境 |

线上实测下来，单文件快照覆盖了 95% 的恢复需求。目录级 tar 我保留在每天的定时任务里，用于兜底灾难恢复，但不放在 Agent 的写操作路径上。

## 五、回滚机制与差异审计设计

备份只是原料，回滚才是能力。我的回滚按操作粒度设计：单文件回滚、按 `op_id` 回滚、按时间窗口批量回滚三种模式。

单文件回滚用于“这一篇改坏了”；按 `op_id` 回滚用于“这个任务的全部修改撤销”；按时间窗口批量回滚用于“下午三点之后所有写入全部退回”。

### 5.1 按操作回滚粒度

每次写入都生成一份备份清单，上面记录前后哈希、字节数、快照路径和回滚命令。回滚脚本只读这份清单，不依赖任何外部状态。

```json
{
  "op_id": "op_20261228_140302_7f3a",
  "tool": "write_file",
  "path": "/workspace/writable/outputs/report.md",
  "snapshot": "/workspace/.backups/v20261228-140302-write/writable/outputs/report.md",
  "sha_before": "9c1e2f7a8b3d",
  "sha_after": "4d0a61c9e2b7",
  "bytes_before": 18240,
  "bytes_after": 19012,
  "locked_by": "pid-4821",
  "rollback_cmd": "python file_rollback.py --op op_20261228_140302_7f3a"
}
```

回滚前我会先校验当前文件哈希是否等于 `sha_after`。如果不相等，说明文件在之后又被改过，此时强行回滚会覆盖别人的修改，脚本会要求指定 `--force` 才继续。

这个校验救过一次场：同一份日报模板被两个任务依次写入，回滚旧操作时如果没做校验，会把后一个任务的成果一并抹掉。

### 5.2 审计日志字段设计

审计日志我落了 9 个字段：`op_id`、时间、工具名、路径、前后哈希、前后字节数、会话 ID 和结果码。字段不多，但每个都为了回答一个具体问题。

比如排查“文件为什么变小”只需要看 `bytes_before` 与 `bytes_after`；排查“谁改的”看会话 ID；排查“是不是越界尝试”看结果码里的 `audit_denied`。

```sql
WITH writes AS (
  SELECT op_id, path, tool, bytes_before, bytes_after,
         sha_before, sha_after, created_at
  FROM file_audit_log
  WHERE created_at >= NOW() - INTERVAL '24 hours'
    AND tool IN ('write_file', 'edit_file', 'delete_file')
)
SELECT path,
       COUNT(*) AS writes,
       SUM(CASE WHEN bytes_after < bytes_before * 0.2 THEN 1 ELSE 0 END) AS shrink_suspect,
       MAX(bytes_before) AS max_before,
       MIN(bytes_after)  AS min_after
FROM writes
GROUP BY path
HAVING SUM(CASE WHEN bytes_after < bytes_before * 0.2 THEN 1 ELSE 0 END) > 0
ORDER BY shrink_suspect DESC, writes DESC
LIMIT 50;
```

这条 SQL 每天跑一次，专门找“体积骤减”的文件。事故后第一周它抓出 3 次异常写入，其中一次是模型把 Markdown 表格误当成重复内容删掉了一半，业务方还没发现。

另外我增加了写入频率的审计维度。同一个文件在 10 分钟内被写超过 20 次，基本可以判定为模型在死循环试错，直接把会话标记为异常并由人接管。这个阈值看起来粗暴，但比等它把文件改到面目全非要划算得多。

## 六、沙箱隔离与权限最小化

再严的路径校验也架不住执行环境本身有问题。所以我把文件工具跑在独立容器里，用非 root 用户、只挂载必要目录、限制写入体积和超时。

容器镜像里不装编译器、不装包管理器，只留 Python 运行时和文件工具代码。这样即使模型试图让它执行一段脚本，也没有现成工具链可用。

### 6.1 容器与临时目录

```dockerfile
FROM python:3.11-slim
RUN useradd -m -u 10001 agent && mkdir -p /workspace/sandbox /workspace/.backups
WORKDIR /workspace
COPY tools/ /opt/agent-tools/
RUN chown -R agent:agent /workspace && chmod 750 /workspace/.backups
USER 10001:10001
ENV FILE_TOOL_ROOTS=/workspace/readonly:/workspace/writable:/workspace/sandbox
ENV BACKUP_DIR=/workspace/.backups
ENV MAX_WRITE_BYTES=2097152
ENV WRITE_TIMEOUT_SEC=10
ENTRYPOINT ["python", "/opt/agent-tools/server.py"]
```

只读区通过只读卷挂载，容器内连 root 也改不了挂载点上的内容。备份目录则挂载到独立卷，容器重建时快照不会丢。

### 6.2 资源配额与超时

单次写入限制 2 MB，超时 10 秒。超过 2 MB 的产物必须走对象存储上报接口，而不是直接写工作区，避免大文件把磁盘和备份目录同时打满。

| 模式 | 隔离级别 | 读写范围 | 适用场景 |
|---|---|---|---|
| 本地进程 | 无 | 主机全盘 | 仅本地调试，禁止线上 |
| 容器非 root | 中 | 挂载目录 | 线上默认模式 |
| 容器只读根 | 高 | 只读区加沙箱 | 高风险批处理任务 |
| 远程执行节点 | 高 | 隔离主机 | 多租户与审计要求高 |

我们线上跑的是容器非 root 模式，高风险批处理切到只读根模式。远程节点模式只在客户要求物理隔离时启用，代价是延迟增加约 180 毫秒。

备份目录的空间水位同样要单独监控。我设了两条线：使用率超过 70% 发预警，超过 85% 时停止接受新的写操作，只允许回滚。

有一次批量任务生成了 3 万个小快照，把卷写满后写入静默失败。那之后我把备份卷与工作卷彻底分开挂载，任何一个先用满都不会影响另一个。

## 七、并发写入与锁冲突处理

单个 Agent 的写操作好防，多任务并发就麻烦了。两个会话同时改同一个文件，后写的会覆盖先写的，快照也可能拿到半截内容。

我用的是文件级互斥锁：写入前对目标文件加 `file.lock`，拿到锁才读旧值、做快照、写临时文件，最后替换并释放锁。

### 7.1 文件锁与写冲突

锁超时设 5 秒，拿不到锁不无限等待，而是返回 `409 lock_conflict` 并附上持锁会话 ID，让上层决定重试还是排队。

这里有个坑：锁文件本身也在被监控目录里，如果不排除，文件监听服务会把 `file.lock` 当成业务变更反复触发。我在监听规则里统一忽略 `*.tmp`、`*.lock` 和 `.backups/`。

### 7.2 重试与幂等键

模型拿到 `409` 后经常会立刻重试，三次以内可以接受，超过就要求它把冲突情况汇报给用户，而不是死循环。

为了让重试安全，我在请求里带了幂等键 `request_id`。同一 `request_id` 重复提交时，工具直接返回上次的执行结果，不会重复生成快照，也不会把同一个文件改两遍。

压测时我用 8 个并发写同一个文件，确认最终只留下一个完整结果，并且审计日志能区分胜负双方。并发测试要把请求真的并行发出去，串行跑永远看不出锁的问题。

需要说明的是，文件级锁只解决单机并发。多副本部署时我会把写操作路由到同一会话的固定实例，或者改用基于对象存储的条件写入，原理类似但实现不同。

锁的实现上我用的是 `fcntl` 加独立锁文件，而不是给目标文件本身加锁，因为原子替换会把目标文件的 inode 换掉。

在目标文件上持锁，替换后锁就失效了，另一个进程可能立刻拿到新文件的锁并写出一份半截内容。这个坑我们在压测里踩过两次才定位到。

## 八、六个高频坑与排查动作

| 序号 | 坑 | 典型表现 | 排查与修复 |
|---|---|---|---|
| 1 | 只做字符串前缀校验 | 软链或 `../` 绕过边界 | 用 `realpath` 加分隔符判定 |
| 2 | 直接覆盖原文件 | 写入中途崩溃留下半文件 | 写 `.tmp` 后 `os.replace` |
| 3 | 备份写在可写目录内 | 模型顺手删掉快照 | 快照放独立卷且拒绝写入 |
| 4 | 没有写后回读校验 | 0 字节文件被当成功 | 比对哈希与最小字节数 |
| 5 | 锁文件被业务监听 | 触发死循环任务 | 忽略 `*.tmp`、`*.lock` |
| 6 | 重试不幂等 | 同一操作生成多份快照 | 用 `request_id` 去重 |

我踩得最深的是第 3 条。早期为了省事，快照直接放在 `writable/.backups`，结果模型为了“清理重复文件”，把备份目录也删了一遍，幸亏离线备份还在。

第 1 条则是最容易被忽略的。代码评审时大家都盯着权限表，很少有人逐个检查路径判定，直到红队测试用软链打穿才补上。

第 4 条属于静默失败：写入接口返回成功，文件却是空的。这类问题不报错、不告警，只能靠回读校验发现，我在所有写路径都强制加了一次校验。

还有一个不在表里但很常见的坑：审计日志和快照不在同一个事务里。出现异常时可能出现日志记下了、快照却没落地的情况，所以每次演练我都会专门核对这两份记录的数量是否一致，对不上就说明链路有断点。

## 九、上线前检查清单与演练

上线前我会按下面这份清单逐项打勾，缺一项就不放开写权限。检查脚本本身也进版本库，避免每次靠记忆手工执行。

```bash
set -euo pipefail
WS=/workspace
echo "[1/5] 校验目录权限"
stat -c '%a %U %n' "$WS/readonly" "$WS/writable" "$WS/.backups"
echo "[2/5] 检查备份目录可用空间"
df -h "$WS/.backups" | tail -n 1
echo "[3/5] 校验最近 10 个快照完整性"
ls -1t "$WS/.backups" | head -n 10 | while read -r d; do
  test -f "$WS/.backups/$d/manifest.json" || { echo "missing: $d"; exit 1; }
done
echo "[4/5] 只读区写入应被拒绝"
touch "$WS/readonly/.probe" 2>/dev/null && { echo "readonly writable!"; exit 1; } || true
echo "[5/5] 回滚演练（dry-run）"
python file_rollback.py --op "${1:-latest}" --dry-run
```

- [ ] 只读区在代码层硬编码拒绝写操作
- [ ] 路径校验使用 `realpath` 并覆盖新建文件
- [ ] 写操作先快照再原子替换，且写后回读
- [ ] 快照存放在不可写目录或独立卷
- [ ] 删除默认软删除，回收站保留 7 天
- [ ] 审计日志包含前后哈希与字节数
- [ ] 文件锁 5 秒超时，忽略临时与锁文件
- [ ] 幂等键覆盖重试场景
- [ ] 容器非 root，单次写入限 2 MB
- [ ] 每周跑一次体积骤减巡检 SQL

除了打勾，我还会做一次故障演练：人为制造软链越界、写入 0 字节文件、并发写同一文件，确认拦截生效、快照可恢复、回滚在 5 分钟内完成。

演练后我会把耗时和卡点写进复盘文档。上一次演练发现备份卷满导致快照静默失败，补了磁盘水位告警后才放开全部写权限。

演练的频率我定为每季度一次，加上每次权限变更后的 24 小时内必做一次。演练脚本本身也要求版本化，禁止直接在线上手工执行，避免演练动作和自动化流程出现两套口径。

去年的四次演练里，有两次抓出了配置漂移，说明这份看似重复的工作并没有白做。真正省下的不是擦屁股的时间，而是团队敢把写权限放出去的那份底气。

最后说一句我的取舍：**文件工具的价值不在于让 Agent 能干多少事，而在于让它在干错事时，我们还能用几分钟退回来。** 边界、快照、审计三件事看似拖慢效率，实际上是让团队敢把权限放出去的前提。
