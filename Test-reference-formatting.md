**This page is a SCRAP PAGE for testing formatting.**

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
