Here you tell how to do predictions!
```
Usage: {python3} predict.py [OPTIONS]

Options:
  -i, --input TEXT                Path to input image.  [required]
  -id, --identifier TEXT          Model id. You can print model info with
                                  help.py.
  -m, --model [resnet18|inception_v3|vision_transformer]
                                  Model architechture.
  -n, --num-classes INTEGER       Number of classes (2 in binary case, 4 in
                                  multi-class case).
  -d, --dataset TEXT              Name of the dataset model is trained on.
  -v, --verbose                   Print verbose logs.  [default: False]
  --help                          Show this message and exit.
```