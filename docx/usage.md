# MiniWindow 使用指南

[English](usage.en.md) · [项目首页](../README.md) · [应用升级日志](changelog.md) · [常见问题](faq.md) · [开放接口](open-api.md)

第一次使用？先完成[安装与配置](#setup)，再用[快捷磁贴](#tile)打开第一个小窗。

**打开小窗**　[快捷磁贴](#tile) · [侧边栏](#sidebar) · [上滑悬停](#swipe) · [通知小窗](#notification)

**管理小窗**　[窗口操作](#controls) · [迷你窗与贴边收纳](#dock) · [窗口设置](#settings)

<a name="setup"></a>

## 安装与配置

需要 Android 13 或更高版本、Root 权限和兼容传统 Xposed API 的模块框架。MiniWindow 基于 Android 16 开发，仅在此系统上进行了实机测试验证，不同系统和桌面版本的手势支持可能有差异。

1. **启用模块。** 安装 MiniWindow APK，在模块管理器中启用 MiniWindow。作用域勾选「系统框架」「系统界面」、MiniWindow 自身和正在使用的桌面。
2. **重启并检查连接。** 保存工作后重启设备，打开 MiniWindow，确认首页顶部 Xposed 显示「已激活」，小窗服务显示「已连接」；如需重新检测，可进入「服务与权限」点击右上角刷新按钮。
3. **授予悬浮窗权限。** 进入「服务与权限」→「悬浮窗权限」，允许 MiniWindow 显示在其他应用上层。
4. **选择保活方式。** 在「保活服务类型」中二选一。选择「无障碍服务」后，到系统设置开启 MiniWindow 保活服务。选择「前台通知服务」则通过常驻通知保活。

安装或更新后，可在「关于」查看「运行中的内核」。内核版本独立于应用构建号维护，仅在显示「待重启」时才需要保存工作并重启设备。

<a name="tile"></a>

## 快捷磁贴

首次使用时，下拉系统快捷设置面板，点击编辑按钮，将「选择小窗应用」添加到常用磁贴。

1. 点击图中圈出的「选择小窗应用」磁贴。
2. 在屏幕边缘的列表中点选应用。图中以「个人安全」为例。若列表中没有目标应用，点「所有应用」搜索。
3. 应用会以小窗形式打开。按住窗口顶部的三点即可移动小窗。

<table>
  <tr>
    <td align="center" width="33%">
      <img src="media/USAGE/tile.webp" width="100%" alt="快捷设置面板中，双窗口图标对应「选择小窗应用」磁贴"><br>
      <sub>① 点击「选择小窗应用」磁贴</sub>
    </td>
    <td align="center" width="33%">
      <img src="media/USAGE/tile-picker.webp" width="100%" alt="在应用列表中点击「个人安全」，也可从顶部进入「所有应用」"><br>
      <sub>② 点选应用，或从顶部进入「所有应用」</sub>
    </td>
    <td align="center" width="33%">
      <img src="media/USAGE/tile-result.webp" width="100%" alt="「个人安全」已在小窗中打开，箭头指向顶部三点控制区"><br>
      <sub>③ 应用以小窗打开，按住顶部三点拖动</sub>
    </td>
  </tr>
</table>

<a name="sidebar"></a>

## 侧边栏

在「快捷与通知」开启「全局侧边栏」，选择左侧或右侧停靠，按需调整不透明度。

<p align="center">
  <img src="media/USAGE/sidebar.webp" width="520" alt="「快捷与通知」中的全局侧边栏开关、快捷应用和排序入口"><br>
  <sub>在「快捷与通知」中开启全局侧边栏，并管理快捷应用与排序</sub>
</p>

- **打开应用**　轻点屏幕边缘的提手，或从提手向屏幕内侧滑动，再点应用图标。
- **浏览全部应用**　点侧边栏顶部的「所有应用」展开完整应用列表，支持搜索、右侧字母索引定位和应用分身。面板带有背景模糊与列表边缘实时渐进模糊，可在「外观」中开关。
- **整理常用应用**　在「快捷应用」中勾选应用，再到「快捷应用排序」用上下箭头调整顺序。
- **移动提手**　沿屏幕边缘上下拖动，松手后记住新位置。

<p align="center">
  <img src="media/USAGE/sidebar-all-apps.webp" width="280" alt="侧边栏「所有应用」界面，支持搜索、字母索引以及背景和列表边缘渐进模糊"><br>
  <sub>侧边栏「所有应用」· 支持搜索、字母索引与实时渐进模糊</sub>
</p>

<a name="swipe"></a>

## 上滑悬停

适用于 Launcher3 和 Pixel Launcher。从正在使用的应用底部上滑并悬停，看到「继续上滑」时继续向上拖，提示变成「松手小窗」后松开手指。当前应用就会切换为小窗。

其他桌面可使用[快捷磁贴](#tile)或[侧边栏](#sidebar)。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/USAGE/swipe-pull.webp" width="260" alt="看到「继续上滑」时，手指继续向上拖动"><br>
      <sub>① 出现「继续上滑」提示时继续向上拖动</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/USAGE/swipe.webp" width="260" alt="提示变为「松手小窗」时松开手指"><br>
      <sub>② 提示变为「松手小窗」后松开手指</sub>
    </td>
  </tr>
</table>

<a name="notification"></a>

## 通知小窗

1. 在「服务与权限」授予「通知使用权」，并在系统设置中允许 MiniWindow 发送通知。
2. 进入「快捷与通知」，开启「通知小窗打开」，在「接管通知应用」中选择目标应用。确认系统通知渠道「小窗应用通知」已开启。
3. 收到新通知后，点击「小窗打开」进入对应应用的入口页。要直达原通知指向的页面，请点通知正文。

仅处理可清除、点击后会打开页面的普通通知，分组汇总通知除外。同一应用的主应用与分身只能选一个接管通知。

<p align="center">
  <img src="media/USAGE/notification.webp" width="520" alt="开启「通知小窗打开」后，在下方选择要接管通知的应用"><br>
  <sub>开启「通知小窗打开」，再进入「接管通知应用」选择目标应用</sub>
</p>

<a name="controls"></a>

## 窗口操作

| 想做什么 | 操作 |
| --- | --- |
| 移动 | 按住窗口顶部的三点控制区拖动 |
| 缩放 | 拖动左下角或右下角的圆角提手 |
| 打开菜单 | 轻点顶部三点，可选择放大、缩小、关闭或旋转 |
| 恢复全屏 | 拖动顶部三点到屏幕顶端，继续上滑，看到「松手全屏」后松开 |
| 退到后台 | 拖动顶部三点到屏幕底端，继续下滑，看到「松手放入后台」后松开 |

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/USAGE/handles.webp" width="260" alt="按住顶部三点移动小窗，拖动任一底角向内缩小或向外放大"><br>
      <sub>拖动顶部三点移动，拖动双底角自由缩放</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/USAGE/drag.webp" width="260" alt="按住顶部三点，向上拖至屏幕顶端恢复全屏，向下拖至底端退到后台"><br>
      <sub>拖至屏幕顶端恢复全屏，拖至底端退到后台</sub>
    </td>
  </tr>
</table>

### 顶部菜单与旋转

轻点小窗顶部的三点，菜单从左到右依次为「放大」「缩小」「关闭」「旋转」。点最右侧的旋转按钮，可单独切换小窗的横竖方向，手机仍可保持竖屏。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/USAGE/menu.webp" width="100%" alt="菜单最右侧的圆形箭头是旋转按钮"><br>
      <sub>轻点顶部三点展开菜单，最右侧为旋转按钮</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/USAGE/landscape.webp" width="100%" alt="手机保持竖屏，浏览器小窗切换到横屏"><br>
      <sub>手机保持竖屏，小窗独立切换为横屏</sub>
    </td>
  </tr>
</table>

### 同时使用多个小窗

打开第一个小窗后，可以继续把其他应用切换为小窗。拖动顶部三点，让需要查看的内容露出来。暂时不用时，可以把两个窗口分别缩成迷你窗。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/USAGE/multi-window.webp" width="260" alt="计算器与浏览器两个普通小窗同时显示"><br>
      <sub>多个普通小窗同时显示并独立操作</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/USAGE/multi-mini.webp" width="260" alt="两个窗口缩小后在屏幕右侧上下错开"><br>
      <sub>缩小为迷你窗后在屏幕侧边自动错开</sub>
    </td>
  </tr>
</table>

<a name="dock"></a>

## 迷你窗与贴边收纳

1. **缩成迷你窗。** 双击顶部三点，或将小窗缩到最小。多个迷你窗会自动错开。轻点迷你窗可恢复普通小窗。
2. **收进屏幕边缘。** 把迷你窗推向屏幕左侧或右侧。收纳多个窗口后，它们共用一个提手。
3. **取回窗口。** 点击收纳提手或从提手向内滑。只有一个窗口时会先展开为迷你窗，再点一下恢复。收纳了多个窗口时，直接点选要恢复的应用。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/USAGE/mini.webp" width="300" alt="向右拖动迷你窗，把它推到屏幕边缘"><br>
      <sub>将迷你窗推向屏幕左/右边缘贴边收纳</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/USAGE/dock.webp" width="300" alt="从右侧的收纳提手向内滑动，取回迷你窗"><br>
      <sub>轻点或向内滑动边缘提手取回迷你窗</sub>
    </td>
  </tr>
</table>

### 取回一个或全部窗口

点击边缘提手打开收纳列表，按图中标记选择操作。

1. **单独取回**　点要使用的应用图标，它会恢复为普通小窗，其他窗口仍留在边缘。
2. **全部展开**　点列表底部的双矩形按钮，所有窗口都会展开为迷你窗。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/USAGE/dock-list.webp" width="260" alt="收纳列表中的应用图标（1）和全部展开按钮（2）"><br>
      <sub>点选图标单独取回（1），或点底部按钮全部展开（2）</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/USAGE/multi-dock.webp" width="260" alt="全部展开后，六个迷你窗在屏幕两侧自动错开排列"><br>
      <sub>全部展开后，多个迷你窗沿屏幕两侧自动错开排列</sub>
    </td>
  </tr>
</table>

<a name="settings"></a>

## 窗口设置

常用参数分布在首页的三个页面里，按需要调整即可：

- **窗口与布局**　调整多窗数量上限（超过上限时将最早小窗退回后台）、竖屏/横屏/迷你窗比例、方向锁定，以及重置位置与大小或恢复默认参数。
- **帧率与性能**　提供「流畅优先」「均衡省电」「长效续航」三种一键性能策略，也可按焦点小窗、非焦点小窗和迷你窗分别点选或滑动切换帧率上限（切回「自动」即跟随系统刷新率），点击数值胶囊可展开精细滑块微调。主屏应用不受限制，展开全屏或关闭后自动解除。
- **外观**　设置自定义小窗 DPI、背景压暗强度、应用界面的实时渐进模糊开关，以及应用语言（跟随系统 / 简体中文 / English）。

<table>
  <tr>
    <td align="center" width="33%">
      <img src="media/README/README002.png" width="100%" alt="窗口与布局"><br>
      <sub><b>窗口与布局</b> · 多窗上限、比例与行为</sub>
    </td>
    <td align="center" width="33%">
      <img src="media/README/README008.png" width="100%" alt="帧率与性能"><br>
      <sub><b>帧率与性能</b> · 策略预设与分状态滑块</sub>
    </td>
    <td align="center" width="33%">
      <img src="media/README/README009.png" width="100%" alt="外观"><br>
      <sub><b>外观</b> · 小窗 DPI、压暗、实时模糊与语言</sub>
    </td>
  </tr>
</table>

---

[回到项目首页](../README.md) · [遇到问题？查看排查步骤](faq.md)