# Driving TurtleBot using ROS 2 Messages

A collection of Isaac Sim tutorials for simulating and controlling robots using ROS 2.

---

## URDF Import

### Prerequisite

```bash
sudo apt install ros-$ROS_DISTRO-xacro
```

### Importing TurtleBot URDF

- In a ROS-sourced terminal, clone the TurtleBot3 description package if you haven't done so already:

  ```bash
  git clone -b $ROS_DISTRO https://github.com/ROBOTIS-GIT/turtlebot3.git turtlebot3
  ```

- Locate the URDF file for TurtleBot3 Burger at `turtlebot3/turtlebot3_description/urdf/turtlebot3_burger.urdf` and navigate to that directory:

  ```bash
  cd turtlebot3/turtlebot3_description/urdf
  ```

- Pre-process the URDF file to remove the namespace argument values and save to `tb3_burger_processed.urdf`:

  ```bash
  namespace=""
  xacro ./turtlebot3_burger.urdf "namespace:=${namespace:+$namespace/}" > tb3_burger_processed.urdf
  ```

**Import steps in Isaac Sim:**

1. Click **File > Import**, then locate and select the URDF file.
2. Select the Base Type as **Mobile** to indicate the robot has a moveable base.
3. Optionally, set Robot Type to **Wheeled** in the robot schema.
4. Verify the robot configuration matches the expected setup.
5. Click **Import** — the URDF importer will automatically open the file.

### Joint Properties

If your robot is oscillating at the joint or moving too slowly, adjust the stiffness and damping parameters:

- **High stiffness** → joints snap faster and harder to the desired target
- **Higher damping** → smoother but slower joint movement
- For **velocity drives**: set stiffness to `0` with a non-zero damping

**Steps:**

1. Go to *Tools > Robotics > Asset Editors > Gain Tuner*.
2. Select the robot in the stage tree.
3. Set **Damping** to `10000000.0` for **wheel_left_joint** and **wheel_right_joint**.
4. Click **Save Gains to Physics Layer**.

---

## Building the Graph

### Graph Nodes Explained

| Node | Description |
|------|-------------|
| **On Playback Tick** | Produces a tick every simulation step while the simulation is playing. |
| **ROS2 Context** | Creates a ROS 2 DDS context with a given Domain ID (default: `0`). Enable *Use Domain ID Env Var* to import `ROS_DOMAIN_ID` from the environment. |
| **ROS2 Subscribe Twist** | Subscribes to a Twist message on the `/cmd_vel` topic. The *Exec Out* field fires when a message is received. Tick the Differential Controller via *On Playback Tick* so the last command keeps executing between messages. |
| **Scale To/From Stage Unit** | Converts assets or inputs to stage unit. |
| **Break 3-Vector** | Decomposes the linear/angular velocity vectors from the Twist subscriber and extracts the forward velocity and z-axis rotation velocity for the Differential Controller. |
| **Differential Controller** | Calculates wheel speeds from desired vehicle speed. Configure with the values below. |
| **Articulation Controller** | Assigned to a target robot; moves specified joints by *Position*, *Velocity*, or *Effort* commands. |

**Differential Controller Parameters (TurtleBot3 Burger):**

| Field | Value |
|-------|-------|
| Max Angular Speed | `1.0` |
| Max Linear Speed | `0.22` |
| Wheel Distance | `0.16` |
| Wheel Radius | `0.025` |

**Articulation Controller Setup:**

1. Tick *Exec In* with **On Playback Tick** so the last command keeps executing between Twist messages.
2. Set the **target** to `/World/tb3_burger_processed`.
3. Wire two **Constant Token** nodes into a **Make Array** node in this order: `wheel_left_joint` first, then `wheel_right_joint`. The order must match the **Differential Controller**'s output.
   > Use **Constant Token** (not **Constant String**) — OmniGraph arrays require the *token* type.

---

## Verifying ROS Connections

1. Press **Play** to start ticking the graph and the physics simulation.
2. In a separate ROS-sourced terminal, verify `/cmd_vel` is listed:

   ```bash
   ros2 topic list
   ```

3. Drive the robot forward:

   ```bash
   ros2 topic pub /cmd_vel geometry_msgs/Twist "{'linear': {'x': 0.2, 'y': 0.0, 'z': 0.0}, 'angular': {'x': 0.0, 'y': 0.0, 'z': 0.0}}"
   ```

4. Stop the robot:

   ```bash
   ros2 topic pub /cmd_vel geometry_msgs/Twist "{'linear': {'x': 0.0, 'y': 0.0, 'z': 0.0}, 'angular': {'x': 0.0, 'y': 0.0, 'z': 0.0}}"
   ```

5. Install and run `teleop_twist_keyboard` for keyboard control:

   ```bash
   sudo apt-get install ros-$ROS_DISTRO-teleop-twist-keyboard
   ros2 run teleop_twist_keyboard teleop_twist_keyboard
   ```

---

## Reference

1. [Isaac Sim ROS 2 TurtleBot Tutorial](https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_turtlebot.html)
2. [Isaac Sim — Drive TurtleBot](https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_drive_turtlebot.html)
