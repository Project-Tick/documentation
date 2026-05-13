# SystemTray Walkthrough — System Tray, Notifications & Hide-to-Tray

> **Reference plugin location:** `meshmc/plugins/SystemTray/SystemTrayPlugin.cpp`
> **APIs used:** S19 (System Tray), S20 (Main Window), S1 (Logging), S2 (Settings), S4 (Instance Management)
> **Hooks used:** `MMCO_HOOK_UI_MAIN_READY`, `MMCO_HOOK_INSTANCE_CREATED`, `MMCO_HOOK_INSTANCE_REMOVED`
> **Difficulty:** Intermediate

---

## What you will learn

This tutorial dissects the `SystemTray` reference plugin — one of the
first plugins to use the ABI-2 additive **S19 System Tray** and **S20
Main Window** APIs. By the end you will understand:

* How to probe for system tray availability and gracefully degrade.
* How to build a context menu (with submenus) the right way for both
  X11 trays and Wayland's StatusNotifierItem.
* How to install a close-event filter so the launcher hides into the
  tray instead of quitting.
* How to dynamically rebuild a menu's contents in response to
  `INSTANCE_CREATED` / `INSTANCE_REMOVED` hooks.
* The cleanup pattern that lets plugins safely allocate Qt objects
  through the API without leaking them at shutdown.

If you are unfamiliar with the plugin lifecycle basics
(`MMCO_DEFINE_MODULE`, `mmco_init()`, `mmco_unload()`), start with the
[Hello World tutorial](hello-world.md) first.

---

## High-level architecture

```text
                          ┌───────────────┐
                          │ tray icon     │  QSystemTrayIcon
                          │ (visible)     │
                          └───┬─────────┬─┘
                              │         │
                  setContextMenu  setActivation
                              │         │
                              ▼         ▼
                ┌──────────────────────────────┐
                │ Right-click context menu     │   QMenu
                ├──────────────────────────────┤
                │ Open MeshMC                  │   tray_menu_add_action
                │ Hide window                  │   tray_menu_add_action
                │ ──────────────────────────── │   tray_menu_add_separator
                │ Launch instance ▸            │   tray_menu_add_submenu
                │   ├── Vanilla 1.21           │     tray_menu_add_action × N
                │   ├── Fabric 1.21            │
                │   └── …                      │
                │ ──────────────────────────── │   tray_menu_add_separator
                │ Quit MeshMC                  │   tray_menu_add_action
                └──────────────────────────────┘

       ┌─────────────────────────────────────────────┐
       │ Main window close filter (S20)              │
       │                                              │
       │   QCloseEvent ──► swallow if                 │
       │                   "minimize_to_tray = 1"     │
       │                ──► main_window_hide()        │
       └─────────────────────────────────────────────┘
```

There are three independent moving parts:

1. **Persistent tray icon** with a context menu, attached to the
   right-click handler.
2. **Tray activation callback** that toggles the main window's
   visibility on left-click / double-click.
3. **Main-window close filter** that swallows the close event and
   hides the window when the user has opted into minimize-to-tray.

These three pieces could each be a separate plugin. Combining them is
just a UX choice.

---

## Module declaration

```cpp
static const MMCODependency k_systemTrayDeps[] = {
    { "DesktopNotifier", "1.0.0", 0 },   // 0 = required (hard dep)
};

MMCO_DEFINE_MODULE_EX(
    "SystemTray", "1.0.0", "Project Tick",
    "System tray icon with quick-launch menu and minimize-to-tray support",
    "Apache-2.0",
    /* code_link        */ nullptr,
    /* icon_set         */ nullptr,
    /* dependencies     */ k_systemTrayDeps,
    /* dependency_count */ 1u,
    /* signing_key_id   */ nullptr);
```

This uses the seven-argument **`MMCO_DEFINE_MODULE_EX`** form rather
than the five-argument `MMCO_DEFINE_MODULE` shortcut because we
declare a hard dependency on the `DesktopNotifier` plugin.

The dependency:

* Guarantees `DesktopNotifier` is **loaded first** (the
  `PluginDependencyResolver` walks the dependency graph and applies a
  Kahn topological sort).
* Causes `SystemTray` to **refuse to initialise** if `DesktopNotifier`
  is missing or disabled, with a clear `"Required dependency missing"`
  reason in the log.

The licence is Apache-2.0 — different from the launcher's GPL-3.0 +
MMCO Module Exception. This is allowed under the exception language
because the plugin interacts with MeshMC exclusively through the SDK.

---

## State

