# Docker 卷备份与迁移实战

> 凌晨两点，一个 `tar` 命令把 40GB 的 PostgreSQL 卷打成了 12GB 压缩包，退出码 0，监控一片绿。
> 三天后做恢复演练，`pg_verify_checksums` 报了 17 个坏块，团队才明白：备份文件存在，不等于数据可用。
> 卷备份真正难的地方从来不是命令怎么写，而是"写的人还在写、读的人以为已经停了"。

卷在宿主机上只是一个目录，这件事决定了后面所有的坑。我做过一轮完整的卷备份与迁移改造，从最初的 `docker run --rm -v ... tar` 一行流，到后来带冻结、快照、校验、演练的流水线，中间踩的坑足够写一篇长文。下面按真实顺序讲。

环境是 Ubuntu 22.04、Docker 24.0，存储跑在 LVM thin pool 上，异地目标是一台对象存储网关。规模说实话不大：一个 40GB 的 PostgreSQL 库、一个 8GB 的 MySQL、外加几个几十 GB 的模型卷。

麻烦恰恰出在"不大"这两个字上。因为几分钟就能备完，团队从来不做演练，直到某次真的要回滚，才发现最近三份包全都用不了，最后靠一条 26 小时前的逻辑备份救场。这篇记录的就是从那之后补上的整套流程。

## 一、热备份为什么会把数据写坏

named volume 的实体在 `/var/lib/docker/volumes/<卷名>/_data` 下面。既然它是普通目录，`tar` 或 `rsync` 去读它的时候，容器里的进程照样在往里写。

你拿到的不是快照，而是一个边读边被改写的移动靶。文件大小、页内容、inode 位置都在变。

### 1.1 卷只是宿主机目录

第一次做热备份时，40GB 的库压成 12GB，`tar` 跑了 6 分 12 秒，脚本退出码 0，日志里明明白白写着 "backup done"。

恢复之后 `pg_verify_checksums` 报出 17 个块校验失败，服务起不来，我们只能回到一天前的逻辑备份。

那 6 分钟里 checkpointer 一直在刷脏页，`tar` 读到的某个 1GB 数据文件前半段是旧页、后半段是新页。

### 1.2 文件级复制的三处撕裂

单文件内部会撕裂：大文件复制到一半被改写。文件之间会撕裂：`base/` 和 `pg_wal/` 不在同一时刻。目录之间也会撕裂：日志已经推进到 LSN 3000，数据页还停在 LSN 2800。

有事务日志的组件（PostgreSQL、MySQL、etcd、SQLite）只要跨越了日志边界，恢复必然要求一个一致的起点，而你手里只有一个时间跨度 6 分钟的混合物。

### 1.3 先判断能不能热备

我的判断标准只有一条：这份数据有没有"多文件原子性"。静态配置、上传的图片、模型权重，热拷完全没有问题；带 WAL 或 LSM 结构的库，必须先停写或者打快照。

判断错了就会得到一个"看起来备份成功"的坏包，这比备份失败更危险，因为没人会去重做。失败会告警，而坏包安静地躺在目录里，还占着空间、让人心安。

还有一个几乎零成本的自检：备份完成后随机抽 20 个文件，比对源目录与压缩包内同名文件的 sha256。抽样出现不一致，就说明源在备份期间还在变，这份包直接判定不可信，不必等恢复时才发现。

这个检查只花几秒钟，却能挡住八成热备事故。

| 数据类型 | 典型组件 | 能否热备 | 推荐手段 |
| --- | --- | --- | --- |
| 静态文件 | nginx 配置、图片、权重 | 可以 | tar 直拷 |
| 带 WAL 的库 | PostgreSQL、MySQL | 不可以 | 停写加快照 |
| LSM 存储 | etcd、RocksDB | 不可以 | 快照或 `snapshot save` |
| 日志索引 | Elasticsearch、Loki | 分情况 | 索引置只读后拷贝 |

