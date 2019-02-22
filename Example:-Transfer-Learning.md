This guide explains how to train your data with YOLOv3 **using Transfer Learning**. Transfer learning can be a useful way to quickly retrain YOLOv3 on new data without needing to retrain the entire network. We accomplish this by starting from the official YOLOv3 weights, and setting each layer's `.requires_grad` field to false that we do not want to calculate gradients for and optimize.

## Before You Start

1. Update software (Python >= 3.7, Pytorch >= 1.0, etc.)
2. Clone latest repo: `git clone https://github.com/ultralytics/yolov3`
3. Download COCO dataset: `bash yolov3/data/get_coco_dataset.sh`

## Transfer Learning

1. **Download the official YOLOv3 weights** `yolov3.pt` (converted to PyTorch) from our [Google Drive folder](https://drive.google.com/drive/folders/1uxgUBemJVw9wZsdpboYbzUN4bcRhsuAI), and place them in `yolov3/weights/`

2. **Copy and rename** `weights/yolov3.pt` to `weights/latest.pt`, where train.py will automatically look for them when the `--resume` flag is present.

2. **Uncomment the transfer learning code** in [train.py](https://github.com/ultralytics/yolov3/blob/ac22a717f18f63ea95757decd618a888282f92aa/train.py#L55-L57):  
<img width="658" alt="screenshot 2019-02-22 at 15 47 41" src="https://user-images.githubusercontent.com/26833433/53249751-36ef1a80-36b9-11e9-8342-a30783362f86.png">

3. **Train.** Run `python3 train.py --resume`. You should observe in the Model Summary that only the 3 YOLO layers have their gradients activated now:
<img width="898" alt="screenshot 2019-02-22 at 15 49 11" src="https://user-images.githubusercontent.com/26833433/53249897-82a1c400-36b9-11e9-80d2-0a2ae8100772.png">