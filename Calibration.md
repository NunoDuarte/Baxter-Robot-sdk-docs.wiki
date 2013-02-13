# Calibrate Baxter with calibrate
## Summary
Use calibrate to calibrate each of Baxter's Arms.

## Overview
Calibration is required from time to time. A reboot is necessary after each arm has been calibrated.

## Usage
Start calibrate from an RSDK terminal session using:

    $ rosrun tools calibrate_arm.py -h

calibrate_arm.py [ARGUMENTS]

    -h, --help              This screen
    -c, --calibrate [LIMB]  Calibrate the specified arm [left/right]

## Documentation
- [[Basic Use Case|calibrate - Basic Use Case]]


## Troubleshooting
For common issues specific to using calibrate with Baxter, check out the [[Troubleshooting page|calibrate- Troubleshooting]].
