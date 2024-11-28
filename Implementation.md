# Libraries

#include <Servo.h>
#include <EEPROM.h>
#include <MPU6050_tockn.h>
#include <Wire.h>
#include <ezLED.h>
#include "ADebouncer.h" 

# Button operation
## Long press, 
swaps between configure and execute mode.  
Resets execute state machine to ready 

## Very Long press 5 seconds 
Inits the system first time
Sets up EEPROM and default values 

## short press
In execute mode the system

in configure mode moves between profiles 

## double click
Writes any values to EEPROM that have changed, mostly the profile index and any performance data



