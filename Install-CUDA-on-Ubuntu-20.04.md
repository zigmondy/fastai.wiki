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
