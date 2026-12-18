# Linux GPU Backend Selection

> Choose the software rendering backend on Linux servers without a GPU. BotBrowser's built-in software rendering is the default and keeps WebGL, WebGL2, and WebGPU available with consistent output. System Mesa (llvmpipe) is an opt-in alternative for faster WebGL rendering.

---

<a id="prerequisites"></a>

## Prerequisites

- **Ubuntu 20.04 or later** (22.04 recommended). Debian 11/12 also works.
- **BotBrowser Ubuntu binary** installed via `.deb` or the install script. See [Installation Guide](../../../INSTALLATION.md).
- **A profile file** (`.enc` for production).
- **Xvfb** for headed sessions on servers. See [Headless Server Setup](HEADLESS_SERVER_SETUP.md).

> **Note:** Ubuntu/Linux binaries require an ENT Plan Tier 1 or higher subscription. `--bot-gpu-emulation` requires ENT Tier 2.

---

<a id="quick-start"></a>

## Quick Start

### Default: built-in software rendering

No GPU flags are needed. On a host without a GPU, BotBrowser uses its built-in software rendering in both headed and headless sessions:

```bash
chromium-browser \
    --headless \
    --no-sandbox \
    --user-data-dir="$(mktemp -d)" \
    --bot-profile="/path/to/profile.enc" \
    --proxy-server=socks5://user:pass@proxy.example.com:1080
```

WebGL, WebGL2, and WebGPU stay available, and rendering output is the same across headed and headless sessions and across hosts. This is deliberate: BotBrowser keeps the built-in path even when Mesa is installed, so installing or removing system graphics packages does not change your output.

### Optional: system Mesa (llvmpipe) for faster WebGL

Install the Mesa packages and add `--use-angle=gl`:

```bash
sudo apt-get update
sudo apt-get install -y libgl1-mesa-dri libglx-mesa0 libegl-mesa0

chromium-browser \
    --headless \
    --no-sandbox \
    --user-data-dir="$(mktemp -d)" \
    --bot-profile="/path/to/profile.enc" \
    --use-angle=gl
```

With `--use-angle=gl`, WebGL rendering runs on Mesa llvmpipe. In our tests on a Debian 12 container without a GPU, WebGL-heavy pages rendered roughly 1.7 to 2 times faster than with the default. The GPU vendor and renderer reported to pages still come from the profile.

