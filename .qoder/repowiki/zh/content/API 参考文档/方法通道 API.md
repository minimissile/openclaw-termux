# 方法通道 API

<cite>
**本文引用的文件**
- [MainActivity.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt)
- [GatewayService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt)
- [TerminalSessionService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/TerminalSessionService.kt)
- [NodeForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/NodeForegroundService.kt)
- [SshForegroundService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt)
- [ProcessManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt)
- [BootstrapManager.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt)
- [ArchUtils.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ArchUtils.kt)
- [ScreenCaptureService.kt](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ScreenCaptureService.kt)
- [native_bridge.dart](file://flutter_app/lib/services/native_bridge.dart)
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
10. [附录：方法参考表](#附录方法参考表)

## 简介
本文件为 OpenCLAW-Termux 的方法通道 API 参考文档，覆盖通过 MethodChannel 调用的全部原生方法。内容包括：
- 环境管理方法（如获取路径、架构信息、目录初始化）
- 网关控制方法（启动/停止/运行状态检查）
- 终端服务方法（启动/停止/运行状态检查）
- Node.js 服务方法（启动/停止/运行状态检查、通知更新）
- SSH 服务方法（启动/停止/运行状态检查、端口查询、设备 IP 获取）
- 其他工具方法（电池状态、存储权限、屏幕录制、根密码设置等）

文档提供每个方法的参数类型、返回值格式、调用示例、错误处理策略、异步模式、超时设置与状态检查机制，帮助开发者在 Flutter 端正确集成与使用。

## 项目结构
Flutter 端通过 MethodChannel 与 Kotlin 原生层交互，原生层封装了进程管理、服务生命周期与系统能力访问。核心交互如下：
- Flutter 端：通过 NativeBridge 封装的方法调用原生方法通道
- 原生层：MainActivity 注册 MethodChannel，并分发到各 Service 或工具类
- 事件通道：日志流通过 EventChannel 推送

```mermaid
graph TB
subgraph "Flutter 端"
NB["NativeBridge<br/>方法通道封装"]
end
subgraph "Android 原生层"
MA["MainActivity<br/>注册 MethodChannel/EventChannel"]
GW["GatewayService<br/>网关进程与日志"]
TS["TerminalSessionService<br/>终端前台服务"]
NS["NodeForegroundService<br/>Node 前台服务"]
SS["SshForegroundService<br/>SSH 前台服务"]
PM["ProcessManager<br/>proot 进程构建与执行"]
BM["BootstrapManager<br/>环境初始化与解包"]
AU["ArchUtils<br/>架构检测"]
SC["ScreenCaptureService<br/>屏幕录制"]
end
NB --> MA
MA --> GW
MA --> TS
MA --> NS
MA --> SS
MA --> PM
MA --> BM
MA --> AU
MA --> SC
```

图表来源
- [MainActivity.kt:65-596](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L65-L596)
- [GatewayService.kt:22-451](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt#L22-L451)
- [TerminalSessionService.kt:14-118](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/TerminalSessionService.kt#L14-L118)
- [NodeForegroundService.kt:14-137](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/NodeForegroundService.kt#L14-L137)
- [SshForegroundService.kt:23-277](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt#L23-L277)
- [ProcessManager.kt:15-326](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt#L15-L326)
- [BootstrapManager.kt:20-800](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt#L20-L800)
- [ArchUtils.kt:5-27](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ArchUtils.kt#L5-L27)
- [ScreenCaptureService.kt:20-175](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ScreenCaptureService.kt#L20-L175)

章节来源
- [MainActivity.kt:46-611](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L46-L611)

## 核心组件
- MainActivity：注册方法通道与事件通道，分发调用到各功能模块
- GatewayService：网关进程管理、日志推送、自动重启与看门狗
- TerminalSessionService：终端会话前台服务
- NodeForegroundService：Node 设备能力连接的前台服务与通知
- SshForegroundService：SSH 服务器的前台服务与端口管理
- ProcessManager：构建 proot 命令、执行安装/登录模式命令、超时控制
- BootstrapManager：环境目录初始化、rootfs 解包、.deb 包提取、Node.js tarball 解包、二进制包装器生成
- ArchUtils：ABI 到 proot 架构映射
- ScreenCaptureService：屏幕录制与结果回传

章节来源
- [MainActivity.kt:65-596](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L65-L596)
- [GatewayService.kt:22-451](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt#L22-L451)
- [TerminalSessionService.kt:14-118](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/TerminalSessionService.kt#L14-L118)
- [NodeForegroundService.kt:14-137](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/NodeForegroundService.kt#L14-L137)
- [SshForegroundService.kt:23-277](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt#L23-L277)
- [ProcessManager.kt:15-326](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt#L15-L326)
- [BootstrapManager.kt:20-800](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/BootstrapManager.kt#L20-L800)
- [ArchUtils.kt:5-27](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ArchUtils.kt#L5-L27)
- [ScreenCaptureService.kt:20-175](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ScreenCaptureService.kt#L20-L175)

## 架构总览
下图展示 Flutter 端调用原生方法的典型流程与错误处理：

```mermaid
sequenceDiagram
participant Flutter as "Flutter 端"
participant Bridge as "NativeBridge"
participant Channel as "MethodChannel"
participant Main as "MainActivity"
participant Svc as "目标服务/工具类"
Flutter->>Bridge : 调用方法(参数)
Bridge->>Channel : invokeMethod(方法名, 参数)
Channel->>Main : 分发到对应方法
Main->>Svc : 执行业务逻辑
Svc-->>Main : 返回结果或抛出异常
Main-->>Channel : success()/error()
Channel-->>Bridge : 回传结果
Bridge-->>Flutter : Future 完成
```

图表来源
- [native_bridge.dart:4-196](file://flutter_app/lib/services/native_bridge.dart#L4-L196)
- [MainActivity.kt:65-596](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L65-L596)

## 详细组件分析

### 环境管理方法
- getProotPath
  - 功能：返回 proot 动态库路径
  - 参数：无
  - 返回：字符串（绝对路径）
  - 异步：同步返回
  - 错误：无
  - 示例：调用后直接获得路径字符串
- getArch
  - 功能：返回设备架构（映射为 proot 使用的架构名）
  - 参数：无
  - 返回：字符串（如 aarch64、arm、x86_64、x86）
  - 异步：同步返回
  - 错误：无
  - 示例：用于选择合适的 rootfs 和二进制
- getFilesDir / getNativeLibDir
  - 功能：返回应用私有目录与原生库目录
  - 参数：无
  - 返回：字符串（路径）
  - 异步：同步返回
  - 错误：无
- isBootstrapComplete / getBootstrapStatus
  - 功能：检查环境是否完整；返回详细状态
  - 参数：无
  - 返回：布尔值或对象（包含 rootfs、bash、node、openclaw、bypass 存在性与完整标志）
  - 异步：同步返回
  - 错误：无
- setupDirs
  - 功能：创建必要目录（rootfs、tmp、home、config、lib 等），并准备 fakesys
  - 参数：无
  - 返回：布尔
  - 异步：后台线程执行，完成后主线程回调
  - 错误：捕获异常并以 error() 回传
  - 示例：首次启动或重置环境时调用
- installBionicBypass / writeResolv
  - 功能：写入 bionic-bypass.js；写入 resolv.conf
  - 参数：无
  - 返回：布尔
  - 异步：后台线程执行
  - 错误：error() 回传
- extractRootfs(tarPath)
  - 功能：解包 rootfs tarball 至 rootfs/ubuntu
  - 参数：tarPath（字符串）
  - 返回：布尔
  - 异步：后台线程执行
  - 错误：参数缺失或解包失败时 error()
- extractDebPackages
  - 功能：从 apt 缓存提取 .deb 包至 rootfs
  - 参数：无
  - 返回：整数（已提取数量）
  - 异步：后台线程执行
  - 错误：无 apt 缓存或提取失败时 error()
- extractNodeTarball(tarPath)
  - 功能：解包 Node.js tarball 至 /usr/local
  - 参数：tarPath（字符串）
  - 返回：布尔
  - 异步：后台线程执行
  - 错误：参数缺失或解包失败时 error()
- createBinWrappers(packageName)
  - 功能：为全局安装的 npm 包生成 shell 包装器
  - 参数：packageName（字符串）
  - 返回：布尔
  - 异步：后台线程执行
  - 错误：参数缺失或解析失败时 error()
- runInProot(command, timeout?)
  - 功能：在 proot 中执行命令（安装模式），支持超时
  - 参数：command（字符串）、timeout（秒，默认 900）
  - 返回：字符串（输出）
  - 异步：后台线程执行
  - 错误：超时或非零退出码时 error()

章节来源
- [MainActivity.kt:67-84](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L67-L84)
- [MainActivity.kt:85-99](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L85-L99)
- [MainActivity.kt:291-300](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L291-L300)
- [MainActivity.kt:301-320](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L301-L320)
- [MainActivity.kt:321-345](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L321-L345)
- [MainActivity.kt:346-360](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L346-L360)
- [MainActivity.kt:100-115](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L100-L115)
- [ProcessManager.kt:252-308](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt#L252-L308)

### 网关控制方法
- startGateway
  - 功能：启动网关前台服务
  - 参数：无
  - 返回：布尔
  - 异步：同步返回；实际进程在后台线程启动
  - 错误：启动失败时 error()
  - 状态检查：isGatewayRunning
- stopGateway
  - 功能：停止网关前台服务
  - 参数：无
  - 返回：布尔
  - 异步：同步返回
  - 错误：停止失败时 error()
- isGatewayRunning
  - 功能：检查网关是否正在运行（含进程存活与启动窗口保护）
  - 参数：无
  - 返回：布尔
  - 异步：同步返回
  - 实现要点：结合进程引用、线程存活与启动时间窗口判断

章节来源
- [MainActivity.kt:116-134](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L116-L134)
- [GatewayService.kt:32-48](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt#L32-L48)

### 终端服务方法
- startTerminalService / stopTerminalService
  - 功能：启动/停止 终端会话前台服务
  - 参数：无
  - 返回：布尔
  - 异步：同步返回
  - 错误：失败时 error()
- isTerminalServiceRunning
  - 功能：检查终端服务是否运行
  - 参数：无
  - 返回：布尔
  - 异步：同步返回

章节来源
- [MainActivity.kt:135-153](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L135-L153)
- [TerminalSessionService.kt:20-33](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/TerminalSessionService.kt#L20-L33)

### Node.js 服务方法
- startNodeService / stopNodeService
  - 功能：启动/停止 Node 前台服务
  - 参数：无
  - 返回：布尔
  - 异步：同步返回
  - 错误：失败时 error()
- isNodeServiceRunning
  - 功能：检查 Node 服务是否运行
  - 参数：无
  - 返回：布尔
  - 异步：同步返回
- updateNodeNotification(text)
  - 功能：更新 Node 前台服务通知文本
  - 参数：text（字符串）
  - 返回：布尔
  - 异步：同步返回
  - 错误：失败时 error()

章节来源
- [MainActivity.kt:154-177](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L154-L177)
- [NodeForegroundService.kt:22-38](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/NodeForegroundService.kt#L22-L38)

### SSH 服务方法
- startSshd(port?)
  - 功能：启动 SSH 前台服务（默认端口 8022）
  - 参数：port（整数，默认 8022）
  - 返回：布尔
  - 异步：同步返回；实际进程在后台线程启动
  - 错误：失败时 error()
- stopSshd
  - 功能：停止 SSH 前台服务
  - 参数：无
  - 返回：布尔
  - 异步：同步返回
  - 错误：失败时 error()
- isSshdRunning
  - 功能：检查 SSH 服务是否运行
  - 参数：无
  - 返回：布尔
  - 异步：同步返回
- getSshdPort
  - 功能：获取当前 SSH 端口
  - 参数：无
  - 返回：整数
  - 异步：同步返回
- getDeviceIps
  - 功能：枚举设备可用 IPv4/IPv6 地址
  - 参数：无
  - 返回：字符串列表
  - 异步：同步返回
  - 错误：无（空列表表示无法获取）

章节来源
- [MainActivity.kt:178-204](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L178-L204)
- [SshForegroundService.kt:34-48](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt#L34-L48)
- [SshForegroundService.kt:50-68](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt#L50-L68)

### 工具与系统方法
- setRootPassword(password)
  - 功能：设置 root 密码（通过 proot 环境执行）
  - 参数：password（字符串）
  - 返回：布尔
  - 异步：后台线程执行
  - 错误：参数缺失或执行失败时 error()
- requestBatteryOptimization / isBatteryOptimized / getBatteryStatus
  - 功能：请求电池优化豁免、查询优化状态、读取电池信息
  - 参数：无（部分方法）
  - 返回：布尔或对象（包含电量百分比、状态、充电状态、温度、电压等）
  - 异步：同步返回
  - 错误：读取失败时 error()
- requestStoragePermission / hasStoragePermission / getExternalStoragePath
  - 功能：请求存储权限、查询权限状态、获取外部存储路径
  - 参数：无（部分方法）
  - 返回：布尔或字符串
  - 异步：同步返回
  - 错误：失败时 error()
- readRootfsFile(path) / writeRootfsFile(path, content)
  - 功能：读写 rootfs 内部文件
  - 参数：path（字符串）、content（字符串）
  - 返回：字符串或布尔
  - 异步：后台线程执行
  - 错误：参数缺失或 IO 失败时 error()
- requestScreenCapture(durationMs?) / stopScreenCapture
  - 功能：请求屏幕录制（需要用户授权）、停止录制
  - 参数：durationMs（毫秒，默认 5000）
  - 返回：字符串（录制文件路径）或布尔
  - 异步：同步返回；录制完成后通过轮询或共享变量回传结果
  - 错误：失败时 error()
- bringToForeground
  - 功能：将主界面带到前台
  - 参数：无
  - 返回：布尔
  - 异步：同步返回
  - 错误：失败时 error()

章节来源
- [MainActivity.kt:204-232](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L204-L232)
- [MainActivity.kt:222-232](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L222-L232)
- [MainActivity.kt:233-290](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L233-L290)
- [MainActivity.kt:454-488](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L454-L488)
- [MainActivity.kt:489-520](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L489-L520)
- [MainActivity.kt:520-530](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L520-L530)
- [MainActivity.kt:407-426](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L407-L426)
- [MainActivity.kt:419-426](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L419-L426)
- [ScreenCaptureService.kt:34-58](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ScreenCaptureService.kt#L34-L58)
- [ScreenCaptureService.kt:110-124](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ScreenCaptureService.kt#L110-L124)

### 日志与事件通道
- gatewayLogStream
  - 功能：接收网关日志流
  - 参数：无
  - 返回：事件流（字符串）
  - 异步：事件通道广播
  - 订阅：在 MainActivity 中注册

章节来源
- [MainActivity.kt:601-610](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L601-L610)
- [GatewayService.kt:369-381](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt#L369-L381)

## 依赖关系分析
- MainActivity 作为统一入口，负责：
  - 注册 MethodChannel 与 EventChannel
  - 分发方法调用到各服务与工具类
  - 管理线程与回调（主线程与后台线程）
- 各 Service 通过前台服务保持运行，避免被系统回收
- ProcessManager 与 BootstrapManager 提供环境与进程执行能力
- ArchUtils 提供架构映射，确保 proot 命令正确

```mermaid
graph LR
MA["MainActivity"] --> GW["GatewayService"]
MA --> TS["TerminalSessionService"]
MA --> NS["NodeForegroundService"]
MA --> SS["SshForegroundService"]
MA --> PM["ProcessManager"]
MA --> BM["BootstrapManager"]
MA --> AU["ArchUtils"]
MA --> SC["ScreenCaptureService"]
```

图表来源
- [MainActivity.kt:65-596](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L65-L596)

章节来源
- [MainActivity.kt:65-596](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L65-L596)

## 性能与可靠性
- 异步执行：大部分耗时操作在后台线程执行，避免阻塞 UI
- 超时控制：runInProot 支持超时，超时后强制终止进程
- 自动重启：GatewayService 与 SshForegroundService 在崩溃后有限次数自动重启
- 看门狗：GatewayService 启动独立线程定期检查进程存活与端口响应
- WakeLock：各前台服务持有局部唤醒锁，防止 CPU 进入深度睡眠导致任务中断
- 状态检查：isGatewayRunning 结合进程引用、线程存活与启动窗口，提高判断准确性

章节来源
- [ProcessManager.kt:291-295](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/ProcessManager.kt#L291-L295)
- [GatewayService.kt:315-337](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt#L315-L337)
- [GatewayService.kt:353-351](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt#L353-L351)
- [SshForegroundService.kt:147-188](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/SshForegroundService.kt#L147-L188)

## 故障排查指南
- 网关无法启动
  - 检查 isGatewayRunning 与日志流
  - 确认电池优化已关闭
  - 查看 GatewayService 的自动重启日志
- SSH 无法连接
  - 检查 isSshdRunning 与 getSshdPort
  - 使用 getDeviceIps 获取可用地址
  - 确认端口未被占用
- 屏幕录制无结果
  - 确认用户已授予屏幕捕获权限
  - 检查 requestScreenCapture 的回调与 ScreenCaptureService 的结果共享变量
- 电池状态不可用
  - 某些设备可能无法读取电池信息，返回错误
- 权限问题
  - 对于存储权限，建议按需申请，避免授予全盘访问
  - Node 能力涉及相机、位置、传感器等权限，应在连接前主动申请

章节来源
- [MainActivity.kt:233-290](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L233-L290)
- [MainActivity.kt:407-426](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L407-L426)
- [GatewayService.kt:369-381](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/GatewayService.kt#L369-L381)

## 结论
本方法通道 API 为 OpenCLAW-Termux 的 Flutter 端提供了完整的原生命令接口，涵盖环境准备、服务控制、系统能力与工具方法。通过清晰的参数定义、返回值格式与错误处理策略，开发者可以稳定地集成网关、终端、Node 与 SSH 等核心能力，并在异步与超时场景中保持良好的用户体验。

## 附录：方法参考表
以下表格汇总了所有方法的签名、参数、返回值与调用要点（基于源码分析）：

- 环境管理
  - getProotPath() -> 字符串
  - getArch() -> 字符串
  - getFilesDir() -> 字符串
  - getNativeLibDir() -> 字符串
  - isBootstrapComplete() -> 布尔
  - getBootstrapStatus() -> 对象
  - setupDirs() -> 布尔
  - installBionicBypass() -> 布尔
  - writeResolv() -> 布尔
  - extractRootfs(tarPath: 字符串) -> 布尔
  - extractDebPackages() -> 整数
  - extractNodeTarball(tarPath: 字符串) -> 布尔
  - createBinWrappers(packageName: 字符串) -> 布尔
  - runInProot(command: 字符串, timeout?: 整数) -> 字符串

- 网关控制
  - startGateway() -> 布尔
  - stopGateway() -> 布尔
  - isGatewayRunning() -> 布尔

- 终端服务
  - startTerminalService() -> 布尔
  - stopTerminalService() -> 布尔
  - isTerminalServiceRunning() -> 布尔

- Node 服务
  - startNodeService() -> 布尔
  - stopNodeService() -> 布尔
  - isNodeServiceRunning() -> 布尔
  - updateNodeNotification(text: 字符串) -> 布尔

- SSH 服务
  - startSshd(port?: 整数) -> 布尔
  - stopSshd() -> 布尔
  - isSshdRunning() -> 布尔
  - getSshdPort() -> 整数
  - getDeviceIps() -> 字符串数组

- 工具与系统
  - setRootPassword(password: 字符串) -> 布尔
  - requestBatteryOptimization() -> 布尔
  - isBatteryOptimized() -> 布尔
  - getBatteryStatus() -> 对象
  - requestStoragePermission() -> 布尔
  - hasStoragePermission() -> 布尔
  - getExternalStoragePath() -> 字符串
  - readRootfsFile(path: 字符串) -> 字符串
  - writeRootfsFile(path: 字符串, content: 字符串) -> 布尔
  - requestScreenCapture(durationMs?: 整数) -> 字符串
  - stopScreenCapture() -> 布尔
  - bringToForeground() -> 布尔

- 事件通道
  - gatewayLogStream -> 事件流（字符串）

章节来源
- [native_bridge.dart:4-196](file://flutter_app/lib/services/native_bridge.dart#L4-L196)
- [MainActivity.kt:65-596](file://flutter_app/android/app/src/main/kotlin/com/nxg/openclawproot/MainActivity.kt#L65-L596)