#Calibration

***

### Before starting to tweak Slic3r Settings, make sure your printer is properly set up.
Prusa has some neat [Calculators](http://www.prusaprinters.org/calculator/) for setting up a printer  

Make sure that the following steps are fulfilled *before* trying to tweak Slic3r Settings
- everything is _properly_ aligned.
- everything is wired up correctly
- steps/mm are set up correctly (a good source: [Triffid hunters calibration guide](http://reprap.org/wiki/Triffid_Hunter%27s_Calibration_Guide))

***
### Set up Slic3r initially
At first startup a Setup Wizard will occur and guide you threw the basic settings.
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