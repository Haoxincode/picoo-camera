# RFC：四端 UI 迁移至 `longbridge/nsh` 架构调研与可行性评估

- **文档状态**：Research / RFC（待评审与 Spike 验证）
- **调研基准日期**：2026-12-23
- **适用边界**：本文档属于 `docs/research/` 调研与提案记录，**不直接定义产品行为，也不替代现行 Architecture 契约**。在 4 个硬性 Go/No-Go Spike 验证通过并经团队评审批准前，现行产品基线继续以 [ARCH-PICOO-UI-001](../design-specs/architecture/0009-desktop-gpui-mobile-native-ui-boundary.md)、[ARCH-PICOO-UI-002](../design-specs/architecture/0010-cross-platform-design-system-boundary.md)、[ARCH-PICOO-RUNTIME-001](../design-specs/architecture/0011-runtime-state-and-performance-boundary.md) 及 [ARCH-PICOO-MEDIA-002](../design-specs/architecture/0012-native-media-multi-output-boundary.md) 为准。

## 关联规范与仓库事实源

- [ARCH-PICOO-STACK-001：Rust Core 与 Monorepo / xtask 边界](../design-specs/architecture/0001-rust-core-monorepo-boundary.md)
- [ARCH-PICOO-VCAM-001：虚拟摄像头平台边界](../design-specs/architecture/0007-virtual-camera-platform-boundary.md)
- [ARCH-PICOO-UI-001：桌面 GPUI 与手机原生 UI 边界](../design-specs/architecture/0009-desktop-gpui-mobile-native-ui-boundary.md)
- [ARCH-PICOO-UI-002：跨端视觉语义、原生适配与 Icon 边界](../design-specs/architecture/0010-cross-platform-design-system-boundary.md)
- [ARCH-PICOO-RUNTIME-001：显式状态、媒体所有权与性能边界](../design-specs/architecture/0011-runtime-state-and-performance-boundary.md)
- [ARCH-PICOO-MEDIA-002：原生媒体与独立多输出边界](../design-specs/architecture/0012-native-media-multi-output-boundary.md)
- [CI 与跨平台构建基线](../development/ci-and-build.md)
- [Apple GPU 渲染与表面合同研究](next-apple-gpu.md) · [Windows GPU 渲染与表面合同研究](next-windows-gpu.md)

---

## 1. 背景与决策动因

当前 Picoo Camera 已经在 Rust Core 侧建立起高度统一的跨端底座（20 个核心 `picoo-*` crate 统一覆盖协议、传输、配对、发现、会话、抖动缓冲、码率控制、媒体解码、GPU 适配、诊断与模拟测试），但在 UI 层仍分裂为 **3 套独立技术栈**：

| 目标端 | 现行 UI 技术栈 | 仓库现状（截至 2026-12-23） | 额外维护负担 |
| --- | --- | --- | --- |
| macOS / Windows Receiver | `gpui-kit 0.7.0`（Rust） | `apps/desktop/src/gpui/*.rs` 约 7,236 行（占 `apps/desktop/src/` 总计 ~14,213 行的一半以上） | 需在 `Cargo.toml` 通过 `[patch.crates-io]` 长期维护 3 个本地 fork（`vendor/gpui`、`vendor/gpui-apple`、`vendor/gpui-windows`）以承接原生视频表面与 GPU 完成回调 |
| Android Sender | Jetpack Compose（Kotlin） | `apps/android/.../ui/**/*.kt` 约 5,467 行（与 `media/` 约 2,703 行分层） | 独立维护 MaterialTheme / `CompositionLocal`、Reicon Vector Drawable 与页面状态绑定 |
| iOS Sender | SwiftUI + Swift 6 Observation | `apps/ios/PicooCamera/` 中 UI/ViewModel 约 1,993 行（`ContentView.swift`、`PicooDesignSystem.swift`、`SenderAppModel.swift` 等） | 独立维护 Asset Catalog / Environment 语义封装，且功能与样式需持续追齐桌面与 Android |

这种三栈并存的现状正在产生四项不断放大的工程成本：

1. **跨端视觉与交互重复实现及语义漂移**：尽管 [ARCH-PICOO-UI-002](../design-specs/architecture/0010-cross-platform-design-system-boundary.md) 确立了三层共享 Token 与 `assets/icons/reicon/*.svg` 唯一矢量事实源，但每次页面改版、状态文案调整、诊断信息增补或交互微调，仍须分别在 Rust（GPUI）、Kotlin（Compose）与 Swift（SwiftUI）三处独立编码、三处适配主题与无障碍语义、三处回归验证。
2. **极重的编译与验证反馈环**：桌面端改一行间距或色值即触发 Rust / GPUI 链接；Android 改样式触发 Gradle；iOS 改样式触发 Xcode；且日常开发机为 Apple Silicon macOS，Windows 桌面 UI 改动无法在本机直接运行确认，必须推送至 `windows-latest` CI runner 才能看到编译与打包结果（见 [ci-and-build.md](../development/ci-and-build.md)）。
3. **无法在轻量机器与 AI Agent 环境中低成本快速迭代 UI**：在 2C/4G 容器或轻量云主机上，既跑不动全量 Rust + GPUI + Xcode + Android SDK 工具链，也缺少脱离重编译即可实时预览与无头测试的 UI 迭代闭环。
4. **上游 GPUI fork 维护债**：桌面端为打通 macOS `CVPixelBuffer` Metal 完成回调与 Windows `Direct3DSurfaceSource::with_read` 共享纹理读缝（`apps/desktop/src/preview_pipeline/macos_surface.rs`、`windows_surface.rs`），不得不锁定 `gpui-kit 0.7.0` 并通过 `[patch.crates-io]` 维护三份 `gpui-pre 0.3.7` fork。每次上游升级都必须重新核对公共视频表面、Windows renderer 与 Apple renderer。

基于 [AGENTS.md](../../AGENTS.md) 的「成熟生态优先」原则——“已有自研或既有选型不构成继续保留的理由；若成熟生态能以更低长期维护成本满足同一契约，应先核对版本、维护状态、许可、平台支持、性能特征与架构边界再做决策”——我们针对 `gpui-kit` 同团队推出的四端原生界面框架 `longbridge/nsh` 展开一手源码与社区调研。

---

## 2. 上游 `longbridge/nsh` 一手调研证据（截至 2026-12-23）

