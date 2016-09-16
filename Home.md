# Welcome to the Simple Deep Learning Primer

## Jupyter

[Jupyter](http://jupyter.org/) is a great way to interactively write and run code. Jupyter can be run on AWS easily and at scale, so it's an interesting way to get started quickly. The [Jupyter on AWS](https://github.com/scicolabs/jupyter-aws) GitHub repository contains an AWS CloudFormation template that makes it really easy to deploy a configured Jupyter environment with a number of default libraries already installed. In fact, it will even provide NVIDIA CUDA support if you choose a GPU capable instance type.

To get started, checkout the repository mentioned above, e.g.

`git clone https://github.com/scicolabs/jupyter-aws.git`

This will checkout a CloudFormation template which you can use to spin up your Jupyter environment from the AWS Console.

## Python Libraries

[Theano](http://deeplearning.net/software/theano/) and [TensorFlow](https://www.tensorflow.org/) are two commonly used Deep Learning libraries.