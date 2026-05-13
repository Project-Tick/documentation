# Plugin Icon Sets

Plugins can ship their own icon assets bundled inside the `.mmco` shared
library. The launcher exposes them through a single API call:
`ctx->ui_plugin_icon(MMCO_MH, "name")`. This page covers how to bundle
the icons, declare the icon-set name, and consume them from inside a
plugin.

## Table of Contents

1. [Why an icon API?](#why-an-icon-api)
2. [Declaring the icon-set name](#declaring-the-icon-set-name)
3. [Bundling icons in your `.mmco`](#bundling-icons-in-your-mmco)
4. [Resolving icons at runtime](#resolving-icons-at-runtime)
5. [How the launcher resolves resource paths](#how-the-launcher-resolves-resource-paths)
6. [Naming conventions and best practices](#naming-conventions-and-best-practices)

---

## Why an icon API?

Plugins frequently want to attach an icon to a custom toolbar action, a
button on a page, or a settings entry. Before the icon-set API the only
choice was `QIcon::fromTheme("name")`, which looked up the host theme and
returned a blank icon when the theme didn't ship the requested name.

`MMCOContext::ui_plugin_icon()` lets the plugin own its asset pipeline:
ship a `.qrc` with the module, register it under a known prefix, and ask
the launcher to resolve logical icon names to Qt resource paths the
existing widget-creator APIs already understand.

---

## Declaring the icon-set name

`MMCOModuleInfo` has an `icon_set_resource` field — a short logical name
that becomes the second path segment under the launcher's
`:/plugins/<name>/...` namespace. The SDK macros take it as an extra
positional argument:

```cpp
#include "mmco_sdk.h"

MMCO_DEFINE_MODULE(
    "MyPlugin", "1.0.0", "Project Tick",
    "Plugin that ships an icon set",
    "GPL-3.0-or-later",
    "https://example.org/MyPlugin",   // 6th arg: code_link
    "myplugin"                         // 7th arg: icon_set_resource
);
```

For full control (deps, signing key id, …) reach for
`MMCO_DEFINE_MODULE_EX` — see
[dependencies.md](dependencies.md#declaring-a-dependency) for the full
parameter list.

The name is matched case-sensitively against the resource prefix, so be
consistent. Lower-case ASCII works best.

---

## Bundling icons in your `.mmco`

Plugins use Qt's standard resource pipeline. Drop your icons into the
plugin source tree:

```
plugins/MyPlugin/
├── CMakeLists.txt
├── MyPlugin.cpp
└── icons/
    ├── settings.svg
    ├── refresh.svg
    └── status-ok.svg
```

Wire them into the build with `qt_add_resources()`. The crucial bit is
the `PREFIX` argument — it must be `/plugins/<icon_set_resource>`:

```cmake
qt_add_resources(MyPlugin "myplugin_icons"
    PREFIX  "/plugins/myplugin"
    FILES
        icons/settings.svg
        icons/refresh.svg
        icons/status-ok.svg
)
```

That generates a `.qrc` at configure time and compiles it into the
`.mmco`. Because the resource is registered automatically when the shared
library loads, no extra `Q_INIT_RESOURCE()` call is needed inside the
plugin.

The resulting Qt resource tree looks like:

```
:/plugins/myplugin/settings.svg
:/plugins/myplugin/refresh.svg
:/plugins/myplugin/status-ok.svg
```

---

## Resolving icons at runtime

Inside `mmco_init()` (or any later call), ask the launcher for a path:

```cpp
const char* iconPath = ctx->ui_plugin_icon(MMCO_MH, "settings");
// iconPath -> ":/plugins/myplugin/settings.svg" (or similar)

ctx->ui_button_create(MMCO_MH, parentWidget,
                      "Settings", iconPath,
                      onSettingsClicked, nullptr);
```

The returned pointer is owned by the launcher and remains valid until the
next API call on the same module (the same lifetime rule that applies to
`instance_get_name()` and friends — copy the string if you need to keep
it).

The `ui_button_create()`, `ui_register_instance_action()`, and the
`PluginPage` icon path all detect the leading `:` and forward to
`QIcon(QString)` instead of `QIcon::fromTheme()`. You can therefore drop
the resolved path straight into any existing widget creator without
checking the prefix yourself.

---

## How the launcher resolves resource paths

`PluginManager::api_ui_plugin_icon()` (in
`launcher/plugin/PluginManager.cpp`) does the work:

1. Strip any leading `:` or `/` from `icon_set_resource`.
2. Strip a leading `plugins/` segment if the plugin already included it —
   this makes both `myplugin` and `plugins/myplugin` work.
3. Build candidate paths:
   - `:/plugins/<set>/<name>`
   - `:/plugins/<set>/<name>.svg`
   - `:/plugins/<set>/<name>.png`
4. Return the first candidate that exists in the Qt resource system, or
   `nullptr` (with a warning in the launcher log) if none do.

`<name>` is whatever the plugin passes — bare logical name, full file
name with extension, anything Qt can find. The extension fallbacks make
the common `ctx->ui_plugin_icon(MMCO_MH, "settings")` call work whether
the asset is `settings.svg` or `settings.png`.

---

## Naming conventions and best practices

- **Use lowercase logical names**. The icon-set name is part of the
  resource path; treat it like a directory.
- **Prefer SVG**. The launcher renders icons at multiple sizes
  (toolbars, dialogs, page lists). SVG scales cleanly; PNG falls back
  to bilinear filtering.
- **Don't shadow themed icons by accident**. If you register an icon
  named `view-refresh`, the launcher API still hands the plugin's path
  back — but plugin authors writing `QIcon::fromTheme("view-refresh")`
  bypass `ui_plugin_icon()` and get the system theme's version. Pick
  unambiguous names like `myplugin-refresh` if you care.
- **Ship the icons under the SDK exception**. The launcher renders the
  resource paths directly via Qt; it never copies the bytes onto disk.
  Whatever license you put on the icons applies to redistribution but
  not to MeshMC's usage.
- **Cache resolved paths inside your own callbacks**. The returned
  pointer is overwritten on the next API call on the same module, so
  build a `std::string` (or `QString`) and store it once if you'll
  reuse the icon over multiple events.
