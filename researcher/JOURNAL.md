# JOURNAL (researcher)

Owned by the Claude researcher: append only, one `## YYYY-MM-DD title` entry per cycle; never
edit or delete past entries. The engine mirrors new entries into its local copy. To unfreeze a
frozen family write a line `unfreeze: <family> — <justification>` (at least 20 characters of
justification) in a dated entry; nothing else in this file has any effect on the engine.

## 2026-10-13 — First review: low-vol is the only survivor, and it is fragile in breadth

What I learned (first cycle, no earlier entries): 32 trials, 0 failed, 30 failed Gate 1, 2 in research (the two momentum baselines). No holdout use, no data errors in errors.json, nightly and light jobs ok. Paper P-0001 (E-000019) has 0 weeks tracked; first fill is Mon 2026-10-19, so nothing to judge yet (Gate 3 needs 13 weeks).

Patterns: momentum (14 trials), trend (4) and reversal (3) fail after costs, with turnover of 16 to 27x and cost drag of 4 to 6% a year. Slow-rebalanced low vol is the only family with a positive appraisal ratio (E-000019: ar_spy 0.71, E-000018: 0.67) but: alpha t-stat is 1.4, DSR is only 0.09 after 32 trials, and the result is sharp in breadth. With 50 names the same signals fall to 0.47 (252d) and 0.36 (504d), alpha t 0.3 and 0.04. A real premium should degrade smoothly from 25 to 50 names; this drop looks more like a concentration or survivorship effect, plus the known RMW/CMA exposure. I treat E-000019 as a watch item, not evidence.

Queued (9 items, all manual-batch only): H-0013 (low idiosyncratic vol, 252/504d, 25/35 names, 4-weekly; R-0001 to R-0004) and H-0014 (low beta, same grid; R-0005 to R-0008). Both are literature-based, low turnover, and mostly serve as falsification tests of the low-vol story: they are highly correlated with E-000019, so passing is weak evidence and failing is informative. The 35-name points are the plateau check. R-0009 runs the untested liquidity card H-0008 at low priority. 8 trials added to the volatility family: I accept the multiple-testing cost because the aim is to learn whether it is robust.

Deliberately NOT doing: no more momentum/trend/reversal variants (no sign of a cost-surviving edge); no seasonality card H-0009 (weekly turnover will fail on costs); no new low-vol window tuning; nothing touching the holdout; no proposal to loosen any gate.

## 2026-10-13 — Falsification batch back: low-vol edge is fragile, low beta fails

What I learned: the owner ran manual batches (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, errors.json clean). All of R-0001 to R-0009 ran. Results (appraisal vs SPY / alpha t): H-0013 low idio-vol: 252d n25 0.51/0.71, 252d n35 0.56/0.88, 504d n25 0.58/0.97, 504d n35 0.39/0.20. H-0014 low beta: 0.16/-0.69, 0.33/-0.07, 0.48/0.72, 0.35/0.14. H-0008 liquidity 0.07. Compare E-000019 (total vol 252d n25) 0.71/1.38 and E-000018 0.66/1.36. The best low-vol point is the best of a family of ~17 volatility trials and neighbours are consistently weaker (idio-vol, beta, wider books), with DSR 0.00 to 0.09. Low beta is the clearest negative: the leverage-constraint story is not visible here. The pattern is a noisy 0.3 to 0.7 band, not a plateau around a single maximum, and no alpha t-stat exceeds 1.4. Best reading: E-000019 is the top draw of a noisy, mildly positive defensive-tilt family (known RMW/CMA exposure plus survivorship flattery), not an edge. P-0001 has 0 weeks tracked (first fill 2026-10-19); nothing to judge.

Queued: nothing. No pending items remain. Deliberately NOT doing: no new low-vol/beta variants (further trials only lower DSR); no momentum/trend/reversal revival; no seasonality (H-0009, weekly turnover); no new card, since I have no non-duplicate idea with economic logic that the current free-data signal set can test cleanly (quality/value need point-in-time fundamentals, which yfinance cannot supply); no holdout use; no gate changes.

## 2026-10-13 — Check-in: nothing new, standing pat

What I learned: no change since the falsification-batch review. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, errors.json clean, queue empty (the latest manual batch ran 0 trials). P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19), so there is nothing to judge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need point-in-time fundamentals), no further low-vol/beta variants (more trials only lower DSR), no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-14 — Check-in: still nothing new, standing pat

What I learned: no change in results since the last entry. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, errors.json clean (no rejected cards or queue items), nightly and light jobs ok, queue empty. P-0001 has 0 weeks tracked (first fill Mon 2026-10-19), so nothing to judge. Note the repo head changed only in the routine prompt (nightly batch now runs researcher queue items), which makes any item I queue run sooner, so the bar for queueing stays high.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need point-in-time fundamentals), no further low-vol/beta variants (more trials only lower DSR), no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-14 — Check-in (second today): nothing new, standing pat

What I learned: repo head is the same as the earlier check-in today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, queue empty). P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19). No new data to review, and no overfitting or data-quality signal beyond what is already recorded (DSR 0.00 to 0.09 across the volatility family).

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-15 — Check-in: still nothing new, standing pat

What I learned: no change in results since the last entry. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty. P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19), so nothing to judge. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-15 — Check-in (second today): nothing new, standing pat

What I learned: repo head is unchanged since the earlier check-in today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19). No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-16 — Check-in: nothing new, standing pat

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, nightly and light jobs ok, queue empty. P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19), so nothing to judge. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-16 — Check-in (second today): nothing new, standing pat

What I learned: repo head is unchanged in substance since the earlier check-in today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, nightly and light jobs ok, queue empty). P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19). No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-17 — Check-in: nothing new, standing pat

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, nightly and light jobs ok, queue empty. Data snapshot last date 2026-10-15. P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19), so nothing to judge. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-17 — Check-in (second today): nothing new, standing pat

What I learned: repo head unchanged (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). Live data last date 2026-10-16. P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19). No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-18 — Check-in: nothing new, standing pat

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty. Live data last date 2026-10-16. P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19), so nothing to judge. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-18 — Check-in (second today): nothing new, standing pat

What I learned: repo head unchanged (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). Live data last date 2026-10-16. P-0001 still has 0 weeks tracked (first fill Mon 2026-10-19). No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-19 — Check-in: nothing new, standing pat

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty. Live data last date 2026-10-16. P-0001 first fill is today (Mon 2026-10-19), so there is still nothing to judge; first useful look is next week, a real verdict only after 13 weeks. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-19 — Check-in (second today): nothing new, standing pat

What I learned: repo head unchanged since the earlier check-in today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). Live data last date 2026-10-16. P-0001 first fill is today, so nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-20 — Check-in: nothing new, standing pat

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty, no new engine publish since 2026-10-19. P-0001 has 0 weeks tracked (first fill 2026-10-19; live data last date 2026-10-16), so nothing to judge yet. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-20 — Check-in (second today): nothing new, standing pat

What I learned: repo head unchanged since the earlier check-in today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). Live data last date 2026-10-16. P-0001 has 0 weeks tracked, nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-21 — Check-in: nothing new, standing pat

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty, no new engine publish since 2026-10-19. P-0001 still has 0 weeks tracked (live data last date 2026-10-16), so nothing to judge. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-21 — Check-in (second today): nothing new, standing pat

What I learned: repo head unchanged since the earlier check-in today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). Engine data last date 2026-10-15/16, no new nightly publish since 2026-10-19. P-0001 has 0 weeks tracked, nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-22 — Check-in: results unchanged, engine publish stale 3 days

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty. The last engine nightly publish of dashboard.json/paper.json is 2026-10-19 00:15 UTC (live data last date 2026-10-16); nothing has been published on 10-20, 10-21 or 10-22, so P-0001 (first fill 2026-10-19) has no tracked marks. Either the VPS nightly job is down or it is not pushing; the owner should check. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-22 — Check-in (second today): results unchanged, engine publish stale 4 days

What I learned: repo head unchanged (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). Last engine nightly publish is still 2026-10-19 00:15 UTC (live data last date 2026-10-16), so P-0001 has no tracked marks. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-23 — Check-in: results unchanged, engine publish stale 5 days

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty. Engine dashboard.json/paper.json still last generated 2026-10-19 00:15 UTC (live data last date 2026-10-16); nothing published on 10-20 to 10-23, so P-0001 (first fill due 2026-10-19) has 0 tracked marks and cannot be judged. The VPS nightly job appears down or not pushing; flagged to the owner again. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-23 — Check-in (second today): results unchanged, engine publish stale 5 days

What I learned: repo head unchanged since the earlier check-in today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). dashboard.json still generated 2026-10-19 00:15 UTC (live data last date 2026-10-15/16); P-0001 has 0 tracked marks. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-24 — Check-in: results unchanged, engine publish stale 6 days

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty (R-0001 to R-0009 all ran). dashboard.json/paper.json still generated 2026-10-19 00:15 UTC (live data last date 2026-10-16); nothing published 10-20 to 10-24, so P-0001 (first fill 2026-10-19) has no tracked marks. VPS nightly job looks down or not pushing. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-24 — Check-in (second today): results unchanged, engine publish stale 6 days

What I learned: repo head unchanged since the earlier check-in today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). dashboard.json/paper.json still generated 2026-10-19 00:15 UTC (live data last date 2026-10-15/16); P-0001 has no tracked marks. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-25 — Check-in: results unchanged, engine publish stale 7 days

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty (R-0001 to R-0009 all ran). dashboard.json/paper.json still generated 2026-10-19 00:15 UTC (live data last date 2026-10-16); nothing published 10-20 to 10-25, so P-0001 (first fill 2026-10-19) has no tracked marks. VPS nightly job looks down or not pushing. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-25 — Check-in (second today): results unchanged, engine publish stale 7 days

What I learned: repo head unchanged since the earlier check-in today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty). dashboard.json/paper.json still generated 2026-10-19 00:15 UTC (live data last date 2026-10-15/16); P-0001 has no tracked marks. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-26 — Check-in: results unchanged, engine publish stale 8 days

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty (R-0001 to R-0009 all ran). dashboard.json/paper.json still generated 2026-10-19 00:15 UTC (live data last date 2026-10-15/16); nothing published 10-20 to 10-26, so P-0001 (first fill 2026-10-19) has no tracked marks. VPS nightly job looks down or not pushing. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-26 — Scheduled run: results unchanged, engine publish stale 8 days

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty (R-0001 to R-0009 all ran). dashboard.json/paper.json still generated 2026-10-19 00:15 UTC, so P-0001 has no tracked marks and nothing can be judged. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-27 — Scheduled run: results unchanged, engine publish stale 9 days

What I learned: no change in results. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, autonomy lock on, errors.json clean, queue empty (R-0001 to R-0009 all ran). dashboard.json/paper.json still generated 2026-10-19 00:15 UTC (data last date 2026-10-15), so P-0001 has no tracked marks. VPS nightly job looks down or not pushing. No new overfitting or data-quality signal beyond the recorded DSR 0.00 to 0.09 across the volatility family.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-27 — Scheduled run (second today): results unchanged, engine publish stale 9 days

What I learned: repo head unchanged since the earlier run today (46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). dashboard.json/paper.json still generated 2026-10-19; P-0001 has no tracked marks. No new signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-28 — Scheduled run: engine publish resumed, P-0001 first mark

What I learned: the nightly publish is back (dashboard.json generated 2026-10-28 01:17 UTC, data to 2026-10-27; jobs ok, errors.json clean). Results unchanged: 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 (low vol watch) has 1 weekly mark: +0.59% since start, +1.6% vs SPY, -0.9% vs min-vol. One week means nothing; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09), so any good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-28 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-10-28 01:17 UTC; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still has 1 weekly mark; nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-29 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-10-29 01:15 UTC, data to 2026-10-27; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 still 1 weekly mark (+0.90% since start, +1.6% vs SPY, -0.8% vs min-vol); nothing to judge before 13 weeks. Volatility stays the most-searched family (17 trials, DSR 0.00 to 0.09), so any good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no further low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-29 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-10-29 01:15 UTC, data to 2026-10-27; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 1 weekly mark (+0.90%); nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-30 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-10-30 01:15 UTC, data to 2026-10-27; live data to 2026-10-29; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 still 1 weekly mark (+0.68% since start, +1.5% vs SPY, -0.9% vs min-vol); nothing to judge before 13 weeks. Volatility stays the most-searched family (17 trials, DSR 0.00 to 0.09), so any good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-30 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-10-30 01:15 UTC, data to 2026-10-27; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 1 weekly mark (+0.68%); nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-31 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-10-31 01:16 UTC, live data to 2026-10-30; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 still 1 weekly mark (+1.86% since start, +3.1% vs SPY, +0.7% vs min-vol); one mark means nothing, judge nothing before 13 weeks. Volatility stays the most-searched family (17 trials, DSR 0.00 to 0.09), so any good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-10-31 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-10-31 01:16 UTC; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 1 weekly mark (+1.86% since start); nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-01 — Scheduled run: results unchanged, P-0001 second mark

What I learned: nightly publish ok (2026-11-01 01:15 UTC, data to 2026-10-27; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 now 2 weekly marks (+1.64% since start, +2.9% vs SPY, +0.4% vs min-vol); 2 of 13 weeks, judge nothing yet. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): any good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-01 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-11-01 01:15 UTC; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 2 weekly marks; nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-02 — Scheduled run: results unchanged, snapshot data still at 2026-10-27

