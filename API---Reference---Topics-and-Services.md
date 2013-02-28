# ROS Topic API Reference
## Summary
The main interface to Baxter is through ROS topics and services.  The various topics and message types are listed here by function.  Try using Ctrl+F (command+F) to find interfaces for specific components.
<<!---TODO: fill out summary here--->>

Functionality:
* <a href="#Joints">Joints</a>
* <a href="#Sensors">Sensors</a>
    * <a href="#Accelerometers">Accelerometers</a>
    * <a href="#IR Range">IR Range</a>
    * <a href="#Sonar">Sonar</a>
* <a href="#Inputs and Outputs">Inputs and Outputs</a>
    * <a href="#Navigators">Navigators</a>
    * <a href="#Cuff Buttons">Cuff Buttons</a>
    * <a href="#Lights">Lights</a>
        * <a href="#Lights">LEDs</a>
        * <a href="#Lights">Workspace Lights</a>
    * <a href="#Digital IO">Digital IO</a>
    * <a href="#Analog IO">Analog IO</a>
* <a href="#Cameras">Cameras</a>
* <a href="#End-Effectors">End-Effectors</a>

<<!---TODO: Insert 'Understanding this page' (ids)--->>
***

<!---###START_TOPICS_HERE###--->
[[test reference formatting]]

