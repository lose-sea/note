# Docker 只读根文件系统实战：tmpfs 挂载与无状态加固清单

> 安全扫描报告要求把在线服务容器全部切换为只读根文件系统。我们原以为加一个 `read_only: true` 就能收工，结果上线后容器集体崩溃：Python 写 `__pycache__` 失败、Nginx 找不到临时目录、业务日志直接报 `Read-only file system`。这篇文章完整复盘改造过程，并给出可复用的 tmpfs 挂载与无状态加固清单。

在云原生安全基线里，禁止容器修改根文件系统是最具性价比的一条防线。它既能拦住大部分依赖上传 webshell 的入侵路径，也能在发布阶段强制暴露代码偷写本地盘的坏习惯。

但很多团队停留在“只读根文件系统就是加个参数”的认知上，忽略了程序运行时真正依赖的临时目录、缓存路径和运行时套接字。我在三套不同语言的微服务上做完这套改造后，总结出一套既能过安全审计、又不影响线上吞吐的工程做法。

## 一、只读根文件系统暴露的隐藏依赖

我们最早在测试环境用一个带漏洞的模拟容器做红蓝对抗，攻击脚本借助应用目录可写权限成功释放了后门脚本。安全团队随后要求所有生产镜像开启只读根文件系统，并封禁多余的 Linux capabilities。

真正动手时才意识到，业务代码中隐藏着大量默认它会工作的写入动作。这些写入平时悄无声息，一旦根文件系统变成只读，立刻在启动日志里连环爆炸。

### 1.1 容器逃逸测试暴露的隐患

过去我们的 Java 和 Python 服务容器全部以 `root` 身份运行，根目录可写，`/tmp` 和 `/app` 权限也是宽松的 `755`。攻击面测试时只要拿到一个文件上传接口，就能往应用目录覆盖配置，再触发重启实现持久化。

切换为只读根文件系统并降权到非特权用户后，同样的攻击载荷在写入阶段直接返回权限错误。即使个别路径通过挂载保留可写，范围也被压缩到受控的内存目录里。

### 1.2 常见应用为何在只读下崩溃

我们在预发环境首批开启只读后，统计出四类最高频的启动崩溃：解释器尝试在源码目录生成字节码缓存、Web 框架默认写入临时上传目录、日志组件默认落盘到本地相对路径、以及依赖库尝试向 `HOME` 缓存目录写锁文件。

下面这张表汇总了我们三个典型服务在只读改造前暴露出的写入点，可以看出没有哪个只是单纯改配置就能蒙混过关。

| 服务类型 | 典型写入路径 | 只读后现象 | 推荐处理方式 |
| --- | --- | --- | --- |
| Python Web 服务 | `/app/__pycache__` | 启动或首次请求报错 | 设置 `PYTHONDONTWRITEBYTECODE=1` |
| Nginx 反向代理 | `/var/cache/nginx` | 启动提示目录不可写 | 挂载 tmpfs 或改路径到 `/tmp` |
| Node 构建型服务 | `/root/.npm` 与 `/tmp` | 依赖校验阶段失败 | 非 root 用户并挂载 `/tmp` tmpfs |
| 老式业务进程 | 相对路径 `./logs` | 写本地日志权限拒绝 | 输出到 stdout 交给引擎采集 |

光看表格还不够直观，我们当时把容器日志和挂载点一起抓了出来。下面这段真实报错片段可以清楚看到：除了应用层面的异常，连系统级动态链接和临时目录也可能在只读根底下发出警告。

```text
# 典型只读根崩溃日志摘录
python3[1]: PermissionError: [Errno 30] Read-only file system: '/app/__pycache__'
nginx: [emerg] mkdir() "/var/cache/nginx/client_temp" failed (30: Read-only file system)
ERROR app.bootstrap: cannot open cache file './tmp/session.db' for writing

# 改造成功后容器内关键挂载点 mount 输出
/dev/sda1 on / type ext4 (ro,relatime)
tmpfs on /tmp type tmpfs (rw,nosuid,nodev,noexec,relatime,size=32768k,mode=1777)
tmpfs on /var/cache/app type tmpfs (rw,nosuid,nodev,noexec,relatime,size=49152k,mode=700,uid=10001,gid=10001)
/dev/loop2 on /etc/app type ext4 (ro,relatime)
```

