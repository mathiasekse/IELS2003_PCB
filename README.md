# Audio Beacon for Indoor Navigation

PCB design files for a battery-powered Bluetooth Low Energy (BLE) audio beacon, developed as part of the course IELS2003 – Engineering Project III at the Norwegian University of Science and Technology (NTNU).

The device is built around the **Nordic nRF54L15** microcontroller and **nPM1300** power management IC, with a MAX98357A audio amplifier for speaker output.

## Project Overview

The goal of the project was to develop a compact, battery-powered BLE device capable of receiving wireless communication and producing audio output.

The hardware integrates four main functional blocks:

- **Wireless communication:** nRF54L15 microcontroller with a 2.4 GHz PCB antenna.
- **Power management:** nPM1300 for battery management and voltage regulation.
- **Audio interface:** I2S communication with a MAX98357A digital audio amplifier.
- **Debugging:** SWD interface for programming and hardware debugging.

## PCB Design

The assembled PCB integrates the nRF54L15 microcontroller, nPM1300 power management IC and MAX98357A audio amplifier on a custom-designed board.

<p align="center">
  <img src="docs/ble_beacon_pcb.jpg"
       alt="Assembled BLE Beacon PCB"
       width="400">
</p>

Assembled PCB with battery holder and main hardware components.
## Hardware Schematics

The schematic design is divided into four functional sections.

### 1. System Architecture

Overview of the complete system, illustrating the connections between the battery, power management, microcontroller, antenna and audio output.

<img src="docs/schematics/nRF_beacon.svg" width="800" alt="System Architecture">

### 2. MCU and RF Design

The nRF54L15 circuit includes power supply decoupling, 32 MHz and 32.768 kHz crystal circuits, SWD debugging interface and the 2.4 GHz RF matching network connected to the PCB antenna.

<img src="docs/schematics/nRF_beacon-MCU.svg" width="800" alt="MCU and RF Schematic">

### 3. Power Management

The nPM1300 handles battery input, voltage regulation and power management. Separate voltage rails supply the RF and audio sections. I2C provides communication between the PMIC and microcontroller for monitoring and control.

<img src="docs/schematics/nRF_beacon-POWER.svg" width="800" alt="Power Management Schematic">

### 4. Audio Interface

Digital audio is transferred from the nRF54L15 through an I2S interface to the MAX98357A amplifier, which drives the connected speaker.

<img src="docs/schematics/nRF_beacon-AUDIO.svg" width="800" alt="Audio Interface Schematic">

**[View complete schematics (PDF)](docs/schematics.pdf)**

## PCB Design

The PCB was designed in KiCad, with responsibility for the complete PCB layout, from component placement and routing to manufacturing files.

**Design considerations:**
- Component placement and routing.
- 2.4 GHz antenna layout and RF feedline.
- Ground plane design and antenna keepout.
- Power distribution and decoupling.
- Design for manual SMD assembly.

<!-- Add PCB layout and 3D render images here -->

## My Contributions

My primary responsibilities within the three-person team were PCB design and hardware development.

- Designed the complete PCB layout, from component placement to manufacturing files.
- Worked on the 2.4 GHz PCB antenna and impedance-matched feedline.
- Assembled the board through manual SMD soldering.
- Implemented I2C communication with the nPM1300 for battery voltage measurement, buck regulator control and LED management.
- Investigated RF transmission issues and traced them to an antenna keepout region that had removed part of the required ground plane.

## Hardware Components

| Component | Function |
|---|---|
| Nordic nRF54L15 | BLE microcontroller |
| Nordic nPM1300 | Power management IC |
| MAX98357A | I2S audio amplifier |
| 32 MHz crystal | MCU clock |
| 32.768 kHz crystal | Low-frequency clock |
| PCB antenna | 2.4 GHz wireless communication |
| Speaker | Audio output |

## Design Tools and Technologies

- **KiCad:** Schematic capture and PCB layout.
- **LTspice:** Circuit simulation.
- **Embedded C:** Firmware development.
- **I2C:** Communication with the power management IC.
- **Bluetooth Low Energy:** Wireless communication.
- **SMD soldering:** PCB assembly and hardware bring-up.

## Repository Structure

```text
IELS2003_PCB/
│
├── nRF_beacon/
│   └── KiCad project and PCB design files
│
├── symbols_footprints/
│   └── Custom KiCad symbols and footprints
│
├── Rapport/
│   └── Project report and documentation
│
├── docs/
│   ├── schematics.pdf
│   └── schematics/
│       ├── nRF_beacon.svg
│       ├── nRF_beacon-MCU.svg
│       ├── nRF_beacon-POWER.svg
│       └── nRF_beacon-AUDIO.svg
│
└── README.md
```

## Project Information

| | |
|---|---|
| Course | IELS2003 – Engineering Project III |
| Institution | Norwegian University of Science and Technology (NTNU) |
| Project period | April – June 2026 |
| Team size | 3 students |
| PCB software | KiCad |
| Main MCU | Nordic nRF54L15 |
| Power management | Nordic nPM1300 |
| Audio amplifier | MAX98357A |
| Wireless technology | Bluetooth Low Energy (2.4 GHz) |

---

*This repository contains hardware design files from an academic team project. The contributions described above reflect my individual responsibilities within the project.*
