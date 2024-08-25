In order to update the firmware - do the following:

The overall process is as follows:

* Make sure your computer or smartphone device is connected to the Internet.
* Use it to download the binary file from [github](https://github.com/neoxic/ESCape32/releases/tag/rel11). You'll need  the one named: [AART1-*](https://github.com/neoxic/ESCape32/releases/download/rel11/AART1-rev11.bin)
* Connect the WiFi link to the eCom.
* Apply a small voltage to the eCom (say <5V).
* Point your device to the eCom WiFi link.
* Open a browser window and browse the WiFi link.
* Click on the third tab.
* Select the file that you downloaded onto your device.
* Click update.

In detail:

You'll need a smart phone or computer with WiFi capability (client device). Open a browser window and navigate to the [github repo that contains the latest binary](https://github.com/adrianblakey/slot-car-ecom/tree/main/bin).

Download the binary file that you want to install. The one you choose depends on the ANALOG_MIN/MAX values. If you do not want to invoke drag brakes [choose this one (1.2V - 8V)](https://github.com/adrianblakey/slot-car-ecom/blob/main/bin/REMORA_216_1442-rev11.bin) Note: a higher value of the first number in the name of the file corresponds to a higher minimum voltage (divide the number by 180 to get the voltage). This is the voltage below which drag brakes can be employed, and it needs to be slightly above 1.2V - the minimum voltage to energize the board.

Note: it's very rare that you ever need to update the boot loader.

Once you've downloaded the binary, you need to switch your client device to point to the WiFi Link.

Attach the WiFi Link to the eCom using the skinny little JST connector cable. This cable provides power and signal. **DO NOT** connect the USB-C to the WiFi Link.

Apply some power to the eCom. If it's in a car, then connect the braids or lead wires to a power supply - keep the wheels raised because the motor will spin. Apply more than 3.3V but not more than say 8V - enough to energize the WiFi link. You'll need to ensure your power supply is providing up to about 3 amps, the motor will need some current to start and the WiFi radio consumes some current too.

Open the WiFi settings in your client device and find the WiFi link's SSID: ***ESCape32-WiFi-Link***

Connect to it - note: it doesn't require a password.

Usually, the default browser on the client device will open to display the WiFi Link page. If it does not, navigate to: [http://escape32.local/](http://escape32.local/) It might take a second or two to refresh the page. Be patient and refresh the browser. When it's connected you'll notice a blue flashing led on the WiFi Link. The browser page [looks like these screenshots](https://github.com/neoxic/ESCape32/wiki/WiFiLink#screenshots).

On the first tab, use the slider and slide it to the left to stop the motor. (Just a precaution)

Click on the third, "Firmware" tab.

Click on "Choose file"

This should open a file selection dialog in the browser. Navigate to where you downloaded the binary, and select the binary.

"Type" should (obviously) be "firmware".

You might want to check "force" - if you get an "incompatible" message.

Click on "Update"

The process should complete successfully in a few seconds and the name of the updated binary shall now appear at the bottom of the screen.

The Remora will reboot, but you might also want to remove and reinstate power to the eCom. The motor should turn and all the parameter values are reset to the defaults - so you might want to set them again. Go through the connection process again and navigate to the firmware tab in the WiFi Link browser page again to ensure that the name of the firmware update now appears.

Remove power.

Unplug the WiFi cable.

All done.

## Troubleshooting the WiFi Link

If the SSID does not display, wait a minute or 2, sometimes it's slow to respond. If it does not respond within a couple of minutes, power off and check the connector is properly inserted in the socket.

Do ***not*** have more than one browser window open to the URL. It's very easy if you use multiple tabs to inadvertently have more than one tab pointing to [http://escape32.local/](http://escape32.local/).

If the blue led does not light on the WiFi link then make sure you are providing at least 3.5V and 2Amps to the Remora. Also, it's possible that you either have a broken cable or a broken socket on either the WiFi Link Adapter of the eCom itself - these connectors sometimes break.