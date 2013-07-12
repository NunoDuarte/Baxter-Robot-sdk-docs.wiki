# Head Sonar Control
Around the head is a ring of 12 sonar sensors for detecting movements within Baxter's proximity.  Next to each sonar sensor are yellow LEDs, which by default indicate when the corresponding sensors detect an object within a certain threshold.  You can control the sonar sensors and lights to override the default behavior and either disable or enable each of the 12 channels.

## Sonar Behaviors
The sonars and the sonar lights display a few different behaviors.


```bash
#   Check state of enable flags, listen to confirm annoying clicking sound
$ rostopic echo -n1 /robot/sonar/head_sonar/sonars_enabled 
data: 4095
---

#   Turn off enable flags for all sonar channels
$ rostopic pub /robot/sonar/set_sonars_enabled std_msgs/UInt16 0
#   Listen for peaceful silence; confirm enable flags state is 0
$ rostopic echo -n1 /robot/sonar/head_sonar/sonars_enabled 
data: 0
---

#   Turn back on enable flags for all sonar channels
$ rostopic pub /robot/sonar/set_sonars_enabled std_msgs/UInt16 4095
#   Listen, wave hand to activate sonar, confirm enable state
$ rostopic echo -n1 /robot/sonar/head_sonar/sonars_enabled 
data: 4095
---
```

