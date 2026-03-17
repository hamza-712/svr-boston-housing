# SVR Regression — Boston Housing

**File:** `Copy of XGBoost Boston housing.ipynb`

## Overview
House price prediction on the Boston Housing dataset using Support Vector Regression (SVR) with outlier removal and feature selection.

## Key Details
- **Dataset:** Boston Housing — 506 samples, 13 features
- **Model:** SVR (RBF kernel, C=1000, gamma=0.1)
- **Target:** Median house value (MEDV)

## Approach
1. Load Boston Housing data
2. Outlier detection and removal using IQR method
3. Feature selection: 8 most correlated features retained
4. Log1p transformation on target variable
5. SVR training with optimized hyperparameters
6. 10-fold cross-validation

## Results
| Metric | Value |
|--------|-------|
| 10-fold CV MSE | **-0.05** |
