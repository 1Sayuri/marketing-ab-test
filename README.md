# Marketing A/B Test — Did the Ad Actually Work?

An A/B test analysis on ~588,000 users testing whether an ad campaign drove
more conversions than a public-service-announcement (PSA) control, with a
day-of-week segmentation to identify when ads work best.

## TL;DR

The ad produced a **statistically significant 0.77 percentage point lift** in
conversion rate over the PSA (**+43.1% relative**, p < 0.000001). The
segmented analysis reveals a sharper story: **ads drive strong results
Monday–Wednesday and effectively nothing on Thursday.**

![Ad campaign lift by day of week](lift_by_day.png)

## The Question

A company ran a marketing test:
- **Control:** 23,524 users saw a Public Service Announcement (placebo).
- **Treatment:** 564,577 users saw the actual ad campaign.
- **Metric:** Did the user convert? (binary)

Was the ad responsible for a real lift in conversions, or could the gap be
random? And — going one level deeper — does the campaign's effectiveness
vary by day of week?

## Method

- **Sample:** 588,101 users (~96% ad / ~4% PSA — a typical marketing "holdout" design)
- **Primary test:** Two-proportion z-test, α = 0.05
- **Uncertainty quantification:** 1,000-iteration bootstrap 95% CI
- **Segmentation:** Re-ran the z-test within each day-of-week segment
- **Multiple comparisons correction:** Bonferroni (α = 0.05 / 7 ≈ 0.0071)

## Overall Results

| Metric | Ad | PSA |
|---|---|---|
| Sample size | 564,577 | 23,524 |
| Conversion rate | **2.55%** | 1.79% |

| Statistic | Value |
|---|---|
| Absolute lift | +0.77 pp |
| Relative lift | +43.1% |
| Z-statistic | 7.37 |
| **P-value** | **< 0.000001** |
| **95% bootstrap CI (pp)** | [+0.60, +0.94] |
| **95% bootstrap CI (relative)** | [+33.5%, +52.8%] |

The 95% CI excludes zero, independently confirming the effect.

## Segmentation by Day of Week

| Day | Ad conv. | PSA conv. | Lift (rel.) | p-value | Significant? |
|---|---|---|---|---|---|
| Monday | 3.32% | 2.26% | +47.4% | 0.0005 | YES |
| Tuesday | 3.04% | 1.44% | +110.7% | ≈ 0 | YES |
| Wednesday | 2.54% | 1.58% | +60.9% | 0.0004 | YES |
| Thursday | 2.16% | 2.02% | +7.0% | 0.55 | NO |
| Friday | 2.25% | 1.63% | +37.8% | 0.012 | NO |
| Saturday | 2.13% | 1.40% | +52.2% | 0.008 | NO |
| Sunday | 2.46% | 2.06% | +19.5% | 0.16 | NO |

*Significance evaluated at the Bonferroni-corrected α = 0.0071.*

### Key insights

- **Strong effect, Mon–Wed:** Ads significantly outperform PSA for users whose
  peak-ad day falls early in the week.
- **No effect on Thursday:** Ad and PSA conversion are statistically
  indistinguishable.
- **Weekend is suggestive but unreliable:** Friday and Saturday lifts look
  meaningful but don't clear the multiple-comparisons threshold.
- **Tuesday caveat:** The +110.7% relative lift is partly inflated by an
  unusually low PSA baseline (1.44%, the lowest of any day). The absolute
  lift on Tuesday (+1.60 pp) is the largest, but the relative number should
  be read with care.

## Conclusion

The campaign works overall — but unevenly.

1. Concentrate ad spend on **Monday through Wednesday** (proven, large lifts).
2. Pause or audit **Thursday ad spend** — produces no real lift for these users.
3. **Run a follow-up experiment** on weekend users with a larger PSA sample to
   resolve the Friday/Saturday ambiguity.

## What I'd Explore Next

- Segment by `most ads hour` to identify time-of-day patterns.
- Segment by `total ads` to investigate **ad fatigue**.
- Estimate **incremental ROI** by combining lift with conversion value and ad cost.

## Stack

`Python` · `pandas` · `numpy` · `scipy` · `statsmodels` · `matplotlib` · `kagglehub`

## Reproduce

1. Clone this repo.
2. Open `marketing_ab_test.ipynb` in Google Colab.
3. Add your Kaggle API token to Colab Secrets as `KAGGLE_API_TOKEN`.
4. Run all cells.

## Data

[Marketing A/B Testing](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) (Kaggle).
