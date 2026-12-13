cmake_minimum_required(VERSION 3.12)
project(motion_patterns)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(turtlesim REQUIRED)

add_executable(straight src/straight.cpp)
ament_target_dependencies(straight rclcpp geometry_msgs turtlesim)

add_executable(square src/square.cpp)
ament_target_dependencies(square rclcpp geometry_msgs turtlesim)

add_executable(spiral src/spiral.cpp)
ament_target_dependencies(spiral rclcpp geometry_msgs turtlesim)

add_executable(generic src/generic.cpp)
ament_target_dependencies(generic rclcpp geometry_msgs turtlesim)

add_executable(angle src/angle.cpp)
ament_target_dependencies(angle rclcpp geometry_msgs turtlesim)

add_executable(straight2 src/straight2.cpp)
ament_target_dependencies(straight2 rclcpp geometry_msgs turtlesim)

add_executable(square2 src/square2.cpp)
ament_target_dependencies(square2 rclcpp geometry_msgs turtlesim)

install(TARGETS straight square spiral generic angle straight2 square2 DESTINATION lib/${PROJECT_NAME})

ament_package()
