# Puppeteer Proxy Configuration and Verification

> Configure a Puppeteer proxy with `--proxy-server`, verify the exit address, and compare Playwright proxy behavior without splitting the page between two framework intents.

---

<a id="prerequisites"></a>

## Prerequisites

- **BotBrowser binary** installed on your system. See [INSTALLATION.md](../../../INSTALLATION.md) for platform-specific setup.
- **Node.js** 18 or later (for the Puppeteer example and the Playwright comparison).
- **A profile file** (`.enc` for production, `.json` for local development).
- **A proxy server** with HTTP, HTTPS, SOCKS5, SOCKS5H, or QUIC proxy support.

---

<a id="quick-start"></a>

## Puppeteer proxy quick start

Start with a Puppeteer proxy in the browser launch arguments. Pass credentials and the full proxy URL through `--proxy-server`; a separate `page.authenticate()` call does not configure the same route or trigger BotBrowser's geographic derivation.

```javascript
import puppeteer from "puppeteer-core";

const browser = await puppeteer.launch({
  executablePath: process.env.BOTBROWSER_EXEC_PATH,
  headless: true,
  defaultViewport: null,
  args: [
    `--bot-profile=${process.env.BOT_PROFILE_PATH}`,
    "--proxy-server=http://user:pass@proxy.example.com:8080",
  ],
});

const page = await browser.newPage();
await page.goto("https://example.com");
console.log("Page title:", await page.title());
await browser.close();
```

BotBrowser auto-detects timezone, locale, and language from the proxy exit IP. No additional configuration is needed for geographic consistency.

---

<a id="how-it-works"></a>

## How It Works

BotBrowser extends the standard `--proxy-server` flag with two key enhancements:

1. **Embedded credentials.** Standard browsers require separate authentication. BotBrowser accepts `user:pass@host:port` directly in the proxy URL, eliminating the need for `page.authenticate()` or framework proxy options.

2. **Automatic geo-detection.** When a proxy is configured via `--proxy-server`, BotBrowser detects the proxy's exit IP and configures timezone, locale, and language to match. This happens before the first page loads. See [Proxy and Geolocation](PROXY_GEOLOCATION_ALIGNMENT.md) for the full pipeline.

### Supported Protocols

| Protocol | URL Prefix | Description |
|----------|-----------|-------------|
| HTTP | `http://` | Standard HTTP proxy |
| HTTPS | `https://` | TLS-encrypted proxy connection |
| SOCKS5 | `socks5://` | SOCKS5 proxy. Page hostnames are resolved by the proxy unless `--bot-local-dns` is set |
| SOCKS5H | `socks5h://` | SOCKS5 proxy with remote DNS resolution. Page hostnames stay with the proxy, also when `--bot-local-dns` is set |
| QUIC | `quic://` | QUIC proxy with HTTPS tunneling and MASQUE CONNECT-UDP support |

### Credential Format

Embed username and password directly in the proxy URL:

```
protocol://username:password@hostname:port
```

Examples:

```bash
# HTTP with credentials
--proxy-server=http://myuser:mypass@proxy.example.com:8080

# SOCKS5 with credentials
--proxy-server=socks5://myuser:mypass@proxy.example.com:1080

# SOCKS5H with credentials (DNS resolved through the proxy)
--proxy-server=socks5h://myuser:mypass@proxy.example.com:1080

# QUIC proxy with credentials
--proxy-server=quic://myuser:mypass@proxy.example.com:443
```

### Structured Usernames

Many proxy providers encode routing information in the username using commas or pipes. BotBrowser supports these formats:

```bash
--proxy-server=socks5://user_abc,type_mobile,country_GB,session_1234:password@portal.proxy.example.com:1080
```

Proxy credentials stay out of operational diagnostics and crash reports. Keep credentials in the profile or launch environment, and do not paste live credentials into public reports.

---

<a id="common-scenarios"></a>

## Verification and framework comparison

### Verify the proxy before trusting a Puppeteer launch

Read the exit address from a page you control before running the task. A successful browser launch does not prove that the page traffic used the proxy.

```javascript
const page = await browser.newPage();
const response = await page.goto("https://api.ipify.org?format=json");
console.log(await response.text());
```

