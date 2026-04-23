# 08. Error handling and UX recommendations

← [07. VLESS + XHTTP + REALITY reference](./07-xhttp-reality-reference.md) | [Index](./README.md) | Next: [09. Client behavior →](./09-client-behavior.md)

The exhaustive list of failure modes a Remnawave subscription client may encounter, what each one means, and what the user-facing UX should look like. Source: error code constants in `backend/libs/contract/constants/errors/errors.ts` and the dispatch in `backend/src/modules/subscription-response-rules/middleware/response-rules.middleware.ts`.

## 8.1. Failure-mode taxonomy

A subscription request can fail in one of four ways:

1. **HTTP transport failure** (DNS, TCP, TLS) — handled by your HTTP stack.
2. **HTTP error status** (`403`, `404`, `451`, `5xx`) — the request reached the server but was refused.
3. **HTTP 200 with HWID denial flags** — request reached the server, server matched a SRR rule, HWID check failed. Body may be empty or contain custom remarks.
4. **HTTP 200 with valid body but unsatisfiable content** — body parses OK, but every host inside is excluded/expired/disabled. The user appears to "have a subscription that does nothing."

Each requires a distinct UX response. Do **not** show the same generic "Update failed" toast for all four.

## 8.2. HTTP status reference

| Status | Cause | Client action |
|---|---|---|
| `200 OK` with valid body | Success. | Apply the new config. |
| `200 OK` with empty body + `x-hwid-not-supported: true` | Client did not send `x-hwid` while server requires it. | **This is a client bug.** Log and report. See §8.3. |
| `200 OK` with empty body + `x-hwid-max-devices-reached: true` | User has too many devices registered. | See §8.3. |
| `403 Forbidden` | Subscription Response Rules `BLOCK` matched. Common causes: blocked region, blocked UA, admin-imposed shutoff. | Show "Access blocked by provider" + `support-url` (if any). Stop auto-refresh. See §8.4. |
| `404 Not Found` | Either user not found (wrong shortUuid, deleted user) or SRR `STATUS_CODE_404`. | Show "Subscription not found or expired." Stop auto-refresh; user must replace the URL. |
| `451 Unavailable For Legal Reasons` | SRR `STATUS_CODE_451`. Provider-side regional/legal block. | Show "Unavailable in your region." Stop auto-refresh. |
| `5xx` | Server outage. | Treat as transient. Retry with backoff. See §8.5. |
| Connection refused / DNS failure / TLS error / timeout | Network issue, DNS poisoning, blocking. | Treat as transient. Retry with backoff. See §8.5. |

Note: there is also a **socket-drop** SRR action where the server abruptly closes the TCP connection without sending any HTTP response. From the client's perspective this looks like a connection reset. Handle it the same as a timeout.

## 8.3. HWID blocking

Two flavors of HWID denial — both come back as `200 OK` with HTTP-level success but with the following headers:

### 8.3.1. `x-hwid-not-supported: true`

**Meaning.** The panel has HWID enabled but the client did not include `x-hwid` in the request.

**Why it would happen for our forks.** Only as a bug. All three forks must include `x-hwid`. If you ever see this header in production, log it loudly with the OS-level diagnostic info (was HWID storage readable? was the seed available?) and surface a non-blocking error to the user: "Internal HWID error. Please contact support." Do not silently pretend the subscription is empty.

### 8.3.2. `x-hwid-max-devices-reached: true`

**Meaning.** The user already has the maximum number of registered devices. This new device is being refused.

**UX.** Show a dedicated dialog (not a toast). Content:

