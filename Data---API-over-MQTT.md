MQTT lets other software read and control the device. It is optional, and needs a MQTT server on your network.

This page is an introduction. **[MQTT.md](https://github.com/sijones/DiyBatteryBMS/blob/v3.0.0/MQTT.md)** lists every topic, field and command.

DIY Battery BMS will send out the current status on the topic that is set in the UI, plus Data as the key, this Data key will contain a JSON string with the current state:
### Data
> {"RealTime":true,"battsoc":93,"battvoltage":5319,"battcurrent":-56,"chargeenabled":true,"dischargeenabled":true,"forcecharge":false,"chargecurrent":51111,"dischargecurrent":100000,"totalheap":316320,"freeheap":202928}

By parsing the JSON string you can be kept up to date in any application that supports consuming MQTT data.

To use the data you need to do some calculations. 

* Battery Voltage: divide by 100 to get volts, so 5319 is 53.19 V.
* Battery Current: divide by 10 to get amps. Positive is charging.
* Charge Current and Discharge Current is in mA.

Charge Enable is the current state to allow charge or not.
Discharge Enable is the current state to allow discharge or not.
Force Charge is for charging from Grid, state will be true if it is.

Total Heap and Free Heap are the memory available and free out of the total, this is more for debugging purposes.

### Control
DIY Battery BMS Subscribes to the "topic" set in the UI with set and a key. The main ones are:
* ChargeEnable
* DischargeEnable
* ForceCharge

The default topic is `DIY-BATTERY`.

For example sending: 
* DIY-BATTERY/set/ChargeEnable with RAW value of OFF will stop charging, the Charge Current will be set to 0. Sending ON will revert the setting.
* DIY-BATTERY/set/DischargeEnable with RAW value of OFF will stop discharging, the Discharge Current will be set to 0. Sending ON will revert the setting.
* DIY-BATTERY/set/ForceCharge with RAW value of ON will make the Inverter charge from Grid, Sending OFF will revert the setting.

ForceCharge only works on the Pylontech and Growatt protocols with Request Flags enabled, or with the SOC Trick on.

Home Assistant needs no YAML: the device adds itself through MQTT Discovery about a minute after it connects.