### 2.1 项目定位、技术架构与生态现状

| 核对项 | 实测事实（截至 2026-12-23） | 对 Picoo 的适用性判断 |
| --- | --- | --- |
| 仓库与维护者 | `longbridge/nsh`（Native Shell），由 `gpui-kit` 同一核心团队（长桥）维护 | 工程审美与工具链思路与 Picoo 现行桌面选型同源，沟通语境一致 |
| 版本与活跃度 | `v0.10.1` / nightly `58f2f64`，5,467 Stars，迭代活跃 | 仍处于 `0.x` 演进阶段，API 与平台适配存在破坏性变更风险，必须钉扎版本 |
| 许可证 | Apache-2.0 | 与 Picoo 仓库 `MIT OR Apache-2.0` 完全兼容 |
| 渲染与布局引擎 | Rust 核心细粒度响应式信号（fine-grained signals）+ Taffy 布局引擎 + 四端系统原生视图（macOS AppKit / Windows Win32+Direct2D / iOS UIKit / Android Native View） | 与 WebView/Electron/Flutter 自绘不同，直接驱动四端原生控件树，天然保留平台字体、输入法与辅助功能语义，且覆盖 Picoo 全部 4 个目标平台 |
| 开发模式 | 支持 **TSX + Tailwind（Rolldown 打包 → QuickJS 字节码）+ `nshm`（Rust 原生模块）**，亦支持 **纯 Rust 写 UI** | TSX 模式具备毫秒热重载与无头 `nsh test` 能力，直击编译反馈环痛点 |

### 2.2 上游已明确关闭/定调的关键 Issue（避免重复提单）

在规划集成边界前，已核对上游关于视频流、相机与 GPU 上下文的核心历史 Issue，明确 NSH 内核“做什么 / 坚决不做什么”：

1. **`#1465`（关联 PR `#1802`，已关闭）— 拒绝内置 `HostStream` 媒体管线**
   - 维护者 `@huacnlee` 明确拒绝在 NSH 内核引入 `HostStream` 实时视频流协议与解码/纹理管线；
   - 官方裁定：宿主推送的实时视频画面统一通过 **`nativeComponent()`** 承载，视频生产、GPU 纹理交接与刷新节拍由应用原生层自治，NSH 仅负责该原生视图节点的布局、裁剪、可见性与 z-order。
   - **对 Picoo 的意义**：与 [ARCH-PICOO-UI-001](../design-specs/architecture/0009-desktop-gpui-mobile-native-ui-boundary.md) 和 [ARCH-PICOO-MEDIA-002](../design-specs/architecture/0012-native-media-multi-output-boundary.md) 中“UI 层绝不拥有解码器与媒体管线”的红线天然契合；无需也绝不向上游重复申请 `HostStream`。
2. **`#5952`（已关闭）— 拒绝 `getUserMedia()` / `MediaStream`**
   - 上游明确拒绝在 NSH 中模拟 Web 标准的 `getUserMedia()` / `MediaStream`；
   - 官方裁定：实时相机与麦克风采集属于业务 App 侧的 **`nshm` 原生扩展**，只有当 `nshm` 与原生视图插槽无法覆盖的具体底座缺口被证实，才应提出最小化 Issue。
   - **对 Picoo 的意义**：iOS `AVFoundation`/`VideoToolbox` 与 Android `Camera2`/`MediaCodec` 采集编码引擎继续留在原生层，由极薄的 `nshm` 暴露控制命令与状态快照。
3. **`#3136`（已关闭）— `nsh-extra::camera` 仅限静态拍照选图**
   - `nsh-extra::camera` 仅封装系统拍照/相册选图（输出静态 JPEG），**不包含**实时取景流、曝光/焦距控制与硬件视频编码，完全不适用于 Picoo Sender。
4. **近期关键进展与在研 Issue**
   - **`#3834`（已合并）**：原生组件集成与生命周期管理的关键底座能力已并入主线；
   - **`#6720`（讨论中）**：Windows 平台 DirectComposition 合成叠加与上层视图交互仍在演进，直接决定 Windows Receiver 中弹窗/Popover 覆盖在实时视频层之上是否无遮挡、无闪烁（列为 Spike 2 核心门禁）；
   - **`#7162`**：`GpuContext` 暴露 `&wgpu::Adapter` / `&wgpu::Instance` 的接口推进，为需要共享底层 GPU 适配器信息的场景提供参考（Picoo 现行 D3D11/Metal 零拷贝路径优先使用各平台原生表面，不强绑定 `wgpu`）。

---

## 3. 目标架构边界

为防止迁移演变为推倒重写，必须严格区分 **100% 原样保留的底层资产**、**四端统一迁入 NSH 的 UI 层**，以及 **四端零拷贝实时视频表面插槽（`nativeComponent`）**。

```mermaid
flowchart TB
  subgraph NSH["四端统一 NSH UI 层（TSX + nsh/base + Picoo 皮肤）"]
    Screens["桌面页面 / 移动端页面与 Sheet / HUD"]
    Tokens["三层语义 Token（Control context / Camera context）+ Reicon SVG"]
    Tray["桌面系统托盘（nsh/desktop）与无障碍语义"]
  end

  subgraph Bridge["极薄桥接与原生视图插槽"]
    NSHM["nshm 原生模块（命令转发 + 100ms 节流只读快照）"]
    Slot["nativeComponent('picoo.video_surface')（布局/裁剪/z-order）"]
  end

  subgraph Core["100% 原样保留：Rust Core（20 crates）+ 平台媒体/虚摄引擎"]
    Runtime["ARCH-PICOO-RUNTIME-001 单线程 Owner / 纯 Reducer / FrameBus"]
    GPU["picoo-gpu（AppleRenderer / WindowsRenderer / 3 槽池）"]
    VCam["macOS CMIO .systemextension / Windows MF VCam DLL"]
    MobileMedia["iOS AVFoundation+VideoToolbox / Android Camera2+MediaCodec+EncoderReconfigurationCoordinator"]
  end

  Screens --> NSHM
  Screens --> Slot
  Tokens --> Screens
  NSHM <--> Runtime
  Runtime --> GPU
  GPU -. "60fps 零拷贝（完全绕过 QuickJS）" .-> Slot
  MobileMedia -. "本地取景零拷贝（完全绕过 QuickJS）" .-> Slot
  Runtime --> VCam
  MobileMedia <--> Runtime
```

