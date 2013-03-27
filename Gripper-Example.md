# Gripper Control
## Summary
Use gripper control as an example of controlling Baxter's grippers.

## Overview
Uses the keyboard or joystick to control Baxters grippers. Position, velocity, holding, and moving force can be controlled and sensed. Both logitech and xbox game controllers are supported.

## Usage
Start gripper control from an RSDK terminal session using:

    $ rosrun gripper_control keyboard.py

Get a list of commands by entering '?'

key bindings:

  Esc: Quit
  
  h: left:  decrease holding force 

  u: left:  decrease position

  v: left:  decrease velocity

  j: left:  increase holding force

  g: left:  increase moving force

  i: left:  increase position

  b: left:  increase velocity

  c: left: calibrate

  q: left: close

  z: left: decrease dead band

  f: left: decrease moving force

  x: left: increase dead band

  w: left: open

  r: left: reset

  [: left: set 100% velocity

  ]: left: set 30% velocity

  s: left: stop

  H: right:  decrease holding force

  F: right:  decrease moving force

  U: right:  decrease position

  V: right:  decrease velocity

  J: right:  increase holding force

  G: right:  increase moving force

  I: right:  increase position

  B: right:  increase velocity

  C: right: calibrate

  Q: right: close

  Z: right: decrease dead band

  X: right: increase dead band

  W: right: open

  R: right: reset

  {: right: set 100% velocity

  }: right: set 30% velocity

  S: right: stop

**NOTE: You will have to calibrate both grippers before using any of the other commands using C/c commands:**

Once calibrated, you will not see the gripper move to the closed and open positions unless you do a 'reset' first which will allow you to recalibrate.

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


## Documentation
- [[Basic Use Case|gripper_control - Basic Use Case]]


## Troubleshooting
For common issues specific to using gripper_control with Baxter, check out the [[Troubleshooting page|gripper_control- Troubleshooting]].
