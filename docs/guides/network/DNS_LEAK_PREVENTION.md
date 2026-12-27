# DNS Leak Prevention

> Prevent DNS leak scenarios by controlling whether domain resolution uses local DNS or the proxy path.

---

<a id="prerequisites"></a>

## Prerequisites

- **BotBrowser binary** with a valid profile loaded via `--bot-profile`.
- **A proxy server** configured via `--proxy-server`.

---

<a id="quick-start"></a>

## Quick Start

Use `socks5h://` so the proxy resolves page hostnames:

```javascript
import { chromium } from "playwright-core";

const browser = await chromium.launch({
  executablePath: process.env.BOTBROWSER_EXEC_PATH,
  headless: true,
  args: [
    `--bot-profile=${process.env.BOT_PROFILE_PATH}`,
    "--proxy-server=socks5h://user:pass@proxy.example.com:1080",
  ],
});

const page = await browser.newPage();
await page.goto("https://example.com");
await browser.close();
```

---

<a id="how-it-works"></a>

## How It Works

### DNS Resolution Paths

When using a proxy, DNS queries can leak outside the tunnel and expose browsing activity. The resolution path depends on the proxy protocol and the LocalDNS setting.

Page hostnames are the hostnames of the sites and resources a page requests. Without `--bot-local-dns`, `socks5://`, `socks5h://` and `http://` proxies leave page hostname resolution to the proxy. `socks5h://` also keeps it there when `--bot-local-dns` is set. `--bot-local-dns` is a separate option for when the proxy's DNS is not usable.

**SOCKS5H protocol.** When you use `socks5h://` as the proxy protocol, the proxy server resolves the hostname. The hostname is sent through the tunnel instead of to the local resolver:

```bash
--proxy-server=socks5h://user:pass@proxy.example.com:1080
```

**Local DNS resolver (`--bot-local-dns`, ENT Tier1).** This flag makes the local machine resolve page hostnames for `socks5://` and `http://` proxies, through the built-in resolver or the DNS server you specify. It is not a leak protection layer: those lookups leave the local machine instead of the proxy. Use it when:

- The proxy provider blocks or rewrites DNS lookups.
- You want to control DNS resolution behavior independently from the proxy.
- You need consistent DNS behavior across different proxy providers.

For supported proxy connections, LocalDNS prefers destination addresses matching the active proxy connection. This is not a strict IPv4-only policy. See [IPv4-Only Proxy Compatibility](IPV4_ONLY_PROXY_COMPATIBILITY.md) for destination support and troubleshooting.

```bash
--bot-local-dns
--bot-local-dns=true
--bot-local-dns=8.8.8.8
--bot-local-dns=127.0.0.1:5353
```

Accepted values:

- Bare flag or `true`: resolve page hostnames through the browser's built-in resolver. If it returns no answer, the proxy resolves the name.
- `false`: disable LocalDNS and let the proxy resolve names.
- `IP` or `IP:port`: resolve page hostnames through the specified DNS server only. Port defaults to `53`. Invalid values are treated as `false`.

