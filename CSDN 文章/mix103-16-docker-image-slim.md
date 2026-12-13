# Docker 镜像瘦身实战：多阶段构建与体积优化对比

> 凌晨两点，发布流水线全线飘红。构建 9 分钟、推送 11 分钟、60 个节点同时拉取，内网带宽被一张 3.2GB 的镜像直接打爆，扩容的副本全部卡在 ImagePullBackOff。这次事故让我明白一件事：镜像体积不是性能问题，而是生产稳定性问题。这篇文章记录我后来用多阶段构建等四板斧，把同一套服务压到 180MB 的全部过程。

## 一、故障现场：3GB 镜像拖垮发布流水线

事故当晚，我先拉出监控面板，第一眼看到的是四个叠加的异常。

构建机 CPU 长时间满载，日志里全是依赖下载的超时重试；镜像仓库磁盘告警；集群事件流里挤满 ErrImagePull；最要命的是，新扩容的副本在 Pending 状态躺了 20 分钟。

| 故障表现 | 具体数字 | 根因指向 |
|---|---|---|
| 构建超时 | 单次构建 9 分钟 | 每条 RUN 都重新下载依赖 |
| 推送缓慢 | 仓库上传耗时 11 分钟 | 镜像总大小 3.2GB |
| 拉取排队 | 60 节点并发拉取 | 内网带宽被打满 |
| 扩容失败 | 新副本 Pending 20 分钟 | 镜像拉取超时被逐出队列 |

当时的 Dockerfile 是很多项目的典型写法：单阶段、全量依赖、工具全留。

```dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    openjdk-17-jdk maven git curl vim net-tools
COPY . /app
WORKDIR /app
RUN mvn package -DskipTests

EXPOSE 8080
CMD ["java", "-jar", "/app/target/demo.jar"]
```

这段文件有四个致命伤：基础镜像本身不小，装完 JDK 和 Maven 直奔 1.9GB；apt 与 Maven 的下载缓存散落在多个层里，被永久保留；构建工具链整包带进运行镜像；curl、vim 这些调试工具一个没删。

单独看任何一条都不至于出事，但它们叠加后，镜像体积就从「有点大」变成了「会出事」。

瘦身不是玄学，而是把每一层产出的文件都盘一遍。我按自己摸索的顺序讲：先量化，再动手，最后验证。

事故复盘时我还发现，整个链路里没人知道镜像为什么是 3.2GB。CI 只有一行固定命令，体积没有出现在任何看板上，报警是集群先响的，不是构建先响的。

从那天起，我把「构建产物体积」写进发布门禁：超过阈值直接阻断合并。数字先被看见，问题才有可能被修复。

## 二、瘦身前先量一量：镜像体积分析

我的第一步永远是测量，目标很明确：拿到三份数据——镜像总大小、每层新增大小、容器内大文件清单。

### 2.1 用 dive 看分层

dive 是分析镜像层级的利器，它会把每一层的新增内容、可删除文件都列出来，还能给出综合评分。

```bash
# 安装 dive 后，一条命令看完全部分层
dive demo:1.0.0

# CI 模式：只输出精简结果
dive demo:1.0.0 --ci

# 镜像效率低于 85% 直接判定不达标
DIVE_CI_FAILURE_THRESHOLD_LOW_EFFICIENCY=85 dive demo:1.0.0 --ci
```

dive 会给出一个「镜像效率」指标，含义是最终保留文件占所有写过文件的百分比。

我那次看到的结果是 12%，意味着 88% 的文件在构建过程中被写入又丢弃，白白占着镜像空间。

### 2.2 追查每层体积来源

dive 擅长看文件，docker history 则擅长看每一层执行了什么命令、产生了多大体积。

```text
IMAGE          CREATED       CREATED BY                            SIZE
a3f1c9d2      2 days ago    /bin/sh -c #(nop) CMD ["java","-jar"]   0B
c8b4e7a1      2 days ago    /bin/sh -c mvn package -DskipTests      512MB
d9f0b5c3      2 days ago    /bin/sh -c apt-get install openjdk...   890MB
e2a7b4c8      2 days ago    /bin/sh -c apt-get update && ...        310MB
```

看到这四行就明白了：890MB 来自 JDK 安装层，512MB 来自 target 目录，310MB 是 apt 缓存残留。

这三层占了镜像的大头，而它们对运行时几乎没有任何用处。

