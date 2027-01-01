# FPS Control

> Frame rate is a trackable signal tied to display hardware and media playback. BotBrowser controls display frame timing through `--bot-fps` and video playback cadence through `--bot-video-fps`.

---

## Prerequisites

- **BotBrowser** installed. See [Installation Guide](../../../INSTALLATION.md).
- **A profile file** (`.enc` for production).
- **ENT Tier2 profile enablement** for `--bot-fps` and Video FPS Control.


<a id="overview"></a>

## Quick Start

```bash
chromium-browser \
  --bot-profile="/path/to/profile.enc"
```

## Overview

Frame rate is a privacy-relevant signal tied to display hardware, compositor timing, and media playback. BotBrowser provides two ENT Tier2 controls:

- `--bot-fps` controls the frame timestamps that `requestAnimationFrame` callbacks receive.
- `--bot-video-fps` controls video playback cadence and media FPS reporting for video-heavy workloads on profiles with Video FPS Control enabled.

---

<a id="botbrowser-solution"></a>

## How BotBrowser Controls FPS

The `--bot-fps` flag provides three modes:

### Real Mode (Default)

Use the native frame rate of the host system. This is the behavior without the flag:

```bash
chromium-browser \
  --bot-profile="/path/to/profile.enc" \
  --bot-fps=real
```

`requestAnimationFrame` timestamps, actual callback frequency, and `performance.now()` all follow the host and stay consistent with each other. Use this when the host hardware matches the profile target, or when a page compares frame timestamps with other clocks.

### Profile Mode

Use the frame rate defined in the profile:

```bash
chromium-browser \
  --bot-profile="/path/to/profile.enc" \
  --bot-fps=profile
```

The profile contains the target device's refresh rate, and `requestAnimationFrame` callback timestamps advance at that rate.

### Fixed FPS

Specify an exact frame rate as a number:

```bash
# Standard 60Hz display
chromium-browser \
  --bot-profile="/path/to/profile.enc" \
  --bot-fps=60

# High refresh rate display
chromium-browser \
  --bot-profile="/path/to/profile.enc" \
  --bot-fps=120
```

Callback timestamps advance at the target FPS on any host hardware.

<a id="scope"></a>

### What `--bot-fps` changes

`--bot-fps` sets the cadence of the timestamps passed to `requestAnimationFrame` callbacks. It does not change how often callbacks actually run, which follows the host's real rendering rate, and it does not change `performance.now()` or `Date.now()`. Without the flag, BotBrowser uses `real`.

Callbacks that run in the same frame receive the same timestamp, and timestamps keep pace with real time when the host renders slower than the target frame rate. `--bot-fps=real` keeps native timestamps. With `profile` or a fixed value, a page that compares callback timestamps with `performance.now()` can see the two advance at different rates. Keep the default `real` when they must agree.

---

<a id="video-fps-control"></a>

## Video FPS Control

Use `--bot-video-fps=<actual>[:<reported>]` when video playback is the main CPU cost and the workload does not require full visual frame cadence.

| Form | Meaning |
|------|---------|
| `--bot-video-fps=1` | Decode/render video near 1 FPS and report 1 FPS. |
| `--bot-video-fps=1:30` | Decode/render video near 1 FPS while media reporting uses 30 FPS. |
| `--bot-video-fps=1:real` | Decode/render video near 1 FPS while reporting the media's reported cadence where available. |

Examples:

```bash
# Lower actual video cadence and report the same cadence
chromium-browser \
  --bot-profile="/path/to/profile.enc" \
  --bot-video-fps=1

# Lower actual video cadence while keeping media reporting at 30 FPS
chromium-browser \
  --bot-profile="/path/to/profile.enc" \
  --bot-video-fps=1:30
```

Important behavior:

- The first value is the actual visual cadence. It controls how often video frames update.
- The second value is the media reporting policy. Omit it to report the actual value.
- `real` keeps reported values aligned with the media's reported cadence where available. It does not report the throttled actual cadence.
- Pixel output follows the actual cadence. Pages or tests that sample video pixels frame by frame will observe the lowered visual cadence.
- Media-facing reporting follows the reported policy. Visual pixels still follow the actual cadence.
- This flag is independent from `--bot-fps`; use `--bot-fps` for display/runtime timing and `--bot-video-fps` for media playback cadence.
- Profiles without Video FPS Control enabled ignore `--bot-video-fps`.

