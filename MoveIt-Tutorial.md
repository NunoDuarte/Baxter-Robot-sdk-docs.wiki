![MoveIt! Logo](https://github.com/RethinkRobotics/sdk-docs/wiki/media/moveit_logo.png)    
**[Please visit the MoveIt! homepage for more information](http://moveit.ros.org/wiki/MoveIt!)**
## Summary
This tutorial describes how to use the Baxter Research Robot with MoveIt! the standard ROS motion planning framework.

* [[Installation/Prerequisites|MoveIt Tutorial#installationprerequisites]]
* [[Overview|MoveIt Tutorial#overview]]
* [[Tutorial|MoveIt Tutorial#tutorial]]
* [[Interfaces|MoveIt Tutorial#interfaces]]
* [[Related Examples/Tutorials|MoveIt Tutorial#related-examplestutorials]]
* [[Troubleshooting|MoveIt Tutorial#troubleshooting]]

## Installation/Prerequisites
Check out the Baxter MoveIt configuration package
```bash
    $ git clone https://github.com/ros-planning/moveit_robots.git
    # Either Add moveit_robots to your ROS_PACKAGE_PATH or place is below your sdk-example directory
```

The follow debian packages are required for using MoveIt! with Baxter
```bash
    $ sudo apt-get install ros-groovy-moveit-full
    $ sudo apt-get install ros-groovy-pr2-moveit-plugins
```

## Overview
MoveIt! motion planning framework provides capabilities including Kinematics (IK, FK, Jacobian), Motion Planning (OMPL, SBPL, CHOMP) integrated at MoveIt! plugins, Environment Representation (robot representation, environment representation, collision checking, contraint evaluation), execution using move_groups, benchmarking, warehouse database for storage (scenes, robot states, motion plans), a C++/Python API and more!

Baxter now supports using MoveIt! through the addition of the configurable [joint trajectory action server](https://github.com/RethinkRobotics/sdk-docs/wiki/API-Reference#joint-trajectory-action), and hosting of the necessary MoveIt! configuration files on [ros_planning/moveit_robots](https://github.com/ros-planning/moveit_robots).

This tutorial will focus on the MoveIt! Rviz plugin as an introduction to some of the capabilities of MoveIt!

## Tutorial
Verify that the robot is enabled from an [[RSDK terminal session|RSDK shell]], ex:
```bash
    $ rosrun tools enable_robot.py -e
```
Start the joint trajectory controller, ex:
```bash
 $ rosrun baxter_interface trajectory_controller.py
```

In another [[RSDK terminal session|RSDK shell]], Launch the [rviz MoveIt! plugin](http://moveit.ros.org/wiki/PR2/Rviz_Plugin/Quick_Start), ex:
```bash
    $ roslaunch baxter_moveit_config demo_baxter.launch
```
***Note:*** Do not launching `baxter_moveit_config demo_sim.launch` with the ROS_MASTER_URI set to the robot (ie. using the robot's ros master) as this starts a new joint_state_publisher/robot_state_publisher causing the robot's internal joint_state_publisher/robot_state_publisher be preempted, essentially stopping the ability to move Baxter's joints until a reboot. *Please* use `baxter_moveit_config demo_baxter.launch` to run this demonstration on Baxter.


The rviz gui will then open showing Baxter with [interactive markers](http://www.ros.org/wiki/interactive_markers):
![Baxter MoveIt rviz start](https://github.com/RethinkRobotics/sdk-docs/wiki/media/baxter_moveit_start.png)

## Interfaces
### ROS APIs
_See the [[API Reference|API Reference#arm-joints]] page for details._  
* Joint Trajectory Action Server - /sdk/robot/limb/right/follow_joint_trajectory [control_msgs/FollowJointTrajectoryAction]
* Joint Trajectory Action Server - /sdk/robot/limb/left/follow_joint_trajectory [control_msgs/FollowJointTrajectoryAction]

### baxter_interface APIs
* JointTrajectoryActionServer class: `joint_trajectory_action_server.py`

## Related Examples/Tutorials
* [Simple Joint Trajectory Example](https://github.com/RethinkRobotics/sdk-docs/wiki/Simple-Joint-trajectory-example)
* [Joint Trajectory Playback Example](https://github.com/RethinkRobotics/sdk-docs/wiki/Joint-trajectory-playback-example)

## Troubleshooting
###The arm is not executing the trajectory
Verify that the robot is enabled:

`rosrun tools enable_robot.py -e`

Verify that the trajectory controller has been started:

`rosrun baxter_interface trajectory_controller.py`