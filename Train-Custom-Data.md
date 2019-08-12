This guide explains how to train your own **custom dataset** with YOLOv3.

## Before You Start

1. Update software (Python >= 3.7, PyTorch >= 1.2, etc.)
2. Clone latest repo: `git clone https://github.com/ultralytics/yolov3`
3. Download COCO dataset: `bash yolov3/data/get_coco_dataset_gdrive.sh`

## Train On Custom Data

**1. Convert your data to Darknet format**. Your data should mirror the directory structure created by `data/get_coco_dataset.sh`, with images and labels in separate folders, and one label file per image.

Each image's label file must be locatable by simply replacing `/images/*.jpg` with `/labels/*.txt` in its pathname. An example image and label pair would be:
```bash
../coco/images/val2014/COCO_val2014_000000013992.jpg  # image
../coco/labels/val2014/COCO_val2014_000000013992.txt  # label
```
- One file per image (if no objects in image, no label file is required).
- One row per object.
- Each row is `class x_center y_center width height` format.
- Box coordinates must be in **normalized xywh** format (from 0 - 1). 
- Classes are zero-indexed (start from 0).

An example label file with 4 persons (all class `0`):  
<img width="474" alt="screenshot 2019-02-20 at 17 05 23" src="https://user-images.githubusercontent.com/26833433/53105599-ba7dff80-3531-11e9-8860-10a48872b043.png">

**2. Create train and test `*.txt` files.** Here we create `data/coco_10img.txt`, which contains the first 10 images of the coco 2014 trainval dataset. We will use this small dataset for both training and testing. Each row contains a path to an image, and remember one label must also exist in a corresponding `/labels` folder for each image that has targets.  
<img width="619" alt="Screenshot 2019-04-06 at 14 02 12" src="https://user-images.githubusercontent.com/26833433/55669178-9cb3f200-5874-11e9-968f-31745accb029.png">

**3. Create new `*.names file`** listing all of the names for the classes in our dataset. Here we use the existing `data/coco.names` file:  
<img width="355" alt="Screenshot 2019-04-06 at 14 06 34" src="https://user-images.githubusercontent.com/26833433/55669238-3b405300-5875-11e9-9b93-7363c86def6a.png">

**4. Update `data/coco.data`** lines 2 and 3 to point to our new text file for training and validation (in your own data you would likely want to use separate train and test sets). Also update line 1 to our new class count, if not 80, and lastly update line 4 to point to our new `*.names` file, if you created one.  Save the modified file as `data/coco_10img.data`.
<img width="474" alt="Screenshot 2019-04-06 at 14 07 46" src="https://user-images.githubusercontent.com/26833433/55669253-6165f300-5875-11e9-934e-a85847bde38b.png">

**5. Update `*.cfg`** file (optional). Each YOLO layer has 255 outputs: 85 outputs per anchor [4 box coordinates + 1 object confidence + 80 class confidences], times 3 anchors. If you use fewer classes, you can reduce this to `[4 + 1 + n] * 3 = 15 + 3*n` outputs, where `n` is your class count. This modification should be made to the output filter preceding each of the 3 YOLO layers. Also modify `classes=80` to `classes=n` in each YOLO layer, where `n` is your class count.  
<img width="723" alt="screenshot 2019-02-21 at 19 40 01" src="https://user-images.githubusercontent.com/26833433/53193125-84637d00-3610-11e9-8b21-e3da8ae2b721.png">

**6. (OPTIONAL) Update hyperparameters** such as LR, LR scheduler, optimizer, augmentation settings, multi_scale settings, etc in `train.py` for your particular task.

**7. Train.** Run `python3 train.py --data data/coco_10img.data` to train using your custom data. If you created a custom `*.cfg` file as well, specify it using `--cfg cfg/my_new_file.cfg`.

## Visualize Results

Run `from utils import utils; utils.plot_results()` to see your training losses and performance metrics vs epoch. If you don't see acceptable performance, try hyperparameter tuning and re-training. Multiple `results.txt` files are overlaid automatically to compare performance. 

Here we see training results from `coco_16img.data`, `coco_64img.data`, 2 example files available in the `data/` folder, which train and test on the first 16 and 64 images of the coco2014 trainval dataset.

![image](https://user-images.githubusercontent.com/26833433/62865295-5ed94580-bd0e-11e9-9803-e07571e2ea23.png)

Evaluate your trained model: copy an image to `data/samples` folder and run:  
`python3 detect.py --weights weights/best.pt`
![coco_val2014_000000001464](https://user-images.githubusercontent.com/26833433/53104219-42aed580-352f-11e9-9be5-60f84ab05dc1.jpg)

## Reproduce Our Results

To reproduce the exact training results shown in this tutorial, simply run the following code. This trains each of the 2 scenarios plotted above to 273 epochs, saves each results*.txt file separately, and plots them together as `results.png`. It all takes less than 30 minutes on a GCP VM V100 instance created by our [GCP Quickstart Guide](https://github.com/ultralytics/yolov3/wiki/GCP-Quickstart). 

```bash
git clone https://github.com/ultralytics/yolov3  # clone
bash yolov3/data/get_coco_dataset_gdrive.sh  # copy COCO2014 dataset (20GB)
cd yolov3
python3 train.py --data data/coco_16img.data --batch-size 16 --accumulate 1 --nosave && mv results.txt results_16img.txt
python3 train.py --data data/coco_64img.data --batch-size 16 --accumulate 1 --nosave && mv results.txt results_64img.txt
python3 -c "from utils import utils; utils.plot_results()"  # plot as 'results.png'
```