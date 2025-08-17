# New Training Structure

Process to add a new training.

## Dataset

Create `load.py` file to make `DataLoader` from dataset.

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

## Utils

## Models