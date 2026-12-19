# Structure

```
.
├── AGENTS.md                 Main agent instructions
├── CLAUDE.md                 Links to AGENTS.md
├── README.md                 What it is, history, install and use
├── manifest.json             Chrome MV3 manifest
├── app.js                    Content script for *.fiverr.com
├── background.js             Service worker (empty)
├── popup.html                Popup markup: info, legend, two clock faces of hour buttons
├── popup.css                 Popup styles (V2.0 clock layout; V1.0 grid kept commented)
├── popup.js                  Hour toggle logic and storage writes
├── media/
│   └── icon/
│       ├── fiverr-refresher-icon.svg      Source icon
│       ├── fiverr-refresher-icon-16.png
│       ├── fiverr-refresher-icon-48.png
│       └── fiverr-refresher-icon-128.png
├── docs/
│   ├── index.md              Docs map
│   ├── analysis.md           Purpose, history, known problems, risks
│   ├── architecture.md       Components, data, flows
│   ├── structure.md          This file
│   ├── tasks/index.md        Task table (empty)
│   ├── plans/index.md        Plans (empty)
│   └── logs/
│       ├── index.md          Log table ("do not read" header)
│       └── 2026-12-19-repo-analysis-and-docs.md
└── skills/
    └── task-log-manage/
        └── SKILL.md          How to manage tasks and logs
```

## Code sizes

| File | Lines | Notes |
|---|---|---|
| `app.js` | ~130 | Includes commented-out redirect URL feature |
| `popup.js` | ~205 | 24 click listeners; commented-out URL form |
| `popup.html` | ~120 | Commented-out V1 form and hour grid |
| `popup.css` | ~155 | 12 `nth-of-type` rules place buttons on a circle |

Commented-out code (two redirect URL fields, opening new tabs) is an earlier idea that was dropped.
