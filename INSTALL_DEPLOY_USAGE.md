# FPS Demo 系统 0-1 安装部署与使用文档

本文档面向第一次接触本仓库的开发、测试和运维人员，目标是把系统从空白 Linux 主机部署到可启动、可联调、可排查的状态。

## 1. 系统组成

仓库主要包含两类服务：

| 模块 | 路径 | 语言/构建 | 作用 |
| --- | --- | --- | --- |
| 游戏服务集群 | `s/game_server` | C++ / Makefile | 登录、网关、匹配、频道、房间战斗、日志、GM 控制台等多进程服务 |
| 信息服/后台服务 | `s/info_server` | Java / Maven、Ant | 玩家数据、后台管理、HTTP/RPC 接口、登录相关模块、压测与 mock 工具 |

最小联调链路建议先部署 `s/game_server`。如果客户端或运营后台依赖玩家资料、道具、商城、GM 或 HTTP 接口，再接入 `s/info_server/fcw` 或历史 Web 项目。

## 2. 推荐部署拓扑

测试或演示环境可以单机部署：

```text
Client / UE 客户端
        |
        | TCP/UDP 15000
        v
proxyserver  <----> matchingserver
        |
        v
channelserver ----> gameserver 子进程
        |
        v
logserver

info_server / fcw 可选接入：
proxyserver ---- HTTP/RPC ----> fcw / bj 类 Java 服务
```

生产或多人压测时建议拆分：

| 机器 | 建议进程 |
| --- | --- |
| 网关机 | `proxyserver`、`matchingserver` |
| 游戏机 | `channelserver`、自动拉起的 `gameserver` |
| 日志机 | `logserver` |
| 数据/后台机 | MySQL、Redis、`fcw` 或 Tomcat Web 后台 |

## 3. 基础环境准备

### 3.1 操作系统

游戏服依赖 POSIX、epoll、daemon 等 Linux 能力，推荐 Linux 64 位：

- CentOS 7/8
- Ubuntu 18.04/20.04/22.04

macOS 和 Windows 只建议用于阅读源码，不建议作为游戏服部署环境。

### 3.2 C++ 构建依赖

推荐 GCC 4.8 到 GCC 9。GCC 11 及以上可能因为旧代码中的 `<ext/hash_map>` 等兼容问题编译失败。

Ubuntu/Debian：

```bash
sudo apt update
sudo apt install -y build-essential make git gcc-9 g++-9
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-9 100
gcc --version
g++ --version
```

CentOS/RHEL：

```bash
sudo yum groupinstall -y "Development Tools"
sudo yum install -y git
gcc --version
g++ --version
```

### 3.3 Java 信息服依赖

如果需要部署 `s/info_server`：

| 组件 | 建议版本 | 说明 |
| --- | --- | --- |
| JDK | 8 | `fcw` 使用 Java 8 编译配置；部分旧模块为 Java 6/7 目标 |
| Maven | 3.x | 构建 `fcw`、`bj_proto`、`mock-proxyserver`、`cubinet-login` |
| Ant | 1.9+ | 构建 `bj`、`bj_fcw`、`bj2` 等历史 Web 项目 |
| MySQL | 5.5/5.7 | SQL 脚本来自 MySQL 5.5 环境 |
| Redis | 2.x+ | 信息服默认使用 `127.0.0.1:6379` |
| Tomcat | 7/8 | 部署 Ant 生成的 WAR 包 |

Ubuntu/Debian 示例：

```bash
sudo apt install -y openjdk-8-jdk maven ant mysql-server redis-server tomcat8
java -version
mvn -version
ant -version
```

## 4. 获取代码

```bash
cd /opt
git clone <你的仓库地址> fps-demo
cd fps-demo
```

如果代码已经在本机，例如当前工作区：

```bash
cd /Users/wll/Documents/fps-demo
```

## 5. 部署游戏服务集群

### 5.1 编译

```bash
cd s/game_server

# 调试环境，带调试信息
make debug

# 生产环境，可选
# make release
```

编译完成后，二进制输出到 `s/game_server/bin`：

| 文件 | 说明 |
| --- | --- |
| `logserver` | 日志收集服务 |
| `proxyserver` | 客户端入口/网关 |
| `matchingserver` | 匹配服务 |
| `channelserver` | 频道/房间管理服务 |
| `gameserver` | 战斗房间逻辑服务，通常由 `channelserver` 拉起 |
| `apexserver` | 外部 Apex 桥接服务 |
| `loginserver` | 登录服务，当前一键脚本中默认未启用 |
| `gmconsole` | GM 命令行控制台 |

