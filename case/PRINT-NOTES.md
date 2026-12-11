# Fireplace RF case: print and assembly notes

**Files:** `fireplace-case-base.stl` and `fireplace-case-lid.stl`. Both are already oriented for printing. Load them together in Bambu Studio.

The old snap-lid 3MF has been removed. Slice these STLs and save a new 3MF from Bambu Studio.

## Settings

- **Filament:** PETG (for example Bambu PETG HF) or ASA. Not PLA: the case sits near a gas fireplace, and heat-set inserts hold better in PETG/ASA.
- **Plate:** Textured PEI.
- **Process:** 0.20 mm Standard, 0.4 nozzle.
  - **4 wall loops**, so the insert columns are solid around the inserts.
  - 15-20% gyroid infill.
- **Supports:** none needed.
  - The USB-C opening and the 6 mm antenna hole bridge cleanly in PETG.
  - The countersinks are on the lid's bed side, so they print as a 45° cone.
- **Orientation:** keep it as loaded. The base prints floor-down. The lid prints top face down, with its locating lips up.

## Hardware

| Qty | Part | Use |
|---|---|---|
| 4 | M3 heat-set insert, M3 × 5.7 mm, 4.6 mm OD (CNC Kitchen / Voron style) | Corner columns of the base |
| 4 | M3 × 8 mm flat-head countersunk screw (ISO 10642 / DIN 7991) | Lid |
| 2 | #6 or M3.5 pan-head wood screw, plus anchors if needed | Wall, through the keyholes |

For a different insert, change `insert_hole_d` and `insert_depth` at the top of `fireplace-case.scad`. Use the hole size from the insert's spec sheet. For button-head screws, set `csk_d = 0`.

## Assembly

1. **Inserts first, before any electronics go in.**
   - Iron at about 245 °C for PETG, or 260 °C for ASA.
   - Press each insert straight down into its column until it sits flush with the top.
   - Let them cool before fitting the lid.
2. **Mark the wall.** The keyholes are 30 mm apart on the case's centreline, along its length. Put in the two screws, leaving each head about 3 mm proud of the wall.
3. **Hang the case before fitting the board.** The perfboard covers the keyholes, so you can't reach them once the board is in. Slide the case down onto the screw heads, connector end down, so the cable hangs straight.
4. **Fit the board.** Clip the perfboard into the four snap hooks. Push the SMA connector through the antenna hole, and fit its washer and nut on the outside.
5. **Screw on the antenna** outside the case, then fit the lid with the four M3 screws. Snug is enough: overtightening pulls inserts out of PETG.

## Fit details

| Feature | Size |
|---|---|
| Body (without columns) | 51.6 × 64 × 28 mm + 3 mm lid |
| Overall, including the corner columns | 65.6 × 78 × 31 mm |
| Insert pilot hole | 4.0 mm Ø × 6.5 mm deep, with a 0.6 mm lead-in |
| Lid screw holes | 3.4 mm through, countersunk 6.8 mm Ø |
| Antenna hole | 6.0 mm. If the SMA connector won't pass, drill it to 6.5 mm (SMA thread is 6.35 mm). |
| USB-C opening | 24.4 × 7.5 mm, exposing both ports |
| Lid location | Two lips that drop inside the long walls (0.25 mm clearance) |
| Perfboard | 17 × 20 holes, held by 4 snap hooks |

The insert columns sit outside the walls, so the inside is unchanged from the snap-lid version and the boards fit exactly as before.

Source model: `fireplace-case.scad` (OpenSCAD). Every dimension is a parameter at the top of the file. Render with `part = "base"`, `"lid"` or `"assembly"`.
