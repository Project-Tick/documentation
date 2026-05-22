# MMCO ABI 3 — Migration Guide

> Replace every `APPLICATION->…` and `Application::*` reach-in with the
> matching `MMCOContext` C ABI surface.  After migration your `.mmco`
> compiles and links **without** dragging the launcher binary onto its
> link line, and the same source tree builds the same way out-of-tree
> against an installed MeshMC SDK.

---

## Why

Before ABI 3 the SDK header (`mmco_sdk.h`) pulled in a stack of
launcher-private headers — `Application.h`, `BaseInstance.h`,
`InstanceList.h`, `MMCZip.h`, `icons/IconList.h`,
`minecraft/MinecraftInstance.h`, `ui/pages/BasePage.h`,
`settings/SettingsObject.h`, and so on.  Plugin source then reached
into the launcher through:

* `APPLICATION` — the `Application::instance()` static macro.
* `Application::*` Qt signals — `globalSettingsAboutToOpen`,
  `instanceSettingsPageCreated`.
* `BaseInstance::runningStatusChanged` — reached via the InstanceList.
* `MinecraftAccountPtr` / `AccountList::PointerRole` — for account
  data and skin / cape blobs.
* `MMCZip::compressDir` / `MMCZip::extractDir` — for backup zips and
  pack exports.
* `SettingsObject::registerOverride` — for per-instance settings.
* `SkinUpload` / `SkinDelete` / `CapeChange` / `SequentialTask` /
  `ProgressDialog` — for the Mojang skin / cape network tasks.

Every one of those references resolved through `meshmc.lib` on
Windows / `MeshMC_logic.a` on Linux + macOS, so the SDK CMakeLists
quietly added the launcher binary to every plugin's link line:

```cmake
# launcher/plugin/sdk/CMakeLists.txt — REMOVED in ABI 3
if(APPLE)
    target_link_options(MeshMC_sdk INTERFACE
        $<BUILD_INTERFACE:-Wl,-undefined,dynamic_lookup>)
elseif(WIN32 AND TARGET ${MeshMC_Name})
    target_link_libraries(MeshMC_sdk INTERFACE
        $<BUILD_INTERFACE:${MeshMC_Name}>)
endif()
```

ABI 3 closes the loop:

1. `mmco_sdk.h` no longer includes any launcher header — only Qt.
2. `MMCOContext` grows seven new sections (S21..S27) that cover every
   field plugins used to reach via `APPLICATION->…`.
3. The SDK CMakeLists target_link_libraries clause above is gone;
   `MeshMC_sdk` ships only Qt + optional-bare + Katabasis.
4. A grep guard (`scripts/check-plugin-independence.sh`) and a
   `lefthook` pre-commit hook reject any commit that re-introduces
   the back-doors.

The result: every in-tree `.mmco` builds standalone, and the same is
true for out-of-tree plugins using a stock `find_package(MeshMC_SDK)`.

## ABI Compatibility

* **Host built against ABI 3** still loads ABI 2 plugins.  PluginLoader
  range-accepts `[MMCO_ABI_VERSION_MIN .. MMCO_ABI_VERSION]`; the new
  context slots simply stay unused for older plugins.
* **Plugin built against ABI 3** will not load on an ABI 2 host — the
  new function pointers would point at freed memory.  Bump your
  `MMCO_DEFINE_MODULE` declaration to ABI 3 only after you finish the
  migration patterns below.

## Pattern Catalogue

Every pattern below is **mechanical**: there is no per-plugin design
decision to make.  Apply the new form, drop the old include, run
`scripts/check-plugin-independence.sh --source-only`, commit.

### 1. `APPLICATION->settings()` (read)

```cpp
// OLD
auto s = APPLICATION->settings();
bool v = s->contains(K) && s->get(K).toBool();

// NEW — S16 (read) is unchanged; gate the read on S21's "contains"
if (ctx->app_setting_contains(MMCO_MH, K)) {
    const char* raw = ctx->app_setting_get(MMCO_MH, K);
    bool v = raw && QString::fromUtf8(raw)
                         .trimmed().toLower() == QLatin1String("1");
}
```

### 2. `APPLICATION->settings()` (register + write) — *S21*

```cpp
// OLD
auto s = APPLICATION->settings();
if (!s->contains(K)) s->registerSetting(K, false);
s->set(K, value);

// NEW
if (!ctx->app_setting_contains(MMCO_MH, K))
    ctx->app_setting_register(MMCO_MH, K, "0");   // default
ctx->app_setting_set(MMCO_MH, K, value ? "1" : "0");
```

Values are UTF-8 strings; the plugin owns the bool ⇄ string
conversion.  See **S21** for the full contract.

