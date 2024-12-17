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

### Building
* From the workspace root directory, execute:

    `colcon build`
* After the build completes, source the setup file to make the workspace packages accessible to ROS 2: 

    `source install/setup.bash`


### Running
Indy7 SDK uses launchfiles to streamline execution of ROS 2 nodes. Run them using the following commands:
* Physical Indy7:

    `ros2 launch robot_driver robot_control.launch.py`
* Simulated Indy7:

    `ros2 launch robot_driver sim_control.launch.py`

