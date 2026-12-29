# Corrections

Mistakes in the public files, and what was done about them.

## 2026-12-28: New Orleans was missing until December 23

ESPN lists New Orleans as "LSU New Orleans" this season, and the model didn't recognize the new name. That was fixed on December 22.

- Two games were never predicted, so they aren't in the results: December 19 at Houston Christian (lost 91-67) and December 21 at Incarnate Word (lost 68-62).
- The ratings files from December 19 to 22 show New Orleans about 160th with a 0-0 record. None of its games were counted. It was 297th on December 23, and 330th on December 28 after some missing player data was added.

The old files were not changed. Each day's games are now compared with ESPN's schedule before anything is published.

## 2026-12-30: two home games predicted as neutral

UTEP hosted both of these games, but the model treated them as neutral because of the event name (Sun Bowl Invitational). UTEP got no home court, which is worth about 4 points.

| Date | Final score | Projected margin | With home court | Actual margin |
| --- | --- | --- | --- | --- |
| 2026-12-20 | UTEP 80, Howard 67 | +3.2 | +7.0 | +13 |
| 2026-12-21 | UTEP 61, Kent St. 65 | +0.5 | +4.3 | -4 |

The prediction files and grades were not changed. Both games stay in the record with the numbers committed before tip. Another 24 games in the pre-public history had the same problem. Fixed in v2.5.

## 2026-12-24: ten games left out of the results

Ten neutral-site games from December 19 to 21 were listed in `excluded_games.md` as "no final score (postponed or cancelled)". That was wrong. All ten were played.

The grading script matched games to final scores by team order. For these games, ESPN's final listing had the two teams in the opposite order from the prediction file, so the script didn't find the score. It now matches either order.

What changed:

- The ten games were added to the end of `results/graded_games.csv`. The 227 rows already there did not change.
- `results/summary.json` was recalculated.
- The ten games were taken off the list in `excluded_games.md`.
- The prediction files and closing-line files were not touched. The ten games are graded on the numbers committed before tip.

The missing games had made the model look better than it was:

| All games, Dec 19 to 22 | Before (227 games) | After (237 games) |
| --- | --- | --- |
| Winners, model | 77.1% | 75.9% |
| Winners, market | 77.5% | 77.2% |
| Margin error, model | 9.57 | 9.83 |
| Margin error, market | 9.37 | 9.63 |
| Total error, model | 13.05 | 13.12 |
| Total error, market | 12.89 | 13.00 |

The ten games (margins are from the first team's side):

| Date | Final score | Projected margin | Actual margin |
| --- | --- | --- | --- |
| 2026-12-19 | Providence 60, Syracuse 80 | +1.5 | -20 |
| 2026-12-19 | Kentucky 105, North Carolina 74 | -1.1 | +31 |
| 2026-12-19 | Georgia Tech 68, Butler 76 | -8.8 | -8 |
| 2026-12-19 | George Mason 66, Towson 56 | +6.1 | +10 |
| 2026-12-20 | Florida Atlantic 74, Colorado St. 96 | -4.4 | -22 |
| 2026-12-20 | Kent St. 63, Nebraska Omaha 56 | +8.3 | +7 |
| 2026-12-21 | San Francisco 48, Tulsa 77 | -3.2 | -29 |
| 2026-12-21 | Boise St. 75, Santa Clara 83 | +4.3 | -8 |
| 2026-12-21 | George Washington 78, Utah St. 66 | -9.6 | +12 |
| 2026-12-21 | Duke 68, Texas Tech 48 | -0.2 | +20 |

## 2026-12-24: eight games missing from the pre-public history

The same mistake left eight neutral-site games out of `history/pre_public.csv` (November 29 to December 18). That file isn't part of the public record, but it should be complete.

What changed:

- The eight games were added to the end of `history/pre_public.csv`. The 725 rows already there did not change.
- `history/pre_public_summary.json` was recalculated.

| Pre-public, Nov 29 to Dec 18 | Before (725 games) | After (733 games) |
| --- | --- | --- |
| Winners, model | 75.8% | 76.0% |
| Winners, market | 75.1% | 75.4% |
| Margin error, model | 9.13 | 9.12 |
| Margin error, market | 8.95 | 8.95 |
| Total error, model | 13.57 | 13.59 |
| Total error, market | 13.33 | 13.36 |

Winners are counted on the games that had a market win chance (720 before, 728 after).

| Date | Final score | Projected margin | Actual margin |
| --- | --- | --- | --- |
| 2026-11-29 | North Texas 62, Drake 47 | +0.8 | +15 |
| 2026-12-05 | Villanova 74, Saint Joseph's 68 | +7.0 | +6 |
| 2026-12-09 | Robert Morris 43, Duquesne 66 | -10.5 | -23 |
| 2026-12-12 | VCU 82, Florida Atlantic 71 | +13.0 | +11 |
| 2026-12-12 | Wisconsin 52, Villanova 60 | +1.8 | -8 |
| 2026-12-13 | McNeese St. 75, Loyola Marymount 56 | +2.0 | +19 |
| 2026-12-15 | Auburn 87, Middle Tennessee 64 | +22.0 | +23 |
| 2026-12-18 | Missouri St. 55, Iowa St. 69 | -27.5 | -14 |
