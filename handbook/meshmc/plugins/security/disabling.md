# Disabling Plugins at Runtime

MeshMC keeps a per-user list of plugin names that should **not** be
initialised, even if their `.mmco` file is present in a search path and
otherwise passes the trust pipeline. Toggling this list is the
user-facing knob for turning a plugin off without uninstalling it.

## Table of Contents

1. [User-facing workflow](#user-facing-workflow)
2. [Storage format](#storage-format)
3. [What "disable" means at runtime](#what-disable-means-at-runtime)
4. [Programmatic API](#programmatic-api)
5. [Interaction with the dependency resolver](#interaction-with-the-dependency-resolver)

---

## User-facing workflow

Open **Settings → Plugins**. The dialog shows every discovered module
with a checkbox in the **Enabled** column. Unticking the box marks the
module as user-disabled; ticking it again re-enables it.

A note under the list reminds the user that toggling is applied on the
**next** launcher start. We intentionally do not unload modules at
runtime — most plugins install Qt widgets, register hooks, and stash
function pointers inside long-lived launcher objects, and tearing those
down safely while the user has e.g. the instance window open is far more
work than restarting.

---

## Storage format

The disabled set lives in the application settings under
`plugins.disabled`, as a comma-separated, case-insensitive list of module
names (matching `MMCOModuleInfo::name`):

```ini
[General]
plugins.disabled=newsviewer,linux performance tools
```

The setting is auto-registered the first time a plugin is toggled.

`PluginManager::disabledModuleNames()` parses the list into a
`QSet<QString>` of lower-case names. The set is passed straight into
`PluginLoader::discoverModules(disabledNames)` during startup.

---

## What "disable" means at runtime

The loader still opens the `.mmco` file with `dlopen()` so the plugins
dialog can display metadata (name, version, signature state, …). But the
returned `PluginMetadata` has:

```cpp
meta.disabled      = true;
meta.disableReason = PluginDisableReason::UserDisabled;
meta.disableDetail = "Disabled by user in the plugins dialog";
```

The manager:

- **Never** calls `mmco_init()` on disabled modules.
- **Never** creates an `MMCOContext` for them.
- Excludes them from the dependency resolver's load order (so anything
  that hard-depends on a user-disabled module fails to load with
  `DependencyMissing` — see [dependencies.md](dependencies.md)).
- Logs an `[PluginManager] Module X not loaded: ...` line at info level.

The shared library stays mapped for the lifetime of the process — the
launcher uses `RTLD_NODELETE` on POSIX to avoid running plugin static
destructors at exit, so disabled-by-user plugins behave the same as
disabled-by-signature plugins from an unloading standpoint.

---

## Programmatic API

`PluginManager` exposes three public helpers (declared in
`plugin/PluginManager.h`):

```cpp
bool isModuleDisabled(const QString& moduleName) const;
void setModuleDisabled(const QString& moduleName, bool disabled);
QSet<QString> disabledModuleNames() const;
```

All comparisons are case-insensitive. `setModuleDisabled()` mutates the
`plugins.disabled` setting and persists it through `SettingsObject::set()`.
There is no signal currently emitted on change because the UI already
knows it has to wait for a restart; if a future feature needs live
notification we can add one.

The plugins dialog uses these to wire its checkbox column directly to the
manager — see `launcher/ui/dialogs/PluginsDialog.cpp::onItemChanged()`.

---

## Interaction with the dependency resolver

User-disabled and signature-disabled modules are treated identically by
the resolver: they're considered **not present** for the purposes of
satisfying a dependency.

A common scenario: the user disables BackupSystem, then wonders why
MyBackupExporter (which lists BackupSystem as a required dep) also stops
loading. The plugins dialog spells this out in the Status column:
*"Missing dependency"* with the detail *"Required dependency 'BackupSystem'
is disabled (Disabled by user in the plugins dialog)"*.

The fix is either:

- Re-enable BackupSystem, or
- Mark the dep as `optional` in MyBackupExporter and have its `mmco_init`
  branch on whether the API surface it needs is available.
