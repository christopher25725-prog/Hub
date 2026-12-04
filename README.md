# The Hub

Christopher's start page, laid out like a morning paper for all his apps: the Book, Video Game, Series and Media Diaries, Podcasts, Tales of Tsaragor, Gulf / Ukraine / China Watch and Homebase.

**Live:** https://christopher25725-prog.github.io/Hub/ — installable ("Install Hub" in Chrome / Edge, "Add to Home Screen" on a phone).

## What it shows

- **Apps** – one tile per app.
- **Watch** – the latest Gulf, Ukraine or China briefing, with headlines, Brent and upcoming dates. Read from `../X-Watch/<watch>/data.json`, which the scheduled "X-Watch wallpaper sync" task updates.
- **Diaries** – this year's counts against the same day last year, what's on the go, recent finishes and "on this day". The Hub opens the Media Diary invisibly (it already merges all three diaries and your account), reads `window.__hub`, and keeps a small summary in `localStorage["hub-diary-v1"]` for 3 hours.
- **Podcasts** – continue listening and up next, read from the Podcasts app's `localStorage["podcasts-v1"]` (same site, so same storage).
- **Homebase** – next 7 days of calendar, open tasks and notes. Homebase is a Chrome extension, so from version 1.9 it hands a copy to the Hub (`hub-share.js` in Homebase writes it, `hub-bridge.js` puts it into `localStorage["hub-homebase-v1"]` on this page). Only on the PC where Homebase is installed.

All of it stays in the browser; the Hub sends nothing anywhere.

## Theme

Paper (default) or Night edition, from the moon button (stored in `hub-theme-v1`).
