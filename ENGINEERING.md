# BotBrowser Engineering Process

How BotBrowser ports, builds, tests, audits and releases each Chromium version. Every stage runs automatically, AI agents handle porting and investigation, and engineers verify the results and sign off on every release.

> The same process, with a live timeline of recent releases, is on [botbrowser.io/en/engineering](https://botbrowser.io/en/engineering/). Release history is in [CHANGELOG.md](CHANGELOG.md).

<a id="scale"></a>
## Scale

Counted from our repositories, build logs and test runs on 2026-12-26, rounded down.

| Metric | Value |
|---|---|
| Releases | 130+ |
| Chromium source files modified | 2,200+ |
| Lines of code in the patch set | 300,000+ |
| New source files added to Chromium | 600+ |
| End-to-end test cases, each launching a real browser | 8,000+ |
| Assertions | 30,000+ |
| Test files | 1,300+ |
| End-to-end test executions | 300,000+ |
| Test matrix runs | 6,200+ |
| Successful build jobs in 28 days, per platform | 1,000+ |
| Tracking systems audited daily | 60+ |
| Chromium majors maintained together | 3 |

Lines and files are counted from the patch set of the newest Chromium major only, so nothing is counted twice across versions; binaries and data files are excluded. Test cases and assertions are counted in the end-to-end test code. Builds are successful build jobs, one per platform. Releases are counted from the public changelog.

<a id="why-a-pipeline"></a>
## Why a Pipeline

Chrome ships a new major version every two weeks, and each one touches code that BotBrowser's privacy controls depend on. A patch set that worked in one release can behave differently in the next without any unit test failing.

BotBrowser carries its changes across 2,200+ Chromium source files and keeps the latest three majors in service at the same time. Doing this by hand does not scale, so scripts and AI agents run every stage, and engineers verify what they produce.

<a id="pipeline"></a>
## Pipeline

Seven stages form one loop. Each stage hands its result to the next, and what monitoring and customer reports find goes back to the first stage.

```mermaid
flowchart LR
    S(["Engineer-led support<br/>customer reports"]) --> U
    U["1. Watch upstream<br/>Daily source screening"] --> P["2. Port every new major<br/>3 Chromium majors maintained"]
    P --> B["3. Build continuously<br/>1,000+ build jobs in 28 days"]
    B --> T["4. Test against stock Chrome and WebKit<br/>8,000+ end-to-end cases"]
    T --> A["5. Audit browser signals<br/>60+ tracking systems daily"]
    A --> R{"6. Release<br/>Engineer sign-off"}
    R -->|Approved| M["7. Monitor and feed back<br/>Full regression, round after round"]
    R -->|Changes needed| P
    M -->|"Crash reports and customer reports"| U
```

| Stage | Automation | AI agents | Engineers |
|---|---|---|---|
| 1. Watch upstream | Release channels and upstream changes tracked | Screen every change | Judge upstream signals |
| 2. Port every new major | Patch set replayed | Carry the changes | Verify every change |
| 3. Build continuously | Windows, macOS and Linux builds | | |
| 4. Test against stock Chrome and WebKit | Full regression, round after round | Help trace failures | Judge every failure |
| 5. Audit browser signals | Signals collected daily | Trace differences | Research new signals |
| 6. Release | Evidence gathered | | Sign off |
| 7. Monitor and feed back | Watchdogs and scheduled checks | Open internal tickets | Triage every ticket |

The same steps run for every Chromium major and every release, so quality does not depend on who is on duty.

<a id="stage-upstream"></a>
### 1. Watch Upstream

Every Chromium and Chrome release channel is tracked automatically, so a change is visible before it reaches stable. Upstream source is screened every day, and changes that could affect privacy are flagged the day they appear. Engineers judge what each change means before work starts, which gives every port a head start.

<a id="stage-port"></a>
### 2. Port Every New Major

Each new Chromium major is ported soon after it ships, without waiting for anyone to start it. Porting is where custom browsers usually fall behind: every change has to land on a codebase that moved underneath it, and a conflict that resolves cleanly can still be wrong.

- AI agents carry the changes across 2,200+ Chromium source files.
- Behavior is checked against the Chromium and WebKit sources and public web standards (W3C, MDN), so each change follows the documented rule.
- Every AI change goes through several rounds of adversarial AI review and a quality score. Only changes that clear the bar reach engineers, who verify each one before it is accepted.
- Every port passes a chain of automatic checks before it counts as done.

<a id="stage-build"></a>
### 3. Build Continuously

Windows, macOS and Linux builds are produced as changes land, without anyone starting them by hand, so a fix reaches testing without delay. Only builds that pass testing can become a release. Each binary is tied to the exact source and settings that produced it, so a mismatched package never ships.

<a id="stage-test"></a>
### 4. Test Against Stock Chrome and WebKit

Chromium's own upstream unit tests still run. On top of them, every case in our suite is an end-to-end test: it launches a real browser, loads a page and checks what that page actually sees.

- Every case runs next to stock Chrome of the same version and a stock WebKit browser as references, so a pass means BotBrowser behaves consistently with those browsers.
- Every run covers target platforms, host systems, Chromium versions, headless and headed modes, and per-context profiles.
- Full regression rounds run back to back on the released build: when one ends, the next begins. New failures open internal tickets automatically, and engineers judge every failure.
- Acceptance gates and test expectations are outside what AI agents can edit. Assertions decide pass or fail, never an AI.

<a id="stage-audit"></a>
### 5. Audit Browser Signals Daily

Tests confirm that known behavior still holds. Audits look for behavior nobody has written a test for yet, across 60+ tracking systems every day.

- Browser signals are compared with stock Chrome and WebKit browsers across platforms and modes, including how each platform's own system components behave.
- For tracking scripts that run inside their own JavaScript virtual machine or are heavily obfuscated, the audit records at engine level which browser APIs the script reads, and in what order, with [V8Log](docs/guides/getting-started/V8LOG.md).
- Differences are traced to their cause and usually fixed before customers run into them.
- When a tracking script starts reading something new, the change is flagged and an internal ticket opens automatically. Engineers add their own research on top, so protection follows what tracking systems actually read.

<a id="stage-release"></a>
### 6. Release

Builds, test results and audit results are gathered automatically. Engineers review that evidence and decide whether the release ships; nothing ships without their sign-off. Every release has a public [changelog](CHANGELOG.md) entry.

<a id="stage-monitor"></a>
### 7. Monitor and Feed Back

The pipeline is watched continuously, and problems open internal tickets automatically. Crash reports and customer reports go back to the first stage, so a reported issue goes through the same tested pipeline as every other change.

<a id="engineers"></a>
## Engineers

The pipeline runs on its own. Engineers watch it every day, because automation can be wrong and a team rolling out a browser needs someone accountable.

- **Tickets**: Regression rounds, audits and version upgrades open internal tickets automatically, and customers send their own reports. Engineers read and triage every one of them every day.
- **Upstream**: Engineers follow release channels and upstream changes and judge what each one means for privacy.
- **Automated changes**: Changes from scripts and AI agents are verified and challenged by engineers before they count.
- **Research**: Engineers read new papers and talks on browser fingerprinting and tracking, search the open web for new tracking techniques and the browser signals they read, and turn both into tests and audits.
- **Releases**: Engineers review the evidence the pipeline collected and decide whether each release ships.

Support is handled by engineers, not by a bot. Reach them on [Telegram](https://t.me/botbrowser_support) or at [support@botbrowser.io](mailto:support@botbrowser.io).

<a id="supporting-systems"></a>
## Supporting Systems

These run alongside the seven stages.

- **Profile consistency**: Every profile passes the same repair and self-check before it ships, so its values stay consistent with each other. Profiles come from a corpus of real-device fingerprints and follow each new Chromium major.
- **Real-device reference**: Profiles are checked against the stock browser on real Windows, macOS and mobile devices, with Chrome and WebKit browsers as the reference.
- **Locale data**: Time zones, languages, date formats, system colors and font lists are taken from real operating systems, so they agree with each other and with the proxy location.
- **No telemetry**: Builds carry no crash reporting or telemetry. After unexpected behavior, a local tool collects diagnostics on the customer's own machine, and they are shared only if the customer chooses to.

<a id="check-it-yourself"></a>
## Check It Yourself

| Claim | Where to check |
|---|---|
| Regular releases | The [changelog](CHANGELOG.md) lists every release with its date. |
| Tests compared with stock Chrome and WebKit | The [public test suite](tests/) runs against well-known fingerprint test pages and can be run on your own machine. |
| Latest three Chromium majors maintained | The [release notes](https://github.com/botswin/BotBrowser/releases) name the Chromium version of every build. |
| Engine-level audit of obfuscated and VM-based scripts | [V8Log](docs/guides/getting-started/V8LOG.md) is a public BotBrowser feature that records which browser APIs a page's scripts read. |

<a id="faq"></a>
## FAQ

**Which Chromium versions are maintained?**
The latest three Chromium majors are maintained together, so teams can upgrade on their own schedule.

**What do AI agents do?**
They port Chromium majors, audit changes, trace failures to their cause and draft fixes. Every finding goes through several rounds of adversarial review by other AI agents and is scored before it reaches engineers. They work inside strict limits: they do not decide what passes and they do not publish releases. Engineers check their work every day.

**Does the pipeline improve itself?**
Yes. The porting, testing and audit drivers update their own rules and tools after each run, so the next run starts from what the last one learned. Every update is versioned, reviewed by engineers and can be rolled back.

**Who decides what ships?**
Engineers. Automation and AI do the work and never wait for a person to start it; the sign-off exists so an AI mistake cannot ship.

## Related Documentation

- [CHANGELOG](CHANGELOG.md) - Release history
- [Validation Results](VALIDATION.md) - Research data across 60+ tracking systems
- [Performance Benchmark](BENCHMARK.md) - Speed and scale data
- [Engineering at BotBrowser](https://botbrowser.io/en/engineering/) - Live release timeline and process overview
