# Constrained Multi-Robot Transport

A kinodynamic motion-planning system for cooperative transport with multiple differential-drive robots carrying a shared rigid payload. The prototype uses a rapidly exploring random tree (RRT) to plan the payload's motion and derives each robot's trajectory from its fixed offset on the payload.

## Motion model for robot $i$

Let $p_p$, $v_p$, and $a_p$ be the payload center's position, velocity, and acceleration in the world frame. Robot $i$ has a fixed offset $r_i$ in the payload frame. At payload heading $\theta$, its world-frame offset is $d_i = R(\theta)r_i$. The operator $J(x,y)=(-y,x)$ rotates a planar vector by 90 degrees.

$$
\begin{aligned}
p_i &= p_p + d_i \\
v_i &= v_p + \omega Jd_i \\
a_i &= a_p + \dot{\omega}Jd_i - \omega^2 d_i
\end{aligned}
$$

The payload yaw rate $\omega$ contributes tangential velocity at each robot's offset. Its derivative $\dot{\omega}$ contributes tangential acceleration, and $-\omega^2 d_i$ is the centripetal acceleration.

## Planning

1. Draw a target within the **search radius** of the latest tree node and select nearby nodes as potential parents.
2. Simulate candidate motions from those parents. At each step, check obstacle clearance and the payload's speed and yaw-rate limits, as well as each robot's speed and tangent turn-rate limits. Reject candidates as soon as a check fails.
3. A feasible candidate can extend the tree when the payload center enters the sampled target's **target radius**. Add the shortest feasible extension. If the full batch fails to produce an extension, draw a new target and try again. The search succeeds when a feasible trajectory reaches the goal tolerance.

## Results

Both runs use the same planar scene with 12 circular obstacles, a start at $(-5,-5)$ m, and a goal at $(10,11)$ m. The dashed blue circle shows the target search region. The purple circle shows the acceptance radius around the sampled target.

![Three-robot formation and RRT sampling regions on the shared 12-obstacle map](media/planner_scene.png)

The tree clips show the search. The tracking clips replay the planned robot trajectories. Planning times are wall-clock values from the run logs.

### 3 robots

| Tree building | Trajectory tracking | Run stats |
| :---: | :---: | :--- |
| <a href="media/3bot_tree.gif"><img src="media/3bot_tree.gif" alt="RRT tree building with 3 robots" width="300"></a> | <a href="media/3bot_tracking.gif"><img src="media/3bot_tracking.gif" alt="Planned trajectory playback with 3 robots" width="300"></a> | **Planning time**<br>25.03 s<br><br>**Tree nodes**<br>595<br><br>**Payload path**<br>28.36 m<br><br>**Goal error**<br>0.0834 m |

### 20 robots

| Tree building | Trajectory tracking | Run stats |
| :---: | :---: | :--- |
| <a href="media/20bot_tree.gif"><img src="media/20bot_tree.gif" alt="RRT tree building with 20 robots" width="300"></a> | <a href="media/20bot_tracking.gif"><img src="media/20bot_tracking.gif" alt="Planned trajectory playback with 20 robots" width="300"></a> | **Planning time**<br>30.62 s<br><br>**Tree nodes**<br>507<br><br>**Payload path**<br>25.87 m<br><br>**Goal error**<br>0.1274 m |

## Limitations and future directions

- Collision checks use discrete samples and a circle enclosing the full formation. The enclosing circle can reject tight passages that the individual robot footprints could clear.
- The simulation uses rigid-body kinematics and tangent turn-rate limits. Wheel actuation, traction, and load sharing would need to be modeled and validated for hardware execution.
- A future forward planner would sample robot commands and infer feasible motion for the shared payload. Evaluating batches of candidate motions in parallel on the GPU could increase sampling throughput as the formation grows.
