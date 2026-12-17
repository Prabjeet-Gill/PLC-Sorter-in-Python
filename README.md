# PLC Sorting Cell Simulator

A Python ladder-logic PLC simulator that drives a PyBullet 3D robotic cell.
One Inovo arm with a structured-light scanner works out whether full-size car
panels are **gloss or matte** from point-cloud coverage. A second arm with a
vacuum gripper sorts them onto separate conveyors.

![Car-panel finish-sorting cell](images/cupra_scan.png)

The project was built in four iterations. Each one keeps the same PLC engine
and adds a more realistic plant around it:

| # | Iteration | What it adds | Run |
|---|---|---|---|
| 1 | [Ladder logic in the terminal](docs/01-terminal-ladder.md) | Ladder engine, step-sequencer program, pick-and-place gripper sorting coloured parts, live terminal animation | `python main.py -r` |
| 2 | [Simple 3D cell](docs/02-simple-3d.md) | The same ladder program driving a PyBullet physics plant built from URDF models | `python main.py --3d --robot simple` |
| 3 | [Two Inovo robots](docs/03-inovo-two-robot.md) | Inovo arms: one with a 3D scanner, one with a gripper, robot handshakes, `MOV`, collision interlock | `python main.py --3d --robot inovo` |
| 4 | [Car-panel finish sorting](docs/04-cupra-panels.md) | Full-size car panels, gloss/matte detection from scanner optics, vacuum gripper, three conveyors | `python main.py --3d` |

| 1. Terminal | 2. Simple 3D | 3. Two Inovo robots | 4. Car panels |
|---|---|---|---|
| ![](images/terminal_live.png) | ![](images/simple3d_overview.png) | ![](images/inovo_overview.png) | ![](images/cupra_overview.png) |

## Quick start

```powershell
pip install pybullet            # only needed for the 3D iterations
python main.py --3d             # the latest cell: car panels, 3D window
python -m unittest -v test_sim  # 13 tests across all iterations
```

Useful flags: `--seconds 120`, `--seed 7`, `--speed 3`, `--headless` (3D with
no window), `--ladder` (print the rungs with live states), `--estop-at 20`.

## How the pieces fit

```
          ┌───────────── sim.py: one PLC scan every 10 ms ─────────────┐
 plant.inputs() ──► ladder.py PLC solves program_*.py rungs ──► plant.out
          └──────────── plant.step(dt): physics, robots, sensors ◄─────┘
```

Every plant (2D, simple 3D, Inovo, car panels) has the same interface:
`inputs()`, `out`, `step(dt)`, `bins` and `events`. So the scan loop, the
CLI and the tests work the same way for all of them.

## Project layout

| File | Iteration | What it is |
|---|---|---|
| `ladder.py` | all | Ladder engine: `XIC`, `XIO`, `ONS`, `Branch`, `OTE`, `OTL`, `OTU`, `TON`, `CTU`, `RES`, `MOV` |
| `sim.py`, `main.py` | all | Scan loop, report, and the CLI |
| `program.py`, `plant.py` | 1, 2 | Block-sorting ladder program and 2D plant |
| `plant_3d.py`, `urdf/*.urdf` | 2 | PyBullet plant and its URDF models |
| `plant_inovo.py`, `program_inovo.py` | 3 | Two-robot cell and its ladder program |
| `inovo_urdf.py`, `urdf/inovo/` | 3, 4 | Builds Inovo arm URDFs with each tool (S1/L6 scanner, gripper, vacuum), at any scale |
| `car_parts.py` | 4 | Car-panel surfaces, paint finishes, meshes, ray intersection, taught grasps |
| `plant_cupra.py`, `program_cupra.py` | 4 | Car-panel cell and its ladder program |
| `test_sim.py` | all | Unit tests |
| `tools/make_images.py` | – | Regenerates everything in `images/` |
| `images/` | – | All images used by the README files |

## Images

All images in this repo are rendered by the simulator itself:

```powershell
pip install numpy pillow matplotlib
python tools/make_images.py          # all of them
python tools/make_images.py cupra    # one group: terminal, simple3d, inovo, cupra
```

## Ideas to extend

- Make the E-stop freeze the robots right away. At the moment it only drops `RUN`, so a job that has already started finishes.
- Add a jam detector: a TON on a blocked `PE_ENTRY` while `CONV_MOTOR` is on.
- Add sensor noise or a flickering photo-eye, then debounce it with a TON.
- Expose the tags over Modbus TCP (`pymodbus`) so an HMI or OpenPLC can talk to it.
- Car cell: detect paint defects (runs, orange peel) from local coverage drops, and send those panels to a rework line.
