# Joint Torque Control
## Summary
This example shows joint torque control usage. After moving to neutral, the robot will enter torque control mode, applying torques representing virtual springs holding the joints to their start position.


* [[Quickstart|Joint Torque Springs Example#quickstart]]
* [[Overview|Joint Torque Springs Example#overview]]
* [[Interfaces|Joint Torque Springs Example#interfaces]]
  - [[ROS APIs|Joint Torque Springs Example#ros-apis]]
  - [[baxter_interface APIs|Joint Torque Springs Example#baxter_interface-APIs]]
* [[Troubleshooting|Joint Torque Springs Example#troubleshooting]]

## Quickstart
Start the joint springs example from an SDK terminal session, ex:

  $ rosrun baxter_examples joint_torque_springs.py

## Overview
There are three modes of control for Baxter's arms, joint position, joint velocity, and joint torque control. This example calculates and applies torques linearly relative to offset from the start position creating the illusion that springs of configurable stiffness are attached to each joint. The example demonstrates setting of the command timeout, commanding joint torques at 1000Hz, and exiting torque control mode cleanly.

## Usage
Start the joint torque springs example from an RSDK terminal session using:

    $ rosrun baxter_examples joint_torque_springs.py

In another terminal:
    $ rosrun rqt_reconfigure rqt_reconfigure

## Documentation


## Troubleshooting
For common issues specific to using wobbler with Baxter, check out the [[Troubleshooting page|Contact]].