# Isolated Flyback SMPS Design & Simulation (15W & 120W)

![Tools](https://img.shields.io/badge/Tools-LTspice%20%7C%20Altium%20Designer-blue)
![Status](https://img.shields.io/badge/PCB%20Status-Component%20Placement%20Only-yellow)

## Overview
This repository covers my power electronics design and simulation work carried out during my Hardware R&D internship at **DMY Elektronik** (Jan–Feb 2025). The project focuses on understanding isolated flyback converter topologies, building and verifying 15W and 120W open-loop flyback converter circuits in LTspice, and creating the initial schematic and PCB component placement for the 15W design in Altium Designer.

> **Note on PCB Progress:** Due to the 20-working-day internship schedule and not having access to an Altium Designer license after the internship ended, the PCB work remained at the component placement stage—conductive trace routing (*nets/routing*) and copper pours were not completed in Altium. Remain work made on KiCad.

---

## Development Workflow
The work progressed through these stages:

1. **Theoretical Research & Topology Study:** Studied isolated flyback converter operating principles, transformer coupling, RCD snubber behavior, and output filtering.
2. **15W Flyback Circuit Design & Simulation (LTspice):** Built a 15W open-loop flyback circuit (`230V` AC peak input, `50Hz`, `Lp = 1mH`, `Ls = 46uH`, `15Ω` load) and tuned switching parameters (`100kHz` PWM) until reaching a steady output of ~15V, ~1A, and ~15W.
3. **120W Higher-Power Scaling Study (LTspice):** Designed and simulated a second open-loop flyback model (`220V` AC peak input, `Lp = 1mH`, `Ls = 60uH`, `3.3Ω` load) targeting ~20V / 6A (~120W) to explore component scaling for higher power levels (achieving ~20.4V and ~6.18A / ~126W in simulation).
4. **Altium Designer Schematic & PCB Placement (15W):** Added the required components to Altium Designer, completed the schematic capture for the 15W flyback board, and arranged the components on the PCB layout (with 3D STEP views) and completed routing on KiCad.

---

## Simulation & PCB Previews

### 1. 15W Flyback Converter (LTspice)
| LTspice Schematic (`15W`) | Output Waveforms (`~15V`, `~1A`, `~15W`) |
| :---: | :---: |
| ![15W Schematic](https://github.com/efe-boyaci/15W-120W-Isolated-Flyback-SMPS-Design-and-PCB-Layout/blob/25d6c39865ae45304480b350332cf5e5ca90c898/15W%20Flyback/15w%20flayback%20spice%20g%C3%B6rsel.png) | ![15W Simulation](https://github.com/efe-boyaci/15W-120W-Isolated-Flyback-SMPS-Design-and-PCB-Layout/blob/25d6c39865ae45304480b350332cf5e5ca90c898/15W%20Flyback/15w%20simulation.png) |

### 2. 120W Flyback Converter (LTspice)
| LTspice Schematic (`120W`) | Output Waveforms (`~20.4V`, `~6.18A`, `~126W`) |
| :---: | :---: |
| ![120W Schematic](https://github.com/efe-boyaci/15W-120W-Isolated-Flyback-SMPS-Design-and-PCB-Layout/blob/25d6c39865ae45304480b350332cf5e5ca90c898/120W%20Flyback/120w%20spice.png) | ![120W Simulation](https://github.com/efe-boyaci/15W-120W-Isolated-Flyback-SMPS-Design-and-PCB-Layout/blob/25d6c39865ae45304480b350332cf5e5ca90c898/120W%20Flyback/120w%20flyback%20sim%C3%BCle.png) |

### 3. 15W Flyback PCB Layout Draft (Altium Designer & KiCad)
*Component placement and 3D model check completed; trace routing and copper pour completed in KiCad.*

| 2D Layout Altium (Unrouted / Ratsnest) | 3D View Altium |
| :---: | :---: |
| ![2D Layout](https://github.com/efe-boyaci/15W-120W-Isolated-Flyback-SMPS-Design-and-PCB-Layout/blob/25d6c39865ae45304480b350332cf5e5ca90c898/Flyback%20PCB/flyback%202d%20layout.png) | ![3D View](https://github.com/efe-boyaci/15W-120W-Isolated-Flyback-SMPS-Design-and-PCB-Layout/blob/25d6c39865ae45304480b350332cf5e5ca90c898/Flyback%20PCB/flyback%203d%20view.png) |

| 2D Layout KiCad | 3D View KiCad |
| :---: | :---: |
| ![2D Layout](https://github.com/efe-boyaci/15W-120W-Isolated-Flyback-SMPS-Design-and-PCB-Layout/blob/d5e0fa6120f1f18383143c7738132e867a9b139a/Flyback%20PCB/kicad%20layout.png) | ![3D View](https://github.com/efe-boyaci/15W-120W-Isolated-Flyback-SMPS-Design-and-PCB-Layout/blob/d5e0fa6120f1f18383143c7738132e867a9b139a/Flyback%20PCB/kicad%203d%20view.png) |

## Attribution & References
This PCB design was recreated and adapted in KiCad based on the reference design from ([ORIGINAL_REPO_URL](https://github.com/alpelectronix/Alp-Yesilyurt/tree/main/15W%20Flyback%20Converter%20Notlar)).
### Changes & Contributions
- Recreated schematic and PCB layout in KiCad
- Updated design rules, copper zones, and mounting hole connections
- Verified clearances, DRC, and 3D model alignment
Original project license: [MIT / Apache-2.0] (see `LICENSE` file).

## Repository Structure
```text
├── 120W Flyback/             # 120W LTspice schematic and simulation 
├── 15W Flyback/              # 15W LTspice schematic and simulation 
├── Flyback PCB/              # PCB file of flyback board
└── README.md
