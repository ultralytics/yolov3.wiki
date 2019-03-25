## 1. Create VM
Select a PyTorch >=1.0 image from the [GCP marketplace](https://cloud.google.com/deep-learning-vm/docs/images), check 'install GPU driver automatically', and select a 100 GB SSD for sufficient I/O speed. **All dependencies are included** in the preinstalled [Anaconda distribution](https://docs.anaconda.com/anaconda/packages/pkg-docs/).
<img width="753" alt="Screenshot 2019-03-25 at 16 57 32" src="https://user-images.githubusercontent.com/26833433/54934668-31d2f480-4f1f-11e9-8b5e-5fad41bfd9fb.png">

## 2. Setup VM
Clone repo, download COCO, install pycocotools (optional).
```bash
sudo rm -rf yolov3 && git clone https://github.com/ultralytics/yolov3
bash yolov3/data/get_coco_dataset.sh
sudo rm -rf cocoapi && git clone https://github.com/cocodataset/cocoapi && cd cocoapi/PythonAPI && make && cd ../.. && cp -r cocoapi/PythonAPI/pycocotools yolov3
```

## 3. Start
`cd yolov3` and:
- **Train:**  python3 train.py
- **Test:**  python3 test.py
- **Detect:**  python3 detect.py