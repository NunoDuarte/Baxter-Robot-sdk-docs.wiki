### Prerequisites

* A developer workstation meeting the [[minimum system requirements|System requirements]] is available for use.
* The developer workstation has been set up successfully with Ubuntu and ROS - [[instructions here|Development Workstation Setup Instructions]].
* You have configured your Development Workstation to access Github. [[Instructions here|Setting up github]].

### Outcome of this step

* You have installed the Rethink RSDK on the Development Workstation.

## Installing the Research SDK

### 1.  Download and Install the dependencies
    $ sudo apt-get install python-wstool python-rosdep

### 2.  Create a new catkin_ws.
    $ mkdir ~/ros_ws
    $ cd ~/ros_ws

### 3.  Copy in the rosinstall file to this root of your catkin ws.

#Need to add the instructions for getting this from the ftp server?

### 4.  Create source dir
    $ mkdir src

### 5. Run wstool to pull down the source repos into your src directory
    $ wstool init -j8 src baxter_sdk.rosinstall

### 6.  This pulls down the development branches from all of our repositories into your source directory.

### 7.  Source ros setup if you haven't yet
    $ source /opt/ros/groovy/setup.bash

### 8. Build and Install
    $ catkin_make
    $ catkin_make install

### 9. Use the baxter.sh script for proper environment setup
    $ cp src/baxter/baxter.sh .

### 10. Edit ros_hostname and ros_ip in this file, and then run:
    $ ./baxter.sh

#Things to check or verify

* Make sure you have the proper tag which is currently **v0.7.0**
    ```bash
    $ git tag -l
    
    $ git checkout v0.7.0
    ```

* **Note: if the development workstation hostname is not resolvable to an IP address from the robot, then you will have to ensure the ROS_IP environment variable is set. Use the 'env' command to see what environment variables were set as a result of the running the baxter.sh script above and ensure that ROS_IP and/or ROS_HOSTNAME are set properly.

    ```bash
    $ env
    ```

 Use 'ifconfig' to get your development workstation's [IP address](http://www.howtogeek.com/howto/17012/how-to-find-your-ip-address-in-ubuntu/).**
    ```bash
    $ export ROS_IP=192.168.1.100
    ```

## Next Steps  
[[Baxter Research Robot Hardware Installation Guide]]