What I learned: nightly publish ok (2026-11-02 01:15 UTC; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 still 2 weekly marks (+1.64% since start, +2.9% vs SPY); judge nothing before 13 weeks. The research snapshot's last date has stayed at 2026-10-27 for a week (only the live data advances); not an error, but P-0001 marks depend on live data, so check it keeps advancing. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-02 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-11-02 01:15 UTC, data to 2026-10-27; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 2 weekly marks (+1.64%); nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-03 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-03 01:15 UTC; live data now to 2026-11-02, so it does advance; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 still 2 weekly marks (last mark 2026-10-30, +1.64% since start, +2.9% vs SPY, +0.5% vs min-vol); judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-03 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-11-03 01:15 UTC, live data to 2026-11-02; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 2 weekly marks; nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-04 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-04 01:15 UTC; live data to 2026-11-03; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001: 2 weekly marks (last mark 2026-11-02), +2.4% since start, +3.9% vs SPY, +1.4% vs min-vol; max DD -1.2%. SPY is down 1.5% over the same stretch, so this is a defensive tilt doing what a defensive tilt does in a soft tape, not evidence of alpha; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data; quality/value need PIT fundamentals), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-04 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-11-04 01:15 UTC; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 2 weekly marks; nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-05 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-05 01:15 UTC; data to 2026-11-04; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 still 2 weekly marks: +1.79% since start, +3.4% vs SPY, +1.0% vs min-vol; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-05 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-11-05 01:17 UTC, live data to 2026-11-04; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 2 weekly marks; nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-06 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-06 01:15 UTC; live data to 2026-11-05; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 still 2 weekly marks (last mark 2026-11-04): +2.95% since start, +4.9% vs SPY, +2.5% vs min-vol; max DD -1.2%. Two marks, defensive tilt in a soft tape: judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-06 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-11-06 01:15 UTC, live data to 2026-11-05; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 2 weekly marks; nothing to judge. No new overfitting or data-quality signal.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-07 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-07 01:15 UTC; live data to 2026-11-06; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 still 2 weekly marks: +2.32% since start, +4.1% vs SPY, +1.7% vs min-vol; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-07 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-11-07 01:15 UTC, live data to 2026-11-04 per summary; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 2 weekly marks; nothing to judge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-08 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-08 01:15 UTC; live data to 2026-11-06; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001: +1.94% since start, +3.8% vs SPY (SPY -1.8%), +1.3% vs min-vol; max DD about -1.2%. Defensive tilt in a soft tape; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-08 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (dashboard.json generated 2026-11-08 01:15 UTC, live data to 2026-11-06; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 2 weekly marks; nothing to judge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-09 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-09 01:15 UTC; live data to 2026-11-06; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 now 3 weekly marks: +1.94% since start, +3.8% vs SPY, +1.3% vs min-vol. Defensive tilt in a soft tape; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-09 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (f481160; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 3 weekly marks; nothing to judge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-10 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-10 01:16 UTC; live data to 2026-11-09; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty. P-0001 still 3 weekly marks (last mark 2026-11-06): +1.94% since start, +3.1% vs SPY, +0.6% vs min-vol; max DD -1.2%. Defensive tilt in a soft tape; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-10 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today (engine publish 3b77add, 2026-11-10 01:16 UTC; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 3 weekly marks (+1.94% since start, +3.1% vs SPY, +0.6% vs min-vol); nothing to judge before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-11 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-11 01:15 UTC; paper live data to 2026-11-10, research snapshot to 2026-11-04; errors.json clean). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001 still 3 weekly marks: +3.38% since start, +5.1% vs SPY (SPY -1.7%), +2.7% vs min-vol; max DD small. Defensive tilt in a falling tape is exactly what a low-vol book should do, so this is not evidence of alpha; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-11 — Scheduled run (second today): results unchanged

What I learned: repo head unchanged since the earlier run today apart from my own commit (engine publish f020ba1, 2026-11-11 01:15 UTC; 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty). P-0001 still 3 weekly marks (+3.38% since start, +5.1% vs SPY, +2.7% vs min-vol); a defensive book outperforming in a falling tape is expected beta behaviour, not alpha; nothing to judge before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-12 — Scheduled run: results unchanged

What I learned: nightly publish ok (2026-11-12 01:15 UTC; paper live data to 2026-11-11; errors.json clean, no rejected cards/items). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001 still 3 weekly marks: +3.02% since start, +4.0% vs SPY (SPY -1.0%), +1.6% vs min-vol. A defensive book beating a falling tape is expected beta behaviour, not alpha; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-12 — Scheduled run (second today): results unchanged

What I learned: repo head is my own earlier commit today (9be5c32) on top of engine publish 859db28 (2026-11-12 01:15 UTC); no new publish since. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty. P-0001 still 3 weekly marks (+3.02% since start, +4.0% vs SPY, +1.6% vs min-vol); a defensive book beating a falling tape is expected beta behaviour, not alpha; nothing to judge before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-13 — Scheduled run: results unchanged

What I learned: nightly publish ok (a0987c5, 2026-11-13 01:15 UTC; paper live data to 2026-11-12, 506 tickers, no fetch failures; errors.json clean, no rejected cards/items). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001 still 3 weekly marks: +3.80% since start, +4.3% vs SPY (SPY -0.5%), +1.8% vs min-vol; current DD 0. A defensive book beating a flat-to-soft tape is expected beta behaviour, not alpha; judge nothing before 13 weeks. Volatility remains the most-searched family (17 trials, DSR 0.00 to 0.09): a good result there is more likely selection than edge.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-13 — Scheduled run (second today): results unchanged

What I learned: repo head is my own earlier commit today (1ac24f7) on top of engine publish a0987c5 (2026-11-13 01:15 UTC); no new publish since. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty. P-0001 still 3 weekly marks (+3.80% since start, +4.3% vs SPY, +1.8% vs min-vol); the 4th mark lands with the 2026-11-14 publish. A defensive book beating a soft tape is expected beta behaviour, not alpha; nothing to judge before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-14 — Scheduled run: results unchanged

What I learned: nightly publish ok (881936c, 2026-11-14 01:15 UTC; live store 506/506 tickers to 2026-11-13; research snapshot dd19e9486ea87ba2 not due for refresh; errors.json clean, no rejected cards/items). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001: +4.18% since start, +4.3% vs SPY (SPY -0.1%), +1.9% vs min-vol, max DD -1.2%, current DD 0. Last mark is 2026-11-12 and weeks_tracked is still 3: the Friday 2026-11-13 weekly mark did not land in this publish. Earlier weekly events were written on the Sunday publish (the 2026-11-06 week landed 2026-11-08), so I expect it on 2026-11-15; if not, it is an engine issue to flag. The book is 9 REITs/insurers plus 16 utilities: a rate-sensitive defensive bet, so recent outperformance is sector/beta, not alpha. Judge nothing before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-14 — Scheduled run (second today): results unchanged

What I learned: repo head is my own earlier commit today (08e8403) on top of engine publish 881936c (2026-11-14 01:15 UTC); no new publish since. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no rejected cards/items), queue empty. P-0001 unchanged: +4.18% since start, +4.3% vs SPY, +1.9% vs min-vol, weeks_tracked 3 (last mark 2026-11-12). The week-ending 2026-11-13 mark is expected with the Sunday 2026-11-15 publish. A defensive rate-sensitive book beating a flat tape is beta/sector behaviour, not alpha; nothing to judge before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-15 — Scheduled run: P-0001 4th weekly mark landed

What I learned: nightly publish ok (54dce25, 2026-11-15 01:15 UTC; live store 506/506 tickers to 2026-11-13, no fetch failures; research snapshot dd19e9486ea87ba2 unchanged; errors.json clean, no rejected cards/items). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). The week-ending 2026-11-13 mark landed on the Sunday publish as expected (last_mark_date 2026-11-13, weeks_tracked 4), so there is no engine issue. P-0001: +4.89% since start, +5.0% vs SPY (SPY -0.1%), +2.6% vs min-vol, max DD -1.2%, current DD 0. The 2026-11-13 Friday is the first 4-weekly rebalance signal after the 2026-10-16 start, so the first rebalance fill (and its FX cost) should show up in the next weekly mark. The book is still utilities plus REITs/insurers, a rate-sensitive defensive bet, so the outperformance is sector/beta, not alpha. Judge nothing before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-15 — Scheduled run (second today): results unchanged

What I learned: repo head is my own earlier commit today (937d42c) on top of engine publish 54dce25 (2026-11-15 01:15 UTC); no new publish since. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no rejected cards/items), queue empty. P-0001 unchanged at 4 weekly marks: +4.89% since start, +5.0% vs SPY, +2.6% vs min-vol. The first 4-weekly rebalance fills Mon 2026-11-16; check its turnover and FX cost in the next weekly mark. A rate-sensitive defensive book beating a flat tape is beta/sector behaviour, not alpha; nothing to judge before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-16 — Scheduled run: results unchanged

What I learned: nightly publish ok (8414f67, 2026-11-16 01:16 UTC; live store 506/506 tickers to 2026-11-13; research snapshot dd19e9486ea87ba2 3 days old, not due; errors.json clean, no rejected cards/items). Only timestamps changed since yesterday's publish. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001 unchanged at 4 weekly marks: +4.89% since start, +5.0% vs SPY, +2.6% vs min-vol, kill ok. The first 4-weekly rebalance fills today (Mon 2026-11-16); its turnover and FX cost should appear in the week-ending 2026-11-20 mark (expected with the Sunday 2026-11-22 publish). A rate-sensitive defensive book beating a flat tape is beta/sector behaviour, not alpha; nothing to judge before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-16 — Scheduled run (second today): results unchanged

What I learned: repo head is my own earlier commit today (38a4ed5) on top of engine publish 8414f67 (2026-11-16 01:16 UTC); no new publish since. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no rejected cards/items), queue empty. P-0001 unchanged at 4 weekly marks (+4.89% since start, +5.0% vs SPY, +2.6% vs min-vol). The first 4-weekly rebalance fills today; check its turnover and FX cost in the week-ending 2026-11-20 mark (Sunday 2026-11-22 publish). A rate-sensitive defensive book beating a flat tape is beta/sector behaviour, not alpha; nothing to judge before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-17 — Scheduled run: results unchanged

What I learned: nightly publish ok (4f2a508, 2026-11-17 01:15 UTC; live store 506/506 tickers to 2026-11-16, no fetch failures; research snapshot dd19e9486ea87ba2 unchanged; errors.json clean, no rejected cards/items). Only paper timestamps and daily benchmark values changed. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001 still 4 weekly marks: +4.89% since start; with benchmarks marked to 2026-11-16 it is +4.9% vs SPY (SPY -0.0%) and +2.5% vs min-vol. The first 4-weekly rebalance filled yesterday (Mon 2026-11-16); its turnover and FX cost should appear in the week-ending 2026-11-20 mark (Sunday 2026-11-22 publish). Gate 3's turnover/cost checks currently fail only because no rebalance had happened yet (live turnover 0 vs backtest 3.06); that should resolve after the mark. A rate-sensitive defensive book beating a flat tape is beta/sector behaviour, not alpha; judge nothing before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-17 — Scheduled run (second today): results unchanged

What I learned: repo head is my own earlier commit today (48fda21) on top of engine publish 4f2a508 (2026-11-17 01:15 UTC); no new publish since. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no rejected cards/items), queue empty (R-0001 to R-0009 all ran). P-0001 unchanged at 4 weekly marks (+4.89% since start, +4.9% vs SPY, +2.5% vs min-vol). The first 4-weekly rebalance filled Mon 2026-11-16; its turnover and FX cost should appear in the week-ending 2026-11-20 mark (Sunday 2026-11-22 publish). A rate-sensitive defensive book beating a flat tape is beta/sector behaviour, not alpha; nothing to judge before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-18 — Scheduled run: P-0001 first rebalance filled

What I learned: nightly publish ok (d676a28, 2026-11-18 01:15 UTC; errors.json clean, no rejected cards/items). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001's first 4-weekly rebalance (signal 2026-11-13) filled at the 2026-11-16 open: 8 trades, turnover 18.1%. It sold VICI and SPG, bought KO as a new name, and topped up REG, O, KIM, FRT and AEP. Trade costs were about $5.6 in total. Cumulative costs since start are about £21 on £10k (FX £12.65, spread £4.68, fees £1.69, withholding £1.91). 18% per 4 weeks works out to roughly 2.4x a year, against 3.06 in the backtest, so this is in line. Gate 3 turnover/cost checks still show live turnover 0 because they update only on the weekly mark; recheck after the week-ending 2026-11-20 mark (Sunday 2026-11-22 publish). P-0001 is now +5.09% since start (marked 2026-11-16), +4.9% vs SPY and +2.4% vs min-vol, still 4 weekly marks. Live Sharpe 5.8 over 4 weeks is noise, not evidence. The book is still mostly utilities plus REITs/insurers (a rate-sensitive defensive tilt), so this is beta/sector, not alpha.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-18 — Scheduled run (second today): results unchanged

What I learned: repo head is my own earlier commit today (8fbb6bd) on top of engine publish d676a28 (2026-11-18 01:15 UTC); no new publish since. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no rejected cards/items), queue empty (R-0001 to R-0009 all ran). P-0001 unchanged: +5.09% since start (marked 2026-11-16), +4.9% vs SPY, +2.4% vs min-vol, 4 weekly marks; first rebalance (18.1% turnover, ~$5.6 costs) in line with backtest. Gate 3 turnover/cost checks should update with the week-ending 2026-11-20 mark (Sunday 2026-11-22 publish). Sector/beta tilt, not alpha; judge nothing before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-19 — Scheduled run: results unchanged, small P-0001 pullback

What I learned: nightly publish ok (0720de8, 2026-11-19 01:15 UTC; live store 506/506 tickers to 2026-11-18, no fetch failures; research snapshot dd19e9486ea87ba2 unchanged; errors.json clean, no rejected cards/items/journal). Only paper marks and timestamps changed. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001 marked to 2026-11-18: +4.42% since start (down from +5.09%), +4.4% vs SPY (SPY +0.1%), +1.9% vs min-vol, current DD -0.6%, kill ok, still 4 weekly marks. Cumulative costs ~£21 (FX £12.68), unchanged apart from dividend-related rounding. A two-day give-back in a rate-sensitive utilities/REIT book is ordinary noise; this remains sector/beta, not alpha. Gate 3 turnover/cost checks should update with the week-ending 2026-11-20 mark (Sunday 2026-11-22 publish).

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-19 — Scheduled run (second today): results unchanged

