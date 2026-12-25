# Salary Prediction with Linear Regression

[Open the notebook](../Salary_Predictor.ipynb)

## Objective and approach

Predict salary from years of experience (30 records). Implement the mean squared error cost and gradient descent in NumPy (learning rate 0.01, 1,000 iterations), then plot the cost history and fitted line.

## Run

Install `requirements.txt`, place `salary_data.csv` at the repository root, and run the notebook from top to bottom.

## Saved results

The saved run learns a slope of **9,876.11** and an intercept of **22,920.49**, predicting **$92,053** for 7 years of experience.

![Saved regression line](salary-predictor.png)

## Limitations and next steps

All records are used for training, so no held-out error is reported. Add a train/test split and compare with the closed-form solution.
