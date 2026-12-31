# MiniWindow 构建与开发

[English](development.en.md) · [项目首页](../README.md) · [使用指南](usage.md) · [更新日志](build-log.md) · [开放接口](open-api.md)

应用标识为 `com.jiushuin.miniwindow`。版本定义见 [app/build.gradle.kts](../app/build.gradle.kts)，正式版本更新记录在 [changelog.md](changelog.md)，构建与技术变更记录在 [build-log.md](build-log.md)。

## 构建

使用 JDK 21、Android SDK 平台 36 和随仓库提供的 Gradle Wrapper。设置 `ANDROID_HOME` 或按 [local.properties.example](../local.properties.example) 配置本机路径。首次构建需要下载依赖。

```powershell
.\gradlew.bat :window-core:test :app:testDebugUnitTest :app:lintDebug
.\gradlew.bat :app:assembleRelease :app:sourceZip
```

macOS 和 Linux 使用 `./gradlew`。APK 输出到 `app/build/outputs/apk/release/MiniWindow-release.apk`，对应源码包输出到 `build/distributions/MiniWindow-<版本号>-<构建号>-source.zip`。未配置正式签名时使用本机调试签名，仅供开发验证。发布时使用自己的密钥，私密配置留在本机。

运行隔离版设备测试时，先用 `adb devices -l` 确认目标真机。只有一台设备在线时可使用下列命令。隔离版使用独立包名，保留主应用和数据。

```powershell
.\gradlew.bat -PisolatedTest=true :app:connectedDebugAndroidTest
```

同时连接多台设备时，可单独构建测试包，再将 `$serial` 设置为目标设备的序列号。以下命令使用 PowerShell。

```powershell
.\gradlew.bat -PisolatedTest=true :app:assembleDebug :app:assembleDebugAndroidTest
$serial = "SERIAL"
$apk = Get-ChildItem app/build/outputs/apk/debug -Filter *.apk
$test = Get-ChildItem app/build/outputs/apk/androidTest/debug -Filter *.apk
adb -s $serial install -r -t $apk.FullName
adb -s $serial install -r -t $test.FullName
adb -s $serial shell am instrument -w com.jiushuin.miniwindow.verification.test/androidx.test.runner.AndroidJUnitRunner
```

隔离测试通过 Android 的虚拟显示器和独立画面验证合成、回调顺序和释放。测试完成后可卸载本次安装的 `com.jiushuin.miniwindow.verification.test` 和 `com.jiushuin.miniwindow.verification`。系统注入需另用正式包验证。覆盖升级前核对签名；仅修改应用端时保持 `miniWindowKernelBuild` 不变，修改系统注入代码（`host`、`window-core` 或 IPC）时再递增该值，并在「关于」确认「运行中的内核」未显示「待重启」。

## 仓库架构

| 模块 / 包 | 职责 |
| --- | --- |
| [window-core](../window-core/) | 纯 Kotlin 窗口顺序、焦点、边缘排布、手势仲裁、输入法几何、弹簧模型与帧率聚合节拍 |
| [platform-contracts](../platform-contracts/) | 仅用于编译的 Android 系统回调签名 |
| [blur-compose](../blur-compose/) | 界面组件与 Haze 渐进模糊渲染适配 |
| [app 根包](../app/src/main/java/com/jiushuin/miniwindow/) | `MiniWindowApplication` 应用入口 |
| [app/data](../app/src/main/java/com/jiushuin/miniwindow/data/) | 偏好键定义与 Room 本地数据库 |
| [app/ipc](../app/src/main/java/com/jiushuin/miniwindow/ipc/) | 应用 ↔ `system_server` AIDL 握手、客户端队列与外部唤起分发 |
| [app/feature](../app/src/main/java/com/jiushuin/miniwindow/feature/) | 全局侧边栏（`sidebar`）与通知接管（`notification`） |
| [app/ui](../app/src/main/java/com/jiushuin/miniwindow/ui/) | Compose 主界面、状态管理与各设置页面（`screen`） |
| [app/platform](../app/src/main/java/com/jiushuin/miniwindow/platform/) | `PlatformUtils.kt`：Android 权限、Profile、物理边缘与应用语言辅助函数 |
| [app/host](../app/src/main/java/com/jiushuin/miniwindow/host/) | 注入系统进程的 Hook 入口（`hook`）、窗口运行时（`runtime`）与浮窗控件（`window`） |

