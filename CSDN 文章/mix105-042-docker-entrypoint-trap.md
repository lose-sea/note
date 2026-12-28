# Docker Entrypoint 与 CMD 踩坑实战：参数透传与信号接管

> 去年双十一压测前，一次看似普通的镜像升级让核心网关的滚动发布卡住整整二十分钟。
> 新 Pod 明明早已通过启动探针，却在收到 SIGTERM 后毫无反应，最终熬满宽限期被内核强杀，线上出现成片 502。
> 排查下来，问题既不在 Java 业务代码，也不在网络代理，而是 Dockerfile 里少写了一个 exec，多包了一层 shell。
> 这篇文章结合我踩过的四类真实故障，把 ENTRYPOINT、CMD 的参数合并规则和 PID 1 信号接管彻底讲清楚。

## 一、一次滚动更新卡死二十分钟

### 1.1 滚动发布为何删不掉旧 Pod

那天升级的是支付前置网关，Deployment 配置了 12 个副本和滚动更新策略 `maxUnavailable: 0`。
新镜像推送后，新 Pod 陆续 Ready，但当 K8s 开始缩容旧 Pod 时，旧 Pod 的状态却一直停在 `Terminating`。
等待了大约十分钟，Deployment 触发了 `progressDeadlineExceeded`，平台告警连响两轮，整个发布窗口被硬生生拖满二十分钟。

我赶紧连上节点查看 `kubectl describe pod`，事件里写得很清楚：容器收到 `SIGTERM` 后没有退出，直到 `terminationGracePeriodSeconds` 到期才触发 `SIGKILL`。
期间旧 Pod 的 readiness 也没及时摘除，负载均衡仍然把一部分请求打到正在关闭的实例上，导致用户侧短暂报错。
按理说网关业务自己实现了 ShutdownHook，释放耗时不过 1.2 秒，怎么会完全不响应退出信号？

### 1.2 三处配置叠加的连锁反应

进入容器执行 `ps -ef` 一看，进程树瞬间让我明白了原因：PID 1 是 `/bin/sh -c java $JAVA_OPTS -jar /app/gateway.jar`。
业务 Java 进程其实是 PID 8，而 `/bin/sh` 作为 PID 1 并不会把收到 `SIGTERM` 自动转发给子进程，它自己又忽略了 PID 1 默认不处理的终止信号。
这背后其实是三处配置叠加的结果：基础镜像自带一段 `ENTRYPOINT ["/docker-entrypoint.sh"]` 却没写 `exec`；业务镜像用 shell 形式覆盖了 `CMD`；K8s 又只给了 `args` 没传 `command`。

## 二、两种指令形态的本质差异

### 2.1 裸命令执行与壳解析对比

Dockerfile 中的 `ENTRYPOINT` 和 `CMD` 都支持两种写法：shell 形式（不带方括号）和 exec 形式（JSON 数组）。
写成 `CMD java -jar app.jar` 时，Docker 会把它改造成 `/bin/sh -c "java -jar app.jar"` 再执行。
这种写法天然支持环境变量展开、管道和重定向，适合调试，但代价是永远多套一层 shell，进程信号与退出码都会经过壳中转，极易出问题。

写成 `CMD ["java", "-jar", "app.jar"]` 时，Docker 通过 `execve` 直接拉起目标二进制，进程号通常就是容器的主进程。
不过 exec 形式没有 shell 帮你解析 `${PORT}`、`$JAVA_OPTS` 这类变量，也不支持 `&&` 串联命令。
如果写成 `["sh", "-c", "exec java $JAVA_OPTS -jar /app.jar"]`，则能兼得环境变量展开和 `exec` 接管进程号，这也是我推荐给多数服务的折中写法。

### 2.2 变量展开失败的真实案例

