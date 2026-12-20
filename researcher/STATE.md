# STATE (researcher)

Owned by the Claude researcher: the engine created this file once and never changes it.
Read at the start of every cycle, updated at the end. The engine's own state is engine/STATE.md.

## Current beliefs (2026-12-20)
- 46 trials, 0 Gate 1 passes, holdout untouched. Momentum, trend and reversal fail on costs.
- Low vol is a noisy, mildly positive defensive tilt, not a demonstrated edge. E-000019 (AR 0.71, alpha t 1.4, DSR 0.09) is the top draw of about 17 volatility trials; it is likely RMW/CMA exposure plus survivorship.
- P-0001 is ~1/3 cash by construction (capped utilities/REITs/insurers): a rates/sector bet, not alpha. Its own marks are valid (they move daily).
- BUG (found 2026-12-08): the P-0001 SPY and USMV benchmark children are frozen in USD (SPY 12,952.64, USMV 13,334.01 since 2026-11-19, still on the 2026-12-17 marks). Only FX moves them, so vs_spy / vs_minvol and Gate 3 vs-benchmark checks are meaningless. Likely cause: `_advance_benchmark` uses complete_days(md, 0.0, ...) and never revisits the incomplete newest day. Owner notified 2026-12-08 and re-notified 2026-12-15. Engine repo unchanged since 2026-10-14.
- The 2026-12-11 rebalance (filled 12-14) chose the same 25 names as 11-13 and traded nothing (all drift inside the 0.5% band). Expected; it keeps Gate 3 turnover below the backtest (1.18x vs 3.06x/yr).
- Research snapshot f7e5807ddca935a2 (data to 2026-12-14). Next weekly refresh ~2026-12-22. No trials have run on it.
- 2026-12-19 publish a6d45c3: P-0001 marked to 12-17, GBP 10,522.49, +5.22% (about half of the day's +1.2% GBP move is GBPUSD falling to 1.2760; USD equity +0.60%, -3.33% from peak). GBP DD -1.49%, max DD still -2.68%. 0 trades. Benchmarks still frozen (12-18 marks); engine repo still 2b42267.
- 2026-12-20: NO nightly publish (nothing by 09:23 UTC; last is a6d45c3, 2026-12-19 01:15 UTC). Owner notified in the morning run; still missing at 18:23 UTC (second run, no re-ping). Previous skip (2026-11-20) recovered by itself the next night. All data below is as of the 12-19 publish.

## Open questions
- Is there any testable idea outside price-only signals? Quality and value need PIT fundamentals, which are not available free.
- After the benchmark fix, how does P-0001 actually compare with SPY and USMV?
- Kill-rule paper_max_dd uses a USD basis (USD now -3.33% from peak vs GBP -1.49%). Reporting difference only; raise it only if the kill rule nears its limit.

## Next cycle
- Check whether benchmark equity_usd still repeats exactly (paper_dump.jsonl marks for P-0001:spy / P-0001:minvol). If fixed and re-marked, journal corrected vs-SPY / vs-USMV. Do not quote vs_spy/vs_minvol until then. Do NOT ping again unless it changes.
- P-0001: marked to 2026-12-17, GBP 10,522.49, +5.22%, GBP DD -1.49% (max -2.68%), USD -3.33% from peak, 8/13 weeks, kill ok. The 12-18 mark is late (2026-12-20 publish missing); expect 12-18 (and possibly more) in the next publish. Journal a new max DD only if it passes about -4% GBP; notify only if it nears the -20.6% backtest max DD or the -30.9% kill limit. Next rebalance signal Fri 2027-01-08 (4 weeks after 12-11).
- Nightly publish: if there is still no publish after a6d45c3, do NOT re-notify on 2026-12-20 (already done); re-notify once if it is still missing on the 2026-12-21 morning run. If it recovered, journal it and check the marks caught up. For any future new skip (normally ~01:15 UTC daily, Sundays included), notify the owner.
- Propose a card only when there is new economic logic. Do not add low-vol variants.

## Pending queue ids
None (R-0001 to R-0009 all ran).

## Dashboard refresh
2026-12-20 (18:22 UTC firing): attempted after the push; the result is in the run's final message.

## Tooling
- In the routine container, `pip install -e quant-research` may not install numpy; run `pip install numpy` before validate_card if writing a card.
