# Iteration 3: Two Inovo Robot Arms, a 3D Scanner and a Gripper

The rotary gripper is replaced by two **Inovo 990 mm** collaborative arms,
loaded from the Inovo URDF and meshes (from the InovoSim project). There is no
colour sensor any more. Instead, a 3D scanner measures each part, and the PLC
coordinates the two robots with job handshakes.

![The two-robot cell](images/inovo_overview.png)

| 1. Scanner robot scans the part | 2. Gripper robot picks at the measured centre | 3. Places it in the bin |
|---|---|---|
| ![Scan](images/inovo_scan.png) | ![Pick](images/inovo_pick.png) | ![Place](images/inovo_place.png) |

## Run it

```powershell
python main.py --3d --robot inovo
python main.py --3d --robot inovo --headless --seconds 150
```

## The cell

- **Scanner robot** (far side of the belt) carries only a Polyga Compact S1
  structured-light scanner. It waits parked on its own side.
- **Gripper robot** (near side) carries only a 2-finger gripper, in line with
  the flange. It waits beside the belt and places parts into bins A and B.

This came out of an earlier version with a single Inovo arm that carried the
scanner and the gripper together ("scan, then pick"). Splitting the tools onto
two arms lets each one stay simple, and the PLC now has to keep the two arms
apart.

## Sequence

1. **S0 IDLE:** the belt runs until a part reaches the pick photo-eye.
2. **S1 SCAN:** the PLC sets `SCN_CMD_SCAN`. The scanner robot moves over the
   part and casts a 25×25 grid of rays to build a point cloud (drawn in the
   window). That gives the part's **colour, height and centre**. Then the
   robot parks again and raises `SCN_DONE`. The PLC copies `SCAN_X_MM` and
   `SCAN_Y_MM` into `GRP_PICK_X_MM` and `GRP_PICK_Y_MM` with `MOV`.
3. **S2 PICK** (red or blue): the PLC sets `GRP_CMD_PICK`, with
   `GRP_PICK_BIN_A` on for red. The rung is interlocked with `SCN_READY`, so
   the gripper only goes in once the scanner is parked. The gripper robot
   moves above the measured centre, goes straight down, grips, lifts, places
   the part in the bin and goes home.
4. **S3 PASS** (green or unknown): the belt runs on and the part rides off into
   REJECT.

## Robot handshakes

| Robot | PLC → robot | Robot → PLC |
|---|---|---|
| Scanner | `SCN_CMD_SCAN` | `SCN_READY`, `SCN_DONE`, `SCN_FAULT`, `SCAN_VALID`, `SCAN_RED`, `SCAN_BLUE`, `SCAN_X_MM`, `SCAN_Y_MM` |
| Gripper | `GRP_CMD_PICK`, `GRP_PICK_BIN_A`, `GRP_PICK_X_MM`, `GRP_PICK_Y_MM` | `GRP_READY`, `GRP_DONE`, `GRP_FAULT`, `GRIPPED` |

Each job is a handshake. The PLC holds the command on until the robot raises
done, then drops it, and the robot clears done. A robot fault (for example,
the gripper closing on nothing) or the 15 s watchdog latches `FAULT`.

## Collision safety

With both arms over the pick station at once, they would collide (they overlap
by about 60 mm), so the PLC interlock never lets that happen. A clearance
monitor measures the distance between the two arms every 50 ms and logs a
**CRASH** under 20 mm. In testing, the closest they came was **173 mm**.

## Robot motion

The arms move kinematically. Iterated inverse kinematics gives the joint
targets, and joint- and Cartesian-speed limits shape the motion (`movej`,
`movel`, like InovoSim's playback). The arm links don't collide with the
parts, and a held part is carried rigidly by the gripper. The `.dae` meshes
load in PyBullet but their textures don't, so the arms look plain white.

## Tests

`InovoCell` checks that scan-then-pick sorts correctly with 0 crashes and an
arm gap above 100 mm, and that the scanner measures the part's position to
within 5 mm and its height correctly.

Verified: 3 seeds × 150 s gave 0 missorted parts, 0 crashes and no faults, with
the counters matching the bins.

## Files

`plant_inovo.py`, `program_inovo.py`, `inovo_urdf.py`, `urdf/inovo/`
