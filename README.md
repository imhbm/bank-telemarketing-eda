"""# 🏦 Bank Telemarketing Case Study Analysis

## 📋 Project Overview
This project analyzes customer demographic and campaign transaction data of an existing bank's telemarketing database. The primary objective of the campaign was to offer various financial products, specifically **Term Deposits**, to customers. This analysis serves to discover key insights, patterns, and customer attributes that can help management improve profits and reduce future campaign overhead.

## 🛠️ Project Steps and Methodology

1. **Data Cleaning & Preprocessing**:
    * Dropped unhelpful identifier columns like `customerid`.
    * Handled structural columns: split `jobedu` into separate `job` and `edu` features.
    * Handled missing values (`NaN`) in features such as `age` and `month` using logical deletion and mode imputation.
    * Handled outliers and placeholder values (e.g., converted negative values in `pdays` representing missing tracking to `NaN`).

2. **Univariate Analysis**:
    * Inspected the distribution of education background (majority have a `secondary` education).
    * Grouped customer base demographics based on `job` types and `marital` status.

3. **Bivariate Analysis**:
    * Explored interaction between variables such as `balance` vs `salary`, and `age` vs `balance` to see structural behaviors.

4. **Multivariate Analysis**:
    * Mapped job types against age and marital status using nested boxplots.
    * Investigated correlations among numeric metrics (`age`, `salary`, `balance`) with heatmaps.
    * Analyzed outliers and their compounding effects on statistical indicators (such as correlation coefficients).

## 📊 Key Analytical Insights
* **Primary Demographics**: The most active customer clusters fall within the `secondary` education category (~51.3%), while the dominant job segments are `blue-collar` (21.5%) and `management` (20.9%).
* **Marital Demographics**: The majority of targeted clients are married. Single customers have a notably lower median age (32) compared to married (42) and divorced (45) customers.
* **Job vs. Marital Status**: The `management` category contains both the highest count of divorced and single customers targeted during the campaign.
* **Strongest Correlates**: Age shows positive, albeit mild, correlation with account balances.
"""

# Write the content to README.md
with open('README.md', 'w') as f:
    f.write(readme_content)

print("README.md file successfully created!")
