<div align="center">
  <img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher_round.png" width="84" alt="MiniWindow icon">
  <h1>MiniWindow</h1>
  <p>A freeform and floating-window multitasking Xposed module for AOSP and stock-based Android (Pixel, LineageOS, and similar ROMs).</p>

  <p>
    <a href="https://github.com/JiuShuIn/MiniWindow/releases/latest"><img src="https://img.shields.io/github/v/release/JiuShuIn/MiniWindow?label=Release&color=2563EB" alt="GitHub Release"></a>
    <img src="https://img.shields.io/badge/Android-13%2B%20(Dev%3A%20Android%2016)-3DDC84?logo=android&logoColor=white" alt="Android 13+">
    <img src="https://img.shields.io/badge/Root-Xposed%20%2F%20LSPosed-5B21B6" alt="Root Xposed / LSPosed">
    <img src="https://img.shields.io/badge/Stack-Kotlin%20%C2%B7%20Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin and Jetpack Compose">
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-0F766E" alt="License GPL-3.0-or-later"></a>
  </p>

  <p><a href="README.md">简体中文</a> · <strong>English</strong></p>

  <p>
    <strong><a href="https://miniwindow.jiushuin.com">Official Website &amp; Docs</a></strong> ·
    <strong><a href="https://github.com/JiuShuIn/MiniWindow/releases/latest">Download APK from GitHub Releases</a></strong> (<a href="https://github.com/JiuShuIn/MiniWindow/releases">All releases</a>)
  </p>

  <p>
    <a href="docx/usage.en.md">Usage Guide</a> ·
    <a href="docx/changelog.en.md">Release Notes</a> ·
    <a href="docx/faq.en.md">FAQ</a> ·
    <a href="docx/open-api.en.md">Open API</a> ·
    <a href="docx/development.en.md">Build &amp; Dev</a> ·
    <a href="docx/build-log.en.md">Changelog</a>
  </p>
</div>

MiniWindow brings lightweight, responsive multi-window freeform multitasking to stock Android by pairing an Xposed system service with isolated `VirtualDisplay` sessions. Apps transition smoothly between fullscreen, floating window, mini window, and edge-docked states while keeping their task state intact. The companion app and controls are built with Kotlin and Jetpack Compose, featuring progressive blur rendering and per-state frame rate capping.

Minimum install requirement: **Android 13 (API 33)**, root access, and a framework compatible with the legacy Xposed API 82 (such as LSPosed or Vector). Primary development and device testing target **Android 16 (API 36)**.

## Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/en/README/README006.png" width="100%" alt="Floating window on home screen"><br>
      <sub><b>Floating Window</b> · Free drag and dual-corner resize</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/README/README007.png" width="100%" alt="Mini window in top-left corner"><br>
      <sub><b>Mini Window</b> · Tap to restore or snap to an edge</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/USAGE/sidebar-all-apps.webp" width="100%" alt="Global sidebar app drawer"><br>
      <sub><b>Global Sidebar</b> · Search, A–Z index, and live blur</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/en/USAGE/multi-window.webp" width="100%" alt="Multiple floating windows running side by side"><br>
      <sub><b>Multi-window</b> · Concurrent apps with independent focus</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/USAGE/handles.webp" width="100%" alt="Top pill handle and bottom-corner resize handles"><br>
      <sub><b>Window Gestures</b> · Top pill menu and bottom corner handles</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/USAGE/dock-list.webp" width="100%" alt="Edge dock drawer list"><br>
      <sub><b>Edge Dock</b> · Single handle to restore one or expand all</sub>
    </td>
  </tr>
</table>

