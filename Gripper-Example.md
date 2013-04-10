# Gripper Control
## Summary
Use gripper control as an example of controlling Baxter's grippers.

## Overview
Uses the keyboard or joystick to control Baxters grippers. Position, velocity, holding, and moving force can be controlled and sensed. Both logitech and xbox game controllers are supported.

## Usage
Start gripper control from an RSDK terminal session using:

    $ rosrun gripper_control keyboard.py


**NOTE: You will have to calibrate both grippers before using any of the other commands using C/c commands:**  

Once calibrated, future calibrate commands will not do anything unless you send a 'reset' first.


### Key Bindings
Get a list of commands by entering '?'

Key | Left | Key | Right
--- | --- | --- | ---
?| Help | Esc| Quit
c| left: calibrate               |  C| right: calibrate
q| left: close                   |  Q| right: close
w| left: open                    |  W| right: open
u| left:  decrease position      |  U| right:  decrease position
i| left:  increase position      |  I| right:  increase position
v| left:  decrease velocity      |  V| right:  decrease velocity
b| left:  increase velocity      |  B| right:  increase velocity
h| left:  decrease holding force |  H| right:  decrease holding force
j| left:  increase holding force |  J| right:  increase holding force
f| left:  decrease moving force  |  F| right:  decrease moving force
g| left:  increase moving force  |  G| right:  increase moving force
z| left: decrease dead band      |  Z| right: decrease dead band
x| left: increase dead band      |  X| right: increase dead band
[| left: set 100% velocity       |  {| right: set 100% velocity
]| left: set 30% velocity        |  }| right: set 30% velocity
r| left: reset                   |  R| right: reset
s| left: stop                    |  S| right: stop


You can monitor the changes you are making using the following rostopics which you can monitor from a different shell:

    rostopic echo /sdk/robot/limb/left/accessory/gripper/command_set

    rostopic echo /sdk/robot/limb/right/accessory/gripper/command_set

## Joystick Control
To use the example gripper program using a joystick game controller to control the grippers:

First ensure that joy drivers are installed. 

    $ rospack find joy

If not run:

    $ sudo apt-get install ros-electric-joystick-drivers

To run the example:

    $ roslaunch gripper_control joystick.launch joystick:=logitech

**Note:** This method uses an included ROS launch file to start both the gripper example and joy_node using the roslaunch tool. You can exit the gripper example by hitting any keyboard key, however you will have to ctrl-c to also cleanup the joy_node.

**Joystick button mappings are as follows**:  
_(Note: No, the 'joystick left <-> robot right' mappings are not typos; they assume the user is in front of the robot when using the joystick.)_

press any key to stop...

press any keyboard key to quit.

button_down ['btnDown']: left: reset

button_down ['btnLeft']: right: reset

button_down ['btnRight']: left: calibrate

button_down ['btnUp']: right: calibrate

button_down ['rightTrigger']: left: close

button_down ['leftTrigger']: right: close

button_up ['rightTrigger']: left: open

button_up ['leftTrigger']: right: open

button_down ['rightBumper']: left: stop

button_down ['leftBumper']: right: stop

<lambda> ['rightStickHorz']: left:  decrease position

<lambda> ['leftStickHorz']: right:  decrease position

<lambda> ['rightStickHorz']: left:  increase position

<lambda> ['leftStickHorz']: right:  increase position

<lambda> ['rightStickVert']: left:  decrease holding force

<lambda> ['leftStickVert']: right:  decrease holding force

<lambda> ['rightStickVert']: left:  increase holding force

<lambda> ['leftStickVert']: right:  increase holding force

button_down ['dPadDown']: left:  decrease velocity

button_down ['dPadLeft']: right:  decrease velocity

button_down ['dPadRight']: left:  increase velocity

button_down ['dPadUp']: right:  increase velocity

button_down ['function1']: help

button_down ['function2']: help


## Troubleshooting
For common issues specific to using gripper_control with Baxter, check out the [[Troubleshooting page|gripper_control- Troubleshooting]].