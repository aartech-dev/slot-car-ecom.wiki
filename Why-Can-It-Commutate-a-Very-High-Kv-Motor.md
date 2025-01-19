Basically - because the Remora1 runs a fast chip.

The microcontroller (mcu) in the Remora1 is the [Artery F421](https://www.arterychip.com/en/product/AT32F421.jsp). It runs at 120MHz. That's pretty damn fast for a slot car eCom - for comparison the first iPhone in 2007 was running a single core processor at 412MHz - about 4 times faster.

All other eComs run the [STM32 G071](https://www.st.com/en/microcontrollers-microprocessors/stm32g071rb.html) at 64MHz.

Also, the circuit that drives the field effect transistors is designed so that it does not need any software-inserted dead time for the capacitors to recharge - the SMB/do-slot does not have this circuit and needs software-inserted dead time.

## Some Numbers

1. Let's say the motor gets up to 180k RPM on the straight. (say it's about a 15,000K<sub>v</sub> motor with a 12VDC supply. i.e 12&times;15000)
1. With a 12 magnet, 6 pole (pairs) motor, that's 180&times;12&divide;2=1080 kERPM.
1. 1080000&times;6&divide;60=108,000 commutations per second, or one commutation every ~9.26&micro;s (microsecond).

At 120MHz the mcu is capable of doing approximately 1 instruction every 8&#x33B1; (nano seconds) - or 10,000 instructions every micro second. So in the time between each commutation (reading the back emf and energizing a different pair of coils) - we can run 92,500 instructions! If the code was hopelessly inefficient and the commutation had to be done in software there would be a lot of time to get things done. However ESCape32 depends more on the mcu's peripherals (timers, comparators).

Halve all these numbers for the 64MHz mcu and then consider a 22,000K<sub>v</sub> motor running maxed out at 12.5V = 275,000 RPM ...

The STM G071 MCU running at 64Mhz can roughly get around 750&times;1.33=1M ERPM, which with a 12 pole motor is 1000&divide;6=166kRPM. This would mean it can safely commutate motors rated below ~13,500K<sub>v</sub> at 12.3V or ~12,800K<sub>v</sub> at 13V. So if your car mysteriously shuts down at top speed in the middle of the straight - suspect you've hit the stops.

So assume the chip's performance is roughly related to mcu clock speed (not really true because peripherals make a difference), therefore at double the clock speed of the G071 we should be able to commutate a 12 pole 26,000K<sub>v</sub> motor at 13VDC.

##### ERPM to RPM

ERPM is the number of pole pairs your motor features times the RPM. Poles are the number magnets of a BLDC-Outrunner or Inrunner motor. If your motor has 12 magnets (which most have), your motor has 6 pole pairs. If it has 6 (some of which have) - then the pole pairs are 3. RPM = ERPM / pole pairs; or RPM x pole pairs = ERPM.