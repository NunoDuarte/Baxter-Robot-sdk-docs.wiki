The "Robot State" refers to the state variable that shows whether the robot (motors) are enabled or disabled, if the e-stop is engaged, and if there are any hardware errors.


* [[Quickstart|Robot State and EStop#quickstart]]
* [[Overview|Robot State and EStop#overview]]
* [[EStop and Error States|Robot State and EStop#estop-and-state-message]]
* [[More Information|Robot State and EStop#more-information]]


## Quickstart
Use the [[`enable_robot`|Enable Robot Example]] tool with various arguments to enable the robot or check its current state.

## Overview
The "Robot State" refers to the state variable that shows whether the robot (motors) are enabled or disabled, if the e-stop is engaged, and if there are any hardware errors.

## EStop and State Message
Below are various state messages and what they mean and indicate.  The third column tells you the Resolution to follow if having a problem and you see this message.

|  Message               | EStop State / Error Meaning | Resolution |
| ---------------------- | --------------------------- | ---------- |
| `enabled: False`  | Robot is disabled; Power to motors is OFF  | [[Enable robot|Enable Robot Example]] |
| `estop_button: 1`  | E-Stop button is engaged or loose.      |  |
| `estop_button: 2`  | S/W Stop was called.             |  |
| `estop_button: 3`  | E-Stop button now disengaged (released), but not reset yet.  |  |
|                        |                             |  |


### EStop States
Below is the raw contents of the [`baxter_core_msgs/AssemblyState`][baxter_core_msgs-AssemblyState] Message from the `/robot/state` topic.  The contents explain the meaning of the `estop_button` and `estop_source` fields.
```bash
$ rosmsg show baxter_core_msgs/AssemblyState -r
bool enabled             # true if enabled
bool stopped             # true if stopped -- e-stop asserted
bool error               # true if a component of the assembly has an error
#
# The following are specific to the robot top-level assembly:
uint8  estop_button      # One of the following:
  uint8   ESTOP_BUTTON_UNPRESSED = 0   # Robot is not stopped and button is not pressed
  uint8   ESTOP_BUTTON_PRESSED   = 1
  uint8   ESTOP_BUTTON_UNKNOWN   = 2   # STATE_UNKNOWN when estop was asserted by a non-user source
  uint8   ESTOP_BUTTON_RELEASED  = 3   # Was pressed, is now known to be released, but robot is still stopped.
#
uint8  estop_source      # If stopped is true, the source of the e-stop.  One of the following:
  uint8  ESTOP_SOURCE_NONE      = 0   # e-stop is not asserted
  uint8  ESTOP_SOURCE_USER      = 1   # e-stop source is user input (the red button)
  uint8  ESTOP_SOURCE_UNKNOWN   = 2   # e-stop source is unknown
  uint8  ESTOP_SOURCE_FAULT     = 3   # MotorController asserted e-stop in response to a joint fault
  uint8  ESTOP_SOURCE_BRAIN     = 4   # MotorController asserted e-stop in response to a lapse of the brain heartbeat

```

This table shows example scenarios of various E-Stop states and the corresponding robot state message that would be published.

<table style="vertical-align:top">
<thead>
<th>Message</th>
<th>EStop State / Error</th>
<th>Resolution</th>
</thead>
<tbody>

<tr>
<td valign="top">
  <pre><code>enabled: <b>True</b>
stopped: False
error: False
estop_button: 0
estop_source: 0</code></pre>
</td>
<td valign="top">
  (Good) Robot is enabled; E-Stop is connected and disengaged.
</td>
<td valign="top">
</td>
</tr>

<tr>
<td valign="top">
  <pre><code>enabled: False
stopped: False
error: False
estop_button: 0
estop_source: 0</code></pre>
</td>
<td valign="top">
  (Good) EStop connected and not triggered; robot disabled; or robot reset.
</td>
<td valign="top">
  Use the <a href="Enable-Robot-Example">enable_robot</a> tool to enable the robot:<br/>
  <code>$ rosrun baxter_tools enable_robot.py -e</code>
</td>
</tr>

<tr>
<td valign="top">
  <pre><code>enabled: False
stopped: <b>True</b>
error: <b>True</b>
estop_button: <b>1</b>
estop_source: <b>1</b></code></pre>
</td>
<td valign="top">
  E-Stop is engaged; Or E-Stop has come loose.
</td>
<td valign="top">
  Disengage the E-Stop, make sure it is firmly connected to the robot, then reset the robot.
</td>
</tr>

<tr>
<td valign="top">
  <pre><code>enabled: False
stopped: <b>True</b>
error: False
estop_button: <b>3</b>
estop_source: <b>1</b></code></pre>
</td>
<td valign="top">
  E-Stop is released (or reconnected), but not reset.
</td>
<td valign="top">
  Reset the robot, then try again:<br/>
  <code>$ rosrun baxter_tools enable_robot.py -r</code>
</td>
</tr>

<tr>
<td valign="top">
  <pre><code>enabled: False
stopped: <b>True</b>
error: <b>True</b>
estop_button: <b>2</b>
estop_source: <b>1</b></code></pre>
</td>
<td valign="top">
  User triggered (Software) E-Stop.
</td>
<td valign="top">
  Reset the robot, then try again:<br/>
  <code>$ rosrun baxter_tools enable_robot.py -r</code>
</td>
</tr>


</tbody></table>



## More Information
See the [[Enable Robot Example]] for more information about the robot's state and dealing with errors.

<span id="rr_Links">&nbsp;</span>
[baxter_core_msgs-AssemblyState]: <http://github.com/RethinkRobotics/baxter_common/blob/release-0.7.0/baxter_core_msgs/msg/AssemblyState.msg>
