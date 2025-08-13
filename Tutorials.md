This folder contains tutorials made in Python Notebooks to understand PyTorch and basic Neural Networks. PyTorch is used in the main code to create Neural Networks based on the U-Net architecture.

# Index

- [PyTorch](#pytorch)
- [Neural Networks](#neural-networks)

# PyTorch

PyTorch is an open-source machine learning library developed by Facebook's AI Research lab (FAIR). It's widely used for building and training deep learning models, especially in research and production.

## Key Features

- **Tensors**: PyTorch handles data using tensors, which are similar to NumPy arrays. This makes them easier to understand if you're already familiar with NumPy. Tensors can run on both CPU and GPU, allowing for fast computation.

- **Autograd**: PyTorch includes `autograd`, a powerful automatic differentiation engine used to compute gradients for optimization.

- **Neural Networks (`torch.nn`)**: PyTorch provides a set of pre-built classes through `torch.nn`, which act as building blocks for creating complex neural network architectures.

- **Dynamic Computation Graphs**: PyTorch uses a dynamic computation graph (define-by-run), which means the graph is built at runtime. This makes the framework easier to debug and more flexible.

- **GPU Support**: PyTorch integrates well with CUDA (NVIDIA’s GPU API), enabling accelerated model training on GPUs.

## Credits

The following tutorials were extracted and adapted from:
- [PyTorch.org](https://docs.pytorch.org/tutorials/beginner/introyt/introyt_index.html)
- [YouTube Playlist](https://www.youtube.com/playlist?list=PL_lsbAsL_o2CTlGHgMxNrKhzP97BaG9ZN)

## Dataset

To test PyTorch’s capabilities (neural network creation and training), it is define a problem that can be solved using a neural network. For this purpose, it was selected **digit classification using the MNIST dataset**.

## Notebooks

These tutorials consist of YouTube videos and the following Python Notebooks:

---

### Tensors

This notebook gives an overview of torch tensors, including how to create and manipulate them.

**Creation methods:**

- `torch.empty(shape)`
- `torch.zeros(shape)`
- `torch.ones(shape)`
- `torch.rand(shape)`
- `torch.empty_like(tensor)`
- `torch.zeros_like(tensor)`
- `torch.ones_like(tensor)`
- `torch.rand_like(tensor)`
- `torch.tensor(data)` – creates a tensor from a tuple, list, array, or existing tensor

**Data types:**

- `torch.bool`
- `torch.int8`
- `torch.uint8`
- `torch.int16`
- `torch.int32`
- `torch.int64`
- `torch.half`
- `torch.float`
- `torch.double`
- `torch.bfloat`

**Useful methods:**

- `clone()` - copy tensor
- `to()` - set datatype or device
- `detach()` - disable autograd
- `unsqueeze(dim)` - adds dimension in given position
- `squeeze(dim)` - delete dimension in given position
- `reshape(shape)` - change shape

### Autograd

This notebook gives an overview on Autograd calculation, the role of Autograd in trainning and how to turn it on and off as needed

When two tensors are use to make an operation, the resulting tensor keep information about the two "parent" tensors and the operation made. This information could be later use to calculate the gradient of the tensor with the function `backward()`. This process is known as Autograd.

### Building models

This notebook gives an overview on the class `torch.nn.Module` and `torch.nn.Parameter`

Normally, classes inherit from `Module` and have a `forward()` method where operations are performed.

*torch.nn basic model functions:*

- `Module` - base class meant to encapsulate behaviors specific to Pytorch Model and their components.
- `Linear()` - Fully connected neuron layer for vector process.
- `Softmax()` - Normalization layer given by: $$Softmax(z_j) = \frac{e^{z_j}}{\sum_{i=1}^{N}e^{z_i}}$$.
- `Conv2D()` - 2D convolution layer for matrix process.
- `MaxPooling()` - Matrix dimension reduction function by maximum value.
- `AveragePooling()` - Matrix dimension reduction function by average value.
- `ReLu()` - Activation function given by: $$ReLu(x) =u(x)x$$.
- `LeakyReLu()` - Activation function given by $$LeakyReLu(x)=u(-x)\alpha x + u(x)x$$.
- `Sigmoid()` - Activation function given by: $$Sigmoid(x)=\frac{1}{1+exp(-x)}$$.

### Tensorboard

This notebook gives an overview on Tensorboard tool to analyze models inner function.

### Training

This notebook gives an overview on model training, introducing:

- `Dataset` - base class meant to encapsulate behaviors specific to Pytorch Model and their components.
- `DataLoader` - Fully connected neuron layer for vector process.
- `transform` - Normalization layer given by: $$Softmax(z_j) = \frac{e^{z_j}}{\sum_{i=1}^{N}e^{z_i}}$$.
- Loss function - Way to calculate loss and gradient
- Optimizer - Way to use gradient information, all optimizers have learning rate `ln` which indicates the step size in gradient decent direction and are appley in model parameters.
- Training loop - Iterative loop compound by epochs where model calculate gradient and actualize parameters.

# Neural networks

## Datasets

### Minst

### Bowl

#### Data y

#### Data z

## Notebooks

### Practice

#### Introduction

#### AutoGrad

#### CNN

#### MLP

#### RNR

### Networks

## Auxiliary

### Models

### Utils