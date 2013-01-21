The enable robot example program will allow you to enable/disable/reset/stop the robot. You can also get robot state.

To get help on enable_robot
    
    rosrun robot_control enable_robot.py -h

Help screen:

    enable_robot.py [ARGUMENTS]

    -h, --help      This screen
    -s, --state     Print current robot state

    -e, --enable    Enable the robot
    -d, --disable   Disable the robot
    -r, --reset     Reset the robot
    -S, --stop      Stop the robot

To get robot state:

    rosrun robot_control enable_robot.py -s

    enabled: False
    stopped: False
    error: False
    estop_button: 0
    estop_source: 0
