# Post-close 2026-12-28: learn step crashed

Failing command: `python -m agent_trader.pipeline learn`

`pipeline close` completed (runs/2026-12-28/close.json, state/performance.json). Agents $617.88 (+2.98% since start), shadow $604.21 (+0.70%), SPY $578.16 (-3.64%). Day P&L -$0.44. Drawdown 2.88%. Not paused, no kill-switch action. Since v6 (2026-11-10): agents -0.75%, shadow -3.76%, SPY -1.51%. Agents 75% invested vs. shadow 88%.

Fills today: sold all KR (0.5216 sh) at 69.25, bought VOO $62 at 677.30. No shadow trades.

SPY closed above its 200-day average: 738.58 vs 733.25 (+0.73%), computed separately from Alpaca daily bars after the close.

No stop TRIPPED today. NEAR: IEF 90.72 vs 89 (+1.9%), FTDR 87.74 vs 85.55 (+2.6%, new to the list), BND 70.73 vs 68.75 (+2.9%). Next closest: INCY 114.06 vs 110 (+3.7%), TTEK 35.04 vs 33.5 (+4.6%).

Other price clauses, same bars, none met:

- TTEK: XLI 21-day +4.46% vs SPY +3.39%.
- IEF/BND: needs a negative SPY 5-day return; SPY is +1.54%. IEF's own 5-day return is already negative (-0.25%), so only SPY's sign keeps this clause unmet.
- VNQ: TLT is 2.09% below its 200-day (the clause needs more than 4%); VNQ is 4.86% above its own 200-day.

The news, 8-K and screen clauses were not reviewed, because the reviews did not run. INCY's thesis asks for closes from before the 12-21 TRuE-HS readout: 12-18 117.35, 12-21 116.26, 12-22 114.06, 12-28 114.06 (-2.8% from 12-18). The trial result itself is still unverified here. The VOO stop ($640) is to be restated from the $677.30 fill at the next run.

Per the postclose skill the run stopped here, so there are no reviews, no reviewer reflection, no close report and no scorecard update. The scorecard, lessons and news memory were last updated 2026-11-25.

Same failure as the previous trading-day post-closes (see the earlier ERROR.md files). `learning.build_scorecard` passes non-ticker labels from the news analyst's notes to Alpaca `/v2/stocks/bars`, which returns a 400 for the whole batch:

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
