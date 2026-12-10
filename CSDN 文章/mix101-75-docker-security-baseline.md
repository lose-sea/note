# Docker 容器安全基线实战

> 三年前我把一个「能跑就行」的镜像推到了生产,两周后它成了挖矿跳板。原因低到可笑:进程以 root 运行、根文件系统可写、镜像里还留着 curl 和 gcc。
> 那次事故之后,我把容器安全从「出事再说」改成了「过门禁才能发」。下面就是我沉淀下来的那份基线,所有参数都是在线上真机验证过的。

## 一、先弄清楚容器攻击面在哪

### 1.1 容器不是轻量虚拟机

很多人脑子里的容器还是「小虚拟机」,这个类比会直接害人。

虚拟机的隔离边界在硬件虚拟化层,容器的隔离边界只是内核的 namespace 加 cgroups。

一旦内核共享,内核漏洞、运行时配置错误、甚至一个多余的文件描述符,都可能变成逃逸路径。

所以容器安全的第一原则不是「加固」,而是「假设边界会被突破,提前缩小突破之后的收益」。这个思路决定了后面每一节的取舍方式。

具体到工程上,这句话翻译成两个动作:一是把「进程能做什么」压到最小,二是让「它做了什么」留下痕迹。

前一半靠权限配置,后一半靠运行时监控,缺任何一半都只能算做了一半。

### 1.2 默认配置有多松

`docker run` 不带任何参数就能跑起来,这恰恰是最大的风险来源。

它默认以镜像声明的用户运行,而绝大多数官方镜像声明的是 root;默认根文件系统可写;默认继承一整套 capabilities。

我在去年一次内部审计里统计了 43 个自建镜像,其中 31 个的默认 uid 是 0,占比七成。这不是个别现象,是默认值本身的问题。

下面这张表是我给团队定的基线差异对照,评审时逐行勾选,不允许留空。

| 配置项 | Docker 默认值 | 生产建议 | 风险等级 |
|---|---|---|---|
| 运行用户 | 镜像声明的 root | 固定数字 uid | 高 |
| 根文件系统 | 可写 | 只读加 tmpfs | 高 |
| capabilities | 继承默认 14 项 | 全部 drop 后按需 add | 中高 |
| seccomp | default 策略 | 定制白名单 | 中 |
| no-new-privileges | 未开启 | 开启 | 中 |
| 网络出向 | bridge 无限制 | 按需加 egress 策略 | 中高 |

### 1.3 攻击面分层拆解

我习惯把容器攻击面拆成四层,让每层都有明确的收敛手段。

```mermaid
flowchart TD
    A[构建期 镜像内容] --> B[启动期 运行身份]
    B --> C[运行期 系统调用]
    C --> D[运行期 网络出向]
    D --> E[事后 监控与响应]
    B --> F[只读根文件系统]
    C --> G[capabilities 与 seccomp]
```

构建期管的是「镜像里有什么」,启动期管的是「进程以什么身份跑」。

运行期管的是「它能做什么」,事后管的是「出事能不能发现」。

四层里最容易被跳过的是构建期,因为制品扫描要么慢要么贵;但它的收益最高。

镜像里没装 curl,后面的横向移动就少了一半现成工具,这一条比任何 WAF 规则都实在。

## 二、非 root 运行与权限最小化

### 2.1 先看镜像里的 uid

动手改之前先取证,别凭感觉判断镜像干不干净。

```bash
docker image inspect myapp:1.4 \
  --format '{{.Config.User}}'
# 输出为空,等于运行身份是 root
docker run --rm --entrypoint sh myapp:1.4 \
  -c 'id -u; id -g; getent passwd | wc -l'
```

空字符串就是 root 的同义词,这个细节我在评审里见过太多次被忽略。

第二条命令是实测而不是读配置,两者的差异往往就是问题所在:有的镜像写着 `USER app`,但 `/etc/passwd` 里根本没有 app 这个用户。

还有一种更隐蔽的情况,`USER` 写的是用户名,而编排层用 `runAsUser` 指定了另一个数字,结果文件属主全乱,应用启动直接失败。

