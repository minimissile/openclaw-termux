# SSH API

<cite>
**本文引用的文件**
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)
- [BootstrapManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt)
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)
- [GatewayService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt)
- [TerminalSessionService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/TerminalSessionService.kt)
- [NodeForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/NodeForegroundService.kt)
- [SetupService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SetupService.kt)
- [ArchUtils.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ArchUtils.kt)
- [AndroidManifest.xml](file://flutter_app/android/app/src/main/AndroidManifest.xml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为 OpenCLAW-Termux 的 SSH API 参考文档，聚焦于通过 Android 前台服务运行 SSHD（OpenSSH）以提供终端访问与远程管理能力。文档覆盖以下主题：
- SSH 服务的启动、停止与状态查询方法
- 端口配置、密码设置与连接管理
- SSH 服务的配置选项、安全设置与网络访问控制
- SSH 连接的完整示例（远程访问、密钥认证、会话管理）
- SSH 服务在终端访问与远程管理中的作用，以及与 Gateway/Node/Terminal 等服务的集成方式

## 项目结构
SSH API 的实现主要由以下模块组成：
- Android 前台服务：负责启动/停止/监控 SSHD 进程，并提供通知与唤醒锁
- 进程管理器：封装 proot 执行环境与命令构建，确保与宿主系统兼容
- 引导管理器：准备 rootfs、目录与配置，保证 SSHD 启动前的环境就绪
- 主活动桥接：通过 MethodChannel 暴露 SSH API 给 Flutter 层调用
- 其他相关服务：网关服务、节点服务、终端会话服务、安装设置服务等

```mermaid
graph TB
subgraph "Android 应用层"
MA["MainActivity<br/>方法通道桥接"]
GW["GatewayService<br/>网关服务"]
TS["TerminalSessionService<br/>终端会话服务"]
NS["NodeForegroundService<br/>Node 连接服务"]
SS["SetupService<br/>安装设置服务"]
end
subgraph "SSH 子系统"
SF["SshForegroundService<br/>SSH 前台服务"]
PM["ProcessManager<br/>进程管理器"]
BM["BootstrapManager<br/>引导管理器"]
AU["ArchUtils<br/>架构工具"]
end
MA --> SF
MA --> GW
MA --> TS
MA --> NS
MA --> SS
SF --> PM
SF --> BM
PM --> AU
```

图表来源
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)
- [BootstrapManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt)
- [GatewayService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt)
- [TerminalSessionService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/TerminalSessionService.kt)
- [NodeForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/NodeForegroundService.kt)
- [SetupService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SetupService.kt)
- [ArchUtils.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ArchUtils.kt)

章节来源
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)
- [BootstrapManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt)
- [GatewayService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt)
- [TerminalSessionService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/TerminalSessionService.kt)
- [NodeForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/NodeForegroundService.kt)
- [SetupService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SetupService.kt)
- [ArchUtils.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ArchUtils.kt)

## 核心组件
- SSH 前台服务：负责在前台运行 sshd，绑定到所有 IPv4 接口，生成主机密钥，处理重启与日志输出
- 进程管理器：构建 proot 命令，挂载必要的宿主/虚拟设备与存储，设置环境变量，支持安装模式与网关模式
- 引导管理器：准备 rootfs、目录结构、DNS 配置、用户与组注册、可执行权限修复等
- 主活动桥接：通过 MethodChannel 提供 startSshd、stopSshd、isSshdRunning、getSshdPort、getDeviceIps、setRootPassword 等 API
- 权限与清单：INTERNET、FOREGROUND_SERVICE、WAKE_LOCK、REQUEST_IGNORE_BATTERY_OPTIMIZATIONS 等

章节来源
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)
- [BootstrapManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt)
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)
- [AndroidManifest.xml](file://flutter_app/android/app/src/main/AndroidManifest.xml)

## 架构总览
SSH API 的工作流如下：
- Flutter 层通过 MethodChannel 调用 MainActivity 中的 SSH 方法
- MainActivity 将请求转发给 SshForegroundService
- SshForegroundService 使用 BootstrapManager 准备环境，使用 ProcessManager 启动 sshd（proot 环境）
- sshd 在前台运行，监听指定端口；服务持续监控进程并自动重启
- 用户可通过设备 IP 与端口进行 SSH 连接；支持密码或密钥认证（基于系统 root 密码与主机密钥）

```mermaid
sequenceDiagram
participant Flutter as "Flutter 层"
participant MA as "MainActivity"
participant SF as "SshForegroundService"
participant BM as "BootstrapManager"
participant PM as "ProcessManager"
Flutter->>MA : "startSshd({port})"
MA->>SF : "start(context, port)"
SF->>BM : "setupDirectories()/writeResolvConf()"
SF->>PM : "startProotProcess('/usr/sbin/sshd -D -e -p {port}')"
PM-->>SF : "返回 sshd 进程句柄"
SF-->>MA : "更新通知/状态"
MA-->>Flutter : "成功/失败"
```

图表来源
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)
- [BootstrapManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt)

