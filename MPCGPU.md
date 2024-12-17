[MPCGPU](https://github.com/A2R-Lab/MPCGPU) is a GPU-accelerated trajectory optimization solver for real-time Nonlinear Model Predictive Control.

![image](https://github.com/user-attachments/assets/eab49f8f-9052-46c1-a9d4-c72491014bbd)

See [here](https://github.com/A2R-Lab/indy7-sdk/wiki/MPCGPU-Math) for mathematical background.

## Key Features
* Kilohertz control rates for trajectories up to 512 knot points.
* Exploits sparsity and natural parallelism in direct trajectory optimization
* Efficiently handles larger optimization problems compared to CPU-based approaches
* Custom GPU-optimized PCG solver that outperforms state of the art CPU-based methods