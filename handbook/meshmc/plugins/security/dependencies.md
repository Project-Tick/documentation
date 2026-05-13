# Plugin Dependency Tree

`.mmco` modules can declare hard or optional dependencies on other modules
through `MMCOModuleInfo::dependencies`. The launcher uses Kahn's algorithm
to produce a load order that respects every declared dependency and
disables modules that participate in a cycle or are missing a required
dependency.

## Table of Contents

1. [Declaring a dependency](#declaring-a-dependency)
2. [The `MMCODependency` struct](#the-mmcodependency-struct)
3. [Version comparison](#version-comparison)
4. [Resolution algorithm](#resolution-algorithm)
5. [Failure modes](#failure-modes)
6. [Reading the resolution result in the UI](#reading-the-resolution-result-in-the-ui)

---

## Declaring a dependency

The shortest path is the `MMCO_DEFINE_MODULE_EX` macro from `mmco_sdk.h`:

```cpp
#include "mmco_sdk.h"

static const MMCODependency MyPlugin_deps[] = {
    { "BackupSystem", "1.1.0", 0 },   // required, >= 1.1.0
    { "NewsViewer",   nullptr, 1 },   // optional, any version
};

MMCO_DEFINE_MODULE_EX(
    "MyPlugin", "1.0.0", "Project Tick",
    "Plugin that depends on BackupSystem and (optionally) NewsViewer",
    "GPL-3.0-or-later",
    "https://example.org/MyPlugin",       // code_link
    "myplugin",                            // icon_set_resource (see icon-sets.md)
    MyPlugin_deps, 2,                      // deps array + count
    nullptr                                // signing_key_id
);
```

If you don't need an icon set or signing key id, pass `nullptr`. If you
don't need dependencies, keep using the shorter `MMCO_DEFINE_MODULE(...)`
macro — `dependencies` defaults to `nullptr` and `dependency_count` to `0`.

The dependency array must have **static storage duration** (i.e. a file-
scope or `static` array). The launcher reads the pointers directly from
the module's memory after `dlopen()`; a stack-local array would be
freed before the dependency resolver runs.

---

## The `MMCODependency` struct

```c
struct MMCODependency {
    const char* name;        /* Module name to depend on (matches MMCOModuleInfo::name) */
    const char* min_version; /* Inclusive minimum version, nullptr or "" for any */
    uint32_t    optional;    /* Non-zero = the dependency is optional */
};
```

`name` is matched **case-insensitively** against the `name` field of every
discovered module — not the file name. Choose human-readable names that
won't collide with other plugins.

`min_version` is parsed by `PluginDependencyResolver::compareVersions()`
(see below). Leave it `nullptr` or `""` to accept any version.

`optional = 1` means the dependent module loads even when the dependency
is missing or disabled. Use this for soft integrations (e.g. "if News
Viewer is around, register a news source").

---

## Version comparison

`PluginDependencyResolver::compareVersions(a, b)` implements a relaxed
semver scheme:

1. Split both strings on `.`, `-`, `+`, `_`.
2. Compare segment by segment. Numeric segments compare numerically,
   non-numeric segments compare case-insensitively as strings.
3. Missing trailing segments compare as empty.

Examples:

| `a` | `b` | Result |
|---|---|---|
| `1.0` | `1.0.0` | `a == b` (trailing zero ignored) |
| `1.2.0` | `1.10.0` | `a < b` (numeric, not lexical) |
| `1.0.0-rc1` | `1.0.0-rc2` | `a < b` |
| `1.0.0` | `1.0.0-beta` | `a > b` (no suffix beats suffix) |

This is intentionally relaxed because plugins are free to invent their own
versioning schemes — strict semver is encouraged but not enforced.

---

## Resolution algorithm

`PluginDependencyResolver::resolve()` runs during
`PluginManager::initializeAll()`, after the loader's signature/license
pass:

1. Build a name → index lookup over the discovered modules.
2. For each enabled module, walk its `dependencies` array. For each entry:
   - If the dep is missing **and** required → disable the dependent with
     reason `DependencyMissing`.
   - If the dep is already disabled (e.g. unsigned non-OSS) **and**
     required → disable the dependent with reason `DependencyMissing`.
   - If `min_version` is set **and** the dep's version is lower → disable
     the dependent with reason `DependencyMissing`.
   - Otherwise add a graph edge `dep → dependent`.
3. Run Kahn's algorithm: start from modules with in-degree zero, pop them
   into the load order, decrement the in-degree of their dependents, and
   repeat.
4. Any module still standing with in-degree > 0 is in a cycle. Mark it
   `DependencyCycle` and exclude from the load order.

`PluginManager::initializeAll()` then iterates the resulting `loadOrder`
and calls `mmco_init()` on each module in turn. Disabled modules are
**never** initialised.

---

## Failure modes

| `PluginDisableReason` | Trigger | Recovery |
|---|---|---|
| `DependencyMissing` | A required dependency is absent or itself disabled | Install / re-enable the dependency, restart |
| `DependencyMissing` (version) | `min_version` not satisfied | Upgrade the dependency or relax the constraint |
| `DependencyCycle` | Two or more modules transitively require each other | Break the cycle by reworking one side, or mark one edge `optional` |

The cycle is reported as "this module is part of a plugin dependency cycle
and cannot be loaded" on **every** node of the cycle, not just one — the
plugin author has to decide which edge to drop.

---

## Reading the resolution result in the UI

The plugins dialog renders the resolver outcome in two places:

- **Status column** — `Discovered`, `Loaded`, `Missing dependency`,
  `Dependency cycle`, …
- **Detail panel** — for disabled modules, the `Status` row contains a
  free-form sentence built by the resolver (e.g. "Required dependency
  'BackupSystem' is version 1.0.0, need >= 1.1.0"). The `Dependencies`
  row lists everything the module declared, with `(optional)` annotations.

The launcher log also includes a summary line for each disabled module so
that headless / CI runs can be diagnosed without opening the dialog.
