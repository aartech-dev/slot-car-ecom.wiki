These boards are an amalgam of the ESP32 S2 WiFi Link and an integrated adapter circuit. They are a custom design that Arseny produces and they can be ordered from him directly for about $15. They come flashed and ready to use.

They were available commercially on EBay: [https://www.ebay.ca/itm/126321893290](https://www.ebay.ca/itm/126321893290) or try sending him a DM to @senyx on Discord.

These are considered a reference design and an alternative to the part we built by adding an adapter to a generic ESP32 S2.

We have used this part ourselves to do testing of the eCom both with and without a motor attached, and with the eCom and the dongle powered separately, and **not** with the eCom supplying power to the dongle over the adapter cable. 

In this configuration the dongle is powered from its USB-C connection, and the eCom from its + and - pads.

To do this you'll need to make up a connector cable to attach the dongle to the Remora1 by its socket. Start by cutting a connector cable in two. If you do it close to the middle you'll have two usable cables :-).

Very carefully, with sharp, tiny, wire strippers, (perhaps under a magnifying glass), strip the ends off wires leading into pins 2 and 4, as you look from the top of the connector. Note: The bottom of the connector has the copper wires exposed going into it.

Solder on 2 connection leads to the dongle:

  Pin 2 -  Marked "S" on the dongle - presumably for Signal, second from the left looking at the back of the board.   
  Pin 4 -  Marked "-" on the dongle - -ve, far right pad on the board looking at the back.   

We haven't tried connecting the other pins - however, pin 3 on the connector cable could be connected to the dongle - if you are careful.

  3.3V (leftmost pad on the dongle) - we don't provide this standard power from the eCom - ***unless you carefully supply this voltage to the eCom***.   
  4.8 - 8.4V (second from the right on the dongle) labelled "+" on the dongle - the indication is you need to be supply power to the eCom between greater than 4.8V and less than 8.4V. If you have a motor attached consider supplying the lower voltage.  

[[images/dongle_and_cable.jpg]]

To use it, power the dongle using a USB-C cable connected to a power supply or smart device, and attach power to the Remora1. It works exactly like the WiFi Link - the same SSID and URL.