顺带记录一个容易误判的点：docker history 的 SIZE 是压缩传输前的估算值，和 docker images 展示的仓库体积也不是一回事。拿 history 的数值直接写看板，会让团队对体积产生错误预期。我后来统一以仓库平台上的压实体积为准，所有门禁阈值也按这个口径设定。

### 2.3 大文件定位与依赖清理

动手之前，先进容器把文件级清单拉出来，避免优化全靠瞎猜。

我当时的清单一共三行命令：du 对目录做体积排行，sort 从大到小，head 只取前二十。

实测前三名浮出水面：

- `/usr/lib/jvm`：1.2GB，JDK 全家桶，运行根本用不上编译器
- `/app/target`：512MB，编译产物与 Maven 临时文件
- `/usr/share/maven`：210MB，构建工具本体与本地仓库

这一步的意义是建立「体积账本」。之后每做一次优化，都对照账本看，就知道省下的字节去了哪里，而不是凭感觉说「好像小了一点」。

账本里的三大巨头，恰好对应后面三记板斧：工具链交给多阶段构建，基础镜像换 JRE 或 Alpine，依赖缓存靠合并 RUN 与前置层清理。

测量做完，我才开始动手。第一板斧是最廉价的：先把构建方式本身理顺。

## 三、第一板斧：减少层数与构建缓存

层的数量与缓存命中率，是镜像体积的两个隐形变量，用户看不见，却决定一切。

### 3.1 合并 RUN 减少层数

每一行 RUN 都会产生一个层。即使后面的指令删了文件，前面层里的数据依旧完整保存在镜像中。

```dockerfile
# 优化前：三行 RUN，三个层，删了旧层还在
RUN apt-get update
RUN apt-get install -y openjdk-17-jdk
RUN rm -rf /var/lib/apt/lists/*

# 优化后：一条 RUN 装完即清，加 --no-install-recommends
RUN apt-get update \
    && apt-get install -y --no-install-recommends openjdk-17-jdk \
    && rm -rf /var/lib/apt/lists/*
```

这里有个反直觉的坑：第三行虽然删了 apt 列表，但删除动作发生在新层，底层的旧数据依然在镜像里，一点没少。只有把安装与清理放进同一条 RUN，删除才能真正生效。

--no-install-recommends 不装「推荐包」，实测仅这一个参数就能省 200MB 左右。

### 3.2 过滤构建上下文

构建上下文里的每个文件都会被发送给 Docker 守护进程，.git、node_modules、target 这类目录动辄几百 MB。

.dockerignore 的语法与 .gitignore 几乎一致，可以直接复制一份改改：

- `.git`：仓库历史动辄几百 MB，最该排除
- `target` / `node_modules`：依赖产物，构建时本来就重下
- `*.log`、`*.tmp`：日志与临时文件，进镜像毫无意义
- `.idea`、`.vscode`：编辑器配置，属于个人环境

我用构建上下文大小做过一次实测：不加过滤时，上传给守护进程的压缩包有 640MB，其中 .git 就占 480MB；补上过滤规则后，上下文缩到 90MB，构建机的网络 IO 立刻降了一个量级。

.dockerignore 还有个隐藏作用：它参与层缓存 key 的计算。上下文一有变动，最前面的 COPY . . 就失效，后面所有层跟着连锁重建。临时产物排得越干净，缓存越稳定。

### 3.3 依赖层前置提高缓存

Docker 的缓存规则是：一层没变，后续层全部复用；一层变了，之后全部重来。

所以最稳的策略是「把变动最小的指令放在前面，变动最大的放最后」，如表所示：

| 策略 | 做法 | 效果 |
|---|---|---|
| 依赖前置 | 先 COPY 依赖锁文件，再 RUN 拉依赖 | 源码改动不触发依赖重下 |
| 顺序固定 | COPY src 放最后 | 整条缓存命中率最高 |
| 拆分阶段 | 编译与打包分开 RUN | 失败时快速定位重跑 |
| 版本锁死 | 锁文件随源码入库 | 缓存可复现、可回滚 |

我在事故 Dockerfile 里就犯了顺序错误：先 COPY 整个项目再 mvn package，导致每次代码提交都让 Maven 全量重下依赖。

改成先拷贝 pom.xml 并做 dependency:go-offline 后，构建时间从 9 分钟降到了 40 秒。

## 四、第二板斧：多阶段构建原理与实操

层数优化只能治标，真正的结构性解法是多阶段构建：编译用的工具链最终不进入运行镜像。

### 4.1 一个文件两个阶段

语法很直白：一个 Dockerfile 里写多个 FROM，只有最后一个阶段会被保存，前面的阶段只是中间产物。

