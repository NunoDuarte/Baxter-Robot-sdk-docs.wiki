# Joint Velocity Control
## Summary
Use wobbler as an example of controlling Baxter using joint velocity control.

## Overview
There are two modes of control for Baxter's arms, joint position and joint velocity control. This example uses joint velocity control and command each joint using sinusoidal values in a random fashion to give the overall wobbler effect.

## Usage
Start wobbler from an RSDK terminal session using:

    $ rosrun joint_velocity wobbler.py

## Documentation
- [[Basic Use Case|wobbler - Basic Use Case]]


## Troubleshooting
For common issues specific to using wobbler with Baxter, check out the [[Troubleshooting page|wobbler- Troubleshooting]].
