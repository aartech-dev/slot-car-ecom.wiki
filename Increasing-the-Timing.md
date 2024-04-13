# Increasing the Timing

You'll want to do this for a couple of different reasons, namely:

1. If the motor "cogs" or stutters and fails to synchronize on start.
1. You want to optimize the rotational speed (rpm) of the motor.

Use the WiFi link to accomplish this task.

The "timing" paraameter setting is set by default to 16. This is a timing advance of 3.75ºx16/4. This should be suitable for a wide variety of motors.

Increasing the value should allow high Kv motors to synchronize.

Increase the value in small steps and re-test until the motor synchronizes.

There is no harm in increasing to its maximum setting of 28. The result will be the motor will rev slightly higher, however at the expense of torque. There is an optimal value for all motors where the revs and torque are maximized. How you find it - well ...