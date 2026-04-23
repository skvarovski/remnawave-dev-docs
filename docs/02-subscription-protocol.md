# 02. Subscription protocol

← [01. Overview](./01-overview.md) | [Index](./README.md) | Next: [03. HWID contract →](./03-hwid-contract.md)

This page describes the **request side** of the subscription endpoint: URL shape, accepted methods, request headers a client must/should send, and how the server picks the response body format. The **response side** is split into two: HWID flags ([03](./03-hwid-contract.md)), profile/userinfo headers ([05](./05-response-headers.md)), and body formats ([06](./06-subscription-formats.md)).

## 2.1. Subscription URL

Every user receives a subscription URL of the form:

```
https://<sub-public-domain>/<shortUuid>
```

- `<sub-public-domain>` — the public subscription host configured on the panel (env `SUB_PUBLIC_DOMAIN`). It is **distinct** from the panel's admin host. Example: `sub.example.com`.
- `<shortUuid>` — URL-safe short identifier for the user, e.g. `abcd1234`.

The server also exposes the same content under `controller=sub`. The full server-route for the subscription is:

```
GET /sub/<shortUuid>
GET /sub/<shortUuid>/<clientType>
```

In practice the public reverse proxy (e.g. Caddy) strips the `/sub` prefix and serves the subscription at the bare path under `<sub-public-domain>`. Treat both forms as equivalent — your client only ever sees the URL the user pasted.

There is **also** an authenticated info endpoint:

```
GET /sub/<shortUuid>/info
```

→ returns `application/json` with user info and a list of links. This is intended for admin tooling (the subscription page uses it). **A subscription client should not call `/info`** — use the bare URL.

## 2.2. Explicit format suffix

A client may force a specific body format by appending a known suffix:

| Suffix | Body format |
|---|---|
| `/json` | XRAY_JSON (Xray-core consumable) |
| `/v2ray-json` | V2Ray-style JSON |
| `/clash` | Clash YAML |
| `/singbox` | sing-box JSON |
| `/mihomo` | Mihomo YAML |
| `/stash` | Stash YAML |

The full list is `REQUEST_TEMPLATE_TYPE` in `backend/libs/contract/constants/subscription-template/template-type/request-template-type.constant.ts`.

> **Recommendation for our forks:**
> - **v2rayNG fork (Android)** and **v2rayN fork (Windows)** — the existing UA already triggers XRAY_JSON via fallback. Don't append a suffix; it would override admin-side rules and break user expectations.
> - **Passwall2 fork (OpenWRT)** — append `/json` explicitly. Without it, the server defaults to XRAY_BASE64 for the Passwall UA, and you would have to parse `vless://` URLs back into JSON yourself.

## 2.3. Request headers — what the client MUST/SHOULD send

### Required

| Header | Why |
|---|---|
| `User-Agent` | Drives Subscription Response Rules. See §2.5 below. Must identify your client (e.g. `v2rayNG/1.10.5`). |

### Required when the panel has HWID enabled

| Header | Description |
|---|---|
| `x-hwid` | Stable per-device identifier. **Required** in the HWID-enabled mode. Without it the server returns an empty body with `x-hwid-not-supported: true`. See [03. HWID contract](./03-hwid-contract.md). |

### Recommended (when HWID is in use)

| Header | Description |
|---|---|
| `x-device-os` | Platform string: `Android`, `iOS`, `Windows`, `OpenWRT`, `Linux`, `macOS`. Free-form; used in the panel UI for device listing. |
| `x-ver-os` | OS version, e.g. `14`, `11.0.22631`, `23.05.3`. |
| `x-device-model` | Marketing name of the device, e.g. `Pixel 8 Pro`, `ThinkPad X1`, `MikroTik hAP ax3`. |

These three are stored in the `hwid_user_devices` table on the server (see `backend/src/modules/hwid-user-devices/entities/hwid-user-device.entity.ts`) and are shown to admins. They do **not** affect access control — only `x-hwid` does.

### Discouraged

- Do not send cookies. The endpoint does not use them; some proxies strip or alter them and you may get inconsistent responses.
- Do not send `Accept-Encoding: br` if your fetcher cannot decode Brotli — the server may compress the response.
- Do not send `Authorization` — the subscription endpoint is unauthenticated by design (the secret is the `<shortUuid>` in the URL). Sending an `Authorization` header has no effect but pollutes proxy caches.

