## Prerequisites

* Baxter Research Robot has been set up - instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Baxter-Research-Robot-Hardware-Installation-Guide" target="_blank">here</a>.
* The Development Workstation has been set up with Ubuntu 10.04LTS and ROS Electric = instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Development-Workstation-Setup-Instructions" target="_blank">here</a>
.
## Outcome of this step

* User can ping Baxter from a connected Development Workstation 
* User can execute this command from a connected Development Workstation

‘rostopic echo /rosout’

## Steps

* Set up the ROS environment

`source /opt/ros/electric/setup.sh`

* Add the IP address of the robot to /etc/hosts on the Development Workstation.  The IP Address of the robot will be provided at the time of shipment.

* Ping the robot from the development workstation to check for connectivity.

    ping <Baxter IP Address>

* Set ROS_MASTER_URI environment variable

`export ROS_MASTER_URI=http://<Baxter IP Address>:11311`

* List rostopics using the rostopic command

`rostopic list`

* Show output on /rosout topic

`rostopic echo /rosout`

## Next Steps:

[[Installing the RSDK]]

Copyright 2008-2013 Rethink Robotics, Inc. All Rights Reserved.