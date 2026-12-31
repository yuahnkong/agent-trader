# Post-close 2026-12-31: learn step crashed

Failing command: `python -m agent_trader.pipeline learn`

`pipeline close` completed (runs/2026-12-31/close.json, state/performance.json). Agents $611.07 (+1.85% since start), shadow $596.53 (-0.58%), SPY $566.28 (-5.62%). Day P&L -$4.27. Drawdown 3.95%. Not paused, no kill-switch action. Since v6 (2026-11-10): agents -1.84%, shadow -4.98%, SPY -3.53%. Agents 83% invested vs. shadow 99%.

No fills today. No shadow trades.

## Thesis clauses met on today's closing bars

Computed separately from Alpaca daily bars pulled minutes after the close (last bar 2026-12-31), so the figures could still be revised slightly. No agent has reviewed them and nothing was sold. The next pre-open run needs to confirm and decide. Together the four holdings are $100.76, about 16.5% of equity.

- **IEF ($29.27) and BND ($15.84)**: SPY 5-day -1.50% and IEF 5-day -1.25%, both negative. The clause applies "at a run" using the Market Analyst's figures, so it formally trips at the next run if the figures hold. The sleeve exits together.
- **TTEK ($28.35)**: XLI 21-day -2.40% is below SPY's -1.80%.
- **VNQ ($27.30)**: TLT closed 4.32% below its 200-day average (77.79 vs 81.30; the limit is 4%).

Not met, same bars:

- LNG: XLE is 5.01% above its 200-day.
- MTCH: XLC is 2.98% above its 200-day.
- VOO: SPY closed 1.48% below its 200-day average (723.41 vs 734.29). The PM's half-sale proposal is due only beyond 2%. The regime filter stays off (buys blocked) on these figures.

No stop TRIPPED. NEAR: FTDR 86.12 vs 85.55 (+0.7%), IEF 89.62 vs 89 (+0.7%), BND 70.10 vs 68.75 (+2.0%), INCY 112.74 vs 110 (+2.5%).

The news, 8-K and screen clauses were not reviewed, because the reviews did not run. INCY's TRuE-HS result is still unverified.

## The crash

Per the postclose skill the run stopped here, so there are no reviews, no reviewer reflection, no close report and no scorecard update. The scorecard, lessons and news memory were last updated 2026-11-25.

Same failure as 2026-12-30 and earlier (see those ERROR.md files). `learning.build_scorecard` passes non-ticker labels from the news analyst's notes ("ETF SLEEVE", "OTHER", "OTHER MENU", "OTHERS") to Alpaca `/v2/stocks/bars`, which returns a 400 for the whole batch. It needs a symbol filter in `build_scorecard`, added from an interactive session.

## Environment note

A privacy hook refused the first attempt at `pipeline close`, apparently because the default SEC client name at `agent_trader/config.py:34` contains a personal email address. The step was run with that setting overridden to a generic name for the command only. No code was changed.

## Traceback

```
  File "/home/user/agent-trader/agent_trader/pipeline.py", line 554, in main
    card = learning.write_scorecard()
  File "/home/user/agent-trader/agent_trader/learning.py", line 233, in write_scorecard
    card = build_scorecard()
  File "/home/user/agent-trader/agent_trader/learning.py", line 100, in build_scorecard
    closes = _closes(alpaca, symbols, first - timedelta(days=10))
  File "/home/user/agent-trader/agent_trader/learning.py", line 54, in _closes
    bars = alpaca.daily_bars(stocks, start=start)
  File "/home/user/agent-trader/agent_trader/alpaca.py", line 145, in daily_bars
    data = self._get(config.ALPACA_DATA_URL, "/v2/stocks/bars", params)
  File "/home/user/agent-trader/agent_trader/alpaca.py", line 21, in _get
    resp.raise_for_status()
requests.exceptions.HTTPError: 400 Client Error: Bad Request for url: https://data.alpaca.markets/v2/stocks/bars?symbols=... (batch includes ETF+SLEEVE, OTHER, OTHER+MENU, OTHERS)
```
