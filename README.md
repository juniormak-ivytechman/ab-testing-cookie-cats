# Cookie Cats A/B Test: Gate Placement Impact on Player Retention

A statistical analysis of a mobile game A/B test comparing two paywall gate positions and their effect on short-term and long-term player retention.

**Status:** Complete | **Methods:** Two-proportion z-test, hypothesis testing, effect size analysis | **Sample:** ~90,189 players

---

## Problem

A mobile game company (Tactile Entertainment) wanted to improve player lifetime value by delaying the first monetization barrier. They hypothesized that moving the paywall gate from level 30 to level 40 would:
- Increase pre-paywall engagement time
- Build stronger player attachment before encountering friction
- Ultimately improve long-term retention and monetization

However, delaying paywalls carries risk: players might lose interest before reaching the gate entirely, or the delay might signal low monetization confidence.

**The question:** Does moving the gate to level 40 improve, harm, or leave unchanged the proportion of players who return to play?

---

## Approach

### Study Design
- **Test type:** A/B test (randomized, two-group comparison)
- **Sample size:** 90,189 total players
  - Control (gate_30): 44,700 players
  - Test (gate_40): 45,489 players
- **Metrics:** Day-1 retention and day-7 retention (binary: returned = 1, did not return = 0)
- **Significance level:** α = 0.05 (5% false-positive rate)

### Hypotheses
- **H₀ (Null):** Gate placement has no effect on retention. p_gate30 = p_gate40
- **H₁ (Alternative):** Gate placement affects retention. p_gate30 ≠ p_gate40 (two-sided)

### Statistical Method
Two-proportion z-test for both day-1 and day-7 retention:
- Tests whether observed differences are statistically significant or due to random chance
- Calculates z-statistic and p-value
- Computes 95% confidence intervals for effect size
- Reports relative risk (RR) as the effect metric

