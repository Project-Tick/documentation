# Tray Menus

> **Section:** S19 (System Tray) · **Header:** `PluginAPI.h` · **Trampolines:** `PluginManager::api_tray_menu_*` · **Backend:** `QMenu`, `QAction`

This page documents the menu-building family of S19 functions:
`tray_menu_create`, `tray_menu_destroy`, `tray_menu_clear`,
`tray_menu_add_separator`, `tray_menu_add_action`,
`tray_menu_add_submenu`, `tray_menu_action_set_enabled`,
`tray_menu_action_set_text`, and the attachment function
`tray_set_menu`.

All menu handles are opaque `QMenu*` pointers. All action handles are
opaque `QAction*` pointers. Plugins must not cast them.

---

## `tray_menu_create()` — Create a standalone menu {#tray_menu_create}

### Synopsis

```c
void* tray_menu_create(void* mh);
```

Creates a new top-level `QMenu` with no parent. Use it as the
right-click menu of a tray icon (via `tray_set_menu()`) or as the root
of a submenu tree.

### Return value

| Condition | Value |
|---|---|
| Success | Opaque menu handle |
| `mh` invalid | `nullptr` |

### Bookkeeping

The new menu is appended to `PluginManager::m_trayMenus`:

```cpp
auto* menu = new QMenu();
r->manager->m_trayMenus.append({mh, menu});
return menu;
```

---

## `tray_menu_destroy()` — Destroy a menu {#tray_menu_destroy}

### Synopsis

```c
int tray_menu_destroy(void* mh, void* menu_handle);
```

Removes the menu from the registry and `deleteLater()`s it. Also
removes every action registered against this menu, because Qt's
parent-child cascade will delete those actions anyway and we must
not let the registry hold stale `QAction*` pointers.

### Return value

| Condition | Value |
|---|---|
| Success | `0` |
| `menu_handle` is `nullptr` | `-1` |
| Handle not owned by `mh` | `-1` |

You don't normally need to call this — `mmco_unload()` cleanup runs
`releaseTrayResourcesForModule()` which destroys every menu your
module owns.

---

## `tray_menu_clear()` — Empty a menu {#tray_menu_clear}

### Synopsis

```c
int tray_menu_clear(void* mh, void* menu_handle);
```

Calls `QMenu::clear()`, which deletes every action currently in the
menu. Useful for menus you rebuild dynamically (instance lists, recent
items, etc.).

| Condition | Value |
|---|---|
| Success | `0` |
| `menu_handle` is `nullptr` | `-1` |

> **Warning — registry drift:** `tray_menu_clear()` calls `QMenu::clear()`,
> which silently deletes the underlying `QAction` objects. The plugin's
> `PluginManager::m_trayActions` registry still has stale records pointing
> at those deleted actions, but they are inert — Qt parent-child cascade
> deletes them and the registry's `deleteLater()` later on is a no-op
> because Qt detects the action is already destroyed.
>
> Still, do not call `tray_menu_action_set_enabled()` or
> `tray_menu_action_set_text()` on an action handle you obtained before a
> `tray_menu_clear()` — it will dereference a dangling pointer. Always
> rebuild the menu fully and discard old action handles.

---

## `tray_menu_add_separator()` — Add a horizontal rule {#tray_menu_add_separator}

### Synopsis

```c
int tray_menu_add_separator(void* mh, void* menu_handle);
```

Appends a separator to the menu.

| Condition | Value |
|---|---|
| Success | `0` |
| `menu_handle` is `nullptr` | `-1` |

---

## `tray_menu_add_action()` — Append a clickable item {#tray_menu_add_action}

### Synopsis

```c
void* tray_menu_add_action(void* mh, void* menu_handle,
                           const char* label, const char* icon_name,
                           MMCOMenuActionCallback cb, void* ud);
```

Adds a `QAction` to the menu. Returns an opaque action handle that you
can later pass to `tray_menu_action_set_enabled()` /
`tray_menu_action_set_text()`.

### Parameters

| # | Name | Type | Description |
|---|------|------|-------------|
| 1 | `mh` | `void*` | Module handle. |
| 2 | `menu_handle` | `void*` | Menu to append to. |
| 3 | `label` | `const char*` | Visible label. Must be non-null. |
| 4 | `icon_name` | `const char*` | Optional icon. Same resolution as `tray_create()`. May be `nullptr`. |
| 5 | `cb` | `MMCOMenuActionCallback` | Click handler. May be `nullptr` for a disabled / decorative entry — but see the WAYLAND note. |
| 6 | `ud` | `void*` | Passed back to `cb` as `user_data`. May be `nullptr`. |

### Callback signature

```c
typedef void (*MMCOMenuActionCallback)(void* user_data);
```

The callback fires on the main thread when the user selects the entry.

### Return value

| Condition | Value |
|---|---|
| Success | Opaque action handle |
| `menu_handle`, `label`, or `mh` invalid | `nullptr` |

### Bookkeeping

```cpp
QAction* act = menu->addAction(QString::fromUtf8(label));
if (icon_name && *icon_name) act->setIcon(mmco_resolve_icon(icon_name));
if (cb) {
    QObject::connect(act, &QAction::triggered, act,
                     [cb, ud]() { cb(ud); });
}
r->manager->m_trayActions.append({mh, act});
```

The lambda is owned by the action itself, so it is cleaned up
automatically when the action is destroyed.

### Wayland caveat — avoid "decorative" disabled items

