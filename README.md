# Statistical-Inference-and-machine-learning


# Bank Marketing Campaign Analysis
### Statistical Analysis & Machine Learning

## Project Overview
This project analyses bank marketing campaign data to predict whether a customer is likely to subscribe to a term deposit.

The project uses statistical analysis and machine learning to understand customer behaviour and help banks improve their marketing strategies.

## Business Objective
- Identify customers who are more likely to subscribe.
- Understand customer and campaign patterns.
- Compare different machine learning models.
- Help banks prioritize marketing campaigns.

## Dataset Information
- Total records: 45,211
- Total columns: 17
- Predictor variables: 16
- Target variable: y (Yes/No)

### Numerical Variables
- age
- balance
- day
- duration
- campaign
- pdays
- previous

### Categorical Variables
- job
- marital
- education
- default
- housing
- loan
- contact
- month
- poutcome

## Project Workflow

1. Data preparation and cleaning
2. Exploratory Data Analysis (EDA)
3. Statistical hypothesis testing
4. Data preprocessing and encoding
5. Train-test split (70% training, 30% testing)
6. Machine learning model development
7. Model evaluation and comparison
8. Business recommendations

## Statistical Analysis

We used:
- Chi-square test for categorical variables
- Welch's t-test for numerical variables

The tests helped identify associations between customer characteristics and subscription outcomes.

## Machine Learning Models

Three models were developed and compared:

### 1. Logistic Regression
Used as a baseline classification model.

### 2. Random Forest
Combines multiple decision trees and captures complex relationships.

### 3. Gradient Boosting
Builds decision trees sequentially to improve prediction performance.

## Model Performance

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.902 | 0.655 | 0.350 | 0.456 | 0.905 |
| Random Forest | 0.857 | 0.442 | 0.834 | 0.578 | 0.921 |
| Gradient Boosting | 0.907 | 0.641 | 0.469 | 0.542 | 0.934 |

## Key Findings

- Only 11.7% of customers subscribed to a term deposit.
- Several categorical variables showed statistically significant associations with subscription.
- Gradient Boosting achieved the highest ROC-AUC of 0.934.
- Random Forest achieved the highest recall of 0.834.
- Accuracy alone is not sufficient because the target variable is imbalanced.

## Business Recommendations

The bank can use the model through three steps:

1. Rank customers according to predicted subscription probability.
2. Target customers based on campaign capacity and cost.
3. Monitor actual campaign performance.

## Limitations and Future Improvements

- Handle target class imbalance.
- Remove call duration for genuine pre-call prediction to avoid data leakage.
- Use time-based validation.
- Check probability calibration.
- Avoid interpreting statistical associations as causation.

## Conclusion

This project demonstrates how statistical analysis and machine learning can support bank marketing decisions.

The results show that different models have different strengths. The final model should be selected according to the bank's business objectives and validated using future campaign data.

## Technologies and Methods

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SQL / Power BI (where applicable in the wider project workflow)

## Authors

- Jayant Venkat Sainath Kotla
- Kavana Kelagoti Sangameswara
