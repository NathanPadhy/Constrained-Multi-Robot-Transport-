# Constrained Multi-Robot Transport

A multi-robot motion planning system for cooperative object transport using differential-drive mobile robots, ROS 2, and OMPL.

---

## Overview

This project investigates motion planning for multiple differential-drive robots carrying a shared rigid payload.

Unlike independently navigating robots, the robots cannot move arbitrarily because their motion is coupled through the object they are transporting. The planner must account for both the nonholonomic constraints of each mobile base and the geometric constraints imposed by the shared payload.

The current system uses ROS 2 for the robot software stack, SLAM Toolbox for localization and mapping, and OMPL for kinodynamic motion planning.

Current work is focused on improving RRT control sampling and investigating whether reinforcement learning can guide sampling toward more useful controls.

---

## Current System

- 2 differential-drive mobile robots
- ROS 2-based robot software
- LiDAR and wheel-odometry SLAM
- Centralized kinodynamic planning
- OMPL control-based RRT
- Independently sampled robot linear and angular velocities
- Nonholonomic motion constraints
- Shared-payload geometric constraints
- C++ planner implementation

---

## How It Works

### 1. Robot Localization and Mapping

Each robot uses:

- Wheel odometry
- LiDAR
- ROS 2
- SLAM Toolbox

to estimate its pose and operate within a mapped environment.

---

## SLAM Demonstration

<!-- Replace the line below with your uploaded video or GIF -->

**SLAM demonstration video goes here**

[Watch the SLAM demonstration](Unititled.mov)-->

---

### 2. Multi-Robot State

The planner represents the configuration of both robots using their planar poses:

- Robot 1: `(x1, y1, θ1)`
- Robot 2: `(x2, y2, θ2)`

Each differential-drive robot is controlled using:

- Linear velocity `v`
- Angular velocity `ω`

For two robots, the full control input is:

```text
[v1, ω1, v2, ω2]