```cpp
static MMCOContext* g_ctx = nullptr;
static void* g_tray = nullptr;          /* QSystemTrayIcon* */
static void* g_menu = nullptr;          /* QMenu*           */
static void* g_launchMenu = nullptr;    /* QMenu* (submenu) */
static void* g_showAction = nullptr;
static void* g_hideAction = nullptr;
static void* g_quitAction = nullptr;
```

The plugin holds opaque handles, never raw Qt pointers. The
`PluginManager` registry is the authoritative owner of every Qt
resource; we just keep handles so we can update menu items later.

There is also a small per-entry user-data structure for the
quick-launch submenu:

```cpp
struct InstanceEntry { std::string id; std::string name; };
struct LaunchUserData { int entryIndex; };

static QVector<InstanceEntry> g_launchEntries;
static QVector<LaunchUserData*> g_launchUserData;
```

This is necessary because `tray_menu_add_action()`'s callback receives
a single `void* user_data` pointer per action — we allocate one
`LaunchUserData` per visible instance so the click handler knows which
entry was selected.

> **Why copy the instance ID?** The API contract says that strings
> returned by `instance_get_id()` / `instance_get_name()` are owned by
> the runtime and only valid **until the next API call on the same
> module**. Stashing them in a callback's user-data without copying
> would dangle.

---

## Tray icon creation with icon fallback

```cpp
const char* iconCandidates[] = {
    ":/org.projecttick.MeshMC.svg",          /* primary — MeshMC logo  */
    ":/multimc/scalable/instances/logo.svg", /* instance default       */
    "meshmc",                                 /* themed name (XDG)     */
    "applications-games",                    /* last-ditch fallback   */
};

g_tray = nullptr;
for (const char* name : iconCandidates) {
    g_tray = ctx->tray_create(ctx->module_handle, name, "MeshMC");
    if (g_tray) break;
}
```

`tray_create()` only returns `nullptr` if **no system tray is
available** — the icon name itself is never a hard failure (a missing
icon resolves to a blank `QIcon`, not a creation error). The
fallback list mainly exists as documentation: the order shows
"prefer the launcher's bundled logo, then …".

> **Tip:** the launcher's own window icon lives at the Qt resource
> path `":/org.projecttick.MeshMC.svg"` — pass that to `tray_create()`
> when you want your tray icon to match the launcher's branding.

---

## Building the menu

```cpp
g_menu = ctx->tray_menu_create(ctx->module_handle);

g_showAction = ctx->tray_menu_add_action(ctx->module_handle, g_menu,
    "Open MeshMC", nullptr, on_show_clicked, nullptr);
g_hideAction = ctx->tray_menu_add_action(ctx->module_handle, g_menu,
    "Hide window", nullptr, on_hide_clicked, nullptr);
ctx->tray_menu_add_separator(ctx->module_handle, g_menu);

g_launchMenu = ctx->tray_menu_add_submenu(ctx->module_handle, g_menu,
    "Launch instance", nullptr);

ctx->tray_menu_add_separator(ctx->module_handle, g_menu);
g_quitAction = ctx->tray_menu_add_action(ctx->module_handle, g_menu,
    "Quit MeshMC", nullptr, on_quit_clicked, nullptr);

ctx->tray_set_menu(ctx->module_handle, g_tray, g_menu);
```

A few things worth noting:

### Submenu instead of "disabled header"

An earlier version of the plugin used an inline disabled action as a
visual separator (`"Launch instance:"`). On Wayland's StatusNotifierItem
DBus protocol, some implementations **skip disabled entries** when
serialising the menu — which means the items below the disabled
"header" can also be culled. The user-visible symptom was that **Quit
disappeared** from the tray menu on Plasma 6.

The fix was to switch from disabled-header to a real
`tray_menu_add_submenu()` call. Submenus survive DBus serialisation
intact on every host we tested.

### Action handles are returned for later mutation

`g_showAction`, `g_hideAction`, `g_quitAction` are saved so we can
call `tray_menu_action_set_enabled()` or `tray_menu_action_set_text()`
on them later if we want (e.g. to toggle "Open MeshMC" between
"Open MeshMC" and "Hide window" depending on the current state).
The submenu handle `g_launchMenu` is saved because we rebuild its
contents on every `INSTANCE_CREATED` / `INSTANCE_REMOVED` hook.

### `tray_set_menu()` is the last step

The menu has to be attached **after** it is populated. Some tray hosts
serialise the menu on attach and don't observe later additions —
attaching a half-built menu can produce a "Open MeshMC … Quit" menu
without the quick-launch submenu, even if the additions came in a few
milliseconds later.

---

## Wiring tray activation and close-filter

```cpp
ctx->tray_set_activation_cb(ctx->module_handle, g_tray,
                            on_tray_activated, nullptr);
ctx->tray_set_visible(ctx->module_handle, g_tray, 1);
```