Do not add `--bot-gpu-emulation=false` to this setup. See [`--bot-gpu-emulation` modes](#gpu-emulation-modes).

---

<a id="how-it-works"></a>

## How It Works

<a id="backend-comparison"></a>

### Backend Comparison

| Setup | Flags | WebGL / WebGL2 | WebGPU adapter | Output |
|-------|-------|----------------|----------------|--------|
| **Built-in software rendering** (default) | none | yes | yes | Same across headed, headless, and hosts |
| **Mesa llvmpipe** | `--use-angle=gl` | yes | yes (adapter and device) | WebGL image output and some WebGL2 values differ from the default |
| Mesa lavapipe (bare metal) | `--use-angle=vulkan --enable-features=Vulkan,DefaultANGLEVulkan,VulkanFromANGLE` | WebGL1 only on Ubuntu 22.04 | no | not production-viable |
| Mesa lavapipe (Docker) | same as above | no | no | not production-viable |
| `--bot-gpu-emulation=false` | `--bot-gpu-emulation=false` | can be unavailable on software-rendered hosts | yes | not recommended without a GPU |

Backend selection rules:

- **Without GPU flags**, BotBrowser always picks its built-in software rendering on a host without a GPU. Installed Mesa, EGL, or Vulkan packages do not change this.
- **Any explicit GPU flag** (`--use-angle`, `--use-gl`, `--enable-gpu`, or `--disable-gpu`) turns off BotBrowser's automatic selection and uses what you specified.
- **Switching backends changes WebGL output.** Different software rasterizers produce different pixels for the same shader. Canvas 2D output did not change in our tests, and the GPU identity reported to pages stays profile-controlled.

The legacy SwiftShader flag set (`--enable-unsafe-swiftshader`, `--use-gl=swiftshader`, `--ignore-gpu-blocklist`) is not needed with BotBrowser's default. The exception is `--bot-webgl=real` on Chromium 159 headless Linux without a GPU, see [Headless Server Setup](HEADLESS_SERVER_SETUP.md#troubleshooting).

**Mesa lavapipe** is the Vulkan software rasterizer. On Ubuntu 22.04 the packaged Mesa lacks Vulkan extensions ANGLE needs for WebGL2. Inside Docker, Vulkan driver loading is fragile and WebGL1 can also fail. Avoid this path.

**Bare `--disable-gpu`** disables WebGL and the WebGPU adapter on current Chromium. Do not use it.

---

<a id="common-scenarios"></a>

## Common Scenarios

<a id="migrate-from-swiftshader"></a>

### Migrate from a SwiftShader + `--disable-gpu` setup

A common legacy configuration:

```bash
# Legacy: not needed with BotBrowser
chromium-browser \
    --disable-gpu \
    --enable-unsafe-swiftshader \
    --enable-unsafe-webgpu \
    --use-gl=angle \
    --ignore-gpu-blocklist \
    --headless \
    --bot-profile="/path/to/profile.enc"
```

Replace with the default:

```bash
chromium-browser \
    --headless \
    --bot-profile="/path/to/profile.enc"
```

Add `--use-angle=gl` only if you want the Mesa llvmpipe path.

Flags to remove:

| Remove | Reason |
|--------|--------|
| `--disable-gpu` | Disables WebGL and WebGPU, and overrides BotBrowser's backend selection. |
| `--enable-unsafe-swiftshader` | Not needed; BotBrowser's default keeps WebGL available. |
| `--use-gl=swiftshader`, `--use-gl=angle` | Explicit backend flags turn off automatic selection. |
| `--ignore-gpu-blocklist` | Not needed with the default or `--use-angle=gl`. |
| `--enable-features=Vulkan,DefaultANGLEVulkan,VulkanFromANGLE`, `--use-angle=vulkan` | Forces the lavapipe path. |
| `--disable-vulkan-surface` | Only relevant to the Vulkan path. |
| `--bot-gpu-emulation=false` | Leaves GPU setup to Chromium, which can make WebGL unavailable on software-rendered hosts. |

Keep `--headless`, `--no-sandbox` (if used), all `--bot-*` flags, `--proxy-server`, and `--user-data-dir`.

<a id="gpu-emulation-modes"></a>

### `--bot-gpu-emulation` modes

| Value | Behavior |
|-------|----------|
| `true` (default) | Standard GPU emulation. Use this for profile-backed sessions. |
| `priority` | Standard emulation plus prioritized GPU and WebGPU command scheduling. For many concurrent BrowserContexts in one browser instance, where GPU work from sibling contexts can delay latency-sensitive pages. |
| `false` | BotBrowser does not apply its GPU emulation or backend configuration, and Chromium's native GPU behavior applies. On software-rendered hosts, including Mesa llvmpipe with `--use-angle=gl`, Chromium can then block WebGL. Not recommended on hosts without a GPU. |

```bash
chromium-browser \
    --headless \
    --no-sandbox \
    --bot-gpu-emulation=priority \
    --bot-profile="/path/to/profile.enc"
```

`priority` works with both the default backend and `--use-angle=gl`. On Linux and Windows hosts it also shortens the first 2D canvas readbacks after launch.

<a id="docker-deployment"></a>

### Docker deployment

The default backend needs no extra graphics packages. For the Mesa path, add the Mesa packages to your Dockerfile. Example fragment for an image based on [Docker Deployment](DOCKER_DEPLOYMENT.md):

```dockerfile
FROM --platform=linux/amd64 ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV DISPLAY=:10.0

RUN apt-get update && apt-get install -y \
    libnss3 libatk1.0-0 libatk-bridge2.0-0 libcups2 libdrm2 \
    libxcomposite1 libxdamage1 libxrandr2 libgbm1 libxkbcommon0 \
    libgtk-3-0 libpangocairo-1.0-0 libpango-1.0-0 \
    libwayland-client0 libwayland-server0 libdbus-1-3 \
    libatspi2.0-0 libasound2 libxss1 fonts-liberation libcurl4 \
    libgl1-mesa-dri libglx-mesa0 libegl-mesa0 \
    xvfb curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY botbrowser_*.deb /tmp/
RUN dpkg -i /tmp/botbrowser_*.deb || apt-get install -f -y \
    && rm /tmp/botbrowser_*.deb
```

And at launch:

```bash
chromium-browser \
    --headless \
    --no-sandbox \
    --use-angle=gl \
    --bot-profile=/app/profiles/profile.enc \
    --user-data-dir="$(mktemp -d)" \
    --remote-debugging-port=9222
```

For better container stability, run with `--shm-size=2g`:

```bash
docker run --rm --shm-size=2g your-botbrowser-image
```

<a id="with-noise-seed"></a>

### Keeping `--bot-noise-seed` reproducibility

`--bot-noise-seed` stays deterministic on either backend: the same seed on the same backend repeats its output, and different seeds produce different output. Because WebGL output depends on the backend, keep the backend fixed across a fleet when you compare seeded WebGL results:

```bash
chromium-browser --use-angle=gl \
    --bot-noise-seed=100 --bot-profile="/path/to/profile.enc" ...
```

See [Noise Seed Reproducibility](../fingerprint/NOISE_SEED_REPRODUCIBILITY.md).

<a id="verify-backend"></a>

### Verify the active backend

Open `chrome://gpu` in the running session and check the GL renderer string near the top: it names SwiftShader for the default and llvmpipe for the Mesa path. Pages cannot tell you this, because the WebGL vendor and renderer they see come from the profile.

---

<a id="troubleshooting"></a>

## Troubleshooting

### WebGL is unavailable

- **`--bot-gpu-emulation=false` is set.** Chromium's native GPU behavior then applies, which can block WebGL on software-rendered hosts. Remove it.
- **`--disable-gpu` is set.** Remove it.
- **You are on the Vulkan (lavapipe) path.** Remove `--use-angle=vulkan` and `--enable-features=Vulkan,DefaultANGLEVulkan,VulkanFromANGLE`.
- **Chromium 159 headless with `--bot-webgl=real`.** Add `--enable-unsafe-swiftshader`, see [Headless Server Setup](HEADLESS_SERVER_SETUP.md#troubleshooting).

### Mesa is installed but `chrome://gpu` still shows SwiftShader

Expected. BotBrowser uses its built-in software rendering by default even when Mesa is installed. Installing more packages (for example `libegl1` or `libvulkan1`) does not change this. Add `--use-angle=gl` to use Mesa.

### `libGL error: failed to load driver: swrast`

Mesa userspace is missing for the `--use-angle=gl` path:

```bash
sudo apt-get install -y libgl1-mesa-dri libglx-mesa0 libegl-mesa0
```

### WebGL pixel output changed after switching backends

Expected. Different software rasterizers produce different pixel output for the same shader, so `readPixels` and `toDataURL` results differ between the default backend and Mesa llvmpipe. Some WebGL2 values differ as well. The GPU identity reported to pages and `--bot-noise-seed` determinism are unchanged, and Canvas 2D output did not change in our tests.

---

<a id="related-documentation"></a>

## Related Documentation

- [Headless Server Setup](HEADLESS_SERVER_SETUP.md) - base Xvfb and system package setup
- [Docker Deployment](DOCKER_DEPLOYMENT.md) - full container template
- [Performance Optimization](PERFORMANCE_OPTIMIZATION.md) - other levers for startup and throughput
- [Performance Benchmark](../../../BENCHMARK.md) - BotBrowser's own fingerprint-protection overhead (Speedometer, fingerprint API latency, per-context scale)
- [WebGPU Fingerprint Protection](../fingerprint/WEBGPU.md) - how WebGPU adapter surfaces are controlled
- [WebGL Fingerprinting](../fingerprint/WEBGL.md) - WebGL parameter consistency
- [Noise Seed Reproducibility](../fingerprint/NOISE_SEED_REPRODUCIBILITY.md) - deterministic variance under `--bot-noise-seed`
- [CLI Flags: `--bot-gpu-emulation`](../../../CLI_FLAGS.md#flag-bot-gpu-emulation) and [`--bot-noise-seed`](../../../CLI_FLAGS.md#flag-bot-noise-seed)

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [Mesa llvmpipe vs SwiftShader for Chromium on Linux](https://botbrowser.io/en/blog/mesa-llvmpipe-vs-swiftshader-chromium-linux/)
- [WebGL Software Rendering, Capability Fallbacks, and Privacy](https://botbrowser.io/en/blog/webgl-software-rendering-and-privacy/)