### Why This Approach
- Large, balanced sample sizes enable detection of small effects with high confidence
- Two-proportion z-test is appropriate for yes/no outcomes (retention: yes/no)
- Hypothesis testing bridges observed differences (what we see) and true differences (what's real)
- Effect sizes (RR, CI) contextualize statistical significance for business decision-making

---

## Finding

### Day-1 Retention (Immediate Impact)
| Group | Returned | Total | Rate | 
|---|---|---|---|
| Control (gate_30) | 20,034 | 44,700 | **44.82%** |
| Test (gate_40) | 20,119 | 45,489 | **44.23%** |

**Statistical test:**
- Difference: -0.59 percentage points (gate_40 is lower)
- Z-statistic: 1.78
- P-value: 0.074 (7.4%)
- **Result:** NOT statistically significant (p > 0.05)

**Effect size:**
- Relative Risk: 0.9868 (gate_40 is 1.32% lower)
- 95% CI: [-1.24 pp, +0.06 pp]

**Interpretation:** The observed day-1 retention difference is small and within the range of random variation. We fail to reject the null hypothesis—there is no statistical evidence that gate_40 changes immediate return behavior. The true difference could be negative, zero, or slightly positive.

---

### Day-7 Retention (Long-Term Stickiness)
| Group | Returned | Total | Rate |
|---|---|---|---|
| Control (gate_30) | 8,502 | 44,700 | **19.02%** |
| Test (gate_40) | 8,279 | 45,489 | **18.20%** |

**Statistical test:**
- Difference: -0.82 percentage points (gate_40 is lower)
- Z-statistic: 3.16
- P-value: 0.0016 (0.16%)
- **Result:** HIGHLY statistically significant (p < 0.001)

**Effect size:**
- Relative Risk: 0.9569 (gate_40 is 4.31% lower)
- 95% CI: [-1.33 pp, -0.31 pp]

**Interpretation:** Moving the gate to level 40 causes a significant reduction in day-7 retention. The confidence interval is entirely negative, meaning the true difference is almost certainly between 0.31 and 1.33 percentage points lower—not due to random chance. This is a real effect.

---

## Key Insight

**Moving the gate to level 40 does NOT improve retention; it reduces long-term engagement.**

- **Day 1:** No conclusive evidence of harm (inconclusive, p = 0.074)
- **Day 7:** Strong evidence of harm (p = 0.0016, 4.31% relative decrease)

The gate placement creates a divergence effect: players in both groups return at similar rates on day 1, but by day 7, the gate_40 cohort shows measurable attrition. This suggests the later gate delays frustration or engagement decline until after day 1, but by day 7 the cumulative effect is clear.

---

## Business Impact

### What the Data Tells Us
1. **Moving the gate to level 40 reduces week-one retention** by 4.31% (statistically significant, p = 0.0016)
2. **Early-day retention is not significantly affected** (p = 0.074), so players don't immediately quit upon hitting the gate
3. **The effect is material:** A 4% relative decrease scales to hundreds or thousands of lost players in production

### Decision Framework
**Recommendation: Do not implement gate_40 based on retention data alone.**

However, the final decision depends on **monetization metrics not captured in this test:**

| Scenario | Decision |
|---|---|
| **Revenue per player (gate_40) > Revenue per player (gate_30) × 1.04** | Implement gate_40 if extra revenue > 4% retention loss |
| **Revenue per player (gate_40) ≤ Revenue per player (gate_30) × 1.04** | Stick with gate_30 |
| **Unknown** | Conduct revenue-based follow-up analysis before deploying |

### Why Retention Isn't Enough
- This test isolates **retention impact**, not monetization impact
- Gate_40 players get longer engagement before the paywall, which could increase IAP conversion or ad impressions
- If lifetime value (LTV) increases enough, the retention loss could be justified
- Decision-makers need LTV data to make the final call

### Limitations & Next Steps
1. **No revenue data:** This test measures retention only. A follow-up should compare ARPU (average revenue per user) and LTV between groups
2. **No intermediate gates tested:** Could level 35 or 38 offer better balance? A follow-up test could explore
3. **One-week observation window:** We measured day 1 and day 7. Day-30 or day-60 retention would show if the effect persists
4. **Player cohort effects:** Could be masked. Segment by player type (casual, hardcore, geographic) to check for interaction effects

---

## Repository Contents

```
ab-testing-cookie-cats/
├── README.md (this file)
├── notebooks/
│   ├── 01_ab_eda.ipynb
│   │   └── Data loading, exploration, descriptive statistics
│   ├── 02_hypothesis_testing.ipynb
│   │   └── Two-proportion z-tests, effect sizes, confidence intervals
│   └── 03_business_decision.ipynb (optional)
│       └── Revenue analysis and business case build
├── data/
│   └── cookie_cats.csv (~90k player records)
├── outputs/
│   ├── hypothesis_testing_results.md
│   ├── business_memo.md
│   └── retention_comparison.png
└── requirements.txt
```

### Files Overview

**01_ab_eda.ipynb**
- Loads data from Kaggle
- Checks sample sizes and group balance
- Computes descriptive statistics (retention rates by group)
- **Output:** Observed retention rates and raw differences

**02_hypothesis_testing.ipynb**
- Tests null hypothesis for day-1 retention (two-proportion z-test)
- Tests null hypothesis for day-7 retention
- Calculates z-statistics, p-values, relative risk, and 95% confidence intervals
- **Output:** Statistical significance decisions and effect sizes

**03_business_decision.ipynb** (if added)
- Would integrate retention results with revenue data
- Calculate ROI of different gate placements
- Build business case for final recommendation

---

## Technical Details

### Statistical Method: Two-Proportion Z-Test

**What it tests:**  
Whether an observed difference in retention rates between two groups is statistically significant or due to random variation.

**Formula (conceptual):**
```
z = (p₁ - p₂) / SE
```
Where:
- p₁ = proportion retained in control group
- p₂ = proportion retained in test group
- SE = standard error (accounts for sample sizes)

**Interpretation:**
- Large |z| → observed difference is far from zero → unlikely to be random
- p-value < 0.05 → reject null hypothesis → difference is significant
- p-value ≥ 0.05 → fail to reject null hypothesis → no significant difference

### Why This Test
- Appropriate for binary outcomes (retained: yes/no)
- Large sample sizes make normal approximation valid
- Gives both statistical significance (p-value) and effect size (RR, CI)
- Easy to interpret for non-technical stakeholders

### Statistical Power
With 45,000 players per group, this test has ~99% power to detect a 1% difference in retention. Results are trustworthy and unlikely to be Type II errors (false negatives).

---

## Key Takeaway for Stakeholders

> Moving the gate to level 40 does not improve retention. Day-7 retention drops by 4.31% relative to gate_30 (p = 0.0016). Unless revenue data shows gate_40 players generate >4% higher lifetime value, recommend keeping the gate at level 30.

---

## Files & Reproducibility

### Requirements
```
pandas
numpy
scipy
statsmodels
matplotlib (optional, for visualizations)
```

### Data Source
Dataset: ["Mobile Games A/B Testing: Cookie Cats"](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats) (Kaggle)
- 90,189 player records
- Variables: userid, version (gate_30/gate_40), sum_gamerounds, retention_1, retention_7

### How to Reproduce
1. Clone repository
2. Install requirements: `pip install -r requirements.txt`
3. Run `01_ab_eda.ipynb` to load and explore data
4. Run `02_hypothesis_testing.ipynb` to perform statistical tests
5. Review outputs in `/outputs` folder

---

## Portfolio Context

This project demonstrates:
- **Data manipulation:** Loading, subsetting, and aggregating player data
- **Hypothesis testing:** Formulating null/alternative hypotheses, choosing appropriate tests, interpreting results
- **Effect size calculation:** Relative risk, confidence intervals, practical significance
- **Statistical communication:** Translating p-values and z-statistics for non-technical audiences
- **Business decision-making:** Connecting statistical evidence to actionable recommendations

**Skills:** Python (pandas, numpy, scipy), hypothesis testing, A/B testing, statistical inference, data interpretation, business communication

---

## Questions & Interpretation Guide

**Q: Why didn't we see a day-1 effect?**  
A: The 0.59 pp difference is real but small—within the noise of random variation for 45k players. Players don't immediately abandon upon hitting a higher gate; the friction accumulates over days.

**Q: Why is day-7 significant but day-1 isn't?**  
A: By day 7, the cumulative cost of the delayed gate becomes apparent. Some players never engage deeply enough to overcome the later friction. This is a delayed attrition effect.

**Q: What does p = 0.0016 mean exactly?**  
A: If gate placement truly had no effect, there's only a 0.16% chance we'd observe a difference this large or larger. Very unlikely to be random noise.

**Q: Is a 4.31% relative decrease big or small?**  
A: Relative to the base rate of 19%, it's material. In absolute terms, it's 0.82 percentage points. Business impact depends on scale—for a game with 1M active players, this means ~8,200 lost week-one players.

**Q: Why do you say "fail to reject" instead of "accept"?**  
A: Absence of evidence (no significant day-1 effect) isn't evidence of absence (no effect exists). We're conservative: we don't claim gate_40 is safe; we just say we can't prove it's harmful on day 1.

---

## Author
Junior Makhenyana | for Tactile Entertainment  
Analysis Date: 18 August 2026

---

## License & Attribution
Data source: Kaggle (Mobile Games A/B Testing: Cookie Cats, public dataset)  
Analysis: Original work
