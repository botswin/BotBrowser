# WebRTC Leak Prevention

> Prevent WebRTC IP leaks by controlling ICE behavior and candidate exposure under proxy usage.

---

<a id="prerequisites"></a>

## Prerequisites

- **BotBrowser binary** with a valid profile loaded via `--bot-profile`.
- **A proxy server** configured via `--proxy-server` (recommended for full protection).

---

<a id="quick-start"></a>

## Quick Start

BotBrowser controls SDP and ICE candidates by default. Routing STUN through the proxy requires UDP proxying enabled in the profile (ENT Tier3) and a SOCKS5 proxy that supports UDP.

- With UDP proxying enabled in the profile (ENT Tier3): use a SOCKS5 proxy that supports UDP. If the proxy does not support UDP, do not add `--bot-webrtc-ice`.
- Without UDP proxying enabled: use `--bot-webrtc=disabled` when the page does not need WebRTC. If the page needs WebRTC, add `--bot-webrtc-ice=google` (ENT Tier1). This limits exposure but is not full protection.

Example with UDP proxying enabled in the profile (ENT Tier3) and a SOCKS5 proxy that supports UDP:

```javascript
import { chromium } from "playwright-core";

const browser = await chromium.launch({
  executablePath: process.env.BOTBROWSER_EXEC_PATH,
  headless: true,
  args: [
    `--bot-profile=${process.env.BOT_PROFILE_PATH}`,
    // Requires UDP proxying enabled in the profile (ENT Tier3) and a SOCKS5 proxy that supports UDP
    "--proxy-server=socks5://user:pass@proxy.example.com:1080",
  ],
});

const page = await browser.newPage();
await page.goto("https://browserleaks.com/webrtc");
await browser.close();
```

---

<a id="how-it-works"></a>

## How It Works

### How BotBrowser Protects Against WebRTC Leaks

WebRTC can expose network addresses even when other HTTP traffic uses a proxy. BotBrowser applies profile-backed SDP and ICE policy at the browser engine level.

BotBrowser implements protection at the browser engine level:

**SDP Control.** SDP offers and answers present consistent IPv4 and IPv6 address information matching your configured identity.

**ICE Candidate Control.** ICE candidates present a consistent network topology. Local IP addresses are not exposed through `RTCPeerConnection` events.

The profile supplies WebRTC codec capabilities; the browser still generates the offer and answer. When no ICE servers are configured by the page, BotBrowser does not add server-reflexive candidates. Host candidates keep their host type, while proxied server-reflexive candidates use the context's proxy address. With ICE server replacement enabled, candidate and statistics URLs name the page's own first usable STUN server.

When a proxy cannot carry datagrams, the default mode keeps unproxied traffic from leaving the host and presents the proxy address in candidate data. Use `--bot-webrtc=real` only when direct traffic is intended.

WebRTC offers use the profile's codec table, but normal browser negotiation still builds the SDP. Host candidates keep type `host`. A proxied server-reflexive candidate uses the owning context's proxy address. SOCKS5 UDP associate failures and successful relays each complete once, so the renderer receives either the requested relay address or the controlled fallback state without a duplicate resolution path.

### Decoding capability consistency

WebRTC offer construction, codec capability reporting, and decoding checks use the same profile-backed policy. `real` mode keeps the host path.

<a id="why-no-loopback-candidates-appear"></a>
#### Why no loopback (127.0.0.1 / ::1) candidates appear

You cannot disable loopback candidates with a flag, because BotBrowser never emits them to page JavaScript. Stock Chromium gathers a host candidate for every local interface, and that list includes loopback when ICE gathering runs without a proxy or with `iceTransportPolicy: "all"`. BotBrowser generates the candidate list from the profile's network identity instead: host candidates carry the declared proxy addresses, and loopback, link-local, and private interface addresses are not part of that list. Chrome's mDNS candidate obfuscation (`<uuid>.local`) plays no role here, because there is no local address left to obfuscate.

Android profiles follow Android Chrome and include a private LAN address as the host candidate. That address belongs to the BrowserContext, never to the host machine.

Verify it from page JavaScript by gathering candidates on a page that is already behind the proxy:

```javascript
const pc = new RTCPeerConnection({ iceServers: [] });
pc.createDataChannel("probe");
const seen = new Set();
pc.onicecandidate = e => {
  if (!e.candidate) return;
  seen.add(e.candidate.candidate);
};
await pc.setLocalDescription(await pc.createOffer());
await new Promise(r => setTimeout(r, 3000));
console.log([...seen].join("\n"));
console.log("loopback leaked:", /(^| )127\.\d+\.\d+\.\d+|(^| )::1( |$)/.test([...seen].join(" ")));
```

If `loopback leaked` prints `true`, the page is not running with the proxy you expect. Socket-level scan probes are a separate concern and are covered by [Port Protection](PORT_PROTECTION.md).

**STUN/TURN Consistency.** With UDP-over-SOCKS5 (ENT Tier3) and a SOCKS5 proxy that supports UDP, STUN probes are tunneled through the proxy and STUN and TURN responses reflect the proxy's network identity.

When a proxy has only one public address family, declare the unavailable family with `--proxy-ip=ipv4_none,<ipv6>` or `--proxy-ip=<ipv4>,ipv6_none`.

### ICE Server Control

