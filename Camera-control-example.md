# Camera Control Example
## Summary
Open, display and close each of the three available cameras [left_hand_camera, right_hand_camera, head_camera] with various settings.

* [[Quickstart|Camera control example#quickstart]]
* [[Overview|Camera control example#overview]]
* [[Interfaces|Camera control example#interfaces]]
  - [[ROS APIs|Camera control example#ros-apis]]
  - [[baxter_interface APIs|Camera control example#baxter_interface-APIs]]
* [[Troubleshooting|Camera control example#troubleshooting]]

## Quickstart
Close all currently open cameras from an [[RSDK terminal session|RSDK shell]], ex:
```bash
    $ rosrun input_output camera_control.py -c left_hand_camera
    $ rosrun input_output camera_control.py -c right_hand_camera
    $ rosrun input_output camera_control.py -c head_camera
```
Open the left_hand_camera at the maximum frame height and width, ex:
```bash
    $ rosrun input_output camera_control.py -o left_hand_camera -r 1280x800
```
View the camera feed, ex:
```bash
    $ rosrun image_view image_view image:=/cameras/left_hand_camera/image
```
The left_hand_camera will then be displayed using the image_view tool.

## Overview
There are three cameras available local to Baxter. A single camera is located in either Baxter's hands, the 'left_hand_camera' and the 'right_hand_camera'. A third camera is available on Baxter's head, described as 'head_camera'. This example shows usage for listing available cameras, opening each of the three cameras with various parameters, and closing the cameras.

For more information on Baxter's cameras, see [[Using the Cameras]].

## Usage
_See the camera controller's usage on the command line by passing camera_controller.py the `-h`, help argument:_
```bash
    $ rosrun input_output camera_control.py -h
```

**Usage:**
```bash
camera_control.py [-h] [-o CAMERA] [-c CAMERA] [-r RESOLUTION XxY] [-l]
```

_Optional Arguments_  
  `-h, --help  `                This screen
  `-o, --open [CAMERA] `        Open specified camera
  `-c, --close [CAMERA]  `      Close specified camera
  `-r, --resolution [X]x[Y] `   Set camera resolution
  `-l, --list `                 List available cameras

## Interfaces
### ROS APIs
_See the [[API Reference|API Reference#cameras]] page for details._ 
* List Available Cameras Service: `/cameras/list`
* Open a Specified Camera Service : `/cameras/open {name: <camera_name>, settings: {<optional settings>}}`
* Close a Specified Camera Service: `/cameras/close <camera_name>`

### baxter_interface APIs
* CameraController class: `camera.py`

## Troubleshooting
For common issues specific to using the camera control example with Baxter, check out the [[Troubleshooting|Examples - Troubleshooting]] page.