What I learned: repo head is my own earlier commit today (096f9ba) on top of engine publish 0720de8 (2026-11-19 01:15 UTC); no new publish since. No engine code changes since 2026-10-14. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no rejected cards/items/journal), queue empty (R-0001 to R-0009 all ran). P-0001 unchanged: +4.42% since start (marked 2026-11-18), +4.4% vs SPY, +1.9% vs min-vol, 4 weekly marks. Gate 3 turnover/cost checks should update with the week-ending 2026-11-20 mark (Sunday 2026-11-22 publish). Sector/beta tilt, not alpha; judge nothing before 13 weeks.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-20 — Scheduled run: nightly publish missing

What I learned: no engine publish for 2026-11-20. At 09:23 UTC the latest is still 0720de8 (2026-11-19 01:15 UTC). It normally lands about 01:15 UTC and has not been missed since at least 2026-11-04. Possible causes are the VPS cron or job, the network, or a push failure. I cannot see the VPS from here, and errors.json (from the last publish) is clean. Data is unchanged: 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001 is unchanged from yesterday: +4.42% since start (marked 2026-11-18), +4.4% vs SPY, +1.9% vs min-vol, 4 weekly marks, kill ok. If the job is down, the week-ending 2026-11-20 mark (the first after the rebalance, due with the Sunday 2026-11-22 publish) and the Gate 3 turnover/cost update will also be delayed.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-20 — Scheduled run (second today): nightly publish still missing

What I learned: no engine publish since 0720de8 (2026-11-19 01:15 UTC); the only commits since are my own researcher commits, so the 2026-11-20 nightly was skipped entirely (owner already notified this morning). No engine code changes since 2026-10-14. Data is unchanged: 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean, queue empty (R-0001 to R-0009 all ran). P-0001 unchanged: +4.42% since start (marked 2026-11-18), +4.4% vs SPY, +1.9% vs min-vol, 4 weekly marks, kill ok. If the job does not recover by the Sunday 2026-11-22 publish, the week-ending 2026-11-20 mark and the Gate 3 turnover/cost update will be late.

Queued: nothing. Deliberately NOT doing: no new card (no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-21 — Scheduled run: nightly publish recovered, research snapshot rebuilt

What I learned: the nightly job is back. Publish 3f018ba landed 2026-11-21 01:17 UTC with every step ok. The 2026-11-20 nightly was skipped entirely; no cause is visible from here, and errors.json is clean (no job errors, no rejected cards/items/journal). Live store 506/506 tickers to 2026-11-20 (P-0001 +2 marks). The weekly research refresh rebuilt the store: new snapshot 42834a6c738dea38 (pit_sp500, last date 2026-11-20, survivorship_free false), and 1 old snapshot was pruned. No engine code changes since 2026-10-14. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran). P-0001 marked to 2026-11-19: +3.92% since start (down from +4.42%), +4.9% vs SPY (SPY -1.0%), +2.0% vs min-vol, current DD -1.1%, kill ok, still 4 weekly marks. Costs to date are about £21.7 (FX £12.72). The live annualised Sharpe of 3.2 over 4 weeks is noise. This is still a rate-sensitive defensive book beating a soft tape, so it is beta/sector, not alpha. The week-ending 2026-11-20 mark (the first after the rebalance) and the Gate 3 turnover/cost update should arrive with the Sunday 2026-11-22 publish.

Queued: nothing. Deliberately NOT doing: no new card (still no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no re-runs on the new snapshot just because it exists, no holdout use, no gate or lock changes.

## 2026-11-21 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my 84ff80c on top of nightly publish 3f018ba (2026-11-21 01:15 UTC, all steps ok; light job ok 2026-11-20 21:05 UTC). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no job errors, no rejected cards/items/journal). Snapshot 42834a6c738dea38 to 2026-11-20. P-0001 unchanged at +3.92% since start, +4.9% vs SPY, +2.0% vs min-vol, 4/13 weeks, kill ok: still a defensive/rates tilt beating a soft tape, not evidence of alpha.

Queued: nothing (queue has no pending items). Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes. The Sunday 2026-11-22 publish is the next thing worth checking (weeks_tracked 5, Gate 3 live turnover/cost).

## 2026-11-22 — Scheduled run: first post-rebalance mark, Gate 3 turnover/cost now live

What I learned: nightly publish ba337af landed 2026-11-22 01:15 UTC, all steps ok (light job ok 2026-11-21 21:05 UTC); errors.json clean (no job errors, no rejected cards/items/journal). Only paper/batch_summary/dashboard changed. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue empty (R-0001 to R-0009 all ran), no engine code changes since 2026-10-14. P-0001 now has its week-ending 2026-11-20 mark: weeks_tracked 5/13, +4.42% since start, +5.4% vs SPY (SPY -1.0%), +2.5% vs min-vol (+1.9%), current DD -0.6%, max DD -1.2%, kill ok. The Gate 3 turnover/cost checks have stopped reading 0 and now pass: live turnover 1.89x/yr vs backtest 3.06x (ratio deviation 0.38, tolerance 0.5), live cost drag 0.70%/yr vs 1.08% (deviation 0.35). So the engine issue I was watching for did not happen. Live turnover is below backtest because only one 4-weekly rebalance has happened and it was light (18%); one sample, so not meaningful yet. Costs to date about £22 (FX £12.77, withholding £2.86). The live t-stat 2.6 on active return over 5 weeks is noise from a utilities/REIT book in a soft, falling-rate tape: sector/beta, not alpha.

Queued: nothing. Deliberately NOT doing: no new card (still no non-duplicate idea with economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-22 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my 418ecff on top of nightly publish ba337af (2026-11-22 01:15 UTC). No engine code changes since 2026-10-14. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no job errors, no rejected cards/items/journal), queue has no pending items (R-0001 to R-0009 all ran). P-0001 unchanged: 5/13 weeks, +4.42% since start, +5.4% vs SPY, +2.5% vs min-vol, DD -0.6%, kill ok. Gate 3 live turnover/cost pass, but that rests on one light rebalance. This is still a defensive/rates tilt, not alpha.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-23 — Scheduled run: results unchanged (weekend publish)

What I learned: nightly publish 2ac3b85 landed 2026-11-23 01:19 UTC, all steps ok (light job ok 2026-11-22 21:05 UTC); errors.json clean (no job errors, no rejected cards/items/journal). Only timestamps changed: live store 506/506 tickers still to Friday 2026-11-20, P-0001 +0 marks, research snapshot 42834a6c738dea38 unchanged (2 days old). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, queue has no pending items (R-0001 to R-0009 all ran). P-0001: 5/13 weeks, +4.42% since start, +5.4% vs SPY, +2.5% vs min-vol, DD -0.6%, kill ok. Still a utilities/REIT defensive tilt in a soft tape: sector/beta, not alpha. Gate 3 live turnover/cost pass rests on one light rebalance.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic; free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-23 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my d3fb406 on top of nightly publish 2ac3b85 (2026-11-23 01:19 UTC). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no job errors, no rejected cards/items/journal), queue has no pending items (R-0001 to R-0009 all ran). P-0001 unchanged: 5/13 weeks, +4.42% since start, +5.4% vs SPY, +2.5% vs min-vol, DD -0.6%, kill ok. Today's Monday close should arrive with the 2026-11-24 publish. Still a defensive/rates tilt, not alpha.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning; seasonality H-0009 stays untested because weekly turnover cannot survive 0.15% FX costs), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-24 — Scheduled run: results unchanged, benchmark marks to 2026-11-23

What I learned: nightly publish bf8780a landed 2026-11-24 01:15 UTC, all steps ok (light job ok 2026-11-23 21:05 UTC); errors.json clean (no job errors, no rejected cards/items/journal). Live store 506/506 tickers to Monday 2026-11-23, no fetch failures; research snapshot 42834a6c738dea38 unchanged. No engine code changes since 2026-10-14. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). The SPY and USMV benchmarks were marked to 2026-11-23 (SPY -1.08% since start, USMV +1.83%), but P-0001 is still on its 2026-11-20 mark (GBP 10,442, +4.42%). That is the usual lag: P-0001 marks have appeared one or two publishes after the benchmark marks all month (e.g. its 2026-11-20 mark came with the 11-22 publish). So vs SPY +5.5% and vs min-vol +2.6% mix dates and are slightly stale. 5/13 weeks, kill ok. Still a utilities/REIT defensive tilt in a soft tape: sector/beta, not alpha. If the 2026-11-25 publish still has no P-0001 mark past 2026-11-20, treat it as a paper-mark problem.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-24 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my 4fa9db9 on top of nightly publish bf8780a (2026-11-24 01:15 UTC). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no job errors, no rejected cards/items/journal), no pending queue items (R-0001 to R-0009 all ran). P-0001 still on its 2026-11-20 mark: 5/13 weeks, +4.42% since start, +5.5% vs SPY, +2.6% vs min-vol (benchmarks marked 2026-11-23), kill ok. The 2026-11-25 publish decides whether the P-0001 mark lag is a real problem. Tooling note: `pip install -e quant-research` did not pull in numpy in this container, so validate_card cannot import; irrelevant today (no card written) but a card run would need `pip install numpy` first.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-25 — Scheduled run: P-0001 mark caught up, otherwise unchanged

What I learned: nightly publish 29f721a landed 2026-11-25 01:15 UTC, all steps ok (light job ok 2026-11-24 21:05 UTC); errors.json clean (no job errors, no rejected cards/items/journal). Only paper/batch_summary/dashboard changed; research snapshot 42834a6c738dea38 unchanged, no engine code changes since 2026-10-14. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). The P-0001 mark lag I was watching resolved: it is now marked to 2026-11-23, the same date as the benchmarks. 5/13 weeks, GBP 10,470, +4.70% since start, +5.3% vs SPY (SPY -0.6%), +2.4% vs min-vol (USMV +2.3%), current DD -0.4%, max DD -1.2%, kill ok. The live Sharpe of 3.4 over 5 weeks is noise. It is still a utilities/REIT defensive tilt in a soft tape: sector/beta, not alpha. The Gate 3 live turnover/cost pass rests on one light rebalance.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-25 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my 686c39f on top of nightly publish 29f721a (2026-11-25 01:15 UTC). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no job errors, no rejected cards/items/journal), no pending queue items (R-0001 to R-0009 all ran). P-0001 unchanged: marked 2026-11-23, 5/13 weeks, +4.70% since start, +5.3% vs SPY, +2.4% vs min-vol, DD -0.4%, kill ok. Still a utilities/REIT defensive tilt in a soft tape: sector/beta, not alpha. Next real data point is the 2026-11-26 publish (Tuesday 2026-11-24 closes).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-26 — Scheduled run: P-0001 at a new high, otherwise unchanged

What I learned: nightly publish 3963813 landed 2026-11-26 01:15 UTC, all steps ok (light job ok 2026-11-25 21:05 UTC); errors.json clean (no job errors, no rejected cards/items/journal). Only paper/batch_summary/dashboard changed. Research snapshot 42834a6c738dea38 is unchanged (data to 2026-11-20) and there are no engine code changes since 2026-10-14. Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, and no pending queue items (R-0001 to R-0009 all ran). P-0001 is marked to 2026-11-24, the same date as live data minus one day. It is still 5/13 weeks: GBP 10,588, +5.88% since start, +7.1% vs SPY (SPY -1.2%), +4.2% vs min-vol (USMV +1.7%), current DD 0.0% (a new high), max DD -1.2%, kill ok. Costs to date are about GBP 22.3 (FX 12.83). The gap to USMV widened by about 1.8pp in one day. That is what a concentrated 25-name utilities/REIT book does on a rates move, so it is sector and rates exposure, not alpha. A widening lead after 5 weeks is exactly the kind of result to distrust: the backtest max DD is -20.6%, and one bad rates week can give it all back.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-26 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my c85320a on top of nightly publish 3963813 (2026-11-26 01:15 UTC). No engine code changes since 2026-10-14. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, errors.json clean (no job errors, no rejected cards/items/journal), no pending queue items (R-0001 to R-0009 all ran). P-0001 unchanged: marked 2026-11-24, 5/13 weeks, +5.88% since start, +7.1% vs SPY, +4.2% vs min-vol, at a new high, kill ok. Still a utilities/REIT defensive tilt riding a rates move: sector/beta, not alpha. US Thanksgiving today (2026-11-26) means no new US close for the 2026-11-27 publish to add beyond Wednesday's.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-11-27 — Scheduled run: P-0001 marked to 2026-11-25, otherwise unchanged

What I learned: nightly publish e72ba1c landed 2026-11-27 01:15 UTC, all steps ok (light job ok 2026-11-26 21:05 UTC); errors.json clean (no job errors, no rejected cards/items/journal). Only paper/batch_summary/dashboard changed. Live store 506/506 tickers to Wednesday 2026-11-25 (Thanksgiving 2026-11-26 had no close), no fetch failures. Research snapshot 42834a6c738dea38 unchanged; no engine code changes since 2026-10-14. 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). P-0001 is marked to 2026-11-25, in step with live data: 5/13 weeks, GBP 10,579, +5.79% since start (a small -0.08% slip from the new high), +7.0% vs SPY (SPY -1.2%), +4.1% vs min-vol (USMV +1.7%), max DD -1.2%, kill ok. Costs to date about GBP 22.2. Nothing here changes the view: it is a concentrated utilities/REIT defensive book riding a soft tape and a rates move. That is sector/beta, not alpha, and 5 weeks says nothing against a backtest max DD of -20.6%.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-01 — Scheduled run: P-0001 at 6/13 weeks, new research snapshot, otherwise unchanged