## 2.4. HTTP methods

Only `GET` is supported on the public route. `HEAD` works for header probing but the server still computes the full body internally — do not rely on it for cheap connectivity checks.

## 2.5. Response dispatch (Subscription Response Rules)

The server runs an admin-configurable **Subscription Response Rule (SRR)** engine on every request. Each rule looks at request headers (most commonly `User-Agent`) and decides:

- which body format to return (one of `XRAY_JSON`, `XRAY_BASE64`, `MIHOMO`, `STASH`, `CLASH`, `SINGBOX`, `BROWSER`); or
- to drop the request (`BLOCK` → 403, `STATUS_CODE_404`, `STATUS_CODE_451`, `SOCKET_DROP`).

Source: `backend/src/modules/subscription-response-rules/middleware/response-rules.middleware.ts`, constants in `backend/libs/contract/constants/response-rules/response-rules.contants.ts`.

### Defaults the client should expect

For our three target forks, with default panel settings:

| Client UA | Default response |
|---|---|
| `v2rayNG/<ver>` | `XRAY_BASE64`, but the server **upgrades to XRAY_JSON** when `serveJsonAtBaseSubscription` is on — which is the recommended panel setting. |
| `v2rayN/<ver>` | Same as v2rayNG. |
| `Passwall2/<ver>` (or default Passwall2 UA) | `XRAY_BASE64`. To force JSON, append `/json` to the URL. |
| Any browser-like UA (Mozilla/...) | `BROWSER` → HTML landing page. **Your client must not look like a browser.** |

The XRAY_JSON upgrade for v2rayNG/v2rayN happens because their UA matches the regex `JSON_SUBSCRIPTION_FALLBACK_CLIENTS` in `backend/src/modules/subscription-template/constants/extended-clients.ts`:

```ts
const JSON_SUBSCRIPTION_FALLBACK_CLIENTS = [
    /^[Ss]treisand/,
    /^Happ\//,
    /^INCY\//,
    /^ktor-client/,
    /^V2Box/,
    /^io\.github\.saeeddev94\.xray\//,
    /^v2rayNG\/(\d+\.\d+\.\d+)/,
    /^v2rayN\/(\d+\.\d+\.\d+)/,
];
```

If you change the UA in your fork, **you will fall out of this whitelist** and the server will revert to XRAY_BASE64 for the bare URL. Either:

1. keep the upstream UA verbatim, or
2. send `/json` explicitly, or
3. submit a PR to Remnawave to add your UA regex to `JSON_SUBSCRIPTION_FALLBACK_CLIENTS`.

For our OpenWRT/Passwall2 fork, option (2) is the right choice.

### Extended-client features

A separate, smaller list (`EXTENDED_CLIENTS_REGEXES`, same file) marks "extended" clients. Hosts in the response can be tagged "extended-only" and will be hidden from non-extended clients. Currently extended:

```ts
[/^FlClash ?X\//, /^Flowvy\//, /^prizrak-box\//, /^koala-clash\//, /^Happ\//, /^INCY\//]
```

None of our three forks are on this list. If your fork supports extended-host capabilities, request inclusion via PR.

## 2.6. End-to-end request example (Android v2rayNG fork, HWID enabled)

```bash
curl -i \
  -H "User-Agent: v2rayNG/1.10.5" \
  -H "x-hwid: and-3a9c1e8b7f2d4506" \
  -H "x-device-os: Android" \
  -H "x-ver-os: 14" \
  -H "x-device-model: Pixel 8 Pro" \
  https://sub.example.com/abcd1234
```

A successful response looks like:

```
HTTP/1.1 200 OK
content-type: application/json
content-disposition: attachment; filename=alice
support-url: https://t.me/example_support
profile-title: base64:QWxpY2UgUHJv
profile-update-interval: 12
subscription-userinfo: upload=0; download=12345678; total=107374182400; expire=1798761600
profile-web-page-url: https://sub.example.com/abcd1234
x-hwid-active: true
x-hwid-limit: true

{ "log": {...}, "outbounds": [ ... ] }
```

For the meaning of every response header, see [05. Response headers](./05-response-headers.md).
For the meaning of `x-hwid-active`/`x-hwid-limit`, see [03. HWID contract](./03-hwid-contract.md).

---

← [01. Overview](./01-overview.md) | [Index](./README.md) | Next: [03. HWID contract →](./03-hwid-contract.md)
