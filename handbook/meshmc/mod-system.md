# Mod System

## Overview

MeshMC provides comprehensive mod management through a combination of local folder models and mod platform integrations. The mod system handles installation, discovery, metadata extraction, enabling/disabling, **update detection**, **install-conflict analysis**, and browsing of mods from CurseForge, Modrinth, ATLauncher, FTB, and Technic.

Starting with MeshMC 8.x, every managed file in a mod-like folder is paired with a persistent JSON sidecar that records *how* it was installed. This makes it possible to:

- Skip dependencies that are already on disk (avoids re-downloading the same library when installing related mods).
- Detect when a newer compatible version is available for any tracked mod (the **Update** flow on the mods page).
- Replace an existing install in place (atomic version bump, old file + sidecar are removed before the new file is written).
- Reason about cross-platform duplicates (e.g. the user has the Modrinth build and is now adding the CurseForge build).

## Persistent Install Index (`ModMetadataIndex`)

Every `ModFolderModel` owns a `ModMetadataIndex` rooted at `<folder>/.index/`. For every managed file `<folder>/<filename>` there is a sibling sidecar `<folder>/.index/<filename>.json` with the following schema:

```json
{
  "schema": 1,
  "fileName": "sodium-fabric-0.6.4.jar",
  "platform": "modrinth",
  "projectId": "AANobbMI",
  "versionId": "FSdF12kZ",
  "name": "Sodium",
  "slug": "sodium",
  "downloadUrl": "https://cdn.modrinth.com/.../sodium-fabric-0.6.4.jar",
  "sha1": "a1b2c3...",
  "fileSize": 824192,
  "isDependency": false,
  "installedAt": "2026-05-11T08:00:00Z"
}
```

The index is:

- **Loaded eagerly** at `ModFolderModel` construction. Stale entries whose target file is gone are pruned automatically.
- **Updated** on every install / replace / delete / toggle. Toggling a mod's `.disabled` suffix does not rewrite the sidecar — its canonical name strips the suffix.
- **Thread-safe**: all mutations go through an internal `QMutex`, so install tasks and the model thread can hit it concurrently.
- **Indexed in three ways**: by file name, by `(platform, projectId)`, by normalized name, and by SHA-1.

The `.index/` directory is filtered out of the mod list at the loader level (`ModFolderLoadTask`).

## Install Conflict Analyzer (`ModInstallConflictAnalyzer`)

Whenever the user kicks off a download, every planned `DownloadItem` is classified against the index:

| Status              | Meaning                                                                   | Effect on plan                                  |
|---------------------|---------------------------------------------------------------------------|-------------------------------------------------|
| `Fresh`             | No matching install on disk                                               | Download normally                               |
| `AlreadyInstalled`  | Same platform + project + version is already present                      | Drop from the plan; nothing to do               |
| `UpdateAvailable`   | Same project, different version                                           | Mark `replaceExisting=true`, supersede old file |
| `NameConflict`      | Same normalized name but different platform / project                     | Replace, but surface to the user                |
| `FileNameClash`     | Different mod, same target file name                                      | Replace the on-disk file                        |

`ModInstallConflictAnalyzer::toDownloadPlan()` filters out `AlreadyInstalled` items and propagates `replacesFileName` so the downloader knows what to remove first.

## Update Flow (`ModUpdateCheckTask` + `ModUpdateDialog`)

The **Update** toolbar action on the mods page:

1. Builds a `ModUpdateCheckTask` for every index entry that has a `platform + projectId` provenance (`modrinth` / `curseforge`).
2. The task asynchronously queries each platform's "latest compatible version" endpoint, filtered by the instance's MC version and primary loader.
3. Whenever the remote `versionId` differs from the recorded one, a ready-to-go `DownloadItem` is produced with `replaceExisting=true` and `replacesFileName` pointing at the old file.
4. `ModUpdateDialog` shows the user the available updates as a checked tree; they can deselect items they want to keep frozen.
5. The selected updates are fed straight into `ContentDownloadTask`, which writes the new files and refreshes the sidecars in one pass.

The task only reads the index. The sidecar mutations happen during the subsequent download step, which makes the operation cancellable up to that point.

## Local Mod Management

