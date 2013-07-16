## Summary
This tutorial describes how to use the Baxter Research Robot with MoveIt! the standard ROS motion planning framework.

* [[Installation/Requirements|MoveIt Tutorial#Installation/Requirements]]
* [[Quickstart|MoveIt Tutorial#quickstart]]
* [[Overview|MoveIt Tutorial#overview]]
* [[Detailed Description|MoveIt Tutorial#detailed_description]]
* [[Troubleshooting|Joint Trajectory Playback Example#troubleshooting]]

## Installation/Requirements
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
Record a joint position file using the joint_position recorder.py example, ex:
```bash
 $ rosrun joint_position recorder.py example_file
```
The recorder is now recording joint positions with corresponding timestamps for both arms. Move the arms while holding the cuffs. Press any key to exit when done recording.

Start the joint trajectory controller, ex:
```bash
 $ rosrun baxter_interface trajectory_controller.py
```

In another [[RSDK terminal session|RSDK shell]], Run the joint trajectory playback example program, ex:
```bash
    $ rosrun joint_trajectory file_playback.py -f example_file
```
Both arms will then be commanded to repeat the trajectory recorded during the joint position recording. The difference between this example and the [joint_position playback example](https://github.com/RethinkRobotics/sdk-docs/wiki/Joint-Position-Example#playback-recordings) is that the trajectory controller has the ability to honor the velocities (due to the timestamps) to more accurately repeating the recorded trajectory.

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