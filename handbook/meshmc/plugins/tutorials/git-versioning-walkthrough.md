# GitVersioning — A Production Plugin Case Study

> Track every meaningful change to an instance as a Git commit, browse the
> history per-instance, restore any past state.

This walkthrough analyses the **GitVersioning** plugin shipped in-tree at
`plugins/GitVersioning/`. The plugin is small (~700 SLOC) but a good
illustration of three patterns the API supports:

- **External-tool delegation** — instead of statically linking libgit2,
  the plugin spawns the system `git` binary through `QProcess`. The pattern
  is reusable for any plugin that needs to talk to a CLI tool.
- **Per-instance settings page** via `MMCO_HOOK_UI_INSTANCE_PAGES`.
- **PRE_LAUNCH auto-actions** via `MMCO_HOOK_INSTANCE_PRE_LAUNCH`, with a
  global checkbox that the user controls from the MeshMC settings page.

## Table of Contents

1. [Why Git?](#why-git)
2. [Architecture](#architecture)
3. [Repository Layout](#repository-layout)
4. [Components](#components)
5. [Hook Wiring](#hook-wiring)
6. [Settings Page Injection](#settings-page-injection)
7. [Building and Testing](#building-and-testing)
8. [Extending the Plugin](#extending-the-plugin)

---

## Why Git?

Minecraft instances accumulate change over time: mod updates, config tweaks,
shader pack swaps, world saves. The launcher's existing **BackupSystem**
plugin solves *whole-state rollback* — make a zip, restore the zip — but
gives no history view, no diffs, no per-file timeline. Git is a textbook
solution to that problem: every file is content-addressed and the on-disk
overhead is dominated by what actually changed.

We deliberately did **not** link libgit2:

- libgit2 adds ~2 MiB to every shipped `.mmco`.
- The plugin only needs ten or so plumbing commands (`init`, `add`, `commit`,
  `log`, `checkout`, `reset`, `tag`, `rev-parse`, `status`, `show`). All
  trivially spawnable.
- Distributions and Windows installer bundles already ship `git`. Where it's
  missing, the plugin still loads — it just disables itself with a friendly
  warning in the settings page.

## Architecture

```
  GitVersioningPlugin.cpp        ← MMCO entry, hooks, settings UI injection
        │
        ├── GitRepo.{h,cpp}      ← QProcess wrapper around `git`
        │     • init / commit / log / restore / tag / dropHead
        │     • status() & fillCommitStats()
        │     • runs git with GIT_CONFIG_GLOBAL=/dev/null for isolation
        │
        └── GitVersioningPage.{h,cpp}  ← per-instance BasePage
              • tree of commits, with severity / size columns
              • snapshot, restore, tag, drop-head buttons
              • status header (HEAD short-sha, dirty flag)
```

Each instance gets its own bare repository at `<instance>/.history/`. We
treat `<instance>` itself as the work-tree (`git --git-dir=.history
--work-tree=<instance>`), so no files inside the user's playable
`.minecraft` need to be moved.

## Repository Layout

```
<instance>/
├── .minecraft/        ← real game directory
├── .backups/          ← BackupSystem's zips, .gitignore'd by us
├── .history/          ← our bare repository (HEAD, refs/, objects/, …)
└── .gitignore         ← we write this on init; never clobber user edits
```

The auto-generated `.gitignore` deliberately excludes:

| Pattern                   | Reason                                             |
|---------------------------|----------------------------------------------------|
| `.backups/`               | BackupSystem owns that directory                   |
| `logs/` `crash-reports/`  | Per-launch volatile noise                          |
| `assets/` `libraries/`    | Big, regenerated from Mojang on launch             |
| `saves/*/region/`         | Single huge binary files; use BackupSystem instead |
| `usercache.json`          | Volatile per-launch login cache                    |

If the user wants any of those tracked, they edit `.gitignore` and the
plugin leaves their changes alone (it only writes the file if absent).

## Components

### `GitRepo` — wraps `git`

```cpp
class GitRepo {
public:
    GitRepo(const QString& instanceId, const QString& instanceRoot);

    static bool gitAvailable();
    static QString gitVersion();

    bool isInitialized() const;
    bool initialize(QString* errorMsg = nullptr);

    GitRepoStatus status() const;
    QString commit(const QString& message, bool isPreLaunch = false,
                   QString* errorMsg = nullptr);
    QList<GitCommit> log(int limit = 200) const;
    void fillCommitStats(GitCommit& c) const;
    bool restore(const QString& sha, QString* errorMsg = nullptr);
    bool tag(const QString& name, const QString& sha = {},
             QString* errorMsg = nullptr);
    bool dropHead(QString* errorMsg = nullptr);

private:
    GitResult runGit(const QStringList& args, int timeoutMs = 30000) const;
    void writeGitIgnore() const;
    void writeRepoConfig() const;
};
```

Key implementation points:

1. **Process isolation** — every `git` invocation is run with
   `GIT_CONFIG_NOSYSTEM=1`, `GIT_CONFIG_GLOBAL=/dev/null`, and `HOME` set
   to the instance root. A hostile or just-noisy global hook can never
   intercept our commands.

2. **Author identity is pinned locally** — the plugin writes
   `user.name=MeshMC GitVersioning` and `user.email=git-versioning@meshmc.local`
   into the per-instance config, so the user doesn't need a global identity
   set up for snapshots to work.

3. **`commit()` is idempotent** — it stages `--all`, calls `commit`, and
   treats `nothing to commit` as a non-error (returns an empty sha).

4. **`restore(sha)` always self-snapshots first** — before doing
   `git checkout <sha> -- .`, it commits any pending changes with the
   message `auto-snapshot before restore`. This makes restores reversible.

### `GitVersioningPage` — per-instance UI

A `BasePage` subclass that shows the commit log as a `QTreeWidget` with
columns (When, Commit, Subject, Files, +, –). Pre-launch commits are
marked with a `⚡` prefix so the user can tell them apart from manual
snapshots.

Four toolbar buttons drive the page:

- **Snapshot now** — prompts for a message, calls `commit()`.
- **Restore selected** — confirms, then calls `restore(fullSha)`.
- **Tag…** — prompts for a tag name, calls `tag(name, fullSha)`.
- **Drop last commit** — confirms, then `git reset --hard HEAD~1`.

`fillCommitStats()` populates the +/– / files columns lazily for every
visible row by running `git show --shortstat`. For a 200-commit history
that's 200 short git invocations; on a modern SSD this completes well
under 200 ms.

## Hook Wiring

```cpp
ctx->hook_register(MMCO_HOOK_APP_INITIALIZED,      on_app_initialized);
ctx->hook_register(MMCO_HOOK_INSTANCE_PRE_LAUNCH,  on_pre_launch);
ctx->hook_register(MMCO_HOOK_UI_INSTANCE_PAGES,    on_instance_pages);
```

The PRE_LAUNCH callback respects the global setting
`plugin.git_versioning.AutoSnapshotBeforeLaunch` — when off, the hook is a
no-op. When on, it:

1. Constructs a `GitRepo` for the firing instance.
2. Calls `initialize()` if the repo does not yet exist (cheap; ~50 ms).
3. Calls `commit("Pre-launch snapshot — <ISO timestamp>", isPreLaunch=true)`.
4. Emits a single launcher log line with the resulting short sha (or the
   error, if any).

The `isPreLaunch=true` flag adds a `MeshMC-Trigger: pre-launch` Git
trailer to the commit message, which the UI page picks up via
`git log --format=…%(trailers:key=MeshMC-Trigger,valueonly=true)`.

## Settings Page Injection

We follow the same pattern BackupSystem uses for putting a checkbox into
the existing MeshMC settings page:

```cpp
QObject::connect(APPLICATION, &Application::globalSettingsAboutToOpen,
                 g_guard, []() {
    g_checkbox = nullptr;  // page is rebuilt every time settings opens
    QTimer::singleShot(0, qApp, injectCheckboxIntoMeshMCPage);
});
```

`injectCheckboxIntoMeshMCPage()` walks `qApp->allWidgets()` for the
`MeshMCPage` named widget, finds its `verticalLayout_9`, and inserts a
new `QGroupBox` containing our checkbox before the layout's terminating
spacer.

If `git` is missing, the checkbox is disabled and a red caption explains
why — see the `g_gitAvailable` check.

## Building and Testing

`plugins/GitVersioning/CMakeLists.txt` builds the plugin as a
`MODULE` library with the `.mmco` suffix, links against `MeshMC::SDK`
and `MeshMC_logic`, and stages the output under
`${MESHMC_PLUGIN_STAGING_DIR}` so the launcher picks it up at runtime.

To smoke-test:

```bash
cmake --build build --target GitVersioning -j
# the resulting GitVersioning.mmco is at build/mmcmodules/GitVersioning.mmco
./build/launcher/meshmc
# Settings → MeshMC → "Auto-snapshot instance state before every launch"
# Pick an instance, hit Launch, then look at <instance>/.history.
```

## Extending the Plugin

Easy follow-on work:

- **Diff viewer**: add a side panel that shows `git diff sha~..sha` for
  the selected commit.
- **Cherry-pick from another instance**: there's no machine-wide remote;
  add `git remote add otherinstance <path/.history>` + `git cherry-pick`.
- **History pruning**: expose `git gc --aggressive --prune=now` for users
  whose instance has accumulated a lot of churn.
- **libgit2 backend**: factor the `GitRepo` interface so libgit2 can be
  swapped in for an out-of-tree fork that wants tighter integration.
