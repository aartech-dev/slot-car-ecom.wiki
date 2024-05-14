To prevent damaging the ESP32 S2 by applying too many volts to it there is an adapter that uses a Low Drop Out (LDO) regulator to limit the voltage supplied by the eCom to the ESP32 S2 to 3.3V.

The modern terminology for this type of small board to go with a mcu board, would be called a "shield."

The ESP32 works down to 2.8V according to the data-sheet so it should work for a Remora input from about 3.1V to the LDO maximum operating level of 18V. The WiFi radio on the ESP32 needs at least an amp, so be sure to provide enough current to the eCom when it's attached.

The ESP32 S2 needs two 5 pin headers soldering to the component side, the shield then plugs on top, component side to component side.

A double ended 0.6mm JST cable assembly (as you buy them) then plugs into the shield, (approximately inline with the USB-C).

Size of the board is 29.4mm wide so female headers match ESP32 S2 hole positions × 14.36mm. If you wish to use an off-the-shelf ESP S2 board flashed with the equivalent ESCape32-provided firmware without the adapter, you need to exercise some care because these boards are powered from their 3.3v power connector from power output from the Remora1.

If you choose to connect the ESP32 S2 and the Remora1 together directly just using a cable then you **MUST** ensure you do not apply more than 3.3V to the Remora1 - hence the need for the adapter.

If you want to make your own adapter the KiCad design for these boards is located here [https://github.com/adrianblakey/slot-car-ecom/tree/main/KiCad_ESP32Mini_interface](https://github.com/adrianblakey/slot-car-ecom/tree/main/KiCad_ESP32Mini_interface)

Send these off to JLCPCB to get parts made - we made 20 for about $75.