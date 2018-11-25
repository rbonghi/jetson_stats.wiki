This script generate the easy environment variables to know which is your Hardware version of the Jetson and which Jetpack you have already installed.

# Variables
This script is located in `/usr/jetson_easy/jetson_variables`:
* `JETSON_BOARD` - The version of your NVIDIA Jetson [TK1, TX1, TX2]
* `JETSON_DESCRIPTION` - Verbose description of your NVIDIA Jetson board
* `JETSON_L4T` = (`JETSON_L4T_RELEASE`.`JETSON_L4T_REVISION`) - It's the version of Linux For Tegra (L4T) installed
* `JETSON_JETPACK` - Verbose description of the NVIDIA Jetpack installed
* `JETSON_CUDA_ARCH_BIN` - Cuda architecure for this board
* `JETSON_CUDA` - Cuda version
* `JETSON_OPENCV` - Version installed of OpenCV and `JETSON_OPENCV_CUDA` if is installed with CUDA

## Libraries
* `JETSON_CUDNN` - cuDNN library version
* `JETSON_TENSORRT` - TensorRT library version
* `JETSON_VISIONWORKS` - Visionworks library version

# Global environment variables
All variables are availables for all user:
![Jetson ENV](images/jetson_env.png)