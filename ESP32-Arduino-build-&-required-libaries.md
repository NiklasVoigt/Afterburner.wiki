# ESP32 build settings

The compiled binary size with WiFi code exceeds 1Mbyte, so you cannot use the default partition scheme.
You must instead use Minimal SPIFFS.


# Required libraries to be added to Arduino environment.

**ESP32** 

https://github.com/espressif/arduino-esp32 *or*  
https://dl.espressif.com/dl/package_esp32_index.json (V1.0.1)

   - WifiManager :  The one from stock library manager didn't work with esp32, try [https://github.com/tzapu/WiFiManager/tree/development](https://github.com/tzapu/WiFiManager/tree/development)

   - TelnetSpy : https://github.com/yasheena/telnetspy

   - OneWire: [https://github.com/stickbreaker/OneWire](https://github.com/stickbreaker/OneWire) (for ESP32)

   - DallasTemperature: [https://github.com/milesburton/Arduino-Temperature-Control-Library](https://github.com/milesburton/Arduino-Temperature-Control-Library)

   - AsyncTCP: https://github.com/me-no-dev/AsyncTCP  

   - WebSockets: https://github.com/Links2004/arduinoWebSockets

   - RTClib: https://github.com/adafruit/RTClib

   - ArduinoJSON: https://github.com/bblanchon/ArduinoJson

   - Adafruit_GFX: https://github.com/adafruit/Adafruit-GFX-Library

   - Adafruit SH1106 (for ESP32): https://github.com/nhatuan84/esp32-sh1106-oled

