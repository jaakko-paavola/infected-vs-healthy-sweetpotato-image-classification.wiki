# Training

In the training step, we train a classifier using a CSV file that must contain the following columns:

- `Condition` that corresponds to the human-readable class of the plant/leaf, eg. `Healthy`
- `Split masked image path` that corresponds to the *relative* path of the image that is a masked image containing one plant or leaf. The path is relative to the `DATA_FOLDER_PATH` that was set in the Installation step. An example path would be `Separated_plants/Trial_01/Dataset_01/Background_included/77-1-PS_Tray_397/plant_index_1.png`. The full path is formed automatically by combining `DATA_FOLDER_PATH` with the relative path.
- `Label` that corresponds to an integer label of the condition, eg. `2`

CSV file doesn't need to be given if using ready-made `plant`, `plant_golden` or `leaf` datasets containing sweet potato images. The segmentation script creates the `Split masked image path` and `Label` columns automatically.

## Arguments

To list all the arguments, run

```
python train.py --help
```

Here is an explanation of the arguments:

- Model argument (`-m` or `--model`) specifies which model architecture to use. **This argument is required.** Accepted values are `resnet18`, `inception_v3`, `vision_transformer` or `bag_of_words`. In general, `resnet18` and `inception_v3` models are the easiest to train and get good results consistently. If you want to know the optimal model with the best parameters for new dataset, you should run [hyperparameter search](https://github.com/Jakoviz/Infected-sweetpotato-classification/wiki/Hyperparameter-seach) first.
- Dataset argument (`-d` or `--dataset`) specifies which *ready-to-made* dataset to use for the training. Accepted values are `plant`, `plant_golden` or `leaf`. **You must give either `-d` or `-csv` argument, but not both.**
- CSV argument (`-csv` or `--data-csv`) specifies which *custom* dataset to use for the training. The argument must contain **the full file path** to the CSV file. **You must give either `-d` or `-csv` argument, but not both.**
- Binary argument (`-b` or `--binary`) specifies if you want to train the classifier to do binary classification. The dataset can contain more than two labels even if you do binary classification, in that case the classification is done as one-vs-rest classification. **You must also give binary label argument (`-bl` or `--binary-label`) if you do binary classification and your dataset contains more than two labels.**.
- Binary label argument (`-bl` or `--binary-label`) is **required when doing binary classification** with a dataset containing more than two labels/conditions. Binary label is used to divide the dataset into one-vs-rest, where the binary label becomes 1 and the rest of the labels become 0 for the classification. If for example you have conditions `CSV`, `FMV`, `Healthy` and `VD` that have corresponding labels `0`, `1`, `2` and `3` and you want to do VD-vs-Non-VD classification, you give `3` as the argument that corresponds to the `VD` label.
- Parameters file argument (`p` or `--params-file`) specifies the **full file path** to the hyperparameters file. *We use hyperparams.yaml file as a default*. The given file must be YAML file and follow the exactly the same structure as the original file.
- Data augmentation argument (`-a`/`--augmentation` or `-no-aug`/`--no-augmentation`) specifies if to use data augmentation techniques during the training. *We use the data augmentation as a default if no flag is given.* Unless you know you don't want data augmentation, leave as it is.
- Save argument (`-s`/`--save` or `-nos`/`--no-save`) specifies if the trained model should be saved. *We save the model as a default.* You can give the `--no-save` argument if you want to dry-run the training process.


## Examples