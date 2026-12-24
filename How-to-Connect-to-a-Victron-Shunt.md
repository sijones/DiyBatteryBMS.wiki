Please make sure to know that your Victron device is outputting 3.3v logic level on it's serial port.

The ESP devices cannot accept 5v on the pins, so if your device outputs higher than 3.3v you may destroy your device.

Only the TX and Ground pins from the Victron Smart Shunt need to be connected, the RX on the Victron device can be left.

In the software, RX is the pin wired to the TX of the Victron. The TX pin is optional, so leave it blank.

Most builds have no default, so set the RX pin on the Settings page. 33 suits most classic ESP32 boards. See [GPIO Hints](GPIO-Hints) for the ESP32-S3.

The shunt can also be read over Bluetooth, on builds with PSRAM, or from MQTT topics. Choose it under Settings, Victron Configuration.

![20220806_205931](https://github.com/sijones/DiyBatteryBMS/assets/6588984/caee2b99-e22f-4c6c-8b12-33945b41c580)
