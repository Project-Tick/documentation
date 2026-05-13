# SkinManager Walkthrough — Replacing the Stock "Upload Skin" Dialog

> **Reference plugin location:** `meshmc/plugins/SkinManager/`
> **APIs used:** S1 (Logging), S2 (Hooks — implicit, via `MMCO_LOG`), S12 (UI dialogs — via Qt directly), S18 (Plugin icon set — implicit)
> **Hooks used:** *None* — the plugin attaches at the Qt-signal layer instead.
> **Required launcher symbols:** `Application::globalSettingsAboutToOpen`, `AccountListPage`'s widget tree, `MinecraftAccount`, `SkinUpload` / `SkinDelete` / `CapeChange` task classes, custom `SkinManagerDialog` UI.
> **Difficulty:** Advanced

---

## What you will learn

The `SkinManager` reference plugin is the first MMCO plugin to ship a full
**replacement** for a launcher-built dialog rather than a parallel
companion. Reading through it teaches:

* How to **intercept a launcher QAction's `triggered()` signal** and
  reroute it to a plugin-owned widget — without any explicit injection
  hook on the launcher side.
* How to **survive Qt widget reconstruction**: the global settings
  dialog rebuilds its pages every time it opens, so any action you
  hold a pointer to becomes a dangling reference between sessions. The
  plugin re-discovers the action on every open via
  `Application::globalSettingsAboutToOpen` plus a deferred widget
  walk.
* How to **beat a launcher widget's auto-disable logic** when the
  launcher policy disagrees with what the plugin needs (the stock
  `actionUploadSkin` is greyed out for unrefreshed accounts; the
  plugin handles that case itself and so wants the action permanently
  enabled).
* How to build a **freestanding `QOpenGLWidget`** inside a plugin — VBO
  + VAO + shader pipeline + texture upload — using the launcher's
  bundled shader resource (`:/shaders/...`).
* The **rotate / pad / mirror dance** required to ship Mojang-style
  64×32 cape textures through the same single-texture-bind code path
  as the 64×64 skin.

If you have not yet shipped a plugin that touches a real launcher
widget, read the [SystemTray walkthrough](system-tray-walkthrough.md)
first — it covers the simpler "add new UI" pattern.

---

## High-level architecture

```text
                 ┌──────────────────────────────────────────────┐
                 │ Application::globalSettingsAboutToOpen       │
                 │ (Qt signal, fires before the dialog is built)│
                 └────────────────────┬─────────────────────────┘
                                      │
                              scheduleRewire(retries=5)
                                      │
                                      ▼
                 ┌──────────────────────────────────────────────┐
                 │ Wait for AccountListPage to appear in the    │
                 │ widget tree (QTimer::singleShot retries)     │
                 └────────────────────┬─────────────────────────┘
                                      │
                                      ▼
                 ┌──────────────────────────────────────────────┐
                 │ rewireUploadSkinAction()                     │
                 │   • findChild<QAction*>("actionUploadSkin")  │
                 │   • action->disconnect()                     │
                 │   • connect → openSkinManagerForSelection()  │
                 │   • install a 30 ms force-enable timer       │
                 └────────────────────┬─────────────────────────┘
                                      │
                                      ▼  (user clicks Upload Skin)
                 ┌──────────────────────────────────────────────┐
                 │ openSkinManagerForSelection()                │
                 │   • look up listView->selection              │
                 │   • read MinecraftAccountPtr from PointerRole│
                 │   • bail out if not MSA / not selected       │
                 │   • exec() SkinManagerDialog                 │
                 └────────────────────┬─────────────────────────┘
                                      │
                                      ▼
                 ┌──────────────────────────────────────────────┐
                 │ SkinManagerDialog                            │
                 │   ├─ SkinViewerWidget (QOpenGLWidget)        │
                 │   │   ├─ SkinModel (VBO/VAO biped + cape)    │
                 │   │   └─ launcher shaders (:/shaders/…)      │
                 │   ├─ Cape combo (PointerRole + icon preview) │
                 │   └─ OK → SequentialTask of                  │
                 │           SkinUpload + CapeChange            │
                 └──────────────────────────────────────────────┘
```

The plugin doesn't register **any** MMCO hooks. The whole integration
runs through:

1. A direct `QObject::connect` against
   `Application::globalSettingsAboutToOpen` (a regular Qt signal the
   launcher already emits — no MMCO surface needed).
2. Run-time widget-tree introspection with `qApp->allWidgets()` and
   `findChild<>()` to locate the launcher's existing
   `actionUploadSkin`.
3. A `QPointer`-guarded re-discovery loop so the plugin survives the
   page being torn down and rebuilt between settings-dialog opens.

This pattern (which `NVIDIAPrime` and `LinuxPerf` also use) is the
go-to recipe for plugins that need to **replace** existing launcher
behaviour: the launcher does not need to know the plugin exists, and
the plugin does not need a dedicated hook ID.

