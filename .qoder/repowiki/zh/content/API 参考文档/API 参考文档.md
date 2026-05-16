# API 参考文档

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [package.json](file://package.json)
- [lib/index.js](file://lib/index.js)
- [lib/installer.js](file://lib/installer.js)
- [lib/bionic-bypass.js](file://lib/bionic-bypass.js)
- [flutter_app/lib/main.dart](file://flutter_app/lib/main.dart)
- [flutter_app/lib/constants.dart](file://flutter_app/lib/constants.dart)
- [flutter_app/lib/models/node_frame.dart](file://flutter_app/lib/models/node_frame.dart)
- [flutter_app/lib/models/node_state.dart](file://flutter_app/lib/models/node_state.dart)
- [flutter_app/lib/services/node_service.dart](file://flutter_app/lib/services/node_service.dart)
- [flutter_app/lib/services/node_ws_service.dart](file://flutter_app/lib/services/node_ws_service.dart)
- [flutter_app/lib/services/native_bridge.dart](file://flutter_app/lib/services/native_bridge.dart)
- [flutter_app/lib/services/ssh_service.dart](file://flutter_app/lib/services/ssh_service.dart)
- [flutter_app/lib/providers/node_provider.dart](file://flutter_app/lib/providers/node_provider.dart)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性](#性能与可靠性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：版本兼容性与迁移建议](#附录版本兼容性与迁移建议)

## 简介
本参考文档面向 OpenCLAW-Termux 的集成与二次开发，系统化梳理以下三类 API 接口规范：
- 方法通道 API（Flutter 原生桥接）：用于与 Kotlin 原生服务通信，控制网关生命周期、节点服务、终端服务、SSH 服务等。
- WebSocket API（Node 协议 v3）：用于 Flutter 应用与 OpenClaw 网关之间的实时双向通信，包括握手、配对、能力声明、命令调用与事件分发。
- SSH API：通过原生桥接启动/停止 sshd、设置 root 密码、查询设备 IP 与端口，实现远程访问。

同时提供参数类型、返回值格式、错误处理、示例与集成指南，并给出版本兼容性与迁移建议。

## 项目结构
仓库采用“多语言混合”结构：
- Node.js 包含 CLI 入口与安装器逻辑，负责在 Termux 环境中安装 proot、Ubuntu、Node.js 与 OpenClaw，并提供 openclawx 命令。
- Flutter 应用负责 UI、状态管理、原生桥接、WebSocket 连接、节点能力注册与 SSH 管理。
- Kotlin 原生服务由 Flutter MethodChannel/EventChannel 驱动，执行实际的系统级操作（如启动网关、节点、SSH、读写 rootfs 文件等）。

```mermaid
graph TB
subgraph "Flutter 应用"
UI["界面与屏幕"]
Prov["NodeProvider<br/>状态与权限"]
NSvc["NodeService<br/>握手/配对/调用"]
Ws["NodeWsService<br/>WS 连接/心跳/重连"]
NB["NativeBridge<br/>方法/事件通道"]
SSH["SshService<br/>sshd 管理"]
end
subgraph "原生层(Kotlin)"
GW["GatewayService"]
NS["NodeForegroundService"]
TS["TerminalSessionService"]
SS["SshForegroundService"]
end
subgraph "OpenClaw 网关"
OC["OpenClaw Gateway<br/>Node WS: v3"]
end
UI --> Prov
Prov --> NSvc
NSvc --> Ws
NSvc --> NB
Ws --> OC
NB --> GW
NB --> NS
NB --> TS
NB --> SS
SSH --> NB
```

图示来源
- [flutter_app/lib/providers/node_provider.dart:1-332](file://flutter_app/lib/providers/node_provider.dart#L1-L332)
- [flutter_app/lib/services/node_service.dart:1-490](file://flutter_app/lib/services/node_service.dart#L1-L490)
- [flutter_app/lib/services/node_ws_service.dart:1-169](file://flutter_app/lib/services/node_ws_service.dart#L1-L169)
- [flutter_app/lib/services/native_bridge.dart:1-196](file://flutter_app/lib/services/native_bridge.dart#L1-L196)
- [flutter_app/lib/services/ssh_service.dart:1-65](file://flutter_app/lib/services/ssh_service.dart#L1-L65)

章节来源
- [README.md: 193-226:193-226](file://README.md#L193-L226)
- [README.md: 228-287:228-287](file://README.md#L228-L287)
- [flutter_app/lib/main.dart: 1-8:1-8](file://flutter_app/lib/main.dart#L1-L8)

## 核心组件
- 方法通道 API（NativeBridge）
  - 职责：封装所有 MethodChannel/EventChannel 调用，统一原生服务交互入口。
  - 关键能力：启动/停止网关、启动/停止节点服务、启动/停止终端服务、读写 rootfs 文件、请求电池优化、请求屏幕捕获、启动/停止 sshd、设置 root 密码、获取设备 IP、前台唤醒等。
- WebSocket API（Node 协议 v3）
  - 职责：与 OpenClaw 网关建立 WebSocket 连接，完成挑战-握手、配对、能力声明、命令调用与事件处理。
  - 数据模型：NodeFrame（req/res/event），支持 JSON 编解码与字段校验。
- SSH API
  - 职责：通过原生桥接控制 sshd 生命周期与配置，提供 root 密码设置、IP 查询、端口查询等。

章节来源
- [flutter_app/lib/services/native_bridge.dart: 1-L196:1-196](file://flutter_app/lib/services/native_bridge.dart#L1-L196)
- [flutter_app/lib/models/node_frame.dart: 1-L99:1-99](file://flutter_app/lib/models/node_frame.dart#L1-L99)
- [flutter_app/lib/services/node_service.dart: 1-L490:1-490](file://flutter_app/lib/services/node_service.dart#L1-L490)
- [flutter_app/lib/services/node_ws_service.dart: 1-L169:1-169](file://flutter_app/lib/services/node_ws_service.dart#L1-L169)
- [flutter_app/lib/services/ssh_service.dart: 1-L65:1-65](file://flutter_app/lib/services/ssh_service.dart#L1-L65)

## 架构总览
下图展示从 Flutter 到原生再到网关的完整调用链路与交互时序。

```mermaid
sequenceDiagram
participant UI as "Flutter UI"
participant Prov as "NodeProvider"
participant NS as "NodeService"
participant WS as "NodeWsService"
participant NB as "NativeBridge"
participant GW as "GatewayService(Kotlin)"
participant OC as "OpenClaw Gateway"
UI->>Prov : 启用节点/连接
Prov->>NB : startNodeService()
NB-->>GW : 启动节点前台服务
Prov->>NS : connect(host,port)
NS->>WS : connect(host,port)
WS->>OC : 建立 WS 连接
OC-->>WS : 发送 "connect.challenge" (含 nonce)
WS-->>NS : 事件帧
NS->>NS : 读取网关令牌/设备令牌
NS->>NS : 构建签名负载
NS->>WS : 发送 "connect"(含 caps/commands/签名)
WS-->>NS : 返回 "res"(ok 或 error)
NS-->>Prov : 更新状态(paired/disconnected/error)
Prov-->>UI : 状态变更通知
```

图示来源
- [flutter_app/lib/providers/node_provider.dart: 177-L221:177-221](file://flutter_app/lib/providers/node_provider.dart#L177-L221)
- [flutter_app/lib/services/node_service.dart: 62-L90:62-90](file://flutter_app/lib/services/node_service.dart#L62-L90)
- [flutter_app/lib/services/node_service.dart: 182-L275:182-275](file://flutter_app/lib/services/node_service.dart#L182-L275)
- [flutter_app/lib/services/node_ws_service.dart: 31-L76:31-76](file://flutter_app/lib/services/node_ws_service.dart#L31-L76)
- [flutter_app/lib/services/native_bridge.dart: 89-L99:89-99](file://flutter_app/lib/services/native_bridge.dart#L89-L99)

## 详细组件分析

### 方法通道 API（NativeBridge）
- 设计要点
  - 统一 MethodChannel/EventChannel 封装，避免在业务层直接处理平台通道细节。
  - 所有调用均返回 Promise/Future，异常通过上层捕获与提示。
  - 事件通道用于网关日志流式推送。
- 关键接口与语义
  - 网关与服务
    - startGateway()/stopGateway()/isGatewayRunning()
    - startNodeService()/stopNodeService()/isNodeServiceRunning()
    - startTerminalService()/stopTerminalService()/isTerminalServiceRunning()
  - 系统与环境
    - getProotPath()/getArch()/getFilesDir()/getNativeLibDir()
    - isBootstrapComplete()/getBootstrapStatus()
    - setupDirs()/installBionicBypass()/writeResolv()
    - extractRootfs()/extractDebPackages()/extractNodeTarball()
    - createBinWrappers(packageName)
  - 通知与权限
    - updateNodeNotification(text)
    - requestBatteryOptimization()/isBatteryOptimized()
    - showUrlNotification(url,title)
  - 屏幕捕获
    - requestScreenCapture(durationMs)/stopScreenCapture()
  - 存储与文件
    - requestStoragePermission()/hasStoragePermission()/getExternalStoragePath()
    - readRootfsFile(path)/writeRootfsFile(path,content)
  - SSH
    - startSshd(port)/stopSshd()/isSshdRunning()
    - getSshdPort()/getDeviceIps()/setRootPassword(password)
  - 辅助
    - runInProot(command,timeout)/getBatteryStatus()/bringToForeground()

- 参数与返回
  - 多数方法无参数或仅携带简单键值对；返回布尔值或字符串/数组。
  - 事件通道返回字符串日志行。
  - 异常通过上层捕获，建议在调用处进行 try/catch 并降级处理。

- 错误处理与重试
  - 对于可恢复的后台任务（如节点服务），建议在 UI 层监听状态并自动重试。
  - 对于网络相关调用，建议增加超时与重试策略。

章节来源
- [flutter_app/lib/services/native_bridge.dart: 1-L196:1-196](file://flutter_app/lib/services/native_bridge.dart#L1-L196)

### WebSocket API（Node 协议 v3）
- 协议与地址
  - 默认主机与端口：127.0.0.1:18789（可通过偏好设置覆盖）。
  - 使用 ws:// 协议，内置心跳与指数退避重连。
- 数据模型（NodeFrame）
  - 字段：type/id/method/params/ok/payload/error/event
  - 类型：req（请求）、res（响应）、event（事件）
  - 工厂方法：request()/response()/event()，支持 JSON 编解码。
- 握手与配对流程
  - 连接后网关发送 "connect.challenge"（含 nonce）。
  - 客户端读取网关令牌或设备令牌，构建签名负载，发送 "connect" 请求。
  - 若返回错误且为 TOKEN_INVALID/NOT_PAIRED/DEVICE_NOT_PAIRED，则触发配对请求。
  - 配对成功后网关下发设备令牌，随后进入已配对状态。
- 能力声明与命令调用
  - 客户端在配对成功后发送 "node.capabilities"（包含 capabilities/commands/caps）。
  - 网关通过 "node.invoke.request" 下发命令，客户端按命令前缀路由到对应处理器，返回 "node.invoke.result"。
  - 某些命令（camera/screen/sensor/flash/location）在应用后台时会尝试唤醒前台以满足权限要求。
- 心跳与重连
  - 每 30 秒发送一次 ping；若超过 90 秒无活动则判定连接过期，触发重连。
  - 重连采用指数退避，上限固定，成功鉴权后重置退避。

```mermaid
sequenceDiagram
participant C as "NodeService"
participant WS as "NodeWsService"
participant G as "OpenClaw Gateway"
C->>WS : connect(host,port)
WS->>G : 建立 WS 连接
G-->>WS : "event(connect.challenge){nonce}"
WS-->>C : 事件帧
C->>C : 读取令牌/构建签名
C->>WS : "req(connect){caps/commands/auth/signature}"
WS-->>C : "res(ok/error){auth/deviceToken}"
alt 成功
C->>WS : "event(node.capabilities){capabilities/commands/caps}"
G-->>WS : "event(node.invoke.request){id,nodeId,command,paramsJSON,timeoutMs}"
WS-->>C : 事件帧
C->>C : 路由到能力处理器
C->>WS : "req(node.invoke.result){id,nodeId,ok,payloadJSON/error}"
else 失败且需配对
C->>WS : "req(node.pair.request){deviceId}"
WS-->>C : "res(code/token/deviceToken)"
C->>C : 保存设备令牌/重新连接
end
```

图示来源
- [flutter_app/lib/services/node_service.dart: 110-L133:110-133](file://flutter_app/lib/services/node_service.dart#L110-L133)
- [flutter_app/lib/services/node_service.dart: 182-L275:182-275](file://flutter_app/lib/services/node_service.dart#L182-L275)
- [flutter_app/lib/services/node_service.dart: 291-L299:291-299](file://flutter_app/lib/services/node_service.dart#L291-L299)
- [flutter_app/lib/services/node_service.dart: 369-L461:369-461](file://flutter_app/lib/services/node_service.dart#L369-L461)
- [flutter_app/lib/services/node_ws_service.dart: 78-L89:78-89](file://flutter_app/lib/services/node_ws_service.dart#L78-L89)
- [flutter_app/lib/services/node_ws_service.dart: 110-L124:110-124](file://flutter_app/lib/services/node_ws_service.dart#L110-L124)

```mermaid
classDiagram
class NodeFrame {
+String type
+String id
+String method
+Map~String,dynamic~ params
+bool ok
+Map~String,dynamic~ payload
+Map~String,dynamic~ error
+String event
+toJson() Map
+encode() String
+fromJson(json) NodeFrame
+decode(raw) NodeFrame
+isRequest bool
+isResponse bool
+isEvent bool
+isError bool
+isOk bool
}
```

图示来源
- [flutter_app/lib/models/node_frame.dart: 1-L99:1-99](file://flutter_app/lib/models/node_frame.dart#L1-L99)

章节来源
- [flutter_app/lib/models/node_frame.dart: 1-L99:1-99](file://flutter_app/lib/models/node_frame.dart#L1-L99)
- [flutter_app/lib/services/node_service.dart: 1-L490:1-490](file://flutter_app/lib/services/node_service.dart#L1-L490)
- [flutter_app/lib/services/node_ws_service.dart: 1-L169:1-169](file://flutter_app/lib/services/node_ws_service.dart#L1-L169)
- [flutter_app/lib/constants.dart: 24-L26:24-26](file://flutter_app/lib/constants.dart#L24-L26)

### SSH API
- 能力概览
  - 检查 OpenSSH 是否安装（基于 rootfs 中的路径存在性）。
  - 启动/停止 sshd 前台服务，查询运行状态与端口。
  - 设置 root 密码，获取设备 IP 列表（通过原生桥接）。
- 调用路径
  - SshService 通过 NativeBridge 调用 Kotlin 原生服务，不直接与网关交互。
- 使用场景
  - 在本地或远程通过 SSH 访问 proot Ubuntu 环境，便于运维与调试。

```mermaid
flowchart TD
Start(["开始"]) --> CheckInstalled["检查 OpenSSH 是否安装"]
CheckInstalled --> Installed{"已安装?"}
Installed --> |否| Hint["提示安装 OpenSSH 包"]
Installed --> |是| StartSshd["启动 sshd 前台服务"]
StartSshd --> Running{"是否运行?"}
Running --> |否| Retry["重试/检查权限/端口"]
Running --> |是| SetPwd["设置 root 密码"]
SetPwd --> GetIPs["获取设备 IP 列表"]
GetIPs --> Done(["完成"])
Hint --> Done
```

图示来源
- [flutter_app/lib/services/ssh_service.dart: 1-L65:1-65](file://flutter_app/lib/services/ssh_service.dart#L1-L65)
- [flutter_app/lib/services/native_bridge.dart: 167-L181:167-181](file://flutter_app/lib/services/native_bridge.dart#L167-L181)

章节来源
- [flutter_app/lib/services/ssh_service.dart: 1-L65:1-65](file://flutter_app/lib/services/ssh_service.dart#L1-L65)
- [flutter_app/lib/services/native_bridge.dart: 167-L181:167-181](file://flutter_app/lib/services/native_bridge.dart#L167-L181)

### NodeProvider 与能力注册
- 职责
  - 管理 NodeService 生命周期与状态订阅。
  - 注册各硬件/系统能力（相机、屏幕、传感器、闪光灯、位置、振动、串口、电池、画布等）。
  - 在应用前后台切换时维护连接健康（看门狗定时器）。
- 权限与电池优化
  - 启用节点前主动请求必要权限，降低调用时被系统拦截的概率。
  - 提示用户关闭电池优化，确保后台稳定运行。

章节来源
- [flutter_app/lib/providers/node_provider.dart: 1-L332:1-332](file://flutter_app/lib/providers/node_provider.dart#L1-L332)

## 依赖关系分析
- 组件耦合
  - NodeProvider 依赖 NodeService、NodeWsService、NativeBridge、各能力处理器。
  - NodeService 依赖 NodeWsService、NodeIdentityService、PreferencesService、NativeBridge。
  - NodeWsService 依赖 NodeFrame、AppConstants。
  - SSH 服务独立于 Node 协议，仅依赖 NativeBridge。
- 外部依赖
  - Flutter 生态：permission_handler、web_socket_channel、uuid、path、fs 等。
  - 原生服务：GatewayService、NodeForegroundService、TerminalSessionService、SshForegroundService。

```mermaid
graph LR
Prov["NodeProvider"] --> NS["NodeService"]
Prov --> NB["NativeBridge"]
Prov --> Cap["能力处理器集合"]
NS --> WS["NodeWsService"]
NS --> NB
WS --> NF["NodeFrame"]
Prov --> Const["AppConstants"]
SSH["SshService"] --> NB
```

图示来源
- [flutter_app/lib/providers/node_provider.dart: 1-L332:1-332](file://flutter_app/lib/providers/node_provider.dart#L1-L332)
- [flutter_app/lib/services/node_service.dart: 1-L490:1-490](file://flutter_app/lib/services/node_service.dart#L1-L490)
- [flutter_app/lib/services/node_ws_service.dart: 1-L169:1-169](file://flutter_app/lib/services/node_ws_service.dart#L1-L169)
- [flutter_app/lib/models/node_frame.dart: 1-L99:1-99](file://flutter_app/lib/models/node_frame.dart#L1-L99)
- [flutter_app/lib/constants.dart: 1-L79:1-79](file://flutter_app/lib/constants.dart#L1-L79)
- [flutter_app/lib/services/ssh_service.dart: 1-L65:1-65](file://flutter_app/lib/services/ssh_service.dart#L1-L65)
- [flutter_app/lib/services/native_bridge.dart: 1-L196:1-196](file://flutter_app/lib/services/native_bridge.dart#L1-L196)

## 性能与可靠性
- 连接健康
  - 心跳：每 30 秒 ping，避免被中间网络断开。
  - 过期检测：90 秒无活动视为过期，强制断线重连。
  - 退避重连：基础延迟、乘数、上限可配置，避免风暴重连。
- 后台稳定性
  - 前台服务保活，看门狗定时检查连接与服务存活。
  - 应用切后台时尽量维持连接，必要时唤醒前台以满足权限需求。
- 超时与容错
  - 请求默认超时 15 秒，部分配对流程超时更长。
  - 对不可恢复错误（如令牌无效）提示用户干预（例如在网关侧批准配对）。

章节来源
- [flutter_app/lib/services/node_ws_service.dart: 78-L89:78-89](file://flutter_app/lib/services/node_ws_service.dart#L78-L89)
- [flutter_app/lib/services/node_ws_service.dart: 110-L124:110-124](file://flutter_app/lib/services/node_ws_service.dart#L110-L124)
- [flutter_app/lib/providers/node_provider.dart: 246-L271:246-271](file://flutter_app/lib/providers/node_provider.dart#L246-L271)
- [flutter_app/lib/services/node_service.dart: 344-L358:344-358](file://flutter_app/lib/services/node_service.dart#L344-L358)

## 故障排查指南
- 网关未启动或无法访问
  - 检查网关状态与日志流，确认端口 18789 可达。
  - 在 Termux 环境中运行 openclawx status/start。
- WebSocket 连接失败
  - 查看 NodeService 日志，确认是否收到 "connect.challenge"。
  - 核对令牌来源：手动输入、本地仪表板 URL 片段、openclaw.json。
  - 若提示 TOKEN_INVALID/NOT_PAIRED，先发起配对请求并在网关侧批准。
- 权限问题
  - 摄像头、位置、传感器、闪光灯、屏幕录制等需要前台运行与用户授权。
  - 应用切后台时可能被系统回收，建议关闭电池优化。
- SSH 连接失败
  - 确认 OpenSSH 已安装，sshd 正在运行，端口正确。
  - 设置 root 密码后使用 SSH 客户端连接。

章节来源
- [flutter_app/lib/services/node_service.dart: 135-L180:135-180](file://flutter_app/lib/services/node_service.dart#L135-L180)
- [flutter_app/lib/services/node_service.dart: 263-L274:263-274](file://flutter_app/lib/services/node_service.dart#L263-L274)
- [flutter_app/lib/providers/node_provider.dart: 225-L244:225-244](file://flutter_app/lib/providers/node_provider.dart#L225-L244)
- [flutter_app/lib/services/ssh_service.dart: 32-L45:32-45](file://flutter_app/lib/services/ssh_service.dart#L32-L45)

## 结论
本文档系统化梳理了 OpenCLAW-Termux 的三类核心 API：方法通道 API、WebSocket Node 协议 v3 以及 SSH 管理 API。通过明确的数据模型、交互流程与错误处理策略，开发者可以快速集成与扩展节点能力、实现远程运维与安全配对。建议在生产环境中结合心跳、重连与看门狗机制，确保后台稳定性与用户体验。

## 附录：版本兼容性与迁移建议
- 版本信息
  - 应用版本：1.8.7（见常量与包元数据）
  - Node.js 引擎要求：>= 22.0.0
  - 平台：Android 10+，支持 arm64-v8a、armeabi-v7a、x86_64
- 兼容性注意
  - Node 协议 v3：当前实现严格遵循 v3，最小/最大协议版本均为 3。
  - Bionic 网络接口：Termux 环境下需启用 Bionic Bypass，否则 os.networkInterfaces() 会报错。
- 迁移建议
  - 若未来升级到更高协议版本，应保持向后兼容（minProtocol/maxProtocol）。
  - 对于新能力，优先通过能力声明与命令白名单机制暴露，避免硬编码。
  - 建议将令牌来源统一从 openclaw.json 读取，避免 URL 片段失效导致的循环重连。

章节来源
- [flutter_app/lib/constants.dart: 3-L3:3-3](file://flutter_app/lib/constants.dart#L3-L3)
- [package.json: 36-L38:36-38](file://package.json#L36-L38)
- [lib/bionic-bypass.js: 66-L70:66-70](file://lib/bionic-bypass.js#L66-L70)
- [flutter_app/lib/services/node_service.dart: 219-L243:219-243](file://flutter_app/lib/services/node_service.dart#L219-L243)