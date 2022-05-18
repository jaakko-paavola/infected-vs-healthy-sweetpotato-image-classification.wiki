`In short, here is a how you run the hyperparameter search:`
`Usage: python3 hyperparameter_search.py [OPTIONS]`
`Options:`
  `-m, --model [resnet18|inception_v3|vision_transformer]`
                                  `Model architechture.  [required]`
  `-e, --no_of_epochs INTEGER      Number of epochs in training loop.`
  `-es, --early_stopping_counter INTEGER`
                                  `Number of consequtive epochs with no`
                                  `improvement in loss until trial is stopped.`
                                  `Default: ~one third of no of epochs.`
  `-t, --no_of_trials INTEGER      Number of hyperparamter search trials in`
                                  `training loop.`
  `-d, --dataset [plant|plant_golden|leaf]`
                                  `Already available dataset to use to train`
                                  `the model. Give either -d or -csv, not both.`
  `-csv, --data-csv TEXT           Full file path to dataset CSV-file created`
                                  `during segmentation. Give either -d or -csv,`
                                  `not both.`
  `-b, --binary                    Train binary classifier instead of`
                                  `multiclass classifier.  [default: False]`
  `-aug, --augmentation            Use data-augmentation for the training.`
                                  `[default: True]`
  `-s, --save                      Save the trained model and add information`
                                  `to model dataframe.  [default: True]`
  `-v, --verbose                   Print verbose logs.  [default: False]`
  `-o, --optimizers TEXT           Which optimizer algorithms to include in the`
                                  `hyperparameter search. Give a comma-`
                                  `separated list of optimizers, e.g.:`
                                  `adam,adamw,rmsprop,sgd,adagrad.  Default:`
                                  `adam,adamw`
  `--help                          Show this message and exit.`

Run the hyperparameter search with desired options and after it finishes successfully, look into the 'data' sub-directory. You should find a file with a filename starting with 'TOP_10_hyperparameter_search_results, such as Top_10_hyperparameter_search_results_at_2022-05-17 23:34:26.csv. Inside the file there are the information of the 10 best hyperparameter search trials in terms of the value of the loss function.