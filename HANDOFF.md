# Trade Journal: handoff to Claude Code

## Prompt to paste into Claude Code

> I'm attaching `index.html` (a working trading journal web app) and this `HANDOFF.md`. Turn it into an installable phone app, following the plan in HANDOFF.md. Keep every feature and the current look. Start with Phase 1 (an installable offline PWA), and show me how to install it on my phone before moving on to Phase 2.

---

## 1. What the app is

A personal trading journal. The trader logs each trade **before entering**: why they're entering, where the stop loss and take profit go and why. They come back **after it closes** to add the result, screenshots, what they realized, and a rule for next time. The stats turn the journal into feedback.

`index.html` is a complete, working single-file app (HTML + CSS + vanilla JS, no build step). It was built as a hosted Claude artifact, so it uses a Claude-only API (`window.claude.use(...)`) for cloud storage and image upload. **That API won't exist outside Claude, so it's the main thing to replace** (section 5). If it's missing, the app already falls back to `localStorage`, so it runs as-is in any browser. Use that for a quick test.

## 2. Features (all present in index.html)

**Tabs:** Journal · Missed · Stats · Review. A floating "+" button opens the right form for the current tab. A header shows total R, win rate, trade count, today's summary, and a red banner when the daily loss limit is hit. "Rules" in the header opens settings.

**Trade form, in sections:**
0. *Pre-trade checklist*: the user's own rules shown as tick boxes. A **new** trade can't be saved until every rule is ticked. The user can choose "Log anyway" (sets `ckSkipped: true` and adds the mistake tag "Broke checklist") or "Log as missed instead" (opens the Missed form, prefilled).
1. *Setup*: symbol, long/short, entry time, setup/strategy (autocomplete from earlier setups), why I entered, timeframe, confidence 1–5, feeling going in.
2. *Plan*: entry, stop loss, take profit, risk in $. Live calculation: risk per unit, reward:risk, break-even win rate, position size (risk $ / risk per unit), and warnings for "stop on the wrong side" and "below 1:1". Plus why the stop is there and why the target is there.
3. *During the trade*: a timeline of events (Stop moved / Partial exit / Added to position / Target moved / Note), each with a timestamp, an optional price and a note.
4. *Result*: open or closed, exit price and time, worst price against me (MAE), best price in my favor (MFE), P&L $, followed plan yes/no, screenshots (several, tap to view full screen).
5. *Review*: feeling after, mistake tags (multi-select), realizations, conclusion for next time.

**Trade detail view:** everything above, read-only, with Edit and Delete (tap twice to confirm).

**Journal:** search (symbol, setup, notes), filters All / Open / Wins / Losses / Broke plan.

**Missed tab:** setups seen but not taken: symbol, direction, time seen, setup, reason skipped (Hesitated, Not my setup, Away from screen, Daily limit hit, Too risky, Missed the entry, Rule said no), what it would have made in R, notes, screenshots. Shows totals and a table of results by reason.

**Stats tab:** equity curve in cumulative R; expectancy, profit factor, average win, average loss; monthly calendar heatmap (daily R, prev/next month); total R by entry hour and by weekday (bar rows that diverge from zero); discipline (followed vs broke plan, checklist complete vs skipped); stop and target insights from MAE/MFE; tables by setup, by feeling going in, and by mistake; copy all data as CSV or JSON.

**Review tab:** week picker (Monday to Sunday) that shows last week's goal plus an auto summary (week R, win rate, % followed plan, most common mistake, best and worst trade). Inputs: top lesson, worst mistake, goal for next week. Below it, the lessons playbook: every realization and next-time rule, newest first.

**Rules (settings):** checklist rules (one per line, at most 15), max losing trades per day, max loss per day in R.

## 3. Data model

At present, every record is a JSON document in one collection, told apart by id or `kind`:

