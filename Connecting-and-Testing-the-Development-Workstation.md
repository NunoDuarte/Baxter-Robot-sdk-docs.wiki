## Prerequisites

* Baxter Research Robot has been set up - instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Baxter-Research-Robot-Hardware-Installation-Guide" target="_blank">here</a>.
* The Development Workstation has been set up with Ubuntu 10.04LTS and ROS Electric - instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Development-Workstation-Setup-Instructions" target="_blank">here</a>
* The following list of hardware is available
   * 1 Ethernet switch
   * 2 Ethernet cables

## Outcome of this step

* User can ping Baxter from a connected Development Workstation - validating network connectivity
* User can execute this command from a connected Development Workstation - validating that ROS messages work across the network connection

   ‘rostopic echo /rosout’

## Steps

* Physically connect Baxter to the Developer Workstation

   * Connect power to the ethernet switch

   * Connect Baxter to a port on the ethernet switch with an ethernet cable

   * Connect the Developer Machine to the ethernet switch with a second ethernet cable

* Set up the ROS environment

   `source /opt/ros/electric/setup.sh`

* Add the IP address of the robot (refered to as the [Baxter IP Address] on this page) to /etc/hosts on the Development Workstation.  The IP Address of the robot will be provided at the time of shipment.

* Ping the robot from the development workstation to check for connectivity.

   `ping [Baxter IP Address]`

* Set the ROS_MASTER_URI environment variable

   `export ROS_MASTER_URI=http://<Baxter IP Address>:11311`

* List rostopics using the rostopic command

   `rostopic list`

* Show output on /rosout topic

   `rostopic echo /rosout`

## Next Steps:

[[Installing the Rethink Robotics Research SDK]]

Copyright 2008-2013 Rethink Robotics, Inc. All Rights Reserved.