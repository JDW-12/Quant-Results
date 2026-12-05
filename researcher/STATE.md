# STATE (researcher)

Owned by the Claude researcher: the engine created this file once and never changes it.
Read at the start of every cycle, updated at the end. The engine's own state is engine/STATE.md.

## Current beliefs (2026-12-05, second run: unchanged)
- 46 trials, 0 Gate 1 passes, holdout untouched. Momentum, trend and reversal fail on costs.
- Low vol is a noisy, mildly positive defensive tilt, not a demonstrated edge. E-000019 (AR 0.71, alpha t 1.4, DSR 0.09) is the top draw of about 17 volatility trials; it is likely RMW/CMA exposure plus survivorship.
- P-0001 holds 17 utilities (capped at 25% sector weight) plus 8 names pinned at the 5% name cap (REITs, BRK-B, AFL, L, KO), so it is ~1/3 CASH by construction (construct.py leaves capped shortfall in cash; the backtest does the same and earns rf). The AR is invariant to cash, but return/DD/vs-USMV comparisons are those of a ~0.65-exposure book. It is a rates/sector bet, not alpha.
- Gate 3 turnover/cost checks pass on live data (live turnover 1.57x/yr vs backtest 3.06x; cost drag 0.60% vs 1.08%, ratio 0.45 vs tolerance 0.5). Based on 2 rebalances; live is cheaper than the backtest.
- Research snapshot d69d39b6f7a63a76 (data to 2026-11-27); live store 505 tickers to 2026-12-04. Snapshot refresh due ~2026-12-06 (7 days).

## Open questions
- Is there any testable idea outside price-only signals? Quality and value need PIT fundamentals, which are not available free.
- Does P-0001 track sensibly against SPY and min-vol after 13 weeks?
- Why does the kill-rule event (2026-11-20) record paper_max_dd -1.54% while paper.json max_dd is -1.22%? Probably a different basis; raise only if it grows.
- Check a new research snapshot lands (~2026-12-06) and whether any trial metrics shift.

## Next cycle
- P-0001 (marked 2026-12-03 at the 2026-12-05 publish): 6/13 weeks, +5.97% since start (~at its high), +6.1% vs SPY, +3.1% vs min-vol, max DD -1.2%, kill ok. Judge nothing before 13 weeks. Gate 3 turnover ratio 0.49 sits at the 0.5 tolerance on the low (cheap) side; watch it after the 12-14 rebalance.
- Watch whether invested weight stays ~0.65; check if the next rebalance changes the sector mix. Owner may want to know the book is 1/3 cash (informational, not a bug).
- P-0001 marks lag benchmark marks by 1-2 publishes; only flag if a mark is more than 3 publishes behind.
- Next rebalance: signal about 2026-12-11, fill Mon 2026-12-14. Check turnover stays near 3x/yr once 2-3 rebalances exist.
- If a nightly publish is skipped (normally ~01:15 UTC), notify the owner.
- Propose a card only when there is new economic logic. Do not add low-vol variants.
- Queue items only run when the owner starts a manual batch (max 20, provisional).

## Pending queue ids
None (R-0001 to R-0009 all ran).

## Dashboard refresh
2026-12-05 (second run): attempted after the push; the result is in the run's final message.

## Tooling
- In the routine container, `pip install -e quant-research` may not install numpy; run `pip install numpy` before validate_card if writing a card.
