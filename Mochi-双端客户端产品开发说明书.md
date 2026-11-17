# 产品开发说明书 (PRD & Technical Architecture)
**项目名称**：`sing-box-lx` 跨平台原生客户端（macOS & Android）  
**文档用途**：作为 AI 辅助开发（Google AI Studio / Cursor / Claude 等）的全局上下文与分阶段执行规范，指导 AI 逐步生成可编译、可运行的双端原生客户端代码及自动化构建流水线。

---

## 1. 项目背景与核心目标

### 1.1 背景说明
`sing-box-lx` 是基于上游 `SagerNet/sing-box` 定制修改的代理内核（仓库地址：`https://github.com/Leadaxe/sing-box-lx`），在原版基础上新增了特定网络特性与配置字段。本项目旨在为其构建一套**体验对齐官方原生客户端（SFA / SFM）**、**支持自定义新特性配置**且**与上游内核保持零冲突同步**的 macOS 与 Android 图形化客户端。

### 1.2 核心设计原则
1. **双仓库物理隔离（Core vs. GUI）**：内核源码与客户端 UI 代码分属两个独立的 GitHub 仓库，严禁在内核仓库中混入前端代码，确保内核随时可通过 `git rebase` 无痛同步上游更新。
2. **单仓库目录隔离（Monorepo）**：客户端仓库仅维护一条 `main` 主分支，通过 `android/`、`macos/`、`shared/` 目录物理隔离各端代码，避免多分支维护带来的配置割裂。
3. **双端原生技术栈**：直接对接 Go `gomobile` 编译生成的 `libbox` 原生绑定库（`.aar` 与 `.xcframework`），摒弃跨平台中间层开销，最大化系统级 VPN 稳定性与原生交互体验。
4. **云端自动化构建（CI/CD）**：所有编译、内核绑定库生成、APK/DMG 打包均通过 GitHub Actions 自动化完成，不依赖开发者本地复杂的交叉编译环境。

---

## 2. 系统总体架构与仓库规划

### 2.1 双仓库联动拓扑
* **仓库 A（内核层）：`YourName/sing-box-lx`**
  * Fork 自 `Leadaxe/sing-box-lx`。
  * 职责：维持纯净 Go 内核源码；仅在 `experimental/libbox/` 下按需扩展少量导出接口供前端调用；每次同步上游后发布 Git Tag（如 `v1.11.0-lx.1`）。
* **仓库 B（应用层）：`YourName/sing-box-lx-clients`**
  * 独立新建仓库，仅使用 `main` 分支。
  * 职责：存放双端原生 UI、VPN 后台服务、配置生成器、共享资源及 GitHub Actions 工作流。

### 2.2 客户端仓库 (`sing-box-lx-clients`) 标准目录结构
```text
sing-box-lx-clients/
├── .github/
│   └── workflows/
│       ├── build-libbox.yml      # 手动/Tag触发：拉取 sing-box-lx 编译并缓存 aar 与 xcframework
│       ├── build-android.yml     # 监听 android/ 与 shared/ 变更，打包 Release/Debug APK
│       └── build-macos.yml       # 监听 macos/ 与 shared/ 变更，打包 macOS .app / .dmg
├── shared/
│   ├── schema/
│   │   └── lx-features.json      # sing-box-lx 新增特性的 JSON 配置结构与默认值说明
│   ├── templates/
│   │   └── base-config.json      # 标准基础配置模板（含 inbound/outbound/route 占位符）
│   └── assets/                   # 双端共用的应用图标与状态栏矢量图标
├── android/                      # 完整的 Android Studio 工程 (Kotlin + Jetpack Compose)
│   ├── app/
│   │   ├── libs/                 # 存放 CI 下载或本地编译的 libbox.aar
│   │   └── src/main/...
│   └── build.gradle.kts
└── macos/                        # 完整的 Xcode 工程 (Swift + SwiftUI)
    ├── SingBoxLX/                # 主界面 App Target (菜单栏 + 主窗口)
    ├── PacketTunnel/             # NetworkExtension 扩展 Target (可选，视签名模式而定)
    ├── Frameworks/               # 存放 CI 下载的 Libbox.xcframework
    └── SingBoxLX.xcodeproj
```

---

## 3. 核心功能需求规格（参照原版 SFA / SFM）

双端客户端均需对齐官方 `sing-box` 客户端的核心交互模型，利用 `libbox` 提供的 `CommandServer` 与 `CommandClient` 机制实现前后端进程通信（IPC）与实时状态推送：

