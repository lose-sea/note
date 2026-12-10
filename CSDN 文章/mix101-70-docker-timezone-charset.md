# Docker 容器内时区与字符集实战

> 凌晨三点的告警，起因往往不是代码写错了，而是容器里的 `date` 显示 19:00。
> 日志比北京时间慢 8 小时，中文报表渲染成一排方块，MySQL 的 `NOW()` 和 Java 的 `now()` 相差 28800 秒。
> 这篇把我这两年在生产环境踩过的时区与字符集问题，整理成一套能直接复制的排查与固化流程。

## 一、容器时间错乱的三种表现

容器里第一件让我困惑的事，是 `date` 显示的时间比手机慢 8 小时。原因是基础镜像的 `/etc/localtime` 指向 `Etc/UTC`，`/etc/timezone` 的内容也是 `Etc/UTC`。

Docker 不会继承宿主的时区设置，除非你显式挂载文件或设置环境变量。这一点和虚拟机完全不同，也是很多从虚拟机迁过来的团队第一个踩的坑。

这类偏差不会让程序崩溃，所以特别难被发现。它只会在跨零点的边界上悄悄出错，等你察觉时，数据已经错了一周。

先跑一条命令确认现状，比读十篇文档快：

```bash
docker run --rm debian:12-slim date
# Wed Dec 10 02:15:31 UTC 2026

docker run --rm debian:12-slim sh -c 'cat /etc/timezone; readlink -f /etc/localtime'
# Etc/UTC
# /usr/share/zoneinfo/Etc/UTC
```

### 1.1 日志时间戳整体偏移

最典型的表现是日志文件按天切分时错位。北京时间 12 月 10 日 07:00 到 08:00 产生的日志，会被写进 `app-2026-12-09.log`。

排查故障时你在 12 月 10 日的文件里翻不到任何记录，第一反应会以为服务在那个时间段挂了，于是白白浪费半小时去查一个不存在的宕机。

更隐蔽的是日志采集链路。Filebeat 按文件名推断日期，Kibana 里的时间轴和文件内容对不上，工程师会开始怀疑采集器有 bug。

确认方法很简单：`docker exec app date -u` 和 `docker exec app date` 如果输出完全相同，说明容器时区就是 UTC。

### 1.2 定时任务错跑八小时

`crontab` 里写 `0 2 * * *`，本意是凌晨两点跑对账，容器里实际在上午十点执行。

上午十点是业务高峰，对账 SQL 一跑就把数据库连接池打满，接口超时率瞬间从 0.1% 冲到 7%。这类故障在监控上看是"数据库抖动"，很容易被误判。

Spring 的 `@Scheduled(cron = "0 0 2 * * ?")` 更麻烦，它取的是 JVM 默认时区，而 JVM 默认时区来自容器系统。

`0 0 2 * * ?` 在 UTC 容器里等价于北京时间 10:00，这个换算没有人会写在代码注释里，半年后接手的人一定会再踩一次。

### 1.3 数据库时间与业务时间打架

MySQL 官方镜像的 `default-time-zone` 默认是 `SYSTEM`，容器系统时区是 UTC，于是 `NOW()` 返回 UTC 时间。

Java 侧 `LocalDateTime.now()` 同样返回 UTC，两边看起来"一致"，实际都比北京时间少 8 小时。测试环境没人发现，因为大家都在同一套错的时间里。

一旦有人把某个服务改成 `Asia/Shanghai` 而另一个没改，同一条订单在两个系统里就差了 28800 秒，对账直接对不上。

| 表现 | 根因 | 确认命令 |
| --- | --- | --- |
| 日志按天错位 | `/etc/localtime` 指向 Etc/UTC | `docker exec app date` |
| 定时任务偏移 8h | cron 与 JVM 取容器时区 | `docker exec app date +%z` |
| 数据库时间偏小 | `default-time-zone=SYSTEM` | `SELECT @@global.time_zone` |
| 证书校验失败 | 容器时间早于 notBefore | `date -u` 与证书对比 |
| Token 提前过期 | 签发端与校验端时区不同 | 打印 JWT 的 iat/exp |
| 分区表写错分区 | 按 UTC 日期算分区键 | 对比 `date` 与分区键 |

## 二、TZ 环境变量的三种设置方式

设时区这件事看起来只有一个动作，实际有三条路径，各自的失效条件完全不同。选错路径的代价是"配置看起来全对，行为完全不对"。

