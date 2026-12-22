# Before the public record

`history/pre_public.csv` holds the model's predictions from 2026-11-29 to 2026-12-18, before this repo existed.

- They are real: the same morning predictions, logged privately each day, with the market from the same logs and the final score.
- They are **not** committed before tip, so they can't be checked the way the record can. That's why they're kept apart:
  nothing in this file counts toward `results/`.
- The model's settings changed a few times in this stretch (for example the early-season prior on Dec 2).
- The file was first committed on 2026-12-15 and only gets new rows until 2026-12-18. Values already in it are never edited.
- On 2026-12-22 the market's closing numbers (the `*_close` columns) were added to the rows already here. They come from the
  same private price log: for each game, the last snapshot before its tip, blended the same way `results/` does it. Closing
  snapshots started on 2026-12-01, so earlier games have none. No value that was already in the file changed.
