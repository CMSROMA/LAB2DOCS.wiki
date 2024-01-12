# Table of Contents
- [Check List](#user-content-check-list)
- [Connect via X2GO](#user-content-connect-via-x2go)
- [How to (re)start autoprocess](#user-content-how-to-(re)start-autoprocess)
- [Slow Control DCS GUI](#user-content-slow-control-dcs-gui-cooling-+-temperature-monitor)
- [Chiller control](#user-content-chiller-control)
- [LED control](#user-content-led-control)
- [HV control](#user-content-hv-control)
- [LED run](#user-content-led-run)
- [REF run](#user-content-ref-run)
- [LY measurement run](#user-content-ly-measurement-run)
- [Runtag convention](#user-content-runtag-convention)
- [Open airtable link from outside pccmsdaq01](#user-content-open-airtable-link-from-outside-pccmsdaq01)

# Check List
0. **Check** if the parts you want to measure are listed on [Airtable - LYPlus Bench](https://airtable.com/app56TsLRbCTynIDs/tblg0jM3UjWrKIBDT/viwX1vox5J9QgPM64?blocks=hide). If not [SYNC PART LIST ON AIRTABLE](https://github.com/CMSROMA/LAB2DOCS/wiki/MTD-DB-INSTRUCTIONS#6-sync-part-list-on-airtable)   
1. **BEFORE opening the box**, check if the HV is OFF, otherwise turn it OFF
2. Always put an eye on the chiller conditions in the GUI (localhost:8888). COOLING OK and green
3. if a LED run:  
* is the LED fiber (black cable from top of the box) inserted in the PMT window?  
* is the PULSER ON (LED ON red button in the GUI)?  
* is the HV ON and set at the **nominal value (717 V)**?  
4. if a SOURCE run:  
* is the LED PULSER OFF (LED OFF yellow button in the GUI)?  
* is the HV ON and set at the **nominal value (717 V)**? 
* is the holder put in the correct position (ie NE corner when looking from the door and above the PMT)  
* am I using the correct hole in the holder for the size of the crystal? 
* is the source in the box? 
5. After the processing finished, **always validate the run on airtable if the run is good**


# Connect via X2GO

Open X2GO Client on one of the two PC at the desk

Make sure that session type is set to XFCE

Double click on 'New PMT' 

User: cmsdaq  
Password: \<lab password\>
you are now connected to the udoo

<!---
To connect to udoo via ssh simply do:
```
ssh -p2222 cmsdaq@pccmsdaq01.roma1.infn.it
```--->
N.B.: you have to be connected on INFN VPN if you want to connect from your PC

# How to (re)start Autoprocess
Autoprocess to be re-implemented
<!---
**To be done if automatic data processing does not start**
how to restart automatic process  
OPEN NEW TERMINAL
```
sudo systemctl stop autoprocess 
ps aux | grep process.py
```
kill all process if any, then:  
```
sudo systemctl start autoprocess 
```
to check the status do:
```
sudo systemctl status autoprocess 
```
--->

# Slow Control DCS GUI (Cooling + Temperature monitor)
**IMPORTANT: DO THE FOLLOWING STEPS ONLY IF THERE IS NO OPEN FIREFOX WITH A GUI ALREADY RUNNING. 2 GUIs CONFLICT!!**  
Open firefox on PMT bench udoo (10.0.0.104)  
Go to page localhost:8888  
**DO NOT UNPLUG/PLUG ARDUINOS OR OTHER USB CABLES UNLESS YOU KNOW WHAT YOU'RE DOING, OTHERWISE PORT NAMES WILL BE 
CHANGED!**  

Check temperature graph:  <a href="https://thingspeak.com/channels/1083264" target="_blank">ThingSpeak - LYPlusBench</a>  
**Remember:** Temperature should be XXX degree when external temperature is XX (and chiller is at XXX).  

If ThingSpeak page is frozen, restart DCS service (NB the DCS GUI will also restart) 
```
sudo systemctl restart dcs.service
```

#  Chiller Control  

Chiller lies on the left side of the box.  
The chiller temperature is set at 18.0 degrees. Pump flow config is set at 3  **IMPORTANT DO NOT CHANGE PARAMS UNLESS YOU KNOW WHAT YOU'RE DOING**  

The status of the chiller is reported in the [DCS GUI](#user-content-slow-control-dcs-gui-cooling-+-temperature-monitor). Normally the cooling should be COOLING OK and green  

**Turn OFF chiller:** simply press the COOLING button on the DCS GUI, which should become yellow (COOLING OFF), after few second.  
**Turn ON chiller:** to turn back ON simply press the button again, which after few seconds should become green (COOLING ON)

Check temperature graph:  <a href="https://thingspeak.com/channels/1083264" target="_blank">ThingSpeak - LYPlusBench</a>  
**Remember:** Temperature should be ~20.5-21.0 degree when external temperature is 24.5 (and chiller is at 18.0).   
Every 2 weeks please check the level of the water (please use only demineralised water to refill, which should be close to the chiller)  
  
The chiller should be kept ON unless there will be no measurements for more than 2 weeks. 



# LED Control

LED pulser is on the shelf above the box. 
LED must be turned ON/OFF by releasing/pressing the 40 dB attenuator button **NEVER TURN OFF THE PULSER**

Nominal parameters when on are:

 - ~10 kHz frequency
 - 22 ns pulse width
 - 1.38 V output
 
# HV Control
**nominal value (717 V)**


# LED run
# Insertion of crystal inside the box
# REF Run
# LY measurement Run
# Runtag convention
Inherited from LYBench, to be modified
* **BS / WS** = Black Support / White Support (support printed in Officina meccanica)
* **NW / WW** = No Wrapping / With Wrapping
* **NC / WC** = No Couplant / With Couplant
* **P1 / P2 / P3 / P4** = Position on PMT: Clockwise ordering starting from North-West corner
* **SL / ST** = Na22 Source Low (and lateral wrt to bar) / Source on Top of bar
* **H1 / H2 / H3** = Size of the hole, respectively for type 1, 2 and 3 crystals

# Open airtable link from outside pccmsdaq01