我们在向一版 Go 服务加 JVM 内存参数时，曾写过下面这段 Dockerfile：`ENTRYPOINT ["java", "-Xmx${MAX_HEAP}", "-jar", "/app.jar"]`。
容器启动立刻报错 `Invalid initial heap size: -Xmx${MAX_HEAP}`，因为 Docker 在镜像构建阶段就会解析 exec 数组，运行时环境变量根本没做替换。
后来我们把它改成通过入口脚本读取环境变量，再使用 `exec` 启动真正的业务进程，问题迎刃而解。

对比下面三种写法的差异，能直观看出壳层带来的副作用。

```dockerfile
# 反例 1：shell 形式，PID 1 是 /bin/sh，不转发 SIGTERM 且忽略退出信号
FROM eclipse-temurin:21-jre-jammy
COPY target/gateway.jar /app/gateway.jar
CMD java $JAVA_OPTS -jar /app/gateway.jar

# 反例 2：exec 形式但直接引用未解析的环境变量，启动直接失败
# ENTRYPOINT ["java", "-Xmx${MAX_HEAP}", "-jar", "/app/gateway.jar"]

# 推荐写法：由入口脚本完成变量拼装与预检，最后用 exec 交棒给 PID 1
FROM eclipse-temurin:21-jre-jammy
COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
COPY target/gateway.jar /app/gateway.jar
RUN chmod +x /usr/local/bin/docker-entrypoint.sh
ENTRYPOINT ["/usr/local/bin/docker-entrypoint.sh"]
CMD ["java", "-jar", "/app/gateway.jar"]
```

| 写法类型 | 示例 | PID 1 是谁 | 环境变量展开 | 信号接收与转发 |
| --- | --- | --- | --- | --- |
| Shell 形式 | `CMD java -jar app.jar` | `/bin/sh -c` | 支持 | 默认不转发，极易吞信号 |
| 纯 Exec 形式 | `CMD ["java","-jar","app.jar"]` | `java` 进程 | 不支持，字面量 | 直接接收，优雅退出可靠 |
| Sh-C 加 Exec | `CMD ["sh","-c","exec java $OPTS -jar app.jar"]` | `java` 进程 | 支持 | 经 exec 替换后可靠 |
| 入口脚本加 Exec | `ENTRYPOINT ["/entrypoint.sh"]` | `java` 进程 | 支持且可预检 | 推荐用于生产镜像 |
| 未加 Exec 的脚本 | 脚本末尾写 `"$@"` 不加 exec | 脚本解释器 | 支持 | 解释器截留信号，子进程收不到 |

## 三、参数透传与覆盖规则拆解

### 3.1 默认参数与运行期覆盖表

Dockerfile 里可以同时定义 `ENTRYPOINT` 和 `CMD`，前者定义可执行入口，后者定义默认参数。
在 Kubernetes 中，YAML 的 `command` 字段覆盖镜像的 `ENTRYPOINT`，`args` 字段覆盖镜像的 `CMD`。
很多人记混字段对应关系，尤其是仅配置 `args` 时，镜像原有的 `ENTRYPOINT` 依然会生效，这既是透传入口脚本的基础，也是配置打架的源头。

最危险的组合是镜像里写了 `ENTRYPOINT ["/entrypoint.sh"]` 且脚本末尾写 `exec "$@"`，同时在 K8s 里传了 `command: ["java", "-jar", "/app.jar"]`。
此时 `command` 直接顶替了 `/entrypoint.sh`，脚本里的初始化、权限切换和环境变量校验全部被跳过，只保留了 `args` 拼在后面。
因此我们在团队规范中明确：只要用了入口脚本，K8s 里只准通过 `args` 传参，禁止随意覆盖 `command`。

### 3.2 组合矩阵的八种结果验证

把镜像里的 `ENTRYPOINT`/`CMD` 与 K8s 的 `command`/`args` 全部四种来源组合起来，实际只有下面的几种最终命令形态。

