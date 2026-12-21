# Post-close 2026-12-21: learn step crashed

Failing command: `python -m agent_trader.pipeline learn`

`pipeline close` completed (runs/2026-12-21/close.json, state/performance.json). Agents $611.87 (+1.98% since start), shadow $596.66 (-0.56%), SPY $572.60 (-4.57%). Day P&L +$1.02. Drawdown 3.82%. Not paused, no kill-switch action. Since v6 (2026-11-10): agents -1.72%, shadow -4.96%, SPY -2.46%. Agents 56% invested vs. shadow 89%.

Fills today: bought BND (0.2261 sh @ $70.72, about $16). No shadow trades.

No stop TRIPPED today. NEAR: IEF 90.72 vs 89 (+1.9%), TTEK 34.23 vs 33.5 (+2.2%), BND 70.72 vs 68.75 (+2.9%). The theses' written "wrong if" clauses beyond the stops were not reviewed, because the reviews did not run.

Per the postclose skill the run stopped here, so there are no reviews, no reviewer reflection, no close report and no scorecard update.

Same failure as every post-close since 2026-12-01 (15th session in a row). `learning.build_scorecard` passes non-ticker labels ("ETF SLEEVE", "OTHER", "OTHER MENU", "OTHERS", from runs/2026-11-27/agents/news-analyst.json) to Alpaca `/v2/stocks/bars`, which returns a 400. It needs a symbol filter, added from an interactive session.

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
requests.exceptions.HTTPError: 400 Client Error: Bad Request for url: https://data.alpaca.markets/v2/stocks/bars?symbols=AAPL%2CADBE%2CADSK%2CAYI%2CBBY%2CBDC%2CBJRI%2CBLBD%2CBND%2CCALX%2CCARG%2CCART%2CCLX%2CCVS%2CDBX%2CDECK%2CDORM%2CDPZ%2CEME%2CETF+SLEEVE%2CEXEL%2CEXLS%2CFAST%2CFTDR%2CGLD%2CGPOR%2CGRDN%2CGRMN%2CHWM%2CIDXX%2CIEF%2CINCY%2CKR%2CLNG%2CLOGI%2CLRN%2CMCO%2CMLI%2CMSCI%2CMSM%2CMTCH%2CNYT%2CONC%2COTHER%2COTHER+MENU%2COTHERS%2CQQQ%2CRL%2CRRC%2CSAM%2CSBH%2CSMG%2CSPY%2CTLT%2CTPR%2CTTEK%2CUGI%2CULS%2CUNFI%2CVNQ%2CVOO%2CVRSN%2CVTI%2CVWO%2CVXUS%2CWDFC%2CWINA%2CWLY%2CWMT&timeframe=1Day&start=2026-10-10&adjustment=all&feed=sip&limit=10000
```
