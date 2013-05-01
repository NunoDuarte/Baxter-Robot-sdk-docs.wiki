### Prerequisites

* A developer workstation meeting the [[minimum system requirements|System requirements]] is available for use.

### Outcome of this step

* Development workstation running stock ROS Electric  
    _(Experimental: Development workstation running stock ROS Groovy)_

## Ubuntu 10.04 - ROS Electric - Installation Steps

* Install Ubuntu 10.04 LTS. You can find the appropriate image here: [Ubuntu Release - Lucid](http://releases.ubuntu.com/lucid/).

* Install ROS Electric for Ubuntu 10.04. Detailed instructions may be found on the ROS wiki [here](http://www.ros.org/wiki/electric/Installation/Ubuntu).  Following is a short list of what you need to do to get ready for the Baxter Research SDK.

* Configure your Ubuntu repositories to allow "restricted," "universe," and "multiverse." You can follow the Ubuntu guide [here](https://help.ubuntu.com/community/Repositories/Ubuntu) for instructions on doing this. 

* Set up your sources.list

        $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu lucid main" > /etc/apt/sources.list.d/ros-latest.list'

* Set up your keys

        $ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -

* Make sure you have re-indexed the ROS.org server

        $ sudo apt-get update

* Install ROS Electric - choose Desktop-Full Install: (Recommended): this includes ROS, rx, rviz, robot-generic libraries, 2D/3D simulators, navigation and 2D/3D perception

        $ sudo apt-get install ros-electric-desktop-full

* Set up the ROS environment so that the ROS environment variables are automatically added to your bash session every time a new shell is launched

        $ echo "source /opt/ros/electric/setup.bash" >> ~/.bashrc . ~/.bashrc
        $ source /opt/ros/electric/setup.bash

* If argparse is not installed on the development workstation, install it with the following command:

        $ sudo apt-get install python-argparse


## Next Steps
[[Setting up github]]

- - -

## Alternative Install: Ubuntu 12.04 - ROS Groovy - Installation Steps

* Install Ubuntu 12.04 LTS. You can find the appropriate image <a href="http://releases.ubuntu.com/precise/">here</a>.

* Install ROS Groovy for Ubuntu 12.04. Detailed instructions may be found <a href="http://www.ros.org/wiki/groovy/Installation/Ubuntu">here</a>.  Following is a short list of what you need to do to get ready for the Baxter Research SDK.

* Configure your Ubuntu repositories to allow "restricted," "universe," and "multiverse." You can follow the Ubuntu guide <a href="https://help.ubuntu.com/community/Repositories/Ubuntu">here</a> for instructions on doing this. 

* Set up your sources.list

        $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu precise main" > /etc/apt/sources.list.d/ros-latest.list'

* Set up your keys

        $ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -

* Make sure you have re-indexed the ROS.org server

        $ sudo apt-get update

* Install ROS Groovy - choose Desktop-Full Install: (Recommended): this includes ROS, rx, rviz, robot-generic libraries, 2D/3D simulators, navigation and 2D/3D perception

        $ sudo apt-get install ros-groovy-desktop-full

* Set up the ROS environment so that the ROS environment variables are automatically added to your bash session every time a new shell is launched

        $ echo "source /opt/ros/groovy/setup.bash" >> ~/.bashrc . ~/.bashrc
        $ source /opt/ros/groovy/setup.bash

* If argparse is not installed on the development workstation, install it with the following command:

        $ sudo apt-get install python-argparse

## Next Steps

[[Setting up github]]
