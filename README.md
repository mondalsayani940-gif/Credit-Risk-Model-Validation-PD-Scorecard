
# Credit Risk Model Validation – PD Scorecard

## Project Overview
A hands-on credit risk modelling and validation project using the UCI Default of Credit Card Clients dataset (30,000 observations).

The project focuses on developing a Probability of Default (PD) model using Logistic Regression and evaluating its reliability through independent replication, challenger models and statistical validation.

## Project Objectives
- Data quality assessment using Python and SQL
- Logistic Regression-based PD modelling
- Conceptual soundness and assumption testing
- Multicollinearity and outlier diagnostics
- Independent model replication using R
- Random Forest and Gradient Boosting challenger models
- AUC, Gini, KS and PSI evaluation
- Sensitivity analysis and back-testing

## Tools & Technologies
Python | SQL | SQLite | R | Jupyter Notebook | Scikit-learn | Statsmodels | Pandas | NumPy

## Project Status
In Progress

## Dataset
UCI Default of Credit Card Clients

https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients


## Initial Data Quality Assessment

- Dataset contains 30,000 customer records and 25 variables.
- No missing values detected.
- No duplicate observations detected.
- No duplicate customer IDs detected.
- Default rate: 22.12%.
- Non-default rate: 77.88%.

The target variable exhibits moderate class imbalance.
Further categorical validation, outlier investigation
and multicollinearity diagnostics are required before
model development.

### Categorical Data Validation

- Audited 9 categorical variables: SEX, EDUCATION, MARRIAGE and PAY_0 to PAY_6.
- All observed category codes fall within the expected code ranges.
- EDUCATION contains codes 0–6; unusual categories require further investigation.
- MARRIAGE contains codes 0–3; category 0 requires further investigation.
- No unexpected categorical codes were detected.
- No categories were removed or modified during this stage.
- ### Numerical Outlier Analysis

- Applied the Interquartile Range (IQR) method to 14 numerical variables.
- Identified potential outliers in credit limits, age, billing amounts and payment amounts.
- Outlier percentages ranged from 0.56% to 9.98%.
- Billing and payment variables showed comparatively higher outlier proportions.
- No observations were removed or modified based solely on IQR results.
- Further investigation and visualisation are required before deciding on outlier treatment.
