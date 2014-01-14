[![Connect 4](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_logo.png)](http://www.hasbro.com/games/en_US/shop/details.cfm?R=80FB5BCA-5056-9047-F5F4-5EB5DF88DAF4:en_US&catType=all%20games)
## Summary
This demonstration allows Baxter to play Connect 4!

* [[Installation/Prerequisites|Connect Four Demo#installationprerequisites]]
* [[Overview|Connect Four Demo#overview]]
* [[Tutorial|Connect Four Demo#tutorial]]
* [[IKFast|Connect Four Demo#ikfast]]
* [[Interfaces|Connect Four Demo#interfaces]]
* [[Related Examples/Tutorials|Connect Four Demo#related-examplestutorials]]
* [[Troubleshooting|Connect Four Demo#troubleshooting]]

## Installation/Prerequisites
**Required:**
* A Baxter Robot with a SDK software version >= 0.7.0
* A development PC setup with >= 0.7.0 software (development branch latest)
* A Connect 4 game board and pieces
* At least one Baxter Electric Gripper

Check out the baxter_sandbox software (where Connect 4 demo is hosted) into your ROS workspace
```bash
    $ cd ~/ros_ws/src
    $ git clone https://github.com/ros-planning/moveit_robots.git
```

The follow debian packages are required for using MoveIt! with Baxter
```bash
    # Make sure to update your sources
    $ sudo apt-get update
    # Install MoveIt!
    $ sudo apt-get install ros-groovy-moveit-full
```

Run `catkin_make` to make the new additions to your ROS workspace
```bash
    $ cd ~/ros_ws/
    $ ./baxter.sh
    $ catkin_make
```

## Overview
MoveIt! motion planning framework provides capabilities including Kinematics (IK, FK, Jacobian), Motion Planning (OMPL, SBPL, CHOMP) integrated as MoveIt! plugins, Environment Representation (robot representation, environment representation, collision checking, contraint evaluation), execution using move_groups, benchmarking, warehouse database for storage (scenes, robot states, motion plans), a C++/Python API and more!