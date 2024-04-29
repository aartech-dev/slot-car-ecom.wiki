# The WiFi Link

This is an ancillary device that attaches to a Remora1 in order to allow you to change and save a Remora's configuration. You'll only need one of these for all your Remoras.

There are a couple of different sources for this, (all of them called a WiFi Link), namely:

1. Buy one from us.
2. Make one yourself, by buying a ESP32 S2 mini, flashing it and making the supplied KiCad design of the adapter.
3. Buy one from [ESCape32](https://www.ebay.ca/itm/126321893290), and obtain and solder on a cable.

## The Enclosure 

We have developed a small 3D-printed case for this - but it's quite usable without one. If you'd like one, you can buy one from us at [https://aart.dev](https://aart.dev), or make some yourself. The STL files are in [the git repo](https://github.com/adrianblakey/slot-car-ecom/tree/main/WiFi-Link-Encl) - JLCPCB can help.

## Attaching it to the Remora1

The WiFi link attaches to a Remora1 by a very fine four wire cable terminated by very small (.6mm) JST connectors. The connector socket on the Remora1 is a small black part located on the top left side of the Remora1. The other end of the cable plugs into a similar socket on a voltage regulator card on our WiFi link which is mounted on an "off-the-shelf" ESP32 S2 mini board.

It's very easy to break the cable and its connector - we are working on a better solution. You can replace the cable by buying one from an electronics parts supplier, or ask us for one - it's a standard part. To make it easier to insert and remove the connector into the board, we have found hat a very small crocodile clip with one end bent over, makes the task simpler and less error prone.

## Connecting the Cable

Before you start. **remove power** to the Remora1. Do not attach the WiFi link with power on. **Do not** apply power to the WiFi link using the USB-C connector.

Assuming the cable is attached to the WiFi link. Plug the free end of cable into the Remora1 connector on the top left side of the board. Do it slowly and carefully. Unless you have good eyesight consider using magnifier glasses - at least until you have repeated the process a couple of times. Also, it'll be hard to insert and remove it the first few times you do it, and you might consider lubricating it with an extremely small amount of contact or silicon lubricant. The socket on the Remora1 is fragile and using too much force can run the risk of breaking the socket off the board.

Make sure the wire connector is orientated correctly, with the copper lead wires into the connector exposed in the connector on the bottom, and the very tiny moulded friction clip on the top. Ease the connector into the socket on the board and gently squeeze it in until it is fully inserted - it clicks in.

## Power On

Apply about 3.5 volts, with at least 2amps of current available from the power supply, to the Remora1 . The voltage should be above 3.3V but not much more because the motor will spin. It's possible to apply up to 18V for a short period without causing damage - but ...

If there is a motor attached to the Remora1 it will rotate, so be ready by keeping the car's wheels out of contact with a surface, or removing the geart. Hint: Once you've figured out the interface, use the slider at the bottom to stop the motor.

The WiFi link will flash a blue led. Wait a minute or so for the WiFi Link to initialize - be patient.

## Connecting

In order to use the WiFi link, you'll need a computing device like a laptop computer or smart phone that has WiFi capability. 

Open the WiFi settings in the device and look for WiFi networks. You need to look for one named: **ESCape32-WiFi-Link**

Connect to it. It does not require a password. A note: your WiFi link and everyone else's have the same identifier, we haven't tested several WiFi links located close together to see how they behave, the range of the ESP32 S2 WiFi radio might be very small and hence access will be very localized. However, we suggest you make changes away from others who might be doing the same :-)

Depending on you device's software you may or may not be immediately redirected to a browser page at the link: [http://escape32.local](http://escape32.local) It should look like these [screenshots](https://github.com/neoxic/ESCape32/wiki/WiFiLink#screenshots).

If you are not redirected, open at browser at this URL. Hint: it might be a good idea to keep this link in your browser's "bookmarks."

## The Settings

If the WiFi link is connected properly, the blue led on the device will flash, and after a few seconds you'll get a tabbed display in the browser, which will allow you to change parameters.

## Troubleshooting

If the SSID does not appear in you available WiFi access points on you device, then remove the power from the eCom and check the cables are properly inserted. They are very small and sometimes it takes a couple of attempts to make sure they are properly located in the socket.

If the browser page displays and advises you to reboot - ignore it, just give it a bit more time to initialize and refresh the page.

If the browser display does not refresh, forcibly refresh the browser.

**Do not have more than one web page open to the WiFi link***, otherwise it'll possible go into a reboot cycle.

## Removing the Connector

The easiest and safest way to remove the connector from the socket on the board is to use a 2mm crocodile clip with one end bent over at 90º. There is a good chance we'll have provided you with one.

Open the clip, and carefully clasp the tiny bit of the protruding plug with the bent down portion of the clip to apply a small amount of pressure to the plug. This pressure will press down on a portion of the connector that locates in the socket and release it. Then carefully pull the plug out.

