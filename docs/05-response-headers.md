# 05. Response headers

← [04. HWID platform guide](./04-hwid-platform-guide.md) | [Index](./README.md) | Next: [06. Subscription formats →](./06-subscription-formats.md)

Every header Remnawave may set on a successful `GET /<shortUuid>` response, and what the client must do with it. Source of truth: `SubscriptionService.getUserProfileHeadersInfo` in `backend/src/modules/subscription/subscription.service.ts` and `backend/src/modules/subscription/utils/get-user-info.headers.ts`.

For HWID-specific headers see [03. HWID contract §3.4](./03-hwid-contract.md#34-the-six-response-headers). This page covers everything else.

## 5.1. Header reference

| Header | Always present | Value | Notes |
|---|---|---|---|
| `content-type` | Yes | Varies by body format: `application/json` (XRAY_JSON, sing-box), `application/x-yaml` (clash, stash, mihomo), `text/plain` (XRAY_BASE64 and empty-body HWID denials), `text/html` (browser) | Clients should decide parsing strategy from `content-type`, not from a guess. |
| `content-disposition` | Yes | `attachment; filename=<username>` | The user's username for "Save As" dialogs. Clients typically ignore. |
| `support-url` | Yes | A URL the admin set, e.g. `https://t.me/example_support` | Show as a "Get help" button in the client. |
| `profile-title` | Yes | `base64:<utf8-text>` | Display name of the subscription shown in the client's subscription list. Always base64. See §5.2. |
| `profile-update-interval` | Yes | Integer (hours) | Admin-preferred subscription refresh interval. See §5.3. |
| `subscription-userinfo` | Yes | `upload=<b>; download=<b>; total=<b>; expire=<unix>` | Traffic and expiry figures. See §5.6. |
| `announce` | Optional | `base64:<utf8-text>` | Admin announcement. See §5.4. |
| `routing` | Optional (Happ only) | Opaque string | Routing template. Happ-specific; ignore in other clients. |
| `profile-web-page-url` | Optional | URL | The web-page form of the subscription. See §5.5. |
| `subscription-refill-date` | Optional | Integer (unix seconds) | Next traffic refill time. See §5.7. |
| `x-hwid-active`, `x-hwid-limit`, `x-hwid-not-supported`, `x-hwid-max-devices-reached` | Optional | `true` | See [03. HWID contract](./03-hwid-contract.md). |
| *Custom admin headers* | Optional | Arbitrary | Any header configured in `subscriptionSettings.customResponseHeaders`. Admins can inject whatever they want; clients should ignore unknown headers (don't crash). |

### Header casing

Remnawave sends all headers in lowercase. Your HTTP client may or may not preserve case depending on the runtime (OkHttp, `HttpClient`, `uclient-fetch`, etc.). Always access headers case-insensitively.

## 5.2. `profile-title`

```
profile-title: base64:QWxpY2UgUHJv
```

The literal prefix `base64:` is required — the actual payload is standard base64 of UTF-8 bytes. Decoding example: `QWxpY2UgUHJv` → `Alice Pro`.

Template-interpolated on the server. The admin's raw template might be e.g. `{{USERNAME}} Pro` and substitution happens before base64-encoding. As a client you only ever see the resolved string.

```kotlin
// Kotlin
val raw = response.header("profile-title") ?: return null
val encoded = raw.removePrefix("base64:")
val title = String(Base64.decode(encoded, Base64.DEFAULT), Charsets.UTF_8)
```

## 5.3. `profile-update-interval`

```
profile-update-interval: 12
```

Always an integer, in **hours**. Admin-configured. The client SHOULD honor this as the default refresh period — see [09. Client behavior §9.1](./09-client-behavior.md#91-refresh-interval) for how it interacts with our recommended hourly floor.

## 5.4. `announce`

```
announce: base64:UGxlYXNlIHVwZGF0ZSB5b3VyIGFwcC4=
```

- Prefix `base64:` then standard base64 of UTF-8 text. Same decoding as `profile-title`.
- Present in **two distinct scenarios**:
  1. Admin-configured general announcement (`subscriptionSettings.happAnnounce`, historically Happ-only but now sent to all clients).
  2. HWID denial announcement (`subscriptionSettings.hwidSettings.maxDevicesAnnounce`), sent when HWID blocks access.
- When both would apply, the HWID denial message wins.

**UX requirement:** show the decoded text to the user verbatim in a prominent place (toast, dialog, banner). Admins use this channel for urgent messages like "app update required" or "device limit reached — contact support".

## 5.5. `profile-web-page-url`

```
profile-web-page-url: https://sub.example.com/abcd1234
```

The browser-accessible version of the subscription (renders the Remnawave subscription page). Your client may expose it as a **"Open in browser"** link in the subscription details. Never auto-navigate; the URL leaks the `shortUuid` into the user's browser history.

## 5.6. `subscription-userinfo`

Format — a single line of `key=value` pairs separated by `; ` (semicolon + space). This is the de-facto v2ray subscription standard.

```
subscription-userinfo: upload=0; download=12345678; total=107374182400; expire=1798761600
```

Keys:

| Key | Unit | Notes |
|---|---|---|
| `upload` | bytes | **Always `0`** in Remnawave — the panel does not distinguish up from down. Kept for compatibility. |
| `download` | bytes | Bytes used in the current billing period. |
| `total` | bytes | The user's total traffic quota for the period. `0` means unlimited. |
| `expire` | unix seconds | Subscription expiry. **`0` means no expiry** (special case for the server-side "2099 year" sentinel — see `get-user-info.headers.ts`). |

Parsing (Kotlin):

```kotlin
data class Userinfo(val download: Long, val total: Long, val expire: Long)

fun parseUserinfo(header: String): Userinfo {
    val kv = header.split(";")
        .map { it.trim().split("=", limit = 2) }
        .filter { it.size == 2 }
        .associate { it[0].lowercase() to it[1] }

    return Userinfo(
        download = kv["download"]?.toLongOrNull() ?: 0L,
        total    = kv["total"]?.toLongOrNull() ?: 0L,
        expire   = kv["expire"]?.toLongOrNull() ?: 0L,
    )
}
```

**UX rules for the client:**

- Show `downloaded / total` in the subscription card. If `total == 0`, display `downloaded` only (no percentage bar).
- Show `expire` as a human-readable date/time in the user's locale and timezone. If `expire == 0`, display "Never" (or hide the row).
- Do not block the connection preemptively based on these numbers — the server is authoritative and will blackhole the user's Xray outbound from the node side if the quota is exceeded.

## 5.7. `subscription-refill-date`

```
subscription-refill-date: 1801305600
```

Unix seconds. Only present when the user's traffic-limit strategy is `DAY`/`WEEK`/`MONTH` (not `NO_RESET`). It's the timestamp when the traffic counter will reset.

UX: use it to render a "Resets in 3 days 4h" string under the traffic bar. Optional but nice.

## 5.8. `routing` (Happ-only)

```
routing: <opaque string>
```

Only emitted when the request UA is `Happ/...` **and** `subscriptionSettings.happRouting` is configured. Non-Happ clients will never see it. Ignore if you see it.

## 5.9. Custom admin headers

`subscriptionSettings.customResponseHeaders` is a free-form JSON object the admin can set to include arbitrary extra headers in the response. Each value goes through the same `{{...}}` template engine as `profile-title` before being sent.

Known conventions we've seen in the wild (none are required by Remnawave):

- `x-sub-source: remnawave` — admin self-identification.
- `x-policy-version: 2` — admin UI telling the client about routing-policy bumps.

**Rule:** a compliant client ignores unknown headers silently. Never crash or error out on one.

## 5.10. Full example

Request:

```
GET /abcd1234 HTTP/1.1
Host: sub.example.com
User-Agent: v2rayNG/1.10.5
x-hwid: and-b3a1c2d4e5f6078901234567890abcd0
x-device-os: Android
x-ver-os: 14
x-device-model: Google Pixel 8 Pro
```

Response:

```
HTTP/1.1 200 OK
content-type: application/json
content-disposition: attachment; filename=alice
support-url: https://t.me/example_support
profile-title: base64:QWxpY2UgUHJv
profile-update-interval: 12
subscription-userinfo: upload=0; download=12345678; total=107374182400; expire=1798761600
profile-web-page-url: https://sub.example.com/abcd1234
subscription-refill-date: 1798723200
announce: base64:U2VydmVyIG1haW50ZW5hbmNlIG9uIEFwciAyNSBAIDAyOjAwIFVUQy4=
x-hwid-active: true
x-hwid-limit: true
content-length: 8743

{ "log": {...}, "outbounds": [...] }
```

What the client should extract:

| Field | Value |
|---|---|
| Subscription title | `Alice Pro` (decoded from `profile-title`) |
| Refresh interval | 12 hours (from `profile-update-interval`) |
| Traffic used | `12345678` bytes (from `subscription-userinfo.download`) |
| Traffic total | `107374182400` bytes = 100 GiB (from `subscription-userinfo.total`) |
| Expiry | `2027-01-01 00:00:00Z` (from `subscription-userinfo.expire`) |
| Next refill | `2026-07-01 00:00:00Z` (from `subscription-refill-date`) |
| Announcement | `Server maintenance on Apr 25 @ 02:00 UTC.` (decoded from `announce`) |
| HWID enforcement | Active (from `x-hwid-active` / `x-hwid-limit`) |
| Support link | `https://t.me/example_support` |
| Body | XRAY_JSON config to hand to Xray-core |

---

← [04. HWID platform guide](./04-hwid-platform-guide.md) | [Index](./README.md) | Next: [06. Subscription formats →](./06-subscription-formats.md)
