# Supraj Sai R P

Electronics Engineering (VLSI Design and Technology) student at RMK Engineering College, 2025–2029.
I work on chip design, power-grid (atomic and hybrid grid) protection, embedded systems and AI web apps.

**Looking for an internship or job.** Reach me on [LinkedIn](https://www.linkedin.com/in/supraj-sai-r-p-901a112a1).

## Atomic and power systems

### 🥈 Atomic Hack India 2026 winner: 2nd place

**ROSATOM × IIT Bombay · Team lead and technical lead, Team VALs**

[![The 220 kV grid we designed protection for, with nuclear, solar and hydro plants](https://raw.githubusercontent.com/suprajsai21/atomic-hack-winner/main/images/grid.svg)](https://github.com/suprajsai21/atomic-hack-winner)

We designed and simulated earth-fault protection for a 220 kV line beside a nuclear plant. Both ends trip in 0.11 seconds, with no false trips in our tests. Adding a signal between the two ends cut that to about 0.025 seconds in simulation.

The prize is a sponsored research trip to Moscow.

**[See the project](https://github.com/suprajsai21/atomic-hack-winner)** · REPEAT VISION, power-system protection, fault analysis

## VLSI

### [Earth-fault relay chip](https://github.com/suprajsai21/earth-fault-relay-chip)

[![Map of the relay placed on an FPGA, showing its Measure, Decide and Connect blocks](https://raw.githubusercontent.com/suprajsai21/earth-fault-relay-chip/main/docs/images/chip.svg)](https://github.com/suprajsai21/earth-fault-relay-chip)

The protection relay from our Atomic Hack project, redesigned as digital hardware. In simulation it trips 108 ms after a fault, with no false trips in the final tests. Testing also exposed a teleprotection flaw that our original model had hidden, now fixed.

It fits in about a third of a small FPGA, according to the design tools. It hasn't been run on a board yet.

SystemVerilog, Python, formal verification, Yosys, nextpnr

### [UART in Verilog](https://github.com/suprajsai21/VLSI-PROJECTS/tree/main/uart)

A circuit that sends and receives serial data, one byte at a time. It's tested in simulation, not yet on an FPGA board.

Verilog, Icarus Verilog, Verilator, Yosys

## Embedded systems

### [AirMind](https://github.com/suprajsai21/MY-PROJECTS-IN-COLLEGE)

**First Prize, National Science Day 2026.** An embedded system that monitors air quality, temperature, occupancy and energy use on campus, with a live web dashboard and automatic fan control.

C++ (Arduino), ESP32, Python, scikit-learn

### [Air Brain X circuit board](https://github.com/suprajsai21/air-brain-x-pcb)

[![3D view of the Air Brain X circuit board, with sensor connectors along the front edge](https://raw.githubusercontent.com/suprajsai21/suprajsai21/main/images/air-brain-x-pcb.png)](https://github.com/suprajsai21/air-brain-x-pcb)

A 140 × 110 mm, two-layer board that connects an ESP32 to air, water and power sensors, and controls a fan and a pump. All 121 parts are placed. Routing the tracks is the next step, so this is a 3D view, not a finished board.

KiCad, SKiDL, ESP32

## AI web apps

### [Day 16](https://github.com/suprajsai21/day16)

An AI agent that helps Indian families claim a deceased relative's bank deposit within RBI's 15-day limit. Rights, dates and money are worked out by plain code, not by the AI model.

TypeScript, React, Hono · [Live demo](https://day16-9h92.onrender.com) (the first load can take a minute)

### [Saboot](https://github.com/suprajsai21/saboot)

Tells Indian exporters whether a cotton garment is likely to enter the UK at 0% duty under the UK–India trade deal, and shows the working.

TypeScript, Next.js, Vitest, Playwright

## Tools I've used

- **Chip design:** SystemVerilog, Verilog, Icarus Verilog, Verilator, Yosys, SymbiYosys (formal proofs), nextpnr (FPGA)
- **Power systems:** REPEAT VISION, fault analysis, relay settings
- **Embedded:** C++ (Arduino), ESP32, gas, temperature, motion and current sensors
- **Web:** TypeScript, React, Next.js, Node.js
- **Machine learning:** Python, pandas, scikit-learn
