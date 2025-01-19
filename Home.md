# The Remora1 eCom

## News

### WiFi Link

We’ve recently experienced some issues with the WiFi Link that have resulted in serious damage. We are in the process of investigating the issues and will post information as and when it becomes available.

In the meantime we strongly suggest you do ***NOT*** connect the WiFi link to the board while a motor is attached - especially something that draws a lot of current ...

### Motor Testing

We've started testing motors to gain some better insight into how to best control them. This has involved making some testing equipment including: a power supply, a synthetic load, a current sensor, and a speed sensor. We've noticed a couple of effects and that has changed the suggested settings which have been updated. We hope to publish more information as this work progresses.

### Firmware Update

[ESCape32 Rev 12, patch 5 has been released](https://github.com/neoxic/ESCape32/releases) It would be sensible to apply it. We've been using it and it works fine.

### Mea Culpa

I'd like to humbly apologize for making a huge mistake. The checked-in KiCad files for the Remora1.2 had an error in them that in effect did not change the fets from the original ones to the newer ones. A error was corrected several days ago with an update. The files had the manufacturers part number updated but not the JLCPCB part number.

### Braking with Power Off

There are [two types of brakes](https://github.com/adrianblakey/slot-car-ecom/wiki/Braking):

1. Controller braking.
1. Motor braking.

Motor braking has to have the mcu energized so the mcu can turn on the coils to short them. Controller braking works by the controller shorting the power circuit making the motor a generator. Brushless motors are very efficient and do not generate a lot of drag. Subjectively, 12 magnet motors brake better than 6 magnet motors, and motors with stronger magnets brake better.

If we could keep some power on to the mcu after track power goes away, we could still have brakes. Therefore we've been prototyping putting capacitors of different values in the power circuit of a Remora. Unfortunately, the people who've tried it don't like the drivability - although the jury is still out. The other downside is there is a very short period of time needed when power comes on to charge the capacitor (nothing is free). In a very competitive race this might not be worth the later gain, especially if when a car flys off the track as they did many times at the Worlds, a track call is made, negating any real advantage.

We've also tried setting ANALOG_MIN to some very low value - say 180 (1V) and setting DUTY_DRAG to say 20, the assumption here is that there is some residual power in the circuit as the power goes off, and as the voltage drops below 1V the drag brake gets invoked. Keep the ANALOG_MIN below 216 (1.2V) though so drag brake is not invoked suddenly on braking.

Some very recent motor testing - which we'll publish soon suggests that it's best to set analog_min to 0 - more to follow.

You’ll notice the [Latvian Board](https://www.latslot.lv/products/auto-brake-ecom) advertises power off braking. It's implemented by hardware and firmware. The firmware operation is similar to drag brakes. Down to about 5V brakes behaves as usual - the motor is a generator. At about 5V it shorts the coils (like drag brakes) and applies motor brakes. The mcu is provided current and voltage feedback to help it determine when to apply brakes. 

Power off (track calls) braking is facilitated by storing energy in a small capacitor in its power circuit. When the track power goes off some energy in this circuit continues to power the mcu which determines power is off and applies drag brakes. There’s also a very small (micro seconds) delay at startup in order to charge the capacitor, that you might notice getting off the line.

This capability may benefit you if it suits your driving style and the track. For example to get the best times on our local club track it needs to be driven hard by letting off for the corners but not applying brakes. 

Stopping the car “hard" on a track call might be more of a disadvantage than not. We’ve noticed that a lot of the track calls at last year's ISRA nationals were a result of cars (literally) flying off the track. Any sort of brakes are not a benefit to them :-) The cars still on the track that have conventional braking will continue to roll forward when the track power goes off until they run out of energy. The others will attempt to brake hard. Being able to roll forward might give you a slight advantage over a hard stop ...

### Remora 1.2

We just checked in an update to the KiCad files in the AART11. This replaces FETs Q4 and Q5-Q10 which were respectively an AlphaOmega AON7418 for reverse polarity protection, and the AllPower AP90N03Q for the phase FETs, with a Jiangsu JMSL0302AU. 

These have a superior operating characteristics to the previously used parts while having a similar footprint at a reasonable price.

We have successfully tested a Remora 1.1 with the Toshiba TPN1R603PL, which has different pads and required a subtle change to the board. This part also carries a premium price which is hard to justify. The JMSL0302AU has very similar specs to the Toshiba at a much more reasonable price.

An order was placed with JLCPCB for several boards that was delivered and tested, we also made these as .8mm boards.

### Fet Comparison

| Part Number | Manufacturer | JLCPCB part number | $ Oct 2024 | Rdson max (mΩ) at VGS=10V | Rdson max (mΩ) at VGS=4.5V | Qg (10V)(nC) typ | notes
| ----------- | ------------ | ------------------ | ---------- | ------------------------- | -------------------------- | ---------------- | -------------------------------------- | 
| AP90N03Q | Allpower | C2828593 | 0.1849 | 4.2 | 7 | 42 | Original output mosfets |
| AON7418 | AlphaOmega | C74384 | 0.5889 | 1.7 | 2.8 | 65 | Original reverse polarity mosfet |
| TPN1R603PL | Toshiba | C141548 | 0.7715  |  1.6 | 2.5 | 41 | Remora 1.1 output & reverse polarity |
| JMSL0302AU | Jiangsu | C2890409 | 0.2789 | 1.5 | 2.9 | 39 | Remora 1.2 alternative to Toshiba |


We base our parts selection on cost/performance. You can see from the above that the original output mosfets were inexpensive - offering excellent cost/performance. We did an interim switch to the Toshiba parts for the unreleased Remora 1.1 - but you can see it's a 500% cost increase. We have settled on the Jiangsu fets as an optimal cost/performance solution and replaced the output fets and the reverse protection fet (7) with this in the design. 

### Binary Distribution

We are no longer distributing the firmware. You can get the lastest firmware from https://github.com/neoxic/ESCape32/releases/tag/rel11

The bootloader: https://github.com/neoxic/ESCape32/releases/download/rel11/BOOT3_PA2_AF-rev2.bin  
The driver: https://github.com/neoxic/ESCape32/releases/download/rel11/AART1-rev11.bin     

Use the WiFi Link to update these on the board.

Note: I made an exception, there are a couple of binaries in our bin directory. They are all recent builds form the ESCape32 source. The -PWM build only differs from the released binaries by omitting the FULL_DUTY parameter for a test.

### About the MidAmerica board

The board is very similar to the Remora1 we produced. It runs the same firmware that can be updated using the WiFi link. It has the same parts as the Remora1 and is fabricated from the same design files that are distributed here. It only differs in perhaps 3 ways, namely:

1. The pads are gold :-).  
1. The board is slightly thicker. (our first Remora 1.0's were 1mm, we made the 1.2 with .8mm thick boards).  
1. It's red not green and has the MidAmerica logo on it not the AART/Remora1. 
1. The firmware is slightly out-of-date - but not enough to cause you any issues. You'll need a WiFi link to update it.

# Information

This is where you can find out everything about the Remora1 slot car brushless motor, eCom.

If you are new to this try: [Getting Started](https://github.com/adrianblakey/slot-car-ecom/wiki/Getting-Started)

If you want to know [the details ...](https://github.com/adrianblakey/slot-car-ecom/wiki/The-(Devil-is-in)-Details)

The best place to get information is [Discord](https://discord.gg/7V5UPWzVCH).

If you want to purchase one, you now have several options:

1. [Won-O-Won](https://www.won-o-won.co.uk/)
1. [MidAmerica](https://slotcarstore.net/pages/Remora-ESC-Board-For-Brushless-Motors-Up-To-22000KV-(Drag-Strip-Safe)-W139868.html)
1. [ABSlotSport](https://abslotsport.biz/page15.html)
1. [Do-slot](https://doslot.de/Shop/product_info.php?info=p6252_remora-esc-e-com-chip--ohne-zubehoer-.html)
1. RedFox :-)
1. [Our site](https://aart.dev).