# Section 19 — System Tray API

> **Header:** `PluginAPI.h` (function pointer declarations) · **SDK:** `mmco_sdk.h` (struct definition) · **Implementation:** `PluginManager.cpp` (static trampolines) · **Backend:** `QSystemTrayIcon`, `QMenu`, `QAction`

> **ABI:** 2 (additive — no version bump). Added in MeshMC 8.x alongside the SystemTray and DesktopNotifier reference plugins.

---

## Overview

The System Tray API lets a plugin own one or more `QSystemTrayIcon`
instances and a detached `QMenu` tree to attach to them. Everything is
funnelled through opaque handles so plugins never see Qt internals
directly — `PluginManager` keeps a per-module registry of every tray
icon, menu, and action so they are torn down automatically when the
module unloads.

Section 19 exposes 16 function pointers in `MMCOContext`, split into
three groups:

### Tray icon control

| Function | Purpose |
|---|---|
| `tray_create` | Create a new tray icon (returns opaque handle or `nullptr`) |
| `tray_destroy` | Destroy a tray handle previously returned by `tray_create()` |
| `tray_is_available` | Probe whether the host has a usable system tray |
| `tray_set_icon` | Change the tray icon image (theme name or Qt resource path) |
| `tray_set_tooltip` | Update the hover tooltip |
| `tray_set_visible` | Show / hide the tray icon |
| `tray_set_activation_cb` | Register a callback for click / double-click / middle-click events |

### Notifications

| Function | Purpose |
|---|---|
| `tray_show_message` | Display a native desktop notification (balloon / toast / DBus) |

### Menus

| Function | Purpose |
|---|---|
| `tray_menu_create` | Create a standalone `QMenu` owned by the plugin |
| `tray_menu_destroy` | Destroy a menu created with `tray_menu_create()` |
| `tray_menu_clear` | Remove every action from a menu |
| `tray_menu_add_separator` | Append a horizontal separator |
| `tray_menu_add_action` | Append a clickable action (returns opaque action handle) |
| `tray_menu_add_submenu` | Append a nested submenu (returns a child menu handle) |
| `tray_menu_action_set_enabled` | Enable / disable a previously-created action |
| `tray_menu_action_set_text` | Update an action's label |
| `tray_set_menu` | Attach (or detach) a menu to a tray icon as the right-click menu |

---

## Function pointers in `MMCOContext`

Excerpt from `PluginAPI.h`:

```c
/* S19 — System Tray */

void* (*tray_create)(void* mh, const char* icon_name, const char* tooltip);
int   (*tray_destroy)(void* mh, void* tray_handle);
int   (*tray_is_available)(void* mh);
int   (*tray_set_icon)(void* mh, void* tray_handle, const char* icon_name);
int   (*tray_set_tooltip)(void* mh, void* tray_handle, const char* tooltip);
int   (*tray_set_visible)(void* mh, void* tray_handle, int visible);

int   (*tray_show_message)(void* mh, void* tray_handle, const char* title,
                           const char* message, int icon_type, int msecs);

int   (*tray_set_menu)(void* mh, void* tray_handle, void* menu_handle);
int   (*tray_set_activation_cb)(void* mh, void* tray_handle,
                                MMCOTrayActivationCallback cb, void* ud);

void* (*tray_menu_create)(void* mh);
int   (*tray_menu_destroy)(void* mh, void* menu_handle);
int   (*tray_menu_clear)(void* mh, void* menu_handle);
int   (*tray_menu_add_separator)(void* mh, void* menu_handle);
void* (*tray_menu_add_action)(void* mh, void* menu_handle,
                              const char* label, const char* icon_name,
                              MMCOMenuActionCallback cb, void* ud);
int   (*tray_menu_action_set_enabled)(void* mh, void* action_handle,
                                      int enabled);
int   (*tray_menu_action_set_text)(void* mh, void* action_handle,
                                   const char* text);
void* (*tray_menu_add_submenu)(void* mh, void* parent_menu,
                               const char* label, const char* icon_name);
```

Wired in `PluginManager::buildContext()`:

