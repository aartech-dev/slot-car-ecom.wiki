In order to update the firmware - do the following:

The overall process is as follows:

* Use a computer or phone to download the binary file from github.
* Connect the WiFi link to the eCom.
* Apply a small voltage to the eCom (say <5V)
* Point your device to the eCom WiFi link.
* Open a browser window and browse the WiFi link.
* Click on the third tab.
* Select the file.
* Click update.

In detail:

You'll need a smart phone or computer with WiFi capability. Open a browser window and navigate to the [github repo that contains the latest binary](https://github.com/adrianblakey/slot-car-ecom/tree/main/bin).

Download the binary file that you want to install. The one you choose depends on the ANALOG_MIN/MAX values. If you do not want to invoke drag brakes [choose this one (1.2V - 8V)](https://github.com/adrianblakey/slot-car-ecom/blob/main/bin/REMORA_216_1442-rev11.bin)

Note: it's very rare that you ever need to update the boot loader.

Once you've downloaded the binary, you need to switch the device to point to the WiFi Link.

Attach the WiFi Link to the eCom using the skinny little JST connector cable. This cable provides power and signal. **DO NOT** connect the USB-C to the WiFi Link.

Apply some power to the eCom. If it's in a car, then connect the braids or lead wires to a power supply. Apply more than 3.3V but not more than 8V - enough to energize the WiFi link.