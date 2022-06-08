# Training
```
Usage: train.py [OPTIONS]

Options:
  -m, --model [resnet18|inception_v3|vision_transformer|bag_of_words]
                                  Model architechture.  [required]
  -d, --dataset [plant|plant_golden|leaf]
                                  Already available dataset to use to train
                                  the model. Give either -d or -csv, not both.
  -csv, --data-csv TEXT           Full file path to dataset CSV-file created
                                  during segmentation. Give either -d or -csv,
                                  not both.
  -b, --binary                    Train binary classifier instead of
                                  multiclass classifier.  [default: False]
  -bl, --binary-label INTEGER     Binary label when dataset has more than two
                                  labels. Classification is done using one-vs-
                                  rest, where the binary label corresponds to
                                  the one compared to other labels.
  -p, --params-file TEXT          Full file path to hyperparameter-file used
                                  during the training. File must be a YAMl
                                  file and similarly structured than
                                  hyperparams.yaml.
  -pn, --params-name TEXT         Name for the set of hyperparameter values to
                                  use. This is the top level name from the
                                  file, for example
                                  "resnet18_plant_multiclass".
  -aug, --augmentation / -no-aug, --no-augmentation
                                  Use data-augmentation for the training.
                                  [default: aug]
  -s, --save / -nos, --no-save    Save the trained model and add information
                                  to model dataframe.  [default: s]
  -v, --verbose                   Print verbose logs.  [default: False]
  --help                          Show this message and exit.
```
In the training step, we train a classifier using a CSV file that must contain the following columns:

- `Condition` that corresponds to the human-readable class of the plant/leaf, eg. `Healthy`
- `Split masked image path` that corresponds to the *relative* path of the image that is a masked image containing one plant or leaf. The path is relative to the `DATA_FOLDER_PATH` that was set in the Installation step. An example path would be `Separated_plants/Trial_01/Dataset_01/Background_included/77-1-PS_Tray_397/plant_index_1.png`. The full path is formed automatically by combining `DATA_FOLDER_PATH` with the relative path.
- `Label` that corresponds to an integer label of the condition, eg. `2`

CSV file doesn't need to be given if using ready-made `plant`, `plant_golden` or `leaf` datasets containing sweet potato images. The segmentation script automatically creates the `Split masked image path` and `Label` columns.

## Listing arguments

To list all the arguments, run

```
python train.py --help
```

## Arguments

Here is an explanation of the arguments:

- Model argument (`-m` or `--model`) specifies which model architecture to use. **This argument is required.** Accepted values are `resnet18`, `inception_v3`, `vision_transformer` or `bag_of_words`. In general, `resnet18` and `inception_v3` models are the easiest to train and get good results consistently. If you want to know the optimal model with the best parameters for new dataset, you should run [hyperparameter search](https://github.com/Jakoviz/Infected-sweetpotato-classification/wiki/Hyperparameter-seach) first.
- Dataset argument (`-d` or `--dataset`) specifies which *ready-to-made* dataset to use for the training. Accepted values are `plant`, `plant_golden` or `leaf`. **You must give either `-d` or `-csv` argument, but not both.**
- CSV argument (`-csv` or `--data-csv`) specifies which *custom* dataset to use for the training. The argument must contain **the full file path** to the CSV file. **You must give either `-d` or `-csv` argument, but not both.**
- Binary argument (`-b` or `--binary`) specifies if you want to train the classifier to do binary classification. The dataset can contain more than two labels even if you do binary classification, in that case the classification is done as one-vs-rest classification. **You must also give binary label argument (`-bl` or `--binary-label`) if you do binary classification and your dataset contains more than two labels.**.
- Binary label argument (`-bl` or `--binary-label`) is **required when doing binary classification** with a dataset containing more than two labels/conditions. Binary label is used to divide the dataset into one-vs-rest, where the binary label becomes 1 and the rest of the labels become 0 for the classification. If for example you have conditions `CSV`, `FMV`, `Healthy` and `VD` that have corresponding labels `0`, `1`, `2` and `3` and you want to do VD-vs-Non-VD classification, you give `3` as the argument that corresponds to the `VD` label.
- Parameters file argument (`-p` or `--params-file`) specifies the **full file path** to the hyperparameters file. *We use hyperparams.yaml file as a default*. The given file must be a YAML file and follow precisely the same structure as the original file.
- Parameters name argument (`-pn` or `--params-name`) specifies the (top-level/the leftmost) name of the hyperparams from the hyperparameters-file. If we added new  hyperparameter set in the hyperparameter search called `my_new_hyperparams`, we would use this name as parameter here. If the name is not given, we try to find the correct name with `<model-name>_<dataset name>_<binary/multiclass>`.
- Data augmentation argument (`-a`/`--augmentation` or `-no-aug`/`--no-augmentation`) specifies if to use data augmentation techniques during the training. *We use the data augmentation as a default if no flag is given.* Unless you know you don't want data augmentation, leave it as it is.
- Save argument (`-s`/`--save` or `-nos`/`--no-save`) specifies if the trained model should be saved. *We save the model as a default.* You can give the `--no-save` argument if you want to dry-run the training process.
- Verbosity argument (`-v` or `--verbose`) specifies if print more specific logs during the training.

## Outputs

Unless `-nos`/`--no-save` flag is used, after the training we store the trained model file (`.pt`-file for ResNet, Inception V3 and Vision Transformer, `.joblib`-file for Bag-of-visual-words) to `DATA_FOLDER_PATH/models` folder and the training results in `DATA_FOLDET_PATH/models.csv` which contains all trained models.

## Listing trained models

You can list all the trained models with:

```
python3 help.py -l
```

You can find the information for the trained models also from the `DATA_FOLDER_PATH/models.csv` file.

## Examples

Train ResNet18 classifier using existing plant dataset

```
python3 train.py -m resnet18 -d plant
```

Train ResNet18 classifier using existing plant dataset as a binary classifier as VD vs Non-VD. Conditions for the dataset are `CSV`, `FMV`, `Healthy` and `VD` that have corresponding labels `0`, `1`, `2` and `3`.

```
python3 train.py -m resnet18 -d plant -b -bl 3
```

Train Inception V3 classifier specifying custom hyperparameter file

```
python3 train.py -m inception_v3 -p /full/path/to/the/hyperparams_custom.yaml
```

Train Inception V3 classifier using a custom dataset

```
python3 train.py -m inception_v3 -csv /full/path/to/the/custom_dataset.csv
```

Train Vision Transformer binary classifier using a custom dataset as one-vs-rest with the conditions `CSV`, `FMV`, `Healthy` and with the corresponding labels `0`, `1` and `2`. We want to train Healthy vs Not-Healthy classifier.

```
python3 train.py -m vision_transformer -csv /full/path/to/the/custom_dataset.csv -b -bl 2
```

Train bag-of-vision-words classifier with verbose logs using existing leaf dataset

```
python3 train.py -m bag_of_words -d leaf -v
```

Train ResNet classifier without image augmentation using existing leaf dataset and custom hyperparameter set

```
python3 train.py -m resnet18 -d leaf --no-augmentation -pn my_custom_hyperparams
```

Train Inception V3 classifier with existing plant_golden dataset without saving the model

```
python3 train.py -m inception_v3 -d plant_golden --no-save
```