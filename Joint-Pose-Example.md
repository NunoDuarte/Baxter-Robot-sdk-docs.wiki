# Running Example Joint Pose Program:

## Summary
Joint Position Control Example.

## Overview
The joint pose example uses joint position control of Baxter's arms. Either the keyboard or a joystick can be used as a controller. Joint names are labeled below.

[[media/joint_description.png|width=340px|height=386px]]

## Keyboard Control
Start the example joint pose program using the keyboard to control Baxter:

        $ rosrun joint_position keyboard.py

        hit ? for help commands
        esc to exit example and disable the robot

## Joystick Control
To use the example joint pose program using a joystick game controller to control the joints:

First ensure that joy drivers are installed. 

    $ rospack find joy

If not run:

    $ sudo apt-get install ros-electric-joystick-drivers

To run the example:

    $ roslaunch joint_position joystick.launch joystick:=logitech

**Note:** This method uses an included ROS launch file to start both joint pose example and joy_node using the roslaunch tool. You can exit the joint_position example by hitting any keyboard key, however you will have to ctrl-c to also cleanup the joy_node.

**Joystick button mappings are as follows**:

[[media/Joystick.jpg]]

rightTrigger: left gripper close

rightTrigger: left gripper open

leftTrigger: right gripper close

leftTrigger: right gripper open

leftStickHorz: right inc S0

leftStickHorz: right dec S0

rightStickHorz: left inc S0

rightStickHorz: left dec S0

leftStickVert: right inc S1

leftStickVert: right dec S1

rightStickVert: left inc S1

rightStickVert: left dec S1

rightBumper: left: cycle joint

leftBumper: right: cycle joint

btnRight(B): left calibrate

btnLeft(X): right calibrate

function1: help

function2: help

press any key to stop. 

**Note:**  The left and right bumper buttons will cycle through the joints that are controlled with the left and right stick.  The order the joints are cycled through is S0-S1-E0-E1-W0-W1-W2.

### Alternative Manual Start
Alternatively, you can run the joint pose example and the joy_node (joystick driver) independently in their own shells:

To run the example program:

    $ rosrun joint_position joystick.py logitech

From another shell, initialize an environment and run the joy_node:

    $ cd ~/sdk-examples

    $ ./init robot_hostname

    $ export ROS_IP=xxx.xxx.xxx.xxx

    $ rosrun joy joy_node

## Recording Joint Positions
You can start recording the joint positions at any time using:

    $ rosrun joint_position recorder.py <filename>

After you have finished recording, stop the joint_position program using \<Ctrl-C\> or hit one of the function 1 or 2 buttons on the game controller.

## Playback Recordings
You can now playback the recording using:

    $ rosrun joint_position file_playback.py <filename>
