There are two different WiFi Link options:

   1. The one sold by ESCape32 - which is a custom part.    
   1. One we've made based on an off-the-shelf ESP32 S2, with an accompanying custom adapter board.    

If you've bought either one of these then it'll already be flashed and it will work out-of-the-box.

If you intend to make one yourself or think you need to update the firmware on it then this page describes how to flash the latter part with the ESCape32 released binary. Flashing the one sold by ESCape32 should be similar ...

## Flashing an ESP32 S2 WiFi Link

Follow the link in the [ESCape32 Wiki](https://github.com/neoxic/ESCape32/wiki/WiFiLink) and install the software tooling. Connect the board to a computer using a USB-C cable. Make sure you can see the device in the computer's USB device list. (I had issues getting it to appear in Linux and resorted to using a Mac.) We have also flashed the device using Windows.

Download the latest [binary release](https://github.com/neoxic/ESCape32-WiFi-Link/releases) from git. 

Before you flash the device connect the device to your computer using a suitable USB-C cable. Then, reset the device by following this process:  

  1. Hold the board between thumb and index finger in your left hand.  
  1. Plug the USB-C cable in at the right.  
  1. With your index finger hold in the "0" button.  
  1. With your thumb, press RST button and release it.  
  1. Release the "0" button.  

It should now appear in the computer's USB device list.

## MacOS

On a Mac, use the esptool python program to flash it. Detect the correct USB port by listing the devices after plugging it in and resetting it using the process above. From a terminal window, enter this command to see the USB device list:

    ls -alt /dev/cu*
  
From a terminal window run something like this (substitute your device identifier e.g. usbmodem010).
 
    esptool.py -p /dev/cu.usbmodem01 write_flash 0x00000 ESCape32-WiFi-Link-1.5-ESP32-S2.bin


## Windows

To flash it on Windows download the flash tools from here: https://www.espressif.com/en/support/download/other-tools. Install it by extracting the contents from the zip file. Read the instructions in the associated pdf file entitled "Regular Download Example". It's intuitive to use but it does have a couple of "gotchas".

  - Attach the device and reset it.   
  - Run the utility.  
  - Complete the popup window:  
    - ChipType ESP32-S2   
    - WorkMode Develop   
    - LoadModule USB   
  - Hit OK  
  - Another window is displayed with a single tab labeled SPIDownload  
  - In the top line, navigate to the binary (ESCape32-WiFi-Link-1.4-ESP32-S2.bin) by clicking on the ellipse "..."   
  - After the "@" enter "0x00000"  
  - Check the box to the left of the file name - the whole line then should be highlighted in green.  
  - You can just use the default values - or, I like to set SPI Speed to 20MHz. Note clicking on "Default" resets all of these values.  
  - Click on the COM: drop down on the right - you should only see a single COM port listed - select this.  
  - Click "START". The window shows an advancing green bar.  
  - The console window should now say something like:  
  - Changing baud rate to 115200  
      Changed    
      SPI_BOOT_CRYPT_CNT 0    
      SECURE_BOOT_EN False    
      Compressed 858688 bytes to 525693...    
      
      is stub and send flash finished    

Reboot it by plugging/unplugging the USB cable.

## Finishing Up

Connect it to the Remora1 - preferably without a motor attached to the board.

Apply power (at least 7v) to the Remora1. In your phone/tablet/computer browse the available WiFi networks and attach to the WiFI AP - named: ***ESCape32-WiFi-Link***

Open a browser and browse the link: [http://escape32.local](http://escape32.local)

Look closely at the bottom of the third firmware tab you'll see you are running the 1.4 version of the WiFi link firmware.



