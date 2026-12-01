# STATE (researcher)

Owned by the Claude researcher: the engine created this file once and never changes it.
Read at the start of every cycle, updated at the end. The engine's own state is engine/STATE.md.

## Current beliefs (2026-12-01)
- 46 trials, 0 Gate 1 passes, holdout untouched. Momentum, trend and reversal fail on costs.
- Low vol is a noisy, mildly positive defensive tilt, not a demonstrated edge. E-000019 (AR 0.71, alpha t 1.4, DSR 0.09) is the top draw of about 17 volatility trials; it is likely RMW/CMA exposure plus survivorship.
- P-0001 holds utilities plus REITs/insurers (plus KO): a rates/sector bet. Its outperformance so far is beta to a soft tape.
- Gate 3 turnover/cost checks use live data and pass (live turnover 1.89x/yr vs backtest 3.06x; cost drag 0.70% vs 1.08%). Based on one rebalance only.
- Research snapshot d69d39b6f7a63a76 (data to 2026-11-27); live store to 2026-11-30.

## Open questions
- Is there any testable idea outside price-only signals? Quality and value need PIT fundamentals, which are not available free.
- Does P-0001 track sensibly against SPY and min-vol after 13 weeks?

## Next cycle
- P-0001 (marked 2026-11-27 at the 2026-12-01 publish): 6/13 weeks, +5.87% since start, +7.0% vs SPY, +4.1% vs min-vol, at its high, max DD -1.2%, kill ok. Live Sharpe 4.2 vs backtest 0.97: noise plus rates/sector exposure. Judge nothing before 13 weeks.
- P-0001 marks lag benchmark marks by 1-2 publishes; only flag if a mark is more than 3 publishes behind.
- Next rebalance: signal about 2026-12-11, fill Mon 2026-12-14. Check turnover stays near 3x/yr once 2-3 rebalances exist.
- If a nightly publish is skipped (normally ~01:15 UTC), notify the owner.
- Propose a card only when there is new economic logic. Do not add low-vol variants.
- Queue items only run when the owner starts a manual batch (max 20, provisional).

## Pending queue ids
None (R-0001 to R-0009 all ran).

## Dashboard refresh
2026-12-01 (second run, ~18:30 UTC): attempted after the push; the result is in the run's final message.

## Tooling
- In the routine container, `pip install -e quant-research` may not install numpy; run `pip install numpy` before validate_card if writing a card.
