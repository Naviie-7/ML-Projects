# Breast Cancer Classification with Logistic Regression

[Open the notebook](../Logistic_Regression.ipynb)

## Objective and approach

Classify tumours in the Wisconsin breast cancer dataset (569 samples, 30 features; 1 = benign, 0 = malignant). Split the data by class into 80% training and 20% test sets, standardize with training statistics, and implement the sigmoid, log-loss, and gradient descent in NumPy (learning rate 0.01, 1,000 iterations). Sweep decision thresholds and plot precision-recall and ROC curves.

## Run

Install `requirements.txt` and run the notebook from top to bottom. The dataset ships with scikit-learn, so no download is needed.

## Saved results

At a 0.5 threshold, the test set gives accuracy **0.973**, precision **0.959**, and recall **1.000** for the benign class. The false positive rate is **0.071**, meaning 3 of 42 malignant cases are classed as benign.

![Saved ROC curve](logistic-regression.png)

## Limitations and next steps

Results come from one split of a small dataset. The threshold sweep uses the test set, so use a separate validation set before choosing a threshold. Treating malignant as the positive class would make the metrics easier to interpret. Add cross-validation and regularization. This is a learning exercise, not a diagnostic tool.
