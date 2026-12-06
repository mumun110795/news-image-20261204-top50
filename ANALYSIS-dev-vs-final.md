# News Image 20261204 — Analysis: what separates Final winners from Dev winners?

Computed from the full official leaderboards (dev 21,737 entries · final 21,294 · 21,277 matched by submission_id), fetched 6 Dec 2026.

## The structural difference: sample size of judging

- **Dev: every entry plays exactly 12 judge matches** (min = max = median = 12 across all 21,737 entries). Dev top-50 win rates sit at 98.87–99.16% — the top of the board is separated by hundredths of a percent on 12 games. That is tie-break noise, not measured superiority.
- **Final: finalists are re-judged from scratch with up to 54 matches** (final top-50 median 54, max 54). Win rates compress to 59.03–82.35% and the order reshuffles.

## Cross-rank evidence

- Only **2 of the final top 50** were also in the dev top 50 (noble-finch-32-4017: dev #43 → final #14; kali-defi-2: dev #39 → final #43).
- Final top 50's dev ranks: median **#828**, best #39, worst #14,279. Final winner tarekujjaman was dev #458; final #3 (vivid-gecko-25) was dev #6,453.
- Dev top 50's final ranks: median **#1,398**, best #14, worst #6,867. Dev #1 (satoshi1606, 99.1643%) finished final #1,535.
- Spearman(dev rank, final rank) over all 21,277 matched entries = **0.665** — entry quality matters overall, but at the top of the dev board the ranking is dominated by 12-game variance.

## Secondary signals (weak)

- **Submission timing:** final top 50 submitted slightly later (median 5 Dec 01:11 UTC) than dev top 50 (median 4 Dec 19:09 UTC); 33/50 final-top entries arrived on 5 Dec (UTC) vs 28/50 for dev top. Consistent with late entrants seeing the live board and matching the leader grammar — a small edge, not the main effect.
- **Story counts (self-reported in titles):** median 34.5 stories (final top 50) vs 31 (dev top 50), among titles stating a count (18/50 vs 25/50).
- **Size:** no difference — median 248,555 bytes (final top 50) vs 249,150 (dev top 50). The size tie-break did not decide the top.
- **Interval width:** dev top-50 rate intervals look precise (median width 0.52 pts) but rest on 12 matches; final intervals are honestly wide (median 17.53 pts).

## Visual check

Final #1 (tarekujjaman, 37 stories) and dev #1 (satoshi1606, 39 stories) use the same winning grammar — navy masthead with serif date, stat strip, 3 lead scenes, numbered scene grid, pin map, ALSO briefs, DATE CHECK footer, status chips — and lead with the same three stories (F-16 Hormuz, Kyiv, Papua). No visible design or content feature separates the dev winner from the final winner; the separation is produced by the judging structure (12 matches vs ~54), not by the images.

## Takeaway for future News editions

Dev rank is a weak predictor of final placement at the top of the board. A dev top-50 finish mostly certifies "in the large pool of near-equal entries"; the final is effectively a fresh tournament among finalists. Optimising for dev rank alone (e.g. chasing +0.01% dev rate) buys little — what matters is being in the finalist pool with an image that survives ~54 head-to-heads.

## Correction / deeper finding (added 6 Dec, after checking match counts per entry)

The final is NOT a full re-judging of the field. Match counts in the final phase:

- **35 entries played 54 matches** — the actual final heat. Their dev ranks were scattered from #43 to #14,279 (dev win rates 96.07–98.89%); only **1 of the dev top 50** was among them. Finalist selection looks like a draw from a broad pool of decent entries, not the dev leaderboard top.
- **21,195 entries played exactly 3 matches** (61 played 0, 3 played 2). The best final rank any 3-match entry could reach was **#36** — ranks 1–35 belong to the 54-match heat; 3-match entries are ordered below by their shrunken modeled rate.
- 833 entries won all 3 of their final matches (3-0) yet ranked below #200, because a 3-game record is shrunk hard toward the middle by the rating model.

Case study — yuko-ono: dev #20 (99.0038%, 12-0) was **not drawn into the 35**. In the final she went 3-0, but her modeled rate shrank to 69.9856% (interval 33.96–100.00) → final #270. She did not lose a single match in either phase; she simply never entered the room where the final was decided.

Revised takeaway: in this format there are two lotteries — the dev board (12 games) and the finalist draw (35 of ~21k). Image quality gets an entry into the plausible pool; placement in the paid zone additionally requires being drawn into the 54-match heat (or topping the 3-match pack for ranks 36–50).
