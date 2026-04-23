# 03. HWID contract

← [02. Subscription protocol](./02-subscription-protocol.md) | [Index](./README.md) | Next: [04. HWID platform guide →](./04-hwid-platform-guide.md)

This page defines the **exact wire contract** between a client and a Remnawave panel for HWID device limiting. For **how** to generate the HWID on each target platform, see [04. HWID platform guide](./04-hwid-platform-guide.md).

## 3.1. Why HWID exists

By default a subscription URL is a bearer secret — anyone who has it can use it. Admins often want to cap the number of devices that share one subscription (e.g. "one plan = 3 devices"). Remnawave implements this with a device identity that the **client commits to** via a header on every subscription request.

Key property of the scheme: **it is cooperative.** The server trusts what the client says. A malicious client can simply pick a new HWID each time. HWID limiting therefore protects against *casual sharing* (copy-paste the URL to a friend), not against a determined attacker.

The upside is that the server side is simple, stateless per-request, and does not require TLS fingerprinting or OS-level attestation.

## 3.2. The four request headers

Source: `backend/src/common/utils/extract-hwid-headers/extract-hwid-headers.util.ts`.

| Header | Type | Required | Description |
|---|---|---|---|
| `x-hwid` | string | **Yes** (when HWID enabled on server) | Opaque, stable, per-device identifier. See §3.5 for format rules. |
| `x-device-os` | string | No | Platform label. Recommended values: `Android`, `iOS`, `Windows`, `macOS`, `Linux`, `OpenWRT`. |
| `x-ver-os` | string | No | Human-readable OS version, e.g. `14`, `11.0.22631`, `23.05.3`. |
| `x-device-model` | string | No | Marketing device name, e.g. `Pixel 8 Pro`, `MikroTik hAP ax3`. |

The server also reads `user-agent` and stores it alongside the device record — but `user-agent` is part of the regular HTTP contract, you do not send it "for HWID".

## 3.3. Server-side algorithm

Source: `SubscriptionService.checkHwidDeviceLimit` in `backend/src/modules/subscription/subscription.service.ts`.

Given a request:

1. The server loads `hwidSettings` (global, or overridden per External Squad). Fields: `enabled`, `fallbackDeviceLimit`, `maxDevicesAnnounce`. See `backend/libs/contract/models/subscription-settings/hwid-settings.schema.ts`.
2. If `hwidSettings.enabled === false` — the subscription is served normally. The server still *records* the device (upsert) if `x-hwid` is present, purely for stats. No enforcement.
3. If `hwidSettings.enabled === true`:
   - If the user's personal field `user.hwidDeviceLimit === 0` — **this user is exempt from HWID enforcement** (bypass). The device is still recorded. Server sets `x-hwid-limit: true` but **not** `x-hwid-active: true` (see §3.4.1 for why this matters).
   - If `x-hwid` is missing — **deny**: return empty body, `x-hwid-not-supported: true`, plus (optionally) a remarks fallback body (see §3.6).
   - If `(x-hwid, userUuid)` already exists in `hwid_user_devices` — **allow**, update `updatedAt`.
   - Otherwise, count existing devices for this user. Effective limit = `user.hwidDeviceLimit ?? hwidSettings.fallbackDeviceLimit`.
   - If `count >= limit` — **deny**: return empty body, `x-hwid-max-devices-reached: true`.
   - Else — insert new device, **allow**.

> **Bypass note (`hwidDeviceLimit === 0`).** In code, `0` is a magic value meaning "never enforce for this user". `null` means "use fallback". Admins configure this per user in the panel.

## 3.4. The six response headers

### 3.4.1. Always present when HWID is active

| Header | Value | Meaning |
|---|---|---|
| `x-hwid-active` | `true` | Appears when the panel side enforces HWID for this request. Absent when HWID is disabled *or* when the user is on the `hwidDeviceLimit === 0` bypass. |
| `x-hwid-limit` | `true` | Backward-compat flag for **v2rayTun**. Appears whenever HWID is enabled in settings, even for users on bypass. Treat it as equivalent to `x-hwid-active` for any new client. |

