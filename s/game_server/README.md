# Game Server

一个基于 C++ 的多进程分布式游戏服务器集群。

## 项目概述

本项目是一个模块化的游戏服务器架构，采用多进程设计，各服务通过内部网络通信协同工作，支持登录认证、玩家匹配、游戏房间、实时战斗等核心功能。

## 技术栈

- **语言**: C++
- **构建工具**: Makefile
- **版本**: 1.0.7
- **架构**: 多进程分布式服务器

## 目录结构

```
game_server/
├── common/              # 公共基础库
│   ├── 网络通信 (TCP/UDP)
│   ├── 加密算法 (AES/DES/DH Key)
│   ├── 压缩/编码
│   ├── 日志系统
│   ├── 配置文件解析
│   ├── 角色/等级数据定义
│   └── HTTP 连接支持
│
├── login_server/        # 登录服务器
│   └── 处理用户认证与登录
│
├── proxy_server/        # 代理/网关服务器 (核心入口)
│   ├── 客户端连接管理
│   ├── 战斗组管理
│   ├── 频道管理
│   ├── 匹配协调
│   ├── GM 命令处理
│   ├── 聊天系统
│   └── 状态监控
│
├── game_server/         # 游戏逻辑服务器
│   ├── 游戏主逻辑
│   ├── 客户端会话
│   ├── 技能系统
│   ├── 拾取系统
│   └── 房间配置
│
├── channel_server/      # 频道/房间服务器
│   ├── 频道管理
│   ├── 房间管理
│   ├── 游戏逻辑转发
│   └── 代理连接
│
├── matching_server/     # 匹配服务器
│   ├── 玩家匹配逻辑
│   ├── 匹配树算法
│   └── 代理连接
│
├── apex_server/         # Apex 服务代理
│   ├── Apex 请求池
│   └── 外部服务桥接
│
├── log_server/          # 日志服务器
│   ├── 高性能事件驱动网络 (ev.cc)
│   ├── 日志收集与存储
│   ├── JSON 序列化
│   └── 文件归档
│
├── fwg_xl_server/       # XL 桥接服务器
│   ├── XL 连接管理
│   ├── JSON 处理
│   └── 服务发现
│
├── gm_tools/            # GM 管理工具
│   └── gmconsole - 运营控制台
│
├── test/                # 测试代码
│   ├── apex_server_test/
│   └── apex_client_test/
│
├── bin/                 # 运维脚本
│   ├── 进程检查
│   └── 日志状态监控
│
├── server_project/      # IDE 项目文件
├── Makefile             # 根构建文件
└── version              # 版本脚本
```

## 服务架构

```
                    ┌─────────────┐
                    │   Client    │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │ proxy_server │  ← 网关入口
                    │  (网关/路由)  │
                    └──────┬──────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   ┌────▼────┐      ┌──────▼──────┐    ┌─────▼─────┐
   │ login   │      │  channel    │    │ matching  │
   │ _server │      │  _server    │    │ _server   │
   └─────────┘      └──────┬──────┘    └───────────┘
                            │
                     ┌──────▼──────┐
                     │ game_server │  ← 游戏逻辑
                     │ (房间逻辑)   │
                     └─────────────┘
```

## 核心模块说明

### common/ - 公共库
提供所有服务器共享的基础设施：
- **网络层**: `tcpconnection`, `udpconnection`, `tcplistener`, `udplistener`
- **流处理**: `networkstream` - 网络字节流管理
- **加密**: `aes`, `des`, `dhkey` - 通信加密
- **压缩**: `compress` - 数据压缩传输
- **HTTP**: `httpconnection` - HTTP 请求支持
- **配置**: `inifile` - INI 配置文件解析
- **日志**: `log`, `debuglog` - 分级日志
- **数据定义**: `characterinfo`, `levelinfo` - 角色/等级数据结构

### proxy_server/ - 代理网关
整个集群的核心入口，职责包括：
- 接收并管理所有客户端连接 (`client.cpp` ~100KB)
- 维护战斗组状态 (`battlegroup.cpp`)
- 管理频道生命周期 (`channel.cpp`)
- 协调匹配请求 (`matching.cpp`)
- 处理 GM 后台命令 (`gm.cpp`)
- 提供服务器状态查询 (`status.cpp`)
- 对接外部 XL 服务 (`xlconnection.cpp`)
- 对接 Apex 服务 (`apexconnection.cpp`)

### game_server/ - 游戏逻辑
实际执行游戏玩法的进程：
- `game.cpp` (~142KB) - 游戏主逻辑循环
- `client.cpp` (~298KB) - 玩家会话与状态同步
- `Skill.cpp` / `Skill_imp.cpp` - 技能系统
- `pickup.cpp` - 拾取/掉落系统
- `serverconfig.cpp` - 房间/服务器配置

### channel_server/ - 频道服务
管理游戏大厅与房间：
- `room.cpp` (~39KB) - 房间生命周期与状态
- `channelserver.cpp` - 频道主服务
- 与 proxy_server 和 game_server 双向通信

### matching_server/ - 匹配服务
玩家匹配算法服务：
- `matchingserver.cpp` - 匹配主逻辑
- `matchingtree.h` - 匹配树数据结构

### log_server/ - 日志服务
独立的高性能日志收集服务：
- 基于事件驱动的异步网络 (`ev.cc` ~88KB)
- JSON 格式日志处理
- 批量写入与文件归档

## 构建说明

### 编译全部服务 (Release)
```bash
make release
```

### 编译全部服务 (Debug)
```bash
make debug
```

### 编译单个服务
```bash
cd login_server && make
```

### 清理
```bash
make clean
```

### 生成的二进制文件
编译后会输出到 `bin/` 目录：
- `apexserver` - Apex 服务代理
- `channelserver` - 频道服务器
- `gameserver` - 游戏逻辑服务器
- `gmconsole` - GM 控制台
- `loginserver` - 登录服务器
- `logserver` - 日志服务器
- `proxyserver` - 代理网关
- `matchingserver` - 匹配服务器

## 运行方式

### 登录服务器
```bash
./loginserver --debug 1 --config login.ini
```

### 代理网关
```bash
./proxyserver --debug 1 --config proxy.ini --client-listen 0.0.0.0:8080
```

### 游戏服务器
```bash
./gameserver --debug 1 --config game.ini <server_id> <channel_id> <room_id> <channel_socket>
```

## 关键特性

- **多进程隔离**: 各服务独立进程，单点故障不影响全局
- **自定义网络协议**: 基于 TCP/UDP 的私有二进制协议
- **加密传输**: 支持 AES/DES 通信加密
- **数据压缩**: 网络流量压缩优化
- **INI 配置**: 各服务独立配置文件
- **GM 后台**: 内置运营命令接口
- **版本追踪**: 支持 SVN 版本号自动注入

## 文件统计

| 模块 | 文件数 | 主要语言 |
|------|--------|----------|
| common | 55 | C++ |
| proxy_server | 30 | C++ |
| log_server | 48 | C++ |
| game_server | 21 | C++ |
| fwg_xl_server | 28 | C++ |
| channel_server | 15 | C++ |
| apex_server | 13 | C++ |
| matching_server | 11 | C++ |
| login_server | 9 | C++ |
| gm_tools | 3 | C++ |
| test | 23 | C++ |

**总计**: 约 230+ 个源文件，以 `.cpp`/`.h` 为主
