## Prerequisites

* The Baxter Research Robot has been set up in its workspace and any purchased accessories have been installed.  Instructions for hardware installation may be found <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Installing-the-Baxter-Research-Robot-and-its-accessories" target="_blank">here</a>.
* A developer workstation meeting the <a href="">minimum system requirements</a> is available for use.
* The developer workstation has been set up successfully - instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Development-Workstation-Setup-Instructions" target="_blank">here</a>.
* The developer workstation has been connected to Baxter and connectivity has been validated - instructions <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Connecting-and-Testing-the-Development-Workstation" target="_blank">here</a>.
* You have received your Github credentials from Rethink Robotics. This is available when the Baxter Research Robot is delivered.

## Steps

### Install git on the Development Workstation

* If git is not already installed on development workstation, you will need to install it as follows:
        
   `sudo apt-get install git-core`

* Github will need your ssh public key. 
   * Navigate to your ~/.ssh directory and copy the full contents of the id_dsa.pub file to the clipboard.    
      * If there is no id_dsa file in this folder, run “ssh-keygen -t dsa” to create one.  Simply hit enter when prompted without typing anything to create the files in the correct location.
   * Now go to Github and log in with your Rethink provided Github account. 
   * Go to Account settings (second icon from your account name on the top navigation bar of Github).
   * Navigate to the left panel, and click "SSH Keys". 
   * Now click the "Add SSH key" botton on the upper right of the SSH Keys page.
   * Enter a name for the key and paste the contents of your clipboard into the "Key" section, then save the key.

* Now make a new dir called "git" somewhere on your system outside of any other pre-existing respository directories.  Make sure you are not in any init shell for any systems. 

* Set up your git credentials on the Development Workstation as follows.

   `git config --global user.email user@company.com`

   `git config --global user.name "FirstName LastName"`

## Install python argparse on the Development Workstation

* If argparse is not installed on development workstation, install it with the following command:
        
   `sudo apt-get install python-argparse`

## Install the Rethink RSDK

* Open a bash shell on the Development Workstation and create a directory for git in a location of your choice

   `mkdir git`

* cd to that directory.

   `cd git`

* Clone the new repo: 

   `git clone git@github.com:RethinkRobotics/sdk-examples.git`

* Go to sdk-examples subdirectory
    
   `cd sdk-examples`

* Run the init script and provide the robot hostname [Baxter IP] as an argument.

   `./init.sh [Baxter IP]`

* go to the Baxter subdirectory
    
   `cd [Baxter IP]`

* Build the examples

   `rosmake`

* Note: if the development workstation hostname is not resolvable to an IP address from the robot, then you will have to set ROS_IP environment variable. Our example uses 192.168.1.100 but please substitute your IP address for your development workstation. Use 'ifconfig' to get this ip address.

   `export ROS_IP=192.168.1.100`

## Next Steps

[[Running Example RSDK Programs]]