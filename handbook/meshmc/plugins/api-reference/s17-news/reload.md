# News Reload & `MMCO_HOOK_NEWS_UPDATED`

> **Section:** S17 (News) · **Header:** `PluginAPI.h` · **Trampoline:** `PluginManager::api_news_reload` · **Backend:** `MainWindow::newsChecker()->reloadNews()` for feed 0; `NetJob` + `Net::Download::makeByteArray` + `QDomDocument` for plugin-registered feeds · **Hook:** `MMCO_HOOK_NEWS_UPDATED` (`0x0700`)

---

## `news_reload()` — Trigger an async refresh {#news_reload}

### Synopsis

```c
int news_reload(void* mh);
```

Kicks off **two concurrent fetch paths**:

1. **Default feed (feed 0).** `MainWindow::newsChecker()->reloadNews()`
   is invoked. The launcher's `NewsChecker` runs on its own event
   loop; results land back in `m_newsCache` the next time any
   `news_get_entry_*` API rebuilds the cache.

2. **Plugin-registered feeds (feeds 1..N).** For each entry in
   `m_extraFeedUrls`, the launcher constructs a `NetJob` named
   `"NewsViewer extra feed"`, downloads the body into a heap-allocated
   `QByteArray`, parses it with `QDomDocument`, and **appends** new
   `NewsEntryCache` rows to `m_newsCache`.

### Return value

| Condition | Value |
|---|---|
| Reload kicked off (always, when the host is alive) | `0` |
| `mh` invalid, or `Application` not yet constructed | `-1` |

A `0` return does **not** mean any feed has finished — it means the
host accepted the request and the network jobs are scheduled.

### Synchronisation model

```text
       news_reload()
            │
       ┌────┴─────────────────────────┐
       │                              │
       ▼                              ▼
  feed 0 path                feed 1..N path
       │                              │
  NewsChecker::                 NetJob::start()
   reloadNews()                       │
       │                              │
       ▼                              ▼
  (NewsChecker rebuilds         Each NetJob::succeeded
   its internal entry list      callback:
   on the main thread)            • parses XML
       │                            • appends rows
       │                            • dispatchHook(NEWS_UPDATED)
       ▼
  Next news_get_entry_*
  call calls rebuildNewsCache()
  which re-imports feed 0's
  entries into m_newsCache
```

Two important consequences:

- **Feed 0's "updated" signal is implicit.** There is no hook fired
  when the default `NewsChecker` finishes. The new entries become
  visible the next time `rebuildNewsCache()` runs — which is on the
  next `news_get_entry_*` call.
- **Each plugin-registered feed fires `MMCO_HOOK_NEWS_UPDATED`
  independently.** If you register three feeds, the hook fires up to
  three times per `news_reload()`. Failed feeds (`NetJob::failed`)
  free the buffer but do **not** dispatch the hook.

### Error handling

There is no API surface for "this feed failed" — failures are
silently absorbed:

```cpp
QObject::connect(job, &NetJob::failed, r->manager,
                 [buf](const QString&) { delete buf; });
```

If a plugin needs to know whether a specific URL resolved, the
recommended pattern is to bracket the call:

1. Take `news_get_entry_count()` *before* `news_reload()`.
2. Wait for `MMCO_HOOK_NEWS_UPDATED`.
3. Re-read `news_get_entry_count()` — a non-increase suggests the
   plugin-registered feed did not deliver.

### Use case — refresh button

```cpp
static void on_refresh_clicked(void* /*ud*/)
{
    g_ctx->news_reload(g_ctx->module_handle);
}
```

The button can be clicked again immediately; concurrent reloads are
safe (each `NetJob` is independent and the cache append is
serialised through the main thread).

### XML parsing rules for plugin-registered feeds

Plugin feeds are parsed with **`QDomDocument`**, not the full
`NewsChecker` pipeline. The launcher pulls these fields from each
`<item>`:

| Field | XML path | Default if missing |
|---|---|---|
| `title` | `<title>` | The localised string `"Untitled"` |
| `content` | `<description>` | Empty |
| `link` | `<link>` | Empty |
| `author` | `<dc:creator>` (Dublin Core) | Empty |
| `date` | `<pubDate>` (RFC 822) | Empty / raw string if unparseable |

