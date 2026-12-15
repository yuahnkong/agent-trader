# Post-close 2026-12-03: stopped at step 2b (learn)

`pipeline close` succeeded (runs/2026-12-03/close.json, state/performance.json).
Agents $617.21 (+2.87% since start), shadow $614.64 (+2.44%), SPY $578.63 (-3.56%). Day P&L +$0.31, drawdown 2.98%.
Since v6 (2026-11-10): agents -0.86%, shadow -2.10%, SPY -1.43%. Agents 60.6% invested.
Fills: MTCH buy 0.440 @ $40.88, FTDR buy 0.210 @ $95.06.
14 positions, all stops ok, no stop alerts, no broken theses, kill switch not triggered (not paused). No shadow trades.

`pipeline learn` crashed for the fourth straight day (2026-11-30, 12-01, 12-02, 12-03) with HTTP 400 from
Alpaca `/v2/stocks/bars`. The cause is unchanged: pseudo-symbols from news-analyst `event_risk` entries
(`ETF SLEEVE`, `OTHER`, `OTHER MENU`) reach the bars request in learning.py `_closes`. Needs a code fix
(filter non-ticker symbols), which the owner makes in an interactive session.

Environment note: `python` is 3.11 and needed `python -m pip install -r requirements.txt`; pip on PATH installs into 3.13.

Not run as a result: scorecard update, news memory save, analyst/PM reviews, reviewer lessons, close report.

## Failing command
`python -m agent_trader.pipeline learn`

## Traceback
```
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/user/agent-trader/agent_trader/pipeline.py", line 573, in <module>
    sys.exit(main())
             ^^^^^^
  File "/home/user/agent-trader/agent_trader/pipeline.py", line 554, in main
    card = learning.write_scorecard()
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/user/agent-trader/agent_trader/learning.py", line 233, in write_scorecard
    card = build_scorecard()
           ^^^^^^^^^^^^^^^^^
  File "/home/user/agent-trader/agent_trader/learning.py", line 100, in build_scorecard
    closes = _closes(alpaca, symbols, first - timedelta(days=10))
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/user/agent-trader/agent_trader/learning.py", line 54, in _closes
    bars = alpaca.daily_bars(stocks, start=start)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/user/agent-trader/agent_trader/alpaca.py", line 145, in daily_bars
    data = self._get(config.ALPACA_DATA_URL, "/v2/stocks/bars", params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/user/agent-trader/agent_trader/alpaca.py", line 21, in _get
    resp.raise_for_status()
  File "/usr/local/lib/python3.11/dist-packages/requests/models.py", line 1167, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 400 Client Error: Bad Request for url: https://data.alpaca.markets/v2/stocks/bars?symbols=AAPL%2CADBE%2CADSK%2CAYI%2CBBY%2CBDC%2CBJRI%2CBLBD%2CBND%2CC...&timeframe=1Day&start=2026-10-10&adjustment=all&feed=sip&limit=10000
```
