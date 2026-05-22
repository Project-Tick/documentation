# OfflineWiki — Local-first Minecraft Reference Viewer

A read-only wiki browser embedded in the launcher. Supports two bundle
formats:

- **Directory bundles** — a folder of Markdown articles + an
  `index.json` table of contents. Easy to author and ship.
- **ZIM files** (Kiwix's format) — the standard for offline reference
  dumps. The current implementation reads titles and counts; full
  body decompression is a planned follow-up.

The plugin never makes network calls. Users add bundles by pointing at
a directory or `.zim` file on their disk.

## Table of Contents

1. [Architecture](#architecture)
2. [Directory bundle layout](#directory-bundle-layout)
3. [ZIM bundle reader](#zim-bundle-reader)
4. [Search index](#search-index)
5. [UI](#ui)
6. [Why QTextBrowser, not WebEngine](#why-qtextbrowser-not-webengine)
7. [Roadmap](#roadmap)

## Architecture

```
OfflineWikiPlugin.cpp        ← MMCO entry, bundle auto-discovery
       │
       ├── WikiBundle (ABC)
       │       │
       │       ├── DirectoryBundle   ← Markdown directory tree
       │       └── ZimBundle         ← Kiwix ZIM (titles-only for now)
       │
       ├── SearchIndex             ← in-memory inverted index
       │
       └── WikiPage                ← global BasePage
              • nav tree + search bar
              • QTextBrowser article viewer
```

`openBundle(path)` is the factory: it sniffs the path (directory vs
`.zim` file) and instantiates the right subclass. The plugin owns the
returned pointer.

## Directory bundle layout

```
my-wiki-bundle/
├── index.json
├── articles/
│   ├── crafting.md
│   ├── enchanting.md
│   └── villagers.md
└── media/
    ├── crafting-table.png
    └── ...
```

`index.json`:

```json
{
  "name": "Minecraft 1.20 Reference",
  "articles": [
    { "slug": "crafting",   "title": "Crafting",   "file": "articles/crafting.md",   "category": "Gameplay" },
    { "slug": "enchanting", "title": "Enchanting", "file": "articles/enchanting.md", "category": "Gameplay" },
    { "slug": "villagers",  "title": "Villagers",  "file": "articles/villagers.md",  "category": "Mobs" }
  ]
}
```

If `category` is provided on each article, the bundle auto-builds a
two-level nav (`Gameplay → Crafting`). For deeper hierarchies, supply
a top-level `nav` array with arbitrary nesting.

Markdown is rendered via `QTextDocument::setMarkdown()` (Qt 5.14+).
The `<img src="…">` rewriting in `DirectoryBundle::renderArticleHtml()`
prepends a `file://` base so relative image paths resolve against
the article's directory.

## ZIM bundle reader

The ZIM format is a packed, dictionary-compressed bundle. The
[full spec](https://openzim.org/wiki/ZIM_file_format) is complex enough
that a faithful in-tree reader is a separate project. The current
plugin implements the structural minimum:

1. Read the 76-byte header (magic, article count, URL pointer pos,
   title pointer pos).
2. Read the title pointer list to enumerate article titles.
3. Use the titles for nav + search.
4. Render every article body as a "use Kiwix for full content"
   placeholder.

This is conservative on purpose — we don't want to ship a subtly broken
Zstd-cluster decoder. A follow-up release will add cluster decoding
behind a feature flag and gradually broaden coverage.

If you need a full ZIM reader today, install Kiwix and point users at
the same `.zim` file from there.

## Search index

`SearchIndex` is a one-shot enumeration of every `(bundle, slug,
title)` tuple. Substring matching on titles is O(N) but N is small
(thousands of articles, not millions) and the typing latency is
imperceptible.

When the user adds a bundle, the page calls `index.reset()` then
re-adds every still-attached bundle. There's no per-bundle removal in
the index because re-adding all of them takes microseconds.

## UI

`WikiPage` has two columns:

- **Left**: a `QTreeWidget` nav, plus a `QListWidget` of search hits
  that only becomes visible when the search bar is non-empty.
- **Right**: a `QTextBrowser` with `setOpenExternalLinks(false)` so
  in-document `<a>` clicks can be intercepted (future work — they
  currently no-op).

Top toolbar:

- **Add bundle…** — opens a menu with "Add directory bundle…" and
  "Add ZIM file…".
- **Remove selected** — drops the currently-selected bundle from the
  list (and the search index).
- **Search bar** — debounces on every key press; populates the
  search-results list under the nav.

## Why QTextBrowser, not WebEngine

QtWebEngine pulls in Chromium (~80 MiB compressed). The launcher's
distributable size is one of its selling points, and we don't want to
quadruple it for a feature that's used by maybe 1 in 50 users.

QTextBrowser supports basic HTML 4 + CSS subset, which is enough for
Markdown-rendered output and the kind of styling Minecraft community
wikis typically use. Trade-offs:

- No JavaScript. Fine; offline wiki bundles shouldn't depend on JS.
- Limited CSS (no flexbox, no grid). The styling has to be simple.
- No SVG. Bundle authors should embed PNG/JPEG.

If you want a fancier rendering, a third-party fork can replace
`QTextBrowser` with `QWebEngineView`; the rest of the plugin is
agnostic.

## Roadmap

- **ZIM cluster decoder.** Add `zstd` (system or vendored) and decode
  cluster data so article bodies actually render.
- **Per-bundle full-text search.** Pre-build a small Bloom filter
  table at bundle-open time so substring searches can skip articles
  that definitely don't match.
- **In-document link routing.** Intercept clicks on `<a
  href="...">` so `slug:foo` jumps to that article in the same bundle.
- **Mod-pack-shipping convention.** Add a `<instance>/.minecraft/wiki/`
  convention so pack authors can ship a `manifest`-blessed bundle
  inside their mrpack and it auto-opens.
