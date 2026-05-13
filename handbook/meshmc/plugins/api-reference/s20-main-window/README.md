# Section 20 — Main Window API

> **Header:** `PluginAPI.h` (function pointer declarations) · **SDK:** `mmco_sdk.h` (struct definition) · **Implementation:** `PluginManager.cpp` (static trampolines) · **Backend:** `QWidget`, `QEvent::Close`, `QObject::installEventFilter()`

> **ABI:** 2 (additive — no version bump). Added in MeshMC 8.x alongside the SystemTray plugin.

---

## Overview

The Main Window API gives plugins a controlled way to **show, hide,
and intercept close events on the launcher's main window** without
ever holding a raw `QMainWindow*` pointer. All operations go through
the opaque `MMCOContext` function pointers; the launcher resolves the
real `QWidget*` internally each time.

This is what powers "minimize to tray" behaviour: a plugin installs a
close-event filter, sees `QCloseEvent`s before `MainWindow` does,
and decides whether to let the close happen (return `0`) or swallow
it and hide the window instead (return `1`).

### Function pointers

| Function | Purpose |
|---|---|
| `main_window_install_close_filter` | Install (or remove) a close-event filter callback |
| `main_window_show` | Show + raise + activate the main window |
| `main_window_hide` | Hide the main window |
| `main_window_is_visible` | Probe current visibility |

### Excerpt from `PluginAPI.h`

```c
/* S20 — Main-window helpers */

int (*main_window_install_close_filter)(void* mh,
                                        MMCOMainWindowCloseCallback cb,
                                        void* user_data);
int (*main_window_show)(void* mh);
int (*main_window_hide)(void* mh);
int (*main_window_is_visible)(void* mh);
```

---

## How the close filter works

`PluginManager` itself is a `QObject` and installs **itself** as an
`eventFilter` on the main window the first time any plugin asks to
install a close filter:

```cpp
void PluginManager::ensureCloseFilterInstalled()
{
    if (m_closeFilterInstalled) return;
    QWidget* mw = resolveMainWindow();
    if (!mw) return;
    mw->installEventFilter(this);
    m_closeFilterInstalled = true;
}
```

When Qt delivers a `QEvent::Close` to the main window, the event
filter intercepts it **before** `MainWindow::closeEvent()` runs and
walks every registered filter:

```cpp
bool PluginManager::eventFilter(QObject* watched, QEvent* event)
{
    if (event && event->type() == QEvent::Close &&
        watched == m_filteredMainWindow.data() &&
        !m_closeFilters.isEmpty()) {

        bool swallow = false;
        const auto filters = m_closeFilters;          // copy: callbacks
                                                       // may mutate the list
        for (const auto& f : filters) {
            if (!f.cb) continue;
            if (f.cb(f.user_data) != 0) swallow = true;
        }
        if (swallow) {
            static_cast<QCloseEvent*>(event)->ignore();
            if (auto* mw = qobject_cast<QWidget*>(watched)) mw->hide();
            return true;
        }
    }
    return QObject::eventFilter(watched, event);
}
```

Decision logic:

1. Every registered filter is invoked.  Each filter returns `0`
   (allow close) or `1` (swallow).
2. If **any** filter returns `1`, the close is swallowed: the event
   is `ignore()`'d (Qt does not propagate it to `closeEvent()` and
   does not destroy the window), and the host calls `hide()` on the
   main window so the user sees the same visual outcome they would
   from a real close.
3. If **all** filters return `0`, normal close proceeds and the
   launcher quits per the usual `QApplication::quitOnLastWindowClosed`
   flow.

### Why "all filters consulted, any veto wins"

Each filter must run to completion even if an earlier one already
voted to swallow — filters often do bookkeeping (saving state,
flushing caches) that should happen regardless of the final decision.
Veto wins because there is no defensible way to "un-swallow" a close
event after another filter has decided to hide instead of quit.

### Auto-cleanup on module unload

`releaseTrayResourcesForModule()` walks `m_closeFilters` and removes
every entry belonging to the unloading module. If that drops the
total to zero, the event filter itself is removed from the main
window:

```cpp
if (m_closeFilters.isEmpty() && m_closeFilterInstalled &&
    m_filteredMainWindow && !shuttingDown) {
    m_filteredMainWindow->removeEventFilter(this);
    m_closeFilterInstalled = false;
}
```

The `shuttingDown` guard skips the `removeEventFilter()` call during
`Application` teardown — Qt's signal/slot bookkeeping is fragile in
that window. (Same rationale as the `dlclose()`-is-skipped policy in
`PluginManager::shutdownAll()`.)

---

## Sub-pages

| Page | Functions documented |
|---|---|
| [Close filter](close-filter.md) | `main_window_install_close_filter` and the `MMCOMainWindowCloseCallback` callback signature |
| [Visibility](visibility.md) | `main_window_show`, `main_window_hide`, `main_window_is_visible` |

---

## Resolving the main window

`PluginManager` finds the main window by `objectName`:

```cpp
QWidget* PluginManager::resolveMainWindow()
{
    if (m_filteredMainWindow) return m_filteredMainWindow.data();
    for (auto* w : qApp->topLevelWidgets()) {
        if (w->objectName() == QStringLiteral("MainWindow")) {
            m_filteredMainWindow = w;
            return w;
        }
    }
    return nullptr;
}
```

The cached `QPointer<QWidget>` is automatically cleared by Qt if the
main window is destroyed, so plugins never see a stale pointer.

### When the main window is not yet alive

`main_window_install_close_filter()` returns `-1` if the main window
has not been built yet. The safe place to call it is from a
`MMCO_HOOK_UI_MAIN_READY` callback — by the time that hook fires the
main window is guaranteed to be alive:

```cpp
static int on_ui_main_ready(void* /*mh*/, uint32_t /*hook_id*/,
                            void* /*payload*/, void* /*ud*/)
{
    if (!g_ctx) return 0;
    g_ctx->main_window_install_close_filter(g_ctx->module_handle,
                                            on_close, nullptr);
    return 0;
}
```

---

## Cross-references

| Section | Relationship |
|---|---|
| **S19 (System Tray)** | The SystemTray reference plugin pairs `main_window_install_close_filter()` with a tray icon to implement minimize-to-tray. |
| **UI hooks** | `MMCO_HOOK_UI_MAIN_READY` (`0x0600`) — the recommended place to install a close filter. Fires once after `MainWindow` finishes assembling its top-level widgets. |

---

## Reference plugin

[SystemTray](../../../../../meshmc/plugins/SystemTray/) — uses both
`main_window_install_close_filter()` (to swallow the close and hide
into the tray) and `main_window_show()` / `main_window_hide()` (the
tray menu's "Open" / "Hide" actions).
