This describes how to make your own WiFi Link. There are several steps to do this, it might seems hard but each step is quite simple.

You’ll need the following resources:

  - A credit card to buy some parts from AliExpress, JLCPCB and Farnell. 
  - A computer with a USB port. 
  - A USB cable for your computer with a USB-C end on it.  
  - A soldering iron and some solder.  

## Obtain an ESP32 S2 single board computer

Do a search on Google to find a source for them - they’re available from [Amazon](https://www.amazon.co.uk/s?k=esp32+S2) and [AliExpress](https://www.aliexpress.com/w/wholesale-esp32-s2.html?spm=a2g0o.productlist.search.0). Do price comparisons to find the best price, and order as many a you need. Note: AliExpress seems to restrict you to making a maximum one time purchase of 20 boards.

## Order Adapters from JLCPCB

Place an order with JLCPCB for a similar number of Adapters. The minimum order quantity is 5.

Do this by creating an account on [JLCPCB](https://jlcpcb.com), then create an order for the part. The files you need to do that are [checked in to github](https://github.com/adrianblakey/slot-car-ecom/tree/main/KiCad_ESP32Mini_interface/production)

 - Upload the [gerber zip file](https://github.com/adrianblakey/slot-car-ecom/blob/main/KiCad_ESP32Mini_interface/production/KiCad_ESP32Mini_interface.zip) first. Then select the defaults to get the board made - choose the cheapest options.  
 - Move on to assembly. It’s a simple single sided board. Upload the [bill of materials file](https://github.com/adrianblakey/slot-car-ecom/blob/main/KiCad_ESP32Mini_interface/production/bom.csv) and the [positions file](https://github.com/adrianblakey/slot-car-ecom/blob/main/KiCad_ESP32Mini_interface/production/positions.csv). 
 - You might get lucky and get some discount coupons to lower the price.  
 - Complete the order by shopping for shipping options, and pay.  
 - It’ll take a couple of weeks for them to arrive.  

## Buy JST Connector Cables

[See this.](https://github.com/adrianblakey/slot-car-ecom/wiki/The-Connector-Cable)

## Optionally - Make Containers

If you’d like to put your WiFi link in a little box the [lid and box cad files are in github.](https://github.com/adrianblakey/slot-car-ecom/tree/main/WiFi-Link-Encl)

Upload these to [JLCPCB](https://jlc3dp.com/) to get them made, or if you or a friend have a 3D printer you can DIY.

## Computer Set Up

Once you receive the ESP32 S2 boards you need to flash them. To do that you’ll need a computer with a USB port.

You can flash the boards on a machine running either Windows, MacOS or Linux.

Download the lastest [firmware from ESCape32.](https://github.com/neoxic/ESCape32-WiFi-Link/releases/download/1.5/ESCape32-WiFi-Link-1.5-ESP32-S2.bin) and follow [our flashing instructions.](https://github.com/adrianblakey/slot-car-ecom/wiki/Flashing-the-WiFi-Link)

## Solder the Headers on the ESP32 S2

The ESP32 S2 will arrive in a little electrostatic packet with 4 header pins. 

You need to solder a couple of the headers onto the boards in the outer rows (the inner rows aren’t used). The easiest way to do this is take a header and insert it into the outer row of sockets in the adapter on each side. The ends are longer than the adapter sockets, you can cut them or break them off (be careful) to the same length, or just leave them long.

Put the shorter protruding ends of header pins into the corresponding holes in the boards. The little WiFi link socket on the adapter faces outwards in the same direction as the USB-C socket on the board. 

Carefully, with a small, well-wetted soldering iron, put a tiny bit of solder on the header pin protruding through the board. Make sure you don’t fry the board or solder pins together. You could use a drop of liquid electical flux to make this easier.

## Final Assembly

Plug the JST cable into the little JST socket on the adapter board.

Put the assembly into a box.

Test it by plugging the cable into a socket on a Remora, and applying say 7V to the Remora. It’s best if a motor is not attached to the board.
