[← Back to All Projects](../README.md)

# 💡 AC Dimmer Circuit — TRIAC / DIAC Phase Control

<img src="https://img.shields.io/badge/Software-Proteus%208%20%7C%20EasyEDA-blue" alt="Software"> <img src="https://img.shields.io/badge/Switch-BTB24--600B%20TRIAC-orange" alt="Switch"> <img src="https://img.shields.io/badge/Trigger-DB3%20DIAC-green" alt="Trigger"> <img src="https://img.shields.io/badge/Control-Phase%20Angle%20Control-brightgreen" alt="Control">

## 📌 Project Overview

This project covers the design, simulation, breadboard verification, and custom PCB fabrication of a **phase-controlled AC dimmer circuit** built around a **TRIAC (`BTB24-600B`)** and a **DIAC (`DB3`)**. By adjusting an RC phase-shift network with a potentiometer, the circuit controls the TRIAC firing angle symmetrically across both positive and negative half-cycles of the AC supply, smoothly regulating the power delivered to an AC lamp load.

- **Course:** `E2E350` Power Electronics — Karabük University
- **Instructor:** Doç. Dr. Batıkan Erdem Demir

---

## Bill of Materials

| Component | Value / Part Number | Role |
| :--- | :--- | :--- |
| AC Voltage Source | $12\,\text{V}$ `VSINE` | AC test supply |
| TRIAC (`Q1`) | `BTB24-600B` | Bidirectional AC power switch |
| DIAC (`D1`) | `DB3` | Symmetrical gate breakover trigger |
| Potentiometer | $500\,\text{k}\Omega$ | Firing-angle ($\alpha$) adjustment |
| Resistors (`R1`, `R2`) | $100\,\Omega$, $4.7\,\text{k}\Omega$ | RC timing & gate current limiting |
| Capacitors (`C1`, `C2`) | $100\,\text{nF}$ ($\times 2$) | Phase-shift charging & snubbing |

---

## Operating Principle

1. During each AC half-cycle, capacitor $C_1$ charges through the series combination of the fixed resistor and the $500\,\text{k}\Omega$ potentiometer.
2. When the capacitor voltage reaches the `DB3` DIAC breakover voltage, the DIAC conducts and delivers a sharp trigger pulse to the TRIAC gate.
3. The TRIAC latches ON for the remainder of that half-cycle, conducting current to the load until the next zero crossing.
4. Varying the potentiometer changes the RC time constant, shifting the firing angle and smoothly adjusting load brightness/power.

---

## Schematic & PCB Design

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./media/easyeda_circuit_schematic.jpg" alt="EasyEDA Schematic" width="100%"/><br/>
      <sub>EasyEDA Circuit Schematic</sub>
    </td>
    <td align="center" width="33%">
      <img src="./media/pcb_2d_layout.jpg" alt="2D PCB Layout" width="100%"/><br/>
      <sub>2D PCB Layout</sub>
    </td>
    <td align="center" width="33%">
      <img src="./media/pcb_3d_top_view.jpg" alt="3D Top View" width="100%"/><br/>
      <sub>3D Top View</sub>
    </td>
  </tr>
</table>

---

## Hardware Prototyping & Bench Testing

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/breadboard_prototype_bulb_test.jpeg" alt="Breadboard Prototype Test" width="100%"/><br/>
      <sub>Breadboard Prototype Driving AC Lamp Load</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/pcb_soldering_bench_setup_1.jpeg" alt="PCB Soldering Setup" width="100%"/><br/>
      <sub>Etched PCB Assembly & Soldering</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./media/fabricated_pcb_bulb_illuminated.jpeg" alt="Fabricated PCB Illuminated" width="100%"/><br/>
      <sub>Fabricated PCB Operating with Lamp Load</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/pcb_function_generator_bench_test.jpg" alt="Function Generator Test" width="100%"/><br/>
      <sub>Bench Test Connected to UQ1641P Function Generator</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./media/oscilloscope_phase_cut_waveform.jpeg" alt="Oscilloscope Phase-Cut Waveform" width="75%"/><br/>
  <sub>BK Precision 2190E Oscilloscope — Verified Phase-Controlled Output Waveform</sub>
</p>

---

## Documentation

- 📄 [AC Dimmer Circuit Technical Report (PDF)](./files/ac_dimmer_circuit_report.pdf)
