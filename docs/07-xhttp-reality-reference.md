# 07. VLESS + XHTTP + REALITY reference

← [06. Subscription formats](./06-subscription-formats.md) | [Index](./README.md) | Next: [08. Error handling →](./08-error-handling.md)

A short reference page. Our target deployment uses **VLESS over XHTTP with REALITY** as the server-side standard. The Remnawave server generates the right config automatically — client developers **do not need to hand-tune these parameters**. This page exists so that, when debugging or reading the generated JSON/URIs, you know what the fields mean.

**Minimum Xray-core version embedded in our clients:** `26.3.27+` (calendar-version). Any older build will not parse the XHTTP stream settings emitted by the current Remnawave generator.

## 7.1. Why VLESS + XHTTP + REALITY

- **VLESS** — the canonical Xray protocol. No encryption of payload itself (we rely on TLS or REALITY below).
- **XHTTP** — a HTTP/2- and HTTP/3-aware transport that multiplexes Xray streams over ordinary HTTP traffic. Replaces the older WebSocket/gRPC transports for better CDN behavior and less fingerprintability.
- **REALITY** — a TLS handshake obfuscation that makes the connection indistinguishable from traffic to a legitimate third-party TLS server (the "SNI target"). No TLS certificate needed on our side.
- **XTLS-Vision flow** — an application-level flow control that lets the outer REALITY/TLS layer see just enough of the TLS Client Hello to hide the VLESS framing.

The combination minimizes the fingerprint surface and maximizes compatibility with CDNs and middleboxes.

## 7.2. Field cheat-sheet

For the outbound that Remnawave puts in XRAY_JSON bodies, the keys you should expect and roughly understand:

### `outbounds[n].protocol = "vless"`, `outbounds[n].settings.vnext[0]`

| Field | Meaning |
|---|---|
| `address` | Server IP/FQDN of the proxy endpoint. |
| `port` | Server port (commonly 443). |
| `users[0].id` | VLESS UUID, unique per user. |
| `users[0].encryption` | Always `none` for VLESS. |
| `users[0].flow` | `xtls-rprx-vision` when REALITY+Vision is active. |

### `outbounds[n].streamSettings`

| Field | Meaning |
|---|---|
| `network` | Transport — `xhttp` for our deployments. May also be `tcp`, `ws`, `grpc`. |
| `security` | Outer security — `reality` for our deployments; `tls` for non-REALITY servers; rarely `none`. |

### `streamSettings.realitySettings` (when `security=reality`)

| Field | Meaning |
|---|---|
| `serverName` | SNI target — a real third-party FQDN whose TLS handshake REALITY impersonates. E.g. `www.microsoft.com`, `www.cloudflare.com`. |
| `publicKey` (`pbk`) | X25519 public key matching the server's private key. |
| `shortId` (`sid`) | Short identifier (0–8 hex chars) — additional pairing key between client and server. |
| `spiderX` (`spx`) | "Spider" path — decoy HTTP path used when REALITY decides to proxy to the SNI target instead of our VLESS server. |
| `fingerprint` (`fp`) | TLS ClientHello fingerprint to imitate: `chrome`, `firefox`, `ios`, `safari`, `edge`, `360`, `qq`, `random`, `randomized`. |
| `show` | Admin debug flag. Clients can ignore. |

### `streamSettings.xhttpSettings` (when `network=xhttp`)

| Field | Meaning |
|---|---|
| `host` | HTTP `Host` header sent by the client. Often differs from the TLS SNI. |
| `path` | HTTP request path — e.g. `/ws`, `/xhttp`, `/<random>`. |
| `mode` | One of `auto`, `packet-up`, `stream-up`, `stream-one`. The server decides; do not override. |
| `extra` | Opaque JSON blob with mode-specific tuning (packet sizes, keep-alive, headers). Pass through. |

### 7.2.1. Vision flow

`users[0].flow = xtls-rprx-vision` is the only flow we ship. If you see a VLESS outbound without a flow and `security=reality`, treat it as valid but slightly older-style; Xray-core 26.3.27+ handles both.

## 7.3. Share-URI ↔ JSON equivalence

The same host is expressible in either XRAY_BASE64 (share URI) or XRAY_JSON. The mapping is one-to-one.

| Share-URI param | JSON field |
|---|---|
| `encryption` | `settings.vnext[0].users[0].encryption` |
| `flow` | `settings.vnext[0].users[0].flow` |
| `type` | `streamSettings.network` |
| `security` | `streamSettings.security` |
| `sni` | `streamSettings.realitySettings.serverName` (or `tlsSettings.serverName` for plain TLS) |
| `fp` | `streamSettings.realitySettings.fingerprint` (or `tlsSettings.fingerprint`) |
| `alpn` | `streamSettings.tlsSettings.alpn` (comma-separated → array) |
| `pbk` | `streamSettings.realitySettings.publicKey` |
| `sid` | `streamSettings.realitySettings.shortId` |
| `spx` | `streamSettings.realitySettings.spiderX` |
| `path` | `streamSettings.xhttpSettings.path` (or `wsSettings.path` / `httpSettings.path`) |
| `host` | `streamSettings.xhttpSettings.host` (or `wsSettings.headers.Host`) |
| `mode` | `streamSettings.xhttpSettings.mode` |
| `extra` | `streamSettings.xhttpSettings.extra` (JSON) |
| `serviceName` | `streamSettings.grpcSettings.serviceName` |

See `buildVlessLink` and `applyTransportParams` in `backend/src/modules/subscription-template/generators/xray.generator.service.ts` for the exact encoding rules (URL-encoding, alpn comma-joining, spiderX slash-handling, etc.).

## 7.4. What the client should **not** do

- **Do not strip** unknown `streamSettings` fields when forwarding to Xray-core. Remnawave may add new ones in future releases; pass-through is the safe default.
- **Do not renormalize** `path`, `host`, or `spx`. Xray-core is strict about exact bytes.
- **Do not downgrade** `security=reality` to `tls` because "it looks simpler." REALITY requires the specific handshake; TLS won't work against a REALITY-only server.
- **Do not reuse** the `shortId` of one host for another — they are per-host.
- **Do not cache** the IP resolved from `address` yourself. Let Xray-core do the DNS; admin-configured DNS overrides are in the `dns` section of the same JSON.

## 7.5. Further reading

- VLESS protocol: <https://xtls.github.io/en/config/outbounds/vless.html>
- XHTTP transport: <https://xtls.github.io/en/config/transports/xhttp.html> (available in Xray-core 25.x+)
- REALITY: <https://github.com/XTLS/REALITY>
- Share-URI standard discussion: <https://github.com/XTLS/Xray-core/discussions/716>
- Xray-core releases: <https://github.com/XTLS/Xray-core/releases>

---

← [06. Subscription formats](./06-subscription-formats.md) | [Index](./README.md) | Next: [08. Error handling →](./08-error-handling.md)