## 详细组件分析

### SSH 前台服务（SshForegroundService）
职责与行为
- 启动：接收端口参数，准备通知渠道，获取唤醒锁，调用 BootstrapManager 初始化环境，生成主机密钥，配置 sshd 并以前台服务方式启动
- 停止：销毁 sshd 进程，释放唤醒锁，清理状态
- 监控：读取 sshd 错误输出，记录日志；在异常退出时按策略自动重启
- 查询：提供当前端口、设备 IP 列表、运行状态

关键实现要点
- 端口配置：默认 8022，可通过启动参数覆盖
- 绑定地址：ListenAddress 0.0.0.0，确保对所有 IPv4 接口监听
- 认证：PermitRootLogin yes，允许 root 登录（配合 proot 环境）
- DNS：写入 resolv.conf，优先使用系统 DNS，回退至公共 DNS
- 自动重启：最多重试若干次，避免因瞬时错误导致服务中断

```mermaid
classDiagram
class SshForegroundService {
+start(context, port)
+stop(context)
+getDeviceIps() String[]
+isRunning : Boolean
+currentPort : Int
}
class BootstrapManager {
+setupDirectories()
+writeResolvConf()
}
class ProcessManager {
+startProotProcess(cmd) Process
}
SshForegroundService --> BootstrapManager : "初始化环境"
SshForegroundService --> ProcessManager : "启动 sshd"
```

图表来源
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)
- [BootstrapManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt)
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)

章节来源
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)

### 进程管理器（ProcessManager）
职责与行为
- 构建 proot 命令：根据模式（安装/网关）拼装参数与环境变量
- 绑定挂载：统一映射 /dev、/proc、/sys、/storage 等路径，确保 rootfs 内部可用
- 环境隔离：使用 env -i 清理宿主环境，避免污染 guest 进程
- 执行策略：安装模式同步执行并收集输出；网关模式启动长进程并分离标准流

```mermaid
flowchart TD
Start(["构建 proot 命令"]) --> Flags["组装通用挂载与标志"]
Flags --> Mode{"选择模式"}
Mode --> |安装模式| Install["添加安装专用标志/环境"]
Mode --> |网关模式| Gateway["添加网关专用标志/环境"]
Install --> Exec["启动进程并等待完成"]
Gateway --> Spawn["启动长期进程并分离输出"]
Exec --> End(["返回结果"])
Spawn --> End
```

图表来源
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)

章节来源
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)

### 引导管理器（BootstrapManager）
职责与行为
- 目录与权限：创建 rootfs、临时目录、家目录、配置目录，修复二进制与共享库可执行位
- 用户与组：向 rootfs 注册 Android UID/GID，满足包管理器需求
- DNS 与主机名：写入 resolv.conf 与 /etc/hosts
- Node.js 与包：解压 Node.js 二进制、创建全局可执行包装脚本
- 完整性校验：检查关键文件是否存在，判断引导是否完成

章节来源
- [BootstrapManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt)

### 主活动桥接（MainActivity）
职责与行为
- 暴露 SSH API：startSshd、stopSshd、isSshdRunning、getSshdPort、getDeviceIps、setRootPassword
- 事件通道：与 GatewayService 共享日志通道，便于调试
- 其他服务：startGateway、stopGateway、isGatewayRunning、startTerminalService、startNodeService 等

章节来源
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)

### 其他相关服务
- 网关服务：运行 OpenClaw 网关（Node.js），提供后台守护与自动重启
- 终端会话服务：保持前台会话活跃
- Node 前台服务：显示 Node 连接状态
- 安装设置服务：显示环境搭建进度

章节来源
- [GatewayService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt)
- [TerminalSessionService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/TerminalSessionService.kt)
- [NodeForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/NodeForegroundService.kt)
- [SetupService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SetupService.kt)

## 依赖关系分析
- SshForegroundService 依赖 BootstrapManager 与 ProcessManager
- MainActivity 作为桥接层，依赖各服务并通过 MethodChannel 暴露 API
- AndroidManifest 声明了网络、前台服务、唤醒锁等权限

