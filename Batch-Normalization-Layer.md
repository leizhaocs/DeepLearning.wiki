Batch normalization is to make the output of each layer have a zero mean and unit variance.

## Forward propagation

The following figure from the [original paper](https://arxiv.org/pdf/1502.03167.pdf) shows how to compute the forward propagation of batch normalization layer.

![Screenshot from 2021-08-18 23-45-19](https://user-images.githubusercontent.com/7908886/130005825-ecfb68fd-587e-407a-8b7c-0bd265caa937.png)

For training, we first compute the mean (<img src="https://render.githubusercontent.com/render/math?math=\mu_B">) and variance (<img src="https://render.githubusercontent.com/render/math?math=\sigma_B^2">) of each input batch, as shown in the first two equations in the above figure. The mean and variance are calculated along the batch, width and height dimensions, only the channel dimension will be preserved. That is, if the input (<img src="https://render.githubusercontent.com/render/math?math=x">) is a four-dimensional tensor (<N,C,H,W>), the mean and variance are both vectors that contain C elements. Then we normalize the input by using this mean and variance to get <img src="https://render.githubusercontent.com/render/math?math=\hat{x}"> as shown in the third equation in the above figure. Finally, we multiply <img src="https://render.githubusercontent.com/render/math?math=\gamma"> and subtract <img src="https://render.githubusercontent.com/render/math?math=\beta">. Both <img src="https://render.githubusercontent.com/render/math?math=\gamma"> and <img src="https://render.githubusercontent.com/render/math?math=\beta"> are trainable parameters of this batch normalization layer, just like the filters and bias in conv layers. Both <img src="https://render.githubusercontent.com/render/math?math=\gamma"> and <img src="https://render.githubusercontent.com/render/math?math=\beta"> are also vectors that contain C elements.

Then we update the running mean and variance using this batch mean and batch variance:

<img src="https://render.githubusercontent.com/render/math?math=\mu_R = 0.99*\mu_R + 0.01*\mu_B">

<img src="https://render.githubusercontent.com/render/math?math=\sigma_R^2 = 0.99*\sigma_R^2 + 0.01*\sigma_B^2">

## Backward propagation

The real tricky part is how to calculate the backward propagation. There are two ways to demonstrate this. The first one is to use the computation graph. [This post](https://kratzert.github.io/2016/02/12/understanding-the-gradient-flow-through-the-batch-normalization-layer.html) is a good resource that uses this method. The second way is to use hand calculation to explain how to calculate the backward propagation. [This post](https://kevinzakka.github.io/2016/09/14/batch_normalization/) is a good resource that uses this method.



