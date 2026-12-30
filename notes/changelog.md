# Model changelog

Every change to the model that affects predictions goes here, with the date it took effect. The `model_version` column in each prediction file matches a version below.

## v2.6 (2026-12-31)

Two small changes, mostly to projected totals. How high-scoring a team's games are now moves more slowly away from its preseason estimate. Older games lose weight smoothly instead of after a fixed 40 days. Over seven past seasons the average miss on totals fell by about 0.03 points; margins and winners were about the same.

## v2.5 (2026-12-30)

Neutral sites now come from ESPN's neutral-site flag only. Before this, some home games with an event name (like "Classic" or "Challenge") were treated as neutral and got no home court. See `corrections.md`.

## v2.4 (2026-12-17)

First public version. The public record starts with it on 2026-12-19.

Team ratings and game projections come from the rating engine (opponent-adjusted offense, defense and tempo). Tempo now gives recent games a little more weight than older ones. The market is a blend of DraftKings, Polymarket and Kalshi.

## Before the public record

These versions appear only in the pre-public history (`history/`), which is not part of the record.

- v2.3 (2026-12-03): adjustment for missing players.
- v2.2 (2026-12-02): changes to the preseason starting point, and to home court in non-conference games.
- v2.1 (2026-12-01): limit on how much one blowout can move a team's rating.
- v2.0 (2026-11-29): the engine's first daily predictions.
