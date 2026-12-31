# BotBrowser Fingerprint Protection Testing Suite

Automated validation framework for fingerprint protection and cross-platform tracking prevention. Browser fingerprinting is recognized as a privacy threat by [W3C, major browser vendors, and EU regulators](../FINGERPRINT_PRIVACY.md).

Demonstrates controlled fingerprint protection validation using [Playwright](https://playwright.dev/docs/writing-tests) for privacy research and compatibility testing. Operate these scripts in accordance with the project [Legal Disclaimer](../DISCLAIMER.md) and [Responsible Use Guidelines](../RESPONSIBLE_USE.md). If you observe any misuse, contact [support@botbrowser.io](mailto:support@botbrowser.io) so we can investigate and support affected services.

## Research Environment Setup

Run the tests from a network you control, with a proxy configuration that matches the profile you are validating.

---

## Usage Context

Typical scenarios include:
- Fingerprint protection validation studies to prevent tracking systems from collecting identification data
- Browser compatibility testing across platforms and releases
- Privacy benchmarking in dedicated lab environments
- Coursework and workshops covering privacy and browser APIs

Do not use these scripts for attacks, fraud, or handling real customer data. Research conducted within an institution must follow its ethics review process.

### Test Data Policy

**All Test Scripts Use Only Synthetic/Invalid Data:**
- Random/generated usernames (not real accounts)
- Fake SSNs (e.g., "6789," which is obviously invalid)
- Non-existent email addresses
- Invalid credentials that will never authenticate
- Publicly accessible pages

**Never Use:**
- ❌ Real user accounts or credentials
- ❌ Valid personal information (SSN, DOB, etc.)
- ❌ Stolen or leaked credentials
- ❌ Non-public endpoints without authorization

---

## Getting Started

### Step 1: Research Environment Setup

Create a `.env` file in the project root with your configuration:

```bash
BOTBROWSER_EXEC_PATH=/absolute/path/to/botbrowser
BOT_PROFILE_PATH=/absolute/path/to/profile.enc
```

**Example Configuration:**
```bash
BOTBROWSER_EXEC_PATH=/usr/local/bin/chromium
BOT_PROFILE_PATH=/home/user/profiles/profile.enc
```

**Required Configuration:**
- `BOTBROWSER_EXEC_PATH` → BotBrowser executable
- `BOT_PROFILE_PATH` → Profile file (.enc file)

### Step 2: Install & Run Research Suite

```bash
# Install dependencies
npm install

# Run tests
npx playwright test

# Generate analysis report
npx playwright show-report
```

---

## Research Methodology

**Purpose:** Controlled validation scripts for fingerprint protection and privacy research.

**Framework:** Validation follows applicable laws and the [Responsible Use Guidelines](../RESPONSIBLE_USE.md).

**Data Collection:** Fingerprint data is collected only from publicly accessible pages, with synthetic input.

⚠️ **Important:** Results from these tests demonstrate fingerprint protection validation and should not be used as instructions for unauthorized access or for violating security controls.

### Responsible Research Guidelines

Before running any validation tests, make sure that:

1. **Right to access:** You may access the systems and data involved. Security testing beyond ordinary use needs the owner's authorization
2. **Synthetic data:** You use only synthetic or invalid data, no real user information or valid credentials
3. **Legal compliance:** You comply with the laws that apply (CFAA, GDPR, CCPA, etc.)
4. **Terms of service:** You have reviewed the terms of the services you test
5. **Reasonable load:** Your traffic does not degrade the service

### Financial Services Testing

Validation tests involving financial institutions (e.g., `threatmetrix.spec.ts`):
- ⚠️ Use ONLY publicly accessible pages
- ⚠️ Submit ONLY synthetic or invalid data (test identifiers, obviously invalid values)
- ⚠️ Do NOT attempt actual account authentication or access real user accounts
- ⚠️ Anything beyond this requires explicit written authorization from the financial institution

### Validation Environment Troubleshooting

| Issue | Solution |
|-------|----------|
| Network access restrictions | Check the proxy and firewall settings of your network |
| Tests failing | Verify `.env` file paths and profile compatibility |
| Browser environment issues | Check BotBrowser executable permissions and validation environment setup |

## Resources

- [Playwright Documentation](https://playwright.dev/docs/writing-tests)
- [BotBrowser Profile Configs](https://github.com/botswin/BotBrowser/blob/main/profiles/PROFILE_CONFIGS.md)
- [Test Results & Reports](./test-results/)
- [ACM Code of Ethics](https://www.acm.org/code-of-ethics)

## Research Dependencies

This project uses the following open-source libraries:

| Package | Purpose |
|---------|---------|
| [dotenv](https://www.npmjs.com/package/dotenv) | Environment variable management |
| [ghost-cursor](https://www.npmjs.com/package/ghost-cursor) | Natural interaction simulation |
| [ghost-cursor-playwright](https://www.npmjs.com/package/ghost-cursor-playwright) | Playwright integration for realistic interactions |

**Research Notice:** All libraries are used for fingerprint protection validation.

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.