<details>
<summary>Show settings screens, Quick Settings tile, and landscape window</summary>

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/en/README/README001.png" width="100%" alt="MiniWindow home screen"><br>
      <sub><b>Home</b> · Runtime status and quick navigation</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/README/README002.png" width="100%" alt="Window and layout settings"><br>
      <sub><b>Window &amp; Layout</b> · Limits and aspect ratios</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/README/README008.png" width="100%" alt="Frame rate and performance settings"><br>
      <sub><b>Frame Rate &amp; Performance</b> · Presets and per-state tracks</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/en/README/README003.png" width="100%" alt="Shortcuts and notifications settings"><br>
      <sub><b>Shortcuts &amp; Notifications</b> · Sidebar and bridge</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/README/README009.png" width="100%" alt="Appearance settings"><br>
      <sub><b>Appearance</b> · Custom DPI, dim, live blur, and language</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/README/README004.png" width="100%" alt="Services and permissions screen"><br>
      <sub><b>Services &amp; Permissions</b> · Status, refresh, and keep-alive</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docx/media/en/README/README005.png" width="100%" alt="Gesture guide"><br>
      <sub><b>Gesture Guide</b> · Visual interaction reference</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/USAGE/tile-picker.webp" width="100%" alt="Quick Settings tile app picker"><br>
      <sub><b>Tile Picker</b> · Fast launch from screen edge</sub>
    </td>
    <td align="center" width="33%">
      <img src="docx/media/en/USAGE/tile-result.webp" width="100%" alt="Floating window launched from Quick Settings tile"><br>
      <sub><b>Launched via Tile</b> · Opens directly in freeform</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docx/media/en/USAGE/menu.webp" width="100%" alt="Top window control menu"><br>
      <sub><b>Control Menu</b> · Fullscreen / Mini / Close / Rotate</sub>
    </td>
    <td align="center" width="50%">
      <img src="docx/media/en/USAGE/landscape.webp" width="100%" alt="Landscape floating window on a portrait phone"><br>
      <sub><b>Per-Window Rotation</b> · Landscape app on a portrait screen</sub>
    </td>
  </tr>
</table>
</details>

## Key Features

- **Multiple launch entries** — Open floating windows via swipe-up-and-hold (Launcher3 / Pixel Launcher), the optional global sidebar, a Quick Settings tile, notification action buttons, or the external [Open API](docx/open-api.en.md). The sidebar includes live search, an A–Z index rail, favorite sorting, and work profile / cloned app support.
- **Window controls & independent rotation** — Drag the top 3-dot pill to move, drag either curved bottom corner to resize freely, drag to the top edge to restore fullscreen, or drag to the bottom edge to send to background. Tap the top pill for Fullscreen, Mini, Close, and Rotate actions, with separate portrait, landscape, and mini scale ratios and smooth orientation transitions.
- **Multi-window & edge docking** — Run multiple floating apps simultaneously with independent focus and touch/back routing. Configure a maximum concurrent window limit (oldest unused window returns to background first). Mini windows stagger automatically and merge into one shared edge handle when docked, letting you restore a single app or expand all at once.
- **Per-state frame rate caps** — Choose between **Smooth**, **Balanced**, and **Battery** presets, or tune focused, unfocused, and mini windows individually between `10` and `144 fps` (set back to Auto to follow the system refresh rate). Apps visible on the main display are never throttled, and caps clear automatically on fullscreen or close.
- **Display & IME adaptation** — Custom per-window DPI, backdrop dimming, rotation lock, bilingual UI with in-app language switching, and real-time progressive blur across both Jetpack Compose and native View overlays. When the soft keyboard opens, its occluded region is mapped into each window's coordinates so apps can adjust their layout.

## Download & Installation