### 3. `Application::globalSettingsAboutToOpen` signal

```cpp
// OLD
QObject::connect(APPLICATION, &Application::globalSettingsAboutToOpen,
                 g_guard, []{ injectCheckboxes(); });

// NEW — hook handler runs on the GUI thread
static int on_global_settings_about_to_open(void*, uint32_t, void*, void*) {
    QTimer::singleShot(0, qApp, injectCheckboxes);
    return 0;
}
ctx->hook_register(MMCO_MH,
                   MMCO_HOOK_GLOBAL_SETTINGS_ABOUT_TO_OPEN,
                   on_global_settings_about_to_open, nullptr);
```

### 4. `Application::instanceSettingsPageCreated` signal

```cpp
// OLD
QObject::connect(APPLICATION, &Application::instanceSettingsPageCreated,
                 g_guard, [](InstanceSettingsPage* page, BaseInstance* i){
                     wireUp(page, i);
                 });

// NEW — hook payload carries opaque page + instance handles
static int on_created(void*, uint32_t, void* payload, void*) {
    auto* ev = static_cast<MMCOInstanceSettingsPageEvent*>(payload);
    wireUp(static_cast<QWidget*>(ev->page_handle), ev->instance_id);
    return 0;
}
```

The page is a `QWidget*` — `qobject_cast<QWidget*>` is allowed,
`qobject_cast<InstanceSettingsPage*>` is not.  See **hook 0x0605**.

### 5. `InstanceSettingsPage` `settingsLoaded` / `settingsAboutToApply` signals

```cpp
// OLD
QObject::connect(page, &InstanceSettingsPage::settingsLoaded,  page, …);
QObject::connect(page, &InstanceSettingsPage::settingsAboutToApply, page, …);

// NEW
ctx->hook_register(MMCO_MH, MMCO_HOOK_INSTANCE_SETTINGS_PAGE_LOADED,   …);
ctx->hook_register(MMCO_MH, MMCO_HOOK_INSTANCE_SETTINGS_PAGE_APPLYING, …);
```

Both hooks deliver the same `MMCOInstanceSettingsPageEvent` payload as
`PAGE_CREATED`, so plugins typically maintain a
`QHash<QWidget*, WidgetBag*>` keyed on `page_handle` and updated from
all three lifecycle edges.  See **hooks 0x0606 / 0x0607**.

### 6. `APPLICATION->instances()` + `BaseInstance::runningStatusChanged`

```cpp
// OLD
auto inst = APPLICATION->instances()->getInstanceById(id);
QObject::connect(inst.get(), &BaseInstance::runningStatusChanged,
                 g_guard, [](bool running){ … });

// NEW — S23
static void on_running(void*, const char* id, int running) { … }
ctx->instance_running_register(MMCO_MH, id, &on_running, nullptr);
```

`mmco_unload` does not need to call `*_unregister`; PluginManager
sweeps every registration when the module unloads.

### 7. `APPLICATION->instances()` walk

```cpp
// OLD
auto instList = APPLICATION->instances();
for (int i = 0; i < instList->count(); i++) {
    auto inst = instList->at(i);
    QString id   = inst->id();
    QString name = inst->name();
}

// NEW — S3 already exposes the enumeration shape
const int total = ctx->instance_count(MMCO_MH);
for (int i = 0; i < total; ++i) {
    const char* idC = ctx->instance_get_id(MMCO_MH, i);
    if (!idC) continue;
    const char* nameC =
        ctx->instance_get_name(MMCO_MH, idC);
}
```

### 8. Per-instance settings — *S24*

```cpp
// OLD
auto s = inst->settings();
if (!s->contains(K)) s->registerSetting(K, false);
auto override = s->registerOverride(app->settings()->getSetting(K), gate);
s->set(K, value);

// NEW
ctx->instance_setting_register(MMCO_MH, instance_id, K, "0");
ctx->instance_setting_register_override(MMCO_MH, instance_id, K, gate_key);
ctx->instance_setting_set(MMCO_MH, instance_id, K, value ? "1" : "0");
```

`register_override` is the most subtle call — see **S24** for the
gate semantics.

### 9. `APPLICATION->getThemedIcon()` / `APPLICATION->icons()->getIcon()`

```cpp
// OLD
QIcon icon = APPLICATION->getThemedIcon("backup");

// NEW — S22 returns an icon-name STRING the rest of the UI APIs accept
const char* name = ctx->ui_themed_icon(MMCO_MH, "backup");
ctx->ui_button_create(MMCO_MH, parent, "Backup", name, on_click, nullptr);

// NEW — when you genuinely need a QIcon (BasePage::icon override etc):
QIcon icon = QIcon::fromTheme(QString::fromUtf8(
    ctx->ui_themed_icon(MMCO_MH, "backup")));
```

