To allow a program to access a USB device connection, the udev rules need to be changed to allow a regular python program access without any shenanigans:

The rules are in the file /etc/udev/rules.d
Most important rule:
SUBSYSTEMS=="usb",MODE="0666",GROUP="dialout"
That one allows full access to any regular old USB device (read and write and whatnot).
KERNEL=="ttyUSB[0-9]*",MODE="0666",GROUP="dialout"
KERNEL=="ttyACM[0-9]*",MODE="0666",GROUP="dialout"
These two rules allow access in the event that a program tries to access those other two connection types.

In addition, this command should be run to prevent ModemManager from stealing the device before the controllerMaster is able to:
sudo apt-get purge modemmanager