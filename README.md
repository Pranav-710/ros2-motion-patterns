# ROS 2 Motion Patterns

C++ learning examples for straight motion, square paths, spirals, heading changes and repeated straight/turn segments in turtlesim.

The original sources are in `src/`, with one executable per file. These exercises demonstrate Twist commands, timer callbacks and pose feedback where implemented.

## Run (after building)

```bash
ros2 run turtlesim turtlesim_node
```

In another sourced terminal, run one example at a time:

```bash
ros2 run motion_patterns square
# or: ros2 run motion_patterns spiral
# or: ros2 run motion_patterns straight
```

Do not run multiple motion publishers simultaneously. These are simulation exercises, not verified real-robot trajectory controllers.

## Build

In a sourced ROS 2 terminal (install ROS 2, rosdep and colcon first):

```bash
mkdir -p ~/mini_projects_ws/src
cd ~/mini_projects_ws/src
git clone https://github.com/Pranav-710/ros2-motion-patterns.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-select motion_patterns
source install/setup.bash
```

Source the workspace in each terminal. Build and runtime verification of this extracted package are pending. Source copied without algorithm changes from [Project](https://github.com/Pranav-710/Project); original attribution and Apache-2.0 license are retained.
