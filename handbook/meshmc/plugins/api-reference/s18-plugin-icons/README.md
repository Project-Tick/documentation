# Section 18 — Plugin Icon Set API

> **Header:** `PluginAPI.h` (function pointer declaration) · **SDK:** `mmco_sdk.h` (struct definition) · **Implementation:** `PluginManager::api_ui_plugin_icon` · **Backend:** Qt resource system (`:/plugins/<name>/…`) + `QFile::exists`

> **ABI:** 2 (additive — no version bump). The function pointer is non-null on every ABI-2 host.

---

## Overview

Section 18 exposes a single function pointer — `ui_plugin_icon` — that
resolves a **logical icon name** declared by the plugin into a **Qt
resource path** the launcher's UI-builder APIs already understand
(`ui_button_create`, `ui_register_instance_action`, tray menus, …).

The function reads the module's declared `icon_set_resource` (set
through `MMCO_DEFINE_MODULE` or the corresponding field on
`MMCOModuleInfo`) and looks the supplied name up under
`:/plugins/<icon_set_resource>/…` inside the plugin's own Qt resource
segment.

This is the **only** S18 entry point. There is no registration call,
no listing call, no deletion call — the icon set is statically baked
into the `.mmco` at build time via the plugin's `.qrc`, and the
launcher just resolves names against it.

### Function pointer

| Function | Purpose |
|---|---|
| `ui_plugin_icon` | Resolve a logical icon name into a `:/plugins/<set>/<file>` Qt resource path. |

### Excerpt from `PluginAPI.h`

```c
/* S18 — Plugin icon set (ABI 2+) */

/* Resolve a logical icon name from the calling module's bundled
 * icon set into a Qt resource path that can be passed to the
 * ui_* widget creators above (which forward to QIcon::fromTheme()
 * and QIcon::QIcon(QString)).
 *
 * Returns a string of the form ":/plugins/<icon_set>/<name>" or
 * nullptr if the module did not declare an icon_set_resource or
 * the icon does not exist. The pointer is valid until the next
 * API call on the same module.
 */
const char* (*ui_plugin_icon)(void* mh, const char* name);
```

---

## The icon-set name

The path segment between `:/plugins/` and the icon filename comes from
`MMCOModuleInfo::icon_set_resource`. That field is set declaratively
when you define the module:

```cpp
MMCO_DEFINE_MODULE(
    "MyPlugin", "1.0.0", "Project Tick",
    "Plugin that ships an icon set",
    "GPL-3.0-or-later",
    "https://example.org/MyPlugin",   /* code_link              */
    "myplugin"                         /* icon_set_resource      */
);
```

For full control (dependencies, signing key id, …) use
`MMCO_DEFINE_MODULE_EX` instead.

`icon_set_resource` is just a short logical name — typically lower-case
ASCII matching the plugin's source-tree directory name. The launcher
**does not** care that the name matches `MMCOModuleInfo::name`;
matching is by exact string against the Qt resource prefix.

### Normalisation

Before lookup the launcher trims a small set of accidental prefixes,
so plugins can pass anything reasonable through `MMCO_DEFINE_MODULE`:

| Input | Normalised to |
|---|---|
| `myplugin` | `myplugin` |
| `:myplugin` | `myplugin` |
| `/myplugin` | `myplugin` |
| `://myplugin` | `myplugin` |
| `plugins/myplugin` | `myplugin` |
| `:/plugins/myplugin` | `myplugin` |

Concretely the launcher loops `while ':' or '/' at front` and then
strips a single `"plugins/"` prefix. Anything else is left untouched.

---

## How a path is resolved

The launcher builds an ordered list of candidate Qt resource paths
and returns the first one that exists. Given:

- `set = <normalised icon_set_resource>`
- `name = <the argument to ui_plugin_icon>`

The candidate list is:

```text
:/plugins/<set>/<name>                  (always tried)

# If <name> contains no '.' (i.e. no extension), also:
:/plugins/<set>/<name>.svg
:/plugins/<set>/<name>.png
```

The implementation (`PluginManager::api_ui_plugin_icon`):

```cpp
const QString rawName = QString::fromUtf8(name);
QStringList candidates;
candidates << QStringLiteral(":/plugins/%1/%2").arg(setName, rawName);
if (!rawName.contains(QLatin1Char('.'))) {
    candidates
        << QStringLiteral(":/plugins/%1/%2.svg").arg(setName, rawName)
        << QStringLiteral(":/plugins/%1/%2.png").arg(setName, rawName);
}
for (const QString& path : candidates) {
    if (QFile::exists(path)) {
        r->tempString = path.toStdString();
        return r->tempString.c_str();
    }
}
return nullptr;
```

So a plugin that bundles `settings.svg` can simply call
`ctx->ui_plugin_icon(mh, "settings")` and rely on the launcher to
append `.svg`. Passing `"settings.svg"` works too; passing
`"settings.png"` falls through to the PNG variant only if it really
exists.

---

## Function reference

### `ui_plugin_icon()` — Resolve an icon name {#ui_plugin_icon}

#### Synopsis

```c
const char* ui_plugin_icon(void* mh, const char* name);
```

#### Parameters

