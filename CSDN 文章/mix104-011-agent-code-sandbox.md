# Agent 工具沙箱执行实战：容器隔离、网络禁出与超时强杀

> 去年秋天，我负责的内部研发 Agent 在代码评审任务里执行了一段模型生成的清理脚本。
> 它本想删掉 `/tmp` 下的测试缓存，却因为路径拼接少了一层前缀，把宿主机共享卷里的构建产物扫空了。
> 事后复盘只有一条结论：只要模型能触发 Shell 或 Python 工具，就不能让它和业务进程住在同一个信任边界里。

这篇文章记录我后来把 Agent 代码执行链路改造成独立沙箱的完整过程。重点不在概念科普，而是围绕容器隔离选型、最小权限参数、默认禁出网络、硬超时强杀与 MCP 审计五个环节，给出可直接落地的配置与踩坑记录。

## 一、裸跑脚本为什么迟早会出事故

### 1.1 一次删库惊魂的复盘

出事那天早上十点，研发助手刚上线第三周，日调用量刚突破 1,800 次。有同事让它排查一个单元测试失败，模型顺手生成了 `subprocess.run` 脚本，并试图重置环境变量里的临时目录。

由于工具层直接跑在 FastAPI 业务容器内，业务进程恰好挂着只读代码仓和可写的缓存卷。更糟的是，环境变量里躺着数据库只读账号、对象存储密钥和内部 webhook token。

哪怕那次没有触发恶意指令，误删缓存卷也导致 CI 流水线卡死了 42 分钟。如果换作外部用户输入，提示词注入随时能把这些凭证打包 curl 出去。

### 1.2 三类高危逃逸路径

把执行风险拆开看，Agent 工具调用面临的威胁并不神秘，绝大多数生产事故都落在三条路径上。

- **文件系统越权**：读取 `/proc/self/environ`、`~/.ssh`、云厂商本地凭证，或覆写宿主机挂载的共享目录。
- **网络横向与外传**：访问内网管理后台、数据库端口、云元数据地址 `169.254.169.254`，或者把敏感结果 POST 到公网域名。
- **资源耗尽与驻留**：死循环占满 CPU、fork 炸弹打光 PID 表、申请数 GB 内存拖垮同节点业务，或留下后台孤儿进程持续挖矿。

这三类问题无法靠提示词约束解决。再严格的 system prompt，在一次多轮工具调用或间接注入面前都可能失守，唯一靠谱的做法是把隔离下沉到操作系统与容器运行时层。

在实际工程里，我还习惯额外检查“输入文件挂载”和“环境变量透传”两道口子。很多团队费劲配好了只读文件系统，却在启动命令里顺手把业务服务的全部环境变量灌进沙箱，结果一句打印环境字典就能把秘钥完整带出。

```mermaid
flowchart LR
    A["Agent 规划器"] --> B["MCP 工具网关"]
    B -->|"参数校验与鉴权"| C["沙箱调度器"]
    C -->|"分配短命容器"| D["隔离运行环境"]
    D -->|"默认禁出网络"| E{"需访问外部 API?"}
    E -->|"否"| F["本地只读计算"]
    E -->|"是"| G["白名单出网代理"]
    D -->|"超限/超时"| H["SIGKILL 强杀回收"]
    D -->|"stdout/stderr 脱敏"| I["审计日志库"]
```

上面这张拓扑图就是改造后的完整链路。调度器本身不执行模型代码，它只负责拉起短命容器、挂载限定目录、监管资源配额，并在任务结束时彻底销毁现场。

## 二、容器隔离方案选型与开销对比

### 2.1 四档隔离方案横评

团队在选型时争论了一周，核心矛盾是安全边界和冷启动延迟。我把四档常见方案在同规格 4C8G 节点上各压了 200 次 Python 启动（打印 JSON 后退出），结果整理成下表。

| 方案层级 | 内核隔离强度 | 典型冷启动 | 内存底噪 | 运维复杂度 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 宿主机 subprocess | 极弱（共享一切） | 25 ms | 15 MB | 低 | 仅限本地个人调试，严禁上线 |
| 硬化 Docker 容器 | 中（共享宿主机内核） | 280 ms | 45 MB | 低 | 内部可信租户、预热池短任务 |
| gVisor（runsc） | 强（用户态拦截 syscall） | 460 ms | 95 MB | 中 | 多租户 SaaS、跑未知第三方代码 |
| Firecracker 微虚机 | 极强（独立轻量内核） | 140 ms | 130 MB | 高 | 公网开放平台、高合规金融环境 |