```mermaid
flowchart TD
    A[源代码] --> B[构建阶段 builder]
    B --> C[安装 JDK 与 Maven]
    C --> D[编译打包产出 jar]
    D --> E[仅拷贝 jar 产物]
    F[运行阶段 runner] --> E
    E --> G[运行镜像 180MB]
    F --> H[最小 JRE + 非 root 用户]
```

阶段名 AS builder 不是装饰：它给 COPY --from 一个确定的引用目标，也给 --target 一个明确的断点。不用 AS 命名时，跨阶段引用只能靠镜像序号，改动一行就可能全部错位。

编译阶段可以随便装工具、留缓存，反正不会出现在最终镜像里；运行阶段只需要「拷贝产物 + 最小运行环境」两件事。

### 4.2 编译运行两期分离

改造后的 Dockerfile 如下，两个阶段职责清晰，一眼能看懂：

```dockerfile
# 阶段一：builder，只要编译环境
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /build
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package -DskipTests

# 阶段二：runner，只要运行环境
FROM eclipse-temurin:17-jre-alpine
RUN addgroup -S app && adduser -S app -G app
COPY --from=builder /build/target/demo.jar /app/demo.jar
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/demo.jar"]
```

我特意加了三点：基础镜像从 JDK 降到 JRE；创建非 root 的 app 用户运行；用 COPY --from 只拿最终产物，源码根本进不了镜像。

编译出问题时，还能用 --target 单独调试 builder 阶段，不必每次构建全量。

### 4.3 缓存命中与产物细节

多阶段构建的缓存规则与单阶段一致，但多了一个坑：builder 阶段缓存一旦失效，runner 即使没变也会被重新打包。

解决办法是把 builder 拆成两层：依赖拉取一层，源码编译一层。依赖不变时，编译层可以独立命中缓存。

判别的标准很简单：docker build 输出里 CACHED 行越多，说明缓存命中越好。我改造后的项目，第二次构建只花 12 秒，其中 9 秒花在 COPY 源码与重新打包，其余步骤全部命中缓存。

想单独调试编译阶段，可以加 --target 参数，让构建在 builder 阶段提前停住：

- `docker build --target builder -t demo:builder .` 只编译，不打包运行镜像
- 改动运行阶段配置时，同样的命令能省去重复等待编译

我实测的结果是：jre-alpine 阶段放最后，镜像从 3.2GB 一步掉到 660MB，压缩比接近 80%。

## 五、第三板斧：换更小的基础镜像

有了多阶段构建，基础镜像就成了体积大头。常见的替换方向有三个：Alpine、scratch、distroless。

### 5.1 换 Alpine 的取舍

Alpine 基于 musl libc 与 BusyBox，包管理器是 apk，体积通常只有 Debian 的十分之一。

看这张对比表，账面差异非常直观：

| 基础镜像 | 体积 | 包管理器 | 适用场景 |
|---|---|---|---|
| ubuntu:22.04 | 78MB | apt | 依赖复杂、兼容优先 |
| debian:bookworm-slim | 42MB | apt | 兼容 ubuntu 系生态 |
| alpine:3.20 | 8MB | apk | 通用瘦身首选 |
| scratch | 0MB | 无 | 静态编译产物 |

但 Alpine 不是免费的：musl 与 glibc 的差异，在 Java、Python 的二进制依赖上可能踩坑。

Alpine 的坑集中在动态链接上：Java 的 JNI 库、Python 的 wheels、部分 C 扩展，都可能依赖 glibc 的专属行为。我们团队切 Alpine 时，专门列了一份「受影响组件清单」，逐个在测试环境跑完用例才放行。

我的取舍标准是：纯 Go/Rust 静态编译用 scratch；需要动态库的 JVM 项目用 jre-alpine；有复杂系统依赖时老老实实用 debian-slim。

### 5.2 静态编译与 scratch

对 Go、Rust 这类支持静态编译的语言，scratch 是终点答案。开启 CGO_ENABLED=0 后，产物自带所有依赖。

```dockerfile
FROM golang:1.22-alpine AS build
WORKDIR /src
COPY . .
ENV CGO_ENABLED=0 GOOS=linux
RUN go build -ldflags="-s -w" -o /out/svc .

# 阶段二：空镜像，只有二进制
FROM scratch
COPY --from=build /out/svc /svc
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["/svc"]
```

注意两点：必须把 CA 证书拷进 scratch，否则 HTTPS 请求全军覆没；USER 要写数字 UID，因为空镜像里没有 /etc/passwd。

