# Section 17 — News API

> **Header:** `PluginAPI.h` (function pointer declarations) · **SDK:** `mmco_sdk.h` (struct definition) · **Implementation:** `PluginManager.cpp` (`api_news_*` static trampolines, `rebuildNewsCache()` helper) · **Backend:** `MainWindow::newsChecker()` for feed 0, `NetJob` + `QDomDocument` for plugin-registered feeds

> **ABI:** 2 (additive — no version bump). Available on every ABI-2 host.

---

## Overview

Section 17 lets a plugin **read every news entry the launcher is
aware of** and **append its own RSS feeds** to the launcher's news
checker. It is the API surface that powers the in-tree `NewsViewer`
plugin and is intentionally generic enough to support arbitrary
"feed-style" UIs (changelogs, mod-loader announcements, server status
boards).

The API is divided into three concerns:

| Concern | Functions |
|---|---|
| **Reading entries** | `news_get_entry_count`, `news_get_entry_{title,link,content,author,date}`, `news_get_entry_feed_index` |
| **Managing feeds** | `news_add_feed_url`, `news_get_feed_count`, `news_get_feed_url` |
| **Refreshing** | `news_reload` + the `MMCO_HOOK_NEWS_UPDATED` (`0x0700`) hook |

Plugins **never see the underlying `NewsEntry` Qt objects**. Every
read returns a flat `const char*` field from a launcher-side cache;
every write is a logical "register this URL" request. This is the
same shape as the rest of the read-only `const char*` APIs (S4, S7,
S8) and lives inside the same `tempString` slot.

### Function pointers

| Function | Purpose |
|---|---|
| `news_get_entry_count` | Total number of cached entries across all feeds. |
| `news_get_entry_title` | Title of the entry at a given index. |
| `news_get_entry_link` | URL link of the entry at a given index. |
| `news_get_entry_content` | HTML/text body of the entry. |
| `news_get_entry_author` | Author of the entry. |
| `news_get_entry_date` | Publication date as ISO 8601. |
| `news_get_entry_feed_index` | Which feed an entry came from. |
| `news_add_feed_url` | Register an additional RSS URL. |
| `news_get_feed_count` | Total number of registered feeds (default + plugin-added). |
| `news_get_feed_url` | URL of the feed at a given index. |
| `news_reload` | Trigger an async reload of every feed. |

### Excerpt from `PluginAPI.h`

```c
/* S17 — News API */

int (*news_get_entry_count)(void* mh);
const char* (*news_get_entry_title)  (void* mh, int index);
const char* (*news_get_entry_link)   (void* mh, int index);
const char* (*news_get_entry_content)(void* mh, int index);
const char* (*news_get_entry_author) (void* mh, int index);
const char* (*news_get_entry_date)   (void* mh, int index);  /* ISO 8601 */
int (*news_get_entry_feed_index)     (void* mh, int index);

int (*news_add_feed_url)  (void* mh, const char* url);
int (*news_get_feed_count)(void* mh);
const char* (*news_get_feed_url)(void* mh, int index);

int (*news_reload)(void* mh);
```

---

## Data model

### Two sources of entries

The cache is built from **two different sources** and the API
exposes them as one flat list:

```text
            ┌────────────────────────────────┐
            │ Feed 0 — BuildConfig.NEWS_RSS_URL │
            │ Owned by: MainWindow::newsChecker │
            │ Refreshed by: NewsChecker (host)  │
            └─────────────────┬──────────────┘
                              │
            ┌─────────────────┴──────────────┐
            │ Feed 1..N — plugin-registered  │
            │ Owned by: PluginManager        │
            │ Refreshed by: NetJob+QDomDocument │
            └─────────────────┬──────────────┘
                              │
                              ▼
                  ┌───────────────────────┐
                  │ m_newsCache           │
                  │  QVector<NewsEntry>   │
                  │  (flat, contiguous)   │
                  └─────────────────────────┘
                              │
                              ▼
                  api_news_get_entry_* reads
```

`feed_index == 0` is the launcher's default feed. `feed_index >= 1`
corresponds to the feed at the same index in `news_get_feed_url`.
There is exactly one ordering and it is stable across reads —
plugins can scan it once with `news_get_entry_count` and address
entries by index until the next `news_reload`.

### When the cache is rebuilt

Every entry getter calls `rebuildNewsCache()` internally before
returning. That function:

