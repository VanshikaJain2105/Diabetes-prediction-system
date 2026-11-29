# Diabetes Prediction using Machine Learning

**Project 06/100 — 100 Days, 100 ML Projects 🚀**

A binary classification project that predicts diabetes outcomes based on medical attributes such as glucose, insulin, BMI, age and blood pressure.

## Dataset

Pima Indians Diabetes Dataset - 768 records with 8 input features and one target variable

## Machine Learning Models

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Random Forest
- Gradient Boosting

## Key Concepts Covered

- Exploratory Data Analysis (EDA)
- Missing value imputation and data leakage prevention
- Outlier detection using IQR
- RobustScaler and preprocessing pipelines
- Stratified five-fold cross-validation
- Hyperparameter tuning using GridSearchCV
- ROC-AUC, confusion matrix and feature importance

## Results

Logistic Regression emerged as the best-performing model based on validation ROC-AUC.

| Metric | Score |
|---|---:|
| Validation ROC-AUC | 0.844 |
| Test ROC-AUC | 0.807 |
| Test Accuracy | 69% |
| Positive Class Recall | 48% |

## Tech Stack

Python, NumPy, Pandas, Matplotlib, Seaborn and Scikit-learn.

## Key Takeaway

This project helped me understand why proper preprocessing, preventing data leakage and evaluating models beyond accuracy are essential in machine learning.