```cpp
// S19 — System Tray
ctx.tray_create = api_tray_create;
ctx.tray_destroy = api_tray_destroy;
ctx.tray_is_available = api_tray_is_available;
ctx.tray_set_icon = api_tray_set_icon;
ctx.tray_set_tooltip = api_tray_set_tooltip;
ctx.tray_set_visible = api_tray_set_visible;
ctx.tray_show_message = api_tray_show_message;
ctx.tray_set_menu = api_tray_set_menu;
ctx.tray_set_activation_cb = api_tray_set_activation_cb;
ctx.tray_menu_create = api_tray_menu_create;
ctx.tray_menu_destroy = api_tray_menu_destroy;
ctx.tray_menu_clear = api_tray_menu_clear;
ctx.tray_menu_add_separator = api_tray_menu_add_separator;
ctx.tray_menu_add_action = api_tray_menu_add_action;
ctx.tray_menu_action_set_enabled = api_tray_menu_action_set_enabled;
ctx.tray_menu_action_set_text = api_tray_menu_action_set_text;
ctx.tray_menu_add_submenu = api_tray_menu_add_submenu;
```

---

## Opaque handle types

Every S19 function returns or takes one of three opaque handle types.
The plugin never knows (and must not assume) their underlying Qt types.

| Handle | Underlying Qt type | Returned by | Released by |
|---|---|---|---|
| Tray handle | `QSystemTrayIcon*` | `tray_create()` | `tray_destroy()` or module unload |
| Menu handle | `QMenu*` | `tray_menu_create()`, `tray_menu_add_submenu()` | `tray_menu_destroy()` or module unload |
| Action handle | `QAction*` | `tray_menu_add_action()` | Menu destruction (Qt parent-child cascade) |

**Never cast a handle to its underlying Qt type from plugin code** —
doing so couples your plugin to the launcher's internal Qt version and
breaks the ABI guarantee. Use the API functions exclusively.

---

## Per-module ownership registry

`PluginManager` keeps four parallel `QVector`s indexed by module
handle so it can free every Qt resource a plugin allocated when the
plugin unloads:

```cpp
struct TrayRecord       { void* module_handle; QSystemTrayIcon* icon; QObject* guard; };
struct MenuRecord       { void* module_handle; QMenu* menu;                            };
struct ActionRecord     { void* module_handle; QAction* action;                        };
struct CloseFilterRecord{ void* module_handle; MMCOMainWindowCloseCallback cb;
                          void* user_data;                                             };

QVector<TrayRecord>        m_trayIcons;
QVector<MenuRecord>        m_trayMenus;
QVector<ActionRecord>      m_trayActions;
QVector<CloseFilterRecord> m_closeFilters;
```

When a module is unloaded (`PluginManager::shutdownAll()` ->
`releaseTrayResourcesForModule()`), every record whose `module_handle`
matches the unloading plugin is processed:

* **Tray icons:** `setContextMenu(nullptr)` then `hide()`, then
  `deleteLater()` (runtime unload) or just `hide()` (shutdown).
* **Menu actions:** `deleteLater()` only if the parent menu is **not**
  also owned by this module — otherwise Qt's parent-child cascade
  handles it and a manual deleteLater would double-free.
* **Menus:** `deleteLater()` only if the parent is **not** another
  menu owned by this module (submenus are parented to their parent
  menu, so the cascade catches them).

This makes the API safe to use from a hot-reloadable plugin even
though MeshMC itself does not currently re-`dlclose` plugins.

### Shutdown mode

During `shutdownAll()`, `m_shutdownDone` is set to `true` before any
module's `mmco_unload()` runs. `releaseTrayResourcesForModule()`
checks this flag and switches to a *hide-only* mode:

* No `deleteLater()` calls — Qt's signal/slot bookkeeping is fragile
  during `Application` teardown and `deleteLater()` can crash if it
  interleaves with Qt's own destructor cascade.
* Tray icons are still hidden, signal connections are still severed
  (via the per-tray guard `QObject`), event filters are still removed.
* The OS reclaims the QObjects at process exit anyway.

