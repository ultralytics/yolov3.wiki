To get started using this repo quickly using a Google Cloud Platform (GCP) Deep Learning Virtual Machine (VM) follow the instructions below. New GCP users are eligible for a [$300 free credit offer](https://cloud.google.com/free/docs/gcp-free-tier#free-trial). Other quickstart options for this repo include our [Google Colab Notebook](https://colab.research.google.com/github/ultralytics/yolov3/blob/master/examples.ipynb) and our latest [Docker Image](https://github.com/ultralytics/yolov3/wiki/Docker-Quickstart). 

## 1. Create VM
Select a PyTorch >=1.3 image from the [GCP marketplace](https://console.cloud.google.com/marketplace/details/click-to-deploy-images/deeplearning), check 'install GPU driver automatically', and select a 100 GB SSD for sufficient I/O speed. **All dependencies are included** in the preinstalled [Anaconda distribution](https://docs.anaconda.com/anaconda/packages/pkg-docs/).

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

<img width="1015" alt="Screen Shot 2019-11-30 at 2 25 06 PM" src="https://user-images.githubusercontent.com/26833433/69906773-700d9700-137d-11ea-9a5f-b5c541b61930.png">

## 4. Optional Extras

Add 128GB of swap memory (to `--cache` large datasets).
```bash
sudo fallocate -l 128G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
free -h  # check memory
```