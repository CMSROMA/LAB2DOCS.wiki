# Table of Contents
- [BEFORE TO START](#user-content-before-starting-the-machine)
- [LYSO ARRAY Measurements](#user-content-array-measurements)
- [LYSO SINGLE BAR Measurements](#user-content-bar-measurements)

# BEFORE TO START

##  **MANDATORY STEP**: **to be done everytime before to measure any LYSO Part**

> # BEFORE STARTING THE MACHINE

 1. Check if the compressor is **ON** (otherwise turn it **ON**: compressor room next to the workshop)

 2. Check if the compressor switch in the electical cabinet is on **ON** (otherwise turn it **ON**)

![gal1](https://user-images.githubusercontent.com/5815049/200286856-4c6b46d4-b359-48ab-bf91-e4bb5d79dd51.png)

 3. Start supply from the compressor to the machine (black valve on the wall behind the machine)

![gal2](https://user-images.githubusercontent.com/5815049/200287482-1f4b6905-f2a0-476f-8667-8600e0473794.png)

> #  :unlock: MACHINE START

1.  Start the machine from the switch on the cabinet on the machine left 
  * **IMPORTANT: ONLY AFTER STARTING COMPRESSOR SUPPLY!!!**

![gal3](https://user-images.githubusercontent.com/5815049/200288666-c476cae1-3490-44d2-9399-e8ae84853619.png)

2.  When the red light on the probe hand is on and the light on the galaxy remote look like the picture below, press and hold the round silver button in the bottom (red square) until it flashes with a green light

![photo_2024-02-06_17-18-35](https://github.com/CMSROMA/LAB2DOCS/assets/26872218/453378f4-5740-4ff0-aa43-1b8e037a23a3| height = 100px )

3️⃣  If the machine doesn’t start, check the safety buttons are unlocked. 
  * There are two of them: one on the cabinet on the left, one on the controller

4️⃣  **NOW YOU ARE READY TO MEASURE**

# LYSO ARRAY MEASUREMENTS

# How to place the grid for LYSO Arrays
1️⃣  Place the grid and the probe on the right position

![image](https://user-images.githubusercontent.com/99965083/236236265-0b05a167-1818-41a4-a731-9cec807d57c4.png)

2️⃣  Mount the arrays on the grid (barcode on the right bottom of the upper surface)

![image](https://user-images.githubusercontent.com/99965083/236236529-92fdaee2-993a-46c9-be4d-300bf331f873.png)


# MEASUREMENT ROUTINE SELECTION

1. Start **PC-DMIS 2019**
2. In **“Seleziona file tastatore”** window, leave **“ROBERTA”** and press **OK**
3. Press ok in the window **“Avviare macchina se necessario”**
4. Close the **“PCDLRN”** window
5. File → Apri → Find the routine (File name: LYSO_array_PREIRR.PRG/LYSO_array_POSTIRR.PRG/LYSO_array_TEST.PRG Directory:C:\Users\Public\Documents\Hexagon\PC-DMIS\2019 R2)
6. Check both “Apri on-line” (/”Macchina1”) and “Includi CAD”
7. Check speed on the controller is at maximum

# DATA ACQUISITION 

1️⃣  Select everything (“Seleziona tutto” or Maiusc+F3)

2️⃣  Select **“NO”** on the window **“OK a contrassegnare gli elem. Dell’allineam. manuale?”** if the grid is positioned in the right position.
  * If the grid is in another position, select **“YES”** and follow the instructions for the manual movements after the Run

3️⃣  Select **“Esegui”** or **Ctrl+Q**

4️⃣  Select **"OK"** in the window **"Avviare movimento del polso"**

5️⃣  The calibration starts and then the probing is automatic

6️⃣  Before the actual probing, there will be 12 windows to be filled: one window to be filled with the array code (**LAST 6 DIGITS**) and the other one with its type, this couple of windows for each array

![gal4](https://user-images.githubusercontent.com/5815049/200290169-1e36da7b-e8fa-43e3-a9e8-78b524daeb4a.png)

The order is (as shown in the picture):

* array1=array in the position (row,column)=(3,2)  
* array2=array in the position (3,1) 
* array3=array in the position (2,2) 
* array4=array in the position (2,1)
* array5=array in the position (1,2) 
* array6=array in the position (1,1) 

![gal5](https://user-images.githubusercontent.com/5815049/200290624-ab85a084-b2fa-4a9e-9df5-6913a335867e.png)

# COPY RAW DATA IN WORKSTATION HPZ4
Raw data are saved as **"barcode_day-time.TXT"** format in the directory **C:\Users\Angelo\Desktop\Roberta\MisureDimensionali_LYSO\Array**

* Open Windows command prompt 
* Go to the directory Array

```
cd C:\Users\User1\Desktop\Roberta\MisureDimensionali_LYSO\Array
```
* Copy raw data in the workstation hpz4: directory ArrayData_tmp
```
pscp -P 3333 *.TXT cmsdaq@pccmsdaq01.roma1.infn.it://data/cmsdaq/DimensionBench/Arrays/ArrayData_tmp
```
* Copy raw data from dir Array to dir Processati
```
copy *.TXT C:\Users\User1\Desktop\Roberta\MisureDimensionali_LYSO\Processati
```
* Delete raw data from dir Array 
```
del *.TXT
```
# :lock: AFTER THE MEASUREMENT

1️⃣  Bring the probe manually to a safe position

2️⃣  Turn the machine **OFF**

3️⃣  Turn the compressor supply **OFF** from the valve (ONLY AFTER TURNING OFF THE MACHINE)

# LYSO BAR MEASUREMENTS 

# ‼️  How to place the grid for LYSO Bars ‼️ 
1️⃣  Place the grid and the probe on the right position

![image](https://user-images.githubusercontent.com/99965083/236218342-a3287b1d-a9a7-4cb2-ae68-34122fc6f9ca.png)

2️⃣  Mount the bars on the grid (possibly with 3.12 mm dimension on the vertical direction)

![image](https://user-images.githubusercontent.com/99965083/236220246-c4971377-4e1c-4e54-bdce-21fd000e4012.png)

3️⃣  Block the bars

![image](https://user-images.githubusercontent.com/99965083/236220310-c11c9ee6-175e-4894-a72a-6e79c081de88.png)

# MEASUREMENT ROUTINE SELECTION

1. Start **PC-DMIS 2019**
2. In **“Seleziona file tastatore”** window, leave **“ROBERTA”** and press **OK**
3. Press ok in the window **“Avviare macchina se necessario”**
4. Close the **“PCDLRN”** window
5. File → Apri → Find the routine (File name: LYSO_bar.PRG Directory:C:\Users\Public\Documents\Hexagon\PC-DMIS\2019 R2)
6. Check both “Apri on-line” (/”Macchina1”) and “Includi CAD” 
7. Check the speed on the controller is at maximum

# DATA ACQUISITION 

1️⃣  Select everything (“Seleziona tutto” or Maiusc+F3)

2️⃣  Select “No” on the window “OK a contrassegnare gli elem. Dell’allineam. manuale?” if the grid is positioned in the right position.
  * If the grid is in another position, select “Yes” and follow the instructions for the manual movements after the Run (TO BE AVOIDED)

3️⃣ Select **“Esegui”** or **Ctrl+Q**

4️⃣  Select **"OK"** in the window **"Avviare movimento del polso"**

5️⃣  The calibration starts and then the probing is automatic

6️⃣  Before the probing, there will be 7 windows to be filled: for each bar, from the one on the top to the one on the bottom, insert the corresponding barcode **(LAST 6 DIGITS)**

![image](https://user-images.githubusercontent.com/99965083/236223271-67fea03c-502b-43ea-9d93-794661013178.png)

The order is as shown in the picture:

![image](https://user-images.githubusercontent.com/99965083/236222180-bbbc2f9a-3c98-4cf0-9d73-b0a1ede1605e.png)


# COPY RAW DATA IN WORKSTATION HPZ4
Raw data are saved as **"barcode_day-time.TXT"** format in the directory **C:\Users\Angelo\Desktop\Roberta\MisureDimensionali_LYSO\Bar**

* Open Windows command prompt 
* Go to the directory Bar

```
cd C:\Users\User1\Desktop\Roberta\MisureDimensionali_LYSO\Bar
```
* Copy raw data in the workstation hpz4: directory BarData_tmp
```
pscp -P 3333 *.TXT cmsdaq@pccmsdaq01.roma1.infn.it://data/cmsdaq/DimensionBench/Bars/BarData_tmp
```
* Copy raw data from dir Bar to dir Processati
```
copy *.TXT C:\Users\User1\Desktop\Roberta\MisureDimensionali_LYSO\Processati
```
* Delete raw data from dir Bar 
```
del *.TXT
```

# CHECK MEASUREMENTS

To assess the valitidy of a measurement, check the plots saved in HPZ4:
 1. setup your VPN connection to INFN
 2. login to HPZ4 workstation and go to dir:

```
ssh -p 3333 cmsdaq@pccmsdaq01.roma1.infn.it
cd /data/cmsdaq/DimensionBench/Arrays/ArrayData_plot/
display <LastRunName>_PREIRR_LN-LS_MaxVar_13_measured_points.png &
```

for an example of a good/bad measurement, see slide 12 of: https://docs.google.com/presentation/d/1EAjLbP8ehkK3I6q3ZCtSLoR5e55Iz9fhiNo7OHYLnww/edit#slide=id.g27de59715d0_0_49

# 🔒  AFTER THE MEASUREMENT

1️⃣  Bring the probe manually to a safe position

2️⃣  Turn the machine **OFF**

3️⃣  Turn the compressor supply **OFF** from the valve (ONLY AFTER TURNING OFF THE MACHINE)




