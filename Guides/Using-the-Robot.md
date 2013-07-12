# Using the Robot

## Summary

_(The most important, fundamentals, general basic info for users; maybe debugging, tools -- refer to Maintenance page (e.g. guide that includes tare, calibrate) and Debugging Strat? )_


* [[General Info | Using the Robot#general-info-/-guide]]
* _Wiki Resources_
  * [[API Reference | API Reference]]
  * [[Examples | Using the Robot#examples]]
  * [[Tools | Using the Robot#tools]]
  * ( [[Demos | Using the Robot#demos]] )
* ( [[Tutorials/Walkthroughs | Using the Robot#walkthroughs]] )
* [[Articles | Using the Robot#articles]]
* [[Hardware Info / Specs | Using the Robot#hardware-info]]
* _[[Tips for using the Component | Using the Robot#tips]]_
* [[See Also| Using the Robot#see-also]]

## General Info / Guide
_Basics of "what you need to know to use the Robot".  (continued in more detail later on)_
There a couple foundation aspects to using the robot.  These include ROS environment setup and network connection configuration, learning how to enable and disable the robot.

For information about [[Robot Utilities|Tools]] and Management checkout the following links:
  - Robot Software
      - [[Software Updates|Software Update]]
      - [[Software Version]]
  - [[Robot Maintenance|Tools#maintenance]]

## Resources
### ROS API
See the [[API Reference Page | API Reference]] for information on the ROS Interface to the Robot.

### Python API (`baxter_interface`)
RobotEnable interface class (`robot_enable.py`)

### Examples
* Enabling the robot
  - To learn how to enable or disable the robot from the command line, you can use the `robot_enable.py` tool in the `tools/` package.  See the usage [[Enable Robot Example]]
* Checking the state of the robot
  
### Tools
* [[enable_robot.py|Enable Robot Example]] tool
  - The Robot Enable tool allows you to check the state of the robot and enable or disable the hardware.
* [[rviz]] (ROS)
  - The ROS visualizer, rviz, is a great tool for viewing multiple cameras and data streams at once.  You can also use the [[Camera Display Type|rviz---Baxter-Sensor-Displays#Cameras]] to render the view of the (virtual) world from the perspective of one of Baxter's cameras.  

### (Demos)

## Learning More
### (Tutorials/Walkthroughs)
### Articles
### Hardware Info

## Tips for using the Component
_“Methods”_  
- ex: republish

<Related Pages/Topics>
## See Also
- not subpages, but for instance (for camera): Screen, Images in RSDK
