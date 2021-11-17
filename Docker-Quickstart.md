To get started with YOLOv3 🚀 in a **Docker image** follow the instructions below. Other quickstart options for YOLOv3 include our [Colab Notebook](https://colab.research.google.com/github/ultralytics/yolov3/blob/master/tutorial.ipynb) <a href="https://colab.research.google.com/github/ultralytics/yolov3/blob/master/tutorial.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a> <a href="https://www.kaggle.com/ultralytics/yolov3"><img src="https://kaggle.com/static/images/open-in-kaggle.svg" alt="Open In Kaggle"></a> and a [GCP Deep Learning VM](https://github.com/ultralytics/yolov3/wiki/GCP-Quickstart). 


## 1. Install Docker and Nvidia-Docker

Docker images come with all dependencies preinstalled, however Docker itself requires installation, and relies of nvidia driver installations in order to interact properly with local GPU resources. The requirements are: 
- Nvidia Driver >= 455.23 https://www.nvidia.com/Download/index.aspx
- Nvidia-Docker https://github.com/NVIDIA/nvidia-docker
- Docker Engine - CE >= 19.03 https://docs.docker.com/install/


## 2. Pull Image
The Ultralytics YOLOv3 DockerHub is https://hub.docker.com/r/ultralytics/yolov3 ![Docker Pulls](https://img.shields.io/docker/pulls/ultralytics/yolov3?logo=docker). [Docker Autobuild](https://docs.docker.com/docker-hub/builds/) is used to automatically build images from the latest repository commits, so the `ultralytics/yolov3:latest` image hosted on the DockerHub **will always be in sync with the most recent repository commit**. To pull this image:
```bash
sudo docker pull ultralytics/yolov3:latest
```


## 3. Run Container
Run an interactive instance of this image (called a "container") using `-it`:
```bash
sudo docker run --ipc=host -it ultralytics/yolov3:latest
```

Run a container with **local file access** (like COCO training data in `/datasets`) using `-v`:
```bash
sudo docker run --ipc=host -it -v "$(pwd)"/datasets:/usr/src/datasets ultralytics/yolov3:latest
```

Run a container with **GPU access** using `--gpus all`:
```bash
sudo docker run --ipc=host -it --gpus all ultralytics/yolov3:latest
```


## 4. Run YOLOv3 🚀

Start training, testing, detecting and exporting YOLOv3 models within the running Docker container!
```bash
$ python train.py  # train a model
$ python val.py --weights yolov3.pt  # validate a model for Precision, Recall and mAP
$ python detect.py --weights yolov3.pt --source path/to/images  # run inference on images and videos
$ python export.py --weights yolov3.pt --include onnx coreml tflite  # export models to other formats
```

<p align="center"><img width="1000" src="https://user-images.githubusercontent.com/26833433/142224770-6e57caaf-ac01-4719-987f-c37d1b6f401f.png"></p>

<br>

<div align="center">
    <a href="https://github.com/ultralytics">
        <img src="https://github.com/ultralytics/yolov5/releases/download/v1.0/logo-social-github.png" width="3%"/>
    </a>
    <img width="3%" />
    <a href="https://www.linkedin.com/company/ultralytics">
        <img src="https://github.com/ultralytics/yolov5/releases/download/v1.0/logo-social-linkedin.png" width="3%"/>
    </a>
    <img width="3%" />
    <a href="https://twitter.com/ultralytics">
        <img src="https://github.com/ultralytics/yolov5/releases/download/v1.0/logo-social-twitter.png" width="3%"/>
    </a>
    <img width="3%" />
    <a href="https://youtube.com/ultralytics">
        <img src="https://github.com/ultralytics/yolov5/releases/download/v1.0/logo-social-youtube.png" width="3%"/>
    </a>
    <img width="3%" />
    <a href="https://www.facebook.com/ultralytics">
        <img src="https://github.com/ultralytics/yolov5/releases/download/v1.0/logo-social-facebook.png" width="3%"/>
    </a>
    <img width="3%" />
    <a href="https://www.instagram.com/ultralytics/">
        <img src="https://github.com/ultralytics/yolov5/releases/download/v1.0/logo-social-instagram.png" width="3%"/>
    </a>
</div>