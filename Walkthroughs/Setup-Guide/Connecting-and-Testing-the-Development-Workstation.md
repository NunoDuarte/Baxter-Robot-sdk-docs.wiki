### Prerequisites

* The Development Workstation has been set up with Ubuntu 10.04 LTS and ROS Electric - [[instructions here|Development Workstation Setup Instructions]].
* The RSDK software has been installed on to your Development Workstation - [[instructions here|Installing the Research SDK]].
* The Baxter Research Robot has been set up in its workspace and any purchased accessories have been installed.  Instructions for hardware installation may be found [[here|Baxter Research Robot Hardware Installation Guide]].  
* _**Additional Supplies**_  
    The following list of hardware is available:
   * 1 Ethernet switch
   * 2 Ethernet cables

### Outcome of this step

* User can ping Baxter from a connected Development Workstation - validating network connectivity
* User can execute this command from a connected Development Workstation - validating that ROS messages work across the network connection

   `$  rostopic echo /rosout`
* You have setup your Baxter, your Development Workstation, and connected your whole system. You are now ready to run the robot using a sample program.

## Steps for Connecting to Baxter

* Physically connect Baxter to the Development Workstation

   * Connect power to the ethernet switch

   * Connect Baxter to a port on the ethernet switch with an ethernet cable

   * Connect the Development Machine to the ethernet switch with a second ethernet cable

    Additional network setup details can be found [[here|Networking]]

* Set up the ROS environment

   `$ source /opt/ros/electric/setup.sh`

* Find the IP address of the robot. See the [[Networking]] page for details.  
    Possible Options:
   - [[Link-Local (Avahi) addressing|Networking#simple-network-configuration]]: Use `<Baxter's hostname>.local` to find Baxter on the network.  Baxter's hostname is set to the [[serial number|Serial Number]] on the back by default.  Rebooting the robot may be required if the network cable was not plugged in at startup.
   - [[Local Router DHCP|Networking#recommended-network-configuration]]: Reserve a static IP or use hostname resolution.  
   - [[Register on Organization Network|Networking#connect-directly-to-corporate-or-university-network]]: You can get Baxter's MAC Address from the [[Field Service Menu (FSM)]] and use it to register for a static IP address on your network.

* _(Optional)_ Add the IP address of the robot (refered to as the `<Baxter IP Address>` on this page) to the `/etc/hosts` file on the Development Workstation.

* Ping the robot from the development workstation to check for connectivity.

   `$ ping <Baxter IP Address>`

* Set the ROS_MASTER_URI environment variable

   `$ export ROS_MASTER_URI=http://<Baxter IP Address>:11311`

* List rostopics using the rostopic command

   `$ rostopic list`

* Show output on /rosout topic

   `$ rostopic echo /rosout`

## Next Steps

[[Running Example Research SDK Programs]]
