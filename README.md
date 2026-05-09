# Homework 3: Telco Customer Survival Analysis

## Overview
This homework assignment focuses on performing a survival analysis on a telecommunications dataset to identify the key drivers of customer churn. By building parametric Accelerated Failure Time (AFT) models, we estimate customer survival probabilities and calculate Customer Lifetime Value (CLV) to inform retention strategies.

## Methodology
- **Data Preprocessing:** Loading and cleaning the dataset, encoding categorical variables into dummies, and preparing 'tenure' and 'churn' for survival analysis.
- **Parametric Modeling:** Loading and fitting Weibull, Log-Normal, and Log-Logistic AFT models to the data.
- **Model Comparison:** Evaluated models using the Akaike Information Criterion (AIC). The Log-Normal model was selected as the best fit (AIC: 2940.86).
- **Feature Selection:** Kept only statistically significant features ($p < 0.05$) for the final model.
- **CLV Calculation:** Calculated the expected value of each customer over a 12-month horizon using a monthly margin of $50 and a 10% annual discount rate.

## Key Findings
- **Significant Predictors:** Features like age and customer category (E-service, Total service) significantly increase survival time, while internet service and being unmarried accelerate the risk of churn.
- **Retention Strategy:** Identified 77 at-risk subscribers with a high potential value, leading to a suggested retention budget of approximately $3,326.63.

## Requirements
To run the notebook, install the necessary libraries using:
```bash
pip install -r requirements.txt