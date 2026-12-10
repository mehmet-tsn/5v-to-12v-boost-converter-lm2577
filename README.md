# 5V-to-12V DC-DC Boost Converter (LM2577) — Custom 2-Layer PCB Design

A complete two-layer printed circuit board (PCB) project designed in **Altium Designer** for a **5V-to-12V step-up (Boost) switching regulator** built around the **LM2577SX-ADJ/NOPB** controller. The repository contains the master Altium project file, schematic capture, two-layer PCB layout, custom symbol/footprint libraries, and 2D/3D hardware renders.

---

## Design Status

* **Verification:** Passes all **Altium Designer Design Rule Checks (DRC)** with zero clearance, silkscreen, or un-routed net errors.
* **Fabrication Stage:** **Design-only prototype (not yet fabricated or bench-tested).** Physical assembly, switching ripple measurements, and thermal/load testing remain pending prior to manufacturing.

---

## Repository Structure

```text
boost-converter-5v-to-12v-pcb/
├── boost_converter_5_to_12.PrjPcb   # Master Altium Designer PCB project file
├── Sheet1_boost.SchDoc              # Complete Altium schematic diagram
├── PCB_boostdevre.PcbDoc            # Two-layer PCB layout, polygon pours & via stitching
├── Schlib1_boost.SchLib             # Custom Altium schematic symbol library
├── PcbLib1_boost.PcbLib             # Custom Altium PCB footprint library
├── boost-schematic.png              # Schematic capture render
├── pcb-2d (2).png                   # 2D top/bottom copper & silkscreen layout view
├── pcb-3d (2).png                   # 3D mechanical & component placement render
└── README.md                        # Project documentation
```

---

## Hardware & Power Electronics Highlights

* **Switching Topology:** 5V DC input to regulated 12V DC output step-up converter based on the **LM2577SX-ADJ/NOPB** integrated switching regulator with external inductor, Schottky catch diode, and feedback voltage-divider network.
* **Custom Component Libraries:** Created dedicated schematic symbols (`Schlib1_boost.SchLib`) and manufacturer-verified footprints (`PcbLib1_boost.PcbLib`) for power inductors, diodes, and passive components.
* **2-Layer PCB Layout & EMI Considerations:** Designed with short, wide high-current switching loops, solid ground polygon pours (`top_gnd`), via stitching for low-impedance return paths, and clear silkscreen polarity/voltage indicators (`Vin 5V`, `Vout 12V`).

---

## Schematic & PCB Renders

### Schematic Capture
![Boost Converter Schematic](boost-schematic.png)

### 2D & 3D Board Layout
![2D PCB Layout](pcb-2d%20(2).png)

![3D PCB Render](pcb-3d%20(2).png)

---

## Design Tools

* **ECAD Software:** Altium Designer (Project Hierarchy, Schematic Capture, 2-Layer PCB Layout, Custom Libraries, DRC)
* **Regulator IC:** Texas Instruments LM2577SX-ADJ/NOPB

---

## Author

**Mehmet Tosun**  
Electronics and Communications Engineering — Yıldız Technical University  
[LinkedIn](https://www.linkedin.com/in/mehmet-tosun-850849379)