### 3.1 100% 原样保留（不改动架构边界与实现）

- **全部 20 个 Rust Core crates**：`picoo-protocol`、`picoo-packet`、`picoo-bitstream`、`picoo-pairing`、`picoo-discovery`、`picoo-session`、`picoo-transport`、`picoo-jitter`、`picoo-rate-control`、`picoo-metrics`、`picoo-media-decode`、`picoo-recording`、`picoo-diagnostics`、`picoo-frame-hub`、`picoo-gpu`、`picoo-sender`、`picoo-receiver`、`picoo-ffi`、`picoo-testkit`、`picoo-sim`（以及 `xtask` 与 Windows VCam 的 `mf-source`、`ring-reader`）。
- **运行时状态与并发所有权（[ARCH-PICOO-RUNTIME-001](../design-specs/architecture/0011-runtime-state-and-performance-boundary.md)）**：
  - 每会话专用单线程 owner、正交 `ReceiverState` 与纯 `reduce()`；
  - 有界非阻塞命令邮箱、100ms 节流且内容不变时复用的 `Arc<ReceiverSnapshot>`；
  - `FrameBus` / `LatestFrameStore`、`MediaScheduler`、`picoo-sim` 离散事件测试体系；
  - `ReceiverRuntimeAdapter` 保持 `!Send` 并在 owner 线程构造，不因接入 NSH 而引入宽泛 `unsafe impl Send`。
- **四端系统级媒体与虚拟摄像头引擎**：
  - **macOS**：`extensions/macos-camera-extension`（Swift 6 CMIO `.systemextension`、三槽 `CMSimpleQueue`、宿主签名 ID 校验）与 `apps/desktop/src/macos_system_extension.rs`；
  - **Windows**：`extensions/windows-virtual-camera/mf-source` & `ring-reader`（MF Virtual Camera COM DLL、`GpuNative` 共享句柄与 `CpuBridge` Shared Frame Ring）、`apps/desktop/src/vcam_register.rs`；
  - **iOS**：`AVFoundation` + `VideoToolbox` 采集硬编引擎（`CameraCapture.swift`、`VideoEncoder*.swift`、`SenderMediaPipeline.swift`、`SenderEncoderApplyCoordinator.swift`、`PicooSenderSession.swift`）；
  - **Android**：`Camera2` + `MediaCodec` 采集硬编引擎、`EncoderReconfigurationCoordinator`、`Camera2DeviceSession`、`CameraEncodingCompositor` 及 `StreamingForegroundService`。

### 3.2 四端统一迁入 NSH（TSX + `nsh/base` + Picoo 视觉皮肤）

- **桌面端全部业务页面**（严格承接 [ARCH-PICOO-UI-001](../design-specs/architecture/0009-desktop-gpui-mobile-native-ui-boundary.md) 范围）：
  - 首次启动页、等待连接页（局域网 `IP:端口`、虚拟摄像头 Ready 状态、六位配对短码、可信设备卡片与自动接受开关）、直播页（单行命令/状态顶栏 + 占满剩余空间的 16:9 `VideoSurface` + 左上角唯一 `Live` 标记 + 连接详情 Popover）、网络页运行诊断（近 10 分钟有界摘要，严格区分“无样本”与“零丢失”）、虚拟摄像头页（状态/安装/激活/修复/占位图）、通用设置页（电脑名称/关闭后后台运行/登录时启动，保持 Windows 托盘与 macOS Dock 文案隔离）、帮助页诊断区（日志级别与脱敏导出）、关于页（三字段版本号 `0.1.<PICOO_BUILD_NUMBER>`）；
  - 导航与窗口契约：`204px` 展开 / `48px` 折叠 Sidebar 裁剪过渡、`1440×900` 默认与最小窗口边界、Windows 无边框标题行集成与 macOS 交通灯安全行。
- **移动端全部业务页面**：
  - 相机主页面优先壳层（连接状态胶囊、沉浸式取景空间、曝光/镜像/切换镜头/分辨率/安全断开 HUD）；
  - 覆盖在相机层之上的原生 Sheet/Overlay：设备发现列表（Available Computers）、手动 IP 直连、配对短码确认；
  - 独立设置页（自动直连、画质、已信任设备管理与权限状态）。
- **设计系统与双上下文主题隔离（承接 [ARCH-PICOO-UI-002](../design-specs/architecture/0010-cross-platform-design-system-boundary.md)）**：
  - 三层 Token（Primitive → Semantic → Component）与单一矢量图标事实源 `assets/icons/reicon/*.svg` 收敛为一处维护；
  - **移动端双上下文隔离**：**Control context**（设备发现、手动连接、配对、设置）严格跟随系统浅色/深色；**Camera context**（实时取景与 HUD）强制使用专用 `camera.*` 深色语义 Token，绝不向应用级注入强制深色；桌面端默认 Picoo Light 并支持切换 Picoo Dark；
  - **规范修订前置声明**：现行 [ARCH-PICOO-UI-002](../design-specs/architecture/0010-cross-platform-design-system-boundary.md) 明确写有“不采用：运行时共享 Tailwind 或跨端 UI Framework”。若本 RFC 通过 Spike 验证并决定落地，必须同步修订 `ARCH-PICOO-UI-001` 与 `ARCH-PICOO-UI-002`：保留“按设备窗口形态与交互习惯做差异化页面组织、绝不把桌面页面等比缩放到手机”的第一性原理，将禁止项精准收窄为禁止 WebView/自绘失真框架，允许 NSH 驱动系统原生视图并共享编译期样式 Token。
- **桌面系统托盘与无障碍语义**：
  - 评估以 `nsh/desktop` 托盘能力替代 `apps/desktop/src/tray.rs`（约 24 KB 平台条件编译代码），必须满足单主线程事件循环亲和性；
  - 所有 Icon-only 控件继续保留稳定 ID、中文 Tooltip（桌面）与无障碍名称，遵循系统文字缩放与 Reduced Motion。

### 3.3 四端零拷贝实时视频表面（`nativeComponent("picoo.video_surface")`）精确契约

跨四端统一在 NSH UI 树中声明唯一自定义原生组件 `nativeComponent("picoo.video_surface")`。

