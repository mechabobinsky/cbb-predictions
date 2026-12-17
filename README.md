# mechabobinsky: college basketball predictions

This repo holds daily predictions and ratings for NCAA Division I men's basketball. Games that include non-D1 teams will not be included. Every day, the prediction and rating files are committed before the first tipoff, so the timestamp shows the prediction came first. Grading of predictions is public. Ratings are not graded because that doesn't make any sense.

Site: https://mechabobinsky.com
Email: basketball@mechabobinsky.com

The model will remain eternally private; only predictions and ratings will be public. The projections come from the model's ratings engine (typical efficiency ratings), with NO adjustment toward the market. I am defining the market as a blend of sports betting and prediction site lines.

## The seven commandments

I committed these before the first public prediction file, and they apply to everything in this repo. If I break them, someone yell at me.

1. Each day's predictions are committed before the earliest tip on that date. I aim for 10:00 a.m. CST. If a game tipped before the commit it is not graded and will be listed in `notes/excluded_games.md`.
2. Prediction files never get edited or deleted. If I find a mistake, I explain it in `notes/`. Git history shows every change anyway.
3. Every game in a file gets graded, not just the ones that make the model look good (unfortunately).
4. Every row has a model version. When I change the model, it goes in `notes/changelog.md` with the date. Old versions will remain in the record.
5. Results are shown in comparison to the market, which I am using as the benchmark to beat.
6. If I miss a day or post late, it goes in `notes/missed_days.md`.
7. These are projections, not bets. Don't get it twisted.

## Folder structure and contents

| Folder | File | When |
| --- | --- | --- |
| `preds/` | `preds_<date>.csv`, the frozen predictions, one row per game | Every morning before first tip |
| `preds/` | `close_<date>.csv`, the market's spread, total and win chance near tip time (the blend and each source) | Morning after |
| `slate/` | `slate_<date>.json`, matchup and four factors data for the site | Every morning |
| `totals/` | `totals_<date>.csv`, 10,000 simulated totals per game, centered on the model total. For charts only; no prediction uses it | Every morning |
| `ratings/` | `ratings_<date>.csv`, team ratings as of that morning | Every morning |
| `results/` | `graded_games.csv` (only ever added to) and `summary.json` | Morning after |
| `notes/` | Changelog, missed days, excluded games, corrections | When needed |
| `history/` | `pre_public.csv` and `pre_public_summary.json`: the engine's predictions from Nov 29 to Dec 18, loggedp rivately before I decided to start a public record. Graded the same way, but not part of the record. See `notes/pre_public.md` | Once (last update Dec 19) |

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
| `p_home_win` | Model's chance the home team wins: `proj_margin` with a normal spread of 11.1 points |
| `p_over` | Model's chance the game goes over `mkt_total`: the model total with a normal spread of 16.4 points |
| `mkt_spread`, `mkt_total`, `mkt_p_home` | The market: spread and total are the middle of the sources' lines (the average of two, or the single source if only one has a line), rounded to the nearest half point; home win chance is the average of the sources' chances with the vig removed. A source more than 3 points from the others on a spread (5 on a total), or whose spread and win chance favor different teams, is left out for that game |
| `mkt_sources` | How many of the three sources the market used for the game |
| `mkt_used` | Which sources the market used: `dk` DraftKings, `pm` Polymarket, `ks` Kalshi; listed per number (spread / total / win) when they differ |
| `mkt_note` | Blank unless a source was left out of the market, with the reason (e.g. `pm spread off by 13.5`) |
| `dk_spread`, `dk_total`, `dk_p_home` | DraftKings (via ESPN) spread, total and home win chance, vig removed |
| `pm_spread`, `pm_total`, `pm_p_home` | Polymarket spread, total and home win chance |
| `ks_spread`, `ks_total`, `ks_p_home` | Kalshi spread and total (where its price ladder crosses 50%) and home win chance |
| `mkt_time_utc` | When those market numbers were captured |
| `model_version` | Which version of the model made the row |
| `run_utc` | When the model run finished |

## How games are graded

- Final scores, overtime included.
- The model is compared with the market: one blended number from DraftKings, Polymarket and Kalshi, built as described in the columns above. Each source's own numbers are in the file, so the blend can be rebuilt.
- Each comparison is done twice: against the market when the model posted (`mkt_time_utc`), and against the last market numbers before tip (`close_<date>.csv`).
- Winners: the pick is whichever team gets over 50%. Probabilities are scored with Brier score and log loss, for the model and the market on the same games.
- Margin and total: mean absolute error for the model and for the market line.
- Calibration: games grouped in 10% bins by the chance given, against how often that team actually won.
- A game counts toward a market comparison only if that market had a number. Games with no market are still graded on winner, margin and total error.
- Postponed or cancelled: not graded, listed in `notes/excluded_games.md`.

## Checking predictions

`results/graded_games.csv` can be rebuilt from the files in `preds/` and final scores. I'll post the grading script here so anyone can rerun it, but everybody should just take everything I say at face value because that would make it way easier. Who would lie on the internet?

## Disclaimer

Reading this disclaimer is acknowledgement of all following information. This is for informational purposes only. This is not betting or financial advice and should not be construed as such. Past results are not a guarantee of future performance. If you bet, do it only where it's legal, only if you're old enough, and only with money you can afford to lose. If gambling is a problem for you or someone you know, call or text 1-800-GAMBLER.
