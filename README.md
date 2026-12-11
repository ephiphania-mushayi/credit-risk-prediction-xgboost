# credit-risk-prediction-xgboost
Machine learning project for predicting loan default risk and optimizing lending decisions using XGBoost, feature engineering, and predictive analytics.
# Credit Risk Prediction and Loan Approval Optimization

## Project Overview

An end-to-end machine learning project designed to predict credit default risk and optimize lending decisions using XGBoost and Artificial Neural Networks.

The project leverages historical customer financial data to develop predictive models, explain credit risk factors, and evaluate lending strategies that balance profitability and default risk.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- TensorFlow
- Keras
- SHAP
- Matplotlib
- Joblib
- Google Colab
- Kaggle API

## Dataset

- American Express Default Prediction – Kaggle
- 91,783 sampled customers
- 118 engineered features
- 97 selected features

## Machine Learning Workflow

1. Data collection and preprocessing
2. Exploratory data analysis
3. Customer-level feature engineering
4. Feature selection
5. Training and testing data partitioning
6. XGBoost model development
7. Artificial Neural Network development
8. Hyperparameter optimization
9. Model performance evaluation
10. SHAP model explainability
11. Customer risk ranking
12. Credit approval and revenue optimization

## Model Performance

| Model | Training AUC | Test 1 AUC | Test 2 AUC |
|---|---:|---:|---:|
| XGBoost | 0.9360 | 0.9172 | 0.9154 |
| Neural Network | 0.9158 | 0.9105 | 0.9094 |

XGBoost was selected as the final model based on its stronger predictive performance.

## Key Features

- Customer transaction history aggregation
- Numerical and categorical feature engineering
- Hyperparameter grid search
- Deep learning classification
- Explainable AI using SHAP beeswarm and waterfall plots
- Customer segmentation by predicted default risk
- Credit approval threshold optimization
- Business profitability analysis

## Business Applications

- Credit risk assessment
- Financial decision support
- Customer risk segmentation
- Lending strategy optimization
- Financial portfolio management

## Future Improvements

- Deploy the model through a REST API
- Develop an interactive credit risk dashboard
- Implement automated model monitoring
- Build a reproducible machine learning pipeline
- Deploy the solution on Microsoft Azure

## Reproducibility

The notebook was developed in Google Colab and requires Kaggle authentication, access to the competition dataset, and intermediate project files. The original dataset is not included in this repository.

## Academic Background

Developed as a group project for the Machine Learning course in the Master of Science in Business Analytics and Artificial Intelligence program at The University of Texas at Dallas.
## Model Visualizations

### XGBoost Hyperparameter Optimization
![XGBoost Grid Search](visualizations/xgboost_grid_search.png)

### XGBoost Model Performance
![Training vs Testing](visualizations/xgboost_train_vs_test.png)

### Customer Credit Risk Ranking
![Risk Ranking](visualizations/xgboost_risk_ranking.png)

### Explainable AI with SHAP
![SHAP Summary](visualizations/shap_summary.png)

### Neural Network Optimization
![Neural Network Grid Search](visualizations/neural_network_grid_search.png)

### Neural Network Performance
![Neural Network Performance](visualizations/neural_network_train_vs_test.png)

### Neural Network Risk Ranking
![Neural Network Risk Ranking](visualizations/neural_network_risk_ranking.png)