我按可靠性从低到高排：挂载宿主文件、环境变量、镜像内固化。

### 2.1 环境变量 TZ 的生效条件

`TZ` 是最轻量的做法，但它的生效依赖 `tzdata` 时区数据库。glibc 初始化时会读 `TZ`，然后去 `/usr/share/zoneinfo/` 找对应文件。

`debian:12-slim` 自带 tzdata，设 `TZ=Asia/Shanghai` 立刻生效。`alpine` 不带，不装 tzdata 时 `TZ` 会被静默忽略，`date` 依旧输出 UTC，而且不报任何错误。

这是我最常遇到的坑：配置完全正确，实际一点效果都没有，因为缺了数据文件。

验证只需要一行：`date +%z` 输出 `+0800` 才算成功，输出 `+0000` 就是 tzdata 缺失。

另一个细节是优先级。`TZ` 高于 `/etc/localtime`，两者冲突时以环境变量为准，所以排查时先看 `env | grep TZ`。

还有一类特殊情况：某些进程在启动时把时区读进内存，之后改 `TZ` 不再生效。Java 就是典型，必须重启进程或显式传 `-Duser.timezone`。

### 2.2 挂载宿主时区文件的取舍

挂载宿主文件是运维最爱用的招数：`-v /etc/localtime:/etc/localtime:ro`。它在 Linux 宿主机上确实有效，因为宿主已经配置好了时区。

问题在于可移植性。Docker Desktop 跑在 macOS 上时，宿主没有 `/etc/localtime`，Docker 会创建一个空目录挂进去，容器里的 `date` 直接报错或者行为异常。

Windows 的 WSL2 后端更复杂，宿主时区文件格式不同，挂进去是无效数据。团队里只要有一个人用 Mac 开发，这个方案就会在 CI 上炸掉。

我的折中做法是：本地开发用挂载图省事，生产环境一律走镜像内固化。但两套环境行为不一致时，问题往往只在生产暴露，所以更稳的是从第一天就统一。

### 2.3 构建期固化时区最稳

镜像内固化是最可靠的方案，把时区写死在构建期，运行时不依赖任何外部输入。

```dockerfile
FROM debian:12-slim
ARG TZ=Asia/Shanghai
ENV TZ=${TZ} LANG=C.UTF-8 LC_ALL=C.UTF-8
RUN apt-get update \
 && apt-get install -y --no-install-recommends tzdata ca-certificates \
 && ln -snf /usr/share/zoneinfo/${TZ} /etc/localtime \
 && echo ${TZ} > /etc/timezone \
 && rm -rf /var/lib/apt/lists/*
```

用 `ln -snf` 而不是 `cp`，因为 zoneinfo 里的文件本身是软链接，复制会丢掉链接语义。`echo ${TZ} > /etc/timezone` 是为了让 `dpkg` 这类工具读到正确值。

`ARG TZ=Asia/Shanghai` 让默认值可覆盖，海外节点构建时传 `--build-arg TZ=America/New_York` 即可，不用改 Dockerfile。

注意 `ARG` 必须写在 `FROM` 之后才可用。写在 `FROM` 之前只对 `FROM` 那一行生效，这是很多人第一次写多阶段构建时踩的坑。

如果用的是 `docker compose`，可以同时保留环境变量兜底，两者并不冲突：

```yaml
services:
  api:
    image: base-runtime:2024
    environment:
      TZ: Asia/Shanghai
      LANG: C.UTF-8
      PYTHONUTF8: "1"
    volumes:
      - /etc/localtime:/etc/localtime:ro
    healthcheck:
      test: ["CMD-SHELL", "test \"$(date +%z)\" = \"+0800\""]
      interval: 30s
      retries: 3
```

healthcheck 里那句断言是整个方案的关键。它让时区错误在容器启动后 30 秒内暴露，而不是等到第二天日志错位才发现。

## 三、glibc locale 与乱码成因

时区解决之后，下一个问题是中文。乱码的根因几乎都是同一个：某个环节用 ASCII 或 latin-1 去解码 UTF-8 字节。

要定位是哪个环节，得先理解 locale 是怎么生效的。

### 3.1 默认 locale 是空值

`locale` 命令在干净的 `debian:12-slim` 里输出 `LANG=`、`LC_ALL=`，全是空值。空值意味着使用 POSIX 语义，也就是 ASCII。

