# Training

In training step, we train a classifier using a CSV-file that must contain the following columns:

- `Condition` that corresponds to the human-readable class of the plant/leaf, eg. `Healthy`
- `Split masked image path` that corresponds to the *relative* path of the image that is a masked image containing one plant or leaf. The path is relative to the `DATA_FOLDER_PATH` that was set in the Installation step. Example path would be `Separated_plants/Trial_01/Dataset_01/Background_included/77-1-PS_Tray_397/plant_index_1.png`. The full path is formed automatically by combining `DATA_FOLDER_PATH` with the relative path.
- `Label` that corresponds to an integer label of the condition, eg. `2`

## Arguments

To list all the arguments, run

```
python train.py --help
```