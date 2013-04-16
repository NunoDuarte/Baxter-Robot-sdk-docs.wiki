## Summary
Use the Core Manager services to remove old core dumps from your robot.

## Overview
When a program crashes, it may create a [core dump](http://en.wikipedia.org/wiki/Core_dump) file to record the state of the machine at the time of the crash.  This should not happen very often, as it is usually a sign of an unexpected behavior or error in the system.  In the event a core dump does occur on Baxter, these files are stored in the `/sys-log/cores/` directory in Baxter's [[FTP Logs Server|Use FTP to View Baxter Log Files]].

During normal operation, there should be no need to worry about these files.  However, if a user does get core dumps and wishes to delete the sometimes large files, the RSDK provides two tools for doing so in the form of ROS Services.  The first service returns a list of core dump filenames if any exist currently on the robot.  The second service takes one of these filenames as an argument and removes (deletes) the core dump file off the robot.

## Usage
Start tare from an RSDK terminal session using:
```bash
[ros - http://baxter.local:11311] rsdk@devmachine:~/sdk-examples$ rosservice list /sdk/
/sdk/core_mgr/ls
/sdk/core_mgr/rm
/sdk/robot/limb/left/solve_ik_position
/sdk/robot/limb/right/solve_ik_position
/sdk/robot/set_super_enable
/sdk/robot/set_super_reset
/sdk/robot/set_super_stop
[ros - http://baxter.local:11311] rsdk@devmachine:~/sdk-examples$ rosservice list /sdk/core_mgr/
/sdk/core_mgr/ls
/sdk/core_mgr/rm
[ros - http://baxter.local:11311] rsdk@devmachine:~/sdk-examples$ rosservice type /sdk/core_mgr/ls
baxter_msgs/LSCores
[ros - http://baxter.local:11311] rsdk@devmachine:~/sdk-examples$ rosservice call /sdk/core_mgr/ls 
cores: ['core-cameras_publisher-5699-1366048394', 'core-cameras_publisher-445-1366045831', 'core-cameras_publisher-31334-1366045214']
[ros - http://baxter.local:11311] rsdk@devmachine:~/sdk-examples$ rosservice type /sdk/core_mgr/rm 
baxter_msgs/RMCores
[ros - http://baxter.local:11311] rsdk@devmachine:~/sdk-examples$ rosservice call /sdk/core_mgr/rm core-cameras_publisher-5699-1366048394
err: 0
err_str: ''
[ros - http://baxter.local:11311] rsdk@devmachine:~/sdk-examples$ rosservice call /sdk/core_mgr/ls
cores: ['core-cameras_publisher-445-1366045831', 'core-cameras_publisher-31334-1366045214']
[ros - http://baxter.local:11311] rsdk@devmachine:~/sdk-examples$ rosservice call /sdk/core_mgr/rm core-cameras_publisher-5699-1366048394
err: 2
err_str: [Errno 2] No such file or directory: '/var/log/cores/core-cameras_publisher-5699-1366048394'
[ros - http://baxter.local:11311] rsdk@devmachine:~/sdk-examples$ 
```

## Documentation
- [[Basic Use Case|Core Dump Manager - Basic Use Case]]


## Troubleshooting
For common issues related to core dumps or files on Baxter, check out the [[Troubleshooting page|Robot Filesystem - Troubleshooting]].