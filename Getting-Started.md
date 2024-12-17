## Prerequisites
1. Ubuntu 22.04 or 20.04
2. Nvidia GPU compatible with CUDA v12.2

## Installing Dependencies
You will need gRPC, CUDA, ROS 2, and MuJoCo.

### gRPC
* Instructions [here](https://github.com/neuromeka-robotics/neuromeka-package/tree/develop) under "C++ (On Linux)"

### CUDA
* Instructions [here](https://developer.nvidia.com/cuda-12-2-0-download-archive).

### ROS 2
* Instructions [here](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html).

* For each new shell, make sure to source the ROS 2 environment by running:

    `source /opt/ros/humble/setup.bash`

### MuJoCo
* Build from source

    `cd external/mujoco`

    `mkdir build && cd build`

    `cmake ..`
    
    `cmake --build .`

## Usage
See [How to Use](https://github.com/A2R-Lab/indy7-sdk/wiki/How-to-Use)

