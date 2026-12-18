# Canvas Text Rendering Consistency

> Canvas text can differ even when the font file and text string are identical. BotBrowser keeps the text rendering path aligned with the active profile. For a worked example with BrowserLeaks evidence, see [Canvas Text Rendering Consistency](https://botbrowser.io/blog/canvas-text-rendering-consistency/) on the blog.

---

<a id="overview"></a>

## Overview

Canvas text output depends on font selection, glyph shaping, rasterization, subpixel positioning, and antialiasing. Matching only the installed font list is therefore not enough for cross-host consistency.

For Windows profiles running on non-Windows hosts, BotBrowser uses the target Windows text rendering path for Canvas and page text: DirectWrite-style glyph rasterization with ClearType-style subpixel rendering. Common system fonts, small East Asian system fonts, fractional font sizes, color emoji, outlined and synthetic-bold text, and rotated text follow the target profile instead of the host. Same-host profiles and `--bot-fonts=real` keep their existing host rendering path.

For macOS profiles running on Windows and Linux hosts, BotBrowser uses the target macOS text rendering path for Canvas text, including small text sizes and smoothed text. macOS hosts and `--bot-fonts=real` keep the host path.

The result is a Canvas text path that is consistent with the active profile across supported hosts. A few uncommon cases, including some rotated or skewed text, bold or italic text in some small system fonts, and GPU-composited page text, can still differ. Validate the exact workload when pixel equality is required.

---

<a id="configuration"></a>

## Configuration

Use a matching profile and keep the normal font mode:

```bash
chromium-browser \
  --bot-profile="/path/to/profile.enc" \
  --bot-fonts=profile
```

No separate text-rendering flag is required. The rendering policy follows the loaded profile.

`--bot-fonts=real` deliberately uses the host font path. If a high-DPR profile runs on a lower-DPR host and the host text layout must also match exactly, pair it with `--bot-dpr=real`.

---

<a id="verification"></a>

## Verification

Compare the same workload across hosts with the same profile, browser version, rendering mode, and other context settings. Check the rendered pixels and text bounds together. A matching font list or matching text metrics does not prove that the rasterized text is identical.

When confirming Canvas text behavior, compare the profile-backed workload against the target platform. For existing workflows that already compare Canvas output between sessions, [Canvas Fingerprinting](CANVAS.md) covers deterministic readback and reproducibility.

---

<a id="compatibility"></a>

## Compatibility

- Profile-backed Windows text rendering applies when a Windows profile runs on a non-Windows host.
- Same-host profiles and `--bot-fonts=real` remain on the host path.
- Canvas text bounds and rendered-image baselines can change after an upgrade because the target text path is more accurate.
- Common system fonts, small East Asian system fonts, color emoji, outlined text, and rotated text are covered; rotated or skewed text and GPU-composited cases should be validated for the deployment workload.

---

<a id="next-steps"></a>

## Next Steps

- [Canvas Text Rendering Consistency](https://botbrowser.io/blog/canvas-text-rendering-consistency/). A worked example with BrowserLeaks evidence.
- [Font Fingerprinting](FONT.md). Font inventory, face selection, fallback, and measurement.
- [Canvas Fingerprinting](CANVAS.md). Canvas readback, reproducibility, and protection modes.
- [CSS Signal Consistency](CSS_SIGNAL_CONSISTENCY.md). Media preferences and other style-driven signals.
- [Browser Fingerprinting Explained](BROWSER_OVERVIEW.md). The broader fingerprinting landscape.
