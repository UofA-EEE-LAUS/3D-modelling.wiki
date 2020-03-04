# Welcome to the 3D-modelling wiki!

## Common instructions for RemoteAPI
*These steps are necessary for all components*

**V-REP**\
In V-REP, ensure that the line:  
`
simRemoteApi.start(19999)
`
is inside a non-threaded child script, under `sysCall_init()`  
(this runs once and starts the internal server for MATLAB to connect to)

**MATLAB**\
Ensure the files inside of  
```
C:\Program Files\V-REP3\V-REP_PRO_EDU\programming\remoteApiBindings\matlab\matlab
C:\Program Files\V-REP3\V-REP_PRO_EDU\programming\remoteApiBindings\lib\lib\Windows\64Bit
```
are copied into the current MATLAB workspace.\
From here, use the code provided in the desired part:
* [CrazyFlie](https://github.com/UofA-EEE-LAUS/3D-modelling/tree/master/CrazyFlie)
* [RobotArm](https://github.com/UofA-EEE-LAUS/3D-modelling/tree/master/RobotArm)
* [Rover](https://github.com/UofA-EEE-LAUS/3D-modelling/tree/master/Rover)

For more information on the API functions available in MATLAB, please see:\
http://www.coppeliarobotics.com/helpFiles/en/remoteApiFunctionsMatlab.htm

## Project domains
Each aspect of the project has its own wiki page, which the designated team member will keep updated.
These wiki pages contain instructions on setting up the simulations.
* [Rover](https://github.com/UofA-EEE-LAUS/3D-modelling/wiki/Rover)
* [CrazyFlie](https://github.com/UofA-EEE-LAUS/3D-modelling/wiki/CrazyFlie)
* [Robot Arm](https://github.com/UofA-EEE-LAUS/3D-modelling/wiki/RobotArm)

## Planning document
* [Project plan](https://github.com/UofA-EEE-LAUS/3D-modelling/wiki/Project-Plan)