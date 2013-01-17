Preconditions:

[[Development Workstation Setup]]

Postconditions:

* User can ping Baxter from Dev system
* User can ‘rostopic echo /rosout’ connected to Baxter

Steps:

setup ROS environment

    source /opt/ros/electric/setup.sh

?? get ip and add to /etc/hosts

we will assume hostname is baxter in the following steps

    ping baxter

set ROS_MASTER_URI env var

    export ROS_MASTER_URI=http://baxter:11311

list rostopics

    rostopic list 

show /rosout topic
    rostopic echo /rosout