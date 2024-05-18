## The Tradeoffs

In a brushed dc motor the position of the commutator, the armature
windings and the magnets are set in the correct position mechanically.

But in a brushless system at initial start the eCom has to go through a
procedure to discover the position of the rotor.

To avoid excessive current while this initial alignment and rotation is
carried out pulse width modulation (PWM) is in action to control the power applied to the motor.

We would normally set duty_min and duty_max to 100% so once the initial
alignment and rotation is complete PWM is no longer present.

The motors we are using have a very low inductance, meaning that when PWM
is applied the current is not a nice smooth waveform and it has high current
peaks which can cause the hand-controller, the eCom and the motor to run
hotter than with a smooth waveform. 

To reduce the current peaks it is
beneficial to have a higher freq_max, but this might cause some losses
that are affected by frequency to increase.

## Useful settings

|Parameter | Default Value |Comment|
|----------|---------------|-------|
|revdir|0|change this if motor runs backwards, so you do not have to re-solder the motor wires|
|timing|16|a higher value might get result in more speed, but may be at the expense of brakes. Higher advance might be needed to sync Kv motors >10,000Kv|
|duty_min|90|setting it to 90% seems to result in a smooth start especially if the firmware has been compiled with a low, ~1V ANALOG_MIN|
|duty_max|100|set it to 100%, but if for any reason you do not want the car to have its highest top speed this can be reduced, but duty_min should be at the same or less|
|freq_min|24|use the default of 24kHz. Remora will use this frequency for PWM during its startup procedure, but if current peaks are very high increase this value. May be some interaction with duty_spup|
|freq_max|48|use the default of 48kHz. Remora will use this frequency for PWM during its startup procedure and once running if duty_max is less than 100%, but if current peaks are very high you may want to increase it.|
|duty_spup|10|higher values give a higher duty cycle during initial alignment and rotation until the first synchronised revolution, but it may result in excessive current|
|duty_ramp|0|this might be useful, but for slot car use(?) its operation needs clarification ...|
|duty_rate|25|rate of increase of PWM during the initial alignment and rotation from a standing start. Should the motor stutter, try decreasing this value, i.e. a longer time, but not too low, or else the car will be very sluggish off the line.|
|duty_drag|0|best to turn this off. Drag brakes come into effect below the ANALOG_MIN - if this is set at or below the eCom energization voltage (1.2V starting,  1.16V decreasing) it has not effect. This sets the duty cycle percentage.|

Here's a plot of how this might work. ![a plot](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/settings-and-drag-brake.png) 