This mirrors the same rationale that keeps `PluginLoader` from
calling `dlclose()` on plugin libraries at shutdown — see the long
comment in `PluginManager::shutdownAll()`.

---

## Platform support

| Platform | Backend | Notes |
|---|---|---|
| Linux (X11) | XEmbed system tray / `xembed-sni-proxy` | Requires a tray host (KDE, Cinnamon, MATE, AppIndicator extension on GNOME) |
| Linux (Wayland) | StatusNotifierItem (DBus) | Native; menus rendered server-side. Disabled actions may be skipped by some implementations — avoid using them as visible "headers". |
| Windows | Shell notification area | `tray_show_message()` uses native toast notifications on Windows 10+. |
| macOS | `NSStatusItem` | Notifications routed through `NSUserNotificationCenter`. |

Always probe `tray_is_available()` at startup. If it returns `0`,
gracefully fall back (e.g. log a warning and skip tray icon
creation — the plugin should remain functional for users without
a tray).

---

## Sub-pages

| Page | Functions documented |
|---|---|
| [Tray Icon](tray-icon.md) | `tray_create`, `tray_destroy`, `tray_is_available`, `tray_set_icon`, `tray_set_tooltip`, `tray_set_visible`, `tray_set_activation_cb` |
| [Notifications](tray-notifications.md) | `tray_show_message` |
| [Menus](tray-menus.md) | `tray_menu_create`, `tray_menu_destroy`, `tray_menu_clear`, `tray_menu_add_separator`, `tray_menu_add_action`, `tray_menu_add_submenu`, `tray_menu_action_set_enabled`, `tray_menu_action_set_text`, `tray_set_menu` |

---

## Minimal example

```cpp
#include "mmco_sdk.h"

MMCO_DEFINE_MODULE("HelloTray", "1.0.0", "Example Author",
                   "Minimal tray plugin", "Apache-2.0");

static MMCOContext* g_ctx;
static void* g_tray;
static void* g_menu;

static void on_quit(void* /*ud*/)
{
    QMetaObject::invokeMethod(qApp, "quit", Qt::QueuedConnection);
}

extern "C" int mmco_init(MMCOContext* ctx)
{
    g_ctx = ctx;

    if (!ctx->tray_is_available(ctx->module_handle)) {
        MMCO_WARN(ctx, "HelloTray: no tray available, idle.");
        return 0;
    }

    g_tray = ctx->tray_create(ctx->module_handle,
                              ":/org.projecttick.MeshMC.svg",
                              "Hello from a plugin!");

    g_menu = ctx->tray_menu_create(ctx->module_handle);
    ctx->tray_menu_add_action(ctx->module_handle, g_menu,
                              "Quit", nullptr, on_quit, nullptr);
    ctx->tray_set_menu(ctx->module_handle, g_tray, g_menu);
    ctx->tray_set_visible(ctx->module_handle, g_tray, 1);

    return 0;
}

extern "C" void mmco_unload()
{
    /* The host releases tray/menu resources automatically.
     * Just drop our raw handles. */
    g_tray = nullptr;
    g_menu = nullptr;
    g_ctx = nullptr;
}
```

---

## Cross-references

| Section | Relationship |
|---|---|
| **S12 (UI Dialogs)** | `ui_add_menu_item()` operates on any `QMenu*` opaque handle, including ones produced by `tray_menu_create()`. |
| **S20 (Main Window)** | The SystemTray reference plugin pairs `tray_*` with `main_window_install_close_filter()` for "minimize to tray" behaviour. |
| **S18 (Plugin Icon Set)** | `ui_plugin_icon()` resolves a logical icon name from a plugin-bundled `.qrc` into a path you can pass to `tray_create()` or `tray_set_icon()`. |

---

## Reference plugins

| Plugin | Demonstrates |
|---|---|
| [SystemTray](../../../../../meshmc/plugins/SystemTray/) | Tray icon + right-click menu + instance quick-launch submenu + close-event filter |
| [DesktopNotifier](../../../../../meshmc/plugins/DesktopNotifier/) | Hidden tray for stable notification source identity + `tray_show_message()` driven by lifecycle hooks |