| 镜像 ENTRYPOINT | 镜像 CMD | K8s command | K8s args | 最终执行命令 |
| --- | --- | --- | --- | --- |
| 有 | 有 | 空 | 空 | ENTRYPOINT + CMD 默认参数 |
| 有 | 有 | 空 | 有 | ENTRYPOINT + K8s args（覆盖 CMD） |
| 有 | 有 | 有 | 空 | K8s command（ENTRYPOINT 与 CMD 均被丢弃） |
| 有 | 有 | 有 | 有 | K8s command + K8s args |
| 无 | 有 | 空 | 空 | CMD 原样执行 |
| 无 | 有 | 空 | 有 | 仅执行 K8s args，容易报可执行文件找不到 |
| 有 | 无 | 空 | 空 | 只执行 ENTRYPOINT，可能缺少必要参数 |
| 有 | 无 | 空 | 有 | ENTRYPOINT + K8s args |

一次误配置让我们把 `command` 错写成只传参数数组，最终命令变成拿 `args` 当程序名去执行，Pod 立刻 `CrashLoopBackOff`。
排查这种问题无需反复重启，直接看进程树和 `docker inspect` 输出就能一眼定位。

```text
# 故障容器内：ps -ef 输出
PID   PPID  CMD
1     0     /bin/sh -c java -Xmx2g -jar /app/gateway.jar
8     1     java -Xmx2g -jar /app/gateway.jar

# 修复容器内：ps -ef 输出（入口脚本使用 exec "$@" 后）
PID   PPID  CMD
1     0     java -Xmx2g -jar /app/gateway.jar

# 检查最终合并后的 Entrypoint 与 Cmd
docker inspect -f 'ENTRYPOINT={{json .Config.Entrypoint}} CMD={{json .Config.Cmd}}' gateway:v2.4
```

## 四、进程一号与信号转发陷阱

### 4.1 一号进程的特殊内核语义

在 Linux 中，PID 1 和普通进程遵循不同的信号规则：如果某个终止信号没有被显式注册处理函数，内核会默认拦截并丢弃它。
这就是为什么在宿主机上对 init 进程发 `SIGTERM` 常常没反应，而在容器里 `/bin/sh` 成为 PID 1 时，同样会忽略 `SIGTERM`。
容器运行的本质是隔离命名空间加上独立的进程树，容器里的 PID 1 是被宿主机 runtime 放在新 PID 命名空间里的第一个进程。

除了信号忽略，PID 1 还承担着“回收孤儿进程”的责任。
普通进程退出时，子进程会被托管给 PID 1，由它调用 `waitpid` 清理僵尸进程。
如果某个精简镜像里的业务程序或 shell 没做回收，容器跑久了就会堆积一大堆 `<defunct>` 僵尸进程，最终耗尽进程表上限。

顺便补充一个容易被忽略的 Dockerfile 指令：`STOPSIGNAL` 默认是 `SIGTERM`，但部分老中间件依赖 `SIGINT` 或 `SIGQUIT` 才触发优雅退出。
如果业务确实如此，应显式在 Dockerfile 中声明 `STOPSIGNAL SIGQUIT`，而不是让编排平台发错信号后干等超时。

### 4.2 信号被吞与僵尸进程成因

我们第一个故障的完整链路正是如此：`kubelet` 向容器 PID 1 发送 `SIGTERM`，Shell 忽略了该信号。
真正的 Java 进程在 PID 8，压根没收到终止通知，继续正常处理请求，但 K8s 侧已经认为 Pod 进入终止态并准备摘除端点。
30 秒宽限期一到，runtime 向整个 cgroup 发 `SIGKILL`，所有连接被硬切断，正在写数据库的事务回滚并抛出连接重置异常。

更糟糕的是，网关上游的负载均衡器在摘除 Endpoint 时存在数秒传播延迟，如果旧实例已经停止监听端口却没完成连接排空，两股流量就会在毫秒级窗口内正面碰撞，形成肉眼可见的尖刺型报错。
后来我们复盘日志时发现，每次滚动更新都会伴随几十条 `Broken pipe` 和 `Upstream prematurely closed connection`，原因正是停机阶段缺少对信号的正确收敛。

