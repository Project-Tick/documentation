# Section 25 — Account / Skin / Cape (ABI 3+)

> **Header:** `PluginAPI.h` · **SDK:** `mmco_sdk.h` · **Implementation:** `PluginManager.cpp` · **Backend:** `AccountList`, `MinecraftAccount::accountData()`, `AccountData::minecraftProfile.{skin,capes,currentCape}`
> **Available:** MMCO ABI 3 and later.

---

## Overview

The S7 Accounts API exposes a read-only **enumeration** view of the
account list (count, profile name, id, type, state).  S25 adds the
**deep** view a skin manager actually needs:

* Skin PNG blob + variant string.
* Cape list with per-cape id, alias, and PNG blob.
* Current cape id.
* Access token (required by the S26 task helpers below).
* The setters that mirror values back into the in-memory cache after
  a successful upload.

The legacy SkinManager dialog used to reach all of this through
`MinecraftAccountPtr account = idx.data(AccountList::PointerRole).
value<MinecraftAccountPtr>()` and then dereference
`account->accountData()->minecraftProfile.{skin,capes}`.  S25 hands
the same fields through a flat C ABI.

## Functions

| Function pointer | Purpose |
|------------------|---------|
| `account_get_id_by_index` | Account id at index — same indexing as S7's enumerators. |
| `account_is_msa_by_id` | 1 if MSA, 0 if offline. |
| `account_get_access_token` | OAuth access token for the account. |
| `account_get_current_cape_id` | Cape id the user has currently selected (empty == no cape). |
| `account_get_skin_variant` | `"CLASSIC"` / `"SLIM"` / empty. |
| `account_get_skin_blob` | PNG bytes of the current skin. |
| `account_cape_count` | Number of capes the account owns. |
| `account_cape_get_id` / `_get_alias` | Cape metadata at index. |
| `account_cape_get_blob` | PNG bytes for the cape at index. |
| `account_set_skin_variant` / `_set_current_cape` / `_set_skin_blob` | In-memory cache writes — used after a successful S26 task to keep the launcher UI in sync. |

## Blob Lifetime

`account_get_skin_blob` and `account_cape_get_blob` return their data
via an `out_ptr` argument:

```c
int64_t (*account_get_skin_blob)(void* mh, const char* account_id,
                                 const void** out_ptr);
```

The function fills `*out_ptr` and returns the byte count.  The pointer
is valid **until the next API call on the same module** — same
lifetime contract as every other getter on this struct.  Copy the
bytes immediately if you need to keep them.

## Example

```cpp
// Skin variant + blob
const char* variant =
    ctx->account_get_skin_variant(MMCO_MH, account_id);
const void* ptr = nullptr;
int64_t len = ctx->account_get_skin_blob(MMCO_MH, account_id, &ptr);
QImage skin;
if (len > 0)
    skin.loadFromData(QByteArray::fromRawData(
        static_cast<const char*>(ptr), int(len)), "PNG");

// Cape enumeration
const int total = ctx->account_cape_count(MMCO_MH, account_id);
for (int i = 0; i < total; ++i) {
    const char* id    = ctx->account_cape_get_id(MMCO_MH, account_id, i);
    const char* alias = ctx->account_cape_get_alias(MMCO_MH, account_id, i);
    /* … */
}
```

## Thread Safety

GUI thread only.

## Implementation Notes

Account lookup uses a linear scan over the host's AccountList keyed on
profile id; the list is typically smaller than 5 entries so the lookup
is cheap.  The blob getters reuse the per-module `tempString` slot
(which is byte-clean — `std::string` stores arbitrary bytes); the
caller treats it as `void*` so embedded NULs in PNG data do not matter.

## Related

* **S7** — Account enumeration (count, profile name, id, type, state).
* **S26** — Synchronous task helpers (`account_skin_upload`,
  `account_skin_reset`, `account_cape_set`) that actually push changes
  to Mojang.
