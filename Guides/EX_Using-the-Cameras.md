# Using the _CAMERAS_

## Summary
There are 3 cameras available on Baxter: one on each hand and one on its head.

* [[General Info| EX_Using the Cameras#general-info-/-guide]]
* _Wiki Resources_
  * [[API Reference | API Reference#cameras]]
  * [[Examples | EX_Using the Cameras#examples]]
  * [[Tools | EX_Using the Cameras#tools]]
  * ( [[Demos | EX_Using the Cameras#demos]] )
* ( [[Tutorials/Walkthroughs | EX_Using the Cameras#walkthroughs]] )
* [[Articles | EX_Using the Cameras#articles]]
* [[Hardware Info / Specs | EX_Using the Cameras#hardware-info]]
* _[[Tips for using the Component | EX_Using the Cameras#tips]]_
* [[See Also| EX_Using the Cameras#see-also]]

## General Info / Guide
_Basics of "what you need to know to use the cameras".  (continued in more detail later on)_

## Resources
### ROS API
See the [[API Reference Page | API Reference#cameras]] for information on the ROS Interface to the Cameras.

### Python API (`baxter_interface`)
_Use the ROS API and Packages.  Currently, there is no baxter-specific python interface for the cameras._

### Examples
* [[View Cameras Example | image_view]]  
  - Use this simple ROS program from the command line to view the image stream from a camera.  The example shows you how to use the 'image_view' tool with the Baxter camera topics.
  
### Tools
* [[rviz]] (ROS)
  - The ROS visualizer, rviz, is a great tool for viewing multiple cameras and data streams at once.  You can also use the [[Camera Display Type|rviz---Baxter-Sensor-Displays#Cameras]] to render the view of the (virtual) world from the perspective of one of Baxter's cameras.  
* [[image_view]] (ROS)  
  - A light-weight image viewer for [ROS Images](http://ros.org/doc/api/sensor_msgs/html/msg/Image.html).  Use this tool when you just want a quick, simple method to check the camera view or to save snapshots.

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

