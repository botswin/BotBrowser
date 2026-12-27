<h1 align="center"><img src="docs/assets/logo-32.svg" alt="BotBrowser logo" width="32" height="32" /> BotBrowser</h1>

<h4 align="center">Advanced Privacy Browser Core with Profile-Driven Fingerprint Protection</h4>

<p align="center">
  For privacy researchers, security and compliance teams, and infrastructure builders.<br>
  Profile-backed privacy policy across supported hosts • Cross-platform profiles and WebView control • Validated across 60+ tracking systems
</p>

<p align="center">
  <a href="https://botbrowser.io/en/enterprise/"><b>Request an enterprise evaluation</b></a> &nbsp;|&nbsp;
  <a href="https://botbrowser.io/en/pricing/">See pricing</a>
</p>

<p align="center">
  <a href="https://github.com/botswin/BotBrowser/releases">
    <img src="https://img.shields.io/github/v/release/botswin/BotBrowser?style=flat-square" alt="Latest Release">
  </a>
  <a href="https://github.com/botswin/BotBrowser/commits/main/">
    <img src="https://img.shields.io/github/commit-activity/m/botswin/BotBrowser?style=flat-square" alt="Commit Activity">
  </a>
  <a href="https://github.com/botswin/BotBrowser/fork">
    <img src="https://img.shields.io/github/forks/botswin/BotBrowser?style=flat-square" alt="GitHub Forks">
  </a>
  <a href="https://github.com/botswin/BotBrowser">
    <img src="https://img.shields.io/github/stars/botswin/BotBrowser" alt="GitHub Stars">
  </a>
  <a href="https://botbrowser.io">
    <img src="https://img.shields.io/badge/Website-botbrowser.io-blue?style=flat-square" alt="Website">
  </a>
</p>

<div align="center">
  <img width="600" alt="BotBrowser GUI - Your Command Center" src="https://github.com/user-attachments/assets/0f003494-ec92-4c3a-b879-b08d3521a0fb">
</div>

<p align="center">
  <a href="INSTALLATION.md">Install</a> |
  <a href="CLI_FLAGS.md#flag-directory">CLI Flags</a> |
  <a href="docs/guides/README.md">Guides</a> |
  <a href="ADVANCED_FEATURES.md#capabilities-index">Advanced Features</a> |
  <a href="CHANGELOG.md">Changelog</a> |
  <a href="ENGINEERING.md">Engineering</a>
</p>

---

## What Is BotBrowser?

BotBrowser is a privacy-first browser core designed to protect users from browser fingerprinting, a technique recognized as a privacy threat by W3C, major browser vendors, privacy regulators, and academic research ([see references](FINGERPRINT_PRIVACY.md)). It applies the selected profile's browser and hardware identity to supported fingerprint surfaces, reducing host-derived differences while preserving normal browser APIs.

