Sample part and Postprocessing script to calibrate Linear/Pressure Advance.

This idea was taken from Klipper's [Pressure Advance Tuning Guide](https://www.klipper3d.org/Pressure_Advance.html).  Nero3dp's [video guide](https://youtu.be/LtG--ev3-4s) is a good place to start to see the overall idea of the goal of this test.

The goal of this test tower is to examine a much broader range of values than Marlin's generator, and to negate the effects of layers close to the bed (elephant's foot, spreading).

### Differences between firmware

Marlin, RepRapFirmware, and Klipper all use different GCodes (and names) to refer to a similar algorithm.  You need to select which version your printer runs in the dropdown.  As of now, the RRF only supports the first extruder (`D0` command)!

[Marlin Linear Advance](https://marlinfw.org/docs/features/lin_advance.html)

[RepRapFirmware Pressure Advance](https://duet3d.dozuki.com/Wiki/Pressure_advance)

### Proceedure

STL and SCAD file taken from [Klipper docs](https://github.com/KevinOConnor/klipper/tree/master/docs/prints).  It has merely been brought in here for ease of use.

**TODO** Fix links to point to master branch on upstream repo!
[Pressure Advance Tower on Repo](https://github.com/dotdash32/Calibration-Shapes/blob/LinearAdvance/models/PressureAdvTower.stl)

![Pressure Advance Tower](https://github.com/dotdash32/Calibration-Shapes/blob/LinearAdvance/images/PressureAdvanceTower.png)
![Pressure Advance Tower Cura](https://github.com/dotdash32/Calibration-Shapes/blob/LinearAdvance/images/PressureAdvanceTowerCura.png)

## Printing Conditions

**From Klipper:** 

Use a high speed (eg, 100mm/s), zero infill, and a coarse layer height (the layer height should be around 75% of the nozzle diameter). Make sure any “dynamic acceleration control” is disabled in the slicer.

What's worked (personally)

     - Nozzle Size : 0.4
     - Layer Height : 0.2
     - Initial Layer Height : 0.2
     - Line Width : 0.4
     - Wall Line Count : 2
     - Top Thickness : 0.8 mm
     - Bottom Thickness : 0.8 mm
     - Infill Density : 0%

**Printing Time = 1h 30m**

