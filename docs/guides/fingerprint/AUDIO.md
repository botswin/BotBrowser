# Audio Fingerprinting

> The Web Audio API exposes device-specific audio processing characteristics. BotBrowser provides profile-backed output, with optional noise, for supported AudioContext paths.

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

Web Audio API output can be used as a tracking identifier because it varies across devices and platforms. BotBrowser applies profile-driven audio values to supported output paths, and noise when it is turned on.

---

<a id="configuration"></a>

## Configuration

### Audio Surface Mode

`--bot-audio` selects how the Web Audio surface is served. The default is `profile`.

```bash
# Use the profile-backed audio identity and parameters (default)
--bot-audio=profile

# Pass the host audio stack through without profile audio values
--bot-audio=real
```

In `profile` mode, audio node structure and analyser parameters follow the profile, together with the noise controls described below. In `real` mode the host audio stack passes through and profile audio values, including audio noise, do not apply. The behavior mirrors `--bot-webgl` and `--bot-webgpu`. The legacy alias `--bot-config-audio` is still accepted.

### Platform Audio Processing

Mac ARM profiles preserve the target architecture's audio math and resampling behavior when BotBrowser runs on other supported hosts. Windows and Android profiles follow their target platform's audio math as well, so audio analysis output on another host matches the target device. Keep the host toolchain and the profile on supported versions when comparing results.

<a id="audio-buffer-and-latency"></a>

### Audio Buffer and Latency Preference

In `profile` mode the buffer the profile declares is served per the page's latency preference, so requests that ask for a different latency profile get correspondingly different buffer sizes rather than one fixed value. If the page requests an explicit duration, that request outranks the profile value.

Profile-backed audio also follows the declared device rate and base latency across hosts, including when a page requests its own latency or sample rate. `outputLatency` reflects the active audio output device in both modes, so it can change with the output device, as in a regular browser. `--bot-audio=real` also keeps the host sample rate and buffer sizes.

### Enabling/Disabling Audio Noise

AudioContext noise is off by default and audio output follows the profile. To control it explicitly:

```bash
# Enable audio context noise
--bot-noise-audio-context=true

# Disable audio context noise (default)
--bot-noise-audio-context=false
```

The flag works at launch and per context. Noise stays off, even with the flag, when the profile and host are both x86, when a macOS profile runs on a macOS host, and for Apple silicon macOS profiles on other hosts.

### Noise Seed for Reproducibility

When audio noise is on, use `--bot-noise-seed` to produce a specific, reproducible audio fingerprint:

```bash
# Each seed produces a unique but stable audio fingerprint
--bot-noise-seed=42
```

With audio noise on, the noise seed affects AudioContext output alongside Canvas, WebGL, and other surfaces simultaneously.

### Cross-Worker Consistency

The same BrowserContext applies its audio policy across supported main-thread, Web Worker, and Service Worker paths.

---

<a id="how-botbrowser-protects"></a>

## How BotBrowser Provides Protection

BotBrowser applies the profile's audio policy, and noise when it is turned on, to supported Web Audio output at the browser engine level. The policy covers supported audio properties, processing results, and frequency data. The same BrowserContext applies it across supported page and Worker paths.

---

<a id="verification"></a>

## Effect Verification

To verify protection is active:

1. Launch BotBrowser with a profile and visit a fingerprint testing site such as [BrowserLeaks](https://browserleaks.com/) or [CreepJS](https://abrahamjuliot.github.io/creepjs/).
2. Confirm that the reported AudioContext hash and audio processing values match the profile configuration, not the host machine.
3. To verify reproducibility, launch two sessions with the same profile and `--bot-noise-seed` on the same host path, then compare the audio fingerprint output.

---

<a id="troubleshooting"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---------|----------|
| Audio fingerprint changes between sessions | The same profile without `--bot-noise-seed` keeps the same noise across sessions. Check that both sessions use the same profile and the same `--bot-noise-seed` value, if any. To get a different noise set, turn audio noise on and set a different `--bot-noise-seed`. |
| Audio fingerprint matches raw system output | Verify the profile is loaded with `--bot-profile`. Check for startup errors. Confirm `--bot-audio` is not set to `real`. |
| Different audio hash in Worker vs main thread | This should not happen with BotBrowser. Check that the profile is loaded and that both use the same BrowserContext. Report the issue if it persists. |
| AudioContext not available | Some headless configurations may not initialize audio. Ensure the BotBrowser binary supports audio in your deployment mode. |

---

<a id="next-steps"></a>

## Next Steps

- [AudioLab](../getting-started/AUDIOLAB.md). Record and analyze Web Audio API calls for forensic inspection.
- [Canvas Fingerprinting](CANVAS.md). Another rendering-based fingerprint surface.
- [Performance Fingerprinting](PERFORMANCE.md). Timing as a tracking vector.
- [Browser Fingerprinting Explained](BROWSER_OVERVIEW.md). The full fingerprinting landscape.
- [CLI Flags Reference](../../../CLI_FLAGS.md). All noise and configuration flags.

---

**Related documentation:** [Advanced Features: Multi-Layer Fingerprint Noise](../../../ADVANCED_FEATURES.md#multi-layer-fingerprint-noise) | [AudioLab Forensics Tool](../../../tools/audiolab/) | [CLI Flags Reference](../../../CLI_FLAGS.md)

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [Audio Fingerprinting Explained: How AudioContext Tracks You](https://botbrowser.io/en/blog/audio-fingerprinting/)
- [CreepJS Audio Reports: Rendering and Missing Values](https://botbrowser.io/en/blog/creepjs-audio-report-rendering-and-missing-values/)
