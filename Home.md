# Getting the fastai lessons working on Windows Ubuntu using WSL 2

## Install WSL 2 on Windows 10
https://docs.microsoft.com/en-us/windows/wsl/install

## Install CUDA on Ubuntu 20.04

- $> apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/7fa2af80.pub

- $> sh -c 'echo "deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64 /" > /etc/apt/sources.list.d/cuda.list'

- $> apt-get install -y cuda-toolkit-11-6

## Verify if CUDA is installed properly
- $> git clone https://github.com/NVIDIA/cuda-samples/tree/master/Samples
- $> cd cuda-samples/Samples/5_Domain_Specific/BlackScholes
- $> make
- $> ./BlackScholes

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

## Credits
https://esttenorio.medium.com/running-fast-ai-on-wsl-2-using-gpu-b8eee2b2e777