Below are tools useful during maintenance and operation of Baxter, and tools useful during programming and normal use - including a number of ROS tools handy for visualization and debugging.

* [[Robot Use & Operation|Tools#robot-use--operation]]
  - [[Operational|Tools#operational]]
  - [[Maintenance|Tools#maintenance]]
  - [[Robot Computer|Tools#robot-computer]]
* [[Programming|Tools#programming]]
  - [[Visualization & Data|Tools#Tools#visualization--data]]
  - [[Debugging|Tools#debugging]]

## Robot Use & Operation
#### Operational
- [[Enable Robot Example]]
- [[Tuck Arms Example]]

#### Maintenance
- Software
  - [[Software update|software update]]
  - [[Software version|software version]]
  - [[Core Dump Management|Core Dump Manager]]
- Hardware
  - [[Tare]] - Light arm re-zeroing
  - [[Calibration]] - Full arm re-calibration
  - [[Field Service Menu (FSM)]] - Embedded hardware tests

#### Robot Computer
- [[Robot Time - (NTP)|Time and NTP]]
- [[Core Dump Management|Core Dump Manager]]
- [[Field Service Menu (FSM)]] - Robot-computer configuration and Embedded hardware verification

## Programming
#### Visualization & Data
- [rviz][rviz] - View robot sensors and data in a virtual environment
- [[image_view]] - Simple (camera) image viewer for camera topics
- [rxplot](http://ros.org/wiki/rxplot) - Plot ROS topics data on a simple graph (Numerical and boolean data)
- [rxbag](http://ros.org/wiki/rxbag) - Record, view, and playback ROS topics ([Command-line reference](http://ros.org/wiki/rxbag/Commandline))

#### Debugging
- [[rxconsole|Tools---rxconsole]] - Graphical viewer of ROS debug and console output topic, `/rosout`
- [[robot_monitor|Tools - robot_monitor]] - Check the diagnostic state for the robot Hardware
- [rxbag](http://ros.org/wiki/rxbag) - Record, view, and playback ROS topics ([Command-line reference](http://ros.org/wiki/rxbag/Commandline))

  [rviz]: rviz  "rviz Tool Documentation"