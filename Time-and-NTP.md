# Robot Time and NTP
> _**New in v0.6.2**_  

The Network Time Protocol ([NTP](http://networktimefoundation.org/projects/ntp-project/)) is run on the robot to keep the robot's system time accurate.

* Intro
* Overview
  - NTP
  - Parts of the System
* How to...
  - How to Check Robot Time
  - How to Fix Robot Time
* Configuration
  - Default
  - DHCP
  - ntpdc Tool
* Troubleshooting

===

## Introduction
By default, your robot will automatically use NTP to synchronize its system clock when connected to the internet.  Large offsets are corrected at boot, while small inaccuracies are handled gradually during run-time.

To correct your robot's time, reboot your robot while having it connected to the internet.

You can check the time on the robot with the `ntpdate` tool:
```bash
    $ ntpdate -q <robot_address>
    server 192.168.0.1, stratum 2, offset -0.000680, delay 0.03934
    15 Oct 18:32:31 ntpdate[7238]: adjust time server 192.168.52.242 offset -0.000680 sec  
```
This will tell you the difference between the robot's time and your computer's system clock.

If you cannot connect your Baxter to the internet or need to set a custom configuration, see the [[Configuration|Time and NTP#configuration]] Section.

## Overview
Baxter's on-board time is kept accurate using the standard [NTP](http://networktimefoundation.org/projects/ntp-project/) time service.  The default configuration will set the robot's time once during startup each time the robot boots, and then will maintain a running NTP server that will gradually slew the time to keep the robot's system time in sync.  The default time servers are received from pool.ntp.org, but these can be configured by either providing the `ntp-servers` option from your DHCP host, or using the [ntpdc](http://www.eecis.udel.edu/~mills/ntp/html/ntpdc.html) tool to configure the running NTP server.

_Note: NTP was first enabled in version 0.6.2 of the RSDK. Make sure you are running rsdk-0.6.2 or above to use these services._

### NTP on Baxter
NTP runs automatically on Baxter in two parts:

1. The `ntp-client` script runs on boot to **correct large time offsets.**
2. The `ntpd` service then runs an NTP timeserver to gradually keep the time accurate for **small time differences**.

### Using NTP with Baxter
Default settings should work for most people to keep Baxter's time accurate.  Users can query the status of the robot's NTP timeserver using various NTP tools including: ntpdate, ntpq, and ntpdc.

For the advanced users, the above NTP services can be configured using DHCP or the run-time ntpdc client.

### Default Use
By default the NTP services are configured to get four servers from the [NTP Pool Project](http://www.pool.ntp.org/) at pool.ntp.org.  On boot, if the robot can reach these servers -- i.e. if the robot can connect to the internet -- the `ntp-client` corrects the robot's time, setting it to the reference time from the servers in one big jump.  After this the robot's `ntpd` timeserver will continue to synchronize against these four servers.

### Setting the Time on Boot
In order to set large offsets, the boot-time `ntp-client` need to be able to connect to the configured NTP servers.  If using the default settings, this just means the robot can reach the internet.  If your robot cannot connect to the internet, or you wish to use different servers during boot time, you can provide those servers using the `ntp-servers` option in your DHCP servers configuration.

Using DHCP to provide the `ntp-servers` option is the standard way to provide NTP configuration information on a network.  Your local network may already be configured to provide this information.  If you need to correct the time locally, you can setup your own DHCP server on a local machine.

### Configuring the NTP Server at Run-Time
Use the `ntpdc` tool to configure the NTP server at run-time.

### Query the Time on the Robot
You can use the ntpdate tool for a simple reference check against the robot, or use the ntpq tool to check the status of the NTP timeserver and Baxter's synchronization, among other details.


### Timezone
NTP will sync your robot's time to "real-world" time, but you still need to set the robot's timezone.  The robot's timezone can be set using the [[Field-Service-Menu|Field-Service-Menu-(FSM)]].  This does not affect the time kept by NTP as that will be based on UTC, however it will affect the offset used for the displayed system time.

## How it Works

## Usage
<pre>
[10/2/13] - This document lists a few of the useful query and configuration commands for the NTP server on the robot.

ntpq - standard NTP query program: 
http://www.eecis.udel.edu/~mills/ntp/html/ntpq.html
ntpdc - special NTP query program (for configuration commands): http://www.eecis.udel.edu/~mills/ntp/html/ntpdc.html
ntpd - Network Time Protocol (NTP) daemon
Command Index - (all the commands available in the ntp.conf configuration file and the ntpdc(/future ntpq versions) tools. 
http://www.eecis.udel.edu/~mills/ntp/html/comdex.html
---

Test / use commands:

Query the time on the robot:
	$ ntpdate -q <robot_ip>

Query the status of the ntp server on the robot:
	$ ntpq -p <robot_ip>

Lists the known synchronization references (and their references) of the robot’s ntp server.  These are the servers and peer timeservers that the robot’s ntp daemon/server is trying to sync against.
The first character in a row indicates the current Selection status (‘*’ is good, ‘ ‘ (blank) is bad). See ‘Select Field’: http://www.eecis.udel.edu/~mills/ntp/html/decode.html#peer



Drop into interactive mode:
	$ ntpdc -i <robot_ip>
   OR
	$ ntpq -i <robot_ip>

[-i] Query known peers (same as -p option):
	ntpdc> pe
  OR
	ntpq> pe





ntpdc
[-i] Authenticate key for ntpdc:
	ntpdc> keyid 1
	ntpdc> passwd
	MD5 Password: _ <Copy&Paste middle value of first key in ntp.keys file here>

[-i] [auth] Test authentication by adding new server:
	ntpdc> addserver ntp0.rethink.cxm

[-i] [auth] Add a prefered server:
	ntpdc> addserver ntp0.rethink.cxm prefer

[-i] List peers (for unconfiging them):
	ntpdc> listpeers
	client blah.servers.net

[-i] [auth] Unconfig a peer/server:
	ntpdc> unconfig <peer_address>

use the peer address from listpeers command



</pre>
## Troubleshooting