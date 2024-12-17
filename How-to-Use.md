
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