# Adding a Filament Run-out Sensor

There are two ways to detect a filament run out:

- Using a mechanical switch
- Using an encoder wheel and a hall-effect sensor (used on the _TAZ Pro_)

With the exception of the _TAZ Pro_ builds, the *Drunken Octopus* firmware for all TAZ builds is pre-configured for using a mechanical switch. This is the recommended style of run out sensor as it is easy to add and requires no custom electronics.

## Electrical Modifications:

Please see the following pages for your board:

* [Archim](Archim-Pinouts)
* [RAMBO](RAMBO-Pinouts)

## After the upgrade:

You must enable the filament run-out sensor from the LCD or from the serial console using [M412]. To avoid false positives, please set the run out distance to at least 3 mm.

[M412]:https://marlinfw.org/docs/gcode/M412.html