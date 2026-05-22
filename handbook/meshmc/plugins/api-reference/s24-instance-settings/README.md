# Section 24 — Per-Instance Settings (ABI 3+)

> **Header:** `PluginAPI.h` · **SDK:** `mmco_sdk.h` · **Implementation:** `PluginManager.cpp` · **Backend:** `BaseInstance::settings()` (`SettingsObject`)
> **Available:** MMCO ABI 3 and later.

---

## Overview

`BaseInstance::settings()` returns the instance-scoped `SettingsObject`
the launcher uses to store per-instance overrides (Java path, MaxRAM,
custom wrappers, …).  Pre-ABI-3 plugins reached it like this:

```cpp
auto inst = APPLICATION->instances()->getInstanceById(id);
auto s = inst->settings();
if (!s->contains(key)) s->registerSetting(key, false);
auto override = s->registerOverride(app->settings()->getSetting(key), gate);
```

S24 routes every one of these calls through the C ABI.  The host
resolves the instance via `APPLICATION->instances()` internally; the
plugin only ever holds the instance's string id.

## Functions

| Function pointer | Purpose |
|------------------|---------|
| `instance_setting_get` | Read a value. |
| `instance_setting_set` | Overwrite a registered value. |
| `instance_setting_register` | Create the key with a default; idempotent. |
| `instance_setting_register_override` | Expose an *application* setting on the instance, gated by a per-instance bool. Mirrors `SettingsObject::registerOverride`. |
| `instance_setting_reset` | Drop the per-instance value (the gate determines whether the instance falls back to the app default). |
| `instance_setting_contains` | 1 if the key is known, 0 otherwise. |

All values exchanged as UTF-8 strings.  Plugins convert to bool / int
themselves.

## Signatures

```c
const char* (*instance_setting_get)(void* mh, const char* instance_id,
                                    const char* key);
int         (*instance_setting_set)(void* mh, const char* instance_id,
                                    const char* key, const char* value);
int         (*instance_setting_register)(void* mh, const char* instance_id,
                                         const char* key,
                                         const char* default_value);
int         (*instance_setting_register_override)(void* mh,
                                                  const char* instance_id,
                                                  const char* key,
                                                  const char* gate_key);
int         (*instance_setting_reset)(void* mh, const char* instance_id,
                                      const char* key);
int         (*instance_setting_contains)(void* mh, const char* instance_id,
                                         const char* key);
```

## The Override Pattern

`instance_setting_register_override` is the trickiest call.  It binds
an existing **application-scope** setting to the instance, controlled
by a per-instance boolean **gate**:

```cpp
// 1. Make sure the gate exists (created here with a `false` default).
ctx->instance_setting_register(MMCO_MH, id, "plugin.linuxperf.override", "0");

// 2. Bind the per-instance view of the global MangoHud setting.
//    When the gate is "0", reads return the global value.
//    When the gate flips to "1", reads return the instance's own value.
ctx->instance_setting_register_override(MMCO_MH, id,
                                        "plugin.linuxperf.mangohud.enabled",
                                        "plugin.linuxperf.override");
```

After the bind:

* `instance_setting_get(id, "plugin.linuxperf.mangohud.enabled")`
  returns the application default until the gate is set.
* Setting the gate to `"1"` and writing a per-instance value yields the
  per-instance override on subsequent reads.
* Calling `instance_setting_reset` drops the per-instance value but
  leaves the gate alone.

LinuxPerf is the canonical consumer of this pattern.

## Return Values

`-1` for an unknown instance id or backend failure; `0` otherwise. The
`contains` call returns 1 or 0.

## Thread Safety

GUI thread only.

## Implementation Notes

Each call resolves the instance via
`APPLICATION->instances()->getInstanceById(id)` inside PluginManager.
There is no per-module instance handle cache — the lookup is O(n) over
a typically-small InstanceList, matching the cost of the legacy direct
call.
