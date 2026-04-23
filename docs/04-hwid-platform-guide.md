# 04. HWID platform guide

← [03. HWID contract](./03-hwid-contract.md) | [Index](./README.md) | Next: [05. Response headers →](./05-response-headers.md)

How to produce a correct `x-hwid` value on each of our three target platforms. The **wire contract** is in [03. HWID contract](./03-hwid-contract.md) — this page is purely about client-side identity generation.

## 4.1. Core principles

Follow these on every platform:

1. **Derive, don't grab.** Never send a raw OS identifier (Android ID, IMEI, MAC address, UUID) as the HWID. Always hash it together with a per-app secret. This prevents cross-app tracking and makes the HWID meaningless outside of Remnawave.
2. **One HWID per install.** Compute on first launch, store persistently, reuse forever. Never rotate automatically.
3. **Persist in secure, stable storage.** The store should survive "clear app data" if your platform supports it — otherwise bans can be trivially evaded.
4. **Fail closed.** If HWID generation fails (e.g. missing permission), do **not** fall back to a random GUID that you regenerate on every launch. Instead, block the subscription request with a clear error and a retry path.
5. **Hash length.** Emit 16 bytes → hex (32 chars) with a 4-char platform prefix. Example: `and-b3a1c2d4e5f60789...` Final string length ≈ 36. Fits comfortably in HTTP headers and the admin UI.

## 4.2. A common pseudo-algorithm

All three platforms reduce to the same skeleton:

```
  seed        := <platform-stable identifier>
  app_salt    := <compile-time constant, unique to your fork>  // e.g. "remnawave.v2rayng-fork.v1"
  raw         := seed || ":" || app_salt
  digest      := SHA-256(raw)
  hwid        := "<prefix>-" || hex(digest[0..15])    // 16-byte prefix, 32 hex chars
  store(hwid)
  on every subscription request:
      send header "x-hwid: " + load()
```

The `app_salt` prevents the same device from appearing with the same HWID across two unrelated Remnawave-based clients and makes hash-grinding unproductive for attackers who know the seed's derivation.

## 4.3. Android (v2rayNG fork)

### 4.3.1. Seed

Use **`Settings.Secure.ANDROID_ID`** as the seed. Properties:

- Unique per app-signing-key × user-profile × device.
- Survives app uninstall/reinstall **when signed with the same key**. That's exactly what we want.
- Resets on factory reset.
- Available without any runtime permission since API 26.

Avoid:

- `Build.SERIAL` — deprecated and returns `UNKNOWN` on modern Android.
- `TelephonyManager.getDeviceId()` — requires `READ_PHONE_STATE` (dangerous permission) and is gone on non-cellular devices.
- `WifiInfo.getMacAddress()` — returns `02:00:00:00:00:00` since Android 6.
- A freshly generated `UUID.randomUUID()` stored in `SharedPreferences` — the user can wipe it with "Clear data".

### 4.3.2. Storage

`Settings.Secure.ANDROID_ID` is itself persistent; you can compute the HWID **on demand** each time and not store it. But caching is cheaper and survives ANDROID_ID quirks (vendor bugs, rare enterprise MDM rewrites). Store in `EncryptedSharedPreferences`, which is backed by the Android Keystore and is not wiped by "clear app data" on Android 12+ if the app uses `android:allowBackup="false"` and the hardware-backed keystore.

### 4.3.3. Example (Kotlin)

```kotlin
// HwidProvider.kt
package com.yourfork.remnawave.hwid

import android.content.Context
import android.provider.Settings
import androidx.security.crypto.EncryptedSharedPreferences
import androidx.security.crypto.MasterKey
import java.security.MessageDigest

private const val APP_SALT = "remnawave.v2rayng-fork.v1"
private const val PREFS_NAME = "rw_hwid"
private const val KEY_HWID = "hwid"

class HwidProvider(private val ctx: Context) {

    private val prefs by lazy {
        val master = MasterKey.Builder(ctx)
            .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
            .build()
        EncryptedSharedPreferences.create(
            ctx, PREFS_NAME, master,
            EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
            EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM,
        )
    }

    fun get(): String = prefs.getString(KEY_HWID, null) ?: generate().also {
        prefs.edit().putString(KEY_HWID, it).apply()
    }

    private fun generate(): String {
        val androidId = Settings.Secure.getString(
            ctx.contentResolver, Settings.Secure.ANDROID_ID
        ) ?: error("ANDROID_ID not available")

        val raw = "$androidId:$APP_SALT".toByteArray(Charsets.UTF_8)
        val digest = MessageDigest.getInstance("SHA-256").digest(raw)
        val hex = digest.take(16).joinToString("") { "%02x".format(it) }
        return "and-$hex"
    }
}
```

Device metadata for the companion headers:

```kotlin
val deviceOs: String     = "Android"
val verOs: String        = android.os.Build.VERSION.RELEASE      // e.g. "14"
val deviceModel: String  = "${android.os.Build.MANUFACTURER} ${android.os.Build.MODEL}"
```

