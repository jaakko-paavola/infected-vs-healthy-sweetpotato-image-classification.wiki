```
Usage: hyperparameter_search.py [OPTIONS]

Options:
  -m, --model [resnet18|inception_v3|vision_transformer|bag_of_words]
                                  Model architechture.  [required]
  -e, --no_of_epochs INTEGER      Number of epochs in training loop.
                                  [default: 50]
  -es, --early_stopping_counter INTEGER
                                  Number of consecutive epochs with no
                                  improvement in the loss until the trial is stopped.
                                  Default: (the floor of) one-seventh of the
                                  no. of epochs.
  -t, --no_of_trials INTEGER      Number of hyperparamter search trials in
                                  training loop.  [default: 50]
  -d, --dataset [plant|plant_golden|leaf]
                                  Already available dataset to use to train
                                  the model. Give either -d or -csv, not both.
  -csv, --data-csv TEXT           Full file path to dataset CSV-file created
                                  during segmentation. Give either -d or -csv,
                                  not both.
  -b, --binary                    Train binary classifier instead of
                                  multiclass classifier.  [default: False]
  -aug, --augmentation            Use data-augmentation for the training.
                                  [default: True]
  -v, --verbose                   Print verbose logs.  [default: False]
  -o, --optimizers TEXT           Which optimizer algorithms to include in the
                                  hyperparameter search. Give a comma-
                                  separated list of optimizers, e.g.:
                                  adam,adamw,rmsprop,sgd,adagrad.  [default:
                                  adam,adamw]
  -ob, --objective_function [F1_score|accuracy|cross_entropy_loss]
                                  What is the function the value of which we
                                  try to optimize?  [default: F1_score]
  --help                          Show this message and exit.
```

## Listing arguments

To list all the arguments, run

```
python hyperparameter_search.py --help
```

## Usage

Run the hyperparameter search with desired options. **If you don't know which options to choose, run with the default options and run the search for each model.** 