**公共属性与约束契约**：
- **入参**：`surfaceId`（绑定单调 session/pipeline generation）、`fit`（桌面 `contain` / 移动端取景按安全裁切策略）、`mirror`（仅局部预览镜像语义，不篡改远端编码流）、`rotation`、`interactive`（移动端是否允许手势透传至相机对焦/变焦）。
- **不可突破的媒体红线**：绝不将视频帧字节（NV12/BGRA/RGBA）传入 QuickJS 或转换为普通图片资源；缓冲池严格有界（最多 3 帧）；渲染忙碌或缓冲满时丢弃预览帧，**绝不反压** `FrameBus`、解码器、编码器或 QUIC 会话；窗口不可见或非 Live 页时立刻停止 preview demand。

| 平台与角色 | 底层原生宿主视图 / 合成对象 | 零拷贝数据路径与关键技术细节 | 与现行代码及规范的衔接 |
| --- | --- | --- | --- |
| **macOS Receiver** | `NSView` 挂载 `AVSampleBufferDisplayLayer`（首选）或 `CAMetalLayer` | `FrameBus` → `picoo-gpu` `AppleRenderer`（最多 3 槽 IOSurface-backed `CVPixelBuffer`）直接送入 `AVSampleBufferDisplayLayer`（通过 `CMSampleBuffer` 包装）或 `CAMetalLayer`；由系统 compositor 直接上屏。若采用 `AVSampleBufferDisplayLayer` 且保留 `420v` BT.709 limited 色彩附件，有望消除现行 `apps/desktop/src/preview_pipeline/macos_surface.rs` 为迎合 GPUI Metal shader 而做的 `OutputColor::Bt601Full` 色彩矩阵转换 | 严格维持 `ARCH-PICOO-UI-001` / `ARCH-PICOO-MEDIA-002` 最多 3 帧有界缓冲与 latest-only 语义；**直接删除 `vendor/gpui-apple` fork** |
| **Windows Receiver** | `NativeComponent::visual(&IDCompositionDesktopDevice) -> IDCompositionVisual2` + `placed()` | 在 NSH 提供的 DirectComposition 设备上创建自有 `IDCompositionVisual2` 并绑定 `IDXGISwapChain1`（`CreateSwapChainForComposition`），消费 `picoo-gpu` `WindowsRenderer` 输出的 D3D11 纹理，通过 `WindowsDisplayReader` / `WindowsDisplayImage` 的 NT shared keyed-mutex 读取并 `Present`。采用 DirectComposition visual 而非传统子 `HWND`，从根源上消除 Win32 **airspace 问题**（防止视频层硬遮挡上层 Dialog/Popover/Toast） | 延续 `apps/desktop/src/preview_pipeline/windows_surface.rs` 中 `Direct3DSurfaceSource::with_read` 的 `PreviewDiagnostics` 阶段统计（`DrawAttempted` / `TextureReadAcquired` / `DrawSubmitted` / `DrawBusy` / `DrawFailed`）与 GPU lease 机制；**直接删除 `vendor/gpui-windows` fork**；须按 `#6720` 在 Spike 2 实测叠加层 z-order |
| **iOS Sender** | `UIView` + `AVCaptureVideoPreviewLayer` | 直接复用现有 `apps/ios/PicooCamera/CameraCapture.swift` 创建的 `AVCaptureVideoPreviewLayer`，挂载到 `nativeComponent` 托管的 `UIView.layer` 上；`AVCaptureSession` 同步输出至预览层与 `VideoEncoder`（VideoToolbox）硬编管线，零帧进入 JS | 需精确设计 `UIView` 与上层 NSH 透明 HUD 的命中测试（hit-test）与手势透传（点击对焦/曝光调节/双指变焦不与 HUD 按钮冲突），并与 `CaptureRotationIntent` 保持横竖屏旋转同步 |
| **Android Sender** | `android.view.View`（重点辨析 `TextureView` vs `SurfaceView`） | Camera2 `CaptureSession` 并行向“预览 `Surface`”与“`MediaCodec` 硬编输入 `Surface`（或 `CameraEncodingCompositor` GL 管线）”输出帧；预览视图销毁时编码与推流继续运行（沿用 `Camera2DeviceSession.kt` 已有保护），零帧经过 NSH/QuickJS | 详见下方 `TextureView` vs `SurfaceView` 专项辨析 |

#### Android 预览表面：`TextureView` vs `SurfaceView` 架构取舍

现行 Android Compose 实现（`apps/android/app/src/main/kotlin/com/picoo/camera/ui/CameraPreviewSurface.kt`）采用自定义 `CameraPreviewTextureView`（继承自 `TextureView`），并通过 `applyCameraTransform` 处理中心裁剪、旋转与本地镜像。迁入 NSH `nativeComponent` 后，两者权衡如下：

| 对比维度 | `TextureView`（现行方案，默认优先基线） | `SurfaceView`（可选低延迟备选） |
| --- | --- | --- |
| 与 NSH 透明 HUD / Sheet 叠加 | 作为标准 View 树节点参与硬件加速合成，透明 HUD、圆角、Sheet 滑入滑出动画与 z-order 天然正确，无黑边错位 | 独立于 View 树由 SurfaceFlinger 在窗口下方“打洞”合成；在 NSH 透明浮层动画、圆角裁剪或布局位移动效中极易出现残影、闪烁或 z-order 错位 |
| 旋转与本地镜像变换 | 直接复用现有 `Matrix`（`applyCameraTransform` / `needsTextureViewMirror`），与远端编码流镜像完全解耦 | 不支持通用 View `Matrix` 变换，需额外依赖 Surface/GL 管线才能实现独立本地镜像 |
| 显示延迟与功耗 | 经一次 `SurfaceTexture` → GPU 纹理合成，增加约 1 帧本地显示延迟与轻微 GPU 合成开销 | 可走硬件合成器（HWC Overlay），本地预览延迟略低、功耗略优 |
| 对 `MediaCodec` 硬编推流的影响 | **零影响**（Camera2 并行输出至独立编码 Surface，不经 `TextureView` 读取像素） | **零影响**（同左） |

**建议策略**：Spike 3 以 **`TextureView` 为默认基线**，验证在 NSH `NshView` 中与透明 HUD、横竖屏旋转及 Sheet 动效的完整性，同时在真机上对比 `SurfaceView` 的延迟与功耗差值；仅当 `TextureView` 实测功耗或热降频不可接受、且 `SurfaceView` 叠加缺陷被完全验证可控时，才切换至 `SurfaceView`。

