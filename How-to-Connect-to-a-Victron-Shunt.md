Please make sure to know that your Victron device is outputting 3.3v logic level on it's serial port.

The ESP devices cannot accept 5v on the pins, so if your device outputs higher than 3.3v you may destroy your device.

Only the TX and Ground pins from the Victron Smart Shunt need to be connected, the RX on the Victron device can be left, but please note you have to specify a Pin for TX and RX in the software.

In the software RX is from the TX of the Victron, and TX goes to RX on the Victron.

The defaults for each board (platform) can be different, for the ESP32 the serial port is RX=33 and TX=32, for the ESP32-S3-DEVKITC-1 Pin RX=47 and TX=48.

Once running the Serial port pins are user changeable in the GUI. 

![20220806_205931](https://github.com/sijones/DiyBatteryBMS/assets/6588984/caee2b99-e22f-4c6c-8b12-33945b41c580)