### 3.4.2. Present only on denial

| Header | Value | Meaning |
|---|---|---|
| `x-hwid-not-supported` | `true` | The server would have enforced HWID for this request, but no `x-hwid` header was sent. The body is empty (or contains custom remarks — see §3.6). |
| `x-hwid-max-devices-reached` | `true` | This user has reached their device cap. The body is empty (or contains custom remarks). |

### 3.4.3. Optional advisory

| Header | Value | Meaning |
|---|---|---|
| `announce` | `base64:<utf8-text>` | Admin-configured message, base64-encoded. Displayed by supporting clients on denial. Always base64 — decode before showing. See [05. Response headers §5.4](./05-response-headers.md#54-announce). |

### 3.4.4. Client decision matrix

A compliant client reads the combination of flags and reacts as follows:

| `x-hwid-active` | `x-hwid-not-supported` | `x-hwid-max-devices-reached` | HTTP body | What the client should do |
|---|---|---|---|---|
| absent | — | — | valid | HWID disabled server-side. Apply config. Still include `x-hwid` on future requests so the server can populate stats. |
| `true` | — | — | valid | HWID enforced and this device is registered. Apply config. |
| `true` | `true` | — | empty or remarks | **Our client should never see this.** It means we did not send `x-hwid`. Bug — fix the client. |
| `true` | — | `true` | empty or remarks | Device cap reached. Surface to user with the `announce` text if present. See [08. Error handling §8.3](./08-error-handling.md#83-hwid-blocking). |
| absent | — | — | `404`, `403`, `451` | Response-rule rejection or user not found. See [08](./08-error-handling.md). |

## 3.5. HWID format rules

The server treats `x-hwid` as an **opaque string**. There is no length or character-set validation beyond "must be a non-empty string" (see the Prisma model `HwidUserDevices` in `backend/prisma/schema.prisma`). But for operability and sanity, **your client should conform to the following conventions**:

| Rule | Rationale |
|---|---|
| ASCII only. No spaces or HTTP-special characters (`,`, `;`, `\`, `"`, `\r`, `\n`). | HTTP header value hygiene. |
| Recommended length: **32–64 chars**. | Long enough to be unique per-device; short enough to fit in admin UI tables. |
| Recommended form: **hex or base64url**. | Readable in admin panel; no escaping needed. |
| Recommended: prefix with a platform marker, e.g. `and-…`, `win-…`, `owrt-…`. | Admins can eyeball device platform. |
| Stable across the **lifetime of the client install**. | Otherwise the user silently consumes multiple device slots. |
| Ideally stable across **reinstalls on the same device** (see §3.7). | Prevents trivial evasion of device bans. |
| **Never** a raw OS identifier (`Android ID`, `IMEI`, MAC). | Privacy. Always hash with a per-app salt. See [04. HWID platform guide](./04-hwid-platform-guide.md). |

## 3.6. Custom remarks fallback

If the admin has `subscriptionSettings.isShowCustomRemarks = true` **and** HWID denial happens, the server does not return an empty body. Instead it returns a small subscription body containing **informational "remark" entries** — fake proxy entries with human-readable names like `⛔ HWID limit reached, contact support`. These are meant to surface to the user inside the client's server list.

As a client dev you don't need to special-case this: the response body will be valid for the chosen format (XRAY_JSON, XRAY_BASE64, etc.) and parse normally — the "servers" inside it just have descriptive names and no usable transport. Render them as-is; the `announce` header is the primary UX signal.

## 3.7. Persistence across reinstalls (recommendation)

The panel does not mandate it, but **we strongly recommend** that the HWID survives an app reinstall on the same device. Without persistence, any user can "gain a new device slot" by uninstalling and reinstalling, defeating the purpose of the feature.

Concrete strategies per platform are in [04. HWID platform guide](./04-hwid-platform-guide.md). Summary:

- **Android** — derive from `Settings.Secure.ANDROID_ID` (survives app reinstall; resets on factory reset).
- **Windows** — derive from `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid` (survives app reinstall; changes only on OS reinstall).
- **OpenWRT** — derive from `/etc/machine-id` + primary WAN MAC (stable across firmware upgrades that preserve overlay).

The implementing client team decides how far to push persistence vs. UX (e.g. whether to warn the user after a factory reset that they are now a "new device"). What must never happen is a fresh HWID on every app launch.

## 3.8. Full examples

### 3.8.1. Happy path — HWID enforced, device already known

```
$ curl -i \
    -H 'User-Agent: v2rayN/7.12.5' \
    -H 'x-hwid: win-b7d4e3f9a6c2510' \
    -H 'x-device-os: Windows' \
    -H 'x-ver-os: 11.0.22631' \
    -H 'x-device-model: ThinkPad X1 Carbon' \
    https://sub.example.com/abcd1234
HTTP/1.1 200 OK
content-type: application/json
x-hwid-active: true
x-hwid-limit: true
profile-title: base64:QWxpY2UgUHJv
...

{ "log": {...}, "outbounds": [...] }
```

### 3.8.2. Denial — missing `x-hwid`

```
$ curl -i \
    -H 'User-Agent: v2rayN/7.12.5' \
    https://sub.example.com/abcd1234
HTTP/1.1 200 OK
content-type: text/plain
x-hwid-active: true
x-hwid-not-supported: true
x-hwid-limit: true
announce: base64:UGxlYXNlIHVwZGF0ZSB5b3VyIGFwcC4=

(empty body, or minimal remarks subscription)
```

> **Note:** the HTTP status is **200**, not 4xx. The documentation historically said "404" because earlier versions did 404; since 2.7.x it is 200 with empty body + headers. A well-written client must use the headers to decide, not the status code.

### 3.8.3. Denial — device limit reached

```
HTTP/1.1 200 OK
content-type: application/json
x-hwid-active: true
x-hwid-max-devices-reached: true
x-hwid-limit: true
announce: base64:WW91IHJlYWNoZWQgdGhlIDMtZGV2aWNlIGxpbWl0LiBEZWxldGUgYSBkZXZpY2UgaW4gdGhlIHBhbmVsLg==
```

Body contains a minimal "remarks" subscription if `isShowCustomRemarks` is set; empty otherwise.

### 3.8.4. HWID disabled server-side

```
HTTP/1.1 200 OK
content-type: application/json
(no x-hwid-* headers)

{ "log": {...}, "outbounds": [...] }
```

The client should still have sent `x-hwid`; the server silently recorded the device for stats.

## 3.9. Implementation checklist

For your fork to be a good HWID citizen, verify all of the following:

- [ ] Client generates an HWID **once**, at first launch, and caches it in a persistent secure store (see [04](./04-hwid-platform-guide.md)).
- [ ] Client sends `x-hwid` (and, when available, `x-device-os`, `x-ver-os`, `x-device-model`) on **every** subscription request.
- [ ] Client reads `x-hwid-not-supported` / `x-hwid-max-devices-reached` in the response and shows a dedicated error UI (not a generic "connection failed").
- [ ] Client decodes `announce: base64:...` and displays the UTF-8 message to the user on HWID denial.
- [ ] Client never regenerates the HWID on its own (no "rotation on error", no "new per-subscription").
- [ ] Client does not expose the HWID value to the user in the normal UI (optional "copy for support" button in an Advanced view is fine).
- [ ] HWID is persisted at a scope the user cannot accidentally reset via "clear app data" (e.g. on Android, store in `EncryptedSharedPreferences` **backed by the Keystore alias** — or use `Settings.Secure.ANDROID_ID` on the fly — both survive "clear data").
- [ ] OpenWRT build uses one HWID per router (not per LAN host).

---

← [02. Subscription protocol](./02-subscription-protocol.md) | [Index](./README.md) | Next: [04. HWID platform guide →](./04-hwid-platform-guide.md)
