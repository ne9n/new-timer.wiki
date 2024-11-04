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
### Crash protection
Acclermotoer is used to tell if the airplane hits the ground while the motor is on and shuts it off to prevent smoking a motor

### Bad launch protection
If during the launch phase, a high-pitch change shuts off the motor. The controller can cut off from a nose over or bad hand launch 

### Weed or cutaway protection: 
If the controller detects a large change in the yaw angle, it will stop the motor. Catching the lines on takeoff and a line break are cases of this. 

### Pilot shut off
a quick full-up elevator will shut off the motor in trainer mode.  

The pit crew can shut off the motor with a quick yaw or roll of the airplane






In expert mode accleramotor can trim speed based on pitch and roll angle 



in trainer more 






 
