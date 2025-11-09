# A Motor’s Actual K<sub>v</v>

We use K<sub>v</sub> as a measure of how fast a motor can run. You’ll usually find it marked on the outrunner (bell).

This stated value is usually different from its actual value, which depends on magnet strength, air gap, number of wire turns, wire diameter, bell diameter and mass. 

So it might be a good idea to be able to find the actual value. You can do that by attaching a WiFi link and a motor to a Remora, applying a small voltage (say 2V-4V) and observing the displayed values. If you look at the first tab on a [WiFI Link page](https://github.com/neoxic/ESCape32/wiki/WiFiLink) you’ll see “Volts” and “eRPM” at the bottom left.

# What is K<sub>v</sub>? 

K<sub>v</sub> or Velocity Constant is a measure of how many revolutions per minute (RPM) a motor will turn per volt applied. It is expressed in RPM per V. (RPM&divide;V)

Therefore if you have a 4,500 K<sub>v</sub> motor you should expect it to turn at 4,500 RPM when you apply 1V, and 9,000 RPM when you apply 2V etc. … Similarly a 22,000 K<sub>v</sub> motor should turn at 22,000 RPM when you apply 1V and 44,000 RPM when you apply 2V etc. ...

# What is eRPM?
 
ERPM stands for Electrical Revolutions Per Minute. It is a measure of the electrical (coil switching) speed of a brushless motor. 

This value is displayed at the bottom of the first tab in the WiFi Link browser when you have a motor attached. This value fluctuates slightly and depends on the voltage you appply to the motor.

This is an accurate value that is known by the firmware - since it’s commutating the motor at this speed.

# What Are Pole Pairs?

The brushless motors we use for slot car racing are conventionally either 6 magnet or 12 magnet motors. There’s no reason why (and some good theory to suggest) we could also use 8 or 10 magent motors.

The magnets lining the rotor each have their own north and south end or pole. There are an equal number of north and south magnets facing out from the rotor, and each set of N and S magnets is referred to as a "pole pair".

Therefore, for each pole pair in the motor there are two poles, so if the motor has 6 magnets (poles), there are 3 pole pairs, and if the motor has 12 magnets (poles) it has 6 pole pairs.

# What is RPM and Its Relationship to eRPM?

RPM stands for Revolution Per Minute. Rpm is calculated as the eRPM divided by the number of pole pairs in a motor. So if you have a 12 magent motor (6 pole pairs) running at 108,000 eRPM, it would be running at: 18,000 actual rpm (108,000/6 pole pairs).

You can find the number of pole pairs by looking at the motor and counting the magnets.

# Calculating the Motor’s K<sub>v</sub>

To calculate the motor’s K<sub >v</sub> when you know the eRPM and Voltage that is displayed by the WiFi Link. If you look at the [WiFI Link page](https://github.com/neoxic/ESCape32/wiki/WiFiLink) these values are displyed at the bottom left on the first tab.

Using the number of pole pairs, convert the eRPM to RPM, e.g. for a 12 magnet motor with an eRPM of 12120 

 RPM = 12120/6 = 2,020 (RPM = eRPM/pp)

Then calculate the K<sub>v</sub> as:

 K<sub>v</sub> = RPM/Volts e.g. so if eRPM is 12120 and the voltage is 2.2V then 12120/6*2.2 = 4,444 K<sub>v</sub>

​  