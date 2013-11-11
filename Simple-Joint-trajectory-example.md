## Summary
Enable the robot joint trajectory interface and send a simple joint trajectory for Baxter to follow.

* [[Quickstart|Simple Joint Trajectory Example#quickstart]]
* [[Overview|Simple Joint Trajectory Example#overview]]
* [[Interfaces|Simple Joint Trajectory Example#interfaces]]
  - [[ROS APIs|Simple Joint Trajectory Example#ros-apis]]
  - [[baxter_interface APIs|Simple Joint Trajectory Example#baxter_interface-apis]]
* [[Troubleshooting|Simple Joint Trajectory Example#troubleshooting]]

## Quickstart
Verify that the robot is enabled from an [[RSDK terminal session|RSDK shell]], ex:
```bash
    $ rosrun baxter_tools enable_robot.py -e
```
Start the joint trajectory controller, ex:
```bash
    $ rosrun baxter_interface joint_trajectory_action_server.py
```
In another [[RSDK terminal session|RSDK shell]], Run the joint trajectory example program, specifying `left` or `right` arm to send the joint trajectory to, ex:
```bash
    $ rosrun baxter_examples joint_trajectory_client.py -l right
```
The arm (right in this case) will then be commanded along a joint trajectory created between the robots current joint positions and three timestamped goal positions.

## Overview
A commonly used ROS method for robot arm motion control is the joint trajectory action interface. The trajectory_controller and it's corresponding joint trajectory action server is the baxter_interface implementation to support this action interface. This example shows usage for launching the joint trajectory action server, creating a client of this action server, and commanding a simple joint trajectory.

For more information on Baxter's arms, see [[Using the Arms]].

## Usage
_See the trajectory controller's usage on the command line by passing trajectory_controller.py the `-h`, help argument:_
```bash
    $ rosrun baxter_interface joint_trajectory_action_server.py -h
```

**Usage:**
```bash
joint_trajectory_action_server.py [-h] [-l LIMB]
```

_Optional Arguments_  
`-h, --help `   - show this help message and exit  
`-l LIMB, --limb LIMB`   - trajectory controller limb [both | left | right] (default: both)
`-r RATE, --rate RATE`   - trajectory control rate (Hz) (default: 100.0)

***
_See the trajectory test example's usage on the command line by passing joint_trajectory_client.py the '-h', help argument:_
```bash
    $ rosrun baxter_examples joint_trajectory_client.py -h
```

**Usage:**
```bash
joint_trajectory_client.py [-h] -l LIMB
```

_Required Arguments_  
`-l LIMB, --limb LIMB`   - send joint trajectory to which limb [left | right]

_Optional Arguments_  
`-h, --help `   - show this help message and exit  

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

`rosrun baxter_tools enable_robot.py -e`

Verify that the trajectory controller has been started:

`rosrun baxter_interface joint_trajectory_action_server.py`