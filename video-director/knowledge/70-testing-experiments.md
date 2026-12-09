# 70. Testing and Experiments
R1. How to compare two hooks or covers fairly, how many reels a test needs, and how to log results. This is a method guide, not a list of creator claims. No reels were read for this guide.

## The guide: test one thing at a time and log everything

### A. Change one variable
R2. Test one of: the first line, the first three seconds, the cover, the caption, the length, or the posting time. If you change two, you cannot say which one mattered.
R3. Keep the rest the same: format, length, account, and roughly the same posting time.

### B. One reel is not a test
R4. A single reel per variant tells you almost nothing. Plan at least three comparable reels per variant where you can.
R5. Decide the minimum before you start: for example, three reels each, judged on watch time rate and shares per reach. Do not change the rule after you see the numbers.

### B2. What a sample size calculator needs
R6. The Evan Miller A/B test calculator (checked 2026-12-05) asks for four things: the baseline rate, the smallest effect you want to detect, the power (how often you detect it if it exists), and the significance level (how often you accept a false positive).
R7. Its example (10.2% baseline, a 3-point lift) returns 2,545 per variation. That is for independent web visitors. Reels are not independent samples, so use the calculator for the logic, not the number.
R8. No source gives a reel count. A paper on ratio metrics for a short-video platform reports that variance reduction can keep the same confidence with 30% fewer data points (arXiv 2401.04062; that platform's data, not reels in general). Reel views are very skewed, so expect a large number and check it against your own past reels. This last point is my reasoning.

### C. Small differences are noise
R9. A 2 percent gap on a few hundred views is usually chance. Look for a clear gap that holds across all the reels in the test.
R10. Use rates, not raw totals, so a bigger account does not look like a winner (topic 51).

### D. A simple log
R11. One row per reel: date and time, variant, hook text, length, reach, average watch time, shares, saves, follows, and anything unusual (a trend that day, a repost, a sponsored post).

### E. Decide and retest
R12. Keep the winning variant, then retest after about 30 days. A new variant can win for a short time because it is new.
R13. Write down what you learned in one sentence, so the next test starts from it.

## Expert depth (researched 2026-12-05)

### Do not peek (primary, checked 2026-12-05)
R14. Evan Miller shows that checking a test again and again and stopping as soon as it looks significant inflates false positives. In his example with no real difference, stopping at the first 5% "significant" result, or after 150 observations, gave a false positive rate of 26.1%, more than five times the stated 5%.
R15. His fix: fix the sample size before you start and do not stop early. His rule of thumb is n = 16 σ² / δ², where δ is the smallest effect you care about and, for a rate p, σ² = p(1 − p).
R16. If you must look early, use a design built for it: a sequential test with checkpoints set in advance, or a Bayesian test.

### Worked example for reels
R17. Say 5% of viewers follow and you want to detect a change of 1 point (5% to 6%). σ² = 0.05 × 0.95 = 0.0475; n = 16 × 0.0475 / 0.01² = 7,600 viewers per version.
R18. With smaller numbers you can only detect big differences. Accept that, or test over several reels and pool the results.
R19. Reels are not randomised A/B tests: posting time, topic and the algorithm all differ. Treat results as signals, and repeat a test before you change your whole approach.