---

## 4. CPU 与内存占用深度评估

### 4.1 跨技术栈资源模型对比

| 维度 | 现行三栈（GPUI 0.7 + SwiftUI + Compose） | NSH（TSX + QuickJS 字节码 + `nshm`） | NSH（纯 Rust 模式） |
| --- | --- | --- | --- |
| 桌面 UI 壳层私有内存 | 低（GPUI 自绘纹理/Atlas，常规约 30–60 MiB，随窗口缩放与字体图集波动） | 低：根据 `longbridge/nsh` 官方基准（`docs/benchmarks/linux-memory-2026-11-05.json`），私有内存 USS 约 **~37 MiB**，桌面常规应用 **20–37 MiB** | 极低：省去 QuickJS 运行时与字节码堆，约减少 3–8 MiB |
| 增量更新机制 | GPUI 保留状态并重绘脏元素；SwiftUI/Compose 做视图树 diff / 重组 | 据 `docs/dev/performance.md`，细粒度信号依赖图直接将变更路由到目标原生属性，**微秒级更新**，跳过全树 diff 与全树 Taffy 重排 | 同左（无 JS 边界序列化开销） |
| 桌面后台托盘态 CPU | 窗口隐藏时无渲染，但仍维持事件循环与状态轮询防抖 | 无可见窗口时渲染与布局完全休眠，UI 线程 **近 0% CPU** | 近 0% CPU |
| 60fps 直播态 UI 线程负载 | 仅消费 latest-only 表面并按 16ms/快照刷新文字指标 | **60fps 视频帧 100% 绕过 QuickJS**，由 `nativeComponent` 原生刷新；仅通过 `nshm` 每秒推送 **1–2 次** 低频指标快照（对齐 [ARCH-PICOO-RUNTIME-001](../design-specs/architecture/0011-runtime-state-and-performance-boundary.md) 100ms 节流 `Arc<ReceiverSnapshot>`） | 同左，快照零序列化直传 |
| 移动端包体与内存增量 | 零额外运行时依赖 | 移动端引入 NSH Rust 核 + QuickJS + Taffy 动态/静态库，预计带来数 MB 安装包增量与十余 MiB 运行期内存增量（需在 Spike 3/4 实测） | 省去 QuickJS，仍需引入 NSH Rust 核 + Taffy |

### 4.2 `picoo-camera` 真实运行期资源占比拆解

评估 UI 框架开销必须放在 Picoo 的真实媒体负载下审视，避免“为 UI 节省 5 MiB 却忽略媒体主干”的局部优化误区：

1. **媒体与虚摄管线才是运行期内存大头（约 40–100 MB，有界）**：
   - 桌面 Receiver 处于 1080p60 直播且同时驱动虚拟摄像头与预览时，主要内存消耗集中在：硬件解码器（VideoToolbox / MF DXVA）参考帧池、FrameBus 活跃 `NativeVideoFrame`、`picoo-gpu` 三槽输出纹理池（Preview + VCam 各有界 3 槽）、以及 Windows Shared Frame Ring / macOS CMIO 三槽队列。这部分内存随 1080p60 规格刚性存在，与采用 GPUI 还是 NSH 无关。
2. **NSH UI 壳层占比极低且可控**：
   - 在桌面端，NSH 的 20–37 MiB 私有内存与现行 GPUI 处于同一量级（比 Electron 方案低一个数量级），完全不会成为内存瓶颈；
   - 在 QuickJS 侧，由于不承载视频帧、不持有历史帧队列、不执行音视频或网络轮询，仅在连接状态变化或每 500ms–1000ms 接收一次精简 JSON/结构化指标快照（设备名、帧率、码率、RTT/延迟、网络质量等级、VCam 状态），QuickJS 堆规模极小且几乎不触发可感知 GC 停顿。
3. **后台托盘态零浪费**：
   - 关闭主窗口转入后台运行（`ARCH-PICOO-UI-001` 通用设置）后，Preview demand 立即归零，NSH 窗口与视频表面销毁，仅 Rust Core 单线程 owner 与 VCam 输出按需工作，UI 层 CPU 占用收敛至接近 `0%`。

---

## 5. 开发体验、编译链路与「小机器跑纯 TSX 迭代」可行性分析

引入 NSH TSX 模式最核心的工程价值，在于把 **低频变动的原生宿主壳** 与 **高频变动的业务 UI 代码** 彻底解耦：

### 5.1 双层开发模型：固定宿主壳 vs 日常纯 TSX 迭代

| 层级 | 包含内容 | 变更频率 | 所需工具链与机器规格 | 典型单次反馈耗时 |
| --- | --- | --- | --- | --- |
| **L1：固定宿主壳（Dev Host Shell）** | 20 个 Rust Core crates + 平台媒体/VCam + `nshm` 桥接 + `nativeComponent("picoo.video_surface")` + NSH 原生宿主 | 低频（仅在改协议/媒体/原生插槽/升 NSH 时重编） | Apple Silicon Mac / Windows 物理机或 GitHub Actions CI（`cargo` + MSVC/Xcode/NDK） | 分钟级（由 CI 缓存预编产出，供日常开发复用） |
| **L2：日常 UI 层（纯 TSX）** | 全部桌面/移动端页面布局、三层设计 Token、Reicon 语义封装、交互状态流、诊断面板展示、托盘文案与无头 UI 测试 | 高频（日常 70%+ 产品迭代与视觉走查） | **零 `cargo`、零 Xcode、零 Gradle**；仅需 Node/Bun + NSH CLI（Rolldown 打包 + `nsh dev` 热重载 + 无头 `nsh test`）；**2C / 4G 轻量机或容器化 AI Agent 即可流畅运行** | 毫秒至秒级 |

**轻量机 / AI Agent 闭环可行性**：
- 只要为 `nshm` 提供一套确定性的 **Mock 快照驱动**（复用 `ReceiverSnapshot` / `SenderHomeState` 的 JSON schema，模拟首次启动、等待连接、六位配对码、1080p60 直播、网络劣化、VCam 未激活、身份损坏恢复等全部产品状态），AI Agent 或前端开发者即可在 **2C/4G 轻量环境** 中完成「修改 TSX → Rolldown 毫秒打包 → 运行无头 `nsh test` 断言布局/无障碍/状态迁移」的完整闭环，彻底摆脱“改一个按钮间距也要在 Mac 上重编 Rust + Android Gradle + Xcode、再推 Windows CI 等 15 分钟”的困境。

