# WiFi Manager Configuration

## Introduction
The ESP32 processor used in the diesel heater controller can function in the following WiFi operation modes:
   - AP - Access Point - clients can directly connect
   - STA - Station mode - connecting to an existing WiFi network
   - STA+AP - Simultaneous Station and Access Point

However to connect as a WiFi station requires credentials to be sent to host Access Point to gain access to that network.  
These credentials being the SSID and password for the Access Point.

Obviously as each network will have unique credentials, a way to define these needs to exist that is relatively easy for the user to define.  
The laziest way is to hard code this into the firmware, which has obvious disadvantages.

A better way is to make use of the WiFiManager library, whereby a special web page is enabled allowing a user to firstly connect directly to the ESP32 over WiFi via its own Access Point, and then define the credentials for the network to connect to.  

Once defined, the ESP32 then runs in STA+AP mode, allowing direct client connections, or clients from the host WiFi network to connect.

