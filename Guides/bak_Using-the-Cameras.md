# Using the _CAMERAS_

## Overview
There are 3 cameras available on Baxter: one on each hand and one on its head.

* [[Hardware Info / Specs | EX_Using the Cameras#Hardware-Info]]
* [[API Reference | API Reference#cameras]]
  - / code reference
  - / SW reference (as in Glossary, Ref)
* [[Examples | EX_Using the Cameras#examples]]
  - [[View Cameras Example | image_view]]
* [[Tools | EX_Using the Cameras#tools]]
  - [[image_view]]
  - [[rviz]]
* (Demos)
  - [[Webcam-to-Face-Example]]
* (~misc. HowTo’s etc.)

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

## Hardware Info
## (Tutorials)
## Articles

## Tips for using Component
_“Methods”_
- ex: republish

## See Also:  <Related Pages/Topics>
- not subpages, but for instance (for camera): Screen, Images in RSDK

