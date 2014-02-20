[![Connect 4](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_logo.png)](http://www.hasbro.com/games/en_US/shop/details.cfm?R=80FB5BCA-5056-9047-F5F4-5EB5DF88DAF4:en_US&catType=all%20games)
## Summary
This demonstration allows Baxter to play Connect 4!

* [[Installation/Prerequisites|Connect Four Demo#installationprerequisites]]
* [[Video|Connect Four Demo#video]]
* [[Overview|Connect Four Demo#overview]]
* [[Hardware Setup|Connect Four Demo#hardware-setup]]
* [[Tutorial|Connect Four Demo#tutorial]]
* [[Interfaces|Connect Four Demo#interfaces]]
* [[Related Examples/Tutorials|Connect Four Demo#related-examplestutorials]]
* [[Troubleshooting|Connect Four Demo#troubleshooting]]

## Video
[![Youtube Screenshot](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_youtube.png)](https://www.youtube.com/watch?v=65HvMaUKnf4)

## Installation/Prerequisites
**Required:**
* [A Baxter Robot with a SDK software version >= 0.7.0](https://github.com/RethinkRobotics/sdk-docs/wiki/Installing-the-Research-SDK)
* A development PC setup with >= 0.7.0 software (development branch latest)
* A Connect 4 game board and pieces
* At least one Baxter Electric Gripper
* A game piece feeder ([[instructions for building below|Connect Four Demo#creating-the-game-piece-feeder]])

Check out the baxter_sandbox software (where Connect 4 demo is hosted) into your ROS workspace
```bash
    $ cd ~/ros_ws/src
    $ git clone https://github.com/RethinkRobotics/baxter_sandbox.git  
```
This demo requires the ability to specify the precision of joint position moves. This is availble in the development of the baxter_interface repository.
```bash
    $ cd ~/ros_ws/src/baxter_interface
    $ git checkout development
    $ git pull
```
Run `catkin_make` to build the new additions in your ROS workspace
```bash
    $ cd ~/ros_ws/
    $ ./baxter.sh
    $ catkin_make
```

## Overview
Connect Four is a two player, turn based game, where each player tries to align four game pieces either horizontally, vertically or diagonally in the 7x6 game board. This demonstration was inspired by [Victor Allis' Masters Thesis - A Knowledge-based Approach of Connect-Four](http://www.informatik.uni-trier.de/~fernau/DSL0607/Masterthesis-Viergewinnt.pdf) (although Baxter is currently not nearly this good!), during a one week hackathon.  

This demonstration exemplifies Baxter's SDK 0.7 software advances, including manipulation/accuracy improvements, as well as OpenCV usage for perception of the board state, and a minimax strategy implementation.


##Hardware Setup

### Modifying Baxter's Fingertips
The shape (particularly the lips around the edges) of the Connect 4 game pieces required some modification of the gripper fingertips allowing Baxter to grasp the pieces solidly.

To do this, simply file down plastic fingertips allowing the parallel gripper to close solidly on the center of the piece.
![Gripper Filed 1](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_gripper_1.png)
![Gripper Filed 2](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_gripper_2.png)

During modification, test that the gripper has a solid grasp on the piece using the gripper_cuff_control example:
```bash
    $ rosrun baxter_examples gripper_cuff_control.py
```
### Creating the game piece feeder
It will be necessary to create a feeder which will provide Baxter with pieces for grasping in a static location.

80x20 was used to create a feeder which will backfill the  pieces some static location -  

![Piece Feeder 1](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_feeder_1.png)
![Piece Feeder 2](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_feeder_2.png)
![Piece Feeder 4](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_feeder_4.png)

The end of the extruded portion was bent, to stop the pieces from further rolling. Adding the rubber finger tip over this allowed for a gentle stop.

![Piece Feeder 5](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_feeder_5.png)
![Piece Feeder 6](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_feeder_6.png)

### Board and Feeder Placement
Choosing an appropriate location for the game board and feeder is important due to Baxter's manipulation space.

Place the game board and feeder in a location where Baxter will be able to manipulate pieces into each of the board slots (Adding 10cm for approach/retreats in the Z-axis), and pick game pieces appropriately. Grasping the limb and entering it into zero-g mode should allow you to verify these locations.

It is advised to use double sided tape to prevent the game board/feeder from moving during play.  

![Game Board Tape](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_board_1.png)
![Piece Feeder Tape](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_feeder_3.png)

## Tutorial
### Running the Demo
Verify that the robot is enabled from an [[RSDK terminal session|RSDK shell]], ex:
```bash
    $ rosrun baxter_tools enable_robot.py -e
```

#### Starting/Configuring the Perception
Start the vision from an [[RSDK terminal session|RSDK shell]], making sure to define which hand camera we will use, ex:
```bash
    $ rosrun connect_four connect_vision.py -l right
```

Resulting in the connect four vision gui being launched

![Vision 1](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_vision_1.png)

Grasp the cuff, placing Baxter's hand camera in a location where he will be able to see all placements locations on the board (such as above). Be sure that the fingers or a grasped game piece will not occlude the board.

Click and drag all four corners corners of the ROI (Region Of Interest) selector (green quadrilateral) to locations at the edge of the game board.

![Vision 2](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_vision_2.png)
![Vision 3](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_vision_3.png)

Resulting in  

![Vision 4](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_vision_4.png)

The 'Yellow' subwindow describes the perceived yellow game pieces. This is done in HSV space, identifying yellow pixels based on a chosen hue range.

![Vision yellow](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_vision_yellow.png)

Likewise, the 'Red' subwindow describes observed red game pieces.

![Vision red](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_vision_red.png)

Because we have a known grid size, 7x6, and a user selected ROI describing the whole of the game board, the perception is done by counting the observed yellow/red pixels in each grid location. We then threshold (configurable with the slider on the main window) on the total count of pixels per grid location.

The result is overlaid on the following image. The numbers 1 and 2 denote that Baxter has seen the placed pieces.

![Vision Board](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_vision_board_state.png)

This exact structure 7x6 matrix, is published on the topic ```/vision/connect_four_state``` as a string, where 0's denote unoccupied, 1 denoting red, 2 denoting yellow.

**Important Note:**  You may need to adjust the gain for the camera based on the lighting. This has been provided through a slider at the top of the main window. Adjust this to a level where the yellow and red subwindows look to be observing the game pieces regularly.

**Important Note:** You will need to adjust the ROI so that in the 'Board State' window's grid is filled accurately with the actual game board locations. Making sure that the locations do not cross into multiple grid locations as this will cause false positives.

#### Running a New Game
After starting the vision as shown above, from another [[RSDK terminal session|RSDK shell]], start a new Connect Four game, defining which limb you will be using, as well as the color of Baxter's game pieces, ex:
```bash
    # We will use the right arm, where Baxter is playing with the red pieces
    $ rosrun connect_four connect_game.py -l right -c red
```

There are four limb configurations the player will need to specify, the camera location (where the game board can be observed through the hand camera), the game piece pick location (from the feeder), the left most board location (from Baxter's perspective), and the right most board location.

These locations will be saved to a file for convenience for future games.

You will be prompted to use these previously specified locations:

```bash
    Would you like to use the previously found pick and place locations (y/n)?
```

Specifying 'y' will jump you to the start of the game.

Specifying 'n' will allow you to record the required locations for your setup.

```bash
    Move right arm into a location allowing the camera to see the board - press Circle button to confirm
```

The circle button here, refers to the circle button on the cuff on the chosen limb.

Likewise, you will specify the game piece pick location with the circle button. The gripper will grasp your game piece.

You will then be prompted to:

```bash
Move Gripper into left most drop slot - press Dash button to record
```
Move the limb so that the held game piece is just inside the left most (from Baxter's perspective) drop slot, where if released would result in a successful placement. Press the dash button.

Do the same for the right most drop slot.

The manipulation portion will then be able to create/segment a vector across the top of the game board identifying the other place locations. It will also use the IK solver service to find an appropriate approach for the piece pick location, and each of the place locations 5cm above in the z-axis.

The hand camera will then go back to the camera observation location, prompting you to validate the ROI. This simply allows you to make any final adjustments so that the 'Board State' window is appropriately populated.

You will then enter your name and a difficulty level (1-4). This difficulty level describes the depth of recursion in which Baxter will explore the search tree in the minimax implementation. 1 being the easiest, 4 being the hardest. Please feel free to make this demo better by submitting pulls with improvements in Baxter's gameplay!!

Lastly, you will choose who will go first.

That's it! Game on!

If you come across any issues please see the below troubleshooting section, or post to the forum!

## Interfaces
### ROS APIs
_See the [[API Reference|API Reference]] page for details._  
* Joint Position Commands - /robot/limb/\<left/right\>/joint_command  
[baxter_core_msgs/JointCommand]
* Baxter Hand Cameras - /cameras/\<left/right\>\_hand_camera/image  
[sensor_msgs/Image]
* IK Solver Service: `/ExternalTools/<limb>/PositionKinematicsNode/IKService`

### baxter_interface APIs
* Limb class: `limb.py`

## Related Examples/Tutorials
* [Joint Position File Playback Example](https://github.com/RethinkRobotics/sdk-docs/wiki/Joint-Position-Example)
* [Inverse Kinematics Example](https://github.com/RethinkRobotics/sdk-docs/wiki/IK-Service-Example)  

## Troubleshooting
### The arm is moving oddly/colliding with the board/table  
It is possible that the IK solutions found may have resulted in an 'elbow down' configuration causing the motion between positions to be large causing the collision.

Restart the demo recording new joint configurations. Make sure that the arm is capable of reaching 5cm above the board across all positions while holding the limb in zero-g mode.

### Baxter is not seeing the user moves or seeing moves that didn't happen.  
The vision portion of the program is not configured correctly.

Please verify that the ROI (dragging the blue circles overlaid on the image to the corners of the game board) of the board slots line up with the projected image grid ('Board State' subwindow), and that the gain is set (sliding the gain slider) so that the pieces are identified in the red and yellow subwindows accurately (lighting dependent).