## 二、应用停写与文件系统快照

停写的目标不是"让服务停半小时"，而是"让磁盘上的数据从某一毫秒起不再变化"。这个窗口可以压到秒级，前提是手段选对。

### 2.1 三种停写手段的实际代价

`docker compose stop` 最安全，走应用的正常退出流程，但会断开连接并做清理，冷启动经常要几十秒。小库夜间窗口够用，大库就是事故。

`docker pause` 用 cgroup 冻结进程，写请求停在中途，恢复后可能留下半写文件，我不建议对数据库用。

我常用的是 `SIGSTOP` 配合 `fsfreeze`：进程挂起，文件系统冻结，制造出一个真正静止的视图。

需要提醒的是，`fsfreeze` 只对块设备上的文件系统有效。卷放在 tmpfs、overlay 或者某些网络文件系统上时会直接报 `Operation not supported`，这时只能退回 `compose stop`。先把存储类型搞清楚，再选手段，照抄博客的代价是脚本在凌晨静默失败。

### 2.2 快照把窗口压到毫秒

LVM thin volume 做一次 `lvcreate -s` 是毫秒级，ZFS 的 `zfs snapshot` 更便宜。冻结文件系统、打快照、解冻，整个过程 2 到 3 秒，之后你可以慢慢 tar 那个快照卷。

顺序不能乱：先 `sync` 把脏页刷下去，再 `fsfreeze -f` 冻结，最后才 `lvcreate`。反过来做的快照里还有没落盘的页，一样是坏包。

### 2.3 停写脚本的写法

```bash
# 冻结到解冻控制在 3 秒内
docker compose stop api worker
sync
fsfreeze -f /srv/data || { echo "freeze failed"; exit 1; }
SNAP=vol-$(date +%s)
lvcreate -s -n "$SNAP" -L 2G /dev/vg0/data
fsfreeze -u /srv/data
docker compose start api worker
echo "snapshot /dev/vg0/$SNAP"
```

`fsfreeze` 失败必须直接退出，不能带着未冻结的状态继续打包。脚本里还要有 `trap` 保证解冻，否则卷会一直挂在冻结状态，后续写入全部卡死。

| 手段 | 停写窗口 | 数据安全性 | 适用场景 |
| --- | --- | --- | --- |
| compose stop | 30～90 秒 | 最高 | 小库、夜间窗口 |
| SIGSTOP 加 fsfreeze | 2～3 秒 | 高 | 生产库常规备份 |
| docker pause | 秒级 | 中 | 只读缓存类 |
| 直接热拷 | 0 | 低 | 静态文件 |

## 三、tar 与 rsync 备份流水线

### 3.1 tar 必须带上的三个参数

`--numeric-owner` 是必须的。不加的话恢复时按名字重新映射属主，宿主机上没有对应用户就变成 `nobody:65534`，数据库直接起不来，报错还是那种看不懂的"权限不足"。

`--acls --xattrs` 同理，SELinux 标签和扩展属性丢了，容器照样起不来。`--one-file-system` 防止把挂在卷下面的 NFS 一起拖进来，这个坑我踩过，备份体积莫名其妙翻了三倍，压包时间从 6 分钟涨到 38 分钟。

另外 `tar` 默认不识别稀疏文件，虚机镜像或数据库预分配的大文件解压后会膨胀好几倍。加 `-S` 处理稀疏，卷里只有普通数据文件时则可以不管。这些参数加起来不长，但每一条都对应一次真实的故障。

### 3.2 rsync 的硬链接快照

全量 tar 每天 12GB，保留 30 天就是 360GB，成本撑不住。用 `--link-dest` 指向上一份备份，没变的文件走硬链接，只占增量空间。

实测同一份 40GB 数据，第一天 12GB，之后每天 200MB 到 900MB 不等，30 天总共不到 40GB。

