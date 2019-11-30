## 1. Create VM
Select a PyTorch >=1.2 image from the [GCP marketplace](https://console.cloud.google.com/marketplace/details/click-to-deploy-images/deeplearning), check 'install GPU driver automatically', and select a 100 GB SSD for sufficient I/O speed. **All dependencies are included** in the preinstalled [Anaconda distribution](https://docs.anaconda.com/anaconda/packages/pkg-docs/). Install Nvidia drivers if prompted to do so when first starting.

<img width="912" alt="Screen Shot 2019-11-23 at 11 16 01 AM" src="https://user-images.githubusercontent.com/26833433/69485379-c198ad80-0de2-11ea-9a23-a581d4fa83a7.png">

## 2. Setup VM
Clone repo:
```bash
git clone https://github.com/ultralytics/yolov3
```

Download COCO dataset:
```bash
bash yolov3/data/get_coco_dataset_gdrive.sh
```

## 3. Start
`cd yolov3` and:
- **Train:**  `python3 train.py`
- **Test:**  `python3 test.py`
- **Detect:**  `python3 detect.py`