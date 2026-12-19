# Architecture

## Components

```
+-----------------+        chrome.storage.sync         +---------------------+
|  Popup          |  ---- activated_time (JSON) ---->  |  Content script     |
|  popup.html/js  |                                    |  app.js on          |
|  24 hour toggles|                                    |  *.fiverr.com/*     |
+-----------------+                                    +---------------------+
        |                                                     |
   popup localStorage                               fiverr.com localStorage
   (activated_time)                                 (activated_time copy)
                                                              |
                                   active hour? --yes--> reload in 10-15 min
                                               --no---> redirect to offline page
```

`background.js` is registered as the MV3 service worker but holds no code.

## Data

One setting: `activated_time`, a JSON string of an array of hours `0` to `23`, for example `"[9,10,11,21]"`.

| Where | Written by | Read by |
|---|---|---|
| `chrome.storage.sync` | `popup.js` on every toggle | `app.js` (async) |
| popup `localStorage` | `popup.js` on every toggle | `popup.js` on open, to colour buttons |
| fiverr.com `localStorage` | `app.js` storage callback | `app.js` (sync, same load) |

## Content script flow (`app.js`)

1. Ask `chrome.storage.sync` for `activated_time`; in the callback copy it to page `localStorage`.
2. At the same time, read `activated_time` from page `localStorage` (value from an earlier load).
3. Compute the current hour in UTC+6 with `calcTime('Dhaka', '+6')`.
4. If the hour is in the list: `trigger_refrsh_redrct()` picks a random action 1 to 5; all call `refresh_me(10, 15)`, which sets a `setTimeout` of a random whole number of minutes from 10 to 15, then `location.reload()`.
5. Otherwise: log "Sleeping Time" and set `window.location.href` to the offline page.

## Popup flow (`popup.js`)

1. Load `activated_time` from popup `localStorage` into `active_time`.
2. Colour each active hour button green.
3. On click, `btn_time_clicked(hour)` adds or removes the hour, sorts the list, recolours the button, and saves the list to `chrome.storage.sync` and popup `localStorage`.

## Manifest

- `manifest_version` 3, name "Auto Refresher for Fiverr", version 1.0.
- Content script `app.js` on `https://*.fiverr.com/*`.
- Action popup `popup.html`. Icons 16/48/128.
- Permissions: `storage` (used), `scripting`, `tabs`, `notifications` (unused).