我的做法是把「读配置」和「跑实测」当成两个独立检查项,任何一项不过就退回。

### 2.2 构造非 root 基础镜像

镜像层的修复才是根治,运行时参数只能算补丁。

```dockerfile
FROM python:3.11-slim
RUN groupadd -g 10001 app \
 && useradd -u 10001 -g 10001 -m -s /sbin/nologin app
WORKDIR /app
COPY --chown=10001:10001 requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
 && rm -rf /root/.cache /tmp/*
COPY --chown=10001:10001 . .
USER 10001:10001
ENTRYPOINT ["python", "-m", "app"]
```

要点是三个:`--chown` 必须显式写、构建缓存要删、`USER` 用数字而不是用户名。

用数字 uid 的原因是 Kubernetes 的 `runAsNonRoot` 校验最终比的是数字,用户名在不同 base 镜像里映射不一致。

`-s /sbin/nologin` 不是仪式感,它是防止应用被拿下之后直接得到一个可用的交互式 shell。

最后一句 `rm -rf /root/.cache` 经常被漏掉,它会把几百兆的 pip 缓存一起打进镜像,顺带把构建期的内部包地址留在层历史里。

### 2.3 运行时二次加固

镜像写对了不等于运行时一定按那个用户跑,`docker run --user 0` 一行就能覆盖。

所以基线必须同时落在编排层,不能只在 Dockerfile 里写。

Kubernetes 的三个字段我要求全部写死:`runAsNonRoot: true`、`runAsUser: 10001`、`allowPrivilegeEscalation: false`。

其中 `runAsNonRoot` 是唯一能在启动前就拦住的字段:镜像里是 root 会直接 CrashLoop。

这是我最喜欢的一种失败方式,它失败得很早,而不是上线三天后被人发现。

另外 `readOnlyRootFilesystem: true` 也建议一起开,和下一章的只读挂载是同一件事的两种表达。

还有一个常被漏掉的字段是 `fsGroup`,它决定挂载卷的属主;设错了会出现「权限明明给了却还是写不进去」的怪现象。

我的排查顺序固定是三层:镜像里的 uid、编排层的 runAsUser、卷的 fsGroup,一层不一致就整条链路对不上。

## 三、只读根文件系统与可写目录

### 3.1 只读挂载怎么开

`--read-only` 一个参数就能把根文件系统变成只读,代价是应用所有临时写入都会失败。

```bash
docker run -d --name api \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --mount type=volume,src=api-cache,dst=/app/cache \
  --cap-drop=ALL --cap-add=NET_BIND_SERVICE \
  myapp:1.4
```

开完之后第一波失败通常长这样:nginx 写不了 pid 文件、Python 生成不了 `__pycache__`、日志组件打不开 `/dev/shm`。

这些都不是「只读有问题」,而是应用的隐式写入点从来没被梳理过,只读只是把它暴露出来。

我的处理顺序是:先加 `--read-only` 让它炸,按报错逐个补 tmpfs 或 volume,最后固化进 compose 或 Helm。

比一次性猜准所有写入点更快,也更符合实际。

### 3.2 tmpfs 的正确用法

`--tmpfs` 不是随便给个目录就行,挂载参数决定了它是不是第二个攻击面。

我固定用 `rw,noexec,nosuid,size=64m`,四个参数各有用处。

`noexec` 挡住「先写文件再执行」这条最常见的落地路径;`nosuid` 挡 setuid 提权;`size` 防止 tmpfs 吃光宿主内存。

真正的坑是 `/dev/shm`,Docker 默认只给 64MB,而 Chrome headless、NumPy 共享内存、部分 JVM 参数会直接把它用满。

用满之后的表现不是明确报错,而是随机崩溃或超时,排查成本极高。

需要大共享内存时用 `--shm-size=256m` 显式声明,不要图省事加 `--ipc=host`,那等于把宿主 IPC 命名空间交出去。

### 3.3 写时复制带来的坑

只读根文件系统在 overlayfs 上不是真的「只读」,这一点经常被误解。

