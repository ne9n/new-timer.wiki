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
A long press is about 2 seconds long 


## Very Long press 5 seconds 

soft reset 
Inits the system first time
Sets up EEPROM and default values 

Maybe onlfrom menu? 
calibrates MEMS sensor 
and sweeps ESC to range check it


## short press
In execute mode the system

in configure mode moves between profiles

## double click
Writes any values to EEPROM that have changed, mostly the profile index and any performance data




#flight profile
## Wait   
top state waiting for you to press start
### LED pattern 
Red blinking slow 
Green / Yellow profiles selected 
G off, Y off profile 1
G on  Y off  profile 2
G off Y on   Profile 3
G on  y off  Profile 4 

### exit
Short press this state

## armed 
This is to give time to walk out to the airplane 
### Entry: 
short press from armed
### Exit: 
armtime exceeded or long press 
### LED pattern: 
chasing 
Speed : 0

## takeoff ramp 
### Entry: 
armed state
### Exit:  
speed = takeoff speed,  long press
### LED pattern: 
flashing green 
Speed: ramping up from 0 to user profile takeoff speed
{ some work here this is a ++ each time

## takeoff
### Entry: 
takeoff ramp
### Exit: 
takeoff time exceeded, long press, crash 
###LED pattern:  Green steady 
Speed:  User profile takeoff speed

## fly
### Entry:  
takeoff 
### Exit:  
fly time exceeded, long press, crash
### LED pattern: 
debug state, exit state of crash 


 

 




# User profile


