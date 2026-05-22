# Section 22 — Themed Icon Resolution (ABI 3+)

> **Header:** `PluginAPI.h` · **SDK:** `mmco_sdk.h` · **Implementation:** `PluginManager.cpp` · **Backend:** `Application::getThemedIcon()`, `IconList::getIcon()`
> **Available:** MMCO ABI 3 and later.

---

## Overview

The S12 / S13 / S19 UI APIs all accept an `icon_name` parameter that is
forwarded to `QIcon::fromTheme()` and `QIcon(QString)` internally.  Most
plugins want to *display* an icon from the launcher's bundled icon
theme — not from XDG — and the legacy way to do that was

```cpp
QIcon icon = APPLICATION->getThemedIcon("backup");
// or
QIcon icon = APPLICATION->icons()->getIcon("status-bad");
```

Both reach launcher symbols and force the plugin to link the launcher
binary.  S22 closes the back-door by returning a **string** that the
existing icon-name parameters already know how to resolve.

## Functions

| Function pointer | Purpose |
|------------------|---------|
| `ui_themed_icon` | Resolve a logical name to an icon-name string suitable for every other UI/tray/menu API. |

## Signature

```c
const char* (*ui_themed_icon)(void* mh, const char* name);
```

## Return Value

A UTF-8 string the consumer APIs can use (an XDG theme name like
`"applications-games"`, or a Qt resource path like
`":/multimc/scalable/instances/logo.svg"`).  The returned pointer is
valid until the next API call on the same module — copy immediately if
you need to keep it.

`nullptr` is reserved for the empty-input case; a name that fails to
resolve still returns the bare name so `QIcon::fromTheme` can take its
own shot.

## Example

```cpp
// Old:
//   return APPLICATION->getThemedIcon("backup");

// New (when handing an icon to MMCO UI APIs):
const char* name = ctx->ui_themed_icon(MMCO_MH, "backup");
ctx->ui_button_create(MMCO_MH, parent, "Backup now", name, on_click, nullptr);

// New (when building a QIcon yourself):
QIcon icon = QIcon::fromTheme(QString::fromUtf8(
    ctx->ui_themed_icon(MMCO_MH, "backup")));
```

## Thread Safety

GUI thread only.

## Implementation Notes

The trampoline first queries `Application::icons()->getIcon(name)`; if
the launcher icon list owns the name, the function returns the logical
name as-is so downstream `QIcon::fromTheme` lookups go through the same
code path the launcher itself uses.  Otherwise it falls through to the
bare input string so XDG-themed names like `"emblem-symbolic-link"`
still work.
