# Notifications — `tray_show_message()`

> **Section:** S19 (System Tray) · **Header:** `PluginAPI.h` · **Trampoline:** `PluginManager::api_tray_show_message` · **Backend:** `QSystemTrayIcon::showMessage()`

---

## `tray_show_message()` — Display a desktop notification {#tray_show_message}

### Synopsis

```c
int tray_show_message(void* mh, void* tray_handle,
                      const char* title, const char* message,
                      int icon_type, int msecs);
```

Displays a native desktop notification through Qt's
`QSystemTrayIcon::showMessage()`. On modern desktops this is routed to
the platform's native notification surface:

| Platform | Backend |
|---|---|
| Linux KDE / GNOME / wlroots | `org.freedesktop.Notifications` (DBus) |
| Linux X11 (no DE) | Balloon tooltip falling out of the tray icon |
| Windows 10+ | Toast notification (Action Center) |
| Windows 7 / 8 | Balloon tip |
| macOS | `NSUserNotificationCenter` |

### Parameters

| # | Name | Type | Description |
|---|------|------|-------------|
| 1 | `mh` | `void*` | Module handle. |
| 2 | `tray_handle` | `void*` | Tray to use as the notification source, OR `nullptr` for a transient throwaway icon (see below). |
| 3 | `title` | `const char*` | Notification title. May be `nullptr` (becomes empty string). |
| 4 | `message` | `const char*` | Notification body. May be `nullptr`. |
| 5 | `icon_type` | `int` | Icon glyph — see table below. |
| 6 | `msecs` | `int` | Auto-dismiss timeout hint in milliseconds. `0` or negative becomes `10000` (10 s). The platform may ignore this hint. |

### `icon_type` values

Maps to `QSystemTrayIcon::MessageIcon`:

| Value | Constant | Glyph |
|---|---|---|
| `0` | `NoIcon` | No glyph |
| `1` | `Information` | Blue / generic info |
| `2` | `Warning` | Yellow / warning |
| `3` | `Critical` | Red / error |

Anything else falls through to `NoIcon`.

### Transient mode (`tray_handle == nullptr`)

If `tray_handle` is `nullptr`, the host creates a **temporary hidden
tray icon**, calls `showMessage()` on it, and tears it down a few
hundred milliseconds after the timeout expires:

```cpp
auto* tray = new QSystemTrayIcon();
tray->show();
tray->showMessage(qtitle, qmsg, micon, msecs);
QTimer::singleShot(msecs + 500, tray, [tray]() {
    if (tray) { tray->hide(); tray->deleteLater(); }
});
```

This is convenient for plugins that don't need a persistent tray
indicator (the [BackupSystem](../../../../../meshmc/plugins/BackupSystem/)
style — fire-and-forget alerts). The downside is that some platforms
deduplicate notifications by source identity, so a fresh tray every
time may suppress notifications when several arrive in quick
succession.

The [DesktopNotifier](../../../../../meshmc/plugins/DesktopNotifier/)
reference plugin uses the opposite pattern: a **single hidden
long-lived tray icon** that stays alive for the entire launcher
session. That gives every notification a stable source identity and
avoids any deduplication.

### Return value

| Condition | Value |
|---|---|
| Success | `0` |
| Transient mode and no tray is available | `-1` |
| `mh` resolves to no module (transient mode only) | `-1` |

### Auto-show / auto-restore for persistent trays

If you pass a real tray handle but the tray is hidden, the
implementation shows it temporarily, fires the message, and hides
it again on a timer:

```cpp
if (!wasVisible) tray->show();
tray->showMessage(qtitle, qmsg, micon, msecs);
if (!wasVisible) {
    QTimer::singleShot(msecs + 200, tray, [tray]() {
        if (tray) tray->hide();
    });
}
```

The 200 ms overshoot makes sure the platform has finished raising the
toast before the icon disappears.

### Implementation

```cpp
int PluginManager::api_tray_show_message(void* mh, void* tray_handle,
                                         const char* title,
                                         const char* message,
                                         int icon_type, int msecs)
{
    if (msecs <= 0) msecs = 10000;
    const QString qtitle = QString::fromUtf8(title ? title : "");
    const QString qmsg   = QString::fromUtf8(message ? message : "");
    const auto micon     = mmco_message_icon(icon_type);

    if (tray_handle) {
        /* persistent path with hide / restore */
        ...
        return 0;
    }

    /* transient path */
    if (!QSystemTrayIcon::isSystemTrayAvailable()) return -1;
    auto* tray = new QSystemTrayIcon();
    tray->show();
    tray->showMessage(qtitle, qmsg, micon, msecs);
    QTimer::singleShot(msecs + 500, tray, [tray]() {
        if (tray) { tray->hide(); tray->deleteLater(); }
    });
    return 0;
}
```

---

## Use cases

### Fire-and-forget alert (no persistent tray)

```cpp
g_ctx->tray_show_message(mh, /*tray_handle=*/nullptr,
                         "Backup complete",
                         "Saved 3.2 GB to /backups/2026-05-12.zip",
                         /*Info=*/1,
                         /*msec=*/5000);
```

### Lifecycle-driven notifications

```cpp
static int on_instance_pre_launch(void* /*mh*/, uint32_t /*hook_id*/,
                                  void* payload, void* /*ud*/)
{
    auto* info = static_cast<MMCOInstanceInfo*>(payload);
    if (!info) return 0;
    g_ctx->tray_show_message(g_ctx->module_handle, g_persistent_tray,
                             "MeshMC instance starting",
                             QStringLiteral("Launching %1…")
                                 .arg(QString::fromUtf8(info->instance_name))
                                 .toUtf8().constData(),
                             1, 5000);
    return 0;
}
```

### Critical alert with longer timeout

```cpp
g_ctx->tray_show_message(mh, g_tray,
                         "Update available",
                         "MeshMC 9.0 is ready to install.",
                         /*Critical=*/3,
                         /*30 s*/30000);
```

---

## Caveats

### Notifications can be silently dropped

Some Linux desktops route notifications through DBus to a daemon that
may be missing, paused (Do Not Disturb), or configured to suppress
this application. There is no callback that tells the plugin whether
the notification was actually displayed. Treat `tray_show_message()`
as best-effort.

### Rate limiting

Modern desktops will collapse repeated notifications from the same
source into "X new notifications" or simply drop later ones. If your
plugin can fire many notifications rapidly (e.g. on every download
progress update), batch or debounce them in plugin code rather than
relying on the platform.

### `msecs` is a hint, not a guarantee

- KDE Plasma respects `msecs` exactly.
- GNOME Shell ignores it and uses its own timeout.
- Windows toasts have a fixed dismiss policy controlled by the user.
- macOS notifications stay until dismissed.

Don't write code that depends on a notification disappearing after
exactly `msecs` milliseconds.

### Wayland sandboxing

Flatpak / Snap MeshMC builds run in sandboxes that need explicit
`--talk-name=org.freedesktop.Notifications` permission to dispatch
notifications. If notifications don't appear in a sandboxed build,
this is the first thing to check — `tray_is_available()` will still
return `1` because the tray itself works.

---

## Cross-references

| Section | Relationship |
|---|---|
| [Tray Icon](tray-icon.md) | `tray_create()` produces the handle you (optionally) pass to `tray_show_message()`. |
| [Menus](tray-menus.md) | Notifications are orthogonal to menus — both can coexist on the same tray icon. |
| **S1 (Logging)** | `log_info()` and friends write to MeshMC's log; `tray_show_message()` writes to the desktop. Use both for important events. |