1. **Clears `m_newsCache`.**
2. **Re-imports feed 0** from `MainWindow::newsChecker()->getNewsEntries()`.
3. Leaves any plugin-registered feed entries (`feed_index >= 1`)
   alone — those are appended by `NetJob` completion callbacks during
   `news_reload()` and **persist between reads**. They are only
   refreshed when `news_reload()` runs again.

The practical consequence: feed 0 always reflects whatever the
launcher's own `NewsChecker` last delivered, while extra feeds are
"sticky" until explicitly reloaded.

### `NewsEntryCache` shape

The internal cache row (not exposed to plugins, but listed here for
completeness):

```cpp
struct NewsEntryCache {
    int     feedIndex;   /* 0 = default feed; ≥ 1 = plugin-registered */
    QString title;
    QString link;
    QString content;
    QString author;
    QString date;        /* ISO 8601 if parseable, otherwise raw      */
};
```

All getter trampolines copy the relevant `QString` into the module's
`tempString` slot and return its `c_str()`.

---

## Sub-pages

| Page | Functions documented |
|---|---|
| [Entries](entries.md) | `news_get_entry_count` and the six per-entry getters (`title`, `link`, `content`, `author`, `date`, `feed_index`) |
| [Feeds](feeds.md) | `news_add_feed_url`, `news_get_feed_count`, `news_get_feed_url` |
| [Reload & hook](reload.md) | `news_reload`, the asynchronous fetch pipeline, and `MMCO_HOOK_NEWS_UPDATED` |

---

## Lifetime and ownership — the `tempString` rules

Every getter returns a pointer into the calling module's `tempString`
buffer:

```cpp
r->tempString = m_newsCache[index].title.toStdString();
return r->tempString.c_str();
```

- The pointer is valid **until the next API call on the same module
  that uses `tempString`**.
- All six per-entry getters share the same slot. Calling
  `news_get_entry_title(0)` and then `news_get_entry_link(0)`
  **overwrites the title pointer** before you have a chance to read
  it.
- The slot is **per-module**, not per-call. Multiple plugins running
  concurrently each have their own buffer.

The correct read loop materialises the strings immediately:

```cpp
const int n = ctx->news_get_entry_count(MMCO_MH);
for (int i = 0; i < n; ++i) {
    std::string title  = ctx->news_get_entry_title (MMCO_MH, i) ?: "";
    std::string link   = ctx->news_get_entry_link  (MMCO_MH, i) ?: "";
    std::string author = ctx->news_get_entry_author(MMCO_MH, i) ?: "";
    /* … push into your own data structure … */
}
```

The pattern is identical to the read-only `instance_get_*`, `account_get_*`,
and `app_setting_get` APIs.

---

## Threading

All S17 functions are **main-thread only**. The cache reads through
`MainWindow::newsChecker()` and the `NetJob` callbacks live on the
Qt main event loop — calling these from a worker thread is
undefined behaviour.

`news_reload()` returns immediately; the actual HTTP work happens on
the network thread pool and the cache mutation that follows is
dispatched back onto the main thread by Qt's signal-slot routing.
Hook callbacks fired through `MMCO_HOOK_NEWS_UPDATED` therefore also
run on the main thread.

---

## Quick recipe — read every news title

```cpp
static MMCOContext* g_ctx = nullptr;

static int on_news_updated(void* /*mh*/, uint32_t /*hook_id*/,
                           void* /*payload*/, void* /*ud*/)
{
    const int n = g_ctx->news_get_entry_count(g_ctx->module_handle);
    for (int i = 0; i < n; ++i) {
        std::string title =
            g_ctx->news_get_entry_title(g_ctx->module_handle, i) ?: "";
        MMCO_LOG(g_ctx, ("News #" + std::to_string(i) + ": " + title).c_str());
    }
    return 0;
}

extern "C" int mmco_init(MMCOContext* ctx)
{
    g_ctx = ctx;
    ctx->hook_register(ctx->module_handle, MMCO_HOOK_NEWS_UPDATED,
                       on_news_updated, nullptr);
    ctx->news_reload(ctx->module_handle);  /* kick off the first fetch */
    return 0;
}
```

---

## Reference plugin

[`NewsViewer`](../../../../../meshmc/plugins/NewsViewer/) — uses every
S17 entry point to render the launcher's news + plugin-registered
feeds into a dedicated UI page.
