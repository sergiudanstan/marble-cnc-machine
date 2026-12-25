# Marble CNC machine

> Concept model. Nothing here has been built or certified. A qualified person must check the design before any use.

![Frame from the simulation](images/overview.png)

Bridge saw and milling centre for stone slabs. A tilting, rotating 500 mm diamond blade and a separate milling head share one bridge, so the same machine cuts slabs to size and carves relief.

**[Film (MP4)](https://github.com/sergiudanstan/marble-cnc-machine/releases/download/film-1/marble-cnc-machine.mp4)**, recorded from the interactive simulation.

![Views](images/views.png)

## Main data

| Item | Value |
|---|---|
| Bridge travel, Y | 2030 mm |
| Saddle travel, X | 2250 mm |
| Saw head | 236 mm lift, ±180° rotation, 0–45° tilt |
| Milling head | 560 mm lift, 8 tools in the rack |
| Bed | 3100 × 1800 mm |
| Model | 66 bodies, about 12.6 t (hollow and bought parts use estimated masses) |

## Working cycle

The saw makes two cuts, then the milling head carves a rosette.

![Cycle](images/cycle.png)

Cutting, water, carving and sound are illustrated, not simulated. The saw travels faster than a real one would.

## What was checked

- Start position: no parts overlap (exact check by the CAD kernel).
- Each axis moved on its own through its travel, sampled at intervals. The only contact left is the cutting tools entering the slab and the mat below it.
- The full cycle ran in the physics simulation and every axis reached its target.

Not checked: strength, stiffness, vibration, welds, bolts, anchoring, cutting forces, and combinations of axis positions outside the cycle.

## Unresolved hazards

- **Flying stone or blade pieces.** The front has a low gate and a light curtain. A light curtain stops people, not fragments. It needs an interlocked polycarbonate screen or door.
- **The two heads can hit each other** if the saw head rotates while the milling head is lowered. The control needs an interlock.
- **Crushing** between the moving bridge and the side walls. The guarding needs a proper risk assessment.
- **Falling heads** on power loss. Both vertical axes need brakes.
- **Silica dust, noise, and water near electrics** are not dealt with in the model.

## Files

- `marble-cnc-machine.step`: full assembly, in mm
- `model/`: parametric Partdown source (`main.asm.txt` is the assembly, `try_it.tab.txt` the scene)
