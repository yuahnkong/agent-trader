# 2026-12-25: market closed (Christmas Day)

Alpaca's calendar has no session on 2026-12-25; the next one is Monday 2026-12-28.

`pipeline close` ran and wrote `close.json` and a 2026-12-25 row in `state/performance.json`: agents $618.32 (+3.05%), shadow $608.85 (+1.47%), SPY $579.45 (-3.43%). No fills, no shadow trades, no kill-switch action. The command does not itself report a closed market; that was checked against the calendar.

The run stopped there, as the postclose skill says for a closed day. `pipeline learn`, the reviews, the reviewer and the close report were not run. The `learn` crash described in `runs/2026-12-24/ERROR.md` still needs a code fix.
