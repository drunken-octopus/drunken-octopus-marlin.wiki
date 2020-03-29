Lulzbot TAZ6 Archim2 Conversion Guide:
I put together a guide that I am refining as I get feedback from others that documents the steps and considerations I took while converting the stock Lulzbot TAZ6 with RAMBo 1.3L to the Archim2 controller board. With more people using this configuration, the development curve should accelerate!
[Lulzbot TAZ6 Archim2 Conversion - Github](https://github.com/radensb/TAZ6-Archim2-Conversion)

### Bed Washers Pin when using Drunken Octopus

If using _Drunken Octopus_ firmware, please connect the bed washers to pin 20 (SERVO0_PIN), rather than pin 19, as shown by the red wire below (the black wire leads to the toolhead):

[[images/archim2.0_gpio.jpg]]

### How to Flash Firmware:

For flashing firmware, it is recommended to use [BOSSA](https://www.shumatech.com/web/products/bossa). From the main UI, you should check the "Erase all" and "Boot to Flash" when uploading firmware:

[[images/bossa.jpg]]

If you have difficulties flashing, close down and restart BOSSA, hold down the "Erase" button on the board while pressing the "Reset" button (or power cycling the board); release the "Erase" button, at this point you should be able to flash. Another helpful tip is to open the Windows Device manager; if the board is ready to accept firmware, you will see "Bossa Program Port" under "Ports (COM & LPT)"

[[images/device_manager.png]]