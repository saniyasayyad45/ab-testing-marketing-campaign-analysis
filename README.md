# A/B Testing & Marketing Campaign Analysis

## Project Overview

This project applies statistical analysis techniques to a digital marketing performance question: how do Facebook Ads and Google AdWords compare across engagement, conversions, and advertising costs?

Using daily campaign data from 2019, the analysis evaluates differences between the two platforms through exploratory data analysis, statistical hypothesis testing, regression modelling, and time-series analysis.

The project demonstrates how statistical methods can support marketing performance evaluation and data-driven campaign decisions.

**Methodology note:** The dataset contains observational daily platform-level data. It does not include randomized treatment and control groups. Therefore, this is a statistical comparison of marketing channels, not a randomized A/B experiment. The results should not be interpreted as causal lift.

## Business Questions

- Which platform generates more conversions on an average day?
- Which platform has a higher click-through rate (CTR)?
- Which platform converts clicks into conversions more effectively?
- How do advertising costs compare?
- How does campaign performance change over time?
- Are there differences in performance across weekdays and months?

## Dataset

- **Period:** January 1 – December 31, 2019
- **Records:** 365 daily observations
- **Columns:** 17
- **Platforms:** Facebook Ads and Google AdWords

The dataset contains daily advertising metrics, including views, clicks, conversions, and advertising costs.

## Tools & Technologies

Python | Pandas | NumPy | Matplotlib | Seaborn | SciPy | Statsmodels | Scikit-learn | Jupyter Notebook

## Project Workflow

### 1. Exploratory Data Analysis & Campaign Comparison
- Inspected data structure and quality.
- Compared daily performance across platforms.
- Calculated CTR, conversion rate, and cost per click (CPC).
- Used a paired statistical test to evaluate differences in daily conversions.

### 2. Regression Analysis
- Built regression models to examine the relationship between clicks and conversions.
- Compared click-only and multivariable models.
- Used a chronological 80/20 train-test split to evaluate predictive performance.

### 3. Time-Series Analysis
- Analysed daily and monthly conversion trends.
- Calculated 30-day moving averages.
- Examined weekly and weekday performance.
- Applied seasonal decomposition to explore recurring patterns.

## Key Findings

- Facebook recorded a higher average daily conversion count than Google.
- Facebook also showed higher average CTR and conversion rate.
- Google recorded higher average daily views and clicks.
- Facebook's average daily advertising cost was lower, while its average CPC was slightly lower.
- Regression models showed a stronger R² for Facebook, although Google had slightly lower prediction errors in the test set.
- Wednesday recorded the highest average daily conversions for both platforms in this dataset.

## Statistical Hypothesis Testing

A paired t-test was used to compare daily conversions across the two platforms.

- **Mean daily conversion difference (Facebook − Google):** 5.76
- **t-statistic:** 33.10
- **p-value:** less than 0.001
- **95% confidence interval:** 5.42 to 6.10
- **Cohen's dz:** 1.73

A HAC-adjusted test was also conducted to account for potential autocorrelation in daily observations.

The results indicate a statistically significant difference in observed daily conversion averages. Statistical significance does not establish that the advertising platform itself caused the difference.

## Repository Structure

```text
marketing-campaign-ab-testing/
│
├── data/
│   └── marketing_campaign.csv
│
├── notebooks/
│   ├── 01_eda_and_campaign_comparison.ipynb
│   ├── 02_regression_analysis.ipynb
│   └── 03_time_series_analysis.ipynb
│
├── outputs/
│   └── figures/
│
├── .gitignore
└── README.md
```

## Limitations

- The analysis uses observational data rather than randomized experiments.
- Audience composition, targeting, and campaign budgets may differ between platforms.
- Conversions are not equivalent to revenue or profit.
- One year of data is insufficient to establish reliable annual seasonality.
- Regression results describe predictive relationships, not causal effects.

## Conclusion

In this dataset, Facebook showed stronger observed conversion performance and engagement rates, while Google generated greater reach and click volume.

The analysis demonstrates how statistical testing and marketing analytics can help evaluate channel performance and support evidence-based marketing decisions.