Python 的 `locale.getpreferredencoding()` 在这种情况下返回 `ANSI_X3.4-1968`，`open()` 默认按 ASCII 解码，读到任何中文都会抛 `UnicodeDecodeError`。

Java 更隐蔽。JDK 18 之前 `file.encoding` 取系统 locale，JDK 18 之后默认 UTF-8。同一份代码在不同 JDK 版本上表现完全不同，升级 JDK 时很容易踩到。

```python
import datetime, locale, os, time

print(os.environ.get("TZ"), time.tzname, datetime.datetime.now())
print(locale.getpreferredencoding(False))

try:
    locale.setlocale(locale.LC_ALL, "zh_CN.UTF-8")
except locale.Error as exc:
    print("locale 不可用:", exc)
```

这段代码在干净镜像里的输出通常是 `None ('UTC', 'UTC') ... ANSI_X3.4-1968`，然后 `setlocale` 直接失败。三行输出就把时区和字符集两个问题同时暴露了。

### 3.2 两种 UTF-8 的区别

`zh_CN.UTF-8` 需要用 `locale-gen` 生成，`C.UTF-8` 在 glibc 2.35 及以上是内置的，不需要生成，也不需要装 `locales` 包。

对绝大多数服务端程序来说，`C.UTF-8` 完全够用：字符分类是 UTF-8，能按字符正确切分，能正确做大小写转换。

`zh_CN.UTF-8` 的额外价值只有两处：中文排序规则，以及 `%c` 这类日期格式输出中文星期。这两点在日志系统里反而增加解析难度。

所以我的默认选择是 `LANG=C.UTF-8`，只在明确需要中文排序的报表服务里用 `zh_CN.UTF-8`。

还有一个容易忽略的点：设置 `LANG` 只影响新启动的进程。已经在跑的进程不会自动改变，必须重启才生效。

### 3.3 musl 的先天限制

Alpine 用的 musl libc 不实现完整的 locale 体系。`locale -a` 只列出 `C`、`POSIX`、`C.UTF-8`，`setlocale(LC_ALL, "zh_CN.UTF-8")` 直接返回失败。

```bash
docker run --rm -e TZ=Asia/Shanghai alpine:3.19 sh -c \
  'apk add --no-cache tzdata >/dev/null && date && locale -a'
# Wed Dec 10 10:15:31 CST 2026
# C
# C.UTF-8
# POSIX
```

这段输出说明两件事：装 tzdata 之后时区正确，但 locale 体系仍然只有三个选项。

这意味着 Alpine 容器里中文排序、`strcoll`、宽字符宽度计算都会退化。服务里只要涉及中文分词或按拼音排序，Alpine 就不是好选择。

我的判断标准很简单：纯 Go 静态编译的服务用 Alpine，涉及 Python 或 Java 且要处理中文的，直接用 `debian-slim`。

镜像体积从 7MB 涨到 80MB，换来的是一整类乱码问题彻底消失。这笔账在生产环境里非常划算。

## 四、字体缺失与终端编码链路

有一种"乱码"根本不是编码问题，而是字体问题。这两者的排查方向完全相反，先分清能省下大量时间。

判断方法：如果乱码是规整的方块 `□`，就是缺字形；如果是 `æ–‡ç«` 这种怪异字符，才是编码错。

### 4.1 图表中文变方块

容器里画图表中文变方块，原因是没有中文字体。matplotlib 找不到 CJK 字形，会退回 `DejaVu Sans`，中文全部渲染成方块。

这不是编码问题。编码是对的，只是没有字形可以画。很多人误以为是 `LANG` 没设，白折腾半天。

解决要装字体包并刷新缓存。`fonts-wqy-zenhei` 体积小，约 15MB；`fonts-noto-cjk` 覆盖全，但接近 200MB。

Headless Chromium 截图同理。缺 `fonts-noto-cjk` 时页面中文全变方块，但 `curl` 拿到的 HTML 完全正常，对比之下很容易定位。

检查命令是 `fc-list :lang=zh | wc -l`，返回 0 就是没装。装完记得跑 `fc-cache -fv`，否则新字体不会进入缓存。

### 4.2 日志解码发生的位置

`docker logs` 输出的是容器 stdout 的原始字节，不做任何转码。所以乱码一定发生在解码端，而不是容器里。

