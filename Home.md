--Work in Progress--


## Perceptron
> "The Navy revealed the embryo of an electronic computer today that it expects will be able to walk, talk, see, write, reproduce itself and be conscious of its existence." 
>
> -New York Times, 8 July of 1958


As one of the earliest forms of artificial neural networks, the perceptron uses a single layer to perform a linear, binary classification. By using an iterative optimization strategy, it minimizes a cost function on training data to find optimal values for its parameters consisting of one weight value for each input dimenionsion as well as a single bias value.


[comment]: <> (In its most basic form, the perceptron uses a heaviside activation function and performs a stochastic gradient descent to adapt to those training samples that are classified with the wrong label. )

[comment]:![](https://github.com/mopladin/NeuroticNetworks/blob/master/example_images/perceptron.png)

By updating a weight vector according to the error incurred on individual training samples, the perceptron performs a stochastic gradient descent. When using a sigmoid activation function, the error term is used as a factor to the update step.

In the following animation, a single-layer perceptron with a sigmoid activation function is trained on two one-dimensional sample points. In the plot on the left, the horizontal axis represents the one-dimensional feature space. The vertical axis represents the probability for the sample belonging to either class of 0 or 1.
The right plot shows the likelihood for a correct evaluation of the training samples according to a probabilistic interpretation of the activation on the left. Over the course of the training epochs the weight vector and bias value are adjusted, so that the sigmoid function is iteratively scaled and translated. Under the principle of maximum likelihood, higher values represent a better fit of the parameters.

![](https://github.com/mopladin/NeuroticNetworks/blob/master/example_images/perceptron_sigmoid1D.gif)
