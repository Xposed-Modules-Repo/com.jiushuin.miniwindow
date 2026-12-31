# MiniWindow Build & Development

[简体中文](development.md) · [Home](../README_EN.md) · [Usage Guide](usage.en.md) · [Changelog](build-log.en.md) · [Open API](open-api.en.md)

The application ID is `com.jiushuin.miniwindow`. Versions are defined in [app/build.gradle.kts](../app/build.gradle.kts), formal release notes live in [changelog.en.md](changelog.en.md), and build-by-build technical changes are tracked in [build-log.en.md](build-log.en.md).

## Build

Requires JDK 21, Android SDK Platform 36, and the bundled Gradle Wrapper. Set `ANDROID_HOME` or configure your local path following [local.properties.example](../local.properties.example). The first build downloads dependencies.

```powershell
.\gradlew.bat :window-core:test :app:testDebugUnitTest :app:lintDebug
.\gradlew.bat :app:assembleRelease :app:sourceZip
```

On macOS and Linux, use `./gradlew`. The APK is written to `app/build/outputs/apk/release/MiniWindow-release.apk`, and the corresponding source archive is written to `build/distributions/MiniWindow-<version>-<build>-source.zip`. When no release keystore is configured, the build falls back to a local debug signature for development verification only. Sign releases with your own key and keep private signing configuration local.

For isolated device tests, confirm your target device with `adb devices -l` first. When only one device is connected, run:

```powershell
.\gradlew.bat -PisolatedTest=true :app:connectedDebugAndroidTest
```

When multiple devices are connected, build the APKs separately and set `$serial` to the target device serial number (PowerShell):

```powershell
.\gradlew.bat -PisolatedTest=true :app:assembleDebug :app:assembleDebugAndroidTest
$serial = "SERIAL"
$apk = Get-ChildItem app/build/outputs/apk/debug -Filter *.apk
$test = Get-ChildItem app/build/outputs/apk/androidTest/debug -Filter *.apk
adb -s $serial install -r -t $apk.FullName
adb -s $serial install -r -t $test.FullName
adb -s $serial shell am instrument -w com.jiushuin.miniwindow.verification.test/androidx.test.runner.AndroidJUnitRunner
```

Isolated tests use a separate package name so the main app and its data remain untouched. They exercise Android virtual displays and independent surfaces to verify composition, callback ordering, and teardown. You can uninstall `com.jiushuin.miniwindow.verification.test` and `com.jiushuin.miniwindow.verification` afterward. System injection must still be verified using the regular package. Check signing before installing over an existing build; keep `miniWindowKernelBuild` unchanged for app-only changes, bump it only when modifying injected code (`host`, `window-core`, or IPC), and confirm **Running kernel** in **About** does not report a pending reboot.

## Repository Architecture

| Module / Package | Responsibility |
| --- | --- |
| [window-core](../window-core/) | Pure Kotlin window ordering, focus, edge layout, gesture arbitration, IME geometry, spring models, and frame-rate aggregation/pacing |
| [platform-contracts](../platform-contracts/) | Compile-only Android framework callback signatures |
| [blur-compose](../blur-compose/) | UI components and Haze progressive blur rendering adaptation |
| [app root](../app/src/main/java/com/jiushuin/miniwindow/) | `MiniWindowApplication` entry point |
| [app/data](../app/src/main/java/com/jiushuin/miniwindow/data/) | Preference keys and local Room database |
| [app/ipc](../app/src/main/java/com/jiushuin/miniwindow/ipc/) | App ↔ `system_server` AIDL handshake, client queue, and external launch dispatch |
| [app/feature](../app/src/main/java/com/jiushuin/miniwindow/feature/) | Global sidebar (`sidebar`) and notification bridge (`notification`) |
| [app/ui](../app/src/main/java/com/jiushuin/miniwindow/ui/) | Compose main UI, state management, and settings screens (`screen`) |
| [app/platform](../app/src/main/java/com/jiushuin/miniwindow/platform/) | `PlatformUtils.kt`: Android permission, profile, physical edge, and in-app locale helpers |
| [app/host](../app/src/main/java/com/jiushuin/miniwindow/host/) | Injected system hooks (`hook`), window runtime (`runtime`), and overlay views (`window`) |

