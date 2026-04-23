<div align="center">
  <a href="https://docs.rw">
    <img src="https://cdn.docs.rw/logos/logo.svg" alt="Remnawave" width="160" height="160">
  </a>

  <h1>Remnawave Subscription Client Developer Guide</h1>

  <p>
    Full HTTP / HWID contract for third-party Xray-core subscription clients.<br/>
    Targets <b>Panel 2.7.5+</b> · <b>Xray-core 26.3.27+</b>.
  </p>

  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey.svg?style=flat-square" alt="License: CC BY 4.0"></a>
    <img src="https://img.shields.io/badge/Panel-2.7.5%2B-0969da?style=flat-square" alt="Panel 2.7.5+">
    <img src="https://img.shields.io/badge/Xray--core-26.3.27%2B-0969da?style=flat-square" alt="Xray-core 26.3.27+">
    <a href="https://t.me/remnawave"><img src="https://img.shields.io/badge/community-Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Community on Telegram"></a>
  </p>
</div>

---

## About

This repository is a developer-facing specification for **subscription clients** that talk to a [Remnawave](https://remna.st) panel. It documents the full on-the-wire contract — subscription URL shape, request headers (including **HWID**), response headers, body formats, and the XRAY `VLESS + XHTTP + REALITY` reference — so that third-party Xray-core clients (forks, new implementations, embedded routers) can integrate without reading the panel's source code.

The guide targets three client forks:

| Platform | Upstream fork | Role |
|---|---|---|
| **Android** | [`2dust/v2rayNG`](https://github.com/2dust/v2rayNG) | add HWID support |
| **Windows** | [`2dust/v2rayN`](https://github.com/2dust/v2rayN) | add HWID support |
| **OpenWRT** | [`Openwrt-Passwall/openwrt-passwall2`](https://github.com/Openwrt-Passwall/openwrt-passwall2) | add HWID support; one router ≡ one HWID |

The **Admin API** (panel-side tooling) is intentionally out of scope — a subscription client only speaks to the public subscription endpoint.

## Contents

| # | Chapter | Summary |
|---|---|---|
| 01 | [Overview and fork map](./docs/01-overview.md) | What Remnawave delivers to a client; fork targets; versions. |
| 02 | [Subscription protocol](./docs/02-subscription-protocol.md) | URL shape, format suffixes, request/response dispatch (SRR). |
| 03 | [HWID contract](./docs/03-hwid-contract.md) | `x-hwid` header, server behavior, device-limit enforcement, error flags. |
| 04 | [HWID platform guide](./docs/04-hwid-platform-guide.md) | How to generate a stable HWID on Android / Windows / OpenWRT. |
| 05 | [Response headers](./docs/05-response-headers.md) | `subscription-userinfo`, `profile-*`, `announce`, routing headers. |
| 06 | [Subscription body formats](./docs/06-subscription-formats.md) | XRAY_JSON, XRAY_BASE64, Clash, sing-box, Mihomo, Stash. |
| 07 | [VLESS + XHTTP + REALITY reference](./docs/07-xhttp-reality-reference.md) | Protocol parameters and Xray-core 26.3.27+ behavior. |
| 08 | [Error handling and UX](./docs/08-error-handling.md) | Status codes, retries, user-visible messages. |
| 09 | [Client behavior](./docs/09-client-behavior.md) | Update interval, caching, retry/back-off rules. |

Start with the [docs index](./docs/README.md) for the suggested reading order.

## Reading order

- **New implementers:** 01 → 02 → 03 → 04 → 08 → 09, then 05/06/07 on demand.
- **Porting an existing fork (v2rayNG / v2rayN / Passwall2):** focus on 03 (HWID) and 04 (platform). The Xray-core behavior itself already works upstream.
- **Debugging a strange server response:** 02 (dispatch) → 05 (headers) → 08 (errors).

## Feedback

Spotted a discrepancy between this guide and actual server behavior? Open an [issue](https://github.com/skvarovski/remnawave-dev-docs/issues). The source-of-truth remains the upstream panel code at [`remnawave/backend`](https://github.com/remnawave/backend) — if this document and the code disagree, **the code wins**.

## License

Released under [**CC BY 4.0**](./LICENSE). © Remnawave contributors. You are free to share and adapt, with attribution.