很多人看到 Docker 共享内核就想直接否定，但实际落地要算工程账。如果你只是给内部研发做代码分析，没有开箱即用的 KVM 嵌套虚拟化条件，一套硬化 Docker 配合 gVisor 切换能力，往往比硬上 Firecracker 更稳妥。

我们最终采用双运行时策略：内部白名单工具走硬化 Docker 预热池，P95 延迟控制在 320 ms 内；涉及用户上传任意脚本或外部插件的任务，统一通过 `--runtime=runsc` 路由到 gVisor 隔离池。

### 2.2 内核系统调用裁剪

不管选 Docker 还是 gVisor，默认的容器配置都不是为“跑不可信代码”设计的。Docker 默认放行了超过 300 个 Linux 系统调用，还附带了 `CAP_CHOWN`、`CAP_NET_RAW` 等 14 项能力。

我的做法是默认 `--cap-drop=ALL`，一项不留，然后加载裁剪后的 seccomp profile。像 `ptrace`、`mount`、`bpf`、`keyctl`、`unshare` 这类容易触发内核提权或逃逸的调用全部返回 `EPERM`。

同时别忘了开启 `--security-opt no-new-privileges:true`。它能阻止容器内即使存在 setuid 二进制文件时，子进程借由 execve 抬高有效权限。

如果你跑在 Ubuntu 或 Debian 宿主机上，还可以顺手保留默认开启的 AppArmor 配置，不要为了省事加 `--security-opt apparmor=unconfined`。多一层强制访问控制，往往能在未知内核漏洞曝光时帮团队争取到升级窗口时间。

## 三、精简镜像与最小权限运行参数

### 3.1 只读根文件系统配置

镜像本身越肥，攻击者能拿到的“免费工具”就越多。线上早期我们图省事用了 `python:3.11`，镜像里自带 `curl`、`wget`、`gcc`、`git`，体积 1.05 GB，每次拉取还拖慢扩容。

改造后我把沙箱运行时拆成专用的只读镜像，删掉包管理器和网络调试工具，只保留 Python 标准库和审查过的计算依赖（如 `numpy`、`pandas`），镜像体积降到 218 MB。

```dockerfile
FROM python:3.11-slim AS runtime

RUN groupadd -g 10001 sandbox \
    && useradd -u 10001 -g sandbox -m -s /usr/sbin/nologin sandbox \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get purge -y --auto-remove curl wget || true

WORKDIR /work
COPY --chown=10001:10001 runner_entry.py /app/runner_entry.py

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    HOME=/tmp/work

USER 10001:10001
ENTRYPOINT ["python3", "-I", "/app/runner_entry.py"]
```

有三个细节容易被忽略。第一，`useradd` 使用非 root UID 10001，防止容器内外 UID 0 产生权限混淆；第二，`-s /usr/sbin/nologin` 去掉默认登录壳；第三，Python 启动加了 `-I`（isolated 模式），屏蔽 `PYTHONPATH` 注入和用户站点目录劫持。

### 3.2 进程数与内存硬顶

有了干净镜像，启动参数必须把文件系统、权限、内存、CPU、PID 全部锁死。下面是我在线上稳定跑了半年的一组 hardened run 参数模板。

```bash
docker run --rm -i \
  --name "sbx-${TASK_ID}" \
  --runtime="${RUNTIME:-runc}" \
  --network=none \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,nodev,size=128m \
  --user 10001:10001 \
  --cap-drop=ALL \
  --security-opt no-new-privileges:true \
  --cpus="1.0" \
  --memory="512m" --memory-swap="512m" \
  --pids-limit=64 \
  --ulimit nofile=256:256 \
  --ulimit fsize=33554432:33554432 \
  -v "${JOB_DIR}:/work:ro" \
  sandbox-py:3.11-hardened
```

这里的每一项都有对应事故教训。`--memory-swap="512m"` 与 `--memory="512m"` 设成相等，是为了彻底禁用 swap——否则容器内存泄漏时不会立刻触发 OOM Kill，而是疯狂刷磁盘把宿主机 IO 打爆。

