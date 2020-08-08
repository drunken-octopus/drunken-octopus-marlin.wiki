![alt text][logo]

## How does *Drunken Octopus* differ from LulzBot Marlin?

To simplify the code, a few things have changed:

- I have removed or replaced LulzBot logos to prevent possible trademark complications.
- After changing the Z offset you must now save it using the save settings menu item, for consistency with other settings.
- I have simplified firmware file names for ease of understanding.
- You need to tell Cura to connect to unknown printers, as Cura LE does not know about *Drunken Octopus*.
- The M115 output is now unmodified from the standard Marlin response.
- I have removed EMI mitigation code to simplify endstop and probe troubleshooting.
- All Mini firmware now outputs LCD data, regardless of whether one is hooked up.
- You can build it on a Windows 10 PC using *Windows Subsystem for Linux* (in addition to the Arduino IDE or standalone Linux)

[logo]: https://github.com/marciot/drunken-octopus-marlin/raw/master/images/drunk-octopus-lcd-2.bmp "Drunken Octopus Logo"