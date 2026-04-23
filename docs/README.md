# Remnawave Subscription Client — Developer Guide

> **Audience:** developers of downstream Xray-based subscription clients (Android, Windows, OpenWRT).
> **Scope:** full contract between a subscription client and a Remnawave panel, with a focus on **HWID** (Hardware ID) handling.
> **Target panel version:** Remnawave Panel **2.7.5+**.
> **Target Xray-core version:** **26.3.27+** (minimum required by our fork targets).
> **Status:** internal reference.

## Table of contents

1. [Overview and fork map](./01-overview.md)
2. [Subscription protocol — URL, request, response dispatch](./02-subscription-protocol.md)
3. [HWID contract — headers, server behavior, error flags](./03-hwid-contract.md)
4. [HWID platform guide — Android, Windows, OpenWRT](./04-hwid-platform-guide.md)
5. [Subscription response headers — profile, userinfo, announce, routing](./05-response-headers.md)
6. [Subscription body formats — XRAY_JSON, XRAY_BASE64, etc.](./06-subscription-formats.md)
7. [VLESS + XHTTP + REALITY reference (Xray-core 26.3.27+)](./07-xhttp-reality-reference.md)
8. [Error handling and UX recommendations](./08-error-handling.md)
9. [Client behavior — update interval, caching, retries](./09-client-behavior.md)

## Reading order

- **New implementers** — read 01 → 02 → 03 → 04 → 08 → 09, then dive into 05/06/07 as needed.
- **Porting an existing client (v2rayNG / v2rayN / passwall2)** — focus on 03 (HWID contract) and 04 (platform integration). The Xray-core-level behavior already works.
- **Debugging a weird server response** — 02 (response dispatch), 05 (headers), 08 (errors).

## Conventions

- All examples use a placeholder subscription host: `sub.example.com`.
- All examples use a placeholder subscription short-UUID: `abcd1234`.
- All placeholder HWID values have the form `<platform-prefix>-<hex>`.
- Headers are **case-insensitive** per HTTP semantics but are written lowercase in this document to match Remnawave's on-the-wire form.

## Source of truth

This document is derived from the following source files in the cloned Remnawave codebase (see `../backend/`):

| Area | Primary source |
|---|---|
| Subscription entry point | `backend/src/modules/subscription/controllers/subscription.controller.ts` |
| Response-type matching (SRR) | `backend/src/modules/subscription-response-rules/middleware/response-rules.middleware.ts` |
| HWID request header parsing | `backend/src/common/utils/extract-hwid-headers/extract-hwid-headers.util.ts` |
| HWID server logic | `backend/src/modules/subscription/subscription.service.ts` (`checkHwidDeviceLimit`) |
| HWID settings schema | `backend/libs/contract/models/subscription-settings/hwid-settings.schema.ts` |
| Response-headers assembly | `backend/src/modules/subscription/subscription.service.ts` (`getUserProfileHeadersInfo`) |
| `subscription-userinfo` format | `backend/src/modules/subscription/utils/get-user-info.headers.ts` |
| XRAY link generator | `backend/src/modules/subscription-template/generators/xray.generator.service.ts` |
| Client-identification regexes | `backend/src/modules/subscription-template/constants/extended-clients.ts` |

If you see a discrepancy between this document and the code, **the code wins** — please open an issue.