## Where to Start When Modifying Window Behavior

| Area | Files & flow |
| --- | --- |
| Sidebar, notifications, external broadcasts | `WindowOpenRequest` (`WindowCommands.kt`) parses targets and parameters; `WindowClient` validates and dispatches. `WindowCommandService` (`WindowCommands.kt`) retains legacy entry points and launcher fallback paths |
| Host creation & reuse | `WindowHostBinder` handles v1 calls, `WindowLaunchController` locates existing windows, and `WindowRuntime` manages task ownership, focus, and teardown |
| Launcher swipe-up | `LauncherSwipeHook` and `LauncherSwipePrompt` prewarm after crossing the threshold; `SwipeWindowTransition` coordinates preview handoff, task arrival, and real frame commit. Canceling cleans up both the prewarmed window and delayed callbacks |
| Fullscreen expansion & rotation | `FullscreenTransition` (`WindowTransitions.kt`) scales the window over the existing background and migrates the task only after covering the main display; `WindowRotationTransition` drives continuous dual-layer rotation. It prefers keeping the GPU surface, falling back to asynchronous copy via `WindowFrameCapture` when needed |
| Sizing & corner radius | `WindowGeometry` computes initial dimensions and short-edge corner ratios; `WindowScene` synchronizes content clipping, border, and bottom-corner handles; `FullscreenGeometry` handles aspect-locked fullscreen coverage and status bar bounds |
| Refresh & hiding | `VirtualDisplaySession` owns the virtual display and producer; `DisplayChangeObserver` shares display listeners; `WindowSurfaceTexture` pauses frame callbacks only when edge-hidden or screen-off and supports VSync sync for mini windows |
| Frame rate control | `FrameRatePolicy` (`FrameRateAggregator`, `FrameRateOverrides`, `TextureFramePacer`) aggregates the highest required FPS per UID across concurrent windows and computes deltas. `FrameRateController` calls OS UID-level frame-rate override APIs while exempting apps visible on the main display, falling back to `WindowSurfaceTexture` throttling when unavailable |
| Default options | `WindowOptions` defines defaults and bounds; `AppPreferences` reads stored preferences. A window limit of `0` means unlimited; the UI exposes `1–12` while the underlying range accepts `0–32` |

When updating [AIDL](../app/src/main/aidl/com/jiushuin/miniwindow/ipc/IWindowHost.aidl), preserve existing method signatures and order—old and new versions may briefly coexist between APK installation and system reload. `DispatchResult.SENT` only indicates the call was dispatched to the host; frame readiness is determined by the window transition logic.

## Release & Licensing

MiniWindow is distributed under the [GNU GPL v3.0 or later](../LICENSE). Applicable copyright and third-party attributions live in [NOTICE](../NOTICE).

| Component | Usage | License |
| --- | --- | --- |
| [Haze 1.3.1](../blur-compose/src/main/assets/licenses/blur-compose/NOTICE.txt) | Rendering code and noise texture in `blur-compose` | [Apache-2.0](../blur-compose/src/main/assets/licenses/blur-compose/LICENSE.txt) |
| [AndroidX, Compose, Kotlin, Coroutines, Serialization, Annotations, and ListenableFuture](../licenses/android-dependencies.txt) | Release runtime dependencies (exact versions listed in the manifest) | Apache-2.0 |
| Xposed API 82 | Compile-only dependency provided by the host at runtime | Apache-2.0 |

When publishing an APK, distribute the matching source archive alongside it together with `LICENSE` and `NOTICE`. Recheck runtime dependency manifests and licenses whenever dependencies change; release builds run `:app:verifyRuntimeNotices` to validate versions. License files can also be viewed offline under **About** in the app.
