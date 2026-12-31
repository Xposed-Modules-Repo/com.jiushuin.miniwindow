# MiniWindow 开放接口

[English](open-api.en.md) · [项目首页](../README.md) · [使用指南](usage.md) · [常见问题](faq.md)

前台 Android 应用可以打开应用选择器，或请求将指定应用放进小窗。请先在 MiniWindow 确认小窗服务已连接、已授予悬浮窗权限，并启用无障碍或前台通知保活服务。

## 常用调用

将下方的 Kotlin 对象复制到调用方项目，无需额外依赖。以下各行可单独使用，请把示例包名和类名换成实际值。

```kotlin
MiniWindow.openPicker(context)
MiniWindow.openWindow(context, "com.example.app")
MiniWindow.openWindow(context, "com.example.app", mini = true)
MiniWindow.openWindow(context, ComponentName("com.example.app", "com.example.app.MainActivity"))
```

`openPicker` 返回 `true` 表示系统接受了启动请求。`openWindow` 返回 `true` 只表示已发出广播。保活服务运行时才会动态注册接收器，广播没有开窗成功回执。

## Kotlin 封装

```kotlin
import android.app.Activity
import android.content.ActivityNotFoundException
import android.content.ComponentName
import android.content.Context
import android.content.Intent

object MiniWindow {
    private const val APP = "com.jiushuin.miniwindow"

    fun openPicker(context: Context): Boolean {
        val intent = Intent().setClassName(APP, "$APP.feature.sidebar.PickerEntryActivity")
        if (context !is Activity) intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        return try {
            context.startActivity(intent)
            true
        } catch (_: ActivityNotFoundException) {
            false
        } catch (_: SecurityException) {
            false
        }
    }

    fun openWindow(context: Context, packageName: String, mini: Boolean = false): Boolean {
        val entry = context.packageManager.getLaunchIntentForPackage(packageName)?.component
            ?: return false
        return openWindow(context, entry, mini = mini)
    }

    fun openWindow(
        context: Context, target: ComponentName,
        userId: Int = 0, mini: Boolean = false,
    ): Boolean {
        if (userId < 0 || target.packageName.isBlank() || target.className.isBlank()) return false
        val request = Intent("$APP.action.LAUNCH_WINDOW").setPackage(APP)
            .putExtra("package", target.packageName)
            .putExtra("activity", target.className)
            .putExtra("user", userId)
            .putExtra("mini", mini)
        return try {
            context.sendBroadcast(request)
            true
        } catch (_: SecurityException) {
            false
        }
    }
}
```

按包名调用时，调用方须能查询目标应用的启动 Activity。受 Android 包可见性限制时，可在调用方的 `AndroidManifest.xml` 中将下列内容放在 `<manifest>` 内，与 `<application>` 同级。已知完整组件名时可直接使用 `ComponentName` 重载。

```xml
<queries>
    <package android:name="com.example.app" />
</queries>
```

包名重载按默认用户 `0` 启动。工作资料或应用分身请使用组件重载，传入对应的 `userId`。目标用户须在 MiniWindow 可访问的资料中，首次启动请选择可对外启动的 Activity。

## 现有调用协议

- 选择器使用显式 Activity `com.jiushuin.miniwindow.feature.sidebar.PickerEntryActivity`，与[快捷磁贴](../app/src/main/java/com/jiushuin/miniwindow/feature/sidebar/SidebarEntryPoints.kt)共用入口。
- 小窗广播使用 `com.jiushuin.miniwindow.action.LAUNCH_WINDOW`，目标包为 `com.jiushuin.miniwindow`。传入 `package` 和 `activity` 两个字符串，或使用 `putExtra(Intent.EXTRA_INTENT, Intent().setComponent(target))`。内层 Intent 的组件优先，其他数据、标志及授权均不透传。

| 可选字段 | 类型 | 默认值 | 用途 |
| --- | --- | --- | --- |
| `user` | Int | `0` | 目标 Android 用户 ID |
| `mini` | Boolean | `false` | 直接进入迷你窗 |
| `task_id` | Int | `-1` | 已有任务提示。宿主会核对应用和用户 |
| `anchor_x`、`anchor_y` | Int | `-1` | 普通窗的中心位置，单位为屏幕像素。两者都非负时生效，最终位置受屏幕边界约束 |

可查阅[广播接收器](../app/src/main/java/com/jiushuin/miniwindow/ipc/WindowCommands.kt)和[请求校验](../app/src/main/java/com/jiushuin/miniwindow/ipc/WindowCommands.kt)。