### 5.2 诚实边界：哪些场景仍必须触发 `cargo` 与原生 SDK

必须明确指出，NSH **不是**免去原生编译的银弹。以下 5 类变更仍必须进入完整 Rust / 平台 SDK 编译链路：

1. **修改 Rust Core 任意 crate**（协议字段、会话状态机、解码/抖动/码率算法、诊断导出结构等）；
2. **新增或变更 `nshm` 桥接接口**（新增命令、修改快照数据结构字段或事件通道）；
3. **修改 `nativeComponent("picoo.video_surface")` 实现**（macOS `NSView`、Windows DirectComposition/D3D11、iOS `AVCaptureVideoPreviewLayer`、Android `TextureView`/`SurfaceView`）；
4. **升级 `longbridge/nsh` 版本或修改平台元数据**（`Info.plist`、entitlements、`AndroidManifest.xml`、Windows MSI WiX 配置）；
5. **正式构建、代码签名、公证与全平台发布验证**（必须按 [ci-and-build.md](../development/ci-and-build.md) 走 `cargo xtask` 与 GitHub Actions 四平台矩阵）。

### 5.3 Windows 构建与 CI 现实约束

结合上游工程实践与 Picoo 现行 Windows CI（`.github/workflows/ci.yml`）：

- NSH Windows 宿主深度依赖 `windows` crate（Win32 + Direct2D + DirectComposition）及 QuickJS C 绑定，编译期需要：
  - **`RUST_MIN_STACK=256MB`**（防止大型 Win32/COM 绑定在 rustc 期间触发栈溢出）；
  - 完整 **MSVC 构建工具链** + **LLVM `libclang`**（`bindgen` / QuickJS 原生编译依赖）；
- **保持跨平台红线**：不在 macOS 或 Linux 上交叉编译 Windows Receiver，继续由 `windows-latest` runner 与 `Swatinem/rust-cache` v2.9.2（以及专用 self-hosted Win11 VCam runner）承担原生编译与打包验证；
- 需要在 Spike 2 & Spike 4 中重点测量引入 NSH 后 `windows-latest` 冷/暖缓存编译时间、缓存体积与磁盘占用，防止拖垮现有 PR 反馈速度。

---

## 6. 三种架构路线对比与权衡矩阵

### 6.1 宏观架构路线对比

| 评估维度 | 方案 A：四端全面迁至 NSH（TSX + `nshm`） | 方案 B：渐进式（先迁桌面双端，移动端待验证后再迁或暂留原生） | 方案 C：维持现状（`gpui-kit 0.7` + SwiftUI + Compose） |
| --- | --- | --- | --- |
| **跨端 UI 栈数量** | **1 套**（四端统一 NSH TSX） | 初期 **3 套 → 桌面替换 GPUI**，后续按 Spike 3 结果决定是否收敛为 1 套 | 长期维持 **3 套**（GPUI + SwiftUI + Compose） |
| **消除 `vendor/gpui*` 维护债** | ✅ 彻底移除 3 个本地 GPUI fork | ✅ 优先彻底移除 3 个本地 GPUI fork | ❌ 长期背负 3 个 fork 与上游合并冲突 |
| **跨端视觉与 Token 一致性** | 最高（单一三层 Token 与 Reicon 源码，四端同源） | 桌面双端先获原生视图与热重载；移动端仍暂靠 `ARCH-PICOO-UI-002` 人工对齐 | 靠人工三端同步，长期存在漂移风险 |
| **轻量机 / Agent UI 迭代效率** | 四端均享受毫秒打包 + `nsh dev` + 无头 `nsh test` | 桌面双端最先受益（恰是 Windows 无法本机跑、编译最重的痛点） | 极慢，三端均强绑定重型原生编译链 |
| **移动端相机取景体验风险** | 中高（须完整验证 `NshAppView`/`NshView` 手势透传、安全区、折叠屏与 Android 合成功耗） | 低（桌面落地期间零扰动移动端已验证的相机/编码链路） | 最低（完全原生 SwiftUI/Compose） |
| **供应链与 `0.x` 断裂风险** | 最高（一次性将四端产品生命周期绑定至 NSH `0.x`） | 可控（风险先隔离在桌面端，移动端作为安全缓冲） | 低（SwiftUI/Compose 由 OS 厂商背书；但 `gpui-kit` 本身亦是 `0.7.0`） |
| **迁移期工程成本与回归面** | 大（需同步重写桌面 ~7.2k + Android ~5.5k + iOS ~2.0k UI，并适配四端打包/CI） | 适中（优先替换桌面 ~7.2k GPUI 并回收 3 个 fork，回归面集中于 Receiver） | 零一次性迁移成本，但持续支付三端重复开发税 |
| **CI 与安装包体积影响** | 四端均增 NSH 依赖与 TSX 构建步；移动端 APK/IPA 体积上升 | 初期仅影响 macOS/Windows job；Android/iOS 构建与包体零变化 | 无新增依赖 |

### 6.2 关键子权衡：NSH TSX 模式 vs 纯 Rust NSH 模式

若决定采用 NSH，必须明确选择编写模式：

| 对比维度 | NSH TSX + Tailwind（QuickJS 字节码）+ `nshm` | 纯 Rust NSH |
| --- | --- | --- |
| **日常 UI 迭代速度** | 毫秒级 Rolldown 打包 + `nsh dev` 热重载，**零 `cargo`** | 仍需全量 `cargo` 增量编译与原生链接 |
| **2C/4G 轻量机 / AI Agent 友好度** | 极高（可脱离 Rust/Xcode/Gradle 跑无头测试与迭代） | 差（在 Windows 上仍受 `RUST_MIN_STACK=256MB` + MSVC 约束） |
| **跨端边界复杂度** | 需维护薄 `nshm` 接口与低频快照序列化 | 直接引用 Rust Core 类型，零跨语言序列化 |
| **运行期内存与包体** | 额外增加 QuickJS 引擎（约 3–8 MiB 内存、少量二进制体积） | 零 JS 引擎开销 |
| **核心结论** | **是迁入 NSH 的核心收益来源**：同时解决“多栈分裂”与“重编译反馈环”两个主痛点 | 仅解决“跨端统一原生控件”，**无法解决桌面/移动端慢编译痛点**；若只迁桌面，相对继续用 `gpui-kit` 的边际收益大幅收窄 |

