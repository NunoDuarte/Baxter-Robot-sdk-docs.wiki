# Use FTP to View Baxter Log Files
## Summary
Using a simple FTP folder, you can get and view log files off of Baxter for help when debugging.

[[media/debug/ftp_main.png]]

## Overview
Baxter stores logs of the processes it runs in log files on-board the robot.  These log files can contain useful information for debugging a robot-side issue with your RSDK Baxter.  Users can access the log files on the robot via FTP.  Inside the FTP directory there are Baxter-specific log files from the robotics software on the robot, and standard Linux system log files from the computer inside.

## Usage
Connect to Baxter's FTP at the robot's IP address, or using the avahi "hostname.local" format.  For example, in a compatable browser (Windows Explorer, Chrome, or Firefox) go to `ftp://192.168.0.33` or `ftp://baxterP0007.local`.  Alternatively, use a command line FTP program:

    $ ftp baxterP0007.local
    $ ls
    hlr-log
    sys-log

## Log Files
There are two directories of log files.  In the 'hlr-log' directory you will find 'rethink.log', which contains useful log output from the robotic software running on Baxter.

Inside the 'sys-log' directory, you will find standard Linux system logs such as 'dmesg' and 'rc.log'.