清理构建：

```bash
make clean
```

### 5.2 配置 `fc_config`

核心配置文件为：

```bash
s/game_server/bin/fc_config
```

先备份：

```bash
cd s/game_server/bin
cp fc_config fc_config.bak
```

把配置中的默认地址 `10.10.12.12` 替换为当前服务器内网 IP。内网 IP 可用以下命令查看：

```bash
ip addr
```

重点字段：

```text
# 日志服务地址
log_proxy   <内网IP>:11111
log_channel <内网IP>:11111
log_apex    <内网IP>:11111
log_login   <内网IP>:11111
log_match   <内网IP>:11111

# Apex、登录、信息服
apexserver  <内网IP>:9003
loginserver <内网IP>:9004
infoserver  <信息服IP>:8090

# 网关：客户端入口、频道服务入口、GM 入口
proxyserver 0.0.0.0:15000 <内网IP>:9001 <内网IP>:9002

# 频道服务
channelserver 1 1 <内网IP>:9011 <内网IP>
channelserver 2 1 <内网IP>:9013 <内网IP>
channelserver 6 1 <内网IP>:9014 <内网IP>
channelserver 15 1 <内网IP>:9019 <内网IP>
channelserver 19 1 <内网IP>:9016 <内网IP>

# 匹配服务
matchingserver 0.0.0.0:16000
```

说明：

- `proxyserver` 第一段 `0.0.0.0:15000` 是客户端连接入口，通常保持 `0.0.0.0`。
- 其余内部通信地址建议使用服务器内网 IP。
- `infoserver` 如果暂时没有 Java 信息服，可以先保留或注释；客户端完整功能可能需要它。

### 5.3 配置日志服务

日志服务配置文件：

```bash
s/game_server/bin/log_server.ini
```

默认监听：

```json
"put_log_port" : 11111
```

日志输出目录默认为 `s/game_server/bin/log/`。首次启动前创建目录：

```bash
mkdir -p log
```

### 5.4 开放端口

测试环境至少开放：

| 端口 | 服务 |
| --- | --- |
| `15000/tcp`、`15000/udp` | 客户端入口 `proxyserver` |
| `11111/tcp` | `logserver` |
| `16000/tcp` | `matchingserver` |
| `9001/tcp` | `proxyserver` 频道侧入口 |
| `9002/tcp` | `proxyserver` GM 入口 |
| `9003/tcp` | `apexserver` |
| `9011/9013/9014/9019/9016 tcp` | 频道服务 |

Ubuntu ufw 示例：

```bash
sudo ufw allow 15000/tcp
sudo ufw allow 15000/udp
sudo ufw allow 11111/tcp
sudo ufw allow 16000/tcp
sudo ufw allow 9001:9003/tcp
sudo ufw allow 9011/tcp
sudo ufw allow 9013/tcp
sudo ufw allow 9014/tcp
sudo ufw allow 9016/tcp
sudo ufw allow 9019/tcp
```

云服务器还需要在安全组中放行同样端口。

### 5.5 启动

进入二进制目录：

```bash
cd s/game_server/bin
chmod +x *
mkdir -p log
```

先启动日志服务：

```bash
nohup ./logserver --daemon --config ./log_server.ini &
```

再启动游戏服一键脚本：

```bash
./fc_service start
```

`fc_service` 会根据 `fc_config` 拉起并守护以下服务：

- `apexserver`
- `matchingserver`
- `proxyserver`
- 多个 `channelserver`

`gameserver` 通常由 `channelserver` 在房间创建时通过 `gameserver` 二进制自动拉起。

停止：

```bash
./fc_service stop 0
pkill -f "./logserver"
```

重启：

```bash
./fc_service restart 0
```

### 5.6 验证

查看进程：

```bash
ps -ef | grep -E "logserver|proxyserver|matchingserver|channelserver|gameserver|apexserver" | grep -v grep
```

查看端口：

```bash
ss -tulnp | grep -E "15000|11111|16000|9001|9002|9003|9011|9013|9014|9016|9019"
```

查看日志：

```bash
tail -f log/log.txt log/info.txt
tail -f fc_status_log.out
```

确认网关可访问：

```bash
nc -vz <服务器IP> 15000
```

## 6. 部署 Java 信息服 `fcw`

`fcw` 是较新的 Java 信息服，路径：