对照 `mount` 输出就能发现，只读根与带 `noexec`、`nosuid` 的受限 tmpfs 构成了清晰边界：只有明确挂载的目录可写，其余系统路径一律锁死。

而且把 `/tmp` 加上 `noexec` 非常关键，它能阻止攻击者在临时目录写入二进制并直接执行。我们在做安全加固清单时，要求所有可写 tmpfs 都同时带上 `nosuid,nodev,noexec` 三个选项。

改完这些挂载项后，之前启动失败的三个服务全部跑通，扫描工具对可写根目录的高危告警也一次性清零。

## 二、基础镜像与启动参数的加固组合

只读根文件系统绝不能单打独斗，必须和最小权限用户、去能力集以及运行时安全选项配合使用。只开一个只读开关却继续用 root 运行，安全收益会大打折扣。

我们的标准做法是在多阶段构建的最终镜像里创建固定 UID 的非特权账号，例如 UID 10001，并显式声明工作目录和固定端口，杜绝运行期动态写盘。

### 2.1 基础镜像非特权用户改造

早期镜像直接基于完整版系统镜像打包，里面带着包管理器、编译器和一堆调试工具，运行时完全用不到。现在我们统一基于瘦身版基础镜像，只拷贝运行必需的二进制与依赖层。

在 Dockerfile 里，我们会提前创建专用目录并赋予非特权用户归属，只保留需要挂载临时目录的挂载点本身，避免程序启动后再执行 `mkdir` 失败。

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    HOME=/tmp
RUN groupadd -g 10001 app && useradd -u 10001 -g 10001 -M -s /sbin/nologin app
COPY --from=builder /install /usr/local
WORKDIR /app
COPY --chown=10001:10001 . /app
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

### 2.2 运行参数与安全选项组合

启动容器时，除了 `read_only: true`，我们还显式挂载了 `no-new-privileges` 来禁止任何 setuid 提权，并移除了所有默认能力后只按需补回极少数必需项。

绝大多数无状态 Web 服务在 1,024 以上端口运行时，一个 capability 都不需要。如果某服务监听 80 端口，我们优先改应用端口由负载均衡转发，而不是给容器赋予 `NET_BIND_SERVICE`。

| 加固维度 | 常见不安全默认 | 推荐加固配置 | 作用说明 |
| --- | --- | --- | --- |
| 根文件系统 | 默认可读写层 | `read_only: true` | 阻止运行期篡改镜像文件 |
| 运行用户 | `root`（UID 0） | `USER 10001:10001` | 缩小进程越权范围 |
| 提权控制 | 允许 setuid 二进制 | `no-new-privileges:true` | 禁止运行期提权执行 |
| Linux 能力 | 默认 14 项能力 | `cap_drop: [ALL]` | 仅保留业务必需能力 |
| 临时空间 | 写进容器可写层 | 挂载受限 `tmpfs` | 控制落地范围到内存 |

为什么不能只降权用户而不删能力，是很多人的常见误区。默认给容器的 14 项能力里包括 `DAC_OVERRIDE`、`CHOWN`、`NET_RAW` 等，即使不是 UID 0，部分容器守护策略宽松时仍可能越权改文件属性或制造原始套接字包。

我们采用的原则是默认 `cap_drop: [ALL]`，然后按最小权限逐项补回。过去一年改完二十多个微服务后，真正需要补能力的只有一个老接口程序需要特定网络选项，其余全部保持零能力运行。

另外，`no-new-privileges` 选项可以防止容器里留下 setuid 二进制文件在运行时借机提权。即使镜像里不小心残留了可执行权限异常的辅助工具，它也会在 `execve` 阶段被内核直接拦截。

## 三、临时目录挂载与内存预算控制

