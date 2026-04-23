# 09. Client behavior — refresh, caching, retries

← [08. Error handling](./08-error-handling.md) | [Index](./README.md)

How a well-behaved subscription client uses the Remnawave endpoint over time.

## 9.1. Refresh interval

The server sends a recommended refresh interval in `profile-update-interval` (hours) — see [05. §5.3](./05-response-headers.md#53-profile-update-interval). The client's effective interval should be:

```
effective_interval = max(profile_update_interval_hours, 1) hours
```

That is, **honor the server's hint, but never refresh more often than once per hour** even if the admin sets a smaller value. The hourly floor protects:

- the panel from accidental DoS (1000 clients refreshing every minute = 1000 RPM);
- the user from spurious HWID device churn if their HWID logic ever flickers;
- our own server-cost budget.

If the admin sets a larger interval (say 24 hours), respect it.

A user-initiated **manual refresh** (button tap) bypasses the interval — but apply a 60-second cooldown to avoid rage-clicking.

## 9.2. When to refresh

Trigger a refresh on each of:

- App / service startup, **if** the last refresh was more than `effective_interval` ago.
- Periodic timer, every `effective_interval`.
- Manual user action ("Refresh subscription"), with the 60-second cooldown above.
- Network state transition from offline to online (Wi-Fi reconnect, cellular rebound, OpenWRT WAN up event), **if** the last refresh was more than `effective_interval / 2` ago. This catches the common case of "rebooted, came back online, my old config is stale."
- Recovery from a transient error (5xx, network), via the backoff schedule in [08. §8.5](./08-error-handling.md#85-transient-failures-and-retry-policy).

Do **not** refresh:

- On every "Connect" button press. Use the cached config.
- When backgrounded on mobile. Wake-up via WorkManager (Android) or background fetch (iOS) is fine.
- When the previous fetch returned a permanent error (403/404/451/HWID denial). Wait for the user to act.

## 9.3. Caching the body

Persist the **last successful subscription body** (XRAY_JSON or the decoded XRAY_BASE64 list) on disk as the source of truth. On startup, load it and start Xray-core from it immediately, **before** the network refresh completes. This gives the user a working VPN at app launch with no spinner.

Storage location:

- Android — app-private storage (`getFilesDir()/subscription.json`).
- Windows — `%LOCALAPPDATA%\YourBrand\subscription.json`.
- OpenWRT — `/etc/yourbrand/subscription.json` (config partition; survives reboot but is small) or `/var/lib/yourbrand/subscription.json` if you don't want it in flash.

Encryption is optional — the file already contains UUIDs and Reality keys but those are not high-value secrets compared to the subscription URL itself, which is stored anyway in app config.

Cache the **response headers** too (at least `profile-title`, `subscription-userinfo`, `support-url`, `profile-update-interval`, `announce`, `profile-web-page-url`). The UI keeps showing them between refreshes.

## 9.4. Cache invalidation

Replace the cached body when:

- A refresh succeeds (200 + valid body).

**Keep** the cached body when:

- A refresh fails with 5xx, network error, socket drop. Continue using the old config. Show a small "last updated 4h ago" indicator.
- A refresh returns HWID denial. Show the dialog (see [08. §8.3](./08-error-handling.md#83-hwid-blocking)) but don't drop the working config. The user may have removed an old device in the panel and a manual retry will succeed.

**Drop** the cached body only when:

- The user explicitly removes the subscription from the client's UI.
- A refresh returns 404 with the subscription URL unchanged (server says "no such user"). Even then, prompt the user before deleting; don't auto-purge.

## 9.5. Concurrent refreshes

Coalesce. If a refresh is in flight and another trigger fires (timer + manual + network-up), let the in-flight request complete and treat it as the result for all triggers.

## 9.6. HWID lifecycle invariants

These follow from [03](./03-hwid-contract.md) but are worth restating here as runtime invariants:

- **Compute the HWID once per install** (more precisely: once per fresh start of the storage that holds it). Never on each request.
- **Never mutate** the HWID in response to a server error. A `x-hwid-max-devices-reached` does not mean "I should change my HWID and try again" — it means "this device is past the cap, the user must act."
- **Never share** the HWID across companion apps. Even within the same brand, the watch app, the Android TV app and the phone app are distinct devices and should each compute their own.

## 9.7. Telemetry hygiene

If your fork ships any telemetry to your own backend, **never** include:

- the subscription URL (contains the bearer-secret shortUuid)
- the `x-hwid` value
- the body of the subscription response

Counters and aggregates (refresh count, success rate, error rate by class) are fine.

## 9.8. Quick-reference timeline

A "happy" subscription session over 24 hours, in the recommended client behavior:

```
00:00:00  app launch
00:00:00  load cached subscription.json from disk
00:00:00  start xray-core with cached config -> user has internet
00:00:01  background refresh: GET /<shortUuid> with x-hwid + UA
00:00:02  200 OK, profile-update-interval: 12
00:00:02  write new subscription.json, hot-reload xray-core if config changed
00:00:02  schedule next refresh in 12h (server hint, > 1h floor)
12:00:02  scheduled refresh -> 200 OK
12:00:02  schedule next refresh in 12h
23:59:00  user manually refreshes (cooldown OK, > 60s since last manual)
23:59:01  200 OK, schedule resumes
```

A "device-limit" session:

```
00:00:00  app launch on a NEW device, never seen by panel
00:00:00  no cached subscription.json -> show "Loading..."
00:00:01  GET /<shortUuid> with new x-hwid
00:00:02  200 OK, x-hwid-max-devices-reached: true, announce: base64:<msg>
00:00:02  show "Device limit reached" dialog with decoded announce text
00:00:02  do NOT schedule auto-refresh
[... user opens panel, removes an old device, taps "Retry" ...]
01:23:45  user-initiated refresh
01:23:46  200 OK, valid body
01:23:46  write subscription.json, start xray-core
01:23:46  resume normal hourly refresh schedule
```

---

← [08. Error handling](./08-error-handling.md) | [Index](./README.md)

End of guide. For source-code references see the table in the [README](./README.md#source-of-truth).
