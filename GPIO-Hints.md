## Recommended PIN Configuration

Set these in the web interface after flashing. Each build refuses pins that its board cannot use.

VEDIRECT_TX is optional: nothing is sent to the shunt, so leave it blank to keep the pin free. The MCP2515's INT pin is not used and does not need wiring.

### esp32dev builds (MCP2515)
- **CAN_BUS_CS_PIN**: 2
- **VEDIRECT_RX**: 33

### esp32plus builds (MCP2515)
- **CAN_BUS_CS_PIN**: 5
- **VEDIRECT_RX**: 33

### esp32-ESPCAN builds (built-in CAN)
- **CAN_TX_PIN**: 27
- **CAN_RX_PIN**: 26
- **CAN_EN_PIN**: 23
- **VEDIRECT_RX**: 33

### esp32s3-ESPCAN and esp32s3-MCP builds
Boards differ, so use the pins your board brings out for these. **Do not use the classic ESP32 pins above.** On an ESP32-S3 avoid:
- **0, 46, 47, 48**: refused by these builds
- **22 to 25**: do not exist
- **26 to 32**: used by the flash chip
- **33 to 37**: used by the PSRAM on the `-psram` builds
- **19, 20**: the USB port

Leave **CAN_EN_PIN** blank if your CAN transceiver has no enable pin.

### esp32s3-ESPCAN-waveshare (Waveshare ESP32-S3-CAN-RS485)
Already set in this build:
- **CAN_TX_PIN**: 15
- **CAN_RX_PIN**: 16
- **CAN_EN_PIN**: blank
- **VEDIRECT_RX**: 1

### ESP32-C3
No longer supported. The last build for it is 3.0.0-BETA8.
