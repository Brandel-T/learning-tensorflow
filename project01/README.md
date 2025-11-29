# Projects: Linear Regression with TensorFlow

Create, train and test a linear regression model with tensorflow using random data.

* In the _1rst verison_, the model learn with a **learning rate** of `0.01` and calculates the gradient using the the `gradient` method of the **GradientTape API** of TensorFlow.

* In the _2nd verison_ of the model, we use the `Stochastic Gradient Descent (SGD)` optimizer from keras optimizers API.

## Key Take-Aways

### GradientTape API

The gradient descent algorithm happens in two steps: the feed-forward and the backward propagation. For TensorFlow to remember the results of the operations (math ops in each nodes in the tf graph) executed during the model execution. The GradientTape is a mechanism under TensorFlow to **record** every ops (operations) in a list of ops during the feedforward pass of the neural network.

During the backward pass, tensorFlow will then traverse the **"recorded ops"** backward and calculate the `gradient` (the derivative) of the loss function with respect to the *"trainable parameters"* (`weight` and `bias`)

Tf "records" the relevant ops executed in the context of the `tf.GradientTape` onto a **`tape`** [[1]]

[1]: https://www.tensorflow.org/guide/autodiff#gradient_tapes "GradientTape API doc in TensorFlow"
