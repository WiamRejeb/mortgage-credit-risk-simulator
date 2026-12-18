
# Mortgage Credit Risk & Lending Decision Simulator

**Wiam Rejeb | UC Santa Barbara | Statistics and Data Science**
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/WiamRejeb/mortgage-credit-risk-simulator/blob/main/Mortgage_Credit_Risk_Analysis.ipynb)

## Project Overview

A machine learning project that estimates 24-month mortgage delinquency risk using real-world U.S. mortgage data from Freddie Mac.

The project combines statistical analysis, financial feature engineering, predictive modeling and an interactive borrower risk assessment simulator.

## Dataset

- 50,000 mortgage origination records
- 1.57 million monthly performance observations
- 49,337 eligible mortgages
- 2023 originations with performance data through June 2026

## Model Performance

| Metric | Result |
|---|---|
| Test ROC-AUC | 0.7971 |
| Average Precision | 0.0821 |
| Improvement over baseline AP | 4.63x |
| Recall at 2% threshold | 68% |
| Screening Precision | 4.71% |

## Key Findings

- Credit score was the strongest individual predictor.
- Elevated-risk mortgages experienced serious delinquency approximately 12.6 times more frequently than low-risk mortgages.
- Risk segmentation covered $3.07 billion in original mortgage principal within the test portfolio.

## Interactive Simulator

The simulator estimates delinquency probability, monthly mortgage payments, property value and borrower equity based on hypothetical financial profiles.

## Technical Skills

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, ipywidgets, statistical analysis, feature engineering and predictive modeling.

## Future Improvements

Account for early mortgage repayments and investigate how borrower risk changes over time rather than relying on a fixed prediction period.

## Data Source

Freddie Mac Single-Family Loan-Level Dataset.