排查顺序是：先在容器内 `cat` 一个文件确认内容正确，再用 `docker logs app | hexdump -C | head` 看字节序列。

如果字节是合法的 UTF-8（中文以 `e4` 到 `e9` 开头），那就是终端解码错了。Windows 的 `cmd` 默认 GBK（`chcp 936`），看到 UTF-8 字节必然乱码。

改 `chcp 65001` 或换 Windows Terminal 就能解决，跟容器配置一点关系都没有。

反过来说，如果 `hexdump` 出来的字节本身就不是 UTF-8，那才是容器里的程序写错了编码，要去查 `PYTHONIOENCODING` 或者 JDBC 的 `characterEncoding`。

### 4.3 终端与服务端编码对齐

真正需要对齐的是三处：文件写入编码、stdout 编码、终端解码编码。三处都是 UTF-8，就不会乱码。

Python 里 `PYTHONIOENCODING=utf-8` 控制 stdout 和 stderr，`PYTHONUTF8=1` 打开 UTF-8 模式，让 `open()` 默认用 UTF-8 而不看 locale。

Java 里 `-Dfile.encoding=UTF-8 -Dsun.stdout.encoding=UTF-8` 是双保险，JDK 18 以下必须显式设置。

Nginx 的日志格式也值得改一下。`$time_local` 依赖容器时区，`$time_iso8601` 自带 `+08:00` 偏移，跨时区排查时后者可靠得多：

```nginx
http {
    log_format main '$remote_addr [$time_iso8601] "$request" $status '
                    'upstream=$upstream_addr rt=$request_time';
    access_log /var/log/nginx/access.log main;
}
```

改完之后日志里的时间自带偏移量，采集端不需要猜是哪个时区，这比在文档里写"注意时区"有用一百倍。

## 五、数据库与客户端时区串联

应用层的时区改对了，数据还可能错。因为 MySQL 自己也有时区，而且它的时区表和系统时区是两套东西。

这条链路上任何一环不一致，都会在某个边界上暴露成 8 小时的偏差。

### 5.1 MySQL 时区表要先导入

在 MySQL 容器里执行 `SET GLOBAL time_zone = 'Asia/Shanghai'` 会报 `Unknown or incorrect time zone`，因为命名时区需要 `mysql.time_zone_name` 等表。

官方镜像不带这些表，要手动导入：`mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -uroot mysql`。

不想导入就直接用偏移量 `+08:00`，简单可靠，代价是不支持夏令时。中国没有夏令时，所以 `+08:00` 完全够用。

```sql
SELECT @@global.time_zone, @@session.time_zone, NOW(), UTC_TIMESTAMP();
-- +08:00 | +08:00 | 2026-12-10 10:15:31 | 2026-12-10 02:15:31

SET GLOBAL time_zone = '+08:00';
SET PERSIST time_zone = '+08:00';
```

`SET PERSIST` 会写入 `mysqld-auto.cnf`，重启后依然有效。用 `SET GLOBAL` 改完不持久化，容器重启一次就丢了，这也是"改完当天好使，第二天又错"的常见原因。

`@@global` 影响新连接，`@@session` 影响当前连接。连接池里的老连接不会因为改了 global 就跟着变。

### 5.2 JDBC 连接串的时区参数

JDBC 8.x 用 `connectionTimeZone`，5.x 用 `serverTimezone`。写错了不报错，只是静默不生效，这是最坑的地方。

`forceConnectionTimeZoneToSession=true` 让驱动把时区写进 session，避免连接池复用旧 session 时区导致行为漂移。

`TIMESTAMP` 列按 UTC 存储、按 session 时区转换；`DATETIME` 列存字面量、不转换。混用这两种类型是差 8 小时的头号原因。

```json
{
  "jdbcUrl": "jdbc:mysql://db:3306/app?connectionTimeZone=Asia/Shanghai&forceConnectionTimeZoneToSession=true&characterEncoding=utf8",
  "hikari": { "connectionTimeout": 3000, "maximumPoolSize": 20 },
  "sessionInit": "SET time_zone = '+08:00'"
}
```

`characterEncoding=utf8` 也要显式写。MySQL 8 驱动默认已经是 UTF-8，但老驱动默认 latin1，升级驱动时容易翻车。

我的规矩是：跨时区业务一律 `TIMESTAMP`，本地业务日志一律 `DATETIME` 且明确写 UTC，绝不混用。

