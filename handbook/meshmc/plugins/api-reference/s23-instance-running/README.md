# Section 23 — Instance Running-State Signal Bridge (ABI 3+)

> **Header:** `PluginAPI.h` · **SDK:** `mmco_sdk.h` · **Implementation:** `PluginManager.cpp` · **Backend:** `BaseInstance::runningStatusChanged` Qt signal
> **Available:** MMCO ABI 3 and later.

---

## Overview

Plugins that need to react when an instance *actually* starts running —
not when the launcher hands it to the JVM, but when the child process
is up — used to do this:

```cpp
auto inst = APPLICATION->instances()->getInstanceById(id);
QObject::connect(inst.get(), &BaseInstance::runningStatusChanged,
                 g_guard, [](bool running){ … });
```

That pattern pulled `APPLICATION`, `InstanceList`, and `BaseInstance` on
to the plugin's link line.  S23 routes the same signal through a small
C ABI so the plugin can stay on the `mmco_sdk.h` side of the wall.

## Functions

| Function pointer | Purpose |
|------------------|---------|
| `instance_running_register` | Start delivering running-state edges for an instance id. |
| `instance_running_unregister` | Stop delivering edges for an instance id. |

A module may have **at most one callback per instance id**.  Re-
registering replaces the previous callback for that id.  The host owns
the underlying `QObject::connect` through a per-module guard QObject;
on `mmco_unload()` PluginManager severs every registration for the
module automatically.

## Signatures

```c
typedef void (*MMCOInstanceRunningCallback)(void* user_data,
                                            const char* instance_id,
                                            int running);

int (*instance_running_register)(void* mh, const char* instance_id,
                                 MMCOInstanceRunningCallback cb, void* ud);
int (*instance_running_unregister)(void* mh, const char* instance_id);
```

## Callback Contract

| Parameter | Meaning |
|-----------|---------|
| `user_data` | The cookie the plugin passed at registration time. |
| `instance_id` | UTF-8 instance id (same string S3's `instance_get_id` returns). The pointer is valid for the duration of the callback only. |
| `running` | 1 if the instance just started, 0 if it just stopped. |

## Return Values

| Call | 0 | -1 |
|------|---|----|
| `instance_running_register` | Connection installed. | Unknown `instance_id`, missing callback, or AccountList not ready yet. |
| `instance_running_unregister` | Idempotent success (no-op when no registration exists). | n/a |

## Example

```cpp
static void on_running(void*, const char* id, int running)
{
    if (running)
        publish_playing_presence();
    else
        publish_idle_presence();
}

// At PRE_LAUNCH time, hook the instance the user just launched:
ctx->instance_running_register(MMCO_MH, info->instance_id, &on_running, nullptr);
```

`mmco_unload()` does **not** need to call `instance_running_unregister`;
the host sweeps the per-module guard QObject during the unload pass and
every connection is severed automatically.

## Thread Safety

`*_register` / `*_unregister` are GUI-thread only.  The callback fires
on the GUI thread.

## Implementation Notes

The trampoline allocates a `QObject` guard, captures the callback +
user-data + a copy of the instance id by value, and `QObject::connect`s
to `BaseInstance::runningStatusChanged`.  The guard is tracked in a
per-module vector (`m_instanceRunning`) that the unload sweep walks
the same way it walks tray icons and close-event filters.
