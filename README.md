# Battery Health Tester

A single-cell lithium-ion battery health tester built around an STM32 and a custom KiCad PCB.
It measures a cell's true capacity with a full constant-current discharge, measures its internal
resistance with a fast pulse test, and asks: **how well can a test that takes seconds predict a
measurement that takes hours?**

## Why this matters

Retired EV batteries often keep most of their capacity and can be reused as grid storage
("second life"). The bottleneck is grading them: full test cycles take hours, testing standards
are still immature, and usable batteries get recycled early because testing costs too much.
This project is a one-cell version of that grading problem.

## How it works

| Block | Hardware (final) | Stand-in during design phase |
| --- | --- | --- |
| Cell | 18650 cell under test | Python equivalent-circuit cell model (`model/`) |
| Load | Op-amp + MOSFET constant-current load (`hardware/`) | SPICE simulation (`sim/`) |
| Controller | STM32 firmware: test routines + safety cutoffs (`firmware/`) | Same C logic, unit-tested on a PC |
| Analysis | Python grading of measured cells (`analysis/`) | Public aging data (NASA, CALCE) |

## Status

- [ ] Cell model calibrated on public data
- [ ] Schematic + SPICE simulation of the load circuit
- [ ] PCB layout (DRC clean, BOM, Gerbers)
- [ ] Firmware core logic with PC unit tests
- [ ] Result: fast resistance test vs. capacity
- [ ] Hardware bring-up and real-cell testing

## Repository layout

```
hardware/   KiCad project, schematic PDF, 3D render, BOM, Gerbers
sim/        SPICE simulations of the load circuit and plots
firmware/   STM32 project; core logic + PC unit tests
model/      Python cell model (software-in-the-loop)
analysis/   Public-data notebooks and health-grading results
docs/       Design decisions, test results, lessons learned
```

## Safety

Hardware testing uses new cells only, firmware cutoffs on voltage, current and temperature,
and never runs unattended.

## License

MIT — see [LICENSE](LICENSE).