---

## Step 1 — Hook the settings-dialog open

```cpp
extern "C" int mmco_init(MMCOContext* ctx)
{
    g_ctx = ctx;
    g_guard = new QObject();

    /* Re-hook every time the settings dialog opens — the page is
     * destroyed and rebuilt each open, so the action handle is
     * fresh. */
    QObject::connect(APPLICATION, &Application::globalSettingsAboutToOpen,
                     g_guard, []() { scheduleRewire(); });

    /* Cover the rare case where the plugin loads *after* the settings
     * dialog is already on screen. */
    scheduleRewire();
    return 0;
}
```

Key choices, in order of importance:

* **`g_guard` owns every connection.** All `QObject::connect` calls
  pass `g_guard` as the context object so that — if the plugin ever
  needed to disconnect cleanly — a single `delete g_guard` would tear
  down every lambda. (The plugin does **not** delete `g_guard` in
  `mmco_unload()`; see [Step 5](#step-5--shutdown-hazards).)
* **The slot calls `scheduleRewire()`, not `rewireUploadSkinAction()`
  directly.** `globalSettingsAboutToOpen` fires *before* the page
  widget exists, so the rewire must run on the next event-loop turn
  (or several turns later for the very first open, which is slow).

`scheduleRewire()` is a tiny retry loop:

```cpp
static void scheduleRewire(int retries = 5)
{
    QTimer::singleShot(0, qApp, [retries]() {
        if (findAccountListPage()) {
            rewireUploadSkinAction();
            return;
        }
        if (retries <= 0) return;
        QTimer::singleShot(50, qApp,
                           [retries]() { scheduleRewire(retries - 1); });
    });
}
```

Five tries at 50 ms each covers cold-cache settings-dialog
construction on a slow box; production telemetry has never needed all
five.

---

## Step 2 — Find and re-wire the action

`findAccountListPage()` walks `qApp->allWidgets()` matching
`objectName() == "AccountListPage"` — the value Qt Designer's
top-level `QMainWindow` node sets in the launcher's
`AccountListPage.ui`.

Once it returns a non-null widget:

```cpp
auto* action = page->findChild<QAction*>(QStringLiteral("actionUploadSkin"));
QPointer<QWidget> pageGuard = page;
action->disconnect();
QObject::connect(action, &QAction::triggered, g_guard, [pageGuard]() {
    if (pageGuard)
        openSkinManagerForSelection(pageGuard);
});
```

Two non-obvious points:

* **`action->disconnect()` with no argument severs *every* slot**,
  including the .ui file's auto-wired
  `on_actionUploadSkin_triggered()`. This is what makes the plugin a
  true replacement instead of a parallel handler — clicking the
  toolbar button now runs **only** the plugin's dialog.
* **Capture `page` via `QPointer`, not `action`.** Qt deletes the
  action together with the page when the settings dialog closes;
  capturing the page lets the plugin re-resolve the `listView` on
  each click, which is the safest path through the rebuild cycle.

---

## Step 3 — Beat the launcher's auto-disable

The launcher's `AccountListPage::updateButtonStates()` disables
`actionUploadSkin` whenever the selected account is unrefreshed, on
the assumption that the stock `SkinUploadDialog` cannot write to it.
Our replacement *does* handle that case (it shows a friendly
message-box and bails) so we want the action permanently enabled.

A single `action->setEnabled(true)` is not enough: any
`selectionChanged()` / `accountActivityChanged()` signal triggers
`updateButtonStates()` again, which flips the action back to disabled
before the next paint. Worse, the action lives inside a launcher
`WideBar` whose private `ActionButton` (a `QToolButton` subclass)
mirrors `action->isEnabled()` into its own `setEnabled()` on every
`QAction::changed` — so even if the action is enabled, the button
might still be greyed out.

The plugin fights back on three layers:

1. **A `QAction::changed` slot** that calls `setEnabled(true)`
   whenever the action notices it just got disabled.
2. **A 30 ms polling timer** that re-enables both the action *and*
   every `QToolButton` in the page whose `text()` matches the
   action's. Matching by text works because the WideBar's
   `ActionButton::actionChanged()` mirrors the action text into the
   button text, so the button bound to our action has the same
   `text()`.
3. **An immediate `QTimer::singleShot(0)` first tick** so the user
   never sees a greyed button on the first paint.

The timer is parented to `g_guard` (long-lived) but tied to the page
via `QPointer<QWidget>`; once the page is destroyed, the next tick
sees `pageGuard.isNull()` and calls `keepEnabled->deleteLater()`.

> If you find yourself reaching for this pattern, you are almost
> certainly fighting launcher logic that should grow a proper hook
> instead. The `actionUploadSkin` case is justified because the
> action's disabled state is a UI policy bound to the *built-in*
> dialog's pre-conditions — once the plugin replaces the dialog, the
> policy no longer applies. File an issue against MeshMC if you hit a
> similar mismatch elsewhere.

---

## Step 4 — Open the dialog

`openSkinManagerForSelection()` is plain Qt code; the only
plugin-relevant bits are:

* **Read `MinecraftAccount` through `AccountList::PointerRole`**, not
  through an MMCO API. The plugin links against `MeshMC_logic` (see
  `CMakeLists.txt`), so it can include the launcher's auth headers
  directly. Plugins that want to stay pure-SDK should instead use
  Section 7 (Account Management).
* **Three early-return paths** (`no selection`, `no account pointer`,
  `not MSA`) cover the user errors the stock disable rules used to
  cover. Each one shows a `QMessageBox`; nothing leaks into the log.
* **`SkinManagerDialog dlg(account, accountListPage); dlg.exec();`**.
  The dialog is parented to the page so it inherits focus and
  modality state correctly, and is allocated on the stack so cleanup
  is automatic when `exec()` returns.

Inside the dialog, the heavy work is split across three files:

| File | Responsibility |
|---|---|
| `SkinManagerDialog.cpp` | UI plumbing: load account state, browse / drop / reset, fire `SequentialTask` of `SkinUpload + CapeChange` on OK. |
| `SkinViewerWidget.cpp` | `QOpenGLWidget` rendering the biped + cape with the launcher's bundled shaders (`:/shaders/vshader_skin_model.glsl`, `:/shaders/fshader.glsl`). |
| `SkinModel.cpp` | VBO/VAO geometry: 12 cuboids for the biped (base + overlay) plus a pre-rotated cape plane. |

The viewer pipeline matches Prism Launcher's `SkinOpenGLWindow` and
the rendering quirks (Reverse-Z perspective, cape pad-then-mirror,
disabled `GL_CULL_FACE`) are explained in detail at the top of
`SkinViewerWidget.cpp`.

---

## Step 5 — Shutdown hazards

```cpp
MMCO_EXPORT void mmco_unload()
{
    if (g_ctx)
        MMCO_LOG(g_ctx, "SkinManager unloading.");

    /* g_guard intentionally not deleted — same rationale as
     * NVIDIAPrime: tearing down a QObject mid-Application-shutdown
     * can trip Qt's signal-slot bookkeeping. The OS reclaims memory
     * at process exit. */
    g_guard = nullptr;
    g_ctx   = nullptr;
}
```

This is the same shutdown pattern `NVIDIAPrime` and `LinuxPerf` use.
At process exit:

* Qt has already begun tearing down its global object tree.
* Deleting `g_guard` would re-enter Qt's signal disconnection code
  and can race against the application destructor.
* The OS reclaims the process's memory unconditionally, so the leak
  is bounded to one `QObject` per plugin instance.

If you need to free resources sooner (e.g. on a manual plugin unload
in development), set up a separate cleanup path that runs while the
event loop is still alive — but do **not** put it in `mmco_unload()`.

---

## How the cape ended up *almost* not rendering

A historical note worth recording because the next plugin to embed a
`QOpenGLWidget` will hit one of the same traps:

| Symptom | Root cause | Fix |
|---|---|---|
| Top of head and bottom of feet invisible | `glCullFace(GL_BACK)` was enabled, but `SkinModel`'s hand-written TOP / BOTTOM quads have CW winding from outside the cuboid. | Disable culling entirely — Prism's `SkinOpenGLWindow` does the same. |
| Whole model "looks transparent" / z-fights | `vshader_skin_model.glsl` un-flips Reverse-Z back to standard NDC (`gl_Position.z = w - z`). Feeding it a plain `QMatrix4x4::perspective()` inverts the depth ordering. | Build a Reverse-Z perspective matrix in `paintGL()` exactly the way `SkinOpenGLWindow::resizeGL` does. |
| Cape draws as a transparent rectangle | The cape's 64×32 PNG was being padded into a 64×64 sheet in the wrong half; combined with the in-shader `(1 - v)` UV flip, the cape UV band `[47/64, 1.0]` sampled the empty padding rows. | Pad into the **top** half *and* call `QImage::mirrored()` — the same dance the skin pipeline uses. |

All three are documented in comments at the top of
`SkinViewerWidget.cpp` so future readers don't have to rediscover
them.

---

## Cross-references

* [Hello World tutorial](hello-world.md) for the basic plugin
  lifecycle (`MMCO_DEFINE_MODULE`, `mmco_init`, `mmco_unload`).
* [SystemTray walkthrough](system-tray-walkthrough.md) for the
  simpler "add new UI, don't replace existing UI" pattern.
* [Authentication hooks](../hooks-reference/auth-hooks.md) — adjacent
  to skin management, since most third-party auth providers also
  bring their own skin/cape texture servers via `user_properties`.
* [Section 7 — Account Management](../api-account-management.md) for
  the pure-SDK alternative to linking against `MeshMC_logic`.
