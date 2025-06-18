The wiring of the Can Bus adapter is using the standard SPI pins, this only applies to the MCP2515 CAN controller builds, not the ESPCAN build.

![image](https://github.com/sijones/DiyBatteryBMS/assets/6588984/f47398c3-94b4-434e-b20e-96a6ec08bdab)

This consists of 

* MOSI/SI (ESP32 Pin 23) - Serial Data In to SI Pin on CAN Adapter
* MISO/SO (ESP32 Pin 19) - Serial Data Out to SO Pin on CAN Adapter
* SCLK (ESP32 Pin 18) - Serial Clock Signal to SCLK on CAN Adapter
* SS/CS (ESP32 Pin below) - Chip Select to CS on CAN Adapter
CAN Adapter requires one extra Pin
* INT (ESP32 Pin below) - Interrupt Signal to INT on CAN Adapter

The CS Pin is user configurable in the UI, depending on the build device used this Pin is initialised differently. For ESP32Dev the pin used is 2, for the ESP32Plus the Pin is 5.

If using the Waveshare Dual CAN, wire CS1 pin to 3.3v - NOT 5v. This is to make sure the second MCP doesn't try and interfere with the SPI communication due to it being left floating.

The INT Pin is fixed and only changeable by changing the build flags, the build flags is this line in the Platformio.ini file
esp32dev:
build_flags = -DCORE_DEBUG_LEVEL=4 -DCAN_BUS_CS_PIN=2 -DVEDIRECT_RX=33 -DVEDIRECT_TX=32 -DONEWIREPIN=12 -DCAN0_INT=22
esp32plus
build_flags = -DCORE_DEBUG_LEVEL=4 -DCAN_BUS_CS_PIN=5 -DVEDIRECT_RX=33 -DVEDIRECT_TX=32 -DONEWIREPIN=12 -DCAN0_INT=13

INT Pin for esp32dev is 22, for esp32plus it's 13.

![image](https://github.com/sijones/DiyBatteryBMS/assets/6588984/c0744eb4-c4fb-4a30-98aa-8eb48685ef59)

The project is being built on and used by ESP32Plus - 
![image](https://github.com/sijones/DiyBatteryBMS/assets/6588984/48245945-c726-4e87-95de-e628bb16fff3)
