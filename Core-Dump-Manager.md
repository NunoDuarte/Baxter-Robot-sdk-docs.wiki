## Summary
Use the Core Manager services to remove old core dump files from your robot's harddrive.

* [[Overview|Core Dump Manager#overview]]
* [[Quickstart|Core Dump Manager#quickstart]]
* [[Usage|Core Dump Manager#usage]]
* [[Documentation|Core Dump Manager#documentation]]
* [[Troubleshooting|Core Dump Manager#troubleshooting]]

## Overview
When a program crashes, it may create a [core dump](http://en.wikipedia.org/wiki/Core_dump) file to record the state of the machine at the time of the crash.  This should not happen very often, as it is usually a sign of an unexpected behavior or error in the system.  In the event a core dump does occur on Baxter, these files are stored in the `/sys-log/cores/` directory in Baxter's [[FTP Logs Server|Use FTP to View Baxter Log Files]].

During normal operation, there should be no need to worry about these files.  However, if a user does get core dumps and wishes to delete the sometimes large files, the RSDK provides two tools for doing so in the form of ROS Services.  The first service returns a list of core dump file names if any exist currently on the robot.  The second service takes one of these file names as an argument and removes (deletes) the core dump file off the robot.

## Quickstart
List existing core dumps:
```bash
$ rosservice call /sdk/core_mgr/ls 
cores: ['core-filename-111', 'core-filename-222']
```
Delete specified core dump:
```bash
$ rosservice call /sdk/core_mgr/rm 'core-filename-111'
err: 0
err_str: ''
```

## Usage
Remove core dump files with the Core Manager in two steps:

1.  _Get the File Name_  
  - Use the **List Cores** ROS Service to check for any core files on the robot and get a list of file names.
2.  _Call the Delete Service_  
  - Once you have the name of a core file you don't want any more, you can use the second Core Manager service, **Remove Cores**, to delete the file off the robot.

You can call the two [ROS Services](http://www.ros.org/wiki/Services) from the command-line using the standard [rosservice](http://www.ros.org/wiki/rosservice) tool, e.g:  `$ rosservice call <service_name> [arguments]`.  The service Type will show you the arguments (if any) and the format of the return values.

_**Tip:** You can also easily identify core dumps using the [[Baxter FTP Server|Use FTP to View Baxter Log Files]], looking under the `/sys-log/cores` directory._

### List Cores Service
Call this service to return a list of core dump files currently on Baxter.  There are no arguments and the file names are returned as an array of strings.

* **ROS Service Name:**  `/sdk/core_mgr/ls`  
* **ROS Service Type:**  [`baxter_msgs/LSCores`][baxter_msgs-LSCores]  
    
    ```bash
    $ rosservice call /sdk/core_mgr/ls 
    ```
    _Returns:_
    ```bash
    cores: ['<core-file-name-1>', '<core-file-name-2>', ... '<core-file-name-3>']
    ```

The List Cores service will return an empty array if there are no core dumps currently on the robot.

### Remove Cores Service
Call this service with the name of the core dump file you wish to remove and it will delete the file off Baxter's harddrive.  From the command line, the file name string can be given as an argument with or without quotes.

* **ROS Service Name:**  `/sdk/core_mgr/rm`  
* **ROS Service Type:**  [`baxter_msgs/RMCores`][baxter_msgs-RMCores]  
    
    ```bash
    $ rosservice call /sdk/core_mgr/rm <core-file-name>
    ```
    _Returns:_
    ```bash
    # No error
    err: 0
    err_str: ''
    
    # Error
    err: <error_number>
    err_str: '<error_string>'
    ```

Upon a successful delete, the **Remove Cores** service will return with 0 in the `err` field.  If `err` is a non-zero value, an error occurred while attempting to remove the file and further information for the error code can be found in the `err_str` field.

### Examples
List and remove a single core dump:
```bash
$ rosservice call /sdk/core_mgr/ls 
cores: ['core-cameras_publisher-5699-1366048394', 'core-cameras_publisher-445-1366045831', 'core-cameras_publisher-31334-1366045214']
$ rosservice call /sdk/core_mgr/rm core-cameras_publisher-5699-1366048394
err: 0
err_str: ''
$ rosservice call /sdk/core_mgr/ls
cores: ['core-cameras_publisher-445-1366045831', 'core-cameras_publisher-31334-1366045214']
```

Attempt to remove a non-existant core dump and fail:
```bash
$ rosservice call /sdk/core_mgr/ls
cores: ['core-cameras_publisher-445-1366045831', 'core-cameras_publisher-31334-1366045214']
$ rosservice call /sdk/core_mgr/rm core-cameras_publisher-5699-1366048394
err: 2
err_str: [Errno 2] No such file or directory: '/var/log/cores/core-cameras_publisher-5699-1366048394'
```

## Documentation
### View Core Files on FTP Server
By looking on Baxter's FTP server, you can navigate to the 'sys-logs' >> 'cores' directory to see any current core dumps.  This view will additionally show you the size and (robot) time when the files were created.  Normally the directory will be empty; this is a good thing.

[[media/core_mgr-ftp-scrshot.png|align=center]]

## Troubleshooting
For common issues related to core dumps or files on Baxter, check out the [[Troubleshooting page|Robot Filesystem - Troubleshooting]].


<span id="refLinks">&nbsp;</span>
[baxter_msgs-LSCores]: <http://github.com/RethinkRobotics/sdk-examples/blob/development/baxter/baxter_msgs/srv/LSCores.srv>
[baxter_msgs-RMCores]: <http://github.com/RethinkRobotics/sdk-examples/blob/development/baxter/baxter_msgs/srv/RMCores.srv>