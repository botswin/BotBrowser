# Docker Deployment

For Fingerprint Protection and Privacy Research. Refer to the project [Legal Disclaimer](../DISCLAIMER.md) and [Responsible Use Guidelines](../RESPONSIBLE_USE.md) when deploying containers.

Deploy BotBrowser with Docker and Docker Compose for fingerprint protection validation.

---

## Directory Structure

```
repo-root/
└── docker/
    ├── Dockerfile
    ├── docker-compose.yml
    ├── botbrowser_*.deb    # BotBrowser package, copied into the image
    ├── profiles/
    │   └── your-profile.enc
    └── user-data-dir/      # Persisted browser data
```

* **Dockerfile**: Builds the BotBrowser image
* **docker-compose.yml**: Defines services, ports, and volumes
* **profiles/**: Place your encrypted profiles (`.enc`) here
* **user-data-dir/**: Host folder for cookies, cache, and session data

---

## Prerequisites

* Docker Engine >= 20.10
* Docker Compose >= 1.27
* A BotBrowser `.deb` package, placed in `docker/`
* A BotBrowser `.enc` profile file

> **Tip:** Run `docker version` and `docker-compose version` to verify your setup.

---

## Configuration

1. **Profile**

   * Copy your `.enc` file into `docker/profiles/`
   * Set the file name in `--bot-profile` under `CHROME_ARGS` in `docker-compose.yml`

2. **Port**

   * Default: 9222
   * Edit the `ports` section in `docker-compose.yml` to change

3. **Volumes**

   * `./user-data-dir/`: Persists browser data
   * `./profiles/`: Provides profiles to the container

---

## Quick Start

From the project root:

```bash
cd docker
docker-compose up --build -d
```

To view logs:

```bash
docker-compose logs -f botbrowser
```

---

## Connecting to BotBrowser

### Chrome DevTools

1. Open Chrome or Chromium
2. Go to `chrome://inspect`
3. Click **Configure...** and add `localhost:9222`
4. Find your BotBrowser instance under **Remote Target**

### Integration Examples

**Playwright**

```javascript
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.connectOverCDP('http://localhost:9222');
  const page = await browser.newPage();
  // ...
})();
```

**Puppeteer**

```javascript
const puppeteer = require('puppeteer');
(async () => {
  const browser = await puppeteer.connect({
    browserURL: 'http://localhost:9222'
  });
  const page = await browser.newPage();
  // ...
})();
```

**Note:** Use these examples only where you have the right to access the systems and data involved. See the [Responsible Use Guidelines](../RESPONSIBLE_USE.md).

---

## Environment Variables

Set in `docker-compose.yml`:

```yaml
services:
  botbrowser:
    environment:
      - CHROME_ARGS=--user-data-dir=/botbrowser/user-data-dir --bot-profile=/botbrowser/profiles/your-profile.enc
```

---

## Troubleshooting

| Issue                  | Solution                                    |
| ---------------------- | ------------------------------------------- |
| Container won't start  | Check profile file exists and permissions   |
| Port conflict          | Change port mapping in `docker-compose.yml` |
| Data persistence issue | Ensure `user-data-dir` is writable          |

For other issues, see the main README or open a GitHub issue. Guide: [Docker Deployment](https://botbrowser.io/docs/deployment/docker-deployment/), [Headless Server Setup](https://botbrowser.io/docs/deployment/headless-server-setup/)

---

## Examples

| Example Directory | Description                        |
| ----------------- | ---------------------------------- |
| **[Cloudflare](cloudflare-docker)** | Cloudflare compatibility test with Docker |
| **[Wizzair](wizzair-docker)** | Airline website compatibility demo with Docker |
| **[Virgin Australia](virginaustralia_docker)** | JFK→BOS GraphQL capture demo (profiles, per-launch proxy) |

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.
