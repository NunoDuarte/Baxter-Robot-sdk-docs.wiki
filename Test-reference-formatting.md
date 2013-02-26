**This page is a SCRAP PAGE for testing formatting.**

***

<!---###START_TOPICS_HERE###--->

## Joints
[[TODO: THESE NEED TO BE UPDATED`]`]

## Sensors

### Accelerometers
**Component IDs**  
`left_accelerometer`, `right_accelerometer`  
**Published Topics**  

`/robot/accelerometer/<component_id>/state` [`sensor_msgs/Imu`]  
  <dl><dd><dfn>Acceleration values by axis.</dfn></dd></dl>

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



<h2 id="Inputs and Outputs">Inputs and Outputs</h2>

<h2 id="Cuff Buttons">Cuff Buttons</h2>
There are two buttons and one touch sensor in the cuff of each hand.  The state of each button is published in a DigitalIOState message under its own topic (DigitalIOState constants: PRESSED==1, UNPRESSED==0).

#### Cuff (Squeeze) Sensor
**Component IDs:**
`left_lower_cuff`, `right_lower_cuff`  

_Read Cuff Squeezed_  
`/robot/digital_io/<side>_lower_cuff/state` [`MotorControlMsgs/DigitalIOState`]
*   Integer `state` will read PRESSED (1) when the cuff sensor is squeezed, and UNPRESSED (0) otherwise.

#### Cuff OK Button
This is the circular button on the cuff.  
**Component IDs:**
`left_lower_button`, `right_lower_button`

_Read OK Button Pressed_  
`/robot/digital_io/<side>_lower_button/state` [`MotorControlMsgs/DigitalIOState`]
*   Integer `state` will read PRESSED (1) when the button is pressed, and UNPRESSED (0) otherwise.

#### Cuff Grasp Button
This is the long, thin button on the cuff.  
**Component IDs:**
`left_upper_button`, `right_upper_button`

_Read Grasp Button Pressed_  
`/robot/digital_io/<side>_upper_button/state` [`MotorControlMsgs/DigitalIOState`]
*   Integer `state` will read PRESSED (1) when the button is pressed, and UNPRESSED (0) otherwise.

