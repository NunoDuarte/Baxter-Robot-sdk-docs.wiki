### Preconditions:

[[Development Workstation Setup]]

### Postconditions:

* User can ping Baxter from Development Workstation
* User can ‘rostopic echo /rosout’ connected to Baxter

### Steps:

Setup ROS environment

    source /opt/ros/electric/setup.sh

?? get ip and add to /etc/hosts

The following steps will assume the hostname is 'baxter'

    ping baxter

Set ROS_MASTER_URI environment variable

    export ROS_MASTER_URI=http://baxter:11311

List rostopics using the rostopic command

    rostopic list 

Show output on /rosout topic
    rostopic echo /rosout

### Next Steps:

[[Installing RSDK]]
