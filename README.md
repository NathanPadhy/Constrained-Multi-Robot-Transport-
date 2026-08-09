### 1. Robot Localization and Mapping

Each robot uses:

- Wheel odometry
- LiDAR
- ROS 2
- SLAM Toolbox

to estimate its pose and operate within a mapped environment.

SLAM Toolbox builds an **occupancy map**, where the environment is represented as a grid. In this map, occupied regions correspond to detected obstacles such as walls and objects, while free space represents navigable areas. In the RViz screenshots below, the **red arrows indicate the robot pose**, showing the robot’s estimated position and heading as it moves through the environment.

---

## Robot Platform

<img src="media/robot_platform.png" alt="Differential-drive robot platform" width="200"/>

Differential-drive mobile robot used for LiDAR, odometry, localization, and mapping experiments.

---

## SLAM Demonstration

[Watch the SLAM demonstration](output.mp4)

### Mapping Progression

#### Initial Map

<p align="center">
  <img src="media/initial_map.png" alt="Initial RViz map" width="300"/>
</p>

Initial occupancy map as the robot begins exploring the environment using LiDAR and wheel odometry.

#### Mapping and Loop Closure

<p align="center">
  <img src="media/half_map.png" alt="RViz map during loop closure" width="300"/>
</p>

As the robot moves through the environment, SLAM Toolbox updates the occupancy map and uses loop closures to reduce accumulated drift and improve map consistency. The red arrows show the estimated robot pose during mapping.

#### Final Map

<p align="center">
  <img src="media/final_map.png" alt="Final RViz map" width="300"/>
</p>

Final occupancy map after the mapping run, showing the explored environment with improved alignment and detail.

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