### ModFolderModel (`minecraft/mod/ModFolderModel.h`)

`ModFolderModel` is a `QAbstractListModel` that represents the contents of a mod directory (e.g., `<instance>/.minecraft/mods/`):

```cpp
class ModFolderModel : public QAbstractListModel
{
    Q_OBJECT
public:
    enum Columns {
        ActiveColumn = 0,   // Enabled/disabled toggle
        NameColumn,          // Mod name
        VersionColumn,       // Mod version
        DateColumn,          // File modification date
        NUM_COLUMNS
    };

    enum ModStatusAction { Disable, Enable, Toggle };

    ModFolderModel(const QString& dir);

    // Model interface
    QVariant data(const QModelIndex& index, int role) const override;
    bool setData(const QModelIndex& index, const QVariant& value,
                 int role) override;
    Qt::DropActions supportedDropActions() const override;
    Qt::ItemFlags flags(const QModelIndex& index) const override;
    QStringList mimeTypes() const override;
    bool dropMimeData(const QMimeData* data, Qt::DropAction action,
                      int row, int column, const QModelIndex& parent) override;
    int rowCount(const QModelIndex&) const override;
    QVariant headerData(int section, Qt::Orientation orientation,
                        int role) const override;
    int columnCount(const QModelIndex& parent) const override;

    size_t size() const;
    bool empty() const;
    Mod& operator[](size_t index);
};
```

Key features:
- **Drag and drop** — users can drag mod files into the view to install them
- **Enable/disable** — toggling a mod renames the file (`.jar` ↔ `.jar.disabled`)
- **Automatic refresh** — directory changes are detected via `QFileSystemWatcher`
- **Column sorting** — by name, version, or date

### Mod Class (`minecraft/mod/Mod.h`)

The `Mod` class represents a single mod file:

```cpp
class Mod {
public:
    enum ModType {
        MOD_UNKNOWN,    // Unknown format
        MOD_ZIPFILE,    // ZIP/JAR with metadata
        MOD_SINGLEFILE, // Single file (no metadata)
        MOD_FOLDER,     // Directory mod
        MOD_LITEMOD     // LiteLoader mod (.litemod)
    };

    Mod(const QFileInfo& file);

    QString name() const;
    QString version() const;
    QString homeurl() const;
    QString description() const;
    QStringList authors() const;
    QDateTime dateTimeChanged() const;

    bool enable(bool value);  // Enable or disable
    bool enabled() const;
    ModType type() const;
};
```

### ModDetails (`minecraft/mod/ModDetails.h`)

Extracted metadata from mod files:

```cpp
struct ModDetails {
    QString mod_id;
    QString name;
    QString version;
    QString description;
    QStringList authors;
    QString homeurl;
    QStringList loaders;     // Compatible mod loaders
};
```

### Mod Metadata Extraction (`minecraft/mod/LocalModParseTask.h`)

`LocalModParseTask` runs in a background thread to parse metadata from mod JAR/ZIP files:

```cpp
class LocalModParseTask : public QObject {
    Q_OBJECT
public:
    LocalModParseTask(int token, Mod::ModType type,
                      const QFileInfo& modFile);
signals:
    void metadataReady(int token, ModDetails details);
};
```

Supported metadata formats:
- **Forge** — `mcmod.info` (JSON, legacy) and `mods.toml` (TOML, modern)
- **Fabric** — `fabric.mod.json` (JSON)
- **Quilt** — `quilt.mod.json` (JSON)
- **LiteLoader** — `litemod.json` (JSON)

The parser uses `tomlc99` for TOML parsing and Qt's JSON facilities for JSON.

### ModFolderLoadTask (`minecraft/mod/ModFolderLoadTask.h`)

Background task that scans a mod directory and creates `Mod` objects:

```cpp
class ModFolderLoadTask : public QObject {
    Q_OBJECT
public:
    ModFolderLoadTask(const QString& dir);
    void run();
signals:
    void succeeded();
};
```

This task:
1. Enumerates all files in the mod directory
2. Creates `Mod` objects for each `.jar`, `.zip`, `.litemod`, `.disabled`, and directory entry
3. Emits `succeeded()` when scanning is complete
4. The `ModFolderModel` then triggers `LocalModParseTask` for each mod to extract metadata

