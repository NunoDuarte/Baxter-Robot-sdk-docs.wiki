# Input and Outputs on Baxter
## Summary
The 'input_output' examples provide simple demonstrations of using the DigitalIO and AnalogIO components, in correspondence with the python interfaces included in the sdk-examples code.

## Overview

## Usage
Start the DigitalIO example from an RSDK terminal session using:

    $ rosrun input_output test_digital_io_blink.py

## Documentation
- The DigitalIO messages provide True/False state updates and control over outputs.
- When a component is an output, the state value is the current setting (such as Light == On).
- When a component is an input, the state value is the current sensed state (such as Button Pressed == True).


## Troubleshooting
For common issues specific to using Digital or Analog Inputs or Outputs with Baxter, check out the [[Troubleshooting page|Input-Output - Troubleshooting]].
