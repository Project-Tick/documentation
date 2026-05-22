# Section 26 — Synchronous Task Helpers (ABI 3+)

> **Header:** `PluginAPI.h` · **SDK:** `mmco_sdk.h` · **Implementation:** `PluginManager.cpp` · **Backend:** `SkinUpload`, `SkinDelete`, `CapeChange`, `ProgressDialog::execWithTask`
> **Available:** MMCO ABI 3 and later.

---

## Overview

SkinManager used to drive Mojang skin / cape operations through a
`SequentialTask` wrapped in `ProgressDialog::execWithTask`:

```cpp
SequentialTask seq;
seq.addTask(shared_qobject_ptr<SkinUpload>(
    new SkinUpload(this, account->accessToken(), bytes, model)));
ProgressDialog prog(this);
if (prog.execWithTask(&seq) != QDialog::Accepted) { … }
```

That code pulled SkinUpload, SkinDelete, CapeChange, SequentialTask,
ProgressDialog, *and* CustomMessageBox out of the launcher tree.  S26
wraps the three actual network tasks into flat C ABI calls that pump
their own modal progress dialog parented to `QApplication::activeWindow()`.

## Functions

| Function pointer | Purpose |
|------------------|---------|
| `account_skin_upload` | POST a new skin PNG.  `variant == "STEVE"` (4-pixel arm) or `"ALEX"` (3-pixel arm).  Aliases `"CLASSIC"` / `"SLIM"` are also accepted. |
| `account_skin_reset`  | DELETE the active skin — reverts to Mojang default. |
| `account_cape_set`    | PUT the active cape id.  Empty string == "no cape". |

All three are **synchronous** — they spin a `QEventLoop` via
`ProgressDialog::execWithTask` and return only after the task finishes
or the user cancels.

## Signatures

```c
int (*account_skin_upload)(void* mh, const char* account_id,
                           const void* png_bytes, int64_t size,
                           const char* variant);
int (*account_skin_reset)(void* mh, const char* account_id);
int (*account_cape_set)(void* mh, const char* account_id,
                        const char* cape_id);
```

## Return Values

| Value | Meaning |
|-------|---------|
| `0`   | Task succeeded. |
| `-1`  | Task failed *or* the user cancelled the progress dialog. |

The trampolines do not distinguish "failure" from "cancelled" — both
return `-1`.  Plugins that need that distinction should call
`account_get_*` afterwards to inspect the in-memory cache and decide
whether to retry.

## Example

```cpp
QFile f(chosenPath);
f.open(QIODevice::ReadOnly);
QByteArray bytes = f.readAll();

if (ctx->account_skin_upload(MMCO_MH, account_id,
                             bytes.constData(), bytes.size(),
                             ui->rdoSlim->isChecked() ? "ALEX" : "STEVE") != 0) {
    QMessageBox::warning(this, tr("Skin Upload"),
                         tr("Failed to apply skin changes."));
    return;
}

// Mirror the new skin into the in-memory cache via S25 so the launcher
// account list re-renders without a refetch:
ctx->account_set_skin_blob(MMCO_MH, account_id,
                           bytes.constData(), bytes.size());
ctx->account_set_skin_variant(MMCO_MH, account_id,
                              ui->rdoSlim->isChecked() ? "SLIM" : "CLASSIC");
```

## Thread Safety

GUI thread only.  Each call opens a modal `ProgressDialog` that runs
its own nested event loop — re-entering MeshMC UI code while one of
these is in flight is undefined.

## Implementation Notes

Tasks are built without a parent QWidget (they outlive the dialog) and
pumped through a fresh `ProgressDialog(parent)` where `parent ==
QApplication::activeWindow()`.  The trampolines do not retain the
shared pointers after `execWithTask` returns; cancellation is observed
as `QDialog::Rejected`.

## Related

* **S25** — Account / skin / cape read access and in-memory cache
  setters.
* **S7**  — Account enumeration.
