# Lulzbot TAZ6 Archim2 Conversion Guide:

I put together a guide that I am refining as I get feedback from others that documents the steps and considerations I took while converting the stock Lulzbot TAZ6 with RAMBo 1.3L to the Archim2 controller board. With more people using this configuration, the development curve should accelerate!
[Lulzbot TAZ6 Archim2 Conversion - Github](https://github.com/radensb/TAZ6-Archim2-Conversion)

## Possible issues you may encounter:

- The Archim is a lot more finicky when it comes to flashing. I have instructions [here](https://github.com/marciot/drunken-octopus-marlin/wiki/How-to-Flash-Archim-Firmware)
- The drivers on the Archim 2.0 can easily overheat. Overheating drivers may cause:
  - Skipped steps on Z and foreshortening of prints
  - The extruder motor may stop during a print
- The default firmware settings in Drunken Octopus are taken from the TAZ Pro and have *not* been validated for a TAZ 6 or Workhorse (because I don't own these printers), therefore they may not be optimal. I suggest experimenting with the following commands:
  - [M906 TMC Motor Current](https://marlinfw.org/docs/gcode/M906.html)
  - [M569 Set TMC stepping mode](https://marlinfw.org/docs/gcode/M569.html)
  - [M119 TMC OT Pre-Warn Condition](https://marlinfw.org/docs/gcode/M911.html)
  - [M912 Clear TMC OT Pre-Warn](https://marlinfw.org/docs/gcode/M912.html)
  - [M122 TMC Debugging](https://marlinfw.org/docs/gcode/M122.html)
- If you find better settings, please let me know about them and I can add them to drunken octopus.
- Another thing to try is to [wire your Z motors in series](https://www.instructables.com/id/Wiring-Your-Z-Stepper-Motors-in-Series). This may put less load on the Trinamic drivers.