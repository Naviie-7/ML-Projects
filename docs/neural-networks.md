# Handwritten Digit Recognition with a Neural Network

[Open the notebook](../Neural_Networks.ipynb)

## Objective and approach

Classify MNIST digits. First run a forward pass in NumPy with untrained weights (ReLU and softmax), then train a Keras network with one 25-unit hidden layer for 10 epochs.

## Run

Install `requirements-nn.txt` and run the notebook from top to bottom. Keras downloads MNIST on first use.

## Saved results

The trained model records a test accuracy of **0.961**. The untrained NumPy pass scores 0.075.

![Saved misclassified digits](neural-networks.png)

## Limitations and next steps

The NumPy section has no backpropagation. Training is not fully seeded. Implement backpropagation and compare with Keras.