### 6.3 调研组初步建议

不建议在未经真机实测前直接启动全量迁移（方案 A），也不建议在未评估 NSH 前无限期背负 3 个 `vendor/gpui*` fork 与三栈重复开发成本（方案 C）。**推荐先执行 4 个有时间盒约束的 Go/No-Go Spike（见第 7 节）**：
- 若 Spike 1 + 2 绿灯而 Spike 3（移动端）暴露不可接受的相机手势/合成/包体问题，采用 **方案 B**（桌面双端切换 NSH TSX，移动端保留 SwiftUI/Compose）；
- 若 Spike 1–4 全部绿灯，按 **“桌面先行收口 → 移动端跟进收敛”** 的渐进节奏走向 **方案 A**。

---

## 7. 高风险点与 4 个硬性 Go/No-Go Spike 验证门禁

> **硬性前提**：在以下 4 个 Spike 全部产出可复现的实测数据并通过门禁评审前，**不得修改 `docs/design-specs/architecture/` 下的现行契约，也不得在主线删除任何 GPUI / SwiftUI / Compose 生产代码。**

### 7.1 核心高风险清单

1. **Windows DirectComposition 叠加与交互稳定性（对应上游 `#6720`）**：视频层作为 `IDCompositionVisual2` 嵌入后，在弹出 Dialog/Popover/Tooltip、跨不同 DPI 显示器拖动、窗口最小化/恢复及快速 resize 时，若出现 z-order 反转、黑闪、裁切错位或鼠标命中丢失，将直接破坏桌面直播页核心体验。
2. **macOS `.app` 嵌入 CMIO `.systemextension` 签名与打包兼容性**：macOS Receiver 对 Bundle 结构、Hardened Runtime、`Contents/Library/SystemExtensions/` 嵌入、App Group entitlements 以及 GUI 启动态 Keychain 交互上下文有严格门禁（见 [AGENTS.md](../../AGENTS.md) 与 [ci-and-build.md](../development/ci-and-build.md)），NSH 打包产出必须 100% 兼容现有 `cargo xtask package/release macos`。
3. **移动端沉浸式相机体验与双主题无闪烁切换**：iOS/Android 相机首屏对对焦/曝光/变焦手势响应、刘海/打孔/折叠屏安全区、横竖屏切换、Android `TextureView` 功耗及 Control/Camera 双上下文实时切换极为敏感；且 Android 必须满足 `.so` 16KB 页对齐（`scripts/check_android_so_16k.sh`）。
4. **`0.x` 上游供应链断裂与 CI 膨胀**：`longbridge/nsh` 尚在 `v0.10.x`，一次破坏性升级可能阻塞发布；同时需防止四端 CI 耗时翻倍或移动端包体超标。

### 7.2 四个硬性 Go/No-Go Spike 门禁

#### Spike 1：macOS Receiver 原生预览、托盘与 `.app` 打包验证

- **验证范围**：
  1. 用 `nativeComponent("picoo.video_surface")` 封装 `NSView`（对比验证 `AVSampleBufferDisplayLayer` 直出 `420v` BT.709 limited 与 `CAMetalLayer`），接入 `picoo-gpu` / VideoToolbox 真实 1080p60 流；
  2. 验证 `nsh/desktop` 系统托盘、关闭窗口转后台保活、点击 Dock 图标重新拉起窗口，确认进程内仅存在单一主线程事件循环；
  3. 验证按 `cargo xtask package macos` 结构嵌入 CMIO `.systemextension`，并通过 `open -n "target/apple/macos/Picoo Camera.app"` 启动验证 Keychain 交互上下文与 UDP 4433 监听正常。
- **量化 Go/No-Go 门禁**：
  - 1080p60 连续播放 30 分钟：预览帧龄（Frame Age）与掉帧率 **不劣于** 现行 `gpui-kit` 基线；私有内存（PhysFootprint/RSS）增幅不超过基线的 **+15%**；
  - 后台托盘态（无窗口可见、无视频流）持续 5 分钟：UI 线程平均 CPU **< 0.5%**；
  - 缓冲池维持最多 3 帧有界，无 CVPixelBuffer / IOSurface 泄漏；
  - `.app` 嵌入 `.systemextension` 的 codesign / Hardened Runtime / entitlements 校验全部通过。

#### Spike 2：Windows Receiver DirectComposition 合成、弹窗叠加与 CI 稳定性

- **验证范围**：
  1. 实现 `NativeComponent::visual(&IDCompositionDesktopDevice) -> IDCompositionVisual2` + `placed()`，接入 `picoo-gpu` `WindowsRenderer` 与 `WindowsDisplayReader` keyed-mutex 读缝，完整回传 `PreviewDiagnostics` 阶段事件；
  2. 实测 1080p60 直播画面之上弹出「连接详情 Popover」、设置 Dialog、Toast、Tooltip 时的渲染层级与点击命中；实测 100%/150%/200% 多屏 DPI 切换与窗口拖拽；
  3. 验证 Windows 无边框标题行拖拽、最小化/最大化/关闭按钮、最小尺寸 `1440×900` 约束与系统托盘；
  4. 在 GitHub Actions `windows-latest` 上跑通带 `RUST_MIN_STACK=256MB` + MSVC + LLVM `libclang` 的完整构建与缓存命中测试。
- **量化 Go/No-Go 门禁**：
  - 所有上层 Popover / Dialog / Tooltip / Toast 在 1080p60 播放期间 **零 airspace 遮挡、零穿透错位、零持续闪烁**；
  - `PreviewDiagnostics` 的 `DrawAttempted` / `DrawSubmitted` / `DrawBusy` 统计完整，不退化回 CPU 拷贝；
  - `windows-latest` CI 暖缓存单次构建时长增幅可控（需记录实测分钟数并经团队确认），不出现 OOM 或栈溢出失败。

#### Spike 3：iOS + Android Sender 相机预览叠加、手势与功耗实测

