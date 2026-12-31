# Performance Optimization

> Tune BotBrowser startup speed, memory usage, and throughput for high-scale automation while maintaining fingerprint protection.

---

<a id="prerequisites"></a>

## Prerequisites

- **BotBrowser** installed and running. See [Installation Guide](../../../INSTALLATION.md).
- **A profile file** (`.enc` for production).
- Familiarity with [CLI Flags](../../../CLI_FLAGS.md).

---

<a id="quick-start"></a>

## Quick Start

Apply the most impactful optimizations in one launch command:

```bash
chromium-browser \
    --headless \
    --no-sandbox \
    --bot-profile="/path/to/profile.enc" \
    --proxy-server=socks5://user:pass@proxy.example.com:1080 \
    --proxy-ip="203.0.113.1" \
    --disable-audio-output \
    --user-data-dir="$(mktemp -d)"
```

Key flags in this example:

- `--proxy-ip` skips the automatic IP lookup request, saving one HTTP roundtrip during context activation.
- `--disable-audio-output` disables audio processing overhead.
- `--user-data-dir` with a temp directory prevents profile data conflicts.

---

<a id="how-it-works"></a>

## How It Works

BotBrowser performance is influenced by several factors:

1. **IP lookup.** By default, BotBrowser makes an HTTP request on startup to resolve the proxy's public IP for geo-configuration. The `--proxy-ip` flag (ENT Tier1) provides the IP directly, eliminating this network call.

2. **Profile loading.** Each profile contains fingerprint data (fonts, GPU info, screen properties) that controls the browser's protected identity. Loading happens once at startup. Keeping profiles on fast local storage (SSD) reduces startup time.

3. **GPU rendering.** On servers without a physical GPU, BotBrowser uses its built-in software rendering by default, in both headed and headless sessions, so output stays the same across hosts. Installed Mesa drivers are not picked up automatically. On Linux, add `--use-angle=gl` to render WebGL with Mesa llvmpipe, which is faster for WebGL-heavy pages but changes WebGL image output. For backend selection and the flags to remove when migrating off `--disable-gpu`, see [Linux GPU Backend Selection](LINUX_GPU_BACKEND.md).

   When the browser starts in profile WebGL mode on a software-rendered host, it compiles and links shaders in parallel. Shader-heavy pages reach a usable state sooner, and completion checks stay responsive under load. Real WebGL mode leaves shader scheduling with the host driver.

