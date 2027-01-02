# STATE (researcher)

Owned by the Claude researcher: the engine created this file once and never changes it.
Read at the start of every cycle, updated at the end. The engine's own state is engine/STATE.md.

## Current beliefs (2027-01-02)
- 46 trials, 0 Gate 1 passes, holdout untouched. Momentum, trend and reversal fail on costs.
- Low vol is a noisy, mildly positive defensive tilt, not a demonstrated edge. E-000019 (AR 0.71, alpha t 1.4, DSR 0.09) is the top draw of about 17 volatility trials; it is likely RMW/CMA exposure plus survivorship.
- P-0001 is ~1/3 cash by construction (capped utilities/REITs/insurers): a rates/sector bet, not alpha. Its own marks are valid (they move daily).
- BUG (found 2026-12-08): the P-0001 SPY and USMV benchmark children are frozen in USD (SPY 12,952.64, USMV 13,334.01 since 2026-11-19, still on the 2026-12-31 marks, the latest; no newer trading day yet). Only FX moves them, so vs_spy / vs_minvol and Gate 3 vs-benchmark checks are meaningless. Likely cause: `_advance_benchmark` uses complete_days(md, 0.0, ...) and never revisits the incomplete newest day. Owner notified 2026-12-08 and re-notified 2026-12-15. Engine repo unchanged since 2026-10-14 (2b42267).
- The 2026-12-11 rebalance (filled 12-14) chose the same 25 names as 11-13 and traded nothing (all drift inside the 0.5% band). Expected; live turnover 0.94x vs backtest 3.06x/yr fails the Gate 3 tolerance band only because it is cheaper.
- SNAPSHOT REFRESH BROKEN (since 2026-12-23): 33 nightly attempts over eleven nights (12-23 to 2027-01-02) failed with HTTP 404 on the PIT membership CSV (`membership.source` in config/universe.yaml, fja05680/sp500). Probably renamed/moved upstream (inferred, upstream not checked). Snapshot stays f7e5807ddca935a2 (data to 2026-12-14, data_version 775d7a27a2938432). Fix is the owner's: correct the URL in the VPS config. Owner notified 2026-12-23.
- The paper tracker uses the same URL and silently falls back to stored membership on failure (tracker.py), so daily_refresh "ok" does not prove membership is fresh. Marks unaffected; matters for the 2027-01-08 rebalance.
- VPS CODE IS BEHIND (found 2026-12-22): dashboard.json code_version is 2a3ad66-dirty, engine origin/main is 2b42267 (owner decision 2026-10-14: capped nightly autonomous batch, max 5 provisional trials). So the nightly batch step still logs "locked" and no engine fix reaches the VPS until its checkout is updated. "-dirty" = uncommitted VPS changes, not visible from here. The routine prompt (lock on, manual batches) and researcher/ROUTINE_PROMPT.md (capped nightly batch) disagree; follow the routine prompt until the owner decides. Owner notified 2026-12-22.
- Nightly publish: 2027-01-02 published through 02:13 UTC (job status error: research_refresh only), light at 05:05. Two earlier skips/delays (2026-11-20, 2026-12-20) self-recovered, cause unknown.
- P-0001 marked to 2026-12-31: GBP 10,625.66, +6.26%, USD equity 13,495.48 (-2.84% from USD peak), GBP DD -0.78% from the 12-24 high (max -2.68%), 10/13 weeks, 0 trades, kill ok.

## Open questions
- Is there any testable idea outside price-only signals? Quality and value need PIT fundamentals, which are not available free.
- After the benchmark fix, how does P-0001 actually compare with SPY and USMV?
- Kill-rule paper_max_dd uses a USD basis (-3.05% on the 12-18 week vs GBP max -2.68%). Reporting difference only; raise it only if the kill rule nears its limit.

## Next cycle
- Check code_version in dashboard.json and the nightly "batch" step. If it changes, journal it and review any new trials sceptically (provisional, biased data). Do NOT re-ping about it unless it changes.
- Check errors.json / research_refresh: does the membership 404 persist? Do NOT re-ping daily; re-notify once around 2027-01-05 if still broken (before the 2027-01-08 rebalance signal). When it recovers, journal the new snapshot id and check membership for unexpected changes.
- Check whether benchmark equity_usd still repeats exactly (paper_dump.jsonl marks for P-0001:spy / P-0001:minvol). If fixed and re-marked, journal corrected vs-SPY / vs-USMV. Do not quote vs_spy/vs_minvol until then. Do NOT ping again unless it changes.
- P-0001: next mark is Mon 01-04 (markets closed 01-01 and the weekend). Benchmarks should get it in the Tue 01-05 nightly and P-0001 in the Wed 01-06 one, so no new marks are expected on 01-03 or 01-04. Journal a new max DD only if it passes about -4% GBP; notify only if it nears the -20.6% backtest max DD or the -30.9% kill limit. Next rebalance signal Fri 2027-01-08 (4 weeks after 12-11).
- Nightly publish: normally ~01:15 UTC daily, Sundays included. If a morning run finds no publish for that day, notify the owner once; a late one may still arrive the same evening.
- Propose a card only when there is new economic logic. Do not add low-vol variants.

## Pending queue ids
None (R-0001 to R-0009 all ran).

## Dashboard refresh
2027-01-02 (09:22 UTC firing): attempted after the push; a failure would be noted here in a follow-up commit.

## Tooling
- The results checkout may be named /home/user/Quant-Results and start on a claude/ branch with a stale local main: fetch and fast-forward main before the push dry-run.
- In the routine container, `pip install -e quant-research` may not install numpy; run `pip install numpy` before validate_card if writing a card.
