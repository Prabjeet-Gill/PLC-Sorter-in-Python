# Iteration 4: Sorting Full-size Car Panels by Paint Finish (Gloss vs Matte)

The blocks are replaced by **full-size car body panels** inspired by Cupra
cars: hoods, front doors, tailgates, rear bumpers and front fenders. They come
in copper, midnight black, petrol blue and grey paint, and every colour comes in
**both a gloss and a matte finish**. The scanner robot works out which finish
each panel has. The gripper robot then lifts it with suction cups and puts it
on the **SHINY line** or the **MATTE line**.

![The car-panel cell](images/cupra_overview.png)

## Run it

```powershell
python main.py --3d                         # this cell is the default for --3d
python main.py --3d --speed 3               # three times as fast
python main.py --3d --headless --seconds 240
```

## The panels

![The five panel types](images/cupra_panels.png)

| Panel | Size (m) | Features |
|---|---|---|
| hood | 1.45 × 1.25 | crowned, with a centre crease |
| front door | 1.10 × 0.88 | window opening, belt-line crease |
| tailgate | 1.15 × 0.95 | rear window opening, plate recess |
| rear bumper | 1.80 × 0.55 | wrap-around ends, diffuser cut-out |
| front fender | 1.00 × 0.70 | wheel-arch cut-out |

The panels are simplified stand-ins with the right size and character, not
real Cupra CAD. Each one is a curved surface `z = f(u, v)` with a cut-out mask
(`car_parts.py`), exported as an OBJ mesh for display. Scanner rays are
intersected with the exact surface.

## A bigger cell

Panels this size need a bigger setup:

- Both Inovo arms are **scaled up 3×**, to about a 3 m reach.
- The main conveyor is 1.6 m wide. The two output lines run away from it on
  either side of the gripper robot.
- Panels the scanner can't identify carry on to a **REJECT cart**.

| Scanner robot sweeping a tailgate | Gripper robot picking it | Placing it on the SHINY line |
|---|---|---|
| ![Scan](images/cupra_scan.png) | ![Pick](images/cupra_pick.png) | ![Place](images/cupra_place.png) |

- **Scanner robot:** a Polyga Compact L6 (680 mm standoff, two cameras) that
  takes 8 views of the panel in a snake path.
- **Gripper robot:** a 6-cup vacuum frame (0.8 × 0.4 m). The cups are
  spring-loaded, so they take up 150 mm of height difference on curved panels.

## How shiny vs matte is detected

The scanner is modelled physically rather than with a lookup. Every projector
ray is traced to the panel's real curved surface, and each of the two cameras
sees an intensity from a Blinn-Phong model:

```
I = kd·(n·l) + ks·(n·h)^shininess + noise
```

A return is only usable between 0.15 and 0.95 (too dark below that, saturated
above it).

- **Matte** paint scatters light in every direction, so almost every ray comes
  back usable. That gives a **dense** point cloud (97–100% coverage).
- **Gloss** paint mirrors the projected pattern away from the cameras. Most of
  the panel comes back too dark, with a few saturated hot spots, so the cloud is
  **sparse and patchy** (10–35% coverage).

![Point cloud of the same door in gloss and matte](images/cupra_pointcloud.png)

The vision system finds the panel's outline from where the belt was *not*
seen. The belt shows through window openings, so those stay out of the
outline. It then measures coverage = usable points ÷ panel area and calls the
finish at **60%**. Colour is never used, since every colour comes in both
finishes.

**Part type and grasp:** the outline is matched against each panel model,
searching over position, ±3° skew and a 180° flip, to identify the part and
its pose. Each model has a taught vacuum grasp that keeps the cups on paint
and off any opening or wheel arch. That grasp is moved to where the panel
actually lies and sent to the gripper robot.

## Sequence

1. **S0 IDLE:** the main belt runs until a panel has sat at the pick
   photo-eye for 0.5 s and both robots are home.
2. **S1 SCAN:** the scanner robot sweeps its 8 views and parks. The PLC
   `MOV`s the grasp point (`SCAN_X/Y/Z_MM` → `GRP_X/Y/Z_MM`), then **waits
   until the destination line's drop zone is clear** (`PE_SHINY_ZONE` /
   `PE_MATTE_ZONE`).
3. **S2 PICK:** `GRP_CMD_PICK`, with `GRP_TO_SHINY` on for gloss. It is
   interlocked with `SCN_READY`. At least 4 of the 6 cups must seal, or the
   robot faults. The robot lifts the panel, turns it 90° so it runs
   lengthwise along the output line, and places it. As soon as the panel is
   lifted clear (`GRP_CLEAR`), the main belt brings the next panel up.
4. **S3 PASS:** a panel the scanner can't recognise goes on to the REJECT cart.

## I/O

| Robot | PLC → robot | Robot → PLC |
|---|---|---|
| Scanner | `SCN_CMD_SCAN` | `SCN_READY`, `SCN_DONE`, `SCN_FAULT`, `SCAN_VALID`, `SCAN_SHINY`, `SCAN_MATTE`, `SCAN_COVERAGE_PCT`, `SCAN_PART_ID`, `SCAN_X_MM`, `SCAN_Y_MM`, `SCAN_Z_MM` |
| Gripper | `GRP_CMD_PICK`, `GRP_TO_SHINY`, `GRP_X_MM`, `GRP_Y_MM`, `GRP_Z_MM` | `GRP_READY`, `GRP_DONE`, `GRP_FAULT`, `GRP_CLEAR`, `VACUUM_OK` |

- **Other inputs:** `PE_ENTRY`, `PE_PICK`, `PE_SHINY_ZONE`, `PE_MATTE_ZONE`.
- **Other outputs:** `CONV_MOTOR`, `OUT_SHINY_MOTOR`, `OUT_MATTE_MOTOR`.
- **Counters:** `C_IN`, `C_SHINY`, `C_MATTE`, `C_REJECT`.
- **Watchdog:** 40 s.

## Results

- All 40 combinations (5 panels × 8 paints) were judged correctly: right
  finish, right panel type, and a grasp that sealed.
- 240 s runs over 3 seeds: 0 missorted, 0 faults, 0 arm crashes, about one
  panel every 22 s.

`CupraPanelCell` in `test_sim.py` runs every panel type in gloss and matte
through the scanner and the vacuum gripper, plus a full 200 s run of the cell.

## Files

`car_parts.py`, `plant_cupra.py`, `program_cupra.py`, `inovo_urdf.py`
(the `scanner_l6` and `vacuum` tools, and the `scale` option)
