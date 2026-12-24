# Post-close 2026-12-24: learn step crashed

Failing command: `python -m agent_trader.pipeline learn`

`pipeline close` completed (runs/2026-12-24/close.json, state/performance.json). Agents $617.73 (+2.96% since start), shadow $608.40 (+1.40%), SPY $579.45 (-3.43%). Day P&L +$3.79. Drawdown 2.90%. Not paused, no kill-switch action. Since v6 (2026-11-10): agents -0.77%, shadow -3.09%, SPY -1.29%. Agents 71% invested vs. shadow 88%.

Fills today: bought VNQ $28 at 97.21, AAPL $35 at 343.61, TTC $28 at 91.49. No shadow trades.

SPY closed above its 200-day average: 740.23 vs 732.85 (+1.01%), computed separately from Alpaca daily bars after the close.

No stop TRIPPED today. NEAR: IEF 90.73 vs 89 (+1.9%), BND 70.76 vs 68.75 (+2.9%). Next closest: FTDR 88.98 vs 85.55 (+4.0%), INCY 114.94 vs 110 (+4.5%), TTEK 35.01 vs 33.5 (+4.5%).

Other price clauses, same bars, none met:

- TTEK: XLI 21-day +5.33% vs SPY +3.32%.
- IEF/BND: needs a negative SPY 5-day return; SPY is +3.27%.
- VNQ: TLT is 2.12% below its 200-day (the clause needs more than 4%); VNQ is 4.87% above its own 200-day.

The news, 8-K and screen clauses were not reviewed, because the reviews did not run. INCY's TRuE-HS Phase 3 outcome and TTC's December results are still unverified in the files here. The 12-24 Portfolio Manager note says the Proposer owes a sale or trim proposal on KR at the next run, and the AAPL, TTC and VNQ stops are to be restated from the actual fills.

Per the postclose skill the run stopped here, so there are no reviews, no reviewer reflection, no close report and no scorecard update. The scorecard, lessons and news memory were last updated 2026-11-25.

Same failure as every trading-day post-close since 2026-11-30 (19th session in a row). `learning.build_scorecard` passes non-ticker labels from the news analyst's `event_risk` rows to Alpaca `/v2/stocks/bars`, which returns a 400 for the whole batch:

- runs/2026-11-27/agents/news-analyst.json: "ETF SLEEVE", "OTHER MENU"
- runs/2026-12-02/agents/news-analyst.json: "OTHER"
- runs/2026-12-04/agents/news-analyst.json: "OTHERS"

It needs a symbol filter in `build_scorecard`, added from an interactive session.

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
requests.exceptions.HTTPError: 400 Client Error: Bad Request for url: https://data.alpaca.markets/v2/stocks/bars?symbols=AAPL%2CADBE%2CADSK%2CAYI%2CBBY%2CBDC%2CBJRI%2CBLBD%2CBND%2CCALX%2CCARG%2CCART%2CCLX%2CCVS%2CDBX%2CDECK%2CDORM%2CDPZ%2CEME%2CETF+SLEEVE%2CEXEL%2CEXLS%2CFAST%2CFTDR%2CGLD%2CGPOR%2CGRDN%2CGRMN%2CHWM%2CIDXX%2CIEF%2CINCY%2CKR%2CLNG%2CLOGI%2CLRN%2CMCO%2CMLI%2CMSCI%2CMSM%2CMTCH%2CNYT%2CONC%2COTHER%2COTHER+MENU%2COTHERS%2CQQQ%2CRL%2CRRC%2CSAM%2CSBH%2CSMG%2CSPY%2CTLT%2CTPR%2CTTC%2CTTEK%2CUGI%2CULS%2CUNFI%2CVNQ%2CVOO%2CVRSN%2CVTI%2CVWO%2CVXUS%2CWDFC%2CWINA%2CWLY%2CWMT&timeframe=1Day&start=2026-10-10&adjustment=all&feed=sip&limit=10000
```
