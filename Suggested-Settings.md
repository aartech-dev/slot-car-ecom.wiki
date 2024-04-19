## The Tradeoffs

In a brushed dc motor the position of the commutator, the armature
windings and the magnets are set in the correct position mechanically.

But in a brushless system at initial start the eCom has to go through a
procedure to discover the position of the rotor.

To avoid excessive current while this initial alignment and rotation is
carried out PWM is in action to control the voltage applied to the motor.

We would normally set duty_min and duty_max to 100% so once the initial
alignment & rotation is complete PWM is no longer present.

The motors we are using have a very low inductance meaning that when PWM
is applied the current is not a nice smooth waveform it has high current
peaks which can cause the hand-controller, the eCom and the motor to run
hotter than with a smooth waveform. 

To reduce the current peaks it is
beneficial to have a higher freq_max, but this might cause some loses
that are affected by frequency to increase.

## Useful settings

|Parameter | Default Value |Comment|
|----------|---------------|-------|
|revdir|0|change it if motor runs backwards, so you do not have to resolder the motor wires|
|timing|4|higher might get slightly more speed, but may be at the expense of brakes|
|duty_min|1|if drag brake not use, most likely set at 100%|
|duty_max|100|most likely set at 100%, but if for any reason you do not want the car to have its highest top speed this can be reduced, but need to have duty_min at the same or less|
|freq_min|24|most likely use the default of 24kHz. Remora will use this frequency for PWM during its startup procedure, but if current peaks are very high may want to increase. May be some interaction with duty_spup|
|freq_max|48|most likely use the default of 48kHz. Remora will use this frequency for PWM during its startup procedure and once running if duty_max is less than 100%, but if currents peaks are very high may want to increase.|
|duty_spup|10|higher values give a higher duty cycle during initial alignment and rotation until the first synchronised revolution, but may give excessive current|
|duty_ramp|0|this might be useful, but for slotcar use? need to clarify its operation.|
|duty_rate| 25| rate of increase of PWM during the initial alignment and rotation from a standing start. Should the motor stutter, try decreasing this value, i.e. a longer time, but not too low or else the car will be very sluggish off the line.|
|duty_drag|0|drag brake % PWM if Remora duty is 0%|

Here's ![a plot](https://github.com/adrianblakey/slot-car-ecom/blob/main/docs/SettingsAndDragBrake.pdf) of how this might work.