# Section 27 — Icon List Enumeration (ABI 3+)

> **Header:** `PluginAPI.h` · **SDK:** `mmco_sdk.h` · **Implementation:** `PluginManager.cpp` · **Backend:** `Application::icons()` (`IconList`), `MMCIcon`
> **Available:** MMCO ABI 3 and later.

---

## Overview

The launcher's `IconList` is the `QAbstractListModel` that backs every
"choose an icon" picker in MeshMC's own UI — instance icons, the
launcher tray icon picker, the Filelink shortcut icon picker.  Plugins
that want to offer the same picker used to do this:

```cpp
auto* model = APPLICATION->icons().get();
for (int i = 0; i < model->rowCount(); ++i) {
    QModelIndex idx = model->index(i, 0);
    QString key  = model->data(idx, Qt::UserRole).toString();
    QString name = model->data(idx, Qt::DisplayRole).toString();
    QIcon  ico   = model->data(idx, Qt::DecorationRole).value<QIcon>();
    /* … */
}
```

That bound the plugin to `IconList`, `MMCIcon`, and Qt's model/view
machinery exported by the launcher binary.  S27 hands the same data
through a flat enumeration ABI.

## Functions

| Function pointer | Purpose |
|------------------|---------|
| `icon_list_count` | Number of icons the host knows about. |
| `icon_list_get_key` | Stable key for the icon at the given index. |
| `icon_list_get_name` | Human-readable display name. |
| `icon_list_get_file_path` | Absolute on-disk path (or `""` if the icon is built into a Qt resource). |
| `icon_list_save_png` | Materialise the icon as a PNG to `dest_path`. |

`icon_list_save_png` is the "give me a real file" escape hatch for
platforms that cannot embed a Qt-resource icon — Windows `.lnk` for
example demands a path on disk, which is exactly what Filelink uses
S27 for.

## Signatures

```c
int          (*icon_list_count)(void* mh);
const char*  (*icon_list_get_key)(void* mh, int index);
const char*  (*icon_list_get_name)(void* mh, int index);
const char*  (*icon_list_get_file_path)(void* mh, const char* icon_key);
int          (*icon_list_save_png)(void* mh, const char* icon_key,
                                   const char* dest_path);
```

## Return Values

| Call | Returns |
|------|---------|
| `icon_list_count` | Row count, or 0 if the icon list is unavailable. |
| `icon_list_get_key` / `_get_name` / `_get_file_path` | UTF-8 string with the standard lifetime (next API call) or `nullptr`. |
| `icon_list_save_png` | 0 on success, -1 if the icon could not be written to `dest_path`. |

## Example

```cpp
// Populate an icon picker tree widget.
const int total = ctx->icon_list_count(MMCO_MH);
for (int i = 0; i < total; ++i) {
    const char* key  = ctx->icon_list_get_key(MMCO_MH, i);
    const char* name = ctx->icon_list_get_name(MMCO_MH, i);

    QIcon ico;
    if (key) {
        const char* path = ctx->icon_list_get_file_path(MMCO_MH, key);
        if (path && *path)
            ico = QIcon(QString::fromUtf8(path));
        if (ico.isNull())
            ico = QIcon::fromTheme(QString::fromUtf8(key));
    }

    auto* item = new QTreeWidgetItem(tree);
    item->setText(0, name ? QString::fromUtf8(name)
                          : QString::fromUtf8(key ? key : ""));
    item->setIcon(0, ico);
    item->setData(0, Qt::UserRole, QString::fromUtf8(key ? key : ""));
}
```

## Thread Safety

GUI thread only.

## Implementation Notes

`icon_list_get_key` / `_get_name` go through the `IconList` model's
`data()` virtual using `Qt::UserRole` / `Qt::DisplayRole` —
byte-for-byte the same data the launcher's own picker sees.
`icon_list_get_file_path` queries `MMCIcon::getFilePath()` for the
named icon; built-in icons (which live as Qt resources) return an
empty string.  `icon_list_save_png` calls `IconList::saveIcon(key,
dest_path, "PNG")` directly.