All engineering focuses on privacy research, cross-platform tracking-resistance validation, and maintaining protected environments for authorized defensive benchmarking. See [Responsible Use](#responsible-use).

---

## Why BotBrowser

<table cellspacing="0" cellpadding="8">
  <tr>
    <td width="50%"><strong>High-Fidelity, Always-Current Profiles</strong> including <a href="docs/guides/platform/ANDROID_WEBVIEW.md">Android WebView</a> and <a href="WEBKIT_PROFILE_CONSISTENCY.md">WebKit-family profile consistency</a>, built on the latest stable Chromium through a <a href="ENGINEERING.md">tested release pipeline</a> so fingerprints stay aligned with current browser behavior and reduce stale-engine correlation risk</td>
    <td width="50%"><strong>Network Stack Control</strong>: With <a href="docs/guides/network/UDP_OVER_SOCKS5.md">UDP over SOCKS5</a> (ENT Tier3), QUIC and STUN traffic stays on the configured relay path, plus <a href="docs/guides/network/QUIC_PROXY.md">MASQUE CONNECT-UDP</a> support, so proxies see the same protocol mix a real browser produces</td>
  </tr>
  <tr>
    <td width="50%"><strong>Windows Text Rendering on Linux</strong>: run a Windows profile on a Linux host and render page and Canvas text through the target Windows text stack, with DirectWrite-style glyph rasterization and ClearType subpixel rendering. <a href="docs/guides/fingerprint/CANVAS_TEXT_RENDERING.md">Guide</a> and <a href="https://botbrowser.io/blog/canvas-text-rendering-consistency/">worked BrowserLeaks example</a></td>
    <td width="50%"><strong>GPU and Rendering Fidelity</strong>: profile-declared NVIDIA graphics keep <a href="docs/guides/fingerprint/WEBGL.md">WebGL</a> and <a href="docs/guides/fingerprint/WEBGPU.md">WebGPU</a> identity, limits, and multisample behavior aligned with the target device, including on hosts without dedicated graphics hardware</td>
  </tr>
  <tr>
    <td width="50%"><strong>Advanced Programmatic Control</strong> offers <a href="examples/">Playwright/Puppeteer integration</a> with CDP leak blocking so privacy tooling leaves no telemetry residue</td>
    <td width="50%"><strong>Distributed Privacy Consistency</strong> lets you verify privacy protection across multiple browser instances simultaneously <a href="tools/mirror/">with Mirror</a>, synchronizing input and validating privacy posture in parallel</td>
  </tr>
  <tr>
    <td width="50%"><strong>Per-Context Fingerprint</strong> enables <a href="PER_CONTEXT_FINGERPRINT.md">independent fingerprint bundles per BrowserContext</a> without spawning new processes, with millisecond-level switching and reduced memory overhead</td>
    <td width="50%"><strong>Low Measured Overhead</strong> includes <a href="BENCHMARK.md">benchmarked API latency</a> below the reported resolution on the tested paths, Speedometer 3.0 within run variance, 29% memory savings at scale with Per-Context Fingerprint, and a <a href="BENCHMARK.md#trimmed-build">Trimmed Build</a> (ENT Tier3) delivering 62% lower wall time and 85% faster per-context spin-up on Linux x64</td>
  </tr>
</table>

### Cross-Platform Fingerprint Protection

- Single profile, multiple hosts: profile-backed UA, screen metrics, touch surfaces, fonts, and device APIs for consistent browser identity across Windows, macOS, Linux (ENT Tier1), Android (PRO), WebView (ENT Tier3), and WebKit-family profile bundles (ENT Tier4). See [Font Fingerprinting](docs/guides/fingerprint/FONT.md) and [Canvas Text Rendering Consistency](docs/guides/fingerprint/CANVAS_TEXT_RENDERING.md) for the Windows text path on non-Windows hosts.
- Built-in configuration handles touch simulation and device metrics, with CLI overrides when privacy experiments require them.
- Quick demos: [▶️ CreepJS Android](//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-creepjs-creepjs-Android) • [▶️ Iphey](//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-iphey-iphey-Android) • [▶️ Pixelscan](//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-pixelscan-pixelscan-Android)

---

## Getting Started

### Quick Start

**Step 1: Download**
- [Latest release](https://github.com/botswin/BotBrowser/releases) for your OS
- A matching profile package. BotBrowser 150 and newer profiles are available through subscription or support at [support@botbrowser.io](mailto:support@botbrowser.io) or [@botbrowser_support](https://t.me/botbrowser_support); legacy demo profiles remain available for earlier evaluation lines.

**Step 2: Launch**
- **GUI:** Use [BotBrowser Control](https://github.com/botswin/BotBrowser-Control) for one-click profile selection and multi-instance management
- **CLI** (use absolute paths):
  ```cmd
  chrome.exe --bot-profile="C:\absolute\path\to\profile.enc" --user-data-dir="%TEMP%\botprofile_%RANDOM%"
  ```
- macOS/Linux commands follow the same pattern; see [INSTALLATION.md](INSTALLATION.md) for full instructions.

**Step 3: Verify**
- Visit [CreepJS](https://abrahamjuliot.github.io/creepjs/) or your preferred tracking observatory to confirm the profile-backed privacy posture.

**[Complete Installation Guide →](INSTALLATION.md)**

### Minimal Playwright Example

```javascript
const browser = await chromium.launch({
  headless: true,
  executablePath: BOTBROWSER_EXEC_PATH,
  args: [`--bot-profile=${BOT_PROFILE_PATH}`,
  '--proxy-server=socks5://usr:pwd@127.0.0.1:8989']  // or: http://usr:pwd@127.0.0.1:8989
});
const page = await browser.newPage();
await page.addInitScript(() => { delete window.__playwright__binding__; delete window.__pwInitScripts; });
await page.goto('https://abrahamjuliot.github.io/creepjs/');
```

**Notes:**
- Use `--user-data-dir` with a unique temporary folder to avoid conflicts with running Chromium instances
- Prefer `--proxy-server` or [per-context proxies](PER_CONTEXT_FINGERPRINT.md) (ENT Tier1); auto timezone/locale detection applies in both cases
- Avoid framework-specific proxy/auth options (e.g., `page.authenticate()`), which disable BotBrowser's geo-detection and may leak location information

Examples: [Playwright](examples/playwright/) • [Puppeteer](examples/puppeteer/)

**More options:**
- Framework-less approach: [`--bot-script`](CLI_FLAGS.md#flag-bot-script) + [CDP](examples/bot-script/) (privileged context, earlier hook, fewer artifacts)
- Docker: [docker/README.md](docker/)
- Full flags: [CLI Flag Directory](CLI_FLAGS.md#flag-directory)
- Setup guides: [docs/guides](docs/guides/)

<a id="builds"></a>
## Builds

BotBrowser ships in two builds. Both share the same fingerprint protection model, profile format, and documented CLI/CDP interfaces. Capability availability still depends on the active profile package and subscription tier.

| | Standard Build | Trimmed Build (ENT Tier3) |
|---|---|---|
| **Distribution** | Public [releases](https://github.com/botswin/BotBrowser/releases) | Enterprise channel only |
| **Built for** | Long-running and interactive sessions | Short-session, high-concurrency automation |
| **Browser feature surface** | Full | Tuned for short-session workloads |
| **Fingerprint protection** | Same | Same |
| **Per-Context Fingerprint** | Same | Same |
| **Profile compatibility** | Same | Same |

**Linux x64 benchmark (400 official samples, `1..20 contexts × 10 repeats × 2 builds`)**: Trimmed Build cuts wall time by **62%**, per-context creation by **85%**, first navigation by **38%**, CPU peak by **68%**, PSS peak by **31%** versus Standard, with **100% success rate** and **0 residual processes** for both builds.

Choose Trimmed Build when context spin-up, CPU peak, or shared memory limits density. Choose Standard Build for interactive workflows and the full browser feature surface.

Product overview, engineering design, FAQ: [TRIMMED_BUILD.md](TRIMMED_BUILD.md). Full performance table: [BENCHMARK.md#trimmed-build](BENCHMARK.md#trimmed-build). Access: [Enterprise](https://botbrowser.io/en/enterprise/) or [Pricing](https://botbrowser.io/en/pricing/).

## Feature Reference

> Configuration priority: [CLI flags](CLI_FLAGS.md) (highest) > [Profile configs](profiles/PROFILE_CONFIGS.md) > defaults. Timezone, locale, and language auto-derive from your proxy IP.

### Network & Proxy

| Feature | Reference | Guide |
|---------|-----------|-------|
| Proxy with embedded credentials (HTTP/HTTPS/SOCKS5/SOCKS5H/QUIC) | [--proxy-server](CLI_FLAGS.md#flag-proxy-server) | [Guide](docs/guides/network/PROXY_CONFIGURATION.md) |
| QUIC proxy routing with MASQUE CONNECT-UDP | [--proxy-server](CLI_FLAGS.md#flag-proxy-server) | [Guide](docs/guides/network/QUIC_PROXY.md) |
| Regex-based proxy routing rules | [--proxy-bypass-rgx](CLI_FLAGS.md#flag-proxy-bypass-rgx) | [Guide](docs/guides/network/PROXY_SELECTIVE_ROUTING.md) |
| Per-context proxy with auto geo-detection | [Per-Context Fingerprint](PER_CONTEXT_FINGERPRINT.md) | [Guide](docs/guides/network/PER_CONTEXT_PROXY.md) |
| Dynamic proxy switching at runtime | [Dynamic Proxy Switching](ADVANCED_FEATURES.md#dynamic-proxy-switching) | [Guide](docs/guides/network/DYNAMIC_PROXY_SWITCHING.md) |
| UDP over SOCKS5 (QUIC/STUN tunneling) | [UDP over SOCKS5](CLI_FLAGS.md#udp-over-socks5-ent-tier3) | [Guide](docs/guides/network/UDP_OVER_SOCKS5.md) |
| PAC-like request callback and synthetic responses (ENT Tier3) | [`--proxy-pac-url`](CLI_FLAGS.md#flag-proxy-pac-url) | [Guide](docs/guides/network/PAC_REQUEST_POLICY.md) |
| Local DNS solver | [--bot-local-dns](CLI_FLAGS.md#flag-bot-local-dns) | [Guide](docs/guides/network/DNS_LEAK_PREVENTION.md) |
| Port protection for local services | [--bot-port-protection](CLI_FLAGS.md#flag-bot-port-protection) | [Guide](docs/guides/network/PORT_PROTECTION.md) |
| WebRTC leak protection (SDP/ICE control) | [WebRTC Leak Protection](ADVANCED_FEATURES.md#webrtc-leak-protection) | [Guide](docs/guides/network/WEBRTC_LEAK_PREVENTION.md) |

### Fingerprint & Rendering

| Feature | Reference | Guide |
|---------|-----------|-------|
| Canvas / WebGL / WebGPU deterministic noise | [Multi-Layer Noise](ADVANCED_FEATURES.md#multi-layer-fingerprint-noise) | [Canvas](docs/guides/fingerprint/CANVAS.md) · [WebGL](docs/guides/fingerprint/WEBGL.md) |
| AudioContext noise calibration | [Multi-Layer Noise](ADVANCED_FEATURES.md#multi-layer-fingerprint-noise) | [Guide](docs/guides/fingerprint/AUDIO.md) |
| Text metrics & ClientRects noise | [Multi-Layer Noise](ADVANCED_FEATURES.md#multi-layer-fingerprint-noise) | [Guide](docs/guides/fingerprint/FONT.md) |
| Deterministic noise seeds (reproducible per-tenant) | [--bot-noise-seed](CLI_FLAGS.md#flag-bot-noise-seed) | [Guide](docs/guides/fingerprint/NOISE_SEED_REPRODUCIBILITY.md) |
| Performance timing protection (27 browser operations) | [Performance Timing Protection](ADVANCED_FEATURES.md#performance-timing-protection) | [Guide](docs/guides/fingerprint/PERFORMANCE_TIMING.md) |
| Video FPS control for media workloads | [--bot-video-fps](CLI_FLAGS.md#flag-bot-video-fps) | [Guide](docs/guides/fingerprint/FPS_CONTROL.md#video-fps-control) |
| Stack depth fingerprint control (main/Worker/WASM) | [Stack Depth Control](ADVANCED_FEATURES.md#stack-depth-control) | [Guide](docs/guides/fingerprint/STACK_DEPTH.md) |
| Memory and storage quota control | [--bot-js-heap-size-limit / --bot-storage-quota](CLI_FLAGS.md#flag-bot-js-heap-size-limit) | [Guide](docs/guides/fingerprint/STORAGE_QUOTA.md#runtime-overrides) |
| Network information policies (profile/native/custom JSON) | [Network Info Privacy](ADVANCED_FEATURES.md#network-info-privacy) | [Guide](docs/guides/fingerprint/NAVIGATOR_PROPERTIES.md) |
| CPU core scaling protection | [CPU Core Scaling](ADVANCED_FEATURES.md#cpu-core-scaling) | [Guide](docs/guides/fingerprint/CPU_CORE_SCALING.md) |
| Cross-platform font engine (Win/Mac/Android) | [Font Engine](ADVANCED_FEATURES.md#cross-platform-font-engine) | [Guide](docs/guides/fingerprint/FONT.md) |
| Profile-backed permission states | [Complete Fingerprint Control](ADVANCED_FEATURES.md#complete-fingerprint-control) | [Guide](docs/guides/fingerprint/PERMISSIONS.md) |
| GPU simulation on headless servers | [Headless Compatibility](ADVANCED_FEATURES.md#headless-incognito-compatibility) | [Guide](docs/guides/fingerprint/INCOGNITO.md) |

### Identity & Platform

| Feature | Reference | Guide |
|---------|-----------|-------|
| Cross-platform profile portability (Win / Mac / Linux) | [Advanced Features](ADVANCED_FEATURES.md) | [Guide](docs/guides/platform/CROSS_PLATFORM_PROFILES.md) |
| CPU-level consistency (Intel / AMD / ARM) | [Overview](docs/guides/platform/CPU_CONSISTENCY.md#overview) | [Guide](docs/guides/platform/CPU_CONSISTENCY.md) |
| Built-in HEVC decoding on Linux and Windows hosts | [--bot-media-types](CLI_FLAGS.md#flag-bot-media-types) | [Guide](docs/guides/fingerprint/MIME_CODEC.md#hevc-playback) |
| Browser brand switching (Chrome/Edge/Brave/Opera) | [`--bot-browser-brand`](CLI_FLAGS.md#flag-bot-browser-brand) | [Guide](docs/guides/identity/BROWSER_BRAND_ALIGNMENT.md) |
| Custom User-Agent with full userAgentData control | [`--bot-ua-full-version`](CLI_FLAGS.md#flag-bot-ua-full-version) | [Guide](docs/guides/identity/CUSTOM_USER_AGENT.md) |
| Client Hints alignment (DPR, device-memory, UA-CH) | [Browser & OS](ADVANCED_FEATURES.md#browser-os-fingerprinting) | [Guide](docs/guides/fingerprint/NAVIGATOR_PROPERTIES.md) |
| Android WebView emulation | [`--bot-browser-brand`](CLI_FLAGS.md#flag-bot-browser-brand) | [Guide](docs/guides/platform/ANDROID_WEBVIEW.md) |
| WebKit-family profile consistency (ENT Tier4) | [Feature Page](WEBKIT_PROFILE_CONSISTENCY.md) | [Guide](docs/guides/platform/WEBKIT_PROFILE_CONSISTENCY.md) |
| Chrome behavior emulation (HTTP/2, HTTP/3, headers) | [Chrome Behavior](ADVANCED_FEATURES.md#chrome-behavior-emulation) | |

### Automation & Scripting

| Feature | Reference | Guide |
|---------|-----------|-------|
| Playwright / Puppeteer integration | [Examples](examples/) | [Playwright](docs/guides/getting-started/PLAYWRIGHT.md) · [Puppeteer](docs/guides/getting-started/PUPPETEER.md) |
| Framework-less bot-script (chrome.debugger API) | [--bot-script](CLI_FLAGS.md#flag-bot-script) | [Guide](docs/guides/getting-started/BOT_SCRIPT.md) |
| CDP mouse move coalescing | [--bot-cdp-coalesce](CLI_FLAGS.md#flag-bot-cdp-coalesce) | [Guide](docs/guides/getting-started/AUTOMATION_CONSISTENCY.md#cdp-mouse-move-coalescing) |
| Per-context fingerprint (multiple profiles per process) | [Per-Context Fingerprint](PER_CONTEXT_FINGERPRINT.md) | [Guide](docs/guides/identity/MULTI_ACCOUNT_ISOLATION.md) |
| Console message suppression | [--bot-disable-console-message](CLI_FLAGS.md#flag-bot-disable-console-message) | [Guide](docs/guides/fingerprint/CONSOLE_SUPPRESSION.md) |
| Headless / GUI parity | [Headless Compatibility](ADVANCED_FEATURES.md#headless-incognito-compatibility) | [Guide](docs/guides/fingerprint/INCOGNITO.md) |
| Mirror: distributed privacy consistency | [Mirror Documentation](tools/mirror/) | [Guide](docs/guides/deployment/MIRROR_DISTRIBUTED.md) |
| CanvasLab: Canvas 2D / WebGL / WebGL2 recorder and ENT Tier4 Canvas Replay | [--bot-canvas-record-file](CLI_FLAGS.md#flag-bot-canvas-record-file) | [Guide](docs/guides/getting-started/CANVASLAB.md) |
| AudioLab: Web Audio API recorder | [--bot-audio-record-file](CLI_FLAGS.md#flag-bot-audio-record-file) | [Guide](docs/guides/getting-started/AUDIOLAB.md) |
| V8Log Forensics and API filters | [--bot-v8-log](CLI_FLAGS.md#flag-bot-v8-log) | [Guide](docs/guides/getting-started/V8LOG.md) · [Tool](tools/v8log/) |

### Session & Behavior

| Feature | Reference | Guide |
|---------|-----------|-------|
| Cookie management (inline JSON or file) | [--bot-cookies](CLI_FLAGS.md#flag-bot-cookies) | [Guide](docs/guides/identity/COOKIE_MANAGEMENT.md) |
| Bookmark injection | [--bot-bookmarks](CLI_FLAGS.md#flag-bot-bookmarks) | [Guide](docs/guides/identity/BOOKMARK_SEEDING.md) |
| History injection (random or precise count) | [--bot-inject-random-history](CLI_FLAGS.md#flag-bot-inject-random-history) | [Guide](docs/guides/identity/HISTORY_SEEDING.md) |
| `X-Client-Data` control in browser contexts | [--bot-enable-variations-in-context](CLI_FLAGS.md#flag-bot-enable-variations-in-context) | [Guide](docs/guides/fingerprint/INCOGNITO.md) |
| Always-active windows (anti-focus-tracking) | [Active Window](ADVANCED_FEATURES.md#active-window-emulation) | [Guide](docs/guides/fingerprint/ACTIVE_WINDOW.md) |
| Custom HTTP headers (CLI + CDP) | [--bot-custom-headers](CLI_FLAGS.md#flag-bot-custom-headers) | [Guide](docs/guides/network/CUSTOM_HTTP_HEADERS.md) |
| Plaintext storage access (cookies, localStorage) | [Storage Access](examples/storage-access/) | [Guide](docs/guides/identity/STORAGE_ACCESS.md) |
| Frame timestamp cadence | [--bot-fps](CLI_FLAGS.md#flag-bot-fps) | [Guide](docs/guides/fingerprint/FPS_CONTROL.md) |
| Timing scale (performance.now compression) | [--bot-time-scale](CLI_FLAGS.md#flag-bot-time-scale) | [Guide](docs/guides/fingerprint/PERFORMANCE.md) |
| Window/screen dimension control | [--bot-window](CLI_FLAGS.md#flag-bot-window) | [Guide](docs/guides/fingerprint/SCREEN_WINDOW.md) |
| Mobile screen orientation control | [--bot-orientation](CLI_FLAGS.md#flag-bot-orientation) | [Guide](docs/guides/platform/DEVICE_EMULATION.md) |
| Mobile keyboard visual viewport control | [--bot-mobile-keyboard](CLI_FLAGS.md#flag-bot-mobile-keyboard) | [Guide](docs/guides/platform/DEVICE_EMULATION.md#mobile-keyboard-visual-viewport) |

## Fingerprint Protection Implementation: Privacy Controls → Technical Design → Validation

This reference maps privacy protection goals to BotBrowser implementation details and validation evidence.

| Privacy Protection | Implementation | Reference |
|---|---|---|
| API standardization | Profile-aware browser API behavior stays aligned with the selected browser family across supported platforms | [ADVANCED_FEATURES#Chrome Behavior Emulation](ADVANCED_FEATURES.md#chrome-behavior-emulation) |
| Execution environment protection | Isolated execution context limits framework artifacts in page context | [ADVANCED_FEATURES#Playwright/Puppeteer Integration](ADVANCED_FEATURES.md#playwright-puppeteer-integration) |
| Graphics rendering consistency | Deterministic noise across Canvas, WebGL, WebGPU, and audio protects supported graphics readback paths | [ADVANCED_FEATURES#Graphics & Rendering Engine](ADVANCED_FEATURES.md#graphics-rendering-engine) |
| GPU fingerprint consistency | Canvas and WebGPU rendering apply profile-backed graphics policy across supported software and hardware paths | [CHANGELOG#2025-12-08](CHANGELOG.md#2025-12-08) |
| Typography consistency | Embedded font engines apply the profile's target font inventory, selection, fallback order, and text measurement behavior across supported hosts | [ADVANCED_FEATURES#Cross-Platform Font Engine](ADVANCED_FEATURES.md#cross-platform-font-engine) |
| Device capabilities | Profile-based device properties apply the selected device policy across supported hosts | [Profile Configs](profiles/PROFILE_CONFIGS.md) |
| Network topology privacy | WebRTC signaling follows profile-backed SDP and ICE controls on supported paths | [ADVANCED_FEATURES#WebRTC Leak Protection](ADVANCED_FEATURES.md#webrtc-leak-protection) |
| User agent coherence | Browser brand and version settings keep the User-Agent and Client Hints aligned with the selected profile policy | [CLI_FLAGS#Profile Configuration Override Flags](CLI_FLAGS.md#profile-configuration-override-flags) |
| Header to API parity | Client Hints headers and JavaScript-visible values follow the active profile on supported surfaces | [ADVANCED_FEATURES#Browser & OS Fingerprinting](ADVANCED_FEATURES.md#browser-os-fingerprinting) |
| Execution mode parity | GPU, WebGPU, and media policies remain active in both headless and headed modes on supported host paths | [ADVANCED_FEATURES#Headless & Incognito Compatibility](ADVANCED_FEATURES.md#headless-incognito-compatibility) |
| DNS privacy | Use SOCKS5H to keep page hostname resolution with the proxy, or the local DNS solver (ENT Tier1) to resolve on the local machine when the proxy's DNS is not usable | [CLI_FLAGS#Enhanced Proxy Configuration](CLI_FLAGS.md#enhanced-proxy-configuration) |
| Public IP discovery | Customizable IP lookup backend for geo derivation via `--bot-ip-service`; comma-separated endpoints are tried one at a time, with fallback when the active endpoint is unavailable | [CLI_FLAGS#--bot-ip-service](CLI_FLAGS.md#flag-bot-ip-service) |
| Protocol behavior | Chromium's network stack executes the active profile's supported HTTP/2 and HTTP/3 policy | [ADVANCED_FEATURES#Chrome Behavior Emulation](ADVANCED_FEATURES.md#chrome-behavior-emulation) |
| TLS behavior consistency | Network protocol behavior aligned with the active profile family across supported platforms | [CHANGELOG](CHANGELOG.md) |
| DRM capability consistency | Profile-backed Widevine policy controls supported license-challenge and EME capability surfaces | [ADVANCED_FEATURES](ADVANCED_FEATURES.md#complete-fingerprint-control) |
| Authentication capability consistency | WebAuthn client capabilities follow the profile's target platform on supported surfaces | [ADVANCED_FEATURES](ADVANCED_FEATURES.md#complete-fingerprint-control) |

**[Advanced Features (architecture & design) →](ADVANCED_FEATURES.md)** | **[CLI Flags (all options) →](CLI_FLAGS.md)**

---

## Fingerprint Protection Validation

Fingerprint protection validated across 60+ tracking systems. See [DISCLAIMER](DISCLAIMER.md) for authorized use.

<table cellspacing="0" cellpadding="8">
  <tr>
    <td width="20%"><strong><a href="tests/tests/antibots/cloudflare.spec.ts">Cloudflare Protection Validation</a></strong></td>
    <td width="30%"><a href="//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-cloudflare-turnstile">▶️ Validation Recording</a></td>
    <td width="20%"><strong><a href="tests/tests/antibots/creepjs.spec.ts">CreepJS Fingerprint Analysis</a></strong></td>
    <td width="30%"><a href="//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-creepjs-creepjs">▶️ Desktop Protection</a> / <a href="//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-creepjs-creepjs-Android">▶️ Android Profile</a></td>
  </tr>
  <tr>
    <td width="20%"><strong><a href="tests/tests/antibots/datadome.spec.ts">DataDome Detection Environment</a></strong></td>
    <td width="30%"><a href="//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-datadome-fifa">▶️ Scenario Analysis</a></td>
    <td width="20%"><strong><a href="tests/tests/antibots/fingerprintjs.spec.ts">FingerprintJS Pro Analysis</a></strong></td>
    <td width="30%"><a href="//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-fingerprintjs-botdetection">▶️ Tracking Methodology</a></td>
  </tr>
  <tr>
    <td width="20%"><strong><a href="tests/tests/antibots/perimeterx.spec.ts">PerimeterX Protection Study</a></strong></td>
    <td width="30%"><a href="//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-perimeterx-zillow">▶️ Protection Validation</a></td>
    <td width="20%"><strong><a href="tests/tests/antibots/pixelscan.spec.ts">Pixelscan Fingerprint Assessment</a></strong></td>
    <td width="30%"><a href="//botswin.github.io/BotBrowser/video_player/index.html?video=antibots-pixelscan-pixelscan">▶️ Comprehensive Study</a></td>
  </tr>
</table>

### Cross-Platform Protection Validation
- **Windows Profile on macOS:** Fingerprint protection maintained so privacy defenses remain effective across platforms
- **Android Emulation on Desktop (PRO):** Mobile API parity enables fingerprint testing for cross-device privacy research
- **Headless vs GUI Mode:** Profile-backed fingerprint policies remain active in both execution modes on supported host paths

**[Complete Validation Results & Research Data →](VALIDATION.md)**

---

## Engine Internals

BotBrowser's engine is built in-house on top of Chromium, with no forks or external project dependencies. Selected patch examples, build configurations, and the Chromium source directory tree are published in [patches/](patches/). The full core remains proprietary.

How each release moves from upstream Chromium to a signed-off build: [ENGINEERING.md](ENGINEERING.md).

---

## Resources & Support

### Documentation

- [Guides](docs/guides/README.md) - Setup and troubleshooting by workflow
- [Research blog](https://botbrowser.io/blog/) - Deep dives on fingerprint surfaces, proxy configuration, and deployment practices
- [llms.txt](llms.txt) - Indexed entry point for LLMs (project summary plus links to core docs and guides)
- [Installation Guide](INSTALLATION.md) - Platform-specific setup, Docker deployment, troubleshooting
- [Profile Configuration](profiles/PROFILE_CONFIGS.md) - Profile JSON field reference
- [Engineering Process](ENGINEERING.md) - How each release is ported, tested, audited and signed off
- [Validation Results](VALIDATION.md) - Research data across 60+ tracking systems
- [Performance Benchmark](BENCHMARK.md) - Speedometer 3.0, fingerprint API overhead, and scale performance data

### Support Channels

<table>
  <tr><td>Website</td><td>Documentation, guides, blog</td><td><a href="https://botbrowser.io">botbrowser.io</a></td></tr>
  <tr><td>Email</td><td>Technical questions, source code access</td><td><a href="mailto:support@botbrowser.io">support@botbrowser.io</a></td></tr>
  <tr><td>Telegram</td><td>Community support, quick questions</td><td><a href="https://t.me/botbrowser_support">@botbrowser_support</a></td></tr>
</table>

---

<a id="responsible-use"></a>
## Responsible Use

- Review the detailed [Responsible Use Guidelines](RESPONSIBLE_USE.md) and [Legal Disclaimer](DISCLAIMER.md) before requesting binaries or premium profiles.
- Maintain written authorization for every environment you test, and record the synthetic data sets you rely on.
- Contact the maintainers at [support@botbrowser.io](mailto:support@botbrowser.io) if you observe suspicious activity or need to report an abuse incident.

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.
