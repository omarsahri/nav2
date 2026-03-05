# nav2

ROS 2 workspace for Navigation2-related packages: path planning, localization, map server, and course bringup.

See [LICENSE](LICENSE) for license terms.

## Prerequisites

- [ROS 2](https://docs.ros.org/en/rolling/Installation.html) installed and sourced
- Navigation2 and Nav2 bringup:

  ```bash
  sudo apt install ros-<distro>-navigation2
  sudo apt install ros-<distro>-nav2-bringup
  ```

- Optional: robot-specific packages (e.g. [TurtleBot 3](http://emanual.robotis.com/docs/en/platform/turtlebot3/ros2/) for simulation)

## Build

From the repository root:

```bash
colcon build --symlink-install
source install/setup.bash
```

## Packages

| Package | Description |
|---------|-------------|
| `path_planner_server` | Path planning server |
| `localization_server` | Localization server |
| `map_server` | Map server |
| `cartographer_slam` | Cartographer SLAM |
| `nav2_project` | Nav2 project package |
| `nav2_course` | Example bringup for Navigation2; see [nav2_course/README.md](src/ros2_nav_files/nav2_course/README.md) for launch and simulation with Gazebo |

## Launch (simulation)

See [nav2_course/README.md](src/ros2_nav_files/nav2_course/README.md) for prerequisites (Gazebo, world, map) and how to launch Navigation2 in simulation.
