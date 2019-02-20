Training on a single image is of course a scenario of significant overfitting, but it is a useful sanity check to ensure your training pipeline works end-to-end, so I've put together an example of how to do this using this repo.

## Before You Start

1. Update software (Python >= 3.7, Pytorch >= 1.0, etc.)
2. Clone latest repo: `git clone https://github.com/ultralytics/yolov3`
3. Download COCO dataset: `bash yolov3/data/get_coco_dataset.sh`

## Train On a Single Image

**1. Select an image** from `/coco/5k.txt` to train on. In this example I select `COCO_val2014_000000581886.jpg`, and create a new text file called `/coco/single_image.txt` with this as the only line. <img width="770" alt="screenshot 2019-02-18 at 14 31 34" src="https://user-images.githubusercontent.com/26833433/52954224-ed858f00-3389-11e9-942a-88d3199130e0.png">

**2. Update `cfg/coco.data`** lines 2 and 3 to point to our new text file for training and validation:
<img width="424" alt="screenshot 2019-02-18 at 14 35 06" src="https://user-images.githubusercontent.com/26833433/52954404-6c7ac780-338a-11e9-9f4d-5652ad9405a0.png">

**3. Tune hyperparameters.** For this example I've set `augment=False` in [train.py L40](https://github.com/ultralytics/yolov3/blob/6deda823840d13b9dfc7b04c38dd75be5b2e4ac6/train.py#L40. ) to disable image augmentation during training: 
I've also swapped out SGD for an Adam optimizer, and I've eliminated the LR scheduler, so LR is fixed at 0.001 all epochs. Tune as appropriate for your situation.

**4. Train.** Run `python3 train.py --epochs 100`

## Visualize Results

Visualize your training results using `plot_results()` from `utils.py`. Here I've tested both SGD and Adam optimizers in the same scenario. You can overlay different `results.txt` files to compare hyperparameter tuning effects.

![figure_1](https://user-images.githubusercontent.com/26833433/52955247-7c93a680-338c-11e9-951b-9477abab01d6.png)

Evaluate your trained model: Copy `COCO_val2014_000000581886.jpg` to `data/samples` folder and run `python3 detect.py --weights weights/latest.pt`

![coco_val2014_000000581886](https://user-images.githubusercontent.com/26833433/52953723-929f6800-3388-11e9-9a09-8d0bbb76e2af.jpg)