# Sine Wave Inverter with EGS002 Module

A 2-layer sine wave inverter PCB built around the EGS002 inverter control module and four IRF3205 power MOSFETs, designed in KiCad 10 from schematic to PCB layout.

The board is intended to convert a 12 V DC input into a 230 V AC, 50 Hz output using sinusoidal pulse width modulation (SPWM), a MOSFET-based full-bridge configuration and an external step-up transformer. It incorporates voltage feedback, temperature monitoring, automatic cooling fan control and a regulated 5 V logic supply.

---
## Overview

This project covers the hardware design of an EGS002-based sine wave inverter: schematic capture, footprint selection, 2-layer PCB layout, copper zone implementation and generation of manufacturing files.

The schematic and layout architecture are based on a reference design, with schematic capture, component placement and PCB routing carried out in KiCad 10 (see [Credits](#credits)).

The board integrates:

- EGS002 sine wave inverter control module
- Four IRF3205 N-channel power MOSFETs
- 12 V DC battery input
- NMOS-based reverse polarity protection arrangement
- LM7805 linear voltage regulator generating the 5 V rail
- Full-bridge MOSFET switching circuit
- External transformer interface
- Adjustable output voltage feedback network
- NTC thermistor-based temperature sensing
- S8050 transistor-based cooling fan control
- Dedicated copper zones for power and switching nets
- 4 mounting holes
- 2-layer PCB

---
## Features

- EGS002-based sinusoidal PWM generation
- IRF3205 MOSFET full-bridge topology
- Nominal 12 V DC battery input
- Intended 230 V AC, 50 Hz output
- 300 W reference design rating
- LM7805-based 5 V regulated logic supply
- High-side and low-side MOSFET gate driving
- Gate resistors and gate-drive biasing network
- 2200 µF bulk supply capacitor
- FR207G full-wave bridge rectifier for voltage feedback
- Adjustable 10 kΩ feedback potentiometer
- 10 kΩ NTC thermistor for temperature monitoring
- External cooling fan interface
- Screw terminal connections for transformer and AC output
- 2-layer PCB with dedicated copper zones
- Zero ERC and DRC errors
- Fully routed PCB with no unconnected items
- Gerber, drill, position and BOM files included

---
## Software Used

- **KiCad 10**

---
## Hardware Architecture

The design is divided into five functional blocks, matching the sheet layout of the schematic.

### Battery/Input

The board receives a nominal **12 V DC** supply through two battery connection pads, MP1 and MP2.

An N-channel MOSFET is placed in the negative battery input path as a reverse polarity protection arrangement. A 1 kΩ resistor connects the positive supply to the MOSFET gate.

An external switch connector controls the input to the **LM7805** linear voltage regulator, which generates the board's 5 V logic supply. Input and output capacitors provide local voltage stabilization and noise suppression.

### EGS002 Module

The **EGS002** module serves as the inverter control unit and incorporates the EG8010 SPWM controller and IR2110S MOSFET gate drivers.

The module generates switching signals for the external MOSFET H-bridge, with support for dead-time control, voltage feedback, temperature monitoring and cooling fan control.

A 17-pin socket provides the interface between the EGS002 module and the PCB.

### MOSFET Power Stage

Four **IRF3205 N-channel MOSFETs** form a full-bridge switching configuration.

The bridge alternates the voltage polarity across the transformer primary, with sinusoidal PWM controlling the switched waveform.

Each MOSFET has an associated 10 Ω gate resistor and a 10 kΩ gate-drive bias resistor. A 2200 µF bulk capacitor is connected across the 12 V supply to buffer transient current demands.

The two bridge output nodes are labelled `TR1` and `TR2`.

### Transformer Interface

The H-bridge output connects to an external step-up transformer through a 2-pin screw terminal.

The transformer is intended to increase the low-voltage alternating waveform to the required AC output voltage.

A 2.2 µF capacitor is connected across the AC output to assist in attenuating high-frequency switching components.

The transformer is external to the PCB and is not included in the board's 3D model.

### Voltage Feedback

The feedback block consists of four **FR207G fast-recovery diodes** arranged as a full-wave bridge rectifier, two 100 kΩ resistors, a 10 kΩ potentiometer and a 10 µF capacitor.

The network is intended to rectify, scale and filter the AC output voltage to provide a feedback signal to the EGS002 module.

The potentiometer provides an adjustment mechanism for the feedback signal. The network requires further electrical review before physical implementation.

### Temperature Monitoring and Fan Control

A **10 kΩ NTC thermistor** provides temperature feedback to the EGS002 module, with a 0.1 µF capacitor used for signal filtering.

An **S8050 NPN transistor**, driven through a 1 kΩ base resistor, acts as a low-side switching interface for an external 12 V cooling fan.

The arrangement demonstrates temperature-dependent cooling for the MOSFET power stage.

### Connector Pins

| Connector | Function | Pins |
|---|---|---|
| `MP1` | Battery positive | +12 V |
| `MP2` | Battery negative | Negative battery terminal |
| `J1` | Cooling fan | Switched return, +12 V |
| `J2` | EGS002 module | 17-pin control module interface |
| `J3` | ON/OFF switch | 12 V input, regulator input |
| `J4` | Transformer interface | TR2, TR1 |
| `J5` | AC output | L, N |

---
## Schematic

The schematic was drawn in KiCad 10 and organised into functional blocks for battery input, voltage regulation, the EGS002 module, MOSFET switching, transformer connections and voltage feedback.

[View complete schematic (PDF)](docs/sine_wave_inverter_sch.pdf)

---
## PCB Design

The board uses a **2-layer stackup**, with dedicated copper zones for power distribution, transformer switching nodes and ground connections.

The four power MOSFETs are positioned along the upper edge of the PCB, with their associated gate resistors grouped nearby. The battery input and voltage regulation circuitry are located on the left, while the transformer connections, AC output and voltage feedback circuitry are positioned on the right.

Copper zone priorities and routing adjustments were used to resolve connectivity between the power and switching nets.

### Layout Considerations

- Functional grouping of circuit components
- Dedicated copper zones for `+12V`, `TR1` and `TR2`
- Ground copper distribution
- Wider routing paths for power connections
- MOSFET placement along the board edge
- Grouped gate resistors near the power MOSFETs
- Accessible battery and external connection terminals
- Combination of through-hole and surface-mount footprints
- Four mechanical mounting holes

### Front Copper Layer

![Front Copper Layer](docs/sine_wave_inverter_front.png)

### Back Copper Layer

![Back Copper Layer](docs/sine_wave_inverter_back.png)

---
## 3D Views

### Front View

![PCB Front 3D View](docs/sine_wave_inverter_3d1.png)

### Back View

![PCB Back 3D View](docs/sine_wave_inverter_3d2.png)

The 3D views were generated using KiCad's integrated 3D Viewer to inspect component placement, board appearance and physical layout.

---
## Design Verification

The schematic and PCB layout were verified using KiCad's Electrical Rules Checker (ERC) and Design Rules Checker (DRC), respectively.

| Verification Parameter | Result |
|---|---|
| Electrical Rules Check (ERC) | 0 errors |
| Design Rules Check (DRC) | 0 errors |
| DRC Warnings | 0 |
| Unconnected Items | 0 |
| Unrouted Connections | 0 |
| PCB Routing | Completed |

Both ERC and DRC checks were completed with zero reported errors. All electrical connections were successfully routed, including connections established through copper zones. The verification results indicate compliance with the enabled electrical and PCB design rules. Physical, thermal and electrical performance validation has not been performed.

---
## Learning Outcomes

This project provided hands-on experience with:

- Power electronics schematic capture and functional block organisation.
- DC-to-AC conversion, MOSFET H-bridge switching and SPWM.
- Voltage feedback, power supply filtering and temperature monitoring.
- 2-layer PCB layout, high-current routing and copper zone priority management.
- Component footprint selection, connectivity troubleshooting and ERC/DRC verification.

---
## Project Status

The schematic capture, PCB placement, routing, design rule checks, 3D visualisation and manufacturing file generation have been completed. This project is intended for educational purposes and PCB design practice. The board has not been fabricated, powered or physically tested.

---
## Credits

Schematic and PCB layout reference: **Ampnics EGS002 sine wave inverter design**. Schematic capture, component placement and PCB routing implemented in KiCad as an educational design exercise.

- [YouTube reference video](https://www.youtube.com/watch?v=Q1jci39LXb0)

---
## License

Original contributions to this project are licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

Referenced third-party designs and materials remain subject to their respective licensing terms.

---
## Author

**Srushti D Hebbar** [GitHub](https://github.com/Srushti-D-Hebbar)
