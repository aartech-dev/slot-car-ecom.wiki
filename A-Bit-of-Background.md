# A Bit of Background

After taking up slot car racing for the second time in late 2022 my attention was quickly caught by the introduction of small brushless drone motors to slot car racing. There are [several links this being one ...](http://slotblog.net/topic/100990-designer-of-the-brushless-slot-car-speed-controller/) Three people deserve credit for this, namely: Pete Smits, Bob Budge and Richard Mack. Pete Smits is the developer of open source esc firmware called AM32. Bob and Richard are UK slot car racers with the vision and determination to upend the status quo.

They came up with a slot-car specific ESC (the Smits-Budge-Mack SBM) that they named an Electronic Commutator or eCom, that has been in the marketplace since about 2022. They make them available [for sale on their website](https://brushless-slotcar.co.uk/). It is not the only one out there but it has set the standard by being small, reliable, relatively inexpensive and functional. There's also some direct derivatives of this - specifically those sold by [do-slot](https://www.doslot.de/) in Germany. They sell three different variations which are the same hardware with slightly different firmware configurations.

It's hard to do better than this, however when we started out we took a look at it and decided we could do better since it does suffer from a few drawbacks, namely:

It's closed - despite the [AM32 firmware](https://github.com/am32-firmware/AM32) being readily available the SBM/do-slot gets a custom build of this code and there's no information to explain how a hobbyist might want to make similar updates, to not only the code but also the hardware design. And there's no clarity around the intellectual property ownership.

The hardware design is good however we wanted something that could respond faster, and operate from a lower starting voltage, and operate at higher voltages and current. These capabilities are all captured in the [requirements document](https://github.com/adrianblakey/slot-car-ecom/blob/main/docs/slot-car-ecom-requirements.ods) that you'll find in the "docs" directory.

Its cost is still a little too much for most people. The cost of electronics is a function of the parts' cost. A good rule of thumb is that the final cost of an assembled board is about 4 times the constituent parts' cost. Therefore, by making informed parts choices that might say save a cent or two while still optimizing performance, a much more cost effective design can be produced. We think we have done this.
