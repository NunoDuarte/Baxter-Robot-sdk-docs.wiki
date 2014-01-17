# Using the Arms

## Summary
_Include, various types of control/sensing. Joint Control modes._

* [[General Info | Using the Arms#general-info-/-guide]]
* _Wiki Resources_
  * [[API Reference | API Reference#arm-joints]]
  * [[Examples | Using the Arms#examples]]
  * [[Tools | Using the Arms#tools]]
  * [[Demos | Using the Arms#demos]]
* [[Tutorials/Walkthroughs | Using the Arms#tutorialswalkthroughs]]
* [[Articles | Using the Arms#articles]]
* [[Hardware Info / Specs | Using the Arms#hardware-info]]
* _[[Tips for using the Component | Using the Arms#tips]]_
* [[See Also| Using the Arms#see-also]]

## General Info / Guide
_Basics of "what you need to know to use the arms".  (continued in more detail later on)_

## Resources
### ROS API
See the [[API Reference Page | API Reference#arm-joints]] for information on the ROS Interface to the Arms.

### Python API (`baxter_interface`)
Limb interface class (`limb.py`)   
Joint trajectory action interface class (`joint_trajectory_action_server.py`) 

### Examples
+ **Joint Position**  
  * [[Joint Position Example]] (Joint Position Control)  
    The joint position examples demonstrate how to move the arms using joint angles.  There are multiple variants of the joint position example included:
     + Keyboard Arm Control -- Move Baxter's arms around with your keyboard
     + Joystick Arm Control -- Move Baxter's arms around with a joystick
     + Arm Positions Recording and Playback -- _(Run in parallel at anytime)_ Record Baxter's arm movements live to a file and then playback the motions at anytime.
+ **Joint Velocity**  
  * [[Wobbler Example]] (Joint Velocity Control)
     - Simple demo that uses velocity control to move the arms in a set pattern.
  * [[Puppet Example]] (Joint Velocity Control)
     - Reads the joint velocities of one arm and 'puppets' the other arm by controlling it at the same velocities.  
+ **Inverse Kinematics**  
  * [[IK Service Example]]
     - Basic use of Inverse Kinematics solver service.
+ **Joint Trajectory**  
  * [[Simple Joint Trajectory Example]] (Joint Trajectory Control)
     - Enable the robot joint trajectory interface and send a simple joint trajectory for Baxter to follow.
  * [[Joint trajectory playback example]] (Joint Trajectory Control)
     - Enable the robot joint trajectory interface, parse a file created using the joint position recorder example, and send a the resulting joint trajectory to the action server.

### Tools
* [[Enable Robot Tool|Enable Robot Example]]
  - You need to have the robot enabled to control the arm motors. _(Or... if you ever need a way to stop the motors via software.)_
* [[Tuck Arms Example|Tuck Arms Example]]
  - The tuck arms program will allow you to tuck/untuck Baxter's arms to/from 'shipping pose'.
* [[rviz]] (ROS)
  - You can use the Robot Model to visualize the joint positions and tf world axes coordinates. Check out the [[Joint States Display Types|rviz---Baxter-Sensor-Displays#joint-states]].
* _Maintenance tools_
  - [[Tare]] - Light arm re-zeroing _(Can run approx. weekly, at constant daily use)_
  - [[Calibration]] - Arm sensor re-calibration _(Can run approx. monthly, with daily use)_

### Demos
* [[Connect Four Demo|Connect-Four-Demo]] - Play Connect Four with Baxter!

## Learning More
### Tutorials/Walkthroughs
* [[MoveIt! Tutorial|MoveIt-Tutorial]] - Using MoveIt! with Baxter!

### Articles
### Hardware Info

## Tips for using the Component
_“Methods”_  
- ex: republish

<Related Pages/Topics>
## See Also
- [[Using the Head]], [[Using Joysticks]]