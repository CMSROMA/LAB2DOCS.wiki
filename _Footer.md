## DB managed centrally

> Code repository: git clone https://github.com/CMSROMA/MTDDB.git

> Only part registration has been developed: in particular for crystal matrices

> DB content can be browsed using the DCA https://cmsdcadev.cern.ch/ 

> If you are outside the CERN network you need to setup a proxy as described, e.g., here: 
https://security.web.cern.ch/recommendations/en/ssh_browsing.shtml


# HOW SETUP PROXY

1.`ssh -D 8080 lxtunnel.cern.ch -N -l <youruser>`

2. `macOS setting`

* Open the Network Preferences ("System Preferences" -> "Network")
* Select your Interface which you are using and click on "Advanced..."
* Go to Proxy 
* Select "SOCKS Proxy" 
* Enter localhost and 8080 in 
* Click "OK" 

3. `Configuring Firefox`

Set the proxy in the preferences: 
1. Go to about:preferences 
2. Search for "Proxy" 
3. Click on "Settings..." 

     - Select "Manual proxy configuration" 
     - Insert localhost for "SOCKS Host" and 8080 for "Port" 
     - Select "SOCKS v5" 
     - Select "Proxy DNS when using SOCKS v5" 
     - Click "OK" 
     - or install an extension for proxy management and set a new socks5 proxy with localhost as host and 8080 as port.       
       Alternatively you might consider possible extensions like "FoxyProxy Standard" 