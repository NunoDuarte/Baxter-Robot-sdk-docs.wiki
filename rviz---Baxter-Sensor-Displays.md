rviz uses Display Types to visualize different types of ROS messages.  This list shows available ROS topics and corresponding Display Types for sensors on Baxter. 

For information on viewing these in rviz, see the guide on [[Adding a Sensor Display|rviz - Adding a Sensor Display]].

* * *


_**Cameras**_
* Topic Name: `/cameras/${side}_hand_camera`
  - Left Hand: `/cameras/left_hand_camera`
  - Right Hand: `/cameras/right_hand_camera`
  - Head: `/cameras/2`
* Display Type: Image

_**Joint States**_ 

via Robot Model
* Topic Name:  `/robot/joint_states`
* Display Type: Robot Model
* Recommended Options:
  - Robot Description: `robot_description`

via TF
* Topic Name:  `/tf`
* Display Type:  TF
* Recommended Options:
  - Disable all links starting with prefix /reference/`

_**Head Sonar**_
* Topic Name:  `/robot/head/sonar/sonar/state`
* Display Type: PointCloud
* Recommended Options:
  - Color Transformer:  Intensity
  - Channel Name:  Distance

_**Hand IR Range Sensors**_
* Topic Name:  `/robot/range/${side}_hand_range`
* Display Type:  Range


