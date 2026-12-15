# Squadron Commander Guide (CAP)

A small, installable web app (plain HTML/CSS/JS, no build step) that helps new Civil Air Patrol squadron commanders get oriented.

**Pages:** Home · Welcome to Squadron Command · Checklist · Progress Report (email)
**Navigation:** bottom tabs, finger-following swipe left/right, sliding transitions (arrow keys on desktop).
**Login:** CAP ID only (not security), remembered with a cookie + localStorage.

## Run it
Any static host works (open `index.html` through a web server; the service worker needs http/https).
- Local test: `python3 -m http.server 8000` then open http://localhost:8000
- Free hosting: GitHub Pages, Cloudflare Pages, Netlify, or Firebase Hosting. Upload the folder as-is.

## Edit content
- `js/content.js`: welcome text, checklist groups/items, and resource links. **The checklist and regulation references are starter content — verify against current CAP publications and your wing's requirements.**
- `js/config.js`: optional sync URL and default report email.
- `css/styles.css`: colors at the top (`--navy`, `--red`, `--gold`).
- Bump `VERSION` in `sw.js` after changes so installed copies refresh.

## Free checklist storage options (by CAP ID)

| Option | Cost | Cross-device | Effort | Notes |
|---|---|---|---|---|
| **A. localStorage (default, built in)** | Free | No (one browser/device) | None | Works offline. Cleared if browser data is cleared. |
| **B. Google Sheet + Apps Script (included)** | Free | Yes | ~10 min | Recommended. One row per CAP ID. Script in `apps-script/Code.gs`. |
| **C. Firebase Firestore (Spark plan)** | Free tier | Yes, realtime | ~30 min | Best if you later package for app stores. |
| **D. Supabase / Cloudflare Workers KV / D1** | Free tier | Yes | ~30 min | Good if you want a real database or admin view. |

Because the CAP ID is not a password, anyone who knows an ID could read or overwrite that checklist. Store only checklist ticks (as this app does) — no personal data.

### Setup for option B (Google Sheets sync)
1. Go to sheets.google.com and create a new blank Sheet (name it e.g. "Commander Guide Data").
2. In the Sheet: Extensions > Apps Script. Delete the sample code, paste `apps-script/Code.gs`, Save.
3. Deploy > New deployment > gear icon > Web app. Execute as **Me**, Who has access **Anyone**. Deploy and approve the permission prompts (Advanced > Go to project).
4. Copy the Web App URL (ends in `/exec`) into `SYNC_URL` in `js/config.js` and upload that file.
5. After any later change to `Code.gs`: Deploy > Manage deployments > pencil > Version: **New version** > Deploy (the URL stays the same).

How sync works: one row per CAP ID. Every checklist item has its own timestamp. On open, on coming back online, when the app returns to the foreground, and after each change, the app downloads the sheet row, **merges** it item by item with the copy on the device (newest change per item wins), uploads anything the sheet is missing, and the script merges again on the server. Progress saved on a device before sync was turned on is uploaded automatically the first time that device opens the app. A one-time copy of the device data is kept in localStorage (`cap_checklist_presync_<id>`) as a safety net. The "Synced" line on the checklist can be tapped to sync now.

Limits: device clocks decide "newest" (a badly wrong clock can win a conflict); the CAP ID is not a password, so keep only checklist ticks in the sheet and treat the Sheet and the web app URL as semi-public.

## Progress report
The Report tab builds a plain-text summary and opens the user's email app via `mailto:` (works on every device, free, no server). A "Copy" button is included as backup. The recipient address and name are remembered on the device.

## Packaging for app stores later
The app is a PWA (manifest + service worker + icons). Options:
- **Android:** Trusted Web Activity via [Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap) or PWABuilder → Play Store.
- **iOS / Android:** wrap with [Capacitor](https://capacitorjs.com/) (`npx cap add ios android`), pointing at this folder.
- Note: in a wrapped app `mailto:` still works; if you use cookies, localStorage is also used as a fallback (already built in).

## Branding note
Colors are inspired by CAP's navy/red/gold. The included star icon is a generic placeholder — it is **not** the official CAP emblem. Official CAP logos and emblems are controlled; get approved artwork and usage permission through CAP National Headquarters / your wing public affairs before using them, and consider adding the standard "not an official CAP product" disclaimer if this is not officially sanctioned.
