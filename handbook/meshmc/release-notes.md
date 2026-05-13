# Release Notes

## 8.0.0 — Mod System Overhaul & Plugin Fast Path

### Mod installation

- **Persistent install index.** Every managed file in a mod-like folder
  now has a JSON sidecar under `.index/`, pinning it to its remote
  origin (platform, project ID, version ID, SHA-1, dependency flag,
  install timestamp). Implemented by the new `ModMetadataIndex` class.
- **Conflict / duplicate analysis on install.** The new
  `ModInstallConflictAnalyzer` classifies every planned download
  against the index and either drops it (already installed), turns it
  into an in-place replacement (same project, newer version), or flags
  cross-platform / cross-source clashes.
- **Smarter dependency resolution.** `DependencyResolver` now accepts
  the install index via `setInstalledIndex()` and pre-marks every
  project already on disk as resolved, so transitively required
  libraries are no longer re-fetched on every install.
- **Mod updates.** New `ModUpdateCheckTask` walks the index, queries
  each project's latest compatible version on Modrinth / CurseForge,
  and produces ready-to-go `DownloadItem`s with `replaceExisting=true`.
  Surfaced in the UI as the **Update** action on the mods page, backed
  by the new `ModUpdateDialog`.

### Plugin ABI 2

- **`MMCO_HOOK_UI_MAIN_READY` carries a payload.** The new
  `MMCOUiMainReadyPayload` struct exposes opaque handles to the main
  window, the news toolbar, the "More News..." action, and the news
  label button. Plugins no longer need to walk `qApp->allWidgets()` to
  find these widgets. NewsViewer was rewritten to use the fast path
  (with a fallback scan for forward-compatibility).
- **`ModPlatform::DownloadItem` grew provenance fields.**
  `platform` / `projectId` / `versionId` / `slug`, plus `replaceExisting`
  and `replacesFileName`. Used by the downloader to write sidecars and
  to atomically replace superseded files.
- **`MMCO_ABI_VERSION` bumped from 1 to 2.** Plugins built against ABI
  1 are rejected by `PluginLoader` and must be rebuilt against the new
  SDK header.

### File layout

```
<instance>/.minecraft/mods/
├── sodium-fabric-0.6.4.jar
├── lithium-fabric-0.12.3.jar
└── .index/
    ├── sodium-fabric-0.6.4.jar.json
    └── lithium-fabric-0.12.3.jar.json
```

The `.index/` directory is filtered out of the mod listing
(`ModFolderLoadTask`) and pruned automatically: sidecars whose target
file disappeared are dropped on the next index load.

### Mod folder refresh hooks

The mods page now eagerly refreshes the on-disk view in two extra
situations: when the page is re-opened (so a tab switch picks up changes
made while it was not visible) and on every `runningStateChanged()`
edge transition (so a freshly-stopped instance immediately reflects any
mods the user edited from inside the game). The `QFileSystemWatcher`
remains the primary signal; these belt-and-braces refreshes only run
`ModFolderModel::update()` once and are safe to call repeatedly.

### Updater rewrite - product feed only

The updater no longer talks to GitHub. The two-source dual check now
uses, in order of authority:

1. **`https://projecttick.org/product/meshmc/feed.xml`** — the product
   RSS feed in the `https://projecttick.org/ns/product-feed` namespace.
   This is the authoritative source. Asset selection is now driven by
   the structured `platform` / `arch` / `portable` / `kind` attributes
   on each `<projt:asset>`; the legacy substring match against
   `BUILD_ARTIFACT` is kept as a fallback when those attributes are
   missing.
2. **`https://ftp.projecttick.org/Project-Tick/latest.json`** — the
   polyrepo mirror's `products.meshmc.stable.version`. Used as a
   sanity check only; if it disagrees with the feed the discrepancy is
   logged and the feed wins.

`components.json`, the GitHub Releases API call, and the
`UPDATER_GITHUB_API_URL` build option are gone. New build options:

- `MeshMC_UPDATER_LATEST_JSON_URL` — mirror URL (empty disables the
  sanity check entirely).
- `MeshMC_BUILD_PLATFORM_ID`, `MeshMC_BUILD_ARCH`,
  `MeshMC_BUILD_PORTABLE`, `MeshMC_BUILD_KIND` — structured build
  identity for feed asset selection. `MeshMC_BUILD_ARTIFACT` remains as
  a substring-match fallback.

`UpdateAvailableStatus` gained two fields the new feed exposes:
`sha256` and `fileSize`, ready to be used by `UpdateController` for
checksum-verified downloads.

The legacy GoUpdate-era code (`updater/GoUpdate.{h,cpp}`,
`updater/DownloadTask.{h,cpp}`, the `DownloadTask` unit test and its
`testdata/` directory) is removed; only the standalone
`meshmc-updater` binary and the new `UpdateChecker` remain.

## Versioning Scheme

MeshMC follows a three-component version scheme:

```
MAJOR.MINOR.HOTFIX
```

Defined in the top-level `CMakeLists.txt`:

```cmake
set(MeshMC_VERSION_MAJOR    7)
set(MeshMC_VERSION_MINOR    0)
set(MeshMC_VERSION_HOTFIX   0)
set(MeshMC_VERSION_NAME "${MeshMC_VERSION_MAJOR}.${MeshMC_VERSION_MINOR}.${MeshMC_VERSION_HOTFIX}")
```

