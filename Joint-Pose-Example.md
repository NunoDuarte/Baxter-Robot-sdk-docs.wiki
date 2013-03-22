# Running Example Joint Pose Program:

## Summary
Joint Position Control Example.

## Overview
The joint pose example uses joint position control of Baxter's arms. Either the keyboard or a joystick can be used as a controller.

## Start the example joint pose program using the keyboard to control Baxter:

        $ rosrun joint_position keyboard.py

        hit ? for help commands
        esc to exit example and disable the robot

## To use the example joint pose program using a joystick game controller to control the joints:

First ensure that joy drivers are installed. 

    $ rospack find joy

If not run:

    $ sudo apt-get install ros-electric-joystick-drivers

To run the example:

    $ rosrun joint_position joystick.py logitech

From another shell:

    $ cd ~/sdk-examples

    $ ./init robot_hostname

    $ export ROS_IP=xxx.xxx.xxx.xxx

    $ rosrun joy joy_node

## Alternatively start both joint pose example and joy_node using the included ROS launch file:

    $ roslaunch joint_position joystick.launch joystick:=logitech

## You can start recording the joint positions at any time using:

    $ rosrun joint_position recorder.py <filename>

After you have finished recording, stop the joint_position program using <Ctrl-C> or hit one of the function 1 or 2 buttons on the game controller.

## You can now playback the recording using:

    $ rosrun joint_position file_playback.py <filename>