### 4.3.4. Injecting into subscription requests (OkHttp)

```kotlin
class HwidInterceptor(private val hwid: HwidProvider) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val req = chain.request().newBuilder()
            .header("x-hwid", hwid.get())
            .header("x-device-os", "Android")
            .header("x-ver-os", Build.VERSION.RELEASE)
            .header("x-device-model", "${Build.MANUFACTURER} ${Build.MODEL}")
            .build()
        return chain.proceed(req)
    }
}
```

Add this interceptor **only to the subscription-fetching OkHttpClient**, not to the Xray-core proxy HTTP client.

## 4.4. Windows (v2rayN fork)

### 4.4.1. Seed

Use **`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Cryptography\MachineGuid`**. Properties:

- Set at OS install time. Value is 36-char GUID, e.g. `a7f4b1c5-8e03-4d79-9b2a-6f5d1c3e8a4e`.
- Stable across app reinstalls, Windows updates, and hardware changes.
- Resets on OS reinstall.
- Readable without elevation.

Avoid:

- WMIC `SerialNumber` — often absent on laptops, requires admin on some SKUs.
- MAC addresses — change on Ethernet/Wi-Fi swap, some adapters randomize.
- `GetVolumeInformation` C: drive serial — changes on re-format.

### 4.4.2. Storage

Persist the derived HWID in `%LOCALAPPDATA%\YourBrand\hwid.dat` (or registry `HKCU\Software\YourBrand\Hwid`). Protect with DPAPI (`ProtectedData.Protect` scope `LocalMachine`) so it cannot be copied across machines and reused.

### 4.4.3. Example (C# .NET 8)

```csharp
// HwidProvider.cs
using Microsoft.Win32;
using System.Security.Cryptography;
using System.Text;

public static class HwidProvider
{
    private const string AppSalt = "remnawave.v2rayn-fork.v1";
    private static readonly string HwidFile = Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
        "YourBrand", "hwid.dat");

    public static string Get()
    {
        if (File.Exists(HwidFile))
        {
            var encrypted = File.ReadAllBytes(HwidFile);
            var plain = ProtectedData.Unprotect(encrypted, null, DataProtectionScope.LocalMachine);
            return Encoding.UTF8.GetString(plain);
        }

        var hwid = Generate();
        Directory.CreateDirectory(Path.GetDirectoryName(HwidFile)!);
        var encryptedOut = ProtectedData.Protect(
            Encoding.UTF8.GetBytes(hwid), null, DataProtectionScope.LocalMachine);
        File.WriteAllBytes(HwidFile, encryptedOut);
        return hwid;
    }

    private static string Generate()
    {
        using var key = Registry.LocalMachine.OpenSubKey(
            @"SOFTWARE\Microsoft\Cryptography", writable: false)
            ?? throw new InvalidOperationException("Cannot read MachineGuid");
        var machineGuid = key.GetValue("MachineGuid")?.ToString()
            ?? throw new InvalidOperationException("MachineGuid missing");

        var raw = Encoding.UTF8.GetBytes($"{machineGuid}:{AppSalt}");
        var digest = SHA256.HashData(raw);
        var hex = Convert.ToHexString(digest, 0, 16).ToLowerInvariant();
        return $"win-{hex}";
    }
}
```

### 4.4.4. Injecting into requests (HttpClient)

```csharp
using var http = new HttpClient();
var req = new HttpRequestMessage(HttpMethod.Get, subscriptionUrl);
req.Headers.TryAddWithoutValidation("User-Agent", $"v2rayN/{AppVersion}");
req.Headers.TryAddWithoutValidation("x-hwid", HwidProvider.Get());
req.Headers.TryAddWithoutValidation("x-device-os", "Windows");
req.Headers.TryAddWithoutValidation("x-ver-os", Environment.OSVersion.Version.ToString());
req.Headers.TryAddWithoutValidation("x-device-model", GetWmiModel());

var resp = await http.SendAsync(req);
```

`GetWmiModel()` can query `Win32_ComputerSystem` → `Manufacturer`, `Model`. If WMI is unavailable, omit `x-device-model` entirely — it's optional.

## 4.5. OpenWRT (Passwall2 fork)

### 4.5.1. One router = one HWID

On OpenWRT the subscription lives on the **router**. We identify the router itself, not LAN clients. The HWID must be stable across router reboots, firmware sysupgrades that preserve config, and package upgrades.

### 4.5.2. Seed

Combine two stable sources:

1. **`/etc/machine-id`** — 32-char hex, generated on first boot by `systemd-machine-id-setup` or the OpenWRT equivalent. Persisted in `/etc` (overlay).
2. **Primary WAN MAC** — pulled from `/sys/class/net/<wan-iface>/address` or via `ubus call network.device status '{"name":"<iface>"}'`.