根文件系统锁死之后，几乎所有运行时都需要一小块合法可写的临时空间。Docker 提供的 `tmpfs` 挂载正好满足需求：重启即清空、不落宿主机磁盘、默认受限且不撑大镜像层。

但 tmpfs 消耗的是宿主机内存，如果挂载尺寸不设上限或者进程发生临时文件泄漏，很容易把整台宿主机内存打满。因此每个挂载点都必须配上明确的 `size` 与 `mode`。

### 3.1 按目录特征选择挂载类型

并不是所有可写需求都适合放进 tmpfs。例如上传大文件暂存区如果可能达到几百 MB，放 tmpfs 会把宝贵的内存吃光，这时应该改成外部对象存储直传，或者挂载独立的宿主机临时卷。

我们在生产环境把挂载路径分成三类：纯字节码与锁文件用 16 MB 小 tmpfs；上传与解压缓冲用 64～128 MB tmpfs；持久化状态一律外置到数据库或对象存储，不给容器留任何本地状态目录。

还有一个常被忽略的目录是 `/dev/shm`。Linux 多进程共享内存默认落在这里，Docker 默认只给 64 MB，某些 Java 或浏览器渲染服务在并发高时很容易写满报错。只读容器里应显式按需给 `/dev/shm` 挂载独立 tmpfs，并控制在其内存配额的 25% 以内。

权限模式也要按目录用途区分：全局临时目录用 `1777` 并配合 `nosuid,nodev,noexec`，而只有单用户进程使用的缓存目录必须用 `0700,uid=10001,gid=10001`，避免同节点误挂多进程时互相读取缓存内容。

### 3.2 内存上限与磁盘分摊估算

在一个 8 GB 内存的节点上跑 6 个只读微服务副本，我们给每个副本配置的 `tmpfs` 上限合计控制在 160 MB 以内，同时把 `mem_limit` 同样卡死，防止 tmpfs 写入绕过进程内存上限。

我们还加了一条落地前验证规则：压测期间用 `df -h` 监控 `/tmp` 使用率，峰值超过 70% 就必须调大规格或把缓冲改写到外部队列，绝不能听之任之等到线上 OOM。

下图展示了一个典型只读容器的挂载结构与数据流向，所有可写临时数据只存在于内存 tmpfs，配置与代码层全部只读。

```mermaid
flowchart LR
    A[只读镜像层 rootfs] --> B[应用代码 /app]
    A --> C[系统运行库与二进制]
    D[tmpfs 挂载 /tmp] --> E[临时文件与缓存]
    F[tmpfs 挂载 /var/cache] --> G[Web 缓存与压缩包]
    H[只读配置卷 config] --> I[挂载点 /etc/app]
    J[内存密钥卷 secrets] --> K[挂载点 /run/secrets]
    B --> L[HTTP/GRPC 响应与标准输出]
    E --> M[进程退出后自动清空]
    G --> M
```

## 四、容器运行时兼容与日志路径治理

安全参数配好之后，还需要检验不同运行时栈和日志管道的兼容性。很多团队只测试了最熟悉的一套框架，换到多语言微服务混合部署时就频频触雷。

我们最终约定：容器里禁止自己维护轮转日志文件，所有业务日志与访问日志统一走标准输出和标准错误，由宿主机或编排引擎的日志驱动接管收集与截断。

### 4.1 解释型运行时的编译缓存

Python 和 Node.js 服务在只读根目录下最常见的问题是缓存目录。Python 需要关闭字节码写入，并把 `HOME` 和 `XDG_CACHE_HOME` 指向挂载好的 `/tmp/cache`；Node 则在启动参数中限制缓存路径，避免写进只读的全局目录。

PHP 或 Java 应用还要额外检查临时目录环境变量，例如 Tomcat 需要给 `CATALINA_TMPDIR` 指定 `tmpfs` 路径，否则启动脚本会在工作目录下创建临时目录并报错退出。

为了不靠人肉记忆，我们在镜像入口脚本里统一做了一层环境重定向和启动前校验。任何写入 `/var/cache`、`/root` 或源码目录的行为都会在容器启动前被显式改写陷阱暴露出来。

