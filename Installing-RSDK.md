### Preconditions:

[[Testing Development Workstation Setup]]

**User has git installed on development workstation**:

If git is not installed on development workstation you will need to install:
        
    sudo apt-get install git-core

github needs your ssh public key. Just take the id_dsa.pub from your ~/.ssh dir and copy the full contents to the clipboard. Then go to github and log in with your github account. Go to account settings in the top-right and hit "SSH Keys" on the left panel. Add the key from the clipboard.

If there is no id_dsa file in this folder, run “ssh-keygen -t dsa” to create one.  Simply hit enter when prompted without typing anything to create the files in the correct location.

Now make a new dir called "git" somewhere on your system outside of any other pre-existing respository directories.  Make sure you are not in any init shell for any systems. 

Setup your git credentials:

    git config --global user.email user@company.com
    git config --global user.name "FirstName LastName"

**User has python argparse installed on development workstation**:

If argparse is not installed on development workstation you will need to install:
        
    sudo apt-get install python-argparse

### Steps:

1. open a bash shell on the development workstation and create directory

    mkdir git

1. cd to that directory.

    cd git

1. clone the new repo: 

    git clone git@github.com:RethinkRobotics/sdk-examples.git

1. go to sdk-examples subdirectory
    
    cd sdk-examples

1. run init script and give robot hostname as argument, our example uses hostname baxter

    ./init.sh baxter

1. go to baxter subdirectory
    
    cd baxter

1. Build the examples

    rosmake

1. If development workstation hostname is not resolvable to an IP address from the robot, then you will have to set ROS_IP environment variable. Our example uses 192.168.1.100 but please substitute your IP address for your development workstation. Use 'ifconfig' to get this ip address.

    export ROS_IP=192.168.1.100

### Next Steps:

[[Running Example RSDK Programs]]