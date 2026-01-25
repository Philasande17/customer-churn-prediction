# Customer Churn Prediction (Telco Dataset)

## Problem Statement
Customer churn is a major challenge for subscription-based businesses. This project aims to predict customer churn using historical customer data and machine learning, enabling proactive retention strategies.

## Dataset
- Telco Customer Churn dataset
- 7,043 customers
- Mixture of demographic, service usage, and billing features

## Approach
1. Exploratory Data Analysis (EDA)
2. Feature selection and leakage removal
3. One-hot encoding of categorical variables
4. Train-test split with stratification
5. Logistic Regression baseline
6. Random Forest comparison
7. Feature importance analysis
8. Threshold tuning to optimize churn recall

## Model
- Final model: Logistic Regression
- Scaling: StandardScaler
- Class weighting: Balanced
- Decision threshold: 0.25

## Results
- Churn Recall: 44%
- Precision: 58%
- Accuracy: 77%

## Key Business Insights
- Customers with shorter tenure are more likely to churn
- Higher monthly charges increase churn risk
- Long-term contracts significantly reduce churn
- Payment method and service type influence churn behavior

## Tools Used
- Python
- pandas, numpy
- scikit-learn
- matplotlib, seaborn

## Author
Philasande Mkhwanazi
