## Schematic & Bill of Materials

OLD Bill of Materials: [DieselHeater.pdf](uploads/fdae5fae2f96549175ded789e84dc991/DieselHeater.pdf)

### NOTE:
The schematic shows an I2C EEPROM.  
This is not presently supported but was added to the production board as it makes no difference to the board production, and may be handy in the future.  
As such, this can be omitted from the build.  
Non volatile storage is achieved using the "persistent" class available in the ESP32 software suite (uses FLASH memory).

The Bill of Materials and schematic show some errors.
The Driver IC should be a 74HCT1G126, not the LVC variant as shown, it must be HCT technology.
The voltage regulator should be a LF33, not LM1117

The silk screen overlay has the labels for R4 & R5 transposed. The 470R should be nearest the switch.

NEW Bill of Materials: [AfterburnerMk1BoM.pdf](uploads/fdae5fae2f96549175ded789e84dc991/AfterburnerMk1BoM.pdf)

## Gerber & NC drill design files (2 PCB's)
[BTCheater.zip](uploads/1390e8b392675d0606f3917f847d874c/BTCheater.zip)

The first green PCBs were produced by Seed Studio Fusion, 10 10x10cm boards for $4.90 USD, 2 fit into this area so 20 boards all up for 5USD, a steal.  
I can wholeheartedly recommend their services, very good quality, and most importantly, very reasonable shipping rates.

## Gerber & NC drill design files (1 PCB)
[BTCheater_single.zip](uploads/1390e8b392675d0606f3917f847d874c/BTCheater_single.zip)

for e.g. JLCPCB, costs about 6$ for 5pcs incl. shipping

## Production PCB considerations

### DS3231
The most cost effective way to source a DS3231 RTC is to obtain a DS3231 Real Time Clock Module For Raspberry Pi from eBay, then use a hot air gun to remove the chip from the module.  
As a bonus it comes with a free battery!  
The V1 PCB is not designed to take this battery directly, but it could be used as shown in the following image, if some of the solder mask is scraped away to expose the earthy copper:  
<img src="uploads/6bf7bf4a40bd265be0909883efbfc699/Battery2.jpg" alt="Battery" width="200"/>  

### Special parts for "green board" build
**Discrete single pin sockets**: eg: RS 718-5284. (low profile)  
![HolTiteSocket](uploads/fc0703aa92c3d3cc559e8b56cd7e57ac/HolTiteSocket.jpg)  
These sockets are used as the maintain a very low profile compared to the usual 0.1" strip header socket.  
They are used in two locations, OLED display & debug port.

1. The OLED can be removed for ready access to the battery terminals should it need to be replaced (optional).  
As the PCB holes are very large to accommodate these sockets, should you choose to do so, the OLED could be directly soldered and later easily de-soldered as an alternative. 

2. These sockets are also used to allow a FTDI232 USB adapter to be plugged in for flashing and debug purposes. (ESSENTIAL!).

**M3 Nylon screws and nuts** to secure OLED module.

**0.1" JST connector sets** (3 pin) for attaching to the heater loom, and remote DS18B20 temperature sensor.  
<img src="uploads/fd7e14a64179f690aa58711974ac3f51/JST.jpg" alt="JST PCB connections" width="300"/>  
These connections can alternatively be directly soldered to wires if desired.

**FTDI232 USB adapter** (or similar).  
![FTDI232.](uploads/f56bccf61b89999056b10fb7640166f2/FTDI232..jpg)  
This is essential for the initial [upload of firmware](Flashing-Production-PCBs-via-USB-serial-port) into the ESP32.  
Once firmware is installed, Over The Air (OTA) programming can be used for future firmware uploads.  
Telnet can also be used for debug stream info.

