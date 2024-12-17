Communication with [Indy7](https://github.com/A2R-Lab/indy7-sdk/wiki/Indy7) is done through the IndyAPI, which uses gRPC under the hood. For the simulation interface, see [MuJoCo](https://github.com/A2R-Lab/indy7-sdk/wiki/MuJoCo)

## Indy7JointController

[`Indy7JointController`](https://github.com/A2R-Lab/indy7-sdk/blob/main/src/robot_driver/src/joint_controller.cpp) is a thin error handling wrapper on top of the [C++ IndyAPI](http://docs.neuromeka.com/3.2.0/en/IndyAPI/indydcp3_cpp/).

### Initialization:
`Indy7JointController controller(robot_ip);`

### Member Functions
* `start_teleop()`
* `stop_teleop()`
* `move_joints_teleop(const std::vector<float>& q)`
    * q has size 6
    * Teleop movement is fastest
* `move_joints(const std::vector<float>& q)`
    * q has size 6
* `get_robot_state(indy7_msgs::msg::JointState& state)`
    * Upon success, robot state is copied into `state`, and returns true
    * Upon failure, returns false