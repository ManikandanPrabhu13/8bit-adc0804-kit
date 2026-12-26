# 8-Bit Analog-to-Digital Converter (ADC0804)

### Standalone 8-Bit SAR ADC Demonstration Kit with Real-Time Binary LED Display

![IC](https://img.shields.io/badge/IC-ADC0804_(8--Bit_SAR)-005386?style=flat)
![Input](https://img.shields.io/badge/Analog_Input-0–5V_(10kΩ_Pot)-008080?style=flat)
![Resolution](https://img.shields.io/badge/Resolution-19.5_mV%2Fstep-007ACC?style=flat)
![Clock](https://img.shields.io/badge/Clock-~600_kHz_(RC)-555555?style=flat)
![Status](https://img.shields.io/badge/Hardware-Prototype_Built-E5B80B?style=flat)
![License](https://img.shields.io/badge/License-MIT-2EA44F?style=flat)

---

## Introduction

**8-Bit Analog-to-Digital Converter (ADC0804)** is a self-contained hardware demonstration kit that converts a variable **0–5 V analog input** into an **8-bit digital word (0–255)** and displays the result live in binary on an 8-LED array. Housed in a hinged wooden enclosure with the finalized schematic mounted inside the lid, it serves as a hands-on educational aid for understanding successive approximation A/D conversion, quantization, and sensor interfacing.

Originally simulated in **KiCad** with an L7805 regulator and dual-switch control stage, the design was subsequently **redesigned and simplified** into a streamlined standalone 5 V perfboard prototype.

---

## Hardware & Circuit Specifications

| Parameter | Specification |
| :--- | :--- |
| ADC IC | **ADC0804** (8-bit Successive Approximation) |
| Analog Input | 0–5 V variable via **10 kΩ potentiometer (`RV1`)** to `VIN+` (Pin 6) |
| Reference Voltage (`Vref`) | 5 V (`VCC`) |
| Step Size / Resolution | $5\,\text{V} / 256 \approx \mathbf{19.5\,\text{mV/step}}$ |
| Clock Network | `R9` (10 kΩ) + `C1` (150 pF) → **~600 kHz** |
| Control Logic | `CS` and `RD` tied to `GND`; push-button switch restarts conversion |
| Power Supply & Filtering | 5 V DC with **100 µF decoupling capacitor (`C2`)** |
| Digital Output Display | `DB0`–`DB7` driving **8 LEDs** via **330 Ω** current-limiting resistors |

---

## Conversion Principle & Truth Table

The ADC0804 uses the **successive approximation register (SAR)** method, comparing the input voltage against the reference one bit at a time from MSB (`DB7`) to LSB (`DB0`):

$$\text{Digital Output} = \left(\frac{V_{\text{in}}}{V_{\text{ref}}}\right) \times 256$$

| Input Voltage ($V_{\text{in}}$) | Decimal Value | LED Output (MSB → LSB) |
| :---: | :---: | :---: |
| 0.00 V | 0 | `00000000` |
| 1.25 V | 64 | `01000000` |
| 2.50 V | 128 | `10000000` |
| 3.75 V | 192 | `11000000` |
| 5.00 V | 255 | `11111111` |

---

## Testing Observations & Known Limitations

- **Simulation:** Verified full 0–5 V DC sweep in KiCad during the initial design phase.
- **Hardware:** Stable binary LED transitions were observed up to **decimal 10** (~0.195 V). Beyond that threshold, all LEDs begin blinking continuously.
- **Probable Root Causes:** Power-rail droop / ground bounce as LED current draw increases, high-frequency noise coupling into `/WR` or `CLK IN` on perfboard wiring, and lack of local ceramic decoupling (0.1 µF) directly across `VCC`–`DGND`.
- **Planned Fixes:**
  1. Add a **0.1 µF ceramic bypass capacitor** directly across ADC0804 pins 20 (`VCC`) and 10 (`DGND`).
  2. Separate `AGND` (pin 8) and LED return paths in a star-ground layout.
  3. Shorten/shield the `CLK` (`R9`/`C1`) and `/WR` switch leads, and verify that all 8 LED series resistors are **330 Ω**.

---

## Working Demo

Live demonstration showing the wooden enclosure, push-button trigger, and binary LED state transitions as the potentiometer is adjusted:

<!-- Tip: Drag and drop working_demo.mp4 right here in GitHub's README editor for an embedded player -->
- [Watch Working Demo (`demo/working_demo.mp4`)](demo/working_demo.mp4)

---

## Hardware & Circuit Diagrams

### 1. Final Hardware Prototype (Wooden Enclosure)
![Final Hardware](images/01_final_hardware_enclosure.jpg)

### 2. Final Circuit Diagram
![Final Circuit](images/02_final_circuit_diagram.png)

---

## Repository Structure

```text
8bit-adc0804-demo-kit/
├── README.md
├── images/
│   ├── 01_final_hardware_enclosure.jpg
│   └── 02_final_circuit_diagram.png
├── demo/
│   └── working_demo.mp4
└── docs/
    └── Final_ADC0804_Presentation.pdf
