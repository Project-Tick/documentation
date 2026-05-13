# Main Window Visibility

> **Section:** S20 (Main Window) · **Header:** `PluginAPI.h` · **Trampolines:** `PluginManager::api_main_window_show / _hide / _is_visible` · **Backend:** `QWidget::show()`, `QWidget::hide()`, `QWidget::raise()`, `QWidget::activateWindow()`

---

## `main_window_show()` — Show, raise, and activate {#main_window_show}

### Synopsis

```c
int main_window_show(void* mh);
```

Brings the main window back from a hidden state and gives it focus.
The implementation calls three Qt methods in sequence:

```cpp
mw->show();
mw->raise();
mw->activateWindow();
```

- `show()` makes the window visible.
- `raise()` brings it to the top of the window stack.
- `activateWindow()` requests window-manager focus.

The combination is what users expect from a "Show MeshMC" tray menu
action — the window pops back to the foreground and is ready to
receive keyboard input.

### Return value

| Condition | Value |
|---|---|
| Success | `0` |
| Main window not yet alive | `-1` |
| `mh` invalid | `-1` |

### Caveat — `activateWindow()` is a hint

Wayland and modern Windows window managers may refuse to steal focus
from another app for security reasons. `activateWindow()` becomes a
"please" rather than a "shall" in those environments — the user may
see the window come to the front without focus, or see a taskbar
flash instead of a true raise. There is nothing the plugin can do
about this; it is desktop policy.

---

## `main_window_hide()` — Hide the main window {#main_window_hide}

### Synopsis

```c
int main_window_hide(void* mh);
```

Calls `QWidget::hide()`. The window stops being visible but is **not**
destroyed — it can be re-shown later with `main_window_show()`.

### Effect on `QApplication`

`hide()` does **not** trigger `QApplication::quitOnLastWindowClosed`.
A hidden main window is still alive, just invisible, so the application
keeps running. This is what makes "minimize to tray" possible: the
SystemTray plugin's close filter swallows the close event, the host
calls `hide()`, and the launcher quietly continues in the background.

### Return value

| Condition | Value |
|---|---|
| Success | `0` |
| Main window not yet alive | `-1` |
| `mh` invalid | `-1` |

---

## `main_window_is_visible()` — Probe visibility {#main_window_is_visible}

### Synopsis

```c
int main_window_is_visible(void* mh);
```

Returns `1` if the main window currently has `isVisible() == true`,
`0` otherwise (including when the window does not exist).

### Use case — toggle on tray click

```cpp
static void on_tray_activated(void* /*ud*/, int reason)
{
    if (reason != 1 && reason != 2) return;  /* Trigger / DoubleClick */
    if (g_ctx->main_window_is_visible(g_ctx->module_handle))
        g_ctx->main_window_hide(g_ctx->module_handle);
    else
        g_ctx->main_window_show(g_ctx->module_handle);
}
```

### Return value

| Condition | Value |
|---|---|
| Window exists and is visible | `1` |
| Window exists but hidden | `0` |
| Window does not exist | `0` |
| `mh` invalid | `0` |

### Difference between "visible" and "active"

`isVisible()` returns `true` if Qt would draw the widget — even if
the window is fully obscured by another window, minimized to the
taskbar, or sitting on a different workspace. There is no API in S20
to query whether the window currently has focus; if you need that,
listen for `QEvent::WindowActivate` / `WindowDeactivate` yourself
via the main window pointer you obtain through Qt's normal
`qApp->topLevelWidgets()` walk — but that bypasses the SDK and is
discouraged.

---

## Quick recipe — tray-driven show/hide pair

```cpp
static void on_show(void* /*ud*/) { g_ctx->main_window_show(g_ctx->module_handle); }
static void on_hide(void* /*ud*/) { g_ctx->main_window_hide(g_ctx->module_handle); }

void build_tray_menu(void* mh, void* menu)
{
    g_ctx->tray_menu_add_action(mh, menu, "Open MeshMC", nullptr, on_show, nullptr);
    g_ctx->tray_menu_add_action(mh, menu, "Hide window", nullptr, on_hide, nullptr);
}
```

---

## Cross-references

| Section | Relationship |
|---|---|
| [Close filter](close-filter.md) | Hide-and-keep-running depends on a swallowing close filter being installed. |
| [Tray Icon](../s19-system-tray/tray-icon.md) | `tray_set_activation_cb()` is where you typically wire a left-click to `main_window_show()`. |
| [Tray Menus](../s19-system-tray/tray-menus.md) | The "Open MeshMC" and "Quit" entries on a tray menu use these calls. |
