# Welcome to the new-timer wiki!
The application has 2 major functions 
1. The application uses a state machine to manage and time a flight.
1. 1. The flight profile has armed, takeoff, cruise, warning burp, and landing modes

2.  The application is used to control the speed of an electric motor used in a control line airplane
2. 1. It utilizes an MPU5060 chip as a measurement of the pitch and roll angle of the airplane.  
2. 2. The application then trims the speed speed command based on its angle. hr 
## Modes of operation 
The application has a trainer mode that runs through a speed profile.  all values are available for setup
wait time 
armed time 
accel time - spin-up time
take off time, full speed
fly time, cruised speed
burp quick speed change to get ready to land
ready land- a time before the motor cuts out
land spin down the ramp of the motor, not needed usually 

## PCB mounting MEMS sensor  
PCB should be mounted flat, lengthwise along the fuselage 
Z=axis is yaw  X-axis  is pitch Y-axis is roll

## Dangerous flight modes 







### In expert mode, 
an accelerometer can trim speed based on pitch and roll angle.

The transfer function is {{{

### In the trainer model, 
the accelerometer shuts off the motor when the airplane's angle vectors are inconsistent with the flight path.  

### In any flight mode, 
if the yaw angle suddenly increases, it is considered a crash
If the yaw angle stops changing, in the post-take mode the airplane has crashed
if during takeoff mode the pitch angle changes suddenly, the aircraft has nosed over or had a bad launch 



limit thresholds will be flash-based parameters  
max_angleX, max_angleY, max_angleZ


  
  



