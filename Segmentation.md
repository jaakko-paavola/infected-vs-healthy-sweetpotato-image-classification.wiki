# Segmentation

```
Usage: segment.py [OPTIONS]

Options:
  -e, --excel-path TEXT    Full file path to the Excel file.
  -t, --type [plant|leaf]  Whether the given image data is images of plants or
                           leaves.  [required]

  -o, --output-path TEXT   Full file path to the folder where the resulting CSV and segmented images
                           will be placed. By default they are placed in
                           data/segmented_leaves for leaves and in
                           data/segmented_plants for plants

  -v, --verbose            Print verbose logs.  [default: False]
  --help                   Show this message and exit.
```

The segmentation script is used to segment images with multiple plants or leaves into a set of images with a single plant or leaf in each image.

## Arguments

* The path argument (`-e` or `--excel-path`) specifies the location of the data file. The file is assumed to have following columns:
  * `Original image path` corresponding to the path of an original image, i.e. with background. This image path can be either relative to the `DATA_FOLDER_PATH` or full file path.
  * `Masked image path` corresponding to the path of a masked image. This image path can be either relative to the `DATA_FOLDER_PATH` or full file path
  * `Genotype` corresponding to the genotype of the plant or leaf
  * `Condition` corresponding to the condition of the plant or leaf (for example `Healthy`, `VD`, or similar)
  * `Plant`, if the file has plant data. This column is assumed to include a number identifying each plant in an image with multiple plants.

## Outputs

The segmented plants or leaves are saved in the path designated by the argument `-o` or `--output-path`. Additionally, a csv-file with the file paths is saved to the same location. The columns of the resulting file are `Split original image path`, `Split masked image path`, `Genotype` and `Condition`, for each segmented plant or leaf. **`Split masked image path` and `Label` columns are required for training and hyperparameter search, please don't rename or remove these columns!**


In the original dataset, some plants overlapped with each other so that they could not be segmented automatically. For this, the script keeps track of the number of plants that an image is supposed to have (number of rows with the same value in column `Masked image path`) and the number of segmented plants per image. If the numbers match, the resulting file names will have the number corresponding to the column `Plant`. If the numbers do not match, the plants will still be segmented, but the number of plant will be marked with a `?`, and the corresponding file paths will be displayed in the console.

**Please sanity check the results for each folder and re-segment the folders that are marked with "?" index in the output CSV.** If the segmentation for some image failed, but produced accidentally corrent amount of images, we have no way to know that the segmentation failed. Therefore it is important to check each folder, also the folders that seemed to be segmented correctly.

## Examples
If you have a plant data file in a location `path/plant_data.xlsx`, and you would like to save the segmented leaves in the folder `data/segmented_plants`, you can use the command below. With the argument `--verbose` there will be more detailed information during the segmentation. 

```
python3 segment.py --excel-path <full file path>/data/plant_data.xlsx --type plant --output-path <full file path>/data/segmented_plants --verbose
```

We have given example Excel files for leaf and plant segmentation. For plant segmentation, you can see `plant_segmentation_example_file.xlsx` file and for the leaf data you can use `leaf_segmentation_example_file.xlsx`. The example plant data file contains rows only for the Trial 1 Dataset 1, the example leaf data file contains all leaf data.

