# Game Server 项目部署运行指南

## 项目概述

这是一个 **C++ 多进程分布式游戏服务器集群**，配套 **Unreal Engine 5.4 FPS 客户端**。服务端包含 8 个独立进程，采用自研网络协议，无外部中间件依赖。

---

## 一、运行环境要求

### 操作系统
| 项目 | 要求 |
|------|------|
| 系统 | **Linux 64位**（CentOS 7/8、Ubuntu 18/20/22） |
| Windows | ❌ 不支持（依赖 epoll、POSIX API） |
| Mac | ❌ 不支持 |

### 编译器（关键！）
| 项目 | 要求 |
|------|------|
| 编译器 | g++（GCC） |
| 推荐版本 | **GCC 4.8 ~ 9.x** |
| 危险版本 | GCC 11+（`<ext/hash_map>` 已被移除，编译报错） |

### 系统依赖（Linux 自带，无需安装）
- `libpthread` — 多线程
- `libdl` — 动态库加载

### 构建工具
```bash
sudo apt install build-essential make    # Ubuntu/Debian
sudo yum groupinstall "Development Tools" # CentOS/RHEL
```

---

## 二、难度评估

| 环节 | 难度 | 说明 |
|------|------|------|
| 环境准备 | ⭐⭐ 中等 | GCC 版本是最大坑，新系统默认 GCC 11+ 会编译失败 |
| 代码编译 | ⭐⭐ 中等 | Makefile 成熟，但 GCC 9 以下才稳 |
| 配置文件 | ⭐⭐ 中等 | IP 端口写死在配置文件，需要按实际环境修改 |
| 服务启动 | ⭐⭐ 中等 | 有启动顺序依赖，顺序错了会连不上 |
| 客户端联调 | ⭐⭐⭐ 较难 | 需要 UE5 客户端 + 公网/内网穿透 |
| **总体难度** | **⭐⭐⭐ 中等偏上** | 不是一键开箱即用，需要懂 Linux + 网络配置 |

**适合人群**：有 Linux 基础、会写/读 C++、了解 TCP/UDP 网络概念

---

## 三、详细部署步骤

### 步骤 1：准备 Linux 环境

#### Ubuntu/Debian 推荐
```bash
# 1. 更新系统
sudo apt update

# 2. 安装编译工具
sudo apt install -y build-essential make g++ git

# 3. 【关键】安装兼容版 GCC（Ubuntu 22+ 默认 GCC 11，必须降级）
sudo apt install -y g++-9 gcc-9
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-9 100
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 100

# 4. 验证版本
g++ --version   # 应显示 9.x
make --version  # GNU Make 4.x
```

#### CentOS 7/8 推荐
```bash
# CentOS 7 默认 GCC 4.8，可以直接编译！
sudo yum groupinstall -y "Development Tools"
sudo yum install -y git

# CentOS 8/Stream 需要装 gcc-toolset-9
sudo yum install -y gcc-toolset-9-gcc gcc-toolset-9-gcc-c++
scl enable gcc-toolset-9 bash
```

---

### 步骤 2：下载代码

```bash
cd /opt  # 或你的项目目录
git clone --depth 1 https://github.com/724789975/test_g.git
cd test_g/s/game_server
```

---

### 步骤 3：编译全部服务

```bash
# Debug 模式（带调试符号，方便排错）
make debug

# 或 Release 模式（优化 + 去符号，生产用）
# make release
```

编译后会生成到 `bin/` 目录：
```
bin/
├── apexserver       # Apex 外部服务代理
├── channelserver    # 频道/房间服务器
├── gameserver       # 游戏逻辑服务器
├── gmconsole        # GM 运营后台
├── loginserver      # 登录认证服务器
├── logserver        # 日志收集服务器
├── proxyserver      # 代理网关（客户端连的入口）
└── matchingserver   # 玩家匹配服务器
```

> 编译时间：普通云服务器约 2-5 分钟

---

### 步骤 4：修改配置文件（重要！）

项目用配置文件写死 IP 和端口，**必须按你的服务器实际 IP 修改**。

#### 4.1 修改 `bin/fc_config`

