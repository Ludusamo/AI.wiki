#Single Layer Perceptron Model

The single layer perceptron model is a type of neuronal model. In a neural network, the single layer perceptron is the simplest form and is used for classifying patterns that are linearly separable.

This model only contains a single neuron that has adjustable synaptic weights and biases.


##Problem
To apply the knowledge of this model, this problem was completed:

Given Data:

| Classification | Parameter 1 | Parameter 2 |
|----------------|-------------|-------------|
| Category 1     | 121         | 16.8        |
| Category 1     | 114         | 15.2        |
| Category 2     | 210         | 9.4         |
| Category 2     | 195         | 8.1         |

Given the above data, train a single layer perceptron model to classify unknown objects into the two categories.

Unknown object: Parameter 1 = 140; Parameter 2 = 17.9


##Learning

In order to achieve learning in the model, a simple algorithm was employed called the Perceptron Convergence Algorithm:

x(n) = (m+1) x 1 - input vector

     = [+1, x1(n), x2(n), ... xm(n)]^T

w(n) = (m+1) x 1 - weight vector

     = [b(n), w1(n), w2(n), ... wm(n)]^T

b(n) = bias

y(n) = actual response

d(n) = desired response


##Example Calculation


##Training Calculation


##Collected Data