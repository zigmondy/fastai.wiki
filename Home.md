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
- .\ubuntu.exe

## List all the WSL installations
wslconfig /l

## Set default distribution
wslconfig /setdefault Ubuntu

## To uninstall a distribution, use the following command
wslconfig /u distribution_name

## Install CUDA on Ubuntu 20.04

- sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/7fa2af80.pub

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

Initializing data...
...allocating CPU memory for options.
...allocating GPU memory for options.
...generating input data in CPU mem.
...copying input data to GPU mem.
Data init done.

Executing Black-Scholes GPU kernel (512 iterations)...
Options count             : 8000000
BlackScholesGPU() time    : 1.242549 msec
Effective memory bandwidth: 64.383788 GB/s
Gigaoptions per second    : 6.438379

BlackScholes, Throughput = 6.4384 GOptions/s, Time = 0.00124 s, Size = 8000000 options, NumDevsUsed = 1, Workgroup = 128
Reading back GPU results...
Checking the results...
...running CPU calculations.

Comparing the results...
L1 norm: 1.741792E-07
Max absolute error: 1.192093E-05

Shutting down...
...releasing GPU memory.
...releasing CPU memory.
Shutdown done.

[BlackScholes] - Test Summary

NOTE: The CUDA Samples are not meant for performance measurements. Results may vary when GPU Boost is enabled.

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
- cd fastbook
- code .
- create file "Dockerfile" with following contents

FROM tensorflow/tensorflow:latest-gpu-py3-jupyter
COPY requirements.txt .
RUN pip install --upgrade pip
RUN pip install -r requirements.txt

- sudo service docker start
- sudo docker build -t fastbook .
- sudo docker run --name jupyter -it --gpus all --network host --shm-size=1g -p 8888:8888 -v ${cwd}:/tf/notebooks fastbook:latest

## Credits
- https://kontext.tech/article/308/how-to-install-windows-subsystem-for-linux-on-a-non-c-drive
- https://esttenorio.medium.com/running-fast-ai-on-wsl-2-using-gpu-b8eee2b2e777