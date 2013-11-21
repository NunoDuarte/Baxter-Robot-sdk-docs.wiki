### Prerequisites

* A developer workstation meeting the [[minimum system requirements|System requirements]] is available for use.

### Outcome of this step

* Development workstation running stock ROS Groovy  

## Ubuntu 12.04 - ROS Groovy - Installation Steps

### 1. Install Ubuntu
Install Ubuntu 12.04 LTS. You can find the appropriate image <a href="http://releases.ubuntu.com/precise/">here</a>.

### 2. Install ROS
Install ROS Groovy for Ubuntu 12.04. Detailed instructions may be found <a href="http://www.ros.org/wiki/groovy/Installation/Ubuntu">here</a>.  Following is a short list of what you need to do to get ready for the Baxter Research SDK.

* Configure your Ubuntu repositories to allow "restricted," "universe," and "multiverse." You can follow the Ubuntu guide <a href="https://help.ubuntu.com/community/Repositories/Ubuntu">here</a> for instructions on doing this.  
    _**Note:** Your installation of Ubuntu likely may be pre-configured to allow these repositories. You can skip this step if the above Ubuntu repositories are already included in your `/etc/apt/sources.list` file ("allowed" sources start with 'deb' and no '#', and end with the names above)._

* Add the ROS repositories to your sources.list  
    ```bash
    $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu precise main" > /etc/apt/sources.list.d/ros-latest.list'  
    ```

* Set up your keys  
    ```bash
    $ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -  
    ```

* Make sure you have re-indexed the ROS.org server
    ```bash
    $ sudo apt-get update  
    ```

* Install ROS Groovy:  
    Choose the " **Desktop-Full** Install (Recommended)" variant of ROS Groovy -- this includes ROS, rqt gui tools, rviz, robot-generic libraries, 2D/3D simulators, navigation and 2D/3D perception  
    ```bash
    $ sudo apt-get install ros-groovy-desktop-full
    ```

* Install 3rd-Party libraries:  
    Install additional ROS packages:
    ```bash
    $ sudo apt-get install ros-groovy-control ros-groovy-joystick-drivers
    ```

    If argparse is not installed on the development workstation, install it with the following command:  
    ```bash
    $ sudo apt-get install python-argparse
    ```

* Initialize rosdep (ROS system dependency tool)  
    ```bash
    $ sudo rosdep init 
    $ rosdep update  
    ```

* _(Optional)_ Set up the ROS environment so that the ROS environment variables are automatically added to your bash session every time a new shell is launched  
    ```bash
    $ echo "source /opt/ros/groovy/setup.bash" >> ~/.bashrc 
    $ . ~/.bashrc  
    ```


    _Note:_ If you have more than one ROS distribution installed, `~/.bashrc` must only source the `setup.bash` for the version you are currently using.  
    
    To change your current environment (e.g. substituting `<ros-distro>`=`groovy`):  
    ```bash
    $ source /opt/ros/<ros-distro>/setup.bash
    ```

## Next Steps

[[Setting up github]]