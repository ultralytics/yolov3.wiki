This guide explains how to train your data with YOLOv3 **using Transfer Learning**. Transfer learning can be a useful way to quickly retrain YOLOv3 on new data without needing to retrain the entire network. We accomplish this by starting from the official YOLOv3 weights, and setting each layer's `.requires_grad` field to false that we do not want to calculate gradients for and optimize.

## Before You Start

1. Update software (Python >= 3.7, Pytorch >= 1.0, etc.)
2. Clone latest repo: `git clone https://github.com/ultralytics/yolov3`
3. Download COCO dataset: `bash yolov3/data/get_coco_dataset.sh`

## Transfer Learning

1. **Download the official YOLOv3 weights** `yolov3.pt` (converted to PyTorch) from our [Google Drive folder](https://drive.google.com/drive/folders/1uxgUBemJVw9wZsdpboYbzUN4bcRhsuAI), and place them in `yolov3/weights/`

2. **Update `.cfg`** file. Each YOLO layer outputs 255 values: 85 values [4 box coordinates + 1 object confidence + 80 class confidences] per anchor, times 3 anchors. For 1 class training, for example, use `[5 + 1] * 3 = 18` outputs. This modification should be made to the output filter preceding each of the 3 YOLO layers. Also modify `classes=80` to `classes=1` in each YOLO layer. Save as `yolov3-1cls.cfg`
<img width="723" alt="screenshot 2019-02-21 at 19 40 01" src="https://user-images.githubusercontent.com/26833433/53193125-84637d00-3610-11e9-8b21-e3da8ae2b721.png">

3. **Train.** Run `python3 train.py --cfg cfg/yolov3-1cls.cfg --transfer`. You should observe in the Model Summary that only the 3 YOLO layers have their gradients activated now:
<img width="801" alt="Screenshot 2019-04-03 at 11 26 24" src="https://user-images.githubusercontent.com/26833433/55468450-abe03900-5603-11e9-9c45-fd83183c38b8.png">
