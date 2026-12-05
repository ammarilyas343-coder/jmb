# Business Simulator Challenge — Powered by Jani Biryani

Static frontend (`index.html`, vanilla HTML/CSS/JS) + Google Apps Script backend (`apps-script/*.gs`) + Google Sheets as the control centre. No admin UI, no frameworks, no Node.

## Deploy
1. Create a Google Sheet. **Extensions > Apps Script**, add the six `.gs` files from `apps-script/` (do NOT add an HTML file).
2. Run `setupSheets()` once (authorise). It creates every sheet with sample data and installs the edit/audit trigger. Reload the sheet to get the **Business Simulator** menu.
3. **Deploy > New deployment > Web app** — Execute as *Me*, access *Anyone*. Copy the URL ending in `/exec`.
4. In `index.html` set `API_URL` to that URL. Host the file on GitHub Pages / Netlify. Put the official sponsor PNG at `assets/jani-biryani-logo.png` (text fallback is shown until it exists).
5. Change the sample passwords in **Users** (optionally menu: *Hash all passwords*).
6. Try the interface without a backend: `index.html?preview=1` (sample data only).

## Running the event (all in Google Sheets)
- Menu **Open current round** starts the timer (Rounds sheet holds status + deadline; edit Deadline directly to change it).
- Menu **Process current round** locks it and writes permanent results (never overwritten). Then **Advance to next round**.
- **Scenarios**: add/edit rows any time. `EffectiveRound` = current round → *immediate* (teams see it within ~15s, and it applies to the round being played). Later round → *scheduled*. `Announce=TRUE` shows teams a "coming next" notice. Menu **Trigger selected scenario NOW** makes a row live immediately. Processed results store a scenario snapshot, so history is never rewritten.
- **Config / MarketConfig**: limits, timers, formula constants. **Crisis / CrisisResponses / CrisisEffects**: a crisis with `Status=ACTIVE` and `Round=N` appears to teams in round N. **Judging**: add scores (0–100) to feed the leaderboard. Every controller edit is logged to **Audit**; out-of-range scenario values are reverted automatically.
- `Auctions` / `AuctionBids` sheets are created for future use; the engine does not use them yet.

## Simulation (formulas documented at the top of `Engine.gs`)
Decisions: price, staff, plates to cook, ingredient quality (1–5), marketing, training (+ crisis response when active). Metrics: cash, revenue, costs, profit, inventory, quality, reputation, market share.
