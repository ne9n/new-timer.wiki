Welcome to the new-timer wiki!
The application has 2 major functions 
1. The application uses a state machine to manage and time a flight.
1. 1. The flight is broken into armed, takeoff, cruise, warning burp, and landing

2.  The application is used to control the speed of an electric motor used in a control line airplane
2. 1. It utilizes an MPU5060 chip as a measurement of the pitch and roll angle of the airplane.  
2. 2. The application then trims the speed speed command based on its angle. hr 

the application has a trainer mode that runs through a speed profile.  all values are avialable for setup
wait time 
armed time 
accel time - spin up time
take off time, full speed
fly time, crused speed
burp quick speed change to get ready to land
ready land- time before motor cuts out
land spin down ramp of motor, not needed usually 

accelermometer 
PCB should be mounted flat, lenght wise along the fuselede 
Z axis is yaw  Xaxis  is pitch Y azis is roll

crash protection --Acclermotoer is used to tell if the airplane hits the ground while the motor is on and shuts it off to prevent smoking a motor

Bad launch protection -  if during the launch-phase a high-pitch change will shut off teh motor. can cut of from a nose over or bad hand launch 

Weed or cut away protection --  if the controller detects a large change in the yaw angle, it will stop the motor.  catching the lines on take off and a line break are cases of this. 

pilot shut off-  a quick full up elevator  will shut off the motor  in trainer mode.  

Pit crew can shut off the motor with a quick yaw or roll of the airplane






In expert mode accleramotor can trim speed based on pitch and roll angle 



in trainer more 






 
