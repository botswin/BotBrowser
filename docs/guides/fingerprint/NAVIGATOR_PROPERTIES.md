# Navigator Properties Protection

> The `navigator` object is one of the most information-rich API surfaces in the browser. BotBrowser applies the active profile to supported navigator properties and related request headers.

---

<a id="prerequisites"></a>

## Prerequisites

- Familiarity with [Browser Fingerprinting Explained](BROWSER_OVERVIEW.md).
- BotBrowser installed with a valid profile. See [Installation](../../../INSTALLATION.md).

---

<a id="overview"></a>

## Quick Start

```bash
chromium-browser \
  --bot-profile="/path/to/profile.enc"
```

## Overview

The `navigator` object is one of the most information-rich API surfaces in the browser. BotBrowser applies supported profile-backed identity, hardware, locale, network, and media values consistently across JavaScript and related HTTP headers. Host browser capabilities outside that policy remain native.

---

<a id="configuration"></a>

## Configuration

### Identity and Locale

```bash
# Browser brand (ENT Tier2)
--bot-browser-brand=chrome

# User-Agent version (ENT Tier2)
--bot-ua-full-version=146.0.7644.60

# Languages (ENT Tier1)
--bot-languages=en-US,en,de

# Locale (ENT Tier1)
--bot-locale=en-US

# Timezone (ENT Tier1)
--bot-timezone=America/New_York
```

### Custom User-Agent (ENT Tier3)

Configure a custom browser identity:

```bash
--user-agent="Mozilla/5.0 (Linux; Android {platform-version}; {model}) ..."
--bot-platform=Android
--bot-platform-version=13
--bot-model=SM-G991B
--bot-architecture=arm
--bot-bitness=64
--bot-mobile=true
```

BotBrowser auto-generates matching Client Hints values (brands, fullVersionList with proper GREASE) and all corresponding HTTP headers. Values stay consistent across the main thread, workers, and HTTP requests.

### Media Devices

```bash
# Use profile-defined synthetic devices (default)
--bot-media-devices=profile

# Use real system devices
--bot-media-devices=real
```

<a id="network-information"></a>
### Network Information

Use one policy for JavaScript network information and corresponding Client Hints:

```bash
# Use all available profile values
--bot-network-info-override
--bot-network-info-override=profile

# Keep native Chromium values
--bot-network-info-override=false

# Override selected fields; omitted fields stay native
--bot-network-info-override='{"effectiveType":"3g","rtt":180,"downlink":1.8,"saveData":false}'

# Resolve each field from the profile, host, or an explicit value
--bot-network-info-override='{"type":"profile","effectiveType":"profile","rtt":"host","downlink":2.5,"downlinkMax":"host","saveData":"profile"}'
```

The bare flag, `true`, and `profile` use every available value under the profile's network information. `false` keeps native Chromium behavior.

A JSON policy accepts these fields:

| Field | Custom value | Source selectors |
|-------|--------------|------------------|
| `type` | `wifi`, `cellular`, `ethernet`, `bluetooth`, `wimax`, `other`, `none`, `unknown` | `profile`, `host` |
| `effectiveType` | `slow-2g`, `2g`, `3g`, `4g` | `profile`, `host` |
| `rtt` | Non-negative integer in the supported range | `profile`, `host` |
| `downlink` | Non-negative number in the supported range | `profile`, `host` |
| `downlinkMax` | Non-negative number in the supported range | `profile`, `host` |
| `saveData` | `true`, `false` | `profile`, `host` |

Omitted fields remain native. Invalid JSON, unknown fields, invalid values, or a `profile` selector without the required profile field cause the policy to be ignored and measured values to remain in use. A custom or `host` policy can be used without a profile.

The CLI policy takes priority over `configs.networkInfoOverride`. The profile config accepts `true`, `false`, `profile`, or a JSON policy using the same field selectors and values.

The resolved policy is scoped to the active BrowserContext and remains consistent across pages, workers, navigation, and supported request headers. Set it before creating the first page in that context.

---

<a id="how-botbrowser-controls"></a>

## How BotBrowser Provides Protection

BotBrowser applies the active profile at the browser engine level for supported identity, hardware, locale, network, and media-device surfaces. These values stay aligned between JavaScript and related HTTP or Worker paths when those platforms expose the same signal. Unsupported or host-owned capabilities keep their native behavior.

---

<a id="troubleshooting"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---------|----------|
| navigator.webdriver returns true | Verify BotBrowser profile is loaded correctly. BotBrowser handles this automatically when a profile is active. |
| Language doesn't match proxy location | Use `--proxy-server` (not framework proxy) for auto-detection, or set `--bot-languages` manually. |
| UA-CH headers don't match JavaScript values | This should not happen with BotBrowser. Verify profile is loaded and no external extensions modify headers. |
| hardwareConcurrency shows host value | Ensure profile defines the CPU core count and is loaded correctly, and check `--bot-cores`: `real` reports the host count by design, while the default `profile` uses the profile's claim. |
| A custom network policy is rejected | Check the JSON syntax, field names, value types, and any `profile` selectors. The policy is applied atomically. |

---

<a id="next-steps"></a>

## Next Steps

- [Screen and Window Protection](SCREEN_WINDOW.md). Display properties as privacy surfaces.
- [Performance Fingerprinting](PERFORMANCE.md). Timing and connection data control.
- [Permission State Consistency](PERMISSIONS.md). Profile-backed permission behavior across launch and per-context workflows.
- [Speech Synthesis Protection](SPEECH_SYNTHESIS.md). Voice list consistency.
- [CLI Flags Reference](../../../CLI_FLAGS.md). All identity and locale configuration flags.

---

**Related documentation:** [Advanced Features: Browser & OS Fingerprinting](../../../ADVANCED_FEATURES.md#browser-os-fingerprinting) | [Advanced Features: Network Information Privacy](../../../ADVANCED_FEATURES.md#network-info-privacy)

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [Navigator Properties Fingerprinting](https://botbrowser.io/en/blog/navigator-properties-fingerprinting/)
- [Device Memory API and Web Performance: Use Memory Hints Safely](https://botbrowser.io/en/blog/device-memory-api-and-web-performance/)
- [navigator.cpuPerformance: Tiers and Privacy](https://botbrowser.io/en/blog/navigator-cpuperformance-tiers-privacy-and-browser-support/)