After the search finishes successfully, you find the search results from the `DATA_FOLDER_PATH` which you set up in the [installation](https://github.com/Jakoviz/Infected-sweetpotato-classification/wiki/Installing) guide. You should find a file with a filename starting with 'TOP_10_hyperparameter_search_results', such as Top_10_hyperparameter_search_results_at_2022-05-17 23:34:26.csv. Inside the file there is the information about the best ten hyperparameter search trials in terms of the value of the loss function in the order of best to worst, like so:
```
zbgt0ex3-resnet18-2022-05-18 09:10:32.818493
```
|number                                                                                                                                                                                                      |value|datetime_start         |datetime_complete|duration           |params_alpha|params_betas                                                                                                                                                                           |params_dampening   |params_eps            |params_learning_rate  |params_lr_decay     |params_momentum   |params_optimizer|params_weight_decay  |state | best_epoch |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----|-----------------------|-----------------|-------------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|----------------------|----------------------|--------------------|------------------|----------------|---------------------|--------| --- |
|10                                                                                                                                                                                                          |0.6052286227544149|2022-05-18 09:03:01.772492|2022-05-18 09:06:48.548017|0 days 00:03:46.775525|0.9386808139026103|(0.9, 0.949)                                                                                                                                                                           |0.10341848981875235|9.298797283959062e-05 |2.3811006461609435e-05|0.08256164937273736 |0.9464235675516148|AdamW           |0.002906523380903546 |COMPLETE| 12 |
|4                                                                                                                                                                                                           |0.6155523260434469|2022-05-18 08:41:13.455994|2022-05-18 08:44:54.386021|0 days 00:03:40.930027|0.9236061976311307|(0.9, 0.949)                                                                                                                                                                           |0.14694663839696084|7.43614341347941e-05  |9.925166710132563e-05 |0.05522151240001249 |0.9834719974134305|Adam            |0.0591419856922415   |COMPLETE| 18 |
|7                                                                                                                                                                                                           |0.6948029597600301|2022-05-18 08:52:39.660518|2022-05-18 08:56:24.789493|0 days 00:03:45.128975|0.9575316249900512|(0.9, 0.99)                                                                                                                                                                            |0.12999437036913764|7.200884807568793e-05 |0.0006140803881541671 |0.04673649038483309 |0.9191186770448749|AdamW           |0.02086715261540185  |COMPLETE| 7 | 
|0                                                                                                                                                                                                           |0.7127792437871298|2022-05-18 08:26:57.158603|2022-05-18 08:30:36.752478|0 days 00:03:39.593875|0.9719930794564121|(0.9, 0.99)                                                                                                                                                                            |0.1617368116046872 |3.2932200225859976e-05|0.00019999686873136316|0.05036804493308004 |0.9539795650942331|AdamW           |0.09952459731872898  |COMPLETE| 22 |
|9                                                                                                                                                                                                           |0.7560322086016337|2022-05-18 08:59:23.639747|2022-05-18 09:03:01.770528|0 days 00:03:38.130781|0.9235312706832292|(0.95, 0.999)                                                                                                                                                                          |0.1703123265477271 |6.086410754107756e-07 |0.0002998473447078953 |0.05731614207105576 |0.9694357086310582|Adam            |0.04073647743303267  |COMPLETE| 12 |
|11                                                                                                                                                                                                          |0.8997534910837809|2022-05-18 09:06:48.550137|2022-05-18 09:10:32.809842|0 days 00:03:44.259705|0.9389474926537459|(0.9, 0.949)                                                                                                                                                                           |0.1015303754314012 |9.851246421065777e-05 |2.1346915551144293e-05|0.08675698986390533 |0.9476557961953603|AdamW           |0.0010483971462859436|COMPLETE| 9 |
|6                                                                                                                                                                                                           |0.9253095785776774|2022-05-18 08:48:51.754872|2022-05-18 08:52:39.658154|0 days 00:03:47.903282|0.9828883466645486|(0.9, 0.99)                                                                                                                                                                            |0.14591851762107866|7.769805935607091e-05 |0.00033251655263265224|0.019189677975989416|0.9077142794201919|Adam            |0.05401010582650624  |COMPLETE| 13 |
|5                                                                                                                                                                                                           |1.2684390544891357|2022-05-18 08:44:54.387731|2022-05-18 08:48:51.751993|0 days 00:03:57.364262|0.9600408683066464|(0.95, 0.999)                                                                                                                                                                          |0.18210481053635985|6.43336916300404e-05  |0.004328343760822427  |0.015873258241182853|0.9809751252184364|Adam            |0.04423696250609977  |COMPLETE| 15 |
|1                                                                                                                                                                                                           |1.2821333805720012|2022-05-18 08:30:36.754506|2022-05-18 08:34:23.639478|0 days 00:03:46.884972|0.9199293071929582|(0.95, 0.999)                                                                                                                                                                          |0.12460765594301818|9.181441318071845e-05 |0.007849414312748798  |0.010371378521356845|0.9361323393247758|Adam            |0.08607394249124675  |COMPLETE| 11 |

Next, you can copy-paste the hyperparameter values of a model you would like to train to hyperparams.yaml file under new name. For example for the first (best) model we would add the following section named `my_new_hyperparams` (use descriptive name) to the hyperparams.yaml

```
my_new_hyperparams:
  OPTIMIZER: AdamW
  N_EPOCHS: 12
  BATCH_SIZE_TRAIN: 64
  BATCH_SIZE_TEST: 64
  LR: 2.3811006461609435e-05
  WEIGHT_DECAY: 0.002906523380903546
  DAMPENING: 0.10341848981875235
  MOMENTUM: 0.9464235675516148
  EPS: 9.298797283959062e-05
  BETAS: (0.9, 0.949)
  LR_DECAY: 0.08256164937273736
  ALPHA: 0.9386808139026103
  NUM_HEADS: N/A
  DROPOUT: N/A
<the rest of the hyperparams file>
resnet18_plant_binary:
 ...
```

The search result CSV will contain some extra columns like `number`, `value`, `datetime_start`, `datetime_complete`, `duration` and `state` which we don't want to add to the hyperparams.yaml. For the `N_EPOCH` we want to use the `best_epoch` column value. For `BATCH_SIZE_TRAIN` and `BATCH_SIZE_TEST` use 64 as a default, but decrease to 32 if you run out of CUDA memory. Vision transformer model is the only model that uses `NUM_HEADS` and `DROPOUT` values in the hyperparams, but you can keep the as `N/A` for other models.

We can finally train and test our new model with totally unseen data by using the hyperparams in the training by giving `-pn` or `--params-name` as an argument for the training script (in this case we would give `-pn my_new_hyperparams` as the argument), giving the name for hyperparams set we added to the hyperparams.yaml (or other hyperparams YAML file). Training the model and testing the trained model (during training) with unseen data will give you an final unbiased evaluation about the generalizeability of the model, this is referred to as `f1_score` in the `models.csv` in the output of the training script.

Generally, you want to start the training from the best-ranked model, unless you have some doubt about its generalizability based on the graphs that the hyperparameter search plotted for it.