```bash
cd bin
cp fc_config fc_config.bak   # 备份原始配置
nano fc_config
```

需要改的地方（把 `10.10.12.12` 换成你的服务器 **内网 IP**，`0.0.0.0` 保持）：

```ini
# log_server 地址（所有服务往这打日志）
log_proxy 你的内网IP:11111
log_channel 你的内网IP:11111
log_apex 你的内网IP:11111
log_login 你的内网IP:11111
log_match 你的内网IP:11111

# 各个服务端地址
apexserver 你的内网IP:9003
loginserver 你的内网IP:9004

# info_server 地址（如果有）
infoserver 你的内网IP:8090

# proxyserver 监听地址
# 格式: 客户端监听IP:端口  内部通信IP:端口  频道通信IP:端口
proxyserver 0.0.0.0:15000 你的内网IP:9001 你的内网IP:9002

# channelserver 地址
# 格式: 频道ID 实例ID 监听地址 绑定IP
channelserver 1 1 你的内网IP:9011 你的内网IP
channelserver 2 1 你的内网IP:9013 你的内网IP
channelserver 6 1 你的内网IP:9014 你的内网IP
channelserver 15 1 你的内网IP:9019 你的内网IP
channelserver 19 1 你的内网IP:9016 你的内网IP

# matchingserver 地址
matchingserver 0.0.0.0:16000
```

> `0.0.0.0` 表示监听所有网卡（让外网/客户端能连）
> `你的内网IP` 用 `ifconfig` 或 `ip addr` 看，一般是 `192.168.x.x` 或 `10.x.x.x`

#### 4.2 检查其他配置文件

```bash
# 确保这些文件存在（在 bin/ 目录）
ls *.cfg *.ini
# 应有: proxy.cfg channel.cfg match.cfg apex.cfg log_server.ini
```

如有缺失，从源码里复制模板。

---

### 步骤 5：开放防火墙端口

```bash
# Ubuntu/Debian (ufw)
sudo ufw allow 11111/tcp    # log_server
sudo ufw allow 9003/tcp     # apexserver
sudo ufw allow 9004/tcp     # loginserver
sudo ufw allow 15000/tcp    # proxyserver（客户端连的端口！）
sudo ufw allow 15000/udp    # proxyserver UDP
sudo ufw allow 16000/tcp    # matchingserver
sudo ufw allow 9011/tcp     # channelserver
sudo ufw allow 9013/tcp     # channelserver
sudo ufw allow 9014/tcp     # channelserver
sudo ufw allow 9019/tcp     # channelserver
sudo ufw allow 9016/tcp     # channelserver
sudo ufw allow 8080/tcp     # infoserver（如有）

# 或者干脆先关闭防火墙调试（仅内网！）
sudo ufw disable
```

> ⚠️ **15000 端口是客户端入口，必须开放！**

---

### 步骤 6：按顺序启动服务

**启动顺序很重要！** 先起基础设施，再起业务服务：

```bash
cd bin

# 1. 日志服务（其他服务都依赖它打日志）
./logserver --config log_server.ini &

# 2. 登录服务
./loginserver --config login.cfg &

# 3. 代理网关（核心入口，客户端连的就是它）
./proxyserver --config proxy.cfg &

# 4. 匹配服务
./matchingserver --config match.cfg &

# 5. 频道服务（可以起多个，对应不同频道ID）
./channelserver --config channel.cfg 1 1 &

# 6. 游戏逻辑服务（参数: server_id channel_id room_id socket）
./gameserver --config game.cfg 1 1 1 /tmp/game.sock &

# 7. Apex 外部桥接（可选）
./apexserver --config apex.cfg &
```

> 每个命令后面的 `&` 表示后台运行

---

### 步骤 7：验证服务是否启动

```bash
# 查看进程
ps aux | grep -E "logserver|loginserver|proxyserver|matchingserver|channelserver|gameserver|apexserver"

# 查看端口监听
ss -tlnp | grep -E "15000|11111|9003|9004|16000|9011"

# 看日志排错
tail -f bin/*.log bin/*.out
```

---

## 四、客户端连接

### 4.1 服务端网络拓扑