### 5.3 三层时区必须一致

应用层、连接池层、数据库层三层时区必须一致，任何一层不同都会在某个边界暴露。

排查方法是从数据库反查。先执行 `SELECT NOW(), UTC_TIMESTAMP()`，两个值的差应该正好是 8 小时。

然后对比应用打出的时间戳。差值不对，就顺着连接串往上找，先看 session 时区，再看连接池初始化语句。

| 层级 | 配置项 | 正确值 | 错误后果 |
| --- | --- | --- | --- |
| 容器 | `TZ` 与 `/etc/localtime` | Asia/Shanghai | 日志与 cron 偏移 8h |
| JVM | `-Duser.timezone` | Asia/Shanghai | `now()` 与库差 8h |
| 驱动 | `connectionTimeZone` | Asia/Shanghai | 读写时间互相错位 |
| 会话 | `SET time_zone` | `+08:00` | 连接池新旧连接不一致 |
| 服务端 | `default-time-zone` | `+08:00` | `NOW()` 返回 UTC |
| 列类型 | TIMESTAMP/DATETIME | 单一类型 | 同一张表两种语义 |

## 六、统一基础镜像的落地方案

单点修修补补治不了根。真正有效的做法是把时区和字符集当成基础设施的一部分，一次做对，所有业务继承。

这套方案我们跑了两年，新服务上线时零配置就能拿到正确的时区。

### 6.1 基础镜像分层设计

核心是把 `TZ`、`LANG`、`tzdata`、字体这四件事一次性做对，业务镜像只继承，不重复配置。

分三层：`os-base` 装 tzdata 和字体，`runtime-base` 装语言运行时并设 `LANG`，业务镜像只 `COPY` 产物和启动命令。

这样时区改动只需要重建一次 `os-base`，所有下游自动继承，不会出现"这个服务改了那个没改"的漂移。

分层还带来一个好处：字体和 tzdata 只存一份，几十个业务镜像共享同一层，磁盘占用反而比各自装一遍更小。

### 6.2 构建期与运行期断言

构建期断言要小心。`RUN test "$(date +%Z)" = "CST"` 在构建机上可能直接失败，因为构建期的时区由构建环境决定，不是由镜像里的 `/etc/localtime` 决定。

正确做法是把断言放到运行期。用 healthcheck 检查 `date +%z`，容器起来 30 秒内就能确认时区是否正确。

更完整的一版可以写成独立脚本，CI 里也能直接复用：

```bash
#!/usr/bin/env bash
set -euo pipefail
fail=0
[ "$(date +%z)" = "+0800" ] || { echo "FAIL tz=$(date +%z)"; fail=1; }
[ "$(locale charmap 2>/dev/null)" = "UTF-8" ] || { echo "FAIL charset"; fail=1; }
fc-list :lang=zh >/dev/null 2>&1 || echo "WARN 无中文字体"
exit "$fail"
```

这个脚本返回非零时容器标记为 unhealthy，K8s 会自动重启，把问题挡在流量进来之前。

注意 `locale charmap` 在 musl 下可能输出 `UTF-8` 也可能报错，所以脚本里加了 `2>/dev/null` 兜底。

### 6.3 存量服务的迁移顺序

存量迁移要按依赖顺序来：先基础镜像，再数据库连接串，最后应用配置。

每一步都要验证 `SELECT NOW()` 与 `date` 的一致性，不要一次改三层。三层同时改，出问题时根本分不清是哪一层错了。

改数据库时区之前，先确认没有依赖 `SYSTEM` 时区的定时任务。否则任务会突然提前或推迟 8 小时，在业务高峰执行。

我们当时的做法是先加监控，把应用时间戳和数据库时间戳的差值打点，观察一周确认稳定后再改，风险低很多。

## 七、六个高频坑与排查手法

前面讲的都是"应该怎么做"，这一节讲"为什么总是做不对"。下面六个坑我每个都踩过至少一次。

### 7.1 六个高频坑逐个拆解

第一个坑：Alpine 装了 tzdata 但没设 `TZ`。tzdata 只是数据，不设环境变量不会自动生效。

第二个坑：把 `/etc/localtime` 挂载到 `scratch` 或 `distroless` 镜像。这些镜像连 `date` 命令都没有，挂载毫无意义。

第三个坑：运行期改 `TZ` 期望 Java 立刻生效。JVM 在启动时缓存时区，必须重启或传 `-Duser.timezone`。

