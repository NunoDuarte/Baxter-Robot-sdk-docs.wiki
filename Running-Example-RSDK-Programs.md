## Prerequisites

* The Baxter Research Robot has been set up in its workspace and any purchased accessories have been installed.  Instructions for hardware installation may be found <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Installing-the-Baxter-Research-Robot-and-its-accessories" target="_blank">here</a>.
* A developer workstation meeting the <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/System-requirements" target="_blank">minimum system requirements</a> is available for use.
* The developer workstation has been set up successfully - instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Development-Workstation-Setup-Instructions" target="_blank">here</a>.
* The developer workstation has been connected to Baxter and connectivity has been validated - instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Connecting-and-Testing-the-Development-Workstation" target="_blank">here</a>.
* You have received your Github credentials from Rethink Robotics. This is available when the Baxter Research Robot is delivered.
* You have set up your Developer Workstation to access Github. Instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Setting-up-github" target="_blank">here</a>.
* You have installed the RSDK. Instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Installing-the-Research-SDK" target="_blank">here</a>.

## Outcome of this step

* You have successfully commanded Baxter from a sample program running on the development workstation. Congratulations! You are off to the races!

## Steps
### Initialize
1. Initialize your environment:  
For each new [Terminal](http://www.distrogeeks.com/using-terminal-ubuntu/), substitute your *robot's* hostname or IP address for `<robot_hostname>`, and your development machine's in for `<your_computer_hostname>`:  
    ```bash
    $ cd ~/git/sdk-examples
    $ ./init.sh <robot_hostname>
    $ export ROS_HOSTNAME=<your_computer_hostname>
    ```

2. Build all the example code (only need to do this once):  
    ```bash
    $ rosmake baxter --pre-clean
    ```

### Run a program!
Pick from any of the examples on the [[Example Programs]] page.
    
1. To run an example, use:
    ```bash
    $ rosrun <example_package> <example_program> [optional arguments]
    ```
    _**Tip:** Package names for most of the examples can be found under the 'sdk-examples/baxter/examples' folder.  Use \<Tab\> to Auto-Complete names._