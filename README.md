# Kaggle House Prices Regression Competition

## 📋 Project Overview

This project tackles the **House Prices: Advanced Regression Techniques** Kaggle competition. The goal is to predict house prices in Ames, Iowa using advanced regression techniques and machine learning models.

## 🎯 Competition Goal

Given 79 explanatory variables describing residential properties in Ames, Iowa, the task is to predict the final price of each home. This is a regression problem where accuracy is measured using Root Mean Squared Error (RMSE) on the log-transformed target variable.


## 🔍 Data Description

### Dataset Information
- **Training Set**: Housing data with 79 features and price labels
- **Test Set**: Housing data without price labels for final predictions
- **Target Variable**: `SalePrice` (log-transformed for evaluation)
- **Features**: Mix of numerical and categorical variables

### Key Preprocessing Steps
1. **Missing Value Handling**: Imputation strategies for various feature types
2. **Categorical Encoding**: One-hot encoding and ordinal encoding approaches
3. **Feature Scaling**: StandardScaler for linear models (v02-v05)
4. **Feature Engineering**: Creation of new features to capture price-relevant patterns

## 📊 Models Trained

| Version | Model Type | Features | Approach |
|---------|-----------|----------|----------|
| v01 | Linear Regression | Original | Baseline |
| v02 | Linear Regression | Original | Log-transformed target |
| v03 | Ridge Regression | Scaled | L2 regularization |
| v04 | Lasso Regression | Scaled | L1 regularization |
| v05 | Random Forest | Scaled | Ensemble method |
| v06 | XGBoost | Original | Gradient boosting |
| v07 | Ridge/Lasso | Ordinal Encoding | Alternative encoding |
| v08 | Ridge/Lasso | Feature Engineering v1 | New features |
| v09 | XGBoost | Feature Engineering v2 | Advanced engineering |
| v10 | XGBoost | Feature Engineering v2 | Improved hyperparameters |

## 📈 Workflow

### Phase 1: Data Exploration
- Run `notebooks/01_eda.ipynb` for comprehensive data analysis
- Review `data/correlation_matrix.csv` for feature correlations
- Analyze `data/data_description.txt` for feature information

### Phase 2: Preprocessing
Choose based on your approach:
- **Standard Scaling**: `notebooks/02_preprocessing.ipynb`
- **No Scaling**: `notebooks/03_preprocessing_no_scaling.ipynb`
- **Ordinal Encoding**: `notebooks/04_preprocessing_ordinal_encoding.ipynb`
- **Feature Engineering**: `notebooks/05_preprocessing_feature_engineering.ipynb` or `notebooks/06_preprocessing_feature_engineering_improv.ipynb`

### Phase 3: Model Training
- Train and evaluate models using notebooks in `Model Training/` folder
- Experiment with different algorithms and hyperparameters
- Track results in `experiment_log.csv`

### Phase 4: Submission
- Generate predictions on test set
- Save submission in `submissions/` folder
- Follow Kaggle's submission format

## 🛠️ Requirements

```
Python 3.7+
scikit-learn
xgboost
pandas
numpy
matplotlib
seaborn
jupyter
joblib
```

## 📝 Experiment Log

Track all experiments and their performance metrics in `experiment_log.csv`. This helps identify which approaches work best and document the iteration process.

## 💡 Key Insights & Findings

- **Feature Importance**: Check tree-based models (Random Forest, XGBoost) for feature importance
- **Log Transform**: Target transformation often improves linear model performance
- **Feature Engineering**: Custom features can capture domain knowledge and improve predictions
- **Regularization**: Ridge and Lasso regressions prevent overfitting in scaled features
- **Ensemble Methods**: XGBoost generally provides competitive results on this dataset

## 📊 Performance Metrics

- **Metric**: Root Mean Squared Error (RMSE) on log-transformed predictions
- **Evaluation**: 5-fold cross-validation during training
- **Test Results**: Check submission scores on Kaggle leaderboard

## 🔗 Resources

- [Kaggle Competition](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)

## 📝 Notes

- All model files are saved as `.joblib` for easy loading with scikit-learn
- Multiple preprocessing strategies allow comparison of different approaches
- Feature engineering iterations (v1, v2) show iterative improvement process
- Experiment log tracks all iterations for reproducibility

---

