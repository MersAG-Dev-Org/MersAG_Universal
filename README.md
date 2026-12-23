# MersAG_Universal

## Version 1.0.14 only changes are to the CDI description fields, to improve when working out what events have been taught to other devices. See the PDF Documentation folder for more details.

## Do not use version 4 of the ESP32 board manager it will cause the sketch to fail under Can Bus

Use the Releases section on the righthand side of the repository to download the latest version of our sketch and documentation to your PC. Rather than the <code> CODE </code> button method.

Third party libraries required to be downloaded using the Arduino Library manager.
  - OpenLCB_Single_Thread by David Harris, Version 0.1.20
  - mcp23017 by Bertrand Lemasle tested with version 2.0.0
  - ESP32Servo by Kevin Harrigton tested with version 3.2.1
  - ServoEasing by Armin Joachimsmeyer tested with version 3.6.0
  - ACAN_ESP32 by Mohamed Irfanulla tested on version 3.0.3

OpenLCB/LCC model railway control software for the ESP32 DevKit 1. The software can support the following :-

 - 8 Native I/O (ESP32 General Purpose input / output pins)
 - 64 MCP23017 I/O If 4 MCPS are used (MCP23017 16 channel GPIO expander)
 - 16 servos on 1 PCA9685. (PCA9685 16 channel Pulse Width Modulation expander)

You can change the number of devices you use the maximum is 

 - 1 PCA and 4 MCPs as the sketch comes.
 - 2 PCA and 3 MCPs
 - The minimum is 1 PCA and 1 MCP
 
The the PDF documentation will be found in the PDF Documentation folder as it is released

Who We Our

The OpenLCB (Open source Layout Control Bus) Universal project started as a collaboration of three MERG (Model Electronic Railway Group) members David Harris (Lead software developer), David Ellis (Software proposer), and John Holmes (Group Leader and software developer). During the development the software was being showcased at the Merseyside area group (MersAG), a sub group of MERG. As people started to see the potential Pete Colley offered to take on a role of making the documentation beginner friendly. This needed the software to be locked down to assist with this task. To allow this the group decided to use the name MersAG_Universal.

The MersAG group meets two times a month, once in a face to face meeting, and once by Zoom. The group has a wide range of interests in railway modelling. 
 
