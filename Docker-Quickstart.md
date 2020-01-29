To get started using this repo quickly using our latest Docker Image follow the instructions below. Other quickstart options for this repo include our [Google Colab Notebook](https://colab.research.google.com/github/ultralytics/yolov3/blob/master/examples.ipynb) and a [GCP Deep Learning VM](https://github.com/ultralytics/yolov3/wiki/GCP-Quickstart). 

## 1. Install Docker and Nvidia-Docker
- Docker: https://docs.docker.com/install/
- Nvidia-Docker: https://github.com/NVIDIA/nvidia-docker

## 2. Pull Image
The Ultralytics YOLOv3 dockerhub is https://hub.docker.com/repository/docker/ultralytics/yolov3. The most recent image available is always `ultralytics/yolov3:v0`, with tag `v0`. To pull this image:
```bash
sudo docker pull ultralytics/yolov3:v0
```

## 3. Run Container
Run an interactive instance of this image (called a "container"):
```bash
sudo docker run --gpus all --ipc=host -it ultralytics/yolov3:v0
```

## 4. Run Container with Local Directory Access
To run a container with access to local files (like COCO training data in `/coco`) run:
```bash
sudo docker run --gpus all --ipc=host -it -v "$(pwd)"/coco:/usr/src/coco ultralytics/yolov3:v0
```

## 5. Run Commands
Once the container is launched and you are inside it, you will have a terminal window in which you can run all regular bash commands, such as:
- `ls .`
- `ls ../coco`
- `python3 train.py`
- `python3 test.py`
- `python3 detect.py`

<img width="1015" alt="Screen Shot 2019-11-30 at 2 57 52 PM" src="https://user-images.githubusercontent.com/26833433/73386705-290c2700-4284-11ea-9d07-8389f8ad40c5.jpg">