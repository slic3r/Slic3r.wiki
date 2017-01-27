#Calibration

***

### Before starting to tweak Slic3r Settings, make sure your printer is properly set up.
Prusa has some neat [Calculators](http://www.prusaprinters.org/calculator/) for setting up a printer  

Make sure that the following steps are fulfilled *before* trying to tweak Slic3r Settings
- everything is _properly_ aligned.
- everything is wired up correctly
- steps/mm are set up correctly (a good source: [Triffid hunters calibration guide](http://reprap.org/wiki/Triffid_Hunter%27s_Calibration_Guide))
- If possible get an Infrared thermometer and measure hot accurately your hotend will heat up. It should not have much difference
- Same Counts for The Heated Bed (If available) 
- Make sure the bed is leveled good and the nozzle height set up correctly (very important!) a good tutorial can be found [here](https://youtu.be/_BuuGswqWWE?list=PLTCCNNvHC8PDR_jQy609toqq8EAfhiOOL)
- You have installed a Host Software and sucessfully connected your Printer
- You have the appropriate Tools

#### Tools:
- Calipher (good manual Caliphers are to be preferred over digital ones)
- Sensor gauge (or credit/business card)

***
### Set up Slic3r initially
At first startup a Setup Wizard will occur and guide you through the basic settings. The most steps will be self explanatory but we will include them for completeness  
1. Choose your G-code Flavour. This should match your Firmware. If you have a Smoothieboard for Ecample, choose "Smoothieware"  
2. Set up your Bed Size (in mm)  
3. Choose Your Nozzle Diameter - Do not measure around. Just put in the value you bought it with  
4. Type in your Filament Diameter (1.75 or 3mm) again - do not measure around. We will tweak this value later (Finetuning)  
5. Choose the temperature for the Filament you are using 190°(PLA) or 220°(ABS) - we will tweak this later  
6. If you have a bed, set the bed Temperature to 60°(PLA) or 110(ABS)  

Your Printer is now very roughly set up and you should be able to print

***
### Finetuning
#### Requirements
- You are able to print with your rough setup
- Switch to expert mode
- Download the Calibration Files:  
[Heattower](http://www.thingiverse.com/download:3237501)  
[General Purpose 20mm Cube](http://www.thingiverse.com/download:17274)  

- Do this Finetuning for eevery Manufacturer/Filament you want to use for best results
 

#### Filamentsettings

##### Filament Diameter
- Get Your Caliphers and measure the thickness of your Filament
- move roughly ~20 centimeters further and measure again
- repeat this set 4 Times so you have 5 Values and 1m of measured Filament. The values could for example be: (1.72mm; 1.74mm; 1.73mm; 1.71mm; 1.77mm)
- Take the average by adding the values together and dividing them by 5:
```
1.72
1.74
1.73
1.71
1.77 +
=========
8.67/5 = 1.734
```
- Take the result (in this Example 1.734) and put it into your Filament Settings.

##### First Layer Height

A good tutorial for the first layer Height can be found in the Slic3r manual [here](http://manual.slic3r.org/first-print/first-layer)

##### Temperature

 This part is a Work in progress! no guarantee!

For temperature settings you should first get the recommended temperature range from your supplyer.  
In this example we use PLA with a recommended Temperature range of 180-200°  

- Get the stl File
- Put it in Slic3r
- Go to Print Settings. Choose the following Settings:
``` cfg
General:
- Layer height: 0.2 mm
- Perimeters: 1
- Solid Layers Top: 0, Bottom: 3

Infill:
- Fill density: 0%

Speed:
- Perimeters: 40 mm/s 
``` 
Start Printing the object. whenever you see a indentation (every 5 mm) lower your temperature by 5 degrees.
Stop the print when your nozzle starts to print out enough Filament (as in the Example shown) or The print quality decreases again
Here are two exaples:
![white heat tower](http://thingiverse-production-new.s3.amazonaws.com/renders/96/e3/5c/55/3d/491730c03f3cd431ee343f3425c278dc_display_large.jpg)
![brown heat tower](http://thingiverse-production-new.s3.amazonaws.com/renders/66/5b/99/36/76/cbd49ff4089968bef2847d5542caef73_display_large.jpg)

Try to separate the layers by breaking them off. The area with the best layer adhesion AND best Visuals is your perfect temperature for this particular speed and material. Usually the higher the Temparature the better the adhesion so you can also just take the highest, good looking Temperature.

If you dont reach your perfect temperature with one heatcube you can print another one starting with the last temperature

You may also print another heattower, start by 5 degrees over your "perfect" temperature and decrease it by 1° steps. then choose a temperatue 2-3 degrees under the "too hot" temperature

In the examples you can also see why its important to do this with every material/Manufacturer: The filaments tend to have different ideal Temperatures.

##### Extrusion Multiplier
Print out the general purpose 20mm Cube with the following Settings:
``` cfg
- vase mode (single outline, no infill, no top or bottom layers)
- extrusion multiplier: 1
- extrusion width = nozzle width
```
- Measure the walls thickness with a caliper in several 8 places and get an average.
- Change your extrusion multiplier:  new multiplier = old multiplier x (extrusion width / average measurement)
- Repeat until you are happy

***
A way to calibrate is to print an object as a single wall.

1. Measure your filament and enter it (measure across multiple places using -digital- manual calipers and enter the average to 2 sig figs (2.8 or 1.7 respectfully)

1. Enter your nozzle diameter (no need to measure, just enter the number you bought it as. Nozzle diameter only affects bridging.

1. Set Filament Settings->Extrusion Multiplier = 1.

1. Print the [20mm-box.stl](http://www.thingiverse.com/download:17274) file.
    * Set Print Settings->Infill->Infill % to 0.
    * Set Print Settings->Layers and Perimeters->Number of Perimeters = 1
    * Uncheck Print Settings->Layers and Perimeters->Detect Thin Walls
    * Set number of top and bottom solid layers = 0

1. Using Calipers measure the wall thickness of all 4 sides of the thin wall cube.  Throw out the largest value, and average the other 3. (Be sure you measure from the top of the box, not the bottom, the bottom might be flared out because of the 1st layer not being perfectly level.  Also if you have big variations it is a good idea to measure the side that is extruded last as the extrusion will have mostly stabilised by then (after the Z-move).  Try to measure the smallest number of layers possible from top as the slightest vertical misalignment of your layers will increase the measured value.  Ideally a single layer would be best but very difficult with regular calipers. (Make sure the measuring device is not biting into the filament during measurement.)

1. Now you have the theoretical Slic3r width and the measured width. Divide the Theoretical Value by the Measured value.  If You had previously 1 in extrusion multiplier then just enter this value.  If You had some other value there before then multiply this value with the just obtained value and enter the Result into Extrusion multiplier.

1. Re-slice and Re-Print the file with the new value.  Remeasure.  It should be spot on.   If not You can iterate (repeat the process with the enetered value).

Note:  You can interrupt and measure the print as soon as you feel the extrusion has stabilised (is printing consistently).

**Do not forget to save Your calibration settings.**