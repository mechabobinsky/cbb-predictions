# mechabobinsky: college basketball predictions

This repo holds daily predictions for NCAA Division I men's basketball. If a game includes a non-D1 opponent, it will not be included. Everyday, the prediction file is committed before the first tipoff, so the timestamp shows the prediction came first. Grading is public.

Site: https://mechabobinsky.com
Email: basketball@mechabobinsky.com

The model itself will be private; only predictions will be public.

## The rules

I committed these before the first prediction file, and they apply to everything in this repo.

1. Each day's predictions are committed before the earliest tip on that date. I aim for 10:00 a.m. CST. If a game tipped before the commit, it isn't graded, and I list it in `notes/excluded_games.md`.
2. Prediction files never get edited or deleted. If I find a mistake, I explain it in `notes/`. Git history shows every change anyway.
3. Every game in a file gets graded, not just the ones I like (unfortunately).
4. Every row has a model version. When I change the model, it goes in `notes/changelog.md` with the date. Old versions will remain in the record.
5. Results are shown next to the market, which I am using as the benchmark to beat.
6. If I miss a day or post late, it goes in `notes/missed_days.md`.
7. These are projections, not bets. Don't get it twisted.

## What's in each folder

| Folder | File | When |
| --- | --- | --- |
| `preds/` | `preds_<date>.csv`, the frozen predictions, one row per game | Every morning before first tip |
| `preds/` | `close_<date>.csv`, the Polymarket spread and total near tip time | Morning after |
| `slate/` | `slate_<date>.json`, matchup and four factors data for the site | Every morning |
| `totals/` | `totals_<date>.csv`, simulated distribution of each game's total | Every morning |
| `ratings/` | `ratings_<date>.csv`, team ratings as of that morning | Every morning |
| `results/` | `graded_games.csv` (only ever added to) and `summary.json` | Morning after |
| `notes/` | Changelog, missed days, excluded games, corrections | When needed |

Dates in file names are Central time slate dates, `YYYY-MM-DD`. Times inside files are UTC.

## Prediction file columns

| Column | What it is |
| --- | --- |
| `game_id` | Game identifier |
| `tip_utc` | Scheduled tip time |
| `home`, `away`, `neutral` | Teams, and whether it's a neutral site |
| `proj_home`, `proj_away` | Projected points for each team |
| `proj_margin` | Projected home margin |
| `proj_total` | Projected total |
| `p_home_win` | Model's chance the home team wins |
| `mkt_spread`, `mkt_total`, `mkt_p_home` | Polymarket spread, total and home win chance when the model ran |
| `mkt_time_utc` | When those market prices were captured |
| `ask_home_spread`, `ask_away_spread` | Polymarket price to buy each side of the spread, at `mkt_spread` |
| `ask_over`, `ask_under` | Polymarket price to buy the over and the under, at `mkt_total` |
| `fee_coef` | Polymarket taker fee coefficient (fee = coef x price x (1 - price)) |
| `p_over` | Model's chance the game goes over `mkt_total` |
| `model_version` | Which version of the model made the row |
| `run_utc` | When the model run finished |

## How games are graded

- Final scores, overtime included.
- Winners: the model's pick is whichever team it gives over 50%. Probabilities are scored with Brier score and log loss, and so are Polymarket's, side by side.
- Margin and total: mean absolute error for the model and for the Polymarket line.
- Spread and total sides: the model's side is whichever side its projection favors against the Polymarket line. Landing exactly on the line is a push and doesn't count. I report the hit rate and the return at the actual Polymarket price plus fees.
- Line movement: how much the Polymarket line moved toward or away from the model's side between `mkt_time_utc` and tip.
- No Polymarket line: graded on winner, margin and total error only.
- Postponed or cancelled: not graded, listed in `notes/excluded_games.md`.

## Checking predictions

`results/graded_games.csv` can be rebuilt from the files in `preds/` and final scores. I'll post the grading script here so anyone can rerun it.

## Disclaimer

Reading this disclaimer is acknowledgement of all following information. This is for informational purposes only. This is not betting or financial advice and should not be construed as such. Past results are not a guarantee of future performance. If you bet, do it only where it's legal, only if you're old enough, and only with money you can afford to lose. If gambling is a problem for you or someone you know, call or text 1-800-GAMBLER.