```bash
s/info_server/fcw
```

它使用内嵌 Jetty 提供 Web 服务，使用自定义 Socket RPC 提供内部接口。

### 6.1 初始化 MySQL

默认 SQL：

```bash
s/info_server/fcw/src/main/resources/database/fcw.sql
```

导入：

```bash
mysql -uroot -p < s/info_server/fcw/src/main/resources/database/fcw.sql
```

默认库名为 `fcw`。

### 6.2 修改配置

配置文件：

```bash
s/info_server/fcw/config/application.properties
```

重点项：

```properties
db.sys.host=127.0.0.1:3306
db.sys.schema=fcw
db.sys.userName=root
db.sys.password=123456

db.main.host=127.0.0.1:3306
db.main.schema=fcw
db.main.userName=root
db.main.password=123456

db.ah.host=127.0.0.1:3306
db.ah.schema=fcw
db.ah.userName=root
db.ah.password=123456

db.gm.host=127.0.0.1:3306
db.gm.schema=fcw
db.gm.userName=root
db.gm.password=123456

redis.host=127.0.0.1
redis.port=6379

port.rpc.socket=9000
port.web.http=9080
port.cmd.socket=9005
```

根据实际 MySQL、Redis 地址和密码修改。测试环境内存不足时，`runtime.properties` 中的 JVM 参数也要调小：

```properties
-server -Xms512m -Xmx1024m -Xmn256m
```

### 6.3 构建

```bash
cd s/info_server/fcw
mvn -DskipTests package
```

构建产物通常位于 `target/`，并通过 assembly 生成 `tar.gz` 分发包，包含：

- `bin/fcw-*.jar`
- `lib/*.jar`
- `config/*`

### 6.4 启动

解压分发包后进入包目录，保持目录结构中存在 `config/application.properties`。

如果没有启动脚本，可使用如下方式启动：

```bash
java \
  -server -Xms512m -Xmx1024m \
  -cp "config:bin/*:lib/*" \
  com.pearl.fcw.info.Bootstrap start
```

停止：

```bash
java \
  -cp "config:bin/*:lib/*" \
  com.pearl.fcw.info.Bootstrap stop
```

验证：

```bash
ss -tlnp | grep -E "9000|9080|9005"
curl -I http://127.0.0.1:9080/fcw/
```

将 `fcw` 接入游戏服时，把 `s/game_server/bin/fc_config` 中的 `infoserver` 改成信息服地址，例如：

```text
infoserver 127.0.0.1:9080
```

如果实际协议使用 RPC Socket，则按接口要求改为 `port.rpc.socket` 所在端口，例如 `127.0.0.1:9000`。以联调日志为准。

## 7. 部署历史 Web 后台

`s/info_server` 下有多个历史 Web 项目，如：

- `bj`
- `bj_fcw`
- `tx_bj`
- `bj2`
- `bj2_fcw_tx`
- `cubinet-login`

### 7.1 Ant Web 项目

以 `bj_fcw` 为例：

```bash
cd s/info_server/bj_fcw
ant dist
```

产物：

```bash
dist/bj.war
```

部署到 Tomcat：

```bash
cp dist/bj.war $CATALINA_BASE/webapps/bj.war
```

重点配置：

```bash
s/info_server/bj_fcw/WEB-INF/src/application.properties
```

需要按环境修改：

- `app.rootPath`
- `socket.port`
- `logSocket.host`
- `logSocket.port`
- 数据库配置，通常在 Spring、iBatis 或 XML 配置文件中
- 外部登录、支付、活动接口地址

注意：`bj_fcw/build.xml` 默认依赖 Flex Builder 3 的 `FLEX_HOME` 来编译 SWF。如果只需要后端 WAR，可参考同目录 `build_withoutflex.xml`。

### 7.2 Maven 多模块登录后台

`cubinet-login` 是 Maven 多模块项目：

```bash
cd s/info_server/cubinet-login
mvn -DskipTests package
```

该模块依赖历史内网 Maven 仓库和父 POM：

```xml
com.pde.infor.base:infor-base:0.0.3-RELEASE
com.pde.infor.common:infor-common:0.0.4-RELEASE
```

如果构建失败，需要先把这些私有依赖安装到本地 Maven 仓库，或配置可访问的私服。

### 7.3 Mock Proxy Server

协议 mock 工具：

```bash
cd s/info_server/bj_proto
mvn -DskipTests install

cd ../mock-proxyserver
mvn -DskipTests package
```

