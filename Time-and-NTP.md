## Overview
Baxter's on-robot time is kept accurate using the standard [NTP](http://networktimefoundation.org/projects/ntp-project/) time service.  The default configuration will set the robot's time once during startup each time the robot boots, and then will maintain a running NTP server that will gradually slew the time to keep the robot's system time in sync.  The default time servers are received from pool.ntp.org, but these can be configured by either providing the `ntp-servers` option from your DHCP host, or using the [ntpdc](http://www.eecis.udel.edu/~mills/ntp/html/ntpdc.html) tool to configure the running NTP server.

_Note: NTP was first enabled in version 0.6.2 of the RSDK. Make sure you are running rsdk-0.6.2 or above to use these services._

### Timezone
The robot's timezone can be set using the [[Field-Service-Menu|Field-Service-Menu-(FSM)]].  This does not affect the time kept by NTP as that will be based on UTC, however it will affect the offset used for the displayed system time.