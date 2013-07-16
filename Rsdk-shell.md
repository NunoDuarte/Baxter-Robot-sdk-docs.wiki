### Prerequisites

* You have completed all of the [[Getting Started - Setup Guide|Setup Guide]] instructions for setting up your robot and development machine.
* This includes all steps through [[Installing the RSDK| Installing the Research SDK]] on your computer.
* The developer workstation has been connected to Baxter and connectivity has been validated - [[instructions here|Connecting and Testing the Development Workstation]].

### Outcome of this step

* You have properly initialized a shell giving you the ability to successfully enable/disable Baxter.

### Initialize
1. Initialize your environment:
**For each new [Terminal](http://www.distrogeeks.com/using-terminal-ubuntu/)**, substitute your *robot's* [[hostname|Robot Hostname]] or IP address for `<robot_hostname>`:  
    ```bash
    $ cd ~/git/sdk-examples
    $ ./init.sh <robot_hostname>
    ```

2. Export your ROS_HOSTNAME or ROS_IP:
**For each new terminal**, substitute your *development workstation's* [[hostname|Robot Hostname]] or IP address for `<workstation_hostname>`
    ```bash
    $ export ROS_HOSTNAME=<workstation_hostname>
    ```
**Alternatively** if your workstation_hostname is not resolvable to Baxter, you will be required to set your ROS_IP environment variable explicitly to your development workstation IP address.
    ```bash
    $ export ROS_IP=<workstation_ip_address>
    ```
**Important** ROS_HOSTNAME will take precedence over ROS_IP. If you choose 

2. Build all the example code (only need to do this once):  
    ```bash
    $ rosmake baxter --pre-clean
    ```