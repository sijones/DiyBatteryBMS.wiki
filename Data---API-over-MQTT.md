The MQTT Interface is key to controlling the software.

DIY Battery BMS will send out the current status on the topic that is set in the UI, plus Data as the key, this Data key will contain a JSON string with the current state:

> {"RealTime":true,"battsoc":93,"battvoltage":5319,"battcurrent":-56,"chargeenabled":true,"dischargeenabled":true,"forcecharge":false,"chargecurrent":51111,"dischargecurrent":100000,"totalheap":316320,"freeheap":202928}