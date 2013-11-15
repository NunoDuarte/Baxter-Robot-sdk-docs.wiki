### Prerequisites

* You have completed all of the [[Getting Started - Setup Guide|Setup Guide]] instructions for setting up your robot and development machine.
* This includes all steps through [[Installing the RSDK| Installing the Research SDK]] on your computer.
* The developer workstation has been connected to Baxter and connectivity has been validated - [[instructions here|Connecting and Testing the Development Workstation]].


### Outcome of this step

* You have successfully commanded Baxter from a sample program running on the development workstation. Congratulations!

## Running Examples with the RSDK
### Initialize
* Initialize your environment:  

Navigate to the proper directory:
    ```bash
    $ cd ros_ws
    ```

For each new [Terminal](http://www.distrogeeks.com/using-terminal-ubuntu/),  Make sure you have edited your baxter.sh script, and then run:  
    ```bash
    $ ./baxter.sh <baxter_hostname>
    ```

For more details see [[Init your sdk environment|Installing-the-Research-SDK#Init-your-sdk-environment]]

* Build and Install all the example code (only need to do this once):  
    ```bash
    $ catkin_make
    $ catkin_make install
    ```

### Run a program!
Pick from any of the examples on the [[Example Programs]] page.
    
* To run an example, use:
    ```bash
    $ rosrun <example_package> <example_program> [optional arguments]
    ```
    _**Tip:** Package names for most of the examples can be found under the '<catkin_ws>/src/baxter_examples' folder.  Use \<Tab\> to Auto-Complete names._