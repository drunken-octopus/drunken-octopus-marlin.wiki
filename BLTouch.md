# Adding a BLTouch to your Printer

There are special builds of *Drunken Octopus* for printers that have been upgraded with BLTouch. These are in the "custom" folder and are indicated by "BLTouch" in the name.

## BLTouch Mounting Options

The following are mounting options recommended by *Drunken Octopus* users:

Printer   | Notes | Link
----------|-------|------------------------------------------
TAZ 4     |       | https://www.thingiverse.com/thing:4558988
TAZ 6     |       | https://www.thingiverse.com/thing:3512979
TAZ Pro   |   1   | https://github.com/SynDaverCO/syndaver-axi/blob/master/Mechanical/Printed_parts/x_carriage/

1. Requires downgrade of printer to single extruder.

# After the Upgrade:

## Set the BLTouch offset

You may need to configure your BLTouch offset using [M851]:

```
; Run these commands from the console
M851 X<value> Y<value>     ; Set the offset
M500                       ; Save to EEPROM
```

You can also configure these values from the LCD.

## Modify your Start GCODE

All BLTouch firmware uses [Unified Bed Leveling] from Marlin. This modifies the behavior of [G29] to be a multi-part process. You will need to modify your start GCODE to pass addition parameters to [G29].

*Drunken Octopus* will do a 25 point probe with the BLTouch. This is a rather lengthy operation. You can choose to do a full probe at the start of each print; or run it infrequently and store the bed mesh for use at the start of each print.

### Full Probe at the Start of Each Print

Replace [G29] with:

```
G29 P1          ; Automatically probe accessible area
G29 P3          ; Fill un-probed areas with reasonable values - may need to be repeated
```
### Three-Point Probe at the Start of Each Print

As an alternative, you can run the full probe sequence weekly to determine the *bed mesh* and have your start GCODE run an abbreviated three-point probe to determine the *bed tilt*. To do a full manual probe:

```
; Run these commands from the console
G29 P1          ; Automatically probe accessible area
G29 P3          ; Fill un-probed areas with reasonable values - may need to be repeated
G29 S1          ; Save to slot 1
```

To measure the bed tilt at the start of the print:

```
G29 L1        ; Load the mesh stored in slot 1 (from G29 S1)
G29 J         ; No size specified on the J option tells G29 to probe the specified 3 points and tilt the mesh according to what it finds.
```

## What if my probe cannot reach all the points?

If Marlin isn't probing all the points, you may need to adjust the BLTouch offset. If you cannot get all the points to probe, you may need to manually calibrate certain points as documented in [Unified Bed Leveling].


[Unified Bed Leveling]: https://marlinfw.org/docs/features/unified_bed_leveling.html
[G29]: https://marlinfw.org/docs/gcode/G029-ubl.html
[M851]: https://marlinfw.org/docs/gcode/M851.html