### Resource Pack and Texture Pack Models

Similar models exist for resource packs and texture packs:

```cpp
class ResourcePackFolderModel : public ModFolderModel {
    // Manages <instance>/.minecraft/resourcepacks/
};

class TexturePackFolderModel : public ModFolderModel {
    // Manages <instance>/.minecraft/texturepacks/
};
```

These inherit from `ModFolderModel` but specialize for their respective content types.

## Mod Platform Integrations

### Directory Structure

```
launcher/modplatform/
├── atlauncher/     # ATLauncher API client
├── flame/          # CurseForge (Flame) API client
├── legacy_ftb/     # Legacy FTB modpack support
├── modpacksch/     # FTB/modpacksch API (modern)
├── modrinth/       # Modrinth API client
└── technic/        # Technic Platform API client
```

### CurseForge Integration (`modplatform/flame/`)

CurseForge (internally called "Flame") integration provides:

- **Mod search** — query CurseForge's API for mods compatible with the instance's game version and loader
- **Modpack installation** — download and install complete CurseForge modpacks
- **Mod installation** — download individual mods and place them in the mods folder
- **Version resolution** — select the correct mod version for the instance's configuration

API authentication uses the `MeshMC_CURSEFORGE_API_KEY` set at build time:

```cmake
set(MeshMC_CURSEFORGE_API_KEY "$2a$10$..." CACHE STRING
    "API key for the CurseForge API")
```

### Modrinth Integration (`modplatform/modrinth/`)

Modrinth integration provides:

- **Mod search** — query Modrinth's API for mods
- **Modpack installation** — download and install Modrinth modpacks (`.mrpack` format)
- **Mod installation** — download and install individual mods
- **Version filtering** — filter by game version, loader, and project type

Modrinth uses a public API and does not require an API key for basic operations.

### ATLauncher Integration (`modplatform/atlauncher/`)

ATLauncher support enables importing ATLauncher modpack definitions:

- Parse ATLauncher pack JSON manifests
- Download required mods and configurations
- Create a new instance with the correct components

### FTB/modpacksch Integration (`modplatform/modpacksch/`)

Modern FTB modpack support via the modpacksch API:

- Browse available FTB modpacks
- Download and install modpacks
- Handle FTB-specific pack format

### Legacy FTB Integration (`modplatform/legacy_ftb/`)

Support for the older FTB modpack format:

- Parse legacy FTB pack definitions
- Import packs from FTB launcher directories

### Technic Integration (`modplatform/technic/`)

Technic Platform support:

- Browse Technic modpacks
- Download and install Technic packs
- Handle Technic's ZIP-based pack format

## Mod Installation Flow

### From Platform Browse Page

1. User opens a mod platform page (CurseForge/Modrinth) from the instance settings.
2. Searches or browses for a mod.
3. Selects a version compatible with their instance.
4. `DependencyResolver` walks the remote dependency graph. The model's `ModMetadataIndex` is handed to the resolver via `setInstalledIndex()` so any project already on disk is pre-marked as resolved — no redundant API calls, no duplicate sub-trees.
5. The resolved set is shown in `DownloadSummaryDialog` along with any cross-platform fallbacks.
6. `ModInstallConflictAnalyzer` classifies every item against the index and produces the actual download plan.
7. `ContentDownloadTask` fetches the plan, performs atomic replacement for `UpdateAvailable` / `FileNameClash` items, and writes a fresh sidecar for everything that lands on disk.
8. `ModFolderModel` detects the new files via `QFileSystemWatcher` and `LocalModParseTask` extracts metadata for display.

### From Drag and Drop

1. User drags a `.jar` file onto the mod list in `ModFolderPage`
2. Qt's drag-and-drop system fires `ModFolderModel::dropMimeData()`
3. The file is copied to the mods directory
4. The model updates automatically

### From File Dialog

1. User clicks "Add" in `ModFolderPage`
2. A `QFileDialog` opens for file selection
3. Selected files are copied to the mods directory
4. The model refreshes

## Modpack Import

### Overview

Modpack import is handled through `InstanceImportTask` and platform-specific import logic:

