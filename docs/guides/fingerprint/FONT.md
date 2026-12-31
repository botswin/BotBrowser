# Font Fingerprinting

> Installed fonts and font rendering differ across platforms. BotBrowser protects against font-based tracking with consistent metrics and cross-platform rendering.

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

Font availability and rendering behavior differ across operating systems, locales, and installations. Font metrics, glyph shapes, and sub-pixel positioning all vary across platforms. BotBrowser provides consistent font behavior through built-in font bundles and cross-platform rendering at the browser engine level.

WebKit-family profiles also preserve profile-backed local font behavior, generic font defaults, and platform-appropriate emoji fallback when they run across supported hosts.

Desktop profiles resolve generic `monospace` and `fantasy` families from their target desktop font buckets. Mobile profile buckets keep their own values. Font weight selection uses the recorded face weight rather than the host's bold trait, which keeps named weights and variable faces aligned across hosts.

Chrome macOS profiles use the target system's CoreText fallback order when they run on another host. Mobile WebKit profiles use their own platform fallback lists. This covers default, common, symbol, emoji, and regional font selection, not only the family names in the profile.

Text measurement follows the target browser engine as well. DOM and Canvas measurements use the target's font-size precision, intrinsic-size rounding, synthetic weight behavior, and variable-font instance selection. A desktop or mobile target can therefore return different fractional bounds for the same family and text without exposing the host renderer. Profiles using `--bot-fonts=real` keep the host browser's font and measurement path.

Windows profiles use DirectWrite-style text rasterization and ClearType subpixel rendering when they run on another host. Common system fonts, small East Asian system fonts, color emoji, outlined and synthetic-bold text, and rotated text follow the target profile more closely in DOM and Canvas output. Fractional font sizes, line heights, and font-relative CSS units follow Windows rounding. `--bot-fonts=real` remains on the host path.

Use [Canvas Text Rendering Consistency](CANVAS_TEXT_RENDERING.md) for the Canvas-specific scope, verification method, and remaining differences.

The macOS font inventory, system-interface fallback, Apple color emoji, Android line metrics, and handwritten-face weight selection have been updated for profile-backed rendering. Cross-host macOS and Android profiles can therefore produce different text bounds and rendered-text baselines after an upgrade.

`--bot-fonts=real` preserves the user's configured default fonts and minimum font size. When it is used with a high-DPR profile on a lower-DPR host, set `--bot-dpr=real` as well if text line heights must match the host exactly.

In per-context sessions, each BrowserContext uses the default font families and minimum font size of its own target platform and language. A context whose profile matches the host platform, or that uses `--bot-fonts=real`, keeps the host font families. macOS, Android, and WebKit profiles on Windows hosts report the target platform's font metrics. See [Per-Context Fingerprint](../../../PER_CONTEXT_FINGERPRINT.md).

### Face and alias lookup

Font-family and face lookup follows the target profile's catalog and alias policy. This keeps named fonts and fallback selection aligned when a profile runs on another host.

---

<a id="configuration"></a>

## Configuration

### Font Mode

Control font behavior with the `--bot-fonts` flag:

```bash
# Use profile's embedded fonts (default)
--bot-fonts=profile

# Use profile fonts with system font fallback
--bot-fonts=expand

# Use real system fonts (no protection)
--bot-fonts=real
```

### ClientRects and Text Metrics Noise

BotBrowser applies deterministic noise to font measurement APIs:

```bash
# Enable ClientRects noise (disabled by default)
--bot-noise-client-rects=true

# Enable text rects noise (disabled by default)
--bot-noise-text-rects=true
```

### Noise Seed

Use `--bot-noise-seed` for reproducible font metrics:

```bash
--bot-noise-seed=42
```

---

<a id="cross-platform-consistency"></a>

## Cross-Platform Font Rendering

BotBrowser addresses cross-platform font consistency through built-in font libraries and rendering engine integration:

