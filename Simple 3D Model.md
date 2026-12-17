# Iteration 2: The Same Cell in 3D physics (PyBullet + URDF)

The ladder program from iteration 1 runs unchanged here. This time it drives a
3D physics plant built from URDF models in [PyBullet](https://pybullet.org).
The parts are real rigid bodies: they ride the belt on friction, get gripped,
and drop into the bins.

![Overview after a minute of sorting](images/simple3d_overview.png)

| Gripping a red part | Swinging to bin A |
|---|---|
| ![Grip](images/simple3d_grip.png) | ![Move](images/simple3d_move.png) |

## Run it

```powershell
pip install pybullet
python main.py --3d --robot simple              # 3D window, real time
python main.py --3d --robot simple --speed 2    # twice as fast
python main.py --3d --robot simple --headless   # physics only, no window
```

In the window, drag with the left mouse button to orbit, scroll to zoom, and
hold Ctrl while dragging to pan. The photo-eye beams turn red when blocked, and
the text at the top shows the PLC step, RUN, FAULT and the bin counts.

## How it works

`Plant3D` (`plant_3d.py`) has the same interface as the 2D `Plant`
(`inputs()`, `out`, `step(dt)`, `bins`, `events`). So `sim.py` and
`program.py` don't know which plant they are driving.

| Model | URDF |
|---|---|
| Conveyor, 2 m, with photo-eye posts | `urdf/conveyor.urdf` |
| Rotary column + Z slide + 2 fingers | `urdf/gripper.urdf` |
| Part (5 cm cube, coloured at spawn) | `urdf/part.urdf` |
| Bins A, B and REJECT | `urdf/bin.urdf` |

How the sensors are simulated:

- **Photo-eyes** are ray casts across the belt.
- **The colour sensor** reads the colour of the part that the pick ray hits.
- **Limit switches** come from the gripper's joint positions.
- **`GRIPPED`** turns on once both fingers touch the part. A fixed constraint
  then holds it, which is a common PyBullet shortcut, because friction-only
  grasps tend to slip.

What had to be tuned to make it work in real physics:

- The fingers close across the belt (along Y), and the pick eye sits 3 cm past
  the gripper. That way a stopped part sits centred under the jaws, and the
  fingers don't land on the next part in the queue.
- A part is only counted into a bin once it is at rest below belt level. Each
  bin keeps its 4 newest parts and the oldest are removed, so the drops never
  stack into a tower.

## Tests

`SortingCell3D` runs the same ladder program in the 3D plant for 90 s and
checks for correct sorting and no crashes.

## Files

`plant_3d.py`, `urdf/conveyor.urdf`, `urdf/gripper.urdf`, `urdf/part.urdf`, `urdf/bin.urdf`
