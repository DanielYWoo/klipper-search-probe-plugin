# klipper-search-probe-plugin

Attach a ZeroClick / Klicky / KlickyNG magnetic probe on a bed slinger (e.g., Ender 3) using X/Z motion: the toolhead lowers over a frame-mounted dock until the probe clicks on, slides out in `+X`, and immediately homes Z to replace the temporary fake Z.

![demo](demo.webp)

Below is an example of ZeroClick probe. Klicky setup would be very similar.
![example](example.jpg)

## Install

1. Copy the plugin into Klipper:
   ```bash
   cp attach_search.py ~/klipper/klippy/extras/
   ```

2. Add this to `printer.cfg` (requires `[probe]`):
   ```ini
   [force_move]
   enable_force_move: True

   [attach_search]
   dock_x: 0.0           # Required: X aligned directly over dock magnets
   dock_y: 10.0          # Required: Safe Y (bed corner, not center)
   search_dist: 150.0    # Max downward search distance on Z (mm)
   search_step: 1.0      # Z step size per probe check (mm)
   search_speed: 5.0     # Downward speed for search and settle (mm/s)
   slide_dist: 50.0      # +X slide-out distance after attach (mm)
   attached_state: 0     # Probe state when attached (0=open, 1=TRIGGERED)
   settle_dist: 0.5      # Extra Z drop after contact to seat magnets (mm)
   settle_dwell: 1.0     # Pause before slide-out (seconds)

   [gcode_macro ATTACH_PROBE]
   description: Grab probe and immediately home Z
   gcode:
       {% if "xy" not in printer.toolhead.homed_axes %}
           G28 X Y
       {% else %}
           FORCE_MOVE STEPPER=stepper_z DISTANCE=25 VELOCITY=5
       {% endif %}
       ATTACH_PROBE_SEARCH
       G90
       G1 X138 Y95 F6000   # Nozzle XY that puts probe at bed center
       G28.1 Z             # Overwrite fake Z (raw G28 avoids macro loops)
       G1 Z30 F900         # Safe Z lift
       M117 Probe Attached
   ```

3. Restart Klipper:
   ```bash
   sudo service klipper restart
   ```

## Calibrate

> Keep your hand on the power switch during testing—cut power if the toolhead misses the dock or keeps lowering.

1. **`attached_state`** — Attach the probe manually and run `QUERY_PROBE`: set `0` for `open` or `1` for `TRIGGERED`.
2. **`dock_x`, `dock_y`** — Run `G28 X Y`, then jog X/Y in the UI until the probe lines up to slide into the dock. Force-move Z down to dock height, then jog `X-` until the probe snaps into the dock. Record those coordinates as `dock_x` and `dock_y`.
3. **`search_dist`, `slide_dist`** — Set `search_dist` to a safe maximum so a broken wire won't keep lowering the toolhead into the dock. Set `slide_dist` to the `+X` distance needed to slide the probe completely out of the dock.
4. **Test & tune** — Keep your hand on the power switch. Start with `search_speed: 2.0`, `search_step: 0.5`, and `settle_dist: 0.0`, then run `ATTACH_PROBE_SEARCH` and adjust `dock_x` if misaligned. Raise `settle_dist` (e.g., `0.5`) if the probe drops during slide-out, and tune `search_speed` / `settle_dwell` once reliable.
5. **Macro coords** — Set `G1 X138 Y95` to your `bed_center - probe_offset`, and adjust `G1 Z30` and `FORCE_MOVE DISTANCE=25` for clearance.