The returned address should match the proxy provider's assigned exit. If it matches the host's direct address, log the browser arguments and check whether a framework-level `proxy` object replaced or omitted `--proxy-server`. Compare that result with the [Puppeteer proxy configuration and verification guide](https://botbrowser.io/en/blog/puppeteer-proxy-configuration-and-verification/) when launch options, direct traffic, or authentication failures need a task-level diagnostic path.

### Why use --proxy-server instead of framework proxy options

Always configure the proxy through `--proxy-server` in the browser launch arguments, not through Playwright's `proxy` option or Puppeteer's `page.authenticate()`.

```javascript
// Correct: BotBrowser handles proxy and auto-detects geo info
const browser = await chromium.launch({
  executablePath: BOTBROWSER_EXEC_PATH,
  headless: true,
  args: [
    `--bot-profile=${BOT_PROFILE_PATH}`,
    "--proxy-server=http://user:pass@proxy.example.com:8080",
  ],
});

// Avoid: Playwright's built-in proxy skips BotBrowser's geo-detection
const otherBrowser = await chromium.launch({
  proxy: { server: "http://proxy.example.com:8080" }, // Not recommended
});
```

Using `--proxy-server` ensures BotBrowser can detect the proxy's geographic location and configure timezone, locale, and language automatically. Framework proxy options operate at a different layer and do not trigger this detection.

### Playwright comparison with SOCKS5

```javascript
import { chromium } from "playwright-core";

const browser = await chromium.launch({
  executablePath: process.env.BOTBROWSER_EXEC_PATH,
  headless: true,
  args: [
    `--bot-profile=${process.env.BOT_PROFILE_PATH}`,
    "--proxy-server=socks5://user:pass@proxy.example.com:1080",
  ],
});

const page = await browser.newPage();
await page.addInitScript(() => {
  delete window.__playwright__binding__;
  delete window.__pwInitScripts;
});

await page.goto("https://example.com");
await browser.close();
```

### Puppeteer versus Playwright with a SOCKS5 proxy

Puppeteer's `--proxy-server` argument and Playwright's `launch({ proxy })` option are both passed to Chromium, but only the launch argument keeps the credentials, the SOCKS5 remote-DNS choice, and BotBrowser's geo-detection in one place. Pass the same URL you would use on the command line:

```javascript
// Puppeteer + SOCKS5: the URL carries the protocol, credentials, host, and port
const browser = await puppeteer.launch({
  executablePath: process.env.BOTBROWSER_EXEC_PATH,
  headless: true,
  args: [
    `--bot-profile=${process.env.BOT_PROFILE_PATH}`,
    "--proxy-server=socks5://user:pass@proxy.example.com:1080",
  ],
});
```

```javascript
// Playwright + SOCKS5H: page hostnames resolve through the proxy
const browser = await chromium.launch({
  executablePath: process.env.BOTBROWSER_EXEC_PATH,
  headless: true,
  args: [
    `--bot-profile=${process.env.BOT_PROFILE_PATH}`,
    "--proxy-server=socks5h://user:pass@proxy.example.com:1080",
  ],
});
```

| Requirement | Puppeteer proxy | Playwright proxy | BotBrowser behavior |
|------|-----------|------------|-------------------|
| Proxy URL with credentials | `args: ["--proxy-server=..."]` | `args: ["--proxy-server=..."]` | Keep the URL in launch arguments |
| Username/password prompt | `page.authenticate()` | `launch({ proxy: { username, password } })` | Not needed; geographic derivation reads the launch argument |
| Remote DNS for SOCKS5 | `socks5h://` in the URL | `socks5h://` in the URL | `socks5://` also leaves page hostnames to the proxy unless `--bot-local-dns` is set |
| Headless and headful runs | same flag | same flag | The proxy layer does not depend on `headless` |

The Puppeteer launch path comes first. The Playwright example shows the one framework difference that matters: whether the proxy URL reaches `--proxy-server` unchanged.

`socks5://` versus `socks5h://` is the only difference between the two snippets above. It changes who resolves the hostname, not which port or credentials you use. If a run works in a browser started by hand but fails under Puppeteer, compare the resolved `--proxy-server` value first: a framework-level proxy object usually strips it back to `http://`.

### Headless browser proxy setup checklist

1. Put `--proxy-server` in the launch arguments, not in the framework's proxy option.
2. Check the URL format is `protocol://username:password@hostname:port` and that reserved characters in the password are percent-encoded.
3. Choose `socks5h://` or `socks5://` for SOCKS5 endpoints, and `http://` or `https://` when the provider only exposes an HTTP CONNECT endpoint. Without `--bot-local-dns`, `socks5h://`, `socks5://` and `http://` leave resolution of page hostnames to the proxy. `socks5h://` keeps it there even when `--bot-local-dns` is set.
4. Launch once with the proxy and read the exit IP, timezone, and locale from the page before trusting the profile. See [Proxy and Geolocation](PROXY_GEOLOCATION_ALIGNMENT.md).

### Using SOCKS5H for remote DNS resolution

When privacy requires that DNS queries also go through the proxy tunnel, use `socks5h://`. This prevents DNS queries from leaking to your local resolver.

```bash
--proxy-server=socks5h://user:pass@proxy.example.com:1080
```

With `socks5h`, the proxy server resolves page hostnames instead of your local DNS resolver.

### PAC routing and request callback

Use the standard `--proxy-pac-url` flag when proxy routing should be controlled by a PAC script:

```bash
--proxy-pac-url=file:///absolute/path/to/proxy.pac
```

Standard PAC routing works through `FindProxyForURL(url, host)`. Approved ENT Tier3 profiles can also define BotBrowser's trusted request callback in the same PAC script:

```javascript
function BotBrowserFindProxyForRequest(url, host, method, headersB64, bodyB64, bodyState) {
  if (shExpMatch(url, "https://media.example.test/*")) {
    return "SOCKS5 media-user:media-pass@media-proxy.example.net:1080";
  }
  return "CONTINUE";
}
```

Standard and request-aware PAC routes can include proxy credentials. Approved request callbacks loaded from `file:` or `data:` PAC sources can also return `RESPONSE <raw_http_response_b64>` or `RESPONSE_FILE <path>` for controlled synthetic responses. Keep PAC sources explicit and controlled. Use PAC auto-detect/WPAD only for standard routing. See [PAC-Like Request Callback](PAC_REQUEST_POLICY.md).

For profiles with PAC handling enabled, PAC routing can apply to the whole browser. A context PAC remains authoritative; otherwise, launch-level PAC applies.

---

<a id="troubleshooting"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---------|----------|
| Proxy authentication fails | Verify credentials are embedded in the URL. Do not use `page.authenticate()`. |
| Puppeteer or Playwright reports a proxy error while a manual launch works | Log the browser arguments; a framework `proxy` object can replace `--proxy-server`. Pass the full URL in `args`. |
| SOCKS5 proxy resolves a hostname the target cannot see | Use `socks5h://` so the proxy resolves it inside the tunnel. |
| Timezone does not match proxy location | Use `--proxy-server` in launch args, not framework proxy options. |
| Special characters in password | URL-encode special characters (e.g., `@` becomes `%40`, `#` becomes `%23`). |
| Target lookups appear on the local resolver | Remove `--bot-local-dns`, or use `socks5h://` so page hostnames resolve through the proxy. |
| Structured username not working | Ensure commas and pipes are in the username portion, not the password. |
| QUIC proxy does not carry HTTP/3 traffic | Confirm the proxy supports MASQUE CONNECT-UDP and that QUIC is not disabled for the browser session. |

---

<a id="next-steps"></a>

## Next Steps

- [Proxy and Geolocation](PROXY_GEOLOCATION_ALIGNMENT.md). How BotBrowser auto-detects geographic signals from your proxy IP.
- [Per-Context Proxy](PER_CONTEXT_PROXY.md). Assign different proxies to different BrowserContexts.
- [Dynamic Proxy Switching](DYNAMIC_PROXY_SWITCHING.md). Change proxy at runtime without restarting.
- [QUIC Proxy Routing](QUIC_PROXY.md). Route HTTPS and HTTP/3 traffic through a `quic://` proxy.
- [PAC-Like Request Callback](PAC_REQUEST_POLICY.md). Use trusted PAC scripts for routing and enterprise request callback workflows.
- [WebRTC Leak Prevention](WEBRTC_LEAK_PREVENTION.md). Protect against IP disclosure through WebRTC.
- [DNS Leak Prevention](DNS_LEAK_PREVENTION.md). Prevent DNS queries from leaking outside the proxy tunnel.
- [IPv4-Only Proxy Compatibility](IPV4_ONLY_PROXY_COMPATIBILITY.md). Check destination address-family support and tunnel rejections.
- [CLI Flags Reference](../../../CLI_FLAGS.md). Complete list of all available flags.

---

**Related documentation:** [CLI Flags Reference](../../../CLI_FLAGS.md) | [Advanced Features](../../../ADVANCED_FEATURES.md) | [Getting Started with Playwright](../getting-started/PLAYWRIGHT.md)

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [Browser proxy configuration for SOCKS5 and HTTP](https://botbrowser.io/en/blog/proxy-configuration/)
- [Verify Proxy Egress IP in BotBrowser Launcher](https://botbrowser.io/en/blog/botbrowser-launcher-proxy-egress-verification/)
- [HTTP Proxy Semantics and Browser Requests](https://botbrowser.io/en/blog/http-proxy-semantics-and-browser-requests/)
- [Proxy Configuration Overview: A Browser Network Decision Map](https://botbrowser.io/en/blog/proxy-configuration-overview/)
