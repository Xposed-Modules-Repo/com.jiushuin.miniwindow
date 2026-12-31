# MiniWindow FAQ

[简体中文](faq.md) · [Home](../README_EN.md) · [Usage Guide](usage.en.md) · [Release Notes](changelog.en.md) · [Open API](open-api.en.md)

## Why does it ask for a reboot?

The app and the system process load code separately, and the app build number is maintained independently from the kernel version. App-only updates do not ask for a reboot; only when **Running kernel** differs from the kernel version bundled in the app do you need to save your work, reboot, and recheck.

## Home screen shows Not Activated or Disconnected

Check your module manager scopes for System Framework (`android`), MiniWindow (`com.jiushuin.miniwindow`), System UI (`com.android.systemui`), and your active launcher. Reboot after any scope change, open MiniWindow, go to **Services & permissions**, and tap the refresh icon in the top-right corner. Module activation and the system window service connection are independent statuses. If only the self-check fails, check the scope for MiniWindow itself first.

## Why aren't the sidebar or Quick Settings tile responding?

Verify overlay permission is granted. In Accessibility mode, MiniWindow's keep-alive service must be enabled; in Foreground Notification mode, the foreground service must be running. For a persistent edge handle, enable the global sidebar in **Shortcuts & notifications** and check its docking side and opacity. Even without any favorite apps selected, the picker should still show **All apps** and **Edit**.

## Swipe-up & hold is not triggering

The [launcher integration](../app/src/main/java/com/jiushuin/miniwindow/host/hook/MiniWindowModule.kt) targets Launcher3 and Pixel Launcher, and internal methods can differ across specific launcher builds. On other launchers, launch windows via the sidebar or Quick Settings tile.

## How do I reset window size and orientation?

Adjust portrait, landscape, and mini scale ratios under **Window & layout**. Turn off rotation lock to allow automatic orientation changes, or tap reset position and size if a window moves somewhere unexpected. Custom window DPI settings live under **Appearance**. Once the concurrent window limit is reached, the least recently used window is returned to the background first.

## Why isn't the notification floating-window option appearing?

Check notification access, notification posting permission, and the **Window app notifications** channel. Enable **Open notifications in window** in **Shortcuts & notifications** and select the target app under **Notification apps**. For a cloned app sharing a package name, only one profile (main or clone) can be bridged at a time, while favorites in the sidebar can include both. Only dismissible standard notifications that launch an activity are processed (group summaries are skipped). Tapping the notification body opens the original destination screen; tapping **Open in window** launches the app's entry screen for the matching user profile.

## Post-reboot verification checklist

1. Confirm the running kernel build number, then check your favorite apps, ordering, window ratios, and keep-alive mode.
2. Test both the sidebar and Quick Settings tile with a normal app. Cancel a swipe-up gesture multiple times before completing one, and verify only a single window opens.
3. Resize the window, bring up the soft keyboard, and toggle portrait/landscape orientation. Verify input placement and back navigation affect only the focused window.
4. Open a second app and verify mini-window staggering, edge docking, retrieval, and focus switching.
5. Restore fullscreen once, then open a window and dismiss it to the background; check the existing task state, foreground focus, and audio. Confirm no stray handles or virtual displays remain after all windows close.

## Bug reports and feature requests

Report bugs through GitHub Issues with a clear description so the root cause can be traced. Suggest new features in GitHub Discussions.
