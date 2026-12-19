# AGENTS.md

Main instruction file for AI agents working in this repository. `CLAUDE.md` only links here.

## Project

Auto Refresher for Fiverr: a small Google Chrome extension (Manifest V3). On any `*.fiverr.com` page it reloads the tab after a random 10 to 15 minutes, but only during the hours the user picked in the popup. Outside those hours it sends the tab to an "offline" page.

- Plain JavaScript, HTML and CSS. No build step, no package manager, no tests.
- Default branch: `master`.
- Author: Al Mamun (GitHub `asifulmamun`), October 2022.

## Files

| Path | Role |
|---|---|
| `manifest.json` | MV3 manifest: content script, popup, icons, permissions |
| `app.js` | Content script on fiverr.com: hour check, random reload, offline redirect |
| `popup.html` / `popup.css` / `popup.js` | Popup with 24 hour buttons laid out on two clock faces |
| `background.js` | Service worker, currently empty |
| `media/icon/` | Icons 16, 48, 128 px and SVG source |
| `docs/` | Analysis, architecture, structure, tasks, plans, logs |
| `skills/` | Project skills for agents |

## How to work here

1. Read `docs/index.md`, then only the doc your task needs.
2. Run and test by loading the folder as an unpacked extension (see `README.md`).
3. Tasks live in `docs/tasks/`, plans in `docs/plans/`. Follow `skills/task-log-manage/SKILL.md` to start, finish and log work.
4. Do not open files in `docs/logs/` unless `docs/logs/index.md` points you to one.
5. Known problems are listed in `docs/analysis.md`. Check it before changing behaviour.

## Rules

- Keep it dependency-free unless a task says otherwise.
- Keep Manifest V3. Remove a permission only together with the code that needed it.
- Times in the code are Asia/Dhaka (UTC+6) on purpose; see `docs/architecture.md`.
- Commit identity for this repo: name `asifulmamun`, the owner's own email.
- Code comments and docs in English.