These values do not change page hostname resolution on `socks5h://` proxies, which stays with the proxy. STUN and TURN hostnames are covered in [WebRTC STUN and TURN hostnames](#webrtc-stun-turn-hostnames).

When a custom DNS server is configured, BotBrowser does not use the system resolver if the chosen DNS returns no answer.

**DNS prefetch handling.** Supported proxy and resolver configurations apply the selected resolution path to DNS prefetch requests as well.

---

<a id="common-scenarios"></a>

## Common Scenarios

### Using SOCKS5H for remote DNS resolution

The simplest approach. Use `socks5h://`:

```bash
# Page hostnames resolved by the proxy, also with --bot-local-dns
--proxy-server=socks5h://user:pass@proxy.example.com:1080
```

With `socks5h`, page hostnames are resolved by the proxy server instead of your local DNS resolver.

### Choosing a DNS resolution path

Choose one resolution path for each proxy configuration. Leave `--bot-local-dns` off when the proxy should resolve page hostnames, or use `socks5h://` to keep that true even when the flag is set. Add `--bot-local-dns` with `socks5://` or `http://` only when the local machine should resolve those page hostnames.

### HTTP/3 with SOCKS5H

With UDP proxying enabled in the profile (ENT Tier3), `socks5h://` also covers page hostnames for HTTP/3 connections. They are looked up through the proxy, over HTTPS. No extra flag is needed. To choose the DNS server used for these lookups, pass its public IP with `--bot-local-dns` (ENT Tier1):

```bash
--proxy-server=socks5h://user:pass@proxy.example.com:1080
--bot-local-dns=1.1.1.1
```

The server must support DNS over HTTPS at `https://<IP>/dns-query`. Give the IP without a port, or with port `53`.

<a id="webrtc-stun-turn-hostnames"></a>

### WebRTC STUN and TURN hostnames

With UDP proxying enabled in the profile (ENT Tier3), STUN and TURN hostnames used by WebRTC follow the proxy on Linux and Windows hosts:

| Proxy | `--bot-local-dns` | STUN and TURN hostnames |
|-------|-------------------|-------------------------|
| `http://` or `socks5://` | Not set | Left to the proxy |
| `http://` or `socks5://` | `true`, or any valid IP or `IP:port` | Resolved on the local machine, the same as page hostnames |
| `socks5h://` | Not set, `true`, a private IP, or an IP with a port other than `53` | Left to the proxy |
| `socks5h://` | A public DNS server IP (ENT Tier1) | Looked up through the proxy, over HTTPS, at that DNS server |

`false` and invalid values count as not set. If WebRTC needs UDP, use a SOCKS5 proxy that supports UDP. See [UDP over SOCKS5](UDP_OVER_SOCKS5.md).

### HTTP proxy DNS behavior

HTTP and HTTPS proxies use the CONNECT method for tunneling. Without `--bot-local-dns`, page hostnames are resolved by the proxy server, not locally:

```bash
--proxy-server=http://user:pass@proxy.example.com:8080
```

---

<a id="testing"></a>

## Verifying DNS Protection

To verify the selected path, inspect the browser's network diagnostics or the proxy provider's DNS records while loading a controlled hostname. For remote resolution, the provider should report the lookup. For local resolution, the lookup should remain on the configured local resolver path.

---

<a id="troubleshooting"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---------|----------|
| The provider does not report DNS lookups | Remove `--bot-local-dns`, or switch to `socks5h://`, when the proxy should resolve DNS. |
| DNS queries slow through proxy | Use `--bot-local-dns` with `socks5://` or `http://` when local resolution is allowed by your network policy. |
| Proxy blocks certain domains via DNS | Use `--bot-local-dns` to control DNS independently from the proxy provider. |
| DNS behavior differs on certain domains | Confirm whether `--bot-local-dns` is set and which proxy scheme is used for those requests, including per-context proxies. |

---

<a id="next-steps"></a>

## Next Steps

- [Proxy Configuration](PROXY_CONFIGURATION.md). Supported protocols including SOCKS5H.
- [IPv4-Only Proxy Compatibility](IPV4_ONLY_PROXY_COMPATIBILITY.md). Distinguish proxy endpoint and destination support.
- [WebRTC Leak Prevention](WEBRTC_LEAK_PREVENTION.md). Prevent real IP disclosure through WebRTC.
- [Port Protection](PORT_PROTECTION.md). Protect local service ports from being scanned.
- [UDP over SOCKS5](UDP_OVER_SOCKS5.md). Tunnel UDP traffic through the proxy.
- [CLI Flags Reference](../../../CLI_FLAGS.md). Complete list of all available flags.

---

**Related documentation:** [Advanced Features: Network Fingerprint Control](../../../ADVANCED_FEATURES.md#network-fingerprint-control) | [CLI Flags Reference](../../../CLI_FLAGS.md)

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [DNS Leak Prevention: Resolver Paths, Proxies, and Leak Tests](https://botbrowser.io/en/blog/dns-leak-prevention/)
- [Proxy, DNS, and WebRTC Consistency for a Coherent Browser Identity](https://botbrowser.io/en/blog/proxy-consistency-dns-webrtc/)
