# Audio Beacon for Indoor Navigation

PCB design files for a battery-powered Bluetooth Low Energy (BLE) audio beacon, developed as part of the course IELS2003 – Engineering Project III at NTNU.

The device is designed around the **Nordic nRF54L15** and **nPM1300** power management IC, combining wireless communication, battery management and audio output in a compact hardware platform.

## Project Overview

The project involved designing and developing a custom PCB for a low-power wireless audio beacon.

**Main hardware components:**

- **nRF54L15:** BLE-enabled microcontroller from Nordic Semiconductor.
- **nPM1300:** Power management IC for battery charging, voltage regulation and system monitoring.
- **2.4 GHz PCB antenna:** Integrated antenna for Bluetooth communication.
- **Audio output:** Speaker interface for audio playback.

## My Contributions

I was primarily responsible for the PCB design and hardware development.

- Designed the PCB layout, from component placement and routing to manufacturing files.
- Designed the 2.4 GHz antenna layout and impedance-matched feedline.
- Integrated the nRF54L15 and nPM1300.
- Implemented I2C communication with the nPM1300 for battery voltage monitoring, buck regulator control and LED management.
- Assembled the board through manual SMD soldering.
- Performed hardware debugging, including investigation of RF transmission issues related to the antenna ground plane.

## Repository Structure

```text
IELS2003_PCB/
│
├── nRF_beacon/
│   └── PCB design files
│
├── symbols_footprints/
│   └── Custom KiCad symbols and footprints
│
├── Rapport/
│   └── Project documentation
│
└── README.md
```

## Design Tools

- **KiCad:** Schematic capture and PCB layout.
- **LTspice:** Circuit simulation where applicable.
- **Oscilloscope:** Hardware debugging and signal measurements.
- **Nordic nRF Connect SDK:** Embedded development.

## Hardware Development & Debugging

During hardware bring-up, RF transmission issues were traced to an antenna keepout region that inadvertently removed part of the required ground plane.

Identifying this layout issue provided practical insight into the relationship between PCB layout, ground plane design and antenna performance.

The board was also assembled and tested to verify the hardware and power management functionality.

## Project Information

| | |
|---|---|
| Course | IELS2003 – Engineering Project III |
| Institution | Norwegian University of Science and Technology (NTNU) |
| Project period | April – June 2026 |
| Team size | 3 students |
| Main MCU | Nordic nRF54L15 |
| Power management | Nordic nPM1300 |
| Wireless technology | Bluetooth Low Energy (2.4 GHz) |
| PCB design software | KiCad |

---

**Note:** This repository contains hardware design files from an academic team project. The contributions described above reflect my individual responsibilities within the project.
