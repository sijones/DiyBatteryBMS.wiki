The wiring of the Can Bus adapter is using the standard SPI pins, this only applies to the MCP2515 CAN controller builds, not the ESPCAN build.

![image](https://github.com/sijones/DiyBatteryBMS/assets/6588984/f47398c3-94b4-434e-b20e-96a6ec08bdab)

This consists of 

* MOSI/SI (ESP32 Pin 23) - Serial Data In to SI Pin on CAN Adapter
* MISO/SO (ESP32 Pin 19) - Serial Data Out to SO Pin on CAN Adapter
* SCLK (ESP32 Pin 18) - Serial Clock Signal to SCLK on CAN Adapter
* SS/CS (ESP32 Pin below) - Chip Select to CS on CAN Adapter

The INT pin on the adapter is not used, so leave it unconnected.

These are the classic ESP32 pins. An ESP32-S3 uses different ones.

The CS Pin is user configurable in the UI, and has to be set before CAN will start. The usual pin is 2 for ESP32Dev and 5 for ESP32Plus.

If using the Waveshare Dual CAN, wire CS1 pin to 3.3v - NOT 5v. This is to make sure the second MCP doesn't try and interfere with the SPI communication due to it being left floating.

![image](https://github.com/sijones/DiyBatteryBMS/assets/6588984/c0744eb4-c4fb-4a30-98aa-8eb48685ef59)

The project is being built on and used by ESP32Plus - 
![image](https://github.com/sijones/DiyBatteryBMS/assets/6588984/48245945-c726-4e87-95de-e628bb16fff3)
