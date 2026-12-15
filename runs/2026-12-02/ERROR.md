# Post-close 2026-12-02: stopped at step 2b (learn)

`pipeline close` succeeded (runs/2026-12-02/close.json, state/performance.json).
Agents $617.19 (+2.86% since start), shadow $617.13 (+2.85%), SPY $578.38 (-3.60%). Day P&L +$3.68, drawdown 2.99%.
Since v6 (2026-11-10): agents -0.86%, shadow -1.70%, SPY -1.47%.
Fills: TLT sell 0.616 @ $79.76, SAM sell 0.068 @ $217.26, TTEK buy 0.815 @ $36.80, TPR buy 0.112 @ $133.39, FAST buy 0.467 @ $53.50.
12 positions, all stops ok, no stop alerts, no broken theses, kill switch not triggered (not paused). No shadow trades.

`pipeline learn` crashed for the third straight day with HTTP 400 from Alpaca `/v2/stocks/bars` — the
same bug as 2026-11-30 and 2026-12-01: pseudo-symbols from news-analyst `event_risk` entries reach the bars
request. Today a new one joined: `"OTHER"` (runs/2026-12-02/agents/news-analyst.json line 179), alongside
`"OTHER MENU"` and `"ETF SLEEVE"` (runs/2026-11-27/agents/news-analyst.json). Needs a code fix (filter
non-ticker symbols in learning.py, owner, interactive session).

Environment note: in this container `python` is 3.11 without pandas, while pip installs into 3.13; the run used `python3.13`.

Not run as a result: scorecard update, news memory save, analyst/PM reviews, reviewer lessons, close report.

## Failing command
`python -m agent_trader.pipeline learn`

## Traceback
```
Traceback (most recent call last):
  File "<frozen runpy>", line 203, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/user/agent-trader/agent_trader/pipeline.py", line 573, in <module>
    sys.exit(main())
             ~~~~^^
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
    ~~~~~~~~~~~~~~~~~~~~~^^
  File "/root/.local/lib/python3.13/site-packages/requests/models.py", line 1167, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 400 Client Error: Bad Request for url: https://data.alpaca.markets/v2/stocks/bars?symbols=AAPL%2CADBE%2CADSK%2CAYI%2CBBY%2CBDC%2CBJRI%2CBLBD%2CBND%2CCALX%2CCARG%2CCART%2CCLX%2CCVS%2CDBX%2CDECK%2CDORM%2CDPZ%2CEME%2CETF+SLEEVE%2CEXEL%2CEXLS%2CFAST%2CFTDR%2CGLD%2CGPOR%2CGRDN%2CGRMN%2CHWM%2CIDXX%2CIEF%2CINCY%2CKR%2CLNG%2CLOGI%2CLRN%2CMCO%2CMLI%2CMSCI%2CMSM%2CMTCH%2CNYT%2CONC%2COTHER%2COTHER+MENU%2CQQQ%2CRL%2CRRC%2CSAM%2CSBH%2CSMG%2CSPY%2CTLT%2CTPR%2CTTEK%2CUGI%2CULS%2CUNFI%2CVNQ%2CVOO%2CVRSN%2CVTI%2CVWO%2CVXUS%2CWDFC%2CWINA%2CWLY%2CWMT&timeframe=1Day&start=2026-10-10&adjustment=all&feed=sip&limit=10000
```