我画了一张容器启停全流程的时序图，展示参数透传和信号传播的正确路径与错误路径。

```mermaid
sequenceDiagram
    participant K8s as K8s kubelet
    participant P1 as Container PID 1
    participant App as App Process
    K8s->>P1: 启动 ENTRYPOINT + CMD/args
    alt 错误：未用 exec 的 shell 包装
        P1->>App: fork 子进程（PID 2+）
        K8s->>P1: 发送 SIGTERM
        P1-->>K8s: 忽略信号，不转发
        K8s->>App: 宽限期满后发送 SIGKILL
        Note over App: 连接被强断，产生 502
    else 正确：exec 替换或 tini 转发
        P1->>App: exec 替换自身，App 成为 PID 1
        K8s->>P1: preStop 完成并发送 SIGTERM
        P1->>App: 业务收到 SIGTERM，关闭线程池
        App-->>K8s: 优雅退出，返回码 0 或 143
    end
```

Linux 信号语义在容器里需要精确区分，我把高频信号整理成对照表。

| 信号名称 | 数值 | 容器常见发送方 | 默认处理行为 | 工程注意点 |
| --- | --- | --- | --- | --- |
| SIGTERM | 15 | K8s 停 Pod、docker stop | PID 1 若未注册会被忽略 | 应用必须显式注册并退出 |
| SIGINT | 2 | 交互式 Ctrl+C、调试会话 | PID 1 若未注册会被忽略 | 本地验证易与线上不一致 |
| SIGQUIT | 3 | Nginx 优雅退出、手动杀进程 | 不同程序语义不同 | 用前确认应用是否支持 |
| SIGHUP | 1 | 重载配置、终端断连 | 未处理时可能直接终止 | 作为热重载信号需三思 |
| SIGKILL | 9 | 宽限期满后强制执行 | 无法捕获、无法转发 | 对应退出码 137，连接必断 |
| SIGCHLD | 17 | 子进程退出通知 | 需 PID 1 收割防止僵尸 | 自写入口脚本通常不处理 |

## 五、优雅停机的全链路配置实践

### 5.1 使用 Exec 指令切换进程

解决壳层截留最直接的办法，就是在入口脚本的最后一行使用 `exec "$@"`。
`exec` 会用后面的命令替换当前 shell 进程本身，PID 保持不变，原本是 PID 1 的 shell 直接变成目标业务进程。
此时所有环境变量、预检逻辑已经执行完毕，而真正接收信号的变成了业务程序，信号转发链路为零损耗。

需要注意，如果脚本里需要切换非 root 用户，常见写法是安装 `gosu` 后用 `exec gosu appuser "$@"`。
不要使用 `su - appuser -c "$*"`，这种写法既会再套一层 shell，还会破坏参数边界，遇到带空格或引号的参数时瞬间翻车。

### 5.2 轻量初始化工具的选择

如果镜像里运行的是多个后台进程，或者业务程序确实无法自己写信号处理逻辑，可以引入专门的容器 init 工具。
Docker 自带 `--init` 参数会注入内置的 tini 作为 PID 1；Kubernetes 下则可以在镜像里显式安装 `tini` 或 `dumb-init` 放到 ENTRYPOINT 最前面。
常见的 Python 服务也可以自己捕获 SIGTERM 并优雅清理连接池，Nginx 则需要配合 `daemon off` 防止后台化导致主进程退出。

```python
import signal
import sys
import time

running = True

def handle_signal(signum, _frame):
    global running
    print(f"[shutdown] received signal {signum}, draining...", flush=True)
    running = False

signal.signal(signal.SIGTERM, handle_signal)
signal.signal(signal.SIGINT, handle_signal)

# 模拟主循环处理请求，直到收到信号后完成排空
for i in range(300):
    if not running:
        break
    time.sleep(0.1)

print("[shutdown] clean exit", flush=True)
sys.exit(0)
```

