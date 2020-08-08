# If you can't connect via the serial port

Try this:

- From the Windows Device Manager, select "View -> Show Hidden Devices".
- Under the "Ports (COM & LPT)", right click each of the COM entries and select "Uninstall Device".
  - Check the "Delete the driver software for this device".
  - Repeat for each of the COM ports.
- Reboot your computer.

# How do I find the serial port used by the Archim?

- Open the Window Device Manager
- Expand the section called "Ports (COM & LPT)"
  - If you see "Serial GCode 3D Printer", the printer is online, but is not ready to accept firmware.
  - If you see "3D Printer powered by RAMBo", the printer is online, but is not ready to accept firmware.
  - If you see "Bossa Program Port" as one of the entries, it means the board is ready to accept firmware.

[[images/device_manager.png]]