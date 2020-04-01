This guide explains how to train your own **custom dataset** with YOLOv3.

## Before You Start

Clone this repo, download [COCO](http://cocodataset.org/#home) dataset, and update (Python >= 3.7, PyTorch >= 1.4, etc.) and install [requirements.txt](https://github.com/ultralytics/yolov3/blob/master/requirements.txt) dependencies.

```bash
git clone https://github.com/ultralytics/yolov3
bash yolov3/data/get_coco2017.sh
cd yolov3
pip install -U -r requirements.txt
```

## Train On Custom Data

**1. Label your data in Darknet format.** After using a tool like [Labelbox](https://labelbox.com/) to label your images, you'll need to export your data to darknet format. Your data should follow the example created by `get_coco2017.sh`, with images and labels in separate parallel folders, and one label file per image (if no objects in image, no label file is required). The label file specifications are:
- One row per object
- Each row is `class x_center y_center width height` format.
- Box coordinates must be in **normalized xywh** format (from 0 - 1). If your boxes are in pixels, divide `x_center` and `width` by image width, and `y_center` and `height` by image height.
- Class numbers are zero-indexed (start from 0).

Each image's label file must be locatable by simply replacing `/images/*.jpg` with `/labels/*.txt` in its pathname. An example image and label pair would be:
```bash
../coco/images/train2017/000000109622.jpg  # image
../coco/labels/train2017/000000109622.txt  # label
```

An example label file with 4 persons (all class `0`):  
<img width="474" alt="screenshot 2019-02-20 at 17 05 23" src="https://user-images.githubusercontent.com/26833433/53105599-ba7dff80-3531-11e9-8860-10a48872b043.png">

**2. Create train and test `*.txt` files.** Here we create `data/coco_10img.txt`, which contains the first 10 images of the COCO2014 dataset. We will use this small dataset for both training and testing. Each row contains a path to an image, and remember one label must also exist in a corresponding `/labels` folder for each image containing objects.  
<img width="619" alt="Screenshot 2019-04-06 at 14 02 12" src="https://user-images.githubusercontent.com/26833433/55669178-9cb3f200-5874-11e9-968f-31745accb029.png">

**3. Create new `*.names` file** listing the class names in our dataset. Here we use the existing `data/coco.names` file. Classes are **zero indexed**, so `person` is class `0`, `bicycle` is class `1`, etc.  
<img width="355" alt="Screenshot 2019-04-06 at 14 06 34" src="https://user-images.githubusercontent.com/26833433/55669238-3b405300-5875-11e9-9b93-7363c86def6a.png">

**4. Update `data/coco.data`** lines 2 and 3 to point to our new text file for training and validation (in your own data you would likely want to use separate train and test sets). Also update line 1 to our new class count, if not 80, and lastly update line 4 to point to our new `*.names` file, if you created one.  Save the modified file as `data/coco_10img.data`.
<img width="474" alt="Screenshot 2019-04-06 at 14 07 46" src="https://user-images.githubusercontent.com/26833433/55669253-6165f300-5875-11e9-934e-a85847bde38b.png">

**5. Update `*.cfg` file** (optional). Each YOLO layer has 255 outputs: 85 outputs per anchor [4 box coordinates + 1 object confidence + 80 class confidences], times 3 anchors. If you use fewer classes, reduce filters to `filters=[4 + 1 + n] * 3`, where `n` is your class count. This modification should be made to the layer preceding each of the 3 YOLO layers. Also modify `classes=80` to `classes=n` in each YOLO layer, where `n` is your class count.  
<img width="723" alt="screenshot 2019-02-21 at 19 40 01" src="https://user-images.githubusercontent.com/26833433/66830924-e03f9500-ef56-11e9-9d09-97f9921cab39.png">

**6. (OPTIONAL) Update hyperparameters** such as LR, LR scheduler, optimizer, augmentation settings, multi_scale settings, etc in `train.py` for your particular task. We recommend you start with all-default settings first updating anything.

**7. Train.** Run `python3 train.py --data data/coco_10img.data` to train using your custom data. If you created a custom `*.cfg` file as well, specify it using `--cfg cfg/my_new_file.cfg`.

## Visualize Results

Run `from utils import utils; utils.plot_results()` to see your training losses and performance metrics vs epoch. If you don't see acceptable performance, try [hyperparameter tuning](https://github.com/ultralytics/yolov3/issues/392) and re-training. Multiple `results.txt` files are overlaid automatically to compare performance. 

Here we see training results from `coco_16img.data`, `coco_64img.data`, 2 example datasets available in the `data/` folder, which train and test on the first 16 and 64 images of the COCO2014 dataset.

![image](https://user-images.githubusercontent.com/26833433/63258271-fe9d5300-c27b-11e9-9a15-95038daf4438.png)

Evaluate your trained model: copy an image to `data/samples` folder and run:  
`python3 detect.py --weights weights/last.pt`
![coco_val2014_000000001464](https://user-images.githubusercontent.com/26833433/53104219-42aed580-352f-11e9-9be5-60f84ab05dc1.jpg)

## Reproduce Our Results

To reproduce this tutorial, simply run the following code. This trains all the various [tutorials](https://github.com/ultralytics/yolov3/wiki), saves each results*.txt file separately, and plots them together as `results.png`. It all takes less than 30 minutes on a 2080Ti. 

```bash
git clone https://github.com/ultralytics/yolov3
python3 -c "from yolov3.utils.google_utils import gdrive_download; gdrive_download('1h0Id-7GUyuAmyc9Pwo2c3IZ17uExPvOA','coco2017demos.zip')"  # datasets (20 Mb)
cd yolov3
python3 train.py --data coco64.data --batch 16 --accum 1 --epochs 300 --nosave --cache --weights '' --name from_scratch
python3 train.py --data coco64.data --batch 16 --accum 1 --epochs 300 --nosave --cache --weights yolov3-spp-ultralytics.pt --name from_yolov3-spp-ultralytics
python3 train.py --data coco64.data --batch 16 --accum 1 --epochs 300 --nosave --cache --weights darknet53.conv.74 --name from_darknet53.conv.74
python3 train.py --data coco1.data --batch 1 --accum 1 --epochs 300 --nosave --cache --weights darknet53.conv.74 --name 1img
python3 train.py --data coco1cls.data --batch 16 --accum 1 --epochs 300 --nosave --cache --weights darknet53.conv.74 --cfg yolov3-spp-1cls.cfg --name 1cls
```

## Reproduce Our Environment

To access an up-to-date working environment (with all dependencies including CUDA/CUDNN, Python and PyTorch preinstalled), consider a:

- **GCP** Deep Learning VM with $300 free credit offer: See our [GCP Quickstart Guide](https://github.com/ultralytics/yolov3/wiki/GCP-Quickstart) 
- **Google Colab Notebook** with 12 hours of free GPU time: [Google Colab Notebook](https://colab.research.google.com/drive/1G8T-VFxQkjDe4idzN8F-hbIBqkkkQnxw)
- **Docker Image** from https://hub.docker.com/r/ultralytics/yolov3. See [Docker Quickstart Guide](https://github.com/ultralytics/yolov3/wiki/Docker-Quickstart) 