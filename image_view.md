It is sometimes convenient to view camera images outside of rviz.

cd to the sdk examples directory on the development workstation

    cd ~/<BaseDir>/sdk-examples

run init

    ./init.sh <baxter_hostname>

run ros image_view on any available camera topic

    rosrun image_view image_view image:=/cameras/left_hand_camera