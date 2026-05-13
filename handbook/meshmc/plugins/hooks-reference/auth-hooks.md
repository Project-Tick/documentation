# Authentication Hooks

> `MMCO_HOOK_AUTH_REQUEST` · `MMCO_HOOK_SESSION_FILL`

Authentication hooks are the foundation for **plugin-driven auth providers** —
Drasl, Ely.by, LittleSkin, authlib-injector-compatible Yggdrasil servers, and
any custom flow that needs to replace the Mojang services without forking the
launcher.

The pair works at two distinct layers:

| Hook | Layer | What it lets you do |
|---|---|---|
| [`MMCO_HOOK_AUTH_REQUEST`](#mmco_hook_auth_request) | Network — `AuthRequest` | Observe / rewrite / cancel **every** outbound auth HTTP call before it leaves the launcher. |
| [`MMCO_HOOK_SESSION_FILL`](#mmco_hook_session_fill) | Launch — `LaunchController` | Overwrite the `AuthSession` the JVM receives (access token, UUID, user type, signed texture properties, …) right before the launch task is built. |

A typical third-party-auth plugin registers **both** hooks: `AUTH_REQUEST`
redirects Mojang URLs to the alternative auth server during sign-in, and
`SESSION_FILL` swaps in the alternative server's credentials at launch time.

---

## `MMCO_HOOK_AUTH_REQUEST`

### Summary

| Property | Value |
|---|---|
| **Constant** | `MMCO_HOOK_AUTH_REQUEST` |
| **Hex value** | `0x0800` |
| **Payload** | `MMCOAuthRequestEvent*` |
| **Cancellable** | **Yes** (non-zero return aborts the network request) |
| **Thread** | Main (GUI) thread |
| **Fires** | Once per outbound auth HTTP request, right before the `QNetworkAccessManager` call is dispatched. |
| **Available since** | ABI version 2 |

### When it fires

Dispatched from `launcher/minecraft/auth/AuthRequest.cpp` for **both** GET and
POST helpers — `AuthRequest::get()` and `AuthRequest::post()` — immediately
after `setup()` has assembled the `QNetworkRequest` and before the network
manager actually sends it. That covers every step a Mojang sign-in walks
through (device-code start, token exchange, XBL, XSTS, profile fetch) as well
as every refresh that happens later.

**Exact dispatch site** — `AuthRequest.cpp`:

```cpp
void AuthRequest::get(const QNetworkRequest& req, int timeout)
{
    setup(req, QNetworkAccessManager::GetOperation);

    /* Let MMCO plugins observe / rewrite / cancel the request. */
    if (dispatchAuthRequestHook(request_, QByteArray(), "GET")) {
        error_ = QNetworkReply::ProtocolUnknownError;
        errorString_ = QStringLiteral("AuthRequest cancelled by plugin");
        QTimer::singleShot(0, this, [this]() {
            emit finished(error_, QByteArray(),
                          QList<QNetworkReply::RawHeaderPair>{});
        });
        return;
    }

    reply_ = APPLICATION->network()->get(request_);
    /* … */
}
```

The `POST` overload follows the same shape but also forwards the request body
to the hook so plugins can inspect (or sign) the payload.

At the point the hook fires:

- `request_` already has its URL, default headers, and content type set.
- The reply object has **not** been created yet.
- No bytes have been transmitted — a redirect or cancellation here is free.

### Cancellation

Returning **non-zero** from any callback in the chain aborts the request:

- `dispatchAuthRequestHook()` returns `true` to the caller.
- `AuthRequest` flips `error_` to `QNetworkReply::ProtocolUnknownError` and
  emits `finished()` asynchronously (`QTimer::singleShot(0, …)`) so the
  calling `AuthStep` observes a normal failure path.
- The calling `AuthStep` fails, and the surrounding `AccountTask` enters its
  error state.
- Subsequent callbacks in the chain are **not** called (standard MMCO
  short-circuit semantics).

Returning **zero** lets the request proceed — with any mutations (redirect URL,
extra headers) applied.

### Payload — `MMCOAuthRequestEvent`

#### Declaration (from `PluginHooks.h`)

```cpp
struct MMCOAuthRequestEvent {
    /* ── Read-only request snapshot ─────────────────────────────── */
    const char* url;    /* Effective URL of the in-flight request    */
    const char* method; /* "GET", "POST", "DELETE", "PUT", …         */
    const char* body;   /* POST body (UTF-8 if textual; may be raw   *
                         * bytes — see body_size). NULL for GETs.    */
    int body_size;      /* Length of body in bytes. 0 for GETs.      */

    /* ── Mutable response slots ─────────────────────────────────── */

    /* Set to a non-null UTF-8 string to rewrite the request URL
     * before it is sent. NULL means "no redirect". The host copies
     * the value; you may free or reuse the memory after this call. */
    const char* redirect_url;

    /* ── Header injection helper ────────────────────────────────── */

    /* Opaque handle the plugin passes to add_header(). The host
     * uses this to identify which in-flight request to mutate. */
    void* request_handle;

    /* Add an HTTP header to the in-flight request.  key and value
     * must be UTF-8 NUL-terminated. Returns 0 on success. The host
     * copies both strings internally. */
    int (*add_header)(void* request_handle, const char* key, const char* value);
};
```

#### Field reference

| Field | Direction | Type | Nullable | Description |
|---|---|---|---|---|
| `url` | in | `const char*` | No | The effective URL the launcher is about to call. Use this to pattern-match Mojang endpoints (`login.live.com`, `api.minecraftservices.com`, `user.auth.xboxlive.com`, etc.). |
| `method` | in | `const char*` | No | The HTTP verb. Currently always `"GET"` or `"POST"` — the auth flow does not use `PUT` / `DELETE`. |
| `body` | in | `const char*` | Yes | The POST body. `NULL` for GET requests. Treat as raw bytes: most Mojang endpoints send JSON, but the XBL flow uses URL-encoded form data. |
| `body_size` | in | `int` | n/a | Number of bytes in `body`. Zero for GETs. |
| `redirect_url` | out | `const char*` | Yes | Set to a non-`NULL` UTF-8 string to rewrite the request URL. Leave `NULL` to keep the original URL. The host parses the value through `QUrl::fromUserInput()` and silently ignores it if invalid. |
| `request_handle` | in (opaque) | `void*` | No | Cookie identifying the in-flight `QNetworkRequest`. Plugins do not dereference it — pass it through to `add_header`. |
| `add_header` | in (function ptr) | `int (*)(void*, const char*, const char*)` | No | Callable that appends a raw HTTP header to the request. Returns 0 on success, negative on argument errors. |

#### Memory model

| Property | Detail |
|---|---|
| **Allocator** | Launcher — stack-allocated inside `dispatchAuthRequestHook()`. |
| **String backing** | A single `QByteArray urlUtf8` local; `body` aliases the caller's `QByteArray` (not copied). |
| **Lifetime** | All read-only pointers are valid only for the duration of the callback. Plugins **must copy** any value they want to keep. |
| **Header sidecar** | `request_handle` points to an internal `HeaderCtx` whose `QNetworkRequest*` lives for the lifetime of the `AuthRequest`. Do not retain it past the callback — call `add_header` synchronously. |

### Use cases

- **URL rewriting** — swap `https://api.minecraftservices.com/...` for
  `https://drasl.example.com/api/...` to point Mojang-shaped requests at an
  alternative Yggdrasil server.
- **Bearer / signature headers** — sign every auth request with an HMAC the
  third-party provider requires.
- **Telemetry / debugging** — log all outbound auth traffic (URL + body size,
  never the body!) without modifying the request.
- **Hard cancellation** — refuse to talk to Mojang at all when the user has
  opted into an offline-only mode.

### Example — Redirect Mojang auth to an Ely.by-compatible server

```cpp
static MMCOContext* g_ctx = nullptr;

static int on_auth_request(void* mh, uint32_t hook_id,
                           void* payload, void* ud)
{
    auto* ev = static_cast<MMCOAuthRequestEvent*>(payload);
    if (!ev || !ev->url) return 0;

    /* Match Mojang's authserver / sessionserver hosts and redirect
     * them at the alternate provider. Anything else (XBL, MSA login)
     * passes through unchanged. */
    static const char* MOJANG = "https://authserver.mojang.com/";
    static const char* ELY    = "https://authserver.ely.by/";

    if (std::strncmp(ev->url, MOJANG, std::strlen(MOJANG)) == 0) {
        /* Build the rewritten URL into a thread-local buffer so the
         * pointer survives long enough for the host to copy it. */
        thread_local std::string buf;
        buf  = ELY;
        buf += ev->url + std::strlen(MOJANG);
        ev->redirect_url = buf.c_str();

        /* Ely.by ignores Mojang's "Bearer" tokens — drop the default
         * auth header and substitute an x-api-key the user configured
         * through the plugin's settings page. */
        ev->add_header(ev->request_handle, "Authorization", "");
        ev->add_header(ev->request_handle, "X-Ely-Token",
                       /* from settings: */ "abc123");
    }
    return 0;
}

extern "C" int mmco_init(MMCOContext* ctx)
{
    g_ctx = ctx;
    ctx->hook_register(ctx->module_handle, MMCO_HOOK_AUTH_REQUEST,
                       on_auth_request, nullptr);
    return 0;
}
```

> Note: never log `ev->body`. The body for refresh-token exchanges contains
> the user's long-lived refresh token in plaintext.

---

## `MMCO_HOOK_SESSION_FILL`

### Summary

| Property | Value |
|---|---|
| **Constant** | `MMCO_HOOK_SESSION_FILL` |
| **Hex value** | `0x0801` |
| **Payload** | `MMCOSessionFillEvent*` |
| **Cancellable** | **No** (return value is ignored; mutations always apply) |
| **Thread** | Main (GUI) thread |
| **Fires** | Once per launch attempt, after `MinecraftAccount::fillSession()` and before the launch task is built. |
| **Available since** | ABI version 2 |

### When it fires

Dispatched from `LaunchController::login()` immediately after the resolved
`MinecraftAccount` populates the `AuthSession` with its host defaults, and
before the surrounding switch on `accountState()` decides whether the launch
is online or offline.

**Exact dispatch site** — `LaunchController.cpp`:

```cpp
m_session->wants_online = m_online;
m_accountToUse->fillSession(m_session);

/* MMCO plugin hook: let plugins overwrite the freshly-filled
 * session with custom auth-provider data. */
if (APPLICATION->pluginManager()) {
    const QByteArray accIdUtf8 = m_accountToUse->internalId().toUtf8();
    const QByteArray curName = m_session->player_name.toUtf8();
    const QByteArray curUuid = m_session->uuid.toUtf8();
    const QByteArray curType = m_session->user_type.toUtf8();

    MMCOSessionFillEvent fillEv{};
    fillEv.account_id          = accIdUtf8.constData();
    fillEv.account_is_msa      = m_accountToUse->isMSA() ? 1 : 0;
    fillEv.wants_online        = m_session->wants_online ? 1 : 0;
    fillEv.current_player_name = curName.constData();
    fillEv.current_uuid        = curUuid.constData();
    fillEv.current_user_type   = curType.constData();
    /* overwrite_* and extra_user_properties default to nullptr */

    APPLICATION->pluginManager()->dispatchHook(
        MMCO_HOOK_SESSION_FILL, &fillEv);

    /* Apply every non-null overwrite back onto m_session … */
}
```

After all callbacks run, the host walks the payload and assigns any non-`NULL`
`overwrite_*` strings back onto `m_session`. `extra_user_properties`, if set,
replaces `m_session->user_properties` (see [User properties](#user-properties)).

At the point the hook fires:

- The session's `wants_online`, `client_token`, and host-default identity
  fields have been populated by `fillSession()`.
- The `AccountState` switch has **not** run yet — the plugin's overwrites
  feed into that switch as if they were the original values.
- The launch task has **not** been constructed.

### Cancellation

This hook is **non-cancellable**. The return value of every callback is
ignored; mutations always apply. The chain still runs in registration order,
and later callbacks see the cumulative state — i.e. the second callback's
`current_*` snapshot fields stay frozen at the host defaults, but it can read
back the first callback's `overwrite_*` slots through the payload pointer.

If multiple callbacks set the same `overwrite_*` field, **the last writer
wins**. There is no merge semantics for strings.

### Payload — `MMCOSessionFillEvent`

#### Declaration (from `PluginHooks.h`)

```cpp
struct MMCOSessionFillEvent {
    /* ── Read-only context ──────────────────────────────────────── */
    const char* account_id;   /* internal id of the resolved account */
    int account_is_msa;       /* 1 if MSA, 0 if offline              */
    int wants_online;         /* 1 if user requested online launch   */

    /* ── Read-only current session view (host defaults) ─────────── */
    const char* current_player_name;
    const char* current_uuid;
    const char* current_user_type;

    /* ── Mutable overwrites (all optional; NULL = no change) ───── */
    const char* overwrite_access_token;
    const char* overwrite_session;   /* "token:<at>:<uuid>" format  */
    const char* overwrite_player_name;
    const char* overwrite_uuid;
    const char* overwrite_user_type; /* "mojang" / "legacy" / custom */
    const char* overwrite_client_token;

    /* ── User-properties append ─────────────────────────────────── *
     * Comma-separated key=value pairs, or a JSON object literal —
     * the host appends them to AuthSession::user_properties verbatim.
     * NULL means "no properties to add". */
    const char* extra_user_properties;
};
```

#### Field reference

| Field | Direction | Type | Description |
|---|---|---|---|
| `account_id` | in | `const char*` | The account's launcher-internal id (`MinecraftAccount::internalId()`). Stable across launcher restarts; use this to scope per-account settings (e.g. "only redirect when this MSA was tagged drasl"). |
| `account_is_msa` | in | `int` (0/1) | Whether the resolved account is a Microsoft account. Offline accounts are `0`. |
| `wants_online` | in | `int` (0/1) | Whether the user asked for an online launch. Offline launches still call this hook so plugins can adjust user-properties for skins/capes that work offline. |
| `current_player_name` | in | `const char*` | The player name `fillSession()` chose. Read-only. |
| `current_uuid` | in | `const char*` | The UUID `fillSession()` chose. Read-only. |
| `current_user_type` | in | `const char*` | The Mojang "user type" string (`"mojang"`, `"legacy"`, `"msa"`, …). Read-only. |
| `overwrite_access_token` | out | `const char*` | Replace `AuthSession::access_token`. Most plugin auth flows hand out their own token here. |
| `overwrite_session` | out | `const char*` | Replace `AuthSession::session`. The Mojang JVM args expect the format `"token:<access_token>:<uuid>"`; the launcher does **not** rebuild this from the fields above. |
| `overwrite_player_name` | out | `const char*` | Replace `AuthSession::player_name`. |
| `overwrite_uuid` | out | `const char*` | Replace `AuthSession::uuid`. Must be a UUID string with or without dashes. |
| `overwrite_user_type` | out | `const char*` | Replace `AuthSession::user_type`. Set to `"mojang"` for authlib-injector-style providers that emulate the legacy Mojang protocol. |
| `overwrite_client_token` | out | `const char*` | Replace `AuthSession::client_token`. Most providers ignore this; leave `NULL` unless your auth server requires a specific value. |
| `extra_user_properties` | out | `const char*` | Replace `AuthSession::user_properties` verbatim. See below. |

#### Memory model

| Property | Detail |
|---|---|
| **Allocator** | Launcher — stack-allocated in `LaunchController::login()`. |
| **String backing** | Four `QByteArray` locals (`accIdUtf8`, `curName`, `curUuid`, `curType`) backing the read-only fields. |
| **Lifetime** | Read-only pointers valid only for the duration of the callback chain. |
| **Ownership of overwrites** | Plugin retains ownership of every `overwrite_*` string. The host converts each one through `QString::fromUtf8()`, which copies internally — you may free or reuse the memory once `dispatchHook()` returns. |

### User properties

`AuthSession::user_properties` is a new field added alongside this hook (see
`AuthSession.h`):

```cpp
/*
 * Optional user properties payload, populated by plugins through
 * MMCO_HOOK_SESSION_FILL. Expected to be either:
 *   - a JSON object literal (e.g. `{"textures":["..."]}`); or
 *   - empty (the default).
 *
 * Consumed by serializeUserProperties() when building the JVM
 * command line. authlib-injector and Yggdrasil-compatible servers
 * use this slot to ship things like signed cape/skin texture URLs.
 */
QString user_properties;
```

The field flows into the JVM through `AuthSession::serializeUserProperties()`,
which now passes the plugin payload through as-is when it parses as a valid
JSON object, and falls back to the empty `{}` default otherwise — so a
malformed payload never breaks a launch.

> The `extra_user_properties` field is misleadingly named: setting it
> **replaces** `user_properties`, it does not append. Pre-existing properties
> from the host are always empty in the current launcher, so the practical
> distinction is invisible — but be aware if you're chaining multiple plugins
> that both want to write user properties.

### Use cases

- **Third-party auth providers** — set `overwrite_access_token`,
  `overwrite_uuid`, `overwrite_user_type = "mojang"` after a custom sign-in
  flow.
- **Signed textures (authlib-injector)** — fill `extra_user_properties` with a
  JSON object containing the `textures` claim the Yggdrasil server signed.
- **Display aliases** — overwrite `player_name` so the JVM sees the alias the
  user prefers on the alt server, without re-renaming the underlying account.
- **Per-account routing** — read `account_id` and `account_is_msa` to decide
  whether to intervene at all (e.g. only redirect for MSA accounts the user
  explicitly tagged "use drasl").

### Example — Inject an authlib-injector session

```cpp
struct DraslSession {
    std::string access_token;
    std::string uuid;
    std::string player_name;
    std::string textures_json;  /* pre-built JSON object literal */
};

static DraslSession* lookup_drasl_session(const char* account_id);

static int on_session_fill(void* mh, uint32_t hook_id,
                           void* payload, void* ud)
{
    auto* ev = static_cast<MMCOSessionFillEvent*>(payload);
    if (!ev || !ev->account_id) return 0;

    DraslSession* s = lookup_drasl_session(ev->account_id);
    if (!s) return 0;          /* not our account → pass through */

    ev->overwrite_access_token = s->access_token.c_str();
    ev->overwrite_uuid         = s->uuid.c_str();
    ev->overwrite_player_name  = s->player_name.c_str();
    ev->overwrite_user_type    = "mojang";     /* authlib-injector convention */

    /* "token:<at>:<uuid>" — the launcher does not rebuild this from
     * the fields above; we have to spell it out ourselves. */
    thread_local std::string session;
    session  = "token:";
    session += s->access_token;
    session += ":";
    session += s->uuid;
    ev->overwrite_session = session.c_str();

    /* {"textures":[{"Value":"…base64…","Signature":"…"}]} */
    ev->extra_user_properties = s->textures_json.c_str();

    return 0;
}

extern "C" int mmco_init(MMCOContext* ctx)
{
    ctx->hook_register(ctx->module_handle, MMCO_HOOK_SESSION_FILL,
                       on_session_fill, nullptr);
    return 0;
}
```

---

## End-to-end pattern — building a third-party auth provider

The two hooks compose into a complete sign-in + launch flow. A typical
custom-auth plugin layers responsibilities like this:

```
   ┌─────────────────────────────────────────────────────────┐
   │ 1. Sign-in (plugin's own settings page)                 │
   │    • Plugin shows a form, talks to the alt server's     │
   │      /auth endpoint directly, stashes the access token  │
   │      and refresh token in plugin storage keyed by       │
   │      MinecraftAccount::internalId().                    │
   └────────────────────────┬────────────────────────────────┘
                            │
                            ▼
   ┌─────────────────────────────────────────────────────────┐
   │ 2. Token refresh (MMCO_HOOK_AUTH_REQUEST, 0x0800)       │
   │    • While the launcher is doing its normal Mojang      │
   │      flow, intercept the outbound URL.                  │
   │    • Rewrite api.minecraftservices.com → drasl.x        │
   │    • Inject X-Custom-Token header.                      │
   │    • Return 0 (allow).                                  │
   └────────────────────────┬────────────────────────────────┘
                            │
                            ▼
   ┌─────────────────────────────────────────────────────────┐
   │ 3. Launch session (MMCO_HOOK_SESSION_FILL, 0x0801)      │
   │    • LaunchController has built the default session.    │
   │    • Plugin overwrites access_token / uuid /            │
   │      player_name / session / user_type.                 │
   │    • Plugin sets extra_user_properties for textures.    │
   └────────────────────────┬────────────────────────────────┘
                            │
                            ▼
   ┌─────────────────────────────────────────────────────────┐
   │ 4. JVM launch                                           │
   │    • AuthSession::serializeUserProperties() emits the   │
   │      plugin-provided JSON straight into the command     │
   │      line. authlib-injector-aware servers accept the    │
   │      signed textures and the player is in.              │
   └─────────────────────────────────────────────────────────┘
```

The Mojang sign-in UI in `AccountListPage` is reused as-is — the plugin never
draws its own account list — and the launcher's JVM-launch code does not need
to know that anything non-standard is happening. The two hooks are the **only**
seam, which is what makes the whole feature work without touching launcher
source.

---

## Cross-references

- [Hooks Reference — README](README.md) for dispatch semantics, registration,
  and the cancellation model shared by every hook.
- [Application hooks](app-hooks.md) for `MMCO_HOOK_APP_INITIALIZED` — useful
  to grab `MMCOContext*` early so the auth hooks can call `setting_get` /
  `setting_set` to persist provider URLs and tokens.
- [`AuthSession.h`](../../../../../meshmc/launcher/minecraft/auth/AuthSession.h)
  for the full layout of the session the JVM receives.
- [`AuthRequest.cpp`](../../../../../meshmc/launcher/minecraft/auth/AuthRequest.cpp)
  for the exact dispatch wiring of `MMCO_HOOK_AUTH_REQUEST`.
- [`LaunchController.cpp`](../../../../../meshmc/launcher/LaunchController.cpp)
  for the dispatch wiring of `MMCO_HOOK_SESSION_FILL` and the apply-overwrites
  loop.