```mermaid
graph LR
MA["MainActivity"] --> SF["SshForegroundService"]
SF --> BM["BootstrapManager"]
SF --> PM["ProcessManager"]
MA --> GW["GatewayService"]
MA --> TS["TerminalSessionService"]
MA --> NS["NodeForegroundService"]
MA --> SS["SetupService"]
```

图表来源
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)
- [BootstrapManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt)
- [GatewayService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt)
- [TerminalSessionService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/TerminalSessionService.kt)
- [NodeForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/NodeForegroundService.kt)
- [SetupService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SetupService.kt)

章节来源
- [AndroidManifest.xml](file://flutter_app/android/app/src/main/AndroidManifest.xml)

## 性能考量
- 唤醒锁：SSH 与网关服务均持有 PARTIAL_WAKE_LOCK，防止 CPU 进入深度睡眠影响连接稳定性
- 自动重启：SSH 与网关服务具备指数退避的自动重启机制，提升鲁棒性
- DNS 与挂载：提前写入 resolv.conf 并在 rootfs 内同步，减少运行时解析失败
- 进程隔离：使用 env -i 清理宿主环境，避免 fork/exec 失败与性能抖动

## 故障排查指南
常见问题与定位建议
- SSH 无法启动
  - 检查端口占用：确认目标端口未被其他实例占用
  - 查看服务通知：关注 SSH 通知中的重启提示与错误信息
  - 核对 DNS：确保 resolv.conf 已正确写入
- 连接超时或拒绝
  - 确认 ListenAddress 0.0.0.0 生效，且设备 IP 可达
  - 检查防火墙/VPN 是否阻断本地回环以外的流量
- 密码登录失败
  - 使用 setRootPassword 设置 root 密码后重试
  - 确认 PermitRootLogin 已启用
- 进程异常退出
  - 查看 sshd 错误输出日志
  - 观察自动重启次数与延迟，确认是否触发保护性停止

章节来源
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)
- [GatewayService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt)

## 结论
OpenCLAW-Termux 的 SSH API 通过前台服务与 proot 环境，实现了在 Android 上稳定运行的 SSHD，支持端口配置、密码设置与连接管理。结合引导与进程管理机制，能够在不同网络环境下提供可靠的远程访问与终端管理能力。建议在生产环境中配合合适的网络安全策略与密钥认证，进一步强化访问控制。

## 附录

### SSH API 方法清单（Flutter 调用）
- startSshd({ port })：启动 SSH 服务，默认端口 8022
- stopSshd()：停止 SSH 服务
- isSshdRunning()：查询 SSH 服务运行状态
- getSshdPort()：获取当前监听端口
- getDeviceIps()：获取设备 IPv4/IPv6 地址列表
- setRootPassword({ password })：设置 root 密码

章节来源
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)

### SSH 配置与安全要点
- 端口：默认 8022，可在启动时指定
- 绑定：ListenAddress 0.0.0.0，监听所有 IPv4 接口
- 认证：PermitRootLogin yes，允许 root 登录
- 主机密钥：首次启动自动生成
- DNS：resolv.conf 优先使用系统 DNS，回退公共 DNS
- 网络访问：通过设备 IP 与端口访问；注意局域网/VPN 环境下的可达性

章节来源
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)

### 连接示例（概念流程）
- 远程访问
  - 获取设备 IP：调用 getDeviceIps
  - 使用 SSH 客户端连接：ssh root@<设备IP> -p 8022
  - 输入 root 密码或使用密钥认证
- 密钥认证
  - 在 root 用户下配置 authorized_keys（需在 rootfs 内操作）
  - 确保 sshd 配置允许公钥认证
- 会话管理
  - 通过 isSshdRunning 查询状态
  - 如需切换端口，先 stopSshd，再 startSshd({ port })

```mermaid
sequenceDiagram
participant User as "用户"
participant Flutter as "Flutter 层"
participant MA as "MainActivity"
participant SF as "SshForegroundService"
User->>Flutter : "点击启动 SSH"
Flutter->>MA : "startSshd({port : 8022})"
MA->>SF : "start(context, 8022)"
SF-->>MA : "通知运行中"
MA-->>Flutter : "返回成功"
User->>Flutter : "获取设备 IP"
Flutter->>MA : "getDeviceIps()"
MA-->>Flutter : "[IP1, IP2, ...]"
User->>User : "ssh root@IP -p 8022"
```

图表来源
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)