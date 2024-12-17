# Indy7 SDK Wiki
A C++/ROS2 SDK for the Neuromeka Indy7 manipulator with GPU-accelerated model predictive control.

![image](https://github.com/user-attachments/assets/296e0e33-adb0-4fcc-9016-73c3f597bdb4)

### Indy7 SDK consists of three primary components
1. [MPCGPU](https://github.com/A2R-Lab/indy7-sdk/wiki/MPCGPU)
2. Robot Driver Node
3. Robot Interface

### Directory Structure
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