```bash
#!/usr/bin/env bash
set -euo pipefail
export PYTHONDONTWRITEBYTECODE=1
export PYTHONUNBUFFERED=1
export HOME=/tmp
export XDG_CACHE_HOME=/tmp/cache
export TMPDIR=/tmp

# 启动前确认必需临时目录存在且余量充足
for d in "$TMPDIR" "$XDG_CACHE_HOME"; do
  if [ ! -d "$d" ] || [ ! -w "$d" ]; then
    echo "FATAL: writable dir missing or not writable: $d" >&2
    exit 1
  fi
done

# 防止误挂过小的 tmpfs 导致上传与解压中期爆掉
free_kb=$(df -Pk "$TMPDIR" | awk 'NR==2 {print $4}')
if [ "$free_kb" -lt 8192 ]; then
  echo "FATAL: $TMPDIR available ${free_kb}KB < 8192KB" >&2
  exit 1
fi
exec "$@"
```

把这段入口脚本纳入基础镜像模板后，新服务接入只读根文件系统的平均排障时间从半天缩短到了十五分钟以内。它把隐式环境依赖变成了启动即校验的显式契约。

### 4.2 系统日志与标准输出接管

我们遇到过老服务打包时默认把日志写进 `/app/logs/app.log`，开只读后启动直接抛错。解决办法不是给它把 `/app/logs` 挂成可写目录，而是把日志框架的 handler 改为控制台流式输出。

如果确实有短暂落盘排查需求，可以挂载一个小容量 `/tmp/logs` tmpfs，并在重启后接受日志清空。这样才能保证容器真正无状态，滚动更新时节点迁移不会丢依赖本地文件的组件。

曾经有同学试图在容器里保留 `logrotate` 定时切分本地日志，结果在只读环境下不仅主进程报错，连日志采集器也没拿到新文件。我们明确约定日志切分与保留策略全部交给宿主机或编排层日志驱动完成。

对于多行堆栈打印，我建议应用统一输出结构化 JSON 单行日志，尽量把异常栈编码为转义字段，避免采集器解析打断导致排查信息缺失。标准输出吞吐我们压测到单容器每秒一万行仍平稳无阻塞。

## 五、应用代码改造与非状态化实践

配置和挂载只是外壳，决定长期稳定性的还是应用本身有没有把本地文件系统当数据库。我通常会写一个启动前探测模块，在容器起来的前两秒就把所有非法写入路径暴露出来。

### 5.1 进程启动前目录自检脚本

我们把下面的自检代码放到应用启动入口最前面，只探测启动必需的临时目录和缓存目录，确认可写且剩余容量符合预期，不满足则快速失败并打印明确路径。

这样做的好处是发布流水线在预发灰度阶段就能拦住配置遗漏，而不是等流量切过来后出现半死不活的故障实例。

```python
import os, tempfile

def preflight_check():
    writable_dirs = ["/tmp", "/tmp/cache", "/var/cache/app"]
    for d in writable_dirs:
        os.makedirs(d, exist_ok=True)
        probe = os.path.join(d, f".probe-{os.getpid()}")
        try:
            with open(probe, "w", encoding="utf-8") as f:
                f.write("ok")
            os.remove(probe)
        except OSError as exc:
            raise RuntimeError(f"目录不可写: {d}, err={exc}") from exc
    root_readonly = os.access("/app", os.W_OK) is False
    if not root_readonly:
        raise RuntimeError("/app 仍可写，疑似未启用只读根文件系统")

if __name__ == "__main__":
    preflight_check()
    tempfile.gettempdir()
```

### 5.2 状态外置与本地写降级

老系统里经常有把 SQLite 文件、定时任务锁或邮件队列写到本地磁盘的逻辑。改造时我们把可靠状态全部迁移到 Redis、数据库或对象存储，本地目录只承担可丢弃的临时计算产物。

如果遇到第三方库难以配置路径，可以使用只读绑定挂载把某个无用写入点改为不可写，再通过配置覆盖把它引导到允许的 tmpfs 目录。坚决不允许直接挂载宿主机可写目录来敷衍过去。

