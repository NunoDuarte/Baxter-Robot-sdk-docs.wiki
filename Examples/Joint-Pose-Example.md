# Running Example Joint Pose Program:

## Summary
The Joint Position Control Examples demonstrate how to use position control to move and sense the arm based on joint angles.  Examples include keyboard or joystick based user control of arm angles, along with complementary example programs to record and playback poses.

* [[Overview|Joint Pose Example#overview]]
* _Running the Example:_
   * [[Keyboard Control|Joint Pose Example#keyboard-control]]
   * [[Joystick Control|Joint Pose Example#joystick-control]]
      * [[(Alternative) Manual Start|Joint Pose Example#alternative-manual-start]]
* [[Recording Joint Positions|Joint Pose Example#recording-joint-positions]]
* [[Playback Recordings|Joint Pose Example#playback-recordings]]

## Overview
The joint pose example uses joint position control of Baxter's arms. Either the keyboard or a joystick can be used as a controller. Joint names are labeled below.

[[/media/joint_description.png|width=340px|height=386px]]

_**Note:** For control of Head Joints, see the [[Head Wobbler Example|Head Movement Example]]._

## Keyboard Control
Start the example joint pose program using the keyboard to control Baxter:
```bash
$ rosrun joint_position keyboard.py
```
```bash
    hit ? for help commands
    esc to exit example and disable the robot
```

## Joystick Control
To use the example joint pose program using a joystick game controller to control the joints:

First ensure that joy drivers are installed. 

    $ rospack find joy

If not run:

    $ sudo apt-get install ros-electric-joystick-drivers

To run the example:
```bash
$ roslaunch joint_position joystick.launch joystick:=logitech
```

**Note:** This method uses an included ROS launch file to start both joint pose example and joy_node using the roslaunch tool. You can exit the joint_position example by hitting any keyboard key, however you will have to ctrl-c to also cleanup the joy_node.

**Joystick button mappings are as follows**:

[[/media/Joystick.jpg]]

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
Alternatively, you can run the joint pose **example** and the **joy_node** (joystick driver) independently in their own shells:

1. Initialize an environment and run the `joy_node`:
```bash
$ cd ~/sdk-examples
$ ./init <robot_hostname>
$ export ROS_IP=<xxx.xxx.xxx.xxx>

$ rosrun joy joy_node
```

2. From *another shell*, repeat the initialization and run the example program:
```bash
# repeat lines 1-3 above
$ rosrun joint_position joystick.py logitech
```

For the joystick examples to work, the joy_node driver must be running at the same time as the example.  Using any of the other one-line launch commands to start the joystick examples is really just using a short-cut to start two programs at once.

## Recording Joint Positions
You can start recording the joint positions at any time using:
```bash
$ rosrun joint_position recorder.py <filename>
```
After you have finished recording, stop the joint_position program using \<Ctrl-C\> or hit one of the function 1 or 2 buttons on the game controller.

## Playback Recordings
You can now playback the recording using:
```bash
$ rosrun joint_position file_playback.py <filename>
```
