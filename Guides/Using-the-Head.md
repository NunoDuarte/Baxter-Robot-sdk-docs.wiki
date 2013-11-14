# Using the Head

## Summary

_Head Movement; Refer to Head Lights (I/O? or here? or both? -- remember: **using the head**), Screen, Sensors_


* [[General Info | Using the Head#general-info-/-guide]]
* _Wiki Resources_
  * [[API Reference | API Reference#head-joints]]
  * [[Examples | Using the Head#examples]]
  * [[Tools | Using the Head#tools]]
  * ( [[Demos | Using the Head#demos]] )
* ( [[Tutorials/Walkthroughs | Using the Head#walkthroughs]] )
* [[Articles | Using the Head#articles]]
* [[Hardware Info / Specs | Using the Head#hardware-info]]
* _[[Tips for using the Component | Using the Head#tips]]_
* [[See Also| Using the Head#see-also]]

## General Info / Guide
_Basics of "what you need to know to use the Head".  (continued in more detail later on)_

Baxter's head has a pan joint and a single "Nod" action for movement.  There is one [[camera|Using the Cameras]], one red LED ring, one green LED ring, and 12 individual yellow LEDs along with 12 sonar transducers.

You can control the lights on the head and the sonar transducers themselves.  In quiet rooms the sound of the sonar sensors can be quite audible and it is useful to disable the transducers.  See the [[Sonar Control]] page for information on turning off the sonars.

## Resources
### ROS API
See the [[API Reference Page | API Reference#head-joints]] for information on the ROS Interface to the Head.

### Python API (`baxter_interface`)
Head interface class (`head.py`)

### Examples
+ **baxter_examples** (`head_wobbler.py`)
   * [[Head Movement Example]]
  
### Tools
* [[rviz]] (ROS)
  - Using the [[Robot Model Display Type|rviz---Baxter-Sensor-Displays#joint-states]] in rviz, you can see the current angle of the head, though the nodding will not update as the tilt angle is not readable.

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
[[Using the Screen]], [[Using the Lights]]

