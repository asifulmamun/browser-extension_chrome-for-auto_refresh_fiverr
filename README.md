# Auto Refresher for Fiverr (Chrome extension)

A Google Chrome extension that reloads your Fiverr tab at a random time between 10 and 15 minutes, only during the hours you choose. Outside those hours it switches the Fiverr tab to a "sleeping time" page.

Built by **Al Mamun ([asifulmamun](https://github.com/asifulmamun))** in **October 2022** (first commit 5 Oct 2022, last commit 17 Oct 2022).

## Features

- Works only on `fiverr.com` pages.
- Random reload every 10 to 15 minutes.
- Pick active hours in the popup: 24 round buttons on two clock faces. Green = active.
- Your hours are saved with Chrome sync storage.

> Hours are checked in **Bangladesh time (UTC+6)**, whatever your computer's time zone is.

## Requirements

- Google Chrome (or another Chromium browser that supports Manifest V3 extensions).
- No build tools. Nothing to install.

## Install and run

1. Download the code:
   ```bash
   git clone https://github.com/asifulmamun/browser-extension_chrome-for-auto_refresh_fiverr.git
   ```
   Or use **Code > Download ZIP** on GitHub and unzip it.
2. Open Chrome and go to `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and pick the project folder (the one with `manifest.json`).
5. Pin "Auto Refresher for Fiverr" from the puzzle-piece menu so the icon stays in the toolbar.

## Use

1. Click the extension icon.
2. Click the hours when it should be active. They turn green. Click again to turn one off.
3. Open or reload a Fiverr page. Open the page's DevTools console to see `I'm refreshing you in N min`.
4. Reload the Fiverr tab once after changing hours, so the page picks up the new setting.

## Update

After pulling new code, open `chrome://extensions` and click the reload icon on the extension card.

## Project files

| Path | What |
|---|---|
| `manifest.json` | Extension manifest (MV3) |
| `app.js` | Runs on Fiverr pages: hour check, random reload, redirect |
| `popup.html`, `popup.css`, `popup.js` | Hour picker popup |
| `background.js` | Service worker (empty) |
| `media/icon/` | Icons |
| `docs/` | Analysis, architecture, structure, tasks, plans and logs |
| `AGENTS.md` | Guide for AI coding agents (`CLAUDE.md` links to it) |

## Known limits

See [docs/analysis.md](docs/analysis.md#known-problems). In short: the first visit after install does nothing until a setting is saved and the page is reloaded, the time zone is fixed to UTC+6, and Fiverr pages redirect away outside your active hours. Automated refreshing may go against Fiverr's terms; check before you use it.

## Author

Al Mamun — [github.com/asifulmamun](https://github.com/asifulmamun) — [asifulmamun.info](https://asifulmamun.info)
