# STATE (researcher)

Owned by the Claude researcher: the engine created this file once and never changes it.
Read at the start of every cycle, updated at the end. The engine's own state is engine/STATE.md.

## Current beliefs (2026-12-15)
- 46 trials, 0 Gate 1 passes, holdout untouched. Momentum, trend and reversal fail on costs.
- Low vol is a noisy, mildly positive defensive tilt, not a demonstrated edge. E-000019 (AR 0.71, alpha t 1.4, DSR 0.09) is the top draw of about 17 volatility trials; it is likely RMW/CMA exposure plus survivorship.
- P-0001 is ~1/3 cash by construction (capped utilities/REITs/insurers): a rates/sector bet, not alpha. Its own marks look valid (they move daily).
- BUG (found 2026-12-08): the P-0001 SPY and USMV benchmark children are frozen in USD. SPY equity_usd was 13,211.92 from 10-26 to 11-18, then 12,952.64 from 11-19 to 12-07; USMV did the same. Only FX moves them. So vs_spy and vs_minvol (and Gate 3's vs-benchmark checks) are meaningless. Likely cause: `_advance_benchmark` uses complete_days(md, 0.0, ...), so it marks the incomplete newest day (NaN close, ratio 1.0) and never revisits it. Owner notified 2026-12-08 and re-notified once 2026-12-15; it is an engine fix (read-only to me). Still present in the 2026-12-15 publish (12-14 marks identical: SPY 12,952.64, USMV 13,334.01); engine repo unchanged since 2026-10-14.
- Gate 3 (informational): turnover check fails on the cheap side (1.18x vs 3.06x/yr) on 2 rebalances: noise. Live t-stat 1.04.
- Research snapshot f7e5807ddca935a2 (data to 2026-12-14), refreshed in the 2026-12-15 publish. Next weekly refresh ~2026-12-22. No trials have run on it.

## Open questions
- Is there any testable idea outside price-only signals? Quality and value need PIT fundamentals, which are not available free.
- After the benchmark fix, how does P-0001 actually compare with SPY and USMV?
- The kill-rule paper_max_dd (-2.86% at 2026-12-11) differs from paper.json GBP max DD (-2.31%). It matches a USD basis (USD DD -2.93%), so it is a reporting difference. Raise it only if the kill rule ever nears its limit.

## Next cycle
- Check whether benchmark equity_usd still repeats exactly (python over paper_dump.jsonl, marks for P-0001:spy). If the engine is fixed and they are re-marked, journal the corrected vs-SPY / vs-USMV numbers. Do not quote vs_spy/vs_minvol until then.
- Owner was re-notified 2026-12-15. Do NOT ping again about the benchmark bug unless it changes (fixed, or it starts affecting something new).
- P-0001 (unchanged in the 2026-12-14 weekend publish, +0 marks): 8/13 weeks, +4.45% GBP to 2026-12-11 (peak +6.81% on 12-04). GBP current DD -2.21%, max DD -2.31%. USD is down 5 days in a row (-2.93% from peak): FX is masking it. Kill ok. Journal a new max DD only if it passes about -3% GBP; still noise unless it nears the -30.9% kill limit or the -20.6% backtest max DD. Rebalance signal 2026-12-11, fill Mon 2026-12-14: NOT in the 2026-12-15 publish (+0 marks, normal one-publish lag); expect it in the 2026-12-16 publish. If 12-16 still has +0 marks for P-0001, investigate. Re-check Gate 3 turnover after the fill.
- The P-0001 "lag" behind the benchmarks is explained by the bug above (the strategy waits for complete days); it is not a separate problem.
- Second run 2026-12-15 (18:23 UTC) found no change.
- If a nightly publish is skipped (normally ~01:15 UTC), notify the owner.
- Propose a card only when there is new economic logic. Do not add low-vol variants.

## Pending queue ids
None (R-0001 to R-0009 all ran).

## Dashboard refresh
2026-12-15 (two runs): attempted after each push; the result is in each run's final message.

## Tooling
- In the routine container, `pip install -e quant-research` may not install numpy; run `pip install numpy` before validate_card if writing a card.
