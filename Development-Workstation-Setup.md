Development Workstation Setup

Preconditions:

[[Hardware Installation Guide]]

Postconditions:

Development machine running stock ROS Electric

***

Installation Steps:

1. install Ubuntu 10.04 LTS

2. install ROS Electric

* Configure your Ubuntu repositories

Configure your Ubuntu repositories to allow "restricted," "universe," and "multiverse." You can follow the Ubuntu guide for instructions on doing this. 

* Setup your sources.list

`$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu lucid main" > /etc/apt/sources.list.d/ros-latest.list'`
                
* Set up your keys

`$ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -`
                
* make sure you have re-indexed the ROS.org server:

`$ sudo apt-get update`
                
* Install ROS Electric

Desktop-Full Install: (Recommended): ROS, rx, rviz, robot-generic libraries, 2D/3D simulators, navigation and 2D/3D perception
                    
`$ sudo apt-get install ros-electric-desktop-full`
                
* Environment setup
                    
It's convenient if the ROS environment variables are automatically added to your bash session every time a new shell is launched:
                        
`$ echo "source /opt/ros/electric/setup.bash" >> ~/.bashrc . ~/.bashrc`

`$ source /opt/ros/electric/setup.bash`

Please consult ROS Wiki if more detailed is required on installing ROS Electric:

Follow the steps from the ROS Wiki
http://www.ros.org/wiki/electric/Installation/Ubuntu

Next Steps:

[[Testing Development Workstation Setup]]