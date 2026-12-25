# ReLU vs Sigmoid Activations

[Open the notebook](../NN_Training.ipynb)

## Objective and approach

Train two Keras networks on Fashion-MNIST, identical except for the hidden activation (128 and 64 units), for 20 epochs with Adam, and compare training loss.

## Run

Install `requirements-nn.txt` and run the notebook from top to bottom. Keras downloads Fashion-MNIST on first use.

## Saved results

The notebook plots training loss per epoch for both activations.

![Saved training loss](nn-training.png)

## Limitations and next steps

Test accuracy is not evaluated and only one seed is used. Report test and validation results over several runs.
