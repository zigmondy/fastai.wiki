# Getting the fastai lessons working on Windows Ubuntu using WSL 2

## Install WSL 2 on Windows 10
https://docs.microsoft.com/en-us/windows/wsl/install

- mkdir WSL
- cd WSL
- Invoke-WebRequest -Uri https://aka.ms/wslubuntu2004 -OutFile Ubuntu2004.appx -UseBasicParsing
- move .\Ubuntu2004.appx .\Ubuntu2004.zip
- Expand-Archive .\Ubuntu2004.zip
- cd Ubuntu2004
- mv .\Ubuntu_2004.2021.825.0_x64.appx .\Ubuntu_2004.2021.825.0_x64.zip
- Expand-Archive .\Ubuntu_2004.2021.825.0_x64.zip
- cd Ubuntu_2004.2021.825.0_x64
- .\ubuntu.exe

## List all the WSL installations
wslconfig /l

## Set default distribution
wslconfig /setdefault Ubuntu

## To uninstall a distribution, use the following command
wslconfig /u distribution_name

## Install CUDA on Ubuntu 20.04

- sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/3bf863cc.pub

- sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/3bf863cc.pub

- sudo sh -c 'echo "deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64 /" > /etc/apt/sources.list.d/cuda.list'

- sudo apt-get update

- sudo apt-get install -y cuda-toolkit-11-6

## Verify if CUDA is installed properly
- git clone https://github.com/NVIDIA/cuda-samples.git
- cd cuda-samples/Samples/5_Domain_Specific/BlackScholes
- make
- ./BlackScholes

[./BlackScholes] - Starting...
GPU Device 0: "Pascal" with compute capability 6.1
...
Test passed

## Install Docker inside WSL

- curl https://get.docker.com | sh
- distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
- curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
- curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
- curl -s -L https://nvidia.github.io/libnvidia-container/experimental/$distribution/libnvidia-container-experimental.list | sudo tee /etc/apt/sources.list.d/libnvidia-container-experimental.list
- sudo apt-get update
- sudo apt-get install -y nvidia-docker2
- sudo service docker stop
- sudo service docker start

## Setting up Fast.ai 

- git clone https://github.com/fastai/fastbook.git
- create file "Dockerfile" with following contents

```
FROM tensorflow/tensorflow:latest-gpu-py3-jupyter
RUN   apt-key del 7fa2af80
ADD   https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-keyring_1.0-1_all.deb .
RUN   dpkg -i cuda-keyring_1.0-1_all.deb
RUN rm /etc/apt/sources.list.d/cuda.list
RUN rm /etc/apt/sources.list.d/nvidia-ml.list
RUN   apt-get update
# Install python 3.7
RUN apt install software-properties-common -y
RUN add-apt-repository ppa:deadsnakes/ppa
RUN apt install python3.7 -y
# Make python 3.7 the default
# Add 3.7 to the available alternatives
RUN update-alternatives --install /usr/bin/python python /usr/bin/python3.7 1
# Set python3.7 as the default python
RUN update-alternatives --set python /usr/bin/python3.7
# Install pip
RUN apt install python3-pip -y
RUN python -m pip install --upgrade pip
COPY fastbook/requirements.txt .
COPY fastbook .
RUN pip install --upgrade pip
RUN pip install -r requirements.txt
```

- sudo service docker start
- sudo docker build -t fastbook .
- sudo docker run --name jupyter -it --gpus all --network host --shm-size=1g -p 8888:8888 -v ${cwd}:/tf/notebooks fastbook:latest
- http://127.0.0.1:8888/tree

## Remove Container
- sudo docker ps -a
- sudo docker stop jupyter
- sudo docker container rm jupyter
- sudo docker run --name jupyter -it --gpus all --network host --shm-size=1g -p 8888:8888 -v ${cwd}:/tf/notebooks fastbook:latest
- http://127.0.0.1:8888/tree

## Credits
- https://kontext.tech/article/308/how-to-install-windows-subsystem-for-linux-on-a-non-c-drive
- https://esttenorio.medium.com/running-fast-ai-on-wsl-2-using-gpu-b8eee2b2e777