# WebSocket API

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [node_ws_service.dart](file://flutter_app/lib/services/node_ws_service.dart)
- [node_service.dart](file://flutter_app/lib/services/node_service.dart)
- [node_frame.dart](file://flutter_app/lib/models/node_frame.dart)
- [constants.dart](file://flutter_app/lib/constants.dart)
- [node_state.dart](file://flutter_app/lib/models/node_state.dart)
- [node_identity_service.dart](file://flutter_app/lib/services/node_identity_service.dart)
- [node_provider.dart](file://flutter_app/lib/providers/node_provider.dart)
- [camera_capability.dart](file://flutter_app/lib/services/capabilities/camera_capability.dart)
- [location_capability.dart](file://flutter_app/lib/services/capabilities/location_capability.dart)
- [screen_capability.dart](file://flutter_app/lib/services/capabilities/screen_capability.dart)
- [index.js](file://lib/index.js)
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
本文件为 OpenCLAW-Termux 的 WebSocket API 参考文档，聚焦于 Flutter 应用与本地 OpenClaw 网关之间的 WebSocket 通信协议。内容涵盖：
- 连接建立流程与认证握手
- 消息格式（NodeFrame）与事件类型
- 请求/响应匹配与超时处理
- 心跳保活与断线重连策略
- 节点能力调用与实时交互模式
- 在 OpenCLAW 网关通信中的作用与数据流向

## 项目结构
与 WebSocket API 相关的核心文件分布如下：
- 服务层：NodeWsService（底层 WebSocket 传输）、NodeService（协议编排与事件处理）
- 模型层：NodeFrame（消息体建模）、NodeState（节点状态）
- 身份与常量：NodeIdentityService（设备身份与签名）、AppConstants（连接参数）
- 能力层：各硬件能力处理器（如相机、位置、屏幕录制等）
- 入口与运行环境：Flutter Provider 组织与生命周期管理；Termux CLI 启动网关

```mermaid
graph TB
subgraph "Flutter 应用"
NP["NodeProvider<br/>状态与生命周期"]
NS["NodeService<br/>协议编排/事件处理"]
NWS["NodeWsService<br/>WebSocket 传输/心跳/重连"]
NF["NodeFrame<br/>消息体模型(JSON)"]
NI["NodeIdentityService<br/>设备身份/签名"]
NC["AppConstants<br/>连接参数"]
end
subgraph "OpenClaw 网关"
GW["本地网关<br/>127.0.0.1:18789"]
end
NP --> NS
NS --> NWS
NS --> NI
NWS --> NF
NC --> NWS
NWS --> GW
```

图表来源
- [node_provider.dart:20-332](file://flutter_app/lib/providers/node_provider.dart#L20-L332)
- [node_service.dart:11-490](file://flutter_app/lib/services/node_service.dart#L11-L490)
- [node_ws_service.dart:7-168](file://flutter_app/lib/services/node_ws_service.dart#L7-L168)
- [node_frame.dart:8-98](file://flutter_app/lib/models/node_frame.dart#L8-L98)
- [node_identity_service.dart:6-104](file://flutter_app/lib/services/node_identity_service.dart#L6-L104)
- [constants.dart:24-61](file://flutter_app/lib/constants.dart#L24-L61)

章节来源
- [README.md: 193-226:193-226](file://README.md#L193-L226)
- [README.md: 228-287:228-287](file://README.md#L228-L287)

## 核心组件
- NodeFrame：定义三类消息体（请求 req、响应 res、事件 event），包含 JSON 编解码与便捷工厂方法，用于承载所有协议载荷。
- NodeWsService：封装 WebSocket 连接、心跳 ping、断线检测与指数退避重连，负责请求-响应匹配与超时。
- NodeService：负责认证挑战、配对流程、能力声明、节点调用请求处理与状态机更新。
- NodeIdentityService：生成/持久化设备密钥对，构建并签名认证负载。
- NodeProvider：应用生命周期感知、前台服务保活、自动重连与看门狗。

章节来源
- [node_frame.dart: 8-98:8-98](file://flutter_app/lib/models/node_frame.dart#L8-L98)
- [node_ws_service.dart: 7-168:7-168](file://flutter_app/lib/services/node_ws_service.dart#L7-L168)
- [node_service.dart: 11-490:11-490](file://flutter_app/lib/services/node_service.dart#L11-L490)
- [node_identity_service.dart: 6-104:6-104](file://flutter_app/lib/services/node_identity_service.dart#L6-L104)
- [node_provider.dart: 20-332:20-332](file://flutter_app/lib/providers/node_provider.dart#L20-L332)

## 架构总览
下图展示从应用到网关的完整 WebSocket 通信路径与关键事件：

```mermaid
sequenceDiagram
participant App as "Flutter 应用"
participant Provider as "NodeProvider"
participant Service as "NodeService"
participant Ws as "NodeWsService"
participant Gateway as "OpenClaw 网关"
App->>Provider : 初始化/启用节点
Provider->>Service : init()/connect()
Service->>Ws : connect(host, port)
Ws->>Gateway : 建立 WebSocket 连接
Gateway-->>Ws : 发送事件 "connect.challenge"(含 nonce)
Service->>Service : 读取/注入网关令牌
Service->>Service : 构建认证负载并签名
Service->>Ws : 发送请求 "connect"
Ws-->>Gateway : 发送 JSON Frame
Gateway-->>Ws : 返回响应 "connect"(ok 或 错误)
alt 成功
Service->>Ws : 发送事件 "node.capabilities"
Ws-->>Gateway : 发送 JSON Frame
Service->>Service : 状态=paired
else 失败且需配对
Service->>Ws : 发送请求 "node.pair.request"
Ws-->>Gateway : 发送 JSON Frame
Gateway-->>Ws : 返回配对结果(code/token)
Service->>Service : 更新设备令牌并重连
end
```

图表来源
- [node_service.dart: 62-275:62-275](file://flutter_app/lib/services/node_service.dart#L62-L275)
- [node_ws_service.dart: 31-76:31-76](file://flutter_app/lib/services/node_ws_service.dart#L31-L76)
- [node_provider.dart: 177-221:177-221](file://flutter_app/lib/providers/node_provider.dart#L177-L221)

## 详细组件分析

### NodeFrame 数据模型与序列化
- 字段概览
  - type：消息类型（req/res/event）
  - id：请求唯一标识（req/res 使用）
  - method：方法名（req 使用）
  - params：请求参数（req 使用）
  - ok/error/payload：响应状态与载荷（res 使用）
  - event：事件名（event 使用）
- 工厂方法
  - request(method, params)：生成带 UUID 的请求帧
  - response(id, {payload,error})：生成响应帧
  - event(event, payload)：生成事件帧
- 编解码
  - encode()/decode()：基于 JSON 的序列化/反序列化
- 判定属性
  - isRequest/isResponse/isEvent：类型判定
  - isError/isOk：响应状态判定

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
+request(method, params)
+response(id, payload, error)
+event(event, payload)
+encode() String
+decode(raw) NodeFrame
+isRequest bool
+isResponse bool
+isEvent bool
+isError bool
+isOk bool
}
```

图表来源
- [node_frame.dart: 8-98:8-98](file://flutter_app/lib/models/node_frame.dart#L8-L98)

章节来源
- [node_frame.dart: 29-98:29-98](file://flutter_app/lib/models/node_frame.dart#L29-L98)

### NodeWsService：连接、心跳与重连
- 连接建立
  - 组装 ws://host:port 并发起连接
  - 等待通道就绪后启动心跳定时器
- 心跳保活
  - 每 30 秒发送字符串 "ping"，维持链路活性
- 断线检测与重连
  - 最近活动时间超过 90 秒视为“过期”，触发重连
  - 指数退避重连：基础延迟、倍数、上限由常量控制
  - 断开时失败所有挂起请求，并广播断开事件
- 请求-响应匹配
  - 发送请求时登记 id -> Completer
  - 收到响应帧若 id 匹配则完成对应 Future
  - 默认超时 15 秒，可传入自定义超时

```mermaid
flowchart TD
Start(["开始"]) --> Connect["建立 WebSocket 连接"]
Connect --> Ready{"通道就绪？"}
Ready --> |否| Fail["捕获异常并断开"]
Ready --> |是| Ping["启动每30秒心跳"]
Ping --> Listen["监听消息流"]
Listen --> OnMsg["收到消息"]
OnMsg --> Decode["解析为 NodeFrame"]
Decode --> Type{"类型判断"}
Type --> |响应且含id| Match["匹配挂起请求并完成"]
Type --> |事件或普通响应| Emit["广播到上层"]
Type --> |未知| Ignore["忽略/记录日志"]
Listen --> OnErr["onError/onDone"]
OnErr --> Disconnect["断开并清理"]
Disconnect --> Schedule["计算退避延迟"]
Schedule --> Reconnect["重试连接"]
```

图表来源
- [node_ws_service.dart: 43-124:43-124](file://flutter_app/lib/services/node_ws_service.dart#L43-L124)

章节来源
- [node_ws_service.dart: 31-168:31-168](file://flutter_app/lib/services/node_ws_service.dart#L31-L168)
- [constants.dart: 57-59:57-59](file://flutter_app/lib/constants.dart#L57-L59)

### NodeService：认证、配对与能力声明
- 连接流程
  - 订阅 frame 流，等待网关发送 "connect.challenge"
  - 读取网关令牌（手动配置/本地 URL 片段/配置文件）
  - 构建认证负载并签名，发送 "connect" 请求
  - 若返回成功，进入 paired 状态并广播 "node.capabilities"
- 配对流程
  - 当返回 TOKEN_INVALID/NOT_PAIRED 等错误时，发送 "node.pair.request"
  - 若返回 code/token，则缓存设备令牌并重连
  - 本地网关支持自动批准（通过 proot 执行 approve 命令）
- 节点调用处理
  - 接收 "node.invoke.request" 事件，按命令分发到已注册的能力处理器
  - 对需要前台的应用命令（相机/屏幕/传感器/闪光/定位）进行前台唤醒
  - 将结果编码为 "node.invoke.result" 响应回网关

```mermaid
sequenceDiagram
participant Svc as "NodeService"
participant Ws as "NodeWsService"
participant Id as "NodeIdentityService"
participant Pref as "PreferencesService"
participant Gate as "OpenClaw 网关"
Svc->>Gate : 发送 "connect.challenge" 请求
Gate-->>Svc : 事件 "connect.challenge"(nonce)
Svc->>Pref : 读取/注入网关令牌
Svc->>Id : 构建认证负载并签名
Svc->>Ws : 发送 "connect"
Ws-->>Gate : 发送 JSON Frame
Gate-->>Ws : 返回 "connect"(ok/error)
alt 成功
Svc->>Ws : 发送 "node.capabilities"
Ws-->>Gate : 发送 JSON Frame
else 失败且需配对
Svc->>Ws : 发送 "node.pair.request"
Ws-->>Gate : 发送 JSON Frame
Gate-->>Ws : 返回配对结果
Svc->>Pref : 写入设备令牌并重连
end
```

图表来源
- [node_service.dart: 110-275:110-275](file://flutter_app/lib/services/node_service.dart#L110-L275)
- [node_identity_service.dart: 63-97:63-97](file://flutter_app/lib/services/node_identity_service.dart#L63-L97)

章节来源
- [node_service.dart: 62-275:62-275](file://flutter_app/lib/services/node_service.dart#L62-L275)
- [node_identity_service.dart: 20-104:20-104](file://flutter_app/lib/services/node_identity_service.dart#L20-L104)

### NodeProvider：生命周期与看门狗
- 生命周期感知
  - 应用回到前台：确保前台服务存活，必要时强制重连
  - 应用进入后台：确保前台服务存活
- 自动重连与看门狗
  - 每 45 秒检查：未配对且非连接中则重连；已配对但连接过期则断开后重连
- 能力注册
  - 注册相机、屏幕、位置、闪光、传感器、振动等能力命令
  - 为需要权限的能力在首次使用前主动申请

```mermaid
flowchart TD
Init["初始化 NodeProvider"] --> Watchdog["启动看门狗(45s)"]
Watchdog --> CheckState{"节点状态？"}
CheckState --> |未配对且非连接中| Reconnect["connect()"]
CheckState --> |已配对且连接过期| ForceReconnect["disconnect()+connect()"]
CheckState --> |其他| Idle["保持不变"]
Reconnect --> Watchdog
ForceReconnect --> Watchdog
Idle --> Watchdog
```

图表来源
- [node_provider.dart: 250-276:250-276](file://flutter_app/lib/providers/node_provider.dart#L250-L276)
- [node_provider.dart: 129-175:129-175](file://flutter_app/lib/providers/node_provider.dart#L129-L175)

章节来源
- [node_provider.dart: 78-127:78-127](file://flutter_app/lib/providers/node_provider.dart#L78-L127)
- [node_provider.dart: 250-276:250-276](file://flutter_app/lib/providers/node_provider.dart#L250-L276)

### 能力调用与事件类型
- 事件类型
  - "_disconnected"：底层断开事件，NodeService 转换为断开状态并触发重连
  - "connect.challenge"：网关发起挑战，携带 nonce
  - "node.invoke.request"：网关请求节点执行某命令
  - "node.capabilities"：节点向网关声明可用能力与命令集合
- 节点命令示例（部分）
  - 相机：camera.snap、camera.clip、camera.list
  - 屏幕：screen.record
  - 位置：location.get
  - 闪光：flash.on、flash.off、flash.toggle、flash.status
  - 传感器：sensor.read、sensor.list
  - 振动：haptic.vibrate
- 调用流程
  - NodeService 接收 "node.invoke.request"，根据命令分发到对应能力处理器
  - 能力处理器执行后返回 NodeFrame 响应，NodeService 组装 "node.invoke.result" 并发送

章节来源
- [node_service.dart: 98-133:98-133](file://flutter_app/lib/services/node_service.dart#L98-L133)
- [camera_capability.dart: 52-152:52-152](file://flutter_app/lib/services/capabilities/camera_capability.dart#L52-L152)
- [location_capability.dart: 35-90:35-90](file://flutter_app/lib/services/capabilities/location_capability.dart#L35-L90)
- [screen_capability.dart: 25-73:25-73](file://flutter_app/lib/services/capabilities/screen_capability.dart#L25-L73)

### 运行环境与网关启动
- 本地网关地址
  - 默认绑定 127.0.0.1:18789，Termux CLI 提供一键启动与健康检查
- Termux CLI 行为
  - 启动网关进程并在仪表盘可访问后提示
  - 提供 onboarding、gateway、doctor 等子命令透传

章节来源
- [constants.dart: 24-26:24-26](file://flutter_app/lib/constants.dart#L24-L26)
- [index.js: 151-211:151-211](file://lib/index.js#L151-L211)

## 依赖关系分析
- 组件耦合
  - NodeProvider 依赖 NodeService、NodeWsService、NodeIdentityService、NativeBridge
  - NodeService 依赖 NodeWsService、NodeIdentityService、PreferencesService
  - NodeWsService 依赖 NodeFrame、AppConstants
- 关键依赖链
  - NodeProvider -> NodeService -> NodeWsService -> WebSocketChannel
  - NodeService -> NodeIdentityService -> 加密库(cryptography)
  - NodeService -> 能力处理器（相机/位置/屏幕等）

```mermaid
graph LR
NP["NodeProvider"] --> NS["NodeService"]
NS --> NWS["NodeWsService"]
NS --> NI["NodeIdentityService"]
NWS --> NF["NodeFrame"]
NWS --> AC["AppConstants"]
NS --> CAP["能力处理器(相机/位置/屏幕...)"]
```

图表来源
- [node_provider.dart: 20-49:20-49](file://flutter_app/lib/providers/node_provider.dart#L20-L49)
- [node_service.dart: 11-18:11-18](file://flutter_app/lib/services/node_service.dart#L11-L18)
- [node_ws_service.dart: 7-6:7-6](file://flutter_app/lib/services/node_ws_service.dart#L7-L6)

章节来源
- [node_provider.dart: 20-49:20-49](file://flutter_app/lib/providers/node_provider.dart#L20-L49)
- [node_service.dart: 11-18:11-18](file://flutter_app/lib/services/node_service.dart#L11-L18)
- [node_ws_service.dart: 7-6:7-6](file://flutter_app/lib/services/node_ws_service.dart#L7-L6)

## 性能考量
- 心跳与保活
  - 每 30 秒一次 ping，避免中间网络设备回收空闲连接
- 重连退避
  - 指数退避上限 8 秒，降低瞬时风暴
- 看门狗
  - 每 45 秒检查连接状态，及时恢复断线
- 前台服务
  - 保证应用进程不被系统杀死，减少后台断连概率

## 故障排查指南
- 连接失败
  - 检查网关是否启动（Termux CLI 启动后仪表盘可访问）
  - 确认主机与端口正确（默认 127.0.0.1:18789）
- 认证失败
  - 确认网关令牌存在（本地 URL 片段或配置文件读取）
  - 若提示未配对，尝试配对流程或本地自动批准
- 权限问题
  - 相机/位置/传感器等能力需在调用前申请权限
- 连接过期
  - 应用进入后台后可能因系统限制导致连接空闲，看门狗会自动重连
- 断线重连
  - 观察 NodeState 状态变化，确认指数退避是否正常

章节来源
- [node_service.dart: 135-180:135-180](file://flutter_app/lib/services/node_service.dart#L135-L180)
- [node_provider.dart: 250-276:250-276](file://flutter_app/lib/providers/node_provider.dart#L250-L276)

## 结论
OpenCLAW-Termux 的 WebSocket API 以 NodeFrame 为统一消息载体，结合 NodeWsService 的心跳与重连、NodeService 的认证与配对、NodeProvider 的生命周期与看门狗，形成稳定可靠的节点通信体系。通过清晰的事件类型与命令分发机制，实现了对相机、位置、屏幕录制等硬件能力的实时调用与反馈。

## 附录

### WebSocket 通信示例（步骤说明）
- 连接管理
  - NodeProvider.enable() 启用节点，启动前台服务并调用 NodeService.connect()
  - NodeService.connect() 订阅 NodeWsService.frameStream，等待 "connect.challenge"
- 心跳机制
  - NodeWsService._startPing() 每 30 秒发送 "ping"
- 错误重连
  - NodeWsService._handleDisconnect() 失败所有挂起请求并广播 "_disconnected"
  - NodeWsService._scheduleReconnect() 指数退避重连
- 数据传输
  - NodeService 发送 "connect"/"node.capabilities"
  - 网关发送 "node.invoke.request"，NodeService 分发到能力处理器，返回 "node.invoke.result"

章节来源
- [node_provider.dart: 278-317:278-317](file://flutter_app/lib/providers/node_provider.dart#L278-L317)
- [node_service.dart: 110-133:110-133](file://flutter_app/lib/services/node_service.dart#L110-L133)
- [node_ws_service.dart: 78-124:78-124](file://flutter_app/lib/services/node_ws_service.dart#L78-L124)