# Clock Screen
<img src="uploads/3328304eb32825bb1eaf319a28192273/ScreenClock.jpg" alt="Clock menu" width="250"/>   

This menu presents the current time and date, as maintained by the Real Time Clock (RTC).  
This time is non volatile, time is maintained if the power is out by an integrated lithium coin cell.

This menu is basically passive, just showing the time, but from here the clock can be set, or timers defined by pressing the Up or Down keypad buttons respectively.

## Set Time
Pressing the Up keypad button from the Clock menu will present the Set Time menu.

<img src="uploads/487dc1158f0e7795572c4915c98d6394/ScreenClockSet.jpg" alt="Set Clock menu" width="250"/> 

Press Up to enter the clock setting mode.  
The day field will first be surrounded by a loop.  
Subsequent presses of Up will move to the next field, etc.  
<img src="uploads/2f6ec4a05b693b1d2fe1f72aad47fe2d/ScreenClockSetAdjust.jpg" alt="Clock Set" width="250"/>  
Pressing Left or Right allows the selected value to be adjusted.  
Pressing Down will backtrack to the previous edit field.

### Setting the time
Once happy with the new time setting, press Up (or Down) until SET is circled.  
<img src="uploads/735bbfc96761ec317a24fa6cb74588df/ScreenClockSetSave.jpg" alt="Clock Save" width="250"/>  
Pressing the Centre button will then upload the new settings into the RTC chip.

### Returning to parent menu (Clock)
To return to the Clock menu, "return" at the bottom of the screen must be circled.  
To get there without altering the actual time, press the Centre key when on any edit field.  
To actually set the time, you must press OK when the SET field is selected.

Either usage of the Centre key will then select the "return" field, press the Centre keypad button once again to return the Clock Menu.

## Timers
Pressing the Down keypad button from the Clock menu will present the Set Timer menus.  
<img src="uploads/94e76d5302d71d34c2f1e9868204035e/ScreenTimer.jpg" alt="Timer menu" width="250"/>  
Multiple timers exist, they can be navigated by pressing the Left or Right keypad buttons.

### Selecting and setting fields
Use the Up and Down buttons to select the field to be edited.  
<img src="uploads/ebee07788d85602b3d1ce3c078bfb5d8/ScreenTimerSet.jpg" alt="Timer set" width="250"/>  
Once selected, use the Left or Right keys to alter the value. Note that holding the these buttons down will enable auto repeat mode.

### Enabling or Disabling the timer
Using the Up/Down keys, navigate to the Timer Enable field.  
<img src="uploads/09dafa099dcf6c2be626f6ded7800513/ScreenTimerEnabled.jpg" alt="Timer enabled" width="250"/>  

The timer can operate in simple or advanced mode.  
Simple mode allows you to just enable or disable the timer by using the Left/Right keys.  

Advanced mode allows you to select which days the timer will operate for.  
Advanced mode is entered by holding down the Right key until a list of days appears instead of Enabled or Disabled:  
<img src="uploads/21a1ce761400e7791c4d893b3f31bb8f/ScreenTimerDays.jpg" alt="Timer days" width="250"/>  
Once enabled, the days can be selected by using the Left / Right keys.  
A day can be enabled or disabled by using the Up / Down keys.  
A day is enabled when shown in inverse text.

Leave this edit mode by once again holding the Right key.  
Assuming certain days were selected, the selection menu will change to "Hold Right" indicating there are days defined.  
<img src="uploads/26be61a2f74cce469dc303d641a92917/ScreenTimerHoldRight.jpg" alt="Timer days" width="250"/>  
If you move away from that field, you will then be able to see the enabled days.  
<img src="uploads/44907b04f3dc8a9196fcbe30dab2ec38/ScreenTimerDaysSelected.jpg" alt="Timer days" width="250"/>  

### Timer Repeat or One Shot
Timers can be set to repeat every day, or self cancel once expired.  
Navigate to the bottom right edit field then press Left or Right to toggle the setting.  
<img src="uploads/bfc8811bbe102ff102755eac8e6505d6/ScreenTimerDaysSelected.jpg" alt="Timer days" width="250"/>  

### Saving the timer
Once satisfied with the settings, press the Centre key.  
The settings are then stored to non volatile memory.  
<img src="uploads/d35c4a0c6c0fdafbbb115c9cf33430a7/ScreenTimerStoring.jpg" alt="Timer storing" width="250"/>  

### Returning to parent (Clock menu)
When the navigation line is selected, press the Centre key to return to the Clock menu.  
If a timer has been set, it will now appear on the top of the screen:  
<img src="uploads/c2a271bfbe2b8f96b90400034aeacb47/ScreenTimerIcon.jpg" alt="Timer icon" width="250"/>  

If the timer is set to repeat, the icon will gain an arrow looping about the icon:  

| **One time timer** | **Repeating timer** |
| :------: | :------: |
| ![ScreenTimerIconOnce](uploads/1776b92a8f3d64d95dde6374f8a12644/ScreenTimerIconOnce.jpg) | ![ScreenTimerIconRepeat](uploads/68969a1c924ff279eab1b3b5e150fa10/ScreenTimerIconRepeat.jpg) |  

The number within the icon indicates which timer is defined, not how many times it will repeat.
