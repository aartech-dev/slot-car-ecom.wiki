This is an ancillary device that attaches to a Remora1 in order to allow you to change and save a Remora's configuration. You'll only need one of these for all your Remoras.

There are a couple of different sources for this, (all of them called a WiFi Link), namely:

1. Buy one from us.  
2. Make one yourself, by buying a ESP32 S2 mini, flashing it, and (optionally) making the supplied [KiCad design of the adapter](https://github.com/adrianblakey/slot-car-ecom/tree/main/KiCad_ESP32Mini_interface).  
3. Buy one from [ESCape32](https://www.ebay.ca/itm/126321893290), and obtain and solder on a cable to attach it to the Remora1.  

## The Enclosure 

We have developed a small 3D-printed enclosure for ours - but it's quite usable without one. If you'd like one, you can buy one from us at [https://aart.dev](https://aart.dev), or make some yourself. The STL files to print them are in [the git repo](https://github.com/adrianblakey/slot-car-ecom/tree/main/WiFi-Link-Encl) - [JLCPCB's 3D printing service can help](https://jlc3dp.com/).

## Connecting a WiFi dongle to the Remora

If you look very closely at the Remora you'll see a very small .6mm, 4 pin JST connector socket on the top of the board. This exports 4 connections, looking down from the top as it is inserted into the socket on the Remora1:

   - PA15 (mcu signal):  pin 1 (far left).   
   - PA2 (mcu signal): pin 2 (second from the left).    
   - VIN (+ve power from the eCom): pin 3 (third from the left).  
   - GND (-ve ground from the eComp): pin 4 (far right).     

Hint: Look at page 3 of the KiCad schematic - top right J1.

The connector cable we supply is correctly wired to connect this socket on the Remora1 to the WiFi link and you'll notice one of the signal wires is deliberately crossed over.

If you choose to use the ESCape32 WiFi Link Dongle, you'll need to cut off one end of the connector cable, carefully strip a couple of millimeters of insulation off the wires and then solder them on to the corresponding pins on the dongle.

### The ESP32 S2 WiFi Link Adapter

To prevent damaging the ESP32 S2 by applying too many volts to it there is an adapter that uses a Low Drop Out (LDO) regulator to limit the voltage supplied by the eCom to the ESP32 S2 to 3.3V.

The modern terminology for this type of small board to go with a mcu board, would be called a "shield."

The ESP32 works down to 2.8V according to the data-sheet so it should work for a Remora input from about 3.1V to the LDO maximum operating level of 18V. The WiFi radio on the ESP32 needs at least an amp, so be sure to provide enough current to the eCom when it's attached.

The ESP32 S2 needs two 5 pin headers soldering to the component side, the shield then plugs on top, component side to component side.

A double ended 0.6mm JST cable assembly (as you buy them) then plugs into the shield, (approximately inline with the USB-C).

Size of the board is 29.4mm wide so female headers match ESP32 S2 hole positions × 14.36mm. If you wish to use an off-the-shelf ESP S2 board flashed with the equivalent ESCape32-provided firmware without the adapter, you need to exercise some care because these boards are powered from their 3.3v power connector from power output from the Remora1.

If you choose to connect the ESP32 S2 and the Remora1 together directly just using a cable then you **MUST** ensure you do not apply more than 3.3V to the Remora1 - hence the need for the adapter.

If you want to make your own adapter the KiCad design for these boards is located here [https://github.com/adrianblakey/slot-car-ecom/tree/main/KiCad_ESP32Mini_interface](https://github.com/adrianblakey/slot-car-ecom/tree/main/KiCad_ESP32Mini_interface)

Send these off to JLCPCB to get parts made - we made 20 for about $75.

## The Connector Cable

The WiFi Link is connected to the Remora1 by means of a connector cable.

The connector system is by JST and is the XSR series. Obtain the cable assembly from these suppliers in the UK:

Farnell: (£10 delivery for orders < £40)

[https://uk.farnell.com/jst-japan-solderless-terminals/04xsrxsr36l100/lead-100mm-xsr-rcpt-36awg-4way/dp/2347802](https://uk.farnell.com/jst-japan-solderless-terminals/04xsrxsr36l100/lead-100mm-xsr-rcpt-36awg-4way/dp/2347802)  
[https://uk.farnell.com/help-delivery-information](https://uk.farnell.com/help-delivery-information)  

RS: (£7 for orders < £50, but no stock, & the headline says 1.5m long but the text description says 150mm)

[https://uk.rs-online.com/web/p/wire-to-board-cables/8201686](https://uk.rs-online.com/web/p/wire-to-board-cables/8201686)  
[https://uk.rs-online.com/web/content/support/all-articles/delivery](https://uk.rs-online.com/web/content/support/all-articles/delivery)  

Digikey: (£12 delivery for orders < £33)

[https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/A04XSR04XSR36R152A/6194782](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/A04XSR04XSR36R152A/6194782)  
[https://www.digikey.co.uk/en/help-support/delivery-information/delivery-time-and-cost](https://www.digikey.co.uk/en/help-support/delivery-information/delivery-time-and-cost)  

## The ESP32 WiFi Link Dongle

These boards are an amalgam of the ESP32 and the adapter circuit. Arseny produces these and they can be ordered from him directly for about $15.

He advertises them on EBay: [https://www.ebay.ca/itm/126321893290](https://www.ebay.ca/itm/126321893290) or try sending him a DM to @senyx on Discord.

If you choose to use on of these you'll need to make up a cable to attach it to the Remora1. Connect it as follows:

  Pin 1 -   
  Pin 2 -  PA1
  Pin 3 -  
  Pin 4 -  Ground

[[images/dongle_and_cable.jpg]]
## Attaching it to the Remora1

The WiFi link attaches to a Remora1 by a very fine four wire cable terminated by very small (.6mm) JST connectors. The connector socket on the Remora1 is a small black part located on the top left side of the Remora1. The other end of the cable plugs into a similar socket on a voltage regulator card on our WiFi link which is mounted on an "off-the-shelf" ESP32 S2 mini board.

It's very easy to break the cable and its connector - we are working on a better solution. You can replace the cable by buying one from an electronics parts supplier, or ask us for one - it's a standard part. To make it easier to insert and remove the connector into the board, we have found hat a very small [crocodile clip](https://github.com/adrianblakey/slot-car-ecom/wiki/The-Crocodile-Clip) with one end bent over, makes the task simpler and less error prone.

## Connecting the Cable

Before you start **remove power** to the Remora1 (and if possible do not attach the motor). Do not attach the WiFi link with power on. **Do not** apply power to the WiFi link using the USB-C connector.

Assuming the cable is already attached to the WiFi link adapter. Plug the free end of cable into the Remora1 connector on the top left side of the board. Do it slowly and carefully. Unless you have good eyesight consider using magnifier glasses - at least until you have repeated the process a couple of times. Also, it'll be hard to insert and remove it the first few times you do it, and you might consider lubricating it with an extremely small amount of contact or silicon lubricant. The socket on the Remora1 is fragile and using too much force can run the risk of breaking the socket off the board.

Make sure the wire connector is orientated correctly, with the copper lead wires into the connector exposed in the connector on the bottom, and the very tiny moulded friction clip on the top. Ease the connector into the socket on the board and gently squeeze it in until it is fully inserted - it clicks in.

## Power On

Apply about 3.5 - 5 volts, with at least 2 - 3 amps of current available from the power supply, to the Remora1. The voltage should be above 3.3V but not much more because the motor will spin if it's attached. It's possible to apply up to 18V for a short period without causing damage - but that's just silly.

If there is a motor attached to the Remora1 it will rotate, so be ready by keeping the car's wheels out of contact with a surface, or removing the gear. Hint: Once you've figured out the WiFi link user interface, use the slider at the bottom to stop the motor.

The WiFi link will flash a blue led to show it has power. Wait a minute or so for the WiFi Link to initialize - be patient.

## Connecting

In order to use the WiFi link, you'll need a computing device like a laptop computer or smart phone that has 2.4GHz WiFi capability. 

Open the WiFi settings in the device and look for WiFi networks. You need to look for one named: ***ESCape32-WiFi-Link***

Connect to it. It does not require a password. A note: your WiFi link and everyone else's have the same identifier, we haven't tested several WiFi links located close together to see how they behave, the range of the ESP32 S2 WiFi radio is small and hence access will be very localized. However, we suggest you make changes away from others who might be doing the same :-)

The WiFi link only allows one client to connect at a time, and it does reboot the Remora periodically, which causes it to lose power from the Remora and have to restart, which kills the WiFi connection. Most WiFi clients have a "auto join" option which will cause the client to immediately reconnect. However this can result in some strange and unexpected behavior that seems like a connected motor is pulsing.

Depending on you device's software you may or may not be immediately redirected to a browser page at the link: [http://escape32.local](http://escape32.local) It should look like these [screenshots](https://github.com/neoxic/ESCape32/wiki/WiFiLink#screenshots).

If you are not redirected, open at browser at [this URL](http://escape32.local). Hint: it might be a good idea to keep this link in your browser's "bookmarks." Also note, modern browsers prefer to make secure connections using the https protocol rather than the http protocol and will a give a warning that can be ignored.

## The Settings

If the WiFi link is connected properly, the blue led on the device will flash, and after a few seconds you'll get a tabbed display in the browser, which will allow you to change parameters and update the firmware.

## Troubleshooting

If the SSID does not appear in your available WiFi access points on you device, then remove the power from the eCom and check the JST cables are properly inserted. They are very small and sometimes it takes a couple of attempts to make sure they are properly located in the socket.

If the browser page displays and advises you to reboot - ignore it, just give it a bit more time to initialize and refresh the page.

If the browser display does not refresh, try forcibly refresh the browser.

If the device and the Remora seem like they are "pulsing" or continually rebooting ***make sure you do not have more than one web page open to the WiFi link***. This could be because you have the link open in more than one tab or browser.

## Removing the Connector

The easiest and safest way to remove the connector from the socket on the board is to use a 2mm crocodile clip with one end bent over at 90º. There is a good chance we'll have provided you with one. It's also helpful to have a slightly long thumbnail.

Open the clip, and carefully clasp the tiny bit of the protruding plug with the bent down portion of the clip to apply a small amount of pressure to the plug. This pressure will press down on a portion of the connector that locates in the socket and release it. Then carefully pull the plug out.

