**Update from 29.12.2021 - current firmware is working not stable at certain conditions (high amplitude and certain distances)**   
See https://github.com/iliasam/Laser_tape_reverse_engineering/issues/5  
  
Currently two types of laser tape measure modules are exists: U85A and U85B.



U85B is a name of modern modules that are used in laser tape measures.  
PCB of the module is marked as 85A/85B.  
Notice that pervious version of such modules is exists: 81B, but I can't guaranty that my firmware will work well at 81B hardware.  
Module size: 41x17x7mm, Weight: ~4g  
<img src="https://github.com/iliasam/Laser_tape_reverse_engineering/blob/master/PCB_photos/module_85b/dimensions.png" alt="drawing" width="500"/>
<img src="https://github.com/iliasam/Laser_tape_reverse_engineering/blob/master/PCB_photos/module_85b/shop/image.jpg" alt="drawing" width="400"/>  
Specific attribute of such modules: they have rectangular lens at the photodiode!
  
You can see some information about reverse engineering this module here:  
https://github.com/iliasam/Laser_tape_reverse_engineering/tree/master/PCB_photos/module_85b  
I do not draw schematic at this time.    
   
Firmware (including HEX files) is placed here: https://github.com/iliasam/Laser_tape_reverse_engineering/tree/master/Code/CortexM0  
12/2021 Notice that temperature compensation method is taken from previous modules, so temperature compensation can work badly.  
  
### Current changes of hardware and firmware (comparing to 701/703A modules) (10/2021):  
* 85U modules are more sensitive at shorter distances (< 30 cm). Sensitivity of older bigger modules dropped significantly when object was close to rangefinder module.  
* Firmware is not controlling beeper (it was used in calibration in prev. modules)  
* External buttons are not used, calibration could be started only by UART command.  
* You don't need to short pins (7-8) at PCB to get module enabled, just connect "PWRON" pin to power source pin.  
  
### Where to find such modules?  
X-40 laser tape: looks like older X-40 but have 85B installed. It have only 6 screws in its case (not 7 (with 1 hidden) as in older versions).  
Notice to the form of photodiode lens!  
<img src="https://github.com/iliasam/Laser_tape_reverse_engineering/blob/master/PCB_photos/module_85b/shop/x-40_new.jpg" alt="drawing" height="400"/>
  
Such module should contain 85b module: https://www.aliexpress.com/item/1005001394260306.html  
**Notice: according to information from https://www.hackster.io, this seller sell devices with round photodiode lens, which are not 85B!**  
Price is 22$  
<img src="https://github.com/iliasam/Laser_tape_reverse_engineering/blob/master/PCB_photos/module_85b/shop/type1_imageA.jpg" alt="drawing" height="400"/>
<img src="https://github.com/iliasam/Laser_tape_reverse_engineering/blob/master/PCB_photos/module_85b/shop/type1_imageB.jpg" alt="drawing" height="400"/>    
   
