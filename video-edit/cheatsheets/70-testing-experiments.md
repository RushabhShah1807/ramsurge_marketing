# 70 Testing and Experiments — cheat sheet
Summary: Compare two hooks or covers fairly: one variable at a time, a minimum agreed in advance, what sample-size calculators need, noise vs signal, a per-reel log, retesting novelty winners, the peeking problem, Evan Miller's n = 16σ²/δ² rule and a worked reel example.
Full guide: knowledge/70-testing-experiments.md (rules R1–R19)

## One variable
- Test one: first line, first three seconds, cover, caption, length, or posting time (two changes = can't tell which mattered). [R2]
- Keep format, length, account, ~posting time the same. [R3]

## One reel is not a test
- ≥ three comparable reels per variant where possible. [R4]
- Set the minimum first (e.g. three reels each, judged on watch time rate + shares per reach); never change the rule after seeing numbers. [R5]

## Sample size logic
- Evan Miller A/B calculator (checked 2026-12-05) needs: baseline rate, smallest detectable effect, power, significance level. [R6]
- Its example (10.2% baseline, 3-point lift) = 2,545 per variation for independent web visitors; reels aren't independent → use the logic, not the number. [R7]
- No source gives a reel count; ratio-metric paper on a short-video platform: variance reduction keeps confidence with 30% fewer data points (arXiv 2401.04062; that platform only); skewed reel views → expect a large number, check vs own past reels (my reasoning). [R8]

## Noise
- 2 percent gap on a few hundred views ≈ chance; need a clear gap across all reels in the test. [R9]
- Rates, not totals (topic 51). [R10]

## Log
- One row per reel: date + time, variant, hook text, length, reach, average watch time, shares, saves, follows, anything unusual (trend, repost, sponsored post). [R11]

## Decide and retest
- Keep the winner, retest after ~30 days (novelty can win briefly). [R12]
- One-sentence lesson so the next test starts from it. [R13]

## Don't peek (primary, checked 2026-12-05)
- Repeated checking + stopping at first "significant" result inflates false positives: Evan Miller's no-difference example, stopping at first 5% result or after 150 observations → 26.1% false positives, > five times the stated 5%. [R14]
- Fix sample size first, no early stop; rule of thumb n = 16 σ² / δ² (δ = smallest effect; for rate p, σ² = p(1 − p)). [R15]
- Must look early → sequential test with pre-set checkpoints, or Bayesian test. [R16]

## Worked reel example
- 5% follow rate, detect 1 point (5% → 6%): σ² = 0.05 × 0.95 = 0.0475; n = 16 × 0.0475 / 0.01² = 7,600 viewers per version. [R17]
- Smaller numbers detect only big differences → accept, or pool across several reels. [R18]
- Reels aren't randomised A/B tests (time, topic, algorithm differ) → signals; repeat before changing approach. [R19]

## Context only (not rules)
R1