`tray_set_activation_cb` registers a callback that fires on
single-click (reason `1`), double-click (`2`), middle-click (`3`),
and right-click (`4`). The right-click already triggers the context
menu — we don't need to handle it ourselves — so the callback only
acts on `1` and `2`:

```cpp
static void on_tray_activated(void* /*ud*/, int reason)
{
    if (reason != 1 && reason != 2) return;
    if (!g_ctx) return;
    if (g_ctx->main_window_is_visible(g_ctx->module_handle))
        g_ctx->main_window_hide(g_ctx->module_handle);
    else
        g_ctx->main_window_show(g_ctx->module_handle);
}
```

The close-event filter is installed from a `MMCO_HOOK_UI_MAIN_READY`
callback, because `main_window_install_close_filter()` requires the
main window to exist:

```cpp
static int on_ui_main_ready(void* /*mh*/, uint32_t /*hook_id*/,
                            void* /*payload*/, void* /*ud*/)
{
    if (!g_ctx) return 0;

    /* Install unconditionally — the callback itself short-circuits
     * when the setting is off. Setting can be toggled at runtime. */
    g_ctx->main_window_install_close_filter(g_ctx->module_handle,
                                            on_main_window_close, nullptr);

    rebuild_launch_submenu();
    return 0;
}
```

The callback consults the plugin setting before deciding whether to
swallow the close:

```cpp
static int on_main_window_close(void* /*ud*/)
{
    if (!g_ctx) return 0;
    if (!settingBool("minimize_to_tray", false)) return 0;

    if (!g_hintShown && settingBool("show_notifications", true)) {
        g_hintShown = true;
        g_ctx->tray_show_message(g_ctx->module_handle, g_tray,
            "MeshMC is still running",
            "Use the tray icon to bring the window back or quit "
            "the launcher.",
            /*Info=*/1, 6000);
    }
    return 1;  /* swallow → host hides the main window */
}
```

The "still running" hint is shown only the first time the user closes
into the tray during this launcher session — repeating it every time
gets old fast.

---

## Dynamic submenu rebuild

The quick-launch submenu has to stay in sync with the instance list.
The plugin subscribes to `INSTANCE_CREATED` and `INSTANCE_REMOVED`:

```cpp
static int on_instance_created(void* /*mh*/, uint32_t /*hook_id*/,
                               void* /*payload*/, void* /*ud*/)
{
    rebuild_launch_submenu();
    return 0;
}
static int on_instance_removed(void* /*mh*/, uint32_t /*hook_id*/,
                               void* /*payload*/, void* /*ud*/)
{
    rebuild_launch_submenu();
    return 0;
}
```

`rebuild_launch_submenu` clears the submenu and rebuilds it from
scratch — there is no incremental update API, and rebuilding a small
menu is cheap.

```cpp
static void rebuild_launch_submenu()
{
    if (!g_ctx || !g_launchMenu) return;

    /* Free old per-entry user-data and clear the menu. */
    for (auto* ud : g_launchUserData) delete ud;
    g_launchUserData.clear();
    g_launchEntries.clear();
    g_ctx->tray_menu_clear(g_ctx->module_handle, g_launchMenu);

    int total = g_ctx->instance_count(g_ctx->module_handle);
    int shown = 0;
    for (int i = 0; i < total && shown < MAX_INSTANCE_ENTRIES; ++i) {
        const char* id = g_ctx->instance_get_id(g_ctx->module_handle, i);
        if (!id) continue;
        std::string idCopy = id;
        const char* name =
            g_ctx->instance_get_name(g_ctx->module_handle, idCopy.c_str());
        std::string nameCopy = name ? name : idCopy;

        g_launchEntries.push_back({ idCopy, nameCopy });
        auto* ud = new LaunchUserData{ shown };
        g_launchUserData.push_back(ud);

        g_ctx->tray_menu_add_action(g_ctx->module_handle, g_launchMenu,
            nameCopy.c_str(), /*icon=*/nullptr,
            on_launch_entry, ud);
        ++shown;
    }

    if (shown == 0) {
        void* placeholder = g_ctx->tray_menu_add_action(
            g_ctx->module_handle, g_launchMenu, "(no instances)",
            nullptr, nullptr, nullptr);
        if (placeholder)
            g_ctx->tray_menu_action_set_enabled(g_ctx->module_handle,
                                                placeholder, 0);
    }
}
```

Things to notice:

* Per-entry `LaunchUserData` is allocated with `new` and freed when
  the menu is rebuilt. The launcher doesn't own this memory — the
  plugin does.
* The `MAX_INSTANCE_ENTRIES` cap (`8` in the source) keeps the menu
  short. A tray menu with 100 entries is unusable.
