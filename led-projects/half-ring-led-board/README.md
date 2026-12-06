# Half-Ring LED Board

A half-ring (arch) shaped LED board with 147 white 3 mm LEDs, designed in Altium Designer from schematic to PCB layout.

The circuit uses 21 strings of 7 LEDs in series, each with a 5.6 kΩ current-limiting resistor, connected in parallel between VCC and GND. The board outline was built from two 0–180° arcs (66.5 mm and 89 mm radius) to form the half-ring shape. To fit the LEDs neatly along the curve, I calculated the X, Y position and rotation of every LED with polar coordinates in a spreadsheet and pasted the values into Altium's PCB List, so the LEDs sit on three concentric arcs facing the same way. The resistor symbol, footprint and 3D model were imported from SnapEDA. It is a single-layer board: the SMD resistors are placed on the bottom side, and all connections, including the wider VCC and GND rails, were hand-routed on the bottom layer and checked with DRC.

![3D view](images/3d-top.png)

## Circuit

- 147 white LEDs, in 21 strings of 7 LEDs in series
- One 5.6 kΩ current-limiting resistor at the end of each string
- All 21 strings connected in parallel between VCC and GND

![Schematic](images/schematic.png)

## How the resistor is calculated

Each string has 7 LEDs in series, so the voltages add up:

- Voltage across the LEDs = 7 × Vf
- Voltage across the resistor = VCC − 7 × Vf
- Current per string: I = (VCC − 7 × Vf) / R
- Total current = 21 × current per string

## PCB layout

- Half-ring board outline: inner radius 66.5 mm, outer radius 89 mm, drawn as 0–180° arcs around the origin
- Each LED's position and rotation calculated so it sits on concentric arcs (X = r·cos θ, Y = r·sin θ, rotation = θ + 90°)
- Single-layer board, routed by hand on the bottom layer:
  - LED-to-LED links: 0.6 mm
  - VCC and GND rails: wider traces running around the arch
- SMD resistors placed on the bottom side
- Clearance rule: 0.4 mm

![PCB layout](images/pcb-layout.png)

*PCB layout with net colours: VCC shown in purple, GND in red.*

![3D angled view](images/3d-angled.png)

## Bill of materials

| Part | Value | Part number | Package | Qty |
|---|---|---|---|---|
| D1–D147 | White LED, 3 mm | Optek OVLAW4CB7 | THT, 2.54 mm pitch | 147 |
| R1–R21 | 5.6 kΩ, 5% | Panasonic ERJ-U08J562V | SMD 1206 | 21 |

## Files

- [`docs/schematic.pdf`](docs/schematic.pdf): schematic
- [`docs/pcb-layout.pdf`](docs/pcb-layout.pdf): PCB layout
- [`docs/full-project.pdf`](docs/full-project.pdf): schematic, PCB and BOM
- [`docs/led-placement-coordinates.xlsx`](docs/led-placement-coordinates.xlsx): calculated X, Y and rotation for all 147 LEDs, pasted into Altium's PCB List to place them on the arcs

## Applications

- Ring light (for photography, video calls or inspection)
- Illuminated shop signs and display boards
- Decorative arch lighting