- **Prebuilt APK & source archive**: Download from **[GitHub Releases (latest)](https://github.com/JiuShuIn/MiniWindow/releases/latest)** ([view all releases](https://github.com/JiuShuIn/MiniWindow/releases)).
- **Build from source**: Requires JDK 21 and Android SDK 36; see [Build & Development](docx/development.en.md) for Gradle commands.

### Setup Steps

1. Install the MiniWindow APK.
2. Enable **MiniWindow** in your Xposed manager (LSPosed, Vector, or another legacy Xposed API 82-compatible framework) and select these scopes:
   - `android` (System Framework)
   - `com.android.systemui` (System UI)
   - `com.jiushuin.miniwindow` (MiniWindow itself)
   - `com.android.launcher3` or `com.google.android.apps.nexuslauncher` if you want the launcher swipe-up gesture
3. Reboot after first installation, or whenever **About → Running kernel** reports a pending reboot. The kernel build number is tracked separately from the app build number, so app-only updates do not require a reboot.
4. Open MiniWindow and check the top status strip: Xposed should show activated and the window service should show connected. You can manually recheck from the refresh button in the top-right corner of **Services & permissions**.
5. Grant **Display over other apps**, then pick one keep-alive option (**Accessibility Service** or **Foreground Notification Service**). Optionally grant notification access and notification posting to enable the notification-to-window bridge.

See the [full setup walkthrough](docx/usage.en.md#setup) for detailed steps.

## Requirements, Compatibility & Known Limitations

| Area | Details |
| --- | --- |
| Minimum Android version | **Android 13 (API 33)** (`minSdk = 33`) |
| Primary dev & tested version | **Android 16 (API 36)** — primary real-device testing is on Android 16; Android 13–15 have not undergone full device testing |
| Target ROMs | AOSP / Stock Android and stock-like ROMs (such as Pixel, LineageOS, and closely related frameworks) |
| Framework requirements | Root access + legacy Xposed API 82-compatible framework (e.g., LSPosed, Vector) |
| Launcher swipe gesture | Targets Launcher3 (`com.android.launcher3`) and Pixel Launcher (`com.google.android.apps.nexuslauncher`); other launchers can use the sidebar, Quick Settings tile, notifications, or Open API |

### Permissions & Services

| Permission / Service | Requirement | Purpose |
| --- | --- | --- |
| `SYSTEM_ALERT_WINDOW` | Required | Draws floating windows, mini windows, edge dock handles, and the global sidebar above other apps |
| Accessibility Service **or** Foreground Service (`FOREGROUND_SERVICE_SPECIAL_USE`) | Required (pick one) | Keeps the sidebar, quick launch entries, and external broadcast receiver active (`RECEIVE_BOOT_COMPLETED` restores state after boot) |
| `BIND_NOTIFICATION_LISTENER_SERVICE` | Optional | Adds a floating-window launch action to notifications for selected apps |
| `POST_NOTIFICATIONS` | Optional | Used by the foreground keep-alive service and notification bridge |

### Known Limitations

- Internal system and launcher APIs vary across ROMs and versions, so swipe-up gestures, rotation handoffs, and OS-level frame rate overrides depend on firmware behavior. When UID-level OS frame rate overrides are unavailable, MiniWindow falls back to window texture throttling.
- Heavily modified OEM skins (especially those with proprietary freeform/windowing engines) may conflict with system hooks and are not currently verified.
- The notification bridge handles only dismissible standard notifications that launch an activity (group summaries are skipped). For a cloned app sharing a package name, only one profile (main or clone) can be selected for notification bridging at a time.
- Updates that touch injected components (`host`, `window-core`, or IPC) require a reboot to reload inside `system_server`; check **About** for the active kernel build.

## Architecture

MiniWindow hooks Android's System Framework (`system_server`), SystemUI, and launcher via Xposed. The companion app (Kotlin + Jetpack Compose) provides settings, the global sidebar, and notification entry points, communicating with the `system_server` window service over AIDL.

Each floating window runs its target task inside a dedicated `VirtualDisplay` rendered to a `TextureView`. The host service coordinates task migration between the main display and virtual displays, touch/back event dispatch, and IME coordinate mapping.

| Module | Responsibility |
| --- | --- |
| [app](app/) | Jetpack Compose UI, launch entries, Room preferences, AIDL IPC, Xposed hooks, and window runtime |
| [window-core](window-core/) | Pure Kotlin window ordering, gesture arbitration, edge-dock layout, IME geometry, spring physics, and frame-rate aggregation |
| [blur-compose](blur-compose/) | Compose theme, reusable UI components, and progressive blur rendering for Compose and native Views |
| [platform-contracts](platform-contracts/) | Compile-only Android framework callback declarations supplied by the OS at runtime |

## Documentation

| Document | 中文 | Description |
| --- | --- | --- |
| [Usage Guide](docx/usage.en.md) | [使用指南](docx/usage.md) | Setup, all launch methods, gestures, edge docking, and settings |
| [FAQ](docx/faq.en.md) | [常见问题](docx/faq.md) | Troubleshooting activation, reboots, gestures, notifications, and post-reboot checks |
| [Open API](docx/open-api.en.md) | [开放接口](docx/open-api.md) | Launch the picker or floating windows from external apps via Activity or broadcast |
| [Build & Development](docx/development.en.md) | [构建与开发](docx/development.md) | Gradle build, isolated device tests, architecture map, and release notice checks |
| [Release Notes](docx/changelog.en.md) | [升级日志](docx/changelog.md) | Highlights for formal releases |
| [Changelog](docx/build-log.en.md) | [更新日志](docx/build-log.md) | Kernel and companion-app code changes and tests per release |

## License & Third-Party Notices

[MiniWindow](https://github.com/JiuShuIn/MiniWindow) is developed and maintained by [JiuShuIn](https://github.com/JiuShuIn) and licensed under the [GNU GPL v3.0 or later](LICENSE).

- Progressive blur rendering code and noise texture are adapted from [Haze 1.3.1](blur-compose/src/main/assets/licenses/blur-compose/NOTICE.txt) under the Apache-2.0 license.
- Additional third-party components and resolved runtime dependency versions are listed in [NOTICE](NOTICE) and [licenses/android-dependencies.txt](licenses/android-dependencies.txt).
