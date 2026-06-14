# ROS2 Waypoint Navigator

A YAML-driven waypoint navigator for ROS2 Humble using Nav2 SimpleCommander.
Loads a list of named poses from a config file, navigates through them sequentially,
and visualises progress in RViz via MarkerArray.

## Features
- YAML waypoint config (name, x, y, yaw)
- Nav2 `followWaypoints` action client
- RViz sphere + text markers per waypoint
- Live feedback logging during navigation

## Requirements
- ROS2 Humble
- Nav2 (`sudo apt install ros-humble-navigation2`)
- TurtleBot3 sim (for testing)

## Build

```bash
cd ~/ros2_ws
colcon build --packages-select ros2_waypoint_navigator
source install/setup.bash
```

## Run

```bash
# Edit config/waypoints.yaml with your poses, then:
ros2 launch ros2_waypoint_navigator navigate.launch.py
```

## Waypoints format

```yaml
waypoints:
  - name: "kitchen"
    x: 1.0
    y: 2.0
    yaw: 0.0
```

`yaw` is in radians. The node handles quaternion conversion internally.