在排查一个遗留统计服务时，我们发现它偷偷使用本地 SQLite 保存任务调度状态。容器只读开启后，这个文件报 `SQLITE_READONLY` 导致定时任务直接停摆。后来把调度锁迁移到 Redis 并加上过期续期，才真正摆脱本地依赖。

所有需要跨重启或跨副本共享的数据，都应该在架构评审阶段就问清楚一致性要求。只要确认是可重建的缓存或中间产物，就放心放进 tmpfs；只要涉及业务状态，就必须拒绝本地落盘。

## 六、编排环境下的权限收敛与证书管理

单机 `docker run` 验证通过后，真正落生产一般要走 Docker Compose 或编排系统。此时安全配置通常分散在多个字段里，最容易漏掉的就是密钥挂载和用户上下文。

### 6.1 只读根文件系统编排配置

我们在 Compose 与编排清单中统一把安全基线抽成公共片段，包括 `read_only`、`security_opt`、`cap_drop`、`tmpfs` 以及健康检查。只要新服务套用该基线，就不会出现新人忘记配参数的情况。

下面这段 Compose 配置已经在我们多个服务复用，注意 `tmpfs` 中明确写上 `size` 和 `mode`，避免使用默认无上限内存或宽泛权限。

```yaml
services:
  order-api:
    image: registry.internal.local/order-api:v1.18.4
    read_only: true
    user: "10001:10001"
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    tmpfs:
      - /tmp:size=32m,mode=1777
      - /tmp/cache:size=16m,mode=0700,uid=10001,gid=10001
      - /var/cache/app:size=48m,mode=0700,uid=10001,gid=10001
    volumes:
      - ./config/app.yaml:/etc/app/app.yaml:ro
    environment:
      CONFIG_PATH: /etc/app/app.yaml
      TMPDIR: /tmp
    mem_limit: 512m
```

### 6.2 只读挂载密钥与会话目录

业务配置和证书全部通过只读卷或 secrets 机制挂载，权限收紧为进程所属用户只读。应用需要把证书复制到 tmpfs 并赋予临时私钥权限时，必须在进程启动阶段完成，且退出即销毁。

我们还在容器启动脚本里加了一条探测：任何试图改写 `/etc`、`/app` 或 `/usr` 的操作都会直接拒绝，以便在回归测试中发现违规代码，而不是被动等待生产告警。

证书挂载同样要遵守最小权限原则。我们把业务证书放在只读卷里，由启动脚本用 `umask 077` 复制一份到 `/run/app-tls` 的受限额 tmpfs 中并立即加载内存，私有密钥权限只允许运行用户 uid 10001 读取。

如果部署在多租户宿主机上，管理后台尽可能关闭 `docker exec` 普通运维权限，日常只读排障通过重拉临时诊断容器并挂载网络空间完成，避免排障同学误执行写盘命令破坏只读约束。

## 七、六个高频踩坑与排障对策

只读容器上线初期，光是排查启动失败就消耗了团队不少时间。下面是我们踩过且最具代表性的六个坑，以及对应的标准排障手法。

| 序号 | 高频坑现象 | 常见根因 | 标准解决对策 |
| --- | --- | --- | --- |
| 1 | 启动即报 `Permission denied` | 挂载点属主不是 UID 10001 | tmpfs 指定 `uid/gid` 与运行用户 |
| 2 | 内存莫名被吃满触发 OOM | tmpfs 未限制 `size` | 按目录用途设置 16–64m 上限 |
| 3 | 依赖安装临时文件失败 | 构建与运行阶段混用 | 多阶段构建剥离编译依赖 |
| 4 | 日志审计要求多副本集中查询 | 容器内写本地文件丢失 | 统一输出 stdout 并走采集器 |
| 5 | 文件上传偶发 500 错误 | 大文件直接写 16m tmpfs | 改为流式直传对象存储 |
| 6 | 健康检查误判正常实际不可用 | 只测端口没探业务写入 | 健康接口内置 tmpfs 写校验 |