```bash
rsync -aHAX --numeric-ids --delete \
  --link-dest=/backup/vol/last \
  /var/lib/docker/volumes/docker_pgdata/_data/ \
  /backup/vol/$(date +%F)/
ln -sfn /backup/vol/$(date +%F) /backup/vol/last
du -sh /backup/vol/* | tail -n 3
```

`--numeric-ids` 和 tar 的 `--numeric-owner` 是一个道理。`--delete` 让目标与源严格一致，但如果源目录挂载失败变成空目录，它会把历史备份全删掉，所以脚本开头必须先校验源目录存在且有文件。

### 3.3 流水线编排与校验

```mermaid
flowchart LR
  A["compose stop"] --> B["sync 刷脏页"]
  B --> C["fsfreeze 冻结"]
  C --> D["LVM 快照"]
  D --> E["解冻并启动服务"]
  D --> F["tar 打包快照卷"]
  F --> G["sha256 入库"]
  G --> H["上传对象存储"]
```

每个环节都要有可观测的产出：快照名、压缩包大小、sha256、耗时。缺一项，出问题时你就得靠猜。

还有一个容易被省略的细节：所有产物统一用 `<卷名>-<主机>-<时点>-<模式>` 命名。少了模式这一段，你就分不清哪份是冻结后的干净备份、哪份是凌晨三点手滑热拷的残次品。

命名混乱的代价不是难看，而是恢复时选错文件。我们在一次演练里就挑中了"最新"的那份，恰好是热拷出来的坏包，白白浪费了四十分钟才发现。

## 四、跨主机迁移的完整步骤

迁移比备份更容易出事，因为它同时动了三样东西：数据、权限、配置。顺序错了，新机器上的服务就是起不来。

### 4.1 迁移前的清点清单

先用 `docker inspect` 把卷的真实信息挖出来，别信记忆。驱动是 local 还是 nfs、挂载点是哪个、有没有 label 约束、是不是 external volume，全都影响重建方式。

我曾经把 `local` 驱动建成了默认驱动，结果数据目录位置变了，容器一直读到空卷，还以为是数据没导进去。

更要确认的是 compose 文件里卷的引用方式。写 `volumes: pgdata:` 会带上项目名前缀，实际卷名是 `项目名_pgdata`；只有标了 `external: true` 才是全局名字。迁移时按错的那个名字建卷，容器挂上去就是一个空目录。

这个错误特别隐蔽：`docker volume ls` 里确实有个名字很像的卷，只是里面什么都没有。

```bash
docker volume inspect docker_pgdata \
  --format '{{.Driver}} {{.Mountpoint}} {{json .Labels}}'
docker inspect pg --format '{{json .Mounts}}' | python -m json.tool
docker compose config | grep -A3 volumes
```

### 4.2 卷重建与数据导入

新主机上先 `docker volume create` 建同名卷，再用一个临时 alpine 容器挂载导入，不要用 bind mount 直接写宿主机路径，否则属主和 SELinux 标签都对不上。

导入后立刻确认 uid/gid。PostgreSQL 官方镜像跑在 999，如果属主错成 root，`initdb` 会拒绝启动并提示目录权限不安全。

```yaml
services:
  restore:
    image: alpine:3.20
    volumes:
      - pgdata:/dst
      - /backup:/src:ro
    command: >
      sh -c "tar -C /dst --numeric-owner -xzf /src/pg.tgz
      && chown -R 999:999 /dst && du -sh /dst"
volumes:
  pgdata:
    external: true
```

### 4.3 切换与回滚点设计

切换前先让新实例以只读方式跑起来，比对行数、序列值和关键表的 checksum。三项全对再切流量。

回滚点必须提前留好：旧卷不删、旧容器不删、DNS 或 VIP 的切换方式可逆。任何一步只能单向走，就不算准备好。

| 检查项 | 方法 | 通过标准 |
| --- | --- | --- |
| 卷驱动一致 | `docker volume inspect` | 与新主机环境匹配 |
| 属主正确 | `ls -ln` | 999:999 或应用用户 |
| 行数一致 | 逐表 `count(*)` | 与旧库完全相等 |
| 序列正确 | `last_value` 对比 | 差值不超过写入量 |

