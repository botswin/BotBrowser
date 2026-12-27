# CPU-Level Consistency

> Intel, AMD, and ARM profiles that hold at the processor level, on whatever hardware you run.

---

<a id="prerequisites"></a>

## Prerequisites

- **BotBrowser** installed. See [Installation Guide](../../../INSTALLATION.md).
- **A profile file** (`.enc` for production).
- **ENT Tier1** for Linux hosts.
- **An AVX2-capable CPU** on Intel and AMD hosts.

---

<a id="quick-start"></a>

## Quick Start

CPU-level consistency is on by default when a profile is loaded. No flag is needed:

```bash
# A macOS profile on an Intel or AMD Linux server
chromium-browser \
  --bot-profile="/path/to/macos-profile.enc" \
  --user-data-dir="$(mktemp -d)"
```

---

<a id="overview"></a>
<a id="coverage"></a>

## Overview

BotBrowser goes far beyond the reported CPU name and core count. It carries the profile's processor identity down into the browser engine, across graphics, audio, media, and JavaScript. An Apple silicon profile stays an Apple silicon profile on an Intel or AMD server, and a Windows profile stays a Windows PC on a Mac.

- **Three CPU families**: Intel, AMD, and ARM, selected by the profile.
- **Any host**: Move one profile between cloud servers, workstations, and Macs.
- **Side by side**: Contexts with different CPUs run together in one browser (ENT Tier3). See [Per-Context Fingerprint](../../../PER_CONTEXT_FINGERPRINT.md).

---

<a id="troubleshooting"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---------|----------|
| Output differs between two servers | Use the same BotBrowser build, profile, and flags on both, and check that both CPUs support AVX2. |
| Saved baselines changed after an upgrade | Capture the baselines again with the new build. |

---

<a id="next-steps"></a>

## Next Steps

- [Cross-Platform Profiles](CROSS_PLATFORM_PROFILES.md). Run one profile across host operating systems.
- [CPU Core Scaling](../fingerprint/CPU_CORE_SCALING.md). Control the reported core count.
- [CLI Flags](../../../CLI_FLAGS.md). Full flag reference.

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.
