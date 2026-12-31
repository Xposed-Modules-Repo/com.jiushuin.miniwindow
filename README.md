<div align="center">
  <img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher_round.png" width="84" alt="MiniWindow 图标">
  <h1>MiniWindow</h1>
  <p>面向原生及类原生 Android（AOSP / Stock Android / Pixel / LineageOS）的多任务小窗与自由窗口（Freeform / Floating Window）Xposed 模块。</p>

  <p>
    <a href="https://github.com/JiuShuIn/MiniWindow/releases/latest"><img src="https://img.shields.io/github/v/release/JiuShuIn/MiniWindow?label=Release&color=2563EB" alt="GitHub Release"></a>
    <img src="https://img.shields.io/badge/Android-13%2B%20(Dev%3A%20Android%2016)-3DDC84?logo=android&logoColor=white" alt="Android 13+">
    <img src="https://img.shields.io/badge/Root-Xposed%20%2F%20LSPosed-5B21B6" alt="Root Xposed / LSPosed">
    <img src="https://img.shields.io/badge/Stack-Kotlin%20%C2%B7%20Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin and Jetpack Compose">
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-0F766E" alt="License GPL-3.0-or-later"></a>
  </p>

  <p><strong>简体中文</strong> · <a href="README_EN.md">English</a></p>

  <p>
    <strong><a href="https://miniwindow.jiushuin.com">访问官网与文档中心</a></strong> ·
    <strong><a href="https://github.com/JiuShuIn/MiniWindow/releases/latest">前往 GitHub Releases 下载 APK</a></strong>（<a href="https://github.com/JiuShuIn/MiniWindow/releases">全部版本</a>）
  </p>

  <p>
    <a href="docx/usage.md">使用指南</a> ·
    <a href="docx/changelog.md">升级日志</a> ·
    <a href="docx/faq.md">常见问题</a> ·
    <a href="docx/open-api.md">开放接口</a> ·
    <a href="docx/development.md">构建与开发</a> ·
    <a href="docx/build-log.md">更新日志</a>
  </p>
</div>

MiniWindow 通过独立虚拟显示器（`VirtualDisplay`）与系统框架集成，为 Android 带来轻量流畅的多任务小窗体验。应用可在全屏、普通悬浮小窗、迷你窗与贴边收纳之间切换，跨屏迁移时保留原有任务状态不重载。界面采用 Kotlin 与 Jetpack Compose 构建，并支持实时渐进模糊与分状态帧率控制。

最低安装要求为 **Android 13（API 33）**、Root 权限与兼容传统 Xposed API 82 的框架（如 LSPosed、Vector）；当前主要开发与实机验证环境为 **Android 16（API 36）**。

## 界面与功能展示

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/README/README006.png" width="100%" alt="桌面上的普通小窗"><br>
      <sub><b>普通小窗</b> · 桌面自由悬浮窗，拖动与双底角缩放</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/README/README007.png" width="100%" alt="缩到桌面左上角的迷你窗"><br>
      <sub><b>迷你窗</b> · 轻点恢复，支持多窗错开与贴边收纳</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/USAGE/sidebar-all-apps.webp" width="100%" alt="侧边栏全部应用界面"><br>
      <sub><b>全局侧边栏</b> · 全部应用搜索、字母索引与实时模糊</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/USAGE/multi-window.webp" width="100%" alt="多个普通小窗同时运行"><br>
      <sub><b>多窗并行</b> · 多个应用同时悬浮运行，独立焦点</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/USAGE/handles.webp" width="100%" alt="小窗顶部三点与双底角缩放提手"><br>
      <sub><b>窗口手势</b> · 顶部三点移动/菜单，双底角自由缩放</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/USAGE/dock-list.webp" width="100%" alt="贴边收纳列表"><br>
      <sub><b>贴边收纳</b> · 边缘单一提手，支持单独取回或全部展开</sub>
    </td>
  </tr>
</table>