它拦的是容器内进程的写操作,宿主的镜像层依然可以在别的容器里被写。

所以看到 `--read-only` 就认为镜像不会被篡改,是错的;真正的防护来自镜像签名和 registry 的不可变标签。

另一个坑是 `VOLUME` 指令:Dockerfile 里声明过的目录会自动挂成匿名卷,`--read-only` 也拦不住写入。

我在一个 Node 项目上踩过:镜像里 `VOLUME /app/node_modules`,结果每次重建容器都在消耗磁盘,直到有人发现宿主上堆了几百个匿名卷。

结论很简单:能不写 `VOLUME` 就不写,需要持久化就显式挂命名卷。

顺带一提,匿名卷在 `docker system prune` 里不会被清掉,磁盘告警时最容易被忽略的就是它们。

我现在会给每个容器加 `--label` 标明归属,清理脚本按标签筛选,比按目录猜安全得多。

## 四、capabilities 裁剪实操

### 4.1 先列出多余能力

裁剪之前先看现状,默认那一串能力比大多数人以为的长。

```bash
docker run --rm --entrypoint sh myapp:1.4 \
  -c 'grep -E "^Cap(Eff|Bnd)" /proc/self/status'
# CapEff: 00000000a80425fb
capsh --decode=00000000a80425fb
```

解码出来是 CHOWN、DAC_OVERRIDE、FOWNER、SETUID、SETGID、NET_RAW 等一串。

对绝大多数 Web 服务,真正可能需要的只有 `NET_BIND_SERVICE`(绑 80/443)和 `CHOWN`(改文件属主)。

`NET_RAW` 我一律 drop,它是容器内做 ARP 欺骗和原始包扫描的前提,而正常业务几乎用不到。

`DAC_OVERRIDE` 更危险,它等于绕过所有文件权限检查,有了它就等于半个 root。

### 4.2 drop 与 add 的取舍

标准写法是 `docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE myapp:1.4`。

顺序必须是先 `cap-drop=ALL` 再 `cap-add`,反过来写等于没裁,因为 add 会重新加回来。

这两个参数还要写在镜像名之前,写在后面会被当成容器内命令参数,而 Docker 对未知参数很宽容,不会报错。

这张表是我们团队评审时用的判定依据,新增能力必须写明理由和失效影响。

| 能力 | 用途 | 是否保留 | 备注 |
|---|---|---|---|
| NET_BIND_SERVICE | 绑 1024 以下端口 | 按需 | 能改端口就 drop |
| CHOWN | 改文件属主 | 按需 | 启动脚本需要 |
| DAC_OVERRIDE | 绕过文件权限 | 否 | 等于半个 root |
| SETUID/SETGID | 切换身份 | 否 | 提权入口 |
| SYS_ADMIN | 挂载与命名空间 | 否 | 逃逸高危 |
| NET_RAW | 原始套接字 | 否 | 扫描与欺骗 |

执行顺序上还有一个小细节:`cap-drop=ALL` 要写在镜像名之前,写在后面会被当成容器内命令参数。

这类顺序问题我在评审时抓过两次,属于低级但真实存在的失误。

### 4.3 禁止提权的开关

`--security-opt no-new-privileges` 是我认为性价比最高的一个开关,一行参数,零成本。

它让进程无法通过 setuid 二进制获得新权限,直接掐掉一大类本地提权。

代价是极少数需要 setuid 的工具会失效,比如某些老版本的 `sudo` 和 `ping` 包装脚本。

遇到这种情况我的建议是换工具而不是关开关:`ping` 用 `NET_RAW` 显式放行一次即可,`sudo` 在容器里本来就不该出现。

在 Kubernetes 里对应的字段是 `allowPrivilegeEscalation: false`,默认值是 true,必须显式关闭。

## 五、seccomp 与 AppArmor

### 5.1 seccomp 三种模式

seccomp 在容器里有三种用法,严格程度递增。

第一种是 Docker 默认的 `default` profile,它已经屏蔽了约 44 个系统调用,但保留面依然很宽。

