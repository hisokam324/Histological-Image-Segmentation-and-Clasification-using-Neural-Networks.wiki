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

# Neural Networks

Neural networks are computational models inspired by the functioning of the human brain. Their purpose is to emulate the brain’s ability to process information and recognize patterns.

The human brain is composed of numerous interconnected neurons distributed across different regions. Each neuron receives signals from a group of other neurons, processes them, and transmits the information onward. Artificial neural networks aim to replicate this behavior through units called artificial neurons. These neurons receive input signals, weight them according to specific parameters, sum them, apply an activation function, and then transmit the result.

The most basic neural network structures organize artificial neurons into interconnected layers. These layers are typically classified into three types: the input layer, which receives the data; one or more hidden layers, where intermediate processing takes place; and the output layer, which delivers the final result.

The creation of a neural network involves two main stages. First, the model’s architecture must be defined, specifying the number of layers, the number of neurons in each layer, and the interconnections between them. Second, the training process is carried out, during which the network’s generated output is compared to the expected output in order to calculate the resulting error. An optimization algorithm—commonly gradient descent—is then applied to adjust the network’s weights in the direction that minimizes this error. This procedure is repeated iteratively until the model achieves a satisfactory level of accuracy or learning become inefficient. 

## Datasets

To test Neural Networks models in this folder, they are training using que following datasets.

### MNIST

The MNIST dataset (Modified National Institute of Standards and Technology) is a collection of handwritten digit images, commonly used to train machine learning models, particularly for image classification tasks.

### Data Science Bowl 2018

The Data Science Bowl 2018 dataset is a collection of divergent medical images, meant for a nuclei segmentation competition in [Kaggle](https://www.kaggle.com/competitions/data-science-bowl-2018)

#### Data Y

Portion of dataset with images and mask for nuclei segmentation.

#### Data Z

Portion of dataset with images for autoencoder training, containing and expanding Data_Y images.

## Notebooks

This tutorial consist in [OpenFing](https://open.fing.edu.uy/courses/dlbioim/) videos and the following notebooks.

### Pre existing

#### Introduction

Handwritten digit recognition over MNIST dataset with manual feature extraction. This was made by 2 methods using 2 features. Fist method divide images in upper and lower half and calculates mean in each half. Second method calculates mean and standard deviation of the whole image.

#### AutoGrad

This notebook gives an overview on pytorch autograd by 3 simple tasks.

- Calculate gradient
- Finding roots
- Train basic multi layer perceptron

#### MLP

This notebook gives an overview on multi layer perceptron over MNIST dataset. Images are vectorized (converted from a matrix to a one-dimensional vector), this process loss some structural information.

#### CNN

This notebook gives an overview on convolutional neural networks over MNIST dataset. This model convolutes kernels over matrix (image or feature map), preserving structural information.

#### RNN

This notebook gives an overview on recurrent neural networks over a manual sin dataset. This model use a Time series vector as input to calculate another Time series vector output, "predicting future".

- Create sin dataset with 3 parts: present, near future and distant future.
- Use present to predict near future.
- Use near future predictions to estimate far future.

### New

#### UNet

This notebook gives an overview on UNet training over Data_Y dataset. 

#### Auto

This notebook gives an overview on Autoencoder training over Data_Z dataset. 

#### Transfer

This notebook gives an overview on transfer learning between the Autoencoder and UNet models. 

## Auxiliary

Auxiliary Python files

### Compres_y

Extracts Data_Y and Data_Z from Data Science Bowl 2018 dataset.

### Models

Implementation of 4 layers UNet and Autoencoder models using Pytorch.

### Utils

General functions used by many notebooks.

- `select_device()` - Search if GPU is available. If is available select GPU, if not select CPU.
- `load_images()` - Load Data_Y or Data_Z images and masks(only on Data_Y).
- `create_loader()` - Create DataLoaders from data.
- `dice()` - calculates Dice coefficient.
- `jaccard()` - calculates Jaccard index.
- `test_similaruty()` - calculates Dice and Jaccard.