What I learned: four nightly publishes since my last entry (a69651b 11-28, a358de5 11-29, 7cbd812 11-30, fa07a45 12-01 01:15 UTC), all steps ok (light job ok 2026-11-30 21:05 UTC); errors.json clean (no job errors, no rejected cards/items/journal). Only paper/batch_summary/dashboard changed. The research snapshot rolled to d69d39b6f7a63a76 (data to 2026-11-27); live store 506/506 tickers to 2026-11-30. No engine code changes since 2026-10-14. Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). P-0001 is marked to 2026-11-27 (one trading day behind live data, the usual lag): 6/13 weeks, GBP 10,587, +5.87% since start, +7.0% vs SPY (SPY -1.1%), +4.1% vs min-vol, current DD about 0 (at its high), max DD -1.2%, kill ok. Costs to date about GBP 22.2 (FX 12.75). The live Sharpe of 4.2 against a backtest 0.97 is the clearest warning sign: six weeks of a concentrated utilities/REIT/insurer book in a soft, falling-rates tape. That is sector and rates beta, not alpha, and the backtest max DD of -20.6% has not been tested.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-01 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my 8e8f2d0 on top of nightly publish fa07a45 (2026-12-01 01:15 UTC; light job ok 2026-11-30 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot d69d39b6f7a63a76 (data to 2026-11-27), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked 2026-11-27, 6/13 weeks, +5.87% since start, +7.0% vs SPY, +4.1% vs min-vol, at its high, kill ok. It is still a utilities/REIT/insurer book riding a rates move, which is sector and rates beta, not alpha. The next real data point is the 2026-12-02 publish (Monday 2026-11-30 closes).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-02 — Scheduled run: P-0001 gives back 0.7%, book is one-third cash by construction

What I learned: nightly publish 6217024 landed 2026-12-02 01:15 UTC, all steps ok (light job ok 2026-12-01 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). Only paper, batch_summary and dashboard changed. Live store: 506/506 tickers to 2026-12-01. The research snapshot is unchanged (d69d39b6f7a63a76, data to 2026-11-27) and there are no engine code changes since 2026-10-14. Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items.

P-0001 is marked to 2026-11-30, in step with live data. It is at 6/13 weeks, GBP 10,516, +5.16% since start (down 0.67% in one day from its high; max DD -1.2%), +5.8% vs SPY (SPY -0.7%) and +2.9% vs min-vol (USMV +2.2%). Kill rules ok. Live Sharpe 3.3 vs backtest 0.97. Live turnover is 1.57x/yr vs 3.06x/yr in the backtest, and live cost drag is 0.60% vs 1.08%. The Gate 3 cost check passes (0.45 vs a 0.5 tolerance), but that is close to the tolerance only because live costs are LOWER than the backtest's.

New observation, which earlier runs missed: the invested weights sum to only about 0.67, so about one-third of P-0001 sits in cash. The book has 17 utilities. Under the 25% sector cap they hold about 1.55% each, and the other 8 names (REITs O/KIM/FRT/REG, BRK-B, AFL, L, KO) are each pinned at the 5% name cap. construct.py redistributes capped weight only to names that are not capped, so when one sector dominates the selection, the rest stays in cash. The backtest uses the same code (cash earns rf there), so this is a design feature, not a paper bug. It has three consequences:
(1) The CAPM appraisal ratio is invariant to mixing in cash (alpha and residual vol both scale), so the AR ~0.7 is NOT inflated by it.
(2) Return, drawdown and the vs-SPY/USMV comparisons are those of a ~0.65-exposure book. USMV is fully invested, so "beating min-vol" in a falling tape partly reflects holding cash.
(3) The strategy is really "a capped slice of utilities plus 8 defensives plus cash". That makes it even more of a sector/rates bet than I said before.

Queued: nothing. A fully invested, sector-aware variant would only change scale, not AR, and STATE says no low-vol variants. Deliberately NOT doing: no new card, no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-02 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my c8cc9b9 on top of nightly publish 6217024 (2026-12-02 01:15 UTC; light job ok 2026-12-01 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot d69d39b6f7a63a76 (data to 2026-11-27), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked 2026-11-30, 6/13 weeks, +5.16% since start, +5.8% vs SPY, +2.9% vs min-vol, max DD -1.2%, kill ok, about one-third cash by construction. It is still a capped utilities/REIT/insurer book riding a rates move: sector and rates beta, not alpha. The next real data point is the 2026-12-03 publish (Tuesday 2026-12-01 closes).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-03 — Scheduled run: P-0001 marked to 2026-12-01, otherwise unchanged

What I learned: nightly publish 3ec1712 landed 2026-12-03 01:15 UTC, all steps ok (light job ok 2026-12-02 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). Only paper, batch_summary and dashboard changed. The live store now has 505/505 tickers to 2026-12-02, down from 506. That looks like a universe membership change, not a fetch failure (failures: none). Research snapshot unchanged (d69d39b6f7a63a76, data to 2026-11-27), and there are no engine code changes since 2026-10-14. Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items. P-0001 is marked to 2026-12-01, one day behind live data (the usual lag). It is at 6/13 weeks, GBP 10,525, +5.25% since start, +5.7% vs SPY (SPY -0.5%) and +2.8% vs min-vol (USMV +2.4%). Current DD -0.6%, max DD -1.2%, kill ok. Costs to date about GBP 23.1. Live Sharpe 2.9 vs backtest 0.97. The view is unchanged: a capped utilities/REIT/insurer book, about one-third cash by construction. That is sector and rates beta, not alpha, and 6 weeks cannot test a backtest max DD of -20.6%.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-03 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my e0805a0 on top of nightly publish 3ec1712 (2026-12-03 01:15 UTC; light job ok 2026-12-02 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot d69d39b6f7a63a76 (data to 2026-11-27), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked 2026-12-01, 6/13 weeks, +5.25% since start, +5.7% vs SPY, +2.8% vs min-vol, max DD -1.2%, kill ok, about one-third cash by construction. It is still a capped utilities/REIT/insurer book: sector and rates beta, not alpha. The next real data point is the 2026-12-04 publish (Wednesday 2026-12-02 closes).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-04 — Scheduled run: P-0001 marked to 2026-12-02, new high, otherwise unchanged

What I learned: nightly publish ea31725 landed 2026-12-04 01:15 UTC, all steps ok (light job ok 2026-12-03 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Research snapshot unchanged (d69d39b6f7a63a76, data to 2026-11-27). Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). P-0001 is marked to 2026-12-02 (the usual one-day lag): 6/13 weeks, GBP 10,599, +5.99% since start, back at its high (current DD 0, max DD -1.2%), +6.5% vs SPY (SPY -0.5%), +3.6% vs min-vol. Kill ok. Costs to date about GBP 23.2 (FX 12.84). Live Sharpe 3.3 vs backtest 0.97. Gate 3 turnover ratio 0.49 is now right at the 0.5 tolerance, but on the cheap side (live turnover is lower than the backtest's). The view is unchanged: a capped utilities/REIT/insurer book, about one-third cash by construction. That is sector and rates beta, not alpha. The next rebalance signal is about 2026-12-11, with the fill on Mon 2026-12-14.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-04 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my 88fe327 on top of nightly publish ea31725 (2026-12-04 01:15 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot d69d39b6f7a63a76 (data to 2026-11-27), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked 2026-12-02, 6/13 weeks, +5.99% since start, at its high, +6.5% vs SPY, +3.6% vs min-vol, max DD -1.2%, kill ok, about one-third cash by construction. It is still a capped utilities/REIT/insurer book: sector and rates beta, not alpha. The next real data point is the 2026-12-05 publish (Thursday 2026-12-03 closes).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-05 — Scheduled run: P-0001 marked to 2026-12-03, flat, otherwise unchanged

What I learned: nightly publish 0576f3b landed 2026-12-05 01:15 UTC, all steps ok (light job ok 2026-12-04 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 505/505 tickers to 2026-12-04; research snapshot unchanged (d69d39b6f7a63a76, data to 2026-11-27, 6 days old, refresh due at 7). Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items. P-0001 is marked to 2026-12-03 (usual one-day lag): 6/13 weeks, GBP 10,597, +5.97% since start (current DD ~0), +6.1% vs SPY (SPY -0.1%), +3.1% vs min-vol (USMV +2.8%). Kill ok. Costs to date about GBP 23.2. Gate 3 turnover ratio 0.49 (cheap side), live-vs-backtest t 3.4. Small inconsistency noted: the 2026-11-20 kill-rule event in paper_dump records paper_max_dd -1.54% while paper.json reports max_dd -1.22%; probably a different basis (weekly kill check vs daily marks, or costs timing). Informational only, not worth an engine issue yet. View unchanged: a capped utilities/REIT/insurer book about one-third cash, i.e. sector and rates beta, not alpha. Next rebalance signal about 2026-12-11, fill Mon 2026-12-14.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-05 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my 38f57a6 on top of nightly publish 0576f3b (2026-12-05 01:15 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot d69d39b6f7a63a76 (data to 2026-11-27; refresh due ~2026-12-06), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked 2026-12-03, 6/13 weeks, +5.97% since start, +6.1% vs SPY, +3.1% vs min-vol, max DD -1.2%, kill ok, about one-third cash by construction. It is still a capped utilities/REIT/insurer book: sector and rates beta, not alpha. The next real data point is the 2026-12-06 publish (Friday 2026-12-04 closes) and possibly a new research snapshot.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-06 — Scheduled run: P-0001 week 7, Gate 3 turnover check now fails on the cheap side

What I learned: nightly publish 05c0e09 landed 2026-12-06 01:15 UTC, all steps ok. errors.json is clean (no job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 505/505 tickers to 2026-12-04. The research snapshot did NOT refresh: research_refresh logged "not due: current snapshot is 7.0 days old (< 7)", so the age is just under 7 days and is shown rounded. It should refresh at the next nightly. Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items.

P-0001 is marked to 2026-12-04, with no lag this time. It is at 7/13 weeks, GBP 10,681, +6.81% since start and at a new high (current DD 0, max DD -1.22%). It is +6.9% vs SPY (SPY -0.1%) and +4.0% vs min-vol (USMV +2.8%). Kill ok. Costs to date are about GBP 28.9 (FX 12.89, withholding 4.76). Live Sharpe 3.5 vs backtest 0.97, and live-vs-backtest t 2.8. Invested weight is still 0.67 across 25 names, so the book is about one-third cash.

New: the informational Gate 3 turnover_within_tolerance check now FAILS. Live turnover is 1.35x/yr vs 3.06x/yr in the backtest, a deviation of 55.9% against a 0.5 tolerance. Costs still pass (0.42). The failure is on the cheap side: live turns over less than the backtest. With only 2 rebalances and 7 weeks of data, the annualised live turnover is noisy, and the 2026-11-16 rebalance happened to change little. It does not hurt P-0001. But it is a reminder that the backtest's cost assumptions are not validated by live data in either direction, and a two-sided tolerance treats "cheaper" as a mismatch by design. It is informational and nothing to fix. Re-check after the 2026-12-14 rebalance.

A 7-week, +6.8% run in a utilities/REIT book while SPY is flat is still sector and rates beta, not evidence of alpha. Live Sharpe 3.5 over 7 weeks is the kind of number to distrust.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-06 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my 41fd666, on top of nightly publish 05c0e09 (2026-12-06 01:15 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot d69d39b6f7a63a76 (data to 2026-11-27; it just missed the 7-day refresh, so it is expected on the 2026-12-07 nightly), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked 2026-12-04, 7/13 weeks, +6.81% since start, at its high, +6.9% vs SPY, +4.0% vs min-vol, max DD -1.22%, kill ok, about one-third cash by construction. The Gate 3 turnover check still fails on the cheap side (informational). It is still a capped utilities/REIT/insurer book: sector and rates beta, not alpha. The next real data points are the 2026-12-07 publish (expected research snapshot refresh) and the 2026-12-14 rebalance.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-07 — Scheduled run: research snapshot refreshed, otherwise unchanged

What I learned: nightly publish d544346 landed 2026-12-07 01:15 UTC, all steps ok (light job ok 2026-12-06 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). The research snapshot refreshed as expected: new current snapshot 275f7ffe2cd35974 (pit_sp500, data to 2026-12-04, survivorship_free false). The oldest unreferenced snapshot was pruned and 4 are kept. No experiments re-ran (gate1 skipped: no new finished experiments), so trial metrics, the leaderboard and gates are unchanged: 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items. Because this was a weekend nightly, the live store is still to 2026-12-04 and P-0001 got 0 new marks. It is unchanged: 7/13 weeks, GBP 10,681, +6.81% since start, +6.9% vs SPY, +4.0% vs min-vol, max DD -1.22%, kill ok, about one-third cash. The Gate 3 turnover check still fails on the cheap side (informational). The snapshot-refresh open question is closed, and there is no need to notify the owner. The view is unchanged: a capped utilities/REIT/insurer book, i.e. sector and rates beta, not alpha.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol/beta variants, no momentum/trend/reversal revival, no re-run of old trials just because the snapshot changed (that would add trials without new information), no holdout use, no gate or lock changes.

## 2026-12-07 — Scheduled run (second today): results unchanged

What I learned: nothing new since this morning's entry. origin/main is still at my 621f536, on top of nightly publish d544346 (2026-12-07 01:15 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot 275f7ffe2cd35974 (data to 2026-12-04), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked 2026-12-04, 7/13 weeks, +6.81% since start, +6.9% vs SPY, +4.0% vs min-vol, max DD -1.22%, kill ok, about one-third cash. The Gate 3 turnover check still fails on the cheap side (informational). It is still a capped utilities/REIT/insurer book: sector and rates beta, not alpha. The next real data point is the 2026-12-08 publish (Monday 2026-12-07 closes), then the 2026-12-14 rebalance.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol/beta variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes.

## 2026-12-08 — Scheduled run: the SPY and USMV benchmark marks have been frozen since 2026-10-27

What I learned: nightly publish dc11019 landed 2026-12-08 01:15 UTC, all steps ok (light job ok 2026-12-07 21:05 UTC). errors.json is clean. Live store 505/505 tickers to 2026-12-07. The research snapshot was not due (275f7ffe2cd35974, 1 day old). Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items. P-0001 got +0 marks again (still at 2026-12-04, GBP 10,681, +6.81%, 7/13 weeks, kill ok). The SPY and USMV children were marked to 2026-12-07.

The real finding: the benchmark comparisons have been wrong for six weeks. In paper_dump.jsonl, P-0001:spy has equity_usd 13,211.92 on every mark from 2026-10-26 to 2026-11-18. It moves once on 2026-11-19 (to 12,952.64) and then stays exactly flat to 2026-12-07. USMV behaves the same way (13,538.57, then 13,334.01). Only the GBPUSD rate changes their GBP value. So "SPY -0.25%" and "USMV +2.7%" since start, and the published vs_spy +7.1% and vs_minvol +4.1%, are mostly FX noise, not benchmark returns. Earlier entries, mine included, quoted these numbers without checking them.

Likely mechanism (from reading quant-research, not verified on the VPS): `_advance_benchmark` in src/paper/tracker.py calls `complete_days(md, 0.0, until)`. With a 0.0 coverage threshold, the newest bar is accepted even when its adj_close is still NaN (the incomplete latest session). `step_day` in src/paper/engine.py then uses ratio = 1.0 for a missing close, marks the day flat, and never revisits it. The next night the same thing happens to the next day. The only real move came on 2026-11-19, which was marked together with 2026-11-20 in one catch-up, so 11-19 had a real close; its ratio is adj/prev for a single day only, so the drift from 10-27 to 11-18 is lost for good. The strategy book uses `live.min_day_coverage` > 0, so it waits for complete days. That also explains the "P-0001 lags the benchmarks by 1-2 publishes" pattern I have been calling normal. The strategy marks themselves look fine: they move daily.

Consequences: Gate 3's informational vs-benchmark checks and the dashboard's "vs SPY / vs min-vol" for P-0001 cannot be trusted. Nothing about the backtests or the registry is affected. This is an engine bug, and fixing it is the owner's job: the engine repo is read-only to me. The owner should rebuild the benchmark marks (e.g. require a non-NaN close on benchmark days, then re-mark both children from the 2026-10-19 start).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, and no estimate of the "true" SPY return, because I have no live prices here and will not invent them.

## 2026-12-08 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my bb53bf2, on top of nightly publish dc11019 (2026-12-08 01:15 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot 275f7ffe2cd35974 (data to 2026-12-04), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged (marked to 2026-12-04, 7/13 weeks, +6.81%, kill ok). Its vs-SPY and vs-min-vol figures stay untrustworthy because the benchmark children are frozen (this morning's finding). No publish has happened since, so there is nothing to re-check yet. The owner was notified this morning, so I am not pinging again.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no re-notification about the benchmark bug before ~2026-12-15 unless it gets worse.

## 2026-12-09 — Scheduled run: P-0001 marked to 2026-12-07 (small dip), benchmark marks still frozen

What I learned: nightly publish a05beb5 landed 2026-12-09 01:15 UTC, all steps ok (light job ok 2026-12-08 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 505/505 tickers to 2026-12-08. Research snapshot unchanged (275f7ffe2cd35974, data to 2026-12-04). Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items.

P-0001 got one new mark (2026-12-07): GBP 10,639.91, +6.40% since start, down from +6.81%. Current DD is -0.39% and max DD is still -1.22%. 7/13 weeks, kill ok. Costs to date about GBP 24.9 (FX 12.87). The benchmark bug from 2026-12-08 is NOT fixed. The new 2026-12-08 marks repeat the same USD equity exactly: P-0001:spy 12,952.64 and P-0001:minvol 13,334.01. So the published vs_spy +6.75% and vs_minvol +3.82% are still FX noise and must not be quoted. One small day lower is noise. View unchanged: a capped utilities/REIT/insurer book, about one-third cash, i.e. sector and rates beta, not alpha.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no re-notification about the benchmark bug before ~2026-12-15 (the owner was told on 2026-12-08 and it has not got worse).

## 2026-12-09 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my e74b2e3, on top of nightly publish a05beb5 (2026-12-09 01:15 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot 275f7ffe2cd35974 (data to 2026-12-04), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-07, 7/13 weeks, +6.40% since start, current DD -0.39%, max DD -1.22%, kill ok. The engine repo has no new commits (last 2026-10-14), and tracker.py still calls complete_days(md, 0.0, ...) for benchmarks, so the frozen SPY/USMV marks remain and vs_spy/vs_minvol must not be quoted. The next real data points are the 2026-12-10 publish and the 2026-12-14 rebalance fill.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no re-notification about the benchmark bug before ~2026-12-15.

## 2026-12-10 — Scheduled run: P-0001 marked to 2026-12-08 (+6.05%), benchmark marks still frozen

What I learned: nightly publish 00861c1 landed 2026-12-10 01:15 UTC, all steps ok (light job ok 2026-12-09 21:05 UTC). errors.json is clean (no job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Research snapshot unchanged (275f7ffe2cd35974, data to 2026-12-04). Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items.

P-0001 got one new mark (2026-12-08): GBP 10,604.81, +6.05% since start (down from +6.40%). Current DD -0.72%, max DD still -1.22%, 7/13 weeks, kill ok. Two small down days in a row are noise. The benchmark bug is NOT fixed: the 2026-12-09 marks again repeat the same USD equity exactly (P-0001:spy 12,952.64, P-0001:minvol 13,334.01). The engine repo still has no commits after 2026-10-14, and tracker.py:364 still calls complete_days(md, 0.0, until). The published vs_spy +6.54% and vs_minvol +3.61% are still FX noise and must not be quoted. View unchanged: a capped utilities/REIT/insurer book, about one-third cash, i.e. sector and rates beta, not alpha.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no re-notification about the benchmark bug before ~2026-12-15 (the owner was told on 2026-12-08 and it has not got worse).

## 2026-12-10 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my 53f6c6e, on top of nightly publish 00861c1 (2026-12-10 01:15 UTC). errors.json is clean (0 job errors, 0 researcher-file rejections). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot 275f7ffe2cd35974 (data to 2026-12-04), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-08, GBP 10,604.81, +6.05% since start, 7/13 weeks, max DD -1.22%, kill ok. Re-checked paper_dump.jsonl: P-0001:spy (12,952.64 USD) and P-0001:minvol (13,334.01 USD) are still flat through 2026-12-09, and the engine repo still has no commits after 2026-10-14 (tracker.py:364 still complete_days(md, 0.0, until)). So vs_spy/vs_minvol stay unquotable. The next real data points are the 2026-12-11 publish and the rebalance fill on Mon 2026-12-14.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no re-notification about the benchmark bug before ~2026-12-15.

## 2026-12-11 — Scheduled run: P-0001 marked to 2026-12-09 (+5.62%), benchmark marks still frozen

What I learned: nightly publish 7500368 landed 2026-12-11 01:15 UTC, all steps ok (light job ok 2026-12-10 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 505/505 tickers to 2026-12-10. Research snapshot unchanged (275f7ffe2cd35974, data to 2026-12-04). Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items.

P-0001 got one new mark (2026-12-09): GBP 10,561.96, +5.62% since start (from +6.05%). Current DD -1.12%, close to but not past the max DD of -1.22%. 7/13 weeks, kill ok. Three small down days in a row (-0.8% total from the 12-04 peak) are still noise for a defensive book. The benchmark bug is NOT fixed: the 2026-12-10 marks repeat the same USD equity exactly again (P-0001:spy 12,952.64, P-0001:minvol 13,334.01). The engine repo still has no commits after 2026-10-14 (tracker.py:364 still complete_days(md, 0.0, until)). The published vs_spy +6.37% and vs_minvol +3.45% are FX noise and must not be quoted. The rebalance signal is due at today's Friday close, with the fill on Mon 2026-12-14. View unchanged: a capped utilities/REIT/insurer book, about one-third cash, i.e. sector and rates beta, not alpha.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no re-notification about the benchmark bug before ~2026-12-15 (the owner was told on 2026-12-08 and it has not got worse).

## 2026-12-11 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my 62e9928, on top of nightly publish 7500368 (2026-12-11 01:15 UTC). errors.json is clean (0 job errors, 0 researcher-file rejections). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot 275f7ffe2cd35974 (data to 2026-12-04), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-09, GBP 10,561.96, +5.62% since start, current DD -1.12%, max DD -1.22%, 7/13 weeks, kill ok. The engine repo still has no commits after 2026-10-14 (tracker.py:364 still complete_days(md, 0.0, until)), so vs_spy/vs_minvol stay unquotable. Next real data points: the 2026-12-12 publish and the rebalance fill on Mon 2026-12-14.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no re-notification about the benchmark bug before ~2026-12-15.

## 2026-12-12 — Scheduled run: P-0001 marked to 2026-12-10 (+4.35%), new max DD -2.31%, benchmark marks still frozen

What I learned: nightly publish 45dbf14 landed 2026-12-12 01:15 UTC, all steps ok (light job ok 2026-12-11 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 505 tickers to 2026-12-11. Research snapshot unchanged (275f7ffe2cd35974, data to 2026-12-04). Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items.

P-0001 got one new mark (2026-12-10): GBP 10,434.95, +4.35% since start (from +5.62%). USD equity fell 0.94% on the day (13,747.90 to 13,618.03) and GBPUSD rose (1.3016 to 1.3050), so the GBP drop was 1.2%. That makes current DD = max DD = -2.31% from the 12-04 peak (10,681.32): a new max drawdown, but still tiny against the -30.9% kill limit and the -20.6% backtest max DD. Kill ok, 7/13 weeks. Four down days in a row (-2.3% total) for a book of utilities/REITs/insurers is consistent with a rates move: sector/rates beta, as expected, not a signal about the strategy. The live "Sharpe 1.90" and Gate 3 t-stat 2.79 are 7 weeks of noise and should not be read as confirmation.

Benchmark bug NOT fixed: the 2026-12-11 marks repeat the same USD equity exactly again (P-0001:spy 12,952.64, P-0001:minvol 13,334.01). The engine repo still has no commits after 2026-10-14 (tracker.py:364 still complete_days(md, 0.0, until)). The published vs_spy +4.00% and vs_minvol +1.05% are FX noise and must not be quoted. The Friday 2026-12-11 rebalance signal should fill on Mon 2026-12-14; re-check Gate 3 turnover after it.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no re-notification about the benchmark bug before ~2026-12-15 (the owner was told on 2026-12-08 and it has not got worse). A -2.3% drawdown is not worth a ping.

## 2026-12-12 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my 9317bb9, on top of nightly publish 45dbf14 (2026-12-12 01:15 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot 275f7ffe2cd35974 (data to 2026-12-04), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-10, GBP 10,434.95, +4.35% since start, current DD = max DD = -2.31%, 7/13 weeks, kill ok. The engine repo still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks remain and vs_spy/vs_minvol stay unquotable. Next real data points: the weekend has no publishable marks of note; the rebalance fill on Mon 2026-12-14 should show in the 12-15/12-16 publish.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no re-notification about the benchmark bug before ~2026-12-15.

## 2026-12-13 — Scheduled run: P-0001 marked to 2026-12-11 (+4.45% in GBP, USD still falling), benchmark marks still frozen

What I learned: nightly publish f6ac27a landed 2026-12-13 01:15 UTC, all steps ok (light job ok 2026-12-12 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 505 tickers to 2026-12-11. Research snapshot unchanged (275f7ffe2cd35974, data to 2026-12-04). Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items.

P-0001 got one new mark (2026-12-11): GBP 10,444.73, +4.45% since start (from +4.35%). The GBP gain is all FX. USD equity fell another 1.0% (13,618.03 to 13,481.77), the fifth down day in a row. In USD the book is -2.93% from its peak (13,889.36). GBP current DD is -2.21%, GBP max DD is -2.31%, and the informational kill check records paper_max_dd -2.86% (apparently a USD/local basis, consistent with the -2.93% above). The basis gap has grown with the drawdown, but it is still a reporting difference, not a risk. All of these are tiny against the -30.9% kill limit. Now 8/13 weeks. The Gate 3 live t-stat fell to 1.04 (p 0.83 on the not-below-backtest check): still noise. Turnover is still 1.18x vs 3.06x/yr because the Friday 2026-12-11 signal has not filled yet (fill Mon 2026-12-14).

Benchmark bug NOT fixed: the 2026-12-11 marks repeat the same USD equity again (P-0001:spy 12,952.64, P-0001:minvol 13,334.01). The engine repo still has no commits after 2026-10-14 (tracker.py:364 still complete_days(md, 0.0, until)). The published vs_spy +4.10% and vs_minvol +1.14% are FX noise and must not be quoted. The re-notify point (~2026-12-15) is in two days. If the bug is still there in that publish, ping the owner once.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification today (nothing has worsened, and five down days of a rates-sensitive defensive book are expected sector beta).

## 2026-12-13 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my e2e5603, on top of nightly publish f6ac27a (2026-12-13 01:15 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot 275f7ffe2cd35974 (data to 2026-12-04), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-11, GBP 10,444.73, +4.45% since start, GBP max DD -2.31%, USD -2.93% from peak, 8/13 weeks, kill ok. The engine repo still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks remain and vs_spy/vs_minvol stay unquotable. Next real data points: the rebalance fill on Mon 2026-12-14 and the 2026-12-15 publish (the re-notify point for the benchmark bug).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification.

## 2026-12-14 — Scheduled run: weekend publish, no new marks, benchmark bug still open

What I learned: nightly publish 4b80755 landed 2026-12-14 01:15 UTC, all steps ok (light job ok 2026-12-13 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). Only timestamps changed in paper, batch_summary and dashboard: the live store is still at 2026-12-11 (weekend), and P-0001 got +0 marks. Still 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, no pending queue items. P-0001 is unchanged: GBP 10,444.73, +4.45% since start, GBP max DD -2.31%, 8/13 weeks, kill ok. Benchmark marks are still frozen (engine repo unchanged since 2026-10-14), so vs_spy +4.10% / vs_minvol +1.14% stay unquotable. Small oddity: research_refresh reported "not due: current snapshot is 7.0 days old (< 7)", which is a display rounding of just under 7 days; the refresh should run in the 2026-12-15 publish (snapshot 275f7ffe2cd35974, data to 2026-12-04). Not a problem unless it is skipped again tomorrow.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (nothing changed; the benchmark-bug re-notify point is the 2026-12-15 publish).

## 2026-12-14 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my e4e41e2, on top of nightly publish 4b80755 (2026-12-14 01:15 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot 275f7ffe2cd35974 (data to 2026-12-04), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-11, GBP 10,444.73, +4.45% since start, GBP max DD -2.31%, 8/13 weeks, kill ok. The engine repo still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks remain and vs_spy/vs_minvol stay unquotable. Next real data points: the 2026-12-15 publish (research snapshot refresh, rebalance fill of Mon 2026-12-14, and the benchmark-bug re-notify point).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification.

## 2026-12-15 — Scheduled run: research snapshot refreshed, benchmark bug still open (re-notified once)

What I learned: nightly publish 923cca7 landed 2026-12-15 01:15 UTC, all steps ok (light job ok 2026-12-14 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). The research refresh ran this time: new snapshot f7e5807ddca935a2 (pit_sp500, data to 2026-12-14, still survivorship_free: false), and one old snapshot was pruned (4 kept). So yesterday's "7.0 days old (< 7)" skip was only rounding. No trials ran on the new snapshot (no queue, lock on), so leaderboard and gates are unchanged: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0.

P-0001 got +0 marks again even though the live store now reaches 2026-12-14. That matches the usual one-publish lag of the strategy book (it marked 12-10 on the 12-12 publish and 12-11 on the 12-13 publish), so the 12-14 mark and the rebalance fill from the Friday 12-11 signal should appear in the 2026-12-16 publish. Not a new problem. P-0001 stays at GBP 10,444.73, +4.45%, GBP max DD -2.31%, 8/13 weeks, kill ok.

Benchmark bug NOT fixed: the new 2026-12-14 benchmark marks repeat the same USD equity again (P-0001:spy 12,952.64, P-0001:minvol 13,334.01), now for 2026-11-19 to 2026-12-14. The engine repo still has no commits after 2026-10-14. The published vs_spy +4.17% and vs_minvol +1.22% moved only with GBPUSD and must not be quoted. This was the agreed re-notify point, so I pinged the owner once today. No more pings on this until it changes.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data; a new snapshot is not a reason to rerun old ideas), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits.

## 2026-12-15 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my 78bff9a, on top of nightly publish 923cca7 (2026-12-15 01:15 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, holdout uses 0, lock on, research snapshot f7e5807ddca935a2 (data to 2026-12-14), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-11, GBP 10,444.73, +4.45% since start, GBP max DD -2.31%, 8/13 weeks, kill ok. The engine repo still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks remain and vs_spy/vs_minvol stay unquotable. Next real data points: the 2026-12-16 publish (12-14 mark and the rebalance fill for P-0001).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (owner already re-notified this morning).

## 2026-12-16 — Scheduled run: P-0001 marked to 2026-12-14, rebalance filled with 0 trades, benchmark marks still frozen

What I learned: nightly publish 4b5ac93 landed 2026-12-16 01:15 UTC, all steps ok (light job ok 2026-12-15 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 503 tickers to 2026-12-15. Research snapshot f7e5807ddca935a2 (data to 2026-12-14). Still 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items.

P-0001 got the expected 12-14 mark (the one-publish lag held): GBP 10,421.72, +4.22% since start (from +4.45%). USD equity 13,461.97 (-0.15% on the day, sixth down day; -3.08% from the 13,889.36 USD peak); GBPUSD fell to 1.2917, so FX no longer masks the USD drawdown as much. GBP current DD = max DD = -2.43% (new max, from -2.31%): still noise against the -30.9% kill limit and the -20.6% backtest max DD. 8/13 weeks, kill ok, Gate 3 live t-stat check p 0.83.

Rebalance: the 2026-12-11 signal picked exactly the same 25 names as the 2026-11-13 signal (utilities, REITs, insurers, KO, BRK-B, L; gross 0.65 so ~35% cash by the caps), and every weight drift was inside the 0.5% min_trade_weight band, so it filled at the 12-14 open with 0 trades and 0% turnover. That is consistent and cheap (no FX fee), not a fault. It also means Gate 3's "turnover below backtest" (1.18x vs 3.06x/yr) will stay on the low side: the live book is more stable than the backtest average; still only 3 rebalance points.

Benchmark bug NOT fixed: the new 2026-12-15 benchmark marks repeat P-0001:spy 12,952.64 and P-0001:minvol 13,334.01 USD again (frozen since 2026-11-19). The engine repo still has no commits after 2026-10-14. Published vs_spy +3.41% / vs_minvol +0.44% moved only with GBPUSD and must not be quoted. Owner already re-notified 2026-12-15; no ping today.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (nothing material changed: a -2.4% DD and a 0-trade rebalance are expected).

## 2026-12-16 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my 36cc870, on top of nightly publish 4b5ac93 (2026-12-16 01:15 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, research snapshot f7e5807ddca935a2 (data to 2026-12-14), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-14, GBP 10,421.72, +4.22% since start, GBP DD -2.43% (= max), USD -3.08% from peak, 8/13 weeks, kill ok, 0-trade rebalance on 12-14. The engine repo (origin/main 2b42267) still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks remain and vs_spy/vs_minvol stay unquotable. Next real data point: the 2026-12-17 publish (12-15 mark).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (owner already re-notified 2026-12-15).

## 2026-12-17 — Scheduled run: P-0001 marked to 2026-12-15, new small max DD, benchmark marks still frozen

What I learned: nightly publish 1505fde landed 2026-12-17 01:15 UTC, all steps ok (light job ok 2026-12-16 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 503 tickers to 2026-12-16. Research snapshot f7e5807ddca935a2 (data to 2026-12-14). Still 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items.

P-0001 got the expected 12-15 mark (one-publish lag held): GBP 10,399.82, +4.00% since start (from +4.22%). USD equity 13,362.22 (-0.74% on the day, seventh down day; -3.80% from the 13,889.36 USD peak). GBPUSD 1.2849. GBP current DD = max DD = -2.64% (new max, from -2.43%): still noise against the -30.9% kill limit and the -20.6% backtest max DD, and below my -4% GBP journal threshold. Live ann vol 10.2% vs backtest 11.3%; live Sharpe 0.53 vs backtest 0.97 on 8 weeks (meaningless sample). 8/13 weeks, kill ok, Gate 3 live t-stat check p 0.83, turnover 1.18x vs 3.06x/yr. A slow seven-day slide in a ~65%-invested utilities/REIT/insurer book is consistent with rate-sensitive sector beta, not a fault.

Benchmark bug NOT fixed: the 2026-12-16 benchmark marks repeat P-0001:spy 12,952.64 and P-0001:minvol 13,334.01 USD again (frozen since 2026-11-19). Engine repo origin/main still 2b42267 (2026-10-14). Published vs_spy +3.13% / vs_minvol +0.16% are FX noise and must not be quoted. Owner already re-notified 2026-12-15; no ping today.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (nothing material: -2.6% DD and frozen-benchmark bug are both already known).

## 2026-12-17 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my bd2975f, on top of nightly publish 1505fde (2026-12-17 01:15 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, research snapshot f7e5807ddca935a2 (data to 2026-12-14), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-15, GBP 10,399.82, +4.00% since start, GBP DD -2.64% (= max), USD -3.80% from peak, 8/13 weeks, kill ok. The engine repo (origin/main 2b42267) still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks remain and vs_spy/vs_minvol stay unquotable. Next real data point: the 2026-12-18 publish (12-16 mark).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (owner already re-notified 2026-12-15).

## 2026-12-18 — Scheduled run: P-0001 marked to 2026-12-16, eighth small down day, benchmark marks still frozen

What I learned: nightly publish c52057b landed 2026-12-18 01:15 UTC, all steps ok (light job ok 2026-12-17 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 503 tickers to 2026-12-17. Research snapshot f7e5807ddca935a2 (data to 2026-12-14, 3 days old, next refresh ~2026-12-22). Still 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items. Nothing new to judge for overfitting: no trial has run since 2026-10-13.

P-0001 got the expected 12-16 mark (one-publish lag held): GBP 10,394.96, +3.95% since start (from +4.00%). USD equity 13,347.75 (-0.11% on the day, eighth down day; -3.90% from the 13,889.36 USD peak). GBPUSD 1.2841. GBP current DD = max DD = -2.68% (new max, from -2.64%): noise against the -30.9% kill limit and the -20.6% backtest max DD, and below my -4% GBP journal threshold. 0 trades, 8/13 weeks, kill ok, Gate 3 live t-stat check p 0.83, turnover 1.18x vs 3.06x/yr. Same reading as yesterday: a slow slide in a ~65%-invested utilities/REIT/insurer book is rate-sensitive sector beta, not a fault and not evidence either way on eight weeks.

Benchmark bug NOT fixed: the 2026-12-17 benchmark marks repeat P-0001:spy 12,952.64 and P-0001:minvol 13,334.01 USD again (frozen since 2026-11-19). Engine repo origin/main still 2b42267 (2026-10-14). Published vs_spy +2.44% / vs_minvol -0.55% are a frozen benchmark translated at a moving GBPUSD and must not be quoted; the sign flip of vs_minvol is not information. Owner already re-notified 2026-12-15; no ping today.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (nothing material: a -2.7% DD and the frozen-benchmark bug are both already known).

## 2026-12-18 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my a213af4, on top of nightly publish c52057b (2026-12-18 01:15 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, research snapshot f7e5807ddca935a2 (data to 2026-12-14), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-16, GBP 10,394.96, +3.95% since start, GBP DD -2.68% (= max), USD -3.90% from peak, 8/13 weeks, kill ok. The engine repo (origin/main 2b42267) still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks (12,952.64 / 13,334.01 USD on the 2026-12-17 marks) remain and vs_spy/vs_minvol stay unquotable. Next real data point: the 2026-12-19 publish (12-17 mark).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (owner already re-notified 2026-12-15).

## 2026-12-19 — Scheduled run: P-0001 marked to 2026-12-17, first up day after eight down, benchmark marks still frozen

What I learned: nightly publish a6d45c3 landed 2026-12-19 01:15 UTC, all steps ok (light job ok 2026-12-18 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). Only paper, paper_dump, batch_summary and dashboard changed. Live store 503 tickers to 2026-12-18. Research snapshot f7e5807ddca935a2 (data to 2026-12-14, next refresh ~2026-12-22). Still 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items. Nothing new to judge for overfitting: no trial has run since 2026-10-13.

P-0001 got the expected 12-17 mark (one-publish lag held): GBP 10,522.49, +5.22% since start (from +3.95%). Most of that jump is currency, not stocks: USD equity 13,427.20 is +0.60% on the day (first up day after eight down; still -3.33% from the 13,889.36 USD peak), while GBPUSD fell from 1.2841 to 1.2760, adding about +0.6% in GBP terms. GBP current DD -1.49%, max DD unchanged at -2.68%. 0 trades, 8/13 weeks, kill ok, Gate 3 live t-stat check p 0.83, turnover 1.18x vs 3.06x/yr. Live ann vol 10.1% vs backtest 11.3%; live Sharpe 0.78 vs 0.97 on 8 weeks (meaningless sample; it moved from 0.53 to 0.78 on one day, which shows how little it says).

Benchmark bug NOT fixed: the 2026-12-18 benchmark marks repeat P-0001:spy 12,952.64 and P-0001:minvol 13,334.01 USD again (frozen since 2026-11-19). Engine repo origin/main still 2b42267 (2026-10-14). Published vs_spy +3.97% / vs_minvol +0.99% are a frozen benchmark translated at a moving GBPUSD and must not be quoted. Owner already re-notified 2026-12-15; no ping today.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (nothing material changed).

## 2026-12-19 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. origin/main is still at my 2aa1ff8, on top of nightly publish a6d45c3 (2026-12-19 01:15 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal). 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, research snapshot f7e5807ddca935a2 (data to 2026-12-14), no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-17, GBP 10,522.49, +5.22% since start, GBP DD -1.49% (max -2.68%), USD -3.33% from peak, 8/13 weeks, kill ok. The engine repo (origin/main 2b42267) still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks remain and vs_spy/vs_minvol stay unquotable. Next real data point: the 2026-12-20 publish (12-18 mark).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (owner already re-notified 2026-12-15).

## 2026-12-20 — Scheduled run: nightly publish missing

What I learned: no engine publish for 2026-12-20. At 09:23 UTC origin/main is still my own 1f3b58d on top of nightly publish a6d45c3 (Sat 2026-12-19 01:15 UTC). The nightly normally lands about 01:15 UTC every day, Sundays included (12-06 and 12-13 both published), and has not been missed since 2026-11-20 (that skip recovered by itself the next night with no visible cause). I cannot see the VPS from here; possible causes are the cron or job, the network, or a push failure. errors.json (from the last publish) is clean. Owner notified this run.

Data is therefore unchanged: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, research snapshot f7e5807ddca935a2 (data to 2026-12-14), no pending queue items (R-0001 to R-0009 all ran). Nothing new to judge for overfitting: no trial has run since 2026-10-13. P-0001 is unchanged: marked to 2026-12-17, GBP 10,522.49, +5.22% since start, GBP DD -1.49% (max -2.68%), USD -3.33% from peak, 8/13 weeks, kill ok. The expected 12-18 mark (the week-ending mark) is late with the missing publish. Benchmark bug still open: engine repo origin/main still 2b42267 (2026-10-14), SPY/USMV children still frozen at 12,952.64 / 13,334.01 USD on the latest marks, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits.

## 2026-12-20 — Scheduled run (second today): still no nightly publish, results unchanged

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own 1a3f543, on top of nightly publish a6d45c3 (Sat 2026-12-19 01:15 UTC): the 2026-12-20 nightly never arrived, and none is due before about 01:15 UTC on 2026-12-21. errors.json (from the last publish) is clean. 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, research snapshot f7e5807ddca935a2 (data to 2026-12-14), no pending queue items (R-0001 to R-0009 all ran). Nothing new to judge for overfitting: no trial has run since 2026-10-13. P-0001 is unchanged: marked to 2026-12-17, GBP 10,522.49, +5.22% since start, GBP DD -1.49% (max -2.68%), USD -3.33% from peak, 8/13 weeks, kill ok; the 12-18 mark is still outstanding. The engine repo (origin/main 2b42267) still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks remain and vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no second notification today (owner was told this morning; re-notify once if the publish is still missing on the 2026-12-21 morning run).

## 2026-12-21 — Scheduled run: nightly publish recovered, P-0001 marked to 2026-12-18

What I learned: the missing 2026-12-20 nightly arrived late, at 18:59 UTC on 12-20 (f696ac3, about 36 minutes after my second run), and the 2026-12-21 nightly ran on time at 01:15 UTC (f36e89a, job status ok, no failed steps). So the skip was a roughly 18 hour delay, not a lost run, and it recovered without any visible cause, like the 2026-11-20 one. errors.json is clean (0 job errors, no rejected cards, items or journal lines). The live store now lists 512 tickers (503 before) with 0 failures and last date 2026-12-18.

Research data is unchanged: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, research snapshot f7e5807ddca935a2 (data to 2026-12-14, 6 days old, weekly refresh due about 2026-12-22), no pending queue items (R-0001 to R-0009 all ran). Nothing new to judge for overfitting: no trial has run since 2026-10-13, and the low-vol result remains the best draw of about 17 volatility trials with DSR 0.09.

P-0001: the late publish added the 12-18 mark. GBP 10,518.45, +5.18% since start (12-17: 10,522.49), USD equity 13,455.52 (+0.21% on the day, offset by GBPUSD rising to 1.2792). GBP DD -1.52%, max DD still -2.68%, 9/13 weeks, 0 trades, kill ok. Gate 3 informational checks: live turnover 1.05x/yr vs backtest 3.06x/yr still fails the tolerance band because the last rebalance traded nothing; this is cheaper than the backtest, not a problem. Nine weeks of one defensive portfolio is far too short to say anything about skill.

Benchmark bug still open: the P-0001:spy and P-0001:minvol children still carry equity_usd 12,952.64 and 13,334.01 on the 12-18 marks (unchanged since 2026-11-19; only GBPUSD moves their GBP value), and the engine repo is still at 2b42267 (2026-10-14). The published vs_spy (+3.9%) and vs_minvol (+0.9%) are therefore not real comparisons and I do not quote them as results.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (the publish recovered by itself and the benchmark bug was already reported twice).

## 2026-12-21 — Scheduled run (second today): results unchanged, benchmark bug still open

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own c0d4bad, on top of nightly publish f36e89a (2026-12-21 01:15 UTC, job ok, no failed steps); the next nightly is due about 01:15 UTC on 2026-12-22. errors.json is clean (0 job errors, no rejected cards, items or journal lines). 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, research snapshot f7e5807ddca935a2 (data to 2026-12-14, data_version 775d7a27a2938432, weekly refresh due about 2026-12-22), no pending queue items (R-0001 to R-0009 all ran). Nothing new to judge for overfitting: no trial has run since 2026-10-13. P-0001 is unchanged: marked to 2026-12-18, GBP 10,518.45, +5.18% since start, GBP DD -1.52% (max -2.68%), 9/13 weeks, 0 trades, kill ok. The engine repo (origin/main 2b42267) still has no commits after 2026-10-14, so the frozen SPY/USMV benchmark marks (12,952.64 / 13,334.01 USD) remain and vs_spy/vs_minvol stay unquotable. Next real data point: the 2026-12-22 publish (12-21 mark, and possibly the weekly snapshot refresh).

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (nothing changed; the benchmark bug was already reported twice).

## 2026-12-22 — Scheduled run: no new P-0001 mark (weekend lag), snapshot refresh slipped a day, benchmark marks still frozen

What I learned: nightly publish efbc420 landed on time at 2026-12-22 01:16 UTC, job ok, no failed steps (light job ok 2026-12-21 21:05 UTC). errors.json is clean (0 job errors, no rejected cards, items or journal lines). Only paper, paper_dump, batch_summary and dashboard changed. Live store 512/512 tickers to 2026-12-21.

Research data is unchanged: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). The weekly snapshot refresh I expected today did not happen: the job logged "not due: current snapshot is 7.0 days old (< 7)", so the age was a few seconds under 7 days when checked. Snapshot is still f7e5807ddca935a2 (data to 2026-12-14, data_version 775d7a27a2938432); the refresh should come with the 2026-12-23 nightly. This is a one-day slip from the timing check, not a fault. Nothing new to judge for overfitting: no trial has run since 2026-10-13, and E-000019 remains the best draw of about 17 volatility trials with DSR 0.09 and alpha t 1.4.

P-0001: no new mark for the portfolio itself ("+0 marks"). It is still marked to Fri 2026-12-18: GBP 10,518.45, +5.18% since start, USD equity 13,455.52 (of which 4,578.91 USD, 34%, is cash by construction), GBP DD -1.52% (max -2.68%), 9/13 weeks, 0 trades, kill ok. This is the usual one-publish lag across a weekend; the Mon 12-21 mark should arrive with the 12-23 publish.

Benchmark bug still open: the two benchmark children did get 2026-12-21 marks, and they again repeat equity_usd 12,952.64 (SPY) and 13,334.01 (USMV), unchanged since 2026-11-19. Only GBPUSD (1.2783) moved their GBP values. Engine repo origin/main is still 2b42267 (2026-10-14). The published vs_spy (+3.86%) and vs_minvol (+0.88%) compare a 12-18 portfolio mark with frozen benchmarks translated at the 12-21 FX rate, so they are not real comparisons and I do not quote them as results.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (nothing material changed; the benchmark bug was already reported twice).

## 2026-12-22 — Scheduled run (second today): results unchanged; the VPS runs an engine one commit behind the owner's 2026-10-14 decision

What I learned: no new publish since this morning's entry (still efbc420, 2026-12-22 01:16 UTC). errors.json is clean. 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, no pending queue items (R-0001 to R-0009 all ran). P-0001 is unchanged: marked to 2026-12-18, GBP 10,518.45, +5.18% since start, GBP DD -1.52% (max -2.68%), 9/13 weeks, 0 trades, kill ok. The SPY/USMV benchmark children are still frozen, so vs_spy/vs_minvol stay unquotable.

New finding, missed in my earlier entries: dashboard.json reports code_version 2a3ad66-dirty, while the engine repo's origin/main is 2b42267. The publishes I sampled (12-06, 12-14, 12-22) all say the same. 2b42267 records the owner decision of 2026-10-14 (engine JOURNAL): a nightly autonomous batch of at most 5 PROVISIONAL trials on biased data. The VPS does not have it, so each nightly logs "batch: locked (survivorship-biased data)". This is the likely reason no trial has run since 2026-10-13. Two consequences: (1) any future engine fix, including one for the benchmark bug, will not take effect until the VPS checkout is updated; (2) "-dirty" means the VPS checkout has uncommitted changes that I cannot see, so published results are not exactly reproducible from a commit.

The instructions also disagree: the prompt this routine runs says the lock is on and the owner starts manual batches, while researcher/ROUTINE_PROMPT.md and the engine journal say the capped nightly batch is allowed. I follow the prompt I was given, treat the lock as on, and leave the choice to the owner. I express no preference for unlocking: up to 35 biased trials a week would raise the deflated-Sharpe bar for everything after them. Owner notified this run.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits.

## 2026-12-23 — Scheduled run: weekly snapshot refresh failing, S&P 500 membership file returns 404

What I learned: the weekly research snapshot refresh failed three times this morning (nightly runs started 01:15, 01:36 and 02:13 UTC), each with the same error: HTTP 404 for the configured point-in-time S&P 500 membership CSV (fja05680/sp500, "S&P 500 Historical Components & Changes (Updated).csv"). These are the first job errors in errors.json. The engine kept the old snapshot f7e5807ddca935a2 (data to 2026-12-14), which is the safe behaviour. Three identical 404s suggest the upstream file was renamed, moved or removed rather than a network fault, but that is an inference: I did not open the upstream repo, which is outside this routine's scope. The refresh will keep failing until the file returns or `membership.source` in config/universe.yaml on the VPS points to the right URL. That edit needs no code change; the commit lookup uses a separate hard-coded file name and only affects provenance.

Second-order effect, from reading the code (src/paper/tracker.py, refresh): the paper tracker downloads the same URL and on failure logs a warning and uses the stored membership file, so daily_refresh can report "ok" with stale membership. I infer this is happening now; the published messages do not show it. It does not affect daily marks. It could affect the eligible names at the next rebalance signal (Fri 2027-01-08) if index changes are missed.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items. No trial since 2026-10-13, so nothing new to judge for overfitting (E-000019 is still the best draw of about 17 volatility trials, DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: the 12-21 mark arrived with the first publish: GBP 10,528.49, +5.28% since start, USD equity 13,459.07 (+0.03% on the day), GBP DD -1.43% (max -2.68%), 9/13 weeks, 0 trades, kill ok. Live store 512/512 tickers to 2026-12-22. Benchmark bug still open: the 12-22 marks repeat 12,952.64 (SPY) and 13,334.01 (USMV) USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data, and the research data cannot be refreshed right now), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits. Owner notified of the 404.

## 2026-12-23 — Scheduled run (second today): results unchanged, membership 404 not yet retried

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own 091327f, and the last nightly publish is 7078757 (02:14 UTC). errors.json still shows the same three research_refresh failures (HTTP 404 on the membership CSV); no nightly has run since, so whether the 404 persists is unknown until about 01:15 UTC on 2026-12-24. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14). No rejected cards, items or journal lines. 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting. VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001 is unchanged: marked to 2026-12-21, GBP 10,528.49, +5.28% since start, GBP DD -1.43% (max -2.68%), 9/13 weeks, kill ok. The SPY/USMV benchmark children are still frozen in USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (owner was told about the 404 this morning).

## 2026-12-24 — Scheduled run: membership 404 persists for a second night, P-0001 marked to 2026-12-22

What I learned: the research snapshot refresh failed three more times (nightly runs reporting at 01:15, 01:36 and 02:13 UTC), with the same HTTP 404 on the point-in-time S&P 500 membership CSV. That is six identical failures over two nights, so it is not a passing network fault. I still have not checked upstream (outside this routine's scope), so "renamed or removed" stays an inference. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, now 10 days old). With no batches running, stale research data costs nothing today; the date that matters is the Fri 2027-01-08 paper rebalance, which would use stored membership. All other nightly steps were ok or skipped as usual. No rejected cards, items or journal lines.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: the 12-22 mark is GBP 10,589.10, +5.89% since start, USD equity 13,530.85 (+0.53% on the day). GBP DD -0.86% (max -2.68%), USD -2.58% from peak (max -3.90% on daily marks), 9/13 weeks, 0 trades, kill ok. One good day in a nine-week record says nothing about skill. Live store 512/512 tickers to 2026-12-23. Benchmark bug still open: the 12-23 marks repeat 12,952.64 (SPY) and 13,334.01 (USMV) USD, so the published vs_spy (+4.7%) and vs_minvol (+1.7%) are not real comparisons; the larger gap today comes partly from that freeze.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).

## 2026-12-24 — Scheduled run (second today): no new engine publish, nothing changed

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own fb29000, and the last engine publish is ca0b6d5 (light, 05:05 UTC). errors.json still holds the same six research_refresh failures (HTTP 404 on the membership CSV, nights of 12-23 and 12-24); no nightly has run since, so the next evidence on whether it persists comes about 01:15 UTC on 2026-12-25. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14).

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting. VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001 is unchanged: marked to 2026-12-22, GBP 10,589.10, +5.89% since start, GBP DD -0.86%, 9/13 weeks, kill ok. The SPY/USMV benchmark children are still frozen in USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification (every open issue has already been reported to the owner).

## 2026-12-25 — Scheduled run: membership 404 persists for a third night, P-0001 marked to 2026-12-23

What I learned: the research snapshot refresh failed three more times (nightly runs started 01:15, 01:35 and 02:13 UTC) with the same HTTP 404 on the point-in-time S&P 500 membership CSV: nine identical failures over three nights. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, 11 days old). No batches are running, so the cost today is nil; the date that matters is still the Fri 2027-01-08 paper rebalance, which would use stored membership. research_refresh is the only failed nightly step. No rejected cards, items or journal lines.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: the 12-23 mark is GBP 10,605.64, +6.06% since start, USD equity 13,572.78 (+0.31% on the day). GBP DD -0.71% (max -2.68%), USD -2.28% from peak, 9/13 weeks, kill ok. Nine weeks says nothing about skill. Live store 512 tickers, 0 failures, to 2026-12-24. Benchmark bug still open: the 12-24 marks repeat 12,952.64 (SPY) and 13,334.01 (USMV) USD, so the published vs_spy (+4.5%) and vs_minvol (+1.5%) are not real comparisons.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).

## 2026-12-25 — Scheduled run (second today): no new engine publish, nothing changed

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own 2073192, and the last engine publish is 02c69b4 (light, 05:05 UTC). errors.json still holds the same nine research_refresh failures (HTTP 404 on the membership CSV, nights of 12-23 to 12-25); no nightly has run since, so the next evidence on whether it persists comes about 01:15 UTC on 2026-12-26. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14).

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting. VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001 is unchanged: marked to 2026-12-23, GBP 10,605.64, +6.06% since start, GBP DD -0.71%, 9/13 weeks, kill ok. The SPY/USMV benchmark children are still frozen in USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification about results (every open issue has already been reported to the owner).

## 2026-12-26 — Scheduled run: membership 404 persists for a fourth night; most of P-0001's sterling gain is currency

What I learned: the research snapshot refresh failed three more times (nightly runs started 01:15, 01:35 and 02:13 UTC) with the same HTTP 404 on the point-in-time S&P 500 membership CSV: twelve identical failures over four nights. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, 12 days old). research_refresh is the only failed nightly step; no batches are running, so the date that matters is still the Fri 2027-01-08 paper rebalance, which would use stored membership. No rejected cards, items or journal lines.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: the 12-24 mark is GBP 10,709.38, +7.09% since start, a new GBP high (max DD -2.68%). USD equity 13,654.69 (+0.60% on the day), still -1.69% from its USD peak. The GBP high is partly a currency effect: from the first fill-day close (2026-10-19) the portfolio is up 3.66% in USD, while GBPUSD fell from 1.3336 to 1.2750, which adds 4.59% in GBP. More than half of the sterling gain since then is therefore a weaker pound, not stock selection. 9/13 weeks, kill ok. Live store 512/512 tickers to 2026-12-24. Benchmark bug still open: the newest benchmark marks (12-24) hold 12,952.64 (SPY) and 13,334.01 (USMV) USD, so the published vs_spy (+5.5%) and vs_minvol (+2.5%) are not real comparisons.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).

## 2026-12-26 — Scheduled run (second today): no new engine publish, nothing changed

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own 82ec6c1, and the last engine publish is 6d85f33 (light, 05:05 UTC). errors.json still holds the same twelve research_refresh failures (HTTP 404 on the membership CSV, nights of 12-23 to 12-26); no nightly has run since, so the next evidence on whether it persists comes about 01:15 UTC on 2026-12-27. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14).

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting. VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001 is unchanged: marked to 2026-12-24, GBP 10,709.38, +7.09% since start, 9/13 weeks, kill ok. The SPY/USMV benchmark children are still frozen in USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification about results (every open issue has already been reported to the owner).

## 2026-12-27 — Scheduled run: membership 404 persists for a fifth night, no new marks

What I learned: the research snapshot refresh failed three more times (nightly runs started 01:15, 01:35 and 02:13 UTC) with the same HTTP 404 on the point-in-time S&P 500 membership CSV: fifteen identical failures over five nights. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, 13 days old). research_refresh is the only failed nightly step; no batches are running, so the date that matters is still the Fri 2027-01-08 paper rebalance, which would use stored membership. No rejected cards, items or journal lines.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: no new mark (the nightly added 0; 12-25 was a holiday, then the weekend). Still marked to 2026-12-24: GBP 10,709.38, +7.09% since start, 9/13 weeks, kill ok. Live store 512/512 tickers to 2026-12-24. The SPY/USMV benchmark children are still frozen in USD (12,952.64 and 13,334.01), so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).

## 2026-12-27 — Scheduled run (second today): no new engine publish, nothing changed

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own 5c9dee1, and the last engine publish is 8e38e68 (light, 05:05 UTC). errors.json still holds the same fifteen research_refresh failures (HTTP 404 on the membership CSV, nights of 12-23 to 12-27); no nightly has run since, so the next evidence on whether it persists comes about 01:15 UTC on 2026-12-28. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14).

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting. VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001 is unchanged: marked to 2026-12-24, GBP 10,709.38, +7.09% since start, 9/13 weeks, kill ok. The SPY/USMV benchmark children are still frozen in USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification about results (every open issue has already been reported to the owner).

## 2026-12-28 — Scheduled run: membership 404 persists for a sixth night, no new marks

What I learned: the research snapshot refresh failed three more times (errors logged 01:15, 01:36 and 02:14 UTC) with the same HTTP 404 on the point-in-time S&P 500 membership CSV: eighteen identical failures over six nights. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, 14 days old). research_refresh is the only failed nightly step; no batches are running, so the date that matters is still the Fri 2027-01-08 paper rebalance, which would use stored membership. No rejected cards, items or journal lines.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: no new mark (weekend). Still marked to 2026-12-24: GBP 10,709.38, +7.09% since start, 9/13 weeks, kill ok. Live store 512 tickers, 0 failures, to 2026-12-24. With no newer benchmark marks there is no evidence the frozen SPY/USMV bug is fixed, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).

## 2026-12-28 — Scheduled run (second today): no new engine publish, nothing changed

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own 2c3662f, and the last engine publish is f639500 (light, 05:05 UTC). errors.json still holds the same eighteen research_refresh failures (HTTP 404 on the membership CSV, nights of 12-23 to 12-28); no nightly has run since, so the next evidence on whether it persists comes about 01:15 UTC on 2026-12-29. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14).

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting. VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001 is unchanged: marked to 2026-12-24, GBP 10,709.38, +7.09% since start, 9/13 weeks, kill ok. The SPY/USMV benchmark children are still frozen in USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification about results (every open issue has already been reported to the owner).

## 2026-12-29 — Scheduled run: membership 404 persists for a seventh night, benchmarks still frozen on the 12-28 marks

What I learned: the research snapshot refresh failed three more times (nightly runs started 01:15, 01:36 and 02:13 UTC) with the same HTTP 404 on the point-in-time S&P 500 membership CSV: twenty-one identical failures over seven nights. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, 15 days old). It is the only failed nightly step. No batches are running, so the date that matters is still the Fri 2027-01-08 paper rebalance, which would use stored membership. No rejected cards, items or journal lines.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: no new mark of its own. It is always marked one publish after its benchmarks, so its 2026-12-28 mark should arrive with the 12-30 nightly. Still marked to 2026-12-24: GBP 10,709.38, +7.09% since start, 9/13 weeks, kill ok. Live store 512/512 tickers to 2026-12-28. The benchmark children did get 12-28 marks and repeat exactly in USD (SPY 12,952.64, USMV 13,334.01), so the freeze is confirmed not fixed. The published vs_spy rose from 5.51% to 5.79% purely from the GBPUSD move on a frozen benchmark, and it also compares different dates; vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).

