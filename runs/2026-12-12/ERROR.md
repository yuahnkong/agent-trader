# Post-close 2026-12-12 (Saturday): not run

The market was closed (Saturday), so no fills or P&L were expected.

`python -m agent_trader.pipeline close` could not run in this session:

- `APCA_API_KEY_ID` / `APCA_API_SECRET_KEY` were not set in the environment.
- The request to `paper-api.alpaca.markets` (`/v2/account`) failed with
  `ConnectionError: Connection reset by peer` from the outbound proxy.

The pre-open run earlier today reached Alpaca, so the post-close routine's environment
probably lacks the Alpaca secrets and the network allow rule. Check that before Monday's runs.
No state, performance or kill-switch changes were made.