<details>
<summary>展开查看应用界面、设置页、快捷磁贴与横屏小窗截图</summary>

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/README/README001.png" width="100%" alt="MiniWindow 首页"><br>
      <sub><b>应用首页</b> · 运行状态与功能入口</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/README/README002.png" width="100%" alt="窗口与布局"><br>
      <sub><b>窗口与布局</b> · 多窗上限与窗口比例</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/README/README008.png" width="100%" alt="帧率与性能"><br>
      <sub><b>帧率与性能</b> · 策略预设与分状态滑块</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/README/README003.png" width="100%" alt="快捷与通知"><br>
      <sub><b>快捷与通知</b> · 侧边栏与通知接管</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/README/README009.png" width="100%" alt="外观"><br>
      <sub><b>外观</b> · 小窗 DPI、压暗、实时模糊与语言</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/README/README004.png" width="100%" alt="服务与权限"><br>
      <sub><b>服务与权限</b> · 模块状态、刷新与保活通道</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/README/README005.png" width="100%" alt="手势说明"><br>
      <sub><b>手势说明</b> · 交互示意图一览</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/USAGE/tile-picker.webp" width="100%" alt="快捷磁贴唤起应用选择器"><br>
      <sub><b>快捷磁贴选择器</b> · 边缘快选常用应用</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/USAGE/tile-result.webp" width="100%" alt="通过快捷磁贴打开小窗"><br>
      <sub><b>磁贴唤起小窗</b> · 无需打开主应用</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docx/media/USAGE/menu.webp" width="100%" alt="小窗顶部控制菜单"><br>
      <sub><b>顶部控制菜单</b> · 放大 / 缩小 / 关闭 / 旋转</sub>
    </td>
    <td align="center" width="50%">
      <img src="docx/media/USAGE/landscape.webp" width="100%" alt="竖屏手机上的独立横屏小窗"><br>
      <sub><b>独立横屏小窗</b> · 竖屏手机上切换应用横屏</sub>
    </td>
  </tr>
</table>
</details>

## 核心功能

- **多种开窗入口**　支持桌面上滑悬停（Launcher3 / Pixel Launcher）、全局侧边栏、系统快捷设置磁贴、通知小窗与外部开放接口。侧边栏提供实时搜索、右侧字母索引、快捷应用排序及应用分身支持。
- **窗口操控与独立横竖屏**　按住顶部三点拖动移动，拖动左下/右下圆角提手无级缩放，上拖顶端恢复全屏，下拖底端退入后台；轻点三点展开菜单，可单独切换小窗横竖方向，竖屏/横屏/迷你窗比例可分别设置，转屏过渡连续平滑。
- **多窗并行与贴边收纳**　多个应用可同时悬浮运行，焦点与输入随当前窗口切换；支持设置窗口数量上限（超出时将最久未使用的窗口退回后台）。多个迷你窗自动错开排布，推向屏幕边缘后共用一个收纳提手，支持单独取回或全部展开。
- **分状态帧率与性能控制**　提供「流畅优先」「均衡省电」「长效续航」一键策略，也可在 `10–144 fps` 范围内为焦点小窗、非焦点小窗和迷你窗分别设置帧率上限（切回「自动」跟随系统）。主屏上的应用不受限制，展开全屏或关闭小窗后自动解除。
- **显示与输入法适配**　支持自定义小窗 DPI、背景压暗、方向锁定、中英双语界面与实时语言切换，以及 Compose 与原生 View 的实时渐进模糊。软键盘弹出时，将键盘遮挡区域换算到小窗坐标系供应用避让。

## 下载与安装

