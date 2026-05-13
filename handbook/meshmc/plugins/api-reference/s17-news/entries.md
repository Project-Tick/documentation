# News Entry Getters

> **Section:** S17 (News) · **Header:** `PluginAPI.h` · **Trampolines:** `PluginManager::api_news_get_entry_*` · **Backend:** `m_newsCache` (a `QVector<NewsEntryCache>` rebuilt lazily from `MainWindow::newsChecker()` + plugin-registered feed fetches)

Seven functions read the flat news cache produced by
`rebuildNewsCache()`. All seven share the same indexing rule: `index`
runs from `0` to `news_get_entry_count() - 1`, where entries from the
default feed appear first, followed by entries from each
plugin-registered feed in the order their `NetJob` completed.

> Every getter calls `rebuildNewsCache()` on entry. The default feed
> (`feed_index == 0`) is therefore re-imported on every read; the
> plugin-registered feeds are **not** — they only refresh when
> [`news_reload`](reload.md#news_reload) runs.

---

## `news_get_entry_count()` — How many entries are cached {#news_get_entry_count}

### Synopsis

```c
int news_get_entry_count(void* mh);
```

### Return value

| Condition | Value |
|---|---|
| Cache populated | `>= 0` total entry count |
| `mh` invalid | `-1` |

Returning `0` is a perfectly valid state — it means the launcher has
not received any news entries yet (the first `news_reload` hasn't
finished, or every feed is empty).

### Use case — bounds-check before reading

```cpp
const int n = ctx->news_get_entry_count(MMCO_MH);
if (n <= 0) return;            /* nothing to render yet */
for (int i = 0; i < n; ++i) {
    /* … */
}
```

---

## `news_get_entry_title()` {#news_get_entry_title}

### Synopsis

```c
const char* news_get_entry_title(void* mh, int index);
```

Returns the entry title as UTF-8.

### Return value

| Condition | Value |
|---|---|
| Index in range | Pointer to a NUL-terminated UTF-8 string in `tempString` |
| `index < 0` or `index >= count` | `nullptr` |
| `mh` invalid | `nullptr` |

### Source mapping

| Feed source | Field used |
|---|---|
| Default feed | `MainWindow::newsChecker()->getNewsEntries()[i]->title` |
| Plugin-registered feed | `<item><title>…</title></item>` text (or the localised string `"Untitled"` if missing) |

---

## `news_get_entry_link()` {#news_get_entry_link}

### Synopsis

```c
const char* news_get_entry_link(void* mh, int index);
```

Returns the entry's clickable URL.

### Return value

Same shape as `news_get_entry_title`. The string is whatever the feed
provided — there is no validation against `QUrl::isValid()`. If you
plan to open it via `QDesktopServices::openUrl`, sanity-check the
prefix yourself.

### Source mapping

| Feed source | Field used |
|---|---|
| Default feed | `NewsEntry::link` |
| Plugin-registered feed | `<item><link>…</link></item>` |

---

## `news_get_entry_content()` {#news_get_entry_content}

### Synopsis

```c
const char* news_get_entry_content(void* mh, int index);
```

Returns the entry's body. For the default feed this is the
`NewsEntry::content` field exactly as `NewsChecker` parsed it — most
Mojang-style RSS feeds put **HTML** in there. For plugin-registered
feeds it is the `<item><description>…</description></item>` text.

### Return value

Same shape as `news_get_entry_title`.

### Rendering caveat

The content may legitimately be HTML. If you render it inside a
`QLabel`, set `setTextFormat(Qt::RichText)` or use a `QTextBrowser`.
If you render it as plain text, scrub the tags yourself
(`QTextDocumentFragment::fromHtml(...).toPlainText()` is a one-liner).

---

## `news_get_entry_author()` {#news_get_entry_author}

### Synopsis

```c
const char* news_get_entry_author(void* mh, int index);
```

Returns the entry author. For plugin-registered feeds the launcher
reads `<dc:creator>` (Dublin Core), not `<author>`, because that is
what every major Minecraft-related feed uses.

### Return value

Same shape as `news_get_entry_title`. May be an empty string if the
feed omits author metadata.

### Source mapping

| Feed source | Field used |
|---|---|
| Default feed | `NewsEntry::author` |
| Plugin-registered feed | `<dc:creator>…</dc:creator>` |

---

## `news_get_entry_date()` {#news_get_entry_date}

### Synopsis

```c
const char* news_get_entry_date(void* mh, int index);
```

Returns the publication date. The launcher normalises everything to
**ISO 8601** when possible:

```text
2026-05-13T12:34:56
```

### Return value

| Condition | Value |
|---|---|
| Date parseable | ISO 8601 string |
| Date unparseable | The raw RFC-822 (or whatever) string the feed shipped |
| Index out of range | `nullptr` |

Plugin-registered feeds: the launcher tries the RFC-822 format
`"ddd, dd MMM yyyy hh:mm:ss"` first, then falls back to passing the
string through unchanged. The default feed delivers
`NewsEntry::pubDate.toString(Qt::ISODate)`, which is always a clean
ISO timestamp.

### Reading back into a `QDateTime`

```cpp
QDateTime parseEntryDate(const char* s)
{
    if (!s || !*s) return QDateTime();
    QDateTime dt = QDateTime::fromString(QString::fromUtf8(s),
                                          Qt::ISODate);
    if (dt.isValid()) return dt;
    /* Fallback: try RFC-822 directly */
    return QDateTime::fromString(QString::fromUtf8(s),
                                  "ddd, dd MMM yyyy hh:mm:ss");
}
```

---

## `news_get_entry_feed_index()` {#news_get_entry_feed_index}

### Synopsis

```c
int news_get_entry_feed_index(void* mh, int index);
```

Returns which feed the entry came from. Use this to group entries by
source, render a different icon per feed, or filter entries from a
specific feed out of a unified view.

### Return value

| Condition | Value |
|---|---|
| Index in range | `0` for the default feed; `>= 1` for plugin-registered feeds |
| `index < 0` or `index >= count` | `-1` |
| `mh` invalid | `-1` |

The returned value can be passed straight to
[`news_get_feed_url`](feeds.md#news_get_feed_url) to retrieve the
feed URL the entry was fetched from.

---

## Read-all-fields example

```cpp
struct NewsRow {
    std::string title, link, content, author, date;
    int feed_index = 0;
};

std::vector<NewsRow> read_all_news(MMCOContext* ctx)
{
    std::vector<NewsRow> out;
    const int n = ctx->news_get_entry_count(MMCO_MH);
    out.reserve(n);
    for (int i = 0; i < n; ++i) {
        NewsRow r;
        if (auto* p = ctx->news_get_entry_title  (MMCO_MH, i)) r.title   = p;
        if (auto* p = ctx->news_get_entry_link   (MMCO_MH, i)) r.link    = p;
        if (auto* p = ctx->news_get_entry_content(MMCO_MH, i)) r.content = p;
        if (auto* p = ctx->news_get_entry_author (MMCO_MH, i)) r.author  = p;
        if (auto* p = ctx->news_get_entry_date   (MMCO_MH, i)) r.date    = p;
        r.feed_index = ctx->news_get_entry_feed_index(MMCO_MH, i);
        out.push_back(std::move(r));
    }
    return out;
}
```

Each `if` copies the C string into a `std::string` *before* the next
call clobbers `tempString`. Skipping that copy and storing raw
pointers is the most common cause of garbled-string bug reports
against the read-only APIs.

---

## Cross-references

| Topic | Link |
|---|---|
| Feed management | [feeds.md](feeds.md) |
| Triggering a refresh / observing updates | [reload.md](reload.md) |
| The `MMCO_HOOK_NEWS_UPDATED` hook | [reload.md](reload.md#mmco_hook_news_updated) |
