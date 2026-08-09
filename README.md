# Constrained Multi-Robot Transport

A kinodynamic motion-planning system for cooperative transport with multiple differential-drive robots using C++, ROS 2, and OMPL.

---

## Overview

This project investigates motion planning for multiple differential-drive robots carrying a shared rigid payload.

Because each robot is nonholonomic and physically coupled through the payload, independently sampled motions must still satisfy the geometry of the overall system.

The current system uses a centralized **RRT planner in OMPL Control**. Each robot independently samples linear and angular velocity commands, while a constraint layer corrects or rejects incompatible controls before propagation.

The planner can generate constrained trajectories and has reached exact goal states in some runs, but convergence is currently inconsistent. Current research is focused on improving control sampling using reinforcement learning.

---

## Motion Planning

For two robots, the planner uses the state:

```text
[x1, y1, θ1, x2, y2, θ2]
```

with independently sampled controls:

```text
[v1, ω1, v2, ω2]
```

The planning process is:

```text
Current State
     ↓
Sample Controls
     ↓
Constraint Projection
     ↓
Propagate System
     ↓
Expand RRT
```

### Constraint Handling

Because both robots carry the same rigid payload, arbitrary independently sampled velocities are not always compatible.

The planner maintains the relative geometry of the robots using a **constraint projection / correction step**. The sampled robot velocities are checked to determine whether they would stretch or compress the payload. Correctable samples are minimally adjusted before propagation, while incompatible samples are rejected.

The planner therefore accounts for:

- Differential-drive nonholonomic motion
- Fixed relative geometry between robots
- Shared-payload constraints
- Independently sampled robot controls
- Projection and correction of incompatible velocity samples

---

## Current Planner Results

The current OMPL planner can generate constrained trajectories toward a specified multi-robot goal. Some runs converge near or within the goal tolerance, while others remain approximate.

### Non-Exact Planning Run

#### Midway Through Plan

<p align="center">
  <img src="media/half_plan_appx.png" alt="Non-exact RRT plan midway" width="300"/>
</p>

The planner generates valid constrained motion but has not made sufficient progress toward the desired goal configuration.

#### Final Plan

<p align="center">
  <img src="media/final_plan_appx.png" alt="Final non-exact RRT plan" width="300"/>
</p>

Final result of the same run. The trajectory remains valid but does not converge sufficiently close to the requested goal.

---

### Near-Exact / Exact Planning Run

#### Midway Through Plan

<p align="center">
  <img src="media/half_plan_ext.png" alt="Near-exact RRT plan midway" width="300"/>
</p>

Midway through a stronger planning run, with the robots progressing toward the desired configuration.

#### Final Plan

<p align="center">
  <img src="media/final_plan_ext.png" alt="Final near-exact RRT plan" width="300"/>
</p>

Final result of the run, showing the planner approaching or reaching the specified multi-robot goal.

The difference between these outcomes motivates the current work on improving the RRT control-sampling strategy.

---

## Current Research Direction

The baseline RRT relies heavily on random control sampling. In the constrained control space, many samples provide little useful progress toward the goal.

I am currently investigating **reinforcement-learning-guided control sampling** to bias the RRT toward more useful controls without replacing the underlying tree-based planner.

```text
Current State
     ↓
RL-Guided Sampling
     ↓
Constraint Projection
     ↓
Propagation
     ↓
RRT Expansion
```

The next step is to compare learned sampling against the existing random-sampling baseline.

---



## Tech Stack

- **Planning:** C++, OMPL, OMPL Control
- **Robotics:** ROS 2
- **Development:** Linux/Ubuntu, CMake, Git, MATLAB
