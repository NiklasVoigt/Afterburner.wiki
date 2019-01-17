# WiFi Manager Configuration

## Introduction
The ESP32 processor used in the diesel heater controller can function in the following WiFi operation modes:
   - AP - Access Point - clients can directly connect
   - STA - Station mode - connecting to an existing WiFi network
   - STA+AP - Simultaneous Station and Access Point

However to connect as a WiFi station requires credentials to be sent to the host Access Point to gain access to that network.  
These credentials being the SSID and password for the Access Point.

Obviously as each network will have unique credentials, a way to define these credentials needs to exist that is relatively easy for the user to define.  
The laziest way is to hard code this into the firmware, which has obvious disadvantages.

A better way is to make use of the WiFiManager library, whereby a special web page is enabled allowing a user to firstly connect directly to the ESP32 over WiFi via its own Access Point, and then define the credentials for the network to connect to.  

Once defined, the ESP32 then runs in STA+AP mode, allowing direct client connections, or clients from the host WiFi network to connect.

## Initial configuration
The very first time firmware is loaded into the ESP32, obviously no credentials have ever been defined.  
Therefore the ESP32 boots up only hosting its own Access Point.

The credentials for this Access Point are as follows:
   - SSID: BTCESP32
   - Password: thereisnospoon

Once a client gains access to the heater controller over WiFi, they can then open a web browser to IP address **192.168.4.1**.  
By default this will be the usual heater control web page.

## Starting WiFi Manager
There are several ways to initiate the WiFi manager Configuration Portal:
   - BOOT button
   - OLED menu
   - Web page

### BOOT button
The BOOT button is usually only used to initiate a firmware upload, holding this button down whilst resetting the ESP32 processor.  
However, this button can also be used for any use by a user program.  
Here we use it to start or stop the WiFi Manager:
   - Short press (< 1 second) - Enable configuration portal.
   - &gt; 1 seconds press (< 5 seconds) - Disable the configuration portal.
   - &gt; 5 seconds - Erase existing credentials and enable the configuration portal.  
All of the above actions result in the processor being restarted via reset, bringing up a notification on the OLED display.

To assist in determining how long your press of the BOOT button has been, the WiFi icon on the OLED will be adorned with a subtext showing the mode the ESP32 will reboot into: 
 
|  Initial press  |  1 second hold  |  5 second hold  |  
|  ------  |  ------  |  ------  |
| Config Portal | Heater control | Erase credentials, Config Portal |
|  ![wifiIconCFG](uploads/165f6277f9edb7cffb323b0139e3d909/wifiIconCFG.bmp)  |  ![wifiIconAP](uploads/4ef9992facf2744d99355de21f5b63db/wifiIconAP.bmp) _or_ <BR>![wifiIcon](uploads/5aa756c617d09735441cf0288a1f7bc0/wifiIcon.bmp) |  ![wifiIconCFG](uploads/165f6277f9edb7cffb323b0139e3d909/wifiIconCFG.bmp)  |



