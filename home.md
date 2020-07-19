# Home page for Bluetooth/WiFi Diesel Heater Controller documentation  
## Version 1 PCB
<img src="uploads/e0d9b6e8d7e3278108c172c9dfea79ab/BTC2.jpg" alt="Front view" width="300"/>
<img src="uploads/a98420a503e9d88e81688f3673f40235/BTC1.jpg" alt="Rear view" width="300"/>  

## Version 2 PCB, offered with case
<img src="uploads/47d051ec08ad1fcbdd05ec9a34766cf9/56161804_427457621343959_2334075276654280704_n.jpg" alt="V2 PCB inside case" width="480"/>
<br>
<img src="uploads/cd742b74b362eba817dbd72ab3129e78/BlackCase_BlueButtons.jpg" alt="Black/blue case" width="300"/>
<img src="uploads/4ca5c0cc2df9718aaf9deff05f470eef/WhiteCase_GreyButtons.jpg" alt="White/grey case" width="300"/>

## Compatibility
The design presented here will only work with heaters that use a "blue wire interface".  
Of course the colour of the wire is only that of a PVC sheath.  
The important aspect is what the electronics hardware exists at either end of the blue wire.

### Digital protocol controllers
If your heater uses one of the following style controllers, this design **will** be compatible:  
![Rotary](uploads/24ebe408965a916fc0a0f2b5294be914/Rotary.PNG)
<img src="uploads/1e2dbba5619b43a5e477b548c1ccc9bf/LEDcontroller.jpg" alt="LED controller" width="200"/>
![BlackLCD-good](uploads/95e3d213c044c472579ad3ec06b8a1a6/BlackLCD-good.PNG)
<img src="uploads/af109cddb231e7df0297d692b1e3a96b/BlueLCD.jpg" alt="Blue LCD" width="300"/>  

### Controller loom connection
The digital protocol controllers use one of 2 styles of loom connection.  
A 3 pin triangular waterproof conenctor, or a smaller round 3 pin waterproof connector:  
<img src="uploads/7fe89a4c612ef4b517a18193cc0d4228/3pinplug.jpg" alt="triangular plug" width="200"/>
<img src="uploads/18dc90a776f3b4de181e6936d4d0529a/3pinplugcircular.jpg" alt="circular plug" width="200"/>

### Heater control PCB (remains in use)
The all important part though is the control PCB within the heater.  
This is the PCB within a blue wire enabled heater that will 100% work with this controller design.  
The blue wire interface is circled in the following photo:  
![20190111_083207](uploads/4d758c5478777c3b2077614956d23420/20190111_083207.jpg)
<img src="uploads/658fbea92b4a4f3cf0386b5512f8dcd5/HeaterPCB.jpg" alt="Heater PCB" width="600"/>
![BlackControlBoardjpg](uploads/db63be81b675afc73be1c92bd94adcf4/BlackControlBoardjpg.jpg)
![Otherdigitalcontroller_-_Interface](uploads/bbf499abef8c41ac0b07d903287c6e8f/Otherdigitalcontroller_-_Interface.jpg)  
The important selection criteria is whether a dual transistor multiplexer is evident on the input path of the blue wire, this sort of topology **must** exist, if the wire runs direct to the microprocessor, it is most likely incompatible, and probably an analogue voltage from a pot:  
![BlueWireIF](uploads/491d71e7576b446351d4634d30e1a038/BlueWireIF.PNG)

### Incompatible Control board
This heater PCB is **DEFINITELY NOT COMPATIBLE**  
The buzzer is the first giveaway, plus the lack of a main relay.
The controller will also just be a basic pot and switches.
<img src="uploads/6223395aceecf806fb5fa7fe0bd50b46/NOTbluewire.PNG" alt="Not blue wire" width="350"/>
<img src="uploads/e29a446518cb83a78133dd21a18ab0b5/IncompatibleHeater.PNG" alt="Not blue wire" width="350"/>  
![BlueDigitLCDECU](uploads/4f09ea6e698833017391cdd62cf19957/BlueDigitLCDECU.jpg)
### Incompatible Controller
This sort of controller has the right plug, but wrong protocol - it cannot be replaced with an Afterburner.!<img src="uploads/958c2e12ffc45e82c51c1057ff46b8f2/Incompatible.jpg" alt="Wrong protocol controller" width="350"/> ![BlackLCD-BAD2](uploads/8a785473f44af2026a3364b81569652c/BlackLCD-BAD2.png) 
![Belief](uploads/b430d03936cd9df5748099e00caa7764/Belief.jpg)

## Software design

[Required Arduino Libraries](ESP32-Arduino-build-&-required-libaries)

[JSON dictionary](json-dictionary)

## ESP32 Considerations

[Bootloading production PCBs](Flashing-Production-PCBs-via-USB-serial-port)

## Hardware design

[Hardware design files](Hardware-design-files)

