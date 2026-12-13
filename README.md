# Turtlesim motion patterns

Some of my early ROS 2 C++ exercises for understanding Twist messages, timers and pose feedback.

| Example | Motion |
| --- | --- |
| straight, straight2 | Straight line |
| square, square2 | Square |
| spiral | Spiral |
| angle | Heading change |
| generic | Repeated forward motion and turns |

## Build

With ROS 2, colcon and rosdep installed and sourced:

```bash
mkdir -p ~/mini_projects_ws/src
cd ~/mini_projects_ws/src
git clone https://github.com/Pranav-710/ros2-motion-patterns.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-select motion_patterns
source install/setup.bash
```

Start turtlesim:

```bash
ros2 run turtlesim turtlesim_node
```

In another sourced terminal, choose one executable at a time:

```bash
ros2 run motion_patterns square
```

Replace square with any example from the table. These programs are meant for simulation, not for driving a real robot.

Original [source files](src) from [Project](https://github.com/Pranav-710/Project). Standalone build/runtime check pending. [Apache-2.0 license](LICENSE).
