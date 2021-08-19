Batch normalization is to make the output of each layer have a zero mean and unit variance. The formula for batch normalization is listed in the following figure from the [original paper](https://arxiv.org/pdf/1502.03167.pdf).

![Screenshot from 2021-08-18 23-45-19](https://user-images.githubusercontent.com/7908886/130005825-ecfb68fd-587e-407a-8b7c-0bd265caa937.png)

However, this equation only shows the forward propagation, the real tricky part is how to calculate the backward propagation. There are two ways to demonstrate this. The first one is to use the computation graph. [This post](https://kratzert.github.io/2016/02/12/understanding-the-gradient-flow-through-the-batch-normalization-layer.html) is a good resource that uses this method to explain the backward propagation.

