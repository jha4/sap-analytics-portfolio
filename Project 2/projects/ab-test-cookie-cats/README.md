# A/B Test: Should the First Gate in *Cookie Cats* Move from Level 30 to 40?

End-to-end analysis of a real randomized experiment on **90,189 players** of the mobile game *Cookie Cats*, from experiment design to a ship / don't-ship recommendation.

![Retention by version](figures/retention_by_version.png)

## Result in one line

**Don't move the gate.** Moving it to level 40 lowered 7-day retention from **19.02% to 18.20%** (−0.82 pp, −4.3% relative, 95% CI [−1.33, −0.31] pp, p = 0.002, Holm-adjusted p = 0.005).

## What the analysis covers

| Step | Method |
|---|---|
| Experiment design | Primary metric (7-day retention) and guardrails (1-day retention, game rounds) fixed before analysis; two-sided test, α = 0.05 |
| Data quality | Duplicate and missing-value checks; removal of a bot-like outlier (≈50,000 rounds in 14 days) for the rounds metric |
| **Sample Ratio Mismatch** | Chi-square test on group sizes: SRM detected (49.6/50.4 split, p = 0.009), discussed as a validity caveat |
| Power analysis | Minimum detectable effect at 80% power (≈0.73 pp) and sample sizes for smaller effects |
| Hypothesis tests | Two-proportion z-test with 95% CIs for retention; Mann-Whitney U for skewed game-round counts |
| Bootstrap | 5,000 resamples for assumption-free confidence intervals |
| Multiple comparisons | Holm correction across the three metrics |
| Decision | Recommendation, caveats for stakeholders, and a follow-up experiment |

| Metric | gate_30 | gate_40 | Difference | p (Holm) |
|---|---|---|---|---|
| **7-day retention (primary)** | 19.02% | 18.20% | −0.82 pp | **0.005** |
| 1-day retention | 44.82% | 44.23% | −0.59 pp | 0.10 |
| Game rounds (median) | 17 | 16 | rank test | 0.10 |

![Bootstrap distributions](figures/bootstrap_differences.png)

## How to run

```bash
pip install -r requirements.txt
jupyter notebook cookie_cats_ab_test.ipynb
```

## Data

Public dataset from the *Cookie Cats* A/B test (Tactile Entertainment), widely used for teaching experiment analysis. One row per player: `userid`, `version` (gate_30 / gate_40), `sum_gamerounds` (rounds in first 14 days), `retention_1`, `retention_7`.

## About me

Giorgi Basiladze · BI & Data Analytics Consultant · [LinkedIn](https://www.linkedin.com/in/giorgibasiladze/)
