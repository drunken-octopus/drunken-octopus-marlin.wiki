Lulzbot TAZ6 Archim2 Conversion Guide:
I put together a guide that I am refining as I get feedback from others that documents the steps and considerations I took while converting the stock Lulzbot TAZ6 with RAMBo 1.3L to the Archim2 controller board. With more people using this configuration, the development curve should accelerate!
[Lulzbot TAZ6 Archim2 Conversion - Github](https://github.com/radensb/TAZ6-Archim2-Conversion)

### Special Note when Using Drunken Octopus

If using _Drunken Octopus_ firmware, please connect the bed washers to pin 20 (SERVO0_PIN), rather than pin 19, as shown by the red wire below (the black wire leads to the toolhead):

[[images/archim2.0_gpio.jpg]]