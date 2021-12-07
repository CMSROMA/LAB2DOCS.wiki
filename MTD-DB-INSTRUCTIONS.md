# Table of Contents
- [Setting Proxy](#user-content-how-setup-proxy)
- [How to register LYSO Arrays](#user-content-register-lyso-arrays)
- [How to load data in DB](#user-content-load-data-in-db)
- [How to get log files](#user-content-how-to-get-log-files)


# BEFORE TO START

> Code repository: git clone https://github.com/CMSROMA/MTDDB.git

> Only part registration has been developed: in particular for crystal matrices

> DB content can be browsed using the DCA https://cmsdcadev.cern.ch/ 

> If you are outside the CERN network you need to setup a proxy as described, e.g., here: 
https://security.web.cern.ch/recommendations/en/ssh_browsing.shtml

> DCA Twiki Page: https://twiki.cern.ch/twiki/bin/view/Sandbox/DcaForDetectors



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

# REGISTER LYSO ARRAYS

3 different ways to register LYSO arrays:

*  Register a single matrix
<pre><code> python3 registerMatrixBatch.py --barcode 606 --batch TestBatch --producer 9 --type 2 --output Array606_v1.xml </code></pre>
*  Register several matrices belonging to the same batch (we provide a .csv file)
<pre><code> python3 registerMatrixBatch.py --file test.csv --batch TestBatch --output test.xml --user your-cern-username </code></pre>
*  Register a number of matrices from the same producer and of the same type, with successive barcodes
<pre><code> python3 registerMatrixBatch.py --barcode 6700 --n 10 --batch 'Batch with blanks' --output test-seq.xml --type 1 --producer 11 </code></pre>

# LOAD DATA IN DB

**Data are automatically uploaded at CERN adding the option **--write****
* user must be authorised by Giovanni Organtini
* if local username is different from CERN username you need to add the option **--user** followed by your CERN username
* Before using **--write** open an ssh tunnel

`ssh -L 50022:dbloader-mtd.cern.ch:22 <CERN username>@lxplus.cern.ch`

* DB loader often is down so Giovanni has a DB loader simulator on a VM

`ssh -L 50022:oms-mtd.cern.ch:22 <your-cern-username>@lxplus.cern.ch`

**Alternative, still using tunnel: manually copy XML file onto the db-loader machine**
```
scp -P 50022 -oNoHostAuthenticationForLocalhost=yes registerMatrixBatch.xml <your-cern-username>@localhost:/home/dbspool/spool/mtd/int2r/<new-name>.xml (DBLOADER)
```
```
scp -P 50022 -oNoHostAuthenticationForLocalhost=yes registerMatrixBatch.xml <your-cern-username>@localhost:/home/dev/dbloader/xml/<new-name>.xml` (OMS VM)
```
The file is then automatically loaded into the DB

# HOW TO GET LOG FILES

* Logs of the operations can be found here:

`ssh -p 50022 <your-cern-username>@localhost ls /home/dbspool/logs/mtd/int2r` (DBLOADER)

`ssh -p 50022 <your-cern-username>@localhost ls /home/dev/dbloader/logs` (OMS VM)

* We can retrieve them or just look at their content:

`ssh -p 50022 <your-cern-username>@localhost cat /home/dbspool/logs/mtd/int2r/<new-name>.xml` (DBLOADER)

`ssh -p 50022 <your-cern-username>@localhost cat /home/dev/dbloader/logs/mtd/<new-name>.xml` (OMS VM)