**Built-in font bundles:**
- Each profile includes the complete set of standard fonts for its target platform.
- Font availability and enumeration results match what the target OS would report.

**Rendering engine:**
- Built-in rendering aligns glyph output with the profile's target platform; pixel-level rasterization differences can remain.
- Built-in text shaping aligns text layout, ligature handling, and complex script rendering across supported platforms; some layout measurements can differ.

**Result:** Profile-backed font inventory and rendering controls support cross-platform consistency without guaranteeing identical output for every text measurement or glyph. Keep `--bot-fonts=profile` for profile font policy; `expand` permits host font fallback, and `real` uses host-system fonts.

Regional CJK text, emoji rendering, and system UI typography use the profile's target-platform defaults across supported hosts. Compare exact measurements with the profile and host pair you deploy.

<a id="fontface-fallback"></a>

### FontFace and Fallback Behavior

Profile-backed font handling covers `FontFace` local sources, request-by-name loading, and multilingual fallback. Windows-target profiles keep their font renderer preferences with the active BrowserContext, including per-context sessions running on another host platform. Windows-profile text shaping on Linux hosts preserves profile font spacing and kerning in the final layout result.

Keep `--bot-fonts=profile` when the profile font inventory and fallback policy should remain authoritative. Use `expand` only when the workflow intentionally allows host fallback beyond the profile bundle.

---

<a id="verification"></a>

## Effect Verification

To verify protection is active:

1. Launch BotBrowser with a profile and visit a fingerprint testing site such as [BrowserLeaks](https://browserleaks.com/) or [CreepJS](https://abrahamjuliot.github.io/creepjs/).
2. Confirm that the reported font list and text metrics match the profile configuration, not the host machine.
3. To verify reproducibility, launch two sessions with the same profile and `--bot-noise-seed` on the same host path, then compare the affected font measurements.

---

<a id="troubleshooting"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---------|----------|
| Font list shows host system fonts | Ensure `--bot-fonts=profile` is set. The `real` mode disables font protection. |
| CJK text renders with missing glyphs | Verify the profile includes appropriate CJK fonts. Windows and macOS profiles include CJK support by default. |
| A local FontFace name resolves differently across hosts | Use `--bot-fonts=profile` and a profile package for your BotBrowser major version so local and request-by-name font handling follows the profile inventory. |
| Font metrics differ between headless and headful mode | Compare the same profile and flags first. Layout mode and host rendering can still change some pixel or fractional metrics. |
| ClientRects values vary between sessions | The same profile without `--bot-noise-seed` keeps the same noise across sessions. Check that both sessions use the same profile and the same `--bot-noise-seed` value, if any. |

---

<a id="next-steps"></a>

## Next Steps

- [CJK Font Rendering](../platform/CJK_FONT_RENDERING.md). Chinese, Japanese, and Korean font rendering consistency across platforms.
- [CSS Signal Consistency](CSS_SIGNAL_CONSISTENCY.md). How CSS features reveal platform information through fonts and system colors.
- [Canvas Fingerprinting](CANVAS.md). Font rendering affects Canvas fingerprints.
- [Canvas Text Rendering Consistency](CANVAS_TEXT_RENDERING.md). Cross-host Canvas text rasterization and compatibility boundaries.
- [Browser Fingerprinting Explained](BROWSER_OVERVIEW.md). The broader fingerprinting landscape.
- [CLI Flags Reference](../../../CLI_FLAGS.md). All font and noise configuration flags.

---

**Related documentation:** [Advanced Features: Cross-Platform Font Engine](../../../ADVANCED_FEATURES.md#cross-platform-font-engine) | [Advanced Features: Multi-Layer Fingerprint Noise](../../../ADVANCED_FEATURES.md#multi-layer-fingerprint-noise)

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [Font fingerprinting across platforms](https://botbrowser.io/en/blog/font-fingerprinting/)
- [CreepJS Font Tables: 51 Names and 14 Possible Returns](https://botbrowser.io/en/blog/creepjs-font-table-version-inference/)
