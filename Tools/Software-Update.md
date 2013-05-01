# Software Update
## Summary
Use software update to update robot side SDK software when patches or updates are available.

## Overview
When software updates are available for the Baxter robot, Rethink Robotics software support will notify you, at which time you may update at your convenience. Update files must be put on a fat32 usb stick and inserted into your robot before running the following steps. Please contact support to get the software update files.

## Usage
Start software update from an RSDK terminal session using:

    $ rosrun tools update_robot.py -h

update_robot.py [ARGUMENTS]

    -h, --help          This screen
    -l, --list          List available updates
    -u, --update [UUID] Launch the given update

-l,--list:  Used to list the updates that are available to the system.  Gives
a list of pairs, update version and update uuid.

-u,--update [UUID]:  Kick off the updater to update to the specified update.

## Documentation
- [[Basic Use Case|software- Basic Use Case]]

## Troubleshooting
For common issues specific to using software update with Baxter, check out the [[Troubleshooting page|software update- Troubleshooting]].