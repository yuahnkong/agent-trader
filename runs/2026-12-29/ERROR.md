# Post-close 2026-12-29: learn step crashed

Failing command: `python -m agent_trader.pipeline learn`

`pipeline close` completed (runs/2026-12-29/close.json, state/performance.json, state/shadow.json). Agents $618.31 (+3.05% since start), shadow $603.20 (+0.53%), SPY $576.35 (-3.94%). Day P&L +$0.47. Drawdown 2.81%. Not paused, no kill-switch action. Since v6 (2026-11-10): agents -0.68%, shadow -3.92%, SPY -1.82%. Agents 80% invested vs. shadow 99%.

Fills today: bought LNG $28 (0.0887 sh) at 315.39. The shadow rebalanced to the new menu: bought VRSN and small amounts of RRC, WDFC, TTEK, IEF, BTC and ETH; trimmed DPZ, CALX, VOO, VTI, QQQ and UGI.

SPY closed above its 200-day average by a thinner margin: 736.27 vs 733.66 (+0.36%, was +0.73%), computed separately from Alpaca daily bars after the close.

No stop TRIPPED today. NEAR: IEF 90.51 vs 89 (+1.7%), FTDR 87.47 vs 85.55 (+2.2%), BND 70.66 vs 68.75 (+2.8%).

Other price clauses, same bars, none met:

- TTEK: XLI 21-day +2.49% vs SPY +1.42%. The gap is about 1.1 points.
- IEF/BND: needs a negative SPY 5-day return; SPY is +0.65%. IEF's own 5-day return is already negative (-0.23%), so only SPY's sign keeps this clause unmet.
- VNQ: TLT is 2.34% below its 200-day (the clause needs more than 4%); VNQ is 4.13% above its own 200-day.
- LNG: XLE is 5.73% above its 200-day.

The news, 8-K and screen clauses were not reviewed, because the reviews did not run. INCY's TRuE-HS result and TTC's fiscal 2027 guidance are still unverified. The LNG stop ($283) is to be restated from the $315.39 fill at the next run.

Per the postclose skill the run stopped here, so there are no reviews, no reviewer reflection, no close report and no scorecard update. The scorecard, lessons and news memory were last updated 2026-11-25.

Same failure as the previous trading-day post-closes (see the earlier ERROR.md files). `learning.build_scorecard` passes non-ticker labels from the news analyst's notes ("ETF SLEEVE", "OTHER", "OTHER MENU", "OTHERS") to Alpaca `/v2/stocks/bars`, which returns a 400 for the whole batch. It needs a symbol filter in `build_scorecard`, added from an interactive session.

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