Why both? On some minimal OpenWRT images `/etc/machine-id` is empty until populated; on some vendor builds the WAN MAC is virtualized. Hashing the pair is robust against either being weak.

### 4.5.3. Storage

Persist in **UCI**: `uci set remnawave.hwid.value=<hwid>; uci commit remnawave`. UCI config lives in `/etc/config/` which is on overlay — survives sysupgrade when the user keeps settings (the default).

### 4.5.4. Example (ash/busybox)

```sh
#!/bin/sh
# hwid-provider.sh — OpenWRT/Passwall2 fork

APP_SALT="remnawave.passwall2-fork.v1"
CFG="remnawave"
SECTION="hwid"

get_hwid() {
    local cur
    cur=$(uci -q get "$CFG.$SECTION.value")
    if [ -n "$cur" ]; then
        echo "$cur"
        return
    fi
    generate | tee /dev/null | {
        read hwid
        uci set "$CFG.$SECTION=hwid"
        uci set "$CFG.$SECTION.value=$hwid"
        uci commit "$CFG"
        echo "$hwid"
    }
}

generate() {
    local mid wan_iface wan_mac seed digest
    mid=$(cat /etc/machine-id 2>/dev/null)
    [ -z "$mid" ] && mid=$(cat /proc/sys/kernel/random/uuid | tr -d '-')
    wan_iface=$(ubus call network.interface.wan status 2>/dev/null \
                | jsonfilter -e '@.device')
    [ -z "$wan_iface" ] && wan_iface="eth0"
    wan_mac=$(cat "/sys/class/net/$wan_iface/address" 2>/dev/null \
              || echo "00:00:00:00:00:00")
    seed="${mid}:${wan_mac}:${APP_SALT}"
    digest=$(printf '%s' "$seed" | sha256sum | cut -c1-32)
    echo "owrt-${digest}"
}

get_hwid
```

UCI config file `/etc/config/remnawave`:

```
config hwid 'hwid'
    option value 'owrt-<derived>'
```

### 4.5.5. Injecting into subscription requests (`uclient-fetch` / `curl`)

```sh
HWID=$(/usr/sbin/hwid-provider.sh)
OS_VER=$(. /etc/openwrt_release && echo "$DISTRIB_RELEASE")
MODEL=$(cat /tmp/sysinfo/model 2>/dev/null || echo "OpenWRT")

uclient-fetch -qO - \
    --header="User-Agent: Passwall2/$(opkg list-installed luci-app-passwall2 | awk '{print $3}')" \
    --header="x-hwid: $HWID" \
    --header="x-device-os: OpenWRT" \
    --header="x-ver-os: $OS_VER" \
    --header="x-device-model: $MODEL" \
    "https://sub.example.com/abcd1234/json" > /tmp/subscription.json
```

Note the explicit `/json` suffix — see [02. Subscription protocol §2.2](./02-subscription-protocol.md#22-explicit-format-suffix) for why.

## 4.6. Testing your HWID implementation

Before shipping a fork, run the following acceptance checks:

| Test | Expected |
|---|---|
| Fetch subscription twice in a row. | Both requests send **the same** `x-hwid`. |
| Force-stop the app / reboot the device / reboot the router. Fetch again. | Same `x-hwid`. |
| Clear app data (Android) / delete `%LOCALAPPDATA%\YourBrand\` (Windows) / remove `/etc/config/remnawave` (OpenWRT). Fetch again. | Same `x-hwid` on Android (ANDROID_ID survives) and Windows (MachineGuid survives). New `x-hwid` on OpenWRT — acceptable because config was explicitly wiped. |
| Uninstall → reinstall from the same signing key. Fetch again. | Same `x-hwid`. |
| Uninstall → reinstall from a **different** signing key (new fork/debug build). | Different `x-hwid`. Expected: ANDROID_ID differs per signer. |
| HWID length. | ≤ 64 ASCII chars, matches `^[a-z]+-[0-9a-f]{32}$` with our suggested prefixes. |
| Two physical devices. | Different HWIDs. |

A sample integration-test script is not shipped with Remnawave; write your own using a staging panel with HWID enabled.

## 4.7. What if the user's OS provides no stable seed?

In rare environments (old custom ROMs, sandboxed Windows, immutable OpenWRT images with empty `/etc/machine-id` and no configurable overlay) none of the above seeds are available. Options in order of preference:

1. Generate a random 16-byte seed once, store it with the strongest persistence available (Android Keystore-wrapped key, DPAPI-LocalMachine-scoped blob, UCI on OpenWRT). Treat this *stored value* as the HWID seed. This is legitimate — you're declaring "this install = this device."
2. Warn the user in the UI that their device will count as "new" after OS-level resets.
3. **Do not** send the empty string, a hardcoded placeholder, or something derived only from the user's subscription URL. Both bypass HWID enforcement and you will get bug reports from admins.

---

← [03. HWID contract](./03-hwid-contract.md) | [Index](./README.md) | Next: [05. Response headers →](./05-response-headers.md)