<h2 id="Joints">Joints</h2>
[[TODO: THESE NEED TO BE UPDATED`]`]

<h2 id="Sensors">Sensors</h2>

<h2 id="Accelerometers">Accelerometers</h2>
Each hand has a 3-axis accelerometer located inside the cuff, in the same plane as the gripper electrical connection header.  The positive z-axis points back 'up' the arm (towards the previous wrist joint, w0).  The positive x-axis points towards the camera, and the y-axis points towards the cuff buttons, using standard [Right-Hand-Rule](http://en.wikipedia.org/wiki/Right-hand_rule) notation.

**Component IDs:**
`left_accelerometer`, `right_accelerometer`  

_Read Linear Acceleration_  
`/robot/accelerometer/<component_id>/state` [`sensor_msgs/Imu`]
+   Acceleration values (in m/s^2) are published under `linear_acceleration` for the x, y, and z axes.  The force of gravity is NOT compensated for.
+   Note: `linear_acceleration` is currently the only valid data in the message.  The sensor_msgs/Imu ROS message type is used for the sake of compatibility and standardization.


<h2 id="IR Range">IR Range</h2>
There are two IR Range sensors on each hand.  The sensor data is published on the tf frame `<side>_hand_range`, and points down the +x axis, as is convention for [rviz](http://ros.org/wiki/rviz/DisplayTypes/Range).

**Component IDs**
`left_hand_range`, `right_hand_range`

_Read Range Sensor Measurements_  
`/robot/range/<component_id>` [`sensor_msgs/Range`]
+   Range is published in meters in the `range` field.
+   When the sensor goes beyond its max range, the invalid value of 65.5350036621(m) is published instead.  Users should check for valid measurements using the `min_range` and `max_range` fields.


<h2 id="Sonar">Sonar</h2>
Mounted in a ring around the head are 12 sonar distance sensors.  There is also a yellow LED around each sensor that, by default, triggers when the corresponding sensor measures a distance below its threshold.  For more information on controlling the lights on Baxter's head, see the [Lights](#Lights) section.

**Component IDs**  
`head_sonar`  

#### Read Sonar 3D Distances (Point Cloud)
The sonar range measurements are published as a set of 3D coordinate points in space around Baxter, called a PointCloud.  This gives a "mapping" of detections in the workspace and is well-suited for occupancy-oriented reasoning in the robot's world.  
_Read Sonar Point Cloud_  
`/robot/sonar/head_sonar/state` [`sensor_msgs/PointCloud`]
+   The PointCloud message takes all the individual sonar range measurements and instead, uses the known locations of the sonar sensors on the robot, to map the readings into 'points' in 3D space that mark the location of detected objects.
+   The points for all incoming, valid, current readings are collected each time and published as an array in the PointCloud message.
    -   Note: the result of this is that each published message contains measurements for only a subset of the sensors, not readings for all 12 sensors every time.
    -   There will be a Point for each _currently active measurement_ - this means a message published at one instant could contain points for only 4 of the sensors, and, also, another instant the published message could contain two points for the same sensor if the sensor had two valid measurements in the last time interval.
+   The `points` field contains the array of the actual 3D Points - one for each current measurement - in terms of the (x,y,z) coordinates for each point, relative to Baxter's `base` tf frame.
+   The `channels` field contains arrays with additional information about each point.  The values in each array map 1:1 to the values at the same indices in the `points` array.
    +   The array with the name `SensorId` lists which physical sensor each point came from.
    +   The array with the name `Distance` lists the original range measurement from that sensor.


<h2 id="Inputs and Outputs">Inputs and Outputs</h2>

<h2 id="Navigators">Navigators</h2>
There are four Navigators on Baxter's body: two on each side of the torso and one on each arm.  Each Navigator is comprised of three push buttons, one of which is also an indexing scroll wheel, and two sets of blue LED lights.

**Component IDs:**
`left_itb`, `right_itb`, `torso_left_itb`, `torso_right_itb`  

#### Navigator Input Buttons
_Read Button States_  
`/robot/itb/<component_id>/state` [`UIMsgs/ITB`]
+   The states of the three push buttons are the first three values in the boolean `buttons[]` array.  A value of 'True' indicates the button is currently pushed down. The order is as follows:
    +   OK_BUTTON (`buttons[0]`):  The circular button in the middle of the Navigator.
    +   CANCEL_BUTTON (`buttons[1]`):  The button 'above' the OK_BUTTON, typically with a 'Back' arrow symbol.
    +   SHOW_BUTTON (`buttons[1]`):  The SHOW_BUTTON, or "Rethink Button", is 'below' the OK_BUTTON, and typically is labeled with the Rethink logo.

_Read Wheel Index_  
`/robot/itb/<component_id>/state` [`UIMsgs/ITB`]
+   The `wheel` field returns an integer between [0-255].  Each physical 'click' of the wheel corresponds to a +/-1 increment.  The value will loop when it goes above or below the bounds.

#### Control Navigator Lights
There are two sets of lights on each Navigator: the 'inner' light ring around the circular OK Button, and the 'outer' oval light ring around the entire Navigator.  Each light is identified by the 'Component ID' of its Navigator followed by `_light_inner` or `_light_outer`.

**Component IDs:**  
Inner Lights: `left_itb_light_inner`, `right_itb_light_inner`, `torso_left_itb_light_inner`, `torso_right_itb_light_inner`  
Outer Lights: `left_itb_light_outer`, `right_itb_light_outer`, `torso_left_itb_light_outer`, `torso_right_itb_light_outer`  

_Turn LEDs On/Off_  
`/robot/digital_io/command` [`baxter_msgs/DigitalOutputCommand`]  
+   name: `<navigator_component_id>_light_inner`, `<navigator_component_id>_light_outer`  
+   value: {True, False}  
    
+   Publish a DigitalOutputCommand message with the component id of the light as the `name` and a `value` of `True` or `False` to turn the LEDs On or Off, respectively.

_Check State of LEDs_  
`/robot/digital_io/<light_component_id>/state` [`MotorControlMsgs/DigitalIOState`]
+   The `state` field will give you the current setting of the LED, ON(1) or OFF(0).


<h2 id="Shoulder Buttons">Shoulder Buttons</h2>
There are two shoulder buttons on the back of the torso, one on each side.  The state of each button is published in a DigitalIOState message under its own topic (DigitalIOState constants: PRESSED==1, UNPRESSED==0).

**Component IDs:**
`left_shoulder_button`, `right_shoulder_button`

_Read Button Pressed_  
`/robot/digital_io/<side>_shoulder_button/state` [`MotorControlMsgs/DigitalIOState`]
+   The integer field `state` will read PRESSED (1) when the button is pressed down, and UNPRESSED (0) otherwise.


<h2 id="Cuff Buttons">Cuff Buttons</h2>
There are two buttons and one touch sensor in the cuff of each hand.  The state of each button is published in a DigitalIOState message under its own topic (DigitalIOState constants: PRESSED==1, UNPRESSED==0).

#### Cuff (Squeeze) Sensor
**Component IDs:**
`left_lower_cuff`, `right_lower_cuff`  

_Read Cuff Squeezed_  
`/robot/digital_io/<side>_lower_cuff/state` [`MotorControlMsgs/DigitalIOState`]
+   Integer `state` will read PRESSED (1) when the cuff sensor is squeezed, and UNPRESSED (0) otherwise.

#### Cuff OK Button
This is the circular button on the cuff.  
**Component IDs:**
`left_lower_button`, `right_lower_button`

_Read OK Button Pressed_  
`/robot/digital_io/<side>_lower_button/state` [`MotorControlMsgs/DigitalIOState`]
+   Integer `state` will read PRESSED (1) when the button is pressed, and UNPRESSED (0) otherwise.

#### Cuff Grasp Button
This is the long, thin button on the cuff.  
**Component IDs:**
`left_upper_button`, `right_upper_button`

_Read Grasp Button Pressed_  
`/robot/digital_io/<side>_upper_button/state` [`MotorControlMsgs/DigitalIOState`]
+   Integer `state` will read PRESSED (1) when the button is pressed, and UNPRESSED (0) otherwise.


<h2 id="Lights">Lights</h2>

    * LEDs
        - Halos (Red, Green)
        - Sonar rings
        - Navigator (inner, outer) x4
    <**TODO: Add the head lights stuff here from the digital IO, sonar?, head?>>

    * Workspace Lights
    <**TODO: Add the workspace lights stuff here from the analog IO>>


<span id="Halo LEDs"> </span>
### (Head) Halo LEDs
The 'Halo' light is the red/green light at the top of Baxter's head.  The Halo is actually two separate lights - one for the red, one for the green - whose intensity levels can be independently controlled and mixed to produce a range of colors.

_Control Light Brightness_  
`/robot/sonar/set_red_level` [`std_msgs/Float32`]  
`/robot/sonar/set_green_level` [`std_msgs/Float32`]
+   Set the brightness level of the red or green light using a value between 0.0 (full off) and 100.0 (full on).

_Read Current Light Levels_  
`/robot/sonar/head_sonar/lights/red_level` [`std_msgs/Float32`]  
`/robot/sonar/head_sonar/lights/green_level` [`std_msgs/Float32`]
+   Brightness ranges from 0.0 (full off) to 100.0 (full on).


<span id="Sonar LED Indicators"> </span>
### Sonar LED Indicators
**<<< TODOOOO >>>**  
_Control Lights_  
`/robot/sonar/set_lights` [`std_msgs/UInt16`]

_State of Lights_  
`/robot/sonar/head_sonar/lights/state` [`std_msgs/UInt16`]


<span id="Navigator LEDs"> </span>
#### Navigator LEDs
_(See also [Navigators](#Navigators))_  
There are two sets of lights on each Navigator: the 'inner' light ring around the circular OK Button, and the 'outer' oval light ring around the entire Navigator.  Each light is identified by the 'Component ID' of its Navigator followed by `_light_inner` or `_light_outer`.

**Component IDs:**  
Inner Lights: `left_itb_light_inner`, `right_itb_light_inner`, `torso_left_itb_light_inner`, `torso_right_itb_light_inner`  
Outer Lights: `left_itb_light_outer`, `right_itb_light_outer`, `torso_left_itb_light_outer`, `torso_right_itb_light_outer`  

_Turn LEDs On/Off_  
`/robot/digital_io/command` [`baxter_msgs/DigitalOutputCommand`]  
+   name: `<navigator_component_id>_light_inner`, `<navigator_component_id>_light_outer`  
+   value: {True, False}  
    
+   Publish a DigitalOutputCommand message with the component id of the light as the `name` and a `value` of `True` or `False` to turn the LEDs On or Off, respectively.

_Check State of LEDs_  
`/robot/digital_io/<light_component_id>/state` [`MotorControlMsgs/DigitalIOState`]
+   The `state` field will give you the current setting of the LED, ON(1) or OFF(0).


<span id="Workspace Lights"> </span>
### Workspace Lights
In the torso is a set of workspace lighting LEDs that can be dimmed on or off.  
**Component IDs:**
`torso_lighting`

_Control Lights_  
`/robot/analog_io/command` [`MotorControlMsgs/AnalogOutputCommand`]
+   name: 
+   value: 
    
+   TODO

_State of Lights_  
`/robot/analog_io/torso_lighting/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
`/robot/analog_io/torso_lighting/value_uint32` [`std_msgs/UInt32`] 1 publisher
+   TODO

<h2 id="Digital IO">Digital IO</h2>
---
#### Control Navigator Lights
There are two sets of lights on each Navigator: the 'inner' light ring around the circular OK Button, and the 'outer' oval light ring around the entire Navigator.  Each light is identified by the 'Component ID' of its Navigator followed by `_light_inner` or `_light_outer`.

**Component IDs:**  
Inner Lights: `left_itb_light_inner`, `right_itb_light_inner`, `torso_left_itb_light_inner`, `torso_right_itb_light_inner`  
Outer Lights: `left_itb_light_outer`, `right_itb_light_outer`, `torso_left_itb_light_outer`, `torso_right_itb_light_outer`  

_Turn LEDs On/Off_  
`/robot/digital_io/command` [`baxter_msgs/DigitalOutputCommand`]  
+   name: `<navigator_component_id>_light_inner`, `<navigator_component_id>_light_outer`  
+   value: {True, False}  
    
+   Publish a DigitalOutputCommand message with the component id of the Output as the `name` and a `value` of `True` or `False` to turn the Output On or Off, respectively.
---
 * `/robot/digital_io/left_blow/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_suck/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_pneumatic/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_blow/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_suck/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_pneumatic/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * 
 * `/robot/digital_io/left_hand_camera_power/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_hand_camera_power/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_camera_power/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/motor_fault_signal/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/head_lcd_auto_config/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/limit_switch_1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/limit_switch_2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/limit_switch_3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_brake/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_brake_sensor/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_digital_input0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_foot_pedal/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_process_sense0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_process_sense1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_safety_stop/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_ui_output0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_ui_output1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_ui_output2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_ui_output3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * 
 * 
 * `/robot/digital_io/left_upper_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_lower_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_lower_cuff/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_upper_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_lower_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_lower_cuff/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * 
 * `/robot/digital_io/right_itb_button1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button_down/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button_left/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button_up/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button_down/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button_up/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button_right/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button_up/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button_down/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button_left/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button_right/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button_up/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button_down/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button_left/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button_right/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button_left/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button_right/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * 
 * `/robot/digital_io/head_red_light/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/head_yellow_light/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/head_green_light/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher



<h2 id="Analog IO">Analog IO</h2>
 * `/robot/analog_io/command` [`MotorControlMsgs/AnalogOutputCommand`] 1 subscriber
 * 
 * `/robot/analog_io/left_hand_range/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/left_hand_range/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * `/robot/analog_io/right_hand_range/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/right_hand_range/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * 
 * `/robot/analog_io/left_vacuum_sensor_analog/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/left_vacuum_sensor_analog/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * `/robot/analog_io/right_vacuum_sensor_analog/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/right_vacuum_sensor_analog/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * 
 * `/robot/analog_io/torso_fan/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/torso_fan/value_uint32` [`std_msgs/UInt32`] 1 publisher


<h2 id="Cameras">Cameras</h2>
[[TODO: THESE NEED TO BE UPDATED`]`]
 * `/cameras/left_hand_camera` [`sensor_msgs/Image`] 1 publisher
 * `/cameras/0` [`sensor_msgs/Image`] 1 publisher
 * `/cameras/right_hand_camera` [`sensor_msgs/Image`] 1 publisher


<h2 id="End-Effectors">End-Effectors</h2>
[[TODO: THESE NEED TO BE UPDATED`]`]

 * `/robot/limb/<side>/accessory/gripper/state` [`MotorControlMsgs/GripperState.msg`]
 * `/robot/limb/<side>/accessory/gripper/identity` [`MotorControlMsgs/GripperIdentity.msg`]
 * `/robot/limb/<side>/accessory/gripper/properties` [`MotorControlMsgs/GripperProperties.msg`]
 * `/robot/limb/<side>/accessory/gripper/set_enabled` [`std_msgs/Bool.msg`]
 * `/robot/limb/<side>/accessory/gripper/set_reverse` [`std_msgs/Bool.msg`]
 * `/robot/limb/<side>/accessory/gripper/command_reset` [`std_msgs/Bool.msg`]
 * `/robot/limb/<side>/accessory/gripper/command_calibrate` [`std_msgs/Empty.msg`]
 * `/robot/limb/<side>/accessory/gripper/command_prepare_to_grip` [`std_msgs/Empty.msg`]
 * `/robot/limb/<side>/accessory/gripper/command_grip` [`std_msgs/Float32.msg`]
 * `/robot/limb/<side>/accessory/gripper/command_release` [`std_msgs/Empty.msg`]
 * `/robot/limb/<side>/accessory/gripper/command_goto` [`std_msgs/Float32.msg`]
 * `/robot/limb/<side>/accessory/gripper/command_stop` [`std_msgs/Empty.msg`]
 * `/robot/limb/<side>/accessory/gripper/command_grip` [`std_msgs/Float32.msg`]
 * `/robot/limb/<side>/accessory/gripper/command_set` [`MotorControlMsgs/GripperCommand.msg`]
 * 
 * 
 * `/robot/accessory_names` [`MotorControlMsgs/StringArray`] 1 publisher
 * `/robot/limb/left/accessory_names` [`MotorControlMsgs/StringArray`] 1 publisher
 * `/robot/limb/right/accessory_names` [`MotorControlMsgs/StringArray`] 1 publisher
 * `/robot/limb/left/accessory/gripper/properties` [`MotorControlMsgs/GripperProperties`] 1 publisher
 * `/robot/limb/right/accessory/gripper/segment` [`MotorControlMsgs/URDFSegment`] 1 publisher
 * `/robot/limb/right/accessory/gripper/properties` [`MotorControlMsgs/GripperProperties`] 1 publisher
 * `/robot/limb/left/accessory/gripper/segment` [`MotorControlMsgs/URDFSegment`] 1 publisher
 * `/robot/limb/right/accessory/gripper/identity` [`MotorControlMsgs/GripperIdentity`] 1 publisher
 * `/robot/limb/left/accessory/gripper/state` [`MotorControlMsgs/GripperState`] 1 publisher
 * `/robot/limb/right/accessory/gripper/state` [`MotorControlMsgs/GripperState`] 1 publisher
 * `/robot/limb/left/accessory/gripper/identity` [`MotorControlMsgs/GripperIdentity`] 1 publisher
 * `/robot/limb/right/accessory/gripper/command_stop` [`std_msgs/Empty`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/command_calibrate` [`std_msgs/Empty`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/command_calibrate` [`std_msgs/Empty`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/command_prepare_to_grip` [`std_msgs/Empty`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/command_set` [`MotorControlMsgs/GripperCommand`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/segment` [`MotorControlMsgs/URDFSegment`] 5 subscribers
 * `/robot/limb/left/accessory/gripper/command_stop` [`std_msgs/Empty`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/set_enabled` [`std_msgs/Bool`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/command_goto` [`std_msgs/Float32`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/command_reset` [`std_msgs/Bool`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/command_prepare_to_grip` [`std_msgs/Empty`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/set_enabled` [`std_msgs/Bool`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/command_release` [`std_msgs/Empty`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/command_release` [`std_msgs/Empty`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/command_goto` [`std_msgs/Float32`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/set_config` [`MotorControlMsgs/GripperConfiguration`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/segment` [`MotorControlMsgs/URDFSegment`] 5 subscribers
 * `/robot/limb/right/accessory/gripper/set_config` [`MotorControlMsgs/GripperConfiguration`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/command_set` [`MotorControlMsgs/GripperCommand`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/command_grip` [`std_msgs/Float32`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/command_grip` [`std_msgs/Float32`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/set_reverse` [`std_msgs/Bool`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/command_reset` [`std_msgs/Bool`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/state` [`MotorControlMsgs/GripperState`] 1 subscriber
 * `/robot/limb/right/accessory/gripper/state` [`MotorControlMsgs/GripperState`] 1 subscriber
 * `/robot/limb/left/accessory/gripper/set_reverse` [`std_msgs/Bool`] 1 subscriber


<!---###END_TOPICS_HERE###--->

***

Component Types:
* analog_io
* digital_io
* accelerometer
* accessory
* (endpoint)
* itb
* range
* sonar

More Complicated Topics:
* Joints (Arms)
* Joints (Head)
* Robot (Enabled) State

Additional (non /robot/) Topics:
* Cameras
* xdisplay

Non-Hardware Component Topics:
* Collision
* Diagnostics
* Robustcontrollers
* (tf)