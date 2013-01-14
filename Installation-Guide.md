Initial Setup
1 Development Machine
This use case covers basic installation of an RSDK ready development workstation. It does not cover the connection to baxter nor the installation of the RSDK itself.

Preconditions:

    Computer with documented [ref] minimum system requirements


Postconditions:

    Dev machine running stock ROS Electric


Steps to get there (TODO add detail or links):

    install Ubuntu 10.04
    install ROS Electric
        Follow the steps from the ROS Wiki
            http://www.ros.org/wiki/electric/Installation/Ubuntu
                Configure your Ubuntu repositories
                    Configure your Ubuntu repositories to allow "restricted," "universe," and "multiverse." You can follow the Ubuntu guide for instructions on doing this. 
                Setup your sources.list
                    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu lucid main" > /etc/apt/sources.list.d/ros-latest.list'
                Set up your keys
                    wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
                Make sure you have re-indexed the ROS.org server:
                    sudo apt-get update
                Desktop-Full Install: (Recommended): ROS, rx, rviz, robot-generic libraries, 2D/3D simulators, navigation and 2D/3D perception
                    sudo apt-get install ros-electric-desktop-full
                Environment setup
                    It's convenient if the ROS environment variables are automatically added to your bash session every time a new shell is launched:
                        echo "source /opt/ros/electric/setup.bash" >> ~/.bashrc . ~/.bashrc
                    source /opt/ros/electric/setup.bash