The benchmark page includes a video-heavy CPU comparison: [Video FPS Control Benchmark](../../../BENCHMARK.md#video-fps-control).

<a id="example"></a>

## Common Scenarios

### Reproducing a 60Hz profile on mixed hardware

Use `--bot-fps=60` when your deployment fleet includes high-refresh displays or headless hosts with inconsistent native timing. Actual callback frequency still follows each host, see [What `--bot-fps` changes](#scope).

### Matching high-refresh profiles

If the target profile is based on 120Hz/144Hz hardware, set `--bot-fps=profile` (or an explicit value) to maintain consistency with profile-declared display traits.

### Debugging host-driven frame jitter

Temporarily compare `--bot-fps=real` vs `--bot-fps=profile` to isolate whether instability comes from host rendering load or from profile settings.

### Reducing CPU in video-heavy sessions

Use `--bot-video-fps=1:30` when many tabs or contexts keep video elements active but the workflow only needs occasional visual updates.

### Keeping display FPS and video FPS separate

Combine both flags when the page should keep a 60Hz runtime cadence but video elements should update less often:

```bash
chromium-browser \
  --bot-profile="/path/to/profile.enc" \
  --bot-fps=60 \
  --bot-video-fps=1:30
```

## Playwright Example

```javascript
import { chromium } from "playwright-core";

const browser = await chromium.launch({
  executablePath: process.env.BOTBROWSER_EXEC_PATH,
  headless: true,
  args: [
    `--bot-profile=${process.env.BOT_PROFILE_PATH}`,
    "--bot-fps=60",
    "--bot-video-fps=1:30",
  ],
});

const page = await browser.newPage();
await page.goto("https://example.com");

// ... use the page as needed ...

await browser.close();
```

## Per-Context Example

For Per-Context Fingerprint, pass `--bot-video-fps` in `botbrowserFlags` before creating the first page in that context. Sibling contexts can use different video policies when their profiles allow it.

```javascript
const client = await browser.newBrowserCDPSession();
const { browserContextIds: before } = await client.send("Target.getBrowserContexts");
const context = await browser.newContext();
const { browserContextIds: after } = await client.send("Target.getBrowserContexts");
const contextId = after.filter((id) => !before.includes(id))[0];

await client.send("BotBrowser.setBrowserContextFlags", {
  browserContextId: contextId,
  botbrowserFlags: [
    `--bot-profile=${process.env.BOT_PROFILE_PATH}`,
    "--bot-video-fps=1:30",
  ],
});

const page = await context.newPage();
await page.goto("https://example.com");
```

To verify FPS control is active:

1. Launch BotBrowser with a profile and visit a fingerprint testing site such as [BrowserLeaks](https://browserleaks.com/) or [CreepJS](https://abrahamjuliot.github.io/creepjs/).
2. Confirm that the frame rate derived from `requestAnimationFrame` timestamps matches the `--bot-fps` value. A frame rate derived from `performance.now()` or a callback counter reflects the host's real rendering rate.
3. Compare results between `--bot-fps=60` and `--bot-fps=120` to confirm the display/runtime flag takes effect.
4. For video workloads, compare CPU usage and visible video cadence with and without `--bot-video-fps`.

---

<a id="related-docs"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---|---|
| Measured FPS drifts from configured value | `--bot-fps` sets callback timestamps only. Callback counts and `performance.now()` follow the host's real rendering rate, which drops under heavy load. Keep the default `real` if the measurements must agree. |
| Profile says 120Hz but measured near 60Hz | Add `--bot-fps=profile` or `--bot-fps=120`, and confirm the active launch args in the running process. |
| Video reports 30 FPS but visually updates slowly | This is expected for settings like `--bot-video-fps=1:30`; reported FPS and visual cadence are intentionally separate. |
| Pixel sampling sees the lower video cadence | Pixel output follows the actual FPS. Use a higher actual value if frame-by-frame video pixels are part of the workflow. |
| Flag has no effect | Confirm the active profile has Video FPS Control enabled. Unsupported profiles ignore the flag. |
| Results differ between headless and headful | Validate both modes with the same profile and flags; headless composition path can differ under load. |

## Next Steps

- [CLI Flags Reference](../../../CLI_FLAGS.md). Complete list of all available flags, including `--bot-fps` and `--bot-video-fps`.
- [Advanced Features](../../../ADVANCED_FEATURES.md). Precise FPS simulation architecture.
- [Benchmark](../../../BENCHMARK.md#video-fps-control). Video FPS CPU benchmark.

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blog:** [Frame Rate Fingerprinting: Refresh Rate and Video Timing](https://botbrowser.io/en/blog/fps-control/)
