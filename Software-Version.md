It is convenient to report the software version running on the robot when reporting a ticket.

1. cd to the sdk examples directory on the development workstation
    ```bash
    $ cd ~/<BaseDir>/sdk-examples
    ```
2. Run init.sh
    ```bash
    $ ./init.sh <baxter_hostname>
    ```
3. Run rosparm to get the software version
    ```bash
    $ rosparam get /rethink/software_version
    ```
