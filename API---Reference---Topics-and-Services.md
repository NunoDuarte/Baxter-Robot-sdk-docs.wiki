# ROS Topic API Reference
## Summary
The main interface to Baxter is through ROS topics and services.  The various topics and message types are listed here by function.  Try using Ctrl+F (command+F) to find interfaces for specific components.
<<!---TODO: fill out summary here--->>

Functionality:
* Joints
* Sensors
    * Accelerometers
    * IR Range
    * Sonar
* Inputs and Outputs
    * Navigators
    * Cuff Buttons
    * Lights
        * LEDs
        * Workspace Lights
    * Digital IO
    * Analog IO
* Cameras
* End-Effectors

<<!---TODO: Insert 'Understanding this page' (ids)--->>
***

<!---###START_TOPICS_HERE###--->
[[test_reference_formatting]]

## Joints
[[TODO: THESE NEED TO BE UPDATED`]`]

## Sensors

### Accelerometers
**Component IDs**  
`left_accelerometer`, `right_accelerometer`  
**Published Topics**  

`/robot/accelerometer/<component_id>/state` [`sensor_msgs/Imu`]  
  <dfn>Acceleration values by axis.</dfn>

`/robot/accelerometer/<component_id>/state` [`sensor_msgs/Imu`]
* Acceleration values by axis.

*   `/robot/accelerometer/<component_id>/state` [`sensor_msgs/Imu`]  
    Acceleration values by axis.
* `/robot/accelerometer/<component_id>/state` [`sensor_msgs/Imu`]
   + Acceleration values by axis.  

* `/robot/accelerometer_states` [`MotorControlMsgs/AccelerometerStates`]  
* `/robot/accelerometer_names` [`MotorControlMsgs/StringArray`]  

<dl>
  <p>`/robot/accelerometer/<component_id>/state`</p> [`sensor_msgs/Imu`]
  <dd>State of the accelerometer. </dd>
  <dt>Acclerometer State</dt>
  <dd>White cold drink</dd>
</dl>

### IR Range
**Component IDs**  
`left_hand_range`, `right_hand_range`  
**Published Topics**
 * `/robot/range/<component_id>` [`sensor_msgs/Range`]
 * `/robot/range_names` [`MotorControlMsgs/StringArray`]

### Sonar
**Component IDs**  
`head_sonar`  
**Published Topics**
 * `/robot/sonar/head_sonar/state` [`sensor_msgs/PointCloud`]
 * `/robot/sonar/head_sonar/lights/state` [`std_msgs/UInt16`]
 * `/robot/sonar/head_sonar/lights/red_level` [`std_msgs/Float32`]
 * `/robot/sonar/head_sonar/lights/green_level` [`std_msgs/Float32`]
 * `/robot/sonar_names` [`MotorControlMsgs/StringArray`]
 * `/robot/sonar_states` [`MotorControlMsgs/SonarStates`]
**Subscribed Topics**
 * `/robot/sonar/set_red_level` [`std_msgs/Float32`]
 * `/robot/sonar/set_green_level` [`std_msgs/Float32`]
 * `/robot/sonar/set_lights` [`std_msgs/UInt16`]


## Inputs and Outputs

### Navigators
 * `/robot/itb/right_itb/state` [`UIMsgs/ITB`] 1 publisher
 * `/robot/itb/left_itb/state` [`UIMsgs/ITB`] 1 publisher
 * `/robot/itb/torso_left_itb/state` [`UIMsgs/ITB`] 1 publisher
 * `/robot/itb_names` [`MotorControlMsgs/StringArray`] 1 publisher
 * `/robot/itb_states` [`UIMsgs/ITBStates`] 1 publisher
 * `/robot/itb/torso_right_itb/state` [`UIMsgs/ITB`] 1 publisher

### Cuff Buttons
<**TODO: Add the cuff stuff here from the digital IO>>
 * `/robot/assembly/<id_side>/digital_io/lower_cuff/state` [`MotorControlMsgs/DigitalIOState.msg`]
 * `/robot/assembly/<id_side>/digital_io/lower_button/state` [`MotorControlMsgs/DigitalIOState.msg`]
 * `/robot/assembly/<id_side>/digital_io/upper_button/state` [`MotorControlMsgs/DigitalIOState.msg`]

### Lights
    * LEDs
    <**TODO: Add the head lights stuff here from the digital IO, sonar?, head?>>

    * Workspace Lights
    <**TODO: Add the workspace lights stuff here from the analog IO>>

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
 
 
### Digital IO
 * `/robot/digital_io/torso_right_itb_button2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_ui_output2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button_left/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button_down/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_suck/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_shoulder_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/head_red_light/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/limit_switch_2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button_up/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_blow/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button_left/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_shoulder_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_blue_light/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_light_inner/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_light_inner/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button_right/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_ui_output1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_upper_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_lower_cuff/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_light_outer/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/limit_switch_1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_suck/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_camera_power/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_lower_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button_down/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_lower_cuff/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button_up/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_safety_stop/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button_up/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/limit_switch_3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_lower_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button_right/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_digital_input0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button_down/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_foot_pedal/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/motor_fault_signal/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button_left/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_hand_camera_power/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button2/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_light_outer/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_ui_output3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button_up/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_pneumatic/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_blue_light/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io_states` [`MotorControlMsgs/DigitalIOStates`] 1 publisher
 * `/robot/digital_io/right_itb_light_outer/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_process_sense1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/head_green_light/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button3/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_brake/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/head_lcd_auto_config/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_brake_sensor/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_light_inner/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_light_inner/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_ui_output0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_left_itb_button1/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button_right/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button_left/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_button_down/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_hand_camera_power/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_itb_button_right/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/right_blow/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_pneumatic/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_process_sense0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io_names` [`MotorControlMsgs/StringArray`] 1 publisher
 * `/robot/digital_io/left_itb_button0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/head_yellow_light/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_itb_light_outer/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/left_upper_button/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher
 * `/robot/digital_io/torso_right_itb_button0/state` [`MotorControlMsgs/DigitalIOState`] 1 publisher

### Analog IO
 * `/robot/analog_io/torso_lighting/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/right_vacuum_sensor_analog/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * `/robot/analog_io_states` [`MotorControlMsgs/AnalogIOStates`] 1 publisher
 * `/robot/analog_io/right_hand_range/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/left_vacuum_sensor_analog/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/left_hand_range/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * `/robot/analog_io/right_vacuum_sensor_analog/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/left_hand_range/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/torso_lighting/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * `/robot/analog_io/torso_fan/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * `/robot/analog_io_names` [`MotorControlMsgs/StringArray`] 1 publisher
 * `/robot/analog_io/left_vacuum_sensor_analog/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * `/robot/analog_io/torso_fan/state` [`MotorControlMsgs/AnalogIOState`] 1 publisher
 * `/robot/analog_io/right_hand_range/value_uint32` [`std_msgs/UInt32`] 1 publisher
 * `/robot/analog_io/command` [`MotorControlMsgs/AnalogOutputCommand`] 1 subscriber


## Cameras
[[TODO: THESE NEED TO BE UPDATED`]`]
 * `/cameras/left_hand_camera` [`sensor_msgs/Image`] 1 publisher
 * `/cameras/0` [`sensor_msgs/Image`] 1 publisher
 * `/cameras/right_hand_camera` [`sensor_msgs/Image`] 1 publisher


## End-Effectors
[[TODO: THESE NEED TO BE UPDATED`]`]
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


Non-Hardware Component Topics:
* Collision
* Diagnostics
* Robustcontrollers
* (tf)