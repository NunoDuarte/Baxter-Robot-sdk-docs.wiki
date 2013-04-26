It is convenient to report the software version with a ticket.

1. cd to the sdk examples directory on the development workstation

        $ cd ~/<BaseDir>/sdk-examples

2. Run init

        $ ./init.sh <baxter_hostname>

3. Run rosparm to get the software version

        $ rosparam get /rethink/software_version