`--tmpfs /tmp:rw,noexec,nosuid,nodev,size=128m` 给了脚本必要的临时写入空间，同时加上 `noexec`，就算脚本往 `/tmp` 写出了二进制可执行文件也无法直接拉起。`--ulimit fsize=33554432` 把单文件写入上限压在 32 MB，防止一行 `while True` 写爆磁盘。

下表汇总了常用资源参数在不同任务档位上的建议取值。

| 任务档位 | CPU 配额 | 内存/Swap 上限 | PIDs 上限 | `/tmp` 大小 | 墙钟超时 |
| --- | --- | --- | --- | --- | --- |
| 轻量表达式与 JSON 转换 | 0.5 核 | 256 MB / 256 MB | 32 | 64 MB | 5 秒 |
| 数据分析与报表绘制 | 1.0 核 | 512 MB / 512 MB | 64 | 128 MB | 30 秒 |
| 文档解析与编译单测 | 2.0 核 | 1024 MB / 1024 MB | 128 | 256 MB | 60 秒 |

## 四、网络禁出策略与白名单代理设计

### 4.1 零出网与代理分流

我们统计了线上 30 天内共 4.7 万次 Agent 代码执行请求，结果挺让人意外：真正需要联网拉数据的任务只占 6.3%，其余 93.7% 全是本地计算、文件解析、格式转换和单元测试。

所以最正确的默认策略不是“写一堆黑名单”，而是直接 `--network=none`。连虚拟网卡都不创建，容器内 `socket.connect` 直接返回网络不可达，DNS 解析、反弹 shell、盲打内网全部归零。

对于那 6.3% 确实需要访问外部文档站或指定 SaaS API 的任务，我们把它切到一条独立的受控代理网络 `sbx-egress`，容器内没有直出路由，只能通过环境变量里的 `HTTP_PROXY` 走白名单代理。

```yaml
# docker-compose.egress.yml 片段：受控出网隔离网络
networks:
  sbx-egress:
    driver: bridge
    internal: true
services:
  egress-proxy:
    image: nginx:1.27-alpine
    networks:
      - sbx-egress
      - corp-wan
    read_only: true
    volumes:
      - ./proxy/allowlist.conf:/etc/nginx/conf.d/default.conf:ro
    mem_limit: 128m
```

注意这里最关键的一行是 `internal: true`。Docker 会阻止 `sbx-egress` 网段内的容器直接向外部路由发包，只允许它们和同网络的 `egress-proxy` 通信；真正的公网出口权限仅授予代理容器自己。

### 4.2 元数据地址防探测

即使走了白名单代理，如果不做目的地址校验，攻击者依然能用 `302 重定向`、DNS rebinding 或 IP 十进制编码去探测内网地址。下面这段代理配置是我专门用来卡死内网网段与非白名单域名的示例。

```nginx
# /etc/nginx/conf.d/default.conf 核心规则
server {
    listen 3128;
    resolver 10.0.0.2 valid=30s ipv6=off;

    location / {
        # 仅放行只读方法，禁止 POST 外传数据体
        limit_except GET HEAD { deny all; }
        # 白名单域名校验（按业务需要维护）
        if ($host !~* ^(docs\.python\.org|api\.github\.com)$) {
            return 403 "domain blocked";
        }
        proxy_set_header Host $host;
        proxy_pass https://$host$request_uri;
        proxy_connect_timeout 3s;
        proxy_read_timeout 5s;
        proxy_redirect off;
    }
}
```

里面关闭了 `proxy_redirect` 并禁用了 `POST`/`PUT`，把“沙箱主动向陌生站点回传敏感文本”的路彻底堵死。真实生产环境建议在代理出口再叠一层宿主机 `iptables` / `nftables` 规则，显式 DROP 掉 `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16` 以及云元数据段 `169.254.0.0/16`。

另外提醒一个隐蔽漏洞：千万别把宿主机的 `/etc/resolv.conf` 原样挂给沙箱，也别允许容器访问宿主机的 Kubernetes API 地址 `10.96.0.1`。我在 K8s 集群落地时专门加了 `NetworkPolicy`，并启用 `automountServiceAccountToken: false`，避免 Pod 令牌被读出。

## 五、超时强杀与资源配额回收机制

### 5.1 进程组级联强杀策略

沙箱里最容易把调度器拖死的，不是明显报错，而是静默卡死。模型经常会写出带 `time.sleep(999)`、未设超时的 `requests.get`，或者拉起一个子进程后台无限循环的脚本。