Some Wayland tray hosts (notably KDE's `StatusNotifierItem`
implementation in certain versions of Plasma) **skip disabled action
entries** when serialising the menu over DBus. A disabled "Launch
instance:" header you add to delimit a section may visually vanish on
those hosts, and entries below it can also be culled.

The SystemTray reference plugin originally used disabled headers and
the user-visible result was that "Quit" disappeared from the tray
menu. The fix was to switch to a real submenu — see
`tray_menu_add_submenu()` below.

---

## `tray_menu_add_submenu()` — Add a nested menu {#tray_menu_add_submenu}

### Synopsis

```c
void* tray_menu_add_submenu(void* mh, void* parent_menu,
                            const char* label, const char* icon_name);
```

Adds a nested menu under `parent_menu` with the given label. Returns
an opaque menu handle that you can populate using the same
`tray_menu_*` functions.

### Ownership model

The child menu is **parented** to the parent menu (Qt parent-child),
so deleting the parent automatically deletes the child. Plugins do
**not** need to call `tray_menu_destroy()` on a submenu they got from
this function. The launcher's cleanup code is aware of this — when
`releaseTrayResourcesForModule()` walks `m_trayMenus`, it skips
`deleteLater()` for menus whose Qt parent is another menu owned by the
same module, avoiding double-free.

### Parameters

| # | Name | Type | Description |
|---|------|------|-------------|
| 1 | `mh` | `void*` | Module handle. |
| 2 | `parent_menu` | `void*` | Menu handle from `tray_menu_create()` or another submenu. |
| 3 | `label` | `const char*` | Visible label. Must be non-null. |
| 4 | `icon_name` | `const char*` | Optional icon. May be `nullptr`. |

### Return value

| Condition | Value |
|---|---|
| Success | Opaque submenu handle |
| Any null parameter | `nullptr` |

### Example — instance quick-launch submenu

```cpp
void* main_menu  = ctx->tray_menu_create(mh);
void* launch_sub = ctx->tray_menu_add_submenu(mh, main_menu,
                                              "Launch instance", nullptr);

int n = ctx->instance_count(mh);
for (int i = 0; i < n; ++i) {
    const char* id  = ctx->instance_get_id(mh, i);
    const char* nm  = ctx->instance_get_name(mh, id);
    ctx->tray_menu_add_action(mh, launch_sub,
                              nm, nullptr,
                              &on_launch_clicked,
                              /* per-entry user_data: */ strdup(id));
}
```

---

## `tray_menu_action_set_enabled()` / `_set_text()` — Mutate an action {#tray_menu_action_set}

### Synopses

```c
int tray_menu_action_set_enabled(void* mh, void* action_handle, int enabled);
int tray_menu_action_set_text(void* mh, void* action_handle, const char* text);
```

Update an existing action's enabled state or label. Useful for
toggleable menu items.

### Return values

| Condition | Value |
|---|---|
| Success | `0` |
| `action_handle` is `nullptr` | `-1` |

> **Lifetime warning:** action handles become invalid after the parent
> menu is cleared or destroyed. Do not cache them across rebuilds.

---

## `tray_set_menu()` — Attach a menu to a tray icon {#tray_set_menu}

### Synopsis

```c
int tray_set_menu(void* mh, void* tray_handle, void* menu_handle);
```

Sets (or detaches, with `menu_handle == nullptr`) the right-click
context menu for a tray icon. The tray icon does **not** take ownership
of the menu — the plugin (or the module-cleanup code) is responsible
for the menu's lifetime.

| Condition | Value |
|---|---|
| Success | `0` |
| `tray_handle` is `nullptr` | `-1` |

### Behaviour with multiple trays

A single menu can be attached to multiple trays — Qt simply pops it up
in whichever tray the user right-clicks. There is no shared state
between activations.

### Behaviour during shutdown

`releaseTrayResourcesForModule()` detaches the context menu **before**
hiding the tray icon to avoid a Wayland bug where some platforms
re-enter the menu during `hide()`:

```cpp
icon->setContextMenu(nullptr);
icon->hide();
```

You don't need to do this yourself in `mmco_unload()` — the cleanup
code handles it.

---

## Putting it together — the SystemTray plugin menu

This is the menu layout used by the
[SystemTray](../../../../../meshmc/plugins/SystemTray/) reference plugin:

```
┌─────────────────────────┐
│ Open MeshMC             │ ← tray_menu_add_action(main_menu, "Open MeshMC", …)
│ Hide window             │
├─────────────────────────┤ ← tray_menu_add_separator(main_menu)
│ Launch instance      ▸  │ ← tray_menu_add_submenu(main_menu, "Launch instance")
│   ├── Vanilla 1.21      │   tray_menu_add_action(sub, …) × N
│   ├── Fabric 1.21       │
│   └── Forge 1.20.1      │
├─────────────────────────┤ ← tray_menu_add_separator(main_menu)
│ Quit MeshMC             │ ← tray_menu_add_action(main_menu, "Quit MeshMC", …)
└─────────────────────────┘
```

Construction order matters: `tray_set_menu()` must be called after the
menu is populated, because the platform serialises the menu when it is
attached.

---

## Cross-references

| Section | Relationship |
|---|---|
| [Tray Icon](tray-icon.md) | `tray_set_menu()` connects a menu to an icon; `tray_set_activation_cb()` covers click events. |
| **S12 (UI Dialogs)** | `ui_add_menu_item()` is the older one-shot variant — it works with the menu handle from `tray_menu_create()` if you prefer it. |
| **S18 (Plugin Icon Set)** | `ui_plugin_icon()` resolves a bundled icon name into a path suitable for `tray_menu_add_action()`'s `icon_name`. |
