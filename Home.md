Welcome to the DiyBatteryBMS wiki!

The DIY Battery BMS has the following features:

### Victron Support
* Receive data from a Victron Smart Shunt (different models supported) in the Victron Text Protocol

### CAN Bus (Pylontech Protocol)
* Send Charge Voltage 
* Send Charge Current
* Send Battery Voltage
* Send Battery Current
* Battery charge request flags
Currently a fake Battery Temperature is sent, this will be changed in the future.

### Features
* UI for monitoring and configuration changes of all parameters.
* MQTT sending of data in JSON format
* Reduce charge current by SOC
* Force Charge by Inverter for Off Peak Charging (triggered via MQTT)
* Adjustable Charge Voltage and Current
* OTA Updates

Recommended hardware:

[esp32dev](https://amzn.to/3ypBQsv)

[esp32plus](https://amzn.to/3R43zWv)

[LCD](https://amzn.to/3WDjRJb)

[Victron Smart Shunt](https://amzn.to/3JV64q7)

To install please see the Install wiki page!