| Component | When Incremented |
|---|---|
| **MAJOR** | Breaking changes, major feature overhauls |
| **MINOR** | New features, significant improvements |
| **HOTFIX** | Bug fixes, security patches |

### Build Metadata

Additional version metadata is generated at build time:

```cmake
set(MeshMC_BUILD_PLATFORM "${CMAKE_SYSTEM_NAME}")   # Linux, Darwin, Windows
set(MeshMC_GIT_COMMIT ...)                            # Git commit hash
set(MeshMC_GIT_TAG ...)                               # Git tag if on a tag
```

The full version string displayed in the About dialog includes platform and git info.

## Update System

MeshMC uses a dual-source update checking system.

### UpdateChecker

```cpp
class UpdateChecker : public QObject
{
    Q_OBJECT
public:
    void checkForUpdate(QString updateUrl, bool notifyNoUpdate);

    bool hasNewUpdate() const;
    QString getLatestVersion() const;
    QString getDownloadUrl() const;
    QString getChangelog() const;

signals:
    void updateAvailable(QString version, QString url, QString changelog);
    void noUpdateAvailable();
    void updateCheckFailed();

private:
    void parseRSSFeed(const QByteArray& data);
    void parseGitHubRelease(const QJsonObject& release);

    QString m_currentVersion;
    QString m_latestVersion;
    QString m_downloadUrl;
    QString m_changelog;
    bool m_hasUpdate = false;
};
```

### Update Sources

#### RSS Feed

Primary update channel — an RSS/Atom feed listing available versions:

```
https://projecttick.org/feed/meshmc.xml
```

The feed contains:
- Version number
- Download URLs per platform
- Changelog summary

#### GitHub Releases

Fallback/alternative update source using the GitHub Releases API:

```
https://api.github.com/repos/Project-Tick/MeshMC/releases/latest
```

Returns:
- Tag name (version)
- Release body (changelog in Markdown)
- Asset download URLs

### Update Check Flow

```
Application startup (if AutoUpdate enabled)
    │
    └── UpdateChecker::checkForUpdate()
            │
            ├── Fetch RSS feed
            │   ├── Parse version from <item> entries
            │   ├── Compare with current version
            │   └── Extract download URL + changelog
            │
            ├── OR Fetch GitHub release
            │   ├── Parse tag_name for version
            │   ├── Compare with current version
            │   └── Extract asset URL + body
            │
            ├── If new version available:
            │   └── emit updateAvailable(version, url, changelog)
            │       └── MainWindow shows update notification
            │
            └── If no update:
                └── emit noUpdateAvailable()
```

### Update Settings

```cpp
m_settings->registerSetting("AutoUpdate", true);
m_settings->registerSetting("UpdateChannel", "stable");
```

| Setting | Values | Description |
|---|---|---|
| `AutoUpdate` | `true`/`false` | Check for updates on startup |
| `UpdateChannel` | `stable`/`beta` | Which release channel to follow |

### Update Dialog

When an update is available, `UpdateDialog` is shown:

- Displays current version vs. available version
- Shows changelog (rendered from Markdown via cmark)
- "Update Now" button → opens download URL in browser
- "Skip This Version" → suppresses notification for this version
- "Remind Me Later" → dismisses until next startup

### Sparkle (macOS)

On macOS, updates are handled by the Sparkle framework instead of the built-in `UpdateChecker`:

- Native macOS update UI
- Differential updates (only download changed parts)
- Code signature verification
- Appcast feed (XML similar to RSS)
- Background update installation

```cpp
#ifdef Q_OS_MACOS
    // Use Sparkle for updates instead of built-in checker
    SUUpdater* updater = [SUUpdater sharedUpdater];
    [updater setAutomaticallyChecksForUpdates:autoUpdate];
    [updater checkForUpdatesInBackground];
#endif
```

## Distribution

### Build Artifacts

| Platform | Artifact | Format |
|---|---|---|
| Linux | AppImage | `.AppImage` |
| Linux | Tarball | `.tar.gz` |
| Linux | Nix | Flake output |
| macOS | Disk Image | `.dmg` (app bundle) |
| Windows | Installer | `.exe` (NSIS) |
| Windows | Portable | `.zip` |

### Release Branches

| Branch | Purpose |
|---|---|
| `develop` | Active development |
| `release-7.x` | Current stable release line |
| Tagged releases | `v7.0.0`, `v7.0.1`, etc. |

Backports from `develop` to `release-*` branches are automated via GitHub Actions (see [Contributing](contributing.md#backporting)).

## Changelog Format

Release changelogs follow this structure:

```markdown
## MeshMC 7.0.0

### New Features
- Feature description

### Bug Fixes
- Fix description

### Internal Changes
- Change description

### Dependencies
- Updated Qt to 6.7.x
```

## Current Version

**MeshMC 7.0.0** — Initial release as MeshMC (fork of PrismLauncher/MultiMC).

Key features:
- C++23 codebase with Qt6
- Microsoft Account authentication via OAuth2
- Multi-platform support (Linux, macOS, Windows)
- Instance management with component system
- Mod management with CurseForge, Modrinth, ATLauncher, FTB, Technic integration
- Customizable themes and icon packs
- Managed Java downloads
- Automatic update checking