### 3.1 仪表盘（Dashboard）
* **全局开关**：一键启动 / 停止代理服务，实时显示当前连接状态（Disconnected / Connecting / Connected / Disconnecting）与运行时长。
* **实时流量监控**：通过 `libbox` 状态流订阅并展示实时上行/下行速率（KB/s, MB/s）、累计流量及当前活跃连接数。
* **策略组与节点切换（Groups）**：动态解析当前运行配置中的 `selector` / `urltest` 出站组，支持一键测速（URLTest）与手动切换节点。
* **系统代理 / TUN 模式切换**：
  * Android：默认基于 `VpnService` 创建 TUN 虚拟网卡接管全局流量，支持分应用代理（Per-App VPN 黑白名单）。
  * macOS：支持 **TUN 模式**（需 NetworkExtension 权限）与 **系统代理模式（System Proxy + 子进程核心）** 双模式切换，确保无付费 Apple 开发者账号时也能通过后者正常使用。

### 3.2 配置管理（Profiles）
* **多源导入**：支持远程订阅链接导入（支持自动定时更新）、本地 `.json` 文件导入、剪贴板导入及二维码扫描（Android）。
* **`sing-box-lx` 专属特性可视化配置面板**：
  * 在标准配置基础上，提供图形化表单覆盖/注入 `sing-box-lx` 特有的参数（例如自定义传输参数、抗封锁增强字段等），无需用户手动编写复杂 JSON。
* **配置校验（Check Config）**：启用前调用 `libbox.checkConfig()` 校验 JSON 合法性，若存在字段错误，精准弹窗提示行号与错误原因。

### 3.3 实时日志（Logs）
* 接入 `libbox` 日志回调接口，支持按级别过滤（Trace / Debug / Info / Warn / Error）、关键字搜索、暂停滚动及一键导出/复制日志文本。

### 3.4 系统设置（Settings）
* 内核版本信息展示（显示 `sing-box-lx` 版本号及 Go 编译版本）。
* DNS 劫持设置、IPv6 开关、绕过局域网及中国大陆 IP（GeoIP / Rule-Set 自动更新配置）。

---

## 4. 技术实现规范与关键约束（AI 编码准则）

> **给 AI 的强制指令**：在生成任何代码时，必须严格遵守以下技术栈与底层约束，禁止擅自引入未声明的第三方重型框架。

### 4.1 Android 端技术规范 (`android/`)
* **开发语言与 UI**：Kotlin 1.9+，Jetpack Compose（Material 3 规范），单 Activity 架构 + Navigation Compose。
* **最小支持版本**：`minSdk = 26` (Android 8.0)，`targetSdk = 34` (Android 14)。
* **核心底层对接**：
  * 必须实现 `io.nekohasekai.libbox.PlatformInterface` 接口，处理 `openTun(options: TunOptions): Int`（将 `VpnService.Builder` 建立的 `ParcelFileDescriptor.detachFd()` 返回给 Go 内核）。
  * VPN 服务需继承 `android.net.VpnService`，并在 `AndroidManifest.xml` 中声明 `android.permission.FOREGROUND_SERVICE_SPECIAL_USE` 以适配 Android 14+ 后台保活。
  * 本地存储使用 `Room`（保存 Profile 元数据）与 `DataStore`（保存用户偏好设置）。

### 4.2 macOS 端技术规范 (`macos/`)
* **开发语言与 UI**：Swift 5.9+，SwiftUI，支持 macOS 13.0 (Ventura) 及以上版本。
* **界面形态**：支持 Dock 隐藏模式，内置 `MenuBarExtra` 菜单栏常驻弹窗，可直接在菜单栏开关代理和切换节点。
* **双运行模式兼容（关键约束）**：
  * **模式 A（NetworkExtension 模式）**：主 App 通过 `NETunnelProviderManager` 控制 `PacketTunnelProvider` 扩展加载 `Libbox.xcframework`（适用于已配置 Developer ID 证书与 NetworkExtension Entitlements 的环境）。
  * **模式 B（无签名兼容/子进程模式）**：当未配置企业/付费开发者签名时，主 App 直接通过 `Process()` 启动内置的 `sing-box-lx` 命令行二进制文件，并通过 macOS `networksetup` 命令配置系统 HTTP/SOCKS 代理。AI 需在代码层面同时预留这两种引擎控制器（遵循统一的 `CoreEngineProtocol` 协议）。

---

## 5. 分阶段开发执行计划（AI 交互路线图）

请按照以下 **5 个阶段** 依次向 AI 下达指令。**每完成一个阶段并验证无误后，再开启下一个对话/阶段**，避免上下文过长导致代码遗漏。

