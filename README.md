
# Cepheus ROS 2 Humble


![Cepheus Logo](img/logo.png)

<div align="center">

Welcome to the official public repository for **Cepheus** by **RigBetel Labs**.

**Purpose:**  
This repository hosts essential documentation and code for *Cepheus Robot*, facilitating transparency and collaboration.

**Privacy:**  
Certain sensitive packages and scripts have been excluded to maintain privacy standards.

**Contents:**  
- **Documentation:** Detailed guides and technical specifications.
- **Codebase:** Essential source code for *Cepheus Robot*.
- **Resources:** Supplementary materials and dependencies.


**Contact:**  
For inquiries and collaboration opportunities, reach out to RigBetel Labs.


<a href="https://rigbetellabs.com/">![Website](https://img.shields.io/website?down_color=lightgrey&down_message=offline&label=Rigbetellabs%20Website&style=for-the-badge&up_color=green&up_message=online&url=https%3A%2F%2Frigbetellabs.com%2F)</a>
<a href="https://www.youtube.com/channel/UCfIX89y8OvDIbEFZAAciHEA">![Youtube Subscribers](https://img.shields.io/youtube/channel/subscribers/UCfIX89y8OvDIbEFZAAciHEA?label=YT%20Subscribers&style=for-the-badge)</a>
<a href="https://www.instagram.com/rigbetellabs/">![Instagram](https://img.shields.io/badge/Follow_on-Instagram-pink?style=for-the-badge&logo=appveyor?label=Instagram)</a>


</div>

--- 

> [!NOTE]
> This branch ships the **simulation** packages (description, Gazebo, SLAM, navigation). The physical robot's firmware package, `diagnostics_test.py`, `development.sh` and `demo.sh` are not in it, and the low-level topic names below have not been checked against ROS 2 firmware.

## Table of Contents
- [**1. Installation**](#1-installation)
- [**2. Connection**](#2-connection)
- [**3. NUC Instructions**](#3-nuc-instructions)
- [**4. Package Description**](#4-package-description)
   - [**4.1 cepheus_description**](#41-cepheus_description)
   - [**4.2 cepheus_gazebo**](#42-cepheus_gazebo)
   - [**4.3 cepheus_navigation**](#43-cepheus_navigation)
   - [**4.4 cepheus_slam**](#44-cepheus_slam)
- [**5. Launch Sequence**](#5-launch-sequence)
   - [**5.1 Map Generation**](#51-map-generation)
   - [**5.2 Autonomous Navigation**](#52-autonomous-navigation)
- [**6. Important Low level Topics**](#6-low-level-ros-topics)
- [**7. Cepheus Robot Parameters**](#7-cepheus-robot-parameters)
- [**8. Diagnostic Tests**](#8-diagnostic-tests)
- [**9. Joystick Control Instructions**](#9-joystick-control-instructions)
- [**10. LED indicators Instructions**](#10-led-indicators-instructions)

## 1. Installation

Requires Ubuntu 22.04 with ROS 2 Humble (desktop).

```bash
sudo apt install ros-humble-gazebo-ros-pkgs ros-humble-xacro \
  ros-humble-joint-state-publisher ros-humble-robot-state-publisher \
  ros-humble-cartographer-ros ros-humble-navigation2 ros-humble-nav2-bringup \
  ros-humble-teleop-twist-keyboard
```

> [!NOTE]
> `requirements.txt` and `install.sh` still list ROS 1 Noetic packages. Do not use them on this branch.

Clone and build:

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone -b ros2-humble https://github.com/rigbetellabs/cepheus.git
mkdir -p cepheus/cepheus_description/rviz   # the build fails without this folder
cd ~/ros2_ws
colcon build
source install/setup.bash
```

> [!NOTE]
> Check if you already have the lidar packages installed; if not, get the packages from repos below.

- if using YDLIDAR (install [YDLidar-SDK](https://github.com/YDLIDAR/YDLidar-SDK) first)

```bash
cd ~/ros2_ws/src/
git clone -b humble https://github.com/YDLIDAR/ydlidar_ros2_driver.git
```
- if using RPLIDAR

```bash
cd ~/ros2_ws/src/
git clone -b ros2 https://github.com/rigbetellabs/rplidar_ros.git
```

> [!NOTE]
> Custom joystick control script currently runs on the robot, enabling waypoint storage and navigation through joy buttons. This node can be accessed on:

```bash
cd ~/ros2_ws/src/
git clone -b ros2-humble https://github.com/rigbetellabs/joy_with_waypoint_nav.git
```

Build the workspace again after adding any of these:

```bash
cd ~/ros2_ws
colcon build
```

## 2. Connection

### Initial Wifi Setup

> [!NOTE]
> By default, the robot is programmed to be started up automatically upon bootup, with its ros running locally without the need for any wifi network.

Follow the steps below to connect the robot to your desired Wifi network
#### 1. Create a mobile hotspot
Initiate a hotspot from your smartphone/laptop with the credentials
- Hotspot Name:  `admin`
- Hotspot Password: `adminadmin`

<p align="center">
<img src="img/mobilehotspot.jpeg" width="250"/>
</p>

#### 2. Start the robot
Power on the robot and wait until it connects to your hotspot network

| On powering on:            | When connected to hotspot:                               | 
|--------------------|---------------------------------------------|
| ![Step1](img/booting.gif)   | ![Step2](img/admin.gif)   |

#### 3. SSH into the robot

- Connect your laptop/remote device to the same hotspot
<p align="center">
<img src="img/laptopconnect.png" width="750"/>
</p>

- Open a new terminal, and enter the SSH credentials
```bash
ssh "your-robot-name"@"your-robot-ip"  
pwd: "your-robot-password"
```
> [!TIP]
> The robot name and password have been provided to you while deployment, they have also been marked on the PC present inside the robot. IP can be seen on the display of robot once connected


| Method1           | Method2                            | 
|--------------------|---------------------------------------------|
| ![Step1](img/adminssh.jpeg)   | ![Step1](img/adminssh2.jpeg)    |

#### 4. Connect to Wifi

- Enter the following command on the ssh terminal to check available networks
```bash
sudo nmcli dev wifi list --rescan yes
```
![Step1](img/wifilist.jpeg) 

- Connect to your wifi network
```bash
sudo nmcli device wifi connect "your-wifi-name" password "your-wifi-password"
```
![Step1](img/wificonnect.jpeg) 

> [!IMPORTANT]
> This will close the ssh pipeline and no response will be recieved over it further. Wait for about 30 seconds for robot to be connected to your wifi, once connected it will show the wifi name along with the IP address on the robot display.

#### 4. SSH using your Wifi
- Now the robot is connected to your Wifi network! You can now shutdown your mobile hotspot, connect your remove device to the same wifi and access the robot using SSH:

![Step1](img/wifissh.jpeg) 

To use your PC as a Slave Device to your Cepheus:

```bash
nano ~/.bashrc
export ROS_DOMAIN_ID=<number>  # use the same value on the robot and on your PC
```
## 3. NUC Instructions
### Instructions to remove Intel NUC from robot

| Step1               | Step2                                 | Step3                   |
|--------------------|---------------------------------------------|---------------------------------------------|
| ![Step1](img/step1.gif)   | ![Step2](img/step2.gif)   | ![Step3](img/step3.gif)      |

### USB ports Configuration
> [!IMPORTANT]
> Connect the USB ports as per the following diagram:

![USB Port Connections](img/port_connections.png)

## 4. Package Description

### 4.1 cepheus_description

Holds the robot description: URDF/xacro and meshes.

| File | Description | Nodes Launched |
|------|-------------|----------------|
| [`state_publisher.launch.py`](cepheus_description/launch/state_publisher.launch.py) | Publishes the robot description and TF. | robot_state_publisher, joint_state_publisher |

### 4.2 cepheus_gazebo
Simulation environment for Cepheus in Gazebo Classic.

| File | Description | Nodes Launched |
|------|-------------|----------------|
| [`main.launch.py`](cepheus_gazebo/launch/main.launch.py) | Spawns the robot in an empty world. | gazebo, robot_state_publisher, joint_state_publisher |

### 4.3 cepheus_navigation
Autonomous navigation of the robot using Nav2.

| File | Description | Nodes Launched |
|------|-------------|----------------|
| [`nav2.launch.py`](cepheus_navigation/launch/nav2.launch.py) | Starts path planning and control. | Nav2 navigation servers |

### 4.4 cepheus_slam
Simultaneous Localization and Mapping (SLAM) for the robot.

| File | Description | Nodes Launched |
|------|-------------|----------------|
| [`main.launch.py`](cepheus_slam/launch/main.launch.py) | Simulation with Cartographer SLAM. | gazebo, robot_state_publisher, cartographer_node, cartographer_occupancy_grid_node |


## 5. Launch Sequence

> [!NOTE]
> By default, the robot is programmed to be started up automatically upon bootup, with its ros running locally without the need for any wifi network. To get into the development mode of the robot, ssh into the robot and run
```bash
cd ~/ros2_ws/src/cepheus
./development.sh
```
This will stop all your local ros nodes permanently and allow you to test your launch files according to will. If you need the robot to be upstart upon bootup again, you can always enable it using
```bash
cd ~/ros2_ws/src/cepheus
./demo.sh
```


### Simulation

Run `source ~/ros2_ws/install/setup.bash` in every new terminal.

### 5.1 Map Generation

**1. Simulation and SLAM**

```bash
ros2 launch cepheus_slam main.launch.py
```

> [!IMPORTANT]
> Gazebo opens an empty world, so the lidar sees nothing and no map is published. Add a few boxes or walls around the robot from the Gazebo toolbar before going further.

### 5.2 Autonomous Navigation

**2. Navigation** (second terminal)

```bash
ros2 launch cepheus_navigation nav2.launch.py use_sim_time:=True
```

**3. RViz** (third terminal). Send goals with **Nav2 Goal**.

```bash
ros2 launch nav2_bringup rviz_launch.py use_sim_time:=True
```

**Manual driving**

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

**Save the map**

```bash
ros2 run nav2_map_server map_saver_cli -f ~/cepheus_map
```

To run the simulation without SLAM:

```bash
ros2 launch cepheus_gazebo main.launch.py
```

> [!NOTE]
> Upon powering on the robot you'll be able to see the bootup animation on the robot

![bootup](img/bootup2.gif) 
<!-- ![bootup2](img/bootup1.gif) -->

> [!NOTE]
> Once the robot is booted up and the robot bringup is running, you'll get to see the robot transition to READY mode

<!-- ![ready1](img/ready1.gif)  -->
![ready2](img/ready2.gif)
## 6. Low-Level ROS Topics

#### `/battery/percentage`
This topic provides information about the remaining battery percentage of the robot. 

| Battery Percentage  | Beeping Sounds              |
|----------------------|-----------------------------|
| 100 - 20            | No beeping                  |
| 20 - 15              | Beep every 2 minutes        |
| 15 - 10              | Beep every 1 minute        |
| Below 10             | Very frequent beeping      |
| 0 (Complete Discharge)| Continuous beep             |

> [!TIP]
> To ensure you are aware of the robot's battery status, pay attention to the beeping sounds, especially as the battery percentage decreases.

> [!CAUTION]
> Do not drain the battery below `10 %`, doing so can damage the battery permanently.

#### `/battery/voltage`
This topic reports the current battery voltage, ranging from 25.2V at maximum charge to 19.8V at minimum charge.

#### `/cmd_vel`
The `/cmd_vel` topic is responsible for receiving velocity commands for the robot. These commands can be generated by teleoperation or Nav2, instructing the robot on how fast to move in different directions.

#### `/pid/control`
This topic is of type `int` and is used to control the Proportional-Integral-Derivative (PID) controller. Publishing `0` stops PID control, `1` starts fast PID control, `2` activates smooth PID control, `3` activate supersmooth PID control.
Here's an example:
```bash
ros2 topic pub --once /pid/control std_msgs/msg/Int32 "{data: 1}"
```
#### `/diagnostics/test`
The `/diagnostics/test` topic is utilized to run diagnostics on the robot. It serves the purpose of identifying and addressing any issues that may arise during the robot's operation. For detailed diagnostics procedures, refer to the documentation.

#### `/wheel/ticks`
This topic provides an array of ticks for all four wheels of the robot, in the format `[lf, lb, rf, rb]`. These values represent the encoder readings of the wheel ticks.

#### `/wheel/vel`
The `/wheel/vel` topic sends an array of calculated velocities for each wheel on the robot, received via encoders. The format of the array is `[lf, lb, rf, rb]`, representing the actual velocity at which each wheel is moving.

## 7. Cepheus Robot Parameters

| Parameter                   | Value                                     |
|-----------------------------|-------------------------------------------|
| **Wheels Type**             | Mechanum Wheel                             |
| **Diameter**                | 0.1m                                      |
| **Wheel Separation Width**  | 0.465m                                    |
| **Wheel Separation Length** | 0.545m                                    |
| **Motor Type**              | Planetary DC Geared Motor                 |
| **RPM**                     | 100                                       |
| **Encoder Type**            | Magnetic Encoder                          |
| **PPR (Pulses Per Revolution)**| 498                                      |
| **Microcontroller**         | DOIT-ESP32 Devkit V1                      |
| **PC Used**                 | Intel NUC                     |
| **Robot Payload Capacity**  | 100 kgs                                   |
| **Battery Life**            | About 3 hours                             |
| **Battery Type**            | Lithium-ion 6-cell, 22.2V                 |

## 8. Diagnostic Tests

### Overview

The diagnostic tests are designed to ensure the proper functioning of various components of the Cepheus robot. These tests cover motor and encoder connections, motor direction, IMU connections, display connections, and a comprehensive full diagnostic test.

### Instructions

Here is a table summarizing the instructions for each diagnostic test:

| Test Number | Test Type                    |
|-------------|------------------------------|
| 0           | Full Diagnostic Test         |
| 1           | Motor and Encoder Test       |
| 2           | Motor Direction Test         |
| 3           | IMU Connections Test         |
| 4           | Display Connections Test     |

### Detailed Instructions

1. **Full Diagnostic Test (Test Number: 0):**
   - Run the full diagnostic test to check the overall health of the robot.

2. **Motor and Encoder Test (Test Number: 1):**
   - Check motor and encoder connections.

3. **Motor Direction Test (Test Number: 2):**
   - Verify motor direction.

4. **IMU Connections Test (Test Number: 3):**
   - Validate IMU (Inertial Measurement Unit) connections.

5. **Display Connections Test (Test Number: 4):**
   - Confirm proper connections with the display.

### How to Run Diagnostics

To run the diagnostic tests, follow these steps:

1. On your Cepheus terminal, start the robot bringup (not part of this branch).

2. On your slave PC or another terminal of your Cepheus, run the diagnostics test script:
   ```bash
   python3 diagnostics_test.py
   ```

3. The script will guide you through the instructions for each diagnostic test. Follow the on-screen instructions carefully.

### Important Notes
- It is crucial to execute the tests with caution and follow the on-screen instructions for each test to ensure accurate results.
- Ensure that the robot has sufficient space to move during the motor direction test (Test Number: 2).
- If any issues are identified during the tests, refer to the specific diagnostic output for guidance on addressing the problem.

By following these instructions, you can perform diagnostic tests on the Cepheus robot to identify and resolve any issues with its components.

## 9. Joystick Control Instructions
![autojoy](img/autojoyteleop.png)

> [!IMPORTANT]
> The deadman button is the **right trigger (RT)**. Hold it down to drive with the joystick; releasing it stops the robot.

## 10. LED indicators instructions

### Nomenclature
![autojoy](img/led-instruction.png)



------

### Instructions
1. 
<p align="center">
<img src="img/notconnected.png" width="450"/>

| Indication type             | Indicates            |
|-----------------------------|----------------------|
| All orange fading effect    | ROS not connected    |

</p>

------

2. 
<p align="center">
<img src="img/connected.png" width="450"/>

| Indication type             | Indicates            |
|-----------------------------|----------------------|
| Blue Sidelights, White Headlights, Red Brakelights | ROS Connected     |

</p>

------

3. 
<p align="center">
<img src="img/auto.png" width="450"/>

| Indication type             | Indicates            |
|-----------------------------|----------------------|
| Yellow Status/Side lights + beep 1 | Autonomous Mode |

</p>

------

4. 
<p align="center">
<img src="img/goalreached.png" width="450"/>

| Indication type             | Indicates            |
|-----------------------------|----------------------|
| Green Status/Side lights flash thrice with buzzer | Goal Reached     |

</p>

------

5. 
<p align="center">
<img src="img/savepose.png" width="450"/>

| Indication type             | Indicates            |
|-----------------------------|----------------------|
| Purple Status/Side lights with beep once | Goal location stored     |

</p>

------

6. 
<p align="center">
<img src="img/costmap.png" width="450"/>

| Indication type             | Indicates            |
|-----------------------------|----------------------|
| Orange Status/Side lights   | Clear costmap    |

</p>

------

7. 
<p align="center">
<img src="img/turn.png" width="450"/>

| Indication type             | Indicates            |
|-----------------------------|----------------------|
| Orange blinking indicator lights | Direction of robot travel     |

</p>

------

8. 
<p align="center">
<img src="img/cancel.png" width="450"/>

| Indication type             | Indicates            |
|-----------------------------|----------------------|
| Red Status/Side lights  | Cancel Goal/ Mission Abort    |

</p>

------

9. 
<p align="center">
<img src="img/emergency.png" width="450"/>

| Indication type             | Indicates            |
|-----------------------------|----------------------|
| All Red lights | Emergency button pressed    |

</p>