对于 Nginx 反向代理容器，下面这组配置能保证它被正确接管且优雅关闭长连接。

```nginx
server {
    listen 8080;
    server_name _;
    keepalive_timeout 15s;

    location /healthz {
        access_log off;
        return 200 "ok\n";
    }

    location / {
        proxy_pass http://backend_app:9000;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_read_timeout 60s;
    }
}

# 主配置 http 块或顶层需声明：
# daemon off;
# pid /dev/null;
# worker_shutdown_timeout 20s;
```

不同进程接管方案的取舍如下，团队可以根据基础镜像体积与并发特性选择。

| 方案 | 额外体积 | 僵尸回收 | 信号转发能力 | 适用场景 |
| --- | --- | --- | --- | --- |
| 入口脚本 `exec "$@"` | 几乎为 0 | 由最终业务进程负责 | 完美替换 PID 1 | 单主进程服务（最推荐） |
| tini / docker run --init | 约 20～40KB | 自动 waitpid 回收 | 完整转发并透传退出码 | 需要可靠 init 又不想改应用 |
| dumb-init | 约 50KB | 自动回收子进程 | 完整转发且信号语义清晰 | 含多说明脚本的镜像 |
| s6-overlay | 约 1～3MB | 完整进程监督 | 支持多进程与自动拉起 | 单容器多守护进程老架构 |
| 直接 shell 包装不 exec | 0 | 不回收易产僵尸 | 默认吞信号，极危险 | 仅限一次性临时调试 |

## 六、多环境启动脚本与参数校验

### 6.1 入口脚本的参数透传模板

一个生产可用的入口脚本要做到三点：清晰的错误提示、幂等的初始化动作，以及最后一行严格的 `exec "$@"`。
下面是我在多个 Java 和 Python 镜像里复用的精简模板，避免了依赖 `bash` 特性以兼容 Alpine 的 BusyBox ash。

```bash
#!/bin/sh
set -eu

# 仅允许 root 阶段做一次性的目录权限与配置准备
if [ "$(id -u)" = "0" ]; then
  mkdir -p /app/logs /app/tmp
  if [ -n "${APP_UID:-}" ] && [ -n "${APP_GID:-}" ]; then
    chown -R "${APP_UID}:${APP_GID}" /app/logs /app/tmp
  fi
fi

# 必填配置预检：缺失时直接报错退出，避免半死不活
: "${APP_PROFILE:?APP_PROFILE is required, e.g. prod}"
: "${DB_HOST:?DB_HOST is required}"

echo "[entrypoint] profile=${APP_PROFILE} db=${DB_HOST} pid=$$"

# 关键：用 exec 替换 PID 1，完整透传所有参数与信号
if [ "$(id -u)" = "0" ] && [ -n "${APP_UID:-}" ] && command -v gosu >/dev/null 2>&1; then
  exec gosu "${APP_UID}:${APP_GID:-$APP_UID}" "$@"
fi
exec "$@"
```

### 6.2 配置预检与失败快速退出

预检逻辑不要写成“打日志然后继续运行”，配置缺失或格式错误必须立即非零退出。
否则容器会进入假存活状态，探针可能误判成功，或者业务在运行半小时后才因为连错数据库炸掉。
同时入口脚本错误代码最好清晰区分：参数校验失败返回 2，依赖未就绪超时返回 1，正常业务退出保持应用自身返回码。

在 Kubernetes 侧，配合 `preStop` 钩子先摘除流量，再让容器收到 `SIGTERM`，是消除滚动发布 502 的关键一步。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-gateway
spec:
  replicas: 12
  strategy:
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 2
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: gateway
          image: registry.internal/gateway:v2.4.1
          args: ["java", "-Xms2g", "-Xmx2g", "-jar", "/app/gateway.jar"]
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 5"]
          readinessProbe:
            httpGet: {path: /actuator/health/readiness, port: 8080}
            periodSeconds: 5
          securityContext:
            allowPrivilegeEscalation: false
            runAsNonRoot: true
            runAsUser: 10001