### 阶段一：内核接口梳理与配置 Schema 定义 (`shared/`)
* **输入给 AI 的材料**：`sing-box-lx` 仓库中修改过的 Go 文件（或新增特性的配置示例/README）。
* **任务目标**：
  1. 提取 `sing-box-lx` 相比原版新增的所有 JSON 配置字段、类型、取值范围及默认值。
  2. 生成 `shared/schema/lx-features.json` 与 `shared/templates/base-config.json`。
  3. 评估是否需要在 `sing-box-lx/experimental/libbox` 中补充辅助导出函数；若需要，生成独立的 `lx_bridge.go` 文件（不修改上游原有文件）。

### 阶段二：云端内核编译流水线搭建 (`.github/workflows/build-libbox.yml`)
* **任务目标**：
  1. 编写 GitHub Actions 脚本，自动拉取 `YourName/sing-box-lx` 指定 Tag。
  2. 配置 Go 与 `gomobile` / `gobind` 环境，执行官方 `libbox` 编译命令，生成 `libbox.aar`（Android）和 `Libbox.xcframework`（macOS）以及 macOS 独立二进制 `sing-box-lx-darwin-universal`。
  3. 将产物自动上传至 GitHub Release 或 Workflow Artifacts，供后续双端构建直接下载。

### 阶段三：Android 客户端完整工程生成 (`android/`)
* **输入给 AI 的材料**：阶段一生成的 `shared/` 文件 + `libbox` 的 Java/Kotlin 接口签名。
* **任务目标**：
  1. 生成完整的 Gradle 构建配置（`settings.gradle.kts`、`app/build.gradle.kts`），配置引入 `libs/libbox.aar`。
  2. 实现核心服务层：`BoxVpnService.kt`、`BoxPlatformInterface.kt`、`CommandClientManager.kt`。
  3. 实现配置管理层：订阅下载器、JSON 合并注入器（将 `lx-features` 表单值合并入基础配置）。
  4. 实现 Jetpack Compose UI 层：Dashboard、Profiles（含 LX 特性设置页）、Logs、Settings 四个核心页面。
  5. 生成 `.github/workflows/build-android.yml` 并触发云端编译出首个可安装 `.apk`。

### 阶段四：macOS 客户端完整工程生成 (`macos/`)
* **输入给 AI 的材料**：阶段一生成的 `shared/` 文件 + `Libbox.xcframework` 头文件。
* **任务目标**：
  1. 生成工程目录结构及 `project.yml`（推荐使用 **XcodeGen** 规范，方便 CI 环境一键生成 `.xcodeproj` 工程文件，无需手动维护复杂的 Xcode XML 配置）。
  2. 实现引擎抽象层 `CoreEngineProtocol`：同时实现 `SubprocessEngine`（免签名子进程 + 系统代理，开箱即用）与 `PacketTunnelEngine`（TUN 虚拟网卡扩展）。
  3. 实现 SwiftUI 界面层：`MenuBarExtra` 顶栏快速控制面板、主窗口（Dashboard / Profiles / LX 特性配置 / Logs）。
  4. 生成 `.github/workflows/build-macos.yml`，利用 `xcodegen` + `xcodebuild` 自动编译并打包输出 `.dmg`。

### 阶段五：双端联调、上游同步演练与打包发布
* **任务目标**：
  1. 使用真实包含 `sing-box-lx` 新特性的节点配置，在 Android 真机与 macOS 设备上进行连通性、分流规则、内存占用及断网重连测试。
  2. 演练一次上游 `Leadaxe/sing-box-lx` 仓库更新后的 `git rebase upstream/main` -> 打新 Tag -> 自动触发双端新版构建的全流程。

---

## 6. 快捷启动提示词（复制以下内容发送给 AI 即可开始阶段一）

```text
请严格遵循上述《sing-box-lx 双端客户端产品开发说明书》的架构规范。
现在我们开始【阶段一：内核接口梳理与配置 Schema 定义】。
以下是 sing-box-lx 新增特性的相关代码/说明：
[在此粘贴 sing-box-lx 的 README 或新增特性的 Go 结构体代码]

请你完成：
1. 整理出所有新增配置项的字段名、数据类型、默认值及中文说明；
2. 生成 shared/schema/lx-features.json 和 shared/templates/base-config.json 的完整文件内容；
3. 检查现有 experimental/libbox 是否已包含启动、重载配置、获取日志和实时流量的接口，如果缺失，请给出独立文件 lx_bridge.go 的实现代码。
```