## 五、恢复演练与一致性校验

没演练过的备份只能叫"数据副本"。我要求每套卷每季度至少恢复一次，并且记录 RTO，不然真出事时你会花两小时找文档。

### 5.1 恢复绝不能碰生产卷

永远恢复到 `<卷名>-restore` 这种带后缀的新卷，再挂到一个临时容器里验证。直接往生产卷解压，等于用一次笔误换一次停机。

演练时把生产容器停掉是允许的，但要在维护窗口内，并且提前确认流量已摘除。临时容器用镜像自带的基础工具就行，不必为了验证再拉一个完整应用镜像。

演练时把生产容器停掉是允许的，但要在维护窗口内，并且提前确认流量已摘除。

### 5.2 用应用层脚本做校验

文件级 sha256 只能证明"打包没坏"，证明不了"数据可用"。真正的校验要落到应用语义上：行数、主键范围、随机抽样几条记录、索引能否重建。

```python
import hashlib, pathlib, sys

def digest(root: str) -> str:
    h = hashlib.sha256()
    for p in sorted(pathlib.Path(root).rglob("*")):
        if p.is_file() and not p.name.endswith(".pid"):
            h.update(str(p.relative_to(root)).encode())
            h.update(p.read_bytes())
    return h.hexdigest()

a, b = sys.argv[1], sys.argv[2]
print(digest(a), digest(b), digest(a) == digest(b))
```

这个脚本的用途是对比"备份解压后的目录"和"源目录"。注意排除 `.pid` 和 socket 文件，否则永远对不上。

完整的验证顺序我固定成五步：解包到临时卷、校正属主、启动临时实例、跑一组固定查询、对比结果。固定查询包括总行数、最大主键、近一天写入量、以及三个业务关键表的聚合值。

顺序不能乱。属主没改就启动，实例会因为目录权限不安全直接退出；查询没准备就先启动，你只能看到进程存活，看不到数据对不对。

### 5.3 演练节奏与 RTO 记录

每月做一次小演练（单卷 30 分钟内恢复），每季度做一次全链路演练（含切流量）。每次都把耗时拆成解压、挂载、启动、校验四段记下来。

RTO 不是估算出来的，是量出来的。我第一次演练用了 47 分钟，其中 31 分钟是在等镜像拉取，这个数字逼着我们提前把镜像打进私有仓库，第二次降到 12 分钟。

演练还应该覆盖"部分损坏"的场景：故意截断压缩包最后 1KB，看校验环节能不能拦住。拦得住说明防线有效，拦不住说明你只测了顺利路径。

最尴尬的一次，校验脚本直接读了源目录去比对，两边当然一致，等于自己给自己发合格证。校验的输入必须来自备份产物本身，这一点写在脚本注释里。

| 校验维度 | 工具 | 能发现的问题 |
| --- | --- | --- |
| 文件完整性 | sha256 | 传输损坏、压缩异常 |
| 权限正确性 | `ls -ln` | 属主错、SELinux 标签丢失 |
| 行数一致 | SQL count | 备份时点截断、漏表 |
| 可启动性 | 临时容器启动 | 日志不连续、需要重放 |

## 六、备份保留策略与自动清理

### 6.1 保留代数与 3-2-1

我的默认策略是 7 份日备、4 份周备、12 份月备，对应"近一周任意回退、近一月按周回退、跨年按需回退"。加上异地一份、对象存储一份，构成 3-2-1。

日备用 rsync 硬链接，周备做一次完整 tar，月备归档到低频存储。分层之后成本能压到全量方案的八分之一。

但分层不是免费的：层数越多，恢复路径越多，选错版本的概率也越高。所以我只保留三层，目录名带用途前缀，`daily/`、`weekly/`、`archive/`，一眼能看出该拿哪一份。

