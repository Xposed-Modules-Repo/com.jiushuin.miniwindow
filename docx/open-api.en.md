# MiniWindow API

[简体中文](open-api.md) · [Home](../README_EN.md) · [Usage Guide](usage.en.md) · [FAQ](faq.en.md)

A foreground Android app can open the picker or request a window for a target app. In MiniWindow, check the connection to the window service, grant overlay access and start either the accessibility service or the foreground service.

## Common calls

Copy the Kotlin object below into your app. It requires no extra dependencies. Each example is independent. Supply the actual package and class names.

```kotlin
MiniWindow.openPicker(context)
MiniWindow.openWindow(context, "com.example.app")
MiniWindow.openWindow(context, "com.example.app", mini = true)
MiniWindow.openWindow(context, ComponentName("com.example.app", "com.example.app.MainActivity"))
```

A `true` result from `openPicker` means Android accepted the activity request. For `openWindow` it means only that the broadcast was sent. A running keep-alive service registers the receiver. No window creation acknowledgment is sent.

## Kotlin helper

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

The package overload needs to discover the launcher activity. If package visibility limits the lookup, place the following entry inside `<manifest>` alongside `<application>` in the caller’s `AndroidManifest.xml`. Use the `ComponentName` overload when you know the full class name.

```xml
<queries>
    <package android:name="com.example.app" />
</queries>
```

The package overload targets user `0`. For a work profile or cloned app, supply the appropriate `userId` to the component overload. MiniWindow must have access to the profile. Use an externally launchable activity for a fresh launch.

## Existing protocol

- Launch `com.jiushuin.miniwindow.feature.sidebar.PickerEntryActivity` explicitly to open the picker. The [Quick Settings tile](../app/src/main/java/com/jiushuin/miniwindow/feature/sidebar/SidebarEntryPoints.kt) uses this entry point.
- Send `com.jiushuin.miniwindow.action.LAUNCH_WINDOW` to package `com.jiushuin.miniwindow`. Pass the strings `package` and `activity` or use `putExtra(Intent.EXTRA_INTENT, Intent().setComponent(target))`. The embedded component takes priority. Other data, flags and grants are discarded.

| Optional field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `user` | Int | `0` | Android user ID |
| `mini` | Boolean | `false` | Start in mini mode |
| `task_id` | Int | `-1` | Existing task hint. The host checks the package and profile |
| `anchor_x`, `anchor_y` | Int | `-1` | Normal window center in screen pixels. Both must be nonnegative. The position is constrained to the screen |

See the [receiver](../app/src/main/java/com/jiushuin/miniwindow/ipc/WindowCommands.kt) and [request validation](../app/src/main/java/com/jiushuin/miniwindow/ipc/WindowCommands.kt).
