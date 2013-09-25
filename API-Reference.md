# ROS Topic API Reference
## Overview
This page serves as a lookup reference for all the hardware and functionality on the Baxter Research SDK robot. The main interface of the Baxter RSDK is via ROS Topics and Services, which you will find listed and described below along with other core information needed to interface with Baxter.


==========

<table style="vertical-align:top">
<thead>
<th>Robot</th>
<th>Movement</th>
<th>Sensors+</th>
<th>I/O</th>
</thead>
<tbody>
<tr>
<td valign="top">
  <ul>
    <li><b>[[Enabling the Robot|API Reference#enable-robot]]</b></li>
    <li><a href="#wiki-Robot%20Calibration">Robot Calibration</a></li>
    <li><a href="#wiki-Robot%20Description%20(URDF)">Robot Description (URDF)</a></li>
    <li><a href="#wiki-Tuck/Untuck%20Arms">Untuck/Tuck Arms</a></li>
    <li><a href="#wiki-Core%20Dump%20Manager%20(Filesystem)">Core Dump Manager (Filesystem)</a></li>
  </ul>
</td>
<td valign="top">
  <ul>
    <li><a href="#wiki-Joints">Joints</a>
    <ul>
      <li><a href="#wiki-Arm%20Joints">Arm Joints</a></li>
      <li><a href="#wiki-Head%20Joints">Head Joints</a></li>
    </ul>
    </li>
    <li><a href="#wiki-Cartesian">Cartesian (Endpoint State)</a></li>
    <li><a href="#wiki-Grippers%20(End-Effectors)">Grippers (End-Effectors)</a></li>
  </ul>
</td>
<td valign="top">
  <ul>
    <li><a href="#wiki-Sensors">Sensors</a>
      <ul>
        <li><a href="#wiki-Accelerometers">Accelerometers</a></li>
        <li><a href="#wiki-IR%20Range">IR Range</a></li>
        <li><a href="#wiki-Sonar">Sonar</a></li>
      </ul>
    </li>

    <li><a href="#wiki-Cameras">Cameras</a></li>
    <li><a href="#wiki-Screen%20(xdisplay)">LCD Screen (xdisplay)</a></li>

  </ul>
</td>
<td valign="top">
  <ul>
    <li><a href="#wiki-Inputs%20and%20Outputs">Inputs and Outputs</a>
      <ul>
        <li><a href="#wiki-Navigators">Navigators</a></li>
        <li><a href="#wiki-Cuff%20Buttons">Cuff Buttons</a></li>
        <li><a href="#wiki-Lights">LED Lights</a></li>
        <li><a href="#wiki-Digital%20IO">Digital IO</a></li>
        <li><a href="#wiki-Analog%20IO">Analog IO</a></li>
      </ul>
    </li>
  </ul>
</td>

</tr>
</tbody></table>

==========

The organization of this page is by general functionality, then by component, and finally, descriptions of individual ROS Topics and Message Types corresponding to each feature or control of a component.

<!-- BELOW COMMENTED SECTION IS FOR EASY LINK CREATION -->
<!--
* [Enabling the Robot] (#Enable Robot)
* [Robot Calibration] (#Robot Calibration)
* [Tuck/Untuck Arms] (#Tuck/Untuck Arms)
* [Robot Description (URDF)] (#Robot Description (URDF\))
* [Core Dump Manager (Filesystem)] (#Core Dump Manager (Filesystem\))
* [Joints](#Joints)
    * [Arm Joints](#Arm Joints)
    * [Head Joints](#Head Joints)
* [Cartesian (Endpoint State)](#Cartesian)
* [Grippers (End-Effectors)](#Grippers (End-Effectors\))
* [Sensors](#Sensors)
    * [Accelerometers](#Accelerometers)
    * [IR Range](#IR Range)
    * [Sonar](#Sonar)
* [Inputs and Outputs](#Inputs and Outputs)
    * [Navigators](#Navigators)
    * [Cuff Buttons](#Cuff Buttons)
    * [LED Lights](#Lights)
    * [Digital IO](#Digital IO)
    * [Analog IO](#Analog IO)
* [Cameras](#Cameras)
* [LCD Screen (xdisplay)](#Screen (xdisplay\))
-->

_Tip:_ Try using Ctrl+F (command+F) to find interfaces for specific components.  
***

<span id="Enable Robot">&nbsp;</span>
## Enable Robot
Be sure that you 'Enable' the robot before attempting to control any of the motors.  The easiest method for controlling the robot is to use the `enable_robot.py` ROS executable found in the following example.
*   [[Enable Robot Example]]


<span id="Robot Calibration">&nbsp;</span>
## Robot Calibration
There are two levels of calibration that can be run on Baxter to tune the joint state sensors from time to time.  The simpler procedure is Tare, and may be run weekly depending on use. The more thorough procedure is Calibration, which should be run approximately monthly.  The recommended way of running these procedures is using the provided Tools: 
*   [[Tare]]
*   [[Calibration]]

<span id="Tuck/Untuck Arms">&nbsp;</span>
## Tuck/Untuck Arms
A useful configuration for Baxter is the 'shipping pose' (the pose of Baxter's arms upon arrival). This configuration decscribes Baxter's arms tucked into a compact form for ease of movement through doorways etc. The easiest method for tucking/untucking the arms to/from the shipping pose is the example program 'tuck_arms.py' ROS executable:
*   [[Tuck Arms Example]]

<span id="Robot Description (URDF)">&nbsp;</span>
## Robot Description (URDF)
Baxter automatically builds an appropriate URDF (Unified Robot Description Format) on boot and loads it onto the ROS Parameter Server, under the ROS parameter name `/robot_description`.  From here, it is accessible by rviz, tf and other ROS utilities that use the URDF.  If you want to grab a copy of the actual URDF xml file yourself, see the [[How To's|HowTo - Main]].
*   [[Robot Description]]
*   [[Getting the URDF|HowTo - Main]]


<span id="Core Dump Manager (Filesystem)">&nbsp;</span>
## Core Dump Manager (Filesystem)
Use the Core Manager services to remove old core dump files from the robot's harddrive.  
See the [[Core Dump Manager]] wiki page for complete information.

_List Cores Service_  **[ _srv_ ]**  
`/sdk/core_mgr/ls` ([`baxter_msgs/LSCores`][baxter_msgs-LSCores])  
+   _Call:_  
    ```bash
    $ rosservice call /sdk/core_mgr/ls
    ```
    _Returns:_  
    ```bash
    cores: ['<core-file-name-1>', '<core-file-name-2>', ... '<core-file-name-3>']
    ```
+   Returns string of core dump file names in `cores`.
+   Will return an empty array if there are no core dumps currently on the robot.


_Remove Cores Service_  **[ _srv_ ]**  
`/sdk/core_mgr/rm` ([`baxter_msgs/RMCores`][baxter_msgs-RMCores])  
+   _Call:_  
    ```bash
    $ rosservice call /sdk/core_mgr/rm <core-file-name>
    ```
    _Returns:_
    ```bash
    err: <error_number> # 0, for success
    err_str: '<error_string>'
    ```
+   Call this service with the `<core-file-name>` argument set to the name of the core dump file to delete (see List Cores Service above). 
+   Attempts to remove the specified core dump file from the robot's harddrive.
  - If successful: Returns '0' in `err` field.
  - Else: Returns non-zero, integer error-code in `err` field and error information in `err_str` field.
+   From the command line, the file name string can be given as an argument with or without quotes.


###### Example:
```bash
    # List existing core dumps
    $ rosservice call /sdk/core_mgr/ls
    cores: ['core-filename-111', 'core-filename-222']
    # Delete specified core dump
    $ rosservice call /sdk/core_mgr/rm 'core-filename-111'
    err: 0
    err_str: ''
```


<span id="Joints">&nbsp;</span>
- - -
- - -
# Joints
- - -
Baxter has 7 joints (DoF) in each of its two arms and two more joints in its head (side-to-side panning, and binary, up-down nodding).  The control for the head is done separately from the arms; however, you can read the current joint states (position, velocity, and effort) for all the joints on both arms and head by subscribing to one topic:

`/robot/joint_states` ([`sensor_msgs/JointState`][sensor_msgs-JointState])  

where the units for the position of a joint are in (rad), the units of velocity are in (rad/s) and the units of effort in each joint is in (Nm).

The following sections cover the individual joint sensing and control in more detail:
* [Arm Joints](#Arm Joints)
* [Head Joints](#Head Joints)  

<span id="Arm Joints">&nbsp;</span>
## Arm Joints  

**Component IDs:**
`left_e0`, `left_e1`, `left_s0`, `left_s1`, `left_w0`, `left_w1`, `left_w2`, `right_e0`, `right_e1`, `right_s0`, `right_s1`, `right_w0`, `right_w1`, `right_w2`  

### Arm Joint States
`/robot/joint_states` ([`sensor_msgs/JointState`][sensor_msgs-JointState])  
+   `name[i]`: '\<component\_id\>' of `i`-th joint in message value arrays.
+   `position[i]`: position of joint `i` rad
+   `velocity[i]`: velocity of joint `i` in rad/s
+   `effort[i]`: effort applied in joint `i` in Nm

Joint states are published by the `robot_state_publisher` and are updated with information from the sensors for every cycle.

_Set Joint State Publishing Rate_  
`/robot/joint_state_publish_rate` ([`std_msgs/UInt16`][std_msgs-UInt16])  
+   The rate at which the joints are published can be controlled by publishing a frequency on this topic.
+   Default rate is 100Hz; Maximum is 1000Hz.
+   _Note: In current version of SDK (v0.6.0), there is a known bug where high rates will cause many topics to lag and become unresponsive._
&nbsp;&nbsp;

### Arm Joint Control
There are currently two modes for controlling the arms: Position Mode and Velocity Mode.

Alternatively, a joint trajectory action server has been created in support of timestamped joint position trajectories using the ROS standard [joint trajectory action](http://www.ros.org/wiki/joint_trajectory_action).

For more information on joint control, see the following [movement example programs.](https://github.com/RethinkRobotics/sdk-docs/wiki/Example-Programs#movement)

#### Joint Control Mode
Each arm can be in independent control modes by publishing the desired control mode to the topic for the appropriate arm.

#### Position Mode
The first is Position Mode, in which users publish target joint angles for given joints and the internal controller drives the arm to the published angles.

#### Velocity Mode
_**Warning:** Advanced Control Mode._  
In Velocity Control Mode, users publish velocities for given joints and the joints will move at the specified velocity.

_Switching Modes_  
`/robot/limb/<side>/joint_command_mode` ([`baxter_msgs/JointCommandMode`][baxter_msgs-JointCommandMode])  
+   Publish a `JointCommandMode` message to the `joint_command_mode` topic for a given arm to set the arm into the desired control mode.
+   Constants for each mode are defined in the `JointCommandMode` message type.

#### Joint Trajectory Action
The Joint Trajectory Action provides an [ROS action interface](http://www.ros.org/wiki/actionlib) for tracking trajectory execution.

The joint trajectory action server provides an action interface for execution of trajectories requested by the client, known as a *Goal* request. The joint trajectory action server then executes the request trajectory communicating the *Result* response. The actionlib (action server/client interface) package differs from ROS services, simple request/response interface, in that actions allow mid-execution cancellation, they can also provide feedback during execution as to the progress of the Goal request.

_Joint Trajectory Action Server_  
`/sdk/robot/limb/<limb>/follow_joint_trajectory/cancel`
`/sdk/robot/limb/<limb>/follow_joint_trajectory/feedback`
`/sdk/robot/limb/<limb>/follow_joint_trajectory/goal`
`/sdk/robot/limb/<limb>/follow_joint_trajectory/result`
`/sdk/robot/limb/<limb>/follow_joint_trajectory/status`

###### Usage:
```bash
    # Verify that the robot is enabled:
    $ rosrun tools enable_robot.py
    # Start the joint trajectory action server:  
    $ rosrun baxter_interface trajectory_controller.py
```

Please see the [simple joint trajectory example](https://github.com/RethinkRobotics/sdk-docs/wiki/Simple-Joint-trajectory-example) or [joint trajectory playback example](https://github.com/RethinkRobotics/sdk-docs/wiki/Joint-trajectory-playback-example) for examples of creating a client of this action server and requesting a joint trajectory.

#### Parameters:
The joint trajectory action server provides a number of parameters which describe it's behavior during the trajectory execution. These were largely designed to follow [these standards.](http://www.ros.org/wiki/joint_trajectory_action#ROS_API)

**Note:** All of these parameters will be initialized on startup of the trajectory_controller.py if they were not previously specified.
`/rethink_rsdk_joint_trajectory_controller/<joint_name>__kp`
The proportional gain with which the joint trajectory controller will track the commanded trajectory for the specified joint.

`/rethink_rsdk_joint_trajectory_controller/<joint_name>__kd`
The derivative gain with which the joint trajectory controller will track the commanded trajectory for the specified joint.

`/rethink_rsdk_joint_trajectory_controller/<joint_name>__ki`
The integral gain with which the joint trajectory controller will track the commanded trajectory for the specified joint.

`/rethink_rsdk_joint_trajectory_controller/goal_time (double, default: 0.0)`
The amount of time (in seconds) that the controller is permitted to be late to the goal. If goal_time has passed and the controller still has not reached the final position (within the parameters described by `/rethink_rsdk_joint_trajectory_controller/<joint_name>_goal`, then the goal is aborted.

`/rethink_rsdk_joint_trajectory_controller/<joint>_goal (double, default: -1.0)`
The maximum final error for <joint> for the trajectory goal to be considered successful. Negative numbers indicate that there is no constraint. Given in units of joint position (radians). If this constraint is violated, the goal is aborted.

`/rethink_rsdk_joint_trajectory_controller/trajectory (double, default: -1.0)`
The maximum error for <joint> at any point during execution for the trajectory goal to be considered successful. Negative numbers indicate that there is no constraint. Given in units of joint position (radians). If this constraint is violated, the goal is aborted.

***Dynamic Reconfigure GUI*** is suggest for use with ROS Distributions >=Groovy for setting these parameters.
```bash
    # Start the dynamic reconfigure GUI:
    $ rosrun rqt_reconfigure rqt_reconfigure
```
Expand the joint trajectory controller's parameters by choosing `rethink_rsdk_joint_trajectory_controller` from the left menu. Use the sliders/input fields to specify these parameters dynamically.

Alternatively, these parameters can be set  [via a YAML file, command line, or programmatically (rospy, roscpp)](http://www.ros.org/wiki/rosparam#YAML_Format).

### Collision Avoidance
_**Warning:** RETHINK ROBOTICS DISCLAIMS COMPLIANCE BY THE PRODUCTS WITH ANSI, ISO OR OTHER INDUSTRIAL ROBOT SAFETY STANDARDS. RETHINK’S PRODUCTS INCLUDE CERTAIN SAFETY AND/OR COLLISION DETECTION TECHNOLOGY TO PREVENT POSSIBLE INJURY FROM USE OF THE PRODUCTS. THE USER ACKNOWLEDGES THAT HE/SHE HAS THE ABILITY TO DISABLE CERTAIN SAFETY MECHANISMS INCLUDED IN THE PRODUCTS, AND IF DISABLED BY USER, USER ASSUMES ALL RESPONSIBILITY FOR DAMAGE AND OR/HARM CAUSED BY THE PRODUCTS AND AGREES TO INDEMNIFY RETHINK ROBOTICS FROM ALL LIABILITY RELATING TO SUCH DAMAGE OR HARM._  

In certain situations, collision avoidance (forces applied to the joints to avoid self collision) are undesirable.  

_Torso Collision Avoidance_  
`/robot/limb/right/CollisionAvoidance/suppress_body_avoidance` ([`std_msgs/Empty`][std_msgs-Empty]) 
+   To disable torso self collision avoidance, a std_msgs/Empty message must be published at a rate greater than 5 Hz.


For additional information on joint control, see the [[Joint Position Example]], [[Joint Velocity Example|Wobbler Example]], [[Head Movement Example]], and [[MoveIt! Tutorial|MoveIt-Tutorial]].
&nbsp;&nbsp;

<span id="Head Joints">&nbsp;</span>
## Head Joints
#### Head Position and State
The head state topic will give you the current `pan` angle (side-to-side) of the head and report boolean status flags if the robot is currently moving its head or nodding.  _Note: Flags may not report 'true' values until after the first respective movement command is sent._  

**Component IDs:**
`head_nod`, `head_pan` 

_Head State_  
`/sdk/robot/head/head_state` ([`baxter_msgs/HeadState`][baxter_msgs-HeadState])  
+   `pan` field gives you the current angle (radians) of the head.  0 is forward, `-pi/2` to Baxter's right, and `+pi/2` to Baxter's left.
+   `isPanning` and `isNodding` are boolean fields that will switch to True while the robot is executing a command.  _Note: The `isPanning` field is initialized to True upon startup and will update thereafter._


_Head (Joint) State_  
`/robot/joint_states` ([`sensor_msgs/JointState`][sensor_msgs-JointState])  
+   The position of the head may also be determined from the `joint_state` message.  _Note: The 'nod' joint will never update, as it is only a binary state._  

#### Head Movement Control
_Pan Head_  
`/sdk/robot/head/command_head_pan` ([`baxter_msgs/HeadPanCommand`][baxter_msgs-HeadPanCommand])  
+   `target` sets the target angle.  0.0 is straight ahead.
+   `speed` is an integer from [0-100], 100 = max speed.
+   Setting an angle in the command_head_pan topic does not gurantee the head will get to that position.  There is a small deband around the reference angle around the order of +/- 0.12 radians.

_Nod Head_  
`/robot/head/command_head_nod` ([`std_msgs/Bool`][std_msgs-Bool])  
+   Send True to nod!

  
###### Example:
```bash
    # Check head position/state:  
    $ rostopic echo /sdk/robot/head/head_state
    # Move (pan) head side-to-side:  
    $ rostopic pub /sdk/robot/head/command_head_pan baxter_msgs/HeadPanCommand -- 0.0 100
    # Make head nod up-down:  
    $ rostopic pub /robot/head/command_head_nod std_msgs/Bool True
```

- - -
- - -
<span id="Cartesian">&nbsp;</span>
## Cartesian (Endpoint State)
---
Published at 100 Hz, the endpoint state topic provides the current Cartesian Position, Velocity and Effort at the endpoint for either limb.

#### Endpoint State
_Endpoint State_  
`/sdk/robot/limb/<side>/endpoint/state` ([`baxter_msgs/EndpointState`][baxter_msgs-EndpointState]) 
+   The endpoint state message provides the current `position/orientation pose`, `linear/angular velocity`, and `force/torque effort` of the robot end-effector at 100 Hz. Pose is in Meters, Velocity in m/s, Effort in Nm.

- - -
- - -
<span id="Grippers (End-Effectors)">&nbsp;</span>
## Grippers (End-Effectors)
---
Before using an End-Effector, or Gripper, you must first send the calibration command. You can check whether the gripper has been calibrated yet by echoing on the gripper state topic for that hand.  Once calibrated, grippers can be controlled using the simplified command_grip and command_release topics, or using the more direct command_set topic.

For more information on using the grippers, see the [[Gripper Example Program|Gripper Example]].  

#### Gripper Configuration
_Calibrate Gripper_  
`/robot/limb/<side>/accessory/gripper/command_calibrate` ([`std_msgs/Empty`][std_msgs-Empty])  
+   Publish an Empty message to calibrate a new gripper. Gripper should open and close once.
+   The `calibrated` field of the gripper state topic will also update to '1' after successful calibration.
+   Once calibrated, the gripper will not calibrate again unless the command_reset message is sent, or the robot is restarted.

_Reset Gripper_  
`/robot/limb/<side>/accessory/gripper/command_reset` ([`std_msgs/Bool`][std_msgs-Bool])  
+   Publish a value of True to reset the gripper state.
+   The `calibrated` field of the gripper state message will reset to '0'.

#### Gripper State
_Gripper State_  
`/sdk/robot/limb/<side>/accessory/gripper/state` ([`baxter_msgs/GripperState`][baxter_msgs-GripperState])  
+   The `calibrated` field must be true (1) before you can control the gripper.  Use the command_calibrate topic to calibrate the gripper.
+   The gripper state message will also give you the current `position`, `force`, and if the gripper is current `moving`.  Position is from [0.0-100.0] [close-open].

#### Simple Gripper Control
_Simple Gripper Close_  
`/robot/limb/<side>/accessory/gripper/command_grip` ([`std_msgs/Float32`][std_msgs-Float32])  
+   Publish a target percent to close to that position.  Position is from [0.0-100.0] [close-open].
+   You must publish on command_release to open the gripper before you can publish a new close position using this topic.

_Simple Gripper Open_  
`/robot/limb/<side>/accessory/gripper/command_release` ([`std_msgs/Empty`][std_msgs-Empty])  
+   Publish an Empty message on this topic to open to full 100.0 position.

_Stop Gripper_  
`/robot/limb/<side>/accessory/gripper/command_stop` ([`std_msgs/Empty`][std_msgs-Empty])  
+   Publish on this message to halt the gripper (for instance, mid close).  This command sets the gripper velocity to 0%.

#### Direct Gripper Control
Use this command to control the gripper using velocity or force, or when you want finer control over position.  
_Direct Gripper Control_  
`/sdk/robot/limb/<side>/accessory/gripper/command_set` ([`baxter_msgs/GripperCommand`][baxter_msgs-GripperCommand])  
+   Set a desired gripper position or desired velocity in the GripperCommand message on this topic to command the gripper.


_Additional Gripper State_  
+   `/sdk/robot/limb/<side>/accessory/gripper/identity` ([`baxter_msgs/GripperIdentity`][baxter_msgs-GripperIdentity])  
+   `/sdk/robot/limb/<side>/accessory/gripper/properties` ([`baxter_msgs/GripperProperties`][baxter_msgs-GripperProperties])  

_Additional Gripper Control_  
+   `/robot/limb/<side>/accessory/gripper/command_prepare_to_grip` ([`std_msgs/Empty`][std_msgs-Empty])  
+   `/robot/limb/<side>/accessory/gripper/command_goto` ([`std_msgs/Float32`][std_msgs-Float32])  
+   `/robot/limb/<side>/accessory/gripper/set_reverse` ([`std_msgs/Bool`][std_msgs-Bool])  
+   `/robot/limb/<side>/accessory/gripper/set_enabled` ([`std_msgs/Bool`][std_msgs-Bool])  

- - -
- - -
<span id="Sensors">&nbsp;</span>
# Sensors
---

<span id="Accelerometers">&nbsp;</span>
## Accelerometers
Each hand has a 3-axis accelerometer located inside the cuff, in the same plane as the gripper electrical connection header.  The positive z-axis points back 'up' the arm (towards the previous wrist joint, w0).  The positive x-axis points towards the camera, and the y-axis points towards the cuff buttons, using standard [Right-Hand-Rule](http://en.wikipedia.org/wiki/Right-hand_rule) notation.

**Component IDs:**
`left_accelerometer`, `right_accelerometer`  

_Read Linear Acceleration_  
`/robot/accelerometer/<component_id>/state` ([`sensor_msgs/Imu`][sensor_msgs-Imu])  
+   Acceleration values (in m/s^2) are published under `linear_acceleration` for the x, y, and z axes.  The force of gravity is NOT compensated for.
+   Note: `linear_acceleration` is currently the only valid data in the message.  The sensor_msgs/Imu ROS message type is used for the sake of compatibility and standardization.


<span id="IR Range">&nbsp;</span>
## IR Range
There are two IR Range sensors on each hand.  The sensor data is published on the tf frame `<side>_hand_range`, and points down the +x axis, as is convention for [rviz](http://ros.org/wiki/rviz/DisplayTypes/Range).

**Component IDs:**
`left_hand_range`, `right_hand_range`

_Read Range Sensor Measurements_  
`/robot/range/<component_id>` ([`sensor_msgs/Range`][sensor_msgs-Range])  
+   Range is published in meters in the `range` field.
+   When the sensor goes beyond its max range, the invalid value of 65.5350036621(m) is published instead.  Users should check for valid measurements using the `min_range` and `max_range` fields.


<span id="Sonar">&nbsp;</span>
## Sonar
Mounted in a ring around the head are 12 sonar distance sensors.  There is also a yellow LED around each sensor that, by default, triggers when the corresponding sensor measures a distance below its threshold.  For more information on controlling the lights on Baxter's head, see the [Lights](#Lights) section.

**Component IDs:**  
`head_sonar`  

#### Read Sonar 3D Distances (Point Cloud)
The sonar range measurements are published as a set of 3D coordinate points in space around Baxter, called a PointCloud.  This gives a "mapping" of detections in the workspace and is well-suited for occupancy-oriented reasoning in the robot's world.

_Read Sonar Point Cloud_  
`/robot/sonar/head_sonar/state` ([`sensor_msgs/PointCloud`][sensor_msgs-PointCloud])  
+   The PointCloud message takes all the individual sonar range measurements and instead, uses the known locations of the sonar sensors on the robot, to map the readings into 'points' in 3D space that mark the location of detected objects.
+   The points for all incoming, valid, current readings are collected each time and published as an array in the PointCloud message.
    -   Note: the result of this is that each published message contains measurements for only a subset of the sensors, not readings for all 12 sensors every time.
    -   There will be a Point for each _currently active measurement_ - this means a message published at one instant could contain points for only 4 of the sensors, and, also, another instant the published message could contain two points for the same sensor if the sensor had two valid measurements in the last time interval.
+   The `points` field contains the array of the actual 3D Points - one for each current measurement - in terms of the (x,y,z) coordinates for each point, relative to Baxter's `base` tf frame.
+   The `channels` field contains arrays with additional information about each point.  The values in each array map 1:1 to the values at the same indices in the `points` array.
    +   The array with the name `SensorId` lists which physical sensor each point came from.
    +   The array with the name `Distance` lists the original range measurement from that sensor.


- - -
- - -
<span id="Inputs and Outputs">&nbsp;</span>
# Inputs and Outputs
---

<span id="Navigators">&nbsp;</span>
## Navigators
There are four Navigators on Baxter's body: two on each side of the torso and one on each arm.  Each Navigator is comprised of three push buttons, one of which is also an indexing scroll wheel, and two sets of blue LED lights.

**Component IDs:**
`left_itb`, `right_itb`, `torso_left_itb`, `torso_right_itb`

<span id="Navigator Buttons">&nbsp;</span>
#### Navigator Input Buttons
_Read Button States_  
`/sdk/robot/itb/<component_id>/state` ([`baxter_msgs/ITB`][baxter_msgs-ITB])  
+   The states of the three push buttons are the first three values in the boolean `buttons[]` array.  A value of 'True' indicates the button is currently pushed down. The order is as follows:
    +   OK_BUTTON (`buttons[0]`):  The circular button in the middle of the Navigator.
    +   CANCEL_BUTTON (`buttons[1]`):  The button 'above' the OK_BUTTON, typically with a 'Back' arrow symbol.
    +   SHOW_BUTTON (`buttons[2]`):  The SHOW_BUTTON, or "Rethink Button", is 'below' the OK_BUTTON, and typically is labeled with the Rethink logo.

_Read Wheel Index_  
`/sdk/robot/itb/<component_id>/state` ([`baxter_msgs/ITB`][baxter_msgs-ITB])  
+   The `wheel` field returns an integer between [0-255].  Each physical 'click' of the wheel corresponds to a +/-1 increment.  The value will loop when it goes above or below the bounds.  

<span id="Navigator Lights">&nbsp;</span>
#### Control Navigator Lights
There are two sets of lights on each Navigator: the 'inner' light ring around the circular OK Button, and the 'outer' oval light ring around the entire Navigator.  Each light is identified by the 'Component ID' of its Navigator followed by `_light_inner` or `_light_outer`.

**Component IDs:**  
Inner Lights: `left_itb_light_inner`, `right_itb_light_inner`, `torso_left_itb_light_inner`, `torso_right_itb_light_inner`  
Outer Lights: `left_itb_light_outer`, `right_itb_light_outer`, `torso_left_itb_light_outer`, `torso_right_itb_light_outer`  

_Turn LEDs On/Off_  
`/sdk/robot/digital_io/command` ([`baxter_msgs/DigitalOutputCommand`][baxter_msgs-DigitalOutputCommand])  
+   name: `<navigator_component_id>_light_inner`, `<navigator_component_id>_light_outer`  
+   value: {True, False}  
    
+   Publish a DigitalOutputCommand message with the component id of the light as the `name` and a `value` of `True` or `False` to turn the LEDs On or Off, respectively.

_Check State of LEDs_  
`/sdk/robot/digital_io/<light_component_id>/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  
+   The `state` field will give you the current setting of the LED, ON(1) or OFF(0).


<span id="Shoulder Buttons">&nbsp;</span>
## Shoulder Buttons
There are two shoulder buttons on the back of the torso, one on each side.  The state of each button is published in a DigitalIOState message under its own topic (DigitalIOState constants: PRESSED==1, UNPRESSED==0).

**Component IDs:**
`left_shoulder_button`, `right_shoulder_button`

_Read Button Pressed_  
`/sdk/robot/digital_io/<side>_shoulder_button/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  
+   The integer field `state` will read PRESSED (1) when the button is pressed down, and UNPRESSED (0) otherwise.


<span id="Cuff Buttons">&nbsp;</span>
## Cuff Buttons
There are two buttons and one touch sensor in the cuff of each hand.  The state of each button is published in a DigitalIOState message under its own topic (DigitalIOState constants: PRESSED==1, UNPRESSED==0).

#### Cuff (Squeeze) Sensor
**Component IDs:**
`left_lower_cuff`, `right_lower_cuff`  

_Read Cuff Squeezed_  
`/sdk/robot/digital_io/<side>_lower_cuff/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  
+   Integer `state` will read PRESSED (1) when the cuff sensor is squeezed, and UNPRESSED (0) otherwise.

#### Cuff OK Button
This is the circular button on the cuff.  
**Component IDs:**
`left_lower_button`, `right_lower_button`

_Read OK Button Pressed_  
`/sdk/robot/digital_io/<side>_lower_button/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  
+   Integer `state` will read PRESSED (1) when the button is pressed, and UNPRESSED (0) otherwise.

#### Cuff Grasp Button
This is the long, thin button on the cuff.  
**Component IDs:**
`left_upper_button`, `right_upper_button`

_Read Grasp Button Pressed_  
`/sdk/robot/digital_io/<side>_upper_button/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  
+   Integer `state` will read PRESSED (1) when the button is pressed, and UNPRESSED (0) otherwise.


<span id="Lights">&nbsp;</span>
## Lights 
* LEDs <span id="LEDs">&nbsp;</span>
  - [Head Halo (Red, Green)](#Halo LEDs)
  - [Sonar Rings (Yellow)](#Sonar LED Indicators)
  - [Navigator LEDs (inner, outer)](#Navigator Lights)

<span id="Halo LEDs">&nbsp;</span>
## (Head) Halo LEDs
The 'Halo' light is the red/green light at the top of Baxter's head.  The Halo is actually two separate lights - one for the red, one for the green - whose intensity levels can be independently controlled and mixed to produce a range of colors.

_Control Light Brightness_  
`/robot/sonar/set_red_level` ([`std_msgs/Float32`][std_msgs-Float32])  
`/robot/sonar/set_green_level` ([`std_msgs/Float32`][std_msgs-Float32])  
+   Set the brightness level of the red or green light using a value between 0.0 (full off) and 100.0 (full on).

_Read Current Light Levels_  
`/robot/sonar/head_sonar/lights/red_level` ([`std_msgs/Float32`][std_msgs-Float32])  
`/robot/sonar/head_sonar/lights/green_level` ([`std_msgs/Float32`][std_msgs-Float32])  
+   Brightness ranges from 0.0 (full off) to 100.0 (full on).


<span id="Sonar LED Indicators">&nbsp;</span>
## Sonar LED Indicators
The yellow LEDs surrounding each sonar sensor on the head default to automatically being turned on or off when something enters/leaves the respective sensor's range.  This behavior can be overridden by publishing on the control topic below.  The published value should be the bit-wise OR of the desired mode and state for the 12 individual LEDs.  The two modes are Normal (sensor-based) operation, and Manual Override.  See the definitions below.  **Note:** Make sure you constantly publish the values at rate of at least 100Hz or the LEDs will timeout and revert to Normal operation.

To set the LEDs, pick one of the 'Mode's and OR it with any of the individual LED States desired:
```
    # Mode
    DEFAULT_BEHAVIOR = 0x0000;
    OVERRIDE_ENABLE  = 0x8000;
    # States
    ALL_LIGHTS_OFF   = 0x8000;
    ALL_LIGHTS_ON    = 0x0fff;
    LED_0_ON     0x0001
    LED_1_ON     0x0002
    LED_2_ON     0x0004
    LED_3_ON     0x0008
    LED_4_ON     0x0010
    LED_5_ON     0x0020
    LED_6_ON     0x0040
    LED_7_ON     0x0080
    LED_8_ON     0x0100
    LED_9_ON     0x0200
    LED_10_ON    0x0400
    LED_11_ON    0x0800
    LED_ALL_ON   0x8FFF
    LED_ALL_OFF  0x8000
```

_Control Lights_  
`/robot/sonar/set_lights` ([`std_msgs/UInt16`][std_msgs-UInt16])  
+   If bit 15 is zero, LEDs are controlled locally by Sonar.
+   Set bit 15 to enable overrides, bits 0-11 to control individual channel LEDs.
+   To use these flags, OR the OVERRIDE_ENABLE flag with the desired x_ON flags.

_State of Lights_  
`/robot/sonar/head_sonar/lights/state` ([`std_msgs/UInt16`][std_msgs-UInt16])  
&nbsp;&nbsp;

<span id="Navigator LEDs">&nbsp;</span>
## Navigator LEDs
_(See: [Navigator Lights](#Navigator Lights))_  


- - -
- - -
<span id="Digital IO">&nbsp;</span>
## Digital IO
---
_Read Digital Input State_  
`/sdk/robot/digital_io/<component_id>/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  
+   `state`: field will be 0 (for True, Pressed, On) or 1 (for False, Released, Off).  If the component is an output, then the `state` field will be the current setting of the output.
+   `isInputOnly`: field tells you if the component is an input (sensor) only, and cannot output (not a light, actuator, nor indicator).

_Control Digital Output_  
`/sdk/robot/digital_io/command` ([`baxter_msgs/DigitalOutputCommand`][baxter_msgs-DigitalOutputCommand])  
+   name: `<component_id>`
+   value: {True, False}
    
+   Publish a DigitalOutputCommand message with the component id of the Output as the `name` and a `value` of `True` or `False` to turn the Output On or Off, respectively.

**All Digital Component IDs:**  
_Outputs:_  
Inner Lights: `left_itb_light_inner`, `right_itb_light_inner`, `torso_left_itb_light_inner`, `torso_right_itb_light_inner`  
Outer Lights: `left_itb_light_outer`, `right_itb_light_outer`, `torso_left_itb_light_outer`, `torso_right_itb_light_outer`  
Configure Valves: `left_blow`, `right_blow`, `left_suck`, `right_suck`  
Actuate Pneumatics: `left_pneumatic`, `right_pneumatic`  
Camera Power: `left_hand_camera_power`, `right_hand_camera_power`, `torso_camera_power`  

_Inputs:_  
Back Shoulder Buttons: `left_shoulder_button`, `right_shoulder_button`  
Cuff (Squeeze) Sensor: `left_lower_cuff`, `right_lower_cuff`  
Cuff OK Button: `left_lower_button`, `right_lower_button`  
Cuff Grasp Button: `left_upper_button`, `right_upper_button`  

---

### Pneumatics
Baxter is equipped with a pneumatic valve system that can be controlled independently on the left and right sides and fed to proper grippers for suction-based picking.
&nbsp;&nbsp;

#### Configure Valves
_Blow_  
**Component IDs:**
`left_blow`, `right_blow`  
`/sdk/robot/digital_io/<side>_blow/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  
+   Use to switch on/off the suck *valve* -- (does not activate suction).
+   Use this setting to grip objects in most cases.

_Suck_  
**Component IDs:**
`left_suck`, `right_suck`  
`/sdk/robot/digital_io/<side>_suck/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  
+   Use to switch off the blow *valve* -- (does not activate suction).
+   Use this setting to release objects in most cases.

#### Actuate Pneumatics
_Turn On/Off Pneumatic Pressure/Airflow_  
**Component IDs:**
`left_pneumatic`, `right_pneumatic`  
`/sdk/robot/digital_io/<side>_pneumatic/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  
+   This is how to use the pneumatic message.
+   (it seems to turn on the suction)

### Camera Power
**Component IDs:**
`left_hand_camera_power`, `right_hand_camera_power`, `torso_camera_power`  
`/sdk/robot/digital_io/<location>_camera_power/state` ([`baxter_msgs/DigitalIOState`][baxter_msgs-DigitalIOState])  

- - -
- - -
<span id="Analog IO">&nbsp;</span>
## Analog IO
---

_(Analog) Input State_  
`/sdk/robot/analog_io/<component_id>/state` ([`baxter_msgs/AnalogIOState`][baxter_msgs-AnalogIOState])  
+ `value`: is an integer often either rounded up from the hundreds decimal place or going from [0-100]  

_(Analog) Output Control_  
`/sdk/robot/analog_io/command` ([`baxter_msgs/AnalogOutputCommand`][baxter_msgs-AnalogOutputCommand])  
+   name: `<component_id>`
+   value: [0-65535] - (uint16)
    
+   Publish a AnalogOutputCommand message with the component id of the Output as the `name` and a uint16 `value` from [0-65535].

**All Analog Component IDs:**  
_Outputs:_  
Workspace Lights: `torso_lighting`  
Torso Fan: `torso_fan`  

_Inputs:_  
(Analog) Raw IR Range Values: `left_hand_range`, `right_hand_range`  
Vacuum Sensor: `left_vacuum_sensor_analog`, `right_vacuum_sensor_analog`  

---

#### Torso Fan
**Component IDs:**
`torso_fan`  
_Control Fan Speed_  
`/sdk/robot/analog_io/command` ([`baxter_msgs/AnalogOutputCommand`][baxter_msgs-AnalogOutputCommand])  
+   value: [0-100] power to the fan:
   - (0 = Auto, 1 = Off, 100 = Full-on)
   - Auto: Automatic control by hardware, based on torso board heatsink.
&nbsp;&nbsp;  

_Fan State_  
`/sdk/robot/analog_io/torso_fan/state` ([`baxter_msgs/AnalogIOState`][baxter_msgs-AnalogIOState])  
+ `value`: Current fan setting [0.0-100.0]
&nbsp;&nbsp;

#### (Analog) Raw IR Range Values
Values are shifted by 3 decimal points (essentially in mm).  
**Component IDs:**
`left_hand_range`, `right_hand_range`  

_Standard Integer Value_  
`/robot/analog_io/<side>_hand_range/value_uint32` ([`std_msgs/UInt32`][std_msgs-UInt32])  
_Analog Stamped State_  
`/sdk/robot/analog_io/<side>_hand_range/state` ([`baxter_msgs/AnalogIOState`][baxter_msgs-AnalogIOState])  

#### Vacuum Sensor
**Component IDs:**
`left_vacuum_sensor_analog`, `right_vacuum_sensor_analog`  
_Standard Integer Value_  
`/robot/analog_io/<side>_vacuum_sensor_analog/value_uint32` ([`std_msgs/UInt32`][std_msgs-UInt32])  
_Analog Stamped State_  
`/sdk/robot/analog_io/<side>_vacuum_sensor_analog/state` ([`baxter_msgs/AnalogIOState`][baxter_msgs-AnalogIOState])  
&nbsp;&nbsp;


- - -
- - -
<span id="Cameras">&nbsp;</span>
## Cameras
---
You can access Baxter's two hand cameras and the head camera using the standard ROS image types and image_transport mechanism listed below.  You can use the ROS Services to open, close, and configure each of the cameras.  See the [[Camera Control Example]] and [[Using the Cameras]] for more information on using the cameras.  Useful tools for using cameras in ROS include [[rviz]] and the [[image_view]] program.  
**IMPORTANT:** You can only have two cameras open at a time at standard resolutions, due to bandwidth limitations.  The hand cameras are opened by default at boot-time, 

**Component IDs:**
`left_hand_camera`, `right_hand_camera`, `head_camera`  

#### Camera Published Topics
_Raw Image_  
`/cameras/<component_id>/image` ([`sensor_msgs/Image`][sensor_msgs-Image])  

_Camera Intrinsics_  
`/cameras/<component_id>/camera_info` ([`sensor_msgs/CameraInfo`][sensor_msgs-CameraInfo])  

_Standardized Camera Intrinsics_  
`/cameras/<component_id>/camera_info_std` ([`sensor_msgs/CameraInfo`][sensor_msgs-CameraInfo])  

#### Camera Control Services
_List Cameras Service_  **[ _srv_ ]**  
`/cameras/list` ([`baxter_msgs/ListCameras`][baxter_msgs-ListCameras])  
+   _Call:_  
    ```bash
    $ rosservice call /cameras/list
    ```
    _Returns:_  
    ```bash
    cameras: ['<camera_name-1>', ... '<camera_name-n>']
    ```
+   Returns list of camera names.

_Close Camera_  **[ _srv_ ]**  
`/cameras/close` ([`baxter_msgs/CloseCamera`][baxter_msgs-CloseCamera])  
+   _Call:_  
    ```bash
    $ rosservice call /cameras/close <camera_name>
    ```
    _Returns:_
    ```bash
    err: <error_number> # 0, for success
    ```
+   Call this service with the `<camera_name>` argument set to the name of the camera to close (see List Cameras Service above). 
+   Closes the specified camera.
  - If successful: Returns '0' in `err` field.
  - Else: Returns non-zero, integer error-code in `err` field.
+   From the command line, the camera name string can be given as an argument with or without quotes.

_Open Camera_  **[ _srv_ ]**  
`/cameras/open` ([`baxter_msgs/OpenCamera`][baxter_msgs-OpenCamera])  
+   _Call:_  
    ```bash
    $ rosservice call /cameras/open '{name: <camera_name>, settings: {<optional settings>}}''
    ```
    _Returns:_
    ```bash
    err: <error_number> # 0, for success
    ```
+   Call this service with at least the `name:` field set to `<camera_name>` (see List Cameras Service above). 
+   Opens the specified camera, with the optional `settings` parameters if given (see service type for more info on options).
  - If successful: Returns '0' in `err` field.
  - Else: Returns non-zero, integer error-code in `err` field.
+   From the command line, the camera name string can be given as an argument with or without quotes.
+   Currently available resolutions are: MODES = [(1280, 800); (960, 600); (640, 400); (480, 300); (384, 240); (320, 200)]  


###### Example:
```bash
    # List available cameras
    $ rosservice call /cameras/list
    cameras: ['head_camera', 'left_hand_camera', 'right_hand_camera']
    # Close open camera
    $ rosservice call /cameras/close left_hand_camera
    err: 0
    # Open head camera with optional resolution
    $ rosservice call /cameras/open '{name: right_hand_camera, settings: {width: 960, height: 600 }}'
    err: 0
    # View now open camera topics
    $ rostopic list /cameras
    /cameras/head_camera/camera_info
    /cameras/head_camera/camera_info_std
    /cameras/head_camera/image
    /cameras/right_hand_camera/camera_info
    /cameras/right_hand_camera/camera_info_std
    /cameras/right_hand_camera/image  
```


- - -
- - -
<span id="Screen (xdisplay)">&nbsp;</span>
## Screen (xdisplay)
---
Images can be displayed on Baxter's LCD screen by publishing the image data as a ROS `sensor_msgs/Image`.  

_Display Image_  
`/sdk/xdisplay` ([`sensor_msgs/Image`][sensor_msgs-Image])  
+   Publish image data as a [ROS Image message](http://ros.org/wiki/sensor_msgs) to update the display.
+   The screen resolution is 1024 x 600.  Images smaller than this will appear in the top-left corner.  
+   There are dedicated ROS packages for working with and sending ROS Image messages, including [image_transport](http://ros.org/wiki/image_transport) and [image_pipeline](http://ros.org/wiki/image_pipeline).  
+   Useful tools for working with images in ROS include [[image_view]] and [republish](http://ros.org/wiki/image_transport#republish). Also see [camera_drivers](http://ros.org/wiki/camera_drivers) for assistance working with your own cameras.


For more information on displaying images to Baxter's LCD screen, see the [[Display Image Example]].


***

***

<span id="Links">&nbsp;</span>
[baxter_msgs-AnalogIOState]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/AnalogIOState.msg>
[baxter_msgs-AnalogIOStates]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/AnalogIOStates.msg>
[baxter_msgs-AnalogOutputCommand]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/AnalogOutputCommand.msg>
[baxter_msgs-AssemblyState]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/AssemblyState.msg>
[baxter_msgs-CalibrateArmEnable]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/CalibrateArmEnable.msg>
[baxter_msgs-DigitalIOState]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/DigitalIOState.msg>
[baxter_msgs-DigitalIOStates]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/DigitalIOStates.msg>
[baxter_msgs-DigitalOutputCommand]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/DigitalOutputCommand.msg>
[baxter_msgs-GripperCommand]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/GripperCommand.msg>
[baxter_msgs-GripperIdentity]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/GripperIdentity.msg>
[baxter_msgs-GripperProperties]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/GripperProperties.msg>
[baxter_msgs-GripperState]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/GripperState.msg>
[baxter_msgs-HeadPanCommand]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/HeadPanCommand.msg>
[baxter_msgs-HeadState]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/HeadState.msg>
[baxter_msgs-ITB]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/ITB.msg>
[baxter_msgs-ITBStates]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/ITBStates.msg>
[baxter_msgs-JointCommandMode0]: </RethinkRobotics/sdk-docs/wiki/api/doc/baxter_msgs/html/classbaxter__msgs_1_1JointCommandMode.html>
[baxter_msgs-JointCommandMode1]: </RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/JointCommandMode.msg>
[baxter_msgs-JointCommandMode]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/JointCommandMode.msg>
[baxter_msgs-JointPositions]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/JointPositions.msg>
[baxter_msgs-JointTorques]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/JointTorques.msg>
[baxter_msgs-JointVelocities]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/JointVelocities.msg>
[baxter_msgs-LSCores]: <http://github.com/RethinkRobotics/sdk-examples/blob/development/baxter/baxter_msgs/srv/LSCores.srv>
[baxter_msgs-RMCores]: <http://github.com/RethinkRobotics/sdk-examples/blob/development/baxter/baxter_msgs/srv/RMCores.srv>
[baxter_msgs-RobustControllerStatus]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/RobustControllerStatus.msg>
[baxter_msgs-TareData]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/TareData.msg>
[baxter_msgs-TareEnable]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/msg/TareEnable.msg>
[baxter_msgs-EndpointState]: <http://github.com/RethinkRobotics/sdk-examples/blob/development/baxter/baxter_msgs/msg/EndpointState.msg>
[baxter_msgs-ListCameras]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/srv/ListCameras.srv>
[baxter_msgs-CloseCamera]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/srv/CloseCamera.srv>
[baxter_msgs-OpenCamera]: <http://github.com/RethinkRobotics/sdk-examples/blob/master/baxter/baxter_msgs/srv/OpenCamera.srv>

[sensor_msgs-JointState]: http://www.ros.org/doc/api/sensor_msgs/html/msg/JointState.html
[sensor_msgs-Imu]: http://www.ros.org/doc/api/sensor_msgs/html/msg/Imu.html
[sensor_msgs-Range]: http://www.ros.org/doc/api/sensor_msgs/html/msg/Range.html
[sensor_msgs-PointCloud]: http://www.ros.org/doc/api/sensor_msgs/html/msg/PointCloud.html
[sensor_msgs-Image]: http://www.ros.org/doc/api/sensor_msgs/html/msg/Image.html
[sensor_msgs-CameraInfo]: http://www.ros.org/doc/api/sensor_msgs/html/msg/CameraInfo.html
[std_msgs-Bool]: http://www.ros.org/doc/api/std_msgs/html/msg/Bool.html
[std_msgs-UInt16]: http://www.ros.org/doc/api/std_msgs/html/msg/UInt16.html
[std_msgs-UInt32]: http://www.ros.org/doc/api/std_msgs/html/msg/UInt32.html
[std_msgs-Float32]: http://www.ros.org/doc/api/std_msgs/html/msg/Float32.html
[std_msgs-Empty]: http://www.ros.org/doc/api/std_msgs/html/msg/Empty.html