Python 里常见的 `subprocess.run(..., timeout=15)` 有个大坑：它只杀直接父进程，不杀整个进程组，也不一定会通知 Docker 守护进程终止容器。结果就是调度器以为超时返回了，宿主机里那个容器还在吃满 CPU。

我改写了调度器，强制用 `docker kill` 结合唯一容器名，并在 `finally` 分支里无条件执行 `docker rm -f`。即使遇到 `asyncio.CancelledError`（用户断开连接），也能可靠触发回收。

```python
import subprocess as sp, uuid

def run_sandbox(code_dir: str, timeout_s: int = 15) -> dict:
    cid = f"sbx-{uuid.uuid4().hex[:12]}"
    cmd = ["docker", "run", "--rm", "--name", cid, "--network=none",
           "--read-only", "--memory=512m", "--memory-swap=512m",
           "-v", f"{code_dir}:/work:ro", "sandbox-py:3.11-hardened"]
    try:
        r = sp.run(cmd, capture_output=True, text=True, timeout=timeout_s)
        return {"ok": r.returncode == 0, "rc": r.returncode,
                "out": r.stdout[:16384], "err": r.stderr[:8192]}
    except sp.TimeoutExpired:
        sp.run(["docker", "kill", cid], capture_output=True)
        return {"ok": False, "rc": 137, "err": "wall_timeout"}
    finally:
        sp.run(["docker", "rm", "-f", cid], capture_output=True)
```

有两点实操经验值得补充。第一，捕获输出时一定要限制读取字节数——上面示意用了切片，生产里更稳妥的做法是边读 pipe 边计数，超过 64 KB 就立刻截断并杀掉容器，避免模型一行 `print("A" * 10**9)` 把调度器自己 OOM 掉。

第二，注意区分退出码 `137` 和 `124`。`137` 通常是 `SIGKILL`（可能是超时强杀，也可能是 cgroup 内存超限被 OOM Killer 干掉）。在返回给 Agent 的报错信息里要明确告知原因，否则模型看不到“内存超限”，会反复原样重试三次。

### 5.2 残留容器定时回收

即便代码里写了 `finally`，宿主机调度进程如果被发版重启、突然掉电，还是会留下孤儿容器。所以我们给所有沙箱容器统一打上标签 `--label sbx.managed=true`，并在宿主机部署了每分钟运行一次的清道夫任务。

```bash
#!/usr/bin/env bash
set -euo pipefail
# 清理启动超过 5 分钟仍存活的异常沙箱容器
now=$(date +%s)
docker ps -q --filter "label=sbx.managed=true" | while read -r cid; do
  started=$(docker inspect -f '{{.State.StartedAt}}' "$cid")
  start_ts=$(date -d "$started" +%s)
  if (( now - start_ts > 300 )); then
    docker rm -f "$cid" >/dev/null 2>&1 || true
    echo "$(date -Is) reaped stale container=$cid age=$((now-start_ts))s"
  fi
done
```

配合 systemd timer 或 cron 跑这份脚本，再给对应的临时目录 `/var/lib/sbx-jobs` 加上按 mtime 超过 1 小时的清理策略，运行了四个多月磁盘占用始终稳在 8% 以下。

此外，每当发版替换沙箱镜像时，别忘记顺带回收旧版本悬空镜像和已停止的异常卷。磁盘写满往往比 CPU 打满更隐蔽，一旦镜像层缓存占满根分区，连正常的监控采集和 SSH 登录都会一起瘫痪。

## 六、输入输出审计与 MCP 工具对接

### 6.1 工具入参边界校验

现在越来越多团队把沙箱封装成 MCP（Model Context Protocol）Server 暴露给多个 Agent 共用。暴露面越大，越要在工具 Schema 层面收紧入参，不要留出一个自由度无限的 `extra_docker_args` 字段。

下面是一个精简后的 MCP 工具定义示例，只允许传入受限的代码文本、执行档位和硬上限内的超时秒数。

```json
{
  "name": "sandbox_run_python",
  "description": "在无网络只读容器内执行短时 Python 计算脚本，返回截断后的标准输出",
  "inputSchema": {
    "type": "object",
    "required": ["code"],
    "additionalProperties": false,
    "properties": {
      "code": { "type": "string", "minLength": 1, "maxLength": 16384 },
      "profile": { "type": "string", "enum": ["light", "data"], "default": "light" },
      "timeout_sec": { "type": "integer", "minimum": 1, "maximum": 30, "default": 10 },
      "allow_egress": { "type": "boolean", "default": false }
    }
  }
}
```