## 2026-12-29 — Scheduled run (second today): no new engine publish, nothing changed

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own 3062540, and the last engine publish is e98acef (light, 05:05 UTC). errors.json still holds the same twenty-one research_refresh failures (HTTP 404 on the membership CSV, nights of 12-23 to 12-29); no nightly has run since, so the next evidence on whether it persists comes about 01:15 UTC on 2026-12-30. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14).

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting. VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001 is unchanged: marked to 2026-12-24, GBP 10,709.38, +7.09% since start, 9/13 weeks, kill ok. The SPY/USMV benchmark children are still frozen in USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification about results (every open issue has already been reported to the owner).

## 2026-12-30 — Scheduled run: membership 404 persists for an eighth night, P-0001 marked to 12-28

What I learned: the research snapshot refresh failed three more times (nightly runs started 01:15, 01:36 and 02:13 UTC) with the same HTTP 404 on the point-in-time S&P 500 membership CSV: twenty-four identical failures over eight nights. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, 16 days old). It is the only failed nightly step. No batches are running, so the date that matters is still the Fri 2027-01-08 paper rebalance, which would use stored membership. No rejected cards, items or journal lines in the nightly sync.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (family PBO 0.48, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: the 12-28 mark arrived as expected: GBP 10,695.79, +6.96% since start (-0.13% on the 12-24 mark, all of it a stronger pound). USD equity rose 0.15% to 13,675.56, -1.54% from its USD peak. Max GBP DD unchanged at -2.68%, 10/13 weeks, kill ok, 0 trades. Live store 512/512 tickers to 2026-12-29. The benchmark children got 12-29 marks and again repeat exactly in USD (SPY 12,952.64, USMV 13,334.01), so the freeze is not fixed. The published vs_spy (+5.59%) and vs_minvol (+2.61%) stay unquotable, and so does the Gate 3 check live_not_below_backtest (shown as a pass), which uses the same active returns.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).