```ts
// Trade — id starts with "t"
{
  id, sym, dir: "long"|"short", status: "open"|"closed",
  entryAt, exitAt,                  // "YYYY-MM-DDTHH:mm" local time
  setup, tf2 /* timeframe */, conf /* "1"–"5" */,
  whyEntry, whySl, whyTp,
  entry, sl, tp, exit, mae, mfe, risk, pnl,   // stored as strings; parse to numbers
  emoB, emoA,                       // feeling before / after
  followed: "yes"|"no"|"",
  mist: string[],                   // mistake tags
  checks: string[], ckDone?: boolean, ckSkipped?: boolean,
  events: { at: ISOString, type, price, text }[],
  photos: { id?: string /* uploaded asset */, url?: string /* data: URL fallback */ }[],
  lesson, nextRule, updated: number
}

// Missed trade — id starts with "m"
{ id, kind: "missed", sym, dir, seenAt, setup, reason, r /* would-have R */, note, photos, updated }

// Settings — id "_settings"
{ id: "_settings", rules: string[], maxL, maxR }

// Weekly review — id "_wk-YYYY-MM-DD" (the Monday)
{ id, lesson, mistake, goal }
```

In a real database, split these into tables or stores: `trades`, `missed`, `settings`, `weeks`, and `photos` (as Blobs, referenced by id).

## 4. Formulas

- `risk1 = |entry − sl|` (one R in price units; no R values if 0 or missing)
- Planned reward:risk `= |tp − entry| / risk1`
- Break-even win rate `= 1 / (1 + RR)`
- Result R (closed trades only) `= (exit − entry) / risk1`, multiplied by −1 for shorts
- MAE R `= max(0, adverse distance from entry) / risk1`, and the same with favorable distance for MFE R
- Expectancy = mean of R; profit factor = sum of winning R / |sum of losing R|
- Position size `= risk$ / risk1`
- Daily limit hit if today's losing trades ≥ `maxL` **or** today's summed R ≤ −`maxR` (by exit date)
- Insights: winners' average or maximum MAE (a maximum < 0.6R means stops may be too wide, an average > 0.7R means stops are tight); % of MFE kept on winners; count of losers whose MFE was ≥ 1R ("move stop to break-even at +1R")

## 5. What to change for a phone app

### Phase 1: installable offline PWA (do this first)
1. Replace the storage layer (`persist`, `remove`, `loadLocal`, and the `claude.use(...)` block at the bottom of the script) with **IndexedDB** (Dexie.js is fine). Keep the `persist(doc)` / `remove(id)` interface so the UI code doesn't change.
2. Store photos as **Blobs in IndexedDB** instead of `assets.upload` or data URLs; render them with `URL.createObjectURL`. Keep the existing resize to about 1800px JPEG.
3. Add `manifest.webmanifest` (name "Trade Journal", standalone display, theme colour `#ff4a1c`, 192 and 512 icons) and a **service worker** that caches the app shell so it works offline. Self-host the two Google Fonts.
4. Replace "Copy as JSON" with **Export backup** (downloads a `.json` file including photos as base64, or a `.zip`) and add **Import backup**, because data is local only.
5. Call `navigator.storage.persist()` so the browser doesn't evict the data.
6. Keep the theme handling (`light-dark()` CSS variables follow the phone's dark mode).
7. Host it on GitHub Pages, Netlify or Vercel. Install it on iPhone with Share → Add to Home Screen, and on Android with Install app.

### Phase 2 (optional)
- **Native app / app stores:** wrap with **Capacitor**. Use the Camera plugin for screenshots, Filesystem for photos, and Local Notifications for reminders ("review your open trades", "weekly review on Sunday").
- **Sync across devices:** Supabase (Postgres + Storage + auth), with the same tables as section 3.
- **AI coach** (deliberately left out for now): send a compact JSON summary of trades (no images) to the Claude API from a small backend (never put the API key in the app) and ask for patterns by time, setup, emotion, mistakes, MAE/MFE and missed trades, plus 3 rules for next week.

## 6. Acceptance checks
- Works offline after the first load; data survives closing the app and restarting the phone.
- Creating, editing and deleting trades, missed trades, rules and weekly reviews all persist.
- Screenshots can be taken or chosen on the phone, viewed full screen, and survive restarts.
- The checklist blocks saving a new trade until every rule is ticked; "Log anyway" tags it.
- The daily limit banner appears after the configured losses.
- Exporting a backup and importing it into a fresh install restores everything.
- No horizontal scrolling at 360px width; tap targets ≥ 44px; inputs 16px (no iOS zoom).
