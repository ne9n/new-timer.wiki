# Libraries

#include <Servo.h>
#include <EEPROM.h>
#include <MPU6050_tockn.h>
#include <Wire.h>
#include <ezLED.h>
#include "ADebouncer.h" 

# Botton operation
## Long press, 
swaps between configure and execute mode.  
Resets execute state machine to ready 

## Very Long press 5 seconds 
Inits the system first time
Sets up eeprom and default values 

## short press
In execute mode the system

in configure mode moves between profiles 



