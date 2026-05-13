# Plugin Signing — GPG Signature Trailer

## Table of Contents

1. [Overview](#overview)
2. [Trailer Binary Layout](#trailer-binary-layout)
3. [When Is a Signature Mandatory?](#when-is-a-signature-mandatory)
4. [Signature Verification Pipeline](#signature-verification-pipeline)
5. [Signing a Built `.mmco`](#signing-a-built-mmco)
   - [Using `scripts/mmco_sign.py`](#using-scriptsmmco_signpy)
   - [Using the CMake helper](#using-the-cmake-helper)
   - [Signing every in-tree plugin at once](#signing-every-in-tree-plugin-at-once)
6. [Trusted Keyring Configuration](#trusted-keyring-configuration)
7. [Signature States in the Plugins Dialog](#signature-states-in-the-plugins-dialog)
8. [Inspecting a Trailer Manually](#inspecting-a-trailer-manually)
9. [Troubleshooting](#troubleshooting)

---

## Overview

MeshMC verifies `.mmco` modules against a trusted GPG keyring before
initialising them. The signature is a **detached OpenPGP signature** over
the original shared-library bytes, appended to the file as a fixed-layout
trailer. Modules under approved open-source licenses may ship unsigned;
all others must be signed.

> **Build matrix caveat.** Verification needs GpgME's C++ bindings
> (`gpgmepp`), which upstream does not support on MSVC. MSVC builds of
> MeshMC therefore compile `PluginSignature.cpp` into a stub that always
> reports the engine as unavailable. In practice this means MSVC users
> can run OSS plugins but cannot install non-OSS modules — the
> license/signature policy treats the missing engine as
> `SignatureRequired` for those. Linux, macOS, and the (currently
> disabled) MinGW Windows matrix link the full backend. The CMake option
> is `MeshMC_PLUGIN_SIGNATURES`; flip it `ON` on a custom build if you
> wire up a working gpgmepp distribution.

The pipeline lives in:

| File | Role |
|---|---|
| `launcher/plugin/MMCOFormat.h` | Trailer magic + layout definition |
| `launcher/plugin/PluginSignature.{h,cpp}` | Trailer extraction + GpgME verification |
| `launcher/plugin/PluginLoader.cpp` | Policy enforcement (license vs signature) |
| `scripts/mmco_sign.py` | Sign a built `.mmco` file |
| `cmake/MMCOSign.cmake` | Build-time signing helper |

---

## Trailer Binary Layout

The trailer is appended to the end of the original shared library:

```
┌──────────────────────────────────────────────────────────┐
│  <original ELF/PE/Mach-O bytes>                          │ ← signed payload
├──────────────────────────────────────────────────────────┤
│  <ASCII-armored detached GPG signature, N bytes>         │
│  uint64_t signature_size  (little-endian, = N)           │
│  uint32_t trailer_magic   (little-endian, = MMCO_TRAILER_MAGIC) │
└──────────────────────────────────────────────────────────┘
```

| Field | Type | Endianness | Value |
|---|---|---|---|
| `trailer_magic` | `uint32_t` | little-endian | `0x53434D4D` (ASCII `MMCS`) |
| `signature_size` | `uint64_t` | little-endian | byte length of the armored signature |
| signature bytes | ASCII-armored | n/a | output of `gpg --armor --detach-sign` |

The **signed payload** is exactly the bytes before the trailer — i.e. the
unmodified output produced by the linker. Stripping or replacing the trailer
does not alter the payload, so signing is repeatable and tooling can detect
an existing trailer and overwrite it cleanly.

The launcher walks the file backwards: read the last 12 bytes, check the
magic, then read the signature using `signature_size`, and treat everything
before as the signed payload. Files without the trailer are treated as
unsigned (state `Absent`), not as an error.

---

## When Is a Signature Mandatory?

The policy is enforced in `PluginLoader::verifySignatureAndPolicy()`. The
deciding factor is the SPDX `license` field on `MMCOModuleInfo`:

| License is on the OSS allow-list? | Signature state | Result |
|---|---|---|
| Yes | `Valid` / `Absent` / `Untrusted` | Loaded |
| Yes | `BadSignature` / `Malformed` | Rejected (`SignatureInvalid`) |
| **No** | `Valid` | Loaded |
| **No** | `Absent` / `Untrusted` / `Error` | Rejected (`SignatureRequired`) |
| **No** | `BadSignature` / `Malformed` | Rejected (`SignatureInvalid`) |

The allow-list (see [licensing.md](licensing.md)) covers all common OSI-
approved licenses. A module declaring `Proprietary`, a non-SPDX string, or
no license at all is treated as non-OSS and must be signed.

`BadSignature` and `Malformed` are **never** accepted, regardless of license.
An attacker could otherwise ship a proprietary module wrapped in a tampered
signature and have the loader silently fall back to "no signature".

---

## Signature Verification Pipeline

1. `PluginLoader::loadModule()` opens the `.mmco` via `dlopen()` /
   `LoadLibrary()` and resolves `mmco_module_info`. Magic + ABI version are
   checked first — a signed file that fails these checks never reaches the
   signature step.
2. `PluginSignature::extractTrailer(path)` reads the last 12 bytes, validates
   the magic, and pulls out the payload and signature into byte arrays.
3. `PluginSignature::verify(payload, signature, ...)` constructs a GpgME
   `OpenPGP` context, calls `verifyDetachedSignature()`, and inspects the
   first returned `Signature` object.
4. The signature `Summary` is mapped onto `PluginSignatureState`:
   - `Green` or `Valid` → `Valid`
   - `Red` or non-zero `status()` → `BadSignature`
   - `KeyMissing` or any other case → `Untrusted`
5. `verifySignatureAndPolicy()` checks the state against the license and
   sets `meta.disabled` + `meta.disableReason` accordingly.

If GpgME cannot run at all (no keyring, engine missing) the state becomes
`Error`; OSS plugins are still loaded, non-OSS plugins are rejected with
`SignatureRequired`. This keeps the launcher usable on systems without GPG
while preventing silent fallthrough for plugins that need verification.

---

## Signing a Built `.mmco`

### Using `scripts/mmco_sign.py`

The Python helper is the lowest-level entry point and is what the CMake
helper invokes under the hood. It works on any platform with Python 3 and
`gpg` on `$PATH`.

```bash
# Sign in place with the given key
scripts/mmco_sign.py --key 0xDEADBEEFCAFEBABE build/mmcmodules/MyPlugin.mmco

# Use a non-default GnuPG home directory
scripts/mmco_sign.py --key abc... \
    --homedir /opt/signing/.gnupg \
    build/mmcmodules/MyPlugin.mmco

# Write to a separate output file instead of overwriting
scripts/mmco_sign.py --key abc... \
    --output dist/MyPlugin.mmco \
    build/mmcmodules/MyPlugin.mmco
```

The script is **idempotent**: if a trailer is already present it is stripped
first and replaced. Running the script twice with different keys yields
exactly one valid signature in the final file.

### Using the CMake helper

`cmake/MMCOSign.cmake` provides a `mmco_sign_plugin()` function that attaches
a POST_BUILD command to a plugin target.

```cmake
include(MMCOSign)

add_library(MyPlugin MODULE src/MyPlugin.cpp)
set_target_properties(MyPlugin PROPERTIES PREFIX "" SUFFIX ".mmco")

mmco_sign_plugin(MyPlugin
    KEY     "DEADBEEFCAFEBABE..."
    HOMEDIR "${CMAKE_SOURCE_DIR}/.gnupg"   # optional
)
```

When neither argument is given, the function reads
`MeshMC_PLUGIN_SIGNING_KEY` and `MeshMC_PLUGIN_SIGNING_HOMEDIR` from the
CMake cache. If no key is configured anywhere, the call is a no-op so
unsigned developer builds keep working.

### Signing every in-tree plugin at once

For release builds, set the cache variables once and turn on the bulk
switch:

```bash
cmake -B build \
    -DMeshMC_PLUGINS=ON \
    -DMeshMC_PLUGIN_SIGN_ALL=ON \
    -DMeshMC_PLUGIN_SIGNING_KEY=DEADBEEF... \
    -DMeshMC_PLUGIN_SIGNING_HOMEDIR=/keys/.gnupg
cmake --build build
```

`plugins/CMakeLists.txt` walks every registered in-tree plugin target and
applies the same POST_BUILD signing command. Targets that fail to sign cause
the build to fail, so signing is enforced for the entire release.

---

## Trusted Keyring Configuration

The launcher reads the keyring location from the application setting
`plugin.signing.keyring_path`. If the setting is empty or missing, GpgME
falls back to the user's default GnuPG home (`$GNUPGHOME` or `~/.gnupg`).

Set it programmatically:

```cpp
APPLICATION->settings()->set("plugin.signing.keyring_path",
                              "/etc/meshmc/keyring");
```

…or via the global settings dialog (Settings → MeshMC → Plugins, when that
control lands; until then edit `meshmc.cfg` directly).

The directory should look like a GnuPG home directory — `pubring.kbx`,
`trustdb.gpg`, etc. The simplest way to populate it is:

```bash
mkdir -m 700 /etc/meshmc/keyring
gpg --homedir /etc/meshmc/keyring --import publisher.asc
gpg --homedir /etc/meshmc/keyring --edit-key <fpr> trust quit
```

Distributions packaging signed plugins should ship their keyring under
`/etc/meshmc/keyring/` and point the launcher at it via a system-level
`meshmc.cfg` default.

---

## Signature States in the Plugins Dialog

The plugins dialog (Settings → Plugins) renders the verification result in
the **Signature** column. The labels come from `PluginSignature::stateLabel()`:

| Label | `PluginSignatureState` | Meaning |
|---|---|---|
| Not checked | `NotChecked` | Verification did not run (transient) |
| Unsigned | `Absent` | No trailer present |
| Signed (trusted) | `Valid` | Signature verified by a key in the keyring |
| Signed (untrusted key) | `Untrusted` | Signed but the key is not trusted |
| Bad signature | `BadSignature` | Signature did not verify against the payload |
| Malformed signature | `Malformed` | Trailer present but unreadable |
| Verification error | `Error` | GpgME backend failed to run |

The detail panel on the right also shows the signing key fingerprint and
any diagnostic message returned by GpgME.

---

## Inspecting a Trailer Manually

You can validate a trailer outside MeshMC with standard tools:

```bash
# Print the last 12 bytes — should end in 4D 4D 43 53 ("MMCS" little-endian)
tail -c 12 MyPlugin.mmco | xxd

# Compute the signature offset
SIG_SIZE=$(tail -c 12 MyPlugin.mmco | head -c 8 | od -An -tu8 | tr -d ' ')
TOTAL=$(stat -c '%s' MyPlugin.mmco)
PAYLOAD=$((TOTAL - 12 - SIG_SIZE))

# Pull out the payload and signature
head -c "$PAYLOAD" MyPlugin.mmco > payload.bin
tail -c $((SIG_SIZE + 12)) MyPlugin.mmco | head -c "$SIG_SIZE" > sig.asc

# Verify with vanilla gpg
gpg --verify sig.asc payload.bin
```

This is the same path GpgME takes inside `PluginSignature::verify()` — the
only difference is the keyring used.

---

## Troubleshooting

**`Signature could not be verified ... module is not under an OSS license`**

The launcher could not initialise GpgME (no keyring, no engine, or no
public key for the signing key id). For non-OSS modules this is fatal.
Check that GpgME can run at the keyring path stored in
`plugin.signing.keyring_path`.

**`Signed by an untrusted key`**

The signature itself is good, but the public key is not in the launcher's
keyring. Import the publisher's key and mark it ultimately trusted:

```bash
gpg --homedir /etc/meshmc/keyring --import publisher.asc
gpg --homedir /etc/meshmc/keyring --edit-key <fpr> trust quit
```

**`Malformed signature trailer`**

The trailer magic was found but the byte layout could not be parsed — most
often because the file was truncated or another tool appended its own
trailer afterwards. Re-run `scripts/mmco_sign.py` on a freshly built
`.mmco`.

**Bulk signing fails on CI**

`MMCOSign.cmake` calls `gpg --batch --yes` so it never prompts for a
passphrase. Use a `gpg-agent` configuration with `pinentry-mode loopback`
or a key without a passphrase, and ensure the CI runner sees the correct
`GNUPGHOME` or passes `--homedir` explicitly.
