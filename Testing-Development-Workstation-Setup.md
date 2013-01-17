Preconditions:

[[Development Workstation Setup]]

Postconditions:

    User can ping Baxter from Dev system
    User can ‘rostopic echo /rosout’ connected to Baxter

Steps:

source /opt/ros/electric/setup.sh

?? get ip and add to /etc/hosts
we will assume hostname is baxter

ping baxter

export ROS_MASTER_URI=http://baxter:11311

‘rostopic list’ -> shows /rosout among other numerous topics

‘rostopic echo /rosout’