[MPCGPU](https://github.com/A2R-Lab/MPCGPU) is a GPU-accelerated trajectory optimization solver for real-time Nonlinear Model Predictive Control. It is deployed in Indy7 SDK through [`TrajoptNode`](https://github.com/A2R-Lab/indy7-sdk/blob/main/src/trajopt/src/trajopt_node.cu), which is a ROS 2 node.

![image](https://github.com/user-attachments/assets/eab49f8f-9052-46c1-a9d4-c72491014bbd)

See [here](https://github.com/A2R-Lab/indy7-sdk/wiki/MPCGPU-Math) for mathematical background.

## Key Features
* Kilohertz control rates for trajectories up to 512 knot points
* Exploits sparsity and natural parallelism in direct trajectory optimization
* Efficiently handles larger optimization problems compared to CPU-based approaches
* Custom GPU-optimized PCG solver that outperforms state of the art CPU-based methods

## Trajopt Node

### Communication Interface
- **Subscriptions**:
  - Topic: `joint_states`
  - Message Type: `indy7_msgs/msg/JointState`
  - Purpose: Current robot state feedback
  
- **Publications**:
  - Topic: `joint_trajectory`
  - Message Type: `indy7_msgs/msg/JointTrajectory`
  - Purpose: Optimized trajectory commands

### Current Parameters
You can change these in [trajopt_node.cu](https://github.com/A2R-Lab/indy7-sdk/blob/main/src/trajopt/src/trajopt_node.cu)
```cpp
Duration timestep_ = 0.01;  // 10ms timestep
float pcg_exit_tol_ = 5e-4; // PCG convergence tolerance
int pcg_max_iter_ = 173;    // Maximum PCG iterations
```
Other MPCGPU parameters can be changed in:
 `external/MPCGPU/include/common/settings.cuh`

### TrajoptSolver class
```cpp
TrajoptSolver<float, 12, 6, 128, 128>
// - float: Computation precision
// - 12: State size (6 positions + 6 velocities)
// - 6: Control size (joint torques)
// - 128: Batch size
// - 128: Knot points
```

## Usage

### Running the Node
```bash
# Launch with a reference trajectory file
ros2 run indy7_control trajopt_node /path/to/trajectory.csv
```

### Reference Trajectory Format
- CSV file containing end-effector positions
- Each row represents a knot point
- Columns: [x, y, z, r, p, y] positions and rotations