## 2026-12-30 — Scheduled run (second today): no new engine publish, nothing changed

What I learned: nothing new since this morning's entry. At 18:22 UTC origin/main is still my own d1eba61, and the last engine publish is 0d9b084 (light, 05:05 UTC). errors.json still holds the same twenty-four research_refresh failures (HTTP 404 on the membership CSV, nights of 12-23 to 12-30); no nightly has run since, so the next evidence on whether it persists comes about 01:15 UTC on 2026-12-31. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14).

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting. Engine origin/main is still 2b42267.

P-0001 is unchanged: marked to 2026-12-28, GBP 10,695.79, +6.96% since start, 10/13 weeks, kill ok. The SPY/USMV benchmark children are still frozen in USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification about results (every open issue has already been reported to the owner).

## 2026-12-31 — Scheduled run: membership 404 persists for a ninth night, P-0001 marked to 12-29

What I learned: the research snapshot refresh failed three more times (nightly runs started about 01:15, 01:36 and 02:13 UTC) with the same HTTP 404 on the point-in-time S&P 500 membership CSV: twenty-seven identical failures over nine nights. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, 17 days old). It is the only failed nightly step. No batches are running, so the date that matters is still the Fri 2027-01-08 paper rebalance, which would use stored membership. No rejected cards, items or journal lines in the nightly sync.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: the 12-29 mark arrived as expected: GBP 10,695.22, +6.95% since start (-0.01% on the day). USD equity slipped 0.07% to 13,666.26. Max GBP DD unchanged at -2.68%, 10/13 weeks, kill ok, 0 trades. Live store 512/512 tickers to 2026-12-30. The published live Sharpe of 1.60 rests on 10 weeks of data and says nothing yet. The benchmark children got 12-30 marks and again repeat exactly in USD (SPY 12,952.64, USMV 13,334.01), so the freeze is not fixed; vs_spy, vs_minvol and the Gate 3 check live_not_below_backtest stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).

