# New Training Structure

Process to add a new training.

## Dataset

Create `load.py` file to make `DataLoader` from dataset.

- `get_loaders()` - Get `DataLoader` from data.

## Training and Testing

### configuration

Create `configuration.json` file with:
- path - Important paths.
  - models - `models.py` path.
  - history - History folder path.
  - hito - Hito folder path.
- image - Image information.
  - height - Image height.
  - width - Image width.
- train - Training information.
  - is clasification - Boolean indicating classification or segmentation.
  - device - "cuda" (GPU) or "cpu" (CPU).
  - gpu ram - GPU ram size for batch size calculation.
  - batch size - Images batch size. 
  - learn rate - Training learning rate.
  - epochs - Max epochs for training.
  - patience - Number of epochs without improvements before stopping training.
  - dropout - Dropout rate.
  - print epochs - Number of epochs between printing information.
  - use saved - Boolean indicating to load saved model parameters.
  - verbose - Boolean indicating to print information in console.
  - selected model - Integer indicating model index in "models:{all}" list.
- models - Models information.
  - all - List of models keys.
  - model key - Model information.
    - model - List of model class name, if list has length bigger than 2, transfer learning is applied, first base model and second transfer encoder.
    - get mask - Boolean indicating to load mask.
    - criterion - Loss criterion.
    - optimizer - optimizer method.

### Training

Create training files, using `load.py` and `utils.py` functions.

- BASE_DIR - File direction.
- to_Load - Boolean list of size indicating to load train, validation and test loaders. Default `[True, True, False]`.
- configuration - Load `configuration.json` file.
- configuration - Update with `utils.set_train()`.
- selected_model - select model with `utils.select_model()`. Or loop through all models.
- load loaders - Load loaders with `load.get_loaders()`.
- model, criterion, optimizer - Create with `utils.set_model()`.
- model - Train and update model with `utils.train_loop()`.

### Testing

Create testing files, using `load.py` and `utils.py` functions.

- BASE_DIR - File direction.
- to_Load - Boolean list of size indicating to load train, validation and test loaders. Default `[False, False, True]`.
- configuration - Load `configuration.json` file.
- configuration - Update with `utils.set_train()`.
- selected_model - select model with `utils.select_model()`. Or loop through all models.
- load loaders - Load loaders with `load.get_loaders()`.
- model, _, _ - Create with `utils.set_model()`.
- model - Train and update model with `utils.test_segmentation()` or `utils.test_clasification()`.

## Presentation

Create `graph.py` with `ulits.graph()`.

- BASE_DIR - File direction.
- `ulits.graph(BASE_DIR)` - Graph models results.

# Auxiliary

Auxiliary Python files.

## Utils

General functions used by other files.

- `select_device()` - Search if GPU is available. If is available select GPU, if not select CPU.
- `create_loader()` - Create DataLoaders from data.
- `save_json()` - Save model training and validation losses in a Json file located in history path.
- `select_model()` - Select model by console or use `configuration.json` default.
- `train()` - Basic train function meant for autoencoders, segmentation and classification.
- `test()` - Basic test function meant for autoencoder, segmentation and classification.
- `set_train()` - Set train hyperparameters from `configuration.json`.
- `set_model()` - Create and set model from `configuration.json`.
- `train_loop()` - Full train loop.
- `separate()` - Separate model keys list by having and not having mask.
- `dice()` - calculate Dice coefficient.
- `jaccard()` - Calculate Jaccard index.
- `test_segmentation()` - Test segmentation model.
- `test_clasification() - Test classification model.
- `graph()` - Create train and validation loss graph.

## Models

Implementation of models in Pytorch.

- `DoubleConv()` - Auxiliary class to implement double convolution.
- `UNet()` - 4 layers UNet with skip connections for segmentation.
- `Auto()` - 4 layers Autoencoder without skip connections.
- `ShortUNet()` - 3 layer UNet with skip connections for segmentation.
- `ShortAuto()` - 3 layer Autoencoder without skip connections.
- `UNetClas` - 4 layer UNet with skip connections and 2 fully connected layers for classification. 
- `CNN()` - 4 encoder layers and 2 fully connected layers for classification.
- `NetCNN()` - 2 convolution layers and 3 fully connected layers for classification.
- `NetMLP` - 3 fully connected layers for classification.
