# Predicting

```
Usage: python3 predict.py [OPTIONS]

Options:
  -i, --input TEXT                Path to input image.  [required]
  -id, --identifier TEXT          Model id. You can print model info with
                                  help.py.
  -m, --model [resnet18|inception_v3|vision_transformer|bag_of_words]
                                  Model architechture.
  -n, --num-classes INTEGER       Number of classes (2 in binary case, 4 in
                                  multi-class case).
  -d, --dataset TEXT              Name of the dataset model is trained on.
  -v, --verbose                   Print verbose logs.  [default: False]
  --help                          Show this message and exit.
```

The prediction script is used to predict the class of a new image using a model trained during the [training step](https://github.com/Jakoviz/Infected-sweetpotato-classification/wiki/Training-the-model).

If the model was trained as a binary classifier, the prediction is done for the binary class. Otherwise the prediction is done using the labels that appeared in the training data.

## Arguments

* The input (`-i` or `--input`) is the path to an image for which the classification is done. **This is required**. Can either be relative (e.g. `data/segmented_images/image1.png`) or absolute (e.g. `/home/username/Infected-sweetpotato-classification/data/segmented_images/image1.png`).

* The identifier (`-id` or `--identifier`) is an identifier of a model trained and saved in the [training step](https://github.com/Jakoviz/Infected-sweetpotato-classification/wiki/Training-the-model). You can find the identifiers of the saved models from `data/models.csv` or running `python3 help.py -l`, or some other place where your models are saved, which is specified in the `.env`-file. For more information regarding this, please see [our guide on local environment variables](https://github.com/Jakoviz/Infected-sweetpotato-classification/wiki/Installing#local-environment-variables).

* The model architecture (`-m` or `--model`) to use for prediction. The accepted values `resnet18`, `inception_v3`, `vision_transformer` and `bag_of_words`.

* The number of classes (`-n` or `--num-classes`) that were used in the [training step](https://github.com/Jakoviz/Infected-sweetpotato-classification/wiki/Training-the-model). If the model was trained as a binary classifier, the number of classes is 2. Otherwise, the number of classes is the number of unique labels in the training data (e.g. 4 for our project where we had the labels `VD`, `CSV`, `FMV` and `Healthy`).

* The dataset type (`-d` or `--dataset`) that the model was trained on. The accepted values are `plant` and `leaf`. **This should correspond the type of the input image**. E.g. if the prediction is done on an image of a plant, please use a model that was trained on plant data.

* The verbose flag (`-v` or `--verbose`) provides additional details during the prediction.

**NB!** Please specify either
1. the identifier of a *specific* model with the `-id`/`--identifier` -flag, or
2. the model architecture (`-m`/`--model`), number of classes (`-n`/`--num-classes`) and dataset type (`-d`/`--dataset`).

In other words, `-m`, `-n` and `-d` should **not** be given if `-id` is given.

When giving the model architecture, number of classes and dataset, the model with the best [F-score](https://en.wikipedia.org/wiki/F-score) that fits the given parameters is used.

## Outputs

Once the prediction is done, the script outputs the probability for each class as a decimal number between 0 and 1, where a higher value indicates a greater chance for the image to belong to that class.

## Examples

Let's predict the binary label for image `data/segmented_plants/plant_index_1.png` using a specific trained model with id `d29zt7q2`:

```bash
python3 predict.py \
    --input data/segmented_plants/plant_index_1.png \
    --identifier d29zt7q2

INFO:__main__:Loading the model
INFO:__main__:Preprocessing the image
{'Non-VD': 0.85123813, 'VD': 0.1487619}
```

From the output we can see that the image has approximately 85% chance of not being co-infected (`'Non-VD': 0.85123813`), and an approximately 15% chance of being co-infected (`'VD': 0.1487619`).


Let's next predict the multiclass label for the same image using a `model architecture` + `number of classes` + `dataset type` combination. For this example, let's use the Inception v3 -model architecture. Since we are predicting the multiclass label, we need to specify the number of unique labels that were present during training, and the type of data the model was trained on. As the input image is an image of a plant, we want to use a model that was trained on plant data, and therefore the dataset type is `plant`. The training data had the labels `VD`, `CSV`, `FMV` and `Healthy`, so the number of classes is `4`:

```bash
python3 predict.py \
    --input data/segmented_plants/plant_index_1.png \
    --model inception_v3 \
    --num-classes 4 \
    --dataset plant

INFO:__main__:Loading the model
INFO:__main__:Preprocessing the image
{'CSV': 0.005130019, 'FMV': 0.005299268, 'Healthy': 0.9207303, 'VD': 0.06884037}
```

From the output we can see, that the plant in the image is most likely healthy (~92% chance).