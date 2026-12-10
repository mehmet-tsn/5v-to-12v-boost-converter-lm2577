# 5V to 12V Boost SMPS PCB Design (LM2577)

A custom 2-layer 5V-to-12V step-up (boost) Switching Mode Power Supply (SMPS) PCB designed in **Altium Designer**, built around the **LM2577** monolithic switching regulator.

---

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Topology** | Step-Up (Boost) Switching Regulator |
| **Regulator IC** | LM2577SX-ADJ (52 kHz Fixed-Frequency Oscillator) |
| **Input Voltage ($V_{in}$)** | 5V DC |
| **Output Voltage ($V_{out}$)** | 12V DC |
| **Internal Switch Limit** | 3.0A NPN Power Switch |
| **PCB Layer Stackup** | 2-Layer (Top & Bottom Copper) |
| **EDA Software** | Altium Designer |

---

## Circuit & Board Previews

### Schematic
![Schematic](boost-schematic.png)

### 3D PCB View
![3D PCB View](pcb-3d%20(2).png)

### 2D PCB Layout
![2D PCB Layout](pcb-2d%20(2).png)

---

## PCB Design & Layout Highlights

* **High-Current Boost Loop Optimization:** The power inductor, fast-recovery Schottky catch diode, and output bulk capacitors are placed tightly around the LM2577 switch pin to minimize high-$di/dt$ loop area and voltage spikes.
* **Feedback Noise Isolation:** The voltage-divider feedback resistors are routed away from the high-frequency switching node to maintain stable 12V output regulation.
* **Polygon Pours & Via Stitching:** Top and bottom `GND` copper pours stitched with ground vias provide a low-impedance return path and improved thermal dissipation.
* **Design Rule & Silkscreen Verification:** Configured custom clearance rules for polygon pours, power trace widths, and clear polarity/voltage markings (`Vin 5V`, `Vout 12V`).

---

## Repository Structure

```text
5v-to-12v-boost-converter-lm2577/
├── boost_smps.PrjPcb         # Altium Designer project file
├── boost_smps.SchDoc         # Main boost converter schematic
├── boost_smps.PcbDoc         # 2-layer PCB layout file
├── boost-schematic.png       # Circuit schematic capture
├── pcb-2d.png                # 2D PCB layout render
├── pcb-3d.png                # 3D PCB board render
└── README.md                 # Project documentation

```

---

## Author

**Mehmet Tosun**  
Electronics and Communications Engineering — Yıldız Technical University  
[LinkedIn](https://www.linkedin.com/in/mehmet-tosun-850849379)