| Parameter | Type | Description |
|---|---|---|
| `mh` | `void*` | The module handle (`MMCO_MH` / `module_handle`) of the calling plugin. Used to look up the module's declared `icon_set_resource`. |
| `name` | `const char*` | Logical icon name. May include an explicit extension (`"settings.svg"`) or omit it (`"settings"`) — see the candidate-path rules above. UTF-8, NUL-terminated. |

#### Return value

| Condition | Returned value |
|---|---|
| Icon found | Pointer to a NUL-terminated `:/plugins/<set>/<filename>` string. |
| Module did not declare `icon_set_resource` | `nullptr` |
| No candidate path exists in the resource segment | `nullptr` (a warning is logged) |
| `mh` invalid, or `name` is `nullptr` | `nullptr` |

#### Lifetime and ownership

The returned pointer is **owned by the launcher** and lives inside the
plugin's per-module `tempString` slot:

```cpp
r->tempString = path.toStdString();
return r->tempString.c_str();
```

- The pointer is valid **until the next API call on the same module
  that uses `tempString`**.
- Any other `api_..._get_*` call that returns a `const char*` for this
  module (e.g. `instance_get_name`, the news API, settings reads) will
  overwrite the buffer.
- The pointer is **not** thread-safe. Resolve once on the main
  thread, then pass the string into a UI-builder call immediately.

If you need to hold on to the path (cache it for later use,
materialise a `QIcon` once at startup), copy it into your own storage
on return:

```cpp
const char* p = ctx->ui_plugin_icon(MMCO_MH, "settings");
std::string ownedPath = p ? p : "";
/* ownedPath is now safe to keep across other API calls */
```

#### Side effects

- On miss the launcher emits a single `qWarning()` line of the form:

  ```text
  [Plugin: MyPlugin ] Icon not found: settings (set: myplugin)
  ```

  This is intended for plugin authors during development — it is not
  a hard failure. Plugins should still gracefully handle the
  `nullptr` return.

---

## Usage patterns

### Pass straight into a UI builder

`ui_plugin_icon`'s return value is shaped to drop directly into any
launcher UI builder that takes a `const char* icon_name` parameter,
because those builders forward the string through
`QIcon::fromTheme(name)` *and* `QIcon(name)` — Qt's resource system
recognises the `:/` prefix the first time around.

```cpp
const char* iconPath = ctx->ui_plugin_icon(MMCO_MH, "settings");
ctx->ui_button_create(MMCO_MH, parent,
                      "Settings", iconPath,
                      on_settings, nullptr);
```

If `iconPath` is `nullptr`, every builder treats the icon argument as
"no icon" — there is no need to guard the call.

### Toolbar action

```cpp
const char* iconPath = ctx->ui_plugin_icon(MMCO_MH, "backup");
ctx->ui_register_instance_action(MMCO_MH,
                                 "backupNow", "Backup Now",
                                 iconPath,
                                 on_backup_clicked, nullptr);
```

### Cache once, reuse forever

If the same icon shows up in many places, resolve it during
`mmco_init` and stash the path in plugin state:

```cpp
static std::string g_icon_settings;

extern "C" int mmco_init(MMCOContext* ctx)
{
    g_ctx = ctx;
    if (const char* p = ctx->ui_plugin_icon(MMCO_MH, "settings"))
        g_icon_settings = p;
    return 0;
}

/* later, in a UI builder hook */
ctx->ui_button_create(MMCO_MH, parent, "Settings",
                      g_icon_settings.empty() ? nullptr
                                              : g_icon_settings.c_str(),
                      on_settings, nullptr);
```

---

## Failure modes and how to spot them

| Symptom | Likely cause | Fix |
|---|---|---|
| `ui_plugin_icon` always returns `nullptr` | `icon_set_resource` not declared on `MMCOModuleInfo`. | Use `MMCO_DEFINE_MODULE` with the 7th argument or set `info.icon_set_resource` explicitly. |
| Returns `nullptr` only for some names | The `.qrc` does not actually contain the requested file under `<icon_set_resource>/`. | Check the .qrc's `prefix` matches `<icon_set_resource>` and the `<file>` entries match what you pass to the API. |
| `qWarning`: "Icon not found: foo (set: bar)" | Either the set name is wrong (typo in `icon_set_resource`) or the file is named differently from `name`. | Rename the `.qrc` entry or the API argument so they match. |
| Icon resolves but button is blank | The path is correct but the file is a 0-byte placeholder or unreadable. | Validate the asset; Qt's resource compiler embeds whatever bytes the build saw. |
| Stale path returned by `tempString` | Another `const char*` API was called in between. | Copy the path immediately after `ui_plugin_icon` returns. |

---

## Cross-references

| Topic | Link |
|---|---|
| Bundling icons in a `.qrc` (build-time setup) | [security/icon-sets.md](../../security/icon-sets.md) |
| `MMCOModuleInfo::icon_set_resource` field reference | [mmco-format.md](../../mmco-format.md) |
| `MMCO_DEFINE_MODULE` macro layout | [sdk-guide/sdk-reference.md](../../sdk-guide/sdk-reference.md) |
| UI builders that accept the resolved path | [Section 13 — UI Page Builder](../s13-ui-page-builder/) · [Section 19 — System Tray](../s19-system-tray/) · [Section 12 — UI Dialogs](../s12-ui-dialogs/) |
