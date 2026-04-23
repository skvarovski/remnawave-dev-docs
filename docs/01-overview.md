# 01. Overview and fork map

← [Index](./README.md) | Next: [02. Subscription protocol →](./02-subscription-protocol.md)

## What this document is

A complete contract specification for **subscription clients** that talk to a **Remnawave** panel. The reader is expected to ship a downstream Xray-core based client and to integrate it correctly with Remnawave's subscription endpoint, with **HWID device limiting** working end-to-end.

## What is Remnawave

**Remnawave** is a proxy management system built on top of **Xray-core**. A Remnawave deployment consists of:

- a **panel/backend** (NestJS, PostgreSQL) — manages users, hosts, configs, subscriptions;
- one or more **nodes** — wrap an Xray-core process and apply configs from the panel via the panel's internal API;
- a **subscription endpoint** (served by the backend on a separate public domain) — the only piece a client app talks to.

For a client developer, only the **subscription endpoint** matters. Everything you need is described in this document.

## What is delivered to the client

The client makes one HTTP request to a **subscription URL** that the user (or their provider) gives them. The server returns:

- **a body** with proxy configurations in one of several formats (XRAY_JSON, base64-encoded XRAY links, Clash YAML, sing-box JSON, Mihomo, Stash);
- **HTTP response headers** describing the user profile (expiry, traffic, support URL, profile title, etc.) and the HWID enforcement state.

Which body format the server returns is decided by **Subscription Response Rules (SRR)** — a server-side rule engine that matches the request's `User-Agent` (and other headers) against admin-configured patterns. Clients can also force a format via a URL suffix (`/json`, `/clash`, `/singbox`, `/mihomo`, `/stash`, `/v2ray-json`).

See [02. Subscription protocol](./02-subscription-protocol.md) for the full request/response dispatch.

## Target client fork map

The following table is the source of truth for client identity and what needs to change in each fork.

| Target client | Upstream | Fork purpose | User-Agent (sent to server) | Already in JSON-fallback whitelist? |
|---|---|---|---|---|
| **Android** | [`2dust/v2rayNG`](https://github.com/2dust/v2rayNG) | Add HWID support | `v2rayNG/<version>` (unchanged) | ✅ Yes (`/^v2rayNG\/(\d+\.\d+\.\d+)/`) |
| **Windows** | [`2dust/v2rayN`](https://github.com/2dust/v2rayN) | Add HWID support | `v2rayN/<version>` (unchanged) | ✅ Yes (`/^v2rayN\/(\d+\.\d+\.\d+)/`) |
| **OpenWRT** | [`Openwrt-Passwall/openwrt-passwall2`](https://github.com/Openwrt-Passwall/openwrt-passwall2) | Add HWID support; one router = one HWID | `Passwall2/<version>` (or as set by upstream) | ❌ Not in `JSON_SUBSCRIPTION_FALLBACK_CLIENTS` — server will return XRAY_BASE64 by default |
| (Optional) Happ | [happ.su](https://happ.su) | Already supports HWID end-to-end | `Happ/<version>` | ✅ Yes |

Implications:

- **v2rayNG** and **v2rayN** forks will, with their existing UA, automatically receive **XRAY_JSON** from the server when the admin enables `serveJsonAtBaseSubscription`. No coordination with the panel admin is needed.
- **Passwall2 fork on OpenWRT** will receive **XRAY_BASE64** unless either (a) the admin sets up a custom Subscription Response Rule for the Passwall UA, or (b) the client requests `/json` explicitly. We **recommend the client requests `/json` explicitly** — see [02. Subscription protocol §2.2](./02-subscription-protocol.md#22-explicit-format-suffix).

## Versions

| Component | Version |
|---|---|
| Remnawave Panel (this guide targets) | **2.7.5+** |
| Xray-core (minimum required) | **26.3.27+** (calendar-version `YY.M.D`) |
| Reference HWID standard | [Happ HWID headers](https://docs.v2raytun.com/overview/supported-headers) |

The `26.3.27+` floor is a *client-side* requirement: the Xray-core embedded inside the client must be at least that version because we rely on **VLESS + XHTTP** behavior that stabilized at that release. The server happily supplies older link forms too, but the client should not bother running on an Xray-core older than this.

## What this document does **not** cover

- **Admin API** (`/api/hwid/devices/*` and similar) — those endpoints exist (see `backend/src/modules/hwid-user-devices/`) but they are for panel/admin tooling, not for client apps. A subscription client only talks to the public subscription endpoint.
- **Node ↔ Backend internal API** — irrelevant to clients.
- **Subscription page (HTML)** — the human-facing landing page that the server returns when a browser opens a subscription URL. Out of scope here; the client should not pretend to be a browser.

## Glossary

- **HWID** — Hardware ID. A stable, opaque, per-device identifier the client computes once and sends with every subscription request as the `x-hwid` header. See [03](./03-hwid-contract.md).
- **shortUuid** — short URL-safe identifier for the user, e.g. `abcd1234`. Embedded in the subscription URL.
- **SRR** — Subscription Response Rules. The server-side rule engine that decides what body format to send.
- **XRAY_JSON** — subscription body in the form of a JSON document directly consumable by `xray run -c`.
- **XRAY_BASE64** — subscription body in the form of base64-encoded text containing one `vless://`/`trojan://`/`ss://` link per line.
- **External Squad** — a server-side grouping that can override subscription settings (including HWID settings) for a subset of users. Transparent to the client.

---

← [Index](./README.md) | Next: [02. Subscription protocol →](./02-subscription-protocol.md)
