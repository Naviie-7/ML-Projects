# House Price Regression with Ridge and Lasso

[Open the notebook](../House_Price_Regression.ipynb)

## Objective and approach

Predict sale prices on the Ames housing data. Explore correlations and missing values, impute and one-hot encode, add total area, bathroom, and house age features, and log-transform skewed columns including `SalePrice`. Implement the normal equation, ridge, lasso (coordinate descent), k-fold cross-validation, and an alpha grid search in NumPy. The last cells save the linear model and write a Streamlit app.

## Run

Install `requirements.txt`, download `train.csv` from the Kaggle competition into the repository root (see [dataset setup](../DATASETS.md#ames-housing)), and run the notebook from top to bottom. The lasso grid search can be slow. The final cells write `model.pkl`, `Model_metrics.txt`, `Feature_importance.png`, and `app.py`.

## Saved results

RMSE values are in log-price units. At alpha 1, 5-fold cross-validation gives mean RMSE **0.13** for ridge and **0.14** for lasso. The unregularized linear model has a test R² of **0.56**, against a training R² of **0.95**, which points to overfitting.

![Saved feature coefficients](house-price-regression.png)

## Limitations and next steps

Imputation and skew selection use the full data before splitting. Features are not standardized before ridge and lasso, and coefficient size is not a reliable measure of importance on unscaled features. The generated app does not apply the training log transforms to its inputs or convert the log prediction back to dollars. A separate app lives in [House_Price_Predictor](https://github.com/Naviie-7/House_Price_Predictor).