它依赖 Java 6/Netty 3/Spring 3，用于模拟代理服务和协议联调，不是正式游戏服入口。

## 8. 客户端使用

客户端连接游戏服网关：

```text
服务器地址：<公网IP或内网IP>
端口：15000
协议：按客户端实现使用 TCP/UDP
```

局域网测试：

```text
192.168.x.x:15000
```

云服务器测试：

```text
公网IP:15000
```

如果客户端登录、角色创建或背包商城功能失败，需要确认：

- `proxyserver` 已配置正确的 `infoserver`
- Java 信息服已经启动
- MySQL/Redis 可访问
- 信息服日志中没有数据库连接、接口签名、端口拒绝等错误

## 9. GM 与运维操作

### 9.1 GM 控制台

`gmconsole` 连接 `fc_config` 中 `proxyserver` 的 GM 地址，即第三个地址，默认类似：

```text
<内网IP>:9002
```

广播示例，具体命令以 `gmconsole` 帮助和服务端实现为准：

```bash
./gmconsole -p <内网IP>:9002 broadcast 0 0 "/sys" "" "服务器即将维护"
```

### 9.2 日常检查

```bash
cd s/game_server/bin
./fc_service start
ps -ef | grep -E "proxyserver|channelserver|matchingserver|apexserver|logserver" | grep -v grep
ss -tulnp | grep -E "15000|9001|9002|9003|11111"
tail -f log/log.txt
```

### 9.3 清理日志

```bash
cd s/game_server
make cleanlog
```

## 10. 常见问题

### 编译报 `<ext/hash_map>` 或旧 STL 相关错误

原因通常是 GCC 版本过新。切换到 GCC/G++ 9 或更低版本后重新编译：

```bash
export CC=gcc-9
export CXX=g++-9
cd s/game_server
make clean
make debug
```

### `fc_service start` 后没有进程

检查：

```bash
cd s/game_server/bin
chmod +x *
./apexserver --help
cat fc_config
```

常见原因：

- `fc_config` 里的 IP 不是本机地址，`fc_service` 会跳过对应服务。
- 未安装 `ifconfig`，脚本中的 IP 检测失败。可安装 `net-tools`：

```bash
sudo apt install -y net-tools
```

### 服务启动后客户端连不上

检查：

```bash
ss -tulnp | grep 15000
sudo ufw status
tail -f s/game_server/bin/log/log.txt
```

重点确认：

- `proxyserver 0.0.0.0:15000 ...` 是否保持对外监听。
- 云安全组是否开放 `15000/tcp` 和 `15000/udp`。
- 客户端连接的是公网 IP，而不是服务器内网 IP。

### Java 信息服启动失败

检查：

```bash
java -version
mysql -uroot -p -e "show databases;"
redis-cli ping
cat s/info_server/fcw/config/application.properties
```

常见原因：

- JDK 版本不兼容，建议 JDK 8。
- MySQL 密码与 `application.properties` 不一致。
- Redis 未启动。
- 工作目录不正确，程序找不到 `./config/application.properties`。

### Maven 构建失败找不到私有依赖

`cubinet-login` 等老模块依赖历史内网 Maven 私服。解决方式：

- 配置可访问的 Maven 私服。
- 将缺失 jar 用 `mvn install:install-file` 安装到本地仓库。
- 优先构建不依赖私服的 `fcw`、`bj_proto`、`mock-proxyserver` 模块。

## 11. 从 0 到 1 最短路径

如果只是要尽快跑起一套可联调游戏服：

```bash
# 1. 准备 Linux + GCC 9
sudo apt install -y build-essential make git gcc-9 g++-9 net-tools
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-9 100

# 2. 编译
cd /opt/fps-demo/s/game_server
make debug

# 3. 配置
cd bin
cp fc_config fc_config.bak
vi fc_config
# 把 10.10.12.12 改成本机内网 IP，保留 proxyserver 的 0.0.0.0:15000

# 4. 启动
mkdir -p log
nohup ./logserver --daemon --config ./log_server.ini &
./fc_service start

# 5. 验证
ps -ef | grep -E "logserver|proxyserver|matchingserver|channelserver|apexserver" | grep -v grep
ss -tulnp | grep 15000
```

客户端填写：

```text
<服务器IP>:15000
```

如果需要角色、背包、商城、GM 后台等完整链路，再部署 `s/info_server/fcw` 和对应 Web 后台。

