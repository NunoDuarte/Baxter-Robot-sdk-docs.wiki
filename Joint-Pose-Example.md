# Running Example Joint Pose Program:

Build the example code:

    cd ~/git/sdk-examples/baxter

    rosmake --pre-clean

Start the example joint pose program and examine help:

    rosrun joint_pose joint_pose.py -h

Usage: joint_pose.py [options]

Options:
  -h, --help            show this help message and exit

  -j JOYSTICK, --joystick=JOYSTICK
                        specify the type of joystick to use; xbox or logitech

  -o OUTPUTFILENAME, --output=OUTPUTFILENAME
                        filename for output

  -i INPUTFILENAME, --input=INPUTFILENAME
                        filename for playback

  -r RATE, --rate=RATE  rate for playback

## Start the example joint pose program using the keyboard to control Baxter:

        rosrun joint_pose joint_pose.py -k

        hit ? for help commands
        esc to exit example and disable the robot

## To use the example joint pose program using a joystick game controller to control the joints:

    rosrun joint_pose joint_pose.py -j logitech

From another shell:

    cd ~/sdk-examples

    ./init robot_hostname

    export ROS_IP=xxx.xxx.xxx.xxx

    rosrun joy joy_node

## Alternatively start both joint pose example and joy_node using the following ROS launch file:

    roslaunch joint_pose joint_pose_teleop.launch my_arg:="-j logitech"
