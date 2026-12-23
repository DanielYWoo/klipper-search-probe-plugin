# klipper-search-probe-plugin

A plugin for bed slinger (Ender3) to use zeroclick/klicky.

Zeroclick and Klicky/KlickyNG requires the probe dock mounted on the frame, so the toolhead can attach/detach by X/Y directions. But a bed slinger can only move on X/Z direction. So this plugin allows the toolhead to lower the toolhead to attach the probe, run z home and bed meshing, then raise the toolhead to detach the probe.

![demo](demo.webp)
![example](example.jpg)

# Usage

Put it under `~/klipper/klippy/extra`, and update your printer.cfg like this
```
[gcode_macro ATTACH_PROBE]
description: Grab probe and IMMEDIATELY home Z to reset status
gcode:
    # 1. Homing/Clearance
    {% if "xy" not in printer.toolhead.homed_axes %}
        G28 X Y
    {% else %}
        FORCE_MOVE STEPPER=stepper_z DISTANCE=25 VELOCITY=5
    {% endif %}
    # 2. Run the Plugin
    ATTACH_PROBE_SEARCH
    # 3. THE RESET: Move to bed center and Home Z
    # This "overwrites" the fake Z with real data
    # Nozzle X138 Y95 = Probe at bed center
    G90
    G1 X138 Y95 F6000
    G28.1 Z             # Use the raw G28 to avoid macro loops
    G1 Z30 F900         # Safe lift
    M117 Probe Attached
```

Warning: To calibrate the plugin, you always keep your thumb on the power switch and shut it down immediately if the toolhead is moving down. And you need to measure the dock position on your printer, then replace and adjust the X138 Y95, and the Z30 in the script above. 

Then restart klipper
```
sudo service klipper restart
```
