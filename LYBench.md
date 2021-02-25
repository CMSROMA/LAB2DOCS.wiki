# LY Bench
# Table of Contents
- [Check List](#user-content-Check-List)
- [Instructions](#user-content-Instructions)
# Check List
1. **BEFORE opening the box**, check if the HV is OFF, otherwise turn it OFF

# Instructions
-----> Slow Control DCS GUI (Cooling + Temperature monitor) <-----  
Open firefox  
Go to page localhost:8888  
** IMPORTANT DO THIS ONLY IF THERE IS NO OPEN FIREFOX WITH A GUI ALREADY RUNNING. 2 GUIS CONFLICT!! **  
** DO NOT UNPLUG/PLUG ARDUINOS OR OTHER USB CABLES UNLESS YOU KNOW WHAT YOU'RE DOING, OTHERWISE PORT NAMES WILL BE 
CHANGED! **  
Currently:  
/dev/sensor_1 External temperature+humidity sensors  
/dev/sensor_0 Internal temperature+humidity sensors  
/dev/ttyUSB0 Lauda Chiller  
/dev/usbtmc0 LED Pulser  

To check temperature graph:  
https://thingspeak.com/channels/781520  

Remember: Temperature should be ~22.3 degree when external temperature is 26 (and chiller is at 18.5).  
