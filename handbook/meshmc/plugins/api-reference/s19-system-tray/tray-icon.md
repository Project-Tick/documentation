# Tray Icon — Lifecycle and Properties

> **Section:** S19 (System Tray) · **Header:** `PluginAPI.h` · **Trampolines:** `PluginManager::api_tray_*` · **Backend:** `QSystemTrayIcon`

---

## `tray_is_available()` — Probe whether a tray host exists {#tray_is_available}

### Synopsis

```c
int tray_is_available(void* mh);
```

Returns `1` if `QSystemTrayIcon::isSystemTrayAvailable()` is `true` —
i.e. the desktop session has a tray host that a `QSystemTrayIcon`
could attach to. Returns `0` otherwise.

### When to call this

Call it once during `mmco_init()` *before* `tray_create()`. If the
host has no tray, fall back gracefully (log a warning, skip the
plugin's tray features). `tray_create()` itself returns `nullptr`
when no tray is available, but probing first lets you skip the
allocation entirely.

### Implementation

```cpp
int PluginManager::api_tray_is_available(void* /*mh*/)
{
    return QSystemTrayIcon::isSystemTrayAvailable() ? 1 : 0;
}
```

The function is **not** module-aware — it ignores `mh`. The answer is
identical for every plugin in the process.

---

## `tray_create()` — Create a tray icon {#tray_create}

### Synopsis

```c
void* tray_create(void* mh, const char* icon_name, const char* tooltip);
```

Creates a new `QSystemTrayIcon`, registers it in the per-module tray
registry, and returns an opaque handle. **Does not call `show()`** —
use `tray_set_visible()` to display it.

### Parameters

| # | Name | Type | Description |
|---|------|------|-------------|
| 1 | `mh` | `void*` | Module handle. Pass `ctx->module_handle`. |
| 2 | `icon_name` | `const char*` | Initial icon. Resolved as a theme name first, then as a Qt resource path (`:/...`) or filesystem path. May be `nullptr` for no icon. |
| 3 | `tooltip` | `const char*` | Hover tooltip. May be `nullptr`. |

### Icon name resolution

The same resolution logic is used here, in `tray_set_icon()`, and in
`tray_menu_add_action()`. From `PluginManager.cpp`:

```cpp
QIcon mmco_resolve_icon(const char* name)
{
    if (!name || !*name) return QIcon();
    QString s = QString::fromUtf8(name);
    QIcon themed = QIcon::fromTheme(s);          // 1. XDG / Qt theme
    if (!themed.isNull()) return themed;
    return QIcon(s);                              // 2. resource / fs path
}
```

So all of the following work:

| Pass as `icon_name` | Resolves via |
|---|---|
| `"applications-games"` | XDG icon theme |
| `":/org.projecttick.MeshMC.svg"` | Qt resource (compiled into the launcher) |
| `":/plugins/MyPlugin/foo"` | Qt resource bundled in your plugin via icon-set |
| `"/usr/share/icons/.../foo.png"` | Filesystem path |

> **Tip:** the launcher's main-window logo lives at
> `":/org.projecttick.MeshMC.svg"` — it is the recommended choice for
> tray icons that represent MeshMC itself.

### Return value

| Condition | Value |
|---|---|
| Success | Opaque tray handle (`QSystemTrayIcon*` internally) |
| No system tray available on host | `nullptr` |
| `mh` resolves to no module | `nullptr` |

### Per-module bookkeeping

Each successful call appends a record to
`PluginManager::m_trayIcons`:

```cpp
TrayRecord rec{ mh, tray, new QObject() /* guard */ };
r->manager->m_trayIcons.append(rec);
```

The `guard` is a per-tray `QObject` that owns the signal connection
established by `tray_set_activation_cb()`. Deleting the guard severs
the connection without touching the tray itself — see the section on
`tray_set_activation_cb()` below.

### Example

```cpp
g_tray = ctx->tray_create(ctx->module_handle,
                          ":/org.projecttick.MeshMC.svg",
                          "MeshMC");
if (!g_tray) {
    MMCO_WARN(ctx, "no system tray; idle");
    return 0;
}
```

---

## `tray_destroy()` — Destroy a tray handle {#tray_destroy}

### Synopsis

```c
int tray_destroy(void* mh, void* tray_handle);
```

Destroys a tray icon previously returned by `tray_create()`. Idempotent —
passing a stale or `nullptr` handle returns `-1` without side effects.

### Parameters

| # | Name | Type | Description |
|---|------|------|-------------|
| 1 | `mh` | `void*` | Module handle. |
| 2 | `tray_handle` | `void*` | Handle from `tray_create()`. May be `nullptr` (returns `-1`). |

### Return value

| Condition | Value |
|---|---|
| Tray found and destroyed | `0` |
| Handle not owned by this module | `-1` |
| Handle is `nullptr` | `-1` |

### What it does

1. Looks up the matching `TrayRecord` in `m_trayIcons`.
2. `hide()`s the icon.
3. `deleteLater()`s both the icon and its guard `QObject`.
4. Removes the record from the vector.

You don't normally need to call this — `PluginManager` cleans up every
tray your module owns when `mmco_unload()` runs.

### Implementation

```cpp
int PluginManager::api_tray_destroy(void* mh, void* tray_handle)
{
    auto* r = rt(mh);
    if (!r || !tray_handle) return -1;
    auto& vec = r->manager->m_trayIcons;
    for (int i = 0; i < vec.size(); ++i) {
        if (vec[i].icon == tray_handle && vec[i].module_handle == mh) {
            if (vec[i].icon) {
                vec[i].icon->hide();
                vec[i].icon->deleteLater();
            }
            if (vec[i].guard) vec[i].guard->deleteLater();
            vec.removeAt(i);
            return 0;
        }
    }
    return -1;
}
```

---

## `tray_set_icon()` — Update the icon image {#tray_set_icon}

### Synopsis

```c
int tray_set_icon(void* mh, void* tray_handle, const char* icon_name);
```

Replaces the tray icon's image. Uses the same resolution rules as
`tray_create()`. Pass `nullptr` or an empty string to clear the icon.

### Return value

| Condition | Value |
|---|---|
| Success | `0` |
| `tray_handle` is `nullptr` | `-1` |

### Example — animated status indicator

```cpp
static QStringList g_frames = {
    "media-playback-start", "media-playback-pause",
    "media-playback-stop"
};
static int g_frame = 0;
static QTimer g_timer;

void start_spinner(void* mh, void* tray)
{
    QObject::connect(&g_timer, &QTimer::timeout, [mh, tray]() {
        g_ctx->tray_set_icon(mh, tray,
                             g_frames[g_frame++ % g_frames.size()]
                                 .toUtf8().constData());
    });
    g_timer.start(500);
}
```

---

## `tray_set_tooltip()` — Update the hover tooltip {#tray_set_tooltip}

### Synopsis

```c
int tray_set_tooltip(void* mh, void* tray_handle, const char* tooltip);
```

Sets the hover tooltip. Pass `nullptr` or `""` to clear it.

| Condition | Value |
|---|---|
| Success | `0` |
| `tray_handle` is `nullptr` | `-1` |

---

## `tray_set_visible()` — Show / hide the tray icon {#tray_set_visible}

### Synopsis

```c
int tray_set_visible(void* mh, void* tray_handle, int visible);
```

Calls `QSystemTrayIcon::setVisible(visible != 0)`. Newly-created tray
icons start hidden — you must call this at least once to display the
icon.

| Condition | Value |
|---|---|
| Success | `0` |
| `tray_handle` is `nullptr` | `-1` |

### Recipe — hidden notifier icon

The [DesktopNotifier](../../../../../meshmc/plugins/DesktopNotifier/)
plugin creates a tray icon but **never** shows it. It exists only as
a stable source identity for `tray_show_message()` so KDE and GNOME
do not deduplicate notifications.

```cpp
g_tray = ctx->tray_create(ctx->module_handle, "dialog-information", "MeshMC");
/* deliberately no tray_set_visible() */
```

---

## `tray_set_activation_cb()` — Click handler {#tray_set_activation_cb}

### Synopsis

```c
int tray_set_activation_cb(void* mh, void* tray_handle,
                           MMCOTrayActivationCallback cb, void* ud);
```

Registers a callback that fires when the user clicks (or otherwise
activates) the tray icon. Pass `cb = nullptr` to clear the connection.

### Callback signature

```c
typedef void (*MMCOTrayActivationCallback)(void* user_data, int reason);
```

The `reason` argument mirrors `QSystemTrayIcon::ActivationReason`:

| Value | Meaning |
|---|---|
| `0` | Unknown (rarely fires) |
| `1` | Trigger (single click on Linux/Windows tray) |
| `2` | DoubleClick |
| `3` | MiddleClick |
| `4` | Context (right click) — note that if a context menu is attached via `tray_set_menu()` it is shown automatically *and* this callback also fires |

> **Platform note:** on Wayland (StatusNotifierItem), some
> implementations collapse single click and double click to a single
> "activate" event with reason `1`. Make your callback tolerant of
> both reasons `1` and `2` if you want to handle "primary activation".

### Implementation detail — the guard `QObject`

Each tray has its own per-tray guard `QObject` (created in
`tray_create()` and stored in `TrayRecord::guard`). The guard owns the
Qt connection between the tray's `activated` signal and the trampoline
lambda. Replacing or clearing the callback works by deleting the guard
and creating a fresh one:

```cpp
if (rec.guard) rec.guard->deleteLater();
rec.guard = new QObject();
if (!cb) return 0;
QObject::connect(
    rec.icon, &QSystemTrayIcon::activated, rec.guard,
    [cb, ud](QSystemTrayIcon::ActivationReason reason) {
        cb(ud, static_cast<int>(reason));
    });
```

Qt severs every connection attached to a QObject when that QObject is
destroyed, so this trick is the simplest way to ensure no stale lambda
fires after the plugin replaces its callback.

### Return value

| Condition | Value |
|---|---|
| Success | `0` |
| `tray_handle` is `nullptr` or not owned by `mh` | `-1` |

### Example — toggle the main window on tray click

```cpp
static void on_tray_activated(void* /*ud*/, int reason)
{
    /* Respond to both single and double click (Linux/Win difference) */
    if (reason != 1 && reason != 2) return;
    if (!g_ctx) return;
    if (g_ctx->main_window_is_visible(g_ctx->module_handle))
        g_ctx->main_window_hide(g_ctx->module_handle);
    else
        g_ctx->main_window_show(g_ctx->module_handle);
}

/* ... in mmco_init: */
ctx->tray_set_activation_cb(ctx->module_handle, g_tray,
                            on_tray_activated, nullptr);
```

---

## Error summary

| Function | Returns `-1` when... |
|---|---|
| `tray_create()` | No system tray available, or `mh` invalid (returns `nullptr` rather than `-1`) |
| `tray_destroy()` | Handle is `nullptr` or not owned by `mh` |
| `tray_set_icon()` | `tray_handle` is `nullptr` |
| `tray_set_tooltip()` | `tray_handle` is `nullptr` |
| `tray_set_visible()` | `tray_handle` is `nullptr` |
| `tray_set_activation_cb()` | `tray_handle` is `nullptr` or not owned by `mh` |

Stale handles (referring to a tray that was already destroyed) silently
return `-1` rather than crashing.

---

## Thread safety

All functions in this group must be called from the main (GUI) thread.
`QSystemTrayIcon`, like all `QWidget`-adjacent Qt classes, is not
thread-safe. The launcher dispatches every MMCO hook on the main thread,
so the usual pattern of "wire everything up in `mmco_init()` and in
hook callbacks" is always correct.