- **验证范围**：
  1. iOS 侧将 `NshAppView` 嵌入现有 Swift 6 工程，叠加于 `AVCaptureVideoPreviewLayer` 之上，验证点按对焦、曝光滑条、双指缩放、横竖屏旋转、Control/Camera 双主题实时切换与原生 Sheet 弹出；
  2. Android 侧将 `NshView` 嵌入现有 Kotlin 工程，验证与 `Camera2DeviceSession` / `EncoderReconfigurationCoordinator` 生命周期解耦；
  3. Android 真机对比 **`TextureView` vs `SurfaceView`** 承载预览时的本地预览延迟、HUD 透明叠加、圆角/Sheet 动效及 30 分钟 1080p60 推流功耗与发热。
- **量化 Go/No-Go 门禁**：
  - 相机预览空白区手势透传与 HUD 按钮点击 **100% 互斥准确**，无误触或吞事件；
  - Control context（随系统明暗）与 Camera context（独立深色）切换无白屏/黑屏闪烁，不污染对方主题；
  - 旋转与前后台切换期间编码器与 QUIC 推流 **零异常中断**；
  - Android 产物通过 `scripts/check_android_so_16k.sh` 16KB 页对齐门禁，且真机 30 分钟推流功耗与内存相对 Compose 基线无显著恶化（增幅控制在可接受阈值内）。

#### Spike 4：工程供应链、CI 矩阵、轻量机迭代闭环与上游提单门禁

- **验证范围**：
  1. 评估 NSH `0.x` 精确版本钉扎策略（Cargo/npm 锁文件与升级窗口）；
  2. 测量四平台 CI 矩阵（`ubuntu-latest` / `windows-latest` / `macos-26`）耗时与最终安装包体积变化（macOS `.zip`、Windows `.msi`、Android `.apk`、iOS `.ipa`）；
  3. 在 2C/4G 轻量环境实测“拉取预编 Dev Host 壳 + 修改 TSX + Rolldown 打包 + `nsh test` 无头校验”的零 `cargo` 迭代闭环。
- **量化 Go/No-Go 门禁**：
  - 轻量机零 `cargo` 修改 TSX 到无头校验完成耗时 **< 5 秒**；
  - 四端安装包体积增量与 CI 总耗时在评审认可范围内，且不破坏现有 `cargo xtask` 分层边界（见 [ARCH-PICOO-STACK-001](../design-specs/architecture/0001-rust-core-monorepo-boundary.md)）。

### 7.3 向上游 `longbridge/nsh` 提精准 Issue / PR 的触发条件

严格遵循上游已定调边界（绝不重复已被关闭的 `#1465`、`#5952`、`#3136`），仅在 Spike 实测明确撞到以下 **3 类具体底座缺口** 且 `nshm` / 应用层无法优雅绕过时，才携带最小复现向 `longbridge/nsh` 提交精准 Issue 或 PR：

1. **Windows DirectComposition 叠加与输入命中缺口（衔接 `#6720`）**：`NativeComponent::visual()` 承载的 `IDCompositionVisual2` 在上层弹出 Popover/Dialog、DPI 动态变更或窗口最小化恢复时，若出现 z-order 反转、圆角裁剪失效或鼠标命中穿透异常，整理最小 DComp 复现工程并提交 visual tree 层级/裁剪修复 PR；
2. **移动端原生视图手势透传与局部穿透缺口**：若 NSH 顶层透明 HUD 容器无法精确将非控件区域的单指点击（对焦）、滑动（曝光）与双指捏合（变焦）事件透传给底层 `nativeComponent` 相机预览视图，提精准的原生 hit-test 透传属性 Issue/PR；
3. **桌面窗口定制与托盘生命周期原语缺口**：若 `nsh/desktop` 在 Windows 无边框自定义标题行拖拽、最小窗口尺寸锁定（`1440×900`）、macOS 交通灯安全行精准对齐，或“拦截关闭事件转入后台托盘保活（不销毁宿主进程）”方面缺少必要钩子，按最小原语边界提 Issue/PR。

---

## 8. 面向评审（Carbon & 团队）的待决策问题清单

请评审团队针对以下 5 个关键问题拍板，以决定是否启动 Spike 以及 Spike 的优先级顺序：

1. **Spike 启动范围：先桌面还是四端并行？**
   - 选项 1（保守聚焦）：先集中完成 **Spike 1（macOS）+ Spike 2（Windows）**，优先验证替换 `gpui-kit` 并消除 3 个 `vendor/gpui*` fork 的收益与风险，通过后再决定是否投入移动端 Spike 3；
   - 选项 2（全局摸底）：并行推进 **Spike 1–4**，一次性拿齐四端量化数据再拍板走向方案 A 还是方案 B。
2. **NSH 编写模式：TSX（QuickJS）还是纯 Rust？**
   - 选项 1：**TSX + Tailwind（QuickJS 字节码）+ `nshm`**，核心换取零 `cargo` 毫秒热重载及 2C/4G 轻量机/AI Agent 快速 UI 迭代能力（接受约 3–8 MiB 额外内存与薄 `nshm` 边界）；
   - 选项 2：**纯 Rust NSH**，零 JS 引擎开销、直连 Rust Core，但继续承受重型 Rust 编译与 Windows `RUST_MIN_STACK=256MB` 反馈延迟。
3. **NSH `0.x` 供应链与上游协作预算**：
   - 团队是否接受引入尚处于 `v0.10.x` 的框架，接受“按周期钉扎特定 commit/tag + 预留少量向上游提交底座补丁 PR”的维护成本？对安装包体积增量（尤其移动端 APK/IPA）的硬上限是多少 MB？
4. **桌面窗口契约与 `ARCH-PICOO-UI-002` 规范修订授权**：
   - 若迁移至 NSH，是否继续严格保留 `1440×900` 固定最小窗口、`204px / 48px` Sidebar 折叠过渡及 Windows/macOS 标题栏差异契约？
   - 是否原则性同意在 Spike 通过后修订 [ARCH-PICOO-UI-002](../design-specs/architecture/0010-cross-platform-design-system-boundary.md) 中“不共享渲染层与 Tailwind 类名”的既有条款（改为允许 NSH 原生视图渲染层与编译期 Token 共享，同时保留设备形态差异布局与 Control/Camera 主题隔离）？
5. **移动端最终归属策略**：
   - 假设 Spike 1–3 全部通过，团队希望将 Android Compose（~5.5k LOC）与 iOS SwiftUI（~2.0k LOC）也全量收敛至 NSH（追求长期单一 UI 代码库），还是倾向桌面用 NSH、移动端长期保留原生 SwiftUI/Compose（追求移动端相机体验绝对上限与零额外运行时体积）？
