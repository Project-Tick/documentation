# Section 21 — Application Settings, write side (ABI 3+)

> **Header:** `PluginAPI.h` · **SDK:** `mmco_sdk.h` · **Implementation:** `PluginManager.cpp` · **Backend:** `Application::settings()` (`SettingsObject`)
> **Available:** MMCO ABI 3 and later. ABI 2 hosts do **not** ship these slots; plugin code that uses them must gate on `ctx->abi_version >= 3`.

---

## Overview

Section 16 exposes a read-only window onto the launcher's own
`SettingsObject` (the global, app-scoped configuration store).  Section 21
is its **write counterpart**: it adds the three call sites a plugin needs
to own a setting end-to-end — register it on first load, probe whether
it already exists, and write a new value when the user flips a checkbox.

Before ABI 3, every plugin reached the write side through

```cpp
auto s = APPLICATION->settings();
if (!s->contains(key)) s->registerSetting(key, false);
s->set(key, value);
```

which pulled `APPLICATION`, `SettingsObject`, and the launcher's
QApplication subclass onto the `.mmco`'s link line.  S21 closes that
back-door without removing the functionality.

## Functions

| Function pointer | Purpose |
|------------------|---------|
| `app_setting_set`      | Overwrite an existing key's value. |
| `app_setting_register` | Create a key with a default, idempotent if it already exists. |
| `app_setting_contains` | 1 if the key has been registered, 0 otherwise. |

Values are exchanged as UTF-8 strings.  Plugins convert to bool / int
themselves — there is no automatic type coercion, mirroring the way the
launcher's own settings layer stores everything as a `QVariant` and lets
the read site decide what kind of value to extract.

Keys are **not** automatically namespaced.  Callers that want a
plugin-private prefix should keep using S2's `setting_get` /
`setting_set`, which scopes everything under the module's id.

## Signatures

```c
int          (*app_setting_set)(void* mh, const char* key, const char* value);
int          (*app_setting_register)(void* mh, const char* key,
                                     const char* default_value);
int          (*app_setting_contains)(void* mh, const char* key);
```

## Parameters

| Parameter | Type | Direction | Notes |
|-----------|------|-----------|-------|
| `mh` | `void*` | in | Module handle. Always `ctx->module_handle`. |
| `key` | `const char*` | in | UTF-8 setting key (e.g. `"plugin.system_tray.Enabled"`). |
| `value` | `const char*` | in | UTF-8 string value. Pass `"1"`/`"0"` for booleans. |
| `default_value` | `const char*` | in | Used by `register` only; ignored by the rest. May be `nullptr` (treated as empty string). |

## Return Values

| Call | 0 | -1 |
|------|---|----|
| `app_setting_set` | Value written. | Key not registered yet, or backend unavailable. |
| `app_setting_register` | Key created **or** already existed. | Backend unavailable. |
| `app_setting_contains` | (returns 1 if present, 0 otherwise) | n/a |

## Example

```cpp
static constexpr const char K[] = "plugin.system_tray.Enabled";

if (!ctx->app_setting_contains(ctx->module_handle, K))
    ctx->app_setting_register(ctx->module_handle, K, "1");

// Reading uses S16:
const char* v = ctx->app_setting_get(ctx->module_handle, K);
bool enabled = v && QString::fromUtf8(v).compare("1", Qt::CaseInsensitive) == 0;

// Writing:
ctx->app_setting_set(ctx->module_handle, K, enabled ? "0" : "1");
```

## Thread Safety

GUI thread only. Backed by `QSettings` under the hood; access from a
worker thread is undefined.

## Implementation Notes

The trampolines delegate to `Application::settings()->{set,
registerSetting, contains}` directly.  No per-module caching is
involved — every call hits the backing store, matching the cost
profile of the legacy `APPLICATION->settings()->…` pattern it replaces.
