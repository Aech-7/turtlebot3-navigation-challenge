# TurtleBot3 Autonomous Navigation Challenge

Welcome to the Mean Mechanics Robotics Club Autonomous Navigation Challenge.

## Overview

The objective of this challenge is to develop an autonomous navigation algorithm for a TurtleBot3 robot in a simulated environment using ROS 2 and Gazebo (or any simulation environment of your choice).

The robot must navigate from a start position to a goal position while avoiding obstacles such as walls, barriers, and moving or stationary objects. The robot must operate fully autonomously using onboard sensor data.

---

## Challenge Objective

Design and implement a navigation algorithm that enables the robot to:

* Reach a designated goal position
* Avoid collisions with obstacles
* Operate fully autonomously
* Minimize travel time
* Navigate smoothly and efficiently

---

## Evaluation Criteria

Teams will be evaluated based on:

* Successful completion of the task
* Obstacle avoidance capability
* Time taken to reach the goal
* Smoothness and efficiency of navigation
* Number of collisions or wall contacts

---

## Rules

* The robot must operate fully autonomously.
* Manual control or teleoperation is not allowed.
* Final evaluation environments may differ from practice environments.
* A maximum time limit will be enforced for each run.
* Teams may use any navigation approach, algorithm, or planning method.
* Teams may use ROS 2 and Gazebo or any equivalent simulation environment.

---

# System Requirements

Recommended:

- Ubuntu 22.04 LTS
- ROS 2 Humble Hawksbill
- Gazebo Classic 11.10.2
- TurtleBot3 Simulation Packages

---

# Installation Guide

## Step 1: Install ROS 2 Humble

Follow the official installation guide:

[ROS 2 Humble Installation Guide](https://docs.ros.org/en/humble/Installation.html?utm_source=chatgpt.com)

Verify installation:

```bash
source /opt/ros/humble/setup.bash
echo $ROS_DISTRO
```

---

## Step 2: Install TurtleBot3 Packages

```bash
sudo apt update

sudo apt install -y \
ros-humble-turtlebot3 \
ros-humble-turtlebot3-simulations
```

---

## Step 3: Configure TurtleBot3 Model

Add the following line to your `.bashrc`:

```bash
echo "export TURTLEBOT3_MODEL=waffle_pi" >> ~/.bashrc
source ~/.bashrc
```

Verify:

```bash
echo $TURTLEBOT3_MODEL
```

Expected output:

```text
waffle_pi
```

---

## Step 4: Test Gazebo Simulation

Launch the TurtleBot3 simulation:

```bash
ros2 launch turtlebot3_gazebo empty_world.launch.py
```

If Gazebo opens and a TurtleBot3 robot appears, your setup is working correctly.

---

# Clone This Repository

```bash
git clone <repository-url>

cd turtlebot3-navigation-challenge
```

---

# Verify Your Setup

Check that ROS 2 and TurtleBot3 packages are available:

```bash
ros2 pkg list | grep turtlebot3
```

You should see several TurtleBot3-related packages listed.

---

# Launch the Competition Environment

Example:

```bash
ros2 launch turtlebot3_gazebo empty_world.launch.py
```

Custom competition worlds will be provided in the `worlds/` directory.

---

# Useful ROS Topics

| Topic      | Description           |
| ---------- | --------------------- |
| `/scan`    | LiDAR data            |
| `/cmd_vel` | Velocity commands     |
| `/odom`    | Robot odometry        |
| `/tf`      | Coordinate transforms |

Example:

```bash
ros2 topic echo /scan
```

---

# Starter Code

The repository contains starter examples demonstrating:

* Reading LiDAR data
* Publishing velocity commands
* Basic obstacle avoidance
* ROS 2 node structure

Participants are encouraged to build their own navigation algorithms.

---

# Competition Notes

* Practice environments may differ from evaluation environments.
* Hardcoded paths are strongly discouraged.
* Robust and generalizable solutions are recommended.
* Efficient obstacle avoidance and navigation strategies will perform best.

---

# Good Luck!

We look forward to seeing your creative solutions and autonomous navigation strategies.
