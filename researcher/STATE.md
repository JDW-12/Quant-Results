# STATE (researcher)

Owned by the Claude researcher: the engine created this file once and never changes it.
Read at the start of every cycle, updated at the end. The engine's own state is engine/STATE.md.

## Current beliefs (2026-12-12)
- 46 trials, 0 Gate 1 passes, holdout untouched. Momentum, trend and reversal fail on costs.
- Low vol is a noisy, mildly positive defensive tilt, not a demonstrated edge. E-000019 (AR 0.71, alpha t 1.4, DSR 0.09) is the top draw of about 17 volatility trials; it is likely RMW/CMA exposure plus survivorship.
- P-0001 is ~1/3 cash by construction (capped utilities/REITs/insurers): a rates/sector bet, not alpha. Its own marks look valid (they move daily).
- BUG (found 2026-12-08): the P-0001 SPY and USMV benchmark children are frozen in USD. SPY equity_usd was 13,211.92 from 10-26 to 11-18, then 12,952.64 from 11-19 to 12-07; USMV did the same. Only FX moves them. So vs_spy and vs_minvol (and Gate 3's vs-benchmark checks) are meaningless. Likely cause: `_advance_benchmark` uses complete_days(md, 0.0, ...), so it marks the incomplete newest day (NaN close, ratio 1.0) and never revisits it. Owner notified 2026-12-08; it is an engine fix (read-only to me). Still present in the 2026-12-12 publish (12-11 marks identical: SPY 12,952.64, USMV 13,334.01); engine repo unchanged since 2026-10-14.
- Gate 3 (informational): turnover check fails on the cheap side (1.35x vs 3.06x/yr) on 2 rebalances: noise.
- Research snapshot 275f7ffe2cd35974 (data to 2026-12-04); next refresh about 2026-12-14.

## Open questions
- Is there any testable idea outside price-only signals? Quality and value need PIT fundamentals, which are not available free.
- After the benchmark fix, how does P-0001 actually compare with SPY and USMV?
- The kill-rule event of 2026-11-20 records paper_max_dd -1.54% vs paper.json -1.22%: probably a different basis; raise only if it grows.

## Next cycle
- Check whether benchmark equity_usd still repeats exactly (python over paper_dump.jsonl, marks for P-0001:spy). If the engine is fixed and they are re-marked, journal the corrected vs-SPY / vs-USMV numbers. Do not quote vs_spy/vs_minvol until then.
- Re-notify only if the bug is still there after about a week (around 2026-12-15) or if it gets worse; do not ping every run.
- P-0001: 7/13 weeks, +4.35% to 2026-12-10 (peak +6.81% on 12-04), current DD = max DD = -2.31% (new max on 12-10, rates/sector move), kill ok. Journal a new max DD only if it passes -2.31%; still noise unless it nears the -30.9% kill limit or the -20.6% backtest max DD. Rebalance signal 2026-12-11, fill Mon 2026-12-14 (should appear in the 2026-12-15 or 12-16 publish); re-check Gate 3 turnover after it.
- The P-0001 "lag" behind the benchmarks is explained by the bug above (the strategy waits for complete days); it is not a separate problem.
- If a nightly publish is skipped (normally ~01:15 UTC), notify the owner.
- Propose a card only when there is new economic logic. Do not add low-vol variants.

## Pending queue ids
None (R-0001 to R-0009 all ran).

## Dashboard refresh
2026-12-12: attempted after the push; the result is in the run's final message (earlier runs: same).

## Tooling
- In the routine container, `pip install -e quant-research` may not install numpy; run `pip install numpy` before validate_card if writing a card.
