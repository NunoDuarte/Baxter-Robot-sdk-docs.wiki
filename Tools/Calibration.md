# Calibrate Baxter with calibrate
## Summary
Use calibrate to calibrate each of Baxter's Arms.

## Overview

The full "factory" calibration moves the arms to different poses and uses knowledge of the robot mass (with no gripper or payload) as ground truth torque to correct errors in the torque modeling.  As an example, if there was a linear model of torque vs. angle, the model's slope and y-intercept would be adjusted (i.e. offset or bias) accordingly.  Calibration is recommended once a month if the robot is used consistently.  A reboot is necessary when both arms have been tared and calibrated. 

## Usage
Remove the grippers from both of Baxter's arms.

Start calibrate from an RSDK terminal session using:

    $ rosrun baxter_tools calibrate_arm.py -h

calibrate_arm.py [ARGUMENTS]

-h, --help              This screen
-c, --calibrate [LIMB]  Calibrate the specified arm [left/right]

## Documentation
- [[Basic Use Case|calibrate - Basic Use Case]]


## Troubleshooting
For common issues specific to using calibrate with Baxter, check out the [[Troubleshooting page|calibrate- Troubleshooting]].