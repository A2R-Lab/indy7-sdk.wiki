# Overview
Indy7 SDK is a ROS 2 package for Neuromeka's Indy7 robot manipulator. The package contains all necessary resources to test and deploy model predictive control algorithms on Indy7.

## Usage
* [Getting Started](https://github.com/A2R-Lab/indy7-sdk/wiki/Getting-Started)
* [How to Use](https://github.com/A2R-Lab/indy7-sdk/wiki/How-to-Use)

## System Architecture
![image](https://github.com/user-attachments/assets/296e0e33-adb0-4fcc-9016-73c3f597bdb4)

### Indy7 SDK consists of three primary components
1. [MPCGPU](https://github.com/A2R-Lab/indy7-sdk/wiki/MPCGPU)
2. [Robot Driver Node](https://github.com/A2R-Lab/indy7-sdk/wiki/Robot-Driver-Node)
3. [Robot Interface](https://github.com/A2R-Lab/indy7-sdk/wiki/Robot-Interface)

The robot driver node buffers communication between MPCGPU and the robot interface, allowing each to run at different frequencies while ensuring the correct data is being passed at every time step. See [How it Works](https://github.com/A2R-Lab/indy7-sdk/wiki/How-it-Works) for more details.

## Figure 8 trajectory tracking with MPCGPU

https://github.com/user-attachments/assets/6791dc71-afd6-40be-bd61-55b9ad4005cb



## Directory Structure
* indy7-sdk/ 
    * external/
        * MPCGPU/             ---Core MPCGPU code
        * mujoco/             ---MuJoCo simulation
        * neuromeka-package/  ---Physical Indy7 communication
    * src/
        * indy7_msgs/         ---Custom ROS2 messages
        * mujoco_sim/         ---Simulation models and ROS2 node
        * robot_driver/       ---Robot controller and driver nodes
        * trajopt/            ---Trajectory optimization node (MPCGPU)
            * trajectories/   ---Reference end-effector trajectories
