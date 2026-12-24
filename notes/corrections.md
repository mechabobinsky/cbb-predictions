# Corrections

Mistakes in the public files, and what was done about them.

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
