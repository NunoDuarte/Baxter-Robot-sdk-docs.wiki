![**[Connect 4](http://www.hasbrotoyshop.com/connect-4-game-A5640)**](https://github.com/RethinkRobotics/sdk-docs/wiki/media/connect_four_logo.png)   
**[Connect 4](http://www.hasbrotoyshop.com/connect-4-game-A5640)**
## Summary
This tutorial describes how to setup and run the Baxter Research Robot Connect Four Demo.

* [[Installation/Prerequisites|Connect Four Demo#installationprerequisites]]
* [[Overview|Connect Four Demo#overview]]
* [[Tutorial|Connect Four Demo#tutorial]]
* [[IKFast|Connect Four Demo#ikfast]]
* [[Interfaces|Connect Four Demo#interfaces]]
* [[Related Examples/Tutorials|Connect Four Demo#related-examplestutorials]]
* [[Troubleshooting|Connect Four Demo#troubleshooting]]

## Installation/Prerequisites
**This tutorial requires a ROS distribution >= Groovy**

Check out the Baxter MoveIt configuration package into your [ROS workspace](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) (follow Catkin or rosbuild tab instructions accordingly)]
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