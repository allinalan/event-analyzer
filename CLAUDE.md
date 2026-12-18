# Event Analyzer — notes for Claude

The Rising Sun Division's Event Analyzer: `index.html` is the whole dashboard (GitHub Pages from `main`),
`data.json` is written by the nightly/monthly job in `allinalan/rsd-event-analyzer`. The Auto Insights panel
is read in the coordinators' review (Alan, Matt Foss, Wes Frank, the DVM): keep it scannable — a headline,
at most one short line, then a list with the name left and the number right; never paragraphs
(Alan, 2026-12-18: "not read a bunch of lines like I'm reading a book").

## Business rules (Alan's)

- **Rep earnings: a rep makes about 35–40% of CPO, after expenses** (Alan, 2026-12-18). Use 37.5% unless
  told otherwise, and say which rate a number uses.
- **Profitability is what the reps make minus what the show costs to work, per shift.** A $10,000 show
  that costs $5,000 to work is losing money: 37.5% of $10,000 is $3,750. So:
  - net = CPO × 37.5% − show cost; net per shift = net ÷ shifts;
  - break-even CPO = show cost ÷ 37.5% (about 2.7 × the cost).
- **Show costs always come from VectorConnect's Event Cost** (Alan, 2026-10-06, the Show Shift Board's rule:
  the board writes VC's cost onto each show as `cost` / `costNum`, `costSource: VC`). The Show Shift
  Schedule Sheets' Cost column covers seasons before the board (it starts September 2026).
- **Rebooking is the Show Shift Board's job, not the analyzer's** (Alan, 2026-12-18).
- **A big show that dipped is not a show to reconsider**: Reconsider only lists shows down two years running
  that now sell below a typical show (Barrett-Jackson fell two years running and is still one of the best).
- "New" means never worked before; a show worked in an earlier season is Returning.
- Malls live in `malls.json` and their own tab since 2026, never in `data.json`'s events.
- Service events are blitzes: compared by volume, never matched by name.