第二种是 `unconfined`,等于关闭,我只在排障时短暂使用,并且要求当天回滚。

第三种是自建白名单,按最小权限放行,收益最大也最容易踩坑。

我通常只在处理对外暴露的入口服务时上白名单,内部批处理任务用默认 profile 加 `no-new-privileges` 就够。

判断标准是「这个容器被拿下之后能不能横向移动」,能,就上白名单。

不能横向移动的批处理容器,上白名单的收益远小于维护成本,一年改不了几次调用集。

所以我从不追求「全集群统一白名单」,而是按工作负载类型分三档,这样才不会为了统一而放松。

### 5.2 白名单策略写法

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    {"names": ["read","write","openat","close","fstat","mmap","mprotect"], "action": "SCMP_ACT_ALLOW"},
    {"names": ["socket","connect","sendto","recvfrom"], "action": "SCMP_ACT_ALLOW"},
    {"names": ["clone","fork","vfork","execve"], "action": "SCMP_ACT_ALLOW"}
  ]
}
```

落地方式是在运行参数里加 `--security-opt seccomp=./profile.json`。

上手不要一次写全,我推荐先用 `SCMP_ACT_LOG` 跑一周,收集真实调用集,再改成 `SCMP_ACT_ERRNO`。

`SCMP_ACT_LOG` 只记录不拦截,这一周你会看到应用调用了哪些你想不到的东西,比如 `getrandom`、`sched_getaffinity`。

把这批调用去掉之后再切 ERRNO,基本不会因为缺调用导致启动失败。

还有一个容易忽略的点:`clone3` 在较老的 Docker 默认 profile 里是屏蔽的,升级 glibc 之后某些运行时会在启动时直接报错,这是真实的兼容性坑。

### 5.3 AppArmor 配置要点

seccomp 管系统调用,AppArmor 管文件路径和网络,两者互补而不是替代。

```text
#include <abstractions/base>
profile app-restricted flags=(attach_disconnected) {
  /app/** r,
  /app/cache/** rw,
  /tmp/** rw,
  deny /etc/shadow r,
  deny /proc/sys/** w,
  network inet stream,
}
```

加载方式是 `apparmor_parser -r -W ./profile`,运行参数用 `--security-opt apparmor=app-restricted`。

这里最大的限制是它依赖宿主内核装载了 AppArmor,Debian 系默认有,SELinux 发行版上是另一套机制。

所以我的做法是把它当成「加分项」而不是「必选项」,CI 里检测不支持就跳过并记录,不让整条流水线因为发行版差异挂掉。

反过来,如果基线文档里写了 AppArmor 就必须生效,那得在节点准入阶段做检查,而不是在部署脚本里假设它成功。

## 六、镜像扫描与基线合规检查

### 6.1 扫描器选型对比

| 工具 | 扫描对象 | 优点 | 局限 |
|---|---|---|---|
| Trivy | OS 包与语言依赖 | 单二进制、速度快 | 需要人工维护忽略基线 |
| Grype | OS 包与 SBOM | SBOM 友好 | 配置检查偏弱 |
| Clair | OS 包 | 与 registry 集成好 | 部署组件多 |
| Dockle | 镜像配置 | 直查 CIS 配置项 | 不查 CVE |

选型上我的结论很简单:漏洞扫描用 Trivy,配置检查用 Dockle,两者都在 CI 里跑。

Trivy 的优势是一次扫描同时覆盖 OS 包、语言依赖和 IaC,不用为每种语言装插件。

Dockle 补的是 Trivy 不管的那部分:有没有 root、有没有 ADD 远程地址、有没有暴露端口之外的配置问题。

两个工具都做完,才算是「镜像既有内容检查也有配置检查」。

还有一个常被归到扫描里的需求是「镜像里到底装了什么」,那属于 SBOM,要用 syft 或 trivy 的 `--format cyclonedx` 输出。

SBOM 的价值不在日常发版,而在某天某个基础库爆出高危漏洞时,你能在十分钟内回答「哪些镜像受影响」。

### 6.2 CI 中的门禁阈值

```yaml
- name: scan
  run: |
    trivy image --exit-code 1 \
      --severity CRITICAL \
      --ignore-unfixed \
      --vuln-type os,library \
      myapp:${{ github.sha }}
```

阈值我按 `CRITICAL 阻断、HIGH 记录、MEDIUM 周报` 三档设定,不允许一刀切。

`--ignore-unfixed` 是个关键参数,不带它你会被一堆「上游还没修」的漏洞卡死流水线。

一旦流水线被卡死两次以上,团队就会学会加 `|| true` 绕过门禁,那这套机制等于废了。

所以门禁的设计目标不是「扫出全部问题」,而是「留下来的问题必须被看见且被记录」。

告警阈值我建议按镜像维度而不是按仓库维度统计,否则大仓库永远达标不了。

### 6.3 基线检查自动化

```python
import json, subprocess
r = json.loads(subprocess.check_output(
    ["docker", "image", "inspect", "myapp:1.4"]))[0]
c, bad = r["Config"], []
if not c.get("User") or c["User"] in ("root", "0"):
    bad.append("running as root")
if "curl" in json.dumps(r) or "wget" in json.dumps(r):
    bad.append("downloader present")
if c.get("ExposedPorts") is None:
    bad.append("ports undeclared")
print(json.dumps({"image": "myapp:1.4", "violations": bad}))
```

这段脚本很糙,但它解决了一个真问题:设计评审时没人会去翻 `docker inspect` 的完整输出。

把判定结果压成一行 JSON,直接贴进流水线日志,评审时一眼能看完。

我们的续期标准是 `violations` 必须为空,不为空就在 PR 里说明原因和计划。

注意这里用的是字符串包含判断而不是真正解析层内容,它会误报,所以只当提示当不了结论。

要精确检查二进制得用 `syft` 出 SBOM,或者对文件系统做 `find`,成本高一档,适合季度审计。

## 七、运行时监控与告警闭环

### 7.1 该监控哪些信号

构建和启动期都做完了,剩下的就是「它已经跑起来了,我怎么知道它在干别的」。

我的信号清单只有五项,过多会导致告警疲劳,过少会漏掉横向移动。

| 信号 | 采集方式 | 异常特征 |
|---|---|---|
| 异常进程启动 | eBPF | 容器内出现 sh、curl、nc |
| 敏感目录写入 | 审计或 eBPF | 写 /etc、/root、/bin |
| 出向连接 | 网络策略日志 | 连接非常规 IP 与端口 |
| 权限提升 | seccomp 日志 | setuid 与 cap 使用 |
| 资源突变 | cgroups | CPU 与磁盘写入暴涨 |

这五项里优先级最高的是第一项,因为绝大多数挖矿和反弹 shell 都从「容器里出现了一个不该有的进程」开始。

第二高的是出向连接,它是数据外传的唯一出口,也是唯一能用网络策略硬阻断的一环。

其余的当辅助信号看,不要单独告警,否则会淹没真正的问题。

五项信号里我实际长期开着的只有两项半:异常进程、出向连接,以及敏感目录写入。

原因很实际,每多一条规则就多一批误报,而误报的成本最终由值班同事承担。

### 7.2 用 eBPF 看异常

```yaml
- rule: Write below etc
  desc: 容器内向 /etc 写入
  condition: >
    open_write and fd.name startswith /etc
    and container.id != host
  output: "file=%fd.name proc=%proc.name container=%container.name"
  priority: WARNING
```

这类规则的价值不在「阻止」,而在「留下证据链」:哪个容器、哪个进程、写了哪个文件。

部署时要注意容器名和镜像标签必须带进输出,否则告警发出来你也不知道该找谁。

误报主要来自配置管理工具,它们会在启动时正常改写 `/etc/resolv.conf`。

我的处理办法是给这类路径加白名单,而不是关掉整条规则,关掉就再也拿不回来了。

### 7.3 告警降噪与闭环

告警没有闭环就是噪音,这一点比规则本身更重要。

我要求每条运行时告警必须绑定一个动作:自动隔离容器、通知值班、或者转成工单。

只有「通知」而没有动作的规则,一个月之内就会被无视。

实操上我按严重度分了两条链路:CRITICAL 直接调用容器运行时把网络断开,HIGH 才走人工。

断网的副作用小、可恢复,比直接杀容器温和,也比什么都不做强得多。

## 八、六个坑与上线检查清单

### 8.1 六个高频坑复盘

这六个坑是我在四个团队、两年时间里反复见到的,按出现频率排序。

| # | 坑 | 典型现象 | 规避方式 |
|---|---|---|---|
| 1 | `cap-drop` 写在镜像名之后 | 能力没被裁掉 | 参数前置并复查 CapEff |
| 2 | 只开只读忘了 tmpfs | 应用启动即崩 | 逐点补 tmpfs 或命名卷 |
| 3 | 用 `--ipc=host` 换性能 | 宿主 IPC 暴露 | 改 `--shm-size` |
| 4 | seccomp 白名单一次写全 | 启动报缺调用 | 先 LOG 跑一周再收严 |
| 5 | CI 门禁被 `|| true` 绕过 | 扫描形同虚设 | 门禁失败必须阻断合并 |
| 6 | 运行时告警无动作 | 无人处理 | 规则绑定隔离或工单 |

第一个坑最容易犯,因为 Docker 的参数解析对未知参数很宽容,写错位置不会报错,只会静默失效。

第二个坑的本质是应用有隐式写入点,只读只是把它暴露出来,处理顺序一定要「先炸再补」。

第五个坑是制度问题不是技术问题,我见过最有效的手段是把扫描结果贴进 PR 评论,让所有人看见。

第六个坑我吃过一次亏:一套 Falco 规则跑了半年,告警全进了一个没人看的频道,等真出事时才知道它早就在报。

### 8.2 上线前检查清单

下面这张清单我打印出来贴在工位上,每次发版前过一遍,十分钟能过完。

| 检查项 | 命令或字段 | 通过标准 |
|---|---|---|
| 运行身份 | `id -u` / `runAsNonRoot` | 非 0 且镜像一致 |
| 根文件系统 | `--read-only` | 开启且有 tmpfs |
| 能力集 | `CapEff` | 只剩必需项 |
| 提权开关 | `no-new-privileges` | 已开启 |
| seccomp | `--security-opt seccomp` | 非 unconfined |
| 镜像扫描 | `trivy --severity CRITICAL` | 无未处理严重项 |
| 运行时规则 | 告警规则 | 已绑定动作 |
| 回滚方案 | 镜像 tag | 上一个版本可拉取 |

清单里我最看重最后一行,因为它和「安全」看起来无关,实际关系最大。

出事时能不能在五分钟内回到上一个已知良好版本,决定了事故是十分钟还是十小时。

所以镜像 tag 一律用不可变摘要,不覆盖同名 tag,回滚才真的可执行。

### 8.3 灰度节奏与回滚

安全基线也会带来可用性风险,收紧权限之后最先出问题的是那些依赖宽松环境的旧服务。

我的做法是灰度分两批:先上 10% 实例,观察 24 小时,重点看启动失败率和 5xx 比例。

两批之间的判断标准不是「有没有报错」,而是「错误率有没有超过基线 0.5 个百分点」。

超过就回滚,不要在现场改参数,因为现场改的参数往往没人记录,下次发版又会退回去。

真正落地的顺序是:镜像先改、编排层跟上、扫描进 CI、运行时规则最后上,一步都不跳。

回滚还有一个隐性前提:数据库和缓存的变更必须是向后兼容的,否则镜像回滚了,数据回不去。

所以我的顺序是先把不可逆变更单独拆成一步,确认兼容之后再动镜像,两件事不要放同一次发版。

这套基线从第一版到现在改了七次,每次都是被一个具体事故推动的,它并不优雅,但它能用。

如果你只打算做一件事,那就先把非 root 运行和只读根文件系统做完,这两件事挡住了我见过的大多数真实事故。