If a feed uses a different schema (Atom, JSON Feed, …) the parser
returns no entries. The default-feed `NewsChecker` is more
forgiving but only runs against the launcher's own URL.

---

## `MMCO_HOOK_NEWS_UPDATED` {#mmco_hook_news_updated}

### Summary

| Property | Value |
|---|---|
| **Constant** | `MMCO_HOOK_NEWS_UPDATED` |
| **Hex value** | `0x0700` |
| **Payload** | `nullptr` |
| **Cancellable** | No (return value is ignored) |
| **Thread** | Main (GUI) thread |
| **Fires** | Once per **successfully fetched and parsed** plugin-registered feed during a `news_reload()` cycle. **Does not fire** for the default feed or for failed fetches. |

### Dispatch site

```cpp
QObject::connect(
    job, &NetJob::succeeded, r->manager,
    [mgr = r->manager, buf, capturedFeedIdx]() {
        /* … parse XML, append rows to m_newsCache … */
        mgr->dispatchHook(MMCO_HOOK_NEWS_UPDATED);
    });
```

The hook fires **after** the cache has been mutated. Reading
`news_get_entry_count()` from inside the callback already sees the
new rows.

### Receiving the hook

```cpp
static int on_news_updated(void* /*mh*/, uint32_t /*hook_id*/,
                           void* /*payload*/, void* /*ud*/)
{
    const int n = g_ctx->news_get_entry_count(MMCO_MH);
    /* … rebuild the UI from the new cache … */
    return 0;
}

extern "C" int mmco_init(MMCOContext* ctx)
{
    g_ctx = ctx;
    ctx->hook_register(MMCO_MH, MMCO_HOOK_NEWS_UPDATED,
                       on_news_updated, nullptr);
    return 0;
}
```

### Why the default feed does **not** fire it

`MainWindow::newsChecker()` is the host's own object and predates the
plugin API. It does not call `PluginManager::dispatchHook` when it
finishes; instead it emits a Qt signal the launcher's own UI
consumes. The pragmatic workaround for plugins that need to refresh
on **any** feed update is to bracket a small QTimer poll:

```cpp
static int g_last_count = -1;

static void poll_for_changes()
{
    const int n = g_ctx->news_get_entry_count(MMCO_MH);
    if (n != g_last_count) {
        g_last_count = n;
        rebuild_ui();
    }
}
```

…and drive `poll_for_changes()` from a 1–2 second `QTimer` parented
to a plugin-owned `QObject`. Cheap, and avoids depending on launcher
internals.

### Coalescing

There is no built-in coalescing. If you register five plugin feeds
and call `news_reload()`, the hook may fire five times in close
succession. If your UI rebuild is expensive, debounce with
`QTimer::singleShot(0)`:

```cpp
static int on_news_updated(void* /*mh*/, uint32_t, void*, void*)
{
    static bool pending = false;
    if (pending) return 0;
    pending = true;
    QTimer::singleShot(0, [&]() {
        pending = false;
        rebuild_ui();
    });
    return 0;
}
```

---

## Combined recipe — register a feed, refresh, repaint

```cpp
static MMCOContext* g_ctx = nullptr;

static int on_news_updated(void* /*mh*/, uint32_t /*hook_id*/,
                           void* /*payload*/, void* /*ud*/)
{
    /* Coalesce repeated dispatches into one repaint. */
    static bool pending = false;
    if (pending) return 0;
    pending = true;
    QTimer::singleShot(0, [&]() {
        pending = false;
        const int n = g_ctx->news_get_entry_count(MMCO_MH);
        /* render `n` rows … */
    });
    return 0;
}

extern "C" int mmco_init(MMCOContext* ctx)
{
    g_ctx = ctx;
    ctx->news_add_feed_url(MMCO_MH,
                           "https://example.org/feed.rss");
    ctx->hook_register(MMCO_MH, MMCO_HOOK_NEWS_UPDATED,
                       on_news_updated, nullptr);
    ctx->news_reload(MMCO_MH);
    return 0;
}
```

---

## Cross-references

| Topic | Link |
|---|---|
| Reading the cache | [entries.md](entries.md) |
| Adding feeds | [feeds.md](feeds.md#news_add_feed_url) |
| Hook dispatch model (in general) | [Hooks Reference — README](../../hooks-reference/README.md) |
