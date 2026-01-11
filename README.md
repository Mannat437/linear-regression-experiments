# Linear Regression Experiments
Phase 1 – Classical Machine Learning Foundations

This repository contains a systematic and in-depth exploration of Linear Regression, starting from simple models and gradually progressing to regularized models.

The purpose of this project is not just to build a predictive model, but to understand how linear models behave, their assumptions, limitations, and how to improve them in a principled way.

This repository represents Phase 1 (Linear Models) of my Machine Learning learning roadmap.

---

## Objectives

- Build a strong foundation in linear regression
- Understand underfitting and overfitting in linear models
- Learn how feature selection affects model performance
- Diagnose models using residual analysis instead of relying only on metrics
- Understand multicollinearity and coefficient instability
- Learn the role of regularization (Ridge and Lasso)
- Organize ML experiments in a clean and professional structure

---

## Dataset

- Boston Housing Dataset
- Each row represents a neighborhood in Boston
- Target variable: MEDV (Median value of owner-occupied homes)

The dataset contains structural, socio-economic, environmental, and accessibility-related features.

---

## Repository Structure

linear-regression-experiments
├── data
│ └── boston_housing.csv
├── notebooks
│ ├── 01_simple_linear_regression_rm.ipynb
│ ├── 02_simple_linear_regression_lstat.ipynb
│ ├── 03_multiple_linear_regression_rm_lstat.ipynb
│ ├── 04_linear_regression_all_features.ipynb
│ ├── 05_ridge_regression.ipynb
│ └── 06_lasso_regression.ipynb
├── reports
│ └── phase1_reflection.md
└── README.md


---

## Experiments Overview

### Simple Linear Regression using RM

Uses a single feature (average number of rooms).  
Helps understand slope, intercept, and underfitting using residual plots.

**Key takeaway:**  
Single-feature linear regression is interpretable but insufficient for complex problems.

---

### Simple Linear Regression using LSTAT

Explores socio-economic influence on house prices.  
Shows strong correlation but clear non-linear behavior.

**Key takeaway:**  
Strong correlation does not guarantee linear suitability.

---

### Multiple Linear Regression (RM + LSTAT)

Combines complementary features to improve performance.  
Reduces structured residual patterns and improves generalization.

**Key takeaway:**  
Adding meaningful features reduces underfitting.

---

### Linear Regression using All Features

Uses all available predictors.  
Achieves the best performance among plain linear models but introduces multicollinearity.

**Key takeaway:**  
Better accuracy does not imply reliable coefficient interpretation.

---

### Ridge Regression (L2 Regularization)

Applies feature scaling and shrinks coefficients.  
Improves model stability and handles multicollinearity.

**Key takeaway:**  
Regularization improves trustworthiness rather than raw accuracy.

---

### Lasso Regression (L1 Regularization)

Performs automatic feature selection by shrinking some coefficients to zero.  
Produces simpler and more interpretable models.

**Key takeaway:**  
Lasso balances prediction performance and model simplicity.

---

## Model Evaluation

Models are evaluated using:
- Mean Squared Error (MSE)
- R² Score
- Residual plots as the primary diagnostic tool

Residual analysis is emphasized to understand model behavior beyond metrics.

---

## Key Learnings

- Linear regression assumptions must be verified, not assumed
- Residual plots reveal underfitting and non-linearity
- Feature engineering often matters more than changing algorithms
- Multicollinearity affects coefficient stability
- Regularization is essential for reliable linear models

---

## Next Steps

This repository completes Phase 1: Linear Models.

Upcoming phases include:
- Logistic Regression
- k-Nearest Neighbors
- Decision Trees and Ensemble Models
- Unsupervised Learning
- Deep Learning

---

## Author

Mannat  
B.Tech – Artificial Intelligence and Machine Learning  

This repository is part of a structured learning journey focused on building strong theoretical foundations along with practical machine learning skills.
