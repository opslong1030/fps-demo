# FPS Demo 项目部署运行文档

本文档基于对 `/Users/wll/Documents/fps-demo` 仓库的完整分析，覆盖游戏服、信息服、UE5 客户端三个部分，目标是把空白机器部署到客户端可登录、可联调的状态。

---

## 一、项目结构与组成

```
fps-demo/
├── s/                       # 服务端
│   ├── game_server/         # C++ 游戏服集群（核心，必装）
│   │   ├── common/          # 网络、加密、日志、配置等公共库
│   │   ├── proxy_server/    # 网关：客户端入口、路由、GM
│   │   ├── channel_server/  # 频道/房间管理
│   │   ├── game_server/     # 战斗房间逻辑（由 channel 拉起）
│   │   ├── matching_server/ # 匹配
│   │   ├── apex_server/     # Apex 外部桥接
│   │   ├── login_server/    # 登录（默认未启用）
│   │   ├── log_server/      # 高性能日志收集
│   │   ├── fwg_xl_server/   # XL 桥接
│   │   ├── gm_tools/        # gmconsole 控制台
│   │   ├── bin/             # 编译产物 + 配置 + 启动脚本
│   │   └── Makefile
│   └── info_server/         # Java 信息服 + 历史 Web 后台
│       ├── fcw/             # 较新 Java 信息服（Maven、Jetty）
│       ├── bj/ bj_fcw/ bj2/ # 历史 Ant Web 后台
│       ├── cubinet-login/   # Maven 多模块登录后台
│       ├── bj_proto/        # 协议定义
│       ├── mock-proxyserver/# 协议 Mock 工具
│       ├── apache-jmeter-2.6/ # 压测工具
│       └── ...
├── pro/                     # 客户端
│   └── ue/fps_test/         # Unreal Engine 5.4 FPS 客户端
│       ├── Source/          # C++ 模块
│       ├── Content/         # 资源
│       ├── Config/          # 引擎配置
│       └── fps_test.uproject
├── INSTALL_DEPLOY_USAGE.md  # 详细服务端安装文档（已有）
├── DEPLOY.md                # 本文档
└── README.md
```

**最小可联调链路**：先把 `s/game_server` 编出来跑起来 → UE 客户端连 `proxyserver:15000`。`s/info_server` 是玩家资料、商城、GM 后台的接入点，按需启用。

---

## 二、技术栈总览

| 模块 | 语言/构建 | 关键版本 | 必装中间件 |
|---|---|---|---|
| game_server | C++ / Makefile | **GCC 4.8 ~ 9** （>= 11 会因 `<ext/hash_map>` 编译失败） | 无 |
| info_server/fcw | Java / Maven | JDK 8、Maven 3.x | MySQL 5.5/5.7、Redis 2.x+ |
| info_server/bj* | Java / Ant | JDK 6/7/8、Ant 1.9+ | Tomcat 7/8、MySQL |
| UE 客户端 | C++ / UnrealBuildTool | **UE 5.4**、VS 2022（Windows）| 无 |

---

## 三、整体部署拓扑

```
┌─────────────────┐
│  UE5 客户端     │   (Windows / Mac / Linux)
└────────┬────────┘
         │ TCP/UDP 15000
         ▼
┌────────────────────────────────────────────────┐
│  proxyserver   ──────►  matchingserver         │
│  (网关入口)         (匹配)                      │
│      │                                         │
│      │ 内部 TCP 9001                           │
│      ▼                                         │
│  channelserver ──────►  gameserver (动态拉起)  │
│  (房间)             (战斗逻辑)                  │
│      │                                         │
│      └──► logserver:11111  (日志收集)          │
│      │                                         │
│      └──► apexserver:9003  (外部桥接，可选)    │
└────────────────────────────────────────────────┘
         │ HTTP/RPC
         ▼
┌────────────────────────────────────────────────┐
│  fcw (Jetty)  + MySQL + Redis                  │
│  (玩家资料、商城、GM、登录) ──── 可选          │
└────────────────────────────────────────────────┘
```

---

## 四、部署游戏服 `s/game_server`（核心，必做）

### 4.1 环境准备

游戏服只支持 **Linux 64 位**（依赖 epoll、POSIX、daemon），推荐 CentOS 7/8 或 Ubuntu 18/20/22。

