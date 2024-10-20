# The Remora1 eCom

## News

### Remora 1.2

We just checked in an update to the KiCad files in the AART11. This replaces FETs Q4 and Q5-Q10 which were respectively an AlphaOmega AON7418 for reverse polarity protection, and the AllPower AP90N03Q for the phase FETs, with a Jiangsu JMSL0302AU. 

These have a superior operating characteristics to the previously used parts while having a similar footprint at a reasonable price.

We have successfully tested a Remora 1.1 with the Toshiba TPN1R603PL, which has different pads and required a subtle change to the board. This part also carries a premium price which is hard to justify. The JMSL0302AU has very similar specs to the Toshiba at a much more reasonable price.

An order was placed with JLCPCB for several boards that will be delivered in a couple of weeks to test the change.

### Fet Comparison

<br class="Apple-interchange-newline">
  |   |   | JLCPCB price 1+ ($) |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | --
Part Number | Manufacturer | JLCPCB part number | Oct 2023 | March 2024 | Aug 2024 | Rdson max (mΩ) at VGS=10V | Rdson max (mΩ) at VGS=4.5V | Qg (10V)(nC) typ | notes
AP90N03Q | Allpower | C2828593 | 0.1439 | 0.1823 | 0.1823 | 4.2 | 7 | 42 | original output mosfets
TPN1R603PL | Toshiba | C141548 | 0.315 | 0.369 | 0.7605 | 1.6 | 2.5 | 41 | Remora 1.1 output & reverse polarity
JMSL0302AU | Jiangsu | C2890409 | ? | ? | 0.3615 | 1.5 | 2.9 | 39 | Remora 1.2 alternative to Toshiba
AON7418 | AlphaOmega | C74384 | 0.3801 | ? | 0.5655 | 1.7 | 2.8 | 65 | original reverse polarity mosfet

<p><br style="color: rgb(34, 34, 34); font-family: Arial, Helvetica, sans-serif; font-size: small; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
### Binary Distribution

We are no longer distributing the firmware. You can get the lastest firmware from https://github.com/neoxic/ESCape32/releases/tag/rel11

The bootloader: https://github.com/neoxic/ESCape32/releases/download/rel11/BOOT3_PA2_AF-rev2.bin  
The driver: https://github.com/neoxic/ESCape32/releases/download/rel11/AART1-rev11.bin     

Use the WiFi Link to update these on the board.

### About the MidAmerica board

The board is very similar to the one we produced. It runs the same firmware that can be updated using the WiFi link. It has the same parts as the Remora1 and is fabricated from the same design files that are distributed here. It only differs in perhaps 3 ways, namely:

1. The pads are gold :-).  
1. The board is slightly thicker. (ours is 1mm and actually could be made .8mm).  
1. It's red not green and has the MidAmerica logo on it not the AART/Remora1.  

# Information

This is where you can find out everything about the Remora1 slot car brushless motor, eCom.

If you are new to this try: [Getting Started](https://github.com/adrianblakey/slot-car-ecom/wiki/Getting-Started)

If you want to know [the details ...](https://github.com/adrianblakey/slot-car-ecom/wiki/The-(Devil-is-in)-Details)

The best place to get information is [Discord](https://discord.gg/7V5UPWzVCH).

If you want to purchase one, you now have several options:

1. [MidAmerica](https://slotcarstore.net/pages/Remora-ESC-Board-For-Brushless-Motors-Up-To-22000KV-(Drag-Strip-Safe)-W139868.html)
1. [ABSlotSport](https://abslotsport.biz/page15.html)
1. [Do-slot](https://doslot.de/Shop/product_info.php?info=p6252_remora-esc-e-com-chip--ohne-zubehoer-.html)
1. [Our site](https://aart.dev).