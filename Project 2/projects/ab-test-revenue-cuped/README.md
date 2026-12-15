# A/B test on revenue per user: Welch t-test, bootstrap and CUPED

Analysis of a simulated e-commerce experiment with **40,000 users**: does a free-shipping banner increase **revenue per user (RPU)**?
The project shows why revenue is harder to test than a conversion rate, and how **CUPED** uses pre-experiment data to get a clearer answer.

![CI comparison](figures/ci_comparison.png)

## Result in one line

**Roll out the banner.** A plain Welch t-test finds +2.4% RPU and is not significant (95% CI −€0.58 to +€1.44, p = 0.41).
After CUPED adjustment for each user's pre-test spending, the effect is **+6.5% RPU** (95% CI +€0.34 to +€1.99, p = 0.006), with 33% less variance.

## What the analysis covers

| Step | Method |
|---|---|
| Experiment design | Primary metric RPU (non-buyers count as €0), secondary conversion rate, α = 0.05 two-sided; why RPU instead of average order value |
| Power analysis | Required users per group for 3/5/10% lifts, with and without CUPED (variance shrinks by 1 − ρ²) |
| Data quality | Duplicates, missing values, negative revenue, Sample Ratio Mismatch check |
| Distribution | 73% of users spend €0, top 1% generate ~20% of revenue, pre/post correlation ρ = 0.57 |
| Hypothesis tests | Welch t-test with CI; 5,000-resample bootstrap; why Mann-Whitney answers the wrong question for revenue; two-proportion z-test for conversion |
| **CUPED** | θ = cov(X, Y) / var(X), adjusted metric, variance reduction, correction of a chance pre-period imbalance |
| Decision | Recommendation, caveats (profit vs revenue, novelty, pre-registering the method, outliers) |

| Method | Difference in RPU | 95% CI | p |
|---|---|---|---|
| Welch t-test | +€0.43 (+2.4%) | [−0.58, 1.44] | 0.41 |
| Bootstrap | +€0.43 (+2.4%) | [−0.57, 1.42] | – |
| **CUPED + Welch** | **+€1.17 (+6.5%)** | **[0.34, 1.99]** | **0.006** |

![Revenue distribution](figures/revenue_distribution.png)

## Data

The data is **simulated** with `generate_data.py` (seed 53). Public A/B datasets rarely include each user's spending *before* the test, which CUPED needs.
Each simulated user has a stable basket size and shopping frequency; the banner raises order frequency by a known **+5%**.
Knowing the true effect lets the notebook check which methods recover it.

In this draw, the treatment group happened to contain lighter spenders before the test (−5.7% pre-period RPU).
Randomisation balances groups on average, not in every test, and this is exactly the situation where CUPED helps most.

## How to run

```bash
pip install -r requirements.txt
python generate_data.py
jupyter notebook revenue_ab_test_cuped.ipynb
```

See also: [Cookie Cats A/B test](../ab-test-cookie-cats/) (retention metric, z-test, SRM, Holm correction).
