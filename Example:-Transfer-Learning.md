This guide explains how to train your data with YOLOv3 **using Transfer Learning**. Transfer learning can be a useful way to quickly retrain YOLOv3 on new data without needing to retrain the entire network.

## Before You Start

1. Update software (Python >= 3.7, Pytorch >= 1.0, etc.)
2. Clone latest repo: `git clone https://github.com/ultralytics/yolov3`
3. Download COCO dataset: `bash yolov3/data/get_coco_dataset.sh`

## Train with Transfer Learning

**1. Convert Your Dataset to Darknet Format**. Your data should mirror the directory structure created by `data/get_coco_dataset.sh`, with images and labels in separate folders, and one label file per image.

Each image's label file must be locatable by simply replacing `/images/*.jpg` with `/labels/*.txt` in its pathname. For example the image and labels file for the first image in our sample dataset are:
```
../coco/images/val2014/COCO_val2014_000000013992.jpg
../coco/labels/val2014/COCO_val2014_000000013992.txt
```
Labels must be in `[class x_center y_center width height]` format. Coordinates must be in **normalized xywh** format (from 0 - 1). Classes are zero-indexed. **Since we have only 1 class, all of our labels use class 0.** An example label file with 4 people:
<img width="474" alt="screenshot 2019-02-20 at 17 05 23" src="https://user-images.githubusercontent.com/26833433/53105599-ba7dff80-3531-11e9-8860-10a48872b043.png">

**2. Create train and test `*.txt` files.** In this example we select 5 images in total from the COCO_val2014 folder. We will use this small dataset for both training and testing. I create a new text file `/coco/example_single_class.txt` and place the **absolute paths** to each image in our dataset in it.
<img width="761" alt="screenshot 2019-02-20 at 16 38 57" src="https://user-images.githubusercontent.com/26833433/53104375-8bff2500-352f-11e9-9621-ca21079a6b9e.png">

**3. Create new `*.names file`** listing all of the names for the classes in our dataset.
<img width="519" alt="screenshot 2019-02-20 at 16 50 30" src="https://user-images.githubusercontent.com/26833433/53104447-a9cc8a00-352f-11e9-9c2b-d5b2cc494f96.png">

**4. Update `cfg/coco.data`** lines 2 and 3 to point to our new text file for training and validation (in your own data you would likely want to use separate train and test sets). Also update line 1 to our new class count using `classes=1`, and lastly update line 4 to point to our new `*.names` file.
<img width="486" alt="screenshot 2019-02-20 at 16 51 37" src="https://user-images.githubusercontent.com/26833433/53104543-d385b100-352f-11e9-81dd-ae927ccaa9c6.png">

**5. (OPTIONAL) Update `*.cfg`** file. Each YOLO layer outputs 255 values: 85 values [4 box coordinates + 1 object confidence + 80 class confidences] per anchor, times 3 anchors. Since we have only 1 class, we can remove most of these unused output neurons. Rather than 255, we simply need `[4 + 1 + 1] * 3 = 18`. This modification can be made to the output filter preceding each of the 3 YOLO layers. This is also a good opportunity to modify the default anchor shapes, or to add or remove anchors as well. 
<img width="723" alt="screenshot 2019-02-21 at 19 40 01" src="https://user-images.githubusercontent.com/26833433/53193125-84637d00-3610-11e9-8b21-e3da8ae2b721.png">

**6. (OPTIONAL) Tune hyperparameters** such as LR, LR scheduler, optimizer, augmentation settings, multi_scale settings, etc. Tune as appropriate for your particular dataset.

**7. Train.** Run `python3 train.py`

## Visualize Results

Visualize your training results using `plot_results()` from `utils.py`. If you don't see acceptable performance, try hyperparameter tuning and re-training. Multiple results.txt files can be overlaid directly to compare performance.
![figure_1](https://user-images.githubusercontent.com/26833433/53104185-332f8c80-352f-11e9-8188-ab220c956b81.png)

Evaluate your trained model: copy `COCO_val2014_000000001464.jpg` to `data/samples` folder and run `python3 detect.py --weights weights/latest.pt`
![coco_val2014_000000001464](https://user-images.githubusercontent.com/26833433/53104219-42aed580-352f-11e9-9be5-60f84ab05dc1.jpg)

