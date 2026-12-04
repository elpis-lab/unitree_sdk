# Unitree G1 Navigation SDK Workspace

This repository collects the Unitree and Livox SDKs used to connect a development computer to a Unitree G1 with the Livox LiDAR.

This is an SDK and hardware-driver workspace. Please check [g1_nav_ws](https://github.com/elpis-lab/unitree_sdk) for applications such as localization, mapping, and navigation application.

## Environment

We recommend using **Ubuntu 22.04 with ROS 2 Humble**, which is the tested combination. Other combinations may also work.

## Clone this repository

Clone the parent repository and initialize all submodules:

```bash
git clone --recurse-submodules git@github.com:elpis-lab/unitree_sdk.git
cd unitree_sdk
```

If the parent repository was already cloned without its submodules, run:

```bash
git submodule update --init --recursive
```

## Setup order

Set up the packages in the following order. Do not repeat the `git clone` commands in the upstream READMEs because all source repositories are already included as submodules.

| Order | Package               | Setup guidance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ----- | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | ROS 2 Humble          | [Install ROS 2 Humble](https://docs.ros.org/en/humble/Installation.html) if it hasn't been installed.                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 1     | `unitree_sdk2`        | In its README, follow [Environment Setup](https://github.com/unitreerobotics/unitree_sdk2#environment-setup), then [Installation](https://github.com/unitreerobotics/unitree_sdk2#installation) in its README.                                                                                                                                                                                                                                                                                                                                              |
| 2     | `unitree_sdk2_python` | In its README, follow [Dependencies](https://github.com/unitreerobotics/unitree_sdk2_python#dependencies), then [Installing from source](https://github.com/unitreerobotics/unitree_sdk2_python#installing-from-source).                                                                                                                                                                                                                                                                                                                                    |
| 3     | `unitree_ros2`        | In its README, follow [Dependencies](https://github.com/unitreerobotics/unitree_ros2#1-dependencies), skip [Compile cyclone dds](https://github.com/unitreerobotics/unitree_ros2#2-compile-cyclone-dds-if-using-humble-this-step-can-be-skipped) when using Humble, then follow [Compile unitree_go and unitree_api packages](https://github.com/unitreerobotics/unitree_ros2#3-compile-unitree_go-and-unitree_api-packages). You may optionally test [Connect to Unitree robot](https://github.com/unitreerobotics/unitree_ros2#connect-to-unitree-robot). |
| 4     | `Livox-SDK2`          | In its README, follow [Prerequisites](https://github.com/Livox-SDK/Livox-SDK2#21-prerequisites), then [Instruction for Ubuntu 20.04](https://github.com/Livox-SDK/Livox-SDK2#22-instruction-for-ubuntu-2004).                                                                                                                                                                                                                                                                                                                                               |
| 5     | `livox_ros_driver2`   | Note that this package is already in a workspace named `livox_ros2_ws`. In its README, follow the Humble instructions in [Build & Run Livox ROS Driver 2](https://github.com/Livox-SDK/livox_ros_driver2#2-build--run-livox-ros-driver-2)                                                                                                                                                                                                                                                                                                                   |

Eventually you may want to have these in your `~/.bashrc` file so that each terminal starts with these packages set up.

```
# ROS2
source /opt/ros/humble/setup.bash
# ROS Unitree
source ~/unitree_sdk/livox_ros2_ws/install/setup.bash
source ~/unitree_sdk/unitree_ros2/cyclonedds_ws/install/setup.bash
```