保留策略还必须写进 runbook。只存在人脑子里的策略，换个人接手就等于没有策略。

### 6.2 清理脚本的边界

清理是最容易造成不可逆事故的一步。规则只有一条：只删自己管的目录，路径必须写死，绝不用变量拼接根路径。

`find` 加 `-maxdepth 1` 限制层级，`-print0` 配 `xargs -0` 处理特殊字符，`-r` 防止空输入时报错。

```bash
KEEP_DAILY=7
find /backup/vol -maxdepth 1 -type d -mtime +$KEEP_DAILY \
  ! -name last -print0 | xargs -0 -r rm -rf
find /backup/arch -name '*.tgz' -mtime +30 -print -delete
df -h /backup | awk 'NR==2 {print "free", $4, "used", $5}'
```

脚本上线前必须先用 `-print` 空跑一遍，把要删的列表人工看一遍。我见过 `-mtime +7` 写成 `+0` 的版本，一次清掉全部历史。

还有一个坑是路径变量：如果 `$BACKUP_ROOT` 为空，`rm -rf "$BACKUP_ROOT"/*` 就变成了 `rm -rf /*`。变量展开一律加引号并配合 `set -u`，让空值直接报错而不是默默地删根目录。

### 6.3 元数据表与可追溯

备份文件本身不带说明，所以元数据必须单独存。我维护一张表，记录卷名、主机、模式（热备还是冻结）、大小、sha256、是否校验通过。

```sql
CREATE TABLE volume_backup (
  id         BIGSERIAL PRIMARY KEY,
  vol_name   TEXT NOT NULL,
  host       TEXT NOT NULL,
  started_at TIMESTAMPTZ NOT NULL,
  size_bytes BIGINT NOT NULL,
  sha256     CHAR(64) NOT NULL,
  mode       TEXT NOT NULL CHECK (mode IN ('hot','frozen')),
  verified   BOOLEAN NOT NULL DEFAULT FALSE
);
CREATE INDEX ON volume_backup (vol_name, started_at DESC);
```

这张表的价值在于"能不能恢复"变成一个可查询的问题。查最近一次 `verified = true` 的记录，就知道手里还有没有底牌。

## 七、备份体积监控与容量规划

### 7.1 体积增长与压缩比

gz 对数据库文件的压缩比通常在 3 到 5 倍，zstd 在 `-3` 级别能到 4 到 6 倍，CPU 开销高一截但省下的 IO 更值。40GB 的库，gz 12GB，zstd 9GB。

容量规划按"全量 × 保留份数 + 日增 × 天数 × 压缩比"估，再留 30% 余量。备份盘写满会连带拖垮数据库写盘，这不是理论风险，我们见过一次备份分区打满导致同盘上的容器全部只读。

另一个常被忽略的成本是读取放大。备份要读全量数据，白天跑就和业务抢 IO，40GB 的库在机械盘上能把 P99 延迟推高 200ms 左右。我的做法是固定凌晨 3 点执行，并用 `ionice -c2 -n7` 降优先级。

如果备份窗口内根本跑不完，说明该上增量或硬链接方案了，加大磁盘只是把问题往后推。

### 7.2 三类必须有的告警

第一类是失败告警：任务退出码非 0、耗时超过阈值。第二类是体积异常：比昨天小 90%，往往意味着源目录空了或者挂载失败。第三类是新鲜度：超过 26 小时没有新备份。

体积突降是最容易被忽略的一类，因为所有监控都显示"成功"。

```json
{
  "alerts": [
    {"name": "backup_failed", "expr": "increase(backup_fail_total[1h]) > 0"},
    {"name": "size_drop", "expr": "(1 - backup_bytes / backup_bytes offset 1d) > 0.9"},
    {"name": "too_slow", "expr": "backup_duration_seconds > 1800"}
  ]
}
```

### 7.3 失败重试与幂等