关键字段是 `"additionalProperties": false`。加上它之后，任何模型脑补出来的未知参数都会在网关层直接拦截并返回校验错误，不会透传给底层执行函数。代码长度也硬卡在 16 KB 以内，杜绝大体积脚本撑爆解析缓冲。

### 6.2 审计日志与输出脱敏

所有进入沙箱的代码哈希、调用者租户、资源档位、退出码、耗时和拦截原因，都必须落入独立审计表，方便事后追溯和异常告警。注意不要把原始密钥或含个人隐私的 stdout 明文直接入库，返回给 Agent 之前还要过一遍正则脱敏。

```sql
-- 统计近 24 小时高频超时或 OOM 的租户与工具档位
SELECT
    tenant_id,
    profile,
    COUNT(*) AS total_runs,
    COUNT(*) FILTER (WHERE exit_code = 137) AS sigkill_cnt,
    ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY duration_ms)) AS p95_ms,
    COUNT(*) FILTER (WHERE blocked_reason IS NOT NULL) AS blocked_cnt
FROM sandbox_audit_log
WHERE created_at >= NOW() - INTERVAL '24 hours'
GROUP BY tenant_id, profile
HAVING COUNT(*) FILTER (WHERE exit_code = 137 OR blocked_reason IS NOT NULL) >= 5
ORDER BY sigkill_cnt DESC, blocked_cnt DESC;
```

我平时会把这条查询接进每晚的飞书告警。只要某个租户 24 小时内连续出现 5 次以上 `SIGKILL` 或越权拦截，就立刻人工抽查它的代码样本，往往能提前发现提示词注入试探或死循环 bug。

如果是多团队共用的共享沙箱平台，建议同时按租户加上每分钟调用次数和累计运行时长双重配额，防止单个失控工作流把全平台的预热池槽位吃干抹净，影响其他正常业务的响应速度。

## 七、压测数据与冷启动优化实测

### 7.1 冷启动与预热池对比

只谈安全不谈延迟，业务方很快就会绕开你的沙箱自己写 `eval()`。初期每次请求冷启动 Docker 容器，P50 也要 260 ms，加上镜像文件系统挂载和 Python 启动加载，P95 飙到了 620 ms，用户体感明显卡顿。

后来我加了一层常驻预热池（warm pool）：预先拉起 8 个空载且处于 `--network=none` 的只读容器，收到任务后通过一次性目录挂载或标准输入管道投喂脚本，用完立即销毁并异步补槽，避免跨请求状态污染。

| 调度模式 | P50 耗时 | P95 耗时 | P99 耗时 | 单机峰值 QPS | 跨任务污染风险 |
| --- | --- | --- | --- | --- | --- |
| 每次冷启动 Docker | 262 ms | 624 ms | 980 ms | 14 req/s | 极低（全新容器） |
| 预热池单次即焚 | 84 ms | 148 ms | 210 ms | 41 req/s | 极低（用完即毁） |
| 常驻容器多任务复用 | 38 ms | 76 ms | 115 ms | 78 req/s | 高（残留文件/环境变量） |

最终我们选择了中间的“预热池单次即焚”模式。P95 从 624 ms 降到 148 ms，吞吐翻了近三倍，同时守住了“用完即毁、绝不串数据”的安全底线。多任务复用同一容器看似很快，但只要前一个脚本改了模块全局状态，后面的租户就可能读到残留数据，不值得冒这个险。

### 7.2 并发吞吐与告警阈值

线上平稳运行离不开清晰的异常日志格式。下面是一条经过脱敏处理的真实拦截与超限日志样例，方便直接接进 Loki 或 ELK 做关键词告警。

```text
2026-11-18T14:22:09Z level=WARN svc=sbx-runner cid=sbx-9f41a2c8e7b1 tenant=team-data
  profile=data rc=137 reason=oom_killed mem_limit=512m mem_peak=511m dur_ms=4820
2026-11-18T14:23:41Z level=WARN svc=egress-proxy cid=sbx-2c71d0e9f4a3 tenant=team-ops
  method=POST host=169.254.169.254 action=deny rule=limit_except_and_cidr status=403
2026-11-18T14:25:12Z level=ERROR svc=sbx-runner cid=sbx-7b03e4d1c9a2 tenant=team-dev
  profile=light rc=137 reason=wall_timeout limit_s=10 dur_ms=10018 reaped=true
```

