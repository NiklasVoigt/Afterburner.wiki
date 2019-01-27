# ESP32 build settings

The compiled binary size with WiFi code exceeds 1Mbyte, so you cannot use the default partition scheme.
You must instead use Minimal SPIFFS.


# Required libraries to be added to Arduino environment.

**ESP32** 

https://dl.espressif.com/dl/package_esp32_index.json (V1.0.0)  
https://dl.espressif.com/dl/package_esp32_dev_index.json (V1.0.1-RC1)  **See note about AsyncTCP**  
**RECOMMENDED V1.0.1**: https://github.com/espressif/arduino-esp32 or 
https://dl.espressif.com/dl/package_esp32_index.json (V1.0.0) **See note about AsyncTCP**<BR>

   - WifiManager :  The one from stock library manager didn't work with esp32, try [https://github.com/tzapu/WiFiManager/tree/development](https://github.com/tzapu/WiFiManager/tree/development)

   - TelnetSpy : https://github.com/yasheena/telnetspy

   - OneWire: [https://github.com/stickbreaker/OneWire](https://github.com/stickbreaker/OneWire) (for ESP32)

   - DallasTemperature: [https://github.com/milesburton/Arduino-Temperature-Control-Library](https://github.com/milesburton/Arduino-Temperature-Control-Library)

   - ESPAsyncWebServer: https://github.com/me-no-dev/ESPAsyncWebServer

   - AsyncTCP: https://github.com/me-no-dev/AsyncTCP
> If using ESP32-1.0.1-RC1 (or later), you must use [the idf-update branch](https://github.com/me-no-dev/AsyncTCP/tree/idf-update) AsyncTCP

   - WebSockets: https://github.com/Links2004/arduinoWebSockets

   - RTClib: https://github.com/adafruit/RTClib

   - ArduinoJSON: https://github.com/bblanchon/ArduinoJson

   - Adafruit_GFX: https://github.com/adafruit/Adafruit-GFX-Library

   - Adafruit SH1106 (for ESP32): https://github.com/nhatuan84/esp32-sh1106-oled

