# Post-close 2026-12-07: stopped at step 2b (learn)

`pipeline close` succeeded (runs/2026-12-07/close.json, state/performance.json).
Agents $619.60 (+3.27% since start), shadow $609.58 (+1.60%), SPY $564.51 (-5.92%). Day P&L -$2.29, drawdown 2.61%.
Since v6 (2026-11-10): agents -0.47%, shadow -2.90%, SPY -3.84%.
Fills: MTCH sell 0.440 @ $42.52, TPR sell 0.112 @ $129.55 (both approved risk-off sales from this morning's decision).
14 positions, all stops ok (closest: WMT 5.2% above stop, UGI 7.4%, CVS 7.7%), no stop alerts, no broken theses,
kill switch not triggered (not paused). No shadow trades.

`pipeline learn` crashed again with HTTP 400 from Alpaca `/v2/stocks/bars` — the same bug logged on
2026-11-30, 12-01, 12-02 and 12-04: pseudo-symbols from news-analyst `event_risk` entries (`ETF SLEEVE`,
`OTHER`, `OTHER MENU`, `OTHERS`) reach the bars request. Needs a code fix (filter non-ticker symbols in
learning.py) from an interactive session; scheduled runs don't change code.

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
requests.exceptions.HTTPError: 400 Client Error: Bad Request for url: https://data.alpaca.markets/v2/stocks/bars?symbols=AAPL%2CADBE%2CADSK%2CAYI%2CBBY%2CBDC%2CBJRI%2CBLBD%2CBND%2CCALX%2CCARG%2CCART%2CCLX%2CCVS%2CDBX%2CDECK%2CDORM%2CDPZ%2CEME%2CETF+SLEEVE%2CEXEL%2CEXLS%2CFAST%2CFTDR%2CGLD%2CGPOR%2CGRDN%2CGRMN%2CHWM%2CIDXX%2CIEF%2CINCY%2CKR%2CLNG%2CLOGI%2CLRN%2CMCO%2CMLI%2CMSCI%2CMSM%2CMTCH%2CNYT%2CONC%2COTHER%2COTHER+MENU%2COTHERS%2CQQQ%2CRL%2CRRC%2CSAM%2CSBH%2CSMG%2CSPY%2CTLT%2CTPR%2CTTEK%2CUGI%2CULS%2CUNFI%2CVNQ%2CVOO%2CVRSN%2CVTI%2CVWO%2CVXUS%2CWDFC%2CWINA%2CWLY%2CWMT&timeframe=1Day&start=2026-10-10&adjustment=all&feed=sip&limit=10000
```