```bash
# Ubuntu 22（默认 GCC 11，必须降级到 9）
sudo apt update
sudo apt install -y build-essential make git net-tools gcc-9 g++-9
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-9 100
g++ --version   # 确认 9.x

# CentOS 7 自带 GCC 4.8，直接：
sudo yum groupinstall -y "Development Tools"
sudo yum install -y git net-tools
```

> `net-tools` 提供 `ifconfig`，`fc_service` 脚本第 154 行用 `ifconfig` 列本机 IP 来判断哪些服务该在本机起，不装会跳过全部服务。

### 4.2 编译

```bash
cd /opt
git clone <仓库地址> fps-demo
cd fps-demo/s/game_server

make debug      # 调试版（带符号）
# 或 make release   # 生产版（strip 后）
```

编译产物在 `s/game_server/bin/`：

| 二进制 | 用途 |
|---|---|
| `proxyserver` | 客户端网关入口（15000） |
| `channelserver` | 频道/房间服务 |
| `gameserver` | 战斗房间逻辑（由 channelserver 拉起，无需手动启动） |
| `matchingserver` | 匹配服务（16000） |
| `apexserver` | Apex 外部桥接 |
| `logserver` | 日志收集（11111） |
| `loginserver` | 登录（脚本中默认注释） |
| `gmconsole` | GM 控制台 |

编译失败常见原因：GCC 版本 ≥ 11。切回 GCC 9 后 `make clean && make debug`。

### 4.3 修改 `bin/fc_config`

`fc_config` 是核心配置，把里面所有 `10.10.12.12` 改为本机内网 IP（用 `ip addr` 查）。`0.0.0.0` 字段保持不变（监听所有网卡）。

```bash
cd bin
cp fc_config fc_config.bak
ip addr   # 找到 eth0/ens33 的 inet 地址
sed -i 's/10\.10\.12\.12/<你的内网IP>/g' fc_config
```

关键字段示意（已替换后）：

```text
log_proxy       <内网IP>:11111
log_channel     <内网IP>:11111
log_apex        <内网IP>:11111
log_match       <内网IP>:11111

apexserver      <内网IP>:9003
infoserver      <信息服IP>:8090            # 没有 fcw 可保留或注释

proxyserver     0.0.0.0:15000 <内网IP>:9001 <内网IP>:9002
# 三段含义：客户端入口 / 内部频道入口 / GM 入口

channelserver   1 1 <内网IP>:9011 <内网IP>
channelserver   2 1 <内网IP>:9013 <内网IP>
channelserver   6 1 <内网IP>:9014 <内网IP>
channelserver  15 1 <内网IP>:9019 <内网IP>
channelserver  19 1 <内网IP>:9016 <内网IP>

matchingserver  0.0.0.0:16000
```

`fc_service` 脚本会逐条检查 IP 是否属于本机，**只启动 IP 命中的服务**。单机部署就把所有 IP 都改成同一个本机 IP；分机部署就只填本机要起的那几行。

### 4.4 创建日志目录、放行端口

```bash
cd s/game_server/bin
chmod +x *
mkdir -p log

# Ubuntu ufw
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

云服务器还要在控制台**安全组**放行同样端口（最关键的是 `15000/tcp` 和 `15000/udp`，客户端入口）。

### 4.5 启动

```bash
cd s/game_server/bin

# 1) 先起日志服（必须最先，所有服务都往它打日志）
nohup ./logserver --daemon --config ./log_server.ini &

# 2) 一键拉起业务进程（apex / match / proxy / channel）
./fc_service start
```

`fc_service` 内部对每个进程执行 `nohup ./checkProcess.sh "<完整命令>" &`，`checkProcess.sh` 是守护循环，进程挂了会自动重拉。`gameserver` 不在脚本里，由 `channelserver` 收到开房请求时动态拉起。

停止：

```bash
./fc_service stop 0          # 0 表示倒计时秒数
pkill -f "./logserver"
```

重启：`./fc_service restart 0`

### 4.6 验证

```bash
ps -ef | grep -E "logserver|proxyserver|matchingserver|channelserver|apexserver" | grep -v grep
ss -tulnp | grep -E "15000|11111|16000|9001|9002|9003|9011|9013|9014|9016|9019"

tail -f log/log.txt log/info.txt
tail -f fc_status_log.out

