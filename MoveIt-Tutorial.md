![MoveIt! Logo](https://github.com/RethinkRobotics/sdk-docs/wiki/media/moveit_logo.png)    
**[Please visit the MoveIt! homepage for more information](http://moveit.ros.org/wiki/MoveIt!)**
## Summary
This tutorial describes how to use the Baxter Research Robot with MoveIt! the standard ROS motion planning framework.

* [[Installation/Requirements|MoveIt Tutorial#installationrequirements]]
* [[Quickstart|MoveIt Tutorial#quickstart]]
* [[Overview|MoveIt Tutorial#overview]]
* [[Detailed Description|MoveIt Tutorial#detailed_description]]
* [[Troubleshooting|Joint Trajectory Playback Example#troubleshooting]]

## Installation/Prerequisites
Check out the Baxter MoveIt configuration package
```bash
    $ git clone https://github.com/ros-planning/moveit_robots.git
    # Either Add baxter_moveit_config to your ROS_PACKAGE_PATH or place is below your sdk-example directory, ie:
    $ cp -r moveit_robots/baxter_moveit_config ~/git/sdk-examples
```

The follow packages are required for using MoveIt! with Baxter
```bash
    $ sudo apt-get install ros-groovy-moveit-full
    $ sudo apt-get install ros-groovy-pr2-moveit-plugins
```

## Quickstart
Verify that the robot is enabled from an [[RSDK terminal session|RSDK shell]], ex:
```bash
    $ rosrun tools enable_robot.py -e
```
Start the joint trajectory controller, ex:
```bash
 $ rosrun baxter_interface trajectory_controller.py
```

In another [[RSDK terminal session|RSDK shell]], Run the [rviz MoveIt! plugin](http://moveit.ros.org/wiki/PR2/Rviz_Plugin/Quick_Start), ex:
```bash
    $ roslaunch baxter_moveit_config demo_baxter.launch
```
The rviz gui will then open showing Baxter with interactive markers:
![Baxter MoveIt rviz start](https://github.com/RethinkRobotics/sdk-docs/wiki/media/baxter_moveit_start.png)


## Overview
A commonly used ROS method for robot arm motion control is the joint trajectory action interface. The trajectory_controller and it's corresponding joint trajectory action server is the baxter_interface implementation to support this action interface. This example shows usage for launching the joint trajectory action server, and parsing of a text file describing timestamped joint position goals into a joint trajectory action call to be commanded to the joint trajectory action server.

For more information on Baxter's arms, see [[Using the Arms]].

## Usage
_See the trajectory controller's usage on the command line by passing trajectory_controller.py the `-h`, help argument:_
```bash
    $ rosrun baxter_interface trajectory_controller.py -h
```

**Usage:**
```bash
trajectory_controller.py [-h] [-l LIMB]
```

_Optional Arguments_  
`-h, --help `            - show this help message and exit   
`-l LIMB, --limb LIMB`   - trajectory controller limb \[both | left | right] (default: both)   
`-r RATE, --rate RATE`   - trajectory control rate (Hz) (default: 100.0)

***
_See the trajectory test example's usage on the command line by passing trajectory_test.py the '-h', help argument:_
```bash
    $ rosrun joint_trajectory file_playback.py -h
```

**Usage:**
```bash
trajectory_test.py [-h] -l LIMB
```

_Required Arguments_  
`-f FILE, --file FILE`   - input file

_Optional Arguments_  
`-h, --help `              - show this help message and exit 
`-l LOOPS, --loops LOOPS`  - number of playback loops. 0=infinite.


## Interfaces
### ROS APIs
_See the [[API Reference|API Reference#arm-joints]] page for details._  
* Joint Trajectory Action Server - /sdk/robot/limb/right/follow_joint_trajectory [control_msgs/FollowJointTrajectoryAction]
* Joint Trajectory Action Server - /sdk/robot/limb/left/follow_joint_trajectory [control_msgs/FollowJointTrajectoryAction]

### baxter_interface APIs
* JointTrajectoryActionServer class: `joint_trajectory_action_server.py`

## Troubleshooting
###The arm is not executing the trajectory
Verify that the robot is enabled:

`rosrun tools enable_robot.py -e`

Verify that the trajectory controller has been started:

`rosrun baxter_interface trajectory_controller.py`