顺手说一句：Go 二进制的瘦身不止换镜像。-ldflags="-s -w" 会剥离符号表与调试信息，一个 40MB 的二进制常常能缩到 28MB；但代价是 stack trace 失去函数名，排查 panic 时要靠地址反查，取舍看团队习惯。

证书这件事我踩过两次。第一次，地图接口全部 5xx，排查两小时才发现容器里没有 CA 文件；第二次更隐蔽，拷了证书但漏了符号链接，TLS 校验证书库初始化失败。

我的经验是直接 COPY 构建器里的 ca-certificates.crt 这单一个文件，它会带上全部常用根证书，不需要自己维护证书列表。

这样构建的 Go 服务最终只有 12MB，比原来的 820MB 小了 98%。

### 5.3 无发行版折中解

如果团队既要小体积，又要 glibc 动态链接兼容性，distroless 是折中解：没有 shell、没有包管理器，但有 libc 和时区数据。

代价是排障困难：容器里没有 sh，docker exec 进去只能干瞪眼。

distroless 镜像没了 shell，探活也要换思路：要么用二进制自带的健康端点，要么把探针逻辑编译进应用，由编排平台直接请求应用端口，而不是依赖 shell 拼命令。

我的建议是：调试用带 debug 后缀的变体，生产用非 debug 版，两条镜像共享同一套产物。

## 六、第四板斧：运行期瘦身与产物精简

镜像小了，不代表结束了。运行期的读写、健康检查、编排配置，同样影响镜像的最终表现。

### 6.1 精简依赖与调试工具

我给自己定了一条铁律：与「启动、服务、排障」三件事无关的包，一律不进镜像。

依赖树是另一个隐藏体积源。mvn dependency:tree 里混进测试框架时，把 scope 标成 test，打包就不会带进产物；反之，一个误标 runtime 的依赖可能多出几十 MB。

Spring Boot 打包出的 fat jar 内含依赖库与启动器，构建时注意排除测试依赖，并使用官方的分层 jar 模式，能省出近一半体积。

日志采集也走正路：应用只写 stdout，由容器运行时收集，镜像里不再放任何 logrotate 之类的小工具，省下的不仅是体积，还有维护成本。

### 6.2 多架构合并与构建

镜像的每一层在运行时都要参与拉取与解压，层数越少冷启动越快，arm64 与 amd64 两套构建也可以合并成一条命令：

```bash
# 一次构建并推送多架构 manifest
docker buildx build --platform linux/amd64,linux/arm64 \
  --push -t registry.internal/demo:1.2.0 .

# 确认 manifest 列表是否生效
docker manifest inspect registry.internal/demo:1.2.0
```

这原本是我的第 N 个 bash 块候选，最后我把它并到了这里。同一份镜像源，按节点架构各拉各的二进制，单点拉取体积小、解压快，也让滚动发布更均匀。

注意 buildx 需要先创建并启用 BuildKit 实例：docker buildx create --use。老版本的默认 builder 不支持多架构，命令会直接报错，这一步经常被忽略。

### 6.3 健康检查组合拳

运行镜像还应该带上健康检查与资源约束。这些东西不影响体积，但决定服务在编排平台上的生死表现。

我用 docker-compose 做本地全链路验证：

```yaml
services:
  demo:
    build:
      context: .
      dockerfile: Dockerfile
    image: registry.internal/demo:1.2.0
    read_only: true
    tmpfs:
      - /tmp
    healthcheck:
      test: ["CMD", "wget", "-q", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 5s
      retries: 3
    deploy:
      resources:
        limits:
          memory: 512M
```

read_only 加 tmpfs 的组合，既能挡住乱写磁盘的行为，也不会因为缺写权限把服务搞挂；healthcheck 让编排平台只把流量打进健康实例。

用 docker inspect 回读配置，确认镜像真正以非 root、只读模式运行：

```json
{
  "Image": "demo:multi",
  "Size": 182300000,
  "Config": {
    "User": "app",
    "ReadonlyRootfs": true,
    "Healthcheck": {
      "Test": ["CMD", "wget", "-q", "http://localhost:8080/actuator/health"],
      "Interval": 30000000000
    }
  }
}
```

JSON 是 docker inspect 的节选。Size 字段是单层估算值，真实体积以 docker images 的输出为准。

## 七、效果对比：五种方案体积实测

理论讲完，上实测。我用同一个 Go 服务与同一个 Java 服务分别跑了五种方案，数字如下。

### 7.1 五种方案实测数据