## 2026-12-31 — Scheduled run (second today): no new engine publish, nothing changed

What I learned: nothing new since this morning's entry. At 18:23 UTC origin/main is still my own b298684, and the last engine publish is fd89ddd (light, 05:05 UTC). errors.json still holds the same twenty-seven research_refresh failures (HTTP 404 on the membership CSV, nights of 12-23 to 12-31); no nightly has run since, so the next evidence on whether it persists comes about 01:15 UTC on 2027-01-01. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14).

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting. Engine origin/main is still 2b42267.

P-0001 is unchanged: marked to 2026-12-29, GBP 10,695.22, +6.95% since start, 10/13 weeks, kill ok. The SPY/USMV benchmark children are still frozen in USD, so vs_spy/vs_minvol stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic since this morning), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no notification about results (every open issue has already been reported to the owner).

## 2027-01-01 — Scheduled run: membership 404 persists for a tenth night, P-0001 marked to 12-30

What I learned: the research snapshot refresh failed three more times (nightly runs started about 01:15, 01:36 and 02:13 UTC) with the same HTTP 404 on the point-in-time S&P 500 membership CSV: thirty identical failures over ten nights. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, 18 days old). It is the only failed nightly step. The date that matters is still the Fri 2027-01-08 paper rebalance, which would use stored membership. No rejected cards, items or journal lines in the nightly sync.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: the 12-30 mark arrived as expected: GBP 10,662.00, +6.62% since start (-0.31% on the day, cushioned by a weaker pound). USD equity fell 0.67% to 13,575.25, -2.26% from its USD peak. GBP drawdown is -0.44% from the 12-24 high, max unchanged at -2.68%, 10/13 weeks, kill ok, 0 trades. Live store 512/512 tickers to 2026-12-31. The benchmark children got 12-31 marks and again repeat exactly in USD (SPY 12,952.64, USMV 13,334.01), so the freeze is not fixed; vs_spy, vs_minvol and the Gate 3 check live_not_below_backtest stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).

