# PackPortal — Export CurseForge / Modrinth / MultiMC Packs

Export-side portability for modpacks. The plugin owns ONLY the
export path; importing is left to the launcher's built-in
`InstanceImportTask`, which already recognises every format below
when the user picks Add Instance → **Import from zip**:

- **Modrinth `.mrpack`** — `modrinth.index.json` + `overrides/`. Files
  may be external (downloaded at install time from Modrinth's CDN).
- **CurseForge `.zip`** — `manifest.json` + `modlist.html` +
  `overrides/`. Mods are referenced by `(projectID, fileID)` and
  resolved through the CurseForge API at install time.
- **MultiMC / MeshMC raw `.zip`** — entire instance directory, with
  `instance.cfg` and `mmc-pack.json` at the root. No external
  references; everything is embedded.

## Why export-only?

The launcher's `InstanceImportTask` sniffs every archive that lands
in the Import-from-zip flow (`modrinth.index.json` → mrpack,
`manifest.json` → CurseForge, `instance.cfg` → MultiMC) and dispatches
to the right creation task with full progress UI and group-selector
integration. Duplicating that into the plugin would only buy a
strictly-worse UX. So PackPortal stays out of the import path and
focuses on producing those archives instead.

## Table of Contents

1. [Module structure](#module-structure)
2. [The PackFile common type](#the-packfile-common-type)
3. [Export pipeline](#export-pipeline)
4. [Import pipeline (handled by the launcher)](#import-pipeline-handled-by-the-launcher)
5. [Format adapters](#format-adapters)
6. [UI integration](#ui-integration)
7. [Limitations and follow-ups](#limitations-and-follow-ups)

## Module structure

```
plugins/PackPortal/
├── PackPortalPlugin.cpp        ← MMCO entry, hooks, toolbar wiring
├── PackFormat.h                ← shared types: PackFile, PackInfo, Format
├── ExportEngine.{h,cpp}        ← staging directory builder + zipper
├── PackPortalPage.{h,cpp}      ← per-instance "Pack Export" BasePage
└── formats/
    ├── MrPackFormat.{h,cpp}    ← modrinth.index.json emitter / parser
    ├── CurseForgeFormat.{h,cpp}← manifest.json emitter / parser
    └── MultiMCFormat.{h,cpp}   ← instance.cfg + mmc-pack.json builder
```

The `parseManifest()` half of each adapter is kept even though the
plugin never imports — they make the format adapters round-tripable
and unit-testable, and downstream forks that want a plugin-driven
import path can re-use them without having to re-implement parsing.
Drop us an issue if you'd like that wiring exposed as a header-only
sub-library.

## The PackFile common type

Every format adapter speaks `pack::PackFile`:

```cpp
struct PackFile {
    QString instancePath;     // relative to .minecraft, fwd slashes
    QString displayName;
    QByteArray sha1, sha256, md5;
    qint64 sizeBytes = 0;

    std::optional<int> curseProjectId, curseFileId;
    QString modrinthSlug, modrinthVersionId;
    QUrl downloadUrl;

    bool embed = true;        // copy into overrides/, vs reference externally
    bool clientOnly = true;
    bool serverOnly = false;
};
```

The two `std::optional<int>`s and the Modrinth slug/version pair let
the export engine *promote* mods from "embedded blob" to "external
reference" without changing the rest of the pipeline.

## Export pipeline

`pack::ExportEngine::exportInstance(instanceId, opts, outputPath)`:

1. **collectComponents** — read the instance's `PackProfile` and pull
   out the canonical Mojang/Forge/NeoForge/Fabric/Quilt versions.
2. **collectFiles** — walk `.minecraft/`, skip `logs/`,
   `crash-reports/`, `natives/`, `saves/*` (configurable), and the
   `.git`-style hidden trees.
3. **resolveExternalIdentity** — for every file under `mods/`, look
   up `.minecraft/mods/.index/<name>.toml` (MeshMC's per-mod
   metadata side-car) and copy Modrinth/CurseForge identifiers onto
   the matching `PackFile`.
4. **hashFiles** — compute SHA-1 + SHA-256 + MD5 + size for every
   file. Cheap enough to run on every export.
5. **stageOverrides** — copy embedded files into a unique tmp
   staging directory. The directory layout depends on the format
   (mrpack/curseforge → `overrides/<path>`, MultiMC →
   `<name>/.minecraft/<path>`).
6. Emit the format's manifest (`modrinth.index.json` /
   `manifest.json + modlist.html` / `instance.cfg + mmc-pack.json`).
7. `MMCZip::compressDir` the staging directory into the output path.

The `embedAllMods` option forces step 5 to embed everything, even
files that have a known external download. This is useful for
"trusted shareable" mrpack builds where you don't want to depend on
Modrinth being reachable.

## Import pipeline (handled by the launcher)

The plugin does not implement an import path. The launcher's
`InstanceImportTask` (see
`launcher/InstanceImportTask.cpp`) already recognises every format
this plugin produces:

```cpp
result.mmcRoot      = findFolder("instance.cfg");
result.modrinthRoot = findFolder("modrinth.index.json");
result.flameRoot    = findFolder("manifest.json");
```

…and dispatches to the right creation task with a full progress
dialog, group selector, and integration with the New Instance
wizard. Users reach it through **Add Instance → Import from zip**
(or by dragging an archive onto the launcher window). There is no
plugin hook to override that pipeline today, and there is no need:
the format-sniffing logic is identical to what the plugin would do.

If you do need to specialise import for a custom layout, link the
adapter files (`formats/*Format.cpp`) directly — their
`parseManifest()` halves stay public and free of plugin-specific
state.

## Format adapters

Each adapter is two functions: `buildManifest(stage)` and
`parseManifest(bytes, info, files, errorMsg)`. The bodies are pure
JSON manipulation; no I/O, no Qt widgets. That keeps them unit-testable.

The interesting subtleties:

- **mrpack** uses SHA-512 in its `hashes` block; we still compute
  SHA-256 internally and adapt at emit time.
- **CurseForge** can't represent files that lack a CurseForge id —
  the export engine falls back to embedding them under `overrides/`.
- **MultiMC** always embeds everything (no external download
  references in the format).

## UI integration

- `MMCO_HOOK_UI_INSTANCE_PAGES` — adds a "Pack Export" BasePage to
  every instance, with the full options surface (format combo,
  metadata fields, embed-everything toggle, summary banner).
- `MMCO_HOOK_UI_CONTEXT_MENU` — adds "Export as pack…" to the
  per-instance context menu so power users can skip the page.
- `MMCO_HOOK_UI_MAIN_READY` — **hijacks the launcher's built-in
  "Export Instance" `QAction`** so File → Export Instance and the
  matching toolbar button open our multi-format dialog instead of
  the stock `ExportInstanceDialog` (which only writes MultiMC raw
  zips). The pattern follows SkinManager's `actionUploadSkin`
  hijack — `findChild<QAction*>("actionExportInstance")` off the
  `main_window` handle in the MAIN_READY payload, `disconnect()`
  every existing slot, then connect ours.

The plugin intentionally does **not** register an "Import Pack"
instance action or context-menu entry — see the import-pipeline
section above for the rationale.

### `actionExportInstance` override

```cpp
static int on_ui_main_ready(void*, uint32_t, void* payload, void*)
{
    auto* p = static_cast<MMCOUiMainReadyPayload*>(payload);
    QMainWindow* mainWindow = static_cast<QMainWindow*>(p->main_window);

    auto* action = mainWindow->findChild<QAction*>(
        QStringLiteral("actionExportInstance"));
    if (!action) return 0;

    action->disconnect();
    QObject::connect(action, &QAction::triggered, g_guard,
        []() { runExportDialogFor(currentSelectedInstanceId()); });
    return 0;
}
```

MainWindow lives for the entire session, so a single rewire on
MAIN_READY is enough — no need to re-hook on every settings open
(which the `AccountListPage` case does require).

`g_guard` is the lambda's anchor object; tying the connection to it
instead of to the `QAction` directly means the lambda can't outlive
the plugin even though the action does.

The export page is intentionally synchronous (one `QApplication::processEvents()`
break before kicking off the engine). Most packs export in under a
second; very large packs (FTB OceanBlock-class) take ~30 s on an
NVMe SSD, which is short enough not to need a separate progress
dialog.

## Limitations and follow-ups

- **CurseForge external downloads need an API key.** The
  ImportEngine's current implementation skips files that don't carry
  a direct download URL. A follow-up should reuse the launcher's
  in-tree `FileResolvingTask` to fetch CurseForge file URLs through
  the launcher-wide `BuildConfig.CURSEFORGE_API_KEY`.
- **Asynchronous import**. Right now the GUI freezes during download.
  Moving the inner loop onto a `QtConcurrent::run()` is straightforward.
- **ATLauncher and Technic** are not yet supported. Same engine, new
  adapter — same shape as `MultiMCFormat`.
