# Iteration 1: Ladder-logic Sorting Cell in the Terminal

[← Back to the overview](../README.md) · Next: [Iteration 2, simple 3D cell →](02-simple-3d.md)

The starting point is a PLC running ladder logic, written in pure Python with
no dependencies, that controls a small sorting cell. A conveyor carries red,
blue and green parts. A pick-and-place gripper takes **red parts to bin A** and
**blue parts to bin B**. Green parts ride off the end of the belt into
**REJECT**. The cell is drawn as a live animation in the terminal.

![Live terminal animation](../images/terminal_live.png)

## Run it

```powershell
python main.py                 # 60 s run: event log + summary
python main.py -r              # live animation in the terminal
python main.py -r --speed 3    # 3x faster than real time
python main.py --ladder        # print the ladder at the end, energised elements in green
python main.py --estop-at 20   # hit the E-stop 20 s in
python main.py --seed 7        # a different random part sequence
```

## How it works

Every PLC scan (10 ms by default) does what a real PLC does:

1. **Read inputs** from the plant: photo-eyes, colour sensor, limit switches.
2. **Solve the rungs** top to bottom.
3. **Write outputs** to the plant: conveyor motor, solenoids.
4. **Step the physics:** the belt moves, the gripper axes travel, and parts drop into bins.

### The ladder engine (`ladder.py`)

| Instruction | Meaning |
|---|---|
| `XIC` / `XIO` | examine if closed / open (normally-open / normally-closed contact) |
| `ONS` | one-shot rising edge |
| `Branch` | parallel paths (OR) |
| `OTE` / `OTL` / `OTU` | output energise / latch / unlatch |
| `TON` | on-delay timer (`.ACC`, `.DN`, `.TT`) |
| `CTU` | up counter (`.ACC`, `.DN`) |
| `RES` | reset a timer or counter |
| `MOV` | copy a number into another tag. Added later, for the robot cells. |

Running `python main.py --ladder` prints the program like this, with live
power flow in green:

![Ladder listing with live states](../images/terminal_ladder.png)

### The program (`program.py`)

A step sequencer with one bit per step:

| Step | What happens | Moves on when |
|---|---|---|
| S0 IDLE | conveyor runs | a red or blue part has sat at the pick eye for 0.2 s, with the arm home and up |
| S1 DESCEND | Z down | `Z_DOWN_LS` |
| S2 GRIP | jaws close, 0.4 s dwell | `GRIPPED` |
| S3 LIFT | Z up | `Z_UP_LS` |
| S4 MOVE | rotate to bin A or B | `AT_BIN_A` / `AT_BIN_B` |
| S5 RELEASE | jaws open, 0.4 s dwell | part released |
| S6 RETURN | rotate home | `AT_HOME` |

There is also a run latch (START seals in; STOP, E-STOP or FAULT drop it),
counters (`C_IN`, `C_BIN_A`, `C_BIN_B`) and a 6 s cycle watchdog that latches
`FAULT`. RESET clears the fault.

### The plant (`plant.py`)

A 2 m belt with an entry photo-eye and a pick photo-eye plus colour sensor,
and a gripper with a Z axis, jaws and a rotary axis. The plant checks its own
safety: rotating the arm while Z is down counts as a **crash**, and the tests
require zero crashes.

## I/O map

| Inputs | Outputs |
|---|---|
| `PE_ENTRY`, `PE_PICK`, `COLOR_RED`, `COLOR_BLUE`, `Z_UP_LS`, `Z_DOWN_LS`, `GRIPPED`, `AT_HOME`, `AT_BIN_A`, `AT_BIN_B` | `CONV_MOTOR`, `Z_DOWN_SOL`, `GRIP_SOL`, `ROT_A_SOL`, `ROT_B_SOL` |
| Operator: `START_PB`, `STOP_PB`, `RESET_PB`, `ESTOP` | |

## Tests

`LadderPrimitives` checks seal-in, TON, CTU and MOV. `SortingCell` checks
correct sorting over 5 seeds, that nothing moves before START, that E-stop
stops the conveyor, and that the watchdog faults when the gripper fails.

```powershell
python -m unittest -v test_sim
```

## Files

`ladder.py`, `program.py`, `plant.py`, `sim.py`, `main.py`