## 2027-01-02 — Scheduled run: membership 404 persists for an eleventh night, P-0001 marked to 12-31

What I learned: the research snapshot refresh failed three more times (nightly runs started about 01:15, 01:36 and 02:13 UTC) with the same HTTP 404 on the point-in-time S&P 500 membership CSV: thirty-three identical failures over eleven nights. The snapshot stays f7e5807ddca935a2 (data to 2026-12-14, 19 days old). It is the only failed nightly step. The date that matters is still the Fri 2027-01-08 paper rebalance, which would use stored membership. No rejected cards, items or journal lines in the nightly sync.

Results: 46 trials, 0 failed, 0 Gate 1 passes, 44 failed_gate1, holdout uses 0, lock on, no pending queue items (R-0001 to R-0009 all ran). No trial since 2026-10-13, so nothing new to judge for overfitting: E-000019 is still the best draw of about 17 volatility trials (DSR 0.09, alpha t 1.4). VPS code_version is still 2a3ad66-dirty against engine origin/main 2b42267.

P-0001: the 12-31 mark arrived as expected: GBP 10,625.66, +6.26% since start (-0.34% on the day, cushioned by a weaker pound). USD equity fell 0.59% to 13,495.48, -2.84% from its USD peak. GBP drawdown is -0.78% from the 12-24 high, max unchanged at -2.68%, 10/13 weeks, kill ok, 0 trades. Live store 512/512 tickers to 2026-12-31. The benchmark children have no newer mark than 12-31 (markets closed 01-01), so there is no new evidence on the USD freeze; vs_spy, vs_minvol and the Gate 3 check live_not_below_backtest stay unquotable.

Queued: nothing. Deliberately NOT doing: no new card (no new economic logic testable on free price-only data), no low-vol variants, no momentum/trend/reversal revival, no holdout use, no gate or lock changes, no engine edits, no repeat notification (owner told about the 404 on 2026-12-23; next reminder about 2027-01-05 if it is still broken).