这里尤其容易忽略第 1 条：非 root 用户对 `template` 模式挂载的 `/dev/shm` 或未指定属主的目录可能没有写权限，导致多进程通信直接失败。稳妥做法是在部署模板里显式声明用户映射与目录归属。

```json
{
  "check_id": "docker-readonly-baseline-v3",
  "service": "order-api",
  "passed": true,
  "rules": [
    {"name": "read_only_rootfs", "expected": true, "actual": true},
    {"name": "non_root_user", "expected": "10001:10001", "actual": "10001:10001"},
    {"name": "cap_drop_all", "expected": true, "actual": true},
    {"name": "tmpfs_size_limited", "expected": true, "actual": true}
  ]
}
```

## 八、上线前检查清单与逐层验证方法

最后一步不是把配置合并进主干就结束，而是在预发环境实际起容器、跑探针、压负载并验证行为。下面这套检查和命令组合，我们已经固化成发布门禁步骤。

### 8.1 发布前逐项验证清单

先用交互命令验证容器内部确实无法写入根目录，同时确认 tmpfs 的容量与权限符合预期。下面这段脚本可以直接放在 CI 冒烟阶段执行，失败立即阻断发布。

```bash
#!/usr/bin/env bash
set -euo pipefail
CID=$(docker create my-service:canary)

# 1. 启动并等待健康
docker start "$CID" >/dev/null
sleep 3

# 2. 验证根文件系统只读（预期写入失败且退出码非 0）
if docker exec "$CID" sh -c 'touch /app/.ro_check 2>/dev/null'; then
  echo "FAIL: rootfs is writable"; exit 1
fi

# 3. 验证 /tmp tmpfs 可写且容量受限
docker exec "$CID" sh -c 'touch /tmp/.ok && df -h /tmp'
docker exec "$CID" sh -c 'command -v capsh >/dev/null && capsh --decode=$(grep CapEff /proc/self/status | awk "{print \$2}") || true'
docker rm -f "$CID"
echo "PASS: readonly baseline verified"
```

除了脚本冒烟，我们把只读检查也接进了 CI 流水线的发布门禁，任何新镜像提交到生产分支前都必须经过这一关，配置不合规直接拒绝合并。

```yaml
# .ci/readonly-gate.yaml
readonly_compliance_gate:
  stage: security
  image: docker:27-cli
  rules:
    - if: '$CI_COMMIT_BRANCH =~ /^(main|release\/.*)$/'
  script:
    - docker compose -f deploy/compose.prod.yml config --quiet
    - test "$(docker image inspect $IMAGE | jq -r '.[0].Config.User')" != ""
    - test "$(docker image inspect $IMAGE | jq -r '.[0].Config.User')" != "0"
    - grep -q 'read_only: true' deploy/compose.prod.yml
    - grep -q 'no-new-privileges:true' deploy/compose.prod.yml
    - grep -q 'cap_drop' deploy/compose.prod.yml
  allow_failure: false
```

### 8.2 预发压测与逐层验证步骤

1. **静态镜像审查**：确认镜像内不存在编译工具、无 `.git` 目录，且最终阶段显式设置了 `USER`。
2. **只读写入探测**：分别尝试写 `/app`、`/etc`、`/usr`，全部返回只读错误，同时写 `/tmp` 正常。
3. **tmpfs 容量压测**：模拟并发上传与临时文件产生，确认触发阈值前能被应用优雅降级而非打爆宿主机。
4. **权限与信号测试**：发送 `SIGTERM` 验证进程在只读环境下能完成优雅停机与连接排空。
5. **日志链路核对**：确认标准输出日志在采集平台正常入库，容器重建后不依赖旧本地文件。
6. **安全扫描复核**：重新运行容器合规扫描，确认特权模式、可写根目录与未收敛能力全部清零。

只读根文件系统表面是一个容器安全参数，本质上是一次推动应用走向真正无状态的架构整顿。把 tmpfs 容量、非特权用户和启动自检一起落地之后，容器不仅更难被攻破，滚动升级和节点漂移也变得更加可预期。
