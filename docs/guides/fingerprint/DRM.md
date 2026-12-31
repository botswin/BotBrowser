# DRM Fingerprint Consistency

> DRM capabilities expose platform identity. BotBrowser applies the profile's DRM policy to supported EME queries.

---

<a id="overview"></a>

## Overview

Digital Rights Management (DRM) capabilities vary by platform. The Encrypted Media Extensions (EME) API reports different configurations, robustness levels, and key systems by operating system. BotBrowser applies the profile's DRM policy to supported EME responses.

---

<a id="configuration"></a>

## Configuration

DRM behavior is controlled through the profile. The profile defines supported key systems, robustness levels, session types, and codec support in DRM contexts.

Protected-media license negotiation follows the active profile's target platform. `real` mode stays on the host DRM path.

For Widevine CDM setup, playback configuration, and platform-specific details, see the [Widevine DRM Setup Guide](../platform/WIDEVINE_DRM_SETUP.md).

---

<a id="license-policy"></a>

## License Request Policy (ENT Tier2)

[`--bot-widevine`](../../../CLI_FLAGS.md#flag-bot-widevine) selects how each browser context handles Widevine license challenges:

| Mode | Behavior |
|---|---|
| `stub` | Default. Profile-backed answers without sending a license challenge. |
| `send` | Sends the normal license challenge when the host supports it. Use when playback must actually start. |
| `block` | Suppresses license requests. |
| `no-cdm` | Hides the CDM from the context, as on a device without Widevine. |

The active profile and license tier determine which modes are available.

---

<a id="common-scenarios"></a>

## Common Scenarios

- **Windows or macOS profile on a Linux server**: EME capability answers follow the profile's platform, not the Linux host. Actual playback needs a Widevine CDM on the host, `send` mode, and a profile OS that matches the host OS.
- **Pages that only check DRM support**: keep the default `stub`. Capability queries match the profile and no license traffic leaves the browser.
- **Workflows that must never contact a license server**: use `block`, or `no-cdm` when the context should look like a device without Widevine.
- **Per-context identities**: each context can carry its own `--bot-widevine` mode through [Per-Context Fingerprint](../../../PER_CONTEXT_FINGERPRINT.md).

---

<a id="next-steps"></a>

## Next Steps

- [Widevine DRM Setup](../platform/WIDEVINE_DRM_SETUP.md). Complete guide to CDM installation and DRM playback.
- [MIME Codec Fingerprinting](MIME_CODEC.md). How codec support intersects with DRM capabilities.
- [CLI Flags Reference](../../../CLI_FLAGS.md). Complete list of all available flags.

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [DRM fingerprinting and EME queries](https://botbrowser.io/en/blog/drm-fingerprinting/)
- [DRM Capability Checks: Key System, Robustness, Output](https://botbrowser.io/en/blog/drm-capability-overview/)
- [Widevine in Automated Browsers: Why EME Fails and How to Check](https://botbrowser.io/en/blog/widevine-cdm-availability-in-automated-browsers/)
