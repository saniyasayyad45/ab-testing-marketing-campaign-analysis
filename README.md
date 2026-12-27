# Marketing Campaign Performance Analysis

## Project Overview

This project analyses and compares the performance of two digital advertising platforms: **Facebook Ads and Google AdWords**.

Using daily campaign data from 2019, the analysis explores differences in engagement, conversion performance, advertising costs, and trends over time.

The objective is to understand which platform demonstrates stronger performance across key marketing metrics and identify patterns that can support better campaign allocation decisions.

**Note:** This is an observational comparison, not a randomized A/B test. Differences in audience, targeting, and campaign strategy may influence the results.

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

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Exploratory Data Analysis
- Inspected data structure and quality.
- Compared daily performance across platforms.
- Calculated CTR, conversion rate, and cost per click (CPC).
- Conducted a paired statistical comparison of daily conversions.

### 2. Regression Analysis
- Built regression models to examine the relationship between clicks and conversions.
- Compared click-only and multivariable models.
- Used a chronological 80/20 train-test split to evaluate predictive performance.

### 3. Time Series Analysis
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

## Statistical Comparison

A paired t-test was used to compare daily conversions across the two platforms.

- Mean daily conversion difference (Facebook − Google): **5.76**
- t-statistic: **33.10**
- p-value: **less than 0.001**
- 95% confidence interval: **5.42 to 6.10**
- Cohen's dz: **1.73**

A HAC-adjusted test was also conducted to account for potential autocorrelation in daily observations.

These results indicate a statistically significant difference in the observed daily conversion averages. They do not establish that the advertising platform itself caused the difference.

## Repository Structure

```text
marketing-campaign-performance-analysis/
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
│       ├── average_daily_performance.png
│       ├── average_rates_comparison.png
│       ├── monthly_conversion_comparison.png
│       ├── daily_conversion_trends.png
│       ├── 30_day_moving_average.png
│       ├── facebook_seasonal_decomposition.png
│       ├── google_seasonal_decomposition.png
│       ├── weekly_conversion_comparison.png
│       └── weekday_conversion_comparison.png
│
└── README.md
```

## Limitations

- The analysis uses observational data rather than randomized experiments.
- Audience composition, targeting, and campaign budgets may differ between platforms.
- Conversions are not equivalent to revenue or profit.
- One year of data is insufficient to establish reliable annual seasonality.
- Regression results describe predictive relationships, not causal effects.

## Conclusion

The analysis found that Facebook had stronger observed conversion performance and engagement rates in this dataset, while Google generated greater reach and click volume.

The findings demonstrate why campaign performance should be evaluated using multiple metrics rather than clicks or reach alone. Actual budget allocation decisions would require additional information such as revenue, acquisition costs, audience characteristics, and campaign objectives.