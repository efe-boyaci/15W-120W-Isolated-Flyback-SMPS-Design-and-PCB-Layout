# Isolated Flyback SMPS Design & Simulation (15W & 120W)

![Tools](https://img.shields.io/badge/Tools-LTspice%20%7C%20Altium%20Designer-blue)
![Status](https://img.shields.io/badge/PCB%20Status-Component%20Placement%20Only-yellow)

## Overview
This repository covers my power electronics design and simulation work carried out during my Hardware R&D internship at **DMY Elektronik** (Jan–Feb 2025). The project focuses on understanding isolated flyback converter topologies, building and verifying 15W and 120W open-loop flyback converter circuits in LTspice, and creating the initial schematic and PCB component placement for the 15W design in Altium Designer.

> **Note on PCB Progress:** Due to the 20-working-day internship schedule and not having access to an Altium Designer license after the internship ended, the PCB work remained at the component placement stage—conductive trace routing (*nets/routing*) and copper pours were not completed.

---

## Development Workflow
Following my internship log, the work progressed through these stages:

1. **Theoretical Research & Topology Study:** Studied isolated flyback converter operating principles, transformer coupling, RCD snubber behavior, and output filtering.
2. **15W Flyback Circuit Design & Simulation (LTspice):** Built a 15W open-loop flyback circuit (`230V` AC peak input, `50Hz`, `Lp = 1mH`, `Ls = 46uH`, `15Ω` load) and tuned switching parameters (`100kHz` PWM) until reaching a steady output of ~15V, ~1A, and ~15W.
3. **120W Higher-Power Scaling Study (LTspice):** Designed and simulated a second open-loop flyback model (`220V` AC peak input, `Lp = 1mH`, `Ls = 60uH`, `3.3Ω` load) targeting ~20V / 6A (~120W) to explore component scaling for higher power levels (achieving ~20.4V and ~6.18A / ~126W in simulation).
4. **Altium Designer Schematic & PCB Placement (15W):** Added the required components to Altium Designer, completed the schematic capture for the 15W flyback board, and arranged the components on the PCB layout (with 3D STEP views) prior to routing.

---

## Simulation & PCB Previews

### 1. 15W Flyback Converter (LTspice)
| LTspice Schematic (`15W`) | Output Waveforms (`~15V`, `~1A`, `~15W`) |
| :---: | :---: |
| ![15W Schematic](docs/15w_flayback_spice_gorsel.png) | ![15W Simulation](docs/15w_simulation.png) |

### 2. 120W Flyback Converter (LTspice)
| LTspice Schematic (`120W`) | Output Waveforms (`~20.4V`, `~6.18A`, `~126W`) |
| :---: | :---: |
| ![120W Schematic](docs/120w_spice.png) | ![120W Simulation](docs/120w_flyback_simule.png) |

### 3. 15W Flyback PCB Layout Draft (Altium Designer)
*Component placement and 3D model check completed; trace routing (`ratsnest`) and copper pour remain unrouted.*

| 2D Component Placement (Unrouted / Ratsnest) | 3D Component Placement View |
| :---: | :---: |
| ![2D Layout](docs/flyback_2d_layout.png) | ![3D View](docs/flyback_3d_view.png) |

---

## Pending Steps for PCB Completion
If continued toward fabrication, the remaining PCB tasks for the 15W board would include:
* **Trace Routing:** Connecting all unrouted nets (*ratsnest*) with appropriate track widths for primary high-voltage and secondary high-current paths.
* **Isolation & Creepage:** Ensuring proper spacing between the primary AC/rectified side and the isolated secondary side.
* **Silkscreen Cleanup & DRC:** Organizing overlapping component designators, adding copper pours/vias, and running Design Rule Checks (DRC) before Gerber export.

---

## Repository Structure
```text
├── ltspice/             # 15W and 120W LTspice schematic (.asc) files
├── altium/              # 15W Flyback Altium schematic and unrouted PCB files
├── docs/                # Schematic, waveform, 2D layout, and 3D render images
└── README.md
