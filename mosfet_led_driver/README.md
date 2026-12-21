[← Back to All Projects](../README.md)

# 🟢 MOSFET LED Driver — NE555 Astable Switch

<img src="https://img.shields.io/badge/Software-Proteus%20%7C%20EasyEDA-blue" alt="Software"> <img src="https://img.shields.io/badge/Timer%20IC-NE555%20Astable-orange" alt="Timer IC"> <img src="https://img.shields.io/badge/MOSFET-IRFZ44N-green" alt="MOSFET"> <img src="https://img.shields.io/badge/Supply-12V%20DC-brightgreen" alt="Supply">

> **Topology:** `NE555` Astable Oscillator + `IRFZ44N` Low-Side MOSFET Driver · **Supply:** $12\,\text{V}_{\text{DC}}$ · **Tools:** Proteus, EasyEDA

## 📌 Project Overview

This project implements a **MOSFET-driven blinking LED circuit** controlled by an **NE555 timer IC** configured in astable mode. The timer generates a variable-frequency square wave (tuned via a potentiometer) that drives the gate of an **`IRFZ44N` N-channel power MOSFET** to switch the LED load cleanly at ~1 Hz. The design was verified in Proteus, tested on a breadboard with an oscilloscope, and migrated to a custom EasyEDA PCB.

- **Course:** `E2E350` Power Electronics — Karabük University
- **Instructor:** Doç. Dr. Batıkan Erdem Demir

---

## Bill of Materials

| Designator | Component / Part Number | Value |
| :---: | :--- | :--- |
| `U1` | `NE555` / `LM555N` | Timer IC (Astable mode) |
| `Q1` | `IRFZ44N` | N-Channel Power MOSFET |
| `D1` | `1N4148` | Fast switching diode (charge/discharge steering) |
| `R1`, `R5` | Fixed Resistors | $15\,\text{k}\Omega$ |
| `R2` / Pot | Trimmer Potentiometer | $135\,\text{k}\Omega$ (frequency adjustment) |
| `R3` | LED Current-Limiting Resistor | $330\,\Omega$ |
| `R4` | Gate Resistor | $100\,\Omega$ |
| `C1` | Control Voltage Capacitor | $10\,\text{nF}$ |
| `C2` | Timing Capacitor | $10\,\mu\text{F}$ |

---

## Circuit Schematic & PCB Design

<p align="center">
  <img src="./media/easyeda_circuit_schematic.png" alt="EasyEDA Schematic" width="85%"/><br/>
  <sub>EasyEDA Circuit Schematic (LM555N Astable Timer + MOSFET Driver)</sub>
</p>

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./media/pcb_2d_layout.png" alt="2D PCB Layout" width="100%"/><br/>
      <sub>2D PCB Layout</sub>
    </td>
    <td align="center" width="33%">
      <img src="./media/pcb_3d_top_view.png" alt="3D Top View" width="100%"/><br/>
      <sub>3D Top View</sub>
    </td>
    <td align="center" width="33%">
      <img src="./media/pcb_3d_bottom_view.png" alt="3D Bottom View" width="100%"/><br/>
      <sub>3D Bottom Traces</sub>
    </td>
  </tr>
</table>

---

## Fabricated PCB Prototype

The assembled PCB successfully operated from the DC supply, blinking the LED reliably once per second (~1 Hz) and confirming clean MOSFET gate switching.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/fabricated_pcb_vs_3d_design.jpeg" alt="Fabricated PCB vs 3D Design" width="100%"/><br/>
      <sub>Assembled PCB Compared Against EasyEDA 3D Render</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/fabricated_pcb_prototype_wired.jpeg" alt="Fabricated Wired PCB" width="100%"/><br/>
      <sub>Soldered MOSFET LED Driver PCB with Power Leads</sub>
    </td>
  </tr>
</table>

---

## Documentation

- 📄 [MOSFET LED Driver Technical Report (PDF)](./files/mosfet_led_driver_report.pdf)
