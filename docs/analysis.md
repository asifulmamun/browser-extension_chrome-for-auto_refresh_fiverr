# Analysis

## What it is

"Auto Refresher for Fiverr" (manifest name, version 1.0) is a Chrome extension built on Manifest V3. It keeps a Fiverr tab alive by reloading it at random intervals, typically so a seller stays shown as online. The user picks which hours of the day it is active.

- On a `*.fiverr.com` page during an active hour: the page reloads after a random 10 to 15 minutes. Every reload starts the timer again.
- On a `*.fiverr.com` page outside the active hours: the tab is redirected to `//asifulmamun.github.io/data/visit/fiverr-extension.html` ("sleeping time" page).
- The popup shows 24 round hour buttons on two clock faces (night to midday, midday to night). Green means active, dark means inactive. A click toggles the hour.

## History (git)

| Date | Commit | Change |
|---|---|---|
| 2022-10-05 | `3355fe0` | Initial commit (README only), via GitHub web |
| 2022-10-05 | `fc10b36` | First content script and manifest |
| 2022-10-07 | `200d0be` | `app.js`, popup, empty `background.js` |
| 2022-10-10 | `ea49cb6` | Clock-face popup (V2.0 CSS), fix for a second refresh problem |
| 2022-10-16 | `c3548fe` | "working perfectly but icon need to set" |
| 2022-10-17 | `70f46f7` to `cb3c835` | Icons, Fiverr URL match, handling of an empty (null) hour list |

Author of every code commit: Al Mamun (`asifulmamun`). The project was built over about two weeks in October 2022 and has not changed since.

## Stack

- JavaScript (browser globals, no modules), HTML, CSS.
- Chrome APIs: `chrome.storage.sync`. Page `localStorage` is also used.
- No dependencies, no build, no tests, no CI, no license file.

## Secrets

None found. No API keys, tokens or passwords in the files or history. The popup links to the author's GitHub and website, which is intended.

## Known problems

Recorded only. Nothing was changed.

1. **First run crash.** `app.js` reads `activated_time` from the fiverr.com page `localStorage`. On the very first visit it is `null`, so `activated_time.indexOf(...)` throws a TypeError and nothing happens on that load. If no hours were ever saved, the callback stores the string `"undefined"`, and the next `JSON.parse` throws a SyntaxError on every load.
2. **Stale setting.** `app.js` reads page `localStorage` synchronously, but copies the value from `chrome.storage.sync` into it in an async callback. A change in the popup takes effect only from the next page load after the copy.
3. **Hard-coded time zone.** The current hour is computed for UTC+6 (Dhaka) whatever the computer's time zone, so the popup hours mean Dhaka hours for every user. The popup text does not say this.
4. **Redirect blocks normal use.** Outside active hours, opening any Fiverr page sends the tab to the offline page, so the user cannot browse Fiverr in those hours while the extension is enabled.
5. **External dependency.** The offline page lives in another repo (`asifulmamun/data`, GitHub Pages). If it moves, the redirect lands on a 404.
6. **Unused permissions.** `scripting`, `tabs` and `notifications` are requested but not used. `background.js` is empty.
7. **Popup quirks.** A visible empty `btn_null` button exists to absorb a `null` entry in the hour array (commit `cb3c835`). `popup.html` has malformed `<tr">` tags and uses the obsolete `<center>`. Popup text has typos ("automatice", "No Avtive").
8. **Code style.** `eval()` is used for simple arithmetic in `app.js`. The five random "actions" in `trigger_refrsh_redrct()` all do the same thing (the new-tab variants are commented out). 24 separate click listeners in `popup.js`.
9. **Two storages.** Popup writes both `chrome.storage.sync` and the popup's own `localStorage`; the content script uses the fiverr.com `localStorage`. Three copies of one setting.

## Risks

- Automated reloads to look "online" may conflict with Fiverr's terms of service. Users should check before relying on it.
- Not published on the Chrome Web Store from this repo; it is installed unpacked.