第四个坑：`default-time-zone` 写成 `Asia/Shanghai` 报错，误以为不支持，改回 `SYSTEM` 就放弃了。

第五个坑：设了 `LANG=zh_CN.UTF-8` 但没跑 `locale-gen`，glibc 静默回退到 C，没有任何警告。

第六个坑：compose 里环境变量拼错成 `tz` 小写。Docker 不校验变量名，程序读不到就用默认值。

| 坑 | 现象 | 一句话修复 |
| --- | --- | --- |
| 只装 tzdata 不设 TZ | `date` 仍为 UTC | 补 `ENV TZ=Asia/Shanghai` |
| 给 distroless 挂时区 | 无任何变化 | 改在构建期固化 |
| 运行期改 TZ 无效 | Java 时间不变 | 重启或 `-Duser.timezone` |
| 命名时区报错 | Unknown time zone | 用 `+08:00` 或导入时区表 |
| 缺 locale-gen | 中文排序错乱 | 用 `C.UTF-8` |
| 变量名大小写错 | 配置像没生效 | `docker exec env` 核对 |

### 7.2 五分钟定位流程

出问题时不要一上来就改配置，先按链路走一遍，五分钟内能定位到具体环节。

```mermaid
flowchart LR
    A["date +%z"] --> B{"+0800?"}
    B -->|否| C["检查 TZ 与 tzdata"]
    B -->|是| D["locale charmap"]
    D --> E{"UTF-8?"}
    E -->|否| F["设置 LANG=C.UTF-8"]
    E -->|是| G["SELECT NOW()"]
    G --> H{"与 date 一致?"}
    H -->|否| I["查 session 时区与驱动参数"]
    H -->|是| J["查应用时间戳来源"]
```

流程的逻辑是从外到内：先确认容器时区，再确认字符集，最后确认数据库。每一层都只问一个是非题，不会陷入猜测。

实践中最常见的收敛点是 `SELECT NOW()` 那一步。容器时区对了、字符集对了，但数据库还差 8 小时，问题一定在连接串或服务端参数上。

## 八、上线前必做的检查清单

清单的价值在于它不依赖记忆。人一旦赶进度就会跳过检查，而时区问题恰好是跳过之后一周才暴露的那种。

### 8.1 上线前检查清单

下面这份清单我们固化在发布流程里，勾完才能点上线。每一条都能用一条命令验证，不接受"应该没问题"。

- 容器内 `date +%z` 输出 `+0800`，且 `date -u` 与之相差 8 小时。
- 容器内 `locale charmap` 输出 `UTF-8`，`locale` 三个变量非空。
- `docker exec app env | grep -E '^(TZ|LANG|LC_ALL)='` 三个变量都存在。
- 数据库 `@@global.time_zone` 与 `@@session.time_zone` 一致，且 `NOW()` 与 `date` 相差不超过 1 秒。
- 连接串里 `connectionTimeZone` 或 `serverTimezone` 与实际时区匹配，拼写正确。
- 涉及图表的镜像，`fc-list :lang=zh` 返回值大于 0。
- 日志格式使用 `$time_iso8601` 而不是 `$time_local`。
- cron 与 `@Scheduled` 的表达式注释里写明"北京时间"，并做过一次实际触发验证。

第八条最容易被跳过。我的建议是上线后手动触发一次，看日志时间戳是否落在预期区间，这比读代码可靠得多。

### 8.2 出问题时的回滚路径

时区改动属于全局影响，必须准备好回滚。回滚的原则是先止血再定位，不要在现场边改边猜。

如果改的是数据库时区，最快的回滚是 `SET GLOBAL time_zone = 'SYSTEM'` 并重启连接池，让新连接回到原状态。

如果改的是镜像，直接回退到上一个 tag。基础镜像的 tag 一定要用日期或版本号，不要用 `latest`，否则回滚时无 tag 可退。

如果改的是应用配置，优先用配置中心回滚而不是重新发布。重新发布要 5 到 10 分钟，配置回滚只要 30 秒。

回滚之后要做的第一件事是核对数据。时区错误期间的写入可能已经落库，需要按时间范围筛出来修正，这一步不能省。

最后说一句我的真实体会：时区和字符集这类问题，修复成本远低于排查成本。花半天时间把基础镜像做对，能省掉未来两年的深夜电话。
