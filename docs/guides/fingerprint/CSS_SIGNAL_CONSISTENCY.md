# CSS Signal Consistency

> CSS features can leak platform and hardware information. BotBrowser normalizes these signals for consistent privacy protection.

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

CSS provides several mechanisms that reveal information about the user's operating system, display hardware, and browser configuration. Media queries, `@supports` rules, system colors, and CSS function behavior all contribute platform-specific signals. BotBrowser normalizes all of these at the browser engine level so that reported values match the loaded profile, regardless of the host system.

---

<a id="configuration"></a>

## Configuration

### Color Scheme

Control the reported color scheme:

```bash
# Use the profile's declared scheme (default)
--bot-color-scheme=profile

# Use the host's real system setting
--bot-color-scheme=real

# Force a light color scheme
--bot-color-scheme=light

# Force a dark color scheme
--bot-color-scheme=dark
```

`--bot-color-scheme` accepts `profile`, `real`, `light`, and `dark`; values are case-insensitive. With `profile`, the scheme comes from the profile's declared setting. Use `real` when the host operating system setting should pass through without profile color protection. A page's own color-scheme declaration still selects the matching light or dark system colors at render time. Selection, form-control, and other system color keywords follow the active scheme.

### User-Interface Media Preferences

Use `--bot-media-queries` to select how user-interface media preferences are evaluated:

```bash
# Use the profile-backed preferences (default)
--bot-media-queries=profile

# Use the host's user-interface preferences
--bot-media-queries=real
```

In `profile` mode, profile-backed preferences stay consistent across hosts. In `real` mode, the user-preference group follows the host while input and display-color traits remain profile-backed. Automation media overrides continue to work in both modes. The setting is applied independently before each BrowserContext creates its first page.

Use the `--bot-media-queries` form. A `--bot-config-` alias is not accepted.

### Font System

The font configuration controls how system font keywords resolve:

```bash
# Profile fonts (system-ui maps to profile's platform font)
--bot-fonts=profile

# Real system fonts (no protection)
--bot-fonts=real
```

### Display Properties

Screen and display characteristics are controlled through profile configuration:

```bash
# Use profile-defined screen properties (color depth, dimensions)
--bot-screen=profile
```

---

<a id="how-botbrowser-normalizes"></a>

## How BotBrowser Normalizes These Signals

BotBrowser normalizes all CSS-related signals at the browser engine level. Color scheme, feature availability, rendering behavior, and system colors all match the profile's declared platform regardless of the host OS.

Profile-backed browser-family consistency covers CSS interface shape, supported feature inventory, computed style output, system colors, system fonts, and mobile CSS behavior. WebKit-family profiles apply their own profile family rules without changing Chromium-family sessions.

CSS math functions follow the profile's target platform in computed styles and layout on every supported host. WebKit-family profiles also follow WebKit rules for units and arguments inside math functions.

Form controls follow the target platform as well: text, number, and date and time inputs use the target platform's sizing and date formats, and follow the context language. In WebKit-family profiles, computed overflow on form controls follows the page's own CSS, and read-only fields in mobile profiles use the target platform's border color.

---

<a id="troubleshooting"></a>

## Troubleshooting / FAQ

| Problem | Solution |
|---------|----------|
| System font renders as host OS font | Verify `--bot-fonts=profile` is set. |
| Color scheme doesn't match expectation | Check whether `--bot-color-scheme` is set explicitly. Use `profile` for the profile's declared scheme, `real` for the host setting, or `light`/`dark` to force one. |
| @supports query reveals wrong platform | Check that the profile matches your intended platform. Feature availability follows the profile. |
| CSS system colors expose host theme | Ensure profile is loaded. System colors are controlled at the engine level. |

---

<a id="next-steps"></a>

## Next Steps

- [Font Fingerprinting](FONT.md). Deeper coverage of font-based tracking.
- [Screen and Window Fingerprinting](SCREEN_WINDOW.md). Display properties as fingerprint surfaces.
- [Navigator Properties](NAVIGATOR_PROPERTIES.md). JavaScript API surfaces that complement CSS signals.
- [Browser Fingerprinting Explained](BROWSER_OVERVIEW.md). The full fingerprinting landscape.

---

**Related documentation:** [Advanced Features](../../../ADVANCED_FEATURES.md) | [CLI Flags Reference](../../../CLI_FLAGS.md)

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.

---

**Related BotBrowser blogs:**

- [CSS Fingerprinting: How Stylesheets Track You](https://botbrowser.io/en/blog/css-based-fingerprinting/)
- [CreepJS CSS Media Queries: Two Channels, One Preference](https://botbrowser.io/en/blog/creepjs-css-media-query-channel-split/)
- [CreepJS CSS Computed Style Collector: What It Reads](https://botbrowser.io/en/blog/creepjs-css-computed-style-collector/)