### 10. `APPLICATION->icons()` model walk — *S27*

```cpp
// OLD
auto* model = APPLICATION->icons().get();
for (int i = 0; i < model->rowCount(); i++) {
    QString key  = model->data(model->index(i, 0), Qt::UserRole).toString();
    QString name = model->data(model->index(i, 0), Qt::DisplayRole).toString();
}

// NEW
const int total = ctx->icon_list_count(MMCO_MH);
for (int i = 0; i < total; ++i) {
    const char* key  = ctx->icon_list_get_key(MMCO_MH, i);
    const char* name = ctx->icon_list_get_name(MMCO_MH, i);
}
```

### 11. `MMCZip::compressDir` / `extractDir`

```cpp
// OLD
MMCZip::compressDir(zipPath, dirPath, skipPredicate);
MMCZip::extractDir(zipPath, targetDir);

// NEW — S10 (already in ABI 2). The skip-predicate has no C ABI
// equivalent — pre-filter the tree into a staging dir if you need it.
ctx->zip_compress_dir(MMCO_MH, zipPath.toUtf8(), dirPath.toUtf8());
ctx->zip_extract(MMCO_MH, zipPath.toUtf8(), targetDir.toUtf8());
```

BackupSystem stages the instance root (sans `.backups/`) into a temp
dir before compressing.  PackPortal stages its own override tree per
format adapter.

### 12. `MinecraftAccountPtr` + skin / cape — *S25 + S26*

```cpp
// OLD
MinecraftAccountPtr a = idx.data(AccountList::PointerRole)
                           .value<MinecraftAccountPtr>();
if (!a->isMSA()) return;
QByteArray skin = a->accountData()->minecraftProfile.skin.data;

// NEW
const char* id = ctx->account_get_id_by_index(MMCO_MH, row);
if (!ctx->account_is_msa_by_id(MMCO_MH, id)) return;
const void* ptr = nullptr;
int64_t len = ctx->account_get_skin_blob(MMCO_MH, id, &ptr);
QByteArray skin = QByteArray::fromRawData(
    static_cast<const char*>(ptr), int(len));
```

The Mojang network tasks (`SkinUpload`, `SkinDelete`, `CapeChange`)
live behind **S26** as synchronous helpers; each one pumps its own
`ProgressDialog` parented to `QApplication::activeWindow()`.

### 13. `BasePage` subclassing

Stays the way it was — but now `BasePage` is **inlined into
`mmco_sdk.h`** (it has always been a header-only interface; ABI 3
just copies the declaration verbatim into the SDK header so plugins
do not need `ui/pages/BasePage.h`).

`BasePage::icon()` overrides must use `QIcon::fromTheme` (with S22 as
the input source) instead of `APPLICATION->icons()->getIcon()`.

### 14. `Application.h` / `BaseInstance.h` / etc. includes

Drop them.  `mmco_sdk.h` no longer transitively pulls them and the
grep guard rejects new occurrences.

## Verification

Run, from the meshmc repo root:

```bash
scripts/check-plugin-independence.sh --source-only   # pre-commit grep guard
scripts/check-plugin-independence.sh build/          # post-build link-edge guard
```

A clean run reports:

```
check-plugin-independence.sh: plugin independence holds — N .mmco target(s) clean.
```

A failure prints the offending file + line + the forbidden token.

## Updating an Existing Plugin

1. Bump `MMCO_DEFINE_MODULE`'s ABI version implicitly by including the
   ABI 3 SDK header.  (The macro reads `MMCO_ABI_VERSION` at compile
   time — recompiling against the new SDK is all that is required.)
2. Apply the patterns above mechanically.  Each in-tree plugin has
   already been ported; treat them as worked examples:
   * **BackupSystem** — S21 settings, S10 zip with staging.
   * **DiscordRPC** — S23 running-state signal bridge.
   * **NewsViewer / DesktopNotifier** — already pure C ABI in ABI 2.
   * **NVIDIAPrime / SystemTray / GitVersioning / SkinManager** —
     S21 settings + `GLOBAL_SETTINGS_ABOUT_TO_OPEN` hook.
   * **LinuxPerf** — S24 per-instance settings + all three
     instance-settings-page lifecycle hooks.
   * **Filelink** — S27 icon list + S3 instance enumeration.
   * **PackPortal** — S3 enumeration + component lookups + S10 zip
     with staging.
   * **SkinManager** — S25 / S26 in full.
3. Remove the now-dead `Application.h` / `BaseInstance.h` / … includes.
4. Run the script.  Push.
