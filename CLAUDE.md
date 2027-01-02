# Event Analyzer — notes for Claude

The Rising Sun Division's Event Analyzer: `index.html` is the whole dashboard (GitHub Pages from `main`),
`data.json` is written by the nightly/monthly job in `allinalan/rsd-event-analyzer`. The Auto Insights panel
is read in the coordinators' review (Alan, Matt Foss, Wes Frank, the DVM): keep it scannable — a headline,
at most one short line, then a list with the name left and the number right; never paragraphs
(Alan, 2026-12-18: "not read a bunch of lines like I'm reading a book").

## Business rules (Alan's)

- **Rep earnings: a rep makes about 35–40% of CPO, after expenses** (Alan, 2026-12-18). Use 37.5% unless
  told otherwise, and say which rate a number uses.
- **The reps working a show pay its booth cost, split evenly across the shifts** (Alan, 2026-12-18: "if the
  show costs $10,000, whoever is working that event pays the $10,000, split evenly amongst the shifts").
  The booth cost is on top of the 35–40%, not one of the expenses already taken out of it.
- **Profitability is what the reps make minus what the show costs to work, per shift.** A $10,000 show
  that costs $5,000 to work is losing money: 37.5% of $10,000 is $3,750. So:
  - net = CPO × 37.5% − show cost; net per shift = net ÷ shifts (what one shift takes home);
  - break-even CPO = show cost ÷ 37.5% (about 2.7 × the cost).
  - Malls are not split evenly: the Kiosk tab's list rates weight weekends 1.25 and peak days 1.5
    (rsd-show-shift-board, Alan 2026-09-27 / 2026-11-17).
- **Show costs always come from VectorConnect's Event Cost** (Alan, 2026-10-06, the Show Shift Board's rule:
  the board writes VC's cost onto each show as `cost` / `costNum`, `costSource: VC`). The Show Shift
  Schedule Sheets' Cost column covers seasons before the board (it starts September 2026).
- **Rebooking is the Show Shift Board's job, not the analyzer's** (Alan, 2026-12-18).
- **A big show that dipped is not a show to reconsider**: Reconsider only lists shows down two years running
  that now sell below a typical show (Barrett-Jackson fell two years running and is still one of the best).
- "New" means never worked before; a show worked in an earlier season is Returning.
- Malls live in `malls.json` and their own tab since 2026, never in `data.json`'s events.
- **Service events have their own tab** (`service.json`, nightly; Alan, 2026-12-19): how many booked, came and bought, as reps filed it. It never
  adds into the other tabs, whose service event CPO is VectorConnect's. No words a rep typed may ever be in that file: the page is public.
- **A link can open a screen:** `#month`, `#campaign`, `#event`, `#malls`, `#service`, `#layers/<section>` (Alan, 2026-12-19). The Block's
  Events page has a button for each until that screen moves in there: never rename one without changing its button.
- **Malls count in no season's totals** (Alan, 2026-12-19). 2023 to 2025 still have mall rows in `data.json`; `rebuildDerived`
  leaves them out of `STATE.byYear`, which every tab reads, or 2026 is set against seasons that hold something it doesn't.
  The Block's Home (`src/lib/sales/year.ts`) does the same from this file: the two must give the same percent.
- Service events are blitzes: compared by volume, never matched by name.

## Tiers on the page (2027-01-01)

- **The Show Shift Board's tier comes first** (Alan, 2027-01-01: set it once, in one place). The job writes it on an event as `boardTier`
  when somebody picked it there; a plain Traditional is the board's default and is never written. The page never changes a tier by itself:
  By Event lists the shows where the two differ, with Use / Keep. A hand pick (`editedEventKeys`) is never asked about.
- **Key against Traditional goes by CPO per day**, not the total (Alan, 2026-12-31). `perDay` / `typicalPerDay`; the same sum as the job's
  `lib/tier-check.js`.
- **The show card** (`#showCard`): a show's name or tier tag on By Event opens it. Tap a tier to fix all its seasons or one; every change has
  Undo. `showRuns` splits a name that runs at two or three times of year (within `MONTH_DRIFT` months is the same show).
- **Picks live in one browser until published.** `ea_tier_draft_v1` keeps them in their own list, so newer published numbers don't wipe them;
  they drop off the list once the published file has them. "Copy the list" gives the lines for the job's `tools/rerank.js --set <id>=<tier>`
  (a "keep" is a `--set` too).
- Test: `tests/page-show-card.test.js` in `rsd-event-analyzer` (made-up shows, computer and phone).

## The address (2027-01-02)

**https://analyzer.risingsunevents.net/** (Alan: "let's get a better domain for mine"). The `CNAME` file in this repo is what ties the page to
it: never delete it. DNS is one CNAME, `analyzer` -> `allinalan.github.io`, at Squarespace (risingsunevents.net). The old
https://allinalan.github.io/event-analyzer/ forwards here, data files too. A browser's private draft and unsent tier picks belong to the address
they were made on, so they did not move. Not to be confused with analyzer.allinautomation.com, the free page for other coordinators.

## On a phone (2027-01-02)

Alan, 2027-01-02: "fix all 3" (numbers hidden on By Event, tiny chart words, newest year cut off). One breakpoint, 640px: `PHONE` in the
script, `max-width:640px` in the styles. A computer's screens did not change.
- **By Event is cards** (`.ev-cards`): the same table and cells laid out as a grid, so there is one renderer. The labels come from `data-l`. Style
  rules name direct children only: the rep list inside a card is a table too. The first 25 shows, then "Show all"; searching reads every show.
- **The monthly chart is drawn at the phone's own width**, so its words are their real size.
- **The picked season comes first in every season table** (`colYears`), then newest to oldest. Headings and cells must both use it.
- Test: `tests/page-phone.test.js` in `rsd-event-analyzer`.
