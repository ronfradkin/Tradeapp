# Trade Journal: installable offline app (Phase 1)

A personal trading journal that installs on your phone's home screen and works fully offline.
Your data (trades, missed trades, rules, weekly reviews and screenshots) lives in IndexedDB on the device.

## Files
- `index.html`: the whole app (UI is unchanged from the original; storage is now IndexedDB)
- `manifest.webmanifest`: name, icons and theme colour, so the phone can install it
- `sw.js`: service worker that caches the app so it opens offline
- `fonts/`: self-hosted Sofia Sans Condensed + Instrument Sans
- `icons/`: app icons (192, 512, Apple touch icon, favicon)

## Put it online (pick one, all free)
A PWA must be served over **https**; opening `index.html` from Files won't install it.

**Netlify Drop (easiest, no tools):** go to app.netlify.com/drop, sign in, and drag this whole folder onto the page. You get an https link in seconds.

**GitHub Pages:** create a repository, upload these files to it, then go to Settings → Pages → Deploy from branch → `main` / root. The link is `https://<you>.github.io/<repo>/`.

**Vercel:** `npx vercel` in this folder, or import the GitHub repo at vercel.com/new.

## Install on your phone
**iPhone (Safari):** open the link → tap **Share** → **Add to Home Screen** → **Add**. (On iOS it must be Safari, or Chrome on iOS 16.4+.)

**Android (Chrome):** open the link → tap **Install** in the banner at the top of the app, or ⋮ menu → **Install app** / **Add to Home screen**.

Open it once while online; after that it works with no connection.

## Backups
Data is on the device only. Use **Rules → Export backup** now and then (on iPhone, choose *Save to Files*). On a new phone, install the app and use **Rules → Import backup** (or **Restore a backup** on the empty journal).
Importing merges: entries with the same ID are replaced, everything else is kept. It also accepts the old app's "Copy as JSON" text saved as a `.json` file (that format never contained screenshots).

## Updating the app later
After changing any file, bump `VERSION` in `sw.js` (e.g. `tj-v2`) and redeploy. Phones pick up the new version the next time the app is opened (it shows on the launch after that).

## Test locally
```
python3 -m http.server 8000
```
then open http://localhost:8000 (service workers are allowed on localhost).
