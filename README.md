### 1. Robot Localization and Mapping

Each robot uses:

- Wheel odometry
- LiDAR
- ROS 2
- SLAM Toolbox

to estimate its pose and operate within a mapped environment.

---

## SLAM Demonstration

[Watch the SLAM demonstration](output.mp4)

### Mapping Progression

#### Initial Map

![Initial RViz Map](media/initial_map.png)

Initial LiDAR and odometry data as the robot begins mapping the environment.

#### Mapping and Loop Closure

![RViz Mapping Progress](media/half_map.png)

As the robot moves through the environment, SLAM Toolbox updates the map and uses loop closures to correct accumulated drift and improve map consistency.

#### Final Map

![Final RViz Map](media/final_map.png)

Final map after completing the mapping run, showing the full explored environment with improved alignment and detail.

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
