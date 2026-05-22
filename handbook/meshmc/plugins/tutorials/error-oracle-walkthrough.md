# ErrorOracle — LLM-free Crash Analysis

A small rule-based analyser that reads each instance's logs and crash
reports, matches them against a versioned JSON rule pack, ranks
suggestions with a per-instance learning score, and lets the user
promote unknown crash signatures into new rules.

The plugin deliberately ships **no LLM** and makes no network calls.
Everything is regex matching plus a one-page-of-numbers learning
table. The trade-off is precision over coverage: the rule pack only
knows what we've taught it, but it knows it deterministically and
won't hallucinate.

## Table of Contents

1. [Rule pack format](#rule-pack-format)
2. [Engine architecture](#engine-architecture)
3. [The learning loop](#the-learning-loop)
4. [Crash fingerprints](#crash-fingerprints)
5. [Promotion workflow](#promotion-workflow)
6. [Adding new built-in rules](#adding-new-built-in-rules)
7. [Tray notifications](#tray-notifications)

## Rule pack format

```json
{
  "schema": 1,
  "name": "JVM core errors",
  "version": "1.0.0",
  "rules": [
    {
      "id": "jvm.oom-heap",
      "title": "Java ran out of heap memory",
      "severity": "high",
      "patterns": [
        "java\\.lang\\.OutOfMemoryError: Java heap space",
        "OutOfMemoryError.*Java heap"
      ],
      "advice": "Open Settings → Java and raise the maximum…",
      "tags": ["memory", "jvm"],
      "actions": [
        { "kind": "open-instance-page", "page": "settings" }
      ]
    }
  ]
}
```

Required fields: `id`, `title`, `patterns`, `advice`. `severity` is
one of `low` / `medium` / `high`; `tags` is an open set; `actions`
is reserved for future UI affordances ("click this to jump straight
to the right settings page").

Patterns are matched against the **whole log text** via Qt's
`QRegularExpression`. Multiple patterns on a rule are an OR — any
match counts as a hit.

The built-in packs are in `plugins/ErrorOracle/rules/`:

- `jvm.json` — OutOfMemoryError variants, NoSuchMethodError, version
  mismatches.
- `lwjgl.json` — GLFW init failures, OpenGL context errors, shader
  pack crashes.
- `mods.json` — Fabric missing-dep, Forge duplicate jars, mixin
  apply errors, corrupted jars.
- `network.json` — auth session expiry, asset download failures,
  generic Netty disconnections.

User-added rule packs live under
`<plugin_data>/userrules/*.json`. The plugin scans both directories
at init time. To pick up newly-dropped rules, click "Re-analyse" on
the page.

## Engine architecture

```
LogIngester  →  RuleEngine  →  ranked Match list  →  AnalysisPage
                    ↑                                    ↓
                    └────────  LearningStore ←──────────┘
```

- **LogIngester** reads `logs/latest.log` (tail-256 KiB), the most
  recent `crash-reports/*.txt`, and `logs/debug.log`.
- **RuleEngine** evaluates every rule against the combined text and
  returns matches sorted by severity (desc) then score (desc).
- **LearningStore** scores each (rule, instance) pair based on past
  thumbs-up / thumbs-down feedback from the user.
- **AnalysisPage** renders matches in a tree, lets the user pick
  one to see its advice, and exposes the two feedback buttons.

The engine is pure code-by-data: adding new built-in rules means
editing a JSON file and re-staging; no recompile.

## The learning loop

`LearningStore` persists three things per (rule, instance):

```cpp
struct OutcomeStats {
    int helped = 0;
    int didNotHelp = 0;
    int seen = 0;
    qint64 lastSeenSecs = 0;
};
```

The `scoreFor()` function turns those counts into a `[-1.5, +1.5]`
ranking modifier:

```
frac = helped / (helped + didNotHelp + 0.001)
obs  = log10(seen + 2)              // 0 → 0.3 → 0.5 → 0.6 …
score = (frac*2 - 1) * min(obs, 1.5)
```

Translation:

- A rule that has helped every time it fired on this instance gets
  the biggest boost.
- A rule the user dismissed gets a penalty.
- Brand-new rules with no feedback sit at exactly 0 and order by
  severity only.
- The `log10(seen)` factor caps the boost so a single thumbs-up doesn't
  pin a rule to the top forever.

Scores are *per-instance*. The "this advice helped you on SkyFactory
4" signal doesn't bleed into your vanilla 1.21 instance, which is the
right behaviour for modpack-specific issues.

## Crash fingerprints

For every log we analyse, the engine also computes a stable
**fingerprint** — a SHA-1 prefix of the lower-cased top-5 stack frame
class names (minus line numbers, minus `$hash` suffixes). The same
crash produces the same fingerprint across machines, ABI rebuilds,
and Forge version bumps.

Fingerprints feed two features:

1. **Repeat detection.** If a crash fires three times in a row and
   no rule matches, the analyser can tell the user "this exact crash
   has occurred 3 times" instead of just "no rule matched".
2. **Promotion** (next section).

## Promotion workflow

When `m_matches.isEmpty()` and the fingerprint is non-empty, the
"Promote unknown error → rule…" button lights up. Clicking it:

1. Shows a dialog with the fingerprint and the matched sample line
   (most often the top `Exception in thread "..."` line).
2. Asks for a title, regex pattern (defaults to a Qt-escaped prefix
   of the sample line), and a Markdown advice body.
3. Writes a new file at
   `<plugin_data>/userrules/promoted-<fingerprint>.json` with one
   rule whose id is `user.<fingerprint>`.
4. Forgets the fingerprint in the LearningStore.
5. Tells the user to click Re-analyse.

This is the plugin's "learning" — it builds new pattern matchers
from real-world crashes the user actually saw, without any LLM. The
sharper the user's "regex pattern" entry, the better. The default
prefix is conservative but matches at least the original sample.

## Adding new built-in rules

For first-party rules:

1. Edit one of `plugins/ErrorOracle/rules/*.json` (or create a new
   file in that directory).
2. Add a rule with a stable `id` and one or more patterns.
3. Rebuild the plugin — the CMakeLists copies the JSON into the
   staging directory alongside the `.mmco`.
4. Reload MeshMC. The new rule is now matched.

For user/community rules, simply drop the JSON file into
`<plugin_data>/userrules/`. The plugin scans that directory at init
time.

## Tray notifications

On every INSTANCE_POST_LAUNCH where `instance_has_crashed` returns
true, the plugin runs the engine and if there are any matches, fires
a Section 19 tray notification ("Found N suggestion(s) for the last
crash"). The user can ignore it or click through to the analysis
page.

The tray API does the right thing on every platform even when the
launcher is running without a tray icon — internally
`tray_show_message(handle=null)` uses a transient hidden tray to
show one-shot notifications.
