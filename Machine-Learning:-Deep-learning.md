# Simple neural network types

Defined by the activation function:
- Linear
- Binary threshold
- Rectified Linear
- Sigmoid

# Complex neural network types

- Feed-forward Neural Networks: information only goes in one way
- Recurrent Neural Networks (RNNs): loops between neurons
- Convolutional Neural Networks (CNNs)

# Playground

https://playground.tensorflow.org/

# Guide

Steps:
1. Determine type: classification or regression
2. Input layer: The number of neurons comprising that layer is equal to the number of features (columns) in your data. Some NN configurations add one additional node for a bias term
3. Output layer: if regression, one neuron. If classification, one neuron or one per label using softmax
4. Hidden layers: One hidden layer is sufficient for the large majority of problems. The optimal size of the hidden layer is usually between the size of the input and size of the output layers. For most problems, one could probably get decent performance (even without a second optimization step) by setting the hidden layer configuration using just two rules: (i) the number of hidden layers equals one; and (ii) the number of neurons in that layer is the mean of the neurons in the input and output layers.

More info:
https://stats.stackexchange.com/questions/181/how-to-choose-the-number-of-hidden-layers-and-nodes-in-a-feedforward-neural-netw