1. Title: "Device limit reached" (localized).
2. Body: the decoded `announce` text if present (admins use this to give exact instructions, e.g. "Delete a device in your account at https://example.com/devices"). If `announce` is absent, fall back to a hardcoded "You have reached the maximum number of devices for this subscription. Remove an unused device or contact support."
3. Buttons: **Open support** (uses `support-url` from the same response — see [05. §5.1](./05-response-headers.md#51-header-reference)) and **Dismiss**.
4. Suppress automatic refresh until the user explicitly retries (see §8.5).

### 8.3.3. Body content on HWID denial

If the admin set `subscriptionSettings.isShowCustomRemarks = true`, the response body is **not empty** — it contains a minimal valid subscription whose servers are placeholders with names like `⛔ HWID limit reached`, `⛔ Contact support: t.me/example`. These are not connectable. UX:

- Render them in the server list normally; users will see and read the names.
- Disable the "Connect" button on these entries (a heuristic: if the parsed outbound has no usable transport, treat it as informational only).

## 8.4. Server-side soft blocks (403/404/451)

These come from Subscription Response Rules. The admin has explicitly told the server to refuse the client. UX rules:

- Stop the periodic auto-refresh — repeated requests will not change the outcome and will look like abusive traffic.
- Mark the subscription state as "blocked" in the local store. Do not delete it; the user may want to retry manually after contacting support.
- Show a clear, non-toast error: a subscription card with a red badge and the reason. Provide a "Retry" button (manual override).
- Include `support-url` if the previous successful response had one cached.

Also: an admin can deliberately drop the TCP socket (`SOCKET_DROP`) — this looks identical to a network failure to the client, and you should treat it the same. There's no way to distinguish.

## 8.5. Transient failures and retry policy

Retry only the following:

- HTTP 5xx
- Connection timeouts
- TLS handshake failures
- DNS resolution failures
- Socket drop without HTTP response

Use **exponential backoff** with jitter. Reasonable bounds:

| Attempt | Delay |
|---|---|
| 1 | immediate |
| 2 | 30 s ± 30 % |
| 3 | 2 min ± 30 % |
| 4 | 10 min ± 30 % |
| 5+ | hard-cap at the regular refresh interval (1 h) |

Never retry HWID denials, 403, 404, 451 automatically. Those need user action.

After a successful refresh, **reset the backoff state**.

## 8.6. Empty / unsatisfiable subscription

A successful 200 with a parsable body whose `outbounds` array is empty (or has only "remark" placeholders). Causes:

- Admin has disabled all of the user's hosts.
- User belongs to no internal squads, or all squads have no hosts assigned.
- Admin maintenance window.

Do not silently flip into "no internet" mode. Show:

- Subscription card with a yellow badge: "No active servers".
- A line of helper text: "Contact your provider via the Support button." (Use `support-url` from the response.)
- Keep the existing config running until the next successful refresh.

## 8.7. Behavior summary table

| Server response | Auto-retry? | UI | Persist last good config? |
|---|---|---|---|
| 200 + valid body | — | Apply new config | Replace |
| 200 + empty body + `x-hwid-not-supported` | No (bug, fix client) | Error dialog | Keep |
| 200 + empty body + `x-hwid-max-devices-reached` | No | Error dialog with `announce` | Keep |
| 200 + empty/remarks-only body | No | Yellow badge, helper text | Keep |
| 403 / 404 / 451 | No | Red badge, "Retry" button | Keep |
| 5xx / network error | Yes (backoff) | Subtle "Refreshing…" indicator first 2 attempts | Keep |
| `SOCKET_DROP` | Yes (treated as network) | Same as 5xx | Keep |

"Persist last good config" = the previous successful subscription remains active and traffic keeps flowing through it. This is the only sane UX for users who pay monthly: a temporary refresh failure must not knock them offline.

## 8.8. Logging recommendation

Log every subscription request with:

- timestamp
- HTTP status
- response headers `x-hwid-active`, `x-hwid-not-supported`, `x-hwid-max-devices-reached`, `x-hwid-limit`
- body length
- parse outcome (number of outbounds extracted)
- backoff attempt number

Do **not** log the body itself (contains user UUIDs and Reality private params). Do **not** log the subscription URL (contains the bearer-secret `shortUuid`). Do **not** log the HWID — there's no need on the client side and it makes diagnostic dumps a privacy risk.

---

← [07. VLESS + XHTTP + REALITY reference](./07-xhttp-reality-reference.md) | [Index](./README.md) | Next: [09. Client behavior →](./09-client-behavior.md)
