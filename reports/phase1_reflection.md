# Phase 1 Reflection: Linear Models (Classical Machine Learning)

## Overview

This document summarizes my learning and reflections after completing **Phase 1: Linear Models**.
The goal of this phase was not only to train models, but to deeply understand how linear models behave,
their assumptions, limitations, and how to improve them responsibly.

The experiments were conducted using the Boston Housing dataset and implemented in a structured,
step-by-step manner.

---

## Models Covered

- Simple Linear Regression (single feature)
- Multiple Linear Regression
- Linear Regression with all features
- Ridge Regression (L2 Regularization)
- Lasso Regression (L1 Regularization)

---

## Key Learnings

### 1. Linear Regression Assumptions Matter

Linear regression assumes:
- Linearity between features and target
- Independence of errors
- Constant variance of errors
- No strong multicollinearity

Through residual analysis, I observed that these assumptions are often violated in real datasets,
leading to underfitting or systematic errors.

---

### 2. Single-Feature Models Are Interpretable but Weak

Using one feature (such as RM or LSTAT):
- Made the model easy to interpret
- Helped understand slope, intercept, and direction of influence
- Clearly demonstrated underfitting through residual plots

This showed that interpretability alone is not sufficient for good predictive performance.

---

### 3. Feature Combination Improves Generalization

Combining complementary features (RM + LSTAT):
- Reduced structured residual patterns
- Improved generalization on test data
- Highlighted the importance of feature engineering over algorithm changes

This reinforced the idea that **better features often matter more than more complex models**.

---

### 4. Multicollinearity Affects Coefficient Stability

Using all available features:
- Improved predictive performance
- Introduced multicollinearity
- Made coefficient interpretation unreliable

This demonstrated that good accuracy does not always imply a trustworthy or stable model.

---

### 5. Role of Regularization

#### Ridge Regression
- Shrinks coefficients
- Handles multicollinearity
- Improves model stability without removing features

#### Lasso Regression
- Shrinks coefficients and sets some to zero
- Performs automatic feature selection
- Produces simpler and more interpretable models

Regularization helped balance bias and variance and made linear models more reliable.

---

## Importance of Residual Analysis

One of the most important lessons from this phase was that:
- Evaluation metrics alone are insufficient
- Residual plots reveal underfitting, non-linearity, and systematic errors

Residual analysis became the primary diagnostic tool throughout this phase.

---

## Mistakes and Corrections

- Initially underestimated the importance of data scaling for regularization
- Learned that strong correlation does not imply linear suitability
- Realized that adding features is often a better fix than switching algorithms

Each mistake improved conceptual clarity and understanding.

---

## When Linear Models Work Well

- Relationships are approximately linear
- Features are meaningful and well-engineered
- Interpretability is important
- Dataset size is moderate

---

## When Linear Models Struggle

- Strong non-linear relationships
- Complex feature interactions
- Highly correlated features without regularization
- Extreme outliers

---

## Conclusion

Phase 1 provided a strong conceptual and practical foundation in classical machine learning.
Understanding linear models deeply has clarified:
- Why more complex models exist
- When to use simple models
- How to diagnose and fix model issues systematically

This phase has prepared me to move confidently into more complex machine learning models
while maintaining a principled and analytical approach.

---

## Next Phase

The next phase will focus on **classification models**, starting with:
- Logistic Regression
- k-Nearest Neighbors
- Decision Trees

The emphasis will continue to be on understanding model behavior, assumptions, and evaluation.
