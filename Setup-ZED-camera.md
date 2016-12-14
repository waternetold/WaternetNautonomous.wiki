# This page deals with the setup of the ZED camera on Ubuntu 16.04 LTS

We assume that nothing has been installed (except for the NVidia driver from the additional drivers option in Ubuntu) so we need to install Cuda, OpenCV, ZED SDK and the ROS package.

Note; it is best to use the NVidia 367.57 driver that comes with the current 16.04 release, other drivers seem to introduce a lot of conflicts!

## Installation of opencv 3.1

Install OpenCV using the install-opencv.sh script in the nautonomous/scripts-ubuntu-debian repo (forked from milq/scripts-ubuntu-debian). Run with sudo, wait and keep fingers crossed (works flawlessly with NVidia 367.57 driver).

## Installation of Cuda

Go to https://developer.nvidia.com/cuda-downloads and follow instructions. Be sure to have the NVidia driver installed before installation and skip the installation of the driver from the script. Use sudo to run the script.

## Installation of ZED SDK

Go to https://www.stereolabs.com/developers/release/1.2/#sdkdownloads_anchor and follow instruction. Be sure **not** to use sudo to run the script and be sure that the ZED Camera is connected through a USB 3.0 port.

Check if the ZED is working by running ZED Explorer (found in /usr/local/zed/tools)

## Connecting to ROS

Follow the instruction at http://wiki.ros.org/zed-ros-wrapper

















