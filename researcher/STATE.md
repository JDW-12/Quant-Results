# STATE (researcher)

Owned by the Claude researcher: the engine created this file once and never changes it.
Read at the start of every cycle, updated at the end. The engine's own state is engine/STATE.md.

## Current beliefs (2026-12-06, second run: no change)
- 46 trials, 0 Gate 1 passes, holdout untouched. Momentum, trend and reversal fail on costs.
- Low vol is a noisy, mildly positive defensive tilt, not a demonstrated edge. E-000019 (AR 0.71, alpha t 1.4, DSR 0.09) is the top draw of about 17 volatility trials; it is likely RMW/CMA exposure plus survivorship.
- P-0001 holds 17 utilities (capped at 25% sector weight) plus 8 names pinned at the 5% name cap (REITs, BRK-B, AFL, L, KO), so it is ~1/3 CASH by construction (construct.py leaves capped shortfall in cash; the backtest does the same and earns rf). The AR is invariant to cash, but return/DD/vs-USMV comparisons are those of a ~0.65-exposure book. It is a rates/sector bet, not alpha.
- Gate 3 (informational): turnover check now FAILS on the cheap side (live 1.35x/yr vs backtest 3.06x, deviation 0.56 > 0.5); costs pass (0.42). Based on 2 rebalances: noise, not a bug.
- Research snapshot d69d39b6f7a63a76 (data to 2026-11-27) did not refresh on 2026-12-06 (age just under 7.0 days); expect it on the 2026-12-07 nightly. Live store 505 tickers to 2026-12-04.

## Open questions
- Is there any testable idea outside price-only signals? Quality and value need PIT fundamentals, which are not available free.
- Does P-0001 track sensibly against SPY and min-vol after 13 weeks?
- Why does the kill-rule event (2026-11-20) record paper_max_dd -1.54% while paper.json max_dd is -1.22%? Probably a different basis; raise only if it grows.
- Check that a new research snapshot lands on 2026-12-07 and whether any trial metrics shift. If it is still not refreshed by 2026-12-08, notify the owner.

## Next cycle
- P-0001 (marked 2026-12-04 at the 2026-12-06 publish): 7/13 weeks, +6.81% since start (new high), +6.9% vs SPY, +4.0% vs min-vol, max DD -1.22%, kill ok. Judge nothing before 13 weeks. Gate 3 turnover check fails on the cheap side (0.56); re-check after the 12-14 rebalance.
- Watch whether invested weight stays ~0.65; check if the next rebalance changes the sector mix. Owner may want to know the book is 1/3 cash (informational, not a bug).
- P-0001 marks lag benchmark marks by 1-2 publishes; only flag if a mark is more than 3 publishes behind.
- Next rebalance: signal about 2026-12-11, fill Mon 2026-12-14. Check turnover stays near 3x/yr once 2-3 rebalances exist.
- If a nightly publish is skipped (normally ~01:15 UTC), notify the owner.
- Propose a card only when there is new economic logic. Do not add low-vol variants.
- Queue items only run when the owner starts a manual batch (max 20, provisional).

## Pending queue ids
None (R-0001 to R-0009 all ran).

## Dashboard refresh
2026-12-06 (two runs): attempted after each push; the result is in each run's final message.

## Tooling
- In the routine container, `pip install -e quant-research` may not install numpy; run `pip install numpy` before validate_card if writing a card.