# 远端探测网关
nc -vz <服务器IP> 15000
```

进程齐全 + 15000 监听 + 日志没有 `error`/`bind failed` 即视为成功。

---

## 五、部署 Java 信息服 `s/info_server/fcw`（按需）

游戏服只跑能进入大厅；要登录账户、读角色、买道具、对接 GM 后台，需要 `fcw`。

### 5.1 安装依赖

```bash
sudo apt install -y openjdk-8-jdk maven mysql-server redis-server
java -version    # 1.8.x
mvn -version
```

### 5.2 建库

```bash
mysql -uroot -p < s/info_server/fcw/src/main/resources/database/fcw.sql
# 默认库名 fcw
```

### 5.3 改配置

`s/info_server/fcw/config/application.properties`：

```properties
db.sys.host=127.0.0.1:3306
db.sys.schema=fcw
db.sys.userName=root
db.sys.password=<改成你的密码>
# 同样修改 db.main / db.ah / db.gm

redis.host=127.0.0.1
redis.port=6379

port.rpc.socket=9000   # 内部 RPC
port.web.http=9080     # HTTP
port.cmd.socket=9005   # 控制端口
```

`config/runtime.properties` 默认 JVM 是 `-Xms4g -Xmx4g`，测试机内存小要调小：
```
-server -Xms512m -Xmx1024m -Xmn256m
```

### 5.4 构建并启动

```bash
cd s/info_server/fcw
mvn -DskipTests package
# 产物：target/*.tar.gz（含 bin/、lib/、config/）

# 解压后启动
tar xf target/fcw-*.tar.gz -C /opt/
cd /opt/fcw-*
java -server -Xms512m -Xmx1024m \
     -cp "config:bin/*:lib/*" \
     com.pearl.fcw.info.Bootstrap start

# 停止
java -cp "config:bin/*:lib/*" com.pearl.fcw.info.Bootstrap stop
```

### 5.5 接入游戏服

把 `s/game_server/bin/fc_config` 里 `infoserver` 改成 fcw 地址：
```
infoserver 127.0.0.1:9080    # 或 :9000，以联调时实际协议为准
```
重启 proxyserver：`./fc_service restart 0`。

### 5.6 历史 Web 后台（可选）

`bj`、`bj_fcw`、`tx_bj`、`bj2`、`cubinet-login` 是历史运营后台。`bj_fcw` 用 Ant：

```bash
cd s/info_server/bj_fcw
ant dist
cp dist/bj.war $CATALINA_BASE/webapps/
```

`cubinet-login` 是 Maven 多模块，依赖私服 jar（`com.pde.infor.base` / `com.pde.infor.common`），若构建失败需要配置私服或 `mvn install:install-file` 手动安装缺失依赖。

---

## 六、UE5 客户端 `pro/ue/fps_test`

### 6.1 环境

| 项 | 要求 |
|---|---|
| 引擎 | **Unreal Engine 5.4**（`fps_test.uproject` 中 `EngineAssociation: 5.4`） |
| OS | Windows 10/11 推荐；Mac/Linux 也可，但官方对 5.4 的 Windows 支持最稳 |
| IDE | Visual Studio 2022（含 "使用 C++ 的游戏开发" 工作负载） |
| 磁盘 | UE5.4 本体约 80 GB，项目源约 100 MB |

### 6.2 启用的关键插件

`fps_test.uproject` 启用了 27 个插件，核心包括：`GameplayAbilities`、`ModularGameplay`、`CommonUI`、`GameplayStateTree`、`StateTree`、`AnimationWarping`、`SmartObjects`。这些都是 UE 自带，不需要额外下载。

### 6.3 首次打开

1. 安装 Epic Games Launcher → 安装 Unreal Engine 5.4。
2. 右键 `pro/ue/fps_test/fps_test.uproject` → **Generate Visual Studio project files**。
3. 双击 `fps_test.sln` 在 VS 2022 中打开，配置切到 `Development Editor / Win64`，**生成**。
4. 生成完成后，双击 `fps_test.uproject` 启动编辑器。
5. 默认 Map 是 `/Game/scene/scene1`（见 `Config/DefaultEngine.ini`）。

### 6.4 客户端连接游戏服

源码模块为 `Source/fps_test/`，目前只有 `character/BasicCharacter.{cpp,h}` 和默认 `fps_test.cpp`。仓库**未包含**游戏服自定义协议（私有二进制 over TCP/UDP）的客户端实现，UE 这层只有动作角色骨架。

如果上层项目自带了网络层（通常在 Blueprint 或额外 C++ 模块里），连接地址按规则：

```
服务器 IP : 15000
```

- 同一台机器调试：`127.0.0.1:15000` 或本机内网 IP
- 局域网调试：服务器内网 IP（如 `192.168.x.x:15000`）
- 云服务器：公网 IP（先确认安全组放开 15000/tcp+udp）

### 6.5 打包发行

UE 编辑器内 `File → Package Project → Windows → Win64`，生成的可执行文件可在 `Saved/StagedBuilds/` 找到，分发给玩家时通常需要内置一个填写服务器地址的 UI（如有）。

---

## 七、最短路径：单机 30 分钟跑通

```bash
# 1. 环境
sudo apt install -y build-essential make git net-tools g++-9 gcc-9
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-9 100
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 100