重试必须幂等：先写 `.partial` 标记，成功后再改名并删标记。清理时跳过带 `.partial` 的目录，避免把正在写的包当垃圾删掉。

失败重试 3 次，间隔 60 秒、300 秒、900 秒。三次全败就升级告警，不要静默吞掉。

| 告警项 | 阈值 | 处置动作 |
| --- | --- | --- |
| 备份耗时 | 大于 1800 秒 | 检查源盘 IO 与压缩级别 |
| 体积突降 | 环比下降超 90% | 立刻人工确认源目录 |
| 备份新鲜度 | 超过 26 小时 | 检查定时任务与凭据 |
| 校验失败 | 任意一次 | 冻结该份备份并重做 |

## 八、六个高频坑与上线检查清单

### 8.1 六个最容易踩的高频坑

坑一：热拷数据库卷，得到理论上的坏包，恢复时才发现。坑二：忘记 `--numeric-owner`，属主变成 root 或 nobody。坑三：快照顺序错，先快照后冻结，页没落盘。

坑四：`rsync --delete` 配空的源目录，把历史备份全删了。坑五：清理脚本的 `-mtime` 写错，一次清空。坑六：只备份不演练，真出事时发现 RTO 是四个小时。

| 坑 | 症状 | 修法 |
| --- | --- | --- |
| 热拷数据库 | 校验和报错、起不来 | 冻结加快照，或停写 |
| 丢属主 | 权限不足、初始化失败 | 加 `--numeric-owner` |
| 快照顺序错 | 恢复后需重放日志 | 先 sync 再 freeze 再快照 |
| 源目录为空 | 备份体积突降 | 前置断言源非空 |
| 清理规则写错 | 历史全没 | 先 `-print` 空跑 |
| 从不演练 | RTO 失控 | 每季度恢复一次 |

### 8.2 上线前检查清单

- 卷的驱动、挂载点、label 已用 `docker volume inspect` 确认并记录。
- 备份模式明确：冻结快照、停写、还是允许热拷，写在任务文件里。
- tar 或 rsync 参数包含 `--numeric-owner` 或 `--numeric-ids`。
- 备份产物有 sha256，并写入元数据表，`verified` 字段可用。
- 体积突降、耗时超限、新鲜度三类告警已配置并测试过。
- 保留策略与清理脚本已 `-print` 空跑验证。
- 最近一次恢复演练记录在案，RTO 有具体数字。
- 回滚路径可逆：旧卷、旧容器、流量切换方式都保留着。

### 8.3 固化成一键脚本

最后一步是把上面所有判断写进一个脚本，人只做两件事：看输出、做决定。参数、阈值、路径都从配置文件读，不要留在命令行历史里。

脚本的退出码要能区分"备份失败""校验失败""空间不足"，让告警系统不用解析日志文本。这一步做完，卷备份才算从个人技巧变成团队能力。

`set -euo pipefail` 这一行别省。没有 `-u`，卷名没传时 `tar` 会去打包当前目录；没有 `-o pipefail`，`tar | ssh` 中间断了也照样返回 0。这两个默认行为凑在一起，产出的就是一份"成功"的空备份。

```bash
# 一键：冻结快照 → 打包 → 校验 → 入库
set -euo pipefail
VOL=${1:?volume name required}
SNAP=$(freeze_snapshot "$VOL")
tar -C "$(dirname "$SNAP")" --numeric-owner --acls --xattrs \
  -czf "/backup/$VOL-$(date +%F).tgz" "$(basename "$SNAP")"
sha256sum "/backup/$VOL-$(date +%F).tgz" >> /backup/SHA256SUMS
record_backup "$VOL" "$(stat -c%s /backup/$VOL-$(date +%F).tgz)"
echo "ok"
```

卷备份这件事，做到最后你会发现真正的功夫不在 tar 的参数里，而在"你有多确定这份数据能恢复"。把冻结、校验、演练、保留这四件事固定下来，剩下的都是工程细节。