在告警阈值设定上，我建议盯住四条红线：单分钟 `wall_timeout` 比例超过 5%、`oom_killed` 连续 10 分钟超过 3 次、预热池空闲槽位低于 2 个、以及宿主机 `sbx.managed=true` 存活容器数超过预热池上限的两倍（说明回收链路卡住了）。

另外要给并发度设全局信号量。一台 4C8G 宿主机，即使每容器限了 1 核 512 MB，同时跑超过 8 个重负载任务也会因为内存峰值叠加和 CPU 争抢导致延迟抖动，超出配额的请求宁可排队 300 ms 也不要一窝蜂塞进去。

## 八、六个高频坑与上线前检查清单

### 8.1 上线前高频踩坑复盘

这半年改造下来，我和团队在细节上踩了不少暗坑。下面把复发率最高的六个集中列出来，避免你重走一遍。

| 编号 | 高频坑现象 | 根因分析 | 解决做法 |
| --- | --- | --- | --- |
| 1 | 宿主机内存被打爆但容器没报错 | 未设 `--memory-swap` 与 `--memory` 相等，触发宿主机 swap 抖动 | 显式设置 `--memory-swap` 等于 `--memory` 禁用 swap |
| 2 | 超时后容器仍在后台空转吃 CPU | `subprocess` 超时只杀了父进程，未调用 `docker kill` 通知守护进程 | 超时分支执行 `docker kill`，`finally` 执行 `docker rm -f` |
| 3 | 调度器自己先 OOM 崩溃 | `capture_output=True` 无上限缓存模型打印的海量 stdout | 改为流式读取并设 64 KB 硬截断，超限立刻杀容器 |
| 4 | 白名单代理被 302 跳转绕过 | 代理默认跟随重定向或允许 DNS rebinding 落回内网段 | 关闭 `proxy_redirect`，出口叠加 `iptables` 封堵内网与元数据 CIDR |
| 5 | 误挂载宿主机 `/var/run/docker.sock` | 图省事让沙箱内工具直接连宿主机 Docker API，等同交出 root | 严禁挂载 docker.sock，由独立宿主机调度服务代为创建容器 |
| 6 | 容器内 PID 1 变成脚本导致信号失效 | 用 shell 字符串入口包装，SIGTERM 未转发给实际子进程 | 使用 exec 数组形式 `ENTRYPOINT`，或内置 tini 处理信号与僵尸进程 |

### 8.2 生产环境检查清单

在把 Agent 代码执行能力正式开放给业务线之前，我习惯逐项勾完下面这份清单，每项都尽量通过自动化冒烟脚本验证，而不是靠口头确认。

- [ ] **运行时隔离**：已确认默认走硬化 Docker 或 gVisor（`--runtime=runsc`），非 root UID 启动，且未挂载 `docker.sock` 或敏感宿主机目录。
- [ ] **权限与系统调用**：已开启 `--cap-drop=ALL`、`--security-opt no-new-privileges:true` 与裁剪版 seccomp profile。
- [ ] **文件系统收敛**：根文件系统设置为 `--read-only`，仅挂载带 `noexec,nosuid,nodev` 和大小上限的 `/tmp` tmpfs。
- [ ] **网络默认禁出**：默认参数包含 `--network=none`；确需出网任务走 `internal: true` 代理网络并封锁私网与 `169.254.169.254`。
- [ ] **配额与硬超时**：已配置 CPU、`memory == memory-swap`、`pids-limit`、`ulimit fsize/nofile`，并验证死循环、fork 炸弹、内存炸弹均能在 1 秒误差内被强杀。
- [ ] **输出截断与脱敏**：stdout/stderr 均已流式截断到 64 KB 以内，并经过密钥与邮箱/手机号脱敏规则过滤。
- [ ] **孤儿回收与监控**：容器统一携带 `sbx.managed=true` 标签，清道夫定时任务运行正常，超时率、OOM 数与预热池水位已接入告警。
- [ ] **MCP 契约锁死**：工具 Schema 声明 `additionalProperties: false`，严格限制代码最大长度、档位枚举和超时上限。
