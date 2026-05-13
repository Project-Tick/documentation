# License Scan & OSS Signature Exemption

MeshMC's plugin loader pairs every `.mmco` module's declared SPDX license
with the result of the signature check. Modules under recognised open-
source licenses are allowed to ship unsigned; everything else needs a
trusted GPG signature.

## Table of Contents

1. [Where the policy is enforced](#where-the-policy-is-enforced)
2. [SPDX expression parsing](#spdx-expression-parsing)
3. [The OSS allow-list](#the-oss-allow-list)
4. [Adding a license to the allow-list](#adding-a-license-to-the-allow-list)
5. [Examples](#examples)

---

## Where the policy is enforced

`PluginLoader::verifySignatureAndPolicy()` runs immediately after the
module's metadata is parsed. It calls
`PluginSignature::isOpenSourceLicense(meta.license)` and combines the
result with the signature state. The full state machine is documented in
[signing.md](signing.md#when-is-a-signature-mandatory).

Because the check happens before `mmco_init()` is ever called, a non-OSS
unsigned module never gets a chance to execute code — it is loaded into
memory only so the plugins dialog can display its metadata, then flagged
`disabled=true` with reason `SignatureRequired`.

---

## SPDX expression parsing

`PluginSignature::isOpenSourceLicense()` does a deliberately liberal parse
of the SPDX expression:

1. Lower-case the whole string.
2. Split on `AND` and `OR` (case-insensitive).
3. Keep `WITH` clauses attached to the head identifier — so
   `GPL-3.0-or-later WITH Classpath-exception-2.0` stays one atom.
4. Strip parentheses.

A module qualifies as OSS if **any** of its atoms appears in the allow-list,
or if the head identifier of a `WITH` atom is on the list. This matches the
common convention that exception clauses only *relax* the underlying
license; they never tighten it past OSS.

An empty or missing `license` field is treated as non-OSS — signing is
mandatory.

---

## The OSS allow-list

The list lives in `launcher/plugin/PluginSignature.cpp::ossSpdxIds()`. It
deliberately stays short and auditable rather than mirroring the entire
SPDX registry.

| Family | Identifiers |
|---|---|
| GPL | `GPL-2.0-only`, `GPL-2.0-or-later`, `GPL-3.0-only`, `GPL-3.0-or-later` |
| LGPL | `LGPL-2.1-only`, `LGPL-2.1-or-later`, `LGPL-3.0-only`, `LGPL-3.0-or-later` |
| AGPL | `AGPL-3.0-only`, `AGPL-3.0-or-later` |
| Permissive | `MIT`, `MIT-0`, `Apache-2.0`, `BSD-2-Clause`, `BSD-3-Clause`, `BSD-3-Clause-Clear`, `ISC`, `Zlib`, `Unlicense`, `0BSD` |
| Weak copyleft | `MPL-2.0`, `EPL-1.0`, `EPL-2.0`, `CDDL-1.0`, `CDDL-1.1` |
| Public domain-ish | `CC0-1.0`, `WTFPL` |
| MeshMC's own | `GPL-3.0-or-later WITH LicenseRef-MeshMC-MMCO-Module-Exception-1.0` |

All comparisons are case-insensitive — `mit`, `MIT`, and `Mit` all match.

---

## Adding a license to the allow-list

The list is intentionally a curated allow-list, not regex-matched against
the upstream SPDX database. Adding a new identifier requires:

1. Confirm the license is OSI-approved or FSF-Free. Cite the upstream
   approval in the MR description.
2. Add the lower-case identifier to `ossSpdxIds()` in
   `launcher/plugin/PluginSignature.cpp`.
3. Update this table.
4. (Optional but recommended) add a release note explaining the change.

Removing a license is a *breaking* change for modules that depend on it —
treat it like an ABI change and announce it ahead of time.

---

## Examples

| `license` field | OSS? | Reason |
|---|---|---|
| `MIT` | Yes | Direct match |
| `Apache-2.0 OR MIT` | Yes | Either branch is OSS |
| `GPL-3.0-or-later WITH Classpath-exception-2.0` | Yes | Head identifier matches |
| `GPL-3.0-or-later AND Proprietary` | Yes | At least one atom is OSS |
| `(MIT OR Apache-2.0) AND BSD-3-Clause` | Yes | All atoms parse as OSS |
| `Proprietary` | **No** | Not in allow-list |
| `BUSL-1.1` | **No** | Source-available, not OSI-approved |
| `Custom-EULA` | **No** | Not a recognised SPDX id |
| *(empty string)* | **No** | Treated as missing license |

Use the plugins dialog's **License** row in the detail panel to confirm
which value MeshMC actually parsed from your module — it's the exact same
string the policy check sees.
