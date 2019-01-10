## Introduction
The production PCB does not have the bootloader assistance hardware as fitted to the dev boards. <BR>
This hardware is usually inferior anyway, typically requiring the hand of man at the right moment to bootload.

The production PCB provides pushbuttons for the EN and BOOT pins, and is actually simpler to deal with once the process is understood.

## Required Hardware
No USB support is available on the production PCB. <BR>
To provide a USB to serial connection, a **FTDI232 USB adapter** is required.<BR>
Only the GND, power, Tx & Rx pins are connected on the production PCB. <BR>
**Note that the ESP32 is a 3.3V processor, so ensure the board is set to 3.3V mode.**

## Bootload Process
The ESP32 processor needs to be prepared for bootloading by following the following procedure: <BR>
1. Press and HOLD the EN button.
1. Press and HOLD the BOOT button.
1. Release the EN button.
1. Release the BOOT button.

If a serial debug session is active, the following message should appear:  

```
rst:0x1 (POWERON_RESET),boot:0x3 (DOWNLOAD_BOOT(UART0/UART1/SDIO_REI_REO_V2)) 
waiting for download
```
**IMPORTANT**  
Bootloading will fail if the serial debug session remains active.  
ESPtool will be unable to use the occupied serial port.  
Ensure the serial debug session is closed before the upload takes place.

Once uploading is completed, you finally need to press and release the EN button to reboot the ESP32 processor.  
The BOOT switch should not be operated at this time.