# Gripper Control
## Summary
Use gripper control as an example of controlling Baxter's grippers.

## Overview
Using the keyboard control Baxters grippers. Position, velocity, holding, and moving force can be controlled and sensed.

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

## Documentation
- [[Basic Use Case|gripper_control - Basic Use Case]]


## Troubleshooting
For common issues specific to using gripper_control with Baxter, check out the [[Troubleshooting page|gripper_control- Troubleshooting]].