```

## 七、六个高频坑与真实排障记录

### 7.1 时区与权限降级的暗坑

除了信号问题，`sh -c` 透传还有一个非常隐蔽的坑：当你写 `ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar app.jar"]` 并给 K8s 配 `args` 时，参数并不会传到 `app.jar` 后面。
原因是 `sh -c` 会把第一个额外参数当成 `$0`，后面才是 `$@`，必须把命令改成 `exec java $JAVA_OPTS -jar app.jar "$@"` 才能正确拿到参数。
此外，如果在入口脚本顶层设置了 `TZ=Asia/Shanghai` 却没加 `export`，子进程用 `exec` 后根本看不到时区变量，日志时间差 8 小时排查起来非常折磨人。

权限降级也是重灾区：直接在脚本末尾用 `su -s /bin/sh appuser -c "$*"` 会丢掉信号编码与参数引号，务必统一换成 `exec gosu`。
Alpine 镜像里的 `/bin/sh` 不支持 `set -o pipefail` 和数组，入口脚本要么明确声明 `#!/bin/bash` 并安装 bash，要么严格按 POSIX sh 写。

### 7.2 观测指标与退出码规范

容器退出码能直接告诉我们它是被优雅关闭、被强杀还是自己崩溃。
退出码 `137` 代表 `128 + 9`，意味着收到了 `SIGKILL`；如果 `kubectl describe` 同时显示 `OOMKilled`，说明是内存超限而非停 Pod 超时。
退出码 `143` 代表 `128 + 15`，即收到 `SIGTERM` 后退出；退出码 `1` 通常是应用异常或入口预检失败。

```json
{
  "container": "gateway",
  "lastState": {
    "terminated": {
      "exitCode": 137,
      "signal": 9,
      "reason": "OOMKilled",
      "startedAt": "2026-12-28T14:02:10Z",
      "finishedAt": "2026-12-28T14:18:42Z"
    }
  },
  "diagnosis": {
    "isGracefulShutdown": false,
    "previousExitCodeMeaning": "128 + SIGKILL，非优雅退出",
    "checkItems": [
      "确认是否 memory.limit 过低触发 OOMKilled",
      "若非 OOM，检查 terminationGracePeriodSeconds 是否小于停机耗时"
    ]
  }
}
```

下面这段排查脚本能自动验证任意镜像是否符合“信号接管”要求：启动容器后发送 `SIGTERM`，测量退出耗时并区分退出码。

```bash
#!/usr/bin/env bash
set -euo pipefail
IMAGE="${1:?usage: check-sigterm.sh <image>}"
NAME="sigterm-check-$$"

cid=$(docker run -d --name "$NAME" "$IMAGE")
sleep 3

start=$(date +%s)
docker kill -s SIGTERM "$cid" >/dev/null
for _ in $(seq 1 40); do
  state=$(docker inspect -f '{{.State.Running}}' "$cid")
  [ "$state" = "false" ] && break
  sleep 0.5
done
elapsed=$(( $(date +%s) - start ))
code=$(docker inspect -f '{{.State.ExitCode}}' "$cid")
docker rm -f "$cid" >/dev/null

echo "elapsed=${elapsed}s exit_code=${code}"
if [ "$elapsed" -ge 20 ]; then
  echo "FAIL: 容器耗时过长，疑似 SIGTERM 被吞后等待强杀"
  exit 1
fi
echo "PASS: 容器及时响应 SIGTERM"
```

上线过程中最常踩的六个坑我汇总如下，建议直接贴到团队代码评审清单里。

