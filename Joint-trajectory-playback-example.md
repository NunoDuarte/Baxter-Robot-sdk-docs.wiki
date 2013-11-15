## Summary
Enable the robot joint trajectory interface, parse a file created using the joint position recorder example, and send a the resulting joint trajectory to the action server.

* [[Quickstart|Joint trajectory playback example#quickstart]]
* [[Overview|Joint trajectory playback example#overview]]
* [[Interfaces|Joint Trajectory Playback Example#interfaces]]
  - [[ROS APIs|Joint Trajectory Playback Example#ros-apis]]
  - [[baxter_interface APIs|Joint Trajectory Playback Example#baxter_interface-apis]]
* [[Troubleshooting|Joint Trajectory Playback Example#troubleshooting]]

## Quickstart
Verify that the robot is enabled from an [[RSDK terminal session|RSDK shell]], ex:
```bash
    $ rosrun baxter_tools enable_robot.py -e
```
Record a joint position file using the joint_position recorder.py example, ex:
```bash
 $ rosrun baxter_examples joint_recorder.py -f <example_file>
```
The recorder is now recording joint positions with corresponding timestamps for both arms. Move the arms while holding the cuffs. 

**NOTE:** You can open and close the grippers while recording by using Baxter's cuff buttons: Oval = Close, Circle = Open

Press any key to exit when done recording.

Start the joint trajectory controller, ex:
```bash
 $ rosrun baxter_interface joint_trajectory_action_server.py
```

In another [[RSDK terminal session|RSDK shell]], Run the joint trajectory playback example program, ex:
```bash
    $ rosrun baxter_examples joint_trajectory_file_playback.py -f <example_file>
```
Both arms will then be commanded to repeat the trajectory recorded during the joint position recording. The difference between this example and the [joint_position playback example](https://github.com/RethinkRobotics/sdk-docs/wiki/Joint-Position-Example#playback-recordings) is that the trajectory controller has the ability to honor the velocities (due to the timestamps) to more accurately repeating the recorded trajectory.

## Overview
A commonly used ROS method for robot arm motion control is the joint trajectory action interface. The trajectory_controller and it's corresponding joint trajectory action server is the baxter_interface implementation to support this action interface. This example shows usage for launching the joint trajectory action server, and parsing of a text file describing timestamped joint position goals into a joint trajectory action call to be commanded to the joint trajectory action server.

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
`-h, --help `            - show this help message and exit   
`-l LIMB, --limb LIMB`   - trajectory controller limb \[both | left | right] (default: both)   
`-r RATE, --rate RATE`   - trajectory control rate (Hz) (default: 100.0)

***
_See the trajectory test example's usage on the command line by passing trajectory_test.py the '-h', help argument:_
```bash
    $ rosrun baxter_examples joint_trajectory_file_playback.py -h
```

**Usage:**
```bash
joint_trajectory_file_playback.py [-h] -l LIMB
```

_Required Arguments_  
`-f FILE, --file FILE`   - input file

_Optional Arguments_  
`-h, --help `              - show this help message and exit 
`-l LOOPS, --loops LOOPS`  - number of playback loops. 0=infinite.


## Interfaces
### ROS APIs
_See the [[API Reference|API Reference#arm-joints]] page for details._  
* Joint Trajectory Action Server - /robot/limb/right/follow_joint_trajectory [control_msgs/FollowJointTrajectoryAction]
* Joint Trajectory Action Server - /robot/limb/left/follow_joint_trajectory [control_msgs/FollowJointTrajectoryAction]

### baxter_interface APIs
* JointTrajectoryActionServer class: `joint_trajectory_action_server.py`

## Troubleshooting
###The arm is not executing the trajectory
Verify that the robot is enabled:

`rosrun baxter_tools enable_robot.py -e`

Verify that the trajectory controller has been started:

`rosrun baxter_interface joint_trajectory_action_server.py`