- **正式下载**：前往 **[GitHub Releases 最新版本](https://github.com/JiuShuIn/MiniWindow/releases/latest)** 下载 APK 与对应源码包（查看[全部历史版本](https://github.com/JiuShuIn/MiniWindow/releases)）。
- **自行构建**：环境与 Gradle 命令见[构建与开发](docx/development.md)。

### 快速上手

1. 下载并安装 MiniWindow APK。
2. 在 LSPosed、Vector 等兼容传统 Xposed API 82 的框架中启用 **MiniWindow**，勾选以下作用域：
   - `android`（系统框架）
   - `com.android.systemui`（系统界面）
   - `com.jiushuin.miniwindow`（模块自身）
   - 若使用桌面上滑悬停手势，再勾选 `com.android.launcher3` 或 `com.google.android.apps.nexuslauncher`
3. 首次安装，或在「关于」看到内核状态显示「待重启」时，保存手头工作并重启设备。内核版本与应用构建号分开维护，仅更新应用端时无需重启。
4. 打开 MiniWindow，确认首页顶部 Xposed 显示「已激活」、小窗服务显示「已连接」（如需重新检测，进入「服务与权限」点击右上角刷新按钮）。
5. 授予**悬浮窗权限**，并在「保活服务类型」中二选一启用**无障碍服务**或**前台通知服务**。如需通知栏小窗入口，再按需开启通知使用权与发送通知权限。

完整步骤与图文操作说明见[使用指南 · 安装与配置](docx/usage.md#setup)。

## 系统要求、兼容性与已知限制

| 项目 | 说明 |
| --- | --- |
| 最低安装版本 | **Android 13（API 33）**（对应 `minSdk = 33`） |
| 主要开发与验证版本 | **Android 16（API 36）**；当前主要在 Android 16 上完成实机测试，Android 13–15 尚未覆盖完整真机测试 |
| 适用系统 | 原生 Android（AOSP / Stock Android）及接近原生框架的类原生 ROM（如 Pixel、LineageOS 等） |
| 必要运行环境 | Root 权限 + 兼容传统 Xposed API 82 的模块框架（如 LSPosed、Vector） |
| 桌面上滑手势适配 | Launcher3（`com.android.launcher3`）与 Pixel Launcher（`com.google.android.apps.nexuslauncher`）；其他桌面请使用侧边栏、快捷磁贴、通知小窗或开放接口 |

### 必要与可选权限

| 权限 / 服务 | 级别 | 用途 |
| --- | --- | --- |
| `SYSTEM_ALERT_WINDOW`（悬浮窗） | 必要 | 在其他应用上层显示小窗、迷你窗、收纳提手与全局侧边栏 |
| 无障碍服务 **或** 前台通知服务（`FOREGROUND_SERVICE_SPECIAL_USE`） | 必要（二选一） | 维持侧边栏、快捷入口与外部唤起广播接收器运行（开机后由 `RECEIVE_BOOT_COMPLETED` 按配置恢复） |
| `BIND_NOTIFICATION_LISTENER_SERVICE`（通知使用权） | 可选 | 仅在开启「通知小窗打开」后为所选应用通知添加小窗入口 |
| `POST_NOTIFICATIONS`（通知权限） | 可选 | 前台通知保活或通知小窗转发时发送通知 |

### 已知限制

- 不同 ROM 和桌面版本的系统内部接口存在差异，桌面上滑悬停、转屏交接与底层帧率覆写的效果可能因系统实现而异；底层帧率覆写不可用时，会自动回退到小窗画面节流。
- 深度定制的第三方 ROM（尤其是自带改版多任务/小窗引擎的系统）可能存在 Hook 冲突，尚未验证兼容性。
- 通知小窗仅处理可清除、点击后打开页面的普通通知，会跳过分组汇总通知；同一应用的主应用与分身仅可二选一接管通知。
- 修改系统注入部分（`host`、`window-core` 或 IPC）并更新后需要重启设备，可在「关于 → 运行中的内核」查看状态。

## 工作原理与架构

MiniWindow 通过 Xposed 接入 Android 系统框架（`system_server`）、SystemUI 和桌面。应用端使用 Kotlin 与 Jetpack Compose 编写，负责设置界面、侧边栏和通知入口，通过 AIDL 与运行在 `system_server` 中的窗口服务通信。

每个小窗使用独立的 `VirtualDisplay` 承载应用任务，并通过 `TextureView` 显示画面。窗口服务负责在主屏和虚拟显示器之间迁移任务、分发触摸与返回事件，并将软键盘区域换算到小窗坐标系中。

| 模块 | 职责 |
| --- | --- |
| [app](app/) | Jetpack Compose 界面、快捷入口、Room 偏好数据、AIDL 通信、系统 Hook 与窗口运行时 |
| [window-core](window-core/) | 纯 Kotlin 实现的窗口排序、手势判定、贴边布局、输入法几何计算、弹簧动画模型与帧率聚合策略 |
| [blur-compose](blur-compose/) | Compose 主题、通用交互组件，以及 Compose 和原生 View 的渐进模糊渲染 |
| [platform-contracts](platform-contracts/) | 仅用于编译期的 Android 系统回调声明，运行时由系统提供实现 |

## 文档导航

| 中文文档 | English | 说明 |
| --- | --- | --- |
| [使用指南](docx/usage.md) | [Usage Guide](docx/usage.en.md) | 安装配置、四种开窗方式、手势操控、贴边收纳与设置说明 |
| [常见问题](docx/faq.md) | [FAQ](docx/faq.en.md) | 未激活/未连接、待重启、手势与通知排查以及重启后验收清单 |
| [开放接口](docx/open-api.md) | [Open API](docx/open-api.en.md) | 通过显式 Activity 或广播唤起选择器与小窗的 Kotlin 协议 |
| [构建与开发](docx/development.md) | [Build & Development](docx/development.en.md) | Gradle 构建、隔离设备测试、仓库结构、模块修改入口与发布核查 |
| [升级日志](docx/changelog.md) | [Release Notes](docx/changelog.en.md) | 正式版本更新说明 |
| [更新日志](docx/build-log.md) | [Changelog](docx/build-log.en.md) | 按版本记录内核与应用端的代码变更与测试补充 |

## 开源与许可

[MiniWindow](https://github.com/JiuShuIn/MiniWindow) 由 [JiuShuIn](https://github.com/JiuShuIn) 开发与维护，采用 [GNU GPL 第 3 版或更高版本](LICENSE) 许可协议。

- 渐进模糊渲染代码和噪声纹理来自 [Haze 1.3.1](blur-compose/src/main/assets/licenses/blur-compose/NOTICE.txt)，按 Apache-2.0 许可使用。
- 其他第三方组件与运行依赖版本见[第三方声明](NOTICE)和[运行依赖清单](licenses/android-dependencies.txt)。
