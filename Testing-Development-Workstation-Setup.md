Preconditions:

    Crate with RSDK Baxter in it on loading dock
    Dev machine running stock ROS Electric (use case 1)
    2 network cables
    a network switch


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