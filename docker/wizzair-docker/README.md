# WizzAir Compatibility Testing with Docker

For Fingerprint Protection and Privacy Research. See the project [Legal Disclaimer](../../DISCLAIMER.md) and [Responsible Use Guidelines](../../RESPONSIBLE_USE.md) for usage boundaries.

## Project Overview

This directory contains a Docker setup for validating fingerprint protection on WizzAir using BotBrowser and Playwright, which runs a Python script (`main.py`) inside a Docker container that:

1. Launches BotBrowser in headless mode: no display or GPU is required.
2. Performs compatibility validation on WizzAir's interface over a date range.
3. Analyzes API responses for compatibility assessment.
4. Saves analysis data to `flight_data/` and screenshots to `screenshots/` for privacy research review.

The site uses **Kasada**.

---

## Repo Layout

```
.
├── Dockerfile
├── docker-compose.yml
├── main.py
├── requirements.txt
├── profile/        # Place your .enc profile here
├── flight_data/    # Analysis data output per date
└── screenshots/    # Screenshots for privacy research review
```

> **Tip:** Review `Dockerfile` and `docker-compose.yml` for configuration options.

---

## Getting Started

> **Note:** Use this example only where you have the right to access the systems and data involved, and keep the load low.

1. **Add Files**

   * Place `botbrowser_*.deb` next to the `Dockerfile`.
   * Put your profile file (`your-profile.enc`) into `profile/`.

2. **Launch with Docker Compose**

   ```bash
   docker-compose up --build -d
   ```

3. **Monitor Logs**

   ```bash
   docker-compose logs -f botbrowser
   ```

4. **View Analysis Results**

   * Analysis data in `flight_data/`
   * Screenshots in `screenshots/`

---

## main.py at a Glance

* Reads `BOTBROWSER_EXEC_PATH` and `BOT_PROFILE_PATH` from the environment.
* Iterates test dates for compatibility analysis. The dates in the script are examples; set future dates before running.
* Saves API analysis data and screenshot per date.

Modify the date range or test parameters directly in `main.py` for your study.

---

## Troubleshooting

| Issue                  | Fix                                                                   |
| ---------------------- | --------------------------------------------------------------------- |
| Missing `.deb`         | Add `botbrowser_*.deb` next to the `Dockerfile`                       |
| Profile not found      | Ensure `profile/your-profile.enc` exists                              |
| Permission errors      | Make sure `profile/`, `flight_data/`, and `screenshots/` are writable |
| Docker startup failure | Run without `-d` to see errors: `docker-compose up`                   |

---

**[Legal Disclaimer & Terms of Use](https://github.com/botswin/BotBrowser/blob/main/DISCLAIMER.md) • [Responsible Use Guidelines](https://github.com/botswin/BotBrowser/blob/main/RESPONSIBLE_USE.md)**. BotBrowser is for authorized fingerprint protection and privacy research only.