* The placeholder "(no instances)" entry **is** disabled — but it is
  the *only* entry in the submenu, so the StatusNotifierItem
  "skip disabled" behaviour isn't a problem here. There is nothing
  below it to be culled.

---

## The launch callback

```cpp
static void on_launch_entry(void* ud)
{
    if (!g_ctx || !ud) return;
    auto* data = static_cast<LaunchUserData*>(ud);
    if (data->entryIndex < 0 || data->entryIndex >= g_launchEntries.size())
        return;
    const std::string& id = g_launchEntries[data->entryIndex].id;
    g_ctx->instance_launch(g_ctx->module_handle, id.c_str(), /*online=*/1);
}
```

Two defensive details:

* We bounds-check `entryIndex` because `g_launchEntries` could have
  been re-built (and shrunk) between the user clicking and Qt
  delivering the action — possible on slow desktops.
* We pass `online=1` to `instance_launch()` so the launch uses the
  default-account online session (matches what the main launch
  button does).

---

## The "Quit" action

```cpp
static void on_quit_clicked(void* /*ud*/)
{
    QMetaObject::invokeMethod(qApp, "quit", Qt::QueuedConnection);
}
```

`QCoreApplication::quit()` is the cleanest exit path. `Qt::QueuedConnection`
defers the quit until the next event-loop turn, which lets the menu
finish dismissing and the action's lambda complete before teardown
starts.

Calling `qApp->quit()` directly from within a tray-menu callback
sometimes triggers Qt warnings about destroying QObjects while their
signal handlers are still on the stack — `invokeMethod(... Qt::QueuedConnection)`
avoids that.

---

## Cleanup — `mmco_unload()`

```cpp
extern "C" void mmco_unload()
{
    if (g_ctx) MMCO_LOG(g_ctx, "SystemTray unloading.");

    for (auto* ud : g_launchUserData) delete ud;
    g_launchUserData.clear();
    g_launchEntries.clear();

    /* PluginManager sweeps the tray/menu/actions/close-filter
     * automatically — see releaseTrayResourcesForModule().
     * We just drop our raw handles. */
    g_tray = nullptr;
    g_menu = nullptr;
    g_launchMenu = nullptr;
    g_showAction = nullptr;
    g_hideAction = nullptr;
    g_quitAction = nullptr;
    g_ctx = nullptr;
}
```

The plugin manually frees its own C++ heap allocations
(`g_launchUserData`) but **does not delete** any Qt object obtained
through the API. The host's `releaseTrayResourcesForModule()` is
responsible for that, and it deliberately switches to "hide-only" mode
during shutdown (no `deleteLater()` calls) to avoid the same Qt
teardown hazards that keep `dlclose()` from being called on plugin
libraries.

---

## Settings reference

The plugin seeds three settings on first load:

| Key | Default | Effect |
|---|---|---|
| `enabled` | `1` | Master switch. Set to `0` to keep the plugin loaded but inert. |
| `minimize_to_tray` | `1` | When the user closes the main window, swallow the event and hide instead. |
| `show_notifications` | `1` | Show the "still running" hint the first time the window is hidden. |

Settings live in the global launcher config file under the
`plugin.SystemTray.<key>` namespace and can be edited manually.

---

## Common pitfalls

| Symptom | Likely cause |
|---|---|
| Tray icon never appears | `tray_is_available()` returns `0` on this desktop. Probe at init and log a warning. |
| Menu items disappear on Wayland | Disabled "header"-style actions are being culled. Use `tray_menu_add_submenu()` instead. |
| Crash on shutdown | Plugin calls `deleteLater()` on a Qt object it got through the API. Don't — the host owns it. |
| Close button still quits the launcher | The setting `minimize_to_tray` is `0` (manually edited) **or** the close filter was installed before `MMCO_HOOK_UI_MAIN_READY` fired. |
| Quick-launch menu shows old instances | A second plugin loaded later also calls `tray_menu_clear()` on the same menu handle. Each plugin should own its own menus. |

---

## Cross-references

| Topic | Link |
|---|---|
| S19 — System Tray API | [api-reference/s19-system-tray/](../api-reference/s19-system-tray/) |
| S20 — Main Window API | [api-reference/s20-main-window/](../api-reference/s20-main-window/) |
| Hooks — `INSTANCE_CREATED` / `INSTANCE_REMOVED` | [hooks-reference/instance-hooks.md](../hooks-reference/instance-hooks.md) |
| Hooks — `UI_MAIN_READY` | [hooks-reference/ui-hooks.md](../hooks-reference/ui-hooks.md) |
| Dependency declaration | [security/dependencies.md](../security/dependencies.md) |
| Hello World tutorial | [hello-world.md](hello-world.md) |
