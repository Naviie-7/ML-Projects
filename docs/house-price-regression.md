# House Price Regression with Ridge and Lasso

[Open the notebook](../House_Price_Regression.ipynb)

## Objective and approach

Predict sale prices on the Ames housing data. Explore correlations and missing values, impute and one-hot encode, add total area, bathroom, and house age features, and log-transform skewed columns including `SalePrice`. Implement the normal equation, ridge, lasso (coordinate descent), k-fold cross-validation, and an alpha grid search in NumPy.

## Run

Install `requirements.txt`, download `train.csv` from the Kaggle competition into the repository root (see [dataset setup](../DATASETS.md#ames-housing)), and run the notebook from top to bottom. The lasso grid search can be slow.

## Saved results

No saved outputs are included. RMSE values are in log-price units, not dollars.

## Limitations and next steps

Imputation and skew selection use the full data before splitting, which leaks some test information. Features are not standardized before ridge and lasso. A web app version lives in [House_Price_Predictor](https://github.com/Naviie-7/House_Price_Predictor).
