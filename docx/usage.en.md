# MiniWindow Usage Guide

[简体中文](usage.md) · [Home](../README_EN.md) · [Release Notes](changelog.en.md) · [FAQ](faq.en.md) · [Open API](open-api.en.md)

New to MiniWindow? Start with [Setup & Configuration](#setup), then open your first floating window with the [Quick Settings Tile](#tile).

**Launch windows**　[Quick Settings Tile](#tile) · [Sidebar](#sidebar) · [Swipe-up & Hold](#swipe) · [Notification Bridge](#notification)

**Manage windows**　[Window Controls](#controls) · [Mini Windows & Edge Dock](#dock) · [Window Settings](#settings)

<a name="setup"></a>

## Setup & Configuration

MiniWindow requires Android 13 or higher, root access, and a framework compatible with the legacy Xposed API. It is developed and tested on physical hardware running Android 16; gesture behavior may vary across ROMs and launcher versions.

1. **Enable the module.** Install the MiniWindow APK and enable MiniWindow in your module manager. Select scopes for System Framework (`android`), System UI (`com.android.systemui`), MiniWindow itself (`com.jiushuin.miniwindow`), and the launcher you use.
2. **Reboot and check status.** Save your work, reboot the device, and open MiniWindow. Confirm the top status strip on the home screen shows Xposed activated and the window service connected; to recheck manually, open **Services & permissions** and tap the refresh button in the top-right corner.
3. **Grant overlay permission.** Go to **Services & permissions** → **Display over other apps**, and allow MiniWindow to display over other apps.
4. **Choose a keep-alive mode.** Pick one option under keep-alive service type. For the Accessibility Service, enable MiniWindow's keep-alive service in system settings. For the Foreground Notification Service, it stays active via a persistent notification.

After installing or updating, check **Running kernel** under **About**. The kernel version is maintained separately from the app build number—save your work and reboot only when it shows a pending reboot.

<a name="tile"></a>

## Quick Settings Tile

For first-time use, pull down Quick Settings, tap Edit, and add **Open MiniWindow picker** to your active tiles.

1. Tap the circled **Open MiniWindow picker** tile.
2. Pick an app from the edge list (the example shows Personal Safety). If the target app is not listed, tap **All apps** to search.
3. The app opens as a floating window. Drag the 3-dot pill at the top to move it.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="media/en/USAGE/tile.webp" width="100%" alt="Quick Settings panel with the dual-window icon for the Open MiniWindow picker tile"><br>
      <sub>① Tap the Open MiniWindow picker tile</sub>
    </td>
    <td align="center" width="33%">
      <img src="media/en/USAGE/tile-picker.webp" width="100%" alt="Edge picker list showing Personal Safety and the All apps entry at the top"><br>
      <sub>② Select an app, or tap All apps at the top</sub>
    </td>
    <td align="center" width="33%">
      <img src="media/en/USAGE/tile-result.webp" width="100%" alt="Personal Safety open in a floating window with an arrow pointing to the top 3-dot handle"><br>
      <sub>③ The app opens in a window; drag the top 3-dot pill to move it</sub>
    </td>
  </tr>
</table>

<a name="sidebar"></a>

## Sidebar

In **Shortcuts & notifications**, enable the global sidebar, choose left or right edge docking, and adjust opacity as needed.

<p align="center">
  <img src="media/en/USAGE/sidebar.webp" width="520" alt="Global sidebar toggle, favorite apps, and sorting entries in Shortcuts and notifications"><br>
  <sub>Enable the global sidebar and manage quick apps and ordering in Shortcuts &amp; Notifications</sub>
</p>

- **Launch apps** — Tap the edge handle or swipe inward from it, then tap an app icon.
- **Browse all apps** — Tap **All apps** at the top of the sidebar to open the full list with search, a right-side A–Z index rail, and cloned app support. The panel uses backdrop blur and real-time progressive edge blur, which can be toggled in **Appearance**.
- **Organize favorites** — Check apps under quick apps, then reorder them with the up/down arrows under quick app sorting.
- **Move the handle** — Drag the handle vertically along the screen edge; its position is saved when you release.

<p align="center">
  <img src="media/en/USAGE/sidebar-all-apps.webp" width="280" alt="Sidebar All apps view with search bar, A-Z index rail, backdrop blur, and progressive edge blur"><br>
  <sub>Sidebar All apps · Search, A–Z index, and live progressive blur</sub>
</p>

<a name="swipe"></a>

## Swipe-up & Hold

Supported on Launcher3 and Pixel Launcher. Swipe up from the bottom of an active app and hold; when **Keep swiping** appears, keep dragging upward until it switches to **Release to window**, then let go. The current app switches into a floating window.

On other launchers, use the [Quick Settings Tile](#tile) or the [Sidebar](#sidebar).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/en/USAGE/swipe-pull.webp" width="260" alt="Keep dragging upward when Keep swiping appears"><br>
      <sub>① Keep dragging up when prompted with Keep swiping</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/en/USAGE/swipe.webp" width="260" alt="Release when the prompt switches to Release to window"><br>
      <sub>② Release when prompted with Release to window</sub>
    </td>
  </tr>
</table>

<a name="notification"></a>

## Notification Bridge

1. In **Services & permissions**, grant **Notification access** and allow MiniWindow to post notifications in system settings.
2. Open **Shortcuts & notifications**, enable **Open notifications in window**, and select target apps under **Notification apps**. Make sure the **Window app notifications** channel is enabled in system settings.
3. When a new notification arrives, tap **Open in window** to launch that app's entry screen. To jump directly to the notification's destination screen, tap the notification body instead.

Only dismissible standard notifications that launch an activity are handled (group summaries are skipped). For a cloned app sharing a package name, only one profile (main or clone) can be selected for notification bridging at a time.

<p align="center">
  <img src="media/en/USAGE/notification.webp" width="520" alt="Open notifications in window toggle and Notification apps entry in Shortcuts and notifications"><br>
  <sub>Enable Open notifications in window, then select target apps below</sub>
</p>

<a name="controls"></a>

## Window Controls

| Action | Gesture |
| --- | --- |
| Move | Press and drag the 3-dot pill at the top of the window |
| Resize | Drag either rounded handle at the bottom-left or bottom-right corner |
| Open menu | Tap the top 3-dot pill for Fullscreen, Mini, Close, or Rotate |
| Restore fullscreen | Drag the top 3-dot pill to the top edge, pull further up, and release when prompted for fullscreen |
| Send to background | Drag the top 3-dot pill to the bottom edge, pull further down, and release when prompted for background |

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/en/USAGE/handles.webp" width="260" alt="Move using the top 3-dot pill and resize freely with either bottom-corner handle"><br>
      <sub>Drag the top pill to move; drag either bottom corner to resize</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/en/USAGE/drag.webp" width="260" alt="Drag the top 3-dot pill to the top edge for fullscreen or bottom edge for background"><br>
      <sub>Drag to the top edge for fullscreen, or bottom edge for background</sub>
    </td>
  </tr>
</table>

### Top Menu & Rotation

Tap the 3-dot pill at the top of a window. From left to right, the menu actions are **Fullscreen**, **Mini**, **Close**, and **Rotate**. Tap the circular-arrow Rotate button on the far right to toggle the window's orientation independently while keeping your phone in portrait.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/en/USAGE/menu.webp" width="100%" alt="Window control menu showing the circular rotate button on the far right"><br>
      <sub>Tap the top pill to open the menu; Rotate is on the far right</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/en/USAGE/landscape.webp" width="100%" alt="Browser running in a landscape floating window on a portrait phone"><br>
      <sub>Phone stays portrait while the floating window rotates to landscape</sub>
    </td>
  </tr>
</table>

### Running Multiple Windows

After opening one floating window, you can move additional apps into floating windows as well. Drag the top 3-dot pills to uncover the content you need, and shrink inactive windows into mini windows when setting them aside.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/en/USAGE/multi-window.webp" width="260" alt="Calculator and browser floating windows open side by side"><br>
      <sub>Multiple floating windows active with independent controls</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/en/USAGE/multi-mini.webp" width="260" alt="Two mini windows staggered along the right edge of the screen"><br>
      <sub>Mini windows automatically stagger along the screen edge</sub>
    </td>
  </tr>
</table>

<a name="dock"></a>

## Mini Windows & Edge Dock

1. **Minimize.** Double-tap the top 3-dot pill or resize a window down to its minimum size. Multiple mini windows stagger automatically. Tap a mini window to restore it as a regular floating window.
2. **Dock to an edge.** Push a mini window toward the left or right edge of the screen. Multiple docked windows share one edge handle.
3. **Retrieve windows.** Tap the dock handle or swipe inward from it. With one docked window, it expands into a mini window first—tap again to restore. With multiple docked windows, tap the app you want to bring back.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/en/USAGE/mini.webp" width="300" alt="Dragging a mini window toward the right edge of the screen"><br>
      <sub>Push a mini window to the left or right edge to dock it</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/en/USAGE/dock.webp" width="300" alt="Swiping inward from the right-edge dock handle to retrieve a mini window"><br>
      <sub>Tap or swipe inward on the edge handle to retrieve</sub>
    </td>
  </tr>
</table>

### Retrieve One or Expand All

Tap the edge handle to open the docked list and choose an action as marked in the screenshot:

1. **Restore one** — Tap an app icon to restore it as a regular floating window while keeping the others docked.
2. **Expand all** — Tap the dual-rectangle button at the bottom of the list to expand every docked window into a mini window.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/en/USAGE/dock-list.webp" width="260" alt="Dock drawer list showing app icons (1) and the expand-all button (2)"><br>
      <sub>Tap an icon to restore one (1), or the bottom button to expand all (2)</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/en/USAGE/multi-dock.webp" width="260" alt="Six mini windows staggered along both edges after expanding all"><br>
      <sub>After expanding all, mini windows stagger along both screen edges</sub>
    </td>
  </tr>
</table>

<a name="settings"></a>

## Window Settings

Common tuning options are grouped into three pages accessible from the home screen:

- **Window & layout** — Adjust the maximum concurrent window count (oldest unused window returns to background when exceeded), portrait/landscape/mini scale ratios, rotation lock, position/size reset, and **Reset defaults** button.
- **Frame rate & performance** — Pick one of three presets (**Smooth**, **Balanced**, **Battery**), or tap/slide per-state frame rate caps for focused, unfocused, and mini windows (set back to **Auto** to follow the system refresh rate). Tap a value pill to reveal a fine-tuning slider. Apps visible on the main display are never throttled, and caps clear automatically when expanded fullscreen or closed.
- **Appearance** — Configure custom window DPI, backdrop dimming intensity, the real-time progressive blur toggle, and the in-app **Language** setting (**Follow system** / **简体中文** / **English**).

<table>
  <tr>
    <td align="center" width="33%">
      <img src="media/en/README/README002.png" width="100%" alt="Window and layout settings"><br>
      <sub><b>Window &amp; Layout</b> · Limits, ratios, and behavior</sub>
    </td>
    <td align="center" width="33%">
      <img src="media/en/README/README008.png" width="100%" alt="Frame rate and performance settings"><br>
      <sub><b>Frame Rate &amp; Performance</b> · Presets and per-state tracks</sub>
    </td>
    <td align="center" width="33%">
      <img src="media/en/README/README009.png" width="100%" alt="Appearance settings"><br>
      <sub><b>Appearance</b> · Custom DPI, dim, live blur, and language</sub>
    </td>
  </tr>
</table>

---

[Back to Home](../README_EN.md) · [Having trouble? Check the FAQ](faq.en.md)
