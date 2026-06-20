# Bondora P2P Loans: What Actually Drives Interest Rates

![Python](https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python&logoColor=white)
![Regression Analysis](https://img.shields.io/badge/Method-Regression%20Analysis-orange?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-FinTech%20%2F%20P2P%20Lending-green?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Library-Pandas%20%2F%20Statsmodels-lightgrey?style=for-the-badge&logo=pandas&logoColor=white)

---

## Project Overview

Bondora is a European peer-to-peer lending platform operating across Estonia, Finland,
Spain, the Netherlands, Latvia, and Denmark. This project analyzes **383,382 loan records**
to answer a practical underwriting question:

> If we wanted to estimate or explain a borrower's interest rate, which factors actually
> matter — and which ones are noise?

The analysis moves from descriptive statistics, through a confidence-interval-based business
check, to a regression comparison that isolates the single strongest driver of interest rate
in the dataset.

---

## Headline Finding

A borrower's prior loan amount, used alone, explains almost nothing about their interest
rate. Adding their Bondora credit **Rating** and **Age** lifts the model's explanatory power
nearly **20x**:

| Model | R² | What it tells us |
|---|---|---|
| Prior loan amount only | 0.031 | Effectively no predictive power |
| + Credit Rating + Age | 0.601 | Rating alone explains the majority of interest rate variation |

![R-squared comparison](images/r_squared_comparison.png)

Every Rating level is statistically significant (p < 0.001), with a clean, near-monotonic
step-up in interest rate from the best-rated borrowers (`AA`) to the worst-rated (`HR`):

![Rating coefficient impact](images/rating_coefficient_impact.png)

**Practical implication:** Bondora's internal credit Rating system is already doing the
overwhelming majority of the work a more complex model would otherwise need to rediscover.
Any pricing or risk model built on top of this data should treat Rating as the primary input,
not a secondary feature.

---

## Other Findings

**Loan underfunding is not a problem.** Only 2.75% of borrowers receive less than they
applied for, with a 95% confidence interval of (2.70%, 2.80%) — comfortably below the 5%
threshold that would warrant revisiting how loan amounts are communicated to applicants.

**A simple risk flag (debt-to-income ≥ 35% and under 1 year job tenure) is directionally
correct but weak**, showing only a ~1.8 percentage point gap in mean interest rate between
flagged and unflagged loans — nowhere near the separation Rating provides on its own.

**Education level is a weak, noisy predictor**, with heavily overlapping interest rate
distributions across all education categories and no clear ordering:

![Interest rate by education](images/interest_by_education.png)

---

## Methodology

1. **Data validation** — checked for missing values and duplicates across all 22 columns
   (none found); set `LoanId` as the index.
2. **Descriptive statistics** — mean/std of interest rate, proportion of underfunded loans,
   Rating distribution.
3. **Confidence interval testing** — used a normal approximation interval to test whether the
   underfunding rate exceeds a 5% business threshold, rather than relying on a single point
   estimate.
4. **Risk segmentation** — engineered a debt-to-income feature and a simple high-risk flag,
   then compared mean interest rates across the flag.
5. **Regression modelling** — built a baseline single-feature OLS model, then a multiple
   regression with one-hot encoded Rating and Age, and compared R² and coefficient
   significance to isolate the dominant driver.

All modelling was done with `statsmodels.OLS` to retain full coefficient-level statistical
detail (p-values, confidence intervals) rather than a black-box ML library — appropriate
given the goal was explanation, not pure predictive accuracy.

---

## Tech Stack

- **Python**: pandas, NumPy
- **Statistics**: SciPy (confidence intervals), Statsmodels (OLS regression)
- **Visualization**: Matplotlib, Seaborn

---

## Repository Structure

```
.
├── Bondora_Loan_Interest_Rate_Analysis.ipynb   # Full analysis, executed top to bottom
├── images/                                      # Exported chart images used in this README
├── requirements.txt                             # Python dependencies
└── README.md
```

---

## Reproducing This Analysis

1. Download `LoanData.csv` from the
   [Kaggle Bondora P2P Loans dataset](https://www.kaggle.com/datasets/marcobeyer/bondora-p2p-loans)
   and place it in the project root (not included in this repo due to file size).
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `Bondora_Loan_Interest_Rate_Analysis.ipynb` and run all cells top to bottom.

---

## Author

**Ayushi Gajendra**
Data Analyst | SQL · Python · Power BI

[LinkedIn](https://www.linkedin.com/in/ayushi-gajendra/) · [GitHub](https://github.com/ayushigajendra)