## 修改窗口行为时从哪里入手

| 需求 | 文件及处理顺序 |
| --- | --- |
| 侧边栏、通知、外部广播 | `WindowOpenRequest`（`WindowCommands.kt`）解析目标和参数，`WindowClient` 对目标做校验并派发。`WindowCommandService`（`WindowCommands.kt`）保留旧入口和桌面降级路径 |
| 主机端创建与复用 | `WindowHostBinder` 接收 v1 调用，`WindowLaunchController` 查找已有窗口，`WindowRuntime` 管理任务归属、焦点和释放 |
| 桌面上滑 | `LauncherSwipeHook` 与 `LauncherSwipePrompt` 在达到阈值后预热，`SwipeWindowTransition` 按预览提交、任务到达和真实帧提交交接。取消手势要同时清理预热窗口和延迟回调 |
| 全屏展开与转屏 | `FullscreenTransition`（`WindowTransitions.kt`）在原背景上放大窗口，覆盖主屏后才迁移任务；`WindowRotationTransition` 处理双图层连续横竖屏过渡。优先保留 GPU 画面，必要时由 `WindowFrameCapture` 异步复制 |
| 尺寸和圆角 | `WindowGeometry` 统一计算初始尺寸与短边圆角比例。`WindowScene` 同步内容裁剪、边框及底角提手。`FullscreenGeometry` 处理全屏时的等比覆盖与状态栏范围 |
| 刷新与隐藏 | `VirtualDisplaySession` 管理显示器和生产端。`DisplayChangeObserver` 共享屏幕监听。`WindowSurfaceTexture` 仅在收边隐藏或熄屏时暂停画面回调，迷你窗支持 VSync 同步 |
| 帧率控制 | `FrameRatePolicy`（`FrameRateAggregator`、`FrameRateOverrides`、`TextureFramePacer`）聚合多窗同 UID 的最高帧率需求并计算增量。`FrameRateController` 调用系统 UID 级帧率覆写接口并豁免主屏应用，不可用时由 `WindowSurfaceTexture` 节流 |
| 调整默认值 | `WindowOptions` 定义默认值和范围，`AppPreferences` 读取偏好。窗口数量 `0` 表示不限，设置页可选 1–12，底层接受 0–32 |

修改 [AIDL](../app/src/main/aidl/com/jiushuin/miniwindow/ipc/IWindowHost.aidl) 时保留已有方法的签名和顺序。更新 APK 到系统进程重新加载之间可能存在新旧版本并存。`DispatchResult.SENT` 只表示已向宿主发出调用，画面是否就绪由窗口过渡逻辑判断。

## 发布与许可

MiniWindow 按 [GNU GPL 第 3 版或更高版本](../LICENSE) 分发。适用的版权与组件声明见 [NOTICE](../NOTICE)。

| 组件 | 用途 | 许可证 |
| --- | --- | --- |
| [Haze 1.3.1](../blur-compose/src/main/assets/licenses/blur-compose/NOTICE.txt) | `blur-compose` 中的渲染代码和噪声纹理 | [Apache-2.0](../blur-compose/src/main/assets/licenses/blur-compose/LICENSE.txt) |
| [AndroidX、Compose、Kotlin、协程、序列化、注解及 ListenableFuture](../licenses/android-dependencies.txt) | 正式版运行依赖，具体版本见清单 | Apache-2.0 |
| Xposed API 82 | 仅编译时引用，运行时由宿主提供 | Apache-2.0 |

发布 APK 时请在同一下载页提供对应源码包，并附上 LICENSE 与 NOTICE。更新依赖后核对运行依赖清单及许可。发布构建会运行 `:app:verifyRuntimeNotices` 检查依赖版本。应用内可在「关于」离线查看许可文件。