```
User selects modpack file/URL
    │
    ▼
InstanceImportTask::executeTask()
    │
    ├── Detect format (CurseForge manifest, Modrinth mrpack, etc.)
    │
    ├── CurseForge: parse manifest.json → download mods → set up instance
    ├── Modrinth: parse modrinth.index.json → download mods → set up instance
    ├── ATLauncher: parse ATL config → download mods → set up instance
    ├── Technic: extract ZIP → set up instance
    └── Generic: extract ZIP → copy files → set up instance
```

### CurseForge Modpack Format

CurseForge modpacks contain a `manifest.json`:
```json
{
    "minecraft": {
        "version": "1.20.4",
        "modLoaders": [
            { "id": "forge-49.0.19", "primary": true }
        ]
    },
    "files": [
        { "projectID": 123456, "fileID": 789012, "required": true }
    ]
}
```

MeshMC parses this manifest, creates components for the game version and mod loader, then downloads each mod file by its CurseForge project/file IDs.

### Modrinth Modpack Format (`.mrpack`)

Modrinth packs use the `.mrpack` format (ZIP with `modrinth.index.json`):
```json
{
    "formatVersion": 1,
    "game": "minecraft",
    "versionId": "1.0.0",
    "dependencies": {
        "minecraft": "1.20.4",
        "fabric-loader": "0.15.6"
    },
    "files": [
        {
            "path": "mods/sodium-0.5.5.jar",
            "hashes": { "sha1": "...", "sha512": "..." },
            "downloads": ["https://cdn.modrinth.com/..."]
        }
    ]
}
```

### Blocked Mods Handling

Some mods on CurseForge restrict third-party downloads. `BlockedModsDialog` handles this case:

```cpp
class BlockedModsDialog : public QDialog {
    // Shows a list of mods that couldn't be auto-downloaded
    // Provides manual download links for the user
};
```

## Mod Enable/Disable Mechanism

MeshMC enables and disables mods by renaming files:

```cpp
bool Mod::enable(bool value);
```

- **Disable**: Rename `modname.jar` → `modname.jar.disabled`
- **Enable**: Rename `modname.jar.disabled` → `modname.jar`

This approach ensures disabled mods are not loaded by the game's mod loader while remaining in the directory for easy re-enabling.

## Mod Folder Page (`ui/pages/instance/ModFolderPage.h`)

`ModFolderPage` provides the UI for managing mods within an instance:

```cpp
class ModFolderPage : public QMainWindow, public BasePage {
    Q_OBJECT
};
```

Features:
- List view with columns: Active (checkbox), Name, Version, Date
- Add button — file dialog for selecting mod files
- Remove button — delete selected mods
- Enable/Disable button — toggle selection
- View folder button — open the mods directory in the file manager
- Mod details panel showing name, version, authors, description, homepage URL

## Shader Packs and Resource Packs

MeshMC provides similar management for other content types:

| Content Type | Directory | Page Class | Model |
|---|---|---|---|
| Mods | `.minecraft/mods/` | `ModFolderPage` | `ModFolderModel` |
| Resource Packs | `.minecraft/resourcepacks/` | `ResourcePackPage` | `ResourcePackFolderModel` |
| Texture Packs | `.minecraft/texturepacks/` | `TexturePackPage` | `TexturePackFolderModel` |
| Shader Packs | `.minecraft/shaderpacks/` | `ShaderPackPage` | `ModFolderModel` |

`ResourcePackPage`, `TexturePackPage`, and `ShaderPackPage` are thin wrappers around `ModFolderPage`:

```cpp
// ShaderPackPage.h
class ShaderPackPage : public ModFolderPage {
    // Specializes base path and file filters for shader packs
};
```

## World Management

While not strictly part of the mod system, world management follows a similar pattern:

### WorldList (`minecraft/WorldList.h`)

```cpp
class WorldList : public QAbstractListModel {
    Q_OBJECT
public:
    WorldList(const QString& dir);
    // Provides list of worlds with name, last played, game mode
};
```

### World (`minecraft/World.h`)

```cpp
class World {
public:
    World(const QFileInfo& file);
    QString name() const;
    // Reads level.dat for world metadata
};
```

The `WorldListPage` provides UI for browsing, adding, copying, and deleting worlds.