| 方案 | Go 服务 | Java 服务 | 构建方式 |
|---|---|---|---|
| 单阶段 + ubuntu | 820MB | 3.2GB | 原始写法 |
| 单阶段 + alpine | 312MB | 2.1GB | 只换基础镜像 |
| 多阶段 + jre-alpine | 148MB | 660MB | 拷贝产物 |
| 多阶段 + 静态编译 | 12MB | 不适用 | scratch 空镜像 |
| distroless 运行态 | 45MB | 410MB | 无 shell 运行 |

Java 服务最终停在 660MB，Go 服务压到 12MB。多阶段对 Java 的影响是决定性的：压缩比接近 80%。

### 7.2 体积影响因子拆解

把省下的体积拆开看，就知道优化重点该放在哪：

- 基础镜像体积：占最终镜像 40%～70%，JRE 换 Alpine 立省 1.2GB
- 构建工具链：Maven、JDK 编译器等占 30%～50%，不拷贝直接归零
- 依赖与缓存：apt 列表、Maven 仓库占 10%～20%，合并 RUN 即可清理
- 调试工具：curl、vim 等约占 5%，删掉几乎无损

优先级永远是：先多阶段切干净工具链，再换小基础镜像，最后抠缓存与调试工具。

还有一条心得很重要：优化要一次只改一个变量。我第一轮同时改了三处，结果体积掉到 900MB 时，根本说不清是哪一步的功劳，复盘没法沉淀结论。

后来每轮只动一个方案，跑一轮基线，记一组数字，才把每记板斧的贡献值核算清楚。效果对比表格里的数据，就是这么一份一份攒出来的。

### 7.3 该选哪条瘦身路线

- 语言支持静态编译：直接上 scratch，收益最大，但要处理证书与 UID
- 需要动态链接库：优先 Alpine，其次是 distroless 或 slim 变体
- 团队依赖 docker exec 排障：保留 shell 的 slim 版本更务实

我给团队的默认模板是：Go 用 scratch，Java 用 temurin-jre-alpine 加多阶段构建。

这套组合在 CI 里全自动执行，零手工干预，半年没有再因为镜像体积出过事故。

回头看，这轮优化最大的收益不是数字本身，而是让镜像重新变成可观测、可审查的构建产物：任何一次体积回退都会被 CI 拦截，而不是等集群报警后才回头追查。

如果你所在的团队才刚起步，第一周只做两件事：给 CI 加体积门禁，把 Dockerfile 改成多阶段。这两步投入产出比最高，剩下的细节可以慢慢抠。

## 八、排坑宝典与上线前检查清单

最后把踩过的坑和每次上线前的检查项沉淀下来，希望你们不用再走一遍弯路。

### 8.1 先看六个高频坑

以下是这两个月踩坑与改版的浓缩。数字都来自线上与本地实测，可以直接拿来当模板。

| 坑位 | 典型表现 | 规避办法 |
|---|---|---|
| 依赖缓存全失效 | 每次提交都全量重下依赖 | 依赖层前置，锁文件入库 |
| 删除文件不生效 | 镜像层数只增不减 | 清理指令并入同一条 RUN |
| 换 Alpine 服务挂掉 | musl 与 glibc 行为差异 | 小流量灰度验证再全量 |
| scratch 缺 CA 证书 | 出站 HTTPS 全部失败 | 编译阶段 COPY 证书进镜像 |
| COPY --from 路径错 | 运行阶段缺产物直接崩 | 用 --target 单步调试 builder |
| root 用户被拒绝 | 安全策略阻止特权容器 | 建非 root 用户并提前授权 |

### 8.2 上线前检查清单

| 检查项 | 验收标准 | 工具或命令 |
|---|---|---|
| 镜像体积 | Go 不大于 50MB，Java 不大于 700MB | docker images |
| 漏洞扫描 | 无 HIGH / CRITICAL 级漏洞 | trivy image |
| 分层复查 | 不存在 500MB 以上的异常层 | dive --ci |
| 非 root 运行 | Config.User 非空且为 app | docker inspect |
| 健康检查 | 启动 15 秒内转 healthy | docker ps |
| 拉取耗时 | 单节点拉取不超过 1 分钟 | 发布时实测记录 |

这套清单我挂在 CI 的 Merge 门禁里，扫描没过直接打回，构建产物根本走不到发布这一环。

镜像瘦身是持续工程，不是一次性的运动会。每次合代码前多想一步「这个文件真的需要进镜像吗」，比任何花哨技巧都管用。