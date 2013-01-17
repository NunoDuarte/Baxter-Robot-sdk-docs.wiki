RSDK
This use case covers the installation of the RSDK on the dev station and verifying it by running a basic joint level control sample.

Preconditions:

    Development machine is connected properly to Baxter. (See XXX)
    Development machine has access to internet
    User has git installed on development workstation:
        sudo apt-get install git-core


Steps:

1. open a bash shell on the development workstation and create directory and cd to that directory.

mkdir git

cd git

1. clone the new repo: 

git clone git@github.com:RethinkRobotics/sdk-examples.git
    
1. cd into sdk-examples/baxter
1. run ./init.sh
1. type rosmake
1. If development workstation hostname is not resolvable to an IP address from the robot, then you will have to set ROS_IP environment variable. Our example uses 192.168.1.100 but please substitute your IP adress for your development workstation. Use 'ifconfig' to get this ip address.
export ROS_IP=192.168.1.100