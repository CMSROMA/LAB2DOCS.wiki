# Table of Contents
- [Check List](#user-content-check-list)
- [Connect via X2GO](#user-content-connect-via-x2go)
- [How to (re)start autoprocess](#user-content-how-to-(re)start-autoprocess)
- [Slow Control DCS GUI](#user-content-slow-control-dcs-gui-(-cooling-+-temperature-monitor-))
- [Chiller control](#user-content-chiller-control)
- [LED control](#user-content-led-control)
- [HV control](#user-content-hv-control)
- [LED run](#user-content-led-run)
- [REF run](#user-content-ref-run)
- [LY measurement run](#user-content-ly-measurement-run)
- [Runtag convention](#user-content-runtag-convention)
- [Open airtable link from outside pccmsdaq01](#user-content-open-airtable-link-from-outside-pccmsdaq01)

# ✅ Check List
0. **Check** if the parts you want to measure are listed on [Airtable - LY Bench](https://airtable.com/appHg8tg1Vs4GWqod/tblSayNy43MCShjoE/viwWm1xLDR2wBaUnM?blocks=hide). If not [SYNC PART LIST ON AIRTABLE](https://github.com/CMSROMA/LAB2DOCS/wiki/MTD-DB-INSTRUCTIONS#6-sync-part-list-on-airtable)   
1. **BEFORE opening the box**, check if the HV is OFF, otherwise turn it OFF
2. Always put an eye on the chiller conditions in the GUI (localhost:8888). COOLING OK and green
3. if a LED run:  
* is the LED fiber (black cable from top of the box) inserted in the PMT window?  
* is the PULSER ON (LED ON red button in the GUI)?  
* is the HV ON and set at the nominal value?  
4. if a SOURCE run:  
* is the LED PULSER OFF (LED OFF yellow button in the GUI)?  
* is the HV ON and set at the nominal value? 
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

# LED Control

# HV Control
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
