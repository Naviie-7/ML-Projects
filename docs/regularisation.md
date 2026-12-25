# Ridge Regularisation and the Bias-Variance Tradeoff

[Open the notebook](../Regularisation.ipynb)

## Objective and approach

Fit a degree-12 polynomial to 60 noisy samples of y = x² to demonstrate overfitting, then apply closed-form ridge regression in NumPy and compare training and test error across regularisation strengths from 1e-5 to 1e5.

## Run

Install `requirements.txt` and run the notebook from top to bottom. The data is generated in the notebook with a fixed seed.

## Saved results

The unregularised degree-12 fit records a training MSE of **2.60** and a test MSE of **3.84**.

![Saved ridge error curves](regularisation.png)

## Limitations and next steps

The data is synthetic and uses a single 70/30 split. The ridge section uses unscaled polynomial features, so the penalty affects each degree unevenly. Standardize them and select alpha by cross-validation.
