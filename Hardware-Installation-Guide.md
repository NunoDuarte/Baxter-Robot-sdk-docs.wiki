These steps describe the setup of a brand new Baxter with the user-supplied development workstation.

## Required equipment:

    1 Baxter Robot 
    1 Baxter pedestal (if using)
    2 Baxter end effectors (if using)
    1 Allen wrench for gripper installation (provided in gripper kit)
    1 Adjustable wrench
    1 Network switch
    2 Ethernet network cables

## Installation steps:

* Before you begin: make sure you read the <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/BaxterPreDeliveryGuide.pdf" target="_blank">Baxter Pre-Delivery Guide</a> to prepare the workspace for Baxter and to collect the tools needed to install Baxter.
* If using a pedestal, unpack that first, and follow the <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/PedestalInstallationGuide.pdf" target="_blank">provided instructions</a> to assemble the pedestal before unboxing the robot itself.
* Unpack Baxter and follow the <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/BaxterInstallationGuide.pdf" target="_blank">provided instructions</a> to mount Baxter on a pedestal or on a table top with the provided bolts. 
* Unpack gripper boxes (if using) and follow the provided instructions to mount grippers to the tool plate on Baxter.
   * Instructions for the linear electric gripper may be found <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/ParallelGripperInstallationGuide.pdf" target="_blank">here</a>.
   * Instructions for the vacuum gripper may be found <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/VacuumGripperInstallationGuide.pdf" target="_blank">here</a>.
* Connect power to Baxter.  
* Connect power the Ethernet switch.
* Connect the Ethernet port on Baxter to the Ethernet switch.
* Connect your development workstation to the Ethernet switch. Instructions on development workstation setup may be found <a href="https://github.com/RethinkRobotics/sdk-docs/wiki/Development-Workstation-Setup">here</a>.
* Boot up the development workstation.
* Turn Baxter on by pressing the green power button on the back panel.

Note that some of the product collateral is geared towards the Baxter Standard Robot and refers to software modules not provided in the Baxter Research Robot.  We will update the product collateral over time.

## Hardware block diagram

[[RSDK_Arch.jpg|width=600px|height=800px]]

Next Steps:

[[Development Workstation Setup]]