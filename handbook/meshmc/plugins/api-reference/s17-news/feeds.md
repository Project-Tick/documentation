# News Feed Management

> **Section:** S17 (News) · **Header:** `PluginAPI.h` · **Trampolines:** `PluginManager::api_news_add_feed_url / _get_feed_count / _get_feed_url` · **Backend:** `m_extraFeedUrls` (`QStringList`) for plugin-added feeds; `BuildConfig.NEWS_RSS_URL` for feed 0

Three functions let a plugin **register additional RSS feeds** and
**enumerate** the full set of feeds the launcher is currently
following.

> Feed **0** is always the launcher's default feed
> (`BuildConfig.NEWS_RSS_URL`). Plugins cannot remove it; they can
> only append. Plugin-registered feeds occupy indices `1..N` in the
> order they were added.

---

## `news_add_feed_url()` — Register an extra RSS feed {#news_add_feed_url}

### Synopsis

```c
int news_add_feed_url(void* mh, const char* url);
```

Adds the given URL to the launcher's list of plugin-registered news
feeds. The URL is **persisted for the lifetime of the running
application** — it is *not* written to disk, so the registration has
to be repeated from `mmco_init` on every launch.

The URL is stored verbatim. There is no validation beyond
"non-empty"; if you pass `"not a url"` the launcher will dutifully
try to fetch from it on the next `news_reload`, and the resulting
`NetJob` will fail.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `mh` | `void*` | Module handle of the calling plugin. |
| `url` | `const char*` | The full RSS feed URL, UTF-8, NUL-terminated. Empty strings are rejected. |

### Return value

| Condition | Value |
|---|---|
| URL accepted (new, or already present — see below) | `0` |
| `url` is `nullptr` or empty | `-1` |
| `mh` invalid | `-1` |

### Duplicate handling

The launcher de-duplicates by exact string match:

```cpp
if (!r->manager->m_extraFeedUrls.contains(qUrl))
    r->manager->m_extraFeedUrls.append(qUrl);
return 0;
```

Calling `news_add_feed_url(MMCO_MH, "https://x.example/feed.xml")`
twice returns `0` both times; the URL is only stored once. Two URLs
that differ in trailing slash, casing, or query order are treated as
distinct — there is no URL normalisation.

### When fetching happens

`news_add_feed_url` is **registration-only**. No HTTP request is
issued by this call. The new feed is fetched on the next
`news_reload()` (or implicitly, the next time any plugin calls
`news_reload` for any reason). If you want the feed live immediately,
follow up with `news_reload(MMCO_MH)`.

### Use case — bootstrap a plugin's own feed

```cpp
extern "C" int mmco_init(MMCOContext* ctx)
{
    g_ctx = ctx;
    ctx->news_add_feed_url(MMCO_MH, "https://example.org/feed.rss");
    ctx->hook_register(MMCO_MH, MMCO_HOOK_NEWS_UPDATED,
                       on_news_updated, nullptr);
    ctx->news_reload(MMCO_MH);
    return 0;
}
```

---

## `news_get_feed_count()` — How many feeds are registered {#news_get_feed_count}

### Synopsis

```c
int news_get_feed_count(void* mh);
```

Returns the total number of feeds the launcher knows about, including
the default. The count is `1 + size(plugin-registered feeds)`.

### Return value

| Condition | Value |
|---|---|
| Always (default feed always counted) | `>= 1` |
| `mh` invalid | `0` |

### Use case — render a feed selector

```cpp
const int feeds = ctx->news_get_feed_count(MMCO_MH);
for (int i = 0; i < feeds; ++i) {
    const char* url = ctx->news_get_feed_url(MMCO_MH, i);
    QString label = (i == 0)
        ? QObject::tr("Default")
        : QString::fromUtf8(url ? url : "");
    selectorCombo->addItem(label, i);
}
```

---

## `news_get_feed_url()` — Look up a feed URL {#news_get_feed_url}

### Synopsis

```c
const char* news_get_feed_url(void* mh, int index);
```

Returns the URL of the feed at the given index. Index 0 returns the
default feed (from `BuildConfig.NEWS_RSS_URL`); indices `1..N` return
the URLs registered through `news_add_feed_url` in the order they
were added.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `mh` | `void*` | Module handle. |
| `index` | `int` | Feed index, `0..news_get_feed_count()-1`. |

### Return value

| Condition | Value |
|---|---|
| `index == 0` | Pointer to the default feed URL in `tempString` |
| `1 <= index < count` | Pointer to the plugin-registered URL at `index - 1` |
| `index < 0` or `index >= count` | `nullptr` |
| `mh` invalid | `nullptr` |

### Lifetime

The returned pointer lives in the module's `tempString` slot and is
invalidated by the next API call that uses the slot — same rules as
the other read-only `const char*` APIs. Copy it if you need to keep
it.

```cpp
const char* p = ctx->news_get_feed_url(MMCO_MH, idx);
std::string ownedUrl = p ? p : "";
```

### Pairing with `news_get_entry_feed_index`

Given an entry index, look up the originating feed in one line:

```cpp
int fi = ctx->news_get_entry_feed_index(MMCO_MH, entryIdx);
const char* feedUrl = (fi >= 0)
    ? ctx->news_get_feed_url(MMCO_MH, fi)
    : nullptr;
```

This is how the `NewsViewer` reference plugin labels each entry with
its source feed in the UI.

---

## What happens to plugin-registered feeds when the plugin unloads

`m_extraFeedUrls` is owned by `PluginManager`, **not** by the
individual plugin records. Unloading the plugin that registered a
feed does **not** remove it from the list — the launcher keeps
fetching it for the rest of the session.

This is intentional: it prevents a feed from disappearing mid-render
if the user disables a plugin, and it matches the broader S17 design
("read whatever feeds the launcher knows about"). If you need to
"unregister" a feed, there is no API for it — you must restart the
launcher.

---

## Cross-references

| Topic | Link |
|---|---|
| Reading entries from a specific feed | [entries.md](entries.md#news_get_entry_feed_index) |
| Triggering a refresh after a new feed is added | [reload.md](reload.md#news_reload) |
| Observing when fetched data lands in the cache | [reload.md](reload.md#mmco_hook_news_updated) |