```
玩家PC (UE5客户端)
    │
    ▼
公网IP:15000 ──→ proxyserver (网关)
                      │
              ┌───────┼───────┐
              ▼       ▼       ▼
         login   matching  channel
         server   server    server
                          │
                          ▼
                      gameserver
```

### 4.2 客户端配置

UE5 客户端需要配置连接的服务器地址：

```
服务器地址: 你的公网IP:15000
或
服务器地址: 你的内网IP:15000（同一局域网）
```

> 如果是云服务器，客户端连 **公网 IP**；如果是本地虚拟机/WSL，客户端和服务端在同一网段，连 **内网 IP**

---

## 五、常见问题排错

### 问题 1：编译报错 `ext/hash_map: No such file or directory`

**原因**：GCC 版本太新（11+），`ext/hash_map` 已被移除

**解决**：
```bash
# 安装 GCC 9
sudo apt install g++-9
export CC=gcc-9 CXX=g++-9

# 重新编译
make clean && make debug
```

---

### 问题 2：服务启动后闪退/报错

**排查步骤**：
```bash
# 1. 看日志
cat bin/*.log | grep -i "error\|fail\|cannot"

# 2. 检查配置文件 IP 是否正确
cat bin/fc_config | grep "10.10.12.12"
# 如果还有默认IP没改，改掉！

# 3. 检查端口是否被占用
ss -tlnp | grep 15000

# 4. 检查权限
chmod +x bin/*
```

---

### 问题 3：客户端连不上服务器

**排查清单**：
- [ ] 云服务器安全组/防火墙是否开放了 15000 端口？
- [ ] `fc_config` 里 `proxyserver` 第一个 IP 是 `0.0.0.0` 吗？（必须）
- [ ] 客户端填的是公网 IP 吗？
- [ ] 服务端进程都启动了吗？`ps aux | grep proxyserver`

---

### 问题 4：服务间互相连不上

**原因**：`fc_config` 里的内网 IP 填错了，或者服务启动顺序不对

**解决**：
```bash
# 确保所有服务读取的是同一个 fc_config
# 确保先起 logserver，再起 loginserver，最后起 proxyserver
# 检查内网 IP：
ip addr show
# 把 eth0 或 ens33 的 inet 地址填进 fc_config
```

---

## 六、生产环境建议

### 单机部署（测试/演示）
```
1台云服务器：2核4G5Mbps
- 所有8个进程跑在一台机器上
- 支持 10-50 人联机
- 约 100元/月
```

### 小规模部署（100-500人）
```
机器1（网关层）：2核4G，跑 proxy + login + match
机器2（游戏层）：4核8G，跑 channel + game × 多实例
机器3（日志层）：1核2G，跑 logserver
```

### 运维脚本

```bash
# 一键检查所有进程
#!/bin/bash
for svc in logserver loginserver proxyserver matchingserver channelserver gameserver apexserver; do
  pid=$(pgrep $svc)
  if [ -z "$pid" ]; then
    echo "❌ $svc 未启动"
  else
    echo "✅ $svc 运行中 (PID: $pid)"
  fi
done
```

---

## 七、总结

| 阶段 | 耗时 | 难度 |
|------|------|------|
| 环境准备 + 装 GCC | 15 分钟 | ⭐⭐ |
| 下载 + 编译 | 5-10 分钟 | ⭐ |
| 修改配置 | 20-30 分钟 | ⭐⭐⭐ |
| 启动服务 + 调试 | 30-60 分钟 | ⭐⭐⭐ |
| 客户端联调 | 不确定 | ⭐⭐⭐⭐ |
| **总计** | **约 2-3 小时** | **中等偏上** |

**最大难点**：
1. GCC 版本兼容性（必须 9.x 以下）
2. 配置文件 IP 端口写死，容易配错
3. 8个进程有启动依赖，顺序错了连不上

**适合场景**：
- ✅ 毕业设计演示
- ✅ 学习游戏服务器架构
- ✅ 小规模联机测试（10-50人）
- ❌ 大规模商业运营（无数据库、无持久化、配置写死）

---

需要我帮你写个 **一键启动脚本** 或 **Docker 部署方案** 吗？🫡
