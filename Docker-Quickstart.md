To get started using this repo quickly using our latest Docker Image follow the instructions below. Other quickstart options for this repo include our [Jupyter Notebook](https://colab.research.google.com/github/ultralytics/yolov3/blob/master/tutorial.ipynb) <a href="https://colab.research.google.com/github/ultralytics/yolov3/blob/master/tutorial.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a> and a [GCP Deep Learning VM](https://github.com/ultralytics/yolov3/wiki/GCP-Quickstart). 

## 1. Install Docker and Nvidia-Docker

Docker images come with all dependencies preinstalled, however Docker itself requires installation, and relies of nvidia driver installations in order to interact properly with local GPU resources. The requirements are: 
- Nvidia Driver >= 440.44
- Nvidia-Docker https://github.com/NVIDIA/nvidia-docker
- Docker Engine - CE >= 19.03 https://docs.docker.com/install/

## 2. Pull Image
The Ultralytics YOLOv3 dockerhub is https://hub.docker.com/r/ultralytics/yolov3 ![Docker Pulls](https://img.shields.io/docker/pulls/ultralytics/yolov3?logo=docker). [Docker Autobuild](https://docs.docker.com/docker-hub/builds/) is used to automatically build images from the latest repository commits, so the `ultralytics/yolov3:latest` image hosted on the dockerhub **will always be in sync with the most recent repository commit**. To pull this image:
```bash
sudo docker pull ultralytics/yolov3:latest
```

## 3. Run Container
Run an interactive instance of this image (called a "container") using `-it`:
```bash
sudo docker run --gpus all --ipc=host -it ultralytics/yolov3:latest
```

Run a container with **local file access** (like COCO training data in `/coco`) using `-v`:
```bash
sudo docker run --gpus all --ipc=host -it -v "$(pwd)"/coco:/usr/src/coco ultralytics/yolov3:latest
```

Run a container with **GPU access** using `--gpus all`:
```bash
sudo docker run --gpus all --ipc=host --gpus all -it -v "$(pwd)"/coco:/usr/src/coco ultralytics/yolov3:latest
```

## 4. Run Commands
Once the container is launched and you are inside it, you will have a terminal window in which you can run all regular bash commands, such as:
- `ls .`
- `ls ../coco`
- `python train.py`
- `python test.py`
- `python detect.py`

<img width="1015" alt="Screen Shot 2019-11-30 at 2 57 52 PM" src="https://user-images.githubusercontent.com/26833433/73386705-290c2700-4284-11ea-9d07-8389f8ad40c5.jpg">