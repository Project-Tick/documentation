# MMCO Plugin Security & Trust

Pages under this section cover the trust pipeline MeshMC applies to every
`.mmco` module before it is initialised:

| Page | Topic |
|---|---|
| [signing.md](signing.md) | GPG signature trailer format, signing workflow, keyring management |
| [licensing.md](licensing.md) | The OSS-license allow-list and the license/signature policy |
| [dependencies.md](dependencies.md) | `MMCODependency`, topological load order, cycles |
| [disabling.md](disabling.md) | Runtime enable/disable of plugins from the plugins dialog |
| [icon-sets.md](icon-sets.md) | Bundling and resolving plugin icons via `ui_plugin_icon()` |

These features all live within MMCO **ABI version 2** — no plugin code changes
are required to remain compatible. New optional fields in `MMCOModuleInfo`
default to safe values for modules that ignore them.
