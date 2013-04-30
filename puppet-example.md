# Puppet Example
## Summary
Use puppet as an example of controlling Baxter using joint velocity control.

## Overview
There are two modes of control for Baxter's arms, joint position and joint velocity control. This example will mirror any move on one arm to the other in 0 G mode.

## Usage
Start the puppet example from an RSDK terminal session using:

    $ rosrun joint_velocity puppet.py -h

usage: puppet.py [-h] [-a AMPLIFICATION] limb

positional arguments:
  limb                  specify the limb to puppet: left or right

optional arguments:
  -h, --help            show this help message and exit
  -a AMPLIFICATION, --amplification AMPLIFICATION
                        amplification to apply to the puppeted arm


## Documentation
- [[Basic Use Case|puppet example - Basic Use Case]]