The `--bot-webrtc-ice` flag (ENT Tier1) controls which STUN and TURN endpoints are visible to page JavaScript. It does not route STUN traffic through the proxy or replace UDP support on the proxy. With UDP proxying enabled in the profile (ENT Tier3), do not add it when the proxy does not support UDP. Without UDP proxying enabled, `--bot-webrtc-ice=google` limits exposure when the page needs WebRTC but is not full protection. See [Quick Start](#quick-start).

**Presets:**

```bash
# Use Google's public STUN servers (consistent with standard Chrome behavior)
--bot-webrtc-ice=google
```

**Custom servers:**

```bash
# Specify custom STUN and TURN servers
--bot-webrtc-ice="custom:stun:stun.example.com:19302,turn:turn.example.com:3478"
```

---

<a id="common-scenarios"></a>

## Common Scenarios

### Profile-based WebRTC configuration

Use the profile's built-in WebRTC settings:

```bash
--bot-webrtc=profile
```

This applies the WebRTC configuration defined in your profile file, providing consistent behavior across sessions with the same profile.

### Disabling WebRTC entirely

If your use case does not require WebRTC, you can disable it:

```bash
--bot-webrtc=disabled
```

This prevents WebRTC APIs and their related media paths from functioning in that context. Other network channels are unaffected.

### Per-context WebRTC configuration

Different BrowserContexts can have different WebRTC settings:

```javascript
// Puppeteer
const client = await browser.target().createCDPSession();

// Context 1: WebRTC with Google STUN
const ctx1 = await browser.createBrowserContext();
await client.send("BotBrowser.setBrowserContextFlags", {
  browserContextId: ctx1._contextId,
  botbrowserFlags: [
    "--bot-profile=/path/to/profile.enc",
    "--bot-webrtc-ice=google",
  ],
});

// Context 2: WebRTC disabled
const ctx2 = await browser.createBrowserContext();
await client.send("BotBrowser.setBrowserContextFlags", {
  browserContextId: ctx2._contextId,
  botbrowserFlags: [
    "--bot-profile=/path/to/profile.enc",
    "--bot-webrtc=disabled",
  ],
});
```

### Combined with UDP-over-SOCKS5

With UDP proxying enabled in the profile (ENT Tier3), STUN probes are tunneled through the SOCKS5 proxy when it supports UDP:

```bash
# UDP (QUIC/STUN) auto-tunneled when the SOCKS5 proxy supports UDP associate
--proxy-server=socks5://user:pass@proxy.example.com:1080
```

See [UDP over SOCKS5](UDP_OVER_SOCKS5.md) for details. How STUN and TURN hostnames are resolved behind each proxy type is covered in [DNS Leak Prevention](DNS_LEAK_PREVENTION.md#webrtc-stun-turn-hostnames).

---

<a id="testing"></a>

## Verifying WebRTC Protection

To verify protection is active, visit [BrowserLeaks WebRTC test](https://browserleaks.com/webrtc) and compare the reported candidate identity with the intended proxy or no-candidate policy.

---

<a id="troubleshooting"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---------|----------|
| Real IP appears in WebRTC test | Ensure proxy is set via `--proxy-server`, not framework options, and see [Quick Start](#quick-start). With UDP proxying enabled in the profile (ENT Tier3), use a SOCKS5 proxy that supports UDP, and do not add `--bot-webrtc-ice` if the proxy does not support UDP. Without UDP proxying enabled, follow the Quick Start options. |
| WebRTC completely non-functional | Check if `--bot-webrtc=disabled` is set. Change to `profile` or `real` if WebRTC is needed. |
| ICE candidates show unexpected IPs | With UDP proxying enabled in the profile (ENT Tier3), use a SOCKS5 proxy that supports UDP, and do not add `--bot-webrtc-ice` if the proxy does not support UDP. Without UDP proxying enabled, see [Quick Start](#quick-start). See also [UDP over SOCKS5](UDP_OVER_SOCKS5.md). |
| STUN probes not going through proxy | STUN uses UDP. With UDP proxying enabled in the profile (ENT Tier3), use a SOCKS5 proxy that supports UDP, and do not add `--bot-webrtc-ice` if the proxy does not support UDP. Without UDP proxying enabled, see [Quick Start](#quick-start). `--bot-webrtc-ice` only sets which STUN and TURN servers the page uses. |

---

<a id="next-steps"></a>

## Next Steps

- [DNS Leak Prevention](DNS_LEAK_PREVENTION.md). Prevent DNS queries from leaking outside the proxy tunnel.
- [UDP over SOCKS5](UDP_OVER_SOCKS5.md). Tunnel QUIC and STUN traffic through the proxy.
- [Proxy Configuration](PROXY_CONFIGURATION.md). Basic proxy setup and supported protocols.
- [Port Protection](PORT_PROTECTION.md). Protect local service ports from being scanned.
- [CLI Flags Reference](../../../CLI_FLAGS.md). Complete list of all available flags.

---

**Related documentation:** [Advanced Features: WebRTC Leak Protection](../../../ADVANCED_FEATURES.md#webrtc-leak-protection) | [CLI Flags Reference](../../../CLI_FLAGS.md)

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [WebRTC network identity and privacy](https://botbrowser.io/en/blog/webrtc-network-identity-privacy/)
- [BrowserLeaks WebRTC Test Report Fields](https://botbrowser.io/en/blog/browserleaks-webrtc-test-report/)
- [CreepJS WebRTC Report: Trace the Fields](https://botbrowser.io/en/blog/creepjs-webrtc-report-field-provenance/)
- [WebRTC mDNS Candidates and Local-Network Privacy](https://botbrowser.io/en/blog/webrtc-mdns-candidates-and-local-network-privacy/)