# 2. 编译
cd /opt/fps-demo/s/game_server
make debug

# 3. 改 IP
cd bin
IP=$(hostname -I | awk '{print $1}')
sed -i "s/10\.10\.12\.12/$IP/g" fc_config

# 4. 起服务
chmod +x *
mkdir -p log
nohup ./logserver --daemon --config ./log_server.ini &
./fc_service start

# 5. 验证
sleep 2
ps -ef | grep -E "logserver|proxyserver|matchingserver|channelserver|apexserver" | grep -v grep
ss -tulnp | grep 15000
```

客户端填 `<服务器IP>:15000`。

---

## 八、运维操作

```bash
cd s/game_server/bin

# 一键状态
./fc_service start     # 启动/补齐
./fc_service stop 0    # 立即停（参数是广播倒计时秒数）
./fc_service restart 0

# GM 广播（向 proxyserver GM 入口发命令）
./gmconsole -p <内网IP>:9002 broadcast 0 0 "/sys" "" "服务器即将维护"

# 清日志
cd s/game_server && make cleanlog
```

`bin/checkProcess.sh` 是单进程守护：循环 `pgrep` 对应进程，挂了就重拉。`bin/fc_status_log.sh` 周期采集 CPU/内存写到 `fc_status_log.out`。

---

## 九、常见问题

| 现象 | 原因 | 解决 |
|---|---|---|
| 编译报 `ext/hash_map: No such file` | GCC ≥ 11 | 切回 GCC 9，`make clean && make debug` |
| `fc_service start` 没有任何进程 | `fc_config` 里 IP 不是本机 / 没装 `net-tools` | 改 IP、`sudo apt install net-tools` |
| 进程都在但客户端连不上 15000 | 防火墙 / 云安全组未放行 | `ufw allow 15000/tcp 15000/udp`，云控制台同放 |
| 客户端连上但卡在登录 / 进不去房间 | `infoserver` 未配 / fcw 未起 | 部署 fcw，改 `fc_config` 的 infoserver 后重启 proxy |
| fcw 启动报数据库连接失败 | 密码、库名、Redis 未启 | 检查 `application.properties`，`redis-cli ping` |
| `cubinet-login` Maven 构建失败 | 历史私服 jar 找不到 | 配置私服或 `mvn install:install-file` 手动装入 |
| UE 打开项目报 "Modules out of date" | C++ 模块未编译 | 在 VS 中 Build，或在 Epic Launcher 切引擎版本到 5.4 |

---

## 十、安全/生产建议

1. **`fc_config` 中包含数据库/Redis 密码相关配置链路**，纳入版本控制时使用模板 + 环境变量替换。
2. **`logserver` 的 11111、内部 9001/9011 不要暴露公网**，云安全组只放给同 VPC 网段。
3. **`gameserver` 由 `channelserver` 用 `fork+exec` 拉起**，频繁开房会产生大量子进程，注意 `ulimit -n` 与 `/proc/sys/kernel/pid_max`。
4. **`fc_service` 的进程守护是 shell 循环**，生产建议改为 systemd + Restart=on-failure。
5. **`bj` 系列后台**多为 Spring 2.x/3.x、iBatis、JDK 6 老技术栈，不建议直接暴露公网。

---

## 参考

- 服务端更详细的安装步骤：`./INSTALL_DEPLOY_USAGE.md`
- 游戏服模块说明：`s/game_server/README.md`、`s/game_server/DEPLOY.md`
- 游戏服一键脚本：`s/game_server/bin/fc_service`、`checkProcess.sh`
- 信息服 fcw 配置：`s/info_server/fcw/config/application.properties`
