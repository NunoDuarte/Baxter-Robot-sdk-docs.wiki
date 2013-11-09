## Summary
The Joint Position Control Examples demonstrate how to use position control to move and sense the arm based on joint angles.  Examples include keyboard or joystick based user control of arm angles, along with complementary example programs to record and playback joint positions.

* [[Overview|Joint Position Example#overview]]
* _Running the Example:_
   * [[Keyboard Control|Joint Position Example#keyboard-control]]
   * [[Joystick Control|Joint Position Example#joystick-control]]
      * [[(Alternative) Manual Start|Joint Position Example#alternative-manual-start]]
* [[Recording Joint Positions|Joint Position Example#recording-joint-positions]]
* [[Playback Recordings|Joint Position Example#playback-recordings]]

## Overview
The joint_position example allows control of Baxter's arm in joint position mode. Either the keyboard or a joystick can be used as a controller. Joint names are labeled below.

[[/media/joint_description.png|width=340px|height=386px]]

_**Note:** For control of Head Joints, see the [[Head Wobbler Example|Head Movement Example]]._

## Keyboard Control
Start the example joint_position program using the keyboard to control Baxter:
```bash
$ rosrun baxter_example joint_position_keyboard.py
```
```bash
    hit ? for help commands
    esc to exit example and disable the robot
```

## Joystick Control
To run the example joint_position program using a joystick game controller to control the joints:

First ensure that joy drivers are installed. 

    $ rospack find joy

If not run:

    $ sudo apt-get install ros-groovy-joystick-drivers


_**For Beta 0.7 Version:**_ To run the example:
```bash
$ roslaunch baxter_examples joint_position_joystick.launch joystick:=<joystick_type>  
```

Where `<joystick_type>` is 'xbox', 'logitech', or 'ps3'.  
_(If using a ps3, make sure you run the node from the ROS ps3joy package in a separate sudo terminal.  See instructions here: [ps3joy](http://www.ros.org/wiki/ps3joy/Tutorials/PairingJoystickAndBluetoothDongle) )_

_**For Beta 0.6 Version:**_ To run the example:
```bash
$ rosrun joint_position joystart <joystick_type>  
```
Where `<joystick_type>` is 'xbox', 'logitech', or 'ps3'.  
_(If using a ps3, make sure you run the node from the ROS ps3joy package in a separate sudo terminal.  See instructions here: [ps3joy](http://www.ros.org/wiki/ps3joy/Tutorials/PairingJoystickAndBluetoothDongle) )_

> _**For Alpha Version:**_ To run the example:
```bash
$ roslaunch joint_position joystick.launch joystick:=logitech
```
**Note:** This method uses an included ROS launch file to start both joint_position example and joy_node using the roslaunch tool. You can exit the joint_position example by hitting any keyboard key, however you will have to ctrl-c to also cleanup the joy_node.

### Joystick Button Mappings
**NOTE: Don't forget to calibrate each gripper before using gripper open/close.**  


_(And no, the 'joystick left <-> robot right' mappings are not typos; they assume the user is in front of the robot when using the joystick.)_

[[/media/Joystick.jpg]]

Buttons | Action                       | Buttons | Action
--- | ---                              | --- | ---
Function 1 or 2 _(e.g. Select/Select)_ | Help | _\<Any Keyboard key\>_ | Quit
 |  |  | 
Left Button (X)     | right: gripper calibrate      | Right Button (B)   | left: gripper calibrate
Top Button (Y)    |           | Bottom Button (A)  | 
 |  |  | 
Left Trigger _[PRESS]_    | right: gripper close  | Right Trigger _[PRESS]_    | left: gripper close
Left Trigger _[RELEASE]_  | right: gripper open   | Right Trigger _[RELEASE]_  | left: gripper open
Left Bumper               | right: cycle `<current joints> +1`   | Right Bumper               | left: cycle `<current joints> +1`

Stick Axes | Action
--- | --- 
Left Stick Horizontal    | right:  increase/decrease `<current joint 1>` (s0)
Left Stick Vertical    | right:  increase/decrease `<current joint 2>` (s1)
Right Stick Horizontal   | left:  increase/decrease `<current joint 1>` (s0)
Right Stick Vertical   | left:  increase/decrease `<current joint 2>` (s1)

Press any keyboard key to quit.  

**Note:**  The left and right bumper buttons will cycle through the joints that are controlled with the left and right stick (`<current joint 1>` and `<current joint 2>`).  The order the joints are cycled through is S0-S1-E0-E1-W0-W1-W2.

### Alternative Manual Start
Alternatively, you can run the joint_position **example** and the **joy_node** (joystick driver) independently in their own shells:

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
$ rosrun baxter_examples joint_position_joystick.py -j xbox
```

For the joystick examples to work, the joy_node driver must be running at the same time as the example.  Using any of the other one-line launch commands to start the joystick examples is really just using a short-cut to start two programs at once.

## Recording Joint Positions
You can start recording the joint positions at any time using:
```bash
$ rosrun baxter_examples joint_record.py <filename>


```
After you have finished recording, stop the joint_position program using \<Ctrl-C\> or hit one of the function 1 or 2 buttons on the game controller.

## Playback Recordings
You can now playback the recording using:
```bash
$ rosrun baxter_examples joint_playback.py <filename>
```