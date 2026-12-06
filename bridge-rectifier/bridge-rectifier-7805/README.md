# Bridge Rectifier with 5 V Voltage Regulator (7805)

A regulated power supply that converts 12 V AC into a steady 5 V DC output. A full-wave bridge rectifier and smoothing capacitor feed a 7805 voltage regulator, with a power LED and screw terminal connectors. Schematic and hand-routed single-sided PCB (bottom layer) with a GND pour, designed in Altium. The design passes the design rule check (DRC) with no errors.

![Board, top view](images/board-top.png)

## Schematic

![Schematic](images/schematic.png)

## How it works

| Stage | Parts | What it does |
| --- | --- | --- |
| Input | J1 (screw terminal) | 12 V AC from a transformer |
| Rectifier | D1–D4 (1N4007) | Full-wave bridge: turns AC into pulsating DC, about 15.5 V peak after two diode drops |
| Smoothing | C1 (100 µF) | Fills the gaps between the humps so the voltage stays above the 7 V the 7805 needs |
| Regulation | U1 (MC7805), C2 (4.7 µF) | Holds a steady 5 V output; C2 keeps the regulator stable |
| Indicator | R1 (1 kΩ), D5 (red LED) | Power-on light, about 3 mA |
| Output | J2 (screw terminal) | +5 V and GND |

## PCB layout

![PCB layout](images/pcb-layout.png)

![Board, bottom view](images/board-bottom.png)

## Design notes

- **Smoothing capacitor size.** Ripple ≈ I ÷ (2 × f × C). With about 15.5 V peak and the 7805 needing at least 7 V at its input, the ripple can be at most about 8.5 V. At 50 Hz, 100 µF supports roughly 50–80 mA in practice, which is plenty for the LED and small loads. For loads of a few hundred mA, C1 should be increased to about 1000 µF (25 V or 35 V).
- **Routing.** All traces are hand-routed on the bottom layer, 0.5 mm wide.
- **Ground.** A GND polygon pour on the bottom layer connects every ground pad, with dead copper removed.
- **Connectors.** 2-pin, 5.08 mm screw terminals (XY129V-B-5.08-2P), with the input and output labelled on the silkscreen.
- **Mounting holes.** Four 3.2 mm holes (for M3 screws), connected to GND and kept clear of the board edge.
- **DRC.** All errors fixed, including the hole size rule (raised to allow 3.2 mm holes) and silkscreen-to-pad clearances.



