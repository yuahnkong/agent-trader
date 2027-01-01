# 2027-01-01: market closed (New Year's Day)

Alpaca's clock gives the next session as Monday 2027-01-04.

`pipeline close` ran and wrote `close.json` and a 2027-01-01 row in `state/performance.json`: agents $611.25 (+1.88%), shadow $596.24 (-0.63%), SPY $566.28 (-5.62%). Day P&L $0.00. Drawdown 3.92%. No fills, no shadow trades, no kill-switch action. The command does not itself report a closed market; that was checked against the clock.

The run stopped there, as the postclose skill says for a closed day. `pipeline learn`, the reviews, the reviewer and the close report were not run. The `learn` crash described in `runs/2026-12-31/ERROR.md` still needs a code fix, and the thesis clauses listed there are still waiting for the next pre-open run.

No pre-open run for 2027-01-01 was on the branch when this ran (earlier closed days have one). Cause not known.
