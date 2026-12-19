> Do not read unless the logs index points you here.

# 2026-12-19 Repo analysis and docs

## Done
- Read every file and the full git history (11 commits, 2022-10-05 to 2022-10-17, all by asifulmamun).
- Wrote `docs/analysis.md`, `docs/architecture.md`, `docs/structure.md`, `docs/index.md`.
- Added empty `docs/tasks/` and `docs/plans/` indexes, this log and its index.
- Added `AGENTS.md`, `CLAUDE.md` (link only), `skills/task-log-manage/SKILL.md`.
- Rewrote `README.md` with purpose, history and install steps.

## Files changed
- New: `AGENTS.md`, `CLAUDE.md`, `docs/**`, `skills/task-log-manage/SKILL.md`.
- Changed: `README.md`.
- App code (`manifest.json`, `*.js`, `popup.*`, `media/`) untouched.

## Result
- Docs only. No build or test exists; the extension was not run in a browser.

## Open
- Problems found are listed in `docs/analysis.md` (section "Known problems"). None were fixed.