| 高频坑 | 典型症状 | 根因分析 | 修复方案 |
| --- | --- | --- | --- |
| Shell 形式启动服务 | 发布慢、日志延迟退出 | PID 1 是 `/bin/sh` 截留信号 | 改用 exec 数组或入口脚本 `exec "$@"` |
| Exec 形式引用 `$VAR` | 启动报参数非法或找不到变量 | exec 不经过 shell 展开 | 用入口脚本拼装参数后再 exec |
| `sh -c` 漏写 `"$@"` | K8s args 传参不生效 | 多余参数被当作 `$0` 吞掉 | 末尾显式追加 `"$@"` |
| K8s 误用 `command` 覆盖 | 入口脚本初始化全部跳过 | `command` 直接覆盖 ENTRYPOINT | 只传 `args`，少动 `command` |
| 未等待探针摘流即停服 | 停机瞬间出现 502 | 端点摘除与 SIGTERM 并发 | 加 `preStop` 缓冲并配就绪探针 |
| 退出码与 OOM 混淆 | 误把 OOM 当成信号问题 | 137 既可能是 SIGKILL 也可能是 OOM | 结合 Reason 字段与容器内存监控判断 |

## 八、上线前检查清单与落地模板

### 8.1 灰度验证与压测停机演练

每次改动 Dockerfile 的基础镜像或 ENTRYPOINT，都不要直接上生产，先在预发环境做一次“带流量滚动演练”。
演练时保持至少 50 QPS 持续压测，触发滚动更新，观察网关侧是否出现非 200 响应以及 Pod 退出耗时。
我们要求单 Pod 从发出 `SIGTERM` 到彻底退出必须在 15 秒以内，同时必须小于 `terminationGracePeriodSeconds - preStop` 的剩余时间。

### 8.2 观测指标与超时参数基线

把容器终止原因纳入监控后，我们建立了明确的时间预算公式：`preStop 缓冲(5s) + 业务排空耗时(15s) <= terminationGracePeriodSeconds(30s)`。
一旦观测到退出码 137 比例上升且并非 OOM，就能第一时间联想到入口脚本或信号处理退化，而不是盲目扩容。

建议同时监控 `kube_pod_container_status_terminated_reason` 中 `Error` 与 `OOMKilled` 告警，发现异常立即拦截发布。
对于长连接场景，例如 WebSocket 或 HTTP2 网关，还要额外在入口脚本里配置排空等待窗口，并配合客户端重连退避策略，避免所有副本在同一秒内同时下发关闭帧引发连接风暴。

| 检查项 | 验收标准 | 验证命令或来源 | 责任项 |
| --- | --- | --- | --- |
| 进程树检查 | 业务进程为 PID 1 | `ps -ef` 或 `docker top` | 镜像构建 |
| 信号响应测试 | SIGTERM 后 15s 内退出 | `check-sigterm.sh` 脚本 | CI 流水线 |
| K8s 参数字段 | 仅用 `args` 不覆盖 `command` | 检查 Deployment YAML | 发布配置 |
| 优雅停机预算 | preStop + 排空 < 宽限期 | Deployment 参数核算 | 平台规范 |
| 退出码与日志 | 记录收到信号与退出码 | 应用日志与 `kubectl describe` | 研发自测 |
| 权限与时区 | 非 root 运行且时区一致 | `id` 与 `date` 进容器核对 | 安全基线 |

回顾整次排查，真正让我警醒的不是某一个 shell 写法，而是容器启动链路中每一层都可能悄悄截断参数或吞掉信号。
在容器化改造初期，我们习惯把宿主机上的启动脚本直接搬进 Dockerfile，却忽略了宿主机有 systemd 兜底回收子进程，而容器里必须由入口脚本自己扛起进程管理职责。
只要坚持入口脚本预检加 `exec "$@"`、K8s 侧配好 `preStop` 与 `terminationGracePeriodSeconds`，并在 CI 里跑通信号测试脚本，这类滚动更新事故完全可以杜绝。
