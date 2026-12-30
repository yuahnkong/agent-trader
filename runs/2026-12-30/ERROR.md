# Post-close 2026-12-30: learn step crashed

Failing command: `python -m agent_trader.pipeline learn`

`pipeline close` completed (runs/2026-12-30/close.json, state/performance.json). Agents $615.22 (+2.54% since start), shadow $599.53 (-0.08%), SPY $571.14 (-4.81%). Day P&L -$3.11. Drawdown 3.29%. Not paused, no kill-switch action. Since v6 (2026-11-10): agents -1.18%, shadow -4.50%, SPY -2.71%. Agents 83% invested vs. shadow 99%.

Fills today: bought MTCH $17 (0.4003 sh) at 42.44. No shadow trades.

**SPY closed below its 200-day average: 729.61 vs 733.99 (-0.60%, was +0.36%).** Computed separately from Alpaca daily bars after the close. If the pre-open run confirms it, the regime filter is off for the next run.

No stop TRIPPED today. NEAR: FTDR 86.97 vs 85.55 (+1.7%), IEF 90.54 vs 89 (+1.7%), BND 70.65 vs 68.75 (+2.8%), INCY 113.21 vs 110 (+2.9%).

Other price clauses, same bars, none met:

- IEF/BND: needs a negative SPY 5-day return; SPY is +0.12% (was +0.65%). IEF's own 5-day return is negative (-0.24%), so only SPY's sign keeps this clause unmet.
- TTEK: XLI 21-day +0.90% vs SPY -0.13%.
- VNQ: TLT is 2.66% below its 200-day (the clause needs more than 4%); VNQ is 2.66% above its own 200-day.
- LNG: XLE is 4.94% above its 200-day.
- MTCH: XLC is 3.51% above its 200-day.

The news, 8-K and screen clauses were not reviewed, because the reviews did not run. INCY's TRuE-HS result is still unverified. The MTCH stop ($38.90) is to be restated from the $42.44 fill at the next run.

Per the postclose skill the run stopped here, so there are no reviews, no reviewer reflection, no close report and no scorecard update. The scorecard, lessons and news memory were last updated 2026-11-25.

Same failure as 2026-12-29 and earlier (see those ERROR.md files). `learning.build_scorecard` passes non-ticker labels from the news analyst's notes ("ETF SLEEVE", "OTHER", "OTHER MENU", "OTHERS") to Alpaca `/v2/stocks/bars`, which returns a 400 for the whole batch. It needs a symbol filter in `build_scorecard`, added from an interactive session.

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
  File "/usr/local/lib/python3.13/site-packages/requests/models.py", line 1167, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 400 Client Error: Bad Request for url: https://data.alpaca.markets/v2/stocks/bars?symbols=AAPL%2CADBE%2CADSK%2CAYI%2CBBY%2CBDC%2CBJRI%2CBLBD%2CBND%2CCALX%2CCARG%2CCART%2CCLX%2CCVS%2CDBX%2CDECK%2CDORM%2CDPZ%2CEME%2CETF+SLEEVE%2CEXEL%2CEXLS%2CFAST%2CFTDR%2CGLD%2CGPOR%2CGRDN%2CGRMN%2CHWM%2CIDXX%2CIEF%2CINCY%2CKR%2CLNG%2CLOGI%2CLRN%2CMCO%2CMLI%2CMSCI%2CMSM%2CMTCH%2CNYT%2CONC%2COTHER%2COTHER+MENU%2COTHERS%2CQQQ%2CRL%2CRRC%2CSAM%2CSBH%2CSMG%2CSPY%2CTLT%2CTPR%2CTTC%2CTTEK%2CUGI%2CULS%2CUNFI%2CVNQ%2CVOO%2CVRSN%2CVTI%2CVWO%2CVXUS%2CWDFC%2CWINA%2CWLY%2CWMT&timeframe=1Day&start=2026-10-10&adjustment=all&feed=sip&limit=10000
```