4. **Browser contexts.** Creating multiple BrowserContexts within a single browser process is more efficient than launching separate browser instances. Each context can have its own fingerprint via Per-Context Fingerprint (ENT Tier3). For workloads running many concurrent BrowserContexts under one browser, opt in to `--bot-gpu-emulation=priority` to prioritize GPU and WebGPU command-buffer scheduling across sibling contexts. On Linux and Windows hosts it also shortens the first 2D canvas readbacks after launch. See [`--bot-gpu-emulation` modes](LINUX_GPU_BACKEND.md#gpu-emulation-modes).

5. **Video playback cadence.** For video-heavy workloads, [`--bot-video-fps`](../../../CLI_FLAGS.md#flag-bot-video-fps) (ENT Tier2) can lower actual video decode/render cadence while keeping media reporting aligned with the selected policy. Use it only when lower visual video cadence is acceptable.

6. **Build selection.** For short-session, high-concurrency automation, **Trimmed Build** (ENT Tier3) reduces context startup latency, first navigation, CPU peak, and shared memory pressure compared to Standard Build, while preserving the same fingerprint protection model. See [When to Consider Trimmed Build](#when-to-consider-trimmed-build).

---

<a id="when-to-consider-trimmed-build"></a>

## When to Consider Trimmed Build

BotBrowser ships two builds. **Standard Build** is the default public release and stays the right choice for long-running, interactive workflows. **Trimmed Build** is an ENT Tier3 distribution tuned for short-session, high-concurrency automation. Both share the same fingerprint protection model, profile format, CLI flag surface, and CDP commands; you do not change automation code when you switch.

The Linux x64 benchmark (400 official samples, `1..20 contexts × 10 repeats × 2 builds`) shows Trimmed Build versus Standard Build:

| Dimension | Trimmed delta | What it drives |
|---|---:|---|
| Wall time | **-61.85%** mean, **-67.79%** p95 | Total throughput per shift |
| Per-context creation | **-85.32%** mean, **-87.51%** p95 | How fast a fleet can rotate contexts |
| Per-context first nav | **-38.71%** mean | Time to first useful work in each context |
| CPU peak | **-67.81%** mean | How many concurrent contexts a host can sustain |
| PSS peak | **-31.25%** mean | Shared memory headroom under bursty load |
| Success rate | unchanged at 100% | Stability and cleanup are not regressed |

Choose Trimmed Build when at least one of the following is true:

- **Context spin-up dominates wall time.** Short-session privacy testing, single-page consistency checks, and high-rotation per-context fleets. The `-85%` creation delta is the headline.
- **CPU peak per context is the bottleneck.** Hosts already at high CPU utilization recover headroom directly.
- **Shared memory (PSS/USS) is the binding constraint.** Memory-pressured hosts see `-31%` to `-38%` peak headroom returned.
- **Workloads rotate through many identities per hour.** Each context lives seconds to minutes before the next identity takes over.

Stay on Standard Build when sessions are long-running and interactive, when the workload exercises the full browser feature surface, or when the host has plenty of CPU and memory headroom and per-context spin-up is not the bottleneck.

Trimmed Build is not on the public [Releases](https://github.com/botswin/BotBrowser/releases) page; it ships through the enterprise distribution channel. Product overview, engineering design, and FAQ: [TRIMMED_BUILD.md](../../../TRIMMED_BUILD.md). Full benchmark table and per-context matrix: [BENCHMARK.md#trimmed-build](../../../BENCHMARK.md#trimmed-build). Access: [Enterprise](https://botbrowser.io/en/enterprise/) or [Pricing](https://botbrowser.io/en/pricing/).

---

<a id="common-scenarios"></a>

## Common Scenarios

### Skip IP lookup with --proxy-ip

When you know the proxy's exit IP, provide it directly to save one HTTP request per launch:

If the proxy has no address in one family, use `ipv4_none` or `ipv6_none` in the comma-separated value so BotBrowser does not wait for that family's lookup.

```javascript
const browser = await chromium.launch({
    executablePath: BOTBROWSER_EXEC_PATH,
    headless: true,
    args: [
        `--bot-profile=${BOT_PROFILE_PATH}`,
        "--proxy-server=socks5://user:pass@proxy.example.com:1080",
        "--proxy-ip=203.0.113.1",
    ],
});
```

Combine with explicit geo overrides for full control without any lookup overhead:

```javascript
args: [
    `--bot-profile=${BOT_PROFILE_PATH}`,
    "--proxy-server=socks5://user:pass@proxy.example.com:1080",
    "--proxy-ip=203.0.113.1",
    "--bot-timezone=Europe/London",
    "--bot-locale=en-GB",
    "--bot-languages=en-GB,en",
],
```

### Random profile selection with --bot-profile-dir

Instead of managing which profile each instance uses, point to a directory of profiles. BotBrowser selects one randomly at startup:

```bash
chromium-browser \
    --headless \
    --no-sandbox \
    --bot-profile-dir="/path/to/profiles/" \
    --user-data-dir="$(mktemp -d)"
```

This is simpler than scripting profile rotation and provides fingerprint diversity across instances.

### Lower CPU for video-heavy pages

When many tabs or contexts keep video elements active, lower the actual video cadence with `--bot-video-fps` (ENT Tier2, requires a profile with Video FPS Control enabled):

```bash
chromium-browser \
    --headless \
    --no-sandbox \
    --bot-profile="/path/to/profile.enc" \
    --bot-video-fps=1:30 \
    --user-data-dir="$(mktemp -d)"
```

`1:30` means video frames visually update near 1 FPS while media reporting uses 30 FPS. Pixel output follows the actual cadence, so choose a higher actual value when the workload samples video pixels frame by frame. For Per-Context Fingerprint, pass the flag in `botbrowserFlags` before creating pages in the context. See the [Video FPS benchmark](../../../BENCHMARK.md#video-fps-control).

### Reuse browser instances with multiple contexts

Creating a new BrowserContext is much faster than launching a new browser process. Use Per-Context Fingerprint (ENT Tier3) for independent identities within one browser:

```javascript
const browser = await chromium.launch({
    executablePath: BOTBROWSER_EXEC_PATH,
    headless: true,
    args: [
        `--bot-profile=${BOT_PROFILE_PATH}`,
        "--proxy-server=socks5://user:pass@proxy.example.com:1080",
    ],
});

// Puppeteer: browser-level CDP session (required for BotBrowser.* commands)
const client = await browser.target().createCDPSession();

// Create multiple contexts with different fingerprints
for (let i = 0; i < 10; i++) {
    // Create context BEFORE setting flags
    const context = await browser.createBrowserContext();

    // Set per-context flags BEFORE creating any page
    await client.send("BotBrowser.setBrowserContextFlags", {
        browserContextId: context._contextId,
        botbrowserFlags: [
            `--bot-profile=/path/to/profile-${i}.enc`,
            `--proxy-server=socks5://user:pass@proxy${i}.example.com:1080`,
        ],
    });

    // NOW create a page. The renderer will start with the correct flags.
    const page = await context.newPage();
    await page.goto("https://example.com");
    // ... do work ...
    await context.close();
}

await browser.close();
```

### Memory management

Monitor and control memory usage:

```bash
# Check memory usage of running instances
ps aux | grep chromium-browser | awk '{sum += $6} END {print sum/1024 " MB"}'
```

Tips for reducing memory consumption:

- **Close contexts when done.** Each open context holds page state in memory.
- **Use `--user-data-dir` with temp directories.** Prevents cache buildup across sessions.
- **Limit concurrent pages.** Each tab consumes additional memory. Close pages you no longer need.
- **Set container memory limits.** In Docker, use `--memory=2g` to prevent a single instance from consuming all host memory.

### GPU rendering backend on Linux

On Linux servers without a physical GPU, BotBrowser uses its built-in software rendering by default, even when Mesa is installed. This keeps rendering output the same across headed and headless sessions and across hosts. To render WebGL with Mesa llvmpipe instead, install the Mesa packages and add `--use-angle=gl`:

```bash
# Default: built-in software rendering, consistent output
chromium-browser \
    --headless \
    --bot-profile="/path/to/profile.enc" \
    --user-data-dir="$(mktemp -d)"

# Opt in to Mesa llvmpipe for faster WebGL rendering
sudo apt-get install -y libgl1-mesa-dri libglx-mesa0 libegl-mesa0
chromium-browser \
    --headless \
    --bot-profile="/path/to/profile.enc" \
    --use-angle=gl \
    --user-data-dir="$(mktemp -d)"
```

With `--use-angle=gl`, WebGL-heavy pages rendered roughly 1.7 to 2 times faster in our tests on a Debian 12 container. The GPU vendor and renderer reported to pages still follow the profile, but WebGL image output and some WebGL2 values differ from the default backend, so keep one backend across a fleet.

> **Note:** Do not set `--bot-gpu-emulation=false` on hosts without a GPU. BotBrowser then leaves GPU setup to Chromium's native behavior, which can block WebGL on software-rendered hosts, with or without `--use-angle=gl`. See [`--bot-gpu-emulation` modes](LINUX_GPU_BACKEND.md#gpu-emulation-modes).

### Optimized browser flags for production

```bash
chromium-browser \
    --headless \
    --no-sandbox \
    --bot-profile="/path/to/profile.enc" \
    --disable-audio-output \
    --disable-background-networking \
    --disable-default-apps \
    --disable-extensions \
    --disable-sync \
    --disable-translate \
    --metrics-recording-only \
    --no-first-run \
    --user-data-dir="$(mktemp -d)"
```

### Debian vs Ubuntu for headless browser performance

With BotBrowser's default backend, neither the distribution nor its Mesa version decides the rendering path. BotBrowser ships one Linux binary for both, and by default it uses the same built-in software rendering on both, so a Debian 12 host and an Ubuntu 22.04 host land on the same rendering path. The Mesa version only matters when you opt in to a system backend with `--use-angle`.

What actually differs:

- **Ubuntu 22.04** ships Mesa 23.2, whose Vulkan coverage is too small for ANGLE's WebGL2 path on bare metal. Use the default backend or `--use-angle=gl`, and do not pin `--use-angle=vulkan --enable-features=Vulkan,...`.
- **Ubuntu 24.04 and later** ship Mesa 24.0 or newer, whose Vulkan coverage includes the extensions ANGLE needs. The default backend is still the recommended choice; see [Linux GPU Backend Selection](LINUX_GPU_BACKEND.md).
- **Debian 11/12** is supported and behaves like the Ubuntu release with the same Mesa generation. Debian 11 (Mesa 20/21) is the weakest option; Debian 12 is the practical floor.

Install the same `libnss3`/`libgbm1`/`libgtk-3-0` set on either distribution and keep BotBrowser's default backend. If you opt in to Mesa, prefer the release with the newer Mesa. Backend benchmarks, flags to remove, and per-path measurements are in [Linux GPU Backend Selection](LINUX_GPU_BACKEND.md).

---

<a id="troubleshooting"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---------|----------|
| Slow context activation | Add `--proxy-ip` to skip the automatic IP lookup. |
| High memory with many instances | Use Per-Context Fingerprint with fewer browser processes. Each process has baseline overhead. |
| CPU spikes during idle | Disable background features: `--disable-background-networking`, `--disable-sync`. |
| Slow screenshot capture | Ensure a virtual display is running on Linux. Consider reducing profile screen resolution for faster rendering. |
| Profile loading takes too long | Store profiles on SSD, not network-mounted storage. Profile files are small but read on every startup. |
| GPU process consuming CPU | On Linux, install Mesa (`libgl1-mesa-dri libglx-mesa0 libegl-mesa0`) and add `--use-angle=gl` for faster WebGL rendering. Installing Mesa alone does not change the backend. See [Linux GPU Backend Selection](LINUX_GPU_BACKEND.md). |

---

<a id="next-steps"></a>

## Next Steps

- [Headless Server Setup](HEADLESS_SERVER_SETUP.md). Production deployment on Ubuntu servers.
- [Docker Deployment](DOCKER_DEPLOYMENT.md). Containerized setup with scaling.
- [Automation Consistency Practices](../getting-started/AUTOMATION_CONSISTENCY.md). Reduce framework-related inconsistency signals.
- [CLI Flags Reference](../../../CLI_FLAGS.md). Complete list of all available flags.

---

**Related documentation:** [Advanced Features](../../../ADVANCED_FEATURES.md) | [Per-Context Fingerprint](../../../PER_CONTEXT_FINGERPRINT.md) | [Playwright Guide](../getting-started/PLAYWRIGHT.md)

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [Browser Automation Performance: Optimization Guide for Scale](https://botbrowser.io/en/blog/performance-optimization/)
- [BrowserContext Capacity Planning for Memory and Long-Running Sessions](https://botbrowser.io/en/blog/browser-context-capacity-planning/)
- [Standard or Trimmed Build on Linux x64](https://botbrowser.io/en/blog/trimmed-edition-linux-x64-performance/)
