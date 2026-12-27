# A/B Testing & Marketing Campaign Analysis

## Project Overview

This project analyses and compares the performance of two digital advertising platforms: Facebook Ads and Google AdWords.

Using daily campaign data from 2019, the analysis explores differences in engagement, conversion performance, advertising costs, and trends over time.

The project applies statistical hypothesis testing, regression analysis, and time-series techniques to evaluate campaign performance and identify insights that can support data-driven marketing decisions.

**Methodology note:** This is an observational comparison of advertising platforms, not a randomized A/B experiment. The dataset does not contain randomized treatment and control groups.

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

**Data source:** The original dataset attribution has not yet been verified. It is included here as a practice dataset for analytical purposes.

## Tools & Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Exploratory Data Analysis & Campaign Comparison

- Inspected dataset structure and data quality.
- Compared daily performance across advertising platforms.
- Calculated CTR, conversion rate, and cost per click (CPC).
- Conducted a paired statistical comparison of daily conversions.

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
- Facebook showed higher average CTR and conversion rate.
- Google generated higher average daily views and clicks.
- Facebook had a lower average daily advertising cost and slightly lower average CPC.

## Campaign Performance Visualisations

### Daily Conversion Trends

![Daily Conversion Trends](outputs/figures/daily_conversion_trends.png)

### Monthly Conversion Comparison

![Monthly Conversion Comparison](outputs/figures/monthly_conversion_comparison.png)

## Statistical Hypothesis Testing

A paired t-test was used to evaluate the difference in daily conversions between Facebook Ads and Google AdWords.

The analysis found a statistically significant difference in observed daily conversion averages, with Facebook recording approximately 5.76 more conversions per day.

Test results:

- **t-statistic:** 33.10
- **p-value:** less than 0.001
- **95% confidence interval:** 5.42 to 6.10
- **Cohen's dz:** 1.73

A HAC-adjusted test was also conducted to account for potential autocorrelation in daily observations.

These results indicate a statistically significant difference in the observed data. They do not establish that the advertising platform caused the difference.

## Business Recommendation

Facebook demonstrated stronger observed conversion performance and lower average cost per click in this dataset.

This suggests an opportunity to investigate Facebook as a potential area for increased investment. Any budget reallocation should be gradual and validated through a controlled experiment.

Future campaign evaluation should monitor:

- Cost per conversion
- Conversion volume
- Click-through rate
- Return on ad spend (ROAS)

## Limitations

- The analysis uses observational data rather than randomized experiments.
- Audience composition, targeting, and campaign budgets may differ between platforms.
- Conversions are not equivalent to revenue or profit.
- One year of data is insufficient to establish reliable annual seasonality.
- Regression results describe predictive relationships, not causal effects.

## Repository Structure

```text
ab-testing-marketing-campaign-analysis/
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
├── requirements.txt
└── README.md
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/saniyasayyad45/ab-testing-marketing-campaign-analysis.git
cd ab-testing-marketing-campaign-analysis
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebooks in order

1. `01_eda_and_campaign_comparison.ipynb`
2. `02_regression_analysis.ipynb`
3. `03_time_series_analysis.ipynb`

Open the notebooks using Jupyter Notebook or VS Code.

## Conclusion

This project demonstrates how statistical testing, regression modelling, and time-series analysis can be applied to marketing campaign performance evaluation.

The findings highlight differences in reach, engagement, conversions, and advertising costs across Facebook Ads and Google AdWords, providing an analytical foundation for further campaign investigation and experimentation.