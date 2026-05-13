# Close Event Filter — `main_window_install_close_filter()`

> **Section:** S20 (Main Window) · **Header:** `PluginAPI.h` · **Trampoline:** `PluginManager::api_main_window_install_close_filter` · **Backend:** `QObject::installEventFilter()`, `QEvent::Close`

---

## `main_window_install_close_filter()` {#install_close_filter}

### Synopsis

```c
int main_window_install_close_filter(void* mh,
                                     MMCOMainWindowCloseCallback cb,
                                     void* user_data);
```

Installs a callback that runs whenever the main window receives a
`QCloseEvent`. The callback decides whether the close proceeds or is
swallowed and the window is hidden instead.

### Callback signature

```c
typedef int (*MMCOMainWindowCloseCallback)(void* user_data);
```

| Return value | Meaning |
|---|---|
| `0` | Allow the close to proceed normally (default Qt behaviour — the window will close and, if it was the last top-level window, `QApplication::quit()` is invoked). |
| `1` (any non-zero) | **Swallow** the close event. The launcher calls `event->ignore()` and then `mw->hide()`. The application keeps running. |

### Parameters

| # | Name | Type | Description |
|---|------|------|-------------|
| 1 | `mh` | `void*` | Module handle. Pass `ctx->module_handle`. |
| 2 | `cb` | `MMCOMainWindowCloseCallback` | Callback. Pass `nullptr` to clear every filter previously installed by this module. |
| 3 | `user_data` | `void*` | Opaque pointer forwarded to the callback. |

### Return value

| Condition | Value |
|---|---|
| Success — filter registered | `0` |
| Success — all filters by `mh` cleared (`cb == nullptr`) | `0` |
| Main window not yet alive | `-1` |
| `mh` invalid | `-1` |

### Multi-filter semantics

A single module may install multiple filters by calling
`main_window_install_close_filter()` with different `cb`/`user_data`
combinations. Multiple modules may also each install their own. When a
close event arrives, **every** filter runs in registration order, and
**any one** returning non-zero is enough to swallow the close.

This means a plugin cannot rely on "swallow → no more filters run" —
filters later in the chain still execute their bookkeeping. That is by
design: filters often need to run side-effects (saving state, updating
caches) independently of the eventual veto decision.

### Clearing filters

```c
g_ctx->main_window_install_close_filter(mh, nullptr, nullptr);
```

Pass `cb = nullptr` to remove every filter previously installed by
this module. The `user_data` argument is ignored in this mode.

You normally do not need to call this — `releaseTrayResourcesForModule()`
clears every filter your module owns when the plugin unloads.

### Recommended hook

Call this from a `MMCO_HOOK_UI_MAIN_READY` callback (`0x0600`).
By the time that hook fires, the main window is guaranteed to exist
and `resolveMainWindow()` will succeed. Calling earlier (e.g. from
`mmco_init()`) often returns `-1` because the main window has not
been built yet.

```cpp
static int on_close_event(void* /*ud*/)
{
    if (!user_wants_minimize_to_tray()) return 0;
    g_ctx->tray_show_message(g_ctx->module_handle, g_tray,
                             "MeshMC", "Still running in the tray",
                             /*Info=*/1, 5000);
    return 1;  /* swallow */
}

static int on_ui_main_ready(void* /*mh*/, uint32_t /*hook_id*/,
                            void* /*payload*/, void* /*ud*/)
{
    g_ctx->main_window_install_close_filter(g_ctx->module_handle,
                                            on_close_event, nullptr);
    return 0;
}

extern "C" int mmco_init(MMCOContext* ctx)
{
    g_ctx = ctx;
    ctx->hook_register(ctx->module_handle, MMCO_HOOK_UI_MAIN_READY,
                       on_ui_main_ready, nullptr);
    return 0;
}
```

### Stateful filters

The `user_data` pointer lets the same callback handle different state
for different module configurations:

```cpp
struct FilterCtx {
    QString reason;
    bool show_notification;
};

static int filter_cb(void* ud)
{
    auto* ctx = static_cast<FilterCtx*>(ud);
    if (ctx->show_notification)
        g_ctx->tray_show_message(/*…*/);
    return 1;  /* always swallow */
}

static FilterCtx g_filter_state{ "user preference", true };

g_ctx->main_window_install_close_filter(mh, filter_cb, &g_filter_state);
```

The plugin owns `user_data` — the launcher never frees it. Make sure
its lifetime exceeds the lifetime of the filter registration (file-
scope `static` is the simplest approach).

### What "swallowed" looks like

When a filter returns non-zero, the launcher:

1. Calls `event->ignore()` on the `QCloseEvent`. Qt skips
   `MainWindow::closeEvent()` and does **not** destroy the window.
2. Calls `mw->hide()` so the user sees the same visual result they
   would from a real close (the window disappears).
3. Returns `true` from the event filter, telling Qt not to propagate
   the event further.

Because `QApplication::quitOnLastWindowClosed` only fires on actual
window closure, the application keeps running — the main window
becomes a hidden but live top-level widget that can be re-shown later
via `main_window_show()`.

### Worked example — minimize to tray

```cpp
static bool g_tray_hint_shown = false;

static int on_close(void* /*ud*/)
{
    /* Honour the plugin's "minimize_to_tray" setting */
    const char* v = g_ctx->setting_get(g_ctx->module_handle,
                                       "minimize_to_tray");
    if (!v || QString::fromUtf8(v) != "1")
        return 0;  /* normal close */

    /* First time only: tell the user what just happened */
    if (!g_tray_hint_shown) {
        g_tray_hint_shown = true;
        g_ctx->tray_show_message(
            g_ctx->module_handle, g_tray,
            "MeshMC is still running",
            "Use the tray icon to bring the window back or quit "
            "the launcher.", /*Info=*/1, 6000);
    }
    return 1;  /* swallow */
}
```

This is exactly the pattern the SystemTray reference plugin uses.

---

## Error conditions

| Condition | Return value | Effect |
|---|---|---|
| Main window not built yet | `-1` | No registration. Retry from `MMCO_HOOK_UI_MAIN_READY`. |
| `cb == nullptr` and no prior filters | `0` | No-op success. |
| `cb == nullptr` and the module had filters | `0` | All cleared. Event filter is removed from the main window if no other module has filters. |

There is no failure mode for "callback is invalid" — the launcher
simply stores the function pointer and assumes it is callable. If you
pass a stale pointer from a freed compilation unit you will crash on
the next close event.

---

## Cross-references

| Section | Relationship |
|---|---|
| [Visibility](visibility.md) | `main_window_show()` is the natural counterpart for the tray menu's "Open" action — pair it with a swallowing close filter. |
| [Tray notifications](../s19-system-tray/tray-notifications.md) | A swallowing filter usually wants to tell the user the launcher is still running. Use `tray_show_message()` for that. |
| **UI hooks** | `MMCO_HOOK_UI_MAIN_READY` (`0x0600`) is the recommended hook from which to install close filters. |
